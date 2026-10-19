# Wi-Fi Offload

`kmod-nss-wifi-drv` boots the NSS firmware and hands it the ath11k data
path of the radios inside the SoC. It is on by default.

Offloaded:

- routed flows with a Wi-Fi end (needs hardware flow offloading);
- bridged TCP/UDP between a Wi-Fi station and a wired port;
- routed multicast and multicast-to-unicast, see [[Multicast and IPTV]];
- routed flows over a raw-IP cellular modem (`qmi_wwan`).

Not offloaded: NAT66 to or from Wi-Fi, bridged Wi-Fi connections whose
wired side is VLAN-tagged, and PCIe radios (QCN9074, ath10k).

## Off and on

The data path is chosen once per boot:

```sh
uci set nss-wifi.general.offload='0'; uci commit nss-wifi; reboot   # off
uci set nss-wifi.general.offload='1'; uci commit nss-wifi; reboot   # on
```

During the first two minutes after boot `offload` reads `0`. That is the
hang guard: if a bring-up hangs the board, the next boot stays on the host
path until you turn it on again.

## Checking it

```sh
logread -e nss-wifi
mount -t debugfs none /sys/kernel/debug 2>/dev/null
cat /sys/module/ath11k/parameters/nss_offload   # 1 = radios on the NSS path
cat /sys/kernel/debug/*.nss/boot                # 1 = NSS core running
cat /sys/kernel/debug/*.nss/flows               # flows in the firmware
```

## Mesh (802.11s)

Mesh needs NSS firmware 11.4, which the images carry next to 12.5:

```sh
uci set nss-wifi.general.firmware='11.4'; uci commit nss-wifi; reboot
```

11.4 is a closed firmware line; bugs in it may never be fixed.
