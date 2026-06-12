# Build Details & Pitfalls — Minimal Build Branch (Meson)

> **Branch:** `minimal-jbig2` — Meson build system with **all** Leptonica external
> image format dependencies **disabled** (no libjpeg, libtiff, libpng, libgif,
> libwebp, or zlib). Only BMP and PNM (PBM/PGM/PPM) input formats are supported.

---

## Table of Contents

- [1. Prerequisites](#1-prerequisites)
- [2. Build Steps](#2-build-steps)
- [3. Output Files](#3-output-files)
- [4. Meson Configuration Details](#4-meson-configuration-details)
- [5. Difference from Full Build](#5-difference-from-full-build)
- [6. Build Pitfalls & Solutions](#6-build-pitfalls--solutions)
  - [6.1 Meson version requirement](#61-meson-version-requirement)
  - [6.2 VS Developer Shell required](#62-vs-developer-shell-required)
  - [6.3 Leptonica wrap fails without `python3` on Windows](#63-leptonica-wrap-fails-without-python3-on-windows)
  - [6.4 Disabling external Leptonica deps in Meson](#64-disabling-external-leptonica-deps-in-meson)
  - [6.5 Test image must be BMP/PNM](#65-test-image-must-be-bmppnm)
  - [6.6 leptonica:tests warning in Meson](#66-leptonicatests-warning-in-meson)
  - [6.7 MSVC toolchain requires Developer Shell](#67-msvc-toolchain-requires-developer-shell)
  - [6.8 File path backslash vs forward slash](#68-file-path-backslash-vs-forward-slash)
- [7. Common Errors](#7-common-errors)
- [8. Verification](#8-verification)

---

## 1. Prerequisites

### Windows

| Requirement | Version | Notes |
|---|---|---|
| **Visual Studio 2022** | ≥ 17.0 | Workload: "Desktop development with C++" |
| **Python 3.x** | ≥ 3.8 | Install from python.org |
| **Meson** | ≥ 1.10.0 | `pip install meson ninja` |

### Linux / macOS

| Requirement | Version |
|---|---|
| **Meson** | ≥ 1.10.0 (`pip install meson ninja`) |
| **C++ compiler** | C++17 capable (g++ ≥ 8, clang ≥ 10) |

---

## 2. Build Steps

### Windows

```powershell
# 1. Install Meson and Ninja
pip install meson ninja

# 2. Open Developer PowerShell for VS 2022
Import-Module "C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\Tools\Microsoft.VisualStudio.DevShell.dll"
Enter-VsDevShell -VsInstallPath "C:\Program Files\Microsoft Visual Studio\2022\Community" -SkipAutomaticLocation -DevCmdArguments "-arch=x64"

# 3. Clone and build
git clone https://github.com/Ding-yixia/jbig2enc-static.git
cd jbig2enc-static
git checkout minimal-jbig2
meson setup build --default-library=static
meson compile -C build

# 4. Test
meson test -C build
```

### Linux / macOS

```sh
pip install meson ninja
git clone https://github.com/Ding-yixia/jbig2enc-static.git
cd jbig2enc-static
git checkout minimal-jbig2
meson setup build --default-library=static
meson compile -C build
meson test -C build
```

---

## 3. Output Files

After a successful build:

| File | Description | Size (approx.) |
|---|---|---|
| `build/src/libjbig2enc.a` | jbig2enc static library | ~2.7 MB |
| `build/src/jbig2` / `jbig2.exe` | CLI encoder | ~4 MB |
| `build/subprojects/libleptonica.a` | Leptonica static library | ~25 MB |

**No** libjpeg.a, libtiff.a, libpng.a, or libz.a are produced — those
dependencies are completely excluded.

---

## 4. Meson Configuration Details

The key difference from the `main` branch is in `meson.build`:

```meson
'leptonica:libjpeg': 'disabled',
'leptonica:libtiff': 'disabled',
'leptonica:libpng': 'disabled',
'leptonica:libgif': 'disabled',
'leptonica:libjp2k': 'disabled',
'leptonica:libwebp': 'disabled',
'leptonica:libz': 'disabled',
```

All external format backends are set to `'disabled'`. Leptonica's core
image processing (which doesn't need these libraries) still compiles.
Only built-in BMP and PNM (PBM/PGM/PPM) I/O is available.

The subprojects for other libraries are removed from the default_options.

---

## 5. Difference from Full Build

| Aspect | `main` branch | `minimal-jbig2` branch |
|---|---|---|
| **Dependencies** | Leptonica + jpeg + tiff + png + zlib | **Only Leptonica** |
| **Subprojects** | 5 (leptonica, libjpeg-turbo, libpng, libtiff, zlib) | **1** (leptonica) |
| **Input formats** | All (JPEG, TIFF, PNG, BMP, PNM, ...) | BMP, PNM only |
| **Library size** | ~46 MB total | ~28 MB total |
| **Test image** | `feyn.tif` (TIFF) | `test.pbm` (PBM) |
| **Build time** | Longer (more deps to compile) | Shorter |

---

## 6. Build Pitfalls & Solutions

### 6.1 Meson version requirement

**Symptom:**
```
meson.build:7:0: ERROR: Meson version is 1.9.5 but project requires >= 1.10.0
```

**Fix:**
```powershell
pip install --upgrade meson ninja
```

### 6.2 VS Developer Shell required

**Symptom:**
```
Could not detect Ninja v1.8.2 or newer
```
or
```
ERROR: Could not detect C++ compiler
```

**Fix:**  
Always use **"Developer PowerShell for VS 2022"** (x64).

### 6.3 Leptonica wrap fails without `python3` on Windows

**Symptom:**
```
subprojects/leptonica-1.87.0/meson.build:138:0: ERROR: Program(s) ['python3'] found but not usable
```

**Root cause:**

Leptonica's `meson.build` runs:
```meson
find_program('python3', required: true)
```

On Windows, `python3` is not in PATH; only `python` or `py` exists.

**Fix (already applied in this repository):**
Modify Leptonica's `meson.build` to add a `python` fallback:
```meson
find_program('python3', 'python', required: true)
```

### 6.4 Disabling external Leptonica deps in Meson

**Background:**

Leptonica's own `meson_options.txt` defines these options:
```
'libjpeg', 'libtiff', 'libpng', 'libgif', 'libjp2k', 'libwebp', 'libz'
```

Setting them to `'disabled'` in our parent `meson.build` tells Meson to skip
those dependencies. Leptonica's `meson.build` respects these and generates
stub files (e.g., `jpegiostub.c` instead of `jpegio.c`) so the build succeeds
without the external libraries.

### 6.5 Test image must be BMP/PNM

**Symptom:**
```
build\src\jbig2.exe -s -a images\feyn.tif
Error in fopenReadStream: unable to read format of "feyn.tif"
```

**Root cause:**

With all Leptonica external format backends disabled, TIFF files cannot
be read. Only BMP and PNM (PBM/PGM/PPM) formats are available via
Leptonica's built-in I/O.

**Fix:**  
Use BMP or PBM images:
```powershell
build\src\jbig2.exe -s -a images\test.pbm
```

### 6.6 `leptonica:tests` warning in Meson

**Symptom:**
```
WARNING: Unknown option "leptonica:tests" for subproject "leptonica"
```

**Root cause:**

`default_options: { 'leptonica:tests': 'disabled' }` is a Leptonica subproject
option that may not exist in all versions.

**Fix:**  
This warning is harmless and can be ignored.

### 6.7 MSVC toolchain requires Developer Shell

See [§6.2](#62-vs-developer-shell-required).

### 6.8 File path backslash vs forward slash

**Symptom:**
```
Error in fopenReadStream: failed to open locally with tail test.pbm
Unable to open "C:\path\to\test.pbm"
```

**Fix:**  
Use forward slashes or run from the repo root:
```powershell
build\src\jbig2.exe -s -a images/test.pbm
```

---

## 7. Common Errors

### "Program 'python3' not found"

```
subprojects/leptonica-1.87.0/meson.build:138:0: ERROR: Program(s) ['python3'] found but not usable
```

See [§6.3](#63-leptonica-wrap-fails-without-python3-on-windows).

### "Unknown compiler(s): [clang, gcc, intel-cl]"

You're not in a VS Developer Shell. See [§6.2](#62-vs-developer-shell-required).

### "Unable to open 'feyn.tif'"

TIFF is disabled in this minimal build. Use BMP/PNM instead. See [§6.5](#65-test-image-must-be-bmppnm).

### "libleptonica.a: error adding symbols: File format not recognized"

This usually means the static library was built with a different
architecture (e.g., x86 .lib linked into x64 executable). Ensure you're
using the x64 toolchain.

---

## 8. Verification

```powershell
# Basic encoding test
build\src\jbig2.exe -s -a images\test.pbm > output.jb2
echo $LASTEXITCODE        # should be 0
Get-Item output.jb2 | Select Length  # should be > 0

# Multipage test
build\src\jbig2.exe -s -a images\test.pbm images\test.pbm > multi.jb2

# Run meson test suite
meson test -C build --verbose
```

---

*Last updated: 2026-06-13*