# openwrt-nss-edma

OpenWrt with Qualcomm NSS hardware offload for IPQ807x and IPQ60xx (IPQ6018,
IPQ6000, IPQ6010) routers, such as the Xiaomi AX3600, Redmi AX6, Linksys
MX4200/MX4300/MX5300, Dynalink DL-WRX36, Linksys MR7350/MR7500 and GL.iNet
GL-AX1800 (Flint) and GL-AXT1800 (Slate AX).

The NSS firmware runs on OpenWrt main's upstream `qca_edma`/`qca_ppe` ethernet
and DSA drivers on kernel 6.18. Other NSS builds replace those with the
out-of-tree `qca-nss-dp` and `qca-ssdk`. One glue module, `kmod-qca-ppe-nss`,
connects the firmware to the upstream drivers.

Offloaded: IPv4 NAT and IPv6 routing through ECM, PPPoE, 802.1Q VLAN, wired
bridging, multicast snooping, SQM through the NSS qdiscs, and ath11k Wi-Fi.
New to NSS? Start with [[NSS Offload Explained]].

## Images

Prebuilt sysupgrade images are on the
[Qualcommax_NSS_Builder releases](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder/releases)
page: 41 IPQ807x boards and 24 IPQ60xx boards, in an `edma-nss` release and an
`edma-nss-mesh` release (802.11s mesh offload on the 11.4 firmware). The board
list is on [[Hardware Support]].

The offload comes up at boot. `uci set nss.general.enabled='0'; uci commit nss`
keeps the router on the plain host stack from the next boot on (see
[[Runtime Operation]]).

The Xiaomi AX3600 is the validation board. IPQ60xx support is new and lightly
tested: the maintainer has no IPQ60xx hardware, and reports are welcome.

## Repositories

| Repo | Branch | Contents |
|---|---|---|
| [openwrt-nss-edma](https://github.com/JuliusBairaktaris/openwrt-nss-edma) | `nss-edma-rework` | openwrt/main plus the NSS series: `qca_edma`/`qca_ppe` changes, the `kmod-qca-ppe-nss` glue, NSS device tree nodes, kernel patches, runtime tools |
| [nss-packages](https://github.com/JuliusBairaktaris/nss-packages) | `edma-nss` | Feed: `qca-nss-drv`, `qca-nss-ecm`, `qca-nss-clients` (qdisc, igs, pppoe, bridge-mgr, vlan-mgr), `qca-mcs`, `nss-firmware`, `sqm-scripts-nss` |
| [Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder) | `main` | GitHub Actions builder that publishes the images |

## Measured results

AX3600, `NSS.FW.12.5-210-HK.R`, kernel 6.18:

| Workload | Host path | NSS offload |
|---|---|---|
| NAT + PPPoE at ~310 Mbit/s | ~42 % of one core (softirq) | 99.7 % CPU idle |
| SQM at 295 Mbit/s ingress | CPU-bound | 270 Mbit/s goodput, ~99.9 % idle |
| RTT under shaped load | bufferbloat | 5.9 ms avg / 7.1 ms max (6.0 / 6.3 idle) |
| Wi-Fi data path | ath11k on the CPU | wifili on the NSS cores |

## Pages

- [[NSS Offload Explained]]: what NSS offload is.
- [[Architecture]]: how the firmware shares the EDMA and PPE with the upstream
  drivers.
- [[Runtime Operation]]: bring-up, ECM, Wi-Fi, diagnostics.
- [[SQM and Shaping]]: the NSS qdiscs, `nss-edma.qos`, the DSCP fast lane.
- [[Hardware Support]]: boards, image groups, memory profiles, port numbering.
- [[Firmware and Source Pins]]: firmware versions and host source pins.
- [[Limitations and Roadmap]]: what is not offloaded, and known limits.
- [[Development and Testing]]: building and testing without a serial console.
- [[Diagnosing a Wedged Port]]: a port that is up and passes nothing.
