# Multicast and IPTV

## Inside one bridge

Multicast between switch ports of one bridge is forwarded by the PPE.
IGMP and MLD frames are trapped to the CPU, so the bridge's multicast
snooping sees every report and programs the switch. This needs no
setting beyond OpenWrt's usual bridge options.

## Routed multicast (IPTV from the WAN)

Routed multicast needs a daemon that fills the kernel multicast routing
table (MFC), such as `igmpproxy` or `smcroute`. The kernel options for
IPv4 and IPv6 multicast routing are on in the images, but no daemon is
bundled. Build one in: add `CONFIG_PACKAGE_igmpproxy=y` to the config and
ship your own `/etc/config/igmpproxy`
([builder docs](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder/blob/main/docs/CUSTOMIZE.md#routed-multicast)).

With the Wi-Fi offload on, `nss-wifi-drv` follows the MFC and installs
one firmware rule per stream. A stream is offloaded when every output is
a Wi-Fi interface or a switch port the firmware owns; a bridge output
counts as its member ports. Otherwise the stream stays on the host CPU.
Streams over a PPPoE or VLAN WAN are covered.

`cat /sys/kernel/debug/*.nss/mcast` lists the offloaded streams.

The tree carries a kernel fix for routed IPv4 multicast with GRO: without
it, the kernel dropped about 15 % of an IPTV stream routed by `igmpproxy`.

## Multicast to Wi-Fi stations

Multicast sent to a Wi-Fi group address goes out at the basic rate. A
20 Mbit/s stream sent that way lost about 88 % at the station.

With the Wi-Fi offload on, the NSS firmware converts multicast to unicast
for each member station on access point interfaces. `nss-wifi-drv` builds
the member list from the IGMP and MLD reports the stations send. A member
leaves on a leave message, after the 260 s membership interval, or when it
disconnects.

`cat /sys/kernel/debug/*.nss/wifi_me` lists the members.
