# MediaTek MT798x `mt_wifi` SAEnguine Wi-Fi Vulnerabilities — Complete Backport & Modular Patch Bundles (`v7.6.7.2` / `v7.6.7.3`)

> **Clean-room, CI-verified, 0-fuzz / 0-offset modular patch bundles** addressing the **SAEnguine MediaTek Wi-Fi vulnerabilities** (plus Fortify, RRM `snprintf` overflow, QoS frame validation, and header-translated RX port-security fixes) across **3 major ImmortalWrt/OpenWrt MT798x trees** and **Linux Kernels 5.4 & 6.12**.

---

## Why This Repository Exists

Following the December 2026 disclosure of the **[SAEnguine Wi-Fi vulnerabilities](https://subjective.work/blog/saenguine/en.html)** affecting MediaTek's closed-source `mt_wifi` driver (used across MT7986 / MT7981 devices such as **GL.iNet GL-MT6000 / Flint 2**, **Xiaomi AX3000T / AX6000**, **Beryl AX**, **Spitz AX**, **Puli AX**, etc.), upstream trees primarily patched SDK **`v7.6.7.3`**.

However, real-world community testing on MT798x hardware documented three critical reasons many users and maintainers prefer staying on **`mt_wifi v7.6.7.2 + fw-20240823`**:
1. **Stability regressions in `v7.6.7.3`**: Multiple MT798x users reported Wi-Fi soft-hangs and high-load `iperf` throughput drops on `7.6.7.3`, forcing rollbacks to `7.6.7.2`.
2. **Tighter driver-level TX power caps in `v7.6.7.3`**: `7.6.7.3` tightens driver TX power limits (2.4 GHz 22 dBm / 5 GHz 21 dBm), altering coverage behavior compared to `7.6.7.2`.
3. **Long-term client compatibility**: `7.6.7.2` paired with `mt7986-fw-20240823` delivers balanced long-term stability across heterogeneous Wi-Fi clients.

This repository provides **reproducible, automated, modular patch bundles** so anyone building from `hanwckf`, `Yuzhii0718`, or `chasey-dev` can apply the **complete `7.6.7.2` security fix set** with a single `curl | tar` command—without maintaining brittle inline patch scripts.

---

## Supported Trees, Baseline Commits & Kernel Matrix

| Upstream Tree | Branch | Baseline Commit | Linux Kernel | Kernel Hash (SHA256) | Target Patch Dir | Strategy |
|---|---|---|---|---|---|---|
| **[hanwckf/immortalwrt-mt798x](https://github.com/hanwckf/immortalwrt-mt798x)** | `openwrt-21.02` | [`07a9d298`](https://github.com/hanwckf/immortalwrt-mt798x/commit/07a9d298f2bba66b1e274bf4b8b1949d920ad8d1) | **`5.4.284`** | `77221ab9...1e3b32b` | `patches-7673/` (7673 shell + 7.6.7.2 tarball) | Backport `022`, `037-3`, `038`, `041`; drop redundant `040`; full dry `quilt refresh` |
| **[Yuzhii0718/immortalwrt-mt798x-hanwckf](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf)** | `openwrt-21.02` | [`8539f125`](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf/commit/8539f125f69c7b29d50e1e0067b0acddd6833014) | **`5.4.302`** | `ae6a3207...1423d` | `patches-7673/` (7673 shell + 7.6.7.2 tarball) | Preserve deduplicated `022-rrm` & `023-qos`; backport `022-saenguine`, `037-3`, `038`, `041`; drop `040`; full dry `quilt refresh` |
| **[chasey-dev/immortalwrt-mt798x-rebase](https://github.com/chasey-dev/immortalwrt-mt798x-rebase)** | `25.12` | [`6b6cb497`](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/commit/6b6cb49719cc3ec228ee373fe767ddf48c525a70) | **`6.12.118`** | `08308460...1a5a5` | `patches-7672/` | Preserve all Kernel 6.12 patches (`001`–`039`, incl. `036`); add backported `040-fix-saenguine` & `041-port-security`; full dry `quilt refresh` |

*(For users running **`v7.6.7.3`**, all three upstream repositories already include native `7.6.7.3` SAEnguine fixes at the commits listed above.)*

---

## Included Security Fixes (Parity Across All 3 Trees)

Every `v7.6.7.2` bundle in **Releases** guarantees full parity on:
- **SAEnguine Wi-Fi vulnerability suite** (PMF Action Category bitmask `& 0x7F`, SAE discarded-instance teardown & `pSaeIns = NULL`, WPA/EAPOL/OWE/FT/WNM/GAS/RRM/IAPP/4-addr/fragmentation hardening)
- **Fortify & Memory Safety (`037-1..4`)**: Including `sta/sanity.c` RSNXE buffer-bounds check (`sizeof(ie_list->rsnxe_ie)`)
- **RRM `snprintf` Read Overflow (`038` / `022-rrm`)**: Bounded `"%.*s"` formatting in both `RRM_PeerNeighborReqAction` and `RRM_PeerMeasureReqAction`
- **QoS Vendor-Specific Action Frame Validation (`039` / `023-qos`)**: Frame length and MTK OUI sanity check
- **Header-Translated RX Port Security (`041`)**: Binds RX port-security enforcement directly to `pEntry->wcid` in `rx_802_3_data_frm_announce`

---

## 4-Layer Automated Verification Guarantee

Every Release asset is built and verified automatically via GitHub Actions:
1. **Baseline Apply**: Unrefreshed patch series applied to clean `mt79xx_20231229-4012a0.tar.xz` (`v7.6.7.2`).
2. **OpenWrt Standard Dry `quilt refresh`**: All patches refreshed with `-p ab --no-timestamps --no-index` (zero warnings enforced on all backported/added patches).
3. **Strict Zero-Fuzz & Bit-Identical Check**: Every single patch re-applied with `patch --fuzz=0` (**0 fuzz, 0 offset, 0 rejects**) and verified via `diff -ruN` to produce a **100% byte-for-byte identical C source tree**.
4. **C-Source Semantic Assertions**: Post-patch C source files (`pmf.c`, `sae.c`, `sta/sanity.c`, `rrm.c`, `cmm_data.c`) are directly verified to contain every critical security check and zero remaining vulnerable patterns.

---

## Legal & Clean-Room Notice

This repository **does not host or redistribute MediaTek's proprietary SDK tarballs** (`mt79xx_20231229-4012a0.tar.xz` / `warp_20231229-5f71ec.tar.xz`). Only unified diff `.patch` files, audit logs, and SHA256 verification checksums are published. Please obtain the base driver archives directly from the corresponding upstream repositories listed above.

---

## 繁體中文簡介

本專案提供針對 **MediaTek MT798x（MT7986 / MT7981）閉源無線驅動 `mt_wifi` SAEnguine 重大 Wi-Fi 資安漏洞** 的完整向下移植補丁包與修復指南，涵蓋 **`hanwckf`（Linux 5.4.284）**、**`Yuzhii0718`（Linux 5.4.302）** 與 **`chasey-dev`（Linux 6.12.118）** 三大主流分支。所有 Release 補丁包皆經 OpenWrt 標準 `dry quilt refresh`、`--fuzz=0` 零偏移驗證、`diff -ruN` 位元級一致比對與最終 C 原始碼語意斷言，可透過一行 `curl | tar` 直接模組化導入既有編譯流程。
