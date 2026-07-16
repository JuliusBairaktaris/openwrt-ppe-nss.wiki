# Limitations and Roadmap

What this stack deliberately does not offload, what is deferred and why, and
findings that matter beyond this project.

## Not offloaded (by design, for now)

### Bridge members: VLAN sub-interfaces, bonding, OVS

Wired Linux-bridge L2 forwarding **is** offloaded (see *Hardware bridge offload*
in [[Architecture]]). Three parts of the vendor `nss-bridge-mgr` are
deliberately not carried, because each needs infrastructure this stack drops and
none affects a plain LAN bridge:

- **Tagged-VLAN netdevs** (e.g. `wan.10`, or `eth0.100` enslaved to a bridge)
  need `vlan-mgr`, a separate manager that programs the PPE VLAN translation
  through `qca_ppe_vlan.c` (the same PPE decoupling as bridge-mgr). It ships as
  the opt-in, experimental `kmod-qca-nss-drv-vlan-mgr`, exercising the
  **standalone routed VLAN interface** (a tagged netdev with its own IP — e.g.
  [issue #7](https://github.com/JuliusBairaktaris/openwrt-nss-edma/issues/7));
  the VLAN-as-bridge-member sub-case shares the same machinery. Enabling it and
  its sharp edges (notably: not over a PPPoE-over-VLAN WAN) are in
  [[Runtime Operation]]. Plain ports and kernel VLAN-filtering bridges
  (`bridge vlan ...`, handled by `qca_ppe`'s own DSA VLAN ops) do not need it;
  the home reference image does not ship it.
- **Bonding/LAG members** need the QSDK kernel bonding hooks (`bond_get_id`)
  this tree does not carry; LAG-in-bridge stays on the host.
- **OpenVSwitch** bridges need `ovsmgr`; the OVS path is compiled out.

Wi-Fi bridge members are forwarded by the host until Wi-Fi offload makes them
NSS interfaces; with offload up they attach on the next bridge join.

### Inter-VLAN routing on VLAN-filtering bridges

Routed traffic between the VLANs of a bridge-vlan-configured bridge (the usual
LAN/DMZ/IoT segmentation) is offloaded. The acceleration rule carries each
side's VLAN exactly as it appears on the wire of the bridge port: tagged for
tagged members, no tag for untagged/pvid members. A membership the rule cannot
express (a port that is pvid but not untagged for a VLAN, or the reverse)
keeps that flow on the host path instead of guessing. Earlier builds
programmed the VLAN tag unconditionally, which black-holed
routed flows into untagged/pvid VLAN members a few seconds after acceleration
engaged (the firmware validates the ingress VLAN of accelerated flows).

### Inter-subnet routing on one bridge — offloaded (in-tree, no config)

A common setup aliases two IP subnets on a single `br-lan` (e.g.
`192.168.1.0/24` + `192.168.2.0/24`). Routing between them is a hairpin — in and
out the same bridge device — which ECM used to punt to the host. The firmware
routes it fine (by interface number, same rule shape as LAN→WAN); the blocker
was purely host-side. ECM patch `0030` drives the routed-create from the bridge
hook when the ingress is also this bridge (gated so genuine WAN→LAN routed
traffic is untouched). Validated: a sustained `lan1↔lan2` flow accelerates
(`from=lan1 to=lan2 accel_mode=2`), host-exception counter flat — offloaded with
no network-config change.

### Multicast

`qca-mcs` IGMP/MLD snooping + `ECM_MULTICAST_ENABLE=y` are built (the kernel
bridge/ipmr hooks are kernel patch `0971`; qca-mcs is loaded runtime-opt-in by
`nss-up`, no AUTOLOAD).

- **Same-subnet (bridged) multicast is offloaded:** with a snooped member, the
  PPE hardware-bridges the stream to subscribed ports and the host stays flat
  (the old image flooded it to the host 1:1).
- **Routed/replicated L3 multicast** (the ECM `mc_create` rule → firmware path)
  is fully plumbed and byte-for-byte at parity with qosmio, but it only fires
  with (a) a userspace multicast-routing daemon installing a kernel MFC entry
  and (b) the second subnet on its own netdev (one bridge is a single ipmr VIF,
  a hairpin ECM filters out). The default image does **not** bundle a multicast
  daemon — there is no WAN/IPTV multicast source on the reference network. To
  enable it in a fork, add `igmpproxy` (or `smcroute`) and a two-VIF topology;
  ECM then offloads each MFC entry. qosmio's default image behaves identically;
  this is operational setup, not a code gap.
- **IGMPv3/MLDv2 report handling over a PPPoE WAN is not hardware-accelerated**
  by the firmware: the join/leave signaling takes the CPU path. The multicast
  streams themselves are accelerated as above; signaling is a trickle, so this
  costs correctness nothing and throughput nearly nothing.

### Wi-Fi offload (ath11k) — integrated, with bounds

The wifili data path runs both radios (QCN5024 + QCN5054) on the NSS cores; see
[[Architecture]] and [[Runtime Operation]]. Bounds:

- **NSS mesh offload requires the 11.4 firmware build option.** Mesh is a
  firmware capability: 11.4.0.5 is the only line that supports mesh
  interfaces, and every newer published firmware (11.5–12.5) rejects them at
  the firmware level (12.5-210 reports no mesh capability and NACKs the
  mesh-manager interface create even with the capability check bypassed, on
  both memory profiles). Selecting `ATH11K_NSS_MESH_SUPPORT` hard-requires
  `NSS_FIRMWARE_VERSION_11_4` and offloads mesh path/proxy-path forwarding
  through the NSS Wi-Fi mesh manager. On the default 12.5 build, mesh
  interfaces keep Wi-Fi on the host path (plain mesh still works, wired
  offload stays active).
- **SQM works on both firmware lines with the same `nss-edma.qos` script.**
  The lines share the shaper configuration ABI and differ only in the
  statistics wire format (per-node polling on 11.4 vs sync-many on 12.5),
  which the NSS qdisc module selects at build time from the same config
  choice that picks the firmware blob. Verified live on 11.4.0.5-6:
  shaper authority, fq_codel drops, live qdisc statistics, per-port
  upload IGS and the DSCP fast lane, all alongside mesh offload.
- Changing `nss_offload` requires re-probing the radio (a platform
  unbind/bind); it is not a live toggle.
- The carried Wi-Fi patch set was audited against pristine backports 6.18.26:
  the verifiably obsolete and dead patches were dropped (89 remain), the mesh
  chain and the stats/diagnostics group are droppable with quilt regeneration,
  and a dozen generic ath11k fixes are candidates for upstream submission.

### Bonding/LAG, tunnels, IPsec/DTLS, vendor netlink

Compiled out or not packaged. The kernel-side bonding hooks come from QSDK
kernel patches this tree does not carry; the tunnel/crypto managers depend on
`nss-crypto`/`cfi` stacks that were out of scope. PPTP and L2TPv2 ECM interface
support is compiled out (no kernel hooks); plain PPPoE offload is fully
supported.

On `nss-crypto`/`cfi` specifically: their only meaningful consumer is NSS IPsec
(ESP) offload, and IPsec/DTLS/TLS are marked unsupported for IPQ807x in the
vendor support matrix anyway, so there is no working high-rate IPsec path to
feed. The NSS crypto engine accelerates AES/3DES/SHA only — not
ChaCha20-Poly1305, so it cannot offload WireGuard. And the Cortex-A53 cores
expose the ARMv8 crypto extensions, so the CPU already does AES/SHA in hardware;
for the router's own light TLS, inline CPU crypto beats the descriptor
round-trip to an offload engine. Net: `nss-crypto`/`cfi` is worth revisiting
only for a working, high-throughput IPsec deployment, which this
platform/firmware does not provide.

### ECN marking from the firmware CoDel

The 12.5 firmware does not ECN-mark (verified at the firmware level; see
[[SQM and Shaping]]). Not fixable host-side.

## Known cosmetic issues

- `rmmod qca-nss-drv` triggers a stock-driver `regulator_put` refcount WARN in
  devres teardown. Harmless; a latent upstream bug (the vendor stack never
  rmmods in production).
- Under bursty load the MEDIUM profile logs occasional N2H payload-allocation
  failures (hundreds per tens of millions of packets); no measured throughput
  effect.
## qca_edma shared-block findings (openwrt/openwrt#24185, closed as NSS-specific)

Three `qca_edma` shared-block bugs surfaced during this work. They were
submitted upstream as [openwrt/openwrt#24185](https://github.com/openwrt/openwrt/pull/24185)
but closed as NSS-specific — none reproduces on a plain non-NSS build (they only
bite once the NSS firmware co-owns the EDMA block), so they are carried in this
fork (full root cause in [[Architecture]]):

1. **Misc-interrupt handling can storm** — mask left at `0x1ff` with a handler
   that never acks or masks.
2. **`edma_irq_disable_all()` overruns the TX interrupt register space** on
   IPQ807x (wrote into RXFILL registers).
3. **`edma_hw_stop()` clears global state too broadly** (`PORT_CTRL`, all
   rings); now host-rings-only.

## Roadmap

- **Final release image** for the validated device class (hardened toolchain,
  LuCI, the SQM stack preconfigured) with a full validation pass on it.
- **Wi-Fi patch-set reduction**: drop the audited obsolete/no-op patches; submit
  the generic ath11k fixes upstream. (The mesh chain is retained, gated behind
  `ATH11K_NSS_MESH_SUPPORT` + `NSS_FIRMWARE_VERSION_11_4`.)
- **A/B benchmark vs the vendor-driver stack** (same device, qosmio tree image)
  for throughput, SQM grades and Wi-Fi performance.
- **Upstreaming**: four device-general driver fixes are open against
  openwrt/openwrt (#24186–#24189: PSGMII MAC mode, UNIPHY configure-once, TXMAC
  gating, EEE disable); the three shared-EDMA findings (#24185) were closed as
  NSS-specific. Long-term, the glue could become a proper in-tree consumer of a
  stable redirect API.
- **More boards**: the DT and drivers cover the whole IPQ807x family; per-board
  validation reports are the missing piece.

This build offloads NATed IPv4, routed IPv6, PPPoE(-over-VLAN), 802.1Q VLAN
flows, DSCP/mark classification, IGS ingress shaping (download and, per wired
LAN port, upload — see [[SQM and Shaping]]), hardware bridging of wired
LAN ports, same-subnet multicast, and both Wi-Fi radios. macvlan offload is
supported and self-assembling: select `kmod-macvlan` in a custom build; the
ECM support and kernel hooks are already in the tree. One shaping
limitation is architectural to the NSS Wi-Fi offload path and shared by all
NSS builds: a Wi-Fi station whose air throughput is below the WAN shaper rate
queues in the Wi-Fi firmware's per-station path, which has no AQM — that
station sees high loaded latency while everything else stays isolated. A standalone tagged-VLAN
interface (routed VLAN uplink / management VLAN) is offloaded via the opt-in
`vlan-mgr` (see [[Runtime Operation]]). The vendor extras not carried — routed
multicast, VLAN-over-bonding / OVS bridge members, and the tunnel/VPN managers
(GRE, L2TPv2, PPTP, MAP-T, 6RD, VXLAN, SIT, IPsec) — each sit behind their own
kernel hooks or managers and are add-on items gated on a real need and a
validation pass, not missing core function.
