# Start a CMake project

The [clang-retro CMake template](https://github.com/clang-retro/cmake-template)
is a blank CMake project. You give it the name of a platform, and it
builds a program for that platform.

1. On GitHub, open
   [cmake-template](https://github.com/clang-retro/cmake-template) and
   click **Use this template**. Or copy the repository.
2. Install the compiler and the platform. This example installs DOS:

    ```sh
    curl -fsSL https://clang-retro.github.io/install.sh | sh -s -- dos
    ```

3. Build:

    ```sh
    cmake -B build -DCLANG_RETRO_TARGET=dos
    cmake --build build
    ```

You get `build/hello.exe`. For a different platform, use a new build
directory and a different name:

| Platform | Install | `CLANG_RETRO_TARGET` |
| --- | --- | --- |
| MS-DOS | `dos` | `dos`, `dos32` |
| Windows 1.x to 3.x | `win16` | `win1`, `win2`, `win30`, `win31` |
| Win32s, Windows NT 3.1 to 11, 95, 98, ME | `win32` | `win32s`, `nt31`, `nt4`, `win95`, `win98`, `winxp`, `win10`, `win10-x64`, `win10-arm64` |
| AmigaOS | `amiga` | `amiga` |
| Atari ST, STe, TT and Falcon | `atari` | `atari` |
| Philips CD-i | `cdi` | `cdi` |
| SGI IRIX | `irix` | `irix`, `irixn32`, `irix64` |
| Solaris | `solaris` | `solaris`, `solarisx86` |
| FreeBSD, NetBSD | `bsd` | `freebsd`, `netbsd` |
| SCO UnixWare and OpenServer | `sco` | `sco` |
| AIX, AIX PS/2 | `aix` | `aix`, `aixps2` |
| macOS 11 and later | `macosx` | `macos11`, `macos11-arm64`, `macos11-x86_64` |

For macOS, `CMAKE_OSX_DEPLOYMENT_TARGET` sets the oldest release that
the program supports, for example `-DCMAKE_OSX_DEPLOYMENT_TARGET=13.0`
(default 11.0).

The template has the
[list of all names](https://github.com/clang-retro/cmake-template/blob/main/docs/targets.md)
and tells [how it works](https://github.com/clang-retro/cmake-template/blob/main/docs/usage.md).
The documentation of each SDK has a page "Start a CMake project" with
the names for that SDK.

## A project that you have

Copy `cmake/clang-retro.cmake` from the template into your project, then
give it to CMake:

```sh
cmake -B build -DCMAKE_TOOLCHAIN_FILE=cmake/clang-retro.cmake -DCLANG_RETRO_TARGET=win95
```
