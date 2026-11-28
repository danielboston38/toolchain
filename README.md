# Native aarch64 GCC for Oasis

A GCC 14.3.0 toolchain that runs **inside** Oasis Linux on aarch64
(for example Oasis under Apple Virtualization on an Apple Silicon Mac).
Every program here is a static musl binary, so it needs no dynamic loader.

This branch is separate from `master`, which holds the x86_64 toolchain.
The two have no shared history.

## What is in it

| | |
|---|---|
| GCC | 14.3.0 (C and C++; no LTO) |
| binutils | 2.44 (its own `as`, `ld`, ...) |
| libc | **Oasis's own musl** (headers in `/include`, `libc.a` and crt files in `/lib`) |
| Defaults | static-pie programs, like the rest of Oasis |
| Size | about 175 MB |

Like `master`, it builds against the system's libc, so programs get
Oasis's patched musl. It needs Oasis's devel set (`/include` and
`/lib/libc.a`), which is the usual case. Unlike `master`, it brings its own
binutils. Install it at `/opt/gcc`, so it does not clash with Oasis's own
`as`, `ld`, cproc and qbe.

## Install in Oasis

```sh
git clone -b aarch64-linux-musl --single-branch https://github.com/danielboston38/toolchain.git /opt/gcc
for t in gcc g++ cpp c++; do ln -sf /opt/gcc/bin/$t /bin/$t; done
ln -sf /opt/gcc/bin/gcc /bin/cc
```

Nothing else is needed.

## Why it works this way

- **`usr` is a link to `/`.** GCC's sysroot is its own prefix (`/opt/gcc`).
  It looks for headers in `<sysroot>/usr/include`, and for libraries and
  crt files in `<sysroot>/lib` and `<sysroot>/usr/lib`. With this link,
  `<sysroot>/usr` is the Oasis root, so it uses `/include` and `/lib`.
- **No libc in `lib/`.** musl-cross-make installed musl 1.2.5 here, and it
  was removed. `<sysroot>/lib` is searched first, so it would win over
  Oasis's patched musl. Static programs keep their libc permanently.
  GCC's own libraries (libgcc, libstdc++, ...) stay.
- **Static by default.** `lib/gcc/aarch64-linux-musl/14.3.0/specs` adds
  `-static-pie` unless you pass `-shared`, `-static`, `-static-pie` or
  `-no-pie` (which gives plain `-static`). It also makes non-shared links use
  the static unwinder (`-lgcc_eh`). Without that, g++ leaves it out and C++
  exceptions fail to link. Oasis has no `libc.so`, so `-shared` libraries
  cannot link libc dynamically.

## How it was built

With [musl-cross-make](https://github.com/richfelker/musl-cross-make)
(commit 5e8042e6), as a Canadian cross on Debian aarch64: an
`aarch64-linux-musl` cross toolchain built first, then used to build this
one with `HOST = TARGET = aarch64-linux-musl`:

```make
TARGET = aarch64-linux-musl
HOST = aarch64-linux-musl
GCC_VER = 14.3.0
BINUTILS_VER = 2.44
MUSL_VER = 1.2.5
LINUX_VER = 6.15.7
GCC_CONFIG += --enable-default-pie --disable-lto
COMMON_CONFIG += CC="aarch64-linux-musl-gcc -static --static" CXX="aarch64-linux-musl-g++ -static --static"
COMMON_CONFIG += CFLAGS="-Os -g0" CXXFLAGS="-Os -g0" LDFLAGS="-s"
```

The specs file, the `usr` link and the libc removal come after the build.
The build-oasis.sh aarch64 work (`setup_native_toolchain_aarch64`,
`install_gcc_static_specs`, `use_oasis_musl`) automates all of this.

Tested inside Oasis under vfkit:
- `cc` links `/lib/libc.a`.
- A program that uses `pthread_mutex_clocklock` links and runs. Only Oasis's
  patched musl has that function.
- `cc` and `g++` build static programs with no interpreter.
- A C++ program that throws and catches an exception runs correctly.
