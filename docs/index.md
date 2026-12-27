---
hide:
  - navigation
---

# clang-retro

clang-retro brings a current clang and LLVM to 8, 16 and 32-bit systems
that upstream LLVM does not support. Each system gets a C library, the
C++ library and its own API. You can redistribute all of the files. For
the recent work, refer to [What is new](news.md).

[![clang-retro](assets/brand/button-88x31.gif){ width="88" height="31" style="image-rendering: pixelated" }](brand.md)
[![built with clang-retro](assets/brand/badges/built-with.svg)](brand.md)

To link to clang-retro from your site or README, refer to [Buttons and badges](brand.md).

```sh
clang --target=i8086-pc-msdos -Os hello.c -o hello.exe        # MS-DOS
clang --config=win31.cfg -Os hello.c -o hello.exe             # Windows 3.1
clang --config=win95.cfg -O2 hello.c -o hello.exe             # Windows 95
clang --target=i386-pc-os2 -Os hello.c -o hello.exe           # OS/2
python3 tools/macapp.py --cpu 68k -o Hello.bin hello.c       # Mac OS, 68k
clang --target=powerpc-apple-macosx10.4 -O2 hello.c -o hello  # Mac OS X 10.4
clang --config=macos11.cfg -mmacos-version-min=13.0 hello.c -o hello  # macOS 13 and later
clang --target=m68k-amigaos -O2 hello.c -o hello              # AmigaOS
clang --target=m68k-atari-tos -O2 hello.c -o hello.tos        # Atari ST
clang --target=i8086-unknown-cpm -Os hello.c -o hello.cmd     # CP/M-86
clang --target=z80-unknown-cpm -Os hello.c -o hello.com       # CP/M-80
mos-c64-clang -Os hello.c -o hello.prg                        # Commodore 64
clang --target=mips-sgi-irix6.5 -static hello.c -o hello      # SGI IRIX
```

<div class="grid" markdown>

![MULTIPAD from the Windows SDK, built with clang-retro MFC, on Mac OS 9.2.1](assets/screenshots/multipad-macos921-ppc.png)

![The Pipes OpenGL screen saver from the Windows SDK on Mac OS 9](assets/screenshots/pipes-macos9-ppc.png)

</div>

## Getting started

Install the compiler and the sysroots of the targets that you need with
one command (Linux x86_64). The example installs the DOS and Atari sysroots:

```sh
curl -fsSL https://clang-retro.github.io/install.sh | sh -s -- dos atari
export PATH="$HOME/.local/opt/clang-retro/bin:$PATH"
```

To start a CMake project, use the
[CMake template](https://github.com/clang-retro/cmake-template). Give it
the name of the platform:

```sh
cmake -B build -DCLANG_RETRO_TARGET=dos
cmake --build build
```

[Start a CMake project](cmake.md) has the names of the platforms.

Or use a Docker image, on any host that runs Docker:

```sh
docker run --rm -v "$PWD:/src" ghcr.io/clang-retro/dos clang -Os hello.c -o hello.exe
```

[Installing](https://clang-retro.github.io/toolchain/install/) has the names
of the targets and all of the options. The
[toolchain package](https://clang-retro.github.io/toolchain/toolchain/) has the
compiler, the linkers and a sysroot for every target below, in one download.

The compiler and the full packages are in the
[toolchain releases](https://github.com/clang-retro/toolchain/releases/tag/nightly).
Each SDK has its own sysroots in its own releases, for example
[amiga-sdk](https://github.com/clang-retro/amiga-sdk/releases/tag/nightly).
The install script finds them for you.

| Platform | Target or configuration | Documentation |
| --- | --- | --- |
| MS-DOS (8086 and up) | `i8086-pc-msdos` | [dos-sdk](https://clang-retro.github.io/dos-sdk/) |
| Windows 1.x, 2.x and 3.x | `i8086-pc-win16` | [win16-sdk](https://clang-retro.github.io/win16-sdk/) |
| Win32s, Windows NT 3.1 to 11, 95/98/ME, VxDs and drivers | `i386-pc-windows*-gnu`, `x86_64-w64-mingw32` | [win32-sdk](https://clang-retro.github.io/win32-sdk/) |
| Windows CE 5.0 and later, Windows Mobile 5 and later | `wince-arm.cfg`, `wince-x86.cfg`, `wince-mips.cfg`, `wince-sh4.cfg` | [wince-sdk](https://github.com/clang-retro/wince-sdk) |
| OS/2 1.x, 2.x to 4.x, ArcaOS | `i8086-pc-os2`, `i386-pc-os2` | [os2-sdk](https://clang-retro.github.io/os2-sdk/) |
| CP/M-86, CP/M-80 (Z80, 8080 and 8085) | `i8086-unknown-cpm`, `z80-unknown-cpm`, `i8080-unknown-cpm` | [cpm-sdk](https://github.com/clang-retro/cpm-sdk) |
| Classic Mac OS, System 0.1 to 9 | `m68k-apple-macos`, `powerpc-apple-macos9` | [mac-sdk](https://clang-retro.github.io/mac-sdk/) |
| Mac OS X 10.0 to 10.15, PowerPC and Intel | `powerpc-apple-macosx10.4`, `i386-apple-macosx10.4`, `x86_64-apple-macosx10.6` | [macosx-sdk](https://github.com/clang-retro/macosx-sdk) |
| macOS 11 to 27, Apple silicon and Intel | `macos11.cfg`, `macos11-arm64.cfg`, `macos11-x86_64.cfg` | [macosx-sdk: macOS 11 and later](https://github.com/clang-retro/macosx-sdk/blob/main/docs/macos11.md) |
| NeXTSTEP and OPENSTEP, 68k and i386 | `m68k-next-nextstep3` | [nextstep-sdk](https://github.com/clang-retro/nextstep-sdk) |
| AmigaOS, Kickstart 1.3 to 3.x | `m68k-amigaos` | [amiga-sdk](https://clang-retro.github.io/amiga-sdk/) |
| Atari ST, STe, TT and Falcon | `m68k-atari-tos` | [atari-sdk](https://clang-retro.github.io/atari-sdk/) |
| Philips CD-i | `cdi.cfg` | [cdi-sdk](https://github.com/clang-retro/cdi-sdk) |
| SGI IRIX, Solaris (SPARC and x86), FreeBSD, NetBSD, OpenBSD and Haiku | `mips-sgi-irix`, `sparc-sun-solaris`, `i386-pc-solaris`, `i386-unknown-freebsd`, `i386-unknown-netbsd` | [unix-sdk](https://github.com/clang-retro/unix-sdk) |
| SCO UnixWare and OpenServer | `i386-pc-sco` | [sco-sdk](https://github.com/clang-retro/sco-sdk) |
| IBM AIX 3.2 to 7.2 and AIX PS/2 | `aix.cfg` | [aix-sdk](https://github.com/clang-retro/aix-sdk) |
| 6502 computers and consoles (C64, Apple II, NES, Atari and more) | `mos` | [mos-sdk](https://github.com/clang-retro/mos-sdk) |
| Game Boy | `gb.cfg` | [gb-sdk](https://github.com/clang-retro/gb-sdk) |
| Game Boy Advance | `gba.cfg` | [gba-sdk](https://github.com/clang-retro/gba-sdk) |
| Nintendo DS | `nds-arm9.cfg`, `nds-arm7.cfg` | [nds-sdk](https://github.com/clang-retro/nds-sdk) |
| Original Xbox | `xbox.cfg` | [xbox-sdk](https://github.com/clang-retro/xbox-sdk) |

## Libraries

| Repository | What it is | Documentation |
| --- | --- | --- |
| [mfc](https://github.com/clang-retro/mfc) | The MFC API for Win32, 16-bit Windows, classic Mac OS, Mac OS X, macOS and Linux | [mfc](https://clang-retro.github.io/mfc/) |
| [softgl](https://github.com/clang-retro/softgl) | A software OpenGL renderer, for systems with no OpenGL | [softgl](softgl.md) |
| [softgfx](https://github.com/clang-retro/softgfx) | WinG, DirectX and Glide 2.x for Linux, Mac OS X, Windows 3.x and DOS | [softgfx](https://github.com/clang-retro/softgfx) |
| [softqd3d](https://github.com/clang-retro/softqd3d) | QuickDraw 3D for the classic Mac OS | [softqd3d](https://github.com/clang-retro/softqd3d/tree/classic) |
| [consoleui](https://github.com/clang-retro/consoleui) | Graphics and text-mode libraries for 16-bit DOS programs | [consoleui](https://github.com/clang-retro/consoleui) |
| [unicows](https://github.com/clang-retro/unicows) | A free `unicows.dll`, for Unicode programs on Windows 95, 98 and ME | [unicows](https://github.com/clang-retro/unicows) |
| [rarkit](https://github.com/clang-retro/rarkit) | A small, portable archiver for RAR archives | [rarkit](https://github.com/clang-retro/rarkit) |

## The toolchain

| Repository | What it is | Documentation |
| --- | --- | --- |
| [llvm](https://github.com/clang-retro/llvm) | LLVM and clang with the 8086, Z80 and 6502 back ends, the retro targets and their drivers, and lld with the DOS, Win16, OS/2, CP/M-86 and VxD formats | [llvm](https://clang-retro.github.io/llvm/) |
| [picolibc](https://github.com/clang-retro/picolibc) | The C library, with a layer for each system | [picolibc](https://clang-retro.github.io/picolibc/) |
| [JWlink](https://github.com/clang-retro/JWlink) | The linker for some 16-bit targets | [JWlink](https://clang-retro.github.io/JWlink/) |
| [toolchain](https://github.com/clang-retro/toolchain) | The toolchain packages, the install script and the CI that builds them | [toolchain](https://clang-retro.github.io/toolchain/) |
| [cmake-template](https://github.com/clang-retro/cmake-template) | A blank CMake project for each platform | [cmake-template](https://github.com/clang-retro/cmake-template) |
| [tinygo](https://github.com/clang-retro/tinygo) | TinyGo, built with clang-retro, for Go programs on AmigaOS and 32-bit DOS | [tinygo](https://github.com/clang-retro/tinygo/blob/main/docs/clang-retro.md) |

## License

The SDKs are free software under the Apache License v2.0 with LLVM
Exceptions, the license of the LLVM Project. Files in the SDKs that come
from other projects keep their own licenses. The forks of LLVM and picolibc keep their
upstream licenses. Contributors keep the copyright in their own work and
sign off their commits under the Developer Certificate of Origin.
