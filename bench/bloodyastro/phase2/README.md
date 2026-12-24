# Phase 2 · performance laboratory

## References and isolation

* Official Windows v0.0.21, release tag 37743b769c9addf5c6ed0357caede6d6e8979992.
  Binary fingerprint 8cbab21a. Use the seed ZIP digest in the [original experiment](../README.md).
* CODEVS 1 (fork1) a9b3e03c897d1e2135dcfb6d46a043a01a0ca36b, fingerprint c406aec8.
* CODEVS 2 (fork2) [b962abe](https://github.com/CarrascoOlmedoDevs/blood/commit/b962abe),
  fingerprint 5d6915c2 on performance-phase2-sat. This is the experimental code generator.
* The independent capacity experiment branches from CODEVS 1. Its timings
  must not be added to the experimental code generator's results.

The original 309 data rows remain untouched. Recomputing the stored measurements
recovered the original 10.434 vs 8.882 seconds, 9,711,377 points in 162 curves,
69.357 vs 59.407 ms and 52.598 vs 40.814 ms. The previous nine fresh-directory
builds gave a 4.38% median premium. An application directory can be fresh while
the compiler's machine-wide object cache is warm.

Use the [previous build recipe](../README.md) for all three binaries. Compiler
sizes were 48,538,112, 50,438,144 and 50,438,144 bytes respectively. Each
default Windows BLS DLL was 63,488 bytes. All measurements used Windows
10.0.19045 and LLVM 20.1.8 on x86-64. The host was a Ryzen 5 5600G.
Workers loaded temporary copies of test DLLs at idle priority. No deployed
binary was changed. Do not copy production data into this directory.

## Profile and hypothesis

A fresh local directory using CODEVS 1 with all 31 object hits took
498.24 ms in --self-profile. Emission used 131.67 ms, linking 67.80 ms,
source staging 56.79 ms, checking 54.90 ms, closure 37.47 ms and checkout
publication 33.76 ms. The closure stage reached 107.1 MiB. This is a
single diagnostic trace, separate from the repeated timing samples.
The frontend, lexer and parser feed resolution, type checking and
ownership analysis. Generic instances enter the closed bundle and are
partitioned into shards with constants, shared runtime and glue. No
evidence here isolates a costly new lexer or monomorphization pass.
The receipt path needs one record per planned shard, including empty
glue buckets. Removing seven empty IR files would break that invariant.
Only the bankless path already supports omitting them.

Use the application IR export and run Clang with -O3 -march=x86-64-v3
-ffp-contract=off -Rpass=loop-vectorize -Rpass-analysis=loop-vectorize
-Rpass-missed=loop-vectorize -S on the application shard. One loop already
vectorized at width four with interleave two. Diagnostics flagged strict
FP reductions and dependent loads/stores. The assembly of phase binning
retained two divisions, floor, multiply/subtract, clamp, range test,
conversion, checked increment and bounds branches. We made no alias,
alignment or no-overflow promises. Repeated updates to a bin can alias.
The scatter and reduction order stay intact. The implementation uses
caller-owned scratch storage. No changes were justified to escape
analysis, stack promotion, allocator policy, FMA, or division semantics.

The experiment in compiler/llvm/llvm_body.blood allows the comparison
and clamp to execute independently. For finite x below 2^63, the signed
conversion receives max(x,0). Unordered input selects the narrow branch
but the ordered positive test maps it to +0 before conversion. Positive
infinity and values at or above 2^63 still use llvm.fptoui.sat. A separate
native export passed 200,148 oracle checks including 23,315 overflow traps.
The x86_64-unknown-linux-gnu IR contained the new guard and compiled to
an ELF64 object. Linux execution and linking are unverified.

## Decisions from other experiments

* A sign-bit range test looked promising on Ryzen (1.086x wide vs a
  re-linked control). It moved ordinary negatives to a cold call and
  dropped to 0.901x on one Xeon's short-period run. Discarded.
* Forcing unroll count four gave 0.951x, 0.948x and 0.903x on Ryzen.
  Disabling unrolling or tuning just the application shard for znver3
  was close to neutral. No global flag change.
* The separate flags series uses CODEVS 1 as reference. Build with
  --opt 2, --opt 3 --lto thin or full, BLOOD_CPU=generic, or
  BLOOD_CPU=znver3. Relative wide-trial throughput was 1.000x, 0.920x,
  0.938x, 0.486x and 0.900x respectively. Full and ThinLTO did shrink
  the DLL to 48,128 and 49,664 bytes. O2 produced 57,344 bytes.
* Application PGO used --pgo generate, LLVM_PROFILE_FILE, and llvm-profdata
  merge before --pgo use=PATH. Training used seed 94840, 12k, 31k and 19k
  points, 150 periods from 0.75 to 45 days, eight calls each. LLVM recorded
  496 functions. The held-out seed 814 trial gave 0.950x wide and 0.916x
  short-period throughput with a 45,568-byte DLL. Rejected for speed.
  No compiler PGO was applied. That would require instrumenting blood.drive.main
  itself and training on separate build projects.

## Reproduction and uncertainty

The native trials follow the original input formulas. Use the NumPy default
generator with the specified seeds and a monotonic wall clock. For every
case, shuffle the three variants in place with a new Random(222), two warmups
then 15 local or 25 remote rounds (12 on the non-AVX2 worker). Check all five
doubles per period for finiteness and byte identity in every round. Use
BLOOD_CPU=generic for **all three** binaries on the E5-2650 v2. CPU feature
checks found AVX and SSE4.2 there but no AVX2 or FMA3. All other measured
CPUs support AVX2 and FMA3. None reported AVX-512F. One worker timed out.
Generic and x86-64-v3 timings must not be compared as if ISA settings matched.

For private curves shuffle both the curve order and the three variants
with seed 243. Warm up on two curves, measure ten whole passes, and check
each output against its phase 1 digest. Only aggregate times are included.
Disk I/O, loading, scratch setup and output hashing are outside the kernel
timer. Measurements are wall times, with no cycle-counter extrapolation.
No temperature readings or frequency locks were available. Shared worker
load can change within a round. These intervals describe sampling variation,
not systematic thermal or scheduling effects.

Compilation uses one warmup plus 11 shuffled rounds (seed 304), three jobs,
an independent temporary application directory per variant and round.
Cache means the normal host cache, cold sets BLOOD_OBJ_CACHE=0, incremental
runs an identical untimed build in that directory first. Time from process
creation through exit. Memory is Windows PeakWorkingSetSize of the compiler
process only, excluding child processes. Cold trials overlapped a short
local test and preparation of generic binaries. Use the distributions below
rather than attributing small timing differences to code changes.

See [samples](samples.csv) and [summary](summary.csv). Each summary row
contains median, p05, p95, median absolute deviation and the median of
paired time ratios with 95% percentile bootstrap intervals (10,000 draws,
NumPy seed 108). Values over one mean less time or less memory. The first
and second variants in each group are the denominators' comparison baselines
(ref and second, respectively). In the flags series these are fork1 and thin.
For independent blood bench controls, use ratios of medians and independent
resampling because each executable calibrates its own batches.

## Results from the experimental code generator

Times below are medians in milliseconds. Speed is the median paired ratio
of official time to experimental time. This estimator can differ from
dividing the two columns of medians. The same applies to the confidence
intervals. Each CPU row is the wide synthetic trial.

| Workload or CPU | Official | CODEVS 1 | CODEVS 2 | Speed |
|---|---:|---:|---:|---:|
| Ryzen, 162 real curves | 11482.41 | 9669.88 | 9152.99 | 1.249x |
| Ryzen, short-period | 55.97 | 44.13 | 40.52 | 1.372x |
| Ryzen, small | 17.10 | 16.24 | 15.56 | 1.101x |
| Ryzen 5600G | 70.18 | 59.46 | 56.70 | 1.242x |
| Xeon 2680 v4 | 221.77 | 184.39 | 168.62 | 1.307x |
| Xeon 2650 v4 | 226.50 | 186.09 | 189.28 | 1.209x |
| Xeon 2630 v4 | 288.71 | 245.44 | 233.07 | 1.276x |
| Xeon 2666 v3 A | 273.54 | 229.76 | 219.42 | 1.242x |
| Xeon 2666 v3 B | 408.03 | 353.22 | 339.16 | 1.172x |
| Xeon 2650 v2 generic | 539.95 | 521.07 | 509.77 | 1.057x |

All ten passes reproduced all 162 saved curve digests for every build.
The estimated real speedup was 1.249x (95% interval 1.246–1.260) versus
official and 1.055x (1.048–1.069) versus phase 1. In a post-hoc check,
the first five passes at lower observed load gave 1.248x and the last
five at higher load gave 1.260x. An unrelated local compilation overlapped
the later samples. Absolute medians changed from 10.72 to 13.05 seconds
for the official build. All samples were retained.

Some remote tests were inconclusive. The 2650 v2 small case initially
gave 0.934x vs official (0.536–1.167). The second 2666 v3 gave 0.907x
vs phase 1 on short periods (0.885–1.168). Do not assume a universal
improvement or ship this experimental lowering by default.

| Compiler metric | Official | CODEVS 1 | CODEVS 2 |
|---|---:|---:|---:|
| Shared cache (ms) | 490.98 | 495.99 | 500.30 |
| Cache disabled (ms) | 1674.32 | 1679.12 | 1663.58 |
| Unchanged rebuild (ms) | 388.17 | 396.44 | 389.80 |
| Shared cache peak (MiB) | 107.49 | 107.51 | 108.00 |
| Cache disabled peak (MiB) | 107.43 | 107.71 | 107.47 |
| Unchanged rebuild peak (MiB) | 68.94 | 69.90 | 69.47 |

The previous 4.38% overhead did not reproduce at the same magnitude.
The baseline fork and the official seed are different source revisions.
A single cached build spends significant time outside LLVM. These
measurements do not isolate the original cast guard as the cause.
No whole-compiler time or memory target has been met.
