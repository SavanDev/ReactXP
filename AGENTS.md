# AGENTS

How to work in this repository, for people and AI agents alike. `CLAUDE.md`
only imports this file, so Claude Code and other agents read the same rules.

## What this repository is

- **ReactXP is a personal fork of ReactOS 0.4.16**, not the official project
  and not affiliated with the ReactOS team. Development is AI-assisted; the
  README says so and it stays that way.
- **Goal: parity with NT 5.2**, the kernel ReactOS targets (Windows Server
  2003 / XP x64), so the system behaves as close as possible to a real
  Windows XP. Windows XP x64 is the model: an NT 5.2 kernel and API with the
  XP user experience.
- The fork builds **without RosBE**, with a modern GCC cross toolchain built
  by `tools/build-toolchain.sh`. That toolchain is the only supported one.

## Commands

```bash
# Toolchain, once per machine (~20 min on 12 cores, ~7 GB of work files)
tools/build-toolchain.sh ~/toolchains/reactxp-i686

# Configure and build (out of tree)
export PATH=~/toolchains/reactxp-i686/bin:$PATH
cmake -S . -B ../reactxp-build -G Ninja \
      -DCMAKE_TOOLCHAIN_FILE=toolchain-gcc.cmake -DARCH=i386 -DCMAKE_BUILD_TYPE=Debug
cmake --build ../reactxp-build
cmake --build ../reactxp-build --target bootcd     # also builds liveimg.iso

# Parity report (no build needed)
tools/parity-metrics.py --version 0x502 --arch i386 > parity.md
```

- Only i386 / Debug has been built and booted with this toolchain. amd64 and
  Release are untested; treat a first build of either as a port, not a check.
- The test suite is off by default; configure with `-DENABLE_ROSTESTS=ON` to
  build `modules/rostests` (winetests, apitests, kmtests).
- The build tree is never inside the source tree and is never committed.

## Toolchain

- Use the toolchain from `tools/build-toolchain.sh`: GCC 16.2, binutils
  2.46.1, mingw-w64 v14 configured with `--with-default-msvcrt=msvcrt`,
  static runtime, DWARF-2 exceptions, posix threads. It mirrors what RosBE
  shipped, with current versions.
- Do not build with a distribution MinGW. Those target UCRT, and their
  libstdc++ imports functions the XP-era `msvcrt.dll` does not export. The
  build may get far and then fail to link, or link and fail at boot.
- Do not reintroduce RosBE requirements or RosBE paths.
- Do not put absolute paths from a specific machine into the scripts, CMake
  files or the workflow. The toolchain is found through `PATH`.
- Changing a version in `tools/build-toolchain.sh` is its own commit. It
  invalidates the CI toolchain cache (the cache key is the script's hash),
  and it needs a full build plus a boot to the desktop before it is pushed.

### What the build fixes are, so they are not undone

These are in `sdk/cmake/gcc.cmake` and a few sources. Each one fixed a real
failure; read the comment next to it before touching it.

- `-Wno-error` for warnings new in GCC 12+ (`unused-but-set-variable`,
  `array-parameter`, C `incompatible-pointer-types`, C++
  `overloaded-virtual`), gated on the compiler version. Do not widen the
  list to silence a new warning: fix the code. Adding one is a stated
  decision in its own commit.
- `CMAKE_RC_CREATE_SHARED_LIBRARY` uses a literal `-shared`. CMake 4 does
  not expand `<CMAKE_SHARED_LIBRARY_CREATE_C_FLAGS>` in RC rules, and
  resource-only DLLs were linked as EXEs. The symptom is `STOP 0xC000021A`
  with `0xC000036F` (`STATUS_INVALID_IMPORT_OF_NON_DLL`) when `smss` starts.
- mingw-w64's `libmsvcrt-os.a` is linked after ReactOS's own `libmsvcrt`
  (since mingw-w64 v12 the static msvcrt emulations live there, not in
  `libmingwex.a`), and `libsupc++` links `libmingwex`.
- `sdk/lib/crt/wstring/mbrtowc.c` and `wcrtomb.c` define import pointers so
  libstdc++ links against the NT 5.2 msvcrt. On i386 the C name is
  `_imp__func` (assembler symbol `__imp__func`), not `_imp_func`.

## NT 5.2 parity

- The target is `DLL_EXPORT_VERSION` 0x502. `.spec` entries tagged
  `-version=0x600+` (Vista and later) are not part of it; do not implement
  them for this goal and do not count them as missing.
- Implement behavior as NT 5.2 has it. Where 5.1 (XP) and 5.2 differ in a way
  a user sees (product type, shell defaults, the welcome screen), the XP
  behavior is the goal, done the way XP x64 does it on a 5.2 kernel.
- The system currently reports itself as a server
  (`ReportAsWorkstation`=0 in `boot/bootdata/hivesys.inf`). Changing it is a
  deliberate decision, not a side effect of another change.
- Turning a stub into a function that returns success without doing the work
  is not progress. It hides the gap from `tools/parity-metrics.py` and from
  the programs that call it. A partial implementation keeps its
  `UNIMPLEMENTED` / `FIXME` for what is still missing.
- Run `tools/parity-metrics.py` before and after a parity change, and state
  the numbers that moved in the commit message. CI publishes the report in
  every run's summary.

### Clean-room rule

- Information about how Windows behaves comes from public documentation,
  headers, the Wine and ReactOS sources, and black-box testing (a test that
  passes on real Windows and is then made to pass here).
- Never use leaked Windows source, and never write code from disassembled or
  decompiled Microsoft binaries. This keeps the fork's code clean and keeps
  any of it usable by the upstream project.
- Microsoft binaries, and files extracted from them, never enter the
  repository, the build tree that CI uploads, or the ISOs.

## Shared and upstream code

- Much of `dll/win32` and parts of `sdk` are synced from Wine;
  `media/doc/WINESYNC.txt` lists which and at what version, and
  `media/doc/3rd Party Files.txt` lists other third-party code. In those
  files, ReactOS-only changes go inside `#ifdef __REACTOS__`, so a later
  sync can carry them.
- Keep the diff against upstream ReactOS small and local. No reformatting,
  renames or refactors in files the task does not need. Something worth
  fixing outside the task is reported, not fixed on the way.

## Verification

Every change that touches code or the build:

1. The full build succeeds: `cmake --build` ends with no failed targets, and
   `bootcd` is generated.
2. `bootcd.iso` boots in QEMU to the desktop (explorer and the taskbar) with
   the "Live (Debug)" entry, and the serial log has no `Fatal System Error`,
   `Entered debugger` or `kdb:>`. New `ASSERT` or `err:` lines from the area
   touched are a failure too.
3. If the area has tests in `modules/rostests` (winetests for a Wine-synced
   DLL, apitests, kmtests for the kernel), build with `-DENABLE_ROSTESTS=ON`
   and run them in the VM. The `bootcdregtest` target makes an ISO that runs
   the suite by itself and writes the results to the serial port.

A change that touches only documentation needs none of this.

### Running it in QEMU

```bash
qemu-system-i386 -enable-kvm -m 1024 -cdrom ../reactxp-build/bootcd.iso -boot d \
    -vga std -nic user,model=e1000 -serial file:serial.log \
    -monitor telnet:127.0.0.1:45454,server,nowait
```

- The default entry, "ReactOS Live Environment (Graphics Mode)", boots
  without `/DEBUG` and logs nothing. "Live (Debug)" is four Down presses from
  it and logs to COM1.
- Without a display, drive it through the monitor: `sendkey down`,
  `sendkey ret`, and `screendump file.ppm` for a screenshot (convert with
  `magick`). A Unix monitor socket in a deep directory exceeds the 108-byte
  path limit; the telnet monitor avoids that.
- `liveimg.iso` is not bootable by itself. It is the RAM-disk image that
  `bootcd.iso` carries; always boot `bootcd.iso`.

### Tests and reporting

- A failing test is fixed in the code under test. Do not weaken, skip or
  delete a test, or mark it as a known failure, to make it pass. If the
  expectation itself is wrong, say so and change it as its own decision.
- Report what was run and what it printed. "Not run", "failed" and "could not
  verify" are valid results; a check that was not run is never reported as
  passing. A boot test that needs something the machine lacks (KVM, a
  display) is named as skipped, with the reason.
- A failed build leaves old binaries in the build tree, and the ISO can be
  regenerated from them. Read the build result before booting; a boot is not
  evidence for a change whose build failed.

## CI

- `.github/workflows/build.yml` has two jobs. `parity` runs the metrics and
  publishes the report. `build-linux` builds the toolchain (cached by the
  script's hash), builds i386 Debug and uploads `bootcd.iso` and
  `liveimg.iso`.
- A first run, or any run after the toolchain script changes, takes about an
  hour, because it builds GCC.
- Pushes to `master` have not always started a run. If one does not appear,
  start it with `gh workflow run build.yml --ref master` and say that it was
  started by hand.

## Documentation and language

- Code is written in English: identifiers, comments and debug strings, as in
  upstream ReactOS.
- This file and the other agent files are in English. The fork's notice at
  the top of `README.md` is in Spanish and stays that way; the upstream
  README below it is not edited.
- Commit messages follow the existing history: a short Spanish subject, a
  body that explains why, and the co-author trailer. Do not put a link to an
  agent's session in a commit message.

## Git

- Work is committed straight to `master`, the default branch. No feature
  branch or pull request unless a change is experimental enough to
  destabilize `master`.
- `toolchain-moderna` is kept as a historical record of the toolchain work.
  Do not commit to it, rebase it or delete it.
- Do not rewrite history or discard work: no `git push --force`, `git reset
  --hard`, `git rebase`, `git commit --amend` on a pushed commit,
  `git checkout -- <file>`, `git restore`, `git clean` or `git stash drop`
  without being asked for that operation by name. Uncommitted changes the
  task did not make belong to someone else: leave them.
- Do not push without being asked.
- Stage files by name. `git add -A` and `git add .` pick up whatever a tool
  left in the tree.
- Never commit build output, ISOs, serial logs, screenshots or toolchain
  files.
