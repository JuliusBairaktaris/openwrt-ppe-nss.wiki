# SQM and Shaping

NSS-accelerated traffic shaping: the kernel and iproute2 pieces, the
`nss-edma.qos` SQM script, and the firmware shaping behaviors verified at the
firmware level.

> **Firmware lines:** everything on this page applies to both the 12.5 and
> the 11.4 (mesh offload) firmware with the same script — the statistics
> wire format difference is handled by the NSS qdisc module at build time.

## Components

- **Kernel patches 0968/0969** (openwrt tree): uapi `pkt_cls` additions and
  qdisc support (ifb, `sch_api`, `sch_generic`, an `sk_buff` field). Note: 0969
  adds a bitfield to `struct sk_buff` — changing that patch requires wiping the
  target `build_dir` and `staging_dir` so every kmod rebuilds against the new
  layout.
- **`kmod-qca-nss-drv-qdisc` / `kmod-qca-nss-drv-igs`** (feed): the NSS qdiscs
  (`nsstbl`, `nssfq_codel`, …) and the `act_nssmirred` ingress action. Built
  with `NSS_QDISC_PPE_ENABLE=n` — the PPE shaper mode needs `qca-ssdk`, which
  this stack does not carry; the firmware accel mode (`accel_mode 0`) used below
  is unaffected.
- **iproute2 patches** (openwrt tree): `tc` parsers for the NSS qdiscs and the
  `nssmirred` action.
- **`sqm-scripts-nss`** (feed): ships one queue-setup script, **`nss-edma.qos`**
  — flat `nsstbl` (rate) → `nssfq_codel` (AQM), egress on the WAN device,
  ingress via `act_nssmirred` into an ifb, and optional per-LAN-port upload
  IGS trees (`option igs_upload`, see below).

## Hard rules

1. **A leaf-less NSS qdisc kills all egress on the device, including ARP.**
   Every NSS qdisc setup must pass `set_default` on a leaf; `nss-edma.qos` does
   this unconditionally.
2. **The firmware refuses shaper nodes on `pppoe-wan`** (node-init timeout;
   non-destructive, but the shaper never comes up). Attach shaping to the
   physical/ifb interfaces. SQM configured on the logical `wan` lands on the
   right netdev by construction.
3. **Boot safety:** the script refuses to modprobe the NSS qdisc modules unless
   `qca_nss_drv` is already loaded, so an SQM config enabled at boot cannot drag
   the firmware up on an unarmed system (which would kill all wired RX; see
   [[Runtime Operation]]). The sqm hotplug retries after the NSS stack is up.

## Verified firmware behaviors

- **The 12.5 firmware does not ECN-mark from CoDel.** The host plumbing exists
  end to end (uapi, `nss_codel.c`, the firmware ACKs the `codel_param.ecn`
  config and exposes an `ecn_mark` stat), but under forced-ECT(0) traffic and
  ~1150 CoDel drops, `ecn_mark` stayed 0. QCA's tc parser rejecting `ecn` for
  CoDel is honest. `nss-edma.qos` ignores the SQM ECN setting with one log line.
- **Queue limit must respect the buffer pools.** Firmware queue buffering is
  roughly 2× the configured limit; on the MEDIUM profile (pbuf pools
  9984 + 1736) the script caps the auto queue limit at 2048 packets.
- **Flow-hash quality degrades on encapsulated WANs.** `nssfq_codel` flow
  dissection over PPPoE/VLAN encapsulation shows a ~27 % new-flow ratio versus
  ~3 % on a plain ethernet port — on the WAN egress qdisc a sparse flow (a
  latency probe) can share a bucket with bulk traffic. The upload IGS trees
  below solve this by shaping upload before encapsulation.
- **The firmware IGS engine classifies per connection.** The IGS node parses
  frames itself (including through PPPoE/VLAN) and looks up the accelerated
  connection entry, so an `act_nssmirred` redirect isolates flows even for
  fully offloaded traffic. IGS sources must be NSS-registered netdevs of the
  default data-plane type: physical ports work, Linux bridges are rejected by
  the firmware (`EMSG`), and Wi-Fi vdevs are rejected by the host driver.
- **Port bridge-membership changes must go through netifd.** Manually rewiring
  a live port around its bridge (raw `ip`/`brctl` while netifd still owns it)
  can leave stale firmware bridge/VSI state on the port datapath and wedge or
  crash the firmware when an IGS redirect is attached to that port.

## Upload flow isolation (per-port IGS)

The WAN egress shaper operates on fully encapsulated frames, where the
firmware's flow hash cannot reliably reach the inner 5-tuple. Instead of
tuning around that, `nss-edma.qos` can shape upload where the frames are still
plain Ethernet/IP — at LAN-port ingress:

```
config queue 'wan'
        ...
        option igs_upload 'lan1 lan2 lan3'
```

Each listed wired port gets an `act_nssmirred` redirect into a dedicated
`ifb-<port>` carrying `nsstbl` + `nssfq_codel` at 93 % of the upload rate, so
the IGS trees stay the effective bottleneck and the (isolation-blind) WAN
egress queue runs empty. The egress shaper remains installed as the aggregate
authority and covers sources without an IGS tree (Wi-Fi clients, unlisted
ports).

Measured on a 300/150 PPPoE line (295000/142500 SQM): upload saturation at
~123 Mbit/s goodput adds **~0 ms** to a sparse probe (5.8 ms avg loaded vs
6.0 ms idle; the egress-only path added +2.0 ms avg / +7.5 ms max), IPv4 and
IPv6 alike, and bidirectional saturation stays at idle RTT.

Constraints, by construction:

- Wired ports only (Wi-Fi vdevs are not valid IGS sources); Wi-Fi upload rides
  the tightly tuned egress codel instead.
- `act_nssmirred` maps ports to IFBs strictly 1:1, so each port shapes
  independently. Simultaneous upload saturation from several IGS'd ports can
  exceed the line rate and queue at the egress shaper until the bursts subside.
- Routed LAN-to-LAN traffic entering a listed port passes that port's IGS
  shaper too; same-subnet bridged traffic is PPE-switched in hardware and
  bypasses IGS entirely.

## DSCP fast lane and QoS marking

Both SQM trees carry a strict-priority band ahead of the default codel
(on by default; `option fastlane '0'` in the sqm section disables it):

```mermaid
flowchart LR
    tbl["nsstbl (1:)"] --> prio["nssprio (2:)"]
    prio -->|"2:1"| fast["nsspfifo 100:<br/>fast lane (64p FIFO)"]
    prio -->|"2:2"| def["nssfq_codel 10:<br/>default (set_default)"]
```

A flow enters the lane per direction when the firewall marks its packets with
both of (one nftables statement pair):

```
ip dscp set <class> meta priority set 100:0
```

The `dscp set` validates the conntrack DSCP-remark extension, which attaches
ECM's DSCP classifier to the connection (any `ip dscp set` counts, including
re-marking to the value the packet already carries). The priority classid is
then carried into the acceleration rule — egress as the flow's `qos_tag`
(the firmware steers by shaper-node match; note tc handles are hex, `100:` =
`0x01000000`), ingress as the 16-bit IGS QoS tag via an `act_nssmirred`
forward-chain hook. **Steering therefore works on fully accelerated flows**,
verified at firmware level on 12.5-210: a marked accelerated download put
237 k packets through the ingress fast lane while netfilter saw 4 slow-path
packets; the egress lane took the ACK stream the same way. Under a saturating
unmarked download, TCP connect times through the fast lane stayed within
0.4 ms of idle (the default band, courtesy of fq_codel + IGS, was idle-flat
too — the lane buys *guaranteed* priority, immune to codel-target excursions
and to the degraded flow hash on encapsulated WAN egress).

Nobody has to write nftables by hand: the **`nssqos`** package renders
`/etc/config/nssqos` rules (name, proto, IPs, ports, DSCP class, fast-lane
flag) into a standalone `inet nssqos` table — both directions of a connection,
IPv4 and IPv6 alike — and **`luci-app-nssqos`** edits the same rules under
*Network → QoS Marking (NSS)*.

Rules can also match destinations **by DNS name** (`list domain`): a
resolver instance re-resolves every name on a timer (default 300 s,
`nssqos.global.resolve_interval`) and atomically swaps the addresses into
per-rule nft sets, so the rule follows the service's address changes with
no reload. Because the router resolves the names itself, this works no
matter which DNS server the clients use — including setups where LAN DNS
is hijacked to a Pi-hole/AdGuard with encrypted upstreams. It is the
practical way to mark a video CDN: per-stream edge hosts
(`edge-NNN.<region>.example-cdn.net`) rotate constantly, but anycast-
fronted zones serve every edge host from the zone's shared front-end
addresses, so a single apex entry covers them all. A name that temporarily
stops resolving keeps its last-known addresses rather than dropping
coverage. Marking on flows whose set entry arrives mid-connection still
takes effect — the firmware re-reads the header contract on accelerated
flows (verified live: a domain-matched saturating download at 263 Mbit/s
was delivered end-to-end with its DSCP class while the host slow path saw
58 of 573 k packets). Per-rule nft counters make hits visible;
`nss-status` reports per-lane packet counts and the active rule count, and
*Status → NSS Connections* is a live per-flow table (rates, totals, DSCP
class) that covers accelerated flows too — ECM syncs their counters back
into conntrack, and marked connections carry their class in the ct mark
(`dscp | 0x80`, qosmate-compatible).

The global section also offers qosmate-style **DSCP washing**:
`wash_ingress` resets untrusted inbound DSCP to CS0 (marking rules still
re-mark what they match), `wash_egress` sends everything to the ISP as CS0 —
fast-lane steering is unaffected by the egress wash because it rides the
internal priority mark, not the wire DSCP (the firmware remarks accelerated
packets to the post-wash value). Not everything from the software-shaper
world ports over, though: per-connection packet-rate heuristics (qosmate's
UDP downgrade / TCP upgrade) are architecturally impossible here — once a
flow is accelerated, netfilter never sees another packet of it, so nothing
host-side can meter it. Conversely, qosmate's ct-mark/ctinfo DSCP-restore
machinery is unnecessary on this stack: the conntrack DSCP-remark extension
plus the firmware already re-mark and steer accelerated packets natively in
both directions.

Constraints, by construction:

- The lane is strict-priority with a small FIFO and no AQM. Mark sparse
  traffic (games, calls, DNS) — a bulk flow marked into the lane starves the
  default band and overruns the 64-packet FIFO.
- Ingress steering covers accelerated packets; host-path ingress leftovers
  bypass the IFB firmware tree entirely (they are never shaped — irrelevant in
  practice since bulk flows accelerate).
- The per-port upload IGS trees stay single-band: their per-flow isolation
  already gives sparse flows idle-equal latency.

## Wi-Fi paths

With NSS Wi-Fi offload the host mac80211 queueing (AQL/fq_codel) is bypassed,
so Wi-Fi queue behavior depends on where the bottleneck sits:

- **Fast clients** (air capacity above the WAN shaper rate — e.g. a 2×2 HE160
  station): the bottleneck queue stays at the WAN shapers, which are per-flow
  isolated. Measured: 255 Mbit/s download goodput at 6 ms loaded RTT, upload
  clean as well — effectively wired-equivalent.
- **Slow clients** (air capacity below the WAN rate — 1×1/legacy/distant
  stations): the queue shifts into the Wi-Fi firmware's per-station path,
  which has no AQM; loaded RTT for that station can reach hundreds of ms.
  An `nssfq_codel` attached to the VAP's NSS interface installs and passes
  traffic but cannot manage this queue (it sits downstream of the shaper
  node). This is an architectural property of the NSS Wi-Fi offload path,
  shared by all NSS builds; other stations' latency is unaffected as long as
  the WAN shapers hold.

## PPPoE-WAN integration

Two things conspire to leave the shaper down at boot on a PPPoE WAN:

1. sqm-scripts' hotplug matches on the **netdev** (`$DEVICE`, e.g.
   `pppoe-wan`), so a uci section keyed `interface='wan'` never fires from
   hotplug alone — bring-up must run `/etc/init.d/sqm restart` explicitly.
2. `nss-edma.qos`'s `check_addr` aborts with `no IP on wan (proto=pppoe)` if the
   WAN has no L3 address yet. A `sqm restart` issued straight after `ifup wan`
   loses this race — PPPoE negotiation (PADI…IPCP, plus DHCPv6-PD) outlasts a
   fixed sleep — and the shaper silently never attaches.

So bring-up **waits for `pppoe-wan` to actually carry an address** before
starting SQM, then retries `sqm restart` until `nsstbl` is attached to the WAN
netdev. Verify with `tc qdisc show dev <wan> | grep nsstbl`. The SQM section
must also be a real per-WAN `queue` section *with download/upload rates* — a
rate-less section attaches qdiscs that shape nothing and adds a spurious second
start at boot. Provision exactly one queue section for the WAN.

Shipped images provision that section as a **disabled template**: a shaper is
only correct at roughly 90-95 % of the rate the line actually delivers, so
there is no safe universal default. Set `download`/`upload` to your measured
rates and `enabled='1'` (or configure it in LuCI → Network → SQM); bring-up
starts SQM automatically from then on.

## Validated configuration and results

AX3600 on a 300/150 PPPoE line, `sqm` rates 295000/142500 kbit, `nss-edma.qos`
with `igs_upload 'lan1 lan2 lan3'`:

- 270 Mbit/s download goodput through the 295 Mbit ingress shaper (goodput can
  never read the nominal line rate through PPPoE+VLAN framing: 295 Mbit gross
  ≈ 278 Mbit TCP goodput ceiling).
- Loaded RTT equals idle RTT in all directions: download saturation
  5.9 ms avg / 7.1 max, upload saturation 5.6/6.6, bidirectional 5.9/7.4,
  versus 6.0/6.3 idle (sparse ICMP probe through the router; IPv6 probe
  equally flat).
- CPU ~99.9 % idle during shaped saturation, ECM acceleration active
  throughout.
- Shaper authority confirmed: `nsstbl` overlimits in the tens of thousands
  while host-side `fq_codel` saw single-digit drops — the firmware shaper is in
  charge, not the host.
- A deliberately tight 50/25 config shaped to 45.2/22.8 Mbit — authority again,
  with the expected overhead margin.
- `sqm stop` tears down cleanly; a reboot with SQM enabled boots safely on the
  host stack (the guard logs "refusing to load NSS qdisc modules" and wired RX
  stays alive).
