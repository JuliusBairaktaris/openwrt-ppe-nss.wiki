# Migrating from edma-nss

A sysupgrade that keeps settings works, but nothing is converted. A fresh
install (`sysupgrade -n`) needs none of this.

1. **Hardware flow offloading.** edma-nss turned it off; without it nothing
   is offloaded and one CPU core runs at 100 %. Turn it on in
   Network → Firewall, or:

   ```sh
   uci set firewall.@defaults[0].flow_offloading='1'
   uci set firewall.@defaults[0].flow_offloading_hw='1'
   uci commit firewall; /etc/init.d/firewall restart
   ```

2. **SQM.** Set the script of the `wan` queue to `hw_ppe.qos`, see
   [[SQM and QoS]].
3. **Old configs.** `nss`, `nssqos` and `ecm` are no longer read:
   `rm -f /etc/config/nss /etc/config/nssqos /etc/config/ecm`.
   Recreate DSCP rules under Network → PPE QoS.
4. **Mesh.** There are no separate mesh images; switch the firmware as in
   [[Wi-Fi Offload]].

`nss-status` and the NSS Offload page are gone; see [[Wired Offload]] and
[[Wi-Fi Offload]] for the checks. To go back, flash the last `edma-nss`
image from the builder releases.
