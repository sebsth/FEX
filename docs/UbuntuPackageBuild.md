# Building an Ubuntu `.deb`

These instructions build FEX from the current checkout and package the CMake
install tree as a native Ubuntu/Debian package. The staging directory keeps
the build separate from the system installation.

## Install build dependencies

On an ARM64 Ubuntu host:

```sh
sudo apt update
sudo apt install clang cmake ninja-build python3 gdb
```

If building the GUI, install the Qt development packages and omit
`-DBUILD_FEXCONFIG=OFF` below. Tests and thunk generation require additional
dependencies; they are intentionally disabled for this package build.

## Configure and build

From the FEX source directory, initialize the submodules and configure a
portable ARM64 release build:

```sh
git submodule update --init --recursive

export CC=clang
export CXX=clang++

cmake -S . -B Build-deb -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/usr \
  -DBUILD_TESTING=OFF \
  -DBUILD_FEXCONFIG=OFF \
  -DBUILD_THUNKS=OFF \
  -DENABLE_LTO=OFF \
  -DCMAKE_DISABLE_FIND_PACKAGE_fmt=TRUE \
  -DCMAKE_DISABLE_FIND_PACKAGE_xxhash=TRUE \
  -DTUNE_CPU=none \
  -DTUNE_ARCH=generic \
  -DENABLE_GDB_SYMBOLS=TRUE

cmake --build Build-deb --parallel
```

`-DTUNE_CPU=none` avoids tuning the package to the build machine. FEX still
uses the required ARMv8-A plus CRC target selected by `-DTUNE_ARCH=generic`.

## Create the package

Install into a temporary staging directory, add Debian metadata, and build
the package without writing into `/usr`:

```sh
rm -rf Package
DESTDIR="$PWD/Package" cmake --install Build-deb

PACKAGE_NAME=fex-emu-pidfd
PACKAGE_VERSION="$(git describe --tags --always | sed -E 's/^FEX-//; s/-g/+/')"
PACKAGE_VERSION="${PACKAGE_VERSION}+local1"
PACKAGE_ARCH="$(dpkg --print-architecture)"

mkdir -p Package/DEBIAN
cat > Package/DEBIAN/control <<EOF
Package: ${PACKAGE_NAME}
Version: ${PACKAGE_VERSION}
Section: utils
Priority: optional
Architecture: ${PACKAGE_ARCH}
Maintainer: Local FEX Build <root@localhost>
Description: FEX x86/x86-64 emulator
 FEX is an x86 and x86-64 emulator for ARM64 Linux.
EOF

dpkg-deb --build --root-owner-group Package \
  "${PACKAGE_NAME}_${PACKAGE_VERSION}_${PACKAGE_ARCH}.deb"
```

Inspect the result before installing it:

```sh
dpkg-deb --info "${PACKAGE_NAME}_${PACKAGE_VERSION}_${PACKAGE_ARCH}.deb"
dpkg-deb --contents "${PACKAGE_NAME}_${PACKAGE_VERSION}_${PACKAGE_ARCH}.deb"
```

Install or upgrade the local package with:

```sh
sudo apt install "./${PACKAGE_NAME}_${PACKAGE_VERSION}_${PACKAGE_ARCH}.deb"
```

The package name can be changed to `fex-emu` for a non-local build. Keep the
package name and version consistent with any FEX package already installed on
the machine so the package manager can perform an upgrade rather than install
a conflicting second copy.
