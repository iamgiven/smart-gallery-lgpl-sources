# Smart Gallery: LGPL library sources

This repository holds the source code and build scripts for the open-source
video libraries that the Android app **Smart Gallery** uses for its built-in
video player. It is published so that anyone can get, change and rebuild these
libraries, as the GNU Lesser General Public License (LGPL) asks.

The app itself is not open source and is not in this repository. Only the
libraries below are.

## What is here

- `buildscripts/` and `libmpv/`: build scripts and the small Android wrapper,
  based on [libmpv-android](https://github.com/jarnedemeulemeester/libmpv-android)
  v1.0.0 (MIT license, see `LICENSE` and `README.libmpv-android.md`).
- The release **smart-gallery-lgpl-sources** has a single archive with this
  repository plus the exact source code of every library listed below.

## Libraries and versions

| Library | Version | License |
|---|---|---|
| mpv | 0.41.0 (41f6a6450684) | LGPL 2.1 or later (built with `-Dgpl=false`) |
| FFmpeg | 8.1 (9047fa1b084f) | LGPL 2.1 or later (built without `--enable-gpl` and `--enable-version3`) |
| libplacebo | 7.360.1 (cee9b076f2c6) | LGPL 2.1 or later |
| GNU FriBidi | 1.0.16 (68162babff4f) | LGPL 2.1 or later |
| libass | 0.17.4 (bbb3c7f1570a) | ISC |
| FreeType | 2.14.3 (0a0221a1347e) | FreeType License |
| HarfBuzz | 14.1.0 (cfb70b0b91af) | MIT |
| libunibreak | 6.1 | zlib |
| dav1d | 1.5.3 (b546257f7707) | BSD 2-Clause |

## Changes from libmpv-android

- FFmpeg is configured with only `--enable-jni --enable-mediacodec --enable-libdav1d`
  on top of the base options, without GPL or GPLv3 parts and without libpostproc.
- mpv is configured with `-Dgpl=false -Dlua=disabled`.
- libass is built without fontconfig (subtitles use the fonts embedded in the video).
- mbedtls, libxml2, fontconfig and Lua are not used.
- Only arm64-v8a is built. All libraries are linked with
  `-z max-page-size=16384` (16 KB pages).
- Every source is downloaded from the project's own GitHub repository.

## How to build

On Linux, with git, wget, meson, ninja, gperf, nasm and pkg-config installed:

```
cd buildscripts
./download.sh          # Android SDK + NDK 29.0.14206865, CMake 4.1.2 and the sources
./build.sh --arch arm64
cd ..
./gradlew :libmpv:assembleRelease
```

The result is `libmpv/build/outputs/aar/libmpv-release.aar`. To use the
sources from the release archive instead of downloading them, unpack it and
skip the source part of `download.sh` (the `deps/` folder is already there).

## Replacing the libraries in the app

Smart Gallery loads these libraries as separate shared libraries
(`libmpv.so`, `libavcodec.so`, `libavformat.so`, `libavutil.so`,
`libavfilter.so`, `libavdevice.so`, `libswscale.so`, `libswresample.so` and
`libplayer.so`), using the same Java API as libmpv-android 1.0.0
(`dev.jdtech.mpv.MPVLib`). A build from this repository can replace them.
