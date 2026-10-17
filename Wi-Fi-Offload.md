# Wi-Fi Offload

`kmod-nss-wifi-drv` boots the NSS firmware and hands it the ath11k data
path of the radios inside the SoC. Wi-Fi frames of those radios then pass
through the NSS cores instead of the host CPU. The driver carries only what
the Wi-Fi path needs; the wired ports stay with `qca_edma` and `qca_ppe`.

The offload is on by default.

## What it offloads

- **Routed flows with a Wi-Fi end**, from the fw4 flowtable. This needs
  hardware flow offloading on (see [[Wired Offload]]). Flows with neither a
  Wi-Fi nor a modem end stay in the PPE.
- **Bridged TCP and UDP connections** between a Wi-Fi station and a wired
  port in the same bridge. They are learnt from bridge conntrack once both
  directions have been seen, and removed when the connection ends, after
  30 s without traffic, or when the station moves to another port.
- **Routed multicast** set up by a daemon such as `igmpproxy`, and
  **multicast to Wi-Fi stations as unicast**. See [[Multicast and IPTV]].
- **PPPoE and VLAN** on the WAN side of a routed Wi-Fi flow.

Not offloaded, so carried by the host CPU:

- IPv6 flows with address translation (NAT66) to or from Wi-Fi.
- Bridged Wi-Fi connections whose wired side leaves with a VLAN tag.
- Radios on PCIe (QCN9074, ath10k radios such as the QCA9984).

## Cellular modems

`nss-wifi-drv` also carries routed connections over a cellular modem: a
raw-IP device such as a USB modem on `qmi_wwan`. A connection between the
modem and a switch port or a Wi-Fi station is routed by the NSS firmware.
Unicast, unfragmented TCP and UDP are offloaded; SYN, FIN and RST packets
stay on the host, so conntrack sees every state change. A qdisc on the
modem device, such as SQM, still applies. This runs only when the NSS core
is booted, so it needs `nss-wifi.general.offload` set to `1`.

fw4 does not add a modem's device to its flowtable by itself, so the
package installs a firewall include that adds it after every firewall
load. It does nothing unless hardware flow offloading is on.
`cat /sys/kernel/debug/*.nss/rawip` lists the modem devices and their
counters.

## Turning it off and on

The data path is chosen when the radios probe, once per boot. It cannot be
switched at runtime.

```sh
uci set nss-wifi.general.offload='0'; uci commit nss-wifi; reboot   # off
uci set nss-wifi.general.offload='1'; uci commit nss-wifi; reboot   # on
```

With the offload off, the radios run on the host path, as on stock OpenWrt.

## What happens at boot

The `nss-wifi` service runs before the network comes up:

1. If `nss-wifi.general.offload` is not `1`, or the board has no IPQ8074 or
   IPQ6018 radio, it loads ath11k for the host path and stops.
2. It sets `offload` to `0` and writes it to flash.
3. It loads `nss-wifi-drv`, sets the ath11k `nss_offload` parameter, loads
   `ath11k_ahb`, waits for the radios to hand over their rings, and boots
   the NSS core.
4. Two minutes later it sets `offload` back to `1`.

So `uci get nss-wifi.general.offload` reads `0` for the first two minutes
after every boot. That is expected. If a bring-up hangs the board, the next
boot comes up on the host path and the offload stays off until you turn it
on again.

If the NSS core crashes later, `nss-wifi-drv` restarts it together with the
radios. A core that crashes more than three times in ten minutes stays
down.

## Checking it

```sh
logread -e nss-wifi                          # the bring-up
cat /sys/module/ath11k/parameters/nss_offload  # 1 = radios on the NSS path
cat /sys/kernel/debug/*.nss/boot             # 1 = NSS core running
cat /sys/kernel/debug/*.nss/flows            # flows the NSS firmware holds
cat /sys/kernel/debug/*.nss/fw_ports         # switch ports opened to the firmware
cat /sys/kernel/debug/*.nss/mcast            # offloaded multicast routes
cat /sys/kernel/debug/*.nss/wifi_me          # multicast-to-unicast members
```

Mount debugfs first if `/sys/kernel/debug` is empty:
`mount -t debugfs none /sys/kernel/debug`.

## Driver parameters

Module parameters of `nss-wifi-drv` can be set for the next boot through
uci; the service writes them before the core boots:

```sh
uci add_list nss-wifi.general.param='me=0'; uci commit nss-wifi; reboot
```

`modinfo nss-wifi-drv` lists them. They are for debugging; the defaults
are the tested settings.

## Mesh (802.11s)

Mesh needs NSS firmware 11.4.0.5, the last firmware line that accepts a mesh
interface. The images carry it next to 12.5 and boot 12.5; switch with
`uci set nss-wifi.general.firmware=11.4; uci commit nss-wifi; reboot`.
On 11.4 a mesh
interface is registered with the firmware as a mesh device. The firmware
forwards mesh frames itself, and ath11k mirrors the mesh path table to it.

The 11.4 firmware is an old, closed line: a bug inside it may never be
fixed. Mesh is less tested than the default images.

## IPQ60xx

The IPQ6018 radios use the same ring layout as IPQ8074, so the offload
applies to them, and it is on by default on the IPQ60xx images too. It has
not run on IPQ60xx hardware here. If the Wi-Fi on an IPQ60xx board fails
with the offload on, turn it off as above and report it with the logs from
[[Reporting Bugs]].
