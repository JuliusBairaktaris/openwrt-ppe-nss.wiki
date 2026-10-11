# Diagnosing a Wedged Port

> [!NOTE]
> **Archived.** This page describes the retired vendor NSS stack (`edma-nss` images, tag `archive/nss-edma-rework-final`). The default images are described in [[PPE and NSS Wi-Fi Offload]].

A wedged port passes no traffic while everything looks healthy: the cable is
in, the log shows `Link is Up - 1Gbps/Full`, carrier is `1`, and nothing is
logged when traffic stops. On the WAN, DNS fails, `pppd` repeats
`Timeout waiting for PADO packets`, and a network restart does not help. Any
port can wedge.

## Capture before rebooting

A reboot clears almost every wedge and destroys the evidence. Take the
readings below first; they take under a minute. If you need the connection
back at once, take at least the [snapshot](#snapshot). Every command here is
read-only unless stated otherwise.

## Is it a wedge?

A wedge means the link is up and nothing passes. A down link, a dead PPPoE
session or an ISP outage is not a wedge.

```sh
ip -br link
ethtool <port> | grep -i 'link detected\|speed'
logread | grep -iE 'link is (up|down)'
```

If the link is down, it is a cable, PHY or negotiation problem.

## Snapshot

```sh
{
  date; uptime
  cat /etc/openwrt_release
  ip -br link
  nss-status -l2
  nss-status -d
  nss-wedge-watch -1
  tc -s qdisc show dev <port>
  cat /sys/kernel/debug/qca-ppe-nss/status
  echo "--- port scheduler TDM ---"
  i=0; while [ $i -lt 50 ]; do devmem $((0x3a47a000 + i * 16)) 32; i=$((i + 1)); done
  dmesg | tail -100
  logread | tail -200
} > /tmp/wedge.txt 2>&1
```

The TDM dump is the switch scheduler table. It is set at boot and identifies
the scheduler configuration of the build; include it as is.
`nss-wedge-watch -1` writes a fuller capture to `/root/auto-recovery/`,
including a diff against the PPE register baseline `nss-up` saved at boot.
To catch a wedge that comes back, run `nss-wedge-watch &`: it captures
automatically when a link-up port stops transmitting while the host still
feeds it.

## Reading nss-status -l2

One row per offloaded port:

```
  port   ifn  car  inj  fwl  vsi  vsi_bmp      host->fw  hostbusy  hostdrop     fw->host     wire->fw     fw->wire
  wan    2    1    1    1    5    0x05050505       2001         0         0         1909        35382        19946
```

The host hands frames to the firmware (`host->fw`), the firmware sends them
to the wire (`fw->wire`), and the reverse for receive. The counter that stops
moving names the failed stage.

### 1. Qdisc tree without a leaf: the port sends nothing

The most common cause, and it survives a network restart.

```sh
tc qdisc show dev <port>
```

A healthy tree has a leaf under the root:

```
qdisc nsstbl 1: root ...
qdisc nssprio 2: parent 1: ...
qdisc nsspfifo 100: parent 2:1 ...
qdisc nssfq_codel 10: parent 2:2 ... set_default
```

If only the `nsstbl` root is there, that is the wedge. An NSS qdisc without a
`set_default` leaf sends nothing, including ARP. It happens when SQM setup
fails after installing the root. Recovery:

```sh
tc qdisc del dev <port> root      # traffic resumes at once
/etc/init.d/sqm restart
```

Then check `logread | grep -i sqm` for the setup failure.

### 2. `inj=0`: host traffic dropped before the firmware

During a port transition host frames are dropped, and injection is granted
again when link-up completes. A port at `car=1` stuck at `inj=0` never got the
grant back: everything the router itself sends (ARP, DHCP, DNS, PPPoE
discovery) is dropped, while firmware-forwarded flows keep working.
`inj=0` in the first seconds after boot is normal. Recovery:

```sh
ip link set <port> down; sleep 2; ip link set <port> up
```

### 3. `fwl=0`: the firmware was told the link is down

The host last sent the firmware a link-down for this port, so the firmware
does not transmit on it. A link bounce resends the link state.

### 4. `hostbusy` rising: the firmware stopped draining the host ring

`hostbusy` counts frames the firmware refused. Rising `hostbusy` with flat
`host->fw` means the host-to-firmware ring is full. No host command clears it;
only a reboot is known to work. Capture everything first: this is the least
understood case.

### 5. `hostdrop` rising: nss-drv refused the frames

`qca-nss-drv` dropped the frames before the firmware saw them. `host->fw`
still counts them as sent, so read this column.

### 6. `host->fw` rising, `fw->wire` flat: frames die past the firmware

Check `vsi_bmp` in the same row. Each byte is a port bitmap and it should be
non-zero. An empty `vsi_bmp` means the port dropped out of its own flood
masks, which drops broadcast (ARP, PPPoE discovery) while established unicast
continues.

The MAC counters come from hardware:

```sh
ethtool -S <port> | grep -iE 'tx_(uni|broad|byte)|rx_(uni|broad|byte)'
```

Take two samples a few seconds apart. If MAC TX advances and the peer sees
nothing, the problem is past the MAC (cable, PHY, link partner). If it is
frozen, frames never left the switch.

## Recovery steps

In order, capturing between steps:

1. Bounce the link: `ip link set <port> down; sleep 2; ip link set <port> up`
2. Remove the shaper: `tc qdisc del dev <port> root`
3. Restart SQM: `/etc/init.d/sqm restart`
4. Reboot.

Note which step worked; it separates the causes above.

## Reporting a wedge

1. `/tmp/wedge.txt`, taken before any recovery, and any capture in
   `/root/auto-recovery/`.
2. Which recovery step worked.
3. Whether any port logged `Link is Down` or `Link is Up` in the minute before
   the wedge. "No" is as useful as "yes".
4. The build: tree and commit, or the release name.
5. Uptime, the traffic at the time, `uci get nss.general.enabled`, and
   `uci get sqm.wan.enabled` with the rates.

If you can send only two, send 1 and 3.

## Related

- [[Runtime Operation]]: arming, `nss-status`, `nss-wedge-watch`
- [[SQM and Shaping]]: how the shaper tree is built
- [[Architecture]]: per-port datapath ownership
- [[Limitations and Roadmap]]: known limits
