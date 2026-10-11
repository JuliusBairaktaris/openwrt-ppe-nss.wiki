# Firmware and Source Pins

> [!NOTE]
> **Archived.** This page describes the retired vendor NSS stack (`edma-nss` images, tag `archive/nss-edma-rework-final`). The default images are described in [[PPE and NSS Wi-Fi Offload]].

Which NSS firmware is used, which host sources pair with it, and why, for the
[nss-packages](https://github.com/JuliusBairaktaris/nss-packages) feed.
Re-check the upstream state before bumping anything.

## Firmware

NSS firmware is a proprietary binary shipped in Qualcomm SPF (QSDK) releases.
Public sources:

| Source | Newest release | Newest firmware |
|---|---|---|
| [quic/qca-sdk-nss-fw](https://github.com/quic/qca-sdk-nss-fw) (official) | SPF 12.0 (2022) | `NSS.FW.12.1-022` |
| [qosmio/qca-sdk-nss-fw](https://github.com/qosmio/qca-sdk-nss-fw) (adds SPF 12.1-12.5) | SPF 12.5 ED1 (2024) | `NSS.FW.12.5-210` |

`NSS.FW.12.5-210` is the newest public NSS firmware. No `NSS.FW.13*` and no
12.5 build newer than 210 is published. The suffix names the SoC: `HK`
(Hawkeye, IPQ807x), `CP` (Cypress, IPQ60xx), `MP` (Maple, IPQ50xx). `.R` is
retail.

The `nss-firmware` package installs, per subtarget:

| Subtarget | Firmware | Files |
|---|---|---|
| ipq807x | `NSS.FW.12.5-210-HK.R` | `qca-nss0-retail.bin`, `qca-nss1-retail.bin` |
| ipq60xx | `NSS.FW.12.5-210-CP.R` | `qca-nss0-retail.bin` |

`NSS_FIRMWARE_VERSION_11_4` selects 11.4.0.5 release 6 from the same tarball
instead. It is the last firmware line that accepts 802.11s mesh interfaces;
`ATH11K_NSS_MESH_SUPPORT` requires it, and the `edma-nss-mesh` images use it.
CodeLinaro's QSDK feed pins list 11.4.0.5 release 6 as the last 11.x build.
SQM works on 11.4 with the same script; see [[Limitations and Roadmap]].

## Host sources (CodeLinaro)

Qualcomm's open-source host components are on
[git.codelinaro.org/clo/qsdk](https://git.codelinaro.org/clo/qsdk), one branch
per release train:

- `NHSS.QSDK.12.5.x`: pairs with the 12.5 firmware. Frozen; nss-drv's last
  12.5 commit is from April 2024.
- `NHSS.QSDK.13.0.x`: SPF 13.0; no public firmware.
- `NHSS.QSDK.14.0`: the maintained line. It still carries the IPQ807x and
  IPQ60xx HAL, but no matching firmware was published.

## Why a 14.0 host stack runs 12.5 firmware

- The 12.5 host branches predate kernel API changes that the 14.0 line
  absorbed. For example, 12.5 `nss_core.c` still uses `SKBTX_DEV_ZEROCOPY`,
  which modern kernels removed. Each such gap would be a local patch carried
  indefinitely.
- 14.0 host sources with 12.5-210 firmware is the pairing this stack was
  brought up and soaked on, and the one qosmio's builds use.

## Feed pins

The sources are fetched from a
[release mirror](https://github.com/JuliusBairaktaris/nss-packages/releases/tag/nss-source-tarballs)
of `git archive` tarballs, so downloads are deterministic and hash-checked.

| Package | Repo | Pin | Notes |
|---|---|---|---|
| `qca-nss-drv` | clo/qsdk/oss/lklm/nss-drv | `d7ef98b1d3d3` | tag `NHSS.QSDK.14.0.r9-00025-O`; unchanged since r8-00008-O |
| `qca-nss-ecm` | clo/qsdk/oss/lklm/qca-nss-ecm | `5997ffd40dee` | tag `NHSS.QSDK.14.0.r9-00040-O` |
| `qca-nss-clients` | clo/qsdk/oss/lklm/nss-clients | `51be82d` | `NHSS.QSDK.12.5.5`; no newer clients branch exists |
| `qca-mcs` | clo/qsdk/oss/lklm/qca-mcs | `063a4679ed22` | tag `NHSS.QSDK.14.0.r9-00025-O`; `mc_api` to ECM unchanged from 12.5 |
| `nss-firmware` | qosmio/qca-sdk-nss-fw | 12.5 release 210 (11.4.0.5 release 6 for mesh) | newest public firmware |

To bump a pin, list the tags on CodeLinaro
(`git ls-remote <repo> 'NHSS.QSDK.14.*'`), re-check the firmware situation,
and re-run hardware validation.

## Memory profiles

`qca-nss-drv` sizes its buffer pools by a build-time profile (a `Config.in`
choice in the feed):

- `NSS_MEM_PROFILE_HIGH`: 1 GB IPQ807x boards. Default on ipq807x.
- `NSS_MEM_PROFILE_MEDIUM`: 512 MB boards, and IPQ60xx. Default on ipq60xx.
  The pbuf pools are 9984 + 1736 buffers, and SQM queue limits are capped to
  match (see [[SQM and Shaping]]).
- `NSS_MEM_PROFILE_LOW`: 256 MB boards.

The profile applies to the whole image. HIGH on a 512 MB board risks running
out of memory. On MEDIUM, bursty load produces a few N2H payload-allocation
failures and queue-0 drops (hundreds per tens of millions of packets), with no
measured effect on steady throughput.

## Feature switches

The driver's `NSS_DRV_*_ENABLE` options default to off (IPv4 is always on) and
follow package selection: the PPPoE manager selects `NSS_DRV_PPPOE_ENABLE`,
the qdisc selects `NSS_DRV_SHAPER_ENABLE` and `NSS_DRV_IGS_ENABLE`, ECM selects
`IPV6`, `VIRT_IF` and `PPPOE`. Unused firmware features stay off, which saves firmware
memory.
