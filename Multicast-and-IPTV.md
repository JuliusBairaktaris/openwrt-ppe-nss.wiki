# Multicast and IPTV

**Within a bridge**, the PPE forwards multicast and the bridge's IGMP/MLD
snooping programs it. No setting needed.

**Routed multicast** (IPTV from the WAN) needs a daemon such as
`igmpproxy`, which is not in the images. Add it with the
[image picker](https://ppenss.github.io/) or build it in. With the Wi-Fi
offload on, streams whose outputs are Wi-Fi or switch ports run on the NSS
cores, PPPoE and VLAN WANs included.

**Multicast to Wi-Fi** is converted to unicast per member station by the
NSS firmware on access point interfaces.

```sh
cat /sys/kernel/debug/*.nss/mcast     # offloaded streams
cat /sys/kernel/debug/*.nss/wifi_me   # multicast-to-unicast members
```
