# JBIG2 Encoder — Full Build (All Image Formats)

This is an encoder for [JBIG2](doc/fcd14492.pdf), based on [agl/jbig2enc](https://github.com/agl/jbig2enc).

JBIG2 encodes bi-level (1 bpp) images using a number of clever tricks to get
better compression than G4. This encoder can:

- Generate JBIG2 files, or fragments for embedding in PDFs
- Generic region encoding
- Perform symbol extraction, classification and text region coding
- Perform refinement coding
- Compress multipage documents

It uses the (Apache-ish licensed) [Leptonica library](https://github.com/danbloomberg/leptonica). Version 1.74 or later is required.

> **This branch (`main`):** Full build with all Leptonica image format backends
> **enabled** (libjpeg-turbo, libtiff, libpng, zlib). Supports all image formats
> that Leptonica can handle (JPEG, TIFF, PNG, BMP, PNM, etc.).
>
> For a minimal build (Leptonica only, BMP/PNM only), see the
> [`minimal-jbig2`](https://github.com/Ding-yixia/jbig2enc-static/tree/minimal-jbig2) branch.

---

## Build Instructions (Windows — MSVC 2022 + Meson)

### Prerequisites

1. **Visual Studio 2022** with the "Desktop development with C++" workload
2. **Python 3.x** (for Meson)
3. **Git**

### Step-by-step

```powershell
# 1. Install Meson and Ninja
pip install meson ninja

# 2. Open VS 2022 Developer PowerShell
#    (Search "Developer PowerShell for VS 2022" in Start Menu, or run:)
Import-Module "C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\Tools\Microsoft.VisualStudio.DevShell.dll"
Enter-VsDevShell -VsInstallPath "C:\Program Files\Microsoft Visual Studio\2022\Community" -SkipAutomaticLocation -DevCmdArguments "-arch=x64"

# 3. Clone and build
git clone https://github.com/Ding-yixia/jbig2enc-static.git
cd jbig2enc-static
meson setup build --default-library=static
meson compile -C build

# 4. Test
meson test -C build
```

> Meson will automatically download and build all dependencies (Leptonica,
> libjpeg-turbo, libtiff, libpng, zlib) via its wrap system — no manual
> installation needed.

### Output

| File | Description |
|---|---|
| `build/src/libjbig2enc.a` | Static library (jbig2enc + all deps linked in) |
| `build/src/jbig2.exe` | Command-line encoder |
| `build/subprojects/libleptonica.a` | Leptonica static library |
| `build/subprojects/libjpeg.a` | libjpeg-turbo static library |
| `build/subprojects/libtiff.a` | libtiff static library |
| `build/subprojects/libz.a` | zlib static library |

### Usage

```powershell
# Encode a TIFF image (full symbol compression + arithmetic coding)
build\src\jbig2.exe -s -a images\feyn.tif > output.jb2

# Encode with PDF fragments
build\src\jbig2.exe -s -a -p images\feyn.tif > output.jb2
python jbig2topdf.py output > out.pdf
```

---

## Build Instructions (Linux / macOS — Meson)

```sh
# Install Meson and Ninja
pip install meson ninja

# Clone and build
git clone https://github.com/Ding-yixia/jbig2enc-static.git
cd jbig2enc-static
meson setup build --default-library=static
meson compile -C build

# Test
meson test -C build
```

---

## Branch Overview

| Branch | Description | Dependencies | Input Formats |
|---|---|---|---|
| [`main`](https://github.com/Ding-yixia/jbig2enc-static) | Full build | Leptonica + libjpeg-turbo + libtiff + libpng + zlib | All (JPEG, TIFF, PNG, BMP, PNM, ...) |
| [`minimal-jbig2`](https://github.com/Ding-yixia/jbig2enc-static/tree/minimal-jbig2) | Minimal build | Leptonica only | BMP, PNM (PBM/PGM/PPM) |

---

## Known bugs

The refinement coding causes Acrobat to crash. It's not known if this is a bug
in Acrobat, though it may well be.

## Links

- [Original jbig2enc](https://github.com/agl/jbig2enc)
- [jbig2enc-samples](https://github.com/zdenop/jbig2enc-samples)
- [Leptonica](https://github.com/danbloomberg/leptonica)