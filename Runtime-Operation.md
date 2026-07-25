# Runtime Operation

Bringing the NSS data plane up, running ECM and SQM on it, and not locking
yourself out of a remote device. The constraints here follow from the firmware
behaviors in [[Architecture]] — chiefly that the firmware takes over all wired
RX when it boots.

## Nothing autoloads

Loading `qca-nss-drv` boots the firmware, and the firmware takes over all wired
RX (see [[Architecture]]). Any port not armed in the glue beforehand is RX-dead
until reboot. So, in this stack:

- No NSS kernel module is autoloaded — `AUTOLOAD` is stripped from every
  package.
- Arming is not in the boot critical path. The `nss` service (START=19) makes the
  data-path decision before netifd and arms the plane; if arming fails it falls
  back to the plain host stack and carries on, so a boot is survivable either
  way, and the rest of the plane is layered on afterwards by `nss-up`. Opt out of
  auto-arming durably with
  `uci set nss.general.enabled='0'`. (`qca-nss-drv`'s own init script only sets
  IRQ affinity/RPS; the ECM and SQM scripts refuse to load their modules unless
  `qca_nss_drv` is already loaded.)
- Because the NSS probe is deferred, the boot-time `qca-nss-drv` service runs
  before the NSS interrupts and `dev.nss` sysctls exist and configures
  nothing — `nss-up` re-runs it once the firmware is armed. See *CPU
  spreading* below.
- With ath11k NSS offload built in, `qca-nss-drv` **is** loaded at every boot
  (ath11k.ko and mac80211.ko carry hard symbol references). Its platform probe
  returns `-EPROBE_DEFER` until the glue is armed (`nss_dp_probe_gate()`), so
  the firmware does not boot. Loading the module stack is inert; **arming** is
  the trigger. The glue records the deferred NSS core devices and re-attaches
  them when `fw_mask` first goes non-zero, so the firmware boots synchronously
  inside the arming write.

This is enforced because of a real incident: an image once shipped with the ECM
init enabled at boot, ECM's dependencies pulled in `qca-nss-drv`, the firmware
booted unarmed, and all wired RX was dead from boot (recovery was over Wi-Fi,
which the firmware does not touch). Modern OpenWrt enables init scripts by their
`START` line, so do not rely on tricks like an extra space in the shebang — the
ECM init here has no boot start at all.

Every boot comes up on the stock host-only stack before the `nss` service arms
NSS, so a **reboot is always a safe way back to a working router**; disable the
service (`uci set nss.general.enabled='0'`) to stay there durably. That is the
universal recovery path.

## Bring-up

In production this is done by `/usr/sbin/nss-up` (run at boot by the `nss`
procd service; opt out with `uci set nss.general.enabled='0'`); the
steps below are what it does, in order. `nss-up`, `nss-status`, the `nss`
service and the QoS marking CLI/UI ship in the openwrt fork's `nss-tools` /
`nssqos` / `luci-app-nss*` packages, so any build of the fork can select
them (`nss-tools` pulls the complete NSS runtime package set). Order matters — deviations cost RX.
Once up, `nss-status` (or LuCI **Status → NSS Offload**) reports plane health:
firmware heartbeat, attached ports, ECM acceleration counts, shaper state.

```sh
# 1. Glue first. It is also a dependency of qca-nss-drv (so it may already be
#    loaded), but it must be ARMED before the firmware boots.
modprobe qca-ppe-nss

# 2. Arm the physical ports: a bitmask of PPE port indexes. On a typical 4-port
#    IPQ807x board, ports 2..5 -> 0x3c. This boots the firmware synchronously
#    (on Wi-Fi-offload images qca-nss-drv is already loaded and probe-deferred,
#    so this write alone boots it).
echo 0x3c > /sys/kernel/debug/qca-ppe-nss/fw_mask
modprobe qca-nss-drv         # no-op if already loaded via the ath11k dep

# 3. Optional: hardware bridge offload. After the firmware is up, before ECM,
#    so the firmware bridge interface exists when ECM classifies bridged flows.
#    On load it joins the existing bridge's wired members.
modprobe qca-nss-bridge-mgr

# 4. Optional: multicast snooping. Before ECM, so the ECM multicast classifier
#    binds qca-mcs's IGMP/MLD hooks. ECM is built with ECM_MULTICAST_ENABLE=y,
#    so qca-mcs is a hard dependency of ecm.ko.
modprobe qca-mcs

# 5. Optional: ECM connection offload.
sysctl -w net.netfilter.nf_conntrack_events=1
modprobe ecm front_end_selection=1
echo 1 > /sys/kernel/debug/ecm/ecm_classifier_default/accel_delay_pkts

# 6. Optional: PPPoE offload manager. It only manages sessions created AFTER it
#    loads — bounce the WAN afterwards.
modprobe qca-nss-pppoe
ifup wan

# 7. Optional: flush stale state so existing flows re-take the fast path.
echo 1 > /sys/kernel/debug/ecm/ecm_db/defunct_all
echo f > /proc/net/nf_conntrack

# 8. Optional: SQM (see [[SQM and Shaping]]). The sqm-scripts hotplug skips its
#    interface while NSS is down, so restart it explicitly.
/etc/init.d/sqm restart
```

## CPU spreading

Firmware-to-host processing is spread across all four cores; without this,
every packet the firmware hands the host serializes on core 0:

- The `qca-nss-drv` service pins the four per-core N2H queue interrupts to
  their cores and enables firmware RPS (`dev.nss.rps.enable=1`), which hashes
  flows across the queues. `nss-up` re-runs the service after arming because
  at boot it fires before the deferred probe has created the interrupts.
- Firmware RPS still lands host-terminated flows on queue 0 (core 0), so
  `net.core.rps_default_mask=e` (`/etc/sysctl.d/12-nss-networking.conf`) fans
  the receive softirq work out to cores 1-3. The kernel applies it at rx-queue
  creation and the sysctl service runs before netifd, so every delivery netdev
  created afterwards — the bridges, `pppoe-wan`, the IGS `ifb-*` devices — gets
  the mask and keeps it across recreation, with nothing to re-apply.
  The Wi-Fi VAPs are the exception, and deliberately so: OpenWrt's own
  `packet_steering` service owns `rps_cpus` for netdevs that have a `device`
  symlink and no `lower_*` — on ipq807x the Wi-Fi VAPs and the EDMA conduit
  netdev — and re-runs on every `interface.*` event. We set
  `network.globals.packet_steering='0'` (from the `nss-tools` uci-default, and
  `qca-nss-ecm`'s init forces it again on every start) to keep its
  NAPI-placement heuristics out of an offloaded datapath, and in that mode it
  writes `0` to those queues. No core-0 bottleneck on Wi-Fi receive has ever
  been measured in this state, so there is nothing to reclaim; anything that
  writes a VAP `rps_cpus` is erased again within a second.
- The firmware's N2H delivery queue defaults to 256 packets, which drops
  line-rate bursts aimed at the router itself (visible as
  `n2h_rx_queue[0]_drops`); the pbuf service raises it to 2048, the maximum
  the firmware accepts.

Interface netdevs are allocated with one transmit queue per CPU on NSS
builds: the offload data path bypasses the mac80211 TXQs, so with mac80211's
single default queue all concurrent senders serialize on one transmit-queue
lock (~1 Gbit/s ceiling for locally sourced Wi-Fi transmit). The kernel
flow-hashes traffic across the queues, preserving per-flow ordering.

## ath11k Wi-Fi offload

ath11k's NSS setup runs during the radio probe and hard-fails if the firmware
is not up — so the radio must bind *after* the data plane is armed. The `nss`
service does exactly that, once, before netifd: arm the plane, apply the pbuf
tuning, then load ath11k with `nss_offload` already set. The radios bind a
single time, directly onto their data path, and the WCSS remoteproc boots
exactly once per boot. ath11k has no module autoload in this tree; the `nss`
service owns Wi-Fi bring-up on both the offloaded and the host path. The
manual equivalent (an image without `nss-tools`), after arming the plane by
hand:

```sh
modprobe ath11k
echo 1 > /sys/module/ath11k/parameters/nss_offload
/etc/init.d/qca-nss-pbuf start  # n2h pool tuning before the radios bind
modprobe ath11k_ahb
```

`qca-nss-pbuf` (shipped with kmod-ath11k) applies the per-memory-profile n2h
buffer-pool sysctls — on a 512 MB board expect a one-time ~35 MB pool growth
when offload comes up, flat afterwards. If the radios fail to register with
offload enabled, `nss-up` falls back on its own: `nss_offload=0`, one
unbind/bind re-probe, and Wi-Fi returns in host mode (the recovery path).

## ECM notes

- `front_end_selection=1` selects the NSS front end explicitly.
- `accel_delay_pkts=1` accelerates flows after the first packet; the default
  waits longer and skews short-flow benchmarks.
- Acceleration shows in `/sys/kernel/debug/ecm/.../accelerated_count` and,
  decisively, in CPU load — an accelerated bulk flow leaves the CPU ~99 % idle.
- Stopping ECM (`ecm_state stop` / `rmmod`) returns flows to the software path,
  repeatably at runtime.
- PPPoE sessions established before `qca-nss-pppoe` loaded are not managed;
  always bounce the WAN after loading the manager.
- PPPoE-over-VLAN offloads without any VLAN manager (the tag is embedded in
  ECM's unicast rule; verified at line rate on a tagged PPPoE WAN).

## VLAN

Most VLAN configurations offload with **nothing extra to enable**:

- **PPPoE-over-VLAN WAN** (a `pppoe-wan` riding a tagged interface, e.g. the
  common ISP `VID 7`) — the tag lives in ECM's unicast rule, offloaded at line
  rate. This is the typical case and needs no VLAN manager.
- **Kernel VLAN-filtering bridges** (`bridge vlan add dev ... vid ...`) — handled
  by `qca_ppe`'s own DSA VLAN ops, including inter-VLAN routing between a
  bridge's VLANs. See [[Limitations and Roadmap]].
- **Plain untagged DSA ports** — always offloaded.

### Standalone tagged-VLAN interfaces (the VLAN manager)

A tagged netdev created directly on a port and given its **own IP** — a routed
VLAN uplink or a management VLAN, e.g.

```sh
ip link add link wan name wan.10 type vlan id 10
# DHCP or a static address on wan.10
```

needs the **NSS VLAN manager** (`kmod-qca-nss-drv-vlan-mgr`). Without it, with the
plane armed, the firmware delivers the inbound half of such a flow untagged on
the parent interface and the VLAN netdev never sees it (the software stack has
no such problem — this is offload-only). The manager registers the VLAN as a
firmware interface and programs the matching PPE VLAN translation so the tag is
preserved end to end.

It is **opt-in and experimental**, shipped in the OpenWrt tree but not loaded by
default (the home reference image does not select it at all — its WAN is
PPPoE-over-VLAN, covered above). To enable it in a build that includes the
package:

```sh
uci set nss.general.vlan_mgr='1'   # nss-up modprobes qca-nss-vlan after bridge-mgr
uci commit nss
```

Constraints: single 802.1Q tag on a plain DSA port only — QinQ / 802.1ad and
bonded underlays are refused at creation.

> **Do not enable the manager on a router whose WAN is PPPoE-over-VLAN.** It
> registers *every* tagged netdev, and bringing a PPPoE session's VLAN underlay
> (e.g. `wan.7`) under it black-holes the WAN — that path already offloads
> without the manager (see above) and must not be routed through it. The manager
> is for standalone routed/management VLANs on boards that have no
> PPPoE-over-VLAN uplink.

## Teardown

- `rmmod qca-nss-drv` with attached ports works (a stock-driver
  double-unregister panic is fixed by feed patch 0101) and the glue restores
  host-side state, but **wired RX does not come back**: the firmware's QID2RID
  takeover persists. Reboot to restore. (A cosmetic stock-driver `regulator_put`
  refcount WARN appears in devres teardown at rmmod; harmless, not ours.)
- There is deliberately no "stop the firmware" path; the supported way down is a
  reboot.

## Health checks

| Surface | Signal |
|---|---|
| `/sys/kernel/debug/qca-ppe-nss/status` | per-port attach state; `tx_busy` and `rx_unexpected` should stay 0 |
| `/sys/kernel/debug/qca-nss-drv/stats/n2h` | `n2h_rx_pkts` climbing = firmware path alive |
| `/sys/kernel/debug/qca-nss-drv/stats/wifili` | `tx_sent_count`/`rx_deliverd` climb with Wi-Fi traffic |
| `dmesg` at drv load | firmware version banner (e.g. `NSS.FW.12.5-210-HK.R`) |

## Diagnostics

Deeper tools for when the health checks are not enough. Everything here is
shipped in the image and inert until invoked.

### nss-status

`nss-status` is the one-shot health report: plane state, firmware version and
heartbeat, per-port glue counters, ECM acceleration counts, module presence,
shaper state. `-j` emits JSON (what the LuCI **Status → NSS Offload** page
renders). `-d` appends a diagnostics snapshot: the firmware EDMA
error/pressure counters, the full N2H statistics, ECM connection totals, and
the recent NSS kernel messages — a good single artifact to attach to a bug
report.

### Per-station firmware Wi-Fi counters

With NSS offload the hostapd/mac80211 station statistics only see exception
traffic; the firmware's own per-peer counters are exposed at
`/sys/kernel/debug/ieee80211/phy*/netdev:*/stations/<mac>/nss_stats`:
packet/byte totals, A-MSDU vs unaggregated counts in both directions, OFDMA,
the retry block (including per-MPDU retry counters on the 12.5 firmware),
intra-BSS forwarding and rx MIC/decrypt errors. Aggregation ratio and MPDU
retry rate are the first things to read when a station underperforms.

### Firmware-side EDMA health

`/sys/kernel/debug/qca-nss-drv/stats/edma/err_stats` holds the firmware's view
of the shared EDMA engine: descriptor/buffer allocation failures and
flow-control trip counters, per ring. When throughput sags with no host-side
errors, this is the first place to look.

### Per-worker-thread firmware load

```sh
sysctl -w dev.nss.project.wt_stats=1
```

enables per-worker-thread firmware statistics under
`/sys/kernel/debug/qca-nss-drv/stats/project/` — finer-grained than the
`cpu_load_ubi` average (which only reports Core 0) when chasing an unevenly
loaded core.

### edma-dump

`edma-dump` reads the EDMA engine's registers directly (busybox `devmem`):
global configuration, the QID2RID queue→ring delivery table, the ring
cross-maps, and per-ring control plus producer/consumer indices for all four
ring types, labeled with which ring the host owns. This is how the
host/firmware ring partition ([[Architecture]]) is inspected on live hardware.

```sh
edma-dump              # full dump
edma-dump general      # global registers + QID2RID table
edma-dump rxdesc 15    # one ring
```

### Packet mirroring (firmware path)

The mirror client copies packets from a firmware interface into a host netdev,
so firmware-path traffic — which tcpdump on the port never sees once flows are
offloaded — becomes capturable:

```sh
modprobe qca-nss-mirror
CFG=/proc/sys/dev/nss/mirror/config
echo create > $CFG                                              # creates mirror.0
echo "set_nexthop mirrordev=mirror.0 mirror_next_hop=eth_rx" > $CFG
echo "ingress_pmc_enable devname=lan1 mirrordev=mirror.0" > $CFG
echo "enable mirrordev=mirror.0" > $CFG
tcpdump -i mirror.0
# when done:
echo "ingress_pmc_disable devname=lan1" > $CFG
echo "disable mirrordev=mirror.0" > $CFG
echo "destroy mirrordev=mirror.0" > $CFG
```

Order matters: `ingress_pmc_enable` is refused while the mirror device is
enabled (the kernel log shows *mirror interface is in open state*) — arm the
port redirect first, then `enable`.

The full command set (`create`, `configure`, `enable`/`disable`,
`set_nexthop`/`reset_nexthop`, `ingress_pmc_enable`/`ingress_pmc_disable`,
`display`, `destroy`) is printed to the kernel log on an invalid write.

**Warning:** `ingress_pmc_enable` redirects that port's firmware ingress into
the mirror device. With the mirror's nexthop wrong or unset, the port's
ingress traffic disappears until mirroring is disabled
(`ingress_pmc_disable`) — or, failing that, a reboot. Always `set_nexthop`
before enabling, and treat this as a lab tool, not something to leave running.

### nssinfo

`nssinfo` is a live top-style viewer of per-subsystem firmware statistics over
the vendor netlink channel:

```sh
modprobe qca-nss-netlink
nssinfo               # all subsystems
nssinfo -c 0          # core 0 only (-c 1 for core 1)
```

### Firmware coredump (crash forensics)

When the NSS firmware crashes, the driver directs the cores to dump their
state to memory and then panics the host (`NSS FW coredump: bringing system
down`), so the event is captured by the ramoops/pstore console log — that is
the intended forensics path on a device without serial. The
`dev.nss.general.coredump` sysctl tunes this: any value other than `0`/`1`
makes a firmware crash dump *without* panicking the host (the NSS plane is
still dead at that point — reboot). Triggering a dump manually by writing `1`
requires a driver built with firmware debug support, which this build does not
enable. Either way this is disruptive by design; expect a reboot afterwards.

## Remote-device safety checklist

Distilled from operating a device with no serial console:

1. Keep an out-of-band path the NSS stack cannot touch — host-stack Wi-Fi is
   ideal. Test it before experimenting.
2. Never enable any NSS-related init at boot; a reboot must always produce a
   clean host-only system.
3. For risky experiments, run them detached with a dead-man's switch — a script
   that reboots unless a "keep" file appears within N minutes
   (`sleep 1500; [ -f /tmp/keep ] || reboot -f`). `reboot -f` works even with
   networking gone.
4. `ssh` liveness is **not** a hang detector here: a firmware boot with unarmed
   ports kills networking while the SoC is healthy. Synced logs to flash plus
   pstore are the truth (see [[Development and Testing]]).
5. `sysupgrade -n` regenerates host keys; expect the ssh fingerprint to change.
