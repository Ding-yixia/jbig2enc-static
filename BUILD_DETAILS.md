# Build Details & Pitfalls — CMake Branch

> **Branch:** `cmake` — CMake build system with FetchContent / local Leptonica fallback.

---

## Table of Contents

- [1. Prerequisites](#1-prerequisites)
- [2. Build Steps](#2-build-steps)
- [3. Output Files](#3-output-files)
- [4. CMake Options](#4-cmake-options)
- [5. Build Pitfalls & Solutions](#5-build-pitfalls--solutions)
  - [5.1 SW_BUILD defaults to ON on Windows](#51-sw_build-defaults-to-on-on-windows)
  - [5.2 Leptonica header prefix mismatch](#52-leptonica-header-prefix-mismatch)
  - [5.3 endianness.h is a generated file](#53-endiannessh-is-a-generated-file)
  - [5.4 Network unreachable for FetchContent](#54-network-unreachable-for-fetchcontent)
  - [5.5 MSVC Runtime: /MD vs /MT](#55-msvc-runtime-md-vs-mt)
  - [5.6 Unstable toolset version 14.44](#56-unstable-toolset-version-1444)
  - [5.7 Leptonica CMake version requirement](#57-leptonica-cmake-version-requirement)
  - [5.8 Leptonica `endianness.h.in` placeholder](#58-leptonica-endiannesshin-placeholder)
  - [5.9 Leptonica version number mismatch](#59-leptonica-version-number-mismatch)
  - [5.10 File path backslash vs forward slash](#510-file-path-backslash-vs-forward-slash)
- [6. Common Errors](#6-common-errors)
- [7. Verification](#7-verification)

---

## 1. Prerequisites

### Windows

| Requirement | Version | Notes |
|---|---|---|
| **Visual Studio 2022** | ≥ 17.0 | Workload: "Desktop development with C++" |
| **CMake** | ≥ 3.14 | Download from https://cmake.org/download/ |

The MSVC compiler is **not** in the normal PATH. You must use a
**"Developer PowerShell for VS 2022"** (or run `vcvars64.bat`).
Only the **x64** toolchain works with this build. The x86 toolchain
causes `LNK1112: module machine type 'x86' conflicts with target machine type 'x64'`
during linking.

CMake ≥ 3.11 is needed for `FetchContent`. Version 3.14+ is
recommended for better policy support. CMake 4.x is also supported.

### Linux / macOS

| Requirement | Version | Notes |
|---|---|---|
| **CMake** | ≥ 3.14 | `apt install cmake` / `brew install cmake` |
| **C++ compiler** | C++17 capable | g++ ≥ 8, clang ≥ 10 |

---

## 2. Build Steps

### Windows — Minimal build (no external image libraries)

```powershell
# 1. Open Developer PowerShell for VS 2022
#    Method A: Search → "Developer PowerShell for VS 2022"
#    Method B:
Import-Module "C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\Tools\Microsoft.VisualStudio.DevShell.dll"
Enter-VsDevShell -VsInstallPath "C:\Program Files\Microsoft Visual Studio\2022\Community" -SkipAutomaticLocation -DevCmdArguments "-arch=x64"

# 2. Clone & checkout
git clone https://github.com/Ding-yixia/jbig2enc-static.git
cd jbig2enc-static
git checkout cmake

# 3. Configure
cmake -B build -DJBIG2ENC_MINIMAL=ON

# 4. Build
cmake --build build --config Release

# 5. Test
build\Release\jbig2.exe -s -a images\test.pbm > output.jb2
```

### Windows — Full build (all image formats)

```powershell
cmake -B build -DJBIG2ENC_MINIMAL=OFF
cmake --build build --config Release
```

With `JBIG2ENC_MINIMAL=OFF` and no system-installed Leptonica, CMake will try
to download Leptonica from GitHub. If network is unavailable, see
[§5.4](#54-network-unreachable-for-fetchcontent).

### Linux / macOS

```sh
git clone https://github.com/Ding-yixia/jbig2enc-static.git
cd jbig2enc-static
git checkout cmake
cmake -B build -DJBIG2ENC_MINIMAL=ON
cmake --build build
./build/jbig2 -s -a images/test.pbm > output.jb2
```

---

## 3. Output Files

After a successful build:

| File | Description | Size (approx.) |
|---|---|---|
| `build/Release/jbig2.exe` | CLI encoder | ~80 KB |
| `build/Release/libjbig2enc.lib` | Static library | ~300 KB |
| `build/leptonica/src/Release/leptonica-1.87.0.lib` | Leptonica static lib | ~12 MB |

With `JBIG2ENC_MINIMAL=ON`, no additional `.lib` files are produced for
JPEG, TIFF, PNG, etc. — those are completely excluded.

---

## 4. CMake Options

### `JBIG2ENC_MINIMAL`

| Value | Effect |
|---|---|
| `ON`  | Leptonica built **without** JPEG, TIFF, PNG, GIF, WebP, OpenJPEG, or ZLIB. Only built-in BMP/PNM formats work. |
| `OFF` (default) | Leptonica built **with** all format backends. Requires network or system-installed Leptonica. |

Setting this to `ON` maps to Leptonica's own CMake options:
```
ENABLE_JPEG=OFF  ENABLE_TIFF=OFF  ENABLE_PNG=OFF
ENABLE_GIF=OFF   ENABLE_WEBP=OFF  ENABLE_OPENJPEG=OFF  ENABLE_ZLIB=OFF
```

### `SW_BUILD`

Leptonica's option, forced to `OFF` by our CMakeLists.txt. See [§5.1](#51-sw_build-defaults-to-on-on-windows).

---

## 5. Build Pitfalls & Solutions

### 5.1 SW_BUILD defaults to ON on Windows

**Symptom:**
```
CMake Error at subprojects/leptonica-1.87.0/CMakeLists.txt:175 (find_package):
  By not providing "FindSW.cmake" in CMAKE_MODULE_PATH this project has asked
  CMake to find a package configuration file provided by "SW"...
```

**Root cause:**

Leptonica's `CMakeLists.txt` contains:
```cmake
if(WIN32)
  option(SW_BUILD "Build with sw" ON)
else()
  option(SW_BUILD "Build with sw" OFF)
endif()
```
On Windows, `SW_BUILD` (which triggers the `find_package(SW)` path) is ON by
default. When all `ENABLE_*` options are OFF, the code still enters the
`else()` branch that requires the `SW` package.

**Fix:**
```cmake
set(SW_BUILD OFF CACHE BOOL "" FORCE)
```
This must be set **before** `FetchContent_MakeAvailable()` or `add_subdirectory()`
so Leptonica reads it during its configuration phase.

### 5.2 Leptonica header prefix mismatch

**Symptom:**
```
jbig2enc.cc:26:10: fatal error: 'leptonica/allheaders.h' file not found
jbig2sym.cc:31:10: fatal error: 'leptonica/allheaders.h' file not found
jbig2comparator.cc:30:10: fatal error: 'leptonica/allheaders.h' file not found
```

**Root cause:**

The jbig2enc source code includes headers as:
```cpp
#include "leptonica/allheaders.h"
```

When Leptonica is **installed** on the system, headers are placed at:
```
<prefix>/include/leptonica/allheaders.h
```
So adding `<prefix>/include/` to the include path works.

But when building Leptonica **from source** via `add_subdirectory()` or
`FetchContent`, the headers live at:
```
<source_root>/src/allheaders.h
```
There is **no** `leptonica/` subdirectory in the source tree. The `leptonica/`
prefix is only created during the **install** step:
```cmake
install(FILES ${hdr} ... DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/leptonica)
```

**Fix (adopted in this branch):**

Create a staging include directory that mirrors the installed layout:
```cmake
file(COPY "${LEPTONICA_SOURCE_ROOT}/src/"
     DESTINATION "${LEPTONICA_STAGING}/leptonica")
include_directories(BEFORE "${LEPTONICA_STAGING}")
```

This copies all `src/` contents into a `leptonica/` subdirectory under a
staging include path, so `#include "leptonica/allheaders.h"` resolves.

### 5.3 endianness.h is a generated file

**Symptom:**
```
alltypes.h:36:10: fatal error: 'endianness.h' file not found
```

**Root cause:**

Leptonica's `alltypes.h` (which is included by `allheaders.h`) includes
`endianness.h`. This file is **generated** from `endianness.h.in` by CMake's
`configure_file()` in `cmake/Configure.cmake`:

```cmake
configure_file(
    ${PROJECT_SOURCE_DIR}/src/endianness.h.in
    ${PROJECT_BINARY_DIR}/src/endianness.h
    @ONLY)
```

The generated file is placed in Leptonica's **build** directory, **not** the
source directory. With `add_subdirectory()`, the build dir is
`<repo_root>/build-cmake/leptonica/src/endianness.h`.

Leptonica's `target_include_directories` only adds `${CMAKE_CURRENT_SOURCE_DIR}/src`
(the source dir), not `${CMAKE_CURRENT_BINARY_DIR}/src` (the build dir).
So the generated header is invisible to consumers.

**Fix:**
```cmake
set(LEPTONICA_BIN_INCLUDE "${CMAKE_BINARY_DIR}/leptonica/src")
if(EXISTS "${LEPTONICA_BIN_INCLUDE}/endianness.h")
  include_directories(BEFORE "${LEPTONICA_BIN_INCLUDE}")
endif()
```

### 5.4 Network unreachable for FetchContent

**Symptom:**
```
CMake Error: downloading 'https://github.com/.../leptonica-1.87.0.tar.gz' failed
  status_code: 56
  status_string: "Failure when receiving data from the peer"
```

**Root cause:**

The `FetchContent_Declare` with `URL` tries to download Leptonica from GitHub.
If the network is unreachable or blocked (e.g., behind a firewall, VPN issues),
the download fails.

**Fix (adopted in this branch):**

Check for a local copy of Leptonica source first:
```cmake
set(LEPTONICA_LOCAL_SOURCE "${CMAKE_CURRENT_SOURCE_DIR}/subprojects/leptonica-1.87.0")
if(EXISTS "${LEPTONICA_LOCAL_SOURCE}/CMakeLists.txt")
  # Use local source
  add_subdirectory("${LEPTONICA_LOCAL_SOURCE}" "leptonica" EXCLUDE_FROM_ALL)
else()
  # Fallback: FetchContent from URL
  FetchContent_Declare(leptonica URL "...")
  FetchContent_MakeAvailable(leptonica)
endif()
```

The `subprojects/` directory is included in the git repository so users
don't need network access.

### 5.5 MSVC Runtime: /MD vs /MT

**Symptom:**  
Linking errors if jbig2enc and Leptonica use different MSVC runtimes.

**Root cause:**

The original CMakeLists.txt uses `/MD` (dynamic CRT), which produces executables
that depend on `msvcp140.dll` and `vcruntime140.dll`. If you want a fully
standalone executable (no DLL dependencies), use `/MT` (static CRT).

**Current setting:**
```cmake
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /MT")
```

`/MT` is used for fully static binaries. If you need `/MD` instead, change
this flag.

**Note:** The original project used `/MD`. We switched to `/MT` for
self-contained static binaries.

### 5.6 Unstable toolset version 14.44

**Symptom:**  
Compilation succeeds but linker crashes with `LNK1000` or similar errors.

**Root cause:**

VS 2022 17.14.x includes the experimental **v143_xp** toolset. The stable
toolset is **v143**. Mismatched toolsets cause linker failures.

**Fix:**  
Ensure `Enter-VsDevShell` uses `-DevCmdArguments "-arch=x64"` (not
`-arch=x64 -host_arch=x64 -winsdk=` which may pick the wrong toolset).

### 5.7 Leptonica CMake version requirement

**Symptom:**
```
CMake Error at CMakeLists.txt:3 (cmake_minimum_required):
  CMake 3.10 or higher is required.
```

**Root cause:**

The jbig2enc `CMakeLists.txt` originally required only CMake 3.10. But
Leptonica 1.87.0 requires newer CMake features. When we use
`FetchContent` + `add_subdirectory`, Leptonica's own CMakeLists.txt
may need a higher CMake version.

**Fix:**  
We set `cmake_minimum_required(VERSION 3.14)` in the top-level CMakeLists.txt.

### 5.8 Leptonica `endianness.h.in` placeholder

**Background:**

`endianness.h.in` is a template file:
```cmake
@ENDIANNESS@
```
During CMake configure, `test_big_endian()` detects the platform endianness
and substitutes `L_BIG_ENDIAN` or `L_LITTLE_ENDIAN`.

On x64 Windows, this always produces `L_LITTLE_ENDIAN`.

### 5.9 Leptonica version number mismatch

**Symptom:**  
Warning during `add_subdirectory`:

```
CMake Warning: Manually-specified variables were not used by the project:
  leptonica:tests
  leptonica:progs
```

**Root cause:**

Our `default_options` in `meson.build` set `'leptonica:tests': 'disabled'`
and `'leptonica:progs': 'disabled'`. These are Meson options and have no
effect when building with CMake.

**Fix:**  
These warnings are harmless. For CMake, the equivalent options are
`BUILD_PROG=OFF` which we set explicitly.

### 5.10 File path backslash vs forward slash

**Symptom:**
```
Error in fopenReadStream: failed to open locally with tail test.pbm
Unable to open "C:\Users\...\test.pbm"
```

**Root cause:**

Leptonica's `fopenReadStream()` splits path by `/` and takes the last
component as the "tail". On Windows with backslash paths, the splitting
may not work correctly because the path is treated as a single component.

**Fix:**  
Use forward slashes in paths: `images/test.pbm` instead of `images\test.pbm`.
Or copy the file to the current working directory.

---

## 6. Common Errors

### "Cannot find required library Leptonica"

```
Cannot find required library Leptonica. Quitting!
```

If `JBIG2ENC_MINIMAL=ON` and `subprojects/` is present, CMake should auto-detect
it. If not:

1. Ensure `subprojects/leptonica-1.87.0/` exists
2. Check `cmake -B build` output for "Using local Leptonica source"
3. If missing, clone or copy Leptonica source to `subprojects/`

### "fatal error C1083: Cannot open include file: 'endianness.h'"

See [§5.3](#53-endiannessh-is-a-generated-file). The fix is to add Leptonica's
build dir to include paths.

### "LNK1112: module machine type 'x86' conflicts with target machine type 'x64'"

You're using the x86 (32-bit) toolchain. Open **x64** Developer PowerShell:

```powershell
Enter-VsDevShell -VsInstallPath "..." -SkipAutomaticLocation -DevCmdArguments "-arch=x64"
```

### "The target "leptonica" does not exist"

```
CMake Error at CMakeLists.txt:92 (if):
  if given arguments:
    "TARGET" "leptonica"
  Unknown arguments specified
```

This is a CMake version issue. CMake < 3.21 treats `if(TARGET ...)` differently.
Upgrade to CMake ≥ 3.14 (preferably 3.21+).

---

## 7. Verification

After building, verify the encoder works:

```powershell
# Basic encoding test
build\Release\jbig2.exe -s -a images\test.pbm > output.jb2

# Check exit code (0 = success)
echo $LASTEXITCODE

# Check output is non-empty
Get-Item output.jb2 | Select Length
```

Expected output: A non-empty `output.jb2` file containing JBIG2 encoded data.

For a more thorough test, encode a multipage PBM and verify size reduction:

```powershell
build\Release\jbig2.exe -s -a images\test.pbm images\test.pbm > multi.jb2
```

---

*Last updated: 2026-06-13*