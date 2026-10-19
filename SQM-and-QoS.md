# SQM and QoS

A software qdisc never sees a flow in the PPE, so shaping happens in the
switch.

## hw_ppe.qos

1. Measure the line rate without SQM.
2. In Network → SQM QoS, add a queue on the physical **`wan`** port, not on
   `pppoe-wan` or a VLAN device.
3. Set download and upload to 90–95 % of the measured rates.
4. Choose `hw_ppe.qos` and enable it.

Upload is a hardware `tbf` on the WAN port. Download is shaped on the LAN
ports and the CPU port. Traffic between two LAN ports is not shaped, and
neither is traffic between a LAN port and a Wi-Fi client.

If the driver refuses the setup, SQM fails with an error in `logread`; it
does not fall back to the CPU.

## PPE QoS

Network → PPE QoS (`/etc/config/ppe-qos`) picks the hardware queue of a
flow by DSCP, offloaded flows included. Rules match protocol, addresses
and ports. Small packets (up to 1000 bytes) are prioritized without rules.
Only the DNS rule is on by default; the config has disabled examples for
games, calls and VoIP.
