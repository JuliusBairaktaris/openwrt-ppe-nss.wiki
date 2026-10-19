# Reporting Bugs

Bugs go to the
[issue tracker](https://github.com/JuliusBairaktaris/openwrt-ppe-nss/issues),
questions to the
[forum thread](https://forum.openwrt.org/t/qualcommax-nss-build/148529).

## Before you report

1. Use the latest image from [ppenss.github.io](https://ppenss.github.io/).
2. Try with each of these off, one at a time: the Wi-Fi offload
   (`nss-wifi.general.offload='0'`, reboot), hardware flow offloading, SQM.
3. Still there with all off? Try official OpenWrt. If it happens there
   too, report it to [OpenWrt](https://github.com/openwrt/openwrt/issues).

## What to include

- Board, release tag, steps to reproduce, and which setting makes it go
  away.
- The output of:

```sh
ubus call system board
uci show nss-wifi
logread; dmesg
mount -t debugfs none /sys/kernel/debug 2>/dev/null
cat /sys/module/ath11k/parameters/nss_offload /sys/kernel/debug/*.nss/boot
grep -c HW_OFFLOAD /proc/net/nf_conntrack
cat /sys/kernel/debug/*.ppe/offload
```

<!-- ppe-help: replace the command list above once the ppe-help tool lands on ppe-nss -->

- `for c in network wireless firewall sqm; do uci export $c; done`, with passwords,
  PPPoE credentials and public IPs removed.

After a crash or spontaneous reboot on IPQ807x, attach the newest
`console-ramoops-*` file from `/root/pstore/`.
