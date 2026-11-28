# live-bootstrap bake repro

This repository is a standalone repro for replacing the pre-bash
`live-bootstrap` package wrappers with `bake` recipes.

The patches are kept under `patches/` and apply to exact upstream base
revisions:

| project | upstream | base |
| --- | --- | --- |
| live-bootstrap | `https://github.com/fosslinux/live-bootstrap.git` | `a49273cbb5c381b851198bc1e53c294702f4f7c9` (master) |
| builder-hex0 | `https://github.com/ironmeld/builder-hex0.git` | `b8a2047910d47c62fe65bcd762f6c747c45c7549` |
| stage0-posix | `https://github.com/oriansj/stage0-posix.git` | `643598041bf7639883874fe2cdc9d9693c9b03d5` |
| M2-Planet | `https://github.com/oriansj/M2-Planet.git` | `4daf71fe79fba8f3c322d854fd64727a79d18498` |
| M2-Planet (Mes 0.28 only) | `https://github.com/oriansj/M2-Planet.git` | `ebfecc2fcb2c66925b94bdd4aa11fd6ac48bb172` |
| mescc-tools | `https://github.com/oriansj/mescc-tools.git` | `d59464d2641de8a90032ad2456bdb34b4db3436a` |
| mescc-tools-extra | `https://github.com/oriansj/mescc-tools-extra.git` | `d1d814602d83226c5a5e597e13dc8013a005ce76` |
| M2libc (all copies) | `https://github.com/oriansj/M2libc.git` | `de1a0af5fa79de6eebe5605354f990720cb134de` |
| M2-Mesoplanet | `https://github.com/oriansj/M2-Mesoplanet.git` | `e9d604c1fe3430109939176eb38a5814845380f9` |
| bootstrap-seeds | `https://github.com/oriansj/bootstrap-seeds.git` | `cedec6b8066d1db229b6c77d42d120a23c6980ed` |
| stage0-posix-x86 | `https://github.com/oriansj/stage0-posix-x86.git` | `14721630c8d3e4a7de943e27488d0d582788837f` |
| stage0-posix-amd64 | `https://github.com/oriansj/stage0-posix-amd64.git` | `15535f88e25825f01a0de275b6d45f77e618bd6b` |
| stage0-posix-aarch64 | `https://github.com/oriansj/stage0-posix-aarch64.git` | `cedcddd24e74d10d0e41dd647e413fd7ee476530` |
| stage0-posix-armv7l | `https://github.com/oriansj/stage0-posix-armv7l.git` | `ed899b65083d45095b0094a20311bcbf0983aaa8` |
| stage0-posix-riscv32 | `https://github.com/oriansj/stage0-posix-riscv32.git` | `2135f3203632b5d1bd5239f84bac50eccaeaf74f` |
| stage0-posix-riscv64 | `https://github.com/oriansj/stage0-posix-riscv64.git` | `7446a846e3e5b97eba5227e4b756f4ef257aa9e5` |

The latest pinned sources use live-bootstrap master, Mes 0.28, and nyacc 1.00.2.
All source revisions in `scripts/pins.sh` are immutable commit IDs. The Nix
development environment is pinned separately in `flake.lock`.
Only the x86 pre-bash path is validated end to end.

## Run

```sh
./scripts/prepare.sh
./scripts/run-bake.sh
```

Both scripts re-enter `nix develop` automatically when needed. The validation
script generates a temporary live-bootstrap target, sets `BUILD_FIWIX=True`, and
runs the build in `bwrap` up to `bash-2.05b-pass1`. That covers every tracked
`steps/*/pass1.kaem` wrapper in the pre-bash part of the build.

The important bootstrap property is that `bake` is not built by the host
compiler. It is built by the stage0 path:

```text
hex0 -> cc_x86 -> M2 -> M1/hex2 -> x86/bin/bake
```

This pin set passed a fresh source preparation and end-to-end build with
`UPDATE_CHECKSUMS=False`, verifying 138 checksum entries and ending in
`/usr/bin/bash: OK`. A smoke test also passed with the resulting Bash. The resulting bash is
byte-identical to upstream's expected build:

```text
556d874e7ccfce0adda5043b337a2791392ac76f481fe51c397ed0b8b62e006e
```

The Mes recipe unlinks the SRFI-9 destination symlinks before copying their
referents, avoiding source truncation with the corrected libc stream behavior.
Mes 0.28 retains a separately built M2-Planet because its source expects
unscaled pointer arithmetic. The current compiler is used elsewhere, with
obsolete pointer scaling workarounds removed from `wrap` and `unbz2`.
The Mes M2 input list matches all 105 inputs, in order, from the release's
`kaem.run`. The Mes interpreter and adapted kexec checksum overlays match actual
bootstrap artifacts; Mes libraries and other downstream checksums match upstream.

Non-x86 validation is deferred for this pin refresh. The AMD64, AArch64 and
RISC-V answer files have not been refreshed for these pins.

Use a fresh `WORKDIR` when changing pins, and set the same `WORKDIR` for both
scripts. `TARGET` selects the generated build directory. To record new build
checksums during a pin refresh, `UPDATE_CHECKSUMS=True` writes them into that
target; review them and require a separate clean verifying run afterward.

For a fast harness check without launching the bootstrap, run:

```sh
GENERATE_ONLY=1 ./scripts/run-bake.sh
```

## LOC Audit

The LOC audit should count source that is materialized into the bootstrap root,
not generated build output. For the full branch this means counting the
top-level `seed`/`steps` changes and each checked-out `stage0-posix` submodule
as source, while ignoring parent gitlink rows.

The useful validation boundary is the pre-bash build: minimal kaem still runs
the seed scripts that build `bake`, then `bake` runs through
`bash-2.05b-pass1` and hands off to `bash /steps/1.sh`. Later packages are
useful as broader regression coverage, but they are not needed to measure the
kaem-to-bake replacement.

The full materialized branch audit gives:

| area | added | deleted | delta |
| --- | ---: | ---: | ---: |
| live-bootstrap | 1950 | 2284 | -334 |
| live-bootstrap/builder-hex0 | 0 | 0 | +0 |
| stage0-posix | 175 | 124 | +51 |
| stage0-posix/AArch64 | 37 | 240 | -203 |
| stage0-posix/AMD64 | 11 | 240 | -229 |
| stage0-posix/M2-Mesoplanet | 0 | 0 | +0 |
| stage0-posix/M2-Mesoplanet/M2libc | 0 | 0 | +0 |
| stage0-posix/M2-Planet | 0 | 0 | +0 |
| stage0-posix/M2-Planet/M2libc | 0 | 0 | +0 |
| stage0-posix/M2libc | 0 | 0 | +0 |
| stage0-posix/armv7l | 0 | 0 | +0 |
| stage0-posix/bootstrap-seeds | 0 | 0 | +0 |
| stage0-posix/mescc-tools | 1069 | 2520 | -1451 |
| stage0-posix/mescc-tools/M2libc | 0 | 0 | +0 |
| stage0-posix/mescc-tools-extra | 17 | 75 | -58 |
| stage0-posix/mescc-tools-extra/M2libc | 0 | 0 | +0 |
| stage0-posix/riscv32 | 11 | 244 | -233 |
| stage0-posix/riscv64 | 11 | 240 | -229 |
| stage0-posix/x86 | 12 | 241 | -229 |
| stage0-posix/M2-Planet-mes | 0 | 0 | +0 |
| total | 3293 | 6208 | -2915 |

The converted package wrappers are removed, not retained alongside their bake
replacements. All five stage0 architectures share the full-tool rebuild and
orchestration recipes; only their machine parameters differ. The full kaem
interpreter is removed, including its build/install hooks and obsolete tests.
Seed/minimal kaem remains necessary to bootstrap bake.

These are complete source deltas against each dependency's pinned checkout,
including new regression tests and documentation. The copied Mes compatibility compiler is
compared against its exact archived commit. Gitlinks are excluded from parent
rows; nested dependencies are counted separately. Generated build outputs and
the textual size of the patch files are not counted.

For this standalone repro checkout, after `./scripts/prepare.sh`:

```sh
python3 scripts/loc-audit.py
```

prints a numstat table for the complete prepared `work/live-bootstrap` tree and
all initialized submodules. Set `WORKDIR` when auditing another prepared tree.

## Patch Layout

The `bake-files/` directory also contains the `.bake` files directly, mirrored
at their intended upstream paths. This makes the recipes readable without first
applying the patch stack.

`patches/0001-mescc-tools-add-bake.patch`
: replaces the full kaem interpreter with bootstrappable `bake`, updates native
  build/install hooks, and adds recipe-runner regression tests.

`patches/0002-mescc-tools-extra-use-bake.patch`
: switches the extra stage0 tools build to `bake`.

`patches/0003-stage0-posix-x86-use-bake.patch`
: builds bake directly in the x86 minimal seed chain and removes its duplicated
  full-tool rebuild script.

`patches/0004-stage0-posix-bootstrap-bake.patch`
: shares `bootstrap.common.bake` and `mescc-tools-full.bake` across the five
  architectures, adds small machine-parameter recipes, and verifies tool hashes.

`patches/0005-live-bootstrap-use-bake.patch`
: teaches `script-generator` to emit bake scripts before bash, replaces the
  seed handoff with `seed.bake`, and adds `pass1.bake` recipes for all
  pre-bash packages, removing their obsolete kaem wrappers.

`patches/0006-stage0-posix-amd64-use-bake.patch` through
`patches/0009-stage0-posix-riscv64-use-bake.patch`
: switch the remaining supported stage0 seed chains to bake and remove their
  duplicated full-tool rebuild scripts. The AArch64 patch also preserves live
  operands across token guards and adds compile-and-run regressions.

For the currently covered package wrappers, the recipe layer goes from 2030
lines of `pass1.kaem` to 839 lines of `pass1.bake`, including preserved SPDX
attribution and license headers. Fiwix and lwext4 now use
their upstream Makefiles after small bootstrap-environment patches.
