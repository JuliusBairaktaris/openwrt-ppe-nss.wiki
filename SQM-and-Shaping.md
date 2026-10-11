# SQM and Shaping

> [!NOTE]
> **Archived.** This page describes the retired vendor NSS stack (`edma-nss` images, tag `archive/nss-edma-rework-final`). The default images are described in [[PPE and NSS Wi-Fi Offload]].

Traffic shaping on the NSS firmware: the kernel and iproute2 pieces, the
`nss-edma.qos` SQM script, the DSCP fast lane, and measured behaviour. All of
it works on both the 12.5 and the 11.4 (mesh) firmware with the same script;
the NSS qdisc module selects the statistics format at build time.

## Components

- Kernel patches 0968/0969: uapi `pkt_cls` additions and qdisc support (ifb,
  `sch_api`, `sch_generic`, an `sk_buff` field). 0969 adds a bitfield to
  `struct sk_buff`; after changing it, wipe the target `build_dir` and
  `staging_dir` so every kmod rebuilds.
- `kmod-qca-nss-drv-qdisc` and `kmod-qca-nss-drv-igs`: the NSS qdiscs
  (`nsstbl`, `nssfq_codel`, `nssprio`, `nsspfifo`, ...) and the
  `act_nssmirred` ingress action. Built with `NSS_QDISC_PPE_ENABLE=n`: the
  PPE shaper mode needs `qca-ssdk`. The firmware mode (`accel_mode 0`) is used.
- iproute2 patches: `tc` support for the NSS qdiscs and `nssmirred`.
- `sqm-scripts-nss`: the `nss-edma.qos` script. Flat `nsstbl` (rate) and
  `nssfq_codel` (AQM), egress on the WAN device, ingress through
  `act_nssmirred` into an ifb, optional per-LAN-port upload trees.

## Rules

1. An NSS qdisc tree without a `set_default` leaf drops all egress on the
   device, including ARP. `nss-edma.qos` always sets one.
2. The firmware refuses shaper nodes on `pppoe-wan` (node init times out).
   Shape the physical or ifb interface. SQM configured on the logical `wan`
   lands on the right netdev.
3. The script loads the NSS qdisc modules only if `qca_nss_drv` is loaded, so
   SQM enabled at boot cannot start the firmware on an unarmed system.

## Measured firmware behaviour

- The 12.5 firmware does not ECN-mark from CoDel. It accepts the
  `codel_param.ecn` config and has an `ecn_mark` counter, but with forced
  ECT(0) traffic and ~1150 CoDel drops `ecn_mark` stayed 0. `nss-edma.qos`
  ignores the SQM ECN setting and logs one line.
- Firmware queue buffering is about twice the configured limit. On the MEDIUM
  profile (pbuf pools 9984 + 1736) the script caps the queue limit at 2048
  packets.
- `nssfq_codel` flow hashing is poor on encapsulated WANs: ~27 % new-flow
  ratio over PPPoE/VLAN against ~3 % on plain ethernet, so a sparse flow can
  share a bucket with bulk traffic on WAN egress. The upload IGS trees avoid
  this.
- The IGS node parses frames itself, through PPPoE and VLAN, and classifies
  per connection, including for offloaded traffic. IGS sources must be
  NSS-registered netdevs of the default data-plane type: physical ports work,
  Linux bridges are rejected by the firmware, Wi-Fi vdevs by the host driver.
- Change bridge membership through netifd only. Rewiring a live port with raw
  `ip` or `brctl` can leave stale firmware bridge/VSI state and crash the
  firmware when an IGS redirect is attached to that port.

## Upload flow isolation (per-port IGS)

WAN egress shapes encapsulated frames, where the flow hash cannot see the
inner 5-tuple. `nss-edma.qos` can instead shape upload at LAN-port ingress,
where frames are plain Ethernet/IP:

```
config queue 'wan'
        ...
        option igs_upload 'lan1 lan2 lan3'
```

Each listed port gets an `act_nssmirred` redirect into `ifb-<port>` with
`nsstbl` + `nssfq_codel` at 95 % of the upload rate by default
(`option igs_rate_pct`, 50-100). The IGS trees are then the bottleneck and the
WAN egress queue stays empty. The egress shaper stays as the aggregate limit
and covers Wi-Fi clients and unlisted ports.

On a 300/150 PPPoE line (SQM 295000/142500), upload saturation at
~123 Mbit/s goodput added ~0 ms to a sparse probe (5.8 ms loaded, 6.0 ms
idle). Egress-only shaping added +2.0 ms average and +7.5 ms max. IPv4 and IPv6
behave the same.

Constraints:

- Wired ports only. Wi-Fi upload uses the egress shaper.
- Ports map to IFBs 1:1 and shape independently. Several ports saturating
  upload at once can exceed the line rate and queue at the egress shaper.
- Routed LAN-to-LAN traffic entering a listed port passes its IGS shaper.
  Bridged traffic is switched in the PPE and bypasses IGS.

## DSCP fast lane

Both SQM trees have a strict-priority band ahead of the default codel. It is
on by default; `option fastlane '0'` in the sqm section turns it off.

```mermaid
flowchart LR
    tbl["nsstbl (1:)"] --> prio["nssprio (2:)"]
    prio -->|"2:1"| fast["nsspfifo 100:<br/>fast lane (64 packets)"]
    prio -->|"2:2"| def["nssfq_codel 10:<br/>default (set_default)"]
```

A flow uses the lane when the firewall marks its packets with:

```
ip dscp set <class> meta priority set 100:0
```

`ip dscp set` attaches ECM's DSCP classifier to the connection through the
conntrack DSCP-remark extension. ECM puts the priority into the acceleration
rule: on egress as the flow's `qos_tag` (tc handles are hex, `100:` =
`0x01000000`), on ingress as the IGS QoS tag through an `act_nssmirred`
forward-chain hook. Steering therefore works on accelerated flows. Measured on
12.5-210: a marked accelerated download put 237 k packets through the ingress
lane while netfilter saw 4. Under a saturating unmarked download, TCP connect
times through the lane stayed within 0.4 ms of idle.

### nssqos

`nssqos` renders rules from `/etc/config/nssqos` (name, protocol, addresses,
ports, DSCP class, fast-lane flag) into the `inet nssqos` nftables table, for
both directions and IPv4 and IPv6. `luci-app-nssqos` edits them under
**Network → QoS Marking (NSS)**. With `fastlane auto`, classes CS4 to CS7, EF
and VA use the lane.

- `list domain` matches by DNS name. The router resolves each name every 300 s
  (`nssqos.global.resolve_interval`, minimum 30) and swaps the addresses into
  per-rule nft sets, independent of the DNS server the clients use. A name
  that stops resolving keeps its last addresses. A mark added mid-connection
  applies to the accelerated flow.
- Marked connections carry the class in the ct mark (`dscp | 0x80`,
  qosmate-compatible). **Status → NSS Connections** lists flows with rates
  and DSCP class, including accelerated ones. `nss-status` shows per-lane
  packet counts.
- `wash_ingress` resets inbound DSCP to CS0 (rules still re-mark what they
  match). `wash_egress` sends everything to the ISP as CS0; fast-lane steering
  uses the priority mark, so it is not affected.
- qosmate's per-connection rate heuristics cannot work here: netfilter sees no
  packets of an accelerated flow.

Constraints:

- The lane is strict priority with a 64-packet FIFO and no AQM. Mark sparse
  traffic (games, calls, DNS). A bulk flow in the lane starves the default
  band.
- Host-path ingress packets bypass the IFB firmware tree and are not shaped.
- The per-port upload trees have one band.

## Wi-Fi

With Wi-Fi offload, mac80211 queueing (AQL, fq_codel) is bypassed.

- Clients faster than the WAN shaper (e.g. 2x2 HE160): the queue stays at the
  WAN shapers. Measured 255 Mbit/s download at 6 ms loaded RTT.
- Clients slower than the WAN rate: the queue moves into the Wi-Fi firmware's
  per-station path, which has no AQM, and that station's loaded RTT can reach
  hundreds of ms. An `nssfq_codel` on the VAP's NSS interface installs but
  does not manage this queue. Other stations are not affected while the WAN
  shapers hold. All NSS builds share this.

## PPPoE WAN

The NSS shaper sits on the physical WAN port, below `pppoe-wan`. sqm-scripts'
own `11-sqm` hotplug starts sections that shape the L3 netdev; the
`12-nss-sqm` hotplug from `sqm-scripts-nss` starts sections that shape a
lower device of the WAN. `nss-edma.qos` aborts with
`no IP on wan (proto=pppoe)` while the WAN has no address. `nss-up` waits up
to 60 s for the WAN address and then reports whether `nsstbl` is attached.
Check with `tc qdisc show dev <wan> | grep nsstbl`. Configure exactly one
`queue` section for the WAN, with download and upload rates.

Images ship that section disabled. Set `download`/`upload` to 90-95 % of the
measured line rate and `enabled='1'` (or use LuCI **Network → SQM**).

## Measured configuration

AX3600, 300/150 PPPoE line, SQM 295000/142500 kbit, `nss-edma.qos` with
`igs_upload 'lan1 lan2 lan3'`:

- 270 Mbit/s download goodput through the 295 Mbit/s ingress shaper (the TCP
  goodput ceiling at 295 Mbit/s over PPPoE+VLAN is ~278 Mbit/s).
- Loaded RTT equal to idle: download 5.9 ms avg / 7.1 max, upload 5.6 / 6.6,
  both directions 5.9 / 7.4, idle 6.0 / 6.3. IPv6 the same.
- CPU ~99.9 % idle with ECM acceleration active.
- `nsstbl` overlimits in the tens of thousands while host `fq_codel` saw
  single-digit drops.
- A 50/25 config shaped to 45.2/22.8 Mbit/s.
- `sqm stop` is clean. A reboot with SQM enabled boots safely; the guard logs
  "refusing to load NSS qdisc modules".
