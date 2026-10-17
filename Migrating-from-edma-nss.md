# Migrating from edma-nss

ppe-nss does not convert an old configuration at first boot. A sysupgrade
that keeps settings works; then make these changes by hand. A fresh install
(`sysupgrade -n`) needs none of them.

## Hardware flow offloading

The edma-nss images set `flow_offloading` and `flow_offloading_hw` to `0`
because ECM needed the flowtable off. ppe-nss offloads through the
flowtable, so with a kept config nothing is offloaded and one CPU core runs
at 100% under load. Turn it on in Network → Firewall, or:

```sh
uci set firewall.@defaults[0].flow_offloading='1'
uci set firewall.@defaults[0].flow_offloading_hw='1'
uci commit firewall
/etc/init.d/firewall restart
```

Check: `cat /sys/kernel/debug/*ppe*/offload` shows `offloaded` rising.

## SQM

`nss-edma.qos` and the NSS qdiscs are gone. Set the SQM script of your
`wan` section to `hw_ppe.qos` in Network → SQM QoS, or:

```sh
uci set sqm.wan.script='hw_ppe.qos'
uci set sqm.wan.qdisc='fq_codel'
uci commit sqm
/etc/init.d/sqm restart
```

Set it on the physical WAN port (`wan`), not on `pppoe-wan`. See
[[SQM and QoS]].

## Leftover configs

`/etc/config/nss`, `/etc/config/nssqos` and `/etc/config/ecm` are no longer
read. Delete them so they do not confuse `ppe-help`:

```sh
rm -f /etc/config/nss /etc/config/nssqos /etc/config/ecm
```

DSCP rules from `nssqos` are not carried over; set up queue classifiers
under Network → PPE QoS.

## Mesh (802.11s)

Mesh is forwarded only by NSS firmware 11.4. The images carry 12.5 and 11.4
and boot 12.5; there are no separate mesh images. Coming from an
`edma-nss-mesh` or `ppe-nss-mesh` image, switch once:

```sh
uci set nss-wifi.general.firmware='11.4'
uci commit nss-wifi
reboot
```

## Going back

Flash the last `edma-nss` image from the releases page.
