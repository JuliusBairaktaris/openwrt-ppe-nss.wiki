# Development and Testing

> [!NOTE]
> **Archived.** This page describes the retired vendor NSS stack (`edma-nss` images, tag `archive/nss-edma-rework-final`). The default images are described in [[PPE and NSS Wi-Fi Offload]].

Building, testing without a serial console, and checking that offload works.

## Building

The [Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)
wires the feed in and builds every image group. Its README has the local
build steps; `devices/common/config` plus one `devices/<group>/config` is a
complete `.config`.

By hand, add the feed to `feeds.conf`:

```
src-git nss https://github.com/JuliusBairaktaris/nss-packages.git;edma-nss
# or a local checkout on branch edma-nss:
#   src-link nss /path/to/nss-packages
```

Minimum NSS config on top of an ipq807x or ipq60xx build:

```
CONFIG_PACKAGE_kmod-qca-nss-drv=y
CONFIG_PACKAGE_kmod-qca-nss-ecm=y
CONFIG_PACKAGE_kmod-qca-nss-drv-pppoe=y     # PPPoE offload
CONFIG_PACKAGE_kmod-qca-nss-drv-qdisc=y     # NSS qdiscs for SQM
CONFIG_PACKAGE_kmod-qca-nss-drv-igs=y
CONFIG_PACKAGE_sqm-scripts-nss=y
CONFIG_PACKAGE_nss-tools=y                  # nss service, nss-up, nss-status
CONFIG_NSS_FIRMWARE_VERSION_12_5=y
CONFIG_NSS_MEM_PROFILE_MEDIUM=y             # 512 MB boards and ipq60xx
```

`nss-firmware` follows `kmod-qca-nss-drv`. OpenWrt main sets
`CONFIG_KERNEL_WERROR`, which reaches external modules; the NSS packages
build with `-Wno-error`.

The branches are rebased regularly. Update with `git fetch` and
`git reset --hard origin/nss-edma-rework`, and remove `feeds/nss` and
`package/feeds/nss` before `./scripts/feeds update -a`, because
`feeds update` fails quietly on a rewritten feed branch.

## Build pitfalls

- Kernel patch 0969 adds a bitfield to `struct sk_buff`. After changing it, or
  anything else in the skbuff layout, wipe the target `build_dir` and
  `staging_dir`. Incremental builds link kmods against the old layout.
- Generate patches with git or quilt and check them by applying
  (`make package/X/prepare`, `quilt push`). Do not edit hunks by hand.
- On WSL2, a Windows PATH breaks `find -execdir` in the kernel build. Build
  with `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`,
  on ext4, never on `/mnt/c`.
- `DISTRIB_REVISION` is the git HEAD at build time. An image built with
  uncommitted changes reports the old revision.

## Testing without a serial console

Every image boots with working EDMA networking, and NSS can be disabled from
uci. Techniques:

- pstore/ramoops is the crash console. The device tree reserves a ramoops
  region with a console buffer; `pstore-archive` copies `/sys/fs/pstore` to
  flash on every boot. Read it after any unexpected reboot.
- Run risky tests detached, logs synced to flash, ending in a reboot unless
  cancelled: `(experiment; sleep 1500; [ -f /tmp/keep ] || reboot -f) &`.
- A dead ssh session does not mean the SoC hung. A firmware boot with unarmed
  ports stops wired RX on a healthy SoC. Synced logs and pstore tell the two
  apart.
- Many clients drop ICMP. Test reachability with ARP:
  `ip neigh flush dev X; ping -c1 <ip>; ip neigh show <ip>` (REACHABLE or
  STALE).
- `tcpdump` filters on `pppoe-wan` match nothing. Capture on the physical port
  or the ifb.
- sysupgrade's final reboot can hang after `remoteproc: stopped q6v5_wcss`.
  The flash succeeded; a power cycle boots the new image.
- `/root` is kept by sysupgrade only if listed in `/etc/sysupgrade.conf`.

## Debug surfaces

| Surface | Shows |
|---|---|
| `/sys/kernel/debug/qca-ppe-nss/status` | per-port state, `tx_redirect_pkts`, `rx_fw_pkts`, `tx_busy`, `rx_unexpected` |
| `/sys/kernel/debug/qca-nss-drv/stats/n2h` | firmware-to-host counters (`n2h_rx_pkts` climbing: firmware path alive) |
| `/sys/kernel/debug/ecm/` | per-flow acceleration state, `defunct_all`, front-end stats |
| `tc -s qdisc show dev <wan>` and the ifb | `nsstbl` overlimits: the firmware shaper is in control |
| `/sys/fs/pstore` and its archive | crash console of the previous boot |
| `dmesg` | firmware version banner |

## Checking that offload works

Compare counters before and after ~25 s of sustained traffic that is known to
cross the router (confirm the WAN counters move with it):

- `pppoe_rx_bytes`, or the WAN port's firmware counters, rise by the
  transferred volume.
- `n2h_n2h_data_byts` (firmware to host) rises by under 0.1 % of that.
- The glue's `tx_redirect_pkts`/`rx_fw_pkts` stay nearly flat for the flow.
- Host CPU stays idle: `/proc/stat` idle close to 100 % of the window times
  the core count, softirq near zero.
- `ecm_nss_ipv{4,6}/accelerated_count` is non-zero, with
  `pending_accel_count` and `pending_decel_count` at 0.

The large numbers in `ecm/stats/ecm_v{4,6}_exception_stats`
(`local_packets_ignored`, `bcast_packet_ignored`, `not_ip_pppoe_packet`,
`*_tcp_not_estab`, fragments) are traffic that cannot be accelerated. They
are expected.

Make sure nothing else is forwarding: no nft flowtable
(`nft list ruleset | grep -i flowtable`),
`firewall.@defaults[0].flow_offloading{,_hw}` unset, and
`ethtool -k <conduit>` showing `hw-tc-offload: off`.

Bridged LAN-to-LAN traffic between two wired ports is offloaded when the
ingress port's `rx_fw_pkts` stays flat under load. If it climbs once per
frame, the host is bridging. A flood ping between two hosts on different ports
shows the difference, and RTT drops when the PPE bridges.

PPE registers (VSI and L3_VP tables, FDB) can be read with busybox `devmem`,
which needs `CONFIG_KERNEL_DEVMEM=y`. It maps `/dev/mem` with `mmap`; a plain
`read()` such as `dd if=/dev/mem` returns nothing for register space. The VSI
table is at `PPE_L2_BASE + 0x1800 + vsi * 0x10` (`0x3a061800` on IPQ807x).
The port-to-VSI map is the `+4` word of `PPE_L3_VP_PORT_TBL(port)` (bits 14:10
VSI, bit 9 valid); bridged ports read back the shared bridge VSI.

## Acceptance tests

Re-run the relevant ones after a significant change:

1. Firmware boot: armed ports, `n2h_rx_pkts` climbing, two clean boots in a
   row, pstore empty.
2. Data plane: 100 attach/detach cycles per port under traffic with none
   stuck; `rmmod` with attached ports; no duplicate delivery.
3. All ports: every port on the firmware path at once, including a PPPoE over
   VLAN WAN, RX checked per port; 15-minute soak; memory flat.
4. ECM: accelerated bulk flow at line rate with the CPU idle; stopping ECM
   returns flows to the host path; Wi-Fi clients unaffected.
5. SQM: shaping at a tight rate, RTT under load at the production rate,
   `sqm stop` clean, reboot with SQM enabled safe.
6. Soak: hours of real traffic, then `tx_busy=0`, `rx_unexpected=0`, memory
   flat, pstore empty.
