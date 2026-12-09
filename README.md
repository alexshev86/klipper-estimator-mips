# klipper-estimator-mips

A fork of [`Annex-Engineering/klipper_estimator`](https://github.com/Annex-Engineering/klipper_estimator)
based on **upstream v3.7.3** (commit `dbcff4a`), released here as **v3.7.4**
(a patch on top of it). It is trimmed down for one purpose: building a
`klipper_estimator` binary that runs on the **FlashForge AD5X** (Ingenic X2600,
MIPS32r5, hard-float FP64, glibc) under **Kiln OS**, with the **out-of-memory
crash fixed**.

It is used by the [`print-estimator`](https://github.com/alexshev86/print-estimator)
Kiln OS plugin, which injects `; ESTIMATOR_ADD_TIME` markers into the G-code and
then calls `klipper_estimator post-process`.

## Why this fork exists

Upstream `klipper_estimator` is a desktop tool (x86_64/aarch64). On the AD5X,
`post-process` of a large G-code file that contains **more than one**
`; ESTIMATOR_ADD_TIME` marker in the middle of the move stream is killed by the
OOM killer (SIGKILL, `rc=-9`). Measured on a 40 MB file:

| variant | markers | peak RSS | result |
|---|---|---|---|
| no markers | 0 | ~6 MB | OK |
| markers spread through the file | 50 | ~149 MB | **SIGKILL** |
| markers at the end of the file | 50 | ~6 MB | OK |

The AD5X has ~480 MB of RAM and the Moonraker post-processing step is memory
constrained, so this fork fixes the root cause and adds a reproducible MIPS build.

## The fix

File: [`lib/src/planner.rs`](lib/src/planner.rs), `OperationSequence::add_delay`.

Root cause (head-of-line blocking):

1. `tool/src/cmd/post_process.rs` buffers every command and only drops a command
   once all of its planning operations have been drained.
2. A `Delay` (which is what an `ESTIMATOR_ADD_TIME` marker becomes) is always
   appended to the operation sequence, splitting it into
   `[MoveSequence][Delay][MoveSequence][Delay]...`.
3. `OperationSequence::next_operation` only looks at the **front** element. When
   the front is a `MoveSequence` that cannot advance (`flush_count == 0`), it
   returns `None` and never reaches the `Delay` behind it. The caller's buffer
   therefore grows for the whole file until the process is OOM-killed.

The fix finalizes the trailing `MoveSequence` before appending a `Delay`:

```rust
pub(crate) fn add_delay(&mut self, delay: Delay) {
    if let Some(OperationSequenceOperation::MoveSequence(ms)) = self.ops.back_mut() {
        ms.flush();
    }
    self.ops.push_back(OperationSequenceOperation::Delay(delay));
}
```

A `Delay` is a full stop of the toolhead, so finalizing the moves that precede it
is also semantically correct. The change does not alter the output bytes for
files without markers and makes marked files drain incrementally.

## What is different from upstream

- **Memory fix** in `lib/src/planner.rs` (above).
- **Version `3.7.4`** — a patch release on top of upstream `v3.7.3` (the memory
  fix). Upstream only bumps the git tag, not the crate version, so the crate
  version is set to `3.7.4` here. `tool/build.rs` no longer depends on a git tag
  for `TOOL_VERSION` (this fork has no upstream release tags) and falls back to
  the crate version, so the binary reports `klipper_estimator 3.7.4`.
- **Desktop-only files removed** (not needed to build for MIPS): `.github/`
  (release CI), `compat/` (Cura post-processing plugin), `contrib/` (shell
  helper), `doc/`.
- Everything else is upstream v3.7.3, unchanged. `LICENSE.txt` stays **MIT**.

## Layout

```
lib/            planner, gcode parser, slicer presets (the estimator core)
tool/           CLI: post-process / estimate / dump-* subcommands
  src/cmd/post_process.rs   the Moonraker post-processing path
  build.rs                  TOOL_VERSION injection
```

## Prebuilt binary

A ready-to-run MIPS binary is attached to the
[releases](https://github.com/alexshev86/klipper-estimator-mips/releases):

- **v3.7.4** — `klipper_estimator_mips` (MIPS32r5, hard-float FP64, NaN2008,
  glibc, o32, PIE/RELRO).
  - sha256: `341ab0a5c500b1f43fc1b38fe37ee47c4d56b630f9709b9e3c2167489271f87c`
  - size: 6 718 036 bytes
  - `--version`: `klipper_estimator 3.7.4`

Install it on the printer as `klipper_estimator_linux.real`, next to the
`print-estimator` wrapper.

## Build (cross-compile for MIPS / AD5X)

The binary must match the printer ABI: **MIPS32r5, hard-float FP64, NaN2008,
glibc, o32, PIE/RELRO**. The matching toolchain comes from the Buildroot tree
used by Kiln OS (Buildroot **2026.02.3**).

```sh
# 1. Buildroot toolchain (glibc, GCC 14, -march=mips32r5 -mfp64 -mnan=2008)
make -C buildroot/src O=/tmp/br-out BR2_EXTERNAL=buildroot ad5x_defconfig
make -C buildroot/src O=/tmp/br-out BR2_EXTERNAL=buildroot toolchain

# 2. Rust nightly + rust-src, target spec mipsel-kiln-linux-gnu, then:
PATH=/tmp/br-out/host/bin:$PATH \
CARGO_TARGET_MIPSEL_KILN_LINUX_GNU_LINKER=mipsel-buildroot-linux-gnu-gcc \
cargo build --release --locked \
  -Zbuild-std=std,panic_abort -Zbuild-std-features= -Zjson-target-spec \
  --target mipsel-kiln-linux-gnu.json
```

Verify with `readelf -A` (MIPS32r5, FP64, nan2008). The resulting binary is
installed on the printer as `klipper_estimator_linux.real`, next to the
`print-estimator` wrapper.

## License

MIT — see [`LICENSE.txt`](LICENSE.txt). Upstream is MIT, by Lasse Dalegaard and
the Annex Engineering project.
