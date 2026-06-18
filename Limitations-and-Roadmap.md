# Limitations and Roadmap

What this stack deliberately does not do, what is deferred and why,
and findings that matter beyond this project.

## Not supported (by design, for now)

### Hardware bridge offload (nss-bridge-mgr)

Bridged (same-L2) traffic between ports is forwarded by the Linux
bridge in software; ECM still accelerates routed/NATed flows. The
vendor `nss-bridge-mgr` was audited and deliberately **not** ported:

- it makes ~47 `fal_*` calls into qca-ssdk (plus `vlan-mgr`'s ~25,
  which it requires, plus bonding hooks) — none of which exist on
  the upstream `qca_ppe` driver, which has no ACL layer;
- the firmware accepts only one port per VSI (see [[Architecture]]),
  so shared-bridge-VSI semantics need a real redesign through the
  firmware's bridge interface, not a port of the vendor code.

Software bridging soaks fine at multi-hundred-Mbit rates; revisit
only with a concrete throughput need.

### Wi-Fi offload (ath11k) — integrated, with bounds

Integrated: the wifili data path runs both Wi-Fi radios (QCN5024 + QCN5054) on the
NSS cores; see [[Architecture]] and [[Runtime Operation]]. Bounds:

- **NSS mesh offload is not wired up** — it requires NSS firmware
  11.4, and this tree ships 12.5. Plain (host) mesh still works.
- Changing `nss_offload` requires re-probing the radio (the bring-up
  script does a platform unbind/bind); it is not a live toggle.
- The carried Wi-Fi patch set (from the vendor lineage) was audited
  against pristine backports 6.18.26: the verifiably obsolete and
  dead patches have been dropped (89 remain), the mesh chain and the
  stats/diagnostics group are droppable with quilt regeneration, and
  a dozen generic ath11k fixes are candidates for upstream
  submission independent of NSS.

### Bonding/LAG, tunnels, IPsec/DTLS, vendor netlink

Compiled out or not packaged. The kernel-side bonding hooks come from
QSDK kernel patches this tree does not carry; the tunnel/crypto
managers depend on `nss-crypto`/`cfi` stacks that were out of scope.
PPTP and L2TPv2 ECM interface support is compiled out (no kernel
hooks); plain PPPoE offload is fully supported.

### ECN marking from the firmware CoDel

The 12.5 firmware does not ECN-mark (verified at the firmware level;
see [[SQM and Shaping]]). Not fixable host-side.

## Known cosmetic issues

- `rmmod qca-nss-drv` triggers a stock-driver `regulator_put`
  refcount WARN in devres teardown. Harmless; latent upstream bug
  (the vendor stack never rmmods in production).
- Under bursty load the MEDIUM profile logs occasional N2H
  payload-allocation failures (hundreds per tens of millions of
  packets); no measured throughput effect.

## Findings relevant to upstream (PR #22381)

Found during this work and relevant even without NSS; tracked for
reporting upstream:

1. **`qca_edma` misc-interrupt handling can storm.** Probe leaves
   `EDMA_REG_MISC_INT_MASK = 0x1ff` with a handler that reads status
   but never acks or masks; any sticky misc condition (e.g. flow-
   control trips) becomes an IRQ storm that wedges the SoC without
   an oops. Fixed in this tree (mask 0 + self-disarming handler).
2. **`edma_irq_disable_all()` overruns the TX interrupt register
   space** on IPQ807x (8 TX-interrupt slots; the loop wrote into
   RXFILL registers). Fixed in this tree (bounded loop).
3. `edma_hw_stop()` clears global state (`PORT_CTRL`, all rings)
   more broadly than the host owns. In this tree it stops host rings
   only.

## Roadmap

- **Final-spec release image** for the validated device class
  (hardened toolchain, LuCI, the SQM stack preconfigured) and a
  re-run of the full gate suite on it.
- **Wi-Fi patch-set reduction**: drop the audited obsolete/no-op
  patches and the mesh chain; submit the generic ath11k fixes to
  openwrt:main / linux-wireless.
- **A/B benchmark vs the vendor-driver stack** (same device, qosmio
  tree image) for throughput, SQM grades and Wi-Fi performance.
- **Upstreaming**: feed the three `qca_edma` findings above into
  PR #22381 review; long-term, the glue module could become a
  proper in-tree consumer of a stable redirect API.
- **More boards**: the DT and drivers cover the whole IPQ807x
  family; per-board validation reports are the missing piece.
