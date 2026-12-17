# MediaTek MT798x `mt_wifi` SAEnguine Wi-Fi Vulnerabilities — Modular Backport Patch Bundles (`v7.6.7.2` / `v7.6.7.3`)

> **Patch-only, CI-verified, 0-fuzz / 0-offset modular security patch bundles** addressing the **SAEnguine MediaTek Wi-Fi vulnerabilities** (plus Fortify memory safety, RRM `snprintf` read overflow, QoS frame validation, and header-translated RX port-security fixes) across **3 major ImmortalWrt/OpenWrt MT798x trees** and **Linux Kernels 5.4 & 6.12**.

---

## Why This Repository Exists

Following the public disclosure of the **[SAEnguine Wi-Fi vulnerabilities](https://subjective.work/blog/saenguine/en.html)** affecting MediaTek's closed-source `mt_wifi` driver (used across MT7986 / MT7981 routers such as **GL.iNet GL-MT6000 / Flint 2**, **Redmi AX6000**, **Xiaomi AX3000T**, **GL-MT3000 / Beryl AX**, **GL-X3000 / Spitz AX**, **GL-XE3000 / Puli AX**, etc.), upstream trees primarily focused security updates on SDK **`v7.6.7.3`**.

However, real-world community testing on MT798x hardware documented three practical reasons many users and maintainers prefer staying on **`mt_wifi v7.6.7.2 + mt7986-fw-20240823`**:
1. **Stability regressions in `v7.6.7.3`**: Multiple MT798x users reported Wi-Fi soft-hangs and high-load `iperf` throughput drops on `7.6.7.3`, prompting rollbacks to `7.6.7.2`.
2. **Tighter driver-level TX power caps in `v7.6.7.3`**: `7.6.7.3` tightens driver TX power limits (2.4 GHz 22 dBm / 5 GHz 21 dBm), altering wireless coverage behavior compared to `7.6.7.2`.
3. **Long-term client compatibility**: `7.6.7.2` paired with `mt7986-fw-20240823` offers consistent long-term stability across heterogeneous Wi-Fi clients.

This repository provides **reproducible, automated, modular patch bundles** so anyone building from `hanwckf`, `Yuzhii0718`, or `chasey-dev` can apply the **complete `7.6.7.2` security fix set** with a verified `curl` + `sha256sum` + `tar` drop-in—without maintaining brittle inline patch scripts.

---

## Supported Trees, Baseline Commits & Kernel Matrix

| Upstream Tree | Branch | Verified Baseline Commit | Linux Kernel | Target Patch Dir | Backport Strategy |
|---|---|---|---|---|---|
| **[hanwckf/immortalwrt-mt798x](https://github.com/hanwckf/immortalwrt-mt798x)** | `openwrt-21.02` | [`07a9d298`](https://github.com/hanwckf/immortalwrt-mt798x/commit/07a9d298f2bba66b1e274bf4b8b1949d920ad8d1) | **`5.4.284`** | `patches-7673/` *(7673 shell + 7.6.7.2 tarball)* | Backport `022-fix-saenguine`, `037-3`, `038`, `041`; drop redundant `040-ap_mgmt_assoc`; full dry `quilt refresh` |
| **[Yuzhii0718/immortalwrt-mt798x-hanwckf](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf)** | `openwrt-21.02` | [`8539f125`](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf/commit/8539f125f69c7b29d50e1e0067b0acddd6833014) | **`5.4.302`** | `patches-7673/` *(7673 shell + 7.6.7.2 tarball)* | Preserve deduplicated `022-rrm` & `023-qos`; backport `022-fix-saenguine`, `037-3`, `038`, `041`; drop redundant `040-ap_mgmt_assoc`; full dry `quilt refresh` |
| **[chasey-dev/immortalwrt-mt798x-rebase](https://github.com/chasey-dev/immortalwrt-mt798x-rebase)** | `25.12` | [`6b6cb497`](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/commit/6b6cb49719cc3ec228ee373fe767ddf48c525a70) | **`6.12.118`** | `patches-7672/` *(native 7672)* | Preserve all Kernel 6.12 patches (`001`–`039`, incl. `036`); add backported `040-fix-saenguine` & `041-port-security`; full dry `quilt refresh` |

> Full 64-character Linux kernel SHA256 hashes, paired `7.6.7.2` driver tarball hashes, and per-patch verification logs are recorded inside each Release's `verify_report.txt`.  
> *(For users running **`v7.6.7.3`**, all three upstream repositories already include native `7.6.7.3` SAEnguine fixes at the commits listed above.)*

---

## Included Security Fixes (Parity Across All 3 Trees)

Every `v7.6.7.2` Release bundle guarantees full security parity across all three trees:

| Security Fix | `hanwckf` / `Yuzhii0718` (`patches-7673/`) | `chasey-dev` (`patches-7672/`) | Technical Scope |
|---|---|---|---|
| **SAEnguine Wi-Fi Vulnerability Suite** | `022-fix-saenguine.patch` *(backported)* | `040-fix-saenguine.patch` *(added & backported)* | PMF Action Category `& 0x7F` mask, SAE discarded-instance teardown & `pSaeIns = NULL`, WPA/EAPOL/OWE/FT/WNM/GAS/RRM/IAPP/4-addr/fragmentation hardening |
| **Fortify & Memory Safety** | `037-fix-fortify-warning-1..4` *(`037-3` backported)* | Native `037-1..4` *(preserved)* | Bounds checking including `sta/sanity.c` RSNXE copy against `sizeof(ie_list->rsnxe_ie)` |
| **RRM `snprintf` Read Overflow** | `038-fix-rrm-snprintf-read-overflow.patch` *(backported)* + Yuzhii `022-rrm` | Native `038` *(preserved)* | Bounded `"%.*s"` formatting in `RRM_PeerNeighborReqAction` and `RRM_PeerMeasureReqAction` |
| **QoS Action Frame Validation** | `039` / Yuzhii `023-qos` *(preserved)* | Native `039` *(preserved)* | Vendor-specific action frame length and MediaTek OUI sanity check |
| **Header-Translated RX Port Security** | `041-fix-cmm_data-header-translated-port-security.patch` *(backported)* | `041-fix-cmm_data-header-translated-port-security.patch` *(added & backported)* | Binds RX port-security enforcement directly to `pEntry->wcid` in `rx_802_3_data_frm_announce` |
| **Redundant `7.6.7.3` Revert Cleanup** | `040-ap_mgmt_assoc-...` *(verified & removed)* | N/A (`7.6.7.2` native) | `7.6.7.2` already carries the target behavior natively |

---

## Quick Start: Modular Drop-In Usage

Download the matching bundle from **[Releases](https://github.com/TW641/MediaTek-MTK-SAEnguine-Wi-Fi-vulnerabilities-mt_wifi-backport-patches/releases)** and verify against `sha256sum.txt` before extracting.

### Option A: `hanwckf` (`openwrt-21.02`) or `Yuzhii0718` (`openwrt-21.02`)
```bash
# Example shown for hanwckf (for Yuzhii0718, swap tag & archive name accordingly)
TAG="v7.6.7.2-hanwckf-k5.4.284-07a9d298"
ARCHIVE="mt_wifi-7.6.7.2-hanwckf-patches-7673.tar.gz"
BASE_URL="[https://github.com/TW641/MediaTek-MTK-SAEnguine-Wi-Fi-vulnerabilities-mt_wifi-backport-patches/releases/download/$](https://github.com/TW641/MediaTek-MTK-SAEnguine-Wi-Fi-vulnerabilities-mt_wifi-backport-patches/releases/download/$){TAG}"

# 1. Point mt_wifi & warp Makefiles to the 7.6.7.2 tarballs (retaining the 7673 Kconfig shell)
sed -i 's/mt79xx_20250408-705eb4.tar.xz/mt79xx_20231229-4012a0.tar.xz/g' package/mtk/drivers/mt_wifi/Makefile
sed -i 's/20250408-5f71ec/20231229-5f71ec/g' package/mtk/drivers/warp/Makefile

# 2. Download, verify SHA256, and replace patches-7673/
curl -fsSL "${BASE_URL}/sha256sum.txt" -o /tmp/sha256sum.txt
curl -fsSL "${BASE_URL}/${ARCHIVE}" -o "/tmp/${ARCHIVE}"
(cd /tmp && grep -F "  ${ARCHIVE}" sha256sum.txt | sha256sum -c -)

rm -rf package/mtk/drivers/mt_wifi/patches-7673
tar -C package/mtk/drivers/mt_wifi -xzf "/tmp/${ARCHIVE}"
(cd package/mtk/drivers/mt_wifi && grep -F "  patches-7673/" /tmp/sha256sum.txt | sha256sum -c -)
rm -f "/tmp/${ARCHIVE}" /tmp/sha256sum.txt

```

### Option B: `chasey-dev` (`25.12` / Linux 6.12)

```bash
TAG="v7.6.7.2-chasey-dev-k6.12.118-6b6cb497"
ARCHIVE="mt_wifi-7.6.7.2-chasey-dev-patches-7672.tar.gz"
BASE_URL="[https://github.com/TW641/MediaTek-MTK-SAEnguine-Wi-Fi-vulnerabilities-mt_wifi-backport-patches/releases/download/$](https://github.com/TW641/MediaTek-MTK-SAEnguine-Wi-Fi-vulnerabilities-mt_wifi-backport-patches/releases/download/$){TAG}"

curl -fsSL "${BASE_URL}/sha256sum.txt" -o /tmp/sha256sum.txt
curl -fsSL "${BASE_URL}/${ARCHIVE}" -o "/tmp/${ARCHIVE}"
(cd /tmp && grep -F "  ${ARCHIVE}" sha256sum.txt | sha256sum -c -)

rm -rf package/mtk/drivers/mt_wifi/patches-7672
tar -C package/mtk/drivers/mt_wifi -xzf "/tmp/${ARCHIVE}"
(cd package/mtk/drivers/mt_wifi && grep -F "  patches-7672/" /tmp/sha256sum.txt | sha256sum -c -)
rm -f "/tmp/${ARCHIVE}" /tmp/sha256sum.txt
# Then select the native 7672 driver version in menuconfig / .config

```

### Rebuilding Bundles via GitHub Actions

Run [`.github/workflows/build-mt_wifi-7.6.7.2-patch-bundles.yml`](https://www.google.com/search?q=.github/workflows/build-mt_wifi-7.6.7.2-patch-bundles.yml) manually (`workflow_dispatch`):

* **`target`**: `all`, `hanwckf`, `yuzhii0718`, or `chasey-dev`
* **`ref_mode`**: `pinned` (exact verified baseline commits above) or `latest` (current upstream branch HEAD)

---

## 4-Layer Automated Verification Guarantee

Every Release asset is generated and verified automatically via GitHub Actions:

1. **Baseline Apply**: Full unrefreshed patch series applied to clean `mt79xx_20231229-4012a0.tar.xz` (`v7.6.7.2`).
2. **OpenWrt Standard Dry `quilt refresh`**: All patches refreshed with `-p ab --no-timestamps --no-index` (zero warnings enforced on all backported/added patches).
3. **Strict Zero-Fuzz & Bit-Identical Check**: Every single patch re-applied with `patch --fuzz=0` (**0 fuzz, 0 offset, 0 rejects**) and verified via `diff -ruN` to produce a **100% byte-for-byte identical C source tree**.
4. **C-Source Semantic Assertions**: Post-patch C source files (`pmf.c`, `sae.c`, `sta/sanity.c`, `rrm.c`, `cmm_data.c`) are directly verified to contain every critical security check and zero remaining vulnerable patterns.

---

## References & Attribution

* **Vulnerability Disclosure**: [SAEnguine: WiFi Auth Bypass (and more) on MediaTek Routers](https://subjective.work/blog/saenguine/en.html)
* **Original Author PoC Reference**: [`~paravoid/mtpoc`](https://git.sr.ht/~paravoid/mtpoc/commit/7db9974192d85d53ad88039c35a402eb7680ed8b) (commit `7db9974192d85d53ad88039c35a402eb7680ed8b` — *linked for research traceability only; exploit/PoC code is intentionally not hosted in this defensive patch repository*)
* **Upstream ImmortalWrt / OpenWrt Maintainers**: [`hanwckf`](https://github.com/hanwckf/immortalwrt-mt798x), [`Yuzhii0718`](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf), and [`chasey-dev`](https://github.com/chasey-dev/immortalwrt-mt798x-rebase)

---

## Legal & Patch-Only Redistribution Notice

This repository **does not host or redistribute MediaTek's proprietary SDK tarballs** (`mt79xx_20231229-4012a0.tar.xz` / `warp_20231229-5f71ec.tar.xz`), nor does it host third-party exploit/PoC archives or mirrored blog articles. Only defensive unified diff `.patch` files, verification logs, and SHA256 checksums are published. Please obtain base driver archives directly from the corresponding upstream repositories listed above.

---

## 繁體中文簡介

本專案提供針對 **MediaTek MT798x（MT7986 / MT7981，如 GL-MT6000 / Flint 2、Redmi AX6000、Xiaomi AX3000T 等）閉源無線驅動 `mt_wifi` SAEnguine 重大 Wi-Fi 資安漏洞** 的完整向下移植補丁包與修復指南，涵蓋 **`hanwckf`（Linux 5.4.284）**、**`Yuzhii0718`（Linux 5.4.302）** 與 **`chasey-dev`（Linux 6.12.118）** 三大主流分支。

所有 Release 補丁包皆經 OpenWrt 標準 `dry quilt refresh`、`--fuzz=0` 零偏移驗證、`diff -ruN` 位元級一致比對與最終 C 原始碼語意斷言；本倉庫採純防禦性補丁發布模式，不託管 MediaTek 閉源壓縮包與攻擊驗證腳本（PoC），可直接透過 `curl` + `sha256sum` + `tar` 模組化導入編譯流程。
