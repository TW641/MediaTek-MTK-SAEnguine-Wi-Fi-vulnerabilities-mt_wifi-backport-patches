# [MediaTek MT798x `mt_wifi` SAEnguine Wi-Fi Vulnerabilities — Modular Backport Patch Bundles (`v7.6.7.2` / `v7.6.7.3`)](https://TW641.github.io/MediaTek-MTK-SAEnguine-Wi-Fi-vulnerabilities-mt_wifi-backport-patches/)

> [!IMPORTANT]
> **商務與技術合作洽談（僅限研發與商務合作）：** 如果您有樣機寄送、樣機實測、外部研發、開發協作、開箱測試、深入評測、業務合作、商業合作或夥伴關係等相關需求，可透過我於 GitHub 公開之 Email 聯絡我（組織：[https://github.com/TW641](https://github.com/TW641)｜個人：[https://github.com/TWShiyuLiou1997](https://github.com/TWShiyuLiou1997)）。
>
> **Business & Technical Collaboration Inquiries (R&D & Commercial Only):** If you have needs related to hardware sample shipping, hands-on sample testing, external R&D, development collaboration, unboxing tests, in-depth technical reviews, business or commercial cooperation, or strategic partnerships, please reach out via the public email listed on my GitHub profiles (Organization: [https://github.com/TW641](https://github.com/TW641)｜Personal: [https://github.com/TWShiyuLiou1997](https://github.com/TWShiyuLiou1997)).

**[English](#why-this-repository-exists)** | **[Vendor Impact (GL.iNet v4.11.5)](#real-world-vendor-impact-and-timeline)** | **[繁體中文完整說明](#繁體中文完整說明)** | **[Companion Automated Firmware Builder (GL-MT6000 / Flint 2)](https://github.com/TW641/GL.iNet-GL-MT6000-Flint-2-xiaomi-ax3000t-immortalwrt-hanwckf-firmware-build)**

> **Patch-only, CI-verified, 0-fuzz / 0-offset modular security patch bundles** addressing the **SAEnguine MediaTek Wi-Fi vulnerabilities** (plus Fortify memory safety, RRM `snprintf` read overflow, QoS frame validation, and header-translated RX port-security fixes) across **3 major ImmortalWrt/OpenWrt MT798x trees** and **Linux Kernels 5.4 & 6.12**.

---

## Real-World Vendor Impact and Timeline

Beyond open-source community builds, the verified `mt_wifi` SAEnguine backport patches and engineering analysis from this effort directly supported rapid production firmware remediation by **GL.iNet**:

| Date (UTC+8) | Verifiable Milestone & Public Record |
|---|---|
| **2026-12-16 – 12-17** | Completed `mt_wifi v7.6.7.2` SAEnguine backports and `0 fuzz / 0 offset / diff -ruN` bit-identical verification across **Linux 5.4** ([Yuzhii0718 PR #11](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf/pull/11)) and **Linux 6.12.118** ([chasey-dev PR #161](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/pull/161)), and logged public tracking status in [chasey-dev Issue #157](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/issues/157). |
| **2026-12-17** | Delivered the verified dual-kernel patch sets along with `v7.6.7.2` vs. `v7.6.7.3` field stability and RF TX-power notes directly to **GL.iNet leadership & R&D**. The same day, GL.iNet leadership confirmed their engineering team was actively working on the drivers based on the provided code and targeting a firmware release within the week. |
| **2026-12-18** | GL.iNet officially released **GL-MT6000 (Flint 2) Stable Firmware `v4.11.5`**, patching the MediaTek `mt_wifi` WPA2/WPA3 security vulnerabilities ([Official Download Page](https://dl.gl-inet.com/router/mt6000/stable) \| [v4.11.5 Release Notes](https://dl.gl-inet.com/release/router/release/mt6000/4.11.5)). |

---

## Why This Repository Exists

Following the public disclosure of the **[SAEnguine Wi-Fi vulnerabilities](https://subjective.work/blog/saenguine/en.html)** affecting MediaTek's closed-source `mt_wifi` driver (used across MT7986 / MT7981 routers such as **GL.iNet GL-MT6000 / Flint 2**, **Redmi AX6000**, **Xiaomi AX3000T**, **GL-MT3000 / Beryl AX**, **GL-X3000 / Spitz AX**, **GL-XE3000 / Puli AX**, etc.), upstream trees primarily focused security updates on SDK **`v7.6.7.3`**.

However, real-world community testing on MT798x hardware documented three practical reasons many users and maintainers prefer staying on **`mt_wifi v7.6.7.2 + mt7986-fw-20240823`**:

1. **Stability regressions in `v7.6.7.3`**: Multiple MT798x users reported Wi-Fi soft-hangs (clients unable to connect or ping the gateway while some existing sessions remained alive) and high-load `iperf` throughput drops/disconnects on `7.6.7.3`, prompting rollbacks to older drivers ([Right.com.cn report #1](https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8461412&page=1#pid22545932), [Right.com.cn report #2](https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8461412&page=2#pid22655529)).
2. **Tighter driver-level TX power caps in `v7.6.7.3`**: Community testing documented that `7.6.7.3` tightens driver-level TX power limits (**2.4 GHz 22 dBm / 5 GHz 21 dBm**), altering wireless coverage behavior compared to `7.6.7.2` ([Yuzhii0718 TX power record](https://yuzhii0718.eu.org/2025/12/27/1/)).
3. **Long-term multi-client stability on `7.6.7.2 + mt7986-fw-20240823`**: Compared with early `7.6.6.1` compatibility quirks on older devices and high-power scenarios, `7.6.7.2` paired with `mt7986-fw-20240823` delivers consistently balanced long-term stability across heterogeneous Wi-Fi clients ([community stability record](https://xxs2.cn/1801/)).

This repository provides **reproducible, automated, modular patch bundles** so anyone building from `hanwckf`, `Yuzhii0718`, or `chasey-dev` can apply the **complete `7.6.7.2` security fix set** with a verified `curl` + `sha256sum` + `tar` drop-in—without maintaining brittle inline patch scripts.

---

## Supported Trees, Baseline Commits & Kernel Matrix

| Upstream Tree | Branch | Verified Baseline Commit | Linux Kernel | Target Patch Dir | Backport Strategy |
|---|---|---|---|---|---|
| **[hanwckf/immortalwrt-mt798x](https://github.com/hanwckf/immortalwrt-mt798x)** | `openwrt-21.02` | [`07a9d298`](https://github.com/hanwckf/immortalwrt-mt798x/commit/07a9d298f2bba66b1e274bf4b8b1949d920ad8d1) | **`5.4.284`** | `patches-7673/` *(7673 Kconfig shell + 7.6.7.2 tarball)* | Backport `022-fix-saenguine`, `037-3`, `038`, `041`; drop redundant `040-ap_mgmt_assoc`; full dry `quilt refresh` |
| **[Yuzhii0718/immortalwrt-mt798x-hanwckf](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf)** | `openwrt-21.02` | [`8539f125`](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf/commit/8539f125f69c7b29d50e1e0067b0acddd6833014) | **`5.4.302`** | `patches-7673/` *(7673 Kconfig shell + 7.6.7.2 tarball)* | Preserve deduplicated `022-rrm` & `023-qos`; backport `022-fix-saenguine`, `037-3`, `038`, `041`; drop redundant `040-ap_mgmt_assoc`; full dry `quilt refresh` |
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

## Pure SDK `v7.6.7.2` Driver Trio & `warp` Alignment Note

For a completely clean, unmixed **`v7.6.7.2`** driver stack on MT7986 (zero `7.6.6.1` or `7.6.7.3` tarballs left in `dl/`), pair the following three SDK `7.6.7.2` tarballs:

- **`mt_wifi`**: `mt79xx_20231229-4012a0.tar.xz`
- **`conninfra`**: `mt79xx_conninfra_20231229-f2fa25.tar.xz`
- **`warp`**: `warp_20231229-5f71ec.tar.xz`

> **Note on `chasey-dev` (`25.12`) `warp`**: Upstream commit `3c3d16d` updated `package/mtk/drivers/warp/Makefile` to `warp_20250408-5f71ec.tar.xz` (firmware & utility binary update for SDK `7.6.7.3`). Our [companion GL-MT6000 automated firmware builder](https://github.com/TW641/GL.iNet-GL-MT6000-Flint-2-xiaomi-ax3000t-immortalwrt-hanwckf-firmware-build) supports aligning `warp` back to `20231229-5f71ec` (with automated tarball diff auditing, Linux 6.12 patch dry-run verification, and `PKG_HASH` synchronization) or keeping upstream `20250408-5f71ec` selectable at workflow dispatch time.

---

## Quick Start: Modular Drop-In Usage

Download the matching bundle from **[Releases](https://github.com/TW641/MediaTek-MTK-SAEnguine-Wi-Fi-vulnerabilities-mt_wifi-backport-patches/releases)** and verify against `sha256sum.txt` before extracting.

### Option A: `hanwckf` (`openwrt-21.02`) or `Yuzhii0718` (`openwrt-21.02`)

```bash
# Example shown for hanwckf (for Yuzhii0718, swap TAG & ARCHIVE accordingly)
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

## Verified Backport PRs, Community Discussions & Field Evidence

### Upstream PRs, Commits & Issue Tracking

* **`mt_wifi v7.6.7.2` (`openwrt-21.02` / Linux Kernel 5.4) Backport PR**: [Yuzhii0718/immortalwrt-mt798x-hanwckf#11](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf/pull/11) — Verified with `0 fuzz` / `0 offset` / `diff -ruN` bit-identical equivalence and full GL-MT6000 (`mediatek/mt7986`) firmware compilation pass.
* **`mt_wifi v7.6.7.2` (`25.12` / Linux Kernel 6.12.118) Backport PR**: [chasey-dev/immortalwrt-mt798x-rebase#161](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/pull/161) — Verified with `0 fuzz` / `0 offset`, with all 16 patched C files compiled cleanly to `.o` and linked into `mt_wifi.ko` on Kernel `6.12.118`. *(Closed solely because the upstream maintainer plans to deprecate `7.6.7.2` in the next release in favor of `7.6.7.3`, not due to any technical defect; full patch diffs and compilation logs remain publicly archived on the PR.)*
* **`mt_wifi v7.6.7.3` Upstream Fix Reference**: [hanwckf/immortalwrt-mt798x@`07a9d298`](https://github.com/hanwckf/immortalwrt-mt798x/commit/07a9d298f2bba66b1e274bf4b8b1949d920ad8d1)
* **Public Technical Discussion & Status Tracking**: [chasey-dev/immortalwrt-mt798x-rebase#157](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/issues/157)

### Vendor Forum & Official Release Context (GL.iNet MT798x Ecosystem)

* **Official GL-MT6000 (Flint 2) `v4.11.5` Security Release (2026-12-18)**: [Official Stable Download Page](https://dl.gl-inet.com/router/mt6000/stable) & [v4.11.5 Release Notes](https://dl.gl-inet.com/release/router/release/mt6000/4.11.5) *(patched `mt_wifi` WPA2/WPA3 vulnerabilities following direct patch sharing on 2026-12-17)*
* Open-source driver firmware (`v4.11.x-op25`) confirmed unaffected by `will.qiu`: [GL.iNet Forum #73842/51](https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842/51)
* Closed-source MediaTek driver response for MT6000 (Flint 2), MT3000 (Beryl AX), X3000 (Spitz AX), XE3000 (Puli AX) by `bruce`: [GL.iNet Forum #73842/32](https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842/32) & [GL.iNet Forum #73842/54](https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842/54)

### Community Field Evidence (`v7.6.7.2` vs `v7.6.7.3`)

* `v7.6.7.3` Wi-Fi soft-hang & high-load `iperf` disconnect reports: [Right.com.cn #22545932](https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8461412&page=1#pid22545932) & [Right.com.cn #22655529](https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8461412&page=2#pid22655529)
* `v7.6.7.2 + fw-20240823` long-term multi-client stability test notes: [xxs2.cn/1801](https://xxs2.cn/1801/)
* `v7.6.7.3` tighter driver TX power caps (2.4 GHz 22 dBm / 5 GHz 21 dBm) documentation: [yuzhii0718.eu.org/2025/12/27/1](https://yuzhii0718.eu.org/2025/12/27/1/)

### Vulnerability Disclosure & Companion Builder

* **Vulnerability Disclosure**: [SAEnguine: WiFi Auth Bypass (and more) on MediaTek Routers](https://subjective.work/blog/saenguine/en.html)
* **Original Author PoC Reference**: [`~paravoid/mtpoc`](https://git.sr.ht/~paravoid/mtpoc/commit/7db9974192d85d53ad88039c35a402eb7680ed8b) (commit `7db9974192d85d53ad88039c35a402eb7680ed8b` — *linked for research traceability only; exploit/PoC code is intentionally not hosted in this defensive patch repository*)
* **Automated GL-MT6000 (Flint 2) Firmware Builder (One-Click Consumption of These Bundles)**: [TW641/GL.iNet-GL-MT6000-Flint-2-xiaomi-ax3000t-immortalwrt-hanwckf-firmware-build](https://github.com/TW641/GL.iNet-GL-MT6000-Flint-2-xiaomi-ax3000t-immortalwrt-hanwckf-firmware-build)
* **Upstream ImmortalWrt / OpenWrt Maintainers**: [`hanwckf`](https://github.com/hanwckf/immortalwrt-mt798x), [`Yuzhii0718`](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf), and [`chasey-dev`](https://github.com/chasey-dev/immortalwrt-mt798x-rebase)

---

## Legal & Patch-Only Redistribution Notice

This repository **does not host or redistribute MediaTek's proprietary SDK tarballs** (`mt79xx_20231229-4012a0.tar.xz` / `warp_20231229-5f71ec.tar.xz`), nor does it host third-party exploit/PoC archives or mirrored blog articles. Only defensive unified diff `.patch` files, verification logs, and SHA256 checksums are published. Please obtain base driver archives directly from the corresponding upstream repositories listed above.

---

## 繁體中文完整說明

### 專案定位與背景

針對公開披露的 **[MediaTek 閉源無線驅動 `mt_wifi` SAEnguine 重大資安漏洞](https://subjective.work/blog/saenguine/en.html)**（涵蓋 **GL.iNet GL-MT6000 / Flint 2**、**Redmi AX6000**、**Xiaomi AX3000T**、**GL-MT3000 / Beryl AX**、**GL-X3000 / Spitz AX**、**GL-XE3000 / Puli AX** 等 MT7986 / MT7981 機型），上游開發者主要將安全更新集中於 SDK **`v7.6.7.3`**。

然而根據 MT798x 社群長期實機測試，仍有三大實務原因促使進階用戶與維護者選擇停留在 **`mt_wifi v7.6.7.2 + mt7986-fw-20240823`**：

1. **`v7.6.7.3` 的社群穩定性回歸**：多名用戶回報升級 `7.6.7.3` 後出現 Wi-Fi 連線假死（無法連線或 ping 通閘道，但部分既有連線仍可流通）以及 `iperf` 高負載打流斷流而被迫回退（[恩山回報 #1](https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8461412&page=1#pid22545932)、[恩山回報 #2](https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8461412&page=2#pid22655529)）。
2. **`v7.6.7.3` 射頻發射功率策略收斂**：實測紀錄顯示 `7.6.7.3` 驅動層對發射功率做了更嚴格收斂（**2.4GHz 22 dBm / 5GHz 21 dBm**），影響既有覆蓋表現（[Yuzhii0718 功率測試紀錄](https://yuzhii0718.eu.org/2025/12/27/1/)）。
3. **`v7.6.7.2 + fw-20240823` 的多終端長期穩定度**：相較早期 `7.6.6.1` 在舊裝置與高功率場景的相容性問題，實測顯示 `7.6.7.2 + fw-20240823` 在跨品牌終端長時間運行下最為均衡穩定（[社群實測紀錄](https://xxs2.cn/1801/)）。

本專案專為 **`hanwckf`（Linux `5.4.284`）**、**`Yuzhii0718`（Linux `5.4.302`）** 與 **`chasey-dev`（Linux `6.12.118`）** 三大主流分支提供 **全自動 CI 建置、零偏移（`0-fuzz / 0-offset`）、`diff -ruN` 位元級一致驗證** 的模組化 `v7.6.7.2` 資安補丁包，並同步補齊 Fortify RSNXE 緩衝區檢查（`037-3`）、RRM `snprintf` 溢位修復（`038`）、QoS 幀驗證（`039` / `023-qos`）與 Header-Translated RX 埠安全綁定（`041`）。

### 原廠實戰修補實績、實編驗證與連動倉庫

* **GL.iNet 原廠量產韌體修補實績（2026-12-17 → 12-18）**：於 2026 年 12 月 17 日將雙核心驗證補丁與驅動穩定性／射頻分析報告交付予 **GL.iNet 管理層與研發團隊**，當日獲原廠高層確認研發團隊正基於所提供程式碼推進驅動修補；隔日（12 月 18 日）原廠正式釋出 **GL-MT6000 (Flint 2) `v4.11.5`** 穩定版資安修復韌體（[官方韌體下載頁](https://dl.gl-inet.com/router/mt6000/stable)｜[v4.11.5 Release Notes](https://dl.gl-inet.com/release/router/release/mt6000/4.11.5)）。
* **Linux 5.4 (`openwrt-21.02`) 向下移植實編通過**：[Yuzhii0718 PR #11](https://github.com/Yuzhii0718/immortalwrt-mt798x-hanwckf/pull/11)（於 GL-MT6000 `mediatek/mt7986` 完成完整韌體編譯）。
* **Linux 6.12.118 (`25.12`) 向下移植實編通過**：[chasey-dev PR #161](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/pull/161)（全數 16 支修補 C 檔案編譯為 `.o` 並乾淨連結為 `mt_wifi.ko`；該 PR 僅因上游規劃於下一版移除 `7.6.7.2` 而關閉，非補丁技術問題，完整 patch 與驗證紀錄仍保留於頁面）。
* **社群追蹤與原廠論壇脈絡**：[chasey-dev Issue #157](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/issues/157)、GL.iNet 論壇確認開源驅動 `v4.11.x-op25` 不受影響（[#73842/51](https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842/51)）與閉源機型修補評估（[#73842/32](https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842/32)、[#73842/54](https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842/54)）。
* **一鍵雲端自動化編譯（GL-MT6000 / Flint 2 專用）**：如需直接將本倉庫 Release 補丁包導入 GitHub Actions 一鍵產出純血 `7.6.7.2` 三件套韌體，請前往連動倉庫 **[TW641/GL.iNet-GL-MT6000-Flint-2-xiaomi-ax3000t-immortalwrt-hanwckf-firmware-build](https://github.com/TW641/GL.iNet-GL-MT6000-Flint-2-xiaomi-ax3000t-immortalwrt-hanwckf-firmware-build)**。

> **法律與純補丁聲明**：本倉庫採純防禦性 `.patch` 發布模式，**不託管 MediaTek 閉源壓縮包、第三方漏洞攻擊驗證腳本（PoC）或轉載原文**，請自上述官方上游倉庫取得基礎驅動壓縮包後套用本專案補丁。
