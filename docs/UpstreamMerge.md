# Merging upstream FEX into this fork

This fork (`sebsth/FEX`) carries its own commits on top of upstream FEX
(`FEX-Emu/FEX`). To pick up upstream changes:

1. Fetch upstream `main` and its tags.
2. Merge upstream into the fork's `main`, then push.
3. Push any new upstream tags to the fork.
4. Merge `main` into `fix/clone-pidfd-emulation`, then push.
5. Build and test the fix branch.
6. Build and install the Ubuntu package.
7. Publish the package as a GitHub release.

All commands run from the repository root unless a step says otherwise.

## Before you start

- **Remotes.** `origin` is upstream (`FEX-Emu/FEX`, HTTPS). `fork` is this
  fork (`git@github.com:sebsth/FEX.git`, SSH).
- **Where branches are checked out.** `main` is in the `.worktrees/main`
  worktree. `fix/clone-pidfd-emulation` is in the main checkout.
- **Why merge, not sync.** The fork's `main` has commits that upstream does not
  have, so it can't simply be fast-forwarded. GitHub's sync button and
  `gh repo sync` are not used here.
- **Why push over SSH.** Upstream regularly changes files under
  `.github/workflows/`. GitHub rejects pushes that change those files unless
  the token has the `workflow` scope, and the `sebsth` token used by `gh`
  doesn't have it. SSH pushes aren't subject to that check. The SSH key's
  account has write access to the fork.

## 1. Fetch upstream

`git fetch origin` alone does **not** update `origin/main`, because the
`origin` remote is set to fetch only the `FEX-2609` tag. Fetch `main` and the
tags explicitly:

```sh
git fetch origin '+refs/heads/main:refs/remotes/origin/main'
git fetch origin --tags
git fetch fork
```

See how far apart the branches are. The output is
`<commits only on the fork> <commits only upstream>`:

```sh
git rev-list --left-right --count fork/main...origin/main
```

## 2. Merge upstream into `main`

```sh
cd .worktrees/main
git status -sb                 # must be clean and level with fork/main
git merge --no-edit origin/main
git push fork main:main
cd ../..
```

If the merge stops on conflicts, fix the files, `git add` them and run
`git commit` before pushing.

## 3. Push new upstream tags

Compare tag lists, then push only tags that are missing from the fork. Tags
that exist only on the fork, such as the `FEX-2611-pidfd-*` release tags, are
left alone.

```sh
export LC_ALL=C
tags() { git ls-remote --tags "$1" | grep -v '\^{}$' | sort -k2; }

# Tags that exist on both but point to different commits. Expect no output.
join -1 2 -2 2 <(tags origin) <(tags fork) | awk '$2 != $3'

missing=$(join -1 2 -2 2 -v1 <(tags origin) <(tags fork) | awk '{print $1}')
echo "$missing"
[ -n "$missing" ] && git push fork $missing
```

## 4. Merge `main` into the fix branch

The fix branch is checked out in the main checkout:

```sh
git status -sb                 # on fix/clone-pidfd-emulation, clean
git merge --no-edit main
git submodule status | grep -E '^[-+U]'   # expect no output
git push fork fix/clone-pidfd-emulation
```

If `git submodule status` lists anything, run
`git submodule update --init --recursive` before building.

## 5. Build and test

Configure the test build the way upstream's ARM64 CI does. `TUNE_CPU=none` is
needed because the native CPU tuning script needs the Python `packaging`
module, which isn't installed.

```sh
CC=clang CXX=clang++ cmake -S . -B Build-tests -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DENABLE_LTO=False \
  -DENABLE_ASSERTIONS=True \
  -DBUILD_FEX_LINUX_TESTS=True \
  -DBUILD_FEXCONFIG=OFF \
  -DTUNE_CPU=none \
  -DTUNE_ARCH=generic

cmake --build Build-tests -j6 -- -k 0
```

`-k 0` keeps the build going past the 32-bit Linux tests. They fail to build
unless you set them up as described in
[Optional: 32-bit Linux tests](#optional-32-bit-linux-tests).

Run the suite. This leaves out the 32-bit Linux tests and the struct layout
checks, which need extra setup:

```sh
cd Build-tests
GLIBC_TUNABLES=glibc.malloc.hugetlb=1 \
  ctest --timeout 302 -j9 -E '\.32\.jit|Test_verify'
cd ..
```

### Known failures

As of 28 November 2026, these tests fail on this machine with both the fork and
plain upstream FEX. They aren't caused by the fork:

- `conformance-interfaces-clock_getres-6-2.test.jit.posix`
- `conformance-interfaces-clock_gettime-8-2.test.jit.posix`
- `conformance-interfaces-clock_settime-17-2.test.jit.posix`
- `mremap_test.jit.gvisor`
- `execveat_memfd.32.jit.flt` (only when running the 32-bit tests)

### Checking a failure against upstream

If a new test fails, find out whether the fork causes it. Build upstream's
`FEX` binary with the same settings, then run the failing test program with
both binaries. The new worktree downloads its own copy of the submodules.

```sh
git worktree add --detach .worktrees/upstream origin/main
git -C .worktrees/upstream submodule update --init --recursive

CC=clang CXX=clang++ cmake -S .worktrees/upstream -B Build-upstream -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DENABLE_LTO=False -DENABLE_ASSERTIONS=True \
  -DBUILD_FEXCONFIG=OFF -DTUNE_CPU=none -DTUNE_ARCH=generic
cmake --build Build-upstream -j6 --target FEX
```

`ctest --test-dir Build-tests -N -V -R <test name>` shows the program a test
runs and its environment variables. Run that program with `Build-tests/Bin/FEX`
and with `Build-upstream/Bin/FEX`, and compare the results.

When you're done, remove the worktree and the build:

```sh
git worktree remove .worktrees/upstream
rm -rf Build-upstream
```

### Optional: 32-bit Linux tests

The 32-bit tests need a 32-bit x86 C library and C++ library. You can download
these without `sudo`: download the Ubuntu cross packages and unpack them into
the build folder. No install scripts run, and nothing outside `Build-tests`
changes. Use the same GCC version as the installed x86-64 cross packages
(`dpkg -l '*amd64-cross'`).

```sh
mkdir -p Build-tests/i386-cross/debs
(cd Build-tests/i386-cross/debs && apt download \
  libc6-dev-i386-cross libc6-i386-cross linux-libc-dev-i386-cross \
  libgcc-15-dev-i386-cross libgcc-s1-i386-cross libatomic1-i386-cross \
  libstdc++-15-dev-i386-cross libstdc++6-i386-cross)
for f in Build-tests/i386-cross/debs/*.deb; do
  dpkg-deb -x "$f" Build-tests/i386-cross/sysroot
done
```

Set up the 32-bit test build with that folder as the compiler's system root,
then build it:

```sh
B=Build-tests/unittests/FEXLinuxTests/FEXLinuxTests_32
rm -rf "$B/CMakeCache.txt" "$B/CMakeFiles"
cmake -S unittests/FEXLinuxTests/tests -B "$B" -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  "-DCMAKE_TOOLCHAIN_FILE:FILEPATH=$PWD/Data/CMake/toolchain_x86_32.cmake" \
  -DENABLE_CLANG_THUNKS=True -DBITNESS=32 \
  "-DCMAKE_SYSROOT=$PWD/Build-tests/i386-cross/sysroot"
cmake --build Build-tests --target FEXLinuxTests_32
```

FEX needs the 32-bit runtime libraries when the tests run. Put them in a small
folder and point FEX at it with `FEX_ROOTFS`. FEX looks in that folder first
and falls back to the real system for everything else, so your global FEX
setup doesn't change.

```sh
R=Build-tests/i386-cross/rootfs
mkdir -p "$R/lib/i386-linux-gnu"
cp -a Build-tests/i386-cross/sysroot/usr/i686-linux-gnu/lib/*.so* "$R/lib/i386-linux-gnu/"
ln -s i386-linux-gnu/ld-linux.so.2 "$R/lib/ld-linux.so.2"

cd Build-tests
FEX_ROOTFS=$PWD/i386-cross/rootfs GLIBC_TUNABLES=glibc.malloc.hugetlb=1 \
  ctest --timeout 302 -j9 -R '\.32\.jit'
cd ..
```

`execveat_memfd.32` is expected to fail with this setup. The test starts a new
program with an empty environment, so `FEX_ROOTFS` is lost.

### Optional: struct layout checks

The `Test_verify*` tests check that FEX's copies of Linux structures match the
real layouts on x86-32, x86-64 and ARM64. They need:

- The 32-bit sysroot from the previous section.
- The libclang Python bindings, matching the major version of the system
  `clang` (`clang --version`).
- The local helper scripts in `Build-tests/struct-checks/`. These aren't in
  git, so they're lost if `Build-tests` is deleted.

Homebrew's Python can't load the system libclang because it uses its own,
older glibc. Install the bindings into a virtual environment on the system
Python instead:

```sh
/usr/bin/python3 -m venv Build-tests/py-venv
Build-tests/py-venv/bin/pip install "clang~=21.1.0"
mkdir -p Build-tests/py-venv/libclang
ln -s /usr/lib/aarch64-linux-gnu/libclang-21.so.1 Build-tests/py-venv/libclang/libclang.so

Build-tests/struct-checks/run.sh
```

`run.sh` runs each check with ctest's command line, but with the virtual
environment's Python. It also puts a small `clang` wrapper first on `PATH`.
The wrapper corrects the include paths that the check script discovers for
32-bit x86 and ARM64 on this machine. Per-test logs go to
`Build-tests/struct-checks/logs/`. A check is only meaningful if its log has
no `fatal error` lines.

## 6. Build and install the package

Follow [UbuntuPackageBuild.md](UbuntuPackageBuild.md), with one change to the
version. The plain `git describe` picks up the fork's own `FEX-2611-pidfd-*`
tags, so match upstream release tags only:

```sh
PACKAGE_VERSION="$(git describe --tags --always --match 'FEX-[0-9][0-9][0-9][0-9]' | sed -E 's/^FEX-//; s/-g/+/')"
PACKAGE_VERSION="${PACKAGE_VERSION}+local1"
```

This gives versions such as `2611-122+73cf0bc32+local1`. Before installing,
check that the new version is newer than the installed one:

```sh
dpkg-query -W fex-emu-pidfd
dpkg --compare-versions "$PACKAGE_VERSION" gt "$(dpkg-query -W -f '${Version}' fex-emu-pidfd)" && echo upgrade
```

Install with `pkexec`, which shows a password prompt on the desktop, then check
the result:

```sh
pkexec apt-get install -y "$PWD/${PACKAGE_NAME}_${PACKAGE_VERSION}_${PACKAGE_ARCH}.deb"
FEXGetConfig --version
```

## 7. Publish a GitHub release

Release tags are named `FEX-<upstream release>-pidfd-<short commit>`, for
example `FEX-2611-pidfd-73cf0bc32`. Create the tag and push it over SSH, then
create the release with the `sebsth` account:

```sh
DEB="${PACKAGE_NAME}_${PACKAGE_VERSION}_${PACKAGE_ARCH}.deb"
BASE="$(git describe --tags --abbrev=0 --match 'FEX-[0-9][0-9][0-9][0-9]')"
SHORT="$(git rev-parse --short=9 HEAD)"
TAG="${BASE}-pidfd-${SHORT}"

git tag "$TAG"
git push fork "refs/tags/$TAG"

GH_TOKEN="$(gh auth token --user sebsth)" gh release create "$TAG" -R sebsth/FEX \
  --verify-tag \
  --title "${BASE} pidfd ARM64 package (${SHORT})" \
  --notes-file Build-deb/release-notes.md \
  "$DEB"
```

Write the notes in `Build-deb/release-notes.md`, which git ignores. Follow the
previous releases and include:

- What the package is for.
- A link to the previous release and a short list of notable upstream changes.
- Build details: source commit, compiler, configuration, LTO and bundled
  libraries.
- A short testing summary.
- The package file name and its SHA256 (`sha256sum "$DEB"`).

To check the upload, download it again and compare checksums:

```sh
gh release download "$TAG" -R sebsth/FEX -D /tmp/fex-release-check --clobber
sha256sum "$DEB" /tmp/fex-release-check/*.deb
```

## 8. Clean up

Git doesn't ignore the package staging folder or the `.deb` in the repository
root, so delete them after the release:

```sh
rm -rf Package "$DEB" /tmp/fex-release-check
```

If you set up the optional tests, remove the downloaded tools and reset the
32-bit test build. Otherwise it keeps pointing at the deleted folder:

```sh
B=Build-tests/unittests/FEXLinuxTests/FEXLinuxTests_32
rm -rf Build-tests/i386-cross Build-tests/py-venv \
  "$B/CMakeCache.txt" "$B/CMakeFiles" \
  "$B/src/FEXLinuxTests_32-stamp/FEXLinuxTests_32-configure"
```
