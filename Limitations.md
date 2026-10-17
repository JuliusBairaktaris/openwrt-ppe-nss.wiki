# Limitations

## Not offloaded

These work, but the host CPU carries them:

- IPv6 flows with address translation (NAT66) to or from Wi-Fi.
- Bridged Wi-Fi connections whose wired side leaves with a VLAN tag.
- Radios on PCIe: QCN9074 on `ath11k_pci`, and ath10k radios such as the
  QCA9984 and QCA9887.
- Traffic between a LAN port and a Wi-Fi client is not shaped by
  `hw_ppe.qos`.
- Routed multicast with an output the NSS firmware does not own.

## Not tested

- Every board except the Xiaomi AX3600. The maintainer has no other
  board, and no IPQ60xx board at all.
- The NSS Wi-Fi offload on IPQ60xx radios.
- Multi-WAN setups such as `mwan3` together with the Wi-Fi offload. If
  Wi-Fi clients break with `mwan3`, turn the Wi-Fi offload off and report
  it.
- The cellular modem offload on boards other than the Arcadyan AW1000.

## By design

- The Wi-Fi data path is chosen once per boot. Changing
  `nss-wifi.general.offload` needs a reboot.
- 802.11s mesh needs the 11.4 firmware (`nss-wifi.general.firmware=11.4`). That
  firmware line is closed: a bug inside it may never be fixed.
- `hw_ppe.qos` shapes on the physical WAN port only. The switch does not
  know PPPoE or VLAN devices.
- The images use their own kernel. Kernel modules from the official
  OpenWrt feeds do not load; install them from the release's own feed
  (`apk add kmod-<name>`), which is removed with the release.
- There is no factory image. Install stock OpenWrt first.
- `nss-status`, the NSS Offload page and the NSS QoS marking of the old
  edma-nss images are gone. See [[Wired Offload]], [[Wi-Fi Offload]] and
  [[SQM and QoS]] for what replaces them.
