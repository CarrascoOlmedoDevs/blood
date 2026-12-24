# BloodyAstro performance experiment · 2026-12-24

## Scope and build

The reference is the official Windows Blood 0.0.21 seed (8cbab21a, ZIP SHA-256
14a9f40f751ad9c623b910f37febeb1b6077b25432b237b0650890751e27f664).
The control is performance at 934966f. Both local compiler builds used the
same seed, local Clang 20.1.8, three jobs and separate output directories.
The control isolates the effect of this change from upstream version drift.
The fork's dev was 8d96294 and upstream dev was afc8422 at inspection.
Neither branch was updated.

From a source checkout of each revision, stage the toolchain using
`blood load --stage-only .` and build with `blood build blood.drive.main -o OUT/blood.exe`.
Use the resulting executable with BLOOD_STD_STORE=0 to run
`blood build --std-store OUT/std-store` in the compiler checkout, then set
BLOOD_STD_STORE to that absolute store directory for the matching compiler.
Use independent application directories and BLOOD_TOOLCHAIN=local,
BLOOD_CC pointing to Clang, BLOOD_JOBS=3, BLOOD_CALLS=off, BLOOD_OFFLINE=1.

Copy the two original files in bloodyastro_bls/kernel from
[BloodyAstro e377f99](https://github.com/CarrascoOlmedoDevs/BloodyAstro/tree/e377f99047af70dabeaae6759f69c20f333a89a7/bloodyastro_bls/kernel)
to each empty application directory. In that directory run
`blood build kernel.bls_power --emit cdylib --opt 3 -o bls.dll`.
Inspect `blood build kernel.bls_power --emit cdylib --emit-ir -o ir`
separately. Check for one call to __blood_sat_index between the phase
division and llvm.uadd.with.overflow.i64. The remaining four saturating
conversions use the regular lowering. Native flags include -O3,
-march=x86-64-v3 and -ffp-contract=off. No fast math or reassociation.

## Repeatable Blood regression benchmark

In another scratch copy remove only the @export annotation from main.blood
(Blood disallows direct calls to native export roots). Keep the function
body unchanged. Copy phase_tests.blood beside it. From that directory run

```
blood check phase_tests.blood
blood lint phase_tests.blood
blood test phase_tests.blood
blood bench --samples 11 --warmup-ms 200 --min-ms 100 --save baseline.json phase_tests.blood
```

Repeat with the candidate using a different output path and
`--compare baseline.json` with the full path to the saved reference.
This deterministic linear period grid with uniform weights is a separate
regression fixture. It includes a digest over all 1,280 output words.
On the Ryzen, the control median was 83.6832 ms and the candidate median
was 77.6136 ms, both with checksum 10602444801913734203. The native DLL
measurements below use the original export with no edits.

## Architecture and decisions

Source ingestion and syntax feed resolution, rewriting, type checking and
compile-time evaluation. CFG, ownership and proof analysis feed BIR.
Layout and ABI decisions precede the LLVM or development backends.
The driver orchestrates queries, store reuse, shard generation and linking.
The change is in compiler/llvm/llvm_body.blood only. It leaves ownership,
bounds, BIR, ABI, and runtime trap paths intact.

The existing d894795 lexer changes advance runs of spaces by 8/4/2 bytes
when a full word is readable and defer the NUL scan for candidate manifests.
Short tails retain a scalar path. The parser suite passed 24 cases including
934966f's offsets, CRLF and embedded NUL coverage. No lexer speedup inferred.

The BLS inner loop scatters into two scratch ranges. Even with preallocated
buffers and AVX2, scalar float-to-unsigned saturation was costing two signed
conversions. A speculative inline variant slowed down a pilot test and was
discarded. For Win64 x86 checked adds, map negatives and unordered inputs to
zero, convert only below 2^63 using fptosi, and use the original saturating
intrinsic out of line above that threshold. The next instruction must be a
checked add using the result, optionally after a constant. This avoids
adding branches to ordinary bulk conversion loops. Other targets retain
their existing lowering. Repeated high-half values can cost an extra call.
Revisit on AVX-512 targets with native unsigned conversion support.

Blood already supports SIMD, PGO generate/use and thin/full LTO.
Neither PGO nor LTO was varied here. Hardware counters were unavailable.
No evidence justified relaxing checks, changing division to reciprocal
multiplication, or introducing additional application allocations.

## Measurements

On the Ryzen 5 5600G, 162 local curves (9,711,377 observations) were read
without writes, with 256 geometric periods from 0.5 to 300 days. For each
curve subtract minimum time, weight by inverse squared error and center flux
on the median before weighting. Use 0.01 day bins, padding 5 and widths
5, 10, 20, 30, 45. Randomize implementation order per curve (seed 222).
Time one native call per implementation per curve, excluding input setup,
file I/O, and result comparisons. All 207,360 output doubles matched
bit for bit across all three builds and were finite. Total times were
10,433.76 ms official, 10,440.84 ms control and 8,881.53 ms candidate.
The candidate took 14.88% less time than official (1.175x throughput).
This measures only the BLS kernel. Private data is excluded.

Synthetic trials used NumPy default_rng(814) reset per case. Sample times
at 0.02043365 day intervals with uniform jitter ±0.0001, subtract the minimum,
add Gaussian noise (sigma 0.0007) to unit flux, and subtract 0.005 within
0.07 days of the nearest multiple of 2.341 days. Errors are uniform on
[0.0003,0.001). Use the same normalization and bin grid as above.
Use 64,795 points and 256 geometric periods for wide (0.5–300 days) and
short-period (1–5), then 4,096 points and 384 periods for small (2–100).
After two warmups run 25 shuffled rounds locally and 15 per Xeon using
the same binaries. Check every output byte against official each round.
See timings.csv for raw samples. Median paired official/candidate ratios:

| CPU | Wide | Short-period | Small |
|---|---:|---:|---:|
| Ryzen 5 5600G | 1.166 | 1.288 | 1.064 |
| Xeon E5-2680 v4 | 1.098 | 1.360 | 1.061 |
| Xeon E5-2650 v4 | 1.264 | 1.334 | 1.056 |
| Xeon E5-2630 v4 | 1.206 | 1.230 | 1.059 |
| Xeon E5-2666 v3 A | 1.114 | 1.211 | 1.063 |
| Xeon E5-2666 v3 B | 1.213 | 1.306 | 1.096 |

One other worker timed out and one E5-2650 v2 returned an error.
Neither contributed samples. Loads and clock speeds were uncontrolled.

Nine fresh-directory DLL builds after one warmup, randomized order,
gave median wall times of 464.54 ms official, 480.83 ms control and
484.90 ms candidate. These noisy samples show no compiler speedup.
The self-build used different cache states and is excluded.

A separate native export exercised x.to_u64() + 1 and a zero-offset
control on 100,074 double bit patterns, including 100,000 pseudorandom
words (seed 222), NaNs, signed zeros, infinities and neighbors of
2^63 and 2^64. All 200,148 checks matched a saturating integer oracle,
including 23,315 required overflow traps. Only the +1 branch triggered
the specialization. The targeted compiler check passed. Lint reports
existing unused_fails in push_check_value and unwired_export in rt_cell_global.
The full compiler suite and other targets remain unverified.
