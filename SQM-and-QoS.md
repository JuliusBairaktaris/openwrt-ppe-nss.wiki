# SQM and QoS

A software qdisc never sees a flow the PPE has offloaded. To shape those
flows, the shaping has to happen in the switch. Two packages do that:

- `sqm-scripts` with the `hw_ppe.qos` script sets the rates.
- `ppe-qos` sets which hardware queue a flow uses.

Both are in the images, with their LuCI pages (Network → SQM QoS and
Network → PPE QoS).

## hw_ppe.qos

`hw_ppe.qos` comes from a
[fork of sqm-scripts](https://github.com/JuliusBairaktaris/sqm-scripts);
upstream sqm-scripts has no hardware backend.

- **Upload** is a `tbf` on the WAN port. `qca_ppe` programs it into the
  port's hardware token bucket.
- **Download** is shaped where it leaves the switch. A `flower` rule on the
  WAN port marks every routed frame that arrives for the router. The mark
  selects a reserved band of queues on each LAN port, and an `mqprio` class
  limits that band to the download rate. Traffic between two LAN ports is
  never marked and runs at line rate.
- **The CPU port** gets the same download band, shaped through the
  `cpu_port_rate` devlink parameter. That covers Wi-Fi clients and flows
  the PPE flow table does not hold.

The queue depth is 50 ms of the shaped rate by default
(`eshaper_queue_dur_us`). Small packets and marked flows use higher
priority queues and pass the bulk queue.

### Setting it up

1. Measure your line rate without SQM.
2. In Network → SQM QoS, create a queue on the **physical WAN port**
   (`wan`), not on `pppoe-wan` or a VLAN device. The switch only knows the
   port.
3. Set download and upload to about 90 to 95 % of the measured rates, in
   kbit/s.
4. Choose `hw_ppe.qos` as the queue setup script and enable it.

The Xiaomi AX3600 image ships a disabled `sqm.wan` template with this
script. On other boards, create the section yourself.

The filter and the `mqprio` are installed hardware-only. If the driver
refuses them, SQM fails with an error in `logread` instead of falling back
to the CPU.

### What it does not shape

- Traffic between a LAN port and a Wi-Fi client of the router crosses the
  CPU port unmarked and is not shaped.
- The LAN-side bands and the CPU port band each carry the full download
  rate. A download split across both at once can exceed the rate while
  the split lasts.

## ppe-qos

`ppe-qos` (`/etc/config/ppe-qos`, Network → PPE QoS) picks the egress queue
for a flow. It works on offloaded flows too, because the switch applies
it:

1. A **rule** marks a flow with a DSCP value. Rules match protocol,
   addresses and ports; the switch cannot match a domain name.
2. A **DSCP map** turns the DSCP value into an internal priority, applied
   with `dcb app` on every switch port.
3. The priority picks the band. Priorities 0 to 3 use the bulk band, 4 to 7
   the second band and 8 to 11 the third. Each band is served strictly
   before the one below.

Frames up to `small_pkt_len` bytes (default 1000) take `small_pkt_prio`
(default 5) whatever their marking. This covers ACKs, DNS, VoIP and game
traffic without rules.

Only the DNS rule is enabled by default. The config file has disabled
examples for games, video calls and VoIP; enable the ones you need. The
classifier has 512 entries shared by all ports, and each rule costs four
or more entries per port. `logread -e ppe-qos` shows how many filters were
installed.

A DSCP mark also reaches Wi-Fi: mac80211 maps it to a Wi-Fi access
category.
