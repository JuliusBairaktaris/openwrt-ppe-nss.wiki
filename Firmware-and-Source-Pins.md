# Firmware and Source Pins

Which NSS firmware exists for IPQ807x, which host sources pair with it, and the
reasoning behind every pin in the
[nss-packages](https://github.com/JuliusBairaktaris/nss-packages) feed. The
"newest" claims were verified in 2026-06; re-verify before bumping anything.

## The firmware landscape

NSS firmware is proprietary and shipped only inside Qualcomm SPF (QSDK)
releases. Publicly available IPQ807x blobs:

| Source | Newest release | Newest IPQ807x firmware |
|---|---|---|
| [quic/qca-sdk-nss-fw](https://github.com/quic/qca-sdk-nss-fw) (official) | SPF 12.0 (2022) | `NSS.FW.12.1-022-HK.R` |
| [qosmio/qca-sdk-nss-fw](https://github.com/qosmio/qca-sdk-nss-fw) (fork, adds SPF 12.1–12.5) | SPF 12.5 ED1 (2024) | **`NSS.FW.12.5-210-HK.R`** |

`NSS.FW.12.5-210` is the newest NSS firmware that exists publicly for IPQ807x.
A GitHub-wide search finds no `NSS.FW.13*`, no 12.5 build newer than 210, and no
firmware from the newer `win.*` release trains. The suffix decodes as `HK` =
Hawkeye (IPQ807x), `CP` = Cypress (IPQ60xx), `MP` = Maple (IPQ50xx); `.R` =
retail.

The same firmware tarball also carries **`NSS.HK.11.4.0.5-6-R`**, selectable
with `NSS_FIRMWARE_VERSION_11_4`. It is the last firmware line with 802.11s
mesh support (`ATH11K_NSS_MESH_SUPPORT` requires it; CodeLinaro's QSDK feed
pins confirm 11.4.0.5 release 6 as the terminal 11.x build) and the trade-off
is that SQM needs the paired `nss-edma-114.qos` script (the statistics wire
format differs) — see [[Limitations and Roadmap]] and [[SQM and Shaping]].

## The host-source landscape (CodeLinaro)

Qualcomm's open-source host components live on
[git.codelinaro.org](https://git.codelinaro.org/clo/qsdk), one branch per
release train:

- `NHSS.QSDK.12.5.x` — pairs with the published 12.5 firmware. **Frozen**:
  nss-drv's last 12.5 commit is April 2024.
- `NHSS.QSDK.13.0.x` — SPF 13.0 train; no public firmware.
- `win.nss.1.1` → `NHSS.QSDK.14.0.r8` — the actively maintained line.
  `NHSS.QSDK.14.0.r8` is what drv/mcs/ecm pin today. Both still carry the
  IPQ807x HAL, but the matching firmware was never published, and QSDK 14.0
  dropped Hawkeye firmware entirely (drivers advance, firmware stays 12.5-210).

## Why a 14.0 host stack runs 12.5 firmware

The release-coherent choice ("12.5 host sources for 12.5 firmware") was tried
first and rejected on evidence:

- The 12.5 host branches predate kernel-API changes the maintained line
  absorbed upstream. Concretely, 12.5-era `nss_core.c` still uses
  `SKBTX_DEV_ZEROCOPY` (removed from modern kernels); `win.nss.1.1` fixed that
  in the vendor tree. Each such gap on a frozen branch becomes a local patch
  this project would own forever.
- The mixed pairing — a maintained host stack driving 12.5-210 firmware — is
  what this stack was brought up and production-soaked on, and the same pairing
  the wider community NSS builds (qosmio) ship. The host/firmware wire interface
  is exercised constantly at runtime; it is verified, not assumed.

## Feed pins

| Package | Repo | Pin | Rationale |
|---|---|---|---|
| `qca-nss-drv` | clo/qsdk/oss/lklm/nss-drv | `d7ef98b1d3d3` (2026-04-10) | Tip of `NHSS.QSDK.14.0.r8`. `exports/` ABI to the EDMA glue unchanged by the migration. |
| `qca-nss-ecm` | clo/qsdk/oss/lklm/qca-nss-ecm | `b6af8ffbd52b` (2026-06-24) | Tip of `NHSS.QSDK.14.0.r8`; most recent ECM in existence, NSS front end fully retained. |
| `qca-nss-clients` | clo/qsdk/oss/lklm/nss-clients | `51be82d` (2024-09-11) | No 14.0 (or `win.nss.1.1`) clients branch exists; this `NHSS.QSDK.12.5.5` commit is the newest on any maintained branch. |
| `qca-mcs` | clo/qsdk/oss/lklm/qca-mcs | `063a4679ed22` (2026-04-29) | Tip of `NHSS.QSDK.14.0.r8`. IGMP/MLD snooping; the `mc_api` ABI to ECM is unchanged from the 12.5 line. |
| `nss-firmware` | qosmio/qca-sdk-nss-fw | 12.5 Release 210 | Newest published firmware; 14.0 dropped Hawkeye firmware, so 12.5-210 stays. |

A full per-package staleness audit and the executed QSDK-14.0.r8 migration
record back these pins (`docs/pin-audit.md`,
`docs/qsdk14-migration-assessment.md` in the project's development tree).

When bumping a pin: check the release tips on CodeLinaro
(`git ls-remote <repo> 'NHSS.QSDK.14.*'`), re-verify the firmware situation, and
expect to re-run hardware validation — the wire interface is the contract.

## Memory profiles

`qca-nss-drv` sizes its buffer pools by a build-time profile (a `Config.in`
choice in the feed):

- `NSS_MEM_PROFILE_HIGH` — 1 GB boards. **The ipq807x default.**
- `NSS_MEM_PROFILE_MEDIUM` — 512 MB boards (AX3600 and friends). MEDIUM pbuf
  pools are 9984 + 1736 buffers; SQM queue limits are capped accordingly (see
  [[SQM and Shaping]]).
- `NSS_MEM_PROFILE_LOW` — 256 MB boards (untested here).

The profile is per-image, not per-device: pick it to match the board the image
targets. A 512 MB board running HIGH risks memory exhaustion under load. On
MEDIUM, soak testing shows a small number of N2H payload-allocation failures and
queue-0 drops under bursty load (hundreds out of tens of millions of packets) —
burst-level pool pressure, with no measured effect on steady-state throughput.

## Feature switches

The driver's `NSS_DRV_*_ENABLE` flags all default **off** (IPv4 is always on)
and follow package selection: the PPPoE manager forces `NSS_DRV_PPPOE_ENABLE`,
the qdisc forces `NSS_DRV_SHAPER_ENABLE` and `NSS_DRV_IGS_ENABLE`, ECM brings
`IPV6`/`VIRT_IF`. Keeping unused firmware features off keeps firmware memory
usage down — relevant on MEDIUM.
