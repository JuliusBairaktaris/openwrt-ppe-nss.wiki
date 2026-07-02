# SQM and Shaping

NSS-accelerated traffic shaping: the kernel and iproute2 pieces, the
`nss-edma.qos` SQM script, and the firmware shaping behaviors verified at the
firmware level.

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
