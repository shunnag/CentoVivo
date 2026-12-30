# CentoVivo Installation Guide

> 日本語版ガイド: [`INSTALL.md`](INSTALL.md)  
> Downloads (Latest Releases): [https://github.com/shunnag/CentoVivo/releases](https://github.com/shunnag/CentoVivo/releases)  
> Bug Reports & Unrecognized ROM Reports (Issues): [https://github.com/shunnag/CentoVivo/issues](https://github.com/shunnag/CentoVivo/issues)

**CentoVivo** (`dev.soba.CentoVivo`) is an Apple Silicon native XG / Poly-VL / Multi-SG / MU2000 synthesizer workstation and DAW plugin suite for macOS.  
Download the Apple-notarized `CentoVivo-<version>-arm64.dmg` from [GitHub Releases](https://github.com/shunnag/CentoVivo/releases), open it, and **drag `CentoVivo.app` into `Applications`**.

---

## 1. System Requirements

| Requirement | Specification |
|---|---|
| **OS** | **macOS 27.3 or later** |
| **Processor** | **Apple Silicon only (M1 / M2 / M3 / M4 / M5 / M6 — `arm64`)** |
| **Disk Space** | ~100 MB for the app & embedded plugins + 50–150 MB recommended for imported sound assets |
| **DAW Plugin Formats** | Audio Unit v3 (`.appex`), Audio Unit v2 (`.component`), VST3 (`.vst3`) |
| **Languages** | Japanese, English, Simplified Chinese, Traditional Chinese, Korean, German, French, Spanish |
| **Signing & Notarization** | Apple Developer ID signed, Apple notarized (`Notarized Developer ID`) & stapled |
| **Automatic Updates** | Built-in Sparkle 2 (`2.11.1`) updater with Ed25519 signature verification |

> **Zero-ROM Clean Distribution**: Neither `CentoVivo.app` nor any bundled plugin ships with a single byte of copyrighted Yamaha ROMs or Yamaha sample MIDI files. On first launch, you import your own licensed Yamaha S-YXG installers and/or self-dumped MU2000 / MU2000EX hardware ROMs to unlock each matching synthesis engine locally. See [`LICENSE.md`](https://github.com/shunnag/CentoVivo/blob/main/LICENSE.md) for binary usage terms and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for open-source licenses and trademark disclaimers.

---

## 2. Downloading & Drag-and-Drop Installation from DMG

### Step 1: Download & Verify Checksum (Optional, Recommended)

Download `CentoVivo-<version>-arm64.dmg` (and optionally `CentoVivo-<version>-arm64.dmg.sha256`) from [https://github.com/shunnag/CentoVivo/releases](https://github.com/shunnag/CentoVivo/releases).  
If both files are in the same folder, verify integrity in Terminal:

```sh
shasum -a 256 -c CentoVivo-1.4.0-arm64.dmg.sha256
# CentoVivo-1.4.0-arm64.dmg: OK
```

### Step 2: Mount & Drag to Applications

1. Double-click **`CentoVivo-<version>-arm64.dmg`**.
2. The disk image contains only two items: **`CentoVivo.app`** and the **`Applications`** folder shortcut. Drag **`CentoVivo.app`** onto **`Applications`**.
3. Eject the **CentoVivo** disk image once copying finishes.

> **100% Self-Contained App Bundle**: In addition to the embedded **AUv3** extension (`Contents/PlugIns/CentoVivoAU.appex`), `CentoVivo.app` bundles signed copies of **AUv2** (`CentoVivo.component`) and **VST3** (`CentoVivo.vst3`) inside `Contents/Resources/DAWPlugIns/`. Even after ejecting the DMG, 1-click DAW plugin installation and updates inside **CentoVivo → Settings (`⌘,`) → Plugins** work seamlessly.

---

## 3. First Launch, Code Signing & Apple Notarization

Official releases of `CentoVivo-<version>-arm64.dmg` and `CentoVivo.app` (including all embedded AUv3 / AUv2 / VST3 plugins and `Sparkle.framework`) are **Developer ID signed, Apple notarized (`Notarized Developer ID`), and stapled**.

- Double-click `/Applications/CentoVivo.app` to launch directly.
- When macOS displays the standard prompt asking whether you want to open an app downloaded from the internet, click **Open**.
- **No Gatekeeper bypass or quarantine-stripping (`xattr`) workaround is required.** If macOS ever warns that the app is damaged or from an unverified developer, do not bypass Gatekeeper — re-download the official DMG from [GitHub Releases](https://github.com/shunnag/CentoVivo/releases) and verify its SHA-256 checksum.

### Verify Code Signature & Notarization (Optional)

```sh
codesign --verify --deep --strict --verbose=2 /Applications/CentoVivo.app
xcrun stapler validate /Applications/CentoVivo.app
spctl -a -t exec -vv /Applications/CentoVivo.app
# source=Notarized Developer ID

spctl -a -t open --context context:primary-signature -vv CentoVivo-1.4.0-arm64.dmg
# source=Notarized Developer ID
```

---

## 4. Importing Sound Sources on First Launch

When no sound assets have been imported yet, CentoVivo opens on the **Welcome to CentoVivo** setup screen:

1. **Drop or Choose Your Sound Source Folder (`⌘I`)**
   - Drag and drop a folder (or click **Choose Folder…**) containing any combination of:
     - **Yamaha S-YXG installers / files**: `.exe`, `.cab`, `data1.hdr` + `.cab`, `.z`, `.iso`, `.zip`, `.tbl`, `.vxd`, `.dll`, `.sys` (subfolders and nested archives are scanned automatically)
     - **Self-dumped MU2000 / MU2000EX hardware ROMs**: `mu2000_flash.bin` (or Stock `IC24` + `IC25`, or Yamaha's official **MU2000 EX R1 (Ver 2.01)** updater `mu2r1_uw.zip` / `mu2r1_sw.zip` / `.ydl`) **plus all 4 self-dumped 32 MB hardware Wave ROMs** (`IC49` / `IC50` / `IC53` / `IC54`: `xv364a0.ic49`, `xv365a0.ic50`, `xw848a0.ic53`, `xw849a0.ic54`)
       - **Safe MU2000EX v2.01 Upgrade Without Flashing Hardware**: Stock MU2000 owners can reconstruct the bit-exact 4 MB EX v2.01 Program Flash ROM locally from the official EX R1 updater without risking hardware flash failure — supporting all-in-one import (4 Wave ROMs + updater), two-step import in either order (Stock v1.01 → updater, or updater → 4 Wave ROMs), and `part2`-only `.ydl` combined with Stock `IC24/IC25`.
       - **Hardware Wave ROM Requirement**: The updater contains Program Flash only (0 Wave ROM bytes) and never unlocks MU2000EX on its own; all 4 self-dumped 32 MB Wave ROMs (`IC49/50/53/54`) and explicit self-dump consent remain strictly required. Non-MU2000 / non-v2.01 `.ydl` files (such as MU1000 / MU128 / EX v2.00) are cleanly rejected.
2. **Confirm Ownership & Terms**
   - Review and check the required ownership confirmations shown for the detected files (licensed S-YXG user confirmation, self-dumped MU2000 hardware confirmation, and unofficial / no-warranty acknowledgement), then click **Start Import**.
3. **Automatic Verification & Profile Unlock**
   - CentoVivo verifies every asset via SHA-256 and automatically unlocks all matching synth profiles (up to 10 profiles: `CentoVivo Ultimate XG`, `MU2000 EX + VL/SG`, `Ultimate Hybrid`, `S-YXG100PVL`, `S-YXG100plus`, `S-YXG2006LE`, `S-YXG50 VSTi`, `S-YXG50 WDM`, `S-YXG70`, and `S-YG20`). MU2000 / MU2000EX runs on the pure native Zero-CPU engine with all 158 SWP30B MEG effects, complete XG / MU Basic / GM1 / GM2 / GS (TG300B) / C/M mode switching, QS300 User Voices, and XG / Roland LCD letter & 16×16 bitmap display, and S-YXG100 Plus/PLY Mono-VL (`Sxgvlknl.vxd`) activates automatically.
   - **Synthesis Architecture & SG2 Singing Engine**: Switch live and click-free between **Authentic Era (1990s)** (0-ULP) and **Apple Silicon Modern** in **Settings (`⌘,`) → Audio**, the LCD header pill, or DAW plugin parameters. Verified S-YXG100 Plus owners can also choose between **Auto**, **SG Classic (1998)**, and **SG2 Next-Gen**.
   - **Automatic 12-Song Built-in 64-Part Demo Refresh & Preload (Ultimate profiles)**: When `CentoVivo Ultimate XG` or `Ultimate Hybrid` unlocks, CentoVivo automatically exports and SHA-256 refreshes all 12 bundled public-domain 64-part arrangements (***Jesu, Joy of Man's Desiring (BWV 147)*** JP & DE, *Amazing Grace*, Schubert *Ave Maria* D. 839, *Nanbu Tawarazumi-uta*, *Sakura* 1888 Urtext, *Kojo no Tsuki* complete 4 verses, *Aogeba Totoshi*, *Hotaru no Hikari*, *Furusato*, *Hamabe no Uta*, and *Haru no Ogawa* 1912 *bungotai*) and preloads BWV 147 matching your display language — press `Space` to play immediately.

### Unrecognized ROM / Variant Report Workflow (Privacy-Safe)

If your regional/OEM installer or hardware ROM dump contains a revision not yet in CentoVivo's SHA-256 catalog, CentoVivo opens the **Unrecognized ROM Variant Detected** report sheet:

1. Click **Copy Report** (or **Report on GitHub**).
2. Open the **Unrecognized ROM / Variant Report** issue form at [https://github.com/shunnag/CentoVivo/issues](https://github.com/shunnag/CentoVivo/issues) and paste the copied Markdown report.
3. **Privacy & Copyright Guarantee**:
   - The report contains **only** file name, byte size, estimated family/role hint, reason code, SHA-256 hash, the first 16 header bytes (hex), and a sanitized relative path (`~/`).
   - **0 ROM bytes** and no personal user directory names are ever included.
   - **Important**: **NEVER** attach ROM, `.tbl`, `.vxd`, `.dll`, `.sys`, `.bin`, or installer files to GitHub Issues.

### Importing via CLI (Optional)

```sh
# Import S-YXG installers recursively
/Applications/CentoVivo.app/Contents/MacOS/CentoVivo --import-assets "/path/to/S-YXG Installers"

# Import self-dumped MU2000 / MU2000EX hardware ROMs (--confirm-self-dump required)
/Applications/CentoVivo.app/Contents/MacOS/CentoVivo \
  --import-mu2000 "/path/to/MU2000_ROMs" \
  --confirm-self-dump

# Inspect verified assets and unlocked profiles
/Applications/CentoVivo.app/Contents/MacOS/CentoVivo --vault-status
```

---

## 5. Installing DAW Plugins & Using Virtual MIDI

All three DAW plugin formats are bundled inside `CentoVivo.app` — no separate downloads are required:

- **AUv3 (`CentoVivoAU.appex`)**: Embedded in `CentoVivo.app/Contents/PlugIns/` and activates automatically once `/Applications/CentoVivo.app` is installed and launched.
- **AUv2 (`CentoVivo.component`) & VST3 (`CentoVivo.vst3`)**: Embedded as signed bundles inside `CentoVivo.app/Contents/Resources/DAWPlugIns/` and installed/updated into `~/Library/Audio/Plug-Ins/` in **1 click** from inside CentoVivo.

### 1-Click AUv2 / VST3 Install from Inside CentoVivo (Recommended)

1. Launch `/Applications/CentoVivo.app` and open **`CentoVivo → Settings (⌘,) → Plugins`**.
2. Click **Install** (or **Update Plugins** when an update is available).
3. CentoVivo installs and refreshes all plugin registrations directly from its self-contained app bundle:
   - **AUv2** (`CentoVivo.component`): Copied to `~/Library/Audio/Plug-Ins/Components/CentoVivo.component`
   - **VST3** (`CentoVivo.vst3`): Copied to `~/Library/Audio/Plug-Ins/VST3/CentoVivo.vst3`
   - **AUv3** (`CentoVivoAU.appex`): Refreshes `pluginkit` registration (App Sandbox compliant with shared AssetVault access)

> **CLI Equivalent**:
> ```sh
> /Applications/CentoVivo.app/Contents/MacOS/CentoVivo --install-plugins
> ```

### Loading CentoVivo in Major DAWs

Restart your DAW (or rescan plugins) and look for:

| DAW / Host | Format | Menu Path / Name |
|---|---|---|
| **Logic Pro / GarageBand / MainStage** | AUv3 / AUv2 | Software Instrument → **AU Instruments → Soba → CentoVivo** |
| **Ableton Live / Reaper / Studio One** | AUv2 / VST3 | AU: **Soba → CentoVivo** / VST3: **soba.dev → CentoVivo** |
| **Cubase / Nuendo / Bitwig / FL Studio** | VST3 | VST3 Instruments → **CentoVivo** (Vendor: `soba.dev`) |
| **External MIDI Players / DOSBox / ScummVM** | CoreMIDI Virtual Port | Select MIDI output **`CentoVivo`** (Ports A–D / up to 64 parts) |

### Verifying Plugin Registration (`auval` & `pluginkit`)

```sh
# Confirm Audio Unit discovery
auval -a | grep -i CentoVivo

# Run strict Apple Audio Unit v2 validation (aumu / ctvv / Soba)
auval -v aumu ctvv Soba -strict

# Run strict out-of-process Audio Unit v3 validation
auval -v aumu ctvv Soba -oop -strict

# Confirm AUv3 PlugInKit registration
pluginkit -m -v -i dev.soba.CentoVivo.AUv3
```

---

## 6. Automatic Updates (Sparkle 2) & Plugin Version Guard

CentoVivo includes the **Sparkle 2 (`2.11.1`)** automatic updater, verifying Ed25519 cryptographic signatures and Apple Developer ID code signing against the official appcast feed (`https://github.com/shunnag/CentoVivo/releases/latest/download/appcast.xml`).

### Checking for Updates

- **Manual check**: Choose **CentoVivo → Check for Updates…** from the macOS menu bar.
- **Automatic check**: Toggle automatic background update checks in **Settings (`⌘,`)**.

### How DAW Plugins Update After an App Update

When Sparkle 2 (or a newer DMG drag-and-drop) updates `/Applications/CentoVivo.app`:

| Plugin Format | Update Behavior | How It Works |
|---|---|---|
| **AUv3** (`CentoVivoAU.appex`) | **Automatic** | Embedded inside `CentoVivo.app/Contents/PlugIns/`, so AUv3 updates automatically with the app. |
| **AUv2** (`CentoVivo.component`) & **VST3** (`CentoVivo.vst3`) | **Auto-detected on next launch → 1-click update** | Installed in `~/Library/Audio/Plug-Ins/`. On the next launch, CentoVivo's built-in **plugin version guard** compares each installed plugin's `CentoVivoBuildSignature` and executable SHA-256 against the newly embedded copies inside `CentoVivo.app`. If outdated plugins are detected, a top banner (**Plugins need update**) lets you update AUv2 and VST3 (and refresh AUv3 registration) in **1 click** (also available anytime in **Settings (`⌘,`) → Plugins**). |

---

## 7. Uninstallation, Data Locations & Notices

### Installed Files & Data Locations

| Item | Path | Notes |
|---|---|---|
| **Application (incl. AUv3 & embedded DAW plugins)** | `/Applications/CentoVivo.app` | Drag-and-drop install target |
| **Audio Unit v2 Plugin** | `~/Library/Audio/Plug-Ins/Components/CentoVivo.component` | Per-user Audio Units folder |
| **VST3 Plugin** | `~/Library/Audio/Plug-Ins/VST3/CentoVivo.vst3` | Per-user VST3 folder |
| **AssetVault, Settings, Presets & Demo MIDI** | `~/Library/Application Support/dev.soba.CentoVivo/` | `Assets/`, `Samples/`, `Settings.json`, `Profiles/` |
| **Optional MU2000 Shared ROM Folder** | `~/Library/Application Support/S-MU2000/` | Only if using shared S-MU2000 ROM layout |
| **Preferences (UserDefaults)** | `~/Library/Preferences/dev.soba.CentoVivo.plist` | LCD theme, language, Sparkle update preferences |

### Clean Uninstallation Steps

1. Quit **CentoVivo** and any running **DAW**.
2. Unregister the embedded AUv3 extension (optional):
   ```sh
   pluginkit -r /Applications/CentoVivo.app/Contents/PlugIns/CentoVivoAU.appex
   ```
3. Remove the application and plugins:
   ```sh
   rm -rf /Applications/CentoVivo.app
   rm -rf ~/Library/Audio/Plug-Ins/Components/CentoVivo.component
   rm -rf ~/Library/Audio/Plug-Ins/VST3/CentoVivo.vst3
   ```
4. To also remove imported sound assets, presets, and preferences (your original installers and ROM backups are untouched):
   ```sh
   rm -rf ~/Library/Application\ Support/dev.soba.CentoVivo
   defaults delete dev.soba.CentoVivo 2>/dev/null || true
   ```

### Support & Legal Notices

- **Issues & Unrecognized ROM Reports**: [https://github.com/shunnag/CentoVivo/issues](https://github.com/shunnag/CentoVivo/issues)
- **License & Terms of Use**: [`LICENSE.md`](https://github.com/shunnag/CentoVivo/blob/main/LICENSE.md)
- **Third-Party Open-Source Licenses & Trademarks**: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)
