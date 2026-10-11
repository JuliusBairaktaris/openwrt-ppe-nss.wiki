# PPE and NSS Wi-Fi Offload

What the default `ppe-nss` images offload, how to turn each part on, and how
to check it.

## Wired offload: the PPE

The PPE is the packet engine in the IPQ807x and IPQ60xx switch. The upstream
`qca_ppe` driver programs it through the kernel's own offload interfaces:

| Traffic | Interface | Turned on by |
|---|---|---|
| Routed IPv4/IPv6, NAT, PPPoE, 802.1Q VLAN | fw4 flowtable | `flow_offloading_hw`, set on first boot (Network → Firewall) |
| Bridging, multicast snooping | switchdev | always on for bridged switch ports |
| SQM | tc qdisc offload | `hw_ppe.qos` in Network → SQM |
| Queue classes | `ppe-qos` | Network → PPE QoS |

`grep -c HW_OFFLOAD /proc/net/nf_conntrack` counts the flows in the PPE.

`hw_ppe.qos` shapes in the switch, so flows the PPE has offloaded are shaped
too. Set the line rates to about 90-95 % of what the line delivers. The
Xiaomi AX3600 image ships a disabled `sqm.wan` template; on other boards
create the SQM section in LuCI.

Routed multicast (IPTV) needs a multicast routing daemon such as
`igmpproxy`, which the image does not bundle.

## Wi-Fi offload: the NSS cores

`kmod-nss-wifi-drv` boots the NSS firmware and hands it the ath11k data path
of the IPQ807x radios. It then offloads:

- routed flows with a Wi-Fi end, from the same fw4 flowtable;
- bridged TCP and UDP connections between a station and a wired port;
- routed multicast set up by a daemon such as `igmpproxy`, sent to each
  Wi-Fi station as unicast.

The offload is on by default. It is chosen once per boot, before the radios
probe. To turn it off:

```sh
uci set nss-wifi.general.offload='0'; uci commit nss-wifi; reboot
```

The flag is cleared while the offload starts and set again two minutes
later. A boot that hangs during the bring-up therefore comes back on the
host Wi-Fi path, and the offload stays off until it is turned on again.

## Mesh

The `ppe-nss-mesh` images carry NSS firmware 11.4.0.5, the last line that
accepts an 802.11s mesh interface. Mesh is only partly offloaded so far.

## Not offloaded

- IPv6 flows with address translation (NAT66) to or from Wi-Fi.
- Bridged Wi-Fi connections that leave a wired port with a VLAN tag.
- Wi-Fi on IPQ60xx, and PCIe radios on any board: these stay on the host
  path.

## Checking it

```sh
logread -e nss-wifi                   # the Wi-Fi offload bring-up
cat /sys/module/ath11k/parameters/nss_offload
grep -c HW_OFFLOAD /proc/net/nf_conntrack
```

When you report a problem, include the board, the release, `logread -e
nss-wifi` if the Wi-Fi offload was on, and what broke.

## Coming from the edma-nss images

A settings-preserving sysupgrade works. The `nss` and `nssqos` configs are no
longer read. Point an SQM section that used `nss-edma.qos` at `hw_ppe.qos`
(the Xiaomi AX3600 image does this on first boot). DSCP rules from `nssqos`
are not carried over; set up queue classes in Network → PPE QoS.
