# Limitations and Roadmap

> [!NOTE]
> **Archived.** This page describes the retired vendor NSS stack (`edma-nss` images, tag `archive/nss-edma-rework-final`). The default images are described in [[PPE and NSS Wi-Fi Offload]].

What is not offloaded, known limits, and open work.

## Offload coverage

| Feature | State |
|---|---|
| IPv4 NAT, IPv6 routing (ECM) | offloaded |
| PPPoE, PPPoE over VLAN | offloaded |
| 802.1Q VLAN in ECM rules, VLAN-filtering bridges, inter-VLAN routing | offloaded |
| Tagged VLAN interface with its own IP | opt-in `vlan-mgr`, experimental |
| Wired bridge forwarding | offloaded (`nss-bridge-mgr`) |
| Routing between two subnets on one bridge | offloaded (ECM patch 0030) |
| Same-subnet multicast | offloaded (`qca-mcs`) |
| Routed multicast (IPTV) | supported, needs a multicast routing daemon |
| SQM: egress, ingress (IGS), per-port upload IGS, DSCP fast lane | offloaded |
| ath11k Wi-Fi (wifili) | offloaded, both radios |
| 802.11s mesh | offloaded on the 11.4 firmware (`edma-nss-mesh` images) |
| Raw-IP (cellular) WAN | ECM support on 12.5 with `NSS_DRV_RMNET_ENABLE`; not on IPQ60xx |
| MAP-T | ECM's MAP-T support builds with `kmod-nat46`; the NSS MAP-T client is not packaged; not validated |
| Bonding/LAG, OVS, GRE, VXLAN, 6RD/SIT, IPIP6, PPTP, L2TPv2, macvlan | not offloaded |
| IPsec, DTLS/TLS | not offloaded |
| CoDel ECN marking | not supported by the firmware |

## No firmware re-arm after a driver reload

The NSS plane arms once per boot. `rmmod qca-nss-drv` detaches cleanly: the
NSS cores are held in reset, `qca_edma` restores its host-only EDMA baseline,
and wired networking continues on the host path without a reboot.

Loading the driver again does not bring the offload back. The reloaded
firmware's core 0 traps early in boot, reports a core dump, and never serves
its interfaces; port attach messages time out. A further reload over that
state can stall the SoC. Returning to the offloaded plane needs a reboot.

## Bridge members: VLAN sub-interfaces, bonding, OVS

Wired bridge forwarding is offloaded (see [[Architecture]]). Not offloaded:

- Tagged VLAN netdevs (`wan.10`, or `eth0.100` in a bridge) need `vlan-mgr`,
  shipped as the opt-in `kmod-qca-nss-drv-vlan-mgr`. It drives the PPE
  through `qca_ppe`. See [[Runtime Operation]] for enabling it and for why it
  must not run over a PPPoE-over-VLAN WAN.
- Bonding/LAG members need the QSDK kernel bonding hooks, which this tree does
  not carry. ECM is built with `ECM_INTERFACE_BOND_ENABLE=n`.
- OVS needs `ovsmgr`; it is compiled out.

Wi-Fi bridge members stay on the host bridge.

## Inter-VLAN routing on VLAN-filtering bridges

Routing between the VLANs of one bridge (LAN, DMZ, IoT) is offloaded. The rule
carries each side's VLAN as it appears on the bridge port: tagged for tagged
members, untagged for untagged/pvid members. A membership the rule cannot
express (pvid but not untagged, or the reverse) keeps the flow on the host
path.

## Two subnets on one bridge

Routing between two subnets on one `br-lan` enters and leaves the same bridge.
ECM patch `0030` creates the routed rule from the bridge hook when the ingress
is the same bridge, with no config change. A `lan1` to `lan2` flow accelerates
(`from=lan1 to=lan2 accel_mode=2`) with the host exception counter flat.

## Multicast

`qca-mcs` and `ECM_MULTICAST_ENABLE=y` are built; kernel patch `0971` adds the
bridge and ipmr hooks. `nss-up` loads `qca-mcs`.

- Same-subnet multicast: with a snooped member, the PPE bridges the stream to
  subscribed ports and the host load stays flat.
- Routed multicast: ECM turns each kernel MFC entry into a firmware rule. It
  needs a multicast routing daemon (`igmpproxy` or `smcroute`, not in the
  images) and the second subnet on its own netdev. One bridge is a single ipmr
  VIF, which ECM ignores. qosmio's images behave the same.
- IGMPv3/MLDv2 reports over a PPPoE WAN take the CPU path. The streams are
  accelerated.

## Wi-Fi offload (ath11k)

- Mesh offload needs the 11.4 firmware. 11.4.0.5 is the only line that accepts
  mesh interfaces: 12.5-210 reports no mesh capability and NACKs the
  mesh-manager interface create, on both memory profiles.
  `ATH11K_NSS_MESH_SUPPORT` requires `NSS_FIRMWARE_VERSION_11_4`. On 12.5 a
  configured mesh interface keeps Wi-Fi on the host path, with wired offload
  still active.
- SQM works on both lines with the same `nss-edma.qos`. The lines share the
  shaper configuration ABI and differ in the statistics format (per-node
  polling on 11.4, sync-many on 12.5), selected at build time. Verified on
  11.4.0.5-6 with mesh offload: shaping, fq_codel drops, live statistics,
  per-port upload IGS and the fast lane.
- Changing `nss_offload` needs a radio re-probe.
- Stations slower than the WAN shaper queue in the firmware's per-station path,
  which has no AQM (see [[SQM and Shaping]]). All NSS builds share this.
- The NSS Wi-Fi patches (80 in `subsys`, `ath11k` and `mesh`) were audited
  against backports 6.18.26; obsolete patches were dropped.

## Tunnels, crypto, PPTP/L2TP

ECM is built with GRE, 6RD/SIT, IPIP6, PPTP and L2TPv2 off: the PPTP/L2TP
kernel hooks are not ported, and the others are not validated. ECM is built
without macvlan support. VXLAN and MAP-T have no NSS client package in this
tree.

`nss-crypto`/`cfi` are not packaged. Their main user would be NSS IPsec (ESP)
offload, which this platform and firmware do not provide as a working path.
The NSS crypto engine does AES/3DES/SHA, not ChaCha20-Poly1305, so it cannot
offload WireGuard. The Cortex-A53 cores have the ARMv8 crypto extensions, so
the CPU already does AES/SHA in hardware.

## Known issues

- On the MEDIUM profile, bursty load logs occasional N2H payload-allocation
  failures (hundreds per tens of millions of packets), with no measured effect
  on throughput.
- IPQ60xx images are new and lightly tested; the maintainer has no IPQ60xx
  hardware.

## Upstream status

- [#24185](https://github.com/openwrt/openwrt/pull/24185) (`qca_edma`
  shared-EDMA fixes): closed, because none of the bugs reproduces without the
  NSS firmware. Carried in this fork (see [[Architecture]]).
- [#24186](https://github.com/openwrt/openwrt/pull/24186) (uniphy MAC mode
  and configure-once) and
  [#24188](https://github.com/openwrt/openwrt/pull/24188) (`qca_ppe`
  per-port egress wedges): merged.
- [#24187](https://github.com/openwrt/openwrt/pull/24187) and
  [#24189](https://github.com/openwrt/openwrt/pull/24189): closed.

## Roadmap

- Validation reports from more IPQ807x and IPQ60xx boards.
- Firmware re-arm after a driver reload.
- Submit the generic ath11k fixes in the Wi-Fi patch set upstream.
- An A/B comparison against the vendor-driver stack (qosmio's tree) on the
  same device: throughput, SQM and Wi-Fi.
