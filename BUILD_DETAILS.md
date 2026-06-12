# Build Details & Pitfalls — Main Branch (Meson Full Build)

> **Branch:** `main` — Meson build system with all Leptonica image format backends
> (libjpeg-turbo, libtiff, libpng, zlib). Supports all image formats (JPEG, TIFF,
> PNG, BMP, PNM, etc.).

---

## Table of Contents

- [1. Prerequisites](#1-prerequisites)
- [2. Build Steps](#2-build-steps)
- [3. Output Files](#3-output-files)
- [4. Meson Configuration Details](#4-meson-configuration-details)
- [5. Dependency Tree](#5-dependency-tree)
- [6. Build Pitfalls & Solutions](#6-build-pitfalls--solutions)
  - [6.1 Meson version requirement](#61-meson-version-requirement)
  - [6.2 Visual Studio Developer Shell required](#62-visual-studio-developer-shell-required)
  - [6.3 Meson wrap system fails due to network](#63-meson-wrap-system-fails-due-to-network)
  - [6.4 Wrap files reference nonexistent tarball](#64-wrap-files-reference-nonexistent-tarball)
  - [6.5 Wrap files are stale or out of date](#65-wrap-files-are-stale-or-out-of-date)
  - [6.6 libtiff wraps fails due to subproject nesting](#66-libtiff-wraps-fails-due-to-subproject-nesting)
  - [6.7 Leptonica wrap fails on Windows without shell](#67-leptonica-wrap-fails-on-windows-without-shell)
  - [6.8 Meson `find_program('python3', ...)` fails on Windows](#68-meson-find_programpython3--fails-on-windows)
  - [6.9 MSVC Runtime: /MD vs /MT](#69-msvc-runtime-md-vs-mt)
  - [6.10 Stripping during install fails on Windows](#610-stripping-during-install-fails-on-windows)
  - [6.11 Unstable toolset version 14.44](#611-unstable-toolset-version-1444)
  - [6.12 File path backslash vs forward slash](#612-file-path-backslash-vs-forward-slash)
- [7. Common Errors](#7-common-errors)
- [8. Verification](#8-verification)

---

## 1. Prerequisites

### Windows

| Requirement | Version | Notes |
|---|---|---|
| **Visual Studio 2022** | ≥ 17.0 | Workload: "Desktop development with C++" |
| **Python 3.x** | ≥ 3.8 | Install from python.org or via `winget install Python.Python.3.13` |
| **Meson** | ≥ 1.10.0 | `pip install meson ninja` |
| **Git** | any | Optional, for cloning the repo |

The MSVC compiler is **not** in the normal PATH. You must use a
**"Developer PowerShell for VS 2022"** (or run `vcvars64.bat`).
Only the **x64** toolchain works.

Meson wraps will automatically download and build all dependencies
(Leptonica, libjpeg-turbo, libtiff, libpng, zlib) — no manual installation needed.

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
#    Method A: Search → "Developer PowerShell for VS 2022"
#    Method B:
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

### Linux / macOS

```sh
pip install meson ninja
git clone https://github.com/Ding-yixia/jbig2enc-static.git
cd jbig2enc-static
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
| `build/subprojects/libjpeg.a` | libjpeg-turbo static library | ~12 MB |
| `build/subprojects/libtiff.a` | libtiff static library | ~5.8 MB |
| `build/subprojects/libz.a` | zlib static library | ~882 KB |

Total static library output: ~46 MB (all deps combined).

---

## 4. Meson Configuration Details

The `meson.build` file configures:

- **C++ standard**: C++17
- **Optimization**: debugoptimized (with LTO enabled)
- **Static libraries**: all dependencies built as static via `--default-library=static`

Key `default_options` for Leptonica and its deps:

```meson
'leptonica:libjpeg': 'enabled',
'leptonica:libtiff': 'enabled',
'leptonica:libz': 'enabled',
'leptonica:default_library': 'static',
'libjpeg-turbo:default_library': 'static',
'libpng:default_library': 'static',
'libtiff:default_library': 'static',
'zlib:default_library': 'static',
```

Meson's wrap system uses `.wrap` files in `subprojects/` to declare
dependencies. These wraps point to release tarballs on GitHub.

---

## 5. Dependency Tree

```
jbig2enc
  ├── libjbig2enc.a          (your code)
  └── libleptonica.a         (via wrap)
        ├── libjpeg.a        (libjpeg-turbo wrap)
        ├── libtiff.a        (libtiff wrap)
        │     ├── libjpeg.a  (same as above)
        │     └── libz.a     (zlib wrap)
        ├── libpng.a         (libpng wrap)
        └── libz.a           (zlib wrap)
```

---

## 6. Build Pitfalls & Solutions

### 6.1 Meson version requirement

**Symptom:**
```
meson.build:7:0: ERROR: Meson version is 1.9.5 but project requires >= 1.10.0
```

**Root cause:**

jbig2enc needs Meson ≥ 1.10.0 for features like `license_files` and
improved wrap support. Older Meson versions don't support these.

**Fix:**
```powershell
pip install --upgrade meson ninja
meson --version  # verify ≥ 1.10.0
```

### 6.2 Visual Studio Developer Shell required

**Symptom:**
```
'ninja' is not recognized as an internal or external command
```
or
```
Could not detect Ninja v1.8.2 or newer
```

**Root cause:**

Meson needs Ninja in PATH. When you install ninja via pip, it goes to
Python's Scripts directory. If that's not in PATH, Ninja won't be found.

More importantly, the MSVC compiler (`cl.exe`) is **only** available
in the VS Developer Shell. Running Meson from a normal PowerShell
will fail with:
```
ERROR: Could not detect C++ compiler
```

**Fix:**  
Always use **"Developer PowerShell for VS 2022"** .

### 6.3 Meson wrap system fails due to network

**Symptom:**
```
Downloading libjpeg-turbo source from https://github.com/... failed
Recv failure: Connection was reset
```

**Root cause:**

Meson wraps download source tarballs from GitHub during `meson setup`.
If network is unstable or blocked, the download fails.

**Fix:**  
The `subprojects/` directory is included in this git repository, so
wraps are pre-populated. If a fresh checkout still needs network:

1. Ensure `subprojects/` contains all required source directories
2. Run with `--wrap-mode=nodownload` to force local-only:
   ```powershell
   meson setup build --default-library=static --wrap-mode=nodownload
   ```

### 6.4 Wrap files reference nonexistent tarball

**Symptom:**
```
Downloading leptonica source from https://github.com/DanBloomberg/leptonica/releases/download/1.87.0/leptonica-1.87.0.tar.gz
FAILED: hash expected SHA256=xxx, got SHA256=yyy
```

**Root cause:**

GitHub releases can be re-uploaded with different hashes. If original
tarballs are removed or replaced, the wrap file's hash won't match.

**Fix:**  
Update the wrap file with the correct hash. Find the new hash with:
```powershell
certutil -hashfile leptonica-1.87.0.tar.gz SHA256
```

### 6.5 Wrap files are stale or out of date

**Symptom:**
```
subprojects/libjpeg-turbo.wrap:3: ERROR: File "libjpeg-turbo-3.1.4.1.tar.gz" does not exist
```

**Root cause:**

The wrap file points to a tarball filename that doesn't exist in the
`subprojects/packagecache/` directory. This happens when wraps are
updated but the cached tarballs are missing.

**Fix:**  
Delete the `subprojects/packagecache/` directory and let Meson re-download:
```powershell
Remove-Item -Path "subprojects/packagecache" -Recurse -Force
meson setup --wipe build
```

### 6.6 libtiff wraps fails due to subproject nesting

**Symptom:**
```
subprojects/libtiff.wrap: Could not find subproject "libjpeg-turbo"
```

**Root cause:**

libtiff depends on libjpeg-turbo. When built as a Meson subproject,
libtiff's own wrap may reference libjpeg-turbo. If the wrap resolution
fails, the build breaks.

**Fix:**
Wrap nesting is handled by Meson's dependency resolution. If it fails,
ensure the dependency wraps are present in `subprojects/` and run:
```powershell
meson subprojects download
```

### 6.7 Leptonica wrap fails on Windows without shell

**Symptom:**
```
subprojects/leptonica-1.87.0/meson.build:138:0: ERROR: Program(s) ['python3'] found but not usable
```

**Root cause:**

Leptonica's Meson build tries to find `python3` to run a script. On Windows,
`python3` doesn't exist — only `python` or `py`. The Meson wrap's
`find_program('python3', ...)` call fails.

**Fix (adopted in this repository):**
Modify Leptonica's `meson.build` to fall back to `python`:
```meson
find_program('python3', 'python', required: true)
```

This is already done in the included Leptonica source.

### 6.8 Meson `find_program('python3', ...)` fails on Windows

Same as above. The fix is to provide a `python` fallback in the
Leptonica `meson.build`.

### 6.9 MSVC Runtime: /MD vs /MT

**Symptom:**  
Linking errors about `LIBCMT.lib` vs `MSVCRT.lib`.

**Root cause:**

By default, Meson with MSVC uses `/MD` (dynamic CRT). For fully static
binaries, you need `/MT` (static CRT).

**Current setting:**  
Meson defaults to `/MD`. To use `/MT`, add:
```powershell
meson setup build --default-library=static -Dc_link_args="-MT" -Dcpp_link_args="-MT"
```

Note: This may cause issues if any dependency expects `/MD`.

### 6.10 Stripping during install fails on Windows

**Symptom:**
```
strip: failed to open file: build/src/jbig2.exe
```

**Root cause:**

The `install()` target tries to strip the binary. On Windows with
MSVC, there is no `strip` utility in PATH.

**Fix:**  
Installation is optional. Skip it or install from the build dir directly:
```powershell
meson compile -C build
copy build\src\jbig2.exe .
```

### 6.11 Unstable toolset version 14.44

**Symptom:**  
Linker crashes with `LNK1000` or binary fails at runtime.

**Root cause:**

VS 2022 17.14.x includes the experimental **v143_xp** toolset. The stable
toolset is **v143**. Mismatched toolsets cause linker failures.

**Fix:**  
Ensure you use the correct DevShell:
```powershell
Enter-VsDevShell -VsInstallPath "..." -SkipAutomaticLocation -DevCmdArguments "-arch=x64"
```

### 6.12 File path backslash vs forward slash

**Symptom:**
```
Error in fopenReadStream: failed to open locally with tail feyn.tif
Unable to open "images\feyn.tif"
```

**Root cause:**

Leptonica's `fopenReadStream()` splits paths by `/`. On Windows with
backslash paths, it may not correctly parse the filename.

**Fix:**  
Use forward slashes in paths or run from the repository root:
```powershell
build\src\jbig2.exe -s -a images/feyn.tif
```

---

## 7. Common Errors

### "ERROR: Program 'python3' not found"

```
subprojects/leptonica-1.87.0/meson.build:138:0: ERROR: Program(s) ['python3'] found but not usable
```

On Windows, `python3` is not in PATH. Only `python` exists.
See [§6.7](#67-leptonica-wrap-fails-on-windows-without-shell).

### "Unknown compiler(s): [clang, gcc, intel-cl]"

```
meson.build:1:0: ERROR: Unknown compiler(s): [clang, gcc, intel-cl]
```

You're not in a VS Developer Shell. The MSVC compiler (`cl.exe`) is not
in PATH. See [§6.2](#62-visual-studio-developer-shell-required).

### "Could not detect Ninja"

```
Could not detect Ninja v1.8.2 or newer
```

Run `pip install ninja` and ensure Python's Scripts directory is in PATH.

### "Failed to process wrap dependency"

General wrap failure. Try:
```powershell
meson subprojects download
meson setup --wipe build
```

---

## 8. Verification

After building, verify the encoder works:

```powershell
# Basic encoding test with TIFF image
build\src\jbig2.exe -s -a images\feyn.tif > output.jb2

# Check exit code (0 = success)
echo $LASTEXITCODE

# Check output is non-empty
Get-Item output.jb2 | Select Length
```

Run the full test suite:
```powershell
meson test -C build --verbose
```

---

*Last updated: 2026-06-13*