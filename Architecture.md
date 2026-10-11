# Architecture

> [!NOTE]
> **Archived.** This page describes the retired vendor NSS stack (`edma-nss` images, tag `archive/nss-edma-rework-final`). The default images are described in [[PPE and NSS Wi-Fi Offload]].

How the NSS firmware data plane and OpenWrt main's upstream ethernet drivers
share one SoC. Register-level facts on this page were measured on an IPQ8071A
(Xiaomi AX3600) with `NSS.FW.12.5-210-HK.R`. IPQ6018 uses the same drivers and
glue with one NSS core; its register behaviour has not been measured here.

## Vendor stack and this stack

In the vendor stack `qca-nss-dp` registers the GMAC netdevs and hands the data
plane to the NSS cores, `qca-ssdk` programs the PPE, and
`nss-bridge-mgr`/`vlan-mgr` mirror bridge and VLAN state into hardware.

This stack keeps OpenWrt main's drivers from
[PR #22381](https://github.com/openwrt/openwrt/pull/22381):

- `qca_edma`: the ethernet driver for the shared EDMA engine.
- `qca_ppe`: the PPE switch driver (DSA, out-of-band tagging).

The glue module `kmod-qca-ppe-nss` provides the nss-dp API to `qca-nss-drv`.

```mermaid
flowchart TB
    drv["qca-nss-drv"]
    fw["NSS firmware (UBI32)"]
    glue["kmod-qca-ppe-nss"]
    subgraph UP["openwrt/main drivers"]
      direction LR
      edma["qca_edma"]
      ppe["qca_ppe"]
    end
    hw["PPE 0x3a000000<br/>EDMA 0x3ab00000"]

    drv <-->|"h2n / n2h"| fw
    drv -->|"nss-dp API (6 functions)"| glue
    glue -->|"per-port TX ownership"| edma
    glue -->|"VSI helpers"| ppe
    edma --> hw
    ppe --> hw
    fw -->|"PPE queue delivery, own EDMA rings"| hw
```

## The nss-dp API

`qca-nss-drv` uses six functions from the ethernet driver, all in
`nss_data_plane/nss_data_plane.c`:

```
nss_dp_get_netdev_by_nss_if_num   nss_dp_is_in_open_state
nss_dp_override_data_plane        nss_dp_start_data_plane
nss_dp_restore_data_plane         nss_dp_receive
```

The glue implements all six. Both sides compile against
`nss_dp_api_if.h` in the glue's `src/exports/`.

## The shared EDMA block

The host driver and the NSS firmware share one EDMA engine. Measured after the
firmware boots:

- It rewrites the PPE QID2RID (queue to ring) table: queues 0-3 to firmware
  ring 0, 4-7 to ring 3, 8-11 to ring 1, 12-127 to ring 0, 128-143 to ring 2.
  The host RX ring is unmapped from every queue, so all wired RX lands in
  firmware rings.
- It enables its own rings (rxdesc 0-3, rxfill 0/2, txdesc 0-7) and does not
  touch the host rings or the EDMA global registers.
- It needs a running host EDMA to finish its own boot. With `qca_edma`
  unbound, firmware init never completes.

Consequences:

- There is no mixed mode. With the firmware up, a port either attaches to the
  firmware data plane or has no RX, so all ports are armed together.
- On `rmmod qca-nss-drv` the NSS cores are held in reset and `qca_edma`
  restores its host-only baseline (QID2RID, ring maps, ring enables), so wired
  networking continues on the host path. Re-arming the firmware without a
  reboot does not work (see [[Limitations and Roadmap]]).

## qca_edma changes for the shared block

The series carries these `qca_edma` changes. They were proposed upstream in
[openwrt/openwrt#24185](https://github.com/openwrt/openwrt/pull/24185), which
was closed because none of them reproduces without the NSS firmware.

1. `MISC_INT_MASK` was left at `0x1ff` with a handler that never acks or
   masks. A sticky misc condition, which the firmware's ring bring-up
   triggers, became an interrupt storm that hangs the SoC. The mask is now 0
   and the handler disables itself.
2. `edma_irq_disable_all()` looped `TX_INT_MASK` up to txdesc 23. IPQ807x has
   8 TX interrupt slots, so the loop wrote into the `RXFILL_PROD_IDX` and
   `RXFILL_INT_MASK` registers of firmware rings. The loop is now bounded by
   the txcmpl range.
3. `edma_hw_stop()` stopped all rings and cleared `PORT_CTRL`, which the
   firmware needs. It now stops host rings only.
4. An MTU change rebuilt the rings through a full block reset, which crashes
   the firmware. The rebuild is refused while a datapath owner is registered.

Two more commits add per-port datapath ownership (below) and the baseline
restore on detach.

The glue also enables the nssnoc crypto, crypto_ppe and uniphy1/2 clocks.
The vendor stack enables them unconditionally and the upstream stack does
not. The firmware uses these blocks, and an access through a gated clock
stalls the NoC without an error.

## Port attach

1. The glue loads. Writing `all` or a port bitmask to debugfs
   `qca-ppe-nss/fw_mask` arms ports. For each armed port the glue resolves the
   DSA user netdev and the conduit from the live topology.
2. The first non-zero `fw_mask` boots the firmware. `qca-nss-drv` registers
   and overrides the data plane of each armed port.
3. `nss_dp_start_data_plane()` runs vsi_assign, MAC address, MTU, open and
   link state, in that order. The firmware delivers RX only to ports with a
   VSI, so a port without one is refused.
4. TX: the glue claims each port through `qca_edma`'s per-port ownership
   interface. Conduit TX for a claimed port goes to the glue's xmit handler,
   which submits it to the firmware. `qca_ppe` reports every port transition
   to `qca_edma`: link down, `mac_config` and port disable revoke injection
   before the hardware is touched, and link up grants it again. While revoked,
   host TX for the port is dropped.
5. RX: the firmware calls `nss_dp_receive()`. The glue runs
   `eth_type_trans()`, updates stats, leaves `offload_fwd_mark` at 0 and calls
   `napi_gro_receive()`.
6. A netdev notifier follows UP, DOWN, CHANGE, CHANGEMTU, CHANGEADDR,
   CHANGEUPPER and UNREGISTER. Restore is host-side only, because
   `nss_hal_remove` frees the IRQs before calling back. Lock order is
   rtnl, then `ppe_nss_lock`.

Per-port state and counters are in debugfs `qca-ppe-nss/status`
(`injectable`, `fw_link`, `fw_vsi`, `tx_redirect_pkts`, `rx_fw_pkts`,
`tx_busy`, `tx_dropped`, `rx_unexpected`).

## Firmware VSI behaviour

VSIs (Virtual Switch Instances) are the PPE's L2 domains. Measured:

1. The firmware NACKs a `vsi_assign` that puts a second physical port on a
   VSI. `qca_ppe` therefore gives each user port a private VSI on first use
   (`qca_ppe_port_fw_vsi_get()`).
2. The firmware zeroes the member and flood masks of any VSI assigned to it.
   Broadcast egress (ARP) then goes nowhere while unicast still works.
   `qca_ppe_port_fw_vsi_refresh()` restores `{port, CPU}` membership and the
   flood masks after every `vsi_assign`.
3. The firmware clears the L3_VP VSI-valid bit when it releases a port.
   `qca_ppe_port_fw_vsi_get()` therefore answers from the driver's
   `port_fw_vsi[]` cache, not from hardware.

## Bridge offload (nss-bridge-mgr)

Traffic between wired ports of one Linux bridge is forwarded by the firmware,
and ECM accelerates bridged flows. Without the manager the firmware passes
those frames to the host bridge.

- `qca_ppe` owns the PPE tables. It allocates one VSI per bridge, programs its
  masks in `port_bridge_join`, and sets STP state through DSA.
- `nss-bridge-mgr` owns the firmware side. It creates a firmware bridge
  interface, reuses `qca_ppe`'s VSI (`qca_ppe_bridge_vsi_get()`), and sends
  the per-port join and leave messages. Masks are restored with
  `qca_ppe_bridge_vsi_refresh()` after every assign and join.
- MAC moves: a bridge FDB notifier (`br_fdb_update_notifier_list`, payload
  `struct br_fdb_event`) removes the stale PPE entry via `qca_ppe_fdb_del()`.

The manager loads after the data plane is up and joins the existing bridge
members on load. It handles wired DSA ports only. VLAN sub-interface members,
bonding and OVS are not offloaded (see [[Limitations and Roadmap]]).

## ECM

`qca-nss-ecm` uses neither ssdk nor nss-dp; it talks only to `qca-nss-drv`.

- The NSS front end is selected with `front_end_selection=1`.
- ECM unicast rules carry the VLAN tag (`nircm->vlan_primary_rule`) with the
  physical port's interface number, so PPPoE-over-VLAN and routed VLAN flows
  offload without `vlan-mgr`. A tagged VLAN interface with its own IP needs
  `vlan-mgr` (see [[Runtime Operation]]).
- `nss_ppe_vp.c` is the only ssdk user in `qca-nss-drv`, and ECM does not use
  it, so the driver is built without PPE-VP support.
- ECM needs `CONFIG_NF_CONNTRACK_EVENTS=y` and
  `net.netfilter.nf_conntrack_events=1`.

## ath11k Wi-Fi offload (wifili)

Wi-Fi offload does not use the EDMA/PPE ports. ath11k registers its own
dynamic interfaces (a wifili SoC interface and one vdev per vif) with
`qca-nss-drv`, and the firmware drives the WLAN rings.

- The patch sets in `package/kernel/mac80211/patches/nss/` (`subsys`,
  `ath11k`, `mesh`) apply only with `CONFIG_ATH11K_NSS_SUPPORT`. They add
  `SUPPORTS_NSS_OFFLOAD` and the wifili interface. The operating mode is
  `frame_mode=2` (ethernet decap).
- With Wi-Fi offload built in, `ath11k.ko` and `mac80211.ko` reference
  `qca-nss-drv` symbols, so the NSS driver loads at every boot. Its probe
  defers (`nss_dp_probe_gate()`) until a port is armed, so loading the
  modules never boots the firmware.
- ath11k's NSS setup fails if the firmware is not up. The `nss` service arms
  the plane first and then loads ath11k with `nss_offload=1`, so the radios
  bind once. If arming fails or offload is disabled, ath11k loads in host mode.
- ECM accelerates routed Wi-Fi flows through the wifili vdevs. Same-LAN
  Wi-Fi to wired traffic stays on the host bridge. 802.11s mesh offload needs
  the 11.4 firmware (`ATH11K_NSS_MESH_SUPPORT`); on 12.5 a mesh interface
  keeps Wi-Fi on the host path.
