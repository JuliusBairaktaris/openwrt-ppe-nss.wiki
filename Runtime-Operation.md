# Runtime Operation

> [!NOTE]
> **Archived.** This page describes the retired vendor NSS stack (`edma-nss` images, tag `archive/nss-edma-rework-final`). The default images are described in [[PPE and NSS Wi-Fi Offload]].

Bringing the NSS data plane up, running ECM, SQM and Wi-Fi on it, and the
diagnostics shipped in the image. The constraints follow from
[[Architecture]]: once the firmware boots, it takes over all wired RX.

## Boot model

- No NSS kernel module autoloads; `AUTOLOAD` is removed from every package.
- The `nss` service (START=19, before netifd) arms the plane: glue, then
  `fw_mask`, which boots the firmware, then the pbuf tuning, then ath11k with
  `nss_offload=1`. If `nss.general.enabled=0`, or arming fails, it loads
  ath11k in host mode and the router runs on the plain host stack.
- The service then starts `/usr/sbin/nss-up`, which adds bridge-mgr, qca-mcs,
  ECM, PPPoE and SQM once netifd has built the topology. Output goes to the
  system log (`logread -e nss`).
- With ath11k offload built in, `qca-nss-drv` loads at every boot through
  symbol dependencies. Its probe returns `-EPROBE_DEFER` until a port is armed
  (`nss_dp_probe_gate()`), so loading it does not boot the firmware. The first
  non-zero `fw_mask` write re-attaches the deferred core devices and boots the
  firmware synchronously.
- The ECM and SQM scripts refuse to load their modules unless `qca_nss_drv` is
  loaded. The ECM init script has no boot start.

To keep the router on the host stack, which survives sysupgrade:

```sh
uci set nss.general.enabled='0'; uci commit nss; reboot
```

`nss-up`, `nss-status`, the `nss` service and the QoS marking tools ship in
the openwrt fork's `nss-tools`, `nssqos` and `luci-app-nss*` packages.
`nss-tools` depends on the full NSS runtime package set.

## Manual bring-up

What the `nss` service and `nss-up` do, in order. The order matters.

```sh
# 1. Glue. It must be armed before the firmware boots.
modprobe qca-ppe-nss

# 2. Arm every wired port (or write a PPE port bitmask, e.g. 0x3c on the
#    AX3600). This boots the firmware.
echo all > /sys/kernel/debug/qca-ppe-nss/fw_mask
modprobe qca-nss-drv         # no-op if already loaded

# 3. Bridge offload, before ECM. Joins the existing bridge members on load.
modprobe qca-nss-bridge-mgr

# 4. Multicast snooping, before ECM. ECM is built with ECM_MULTICAST_ENABLE=y,
#    so ecm.ko depends on qca-mcs.
modprobe qca-mcs

# 5. ECM.
sysctl -w net.netfilter.nf_conntrack_events=1
modprobe ecm front_end_selection=1
echo 1 > /sys/kernel/debug/ecm/ecm_classifier_default/accel_delay_pkts

# 6. PPPoE manager. It manages only sessions created after it loads.
modprobe qca-nss-pppoe
ifup wan

# 7. Flush existing flows so they take the fast path.
echo 1 > /sys/kernel/debug/ecm/ecm_db/defunct_all
echo f > /proc/net/nf_conntrack

# 8. SQM (see [[SQM and Shaping]]).
/etc/init.d/sqm restart
```

Wi-Fi without `nss-tools`, after arming:

```sh
modprobe ath11k
echo 1 > /sys/module/ath11k/parameters/nss_offload
/etc/init.d/qca-nss-pbuf start  # n2h pool tuning before the radios bind
modprobe ath11k_ahb
```

## Wi-Fi

ath11k's NSS setup runs in the radio probe and fails if the firmware is not
up, so the radios bind after arming, once per boot. ath11k has no module
autoload in this tree; the `nss` service loads it on both paths.

`qca-nss-pbuf` (shipped with kmod-ath11k) sets the n2h buffer-pool sysctls
for the memory profile. On a 512 MB board expect a one-time ~35 MB pool
growth when offload comes up. If no radio registers with offload enabled,
`nss-up` sets `nss_offload=0` and re-probes the radio once, so Wi-Fi comes
back in host mode. Changing `nss_offload` needs a radio re-probe.

On NSS builds mac80211 allocates one transmit queue per CPU for each
interface. The offload path bypasses the mac80211 TXQs, and with a single
queue all senders serialize on one lock (~1 Gbit/s ceiling for locally
sourced Wi-Fi TX).

## CPU spreading

- The `qca-nss-drv` service pins the per-core N2H interrupts and enables
  firmware RPS (`dev.nss.rps.enable=1`). At boot it runs before the deferred
  probe has created the interrupts, so `nss-up` runs it again after arming.
- `net.core.rps_default_mask=e` (`/etc/sysctl.d/12-nss-networking.conf`)
  spreads receive softirq work to cores 1-3 on every netdev created after the
  sysctl service runs: bridges, `pppoe-wan`, the IGS `ifb-*` devices.
- `network.globals.packet_steering='0'` (set by the `nss-tools` uci-default,
  and again by the `qca-nss-ecm` init). In that mode OpenWrt's packet-steering
  service writes `rps_cpus=0` on the Wi-Fi VAPs and the EDMA conduit. On a
  Wi-Fi to wired flow, two runs each: 749 and 800 Mbit/s with packet steering
  off, 619 and 626 Mbit/s with its default, which also produced
  `n2h_rx_queue` drops.
- `net.core.netdev_max_backlog=4096`.
- The firmware's N2H delivery queue defaults to 256 packets and drops
  line-rate bursts to the router itself (`n2h_rx_queue[0]_drops`).
  `qca-nss-pbuf` raises it to 2048.

## ECM

- `accel_delay_pkts=1` accelerates a flow after its first packet.
- Acceleration shows in `/sys/kernel/debug/ecm/ecm_nss_ipv{4,6}/accelerated_count`
  and in CPU load: an accelerated bulk flow leaves the CPU ~99 % idle.
- Stopping ECM (`ecm_state stop` or `rmmod`) returns flows to the host path.
- After loading `qca-nss-pppoe`, bounce the WAN.

## VLAN

These offload with nothing extra:

- PPPoE over a tagged WAN (e.g. VID 7). The tag is in ECM's unicast rule.
- VLAN-filtering bridges (`bridge vlan add ...`), through `qca_ppe`'s DSA VLAN
  ops, including routing between the bridge's VLANs.
- Untagged DSA ports.

A tagged netdev on a port with its own IP (a routed or management VLAN):

```sh
ip link add link wan name wan.10 type vlan id 10
```

needs the NSS VLAN manager (`kmod-qca-nss-drv-vlan-mgr`). Without it the
firmware delivers that VLAN's inbound traffic untagged on the parent port.
The manager registers the VLAN with the firmware and programs the PPE VLAN
translation. It is opt-in and experimental, and not in the default images:

```sh
uci set nss.general.vlan_mgr='1'; uci commit nss   # nss-up loads qca-nss-vlan
```

It supports a single 802.1Q tag on a plain DSA port. QinQ and bonded
underlays are refused.

Do not enable it on a router whose WAN is PPPoE over VLAN. It registers every
tagged netdev, and taking over the PPPoE underlay (e.g. `wan.7`) breaks the
WAN.

## Teardown

`rmmod qca-nss-drv` detaches cleanly: the NSS cores are held in reset,
`qca_edma` restores its host-only EDMA baseline, and wired networking
continues on the host path. Loading the driver again does not re-arm the
firmware; a reboot is needed (see [[Limitations and Roadmap]]). The `nss`
service has no stop action.

## Health checks

| Surface | Signal |
|---|---|
| `nss-status` | plane state, firmware version and heartbeat, ports, ECM counts, shaper |
| `/sys/kernel/debug/qca-ppe-nss/status` | per-port state; `tx_busy` and `rx_unexpected` stay 0 |
| `/sys/kernel/debug/qca-nss-drv/stats/n2h` | `n2h_rx_pkts` climbing: firmware path alive |
| `/sys/kernel/debug/qca-nss-drv/stats/wifili` | `tx_sent_count`/`rx_deliverd` climb with Wi-Fi traffic |
| `dmesg` | firmware version banner, e.g. `NSS.FW.12.5-210-HK.R` |

## Diagnostics

All shipped in the image and inactive until run.

### nss-status

One-shot health report. `-j` prints JSON (used by LuCI **Status → NSS
Offload**). `-l2` prints the per-port datapath table used in
[[Diagnosing a Wedged Port]]. `-d` adds firmware EDMA error counters, full
N2H statistics, ECM totals and recent NSS kernel messages; attach it to bug
reports.

### nss-wedge-watch and nss-ppe-diff

`nss-wedge-watch` samples the per-port counters and, when a link-up port
stops transmitting while the host still feeds it, writes a capture to
`/root/auto-recovery/` (kept across sysupgrade). `nss-wedge-watch -1` takes
one capture now. `nss-up` saves a PPE register baseline with
`nss-ppe-diff save`, which the capture diffs against.

### Per-station Wi-Fi counters

With offload, hostapd and mac80211 station statistics see only exception
traffic. The firmware's per-peer counters are in
`/sys/kernel/debug/ieee80211/phy*/netdev:*/stations/<mac>/nss_stats`:
packets and bytes, A-MSDU and unaggregated counts, OFDMA, retries (per-MPDU
on 12.5), intra-BSS forwarding, MIC and decrypt errors.

### Firmware EDMA counters

`/sys/kernel/debug/qca-nss-drv/stats/edma/err_stats`: descriptor and buffer
allocation failures and flow-control counters per ring, as the firmware sees
them.

### Per-thread firmware load

```sh
sysctl -w dev.nss.project.wt_stats=1
```

Statistics appear under `/sys/kernel/debug/qca-nss-drv/stats/project/`. The
`cpu_load_ubi` average reports core 0 only.

### edma-dump

Reads EDMA registers with busybox `devmem`: global configuration, the QID2RID
table, ring maps, and per-ring control and indices, marked by owner.

```sh
edma-dump              # everything
edma-dump general      # globals + QID2RID
edma-dump rxdesc 15    # one ring
```

### Packet mirroring

Offloaded traffic does not reach `tcpdump` on the port. The mirror client
copies firmware-path packets into a host netdev:

```sh
modprobe qca-nss-mirror
CFG=/proc/sys/dev/nss/mirror/config
echo create > $CFG                                              # mirror.0
echo "set_nexthop mirrordev=mirror.0 mirror_next_hop=eth_rx" > $CFG
echo "ingress_pmc_enable devname=lan1 mirrordev=mirror.0" > $CFG
echo "enable mirrordev=mirror.0" > $CFG
tcpdump -i mirror.0
# when done:
echo "ingress_pmc_disable devname=lan1" > $CFG
echo "disable mirrordev=mirror.0" > $CFG
echo "destroy mirrordev=mirror.0" > $CFG
```

`ingress_pmc_enable` is refused while the mirror device is enabled, so run it
before `enable`. An invalid write prints the full command set to the kernel
log. With no or a wrong nexthop, the port's ingress traffic disappears until
`ingress_pmc_disable` or a reboot. Use it for testing only.

### nssinfo

Live per-subsystem firmware statistics over netlink:

```sh
modprobe qca-nss-netlink
nssinfo               # all subsystems
nssinfo -c 0          # core 0 only
```

### Firmware crash dump

On a firmware crash the driver has the cores dump their state and panics the
host (`NSS FW coredump: bringing system down`), so the event lands in the
ramoops/pstore log. `dev.nss.general.coredump` set to a value other than 0 or
1 dumps without the panic; the NSS plane is still dead and needs a reboot.
Writing `1` to trigger a dump needs firmware debug support, which this build
does not enable.

## Working on a remote router

1. Keep a path the NSS stack cannot affect, such as host-mode Wi-Fi, and test
   it first.
2. Run risky tests detached with a timer that reboots unless cancelled:
   `sleep 1500; [ -f /tmp/keep ] || reboot -f`. `reboot -f` works with
   networking down.
3. A lost ssh session does not mean the SoC hung: a firmware boot with unarmed
   ports stops wired RX on a healthy SoC. Read logs synced to flash and pstore
   (see [[Development and Testing]]).
4. `sysupgrade -n` regenerates the ssh host keys.
