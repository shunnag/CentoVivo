# CentoVivo Installation Guide

> 日本語版ガイド: [`INSTALL.md`](INSTALL.md)  
> Downloads (Latest Releases): [https://github.com/shunnag/CentoVivo/releases](https://github.com/shunnag/CentoVivo/releases)  
> Bug Reports & Unrecognized ROM Reports (Issues): [https://github.com/shunnag/CentoVivo/issues](https://github.com/shunnag/CentoVivo/issues)

**CentoVivo** (`dev.soba.CentoVivo`) is an Apple Silicon native XG / Poly-VL / Multi-SG synthesizer workstation and DAW plugin suite for macOS.  
Download `CentoVivo-<version>-arm64.dmg` from [GitHub Releases](https://github.com/shunnag/CentoVivo/releases), open it, and **drag `CentoVivo.app` into `Applications`**.

---

## 1. System Requirements

| Requirement | Specification |
|---|---|
| **OS** | **macOS 27.3 or later** |
| **Processor** | **Apple Silicon only (M1 / M2 / M3 / M4 / M5 / M6 — `arm64`)** |
| **Disk Space** | ~100 MB for the app & embedded plugins + 50–150 MB recommended for imported sound assets |
| **DAW Plugin Formats** | Audio Unit v3 (`.appex`), Audio Unit v2 (`.component`), VST3 (`.vst3`) |
| **Languages** | Japanese, English, Simplified Chinese, Traditional Chinese, Korean, German, French, Spanish |
| **Automatic Updates** | Built-in Sparkle 2 updater (Ed25519 signature verification + Apple notarized releases) |

> **Zero-ROM Clean Distribution**: Neither `CentoVivo.app` nor any bundled plugin ships with a single byte of copyrighted Yamaha ROMs or Yamaha sample MIDI files. On first launch, you import your own licensed Yamaha S-YXG installers and/or self-dumped MU2000 / MU2000EX hardware ROMs to unlock each matching synthesis engine locally. See [`LICENSE.md`](LICENSE.md) for binary usage terms and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for open-source licenses and trademark disclaimers.

---

## 2. Downloading & Drag-and-Drop Installation from DMG

### Step 1: Download & Verify Checksum (Optional, Recommended)

Download `CentoVivo-<version>-arm64.dmg` (and optionally `CentoVivo-<version>-arm64.dmg.sha256`) from [https://github.com/shunnag/CentoVivo/releases](https://github.com/shunnag/CentoVivo/releases).  
If both files are in the same folder, verify integrity in Terminal:

```sh
shasum -a 256 -c CentoVivo-1.0.0-arm64.dmg.sha256
# CentoVivo-1.0.0-arm64.dmg: OK
```

### Step 2: Mount & Drag to Applications

1. Double-click **`CentoVivo-<version>-arm64.dmg`**.
2. Drag **`CentoVivo.app`** onto the **`Applications`** folder shortcut inside the DMG window.
3. Eject the **CentoVivo** disk image once copying finishes.

> **100% Self-Contained App Bundle**: In addition to the embedded AUv3 extension (`Contents/PlugIns/CentoVivoAU.appex`), `CentoVivo.app` bundles signed copies of `CentoVivo.component` (AUv2) and `CentoVivo.vst3` (VST3) inside `Contents/Resources/DAWPlugIns/`. Even after ejecting the DMG, 1-click DAW plugin installation and updates inside **Settings → Plugins** work seamlessly.

---

## 3. First Launch, Code Signing & Gatekeeper

### A. Official Developer ID Signed & Apple Notarized Releases

- Double-click `/Applications/CentoVivo.app` to launch directly.
- When macOS asks whether you are sure you want to open an app downloaded from the internet, click **Open**.

### B. Pre-Release / Unnotarized Builds (Gatekeeper Prompt)

If macOS Gatekeeper displays *"CentoVivo cannot be opened because the developer cannot be verified"*, use either option below:

- **Option 1 (GUI — Recommended)**:
  1. Right-click (or `Control`-click) `/Applications/CentoVivo.app` in Finder and choose **Open**.
  2. If the dialog does not offer an **Open** button, dismiss it, open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
- **Option 2 (Terminal — Clear Quarantine Attribute)**:
  ```sh
  xattr -dr com.apple.quarantine /Applications/CentoVivo.app
  open /Applications/CentoVivo.app
  ```

### Verify Code Signature (Optional)

```sh
codesign --verify --deep --strict --verbose=2 /Applications/CentoVivo.app
codesign -dvv /Applications/CentoVivo.app
```

---

## 4. Importing Sound Sources on First Launch

When no sound assets have been imported yet, CentoVivo opens on the **Welcome to CentoVivo** setup screen:

1. **Drop or Choose Your Sound Source Folder (`⌘I`)**
   - Drag and drop a folder (or click **Choose Folder…**) containing any combination of:
     - **Yamaha S-YXG installers / files**: `.exe`, `.cab`, `data1.hdr` + `.cab`, `.z`, `.iso`, `.zip`, `.tbl`, `.vxd`, `.dll`, `.sys` (subfolders and nested archives are scanned automatically)
     - **Self-dumped MU2000 / MU2000EX hardware ROMs**: `mu2000_flash.bin` (or `IC24` + `IC25`) and `IC49` / `IC50` / `IC53` / `IC54` (32 MB wave ROMs)
2. **Confirm Ownership & Terms**
   - Review and check the required ownership confirmations shown for the detected files (licensed S-YXG user confirmation, self-dumped MU2000 hardware confirmation, and unofficial / no-warranty acknowledgement), then click **Start Import**.
3. **Automatic Verification & Profile Unlock**
   - CentoVivo verifies every asset via SHA-256 and automatically unlocks all matching synth profiles (up to 10 profiles: `CentoVivo Ultimate XG`, `MU2000 EX + VL/SG`, `Ultimate Hybrid`, `S-YXG100PVL`, `S-YXG100plus`, `S-YXG2006LE`, `S-YXG50 VSTi`, `S-YXG50 WDM`, `S-YXG70`, and `S-YG20`).
   - **Automatic BWV 147 Demo Preload (Ultimate profiles)**: When `CentoVivo Ultimate XG` or `Ultimate Hybrid` unlocks, CentoVivo automatically preloads the bundled public-domain 64-part arrangement of ***Jesu, Joy of Man's Desiring (BWV 147)*** (Japanese vocal `JP` or German vocal `DE` matching your display language) — press `Space` to play immediately.

### Unrecognized ROM / Variant Report Workflow (Privacy-Safe)

If your regional/OEM installer or hardware ROM dump contains a revision not yet in CentoVivo's SHA-256 catalog, CentoVivo opens the **Unrecognized ROM Variant Detected** report sheet:

1. Click **Copy Report** (or open a **GitHub Issue** directly).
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

### 1-Click Install from Inside CentoVivo (Recommended)

1. Launch `/Applications/CentoVivo.app` and open **Settings (`⌘,`) → Plugins**.
2. Click **Install** (or **Update Plugins** when an update is available).
3. CentoVivo installs and registers all three plugin formats directly from its self-contained app bundle:
   - **AUv3** (`CentoVivoAU.appex`): Registered via `pluginkit` (App Sandbox compliant with shared AssetVault access)
   - **AUv2** (`CentoVivo.component`): Copied to `~/Library/Audio/Plug-Ins/Components/CentoVivo.component`
   - **VST3** (`CentoVivo.vst3`): Copied to `~/Library/Audio/Plug-Ins/VST3/CentoVivo.vst3`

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

CentoVivo includes the **Sparkle 2** automatic updater, verifying Ed25519 cryptographic signatures and Apple Developer ID code signing against the official appcast feed (`https://github.com/shunnag/CentoVivo/releases/latest/download/appcast.xml`).

### Checking for Updates

- **Manual check**: Choose **CentoVivo → Check for Updates…** from the macOS menu bar.
- **Automatic check**: Toggle automatic background update checks in **Settings (`⌘,`)**.

### How DAW Plugins Update After an App Update

When Sparkle 2 (or a newer DMG drag-and-drop) updates `/Applications/CentoVivo.app`:

| Plugin Format | Update Behavior | How It Works |
|---|---|---|
| **AUv3** (`CentoVivoAU.appex`) | **Automatic** | Embedded inside `CentoVivo.app/Contents/PlugIns/`, so AUv3 updates automatically with the app. |
| **AUv2** (`CentoVivo.component`) & **VST3** (`CentoVivo.vst3`) | **Auto-detected on next launch → 1-click update** | Installed in `~/Library/Audio/Plug-Ins/`. On the next launch, CentoVivo's built-in **plugin version guard** compares each installed plugin's `CentoVivoBuildSignature` and executable SHA-256 against the newly embedded copies inside `CentoVivo.app`. If outdated plugins are detected, a top banner (**Plugins need update**) lets you update AUv2 and VST3 (and refresh AUv3 registration) in **1 click**. |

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
- **License & Terms of Use**: [`LICENSE.md`](LICENSE.md)
- **Third-Party Open-Source Licenses & Trademarks**: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)
