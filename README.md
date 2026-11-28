# Native aarch64 GCC for Oasis

A GCC 14.3.0 toolchain that runs **inside** Oasis Linux on aarch64
(for example Oasis under Apple Virtualization on an Apple Silicon Mac).
Every program here is a static musl binary, so it needs nothing from the
system it runs on.

This branch is separate from `master`, which holds the x86_64 toolchain.
The two have no shared history.

## What is in it

| | |
|---|---|
| GCC | 14.3.0 (C and C++; no LTO) |
| binutils | 2.44 (its own `as`, `ld`, ...) |
| libc | musl 1.2.5 (its own headers and libraries) |
| Kernel headers | Linux 6.15.7 |
| Defaults | static-pie programs, like the rest of Oasis |
| Size | about 177 MB |

This layout differs from `master`: it is self-contained. It brings its own
binutils and musl instead of using the system's `/bin/as`, `/bin/ld` and
`/lib`. Install it at `/opt/gcc`, so it does not clash with Oasis's own
`as`, `ld`, cproc and qbe.

## Install in Oasis

```sh
git clone -b aarch64-linux-musl --single-branch https://github.com/danielboston38/toolchain.git /opt/gcc
for t in gcc g++ cpp c++; do ln -sf /opt/gcc/bin/$t /bin/$t; done
ln -sf /opt/gcc/bin/gcc /bin/cc
```

Nothing else is needed. Programs are static by default, so they need no
dynamic loader. `lib/gcc/aarch64-linux-musl/14.3.0/specs` does this: it
adds `-static-pie` unless you pass `-shared`, `-static`, `-static-pie` or
`-no-pie` (which gives plain `-static`). It also makes non-shared links use
the static unwinder (`-lgcc_eh`). Without that, g++ leaves it out and C++
exceptions fail to link.

`usr` is a link to `.` on purpose. GCC's sysroot is its own prefix, and it
looks for libc headers in `<sysroot>/usr/include`; musl-cross-make puts them
in `include`.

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

The specs file is added after the build. The build-oasis.sh aarch64 work
(`setup_native_toolchain_aarch64`, `install_gcc_static_specs`) automates
all of this.

Tested inside Oasis under vfkit: `cc` and `g++` build static programs with
no interpreter, and a C++ program that throws and catches an exception
runs correctly.
