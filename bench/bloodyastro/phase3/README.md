# Phase 3 · object emission, reuse and native linking

Experiments on the CODEVS fork, 2026-12-24. No production changes. The
combined reference is a502952 (also cfd64ca with the Linux workflow).
It applies b962abe to 1999079, combining the checked-add lowering and
shard capacity change. The [phase 2 recipe](../phase2/README.md) fixes the
official seed, phase 1 compiler, application revision and toolchain.
Measurements below are on Windows 10 x86-64, Ryzen 5 5600G and Clang
20.1.8 unless explicitly marked. Timings include periods of concurrent
compiler builds. Use the paired observations, not differences between
tables. See [samples](samples.csv) and [summary](summary.csv). Wall and
stage times are milliseconds, RSS is compiler-only peak MiB. The first
variant is the baseline. Ratio is median paired baseline/candidate,
with 10,000 paired percentile bootstrap resamples (NumPy seed 311), p05,
p95 and median absolute deviation. Counters are in the raw table.

## The 31-hit question

Run the original BLS DLL command under BLOOD_TEST_PROFILE=1 and
--self-profile. Use a new application directory with a populated host
object cache, then repeat in place. In a reference trace a new directory
reported 31/31 receipt hits and zero compiler jobs. The 165.36 ms emit
span still included probe 16.53, scan 17.58, planning 10.20, leaves 17.88,
receipt lookup 51.02 and glue 39.59 ms. There were 460 scan misses but
no new LLVM body generation. Linking took another 101.31 ms out of
637.86 ms wall. These two spans accounted for 41.8%.

The next unchanged run in the same directory reused all 460 scan entries.
Emit fell to 51.38 ms (lookup 4.12 ms). Linking still took 99.57 ms.
The two cache levels are materially different. The shared cache validates
frames, verifies object lengths and digests, materializes fresh files
and restores glue bundles. The local tier already owns those files.
Counting object hits alone conceals most of this work.

The final artifact receipt is a separate mechanism. In
compiler/drive/build/product/model.blood, build_product_base explicitly
declines Windows hosts. A valid object hit is not a proof of all the
SDK, CRT, library, link recipe, output and companion inputs. No guard was
removed. The existing direct LLD path in drive_core/toolchain uses a
cached Clang probe and has a fallback. Release uses /Brepro, /OPT:REF and
/OPT:SAFEICF. Do not equate object reuse with a Windows incremental image
update. No new .ilk support or final-image reuse is claimed.

As a diagnostic only, link the 31 exported shards using the phase 2
manifest flags and the Windows release driver. Obtain the resolved LLD
argument vector via clang -###, verify the executable against the pinned
toolchain, and compare the same command directly against Clang dispatch
with identical paths and options. Two warmups and 25 shuffled pairs
(seed 310) yielded 117.38 vs 63.37 ms, identical DLL hashes. This
isolates the possible driver overhead. It is not an extra 54 ms saving
in Blood where the direct path already works.

## Cache protocol

Use isolated BLOOD_OBJ_CACHE paths per compiler and one warmup, then
12 shuffled pairs (seed 310). For each pair copy only the original
source and manifest into fresh directories. Build unchanged twice, append
a comment, change the fixture's error return from 1 to 317 plus the round
index, then restore the original bytes. This invalidation fixture is
separate from all scientific runs. Compare output digests at each step.
The source edit must change the DLL and the other four builds must match.
One code edit caused 30 hits and one compile. Comments, unchanged builds
and restoration needed zero compiles. The trial does not run mutated code.

The experimental snapshot patch 4f28486 retains at most 1 MiB of object
payload per host receipt query after parallel hashing. It writes the
same verified bytes with atomic replace, checks the length and digest
again against the receipt and falls back to the original verified copy
when outside budget. It does not hardlink untrusted cache entries.
Compared with combined, host lookup medians dropped from 49.89 to 43.68
ms. Total wall medians were 699.38 vs 681.96 ms, paired ratio 1.063
(0.935–1.096). Host peak RSS increased from 106.79 to 116.75 MiB.
The memory difference exceeds the snapshot payload and its cause has
not been isolated. **Do not promote this variant.**

For parallel object generation set BLOOD_OBJ_CACHE=0, use fresh directories
and shuffle BLOOD_JOBS=1, 3 and 6 per round for one warmup and ten recorded
rounds. The 31 shards produced 26 distinct compile jobs. The median wall
times were 4027.92, 2073.54 and 1651.89 ms. Output bytes were identical.
Six jobs reduced median time by 20.3% relative to three on this machine
under load. This is a configuration experiment. Keep concurrency bounded
on shared machines. We did not change the default.

## Combined science and self-hosting

All 31 IR shards in the previous capacity experiment matched phase 1.
The combined DLL under the same basename as phase 2 also matched that
phase's SHA-256. Ten shuffled passes over the original 162 private curves
(seed 243, two warmup curves) matched all original output digests.
Official, phase 1 and combined median total native times were 12.919,
10.814 and 10.240 s respectively. The paired improvement over official
was 24.44% (95% interval 23.77–28.07%). The 30% target remains open.

The cluster series uses the phase 2 synthetic inputs, two warmups,
15 shuffled repetitions on the five AVX2 Xeons and 12 on the non-AVX2
v2 using generic binaries. One machine was unreachable. The separate
IR pilot compares the combined independent guard (parallel), unsigned
bit comparison, separate sign handling (split), ordered positive branch
and a dependent guard (clamped). The re-linked pilot used 15 Ryzen and
13 Xeon repetitions with matching output bytes. No alternative improved
all three sizes across CPUs. None was promoted.

In a local self-build with 278/278 object hits, the seed spent 121.38 s
checking and 39.70 s emitting out of 228.62 s. A later source edit had
63,664 scan hits and 209 misses, with 260/278 object hits. These are
diagnostic traces at different cache states, not a speedup comparison.

## Driver control under contention

The in-compiler control uses BLOOD_WIN_DIRECT_LLD=0 and 1 in the same
directory with BLOOD_OBJ_CACHE=0. After two warmup rounds, all 15
shuffled pairs (seed 310) compiled zero objects and produced the same
DLL hash. Link medians were 414.98 and 189.16 ms, respectively. Total
wall medians were 1267.04 and 1076.82 ms. Concurrent builds made this
series noisy. Both paired 95% intervals include parity. Keep the existing
default and its fallback. The direct driver is already enabled.
