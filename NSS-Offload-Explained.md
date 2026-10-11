# NSS offload explained

> [!NOTE]
> **Archived.** This page describes the retired vendor NSS stack (`edma-nss` images, tag `archive/nss-edma-rework-final`). The default images are described in [[PPE and NSS Wi-Fi Offload]].

What Qualcomm NSS hardware offload is, and how it works on OpenWrt for IPQ807x
and IPQ60xx (IPQ6018) routers. No prior NSS knowledge is assumed. If you know
ECM and the PPE already, go to [[Architecture]].

## The problem

On a plain Linux router the CPU handles every packet: the driver receives it,
the bridge or routing table picks an output, netfilter runs conntrack and NAT,
a qdisc schedules it, and the driver sends it. A 300 Mbit/s line carries about
25,000 packets per second at 1500 bytes and about 450,000 at 64 bytes.

On the quad Cortex-A53 of an IPQ807x, PPPoE NAT at ~310 Mbit/s already takes
~42 % of one core in softirq. Throughput is then limited by the CPU, and
latency under load rises because packets queue in front of a busy CPU.

## Flow offload

Most traffic belongs to long-lived flows whose packets all get the same
forwarding decision. With flow offload, the first packets of a flow take the
normal path. Software then programs the decision (route, NAT translation,
output port, VLAN tag) into a hardware engine as a rule, and the hardware
forwards the rest of the flow without the CPU.

The kernel's generic version of this is the nftables flowtable. NSS is
Qualcomm's implementation in the IPQ807x and IPQ60xx SoCs.

## What NSS is

NSS (Network Sub-System) is networking hardware in the SoC, separate from the
ARM cores:

- **PPE** (Packet Processing Engine): the switch and classifier. It forwards
  offloaded flows at line rate, including NAT, VLAN and L2 bridging.
- **UBI32 network cores** running the NSS firmware. IPQ807x has two cores,
  IPQ6018 has one. The firmware manages the PPE, owns its DMA rings, runs the
  shaper, and exchanges messages with the host. It is a proprietary Qualcomm
  binary; see [[Firmware and Source Pins]].
- **EDMA**: the DMA engine between the SoC and the ethernet ports. The host
  driver and the NSS firmware share it, which is the main problem this project
  solves (see [[Architecture]]).

## The software pieces

```mermaid
flowchart TB
    ct["Linux conntrack / bridge / routing"]
    ecm["ECM (connection manager)"]
    drv["qca-nss-drv<br/>host-firmware messaging"]
    fw["NSS firmware (UBI32)"]
    hw["PPE + EDMA hardware"]

    ct -->|"watches flows"| ecm
    ecm -->|"accelerate: addresses, NAT, port, VLAN"| drv
    drv <-->|"h2n / n2h"| fw
    fw --> hw
```

- **`qca-nss-drv`**: the Linux driver for the NSS cores. It boots the
  firmware, sets up the host-to-NSS (h2n) and NSS-to-host (n2h) message rings,
  and provides the API the other modules use.
- **ECM** (Enhanced Connection Manager): hooks into conntrack, the bridge and
  routing. For each connection it can accelerate, it sends a rule to the
  firmware, and it removes the rule when the connection ends or changes.
- **Managers** for specific cases: `qca-nss-pppoe` (PPPoE sessions),
  `nss-bridge-mgr` (Linux bridge offload), `qca-mcs` (IGMP/MLD snooping).
- **NSS qdiscs** (`kmod-qca-nss-drv-qdisc`, `-igs`): let `tc` and SQM program
  the firmware shaper. See [[SQM and Shaping]].

## Packet lifecycle

1. The first packet of a new connection has no rule, so the hardware passes it
   to the CPU (slow path).
2. Linux processes it normally. ECM sees the connection.
3. Once the connection is established, ECM pushes a rule to the firmware.
4. Later packets match the rule and are forwarded in hardware (fast path). On
   an offloaded bulk download the CPU stays nearly idle.
5. ARP/ND, broadcast, fragments, traffic to the router itself and the first
   packets of each flow always take the slow path. This is expected.

## Boot and recovery

The `nss` service arms the NSS data plane early in boot, before netifd, and
brings Wi-Fi up on the offload path. If arming fails, or offload is disabled,
the router runs as stock OpenWrt on the host path. No NSS module autoloads.
To stay on the host path:

```sh
uci set nss.general.enabled='0'; uci commit nss; reboot
```

The setting survives sysupgrade. See [[Runtime Operation]].

## Difference from other NSS builds

Other NSS builds replace OpenWrt's ethernet driver with `qca-nss-dp` and
`qca-ssdk`. This project keeps OpenWrt's upstream `qca_edma`/`qca_ppe`
drivers from [openwrt/openwrt#22381](https://github.com/openwrt/openwrt/pull/22381)
and connects the firmware to them with one glue module, `kmod-qca-ppe-nss`.
[[Architecture]] describes how.
