# openwrt-ppe-nss

OpenWrt main with hardware offload for Qualcomm IPQ807x and IPQ60xx routers
(`qualcommax`), on the upstream `qca_edma`/`qca_ppe` drivers and kernel
6.18. No ECM, no NSS qdisc, no vendor NSS host driver.

- The **PPE**, the packet engine in the switch, forwards wired traffic:
  routing, NAT, PPPoE, VLAN, bridging and SQM.
- The **NSS cores** run the Wi-Fi data path of the SoC radios through
  `nss-wifi-drv`.

**Images:** [ppenss.github.io](https://ppenss.github.io/) — find your
router, download, customize, kernel modules and updates.

The Xiaomi AX3600 is the test board. Other boards are built but untested;
reports are welcome.

## Pages

- [[Installing and Upgrading]]
- [[Migrating from edma-nss]]
- [[Wired Offload]]
- [[Wi-Fi Offload]]
- [[SQM and QoS]]
- [[Multicast and IPTV]]
- [[Reporting Bugs]]

Building the images yourself is in the
[builder README](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder#build-it-yourself).
