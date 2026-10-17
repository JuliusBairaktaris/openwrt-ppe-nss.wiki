# Hardware Support

## SoCs

| SoC family | Subtarget | NSS cores | NSS firmware (default) | Mesh firmware |
|---|---|---|---|---|
| IPQ807x (IPQ8070, IPQ8071, IPQ8072, IPQ8074) | `qualcommax/ipq807x` | 2 | `NSS.FW.12.5-210-HK.R` | 11.4.0.5 |
| IPQ60xx (IPQ6000, IPQ6010, IPQ6018) | `qualcommax/ipq60xx` | 1 | `NSS.FW.12.5-210-CP.R` | 11.4.0.5 |

The wired offload in the PPE needs no firmware. The NSS firmware is only
used for the Wi-Fi path.

## Prebuilt boards

The [releases](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder/releases)
carry 41 IPQ807x and 24 IPQ60xx boards. Boards are built in groups by
subtarget and RAM, because the ath11k memory profile is fixed at build time
for the whole image.

| Group | RAM | Boards |
|---|---|---|
| `xiaomi_ax3600` | 512 MB | Xiaomi AX3600 (adds its wireless defaults and an SQM template) |
| `ipq807x-1g` | 1 GB+ | Aliyun AP8220, Arcadyan AW1000, Asus RT-AX89X, Buffalo WXR-5950AX12, Dynalink DL-WRX36, Edgecore EAP102, Linksys HomeWRK, Linksys MX4200 v2, Linksys MX4300, Linksys MX5300, Linksys MX8500, Netgear RAX120v2, Netgear RBR750, Netgear RBR850, Netgear RBS750, Netgear RBS850, Netgear SXR80, Netgear SXS80, Netgear WAX620, Netgear WAX630, prpl Haze, QNAP 301w, Spectrum SAX1V1K, TCL LINKHUB HH500V, TP-Link Deco X80-5G, TP-Link EAP620 HD v1, TP-Link EAP660 HD v1, Xiaomi AX9000, Yuncore AX880, Zbtlink ZBT-Z800AX, Zyxel NBG7815, Zyxel NWA110AX, Zyxel NWA210AX |
| `ipq807x-512m` | 512 MB | CMCC RM2-6, Compex WPQ873, Edimax CAX1800, Linksys MX4200 v1, Redmi AX6, ZTE MF269 |
| `ipq807x-256m` | 256 MB | Netgear WAX218 |
| `ipq60xx-1g` | 1 GB+ | Cambium Networks XE3-4, JDCloud RE-CS-02, JDCloud RE-CS-07, Link NN6000 v1, Link NN6000 v2, TP-Link EAP620 HD v2, TP-Link EAP620 HD v3, TP-Link EAP623-Outdoor HD v1 |
| `ipq60xx-512m` | 512 MB | 8devices Mango DVK, Alfa Network AP120C-AX, GL.iNet GL-AX1800 (Flint), GL.iNet GL-AXT1800 (Slate AX), JDCloud RE-SS-01, Linksys MR7350, Linksys MR7500, Netgear RBR350, Netgear RBS350, Netgear WAX214, Netgear WAX610, Netgear WAX610Y, Qihoo 360V6, TP-Link EAP610-Outdoor, TP-Link EAP625-Outdoor HD v1, Yuncore FAP650 |

The MikroTik Chateau 5G R17 ax is not built: its device tree has no NSS
node.

## Test status

| Boards | Status |
|---|---|
| Xiaomi AX3600 | The test board. Wired offload, SQM and the NSS Wi-Fi offload on both radios run on it. |
| Other IPQ807x boards | Same SoC, drivers and device tree nodes. Built, not tested by the maintainer. |
| IPQ60xx boards | Built, not tested by the maintainer, who has no IPQ60xx hardware. The NSS Wi-Fi offload is attempted on the IPQ6018 radios but has not run on hardware here. |

Reports from boards other than the AX3600 are welcome, in the
[forum thread](https://forum.openwrt.org/t/qualcommax-nss-build/148529)
or the [issue tracker](https://github.com/JuliusBairaktaris/openwrt-ppe-nss/issues).
See [[Reporting Bugs]].

## Radios

Only the Wi-Fi radios inside the SoC are offloaded to the NSS cores. A
PCIe radio stays on the host path: a QCN9074 on `ath11k_pci`, or an ath10k
radio such as the QCA9984 or QCA9887. Those radios work normally, with
the host CPU carrying their traffic.

## Device tree

`ipq8074-nss.dtsi` describes the two NSS cores of IPQ807x and is included
by every IPQ807x board. `ipq6018-nss.dtsi` describes the single core of
IPQ60xx and is included by every IPQ60xx board except the MikroTik Chateau
5G R17 ax.

NSS core 1 is disabled by default; the offload runs on core 0. Core 1 is
enabled on the Arcadyan AW1000, TCL LINKHUB HH500V and TP-Link Deco
X80-5G, whose WAN is a cellular modem.

To add a board, include the NSS dtsi in its device tree and put it in the
image group that matches its RAM. Nothing else is per board: the port set
is read from the live DSA topology.

On IPQ807x, a ramoops region keeps the kernel console across a crash or
reboot. The `pstore-archive` service copies it to `/root/pstore/` on the
next boot and keeps the newest 20 archives.
