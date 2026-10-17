# Installing and Upgrading

## Which release

Images are on the
[Qualcommax_NSS_Builder releases](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder/releases)
page. Each release has one sysupgrade image per board.

| Release | Use it for |
|---|---|
| `ppe-nss-*` | The default. NSS firmware 12.5 (`NSS.FW.12.5-210-HK.R` on IPQ807x, `NSS.FW.12.5-210-CP.R` on IPQ60xx). |
| `ppe-nss-mesh-*` | 802.11s mesh. The same images on NSS firmware 11.4.0.5, the last line that accepts a mesh interface. |
| `ppe-offload-test` | One prerelease, replaced in place. OpenWrt main with the PPE offload and no NSS. For testing the wired offload alone. |
| `edma-nss-*` | The archived vendor NSS stack. No longer built. |

The two newest `ppe-nss` and `ppe-nss-mesh` releases are kept. Each
release lists the source commit it was built from. The
`config-<group>.buildinfo` asset holds the full build configuration.

## First install

There is no factory image. The router must already run OpenWrt. Install
stock OpenWrt first from its [device page](https://openwrt.org/toh/start).

Download `openwrt-qualcommax-<subtarget>-<board>-squashfs-sysupgrade.bin`
and flash it in LuCI (System → Backup / Flash Firmware) or over ssh:

```sh
sysupgrade -n /tmp/openwrt-qualcommax-ipq807x-xiaomi_ax3600-squashfs-sysupgrade.bin
```

`-n` discards the old settings. After a fresh install:

- Wi-Fi is off and has no key, as in stock OpenWrt. Connect by cable, set
  an SSID and key under Network → Wireless, and enable the radios.
- The image uses OpenSSH instead of Dropbear, and LuCI redirects to HTTPS.
- Hardware flow offloading is turned on (Network → Firewall).
- The NSS Wi-Fi offload is on.

## Upgrading between ppe-nss releases

A sysupgrade that keeps settings works. Settings you changed stay as they
are; the first-boot defaults only fill in options that were never set.

## Coming from the edma-nss images

A sysupgrade that keeps settings works. The image does not convert the old
configuration; the manual steps are on [[Migrating from edma-nss]].
