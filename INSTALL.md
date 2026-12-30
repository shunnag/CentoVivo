# CentoVivo インストールガイド

> English guide: [`INSTALL.en.md`](INSTALL.en.md)  
> ダウンロード（最新版 Releases）: [https://github.com/shunnag/CentoVivo/releases](https://github.com/shunnag/CentoVivo/releases)  
> 不具合報告・未確認 ROM 報告（Issues）: [https://github.com/shunnag/CentoVivo/issues](https://github.com/shunnag/CentoVivo/issues)

**CentoVivo** (`dev.soba.CentoVivo`) は、Apple Silicon 搭載 Mac 向けのネイティブ XG / Poly-VL / Multi-SG / MU2000 統合シンセサイザー＆ DAW プラグインスイートです。  
[GitHub Releases](https://github.com/shunnag/CentoVivo/releases) から Apple 公証済みディスクイメージ（`CentoVivo-<version>-arm64.dmg`）をダウンロードし、**`CentoVivo.app` を `Applications` へドラッグ＆ドロップするだけ** でインストールが完了します。

---

## 1. 動作環境

| 項目 | 要件 |
|---|---|
| **OS** | **macOS 27.3 以降** |
| **CPU** | **Apple Silicon 専用（M1 / M2 / M3 / M4 / M5 / M6 — `arm64`）** |
| **空き容量** | 約 100 MB（アプリ＋内蔵プラグイン）＋ 音源 Vault 用に 50〜150 MB 推奨 |
| **DAW プラグイン形式** | Audio Unit v3 (`.appex`) / Audio Unit v2 (`.component`) / VST3 (`.vst3`) |
| **対応言語** | 日本語・英語・簡体字中国語・繁体字中国語・韓国語・ドイツ語・フランス語・スペイン語 |
| **署名・公証** | Apple Developer ID 署名・Apple 公証（`Notarized Developer ID`）・チケットステープル済み |
| **自動アップデート** | Sparkle 2（`2.11.1`）内蔵（Ed25519 署名検証対応） |

> **ゼロ著作権配布ポリシー**: `CentoVivo.app` および同梱プラグインには、ヤマハ株式会社の著作権保護された ROM やサンプル MIDI は **1 バイトも含まれていません**。お手持ちの正規 S-YXG インストーラー、またはご自身が所有する実機 MU2000 / MU2000EX から吸い出した ROM データを初回起動時に取り込むことでシンセエンジンがアンロックされます。利用条件は [`LICENSE.md`](https://github.com/shunnag/CentoVivo/blob/main/LICENSE.md)、サードパーティ OSS ライセンス一覧および商標表示は [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) をご覧ください。

---

## 2. DMG のダウンロードとドラッグ＆ドロップインストール

### ステップ 1: ダウンロードと整合性確認（任意・推奨）

[https://github.com/shunnag/CentoVivo/releases](https://github.com/shunnag/CentoVivo/releases) の最新リリースから `CentoVivo-<version>-arm64.dmg`（および検証用 `CentoVivo-<version>-arm64.dmg.sha256`）をダウンロードします。  
同じフォルダに両ファイルがある場合、ターミナルで改ざん・破損がないか確認できます。

```sh
shasum -a 256 -c CentoVivo-1.3.0-arm64.dmg.sha256
# CentoVivo-1.3.0-arm64.dmg: OK
```

### ステップ 2: マウント＆ドラッグ＆ドロップ

1. **`CentoVivo-<version>-arm64.dmg`** をダブルクリックして開きます。
2. ウィンドウには **`CentoVivo.app`** と **`Applications`** ショートカットの 2 項目のみが表示されます。左側の **`CentoVivo.app`** を右側の **`Applications`** フォルダへドラッグ＆ドロップします。
3. コピーが完了したら、Finder のサイドバーまたはデスクトップの **CentoVivo** ボリュームを取り出し（イジェクト）します。

> **自己完結パッケージ**: `CentoVivo.app` の内部には **AUv3** 拡張 (`Contents/PlugIns/CentoVivoAU.appex`) に加え、署名済みの **AUv2** (`CentoVivo.component`) および **VST3** (`CentoVivo.vst3`) が `Contents/Resources/DAWPlugIns/` に同梱されています。**DMG を取り出した後でも**、アプリの設定画面からいつでもワンクリックで DAW プラグインを導入・更新できます。

---

## 3. 初回起動と Apple 公証（Notarization）

公式リリースとして配布される `CentoVivo-<version>-arm64.dmg` および `CentoVivo.app`（内蔵 AUv3 / AUv2 / VST3 / `Sparkle.framework` を含む）はすべて **Apple Developer ID 署名＋Apple 公証（`Notarized Developer ID`）＋公証チケットのステープル** が完了しています。

- `/Applications/CentoVivo.app` を通常どおり **ダブルクリック** して起動できます。
- 初回起動時に macOS 標準の「インターネットからダウンロードされたアプリケーションです。開いてもよろしいですか？」という確認が表示されたら **「開く」** をクリックしてください。
- **Gatekeeper の迂回操作や隔離属性（`com.apple.quarantine`）の解除は不要です。** 万一「開発元を確認できない」「破損している」などの警告が表示された場合は、Gatekeeper を迂回せず [公式 Releases](https://github.com/shunnag/CentoVivo/releases) から再ダウンロードし、SHA-256 チェックサムをご確認ください。

### 署名・公証状態の検証（任意）

```sh
codesign --verify --deep --strict --verbose=2 /Applications/CentoVivo.app
xcrun stapler validate /Applications/CentoVivo.app
spctl -a -t exec -vv /Applications/CentoVivo.app
# source=Notarized Developer ID

spctl -a -t open --context context:primary-signature -vv CentoVivo-1.3.0-arm64.dmg
# source=Notarized Developer ID
```

---

## 4. 初回セットアップ画面からの音源導入

初回起動時（音源未導入時）は **「CentoVivo へようこそ」** セットアップ画面が表示されます。

1. **音源フォルダをドロップまたは選択 (`⌘I`)**
   - お手持ちの以下のファイルを含む親フォルダをそのままドラッグ＆ドロップ（または **「フォルダを選択…」**）してください。サブフォルダや圧縮アーカイブ内も再帰的に自動探索されます。
     - **Yamaha S-YXG シリーズ**: `.exe` / `.cab` / `data1.hdr`＋`.cab` / `.z` / `.iso` / `.zip` / `.tbl` / `.vxd` / `.dll` / `.sys`
     - **実機吸い出し MU2000 / MU2000EX ROM**: `mu2000_flash.bin`（または Stock `IC24`＋`IC25`、あるいはヤマハ公式 **MU2000 EX R1 (Ver 2.01)** アップデータ `mu2r1_uw.zip` / `mu2r1_sw.zip` / `.ydl`）および **所有実機から自己吸い出しした 32 MB 波形 ROM 4 ファイル**（`IC49` / `IC50` / `IC53` / `IC54`: `xv364a0.ic49`, `xv365a0.ic50`, `xw848a0.ic53`, `xw849a0.ic54`）
       - **実機を書き換えずに MU2000EX v2.01 を安全に解放**: Stock MU2000 実機オーナーは、実機フラッシュ書き換えによる故障リスクを負うことなく、自己吸い出し済み 32 MB 波形 ROM 4 ファイル＋公式 EX R1 アップデータ（一括導入・Stock v1.01 導入後の追加ドロップ・アップデータ先行導入後の波形 ROM 追加・または `part2` `.ydl`＋Stock `IC24/IC25` のいずれの順序にも対応）から EX v2.01 プログラム ROM をビット完全一致で復元できます。
       - **実機波形 ROM 必須ポリシー**: アップデータ単体では波形データを含まないため、MU2000EX 音源はアンロックされません（必ず所有実機から自己吸い出しした 32 MB 波形 ROM 4 ファイルおよび自己吸い出し同意が必要です）。MU1000 / MU128 / EX v2.00 等の非対応 `.ydl` は安全に拒否されます。
2. **所有・利用確認シートに同意**
   - 検出された音源種別に応じて確認項目が表示されます（S-YXG 正規ユーザー確認／所有実機 MU2000 からの自己吸い出し確認／Yamaha 非公式・無保証確認）。すべて確認のうえ **「インポート開始」** をクリックします。
3. **自動検証・プロファイル解放**
   - **自動検証・プロファイル解放**: SHA-256 による整合性検証と品質ランキングを経て、利用可能なプロファイル（最大 10 プロファイル：`CentoVivo Ultimate XG`、`MU2000 EX + VL/SG`、`究極ハイブリッド`、`S-YXG100PVL`、`S-YXG100plus`、`S-YXG2006LE`、`S-YXG50 VSTi`、`S-YXG50 WDM`、`S-YXG70`、`S-YG20`）が自動解放されます。MU2000 / MU2000EX は全 158 種 SWP30B MEG エフェクト・XG / MU Basic / GM1 / GM2 / GS (TG300B) / C/M モード切替・QS300 ユーザーボイス・LCD テキスト＆16×16 ビットマップ表示を備えた Zero-CPU ネイティブエンジンで高速動作し、S-YXG100 Plus / PLY の単音 VL（`Sxgvlknl.vxd`）も自動稼働します。
   - **合成アーキテクチャ ＆ SG2 歌唱エンジン切替**: **設定 (`⌘,`) → オーディオ**（および LCD 上部ピル / DAW プラグイン）から **当時再現 (1990s)** と **現代 Apple Silicon (Modern)** を無クリック切替でき、正規 S-YXG100 Plus 導入済み環境では **SG 歌唱エンジン**（自動 / SG Classic 1998 / SG2 Next-Gen）を選択できます。
   - **Ultimate 有効化時の内蔵 64 パートデモ曲全 12 曲の自動配置＆自動読み込み**: `CentoVivo Ultimate XG` または `究極ハイブリッド` が解放されると、アプリ同梱のパブリックドメイン・オリジナル 64 パート名曲全 12 曲（**「主よ、人の望みの喜びよ (BWV 147)」** JP / DE、*アメイジング・グレイス*、シューベルト *アヴェ・マリア* D. 839、*南部俵積み唄*、*さくらさくら* 1888 原典、*荒城の月* 全 4 番、*仰げば尊し*、*蛍の光*、*故郷*、*浜辺の歌*、*春の小川* 1912 文語体原詞）が起動時に SHA-256 照合で最新配置され、表示言語に応じた BWV 147 が自動で読み込まれます（Space キーですぐに試聴可能）。

### 未確認 ROM / バリエーションの報告ワークフロー（プライバシー保護）

お手持ちの地域版・OEM 版・未収録リビジョン等で、既知の SHA-256 カタログに一致しない S-YXG / MU2000 候補ファイルが見つかった場合、CentoVivo は **「未確認の ROM バリエーションを検出」** レポートシートを表示します。

1. シート上で **「レポートをコピー」**（または **「GitHub Issue で報告」**）をクリックします。
2. [https://github.com/shunnag/CentoVivo/issues](https://github.com/shunnag/CentoVivo/issues) の **Unrecognized ROM / Variant Report** フォームを開き、コピーした Markdown レポートを貼り付けて送信します。
3. **プライバシー＆著作権保護保証**:
   - レポートに含まれるのは **ファイル名・バイトサイズ・推定ファミリ／役割・検出理由コード・SHA-256 ハッシュ・先頭 16 バイトの 16 進ヘッダ・`~/` に匿名化された相対パスのみ** です。
   - **ROM データ本体は 0 バイト**（個人ユーザー名も完全にサニタイズ済み）です。
   - **重要**: GitHub Issue には **ROM / `.tbl` / `.vxd` / `.dll` / `.sys` / `.bin` / インストーラー本体を絶対に添付しないでください。**

### ターミナル（CLI）から音源を導入する場合

```sh
# S-YXG インストーラー群の自動導入
/Applications/CentoVivo.app/Contents/MacOS/CentoVivo --import-assets "/path/to/S-YXG Installers"

# 実機から自分で吸い出した MU2000 / MU2000EX ROM を導入する場合（--confirm-self-dump 必須）
/Applications/CentoVivo.app/Contents/MacOS/CentoVivo \
  --import-mu2000 "/path/to/MU2000_ROMs" \
  --confirm-self-dump

# 導入状況・解放済みプロファイルの確認
/Applications/CentoVivo.app/Contents/MacOS/CentoVivo --vault-status
```

---

## 5. DAW プラグイン導入 ＆ 仮想 MIDI ポート

`CentoVivo.app` には全 3 形式の DAW プラグインが同梱されており、追加ダウンロードは不要です。

- **AUv3 (`CentoVivoAU.appex`)**: `CentoVivo.app/Contents/PlugIns/` に内蔵されており、`/Applications/CentoVivo.app` を起動するだけでシステムへ自動的に有効化されます。
- **AUv2 (`CentoVivo.component`) / VST3 (`CentoVivo.vst3`)**: `CentoVivo.app/Contents/Resources/DAWPlugIns/` に署名済みで内蔵されており、アプリの設定画面から **ワンクリック** で `~/Library/Audio/Plug-Ins/` へ導入・更新できます。

### AUv2 / VST3 のワンクリック導入（アプリ内設定から — 推奨）

1. `/Applications/CentoVivo.app` を起動し、メニューバーの **`CentoVivo → 設定 (`⌘,`) → プラグイン`** を開きます。
2. **「インストール」**（更新がある場合は **「プラグインを更新」**）をクリックします。
3. アプリ内蔵バンドルから以下が配置・再登録されます。
   - **AUv2** (`CentoVivo.component`): `~/Library/Audio/Plug-Ins/Components/CentoVivo.component` へ配置
   - **VST3** (`CentoVivo.vst3`): `~/Library/Audio/Plug-Ins/VST3/CentoVivo.vst3` へ配置
   - **AUv3** (`CentoVivoAU.appex`): `pluginkit` 登録をリフレッシュ（App Sandbox 準拠・共有 Vault アクセス対応）

> **CLI からのワンクリック導入**:
> ```sh
> /Applications/CentoVivo.app/Contents/MacOS/CentoVivo --install-plugins
> ```

### 主要 DAW での読み込み確認

導入後、DAW を再起動（またはプラグインを再スキャン）すると次の名称で表示されます。

| DAW / 環境 | 形式 | 選択パス・名称 |
|---|---|---|
| **Logic Pro / GarageBand / MainStage** | AUv3 / AUv2 | ソフトウェア音源 → **AU 音源 → Soba → CentoVivo** |
| **Ableton Live / Reaper / Studio One** | AUv2 / VST3 | AU: **Soba → CentoVivo** / VST3: **soba.dev → CentoVivo** |
| **Cubase / Nuendo / Bitwig / FL Studio** | VST3 | VST3 インストゥルメント → **CentoVivo**（ベンダー: `soba.dev`） |
| **外部 MIDI プレイヤー / DOSBox / ScummVM 等** | CoreMIDI 仮想ポート | 出力先ポートに **`CentoVivo`**（Port A–D / 最大 64 パート）を選択 |

### ターミナルでのプラグイン認識確認（`auval` / `pluginkit`）

```sh
# Audio Unit 登録一覧に CentoVivo が含まれるか確認
auval -a | grep -i CentoVivo

# Audio Unit v2 厳格検証テスト（aumu / ctvv / Soba）
auval -v aumu ctvv Soba -strict

# Audio Unit v3（プロセス分離 -oop）厳格検証テスト
auval -v aumu ctvv Soba -oop -strict

# AUv3 拡張の pluginkit 登録確認
pluginkit -m -v -i dev.soba.CentoVivo.AUv3
```

---

## 6. 自動アップデート（Sparkle 2）とプラグイン連動更新

CentoVivo には **Sparkle 2（`2.11.1`）** 自動アップデーターが組み込まれており、公式フィード（`https://github.com/shunnag/CentoVivo/releases/latest/download/appcast.xml`）から Ed25519 電子署名＋Apple コード署名を検証したうえで安全に更新できます。

### アプリのアップデート方法

- **手動確認**: メニューバーの **CentoVivo → アップデートを確認…**（**CentoVivo → Check for Updates…**）を選択します。
- **自動確認**: **設定 (`⌘,`)** のアップデート項目から、自動アップデート確認のオン／オフを切り替えられます。

### アプリ更新後の DAW プラグイン更新の仕組み

Sparkle 2 または新しい DMG の上書きドラッグによって `/Applications/CentoVivo.app` が更新された場合、各プラグイン形式は次のように更新されます：

| プラグイン形式 | 更新タイミング | 仕組み |
|---|---|---|
| **AUv3** (`CentoVivoAU.appex`) | **自動更新** | `CentoVivo.app/Contents/PlugIns/` 内に同梱されているため、アプリ本体の置換と同時に最新版へ切り替わります。 |
| **AUv2** (`CentoVivo.component`) / **VST3** (`CentoVivo.vst3`) | **次回起動時に自動検知 → ワンクリック更新** | `~/Library/Audio/Plug-Ins/` 配下の配置済みプラグインに対し、起動時の内蔵 **プラグインバージョンガード** が `CentoVivoBuildSignature` と実行バイナリの SHA-256 を照合します。旧バージョンを検知するとウィンドウ上部に **「プラグインが古い状態です」** バナーが表示されるため、**「更新」** ボタン（または **設定 (`⌘,`) → プラグイン**）のワンクリックで AUv2 / VST3 を最新版へ揃えられます（AUv3 も再登録されます）。 |

---

## 7. アンインストール・データ保存先・ライセンス

### データ保存先一覧

| 種別 | パス | 備考 |
|---|---|---|
| **アプリ本体（AUv3・内蔵プラグイン含む）** | `/Applications/CentoVivo.app` | ドラッグ＆ドロップ導入先 |
| **Audio Unit v2 プラグイン** | `~/Library/Audio/Plug-Ins/Components/CentoVivo.component` | ユーザー領域 |
| **VST3 プラグイン** | `~/Library/Audio/Plug-Ins/VST3/CentoVivo.vst3` | ユーザー領域 |
| **音源 AssetVault・設定・プリセット・デモ曲** | `~/Library/Application Support/dev.soba.CentoVivo/` | `Assets/`, `Samples/`, `Settings.json`, `Profiles/` |
| **MU2000 共有 ROM 参照ディレクトリ（任意）** | `~/Library/Application Support/S-MU2000/` | 既存 S-MU2000 互換配置を利用している場合 |
| **アプリ環境設定 (UserDefaults)** | `~/Library/Preferences/dev.soba.CentoVivo.plist` | LCD カラー・言語設定・Sparkle 更新設定等 |

### アンインストール手順

1. **CentoVivo** および使用中の **DAW** を終了します。
2. 必要に応じて AUv3 拡張の登録を解除します（ターミナル）：
   ```sh
   pluginkit -r /Applications/CentoVivo.app/Contents/PlugIns/CentoVivoAU.appex
   ```
3. 以下のアプリおよびプラグインを削除します（ゴミ箱へ移動、またはコマンド削除）：
   ```sh
   rm -rf /Applications/CentoVivo.app
   rm -rf ~/Library/Audio/Plug-Ins/Components/CentoVivo.component
   rm -rf ~/Library/Audio/Plug-Ins/VST3/CentoVivo.vst3
   ```
4. 取り込んだ音源 Vault・設定・プリセットも完全に消去する場合は、次も削除します（元の S-YXG インストーラーや ROM ファイルは影響を受けません）：
   ```sh
   rm -rf ~/Library/Application\ Support/dev.soba.CentoVivo
   defaults delete dev.soba.CentoVivo 2>/dev/null || true
   ```

### サポート ＆ ライセンス

- **不具合報告・要望・未確認 ROM 報告**: [https://github.com/shunnag/CentoVivo/issues](https://github.com/shunnag/CentoVivo/issues)
- **利用許諾・免責事項**: [`LICENSE.md`](https://github.com/shunnag/CentoVivo/blob/main/LICENSE.md)
- **サードパーティライセンス・商標表示**: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)
