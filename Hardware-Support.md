# Hardware Support

## Targets

`qualcommax/ipq807x` and `qualcommax/ipq60xx` on kernel 6.18, with the
upstream `qca_edma`/`qca_ppe` drivers from PR #22381.

| SoC family | NSS cores | NSS firmware (default) | Mesh firmware |
|---|---|---|---|
| IPQ807x | 2 | `NSS.FW.12.5-210-HK.R` | 11.4.0.5 |
| IPQ60xx (IPQ6000, IPQ6010, IPQ6018) | 1 | `NSS.FW.12.5-210-CP.R` | 11.4.0.5 |

## Prebuilt images

The [Qualcommax_NSS_Builder releases](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder/releases)
carry one sysupgrade image per board, in an `edma-nss` release and an
`edma-nss-mesh` release with the same boards. Boards are grouped by memory
profile, because the profiles are compile-time and image-wide.

| Group | RAM | NSS profile | ath11k profile | Boards |
|---|---|---|---|---|
| `xiaomi_ax3600` | 512 MB | MEDIUM | 512M | Xiaomi AX3600 (adds its wireless defaults and an SQM template) |
| `ipq807x-1g` | 1 GB+ | HIGH | 1G | Aliyun AP8220, Arcadyan AW1000, Asus RT-AX89X, Buffalo WXR-5950AX12, Dynalink DL-WRX36, Edgecore EAP102, Linksys HomeWRK, Linksys MX4200 v2, Linksys MX4300, Linksys MX5300, Linksys MX8500, Netgear RAX120v2, Netgear RBR750, Netgear RBR850, Netgear RBS750, Netgear RBS850, Netgear SXR80, Netgear SXS80, Netgear WAX620, Netgear WAX630, prpl Haze, QNAP 301w, Spectrum SAX1V1K, TCL LINKHUB HH500V, TP-Link Deco X80-5G, TP-Link EAP620 HD v1, TP-Link EAP660 HD v1, Xiaomi AX9000, Yuncore AX880, Zbtlink ZBT-Z800AX, Zyxel NBG7815, Zyxel NWA110AX, Zyxel NWA210AX |
| `ipq807x-512m` | 512 MB | MEDIUM | 512M | CMCC RM2-6, Compex WPQ873, Edimax CAX1800, Linksys MX4200 v1, Redmi AX6, ZTE MF269 |
| `ipq807x-256m` | 256 MB | LOW | 256M | Netgear WAX218 |
| `ipq60xx-1g` | 1 GB+ | MEDIUM | 1G | Cambium Networks XE3-4, JDCloud RE-CS-02, JDCloud RE-CS-07, Link NN6000 v1, Link NN6000 v2, TP-Link EAP620 HD v2, TP-Link EAP620 HD v3, TP-Link EAP623-Outdoor HD v1 |
| `ipq60xx-512m` | 512 MB | MEDIUM | 512M | 8devices Mango DVK, Alfa Network AP120C-AX, GL.iNet GL-AX1800 (Flint), GL.iNet GL-AXT1800 (Slate AX), JDCloud RE-SS-01, Linksys MR7350, Linksys MR7500, Netgear RBR350, Netgear RBS350, Netgear WAX214, Netgear WAX610, Netgear WAX610Y, Qihoo 360V6, TP-Link EAP610-Outdoor, TP-Link EAP625-Outdoor HD v1, Yuncore FAP650 |

That is 41 IPQ807x boards and 24 IPQ60xx boards. The MikroTik Chateau 5G R17
ax is not built: its device tree has no NSS node.

The images are sysupgrade images only. Install stock OpenWrt first, then flash
with `sysupgrade -n` for a first install.

## Validation status

| Boards | Status |
|---|---|
| Xiaomi AX3600 (IPQ8071A, 512 MB) | Validated: firmware path on all ports, ECM NAT/PPPoE, NSS SQM, bridge offload, wifili on both radios, long soaks |
| Other IPQ807x boards | Same SoC, drivers and device tree nodes; image published, not hardware-tested here |
| IPQ60xx boards | New and lightly tested. The maintainer has no IPQ60xx hardware. |

Reports against a prebuilt image are welcome: same tree, same packages, a
known config. Use the
[forum thread](https://forum.openwrt.org/t/qualcommax-nss-build/148529) or
the issue tracker.

## Device tree

`ipq8074-nss.dtsi` describes the two NSS cores (clocks, resets, interrupts,
firmware reserved memory, h2n/n2h queue config) and is included by every
IPQ807x device tree in the target. `ipq6018-nss.dtsi` describes the single
IPQ6018 core and is included by every IPQ60xx board except the MikroTik
Chateau 5G R17 ax. The IPQ6018 node differs from IPQ8074 in two ways: two
uniphys instead of three, and no `rmnet_rx`, so a raw-IP (cellular) WAN is not
offloaded on IPQ60xx. The reserved-memory regions are in the SoC dtsi files
(kernel patch 0135 adds the IPQ6018 one).

To add a board, include the NSS dtsi in its device tree and put it in the
image group that matches its RAM. Nothing else is per-board: the port set is
read from the live DSA topology.

Boards that never load the NSS packages are not affected: nothing binds to
these nodes until `qca-nss-drv` loads. ramoops (pstore crash console) is
enabled target-wide, with a `pstore-archive` init script that keeps crash
logs across reboots.

## Memory profiles

The NSS profile sizes the firmware buffer pools; the ath11k profile sizes peer
and ring limits. Both are compile-time and apply to the whole image.

- `NSS_MEM_PROFILE_HIGH`: 1 GB IPQ807x boards. Default on ipq807x.
- `NSS_MEM_PROFILE_MEDIUM`: 512 MB boards, and all IPQ60xx boards. Default
  on ipq60xx, and the largest profile used there.
- `NSS_MEM_PROFILE_LOW`: 256 MB boards.

In a multi-device build both profiles must be set explicitly. `kmod-ath11k`
has a per-board list that selects the ath11k profile, but it keys off the
single-device choice symbol, which a multi-device build never sets.

## Port and interface numbering

On IPQ807x one number means three things:

> PPE port index == DSA out-of-band tag port == NSS physical interface number

- NSS physical interfaces are 1..6 (`START_IFNUM = 1`). PPE port 0 is the
  CPU port (the DSA conduit).
- AX3600: `wan` = 2, `lan1` = 3, `lan2` = 4, `lan3` = 5, so the arm mask is
  `0x3c`. The `nss` service writes `all` and the glue resolves the ports from
  DSA, so no board needs a mask.
- The NSS preheader is 32 bytes.

Jack labels on some boards do not match the netdev names. Use the bridge FDB
and carrier state (`/sys/class/net/br-lan/brif/*/port_no`, `brctl showmacs`)
to map cables to ports.

Wi-Fi comes up on the wifili offload path at boot when NSS is enabled, and in
host mode otherwise (see [[Runtime Operation]]).
