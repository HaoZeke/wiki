# rgsafemath

[rgsafemath](https://rgsafemath.rgoswami.me/) is an optional certified floating-point kernel library. It is not a language front of d-SEAMS. `seams-core` enables it through the `with_rgsafemath` Meson feature (`auto`, `enabled`, or `disabled`).

When compiled in, `rgsafemath` backs the higher-accuracy product and reduction modes while leaving the default `fp64` and left-to-right sum path untouched:

- Compensated dot products (`SEAMS_PRODUCT=dot2`), following Ogita, Rump, and Oishi (2005), doi [10.1137/030601818](https://doi.org/10.1137/030601818).
- Ozaki Scheme II modular matrix multiplication and inner products (`SEAMS_PRODUCT=ozaki-ii` or `ozaki2`), following Ozaki, Uchino, and Imamura (2026), doi [10.1177/10943420261467787](https://doi.org/10.1177/10943420261467787).
- Neumaier and `Sum2` compensated reductions (`SEAMS_SUM=neumaier`).
- Rank- and thread-invariant reproducible summation (`SEAMS_SUM=repro`), following Demmel and Nguyen (2015), doi [10.1109/TC.2014.2345391](https://doi.org/10.1109/TC.2014.2345391).

The default `SEAMS_PRODUCT=fp64` and `SEAMS_SUM=left` path stays exact and regression-free. On the 128-oxygen ice Ih cell, switching both modes leaves the CHILL+ census unchanged:

```bash
# example
set -euo pipefail
seams --features
seams chill-plus examples/inputs/ice1h.lammpstrj --type 1 --cutoff 3.5 > /tmp/fp64.txt
SEAMS_PRODUCT=ozaki-ii SEAMS_SUM=repro seams chill-plus examples/inputs/ice1h.lammpstrj --type 1 --cutoff 3.5 > /tmp/ozaki.txt
diff -u /tmp/fp64.txt /tmp/ozaki.txt
```

`seams --features` reports whether `rgsafemath` is built into the binary. `diff` exits non-zero if the two runs disagree. When a `rgsafemath` kernel runs, `seams` writes the active software and method citations to stderr; pass `--no-cite` or set `DSEAMS_NO_CITE=1` to suppress that banner.

The [rgsafemath book](https://rgsafemath.rgoswami.me/) documents the kernels and error bounds. Build flags and engine reference pages live in [docs.dseams.info](https://docs.dseams.info/). For multi-worker CLI runs on larger trajectories, see [Large systems](../howto/threading.md).
