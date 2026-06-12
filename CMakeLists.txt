cmake_minimum_required(VERSION 3.14)
project(jbig2enc CXX)
file(READ "${CMAKE_CURRENT_SOURCE_DIR}/VERSION" Version)
string(STRIP "${Version}" Version)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Option: minimal build (disable Leptonica external format libs)
option(JBIG2ENC_MINIMAL "Minimal build: disable Leptonica JPEG/TIFF/PNG/GIF/WEBP/ZLIB support" OFF)

if(NOT CMAKE_BUILD_TYPE)
  message(STATUS "Setting build type to 'Release' as none was specified.")
  set(CMAKE_BUILD_TYPE
      Release
      CACHE STRING "Choose the type of build." FORCE)
  set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS "Debug" "Release")
endif()

# ##############################################################################
# jbig2enc library
# ##############################################################################
add_definitions(-DVERSION="${Version}")

if(WIN32)
  set(LIBS ${LIBS} Ws2_32)
  if(MSVC)
    add_definitions(-DWIN32 -D_LIB -D_CONSOLE -D_CRT_SECURE_NO_WARNINGS -D_SCL_SECURE_NO_WARNINGS)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /MT")
    # Suppress common warnings in release builds
    foreach(warn_flag 4267 4996 4334 4244 4305)
      set(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} /wd${warn_flag}")
    endforeach()
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /MP")
  endif()
else()
  set(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} -O2 -DNDEBUG")
  set(CMAKE_CXX_FLAGS_DEBUG
      "${CMAKE_CXX_FLAGS_DEBUG} -DUNIFICATION_DEBUGGING -Wall -DDEBUG -pedantic -Og")
endif()

if(NOT DEFINED CMAKE_DEBUG_POSTFIX)
  set(CMAKE_DEBUG_POSTFIX "d")
endif()

# ##############################################################################
# Leptonica — FetchContent fallback
# ##############################################################################
set(MINIMUM_LEPTONICA_VERSION 1.74)

# Try to find system Leptonica first
find_package(PkgConfig QUIET)
find_package(Leptonica ${MINIMUM_LEPTONICA_VERSION} CONFIG QUIET)
if(NOT Leptonica_FOUND AND PKG_CONFIG_EXECUTABLE)
  pkg_check_modules(Leptonica lept>=${MINIMUM_LEPTONICA_VERSION} QUIET)
endif()

if(NOT Leptonica_FOUND)
  # Check for a local copy in the source tree (e.g. from git submodules or meson wraps)
  set(LEPTONICA_LOCAL_SOURCE "${CMAKE_CURRENT_SOURCE_DIR}/subprojects/leptonica-1.87.0")
  if(EXISTS "${LEPTONICA_LOCAL_SOURCE}/CMakeLists.txt")
    message(STATUS "Using local Leptonica source: ${LEPTONICA_LOCAL_SOURCE}")

    # Configure Leptonica options
    set(BUILD_PROG    OFF CACHE BOOL "" FORCE)
    set(STRICT_CONF   OFF CACHE BOOL "" FORCE)
    set(SW_BUILD      OFF CACHE BOOL "" FORCE)

    if(JBIG2ENC_MINIMAL)
      message(STATUS "JBIG2ENC_MINIMAL=ON: disabling Leptonica external image format support")
      set(ENABLE_JPEG   OFF CACHE BOOL "" FORCE)
      set(ENABLE_TIFF   OFF CACHE BOOL "" FORCE)
      set(ENABLE_PNG    OFF CACHE BOOL "" FORCE)
      set(ENABLE_GIF    OFF CACHE BOOL "" FORCE)
      set(ENABLE_WEBP   OFF CACHE BOOL "" FORCE)
      set(ENABLE_OPENJPEG OFF CACHE BOOL "" FORCE)
      set(ENABLE_ZLIB   OFF CACHE BOOL "" FORCE)
    else()
      set(ENABLE_JPEG   ON  CACHE BOOL "" FORCE)
      set(ENABLE_TIFF   ON  CACHE BOOL "" FORCE)
      set(ENABLE_PNG    ON  CACHE BOOL "" FORCE)
      set(ENABLE_GIF    ON  CACHE BOOL "" FORCE)
      set(ENABLE_WEBP   ON  CACHE BOOL "" FORCE)
      set(ENABLE_OPENJPEG ON CACHE BOOL "" FORCE)
      set(ENABLE_ZLIB   ON  CACHE BOOL "" FORCE)
    endif()

    set(BUILD_SHARED_LIBS OFF)
    add_subdirectory("${LEPTONICA_LOCAL_SOURCE}" "leptonica" EXCLUDE_FROM_ALL)

    if(TARGET leptonica)
      set(Leptonica_LIBRARIES leptonica)
      set(Leptonica_INCLUDE_DIRS "${LEPTONICA_LOCAL_SOURCE}")
      set(LEPTONICA_SOURCE_ROOT "${LEPTONICA_LOCAL_SOURCE}")
    else()
      message(FATAL_ERROR "Leptonica add_subdirectory failed to produce a target")
    endif()
  else()
    # Fallback: try downloading via FetchContent
    message(STATUS "Local Leptonica not found. Downloading via FetchContent...")
    include(FetchContent)

    # Prefer a cached local tarball (can be placed by the user)
    set(LEPTONICA_URL "https://github.com/DanBloomberg/leptonica/releases/download/1.87.0/leptonica-1.87.0.tar.gz")
    set(LEPTONICA_HASH "SHA256=C73363397F96EB1295602BF44D708A994AD42046C791BF03EA0505D829BDB6A7")
    if(DEFINED CACHED_LEPTONICA_TARBALL AND EXISTS "${CACHED_LEPTONICA_TARBALL}")
      FetchContent_Declare(leptonica URL "${CACHED_LEPTONICA_TARBALL}")
    else()
      FetchContent_Declare(leptonica URL "${LEPTONICA_URL}" URL_HASH "${LEPTONICA_HASH}")
    endif()

    set(BUILD_PROG    OFF CACHE BOOL "" FORCE)
    set(STRICT_CONF   OFF CACHE BOOL "" FORCE)
    set(SW_BUILD      OFF CACHE BOOL "" FORCE)

    if(JBIG2ENC_MINIMAL)
      set(ENABLE_JPEG   OFF CACHE BOOL "" FORCE)
      set(ENABLE_TIFF   OFF CACHE BOOL "" FORCE)
      set(ENABLE_PNG    OFF CACHE BOOL "" FORCE)
      set(ENABLE_GIF    OFF CACHE BOOL "" FORCE)
      set(ENABLE_WEBP   OFF CACHE BOOL "" FORCE)
      set(ENABLE_OPENJPEG OFF CACHE BOOL "" FORCE)
      set(ENABLE_ZLIB   OFF CACHE BOOL "" FORCE)
    else()
      set(ENABLE_JPEG   ON  CACHE BOOL "" FORCE)
      set(ENABLE_TIFF   ON  CACHE BOOL "" FORCE)
      set(ENABLE_PNG    ON  CACHE BOOL "" FORCE)
      set(ENABLE_GIF    ON  CACHE BOOL "" FORCE)
      set(ENABLE_WEBP   ON  CACHE BOOL "" FORCE)
      set(ENABLE_OPENJPEG ON CACHE BOOL "" FORCE)
      set(ENABLE_ZLIB   ON  CACHE BOOL "" FORCE)
    endif()

    set(BUILD_SHARED_LIBS OFF)
    FetchContent_MakeAvailable(leptonica)

    if(TARGET leptonica)
      set(Leptonica_LIBRARIES leptonica)
      set(Leptonica_INCLUDE_DIRS "${leptonica_SOURCE_DIR}/src")
      set(LEPTONICA_SOURCE_ROOT "${leptonica_SOURCE_DIR}")
    else()
      message(FATAL_ERROR "Leptonica FetchContent failed to produce a target")
    endif()
  endif()
else()
  message(STATUS "Found leptonica version: ${Leptonica_VERSION}")
endif()

# Add Leptonica include paths
# For bundled builds (add_subdirectory / FetchContent), create a staging include
# directory with the "leptonica/" prefix so "leptonica/allheaders.h" resolves.
if(DEFINED LEPTONICA_SOURCE_ROOT AND EXISTS "${LEPTONICA_SOURCE_ROOT}/src/allheaders.h")
  set(LEPTONICA_STAGING "${CMAKE_BINARY_DIR}/leptonica-staging/include")
  file(COPY "${LEPTONICA_SOURCE_ROOT}/src/" DESTINATION "${LEPTONICA_STAGING}/leptonica")
  include_directories(BEFORE "${LEPTONICA_STAGING}")
  # Leptonica generates endianness.h and config_auto.h in its binary dir
  set(LEPTONICA_BIN_INCLUDE "${CMAKE_BINARY_DIR}/leptonica/src")
  if(EXISTS "${LEPTONICA_BIN_INCLUDE}/endianness.h")
    include_directories(BEFORE "${LEPTONICA_BIN_INCLUDE}")
  endif()
endif()

# For system-installed Leptonica, use the found include dirs
include_directories(${Leptonica_INCLUDE_DIRS})

# ##############################################################################
# Sources
# ##############################################################################
set(libjbig2enc_src
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2arith.cc"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2comparator.cc"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2enc.cc"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2sym.cc")
set(libjbig2enc_hdr
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2arith.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2comparator.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2enc.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2segments.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2structs.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2sym.h")

add_library(libjbig2enc STATIC ${libjbig2enc_src} ${libjbig2enc_hdr})
set_target_properties(libjbig2enc PROPERTIES DEBUG_POSTFIX ${CMAKE_DEBUG_POSTFIX})
target_link_libraries(libjbig2enc PUBLIC ${Leptonica_LIBRARIES} ${LIBS})
target_include_directories(libjbig2enc PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/src")

if(MSVC)
  set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} setargv.obj")
endif()

install(
  TARGETS libjbig2enc
  RUNTIME DESTINATION bin
  LIBRARY DESTINATION lib
  ARCHIVE DESTINATION lib)
install(FILES "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2enc.h" DESTINATION include/)
install(FILES "${CMAKE_CURRENT_SOURCE_DIR}/jbig2topdf.py" DESTINATION bin/)

# ##############################################################################
# Programs
# ##############################################################################
add_executable(jbig2 "${CMAKE_CURRENT_SOURCE_DIR}/src/jbig2.cc")
set_target_properties(jbig2 PROPERTIES DEBUG_POSTFIX ${CMAKE_DEBUG_POSTFIX})
target_link_libraries(jbig2 PRIVATE libjbig2enc ${Leptonica_LIBRARIES} ${LIBS})
install(
  TARGETS jbig2
  RUNTIME DESTINATION bin
  LIBRARY DESTINATION lib
  ARCHIVE DESTINATION lib)