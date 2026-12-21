# GraalVM Community Edition 25 Reproducibility Checkpoint

This is a **source checkpoint**, not a release or a claim of deterministic binaries.
The [Git bundle](graal-ce25-042b1dfb7aa8.bundle) contains the signed research branch and all replay inputs, including earlier negative results.
The browser upload commit is a carrier, not a replacement for the signed commits inside.
No compiled images are included.

- Prerequisite: `graal-25.5.5.0.3` at `e3cb74fceaf6ee4f50366d5ab2bbf602e464475d`.
- Annotation access candidate: `e6181bacd36125b491d820da3ee248ae2e8c69a2`.
- Research tip: `042b1dfb7aa81b34704ec34e6f124bf72c6bc376`.
- Bundle SHA-256: `22ecf8a14038510aa571f86e908e622226e86d075536ae345d907ba00a37121a`.

## Restore the Signed Commits

Use a clean clone of this fork with the baseline tag available.
From the root of this checkpoint branch, run the following commands.
Stop if a digest or commit differs or a signature is not trusted.
For SSH signatures, configure your independently trusted allowed signers before verification.

```shell
bundle="$PWD/graal-ce25-042b1dfb7aa8.bundle"
sha256sum "$bundle"
git rev-parse 'graal-25.5.5.0.3^{commit}'
git bundle verify "$bundle"
git fetch "$bundle" refs/heads/research/ce25-determinism
git rev-parse FETCH_HEAD
git verify-commit FETCH_HEAD FETCH_HEAD^
git switch -c research/ce25-determinism FETCH_HEAD
```

Read _substratevm/ci/ce25-determinism/README.md_ on the restored branch before running anything.
The full notebook, portable fixtures, patches, archived reports, and replay launcher are all in that directory.
The branch below has no deployment workflow.

## Why Builds Differ

A native executable contains compiled code, a serialized reachable heap, runtime metadata, and native file structures.
Two different files do not by themselves prove tampering.
The minimal program reproduced the difference without any application packaging, including on Linux.
This rules out a Windows-only header or downstream postprocessor as the sole explanation.
It does not prove that a particular application has no additional sources of drift.

1. **Reachability and reflection.**
   A first query of an annotation method could register its proxy as queryable.
   A later access upgrade did not reach the proxy because processing was gated on the first query.
   Direct access first did not take that path.
   The candidate propagates actual upgrades and keeps hiding checks on the first query.
   The earlier stock fixture failed with `MissingReflectionRegistrationError`; the patched fixture printed `ANNOTATION_UPGRADE_PASS`.
   This is a genuine behavioral difference, not an explanation for every differing byte.
2. **Identity, collection structure, and order.**
   Hosted objects can acquire identity hashes before serialization.
   Collections may already have used those hashes to select buckets.
   Late rewriting of serialized hashes caused real lookup failures in earlier tests.
   Compare logical owners before comparing offsets; equal values need not be the same object.
   The experimental overlays request identities early and check the emitted values and owners instead of masking bytes.
3. **Class names and placement.**
   Raw generated names can differ while the hub ID and runtime name agree.
   Equal table labels still do not guarantee that stored references point to the same offsets between builds.
   Partition grouping, object sizes, and encounter order affect layout.
   The default comparator leaves some ties; the optional type-ID tie-breaker is a hypothesis, not a demonstrated fix.
4. **Residual bytes.**
   The final reports include distinct heap, data, text, and format-specific section differences.
   A changed pointer can affect several sections.
   Do not count every downstream difference as a separate cause or normalize sections out of the acceptance test.

## Evidence

Each row is one pair of independent, instrumented Hello builds on the **same** platform.
File bytes are differing byte positions, not a difference in file length.
Runtime decisions are from a separate, earlier fixture with the preceding identity changes.
The new slot trace and optional tie-breaker have not passed that separate runtime qualification.

| Target | File bytes different | Raw type labels different | Changed stored words / non-null slots | Matching access decisions |
| --- | ---: | ---: | ---: | ---: |
| Linux amd64 | 13,401 | 145 | 0 / 2,338 | 247,176 |
| Windows 11 amd64 | 13,295 | 145 | 0 / 2,318 | 247,342 |
| macOS arm64 | 18,335 | 143 | 0 / 2,312 | 247,342 |

All three trace pairs exited 1 at `metadata index references differ`.
Each changed type label matched a generated class with the same runtime label and hub ID.
The measured digests still differ even though the raw check stops execution before the final digest assertion.
The Linux trace repeat differed at 13,188 bytes; the Linux tie-breaker pair differed at 13,151.
Neither reproduced the earlier nine moves.
Do not infer a performance or reproducibility gain from those two numbers.

Prior fixture experiments stabilized selected owner groups, not the entire heap.
These include reflection holders and copies, certain method types, map nodes, lambda-form slots, constructor accessors, members, module markers, and annotation proxy method order.
In the previous seeded pairs all selected descriptor, map, and processor enum identities matched (192 on Linux, 196 on Windows, and 146 on macOS).
The CPU feature differences were in the identity and cached enum hash words, not the detected processor capabilities.
The runtime comparison covers module visibility, selected map lookups, character sets, reflection, and method handles; it is not exhaustive.

## Replay After Restoring the Branch

Use the `graal-25.5.5.0.3` baseline at `e3cb74fceaf6ee4f50366d5ab2bbf602e464475d`.
Set `CE25_HOME` to the extracted platform-specific `graalvm-community-25.5.5.0.3+1.1` installation, including its source archives.
You need Python 3, Git, and the native compiler, linker, and SDK for the target.
Use a short checkout path without spaces, a clean environment, and a local temporary directory.
On Windows use a developer shell with the x64 compiler available and substitute `py -3` for `python3` if needed.
Do not run this against private application inputs.

Run the offline input and unit checks first:

```shell
python3 -I -B substratevm/ci/ce25-determinism/replay.py verify
python3 -I -B substratevm/ci/ce25-determinism/replay.py test
```

Run each experiment independently and keep its complete plain-text log and exit code outside the checkout:

```shell
python3 -I -B substratevm/ci/ce25-determinism/replay.py runtime
python3 -I -B substratevm/ci/ce25-determinism/replay.py trace
python3 -I -B substratevm/ci/ce25-determinism/replay.py tied
```

The first command checks the preceding runtime fixture and should exit 0.
The last two keep the strict equality checks and currently fail.
Use `control`, `mapsAndDescriptors`, and `seeded` to replay the earlier unseeded, intermediate, and fully seeded family comparisons.
These modes retain earlier experimental controls; `control` is not a stock JDK build.
The driver fixes the source epoch, build ID, optimization level, architecture policy, parallelism, and output location within a run.
It checks source hashes, builds discovery data, compares two measured builds, and removes the temporary directory.
Discovery is not a measured build.
The input hashes detect accidental changes, not a malicious replacement of both code and manifest.
Verify the signed commit and your toolchain independently.

For the independent annotation regression, set `JAVA_HOME` to the Labs JDK `ce-25.0.5.0.3+1-jvmci-25.5-b26` and put `mx` 7.88.0 on your path.
Use a clean no-space checkout and run sequentially:

```shell
mx -p substratevm build --no-daemon --build-logs=silent
mx -p substratevm checkstyle --primary
bash substratevm/ci/annotation-method-upgrade/run.sh
```

The runner uses a temporary output directory.
For the negative control, use the same runner with `GRAAL_ROOT` pointing at a separately built pristine baseline.
Do not use a checkout containing unrelated experiments.
Test the reverse registration order and repeat on each target before treating the source candidate as ready for upstream review.

## Resume Here

1. Repeat `trace` without the tie-breaker.
   An earlier Linux pair moved 9 of 2,338 class words, including 4 generated classes, despite matching table digests.
   Their slot IDs were not recorded.
   The slot probe now records up to 16 moves as slot, type ID, runtime name, old and new heap offsets, and size.
   Disk checks independently validate encoded references.
   Correlate the first move with partition membership, primary comparison, predecessor sizes, alignment, and traversal order.
   Compare with `tied` on matched inputs; reject any change to grouping constraints or lookup behavior.
2. Replace same-offset comparisons with independent owner joins before assigning new identities.
   Of 59 differing `ListN` instances on Linux and macOS, 57 belong to module providers; Windows has 58 of 60.
   Resolve module plus service and provider sequence, and distinguish the two empty lists.
   All 256 cached integers matched.
   Of 58 differing noncached integers on Linux and macOS, 49 were array entries, 7 map keys, and 2 option defaults; Windows had 53 array entries and 62 total.
   Preserve equal but distinct boxes.
   For the 55 option descriptors on each platform, check declaring class, field, option name, and aliases.
   No new identities were assigned to these groups in this checkpoint.
3. Reconcile the raw type indices and remaining heap, code, relocation, and native file differences.
   Test with instrumentation on and off, and retain the failing controls.
   Keep exact byte comparison, runtime behavior, and logical inventory checks independent.
4. Before moving to application testing, require three consecutive clean identical executable builds per target under the same locked inputs, with a fresh process for each build, the strict checks enabled, and runtime regressions passing.
   The current two-image driver is diagnostic; two unrelated pairs are not proof of three identical outputs.
   Record every digest, including failures, and verify all three against one baseline.
   No cross-operating-system byte equality is expected.
