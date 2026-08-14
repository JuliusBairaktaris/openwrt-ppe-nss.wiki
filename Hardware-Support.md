# Hardware Support

## Target

`qualcommax/ipq807x` on kernel 6.18. The integration is SoC-family-wide:
everything rides on the upstream `qca_edma`/`qca_ppe` drivers from PR #22381,
which cover the whole subtarget.

## Device tree

`ipq8074-nss.dtsi` describes the two UBI32 NSS cores (clocks, resets,
interrupts, firmware reserved-memory handles, h2n/n2h queue config) and is
included by **every one of the 39 device trees** in `qualcommax/ipq807x`. A
kernel patch renames the upstream `nss` reserved-memory region to the label the
dtsi references; the region itself is in the SoC `.dtsi`, so it is there on
every board.

Adding a board to the target is therefore two lines away from NSS support: the
`#include "ipq8074-nss.dtsi"` in its device tree, and its entry in the ath11k
memory-profile list below if it has less than 1 GB. Nothing else in the stack
is per-device — the port set is derived from the live DSA topology at runtime.

Boards that never load the NSS packages are unaffected: nothing binds to these
nodes until `qca-nss-drv` loads, and the EDMA data path is untouched while the
firmware is not booted. `ramoops` (pstore crash console) is target-wide, with a
`pstore-archive` init script that preserves crash logs across reboots.

## Memory profiles

Two profiles scale with board RAM, and both are compile-time and image-wide:
the NSS profile sizes the firmware's buffer pools, the ath11k one its peer and
ring limits. One image therefore targets one pairing (see
[[Firmware and Source Pins]]), which is why the prebuilt images come in one
build per RAM class:

| Board RAM | NSS profile | ath11k profile | Note |
|---|---|---|---|
| 1 GB (AX9000, RAX120v2, …) | `NSS_MEM_PROFILE_HIGH` | `ATH11K_MEM_PROFILE_1G` | both are the defaults |
| 512 MB (AX3600, RM2-6, CAX1800, MF269, AX6, WPQ873, MX4200 v1) | `NSS_MEM_PROFILE_MEDIUM` | `ATH11K_MEM_PROFILE_512M` | **both must be selected explicitly** in a multi-device build |
| 256 MB (WAX218) | `NSS_MEM_PROFILE_LOW` | `ATH11K_MEM_PROFILE_256M` | not hardware-tested |

`kmod-ath11k` carries a per-board list that forces the ath11k profile when the
Wi-Fi offload is on, but it keys off the single-profile choice symbol, which a
multi-device build never sets. It therefore covers a build of one device and not
an image set built for many, where both profiles are whatever the config says.

## Port and interface numbering (IPQ807x)

One number means three things, and this identity is load-bearing for the whole
stack:

> **PPE port index == DSA out-of-band tag port == NSS physical interface number**

- NSS physical interfaces: 1..6 (`START_IFNUM = 1`).
- CPU port is PPE port 0 (the DSA conduit).
- Example, AX3600: `wan` = port 2, `lan1` = 3, `lan2` = 4, `lan3` = 5 → glue
  arm mask `0x3c`.
- NSS preheader: 32 bytes.

Physical jack labels on some devices do **not** match netdev names. Trust the
bridge FDB and carrier state (`/sys/class/net/br-lan/brif/*/port_no`,
`brctl showmacs`), not the case printing, when mapping cables to ports.

## Validation status

| Device | Status |
|---|---|
| Xiaomi AX3600 (IPQ8071A, 512 MB) | Fully validated: firmware path on all 4 ports, ECM NAT/PPPoE at line rate, NSS SQM, hardware bridge offload, wifili Wi-Fi offload (both radios), production soaks |
| Other IPQ807x-family boards | DT nodes present, same drivers and port model, prebuilt image published; not yet hardware-tested — reports welcome |

A report against the [prebuilt image](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder/releases/latest)
for the board is what turns the second row into the first: it is the same tree,
the same package set and a known config, so the only unknown left is the
hardware.

Wi-Fi (ath11k) boots in **host mode** on all devices; the NSS **wifili** offload
(both radios on the NSS data path) is moved on at runtime by `nss-up` —
validated on the AX3600. See [[Runtime Operation]] for bring-up and
[[Limitations and Roadmap]] for the bounds.
