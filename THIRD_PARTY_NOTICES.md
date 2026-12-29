# Third-Party Notices and Open-Source Licenses

**CentoVivo** (`dev.soba.CentoVivo`) incorporates the permissive open-source software components listed below.

> **Zero-ROM & Clean-Room Audit Notice**
> - **Zero copyrighted Yamaha assets**: Neither the CentoVivo distribution repository nor any distributed binary (`CentoVivo.app`, `CentoVivoAU.appex`, `CentoVivo.component`, `CentoVivo.vst3`, or release `.dmg`) contains any Yamaha ROMs, firmware images, waveform tables (`.tbl`), drivers (`.vxd`/`.sys`/`.dll`), or copyrighted Yamaha sample MIDI files. All synthesizer ROM data must be supplied locally at runtime by the user from their own licensed software or self-dumped hardware unit.
> - **Zero GPL / LGPL / AGPL code**: A full audit of all CentoVivo modules (`CentoVivoCore`, `CentoVivoDSP`, `CentoVivoAUKit`, `CentoVivoApp`, `CentoVivoAUv3`, `CentoVivoAUComponent`, `CentoVivoVST3`, `CentoVivoVST3Bridge`, and `CentoVivoMU2000Core`) confirms **0 GPL / LGPL / AGPL files**. The VST3 plugin (`CentoVivoVST3`) is a clean-room C++17 implementation targeting the public Steinberg VST3 3.7+ binary ABI with zero external SDK code. All incorporated third-party components use permissive licenses (BSD-3-Clause, MIT, BSD-2-Clause, and zlib) documented verbatim below.

---

## 1. S-MU2000 Core (`tarboh/S-MU2000`)

- **Project**: [S-MU2000](https://github.com/tarboh/S-MU2000)
- **Copyright**: `Copyright (c) 2026, tarboh` (Portions `Copyright (c) MAME contributors`)
- **License**: BSD 3-Clause License
- **Scope Used**: Headless MU2000 / MU2000EX tone-generator core components (`mu2000`, `compat`, `dsp`, `xg`, `sampling`, `smartmedia`, `card_*`, `m2a`, `vboard`, `lcdfont`, `voice_lib`, `state`, and `roms_dir`) adapted behind an internal C11 ABI in the `CentoVivoMU2000Core` module. All incorporated files carry explicit `// license:BSD-3-Clause` headers. S-MU2000 GUI, VST3/CLAP/AU wrappers, Dear ImGui, and PortAudio are **not** included.

```text
BSD 3-Clause License

Copyright (c) 2026, tarboh
Portions Copyright (c) MAME contributors (see doc/design.md for provenance)

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software
   without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

## 2. MAME Individual Device Implementations (`mamedev/mame`, BSD-3-Clause files via S-MU2000)

- **Project**: [MAME](https://github.com/mamedev/mame) — individual BSD-3-Clause device implementations incorporated via S-MU2000 into the `CentoVivoMU2000Core` module (derived from MAME 0.289, commit `1fb001f9`, with modifications marked `S-MU2000:` and Apple platform JIT guards).
- **License**: BSD 3-Clause License (every incorporated file carries an explicit `// license:BSD-3-Clause` header; **no** GPL-licensed MAME core or framework code is linked or included).
- **Audited Per-Component Copyright Holders** (upstream MAME device components in `CentoVivoMU2000Core`):
  - `sound/swp30` (Yamaha SWP30 AWM2/DSP sound device) — Copyright (c) Olivier Galibert
  - `cpu/sh7042` (`sh7042`, `sh7042_map`) — Copyright (c) Olivier Galibert
  - `cpu/sh_*` (`sh_adc`, `sh_bsc`, `sh_cmt`, `sh_dmac`, `sh_intc`, `sh_mtu`, `sh_port`, `sh_sci`) — Copyright (c) Olivier Galibert
  - `machine/sci4` — Copyright (c) Olivier Galibert
  - `cpu/sh` — Copyright (c) David Haywood
  - `cpu/sh2` (header) — Copyright (c) Juergen Buchmueller
  - `cpu/sh2` (implementation) — Copyright (c) Juergen Buchmueller, R. Belmont
  - `video/hd44780` (HD44780 LCD controller) — Copyright (c) Sandro Ronco

```text
BSD 3-Clause License

Copyright (c) Olivier Galibert, David Haywood, Juergen Buchmueller, R. Belmont, Sandro Ronco

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software
   without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

## 3. Sparkle 2.11.1 (`sparkle-project/Sparkle`)

- **Project**: [Sparkle](https://github.com/sparkle-project/Sparkle) ([sparkle-project.org](https://sparkle-project.org/))
- **Version**: **`2.11.1`** (pinned)
- **License**: MIT License (with permissive external licenses reproduced below)
- **Scope Used**: macOS automatic software update framework (`Sparkle.framework` embedded in `CentoVivo.app`) providing Ed25519-verified appcast update checks and installation.

```text
Copyright (c) 2006-2013 Andy Matuschak.
Copyright (c) 2009-2013 Elgato Systems GmbH.
Copyright (c) 2011-2014 Kornel Lesiński.
Copyright (c) 2015-2017 Mayur Pawashe.
Copyright (c) 2014 C.W. Betts.
Copyright (c) 2014 Petroules Corporation.
Copyright (c) 2014 Big Nerd Ranch.
All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

### External Licenses Included Inside `Sparkle.framework`

Sparkle internally incorporates the following permissive open-source components:

#### 3.1 `bsdiff` / `bspatch` (BSD 2-Clause License)

```text
Copyright 2003-2005 Colin Percival
All rights reserved

Redistribution and use in source and binary forms, with or without
modification, are permitted providing that the following conditions
are met:
1. Redistributions of source code must retain the above copyright
   notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in the
   documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE AUTHOR ``AS IS'' AND ANY EXPRESS OR
IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED.  IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY
DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT,
STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING
IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

#### 3.2 `sais-lite` (MIT License)

```text
Copyright (c) 2008-2010 Yuta Mori All Rights Reserved.

Permission is hereby granted, free of charge, to any person
obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without
restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.
```

#### 3.3 `ed25519` (zlib License)

```text
Copyright (c) 2015 Orson Peters <orsonpeters@gmail.com>

This software is provided 'as-is', without any express or implied warranty. In
no event will the authors be held liable for any damages arising from the use of
this software.

Permission is granted to anyone to use this software for any purpose, including
commercial applications, and to alter it and redistribute it freely, subject to
the following restrictions:

1. The origin of this software must not be misrepresented; you must not claim
   that you wrote the original software. If you use this software in a product,
   an acknowledgment in the product documentation would be appreciated but is
   not required.

2. Altered source versions must be plainly marked as such, and must not be
   misrepresented as being the original software.

3. This notice may not be removed or altered from any source distribution.
```

---

## 4. Bundled Public-Domain Demo Compositions (12 Original 64-Part Arrangements)

All 12 built-in demo MIDI files are bundled exclusively inside `CentoVivo.app/Contents/Resources/BuiltInDemos/` (0 `.mid` files are included in `CentoVivoAU.appex`, `CentoVivo.component`, or `CentoVivo.vst3`). Every underlying melody and lyric text is verified **100% Public Domain worldwide** (including Japan 70pma, US, and EU), and every 64-part XG / Poly-VL / Multi-SG arrangement was created originally for CentoVivo. **No copyrighted Yamaha sample MIDI files are bundled.**

| # | Bundled File | Work Title | Composer / Lyricist & Public-Domain Provenance |
|---:|---|---|---|
| **—** | `CentoVivo_BWV147_JesuJoy_64Part_JP.mid` | *Jesu, Joy of Man's Desiring* (BWV 147, Mvt. 10) — JP | Johann Sebastian Bach (1723; d. 1750) / Martin Jahn (1661; d. 1682) & original PD-compatible Japanese choral text — Public Domain. |
| **—** | `CentoVivo_BWV147_JesuJoy_64Part_DE.mid` | *Jesu, Joy of Man's Desiring* (BWV 147, Mvt. 10) — DE | Johann Sebastian Bach (1723; d. 1750) / Martin Jahn (1661; d. 1682, German *Wohl mir, daß ich Jesum habe*) — Public Domain. |
| **01** | `CentoVivo_01_AmazingGrace_64Part.mid` | *Amazing Grace* (*New Britain*) | Traditional / William Walker (*Southern Harmony*, 1835; d. 1875); lyrics by John Newton (1779; d. 1807) + traditional PD verse 4 (1790/1829) — Public Domain. |
| **02** | `CentoVivo_02_AveMaria_64Part.mid` | *Ave Maria* (D. 839, Op. 52 No. 6) | Franz Schubert (1825; d. 1828); traditional medieval Ecclesiastical Latin prayer (*Ave Maria*) — Public Domain. |
| **03** | `CentoVivo_03_NanbuTawarazumiUta_64Part.mid` | *Nanbu Tawarazumi-uta* (南部俵積み唄) | Traditional Aomori / Nanbu *kadozuke-uta* folk song (Edo–Meiji oral tradition, author unknown) — Public Domain. |
| **04** | `CentoVivo_04_Sakura_64Part.mid` | *Sakura Sakura* (さくら) | Traditional Edo-period koto piece & **strictly the 1888 Edo/Meiji Urtext** (*Sōkyoku-shū*, 「さくら さくら やよいの そらは … みにゆかん」; *not* the 1941 wartime revision) — Public Domain. |
| **05** | `CentoVivo_05_KojoNoTsuki_64Part.mid` | *Kōjō no Tsuki* (荒城の月) | Music by Rentarō Taki (1901; d. 1903); original 1901 lyrics by Bansui Doi (1901; d. 1952, 70pma expired) — Public Domain. |
| **06** | `CentoVivo_06_AogebaTotoshi_64Part.mid` | *Aogeba Tōtoshi* (仰げば尊し) | Melody attributed to "H. N. D." (*Song for the Close of School*, *The Song Echo*, 1871); lyrics by Ministry of Education Music Committee (*Shōgaku Shōka-shū* Vol. 3, 1884) — Public Domain. |
| **07** | `CentoVivo_07_HotaruNoHikari_64Part.mid` | *Hotaru no Hikari* (蛍の光) | Traditional Scottish air (*Auld Lang Syne*, 18th c.); lyrics by Chikai Inagaki (*Shōgaku Shōka-shū* Vol. 1, 1881; d. 1913) — Public Domain. |
| **08** | `CentoVivo_08_Furusato_64Part.mid` | *Furusato* (故郷) | Music by Teiichi Okano (1914; d. 1941); lyrics by Tatsuyuki Takano (*Jinjō Shōgaku Shōka* Vol. 6, 1914; d. 1947) — Public Domain. |
| **09** | `CentoVivo_09_HamabeNoUta_64Part.mid` | *Hamabe no Uta* (浜辺の歌) | Music by Tamezō Narita (1916; d. 1945); lyrics by Kokei Hayashi (*Ongaku*, 1913; d. 1947) — Public Domain. |
| **10** | `CentoVivo_10_HaruNoOgawa_64Part.mid` | *Haru no Ogawa* (春の小川) | Music by Teiichi Okano (1912; d. 1941); **strictly the 1912 original Tatsuyuki Takano (*bungotai*) PD lyrics** (*Jinjō Shōgaku Shōka* Vol. 4, 1912; d. 1947 — 「さらさら ながる … ささやく ごとく」; *not* the post-1942 Ryūha Hayashi revision) — Public Domain. |

---

## 5. Trademarks & Non-Affiliation Disclaimer

- **Yamaha**, **XG**, **AWM2**, **MU2000**, **MU2000EX**, **MU1000**, **MU50**, **S-YXG**, **S-YXG100**, **S-YXG100PVL**, **S-YXG100plus**, **S-YXG50**, **S-YXG2006LE**, **S-YXG70**, **S-YG20**, **PLG100-VL**, and **PLG100-SG** are trademarks or registered trademarks of **Yamaha Corporation**.
- **VST** and **VST3** are trademarks of **Steinberg Media Technologies GmbH**, registered in Europe and other countries.
- **Audio Units**, **Apple**, **macOS**, **Apple Silicon**, **CoreAudio**, **CoreMIDI**, **Logic Pro**, **GarageBand**, and **MainStage** are trademarks or registered trademarks of **Apple Inc.**, registered in the U.S. and other countries.

**CentoVivo is an independent, unofficial project.** It is not affiliated with, endorsed by, sponsored by, or supported by Yamaha Corporation, Steinberg Media Technologies GmbH, or Apple Inc. All trademarks are used strictly for descriptive compatibility identification.
