# openwrt-nss-edma

Qualcomm **NSS hardware offload** on **OpenWrt main's upstream `qca_edma` /
`qca_ppe` ethernet drivers** for IPQ807x routers — instead of the out-of-tree
`qca-nss-dp` / `qca-ssdk` driver pairing every other NSS build uses.

NSS offloads NAT, routing, PPPoE, VLAN, L2 bridging, traffic shaping and Wi-Fi
forwarding from the ARM cores onto the SoC's dedicated network hardware. New to
the concept? Start with **[[NSS Offload Explained]]**.

**Ready-to-flash images** for every IPQ807x device are at
[Qualcommax_NSS_Builder → Releases](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder/releases/latest).
They bring the offload up at boot, and `uci set nss.general.enabled='0'`
returns the box to the plain host stack (see **[[Runtime Operation]]**).

The integration was brought up on a Xiaomi AX3600 (IPQ8071A, 512 MB) without
serial-console access; the firmware data plane attaches to the mainline drivers
through one small glue module (`kmod-qca-ppe-nss`). As far as we know it is the
first NSS stack to keep the upstream ethernet drivers. Figures and behaviors on
these pages are from measurement on hardware.

## Repositories

| Repo | Branch | Contents |
|---|---|---|
| [openwrt-nss-edma](https://github.com/JuliusBairaktaris/openwrt-nss-edma) | `nss-edma-rework` | OpenWrt tree: rebases directly onto openwrt/main (upstream `qca_edma`/`qca_ppe`, merged via PR #22381) + the integration series (kernel patches, the `kmod-qca-ppe-nss` glue, device tree) |
| [nss-packages](https://github.com/JuliusBairaktaris/nss-packages) | `edma-nss` | Package feed: `qca-nss-drv`, `qca-nss-ecm`, `qca-nss-clients` (qdisc/igs/pppoe/bridge-mgr), `qca-mcs`, `nss-firmware`, `sqm-scripts-nss` |
| [Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder) | `main` | GitHub-Actions image builder that wires the two repos together and publishes an image for every IPQ807x device |

## Measured results

AX3600, `NSS.FW.12.5-210-HK.R`, kernel 6.18:

| Workload | Host path | NSS offloaded |
|---|---|---|
| NAT + PPPoE routing @ ~310 Mbit/s | ~42 % of one core (softirq) | **99.7 % CPU idle** |
| SQM shaping @ 295 Mbit ingress | CPU-bound | **270 Mbit goodput, ~99.9 % idle** |
| RTT under shaped load | bufferbloat | **5.9 ms avg / 7.1 ms max (vs 6.0/6.3 idle)** |
| Wi-Fi data path | ath11k on the CPU | **wifili on the NSS cores** |

ECM accelerates IPv4 NAT and IPv6 routing (including PPPoE-over-VLAN); wired
LAN bridging, same-subnet multicast and both Wi-Fi radios run on the NSS data
path; multi-hour production soaks ran with all four switch ports offloaded, no
leaks or stalls.

## Pages

- **[[NSS Offload Explained]]** — what NSS offload is, from the ground up.
  Read this first if the terms above are unfamiliar.
- **[[Architecture]]** — how the firmware data plane coexists with the upstream
  EDMA driver: the shared EDMA block, the firmware's RX takeover, the glue
  module, and the VSI model.
- **[[Firmware and Source Pins]]** — which firmware exists, which host sources
  pair with it, and the reasoning behind each pin.
- **[[Runtime Operation]]** — the bring-up sequence, ECM, the diagnostics
  toolbox, and the rules that keep a remote device reachable.
- **[[SQM and Shaping]]** — the NSS qdiscs, `nss-edma.qos`, and the firmware
  shaping behaviors verified at the firmware level.
- **[[Diagnosing a Wedged Port]]** — a port that is link-up and passing nothing:
  what to capture before rebooting, and what each reading means.
- **[[Hardware Support]]** — device coverage, port/interface numbering, memory
  profiles.
- **[[Development and Testing]]** — build notes, the sysupgrade-only test
  methodology, and the build landmines.
- **[[Limitations and Roadmap]]** — what is deliberately not offloaded, what is
  deferred, and findings relevant to upstream.

## Status

The wired data plane is complete and validated on the AX3600: firmware path on
all physical ports, ECM connection offload (NAT, PPPoE, VLAN), hardware bridge
offload, NSS SQM, and ath11k Wi-Fi offload on both radios. The image boots with
host-mode Wi-Fi and host-only forwarding; `nss-up` moves everything onto the
NSS data path at runtime, and a reboot returns to the stock stack. Other
IPQ807x-family boards carry the device-tree nodes and the same drivers but are
not yet hardware-tested.
