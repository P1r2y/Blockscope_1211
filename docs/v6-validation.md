# V6 integrated renderer

V6 is an integration build of Blockscope 0.5.2. It combines the shared banded PNG
and DDA renderer (#44), retained entity rendering (#41), CPU sample culling (#40),
palette footprint reuse (#42) and optional cost selection (#43). The PR numbers
refer to [the upstream project](https://github.com/Linvin-1233/Blockscope/pulls).

## Choosing a path

```sh
blockscope render model.litematic --backend cpu --output reference.png
blockscope render model.litematic --auto-policy cost --pixel-budget-mib 4 --output limited.png
blockscope render model.litematic --backend dda --output experimental.png
```

The first command gives the CPU reference. The second can select CPU bands under
a pixel-buffer budget. The budget excludes scene, geometry, texture, encoder and
temporary file storage. The third explicitly requests experimental DDA. A cost
recommendation alone never enables DDA. Its estimates still use the earlier
thin-slab calibration and can be inaccurate for the integrated renderer.

## What V6 adds

With retained geometry, a projected quad can occupy memory in several bins even
when it lies between sample centers. The DDA path now uses the CPU sample-gap
test on the internal pixel grid before storing a supplemental quad. The
roundoff allowance covers the entire bin and uses the smaller projected
triangle area. Uncertain edges stay in the hit test. Bins are allocated only
when a face survives. The JSON flag `supplementalGeometry` continues to describe
generated geometry, including a face later culled or occluded.

On a retained-entity stress input, the directly merged build at `fd79b34` and
the same build with this optimization had the following local medians.

| Measure | Direct merge | V6 |
| --- | ---: | ---: |
| End-to-end time | 6.620 s | 5.165 s |
| Peak process working set | 3,770.4 MiB | 1,950.2 MiB |
| Peak index preparation charge | 2,861,798,768 bytes | 46,535,984 bytes |

The index charge is an internal allocation budget, distinct from process memory.
The run used Windows x86_64 GNU, Rust 1.100.1, a release diagnostics build,
128 × 128 output, 1× sampling, four threads, the default view, color materials
and 64-row DDA bands. One warmup per build preceded three alternating runs in
fresh processes. The output PNG was identical in every run. This comparison
isolates supplemental culling on a single input. Results will vary by scene.

## Validation

- All 20 CPU PNGs and all 20 cost-policy PNGs matched the archived CPU reference
  byte for byte. All 20 explicitly selected DDA PNGs matched the corrected
  complete-scene branch at `b2e6cb5` byte for byte.
- Comparing DDA against CPU, 14 of 20 RGBA images matched. Six differed in
  color, with identical alpha. The two paths can order transparency differently.
  A separate slab check matched at 768² and differed at 11 pixels at 1536².
- The 4 MiB budget selected 128 rows at 1024² with 1× sampling and 40 rows at
  888 × 377 with 2× sampling. Both PNGs matched full CPU output. A truncated
  input returned exit 2 and left the previous output intact.
- The 65 × 65 grazing cube matches CPU and independent ray coverage at all
  4,225 samples. The overhang test measures actual heap usage and checks the
  exact budget and the one-byte shortfall.

## Reproduce with synthetic inputs

```sh
cargo xtask check
cargo test --locked -p blockscope-render --lib grazing_
cargo test --locked -p blockscope-render --test dda_memory
cargo test --locked -p blockscope-cli --test dda --test signs --test auto_cost
cargo clippy --locked -p blockscope-worker --target wasm32-unknown-unknown -- -D warnings
cargo build --locked --release -p blockscope-cli --features diagnostics --bin blockscope --example dda_compare
target/release/examples/dda_compare --bin target/release/blockscope --synthetic --size 64
```

Use the corresponding `.exe` filenames on Windows. The diagnostic run covers
sparse, dense, transparent and entity-only fixtures, four rounds each. The
private inputs used for the performance measurements are not included.
