VIDEO RECORDER STUDIO built using free AI software by Bore$om 
=====================

Open-source desktop recorder/editor application built with Python.

# Project Dependency Reference — Full Metadata & Licensing

> Generated: 2026-04-08
> Python runtime: 3.12.3 (CPython, compiled with GCC 13.3.0)
> This document contains complete metadata, licensing, copyright notices, and sourcing information for every dependency in this project stack.

---

## Table of Contents

1. [Python / CPython](#1-python--cpython)
2. [Tkinter / ttk](#2-tkinter--ttk)
3. [OpenCV (cv2)](#3-opencv-cv2)
4. [Pillow (PIL)](#4-pillow-pil)
5. [PyAudio](#5-pyaudio)
6. [FFmpeg](#6-ffmpeg)
7. [NumPy](#7-numpy)
8. [Flask](#8-flask)
9. [duvc-ctl (Optional)](#9-duvc-ctl-optional)
10. [Flask Transitive Dependencies](#10-flask-transitive-dependencies)
11. [Quick Install Reference](#11-quick-install-reference)
12. [License Summary Table](#12-license-summary-table)

---

## 1. Python / CPython

| Field | Value |
|---|---|
| **Role** | Application runtime and UI orchestration |
| **Implementation** | CPython |
| **Version** | 3.12.3 |
| **Compiler** | GCC 13.3.0 |
| **Min Version for Stack** | >= 3.10 |
| **PyPI Package** | N/A — runtime, not a pip package |
| **Homepage** | https://www.python.org |
| **Source** | https://github.com/python/cpython |
| **Bug Tracker** | https://github.com/python/cpython/issues |
| **SPDX License ID** | `PSF-2.0` |
| **OSI Approved** | Yes |
| **Maintainer** | Python Software Foundation (PSF) |
| **Maintainer URL** | https://www.python.org/psf/ |

### License — Python Software Foundation License 2.0 (PSF-2.0)

```
Copyright (c) 2001-2024 Python Software Foundation. All Rights Reserved.
Copyright (c) 2000 BeOpen.com. All Rights Reserved.
Copyright (c) 1995-2001 Corporation for National Research Initiatives. All Rights Reserved.
Copyright (c) 1991-1995 Stichting Mathematisch Centrum, Amsterdam. All Rights Reserved.

PYTHON SOFTWARE FOUNDATION LICENSE VERSION 2

1. This LICENSE AGREEMENT is between the Python Software Foundation ("PSF"), and the
   Individual or Organization ("Licensee") accessing and otherwise using this software
   ("Python") in source or binary form and its associated documentation.

2. Subject to the terms and conditions of this License Agreement, PSF hereby grants
   Licensee a nonexclusive, royalty-free, world-wide license to reproduce, analyze,
   test, perform and/or display publicly, prepare derivative works, distribute, and
   otherwise use Python alone or in any derivative version, provided, however, that
   PSF's License Agreement and PSF's notice of copyright are retained in Python alone
   or in any derivative version prepared by Licensee.
```

Full license: https://docs.python.org/3/license.html

---

## 2. Tkinter / ttk

| Field | Value |
|---|---|
| **Role** | Desktop user interface |
| **Type** | Python standard library module (bundled with CPython) |
| **Underlying Lib** | Tcl/Tk |
| **Tk Version** | 8.6 (standard CPython 3.x builds) |
| **PyPI Package** | None — ships with CPython |
| **Module** | `tkinter`, `tkinter.ttk` |
| **Docs** | https://docs.python.org/3/library/tkinter.html |
| **Tcl/Tk Source** | https://sourceforge.net/projects/tcl/ |
| **SPDX License ID** | `PSF-2.0` (Python wrapper) + `TCL` (Tcl/Tk engine) |
| **OSI Approved** | Yes (both) |
| **Maintainer** | Python Software Foundation |
| **Linux Install** | `sudo apt install python3-tk` |

### License — Tcl/Tk License (TCL)

```
This software is copyrighted by the Regents of the University of California,
Sun Microsystems, Inc., Scriptics Corporation, ActiveState Corporation and other
parties. The following terms apply to all files associated with the software
unless explicitly disclaimed in individual files.

The authors hereby grant permission to use, copy, modify, distribute, and license
this software and its documentation for any purpose, provided that existing
copyright notices are retained in all copies and that this notice is included
verbatim in any distributions. No written agreement, license, or royalty fee is
required for any of the authorized uses. Modifications to this software may be
copyrighted by their authors and need not follow the licensing terms described
here, provided that the new terms are clearly indicated on the first page of each
file where they apply.
```

Full license: https://www.tcl.tk/software/tcltk/license.html

---

## 3. OpenCV (`cv2`)

| Field | Value |
|---|---|
| **Role** | Camera capture, image processing, effects pipeline |
| **PyPI Package** | `opencv-python` |
| **Version** | 4.13.0.92 |
| **PyPI URL** | https://pypi.org/project/opencv-python/ |
| **Homepage** | https://github.com/opencv/opencv-python |
| **OpenCV Source** | https://github.com/opencv/opencv |
| **Docs** | https://docs.opencv.org/ |
| **SPDX License ID** | `Apache-2.0` |
| **OSI Approved** | Yes |
| **Maintainer** | OpenCV Team |
| **Requires-Python** | >= 3.6 |
| **Requires-Dist** | `numpy` |
| **Build Status** | Production/Stable (Classifier 5) |
| **Platforms** | Windows, macOS, Linux (POSIX/Unix) |
| **Languages** | Python, C++ |
| **Topics** | Scientific/Engineering, Image Recognition |

### License — Apache License 2.0

```
OpenCV library is redistributed within opencv-python package.
This license applies to the OpenCV binary in the directory cv2/.

                         Apache License, Version 2.0, January 2004
                         http://www.apache.org/licenses/

Copyright (c) 2000-2024, Intel Corporation, Willow Garage Inc.,
Itseez Inc., and the OpenCV contributors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License"); you may not
use this file except in compliance with the License. You may obtain a copy of
the License at: http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed
under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
CONDITIONS OF ANY KIND, either express or implied. See the License for the
specific language governing permissions and limitations under the License.
```

Full license: https://github.com/opencv/opencv/blob/master/LICENSE

> **Third-party components:** The opencv-python wheel bundles additional libraries
> (libjpeg, libpng, zlib, etc.), each with their own licenses, documented in
> LICENSE-3RD-PARTY.txt:
> https://github.com/opencv/opencv-python/blob/master/LICENSE-3RD-PARTY.txt

---

## 4. Pillow (`PIL`)

| Field | Value |
|---|---|
| **Role** | Image conversions for preview rendering |
| **PyPI Package** | `Pillow` |
| **Latest Version** | 12.2.0 |
| **PyPI URL** | https://pypi.org/project/Pillow/ |
| **Homepage** | https://python-pillow.github.io |
| **Source** | https://github.com/python-pillow/Pillow |
| **Docs** | https://pillow.readthedocs.io |
| **Changelog** | https://github.com/python-pillow/Pillow/releases |
| **Release Notes** | https://pillow.readthedocs.io/en/stable/releasenotes/index.html |
| **Funding** | https://tidelift.com/subscription/pkg/pypi-pillow |
| **Mastodon** | https://fosstodon.org/@pillow |
| **SPDX License ID** | `MIT-CMU` |
| **OSI Approved** | Yes |
| **Author** | Jeffrey A. Clark <aclark@aclark.net> |
| **Requires-Python** | >= 3.10 |
| **Requires-Dist** | None |
| **Build Status** | Mature (Classifier 6) |
| **Typing** | Typed (py.typed marker present) |
| **Implementations** | CPython, PyPy |
| **Topics** | Multimedia::Graphics, Digital Camera, Screen Capture, Graphics Conversion |

### License — MIT-CMU License

```
The Python Imaging Library (PIL) is

    Copyright (c) 1997-2011 by Secret Labs AB
    Copyright (c) 1995-2011 by Fredrik Lundh and contributors

Pillow is the friendly PIL fork. It is

    Copyright (c) 2010 by Jeffrey A. Clark and contributors

Like PIL, Pillow is licensed under the open source MIT-CMU License:

By obtaining, using, and/or copying this software and/or its associated
documentation, you agree that you have read, understood, and will comply with
the following terms and conditions:

Permission to use, copy, modify and distribute this software and its
documentation for any purpose and without fee is hereby granted, provided that
the above copyright notice appears in all copies, and that both that copyright
notice and this permission notice appear in supporting documentation, and that
the name of Secret Labs AB or the author not be used in advertising or publicity
pertaining to distribution of the software without specific, written prior
permission.

SECRET LABS AB AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS
SOFTWARE, INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO
EVENT SHALL SECRET LABS AB OR THE AUTHOR BE LIABLE FOR ANY SPECIAL, INDIRECT OR
CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA
OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS
ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS
SOFTWARE.
```

Full license: https://github.com/python-pillow/Pillow/blob/main/LICENSE

---

## 5. PyAudio

| Field | Value |
|---|---|
| **Role** | Microphone capture for recordings |
| **PyPI Package** | `PyAudio` |
| **Version** | 0.2.14 |
| **PyPI URL** | https://pypi.org/project/PyAudio/ |
| **Homepage** | https://people.csail.mit.edu/hubert/pyaudio/ |
| **SPDX License ID** | `MIT` |
| **OSI Approved** | Yes |
| **Author** | Hubert Pham |
| **Requires-Python** | Not specified (Python 3.x compatible) |
| **Requires-Dist** | None (pip) — requires PortAudio system library |
| **Underlying Lib** | PortAudio v19 (http://www.portaudio.com/) |
| **Build Status** | Beta (Classifier 4) |
| **Topic** | Multimedia :: Sound/Audio |
| **Platforms** | Windows, macOS, Linux (cross-platform via PortAudio) |

### System Dependency — PortAudio

| Field | Value |
|---|---|
| **Library** | PortAudio v19 |
| **Homepage** | http://www.portaudio.com/ |
| **License** | MIT |
| **Linux Install** | `sudo apt install portaudio19-dev` |
| **macOS Install** | `brew install portaudio` |

### License — MIT License

```
Copyright (c) 1999-2024 Hubert Pham

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in the
Software without restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the
Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN
AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

Full license: https://people.csail.mit.edu/hubert/pyaudio/#license

---

## 6. FFmpeg

| Field | Value |
|---|---|
| **Role** | Final encoding, muxing, export, and timeline operations |
| **Type** | External system binary (not a pip package) |
| **Version (apt/this env)** | 6.1.1-3ubuntu5 |
| **Latest Stable** | 7.1.1 |
| **Homepage** | https://ffmpeg.org |
| **Source** | https://git.ffmpeg.org/ffmpeg.git |
| **Bug Tracker** | https://trac.ffmpeg.org/report |
| **Docs** | https://ffmpeg.org/documentation.html |
| **Copyright** | Copyright (c) 2000-2024 the FFmpeg developers |
| **SPDX License ID** | `LGPL-2.1-or-later` (core) / `GPL-2.0-or-later` (this build — see note) |
| **OSI Approved** | Yes |
| **Build Compiler** | GCC 13 (Ubuntu 13.2.0-23ubuntu3) |
| **Python Wrapper** | `ffmpeg-python` — `pip install ffmpeg-python` |
| **Wrapper PyPI** | https://pypi.org/project/ffmpeg-python/ |

### Internal Library Versions (this build)

| Library | Version |
|---|---|
| libavutil | 58.29.100 |
| libavcodec | 60.31.102 |
| libavformat | 60.16.100 |
| libavdevice | 60.3.100 |
| libavfilter | 9.12.100 |
| libswscale | 7.5.100 |
| libswresample | 4.12.100 |
| libpostproc | 57.3.100 |

### License Notes

FFmpeg's license depends on which components are compiled in:

- **LGPL 2.1+** — default, permits linking from proprietary software via dynamic linking.
- **GPL 2+** — applies when GPL-only components are enabled (libx264, libx265, libxvid, etc.).

This build was compiled with `--enable-gpl` and includes libx264 and libx265, so **this build is GPL 2.0+**. If distributing a product that bundles or links against this build, your software must comply with GPL v2+ terms, or FFmpeg must be rebuilt without the GPL-licensed encoder libraries.

Full legal info: https://ffmpeg.org/legal.html
GPL v2 text: https://www.gnu.org/licenses/old-licenses/gpl-2.0.html
LGPL v2.1 text: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html

---

## 7. NumPy

| Field | Value |
|---|---|
| **Role** | Pixel/audio data operations and fast array math |
| **PyPI Package** | `numpy` |
| **Latest Version** | 2.4.4 |
| **PyPI URL** | https://pypi.org/project/numpy/ |
| **Homepage** | https://numpy.org |
| **Source** | https://github.com/numpy/numpy |
| **Docs** | https://numpy.org/doc/ |
| **Bug Tracker** | https://github.com/numpy/numpy/issues |
| **Release Notes** | https://numpy.org/doc/stable/release |
| **SPDX License ID** | `BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0` |
| **OSI Approved** | Yes (all components) |
| **Original Author** | Travis E. Oliphant et al. |
| **Maintainer** | NumPy Developers |
| **Maintainer Email** | numpy-discussion@python.org |
| **Requires-Python** | >= 3.11 (NumPy 2.x) |
| **Requires-Dist** | None |
| **Build Status** | Production/Stable (Classifier 5) |
| **Typing** | Typed |
| **Languages** | Python, C |

### License — BSD 3-Clause (primary)

```
Copyright (c) 2005-2025, NumPy Developers.
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

    * Redistributions of source code must retain the above copyright notice,
      this list of conditions and the following disclaimer.

    * Redistributions in binary form must reproduce the above copyright notice,
      this list of conditions and the following disclaimer in the documentation
      and/or other materials provided with the distribution.

    * Neither the name of the NumPy Developers nor the names of any contributors
      may be used to endorse or promote products derived from this software
      without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.
IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT,
INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING,
BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE
OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED
OF THE POSSIBILITY OF SUCH DAMAGE.
```

> NumPy bundles third-party components under 0BSD, MIT, Zlib, and CC0-1.0 licenses
> (pocketfft, highway, libdivide, dragon4, LAPACK, etc.).
> Full list: https://github.com/numpy/numpy/blob/main/LICENSE.txt

---

## 8. Flask

| Field | Value |
|---|---|
| **Role** | Web server for browser-based live stream output (MJPEG / SSE) |
| **PyPI Package** | `Flask` |
| **Version** | 3.1.3 |
| **PyPI URL** | https://pypi.org/project/Flask/ |
| **Source** | https://github.com/pallets/flask/ |
| **Docs** | https://flask.palletsprojects.com/ |
| **Changelog** | https://flask.palletsprojects.com/page/changes/ |
| **Chat** | https://discord.gg/pallets |
| **Donate** | https://palletsprojects.com/donate |
| **SPDX License ID** | `BSD-3-Clause` |
| **OSI Approved** | Yes |
| **Maintainer** | Pallets <contact@palletsprojects.com> |
| **Requires-Python** | >= 3.9 |
| **Requires-Dist** | `blinker`, `click`, `itsdangerous`, `Jinja2`, `MarkupSafe`, `Werkzeug` |
| **Build Status** | Production/Stable (Classifier 5) |
| **Framework** | Flask |
| **Typing** | Typed |
| **Environment** | Web Environment |

### License — BSD 3-Clause License

```
Copyright 2010 Pallets

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this
   list of conditions and the following disclaimer in the documentation and/or
   other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors may
   be used to endorse or promote products derived from this software without
   specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.
IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT,
INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT
NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
PROFITS; OR BUSINESS INTERRUPTION) ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT,
STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT
OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

Full license: https://github.com/pallets/flask/blob/main/LICENSE.txt

---

## 9. duvc-ctl *(Optional)*

| Field | Value |
|---|---|
| **Role** | Enhanced camera control for compatible UVC devices |
| **PyPI Package** | `duvc-ctl` |
| **Version** | 2.0.1 |
| **PyPI URL** | https://pypi.org/project/duvc-ctl/ |
| **Homepage** | https://github.com/allanhanan/duvc-ctl |
| **Source** | https://github.com/allanhanan/duvc-ctl |
| **Docs** | https://github.com/allanhanan/duvc-ctl/blob/main/README.md |
| **Bug Tracker** | https://github.com/allanhanan/duvc-ctl/issues |
| **SPDX License ID** | `MIT` |
| **OSI Approved** | Yes |
| **Author** | allanhanan <allan.hanan04@gmail.com> |
| **Requires-Python** | >= 3.8 |
| **Requires-Dist** | None (runtime) |
| **Dev Extras** | `pytest`, `black`, `mypy`, `isort`, `build`, `twine` |
| **Build Status** | Production/Stable (Classifier 5) |
| **Primary Platform** | Windows (DirectShow/UVC) |
| **Languages** | Python, C++ |
| **Keywords** | camera, uvc, directshow, ptz, video, control, webcam |
| **Status** | Optional — falls back gracefully if absent |

### License — MIT License

```
MIT License

Copyright (c) 2026 allanhanan

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in the
Software without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the Software,
and to permit persons to whom the Software is furnished to do so, subject to the
following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF
CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

Full license: https://github.com/allanhanan/duvc-ctl/blob/main/LICENSE

---

## 10. Flask Transitive Dependencies

These are installed automatically with Flask. Included here for full license compliance documentation.

| Package | Version | SPDX License | OSI | Maintainer | PyPI URL |
|---|---|---|---|---|---|
| Werkzeug | >= 3.1 | `BSD-3-Clause` | Yes | Pallets | https://pypi.org/project/Werkzeug/ |
| Jinja2 | >= 3.1 | `BSD-3-Clause` | Yes | Pallets | https://pypi.org/project/Jinja2/ |
| MarkupSafe | >= 2.0 | `BSD-3-Clause` | Yes | Pallets | https://pypi.org/project/MarkupSafe/ |
| click | >= 8.0 | `BSD-3-Clause` | Yes | Pallets | https://pypi.org/project/click/ |
| itsdangerous | >= 2.2 | `BSD-3-Clause` | Yes | Pallets | https://pypi.org/project/itsdangerous/ |
| blinker | >= 1.9 | `MIT` | Yes | Jason Kirtland | https://pypi.org/project/blinker/ |

All Pallets packages share the same BSD 3-Clause license as Flask (Copyright 2010 Pallets).
License source for all: https://github.com/pallets/

---

## 11. Quick Install Reference

### Required packages (pip)

```bash
pip install \
  opencv-python==4.13.0.92 \
  Pillow==12.2.0 \
  PyAudio==0.2.14 \
  numpy==2.4.4 \
  Flask==3.1.3
```

### Optional packages (pip)

```bash
pip install duvc-ctl==2.0.1 ffmpeg-python
```

### System packages — Linux (Ubuntu/Debian)

```bash
sudo apt install python3-tk portaudio19-dev ffmpeg
```

### System packages — macOS

```bash
brew install portaudio ffmpeg
# Tkinter: bundled with python.org installer; or: brew install python-tk
```

### System packages — Windows

- **Tkinter:** bundled with the official python.org installer
- **PortAudio:** PyAudio Windows wheels include PortAudio — no separate install needed
- **FFmpeg:** download static build from https://ffmpeg.org/download.html and add to PATH

### `requirements.txt`

```
# Required
opencv-python==4.13.0.92
Pillow==12.2.0
PyAudio==0.2.14
numpy==2.4.4
Flask==3.1.3

# Optional
# duvc-ctl==2.0.1
# ffmpeg-python

# System dependencies (not pip-installable):
#   python3-tk       (apt) / bundled with python.org installer
#   ffmpeg           (apt / brew / static build from ffmpeg.org)
#   portaudio19-dev  (apt) / portaudio (brew) — required by PyAudio
```

---

## 12. License Summary Table

| Package | SPDX Identifier | OSI Approved | Commercial Use | Copyleft |
|---|---|:---:|:---:|:---:|
| Python / CPython | `PSF-2.0` | Yes | Free | No |
| Tkinter (Tcl/Tk engine) | `TCL` | Yes | Free | No |
| OpenCV (`opencv-python`) | `Apache-2.0` | Yes | Free | No |
| Pillow | `MIT-CMU` | Yes | Free | No |
| PyAudio | `MIT` | Yes | Free | No |
| FFmpeg (this build) | `GPL-2.0-or-later` | Yes | GPL terms apply | Yes — GPL |
| NumPy | `BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0` | Yes | Free | No |
| Flask | `BSD-3-Clause` | Yes | Free | No |
| duvc-ctl | `MIT` | Yes | Free | No |
| Werkzeug | `BSD-3-Clause` | Yes | Free | No |
| Jinja2 | `BSD-3-Clause` | Yes | Free | No |
| MarkupSafe | `BSD-3-Clause` | Yes | Free | No |
| click | `BSD-3-Clause` | Yes | Free | No |
| itsdangerous | `BSD-3-Clause` | Yes | Free | No |
| blinker | `MIT` | Yes | Free | No |

> **FFmpeg GPL notice:** This project's FFmpeg build is compiled with `--enable-gpl`
> and includes libx264/libx265, making the binary GPL 2.0+. If distributing software
> that bundles or ships this FFmpeg build, your distribution must comply with GPL v2
> terms — or FFmpeg must be rebuilt without the GPL-licensed encoder components.
> See https://ffmpeg.org/legal.html for full guidance.

Legal note: this document is technical guidance, not legal advice.
