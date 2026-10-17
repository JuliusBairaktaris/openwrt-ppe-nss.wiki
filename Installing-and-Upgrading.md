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

A sysupgrade that keeps settings works, with these changes:

- The `nss` and `nssqos` configs are no longer read. `nss-status`, the NSS
  Offload page in LuCI and the NSS QoS marking are gone.
- **Turn hardware flow offloading on.** The edma-nss images set
  `flow_offloading` and `flow_offloading_hw` to `0`, because ECM needed the
  flowtable off. The new image turns it on only where the options were
  never set, so a kept config leaves it off. Turn it on in Network →
  Firewall, or:

  ```sh
  uci set firewall.@defaults[0].flow_offloading='1'
  uci set firewall.@defaults[0].flow_offloading_hw='1'
  uci commit firewall
  /etc/init.d/firewall restart
  ```

- SQM: on the Xiaomi AX3600 image, an `sqm.wan` section that used
  `nss-edma.qos` is moved to `hw_ppe.qos` with its rates kept. On other
  boards, set the SQM script to `hw_ppe.qos` in LuCI. See [[SQM and QoS]].
- DSCP rules from `nssqos` are not carried over. Set up queue classifiers
  under Network → PPE QoS.

To go back, flash the last `edma-nss` image from the releases page.
