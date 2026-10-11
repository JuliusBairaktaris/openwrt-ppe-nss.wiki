# openwrt-ppe-nss

OpenWrt with PPE and NSS hardware offload for IPQ807x and IPQ60xx (IPQ6018,
IPQ6000, IPQ6010) routers, such as the Xiaomi AX3600, Redmi AX6, Linksys
MX4200/MX4300/MX5300, Dynalink DL-WRX36, Linksys MR7350/MR7500 and GL.iNet
GL-AX1800 (Flint) and GL-AXT1800 (Slate AX).

The default branch, `ppe-nss`, runs on OpenWrt main's upstream
`qca_edma`/`qca_ppe` ethernet and DSA drivers on kernel 6.18 and uses only
in-kernel offload interfaces: no ECM, no NSS qdiscs and no vendor NSS host
driver. Start with [[PPE and NSS Wi-Fi Offload]].

Offloaded: routed IPv4/IPv6 and NAT through the fw4 flowtable, PPPoE and
802.1Q VLAN, bridging and multicast snooping through switchdev, SQM through
tc qdisc offload, and the ath11k Wi-Fi data path on the NSS cores (on by
default).

## Images

Prebuilt sysupgrade images are on the
[Qualcommax_NSS_Builder releases](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder/releases)
page: 41 IPQ807x boards and 24 IPQ60xx boards, in a `ppe-nss` release and a
`ppe-nss-mesh` release (802.11s on the 11.4 firmware). The board list is on
[[Hardware Support]].

The Xiaomi AX3600 is the test board. IPQ60xx support is new and lightly
tested: the maintainer has no IPQ60xx hardware, and reports are welcome.

## Branches

All branches are in
[openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss).

| Branch | Contents |
|---|---|
| `ppe-nss` | The default. `ppe-flow-offload` plus `nss-wifi-drv` and the ath11k patches for the NSS Wi-Fi path |
| `ppe-flow-offload` | openwrt/main plus the PPE flowtable, tc and switchdev offload ([openwrt/openwrt#24806](https://github.com/openwrt/openwrt/pull/24806)). No NSS |
| `nss-edma-rework` | Archived vendor NSS stack |

The `nss-firmware` package comes from the `edma-nss` branch of
[nss-packages](https://github.com/JuliusBairaktaris/nss-packages). The
[Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)
publishes the images.

## The vendor NSS stack (archived)

The earlier stack ran Qualcomm's `qca-nss-drv`, ECM and the NSS qdiscs on the
same upstream drivers. It is no longer built or updated. Its last `edma-nss`
images stay on the releases page, and its sources are the
`archive/nss-edma-rework-final` tag of openwrt-ppe-nss and the
`archive/edma-nss-final` tag of nss-packages. Pages marked *Archived* below
describe that stack.

## Pages

- [[PPE and NSS Wi-Fi Offload]]: what the default images offload, how to
  upgrade, and how to check it.
- [[Hardware Support]]: boards, image groups, port numbering.
- Archived, vendor stack: [[NSS Offload Explained]], [[Architecture]],
  [[Runtime Operation]], [[SQM and Shaping]], [[Firmware and Source Pins]],
  [[Limitations and Roadmap]], [[Development and Testing]],
  [[Diagnosing a Wedged Port]].
