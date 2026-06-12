# JBIG2 Encoder — CMake Build

This is an encoder for [JBIG2](doc/fcd14492.pdf), based on [agl/jbig2enc](https://github.com/agl/jbig2enc).

JBIG2 encodes bi-level (1 bpp) images using a number of clever tricks to get
better compression than G4. This encoder can:

- Generate JBIG2 files, or fragments for embedding in PDFs
- Generic region encoding
- Perform symbol extraction, classification and text region coding
- Perform refinement coding
- Compress multipage documents

It uses the (Apache-ish licensed) [Leptonica library](https://github.com/danbloomberg/leptonica). Version 1.74 or later is required.

> **This branch (`cmake`):** Uses CMake with `FetchContent` (with local source
> fallback) to build jbig2enc. Supports both minimal and full Leptonica
> configurations via the `JBIG2ENC_MINIMAL` option.
>
> For Meson-based builds, see the
> [`main`](https://github.com/Ding-yixia/jbig2enc-static) or
> [`minimal-jbig2`](https://github.com/Ding-yixia/jbig2enc-static/tree/minimal-jbig2) branches.

---

## Build Instructions (Windows — MSVC 2022 + CMake)

### Prerequisites

1. **Visual Studio 2022** with the "Desktop development with C++" workload
2. **CMake** ≥ 3.14
3. **Git** (optional)

### Step-by-step

```powershell
# 1. Open VS 2022 Developer PowerShell
#    (Search "Developer PowerShell for VS 2022" in Start Menu, or run:)
Import-Module "C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\Tools\Microsoft.VisualStudio.DevShell.dll"
Enter-VsDevShell -VsInstallPath "C:\Program Files\Microsoft Visual Studio\2022\Community" -SkipAutomaticLocation -DevCmdArguments "-arch=x64"

# 2. Clone and build (minimal mode — no external image libs)
git clone https://github.com/Ding-yixia/jbig2enc-static.git
cd jbig2enc-static
git checkout cmake
cmake -B build -DJBIG2ENC_MINIMAL=ON
cmake --build build --config Release

# 3. Test (BMP/PBM only in minimal mode)
build\Release\jbig2.exe -s -a images\test.pbm > output.jb2
```

> **Note:** If you have Leptonica installed on your system, CMake will use it.
> Otherwise, it will look for a local copy in `subprojects/leptonica-*/`
> and build it automatically.

### Full build (all image formats)

```powershell
cmake -B build -DJBIG2ENC_MINIMAL=OFF
cmake --build build --config Release
```

This enables JPEG, TIFF, PNG, GIF, WebP and ZLIB support in Leptonica.
> **Caution:** With `JBIG2ENC_MINIMAL=OFF` and no system-installed Leptonica,
> CMake will try to download Leptonica from GitHub, which requires network access.

### Output

| File | Description |
|---|---|
| `build/Release/libjbig2enc.lib` | Static library (MSVC .lib format) |
| `build/Release/jbig2.exe` | Command-line encoder |
| `build/leptonica/src/Release/leptonica-1.87.0.lib` | Leptonica static library |

---

## Build Instructions (Linux / macOS — CMake)

```sh
# Clone and build
git clone https://github.com/Ding-yixia/jbig2enc-static.git
cd jbig2enc-static
git checkout cmake
cmake -B build -DJBIG2ENC_MINIMAL=ON
cmake --build build

# Test
./build/jbig2 -s -a images/test.pbm > output.jb2
```

---

## CMake Options

| Option | Default | Description |
|---|---|---|
| `JBIG2ENC_MINIMAL` | `OFF` | Disable Leptonica external image libs (JPEG/TIFF/PNG/GIF/WEBP/ZLIB) |
| `BUILD_SHARED_LIBS` | `OFF` | Build Leptonica as shared library (not recommended for static linking) |

---

## Branch Overview

| Branch | Build System | Description |
|---|---|---|
| [`main`](https://github.com/Ding-yixia/jbig2enc-static) | Meson | Full build with all image format deps |
| [`minimal-jbig2`](https://github.com/Ding-yixia/jbig2enc-static/tree/minimal-jbig2) | Meson | Minimal build (Leptonica only) |
| [`cmake`](https://github.com/Ding-yixia/jbig2enc-static/tree/cmake) | CMake | CMake build with `JBIG2ENC_MINIMAL` option |

---

## Known bugs

The refinement coding causes Acrobat to crash. It's not known if this is a bug
in Acrobat, though it may well be.

## Links

- [Original jbig2enc](https://github.com/agl/jbig2enc)
- [jbig2enc-samples](https://github.com/zdenop/jbig2enc-samples)
- [Leptonica](https://github.com/danbloomberg/leptonica)