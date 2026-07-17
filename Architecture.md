# Architecture

How the NSS firmware data plane and OpenWrt main's upstream ethernet drivers
share one IPQ807x SoC. This page assumes the model from
[[NSS Offload Explained]]. Everything here was established by measurement on an
IPQ8071A (AX3600) running `NSS.FW.12.5-210-HK.R`; register-level claims come
from live register dumps.

## The classic stack vs. this stack

The vendor NSS stack **replaces** the ethernet driver: `qca-nss-dp` registers
the GMAC netdevs and hands the data plane to the NSS cores, `qca-ssdk` programs
the PPE switch, and `nss-bridge-mgr`/`vlan-mgr` mirror Linux bridge state into
hardware tables.

This stack keeps OpenWrt main's stock ethernet/DSA drivers (merged via
[PR #22381](https://github.com/openwrt/openwrt/pull/22381)):

- **`qca_edma`** — the ethernet driver for the shared EDMA DMA engine;
- **`qca_ppe`** — the PPE switch driver (DSA, out-of-band tagging);

and inserts one glue module, **`kmod-qca-ppe-nss`**, that presents the nss-dp
API to `qca-nss-drv`. The vendor driver loads unmodified apart from
packaging-level patches.

```mermaid
flowchart TB
    drv["qca-nss-drv<br/>(vendor, feed)"]
    fw["NSS cores (fw)<br/>UBI32 @0x39/38M"]
    glue["kmod-qca-ppe-nss<br/>(glue, this repo)"]
    subgraph UP["upstream openwrt/main"]
      direction LR
      edma["qca_edma"]
      ppe["qca_ppe"]
    end
    hw["PPE @0x3a000000<br/>EDMA @0x3ab00000<br/>(shared block)"]

    drv <-->|"h2n / n2h"| fw
    drv -->|"nss-dp API (6 fns)"| glue
    glue -->|"TX redirect"| edma
    glue -->|"VSI getters"| ppe
    edma --> hw
    ppe --> hw
    fw -->|"owns PPE queue delivery<br/>+ its own EDMA rings"| hw
```

## The nss-dp surface is six functions

`qca-nss-drv`'s entire dependency on the ethernet driver is six functions, all
consumed in `nss_data_plane/nss_data_plane.c`:

```
nss_dp_get_netdev_by_nss_if_num   nss_dp_is_in_open_state
nss_dp_override_data_plane        nss_dp_start_data_plane
nss_dp_restore_data_plane         nss_dp_receive   (N2H RX injection)
```

The glue provides all six; a staged `nss_dp_api_if.h` in the glue's
`src/exports/` defines the ABI both sides compile against. This small surface is
what makes the whole approach tractable — no `qca-nss-dp`, no `qca-ssdk`, one
module.

## The shared EDMA block and the firmware's RX takeover

The IPQ807x EDMA engine is **one block shared between the host driver and the
NSS firmware**, with a ring-partition convention baked into the firmware.
Measured behavior once the firmware boots:

- It remaps the PPE **QID2RID** (queue → ring) delivery tables. After boot:
  queues 0–3 → fw ring 0, 4–7 → fw ring 3, 8–11 → fw ring 1, 12–127 → fw
  ring 0, 128–143 → fw ring 2. The host's RX ring is unmapped from **every**
  queue — all wired RX now lands in firmware-owned rings.
- It enables its own rings (rxdesc 0–3, rxfill 0/2, txdesc 0–7 plus
  flow-control groups) but **never touches host ring registers or EDMA
  globals**. Host rings stay armed-idle; no host-side EDMA reprogramming is
  needed on attach.
- It **requires an operating host EDMA** to complete its own boot: with
  `qca_edma` unbound, the firmware never finishes initialization.

Two consequences drive the whole runtime model (see [[Runtime Operation]]):

- **There is no mixed mode.** With the firmware up, a physical port is either
  attached to the firmware data plane or it has no RX. All ports must attach.
- **Unloading `qca-nss-drv` does not restore RX.** The QID2RID takeover
  persists after `rmmod`; wired RX stays dead until **reboot**, which fully
  restores the host stack.

## Hardening `qca_edma` for the shared block

Three `qca_edma` behaviors were fatal or wrong once the firmware shares the
block (commit *"make shared-EDMA register usage NSS-firmware safe"*). They were
submitted upstream as [openwrt/openwrt#24185](https://github.com/openwrt/openwrt/pull/24185)
but closed as NSS-specific — none reproduces on a plain non-NSS build, so they
are carried in this fork (see [[Limitations and Roadmap]]):

1. **Misc-interrupt storm.** Probe left `EDMA_REG_MISC_INT_MASK = 0x1ff` with a
   handler that reads `MISC_INT_STAT` but never acks or masks. Any sticky misc
   condition becomes an interrupt storm that wedges the SoC with no oops; the
   firmware's RX-ring bring-up trips one deterministically. The legacy driver
   ran with mask 0 once a port opened. Fix: mask 0 at init plus a self-disarming
   handler.
2. **TX interrupt-mask loop overrun.** `edma_irq_disable_all()` iterated
   `TX_INT_MASK` up to txdesc 23, but IPQ807x has 8 TX interrupt slots — the
   loop aliased into `RXFILL_PROD_IDX` / `RXFILL_INT_MASK` registers. Bounded
   to the txcmpl range.
3. **Too-broad hardware stop.** `edma_hw_stop()` swept all rings and cleared
   `PORT_CTRL`, killing firmware state (the firmware needs the global enable).
   Now host-rings-only.

The glue also enables clocks the legacy stack enabled unconditionally and the
upstream stack does not: **nssnoc crypto, crypto_ppe, uniphy1/2**. The firmware
touches these blocks at runtime (core 1 boots crypto features; PPE init may
iterate all six ports), and an access through a gated clock is a silent NoC
stall.

Address map (no overlap, verified): PPE `0x3a000000–0x3a900000`, EDMA
`0x3ab00000`, NSS cores `0x39xxxxxx` and `0x38000000`.

## Port attach lifecycle

Arming happens strictly at runtime (see [[Runtime Operation]]):

1. The glue loads; a port bitmask is written to debugfs
   `qca-ppe-nss/fw_mask`. For each armed PPE port the glue resolves the DSA
   user netdev and the conduit.
2. `qca-nss-drv` loads and boots the firmware; its one-shot registration calls
   `nss_dp_get_netdev_by_nss_if_num()` and overrides the data plane of each
   armed port.
3. `nss_dp_start_data_plane()` replays the bring-up the old nss-dp performed,
   in order: **vsi_assign → MAC address → MTU → open → link state**. The VSI is
   the port's *private firmware VSI* (below). A port started without a VSI gets
   TX but **no RX** — the firmware delivers ingress only for VSI-assigned ports
   — so a port is refused if no VSI can be resolved.
4. **TX**: a per-port RCU-protected redirect hook in `qca_edma`'s `ndo_xmit`
   (at out-of-band port resolution) hands skbs to the glue, which submits them
   to the firmware.
5. **RX**: the firmware delivers via `nss_dp_receive()`; the glue runs
   `eth_type_trans()`, updates stats, leaves `offload_fwd_mark` at 0 (matching
   the OOB tagger's host-receive path) and hands the skb to `napi_gro_receive()`.
6. A netdev notifier tracks UP / DOWN / CHANGE / CHANGEMTU / CHANGEADDR /
   CHANGEUPPER / UNREGISTER. Restore is host-side cleanup only, because
   `nss_hal_remove` tears down IRQs before calling back. Lock order is
   **rtnl → ppe_nss_lock** everywhere (the reverse deadlocks against the
   notifier path).

Per-port counters and state are in debugfs `qca-ppe-nss/status`
(`tx_redirect_pkts`, `rx_fw_pkts`, `tx_busy`, `rx_unexpected`).

## The firmware VSI model

VSIs (Virtual Switch Instances) are the PPE's L2 domains. Three firmware
behaviors, all measured live, shape the design:

1. **One port per VSI.** The firmware NACKs a `vsi_assign` that would put a
   second physical port on a VSI. A shared `br-lan` bridge VSI therefore cannot
   back the member ports directly — only the first member would attach. (The
   legacy stack never hit this: `qca-ssdk` gave every port a unique default VSI,
   and bridge-VSI sharing is `nss-bridge-mgr`'s job through the firmware's own
   bridge interface.) → `qca_ppe` allocates a **private VSI per user port** on
   first use (`qca_ppe_port_fw_vsi_get()`).
2. **The firmware zeroes the member/flood masks of any VSI it is assigned.**
   Firmware-to-wire *broadcast* egress then floods into an empty mask — host
   ARP requests silently never reach the wire, while unicast FDB-hit egress
   keeps working (ssh alive, ARP dead). → `qca_ppe_port_fw_vsi_refresh()`
   re-asserts `{port, CPU}` membership and flood masks after **every**
   `vsi_assign`.
3. **The firmware clears the hardware L3_VP VSI-valid bit when it releases a
   port** (vsi_unassign at detach/link-down), so a getter that read hardware
   would forget never-bridged ports after their first detach. →
   `qca_ppe_port_fw_vsi_get()` (EXPORT_SYMBOL_GPL) never reads hardware: it
   answers from the driver's own per-port `port_fw_vsi[]` cache, which survives
   detach, and allocates a fresh private VSI on first use. There is no
   default-VSI fallback.

## Hardware bridge offload (nss-bridge-mgr)

Bridged (same-L2) traffic between the wired ports of a Linux bridge is
forwarded by the firmware in hardware, and ECM accelerates bridged flows.
Without the manager the firmware exceptions those frames to the host bridge
(software bridging — every frame on the CPU); with it, the firmware forwards
them port-to-port. The work splits so `qca_ppe` stays the single PPE-table
writer:

- **`qca_ppe` owns the PPE side.** When DSA user ports join a Linux bridge it
  allocates one shared VSI for that bridge and programs its member/flood masks
  (`port_bridge_join`); per-port STP state goes through the DSA
  `port_stp_state_set` path.
- **`nss-bridge-mgr` owns the firmware side.** It registers a firmware bridge
  interface, reuses `qca_ppe`'s shared VSI (`qca_ppe_bridge_vsi_get()`) instead
  of allocating its own, `vsi_assign`s it to the bridge interface, and sends the
  per-port join/leave messages. The join is what makes the firmware reclassify
  a port's ingress into the bridge VSI (so its L2 lookups happen in the bridge's
  forwarding domain). Behavior 2 above applies to the bridge VSI too, so masks
  are re-asserted with `qca_ppe_bridge_vsi_refresh()` after every assign/join.
- **MAC roaming.** A bridge FDB-move notifier flushes the stale PPE entry via
  `qca_ppe_fdb_del()` (the same `br_fdb_update_notifier_list` ECM's
  node-defunct handler consumes; payload is a `struct br_fdb_event`).

The manager loads at runtime after the data plane is up; on load it walks the
existing bridge's members and joins them, since a netdevice notifier replays
`NETDEV_REGISTER` but not `NETDEV_CHANGEUPPER`. Scope is the wired DSA ports
only — Wi-Fi members are not NSS interfaces until Wi-Fi offload is active and
are skipped cleanly. VLAN-sub-interface members, bonding and OVS are not
offloaded (see [[Limitations and Roadmap]]).

## ECM on this stack

`qca-nss-ecm` needs **no ssdk and no nss-dp** (audited: zero references); it
talks to `qca-nss-drv` only.

- The NSS front end is selected with the `front_end_selection=1` module
  parameter.
- **Accelerated VLAN flows need no vlan-mgr**: ECM's unicast rules embed the VLAN
  tag in `nircm->vlan_primary_rule` using the physical port's interface number,
  so PPPoE-over-VLAN uplinks and routed VLAN flows offload on the plain stack
  (verified end to end with a tagged PPPoE WAN). A standalone tagged-VLAN
  *interface* with its own IP is the one case that needs the opt-in `vlan-mgr`
  (see [[Runtime Operation]] and [[Limitations and Roadmap]]).
- `ppe_vp` is irrelevant: `nss_ppe_vp.c` is the only ssdk consumer inside
  `qca-nss-drv` and ECM does not use it, so the driver is built with PPE-VP
  support disabled.
- Conntrack event processing requires `CONFIG_NF_CONNTRACK_EVENTS=y` (set via
  the ECM package KCONFIG) and the `net.netfilter.nf_conntrack_events=1` sysctl
  at runtime.

Interface numbering on IPQ807x: NSS physical interface numbers are **1..6**
(`START_IFNUM = 1`, 6 ports max) and coincide with the PPE port index and the
OOB tag port number. The NSS preheader is 32 bytes.

## ath11k Wi-Fi offload (wifili)

Wi-Fi offload does not touch the EDMA/PPE port plumbing: ath11k registers its
own dynamic interfaces (a wifili SoC interface plus per-vif vdevs) with
`qca-nss-drv`, and the firmware drives the WLAN DP rings directly.

- **The mac80211/ath11k patch sets** (`patches/nss/{subsys,ath11k}`, applied
  only with `CONFIG_ATH11K_NSS_SUPPORT`) add `SUPPORTS_NSS_OFFLOAD` and the
  wifili interface; `frame_mode=2` (ethernet decap) is the operating mode.
- **The probe gate.** With the offload compiled in, `ath11k.ko` and
  `mac80211.ko` reference `qca-nss-drv` symbols, so the NSS driver loads at
  every boot. Its platform probe calls the glue's `nss_dp_probe_gate()` and
  defers until a port is armed — so loading the module stack can never boot the
  firmware (which would kill all wired RX). Arming re-attaches the deferred core
  devices and boots the firmware synchronously.
- **Arm-then-bind Wi-Fi.** ath11k's NSS setup runs during the radio probe and
  hard-fails if the firmware is not up, so the `nss` service arms the data
  plane first and only then loads ath11k with `nss_offload=1` — the radios
  bind once, directly onto the NSS data path (ath11k has no module autoload
  in this tree). Host-mode Wi-Fi remains the recovery path: it is what loads
  when the offload is disabled or arming fails, and what `nss-up` falls back
  to (one unbind/bind re-probe) if the offloaded radios fail to register.
- ECM accelerates routed Wi-Fi client flows through the wifili vdevs with no
  extra manager; same-LAN Wi-Fi↔wire traffic stays on the host bridge (Wi-Fi
  bridge offload is deferred). NSS mesh offload is available as a build
  option on the 11.4 firmware line (`ATH11K_NSS_MESH_SUPPORT`, see
  [[Limitations and Roadmap]]); on 12.5 firmware mesh interfaces keep Wi-Fi
  on the host path.
