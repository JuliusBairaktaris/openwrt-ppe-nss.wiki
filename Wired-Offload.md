# Wired Offload

The PPE is the packet engine in the IPQ807x and IPQ60xx switch. OpenWrt's
`qca_ppe` DSA driver programs it through the kernel's standard offload
interfaces. No firmware and no vendor code are involved.

## Routed traffic: the flowtable

Routed IPv4 and IPv6 flows, NAT, PPPoE and 802.1Q VLAN go through the fw4
flowtable with hardware offload. The kernel sets up the first packets of a
connection; once the connection is established, `qca_ppe` writes it into
the PPE flow table and the CPU no longer sees it.

The image turns it on at first boot. In LuCI it is Network → Firewall →
Routing/NAT Offloading → Hardware flow offloading. With uci:

```sh
uci set firewall.@defaults[0].flow_offloading='1'
uci set firewall.@defaults[0].flow_offloading_hw='1'
uci commit firewall
/etc/init.d/firewall restart
```

Covered: IPv4 and IPv6, NAPT, PPPoE (16 sessions), 802.1Q VLAN uplinks and
GRE flows.

The Wi-Fi offload uses the same flowtable. With hardware flow offloading
off, routed Wi-Fi flows are not offloaded either. See [[Wi-Fi Offload]].

## Bridged traffic: switchdev

Bridged switch ports are offloaded through switchdev: the FDB, VLAN
filtering, STP states, bridge port flags (learning, flooding, locked
port and MAB), link aggregation (LAG and active-backup bonds), and IGMP/MLD
snooping. This needs no setting.

## tc, ethtool and devlink

`qca_ppe` also offloads:

- qdiscs: `tbf`, `ets`, `prio`, `mqprio`, `red`, `gred` (used by
  [[SQM and QoS]]);
- `tc flower` and ethtool n-tuple rules into the PPE ACL, with drop,
  police, DSCP rewrite, VLAN, priority and queue actions;
- `matchall` police and port mirroring;
- DCB DSCP and PCP priority maps (`dcb app`);
- devlink resources, shared buffer, drop and control traps, and `ethtool -S`
  counters per port, queue and colour.

The EDMA ethernet driver supports TSO, scatter-gather, checksum offload,
RSS hash, VLAN tag offload, ring resizing (`ethtool -G`) and interrupt
coalescing (`ethtool -C`).

## Checking it

```sh
grep -c HW_OFFLOAD /proc/net/nf_conntrack   # connections in hardware
nft list flowtable inet fw4 ft              # the flowtable and its devices
cat /sys/kernel/debug/*.ppe/flows           # the PPE flow table
cat /sys/kernel/debug/*.ppe/offload         # offloaded, rejected and live flow counts
```

Mount debugfs first if `/sys/kernel/debug` is empty:
`mount -t debugfs none /sys/kernel/debug`.

A connection that shows `[OFFLOAD]` but not `[HW_OFFLOAD]` is in the
software flowtable only. A flow appears in hardware a moment after it is
established, so short connections may never reach it.

## Turning it off

Turn hardware flow offloading off in Network → Firewall, or set
`flow_offloading_hw` to `0` as above. Bridging through switchdev stays
on; that is how the switch works with these drivers.
