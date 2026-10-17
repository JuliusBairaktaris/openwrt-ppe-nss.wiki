# Reporting Bugs

Report bugs in the
[issue tracker](https://github.com/JuliusBairaktaris/openwrt-ppe-nss/issues).
Ask questions in the
[forum thread](https://forum.openwrt.org/t/qualcommax-nss-build/148529).

## Before you report

1. Reproduce it on the latest prebuilt image for your board. A self-built
   image carries a config nobody else has.
2. Find out which part is at fault. Try once with each of these off, one
   at a time, and note the result:
   - the Wi-Fi offload:
     `uci set nss-wifi.general.offload='0'; uci commit nss-wifi; reboot`
   - hardware flow offloading: Network → Firewall, or
     `uci set firewall.@defaults[0].flow_offloading_hw='0'; uci commit firewall; /etc/init.d/firewall restart`
   - SQM, if you use it.
3. If it still happens with all of them off, try the official OpenWrt
   image for your board. A bug that also happens there belongs to
   [OpenWrt](https://github.com/openwrt/openwrt/issues).

## What to include

- The board, and the release tag or the commit you built.
- What happens, and numbered steps that make it happen.
- Which of the settings above make it go away.
- The output of these commands, run over ssh on the affected router:

```sh
ubus call system board
uci show nss-wifi
logread
dmesg
mount -t debugfs none /sys/kernel/debug 2>/dev/null
cat /sys/module/ath11k/parameters/nss_offload
cat /sys/kernel/debug/*.nss/boot
grep -c HW_OFFLOAD /proc/net/nf_conntrack
cat /sys/kernel/debug/*.ppe/offload
nft list flowtable inet fw4 ft
```

<!-- ppe-help: replace the command list above once the ppe-help tool lands on ppe-nss -->

- The network config: `uci export network; uci export wireless;
  uci export firewall`, and `uci export sqm` if SQM is on. Remove every
  password, PPPoE credential and public IP address before you paste.
- For a self-built image, the output of `./scripts/diffconfig.sh`.

## Crashes and reboots

If the router crashed or rebooted by itself, the crash log is the most
important part. On IPQ807x the kernel console is kept across the reboot and
copied to `/root/pstore/<date>-<boot id>/` on the next boot. Attach the
whole newest `console-ramoops-*` file from there, not a short excerpt.

`logread` lives in RAM and is lost on a reboot. For a bug that ends in a
reboot, also set up remote logging in System → System → Logging.
