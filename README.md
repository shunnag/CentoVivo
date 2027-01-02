# CentoVivo

[![Download Latest Release](https://img.shields.io/github/v/release/shunnag/CentoVivo?label=Download%20Latest&style=for-the-badge&color=0066cc)](https://github.com/shunnag/CentoVivo/releases/latest)
[![Platform](https://img.shields.io/badge/macOS-27.3%2B%20Apple%20Silicon-black?style=for-the-badge&logo=apple)](#system-requirements)
[![Zero-ROM](https://img.shields.io/badge/Distribution-Zero--ROM%20Clean-2ea043?style=for-the-badge)](#zero-rom-policy--legal-disclaimer)

> **日本語** | [English](#english)

---

## 日本語

**CentoVivo** (`dev.soba.CentoVivo`) は、Apple Silicon 搭載 Mac（**macOS 27.3 以降**）向けにゼロから設計・実装されたネイティブ **XG / Poly-VL / Multi-SG / MU2000** 統合シンセサイザー＆ DAW プラグインスイートです。

このリポジトリ（`shunnag/CentoVivo`）は **Apple 公証済みバイナリ配布（Releases）・ユーザーマニュアル・不具合／未確認 ROM 報告（Issues）・Sparkle 2 自動アップデート配信** のための公開配布リポジトリです（ソースコードはプライベートリポジトリで管理されています）。

### 主な特徴

- **スタンドアロン XG ワークステーション (`CentoVivo.app`)**: 実機 MU2000EX（`DM113Z-5BL3`・`1.80:1` / 厳密 `7:4` ドット縦横比）完全準拠のバックライト Retina LCD（`MODERN`/`ERA`・`SG2` インジケータ、`4C 06` 文字＋`4C 07` 16×16 部分差分ビットマップ同時共存、Roland `45` 10 ページ対応、HD44780U `¥`/`→`/`←` 表示、3.000 s 独立タイムアウト・60 Hz 軽量ポーリング・固定 `200×48 pt` ゼロジッターレイアウト・Classic/Composite/XG2006LE ＆ AUv3 対応）、リアルタイム 16 パートマトリクス、SMF/RMI プレイヤー、32-bit Float WAV 書き出し、メニューバー常駐モードを搭載。
- **当時再現 (1990s Era) vs 現代 Apple Silicon (Modern DSP) ライブ切替 ＆ Apple Silicon 超高速・ゼロドロップアウト描画**: 厳密 0-ULP の実機相当パスと、Float64 / ARM NEON 32 タップ Kaiser-Sinc・ZDF-SVF・16ch Hadamard FDN リバーブ・4× オーバーサンプル FX・True-Peak マスタリングを再生中も無クリック切替できます（アプリ・AUv3・AUv2・VST3 共通）。CoreAudio Audio Workgroup 並列処理・SoA SIMD・Apple AMX 8 バスミキサーにより、`96 kHz / 64 frames` 64 パート高負荷再生やウィンドウ切替時でも音切れゼロの低遅延動作を実現し、複数 DAW インスタンス間の 32 MB ROM 共有およびオーディオデバイス着脱・スリープ復帰からの自動リカバリに対応します。
- **ネイティブ Zero-CPU MU2000EX（全 158 種 SWP30B MEG FX・全モード切替・QS300・LCD 表示対応）＆ 次世代 CentoVivo SG2 歌唱エンジン**: 自己吸い出し実機 MU2000 / MU2000EX ROM 向けの Zero-CPU ネイティブエンジン（約 60 ms 冷間起動）は、全 158 種（Stock 139 種）の SWP30B MEG エフェクト＆ 5 バンド Master EQ・リアルタイムコントローラー→FX 変調・XG / MU Basic / GM1 / GM2 / GS / SC-88 / TG300B / C/M モード切替（リセット無し GS/SC-88/GM2 自動判定＆手動 Tone Mode セレクタ対応）・QS300 ユーザーボイス・XG / Roland LCD テキスト＆16×16 ビットマップ表示に完全対応。さらに正規 S-YXG100 Plus ユーザー向けに有声ゲート付き Fant 高域強調・4.3 kHz オプティカル・ディエッサー・8.7 ms 音素クロック・±0.92c 高精度調律・豊かな合唱ハミングを備えた **CentoVivo SG2 Next-Gen** を搭載（自動 / SG Classic 1998 / SG2 切替可）。実機 Windows `Sxgpvknl.vxd` 対比 0-LSB ビット完全一致検証済みの Poly-VL（VL70-m）および単音 VL（`Sxgvlknl.vxd`）にも対応。
- **パブリックドメイン 64 パート名曲デモ全 12 曲同梱（Grand V4.1 フルショーケース・自動更新対応）**: Ultimate プロファイル解放時に、*BWV 147 主よ、人の望みの喜びよ*（日本語／ドイツ語）に加え、*アメイジング・グレイス*・シューベルト *アヴェ・マリア* D.839・*南部俵積み唄*・*さくらさくら*（1888 原典）・*荒城の月*（全 4 番）・*仰げば尊し*・*蛍の光*・*故郷*・*浜辺の歌*・*春の小川*（1912 文語体原詞）の全 12 曲（64 パート・MU2000EX Insertion 1〜4 全 48 スロット＆5 バンド Master EQ・44 種／140 フレームの 7:4 実機比専用ドット絵スイート＆99.7%–99.8% 文字＋ドット絵同時表示コレオグラフィ・SG2 Modern／SG Classic 1998 両対応）を自動配置・SHA-256 更新します。
- **全 3 形式の DAW プラグインをアプリに自己完結同梱**:
  - **Audio Unit v3** (`CentoVivoAU.appex` — Logic Pro / GarageBand / MainStage 対応): `CentoVivo.app` を配置して起動するだけで自動的に有効化されます。
  - **Audio Unit v2** (`CentoVivo.component` — `Soba: CentoVivo`) ＆ **VST3** (`CentoVivo.vst3` — ベンダー `soba.dev`、Cubase / Ableton Live / Studio One / Reaper 等対応): `CentoVivo.app` 内に署名済みで同梱されており、**`CentoVivo → 設定 (⌘,) → プラグイン`** からワンクリックで導入・更新できます。
  - **CoreMIDI 仮想ポート (`CentoVivo`)**: 外部 MIDI プレイヤーや DOSBox / ScummVM 等から最大 64 パート（Port A–D）で使用可能。
- **最大 10 プロファイルを自動解放**: お手持ちの正規 Yamaha S-YXG インストーラー（S-YXG100PVL / S-YXG100plus / S-YXG2006LE / S-YXG50 / S-YXG70 / S-YG20 等）や自己吸い出し MU2000 / MU2000EX 実機 ROM をローカルで取り込むことで、`CentoVivo Ultimate XG`・`MU2000 EX + VL/SG`・`究極ハイブリッド` 等の全プロファイルが自動解放されます。Stock MU2000 実機オーナーは、実機から自己吸い出しした 32 MB 波形 ROM（`IC49/50/53/54`）とヤマハ公式 **MU2000 EX R1 (Ver 2.01)** アップデータ（`mu2r1_uw.zip` / `mu2r1_sw.zip` / `.ydl`）を組み合わせることで、**実機を書き換えるリスクなしに** MU2000EX v2.01 を安全に解放できます。
- **Developer ID 署名・Apple 公証済み ＆ Sparkle 2 自動アップデート内蔵**: 公式 DMG は Apple 公証済み（`Notarized Developer ID`）のため、Gatekeeper を迂回せずそのまま起動できます。メニューバーの **CentoVivo → アップデートを確認…** または **設定 (`⌘,`)** から Ed25519 署名検証済みの自動アップデートを受信できます。**AUv3** はアプリ本体と同時に自動更新され、**AUv2 / VST3** は次回起動時のプラグインバージョンガードによりワンクリックで最新版へ更新できます。

### 動作環境

| 項目 | 要件 |
|---|---|
| **OS** | **macOS 27.3 以降** |
| **CPU** | **Apple Silicon 専用（M1 / M2 / M3 / M4 / M5 / M6 — `arm64`）** |
| **空き容量** | 約 100 MB（アプリ＋内蔵プラグイン）＋ 音源 Vault 用に 50〜150 MB 推奨 |
| **対応言語** | 日本語・英語・簡体字中国語・繁体字中国語・韓国語・ドイツ語・フランス語・スペイン語 |

### クイックスタート

1. **[GitHub Releases（最新版）](https://github.com/shunnag/CentoVivo/releases/latest)** から `CentoVivo-<version>-arm64.dmg` をダウンロードします。
2. DMG を開き（**`CentoVivo.app`** と **`Applications`** ショートカットのみのクリーン構成）、**`CentoVivo.app`** を **`Applications`** フォルダへドラッグ＆ドロップします。
3. CentoVivo を起動し（Apple 公証済みのため通常どおり開けます）、初回セットアップ画面でお手持ちの正規 S-YXG インストーラーまたは自己吸い出し MU2000 ROM を含むフォルダを指定します。
4. DAW で使う場合、**AUv3** はそのまま自動有効化されます。**AUv2 / VST3** を導入するには **CentoVivo → 設定 (`⌘,`) → プラグイン → インストール** をワンクリックします。

詳しい手順・検証方法・トラブルシューティングは **[`INSTALL.md`（日本語インストールガイド）](INSTALL.md)** をご覧ください。

### 未確認 ROM の報告 ＆ 不具合報告

- 未確認の S-YXG / MU2000 ROM リビジョンが検出された場合は、アプリ内のレポートシートから **ROM バイト列を 0 バイトも含まない** プライバシー安全な Markdown レポートをコピーし、[Issues（Unrecognized ROM / Variant Report）](https://github.com/shunnag/CentoVivo/issues/new/choose) へご報告いただけます。
- **厳守事項**: Issue には **ROM・`.tbl`・`.vxd`・`.dll`・`.sys`・`.bin`・インストーラーファイルを絶対に添付しないでください。**

---

<a id="english"></a>

## English

**CentoVivo** (`dev.soba.CentoVivo`) is an Apple Silicon native **XG / Poly-VL / Multi-SG / MU2000** synthesizer workstation and DAW plugin suite built for **macOS 27.3 or later**.

This repository (`shunnag/CentoVivo`) is the official public distribution hub for **Developer ID signed & Apple-notarized macOS binary releases, installation manuals, Sparkle 2 automatic updates, and community issue tracking** (the application source code is maintained separately in a private repository).

### Highlights

- **Standalone XG Workstation (`CentoVivo.app`)**: Hardware-exact Yamaha MU2000EX (`DM113Z-5BL3`, `1.80:1` panel / exact `7:4` dot AR) backlit Retina LCD (with live `MODERN`/`ERA` and `SG2` indicators, simultaneous `4C 06` text + `4C 07` partial-diff 16×16 bitmap coexistence, Roland `45` 10-page support, HD44780U `¥`/`→`/`←` glyph mapping, independent 3.000 s lifecycles, 60 Hz lightweight polling, locked `200×48 pt` zero-jitter layout, and Classic/Composite/XG2006LE + AUv3 LCD support), real-time 16-part matrix, SMF/RMI player, 32-bit float WAV offline rendering, and optional Menu Bar resident mode.
- **Live Synthesis Architecture Switching (Authentic 1990s Era vs. Apple Silicon Modern) & Zero-Dropout Apple Silicon Engine**: Click-free live switching between strict 0-ULP 1990s DSP and Float64/NEON 32-tap Kaiser-Sinc, audio-rate ZDF-SVF, 16-channel Hadamard FDN studio reverb, 4× oversampled FX & True-Peak mastering across Standalone, AUv3, AUv2, and VST3. Powered by CoreAudio Audio Workgroup parallelism, SoA SIMD voice kernels, and Apple AMX 8-bus mixing for zero-dropout low-latency 64-part `96 kHz / 64-frame` playback even across window switches, with multi-instance ROM sharing and automatic CoreAudio hot-plug & sleep/wake recovery.
- **Native Zero-CPU MU2000EX (Complete 158-FX SWP30B MEG, Full Mode Switching, QS300 & LCD Display), CentoVivo SG2 Singing & Bit-Exact VL70-m**: Pure native Zero-CPU SWP30 + SWP30B MEG DSP for self-dumped MU2000 / MU2000EX hardware ROMs (~60 ms cold boot) featuring all 158 EX (139 Stock) MEG effects & 5-band Master EQ, real-time controller-to-FX modulation, complete XG / MU Basic / GM1 / GM2 / GS / SC-88 / TG300B / C/M mode switching (with reset-less GS/SC-88/GM2 auto-detection & manual Tone Mode selector), QS300 User Voices, and XG / Roland LCD letter & 16×16 bitmap display. Also includes the license-gated **CentoVivo SG2 Next-Gen** singing engine with voiced-gated Fant HPC, 7.2 kHz fricative LP, split-band 4.3 kHz optical de-esser, 8.7 ms phoneme clock, ±0.92c pitch tuning, and richer choral humming (Auto / SG Classic 1998 / SG2), alongside 0-LSB bit-exact verified VL70-m Poly-VL (`Sxgpvknl.vxd`) and S-YXG100 Plus/PLY Mono-VL (`Sxgvlknl.vxd`).
- **All 12 Built-in 64-Part Public-Domain Masterpieces (Grand V4.1 Showcase)**: Automatically installed and SHA-256 auto-refreshed on launch when Ultimate unlocks — *BWV 147 Jesu, Joy of Man's Desiring* (JP & DE) plus 10 64-part anthology works (*Amazing Grace*, Schubert *Ave Maria* D. 839, *Nanbu Tawarazumi-uta*, *Sakura* 1888 Urtext, *Kojo no Tsuki* complete 4 verses, *Aogeba Totoshi*, *Hotaru no Hikari*, *Furusato*, *Hamabe no Uta*, and *Haru no Ogawa* 1912 *bungotai*) featuring MU2000EX Insertion 1–4 (48/48 slots), 5-Band Master EQ, real-time Controller→FX modulation, and upgraded MU2000EX LCD choreography (44 bespoke 7:4 dot-art suites / 140 frames, 99.7%–99.8% simultaneous Letter+Bitmap coverage).
- **Self-Contained DAW Plugin Suite**:
  - **Audio Unit v3** (`CentoVivoAU.appex` — Logic Pro, GarageBand, MainStage): Activates automatically from `CentoVivo.app`.
  - **Audio Unit v2** (`CentoVivo.component` — `Soba: CentoVivo`) & **VST3** (`CentoVivo.vst3` — Vendor `soba.dev`, Cubase, Ableton Live, Studio One, Reaper, etc.): Embedded inside `CentoVivo.app` and installed/updated in **1 click** from **`CentoVivo → Settings (⌘,) → Plugins`**.
  - **CoreMIDI Virtual Port (`CentoVivo`)**: Up to 64 parts (Ports A–D) for external MIDI players, DOSBox, ScummVM, and hardware controllers.
- **Automatic Local Sound Unlock (Up to 10 Profiles)**: Import your own licensed Yamaha S-YXG installers and/or self-dumped MU2000 / MU2000EX hardware ROMs locally to unlock matching synthesis engines, including `CentoVivo Ultimate XG`, `MU2000 EX + VL/SG`, and `Ultimate Hybrid`. Stock MU2000 owners can combine their 4 self-dumped 32 MB hardware Wave ROMs (`IC49/50/53/54`) with Yamaha's official **MU2000 EX R1 (Ver 2.01)** updater (`mu2r1_uw.zip`, `mu2r1_sw.zip`, or `.ydl`) to safely unlock full MU2000EX v2.01 **without flashing real hardware**.
- **Developer ID Signed, Apple Notarized & Built-in Sparkle 2 Auto-Updates**: Official releases are Apple notarized (`Notarized Developer ID`) and open normally without bypassing Gatekeeper. Check for Ed25519-verified updates via **CentoVivo → Check for Updates…** or enable automatic checks in **Settings (`⌘,`)**. **AUv3** updates automatically with `CentoVivo.app`, while **AUv2** and **VST3** are automatically detected on next launch and updated in **1 click** via the built-in plugin version guard.

<a id="system-requirements"></a>

### System Requirements / 動作環境

| Requirement | Specification |
|---|---|
| **OS** | **macOS 27.3 or later** |
| **Processor** | **Apple Silicon only (M1 / M2 / M3 / M4 / M5 / M6 — `arm64`)** |
| **Disk Space** | ~100 MB for the app & embedded plugins + 50–150 MB recommended for imported assets |
| **Languages** | Japanese, English, Simplified Chinese, Traditional Chinese, Korean, German, French, Spanish |

### Quick Start

1. Download `CentoVivo-<version>-arm64.dmg` from **[GitHub Releases (Latest)](https://github.com/shunnag/CentoVivo/releases/latest)**.
2. Open the DMG (a clean 2-item disk image containing only **`CentoVivo.app`** and the **`Applications`** shortcut) and drag **`CentoVivo.app`** into **`Applications`**.
3. Launch CentoVivo (Apple notarized — opens directly) and select the folder containing your own licensed S-YXG installers and/or self-dumped MU2000 ROMs on the First-Run setup screen.
4. For DAW use, **AUv3** activates automatically from `CentoVivo.app`; to install **AUv2** and **VST3**, open **`CentoVivo → Settings (⌘,) → Plugins`** and click **Install**.

For full instructions, verification commands, DAW setup, and uninstallation, see **[`INSTALL.en.md` (English Installation Guide)](INSTALL.en.md)**.

### Bug Reports & Unrecognized ROM Reports

- Encountered a bug or an unrecognized ROM revision? Open an issue at **[GitHub Issues](https://github.com/shunnag/CentoVivo/issues/new/choose)**.
- For unrecognized ROMs, use CentoVivo's built-in **Copy Report** button, which exports only metadata, byte size, SHA-256 hash, and the first 16 header bytes (**0 ROM bytes** and no personal user paths).
- **Never attach ROM, `.tbl`, `.vxd`, `.dll`, `.sys`, `.bin`, or installer files to any GitHub Issue.**

---

<a id="zero-rom-policy--legal-disclaimer"></a>

## Zero-ROM Policy & Legal Disclaimer / ゼロ ROM ポリシーと法的免責事項

- **Zero Copyrighted Assets Included**: No Yamaha ROMs, firmware images, waveform tables, Windows drivers, or copyrighted Yamaha sample MIDI files are included in this repository or in any distributed binary. You must provide your own legally obtained S-YXG installers or self-dumped MU2000 / MU2000EX hardware ROMs locally at runtime.
- **Unofficial / Non-Affiliation**: CentoVivo is an independent, unofficial project and is **not** affiliated with, endorsed by, or supported by Yamaha Corporation, Steinberg Media Technologies GmbH, or Apple Inc. Yamaha, XG, MU2000, S-YXG, VST, Audio Units, Apple, and macOS are trademarks of their respective owners.
- **Software Provided "AS IS"**: Distributed without warranty of any kind. See [`LICENSE.md`](LICENSE.md) for binary distribution terms and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for third-party open-source licenses (`tarboh/S-MU2000` BSD-3-Clause, MAME individual BSD-3-Clause device files, `sparkle-project/Sparkle 2.11.1` MIT + external licenses).

## Documentation Index / ドキュメント一覧

- [`INSTALL.md`](INSTALL.md) — 日本語インストール・アップデート・DAW 導入ガイド
- [`INSTALL.en.md`](INSTALL.en.md) — English Installation, Updates & DAW Setup Guide
- [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) — Third-Party Open-Source Licenses & Trademark Disclaimers
- [`LICENSE.md`](LICENSE.md) — CentoVivo Binary Distribution License & Terms of Use
- [Releases](https://github.com/shunnag/CentoVivo/releases) — Official Signed & Notarized macOS Downloads
- [Issues](https://github.com/shunnag/CentoVivo/issues) — Bug Reports & Unrecognized ROM Reports
