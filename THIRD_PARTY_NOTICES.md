# Third-Party Notices and Open-Source Licenses

**CentoVivo** (`dev.soba.CentoVivo`) incorporates the permissive open-source software components listed below.

> **Zero-ROM & Clean-Room Audit Notice**
> - **Zero copyrighted Yamaha assets**: Neither the CentoVivo repository nor any distributed binary (`CentoVivo.app`, `CentoVivoAU.appex`, `CentoVivo.component`, `CentoVivo.vst3`, or release `.dmg`) contains any Yamaha ROMs, firmware images, waveform tables (`.tbl`), drivers (`.vxd`/`.sys`/`.dll`), or copyrighted Yamaha sample MIDI files. All synthesizer ROM data must be supplied locally at runtime by the user from their own licensed software or self-dumped hardware unit.
> - **Zero GPL / LGPL / AGPL code**: A full audit of all source modules (`CentoVivoCore`, `CentoVivoDSP`, `CentoVivoAUKit`, `CentoVivoApp`, `CentoVivoAUv3`, `CentoVivoAUComponent`, `CentoVivoVST3`, `CentoVivoVST3Bridge`, and `CentoVivoMU2000Core`) confirms **0 GPL / LGPL / AGPL files**. The VST3 plugin (`CentoVivoVST3`) is a clean-room C++17 implementation targeting the public Steinberg VST3 3.7+ binary ABI with zero external SDK code. All incorporated third-party components use permissive licenses (BSD-3-Clause, MIT, BSD-2-Clause, and zlib) documented verbatim below.

---

## 1. S-MU2000 Core (`tarboh/S-MU2000`)

- **Project**: [S-MU2000](https://github.com/tarboh/S-MU2000)
- **Copyright**: `Copyright (c) 2026, tarboh` (Portions `Copyright (c) MAME contributors`)
- **License**: BSD 3-Clause License
- **Scope Used**: Headless MU2000 / MU2000EX tone-generator core (`centovivo-mac/Sources/CentoVivoMU2000Core/upstream/` — `mu2000.*`, `compat/*`, `dsp/*`, `xg/*`, `sampling.*`, `smartmedia.*`, `card_*`, `m2a.*`, `vboard*`, `lcdfont*`, `voice_lib.h`, `state.h`, `roms_dir.h`) adapted behind a C11 ABI in `CentoVivoMU2000Core`. All 150 source files in `CentoVivoMU2000Core` carry explicit `// license:BSD-3-Clause` headers. S-MU2000 GUI, VST3/CLAP/AU wrappers, Dear ImGui, and PortAudio are **not** included.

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

- **Project**: [MAME](https://github.com/mamedev/mame) — individual BSD-3-Clause device source files incorporated via S-MU2000 (derived from MAME 0.289, commit `1fb001f9`, with modifications marked `S-MU2000:` and Apple platform JIT guards).
- **License**: BSD 3-Clause License (every incorporated file carries an explicit `// license:BSD-3-Clause` header; **no** GPL-licensed MAME core or framework code is linked or included).
- **Audited Per-File Copyright Holders** (`centovivo-mac/Sources/CentoVivoMU2000Core/upstream/mame/`):
  - `mame/sound/swp30.cpp`, `mame/sound/swp30.h` — Copyright (c) Olivier Galibert
  - `mame/cpu/sh7042.cpp`, `mame/cpu/sh7042.h`, `mame/cpu/sh7042_map.hxx` — Copyright (c) Olivier Galibert
  - `mame/cpu/sh_adc.*`, `sh_bsc.*`, `sh_cmt.*`, `sh_dmac.*`, `sh_intc.*`, `sh_mtu.*`, `sh_port.*`, `sh_sci.*` — Copyright (c) Olivier Galibert
  - `mame/machine/sci4.cpp`, `mame/machine/sci4.h` — Copyright (c) Olivier Galibert
  - `mame/cpu/sh.cpp`, `mame/cpu/sh.h` — Copyright (c) David Haywood
  - `mame/cpu/sh2.h` — Copyright (c) Juergen Buchmueller
  - `mame/cpu/sh2.cpp` — Copyright (c) Juergen Buchmueller, R. Belmont
  - `mame/video/hd44780.cpp`, `mame/video/hd44780.h` — Copyright (c) Sandro Ronco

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

## 3. Sparkle 2 (`sparkle-project/Sparkle`)

- **Project**: [Sparkle](https://github.com/sparkle-project/Sparkle) ([sparkle-project.org](https://sparkle-project.org/))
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

## 4. Bundled Public-Domain Demo Composition

- **Files**: `CentoVivo_BWV147_JesuJoy_64Part_JP.mid` and `CentoVivo_BWV147_JesuJoy_64Part_DE.mid` (bundled exclusively inside `CentoVivo.app/Contents/Resources/BuiltInDemos/`).
- **Composition**: Johann Sebastian Bach, *Herz und Mund und Tat und Leben*, BWV 147, Movement 10 (*Jesu, Joy of Man's Desiring* / 「主よ、人の望みの喜びよ」), 1723 — Public Domain.
- **Arrangement**: Original 64-part XG / Poly-VL / Multi-SG arrangement created specifically for CentoVivo. No copyrighted Yamaha sample MIDI files are bundled.

---

## 5. Trademarks & Non-Affiliation Disclaimer

- **Yamaha**, **XG**, **AWM2**, **MU2000**, **MU2000EX**, **MU1000**, **MU50**, **S-YXG**, **S-YXG100**, **S-YXG100PVL**, **S-YXG100plus**, **S-YXG50**, **S-YXG2006LE**, **S-YXG70**, **S-YG20**, **PLG100-VL**, and **PLG100-SG** are trademarks or registered trademarks of **Yamaha Corporation**.
- **VST** and **VST3** are trademarks of **Steinberg Media Technologies GmbH**, registered in Europe and other countries.
- **Audio Units**, **Apple**, **macOS**, **Apple Silicon**, **CoreAudio**, **CoreMIDI**, **Logic Pro**, **GarageBand**, and **MainStage** are trademarks or registered trademarks of **Apple Inc.**, registered in the U.S. and other countries.

**CentoVivo is an independent, unofficial project.** It is not affiliated with, endorsed by, sponsored by, or supported by Yamaha Corporation, Steinberg Media Technologies GmbH, or Apple Inc. All trademarks are used strictly for descriptive compatibility identification.
