## Pilot runtime at ImmersX c819fb3b

The 14-vessel tutorial pilot is a different workload from the independently grown families. All times below are historical Release timings. The tiny and small older measurements at 67259eaf came from the same laptop. The older medium iterative value of 703.8 s in the issue came from another machine and cannot serve as a speedup denominator. [Release follow-up][i420]

| Pilot run | Older wall time | Wall time at c819fb3b | Peak memory |
| --- | ---: | ---: | ---: |
| Tiny, 2 ms, 1 rank, UMFPACK | 10.4 s | 3.3 s | 0.5 GB |
| Tiny, 20 ms, 1 rank, UMFPACK | 12.9 s | 7.9 s | 0.5 GB |
| Small, 2 ms, 4 ranks, MUMPS | 24.3 s | 7.3 s | 4.0 GB |
| Small, 20 ms, 4 ranks, MUMPS | 30.3 s | 14.9 s | 4.0 GB |
| Medium, 2 ms, 8 ranks, iterative | — | 344 s | 15.7 GB |
| Medium, 2 ms, 8 ranks, MUMPS | — | 167 s | 37.8 GB |

The earlier profiling pass used Debug and gdb. For the four-rank small case (132,932 DoFs, 2 ms), it recorded 113 s total and 61.9 s in three Jacobian setups. Separate interleaved Release runs for the kinematic-condensation change reported 10.4 → 6.3 s for tiny and 24.3 → 12.1 s for small with the assembled mass formulation. The diagonal formulation was timed against a different baseline on another day. [Original profile][i390] · [Condensation comparison][c390-6825033834]

At c819fb3b the medium iterative run spent 303 s in 11 linear solves, with 42–153 FGMRES iterations per solve. The direct run spent 134 s on two factorizations and about 0.65 s per backsolve. The measured comparison covers a 2 ms window. [Phase breakdown][i420]

## Independently grown small family

The 218,199-DoF DG2 small family on eight ranks took 1,236 s for the same 50 ms window at c819fb3b, with approximately 10 GB peak memory, 14,787 flow intervals and six accepted outputs. Setup took 106 s, Jacobian setup 402 s for six calls, residuals 109 s for 31 calls and backsolves 4.7 s. About 610 s fell outside timer scopes. A 794 s run on another machine at 637c9473 is a separate reference. [Phase timings][i420]

Rank-0 sampling attributed 84–89% of the short output windows to locating 132,408 wall points in a fixed solid mesh. The original case attributed roughly 100–110 s to each write. [PR #424](https://github.com/luca-heltai/immersx/pull/424) retains point locations while updating particle properties, and [PR #419](https://github.com/luca-heltai/immersx/pull/419) times the accepted-output callback and other adapter phases. The reported cache checks used repeated serial/MPI application output and a focused MPI4 regression. They establish reuse and correct output updates. The issue series contains no matched end-to-end small-family speedup measurement after these changes. [Output profile and cache tests][i421] · [Timer coverage][i418]

Two other historical costs were found by isolating call paths. In lifted WeakTerm assembly the cells × points traversal was an estimated bottleneck, fixed by indexing samples by source cell in [PR #387](https://github.com/luca-heltai/immersx/pull/387). In an elastostatic Debug run, residual evaluation used 12.8/19.4 s and linear solves 0.28 s. [PR #400](https://github.com/luca-heltai/immersx/pull/400) retains stiffness for this application, and [PR #413](https://github.com/luca-heltai/immersx/pull/413) verified a single stiffness assembly and AMG setup per process across uninterrupted and restarted runs. No Release speedup was measured in that issue. [Traversal analysis][i396] · [Elastostatic profile][i411]

## Direct MUMPS memory and analysis

On the eight-rank medium pilot, rank 0 peaked at 9.0 GB and the other ranks at 3.9–5.3 GB with workspace relaxation 100. Relaxation 300 reached the job's 40 GB limit during the second factorization. ICNTL(14) adds workspace above the estimate. ICNTL(23) bounds MUMPS working memory per rank and does not cap total process RSS. Native diagnostics distinguish estimates after analysis from memory used at factorization. [PR #424](https://github.com/luca-heltai/immersx/pull/424) added the memory control and native output for direct and native flow-block solves. The multi-GB rank imbalance and the medium output footprint require separate investigation. [Memory measurements and remaining questions][i423]

[PR #532](https://github.com/luca-heltai/immersx/pull/532) adds conditional reuse of symbolic analysis when the distributed pattern and analysis settings agree. The regression checks that a new numeric matrix is still factorized. Check the installed deal.II interface before assuming the split phases are available. The benchmarks above predate this change.

## Reusing the baseline

Keep the revision, build type, hardware, ranks, solver, parameters and exact simulated window with each measurement. Record setup, initial-condition work, Jacobian work, solves and accepted output separately. Preserve IDA counters alongside elapsed time when comparing runs with different step schedules. For dataset and longer-run context, see [Liver datasets and CCO growth](https://github.com/luca-heltai/immersx/wiki/Liver-datasets-and-CCO-growth) and [Coupled liver simulations](https://github.com/luca-heltai/immersx/wiki/Coupled-liver-simulations).

## Source issues

[390](https://github.com/luca-heltai/immersx/issues/390) · [396](https://github.com/luca-heltai/immersx/issues/396) · [411](https://github.com/luca-heltai/immersx/issues/411) · [418](https://github.com/luca-heltai/immersx/issues/418) · [420](https://github.com/luca-heltai/immersx/issues/420) · [421](https://github.com/luca-heltai/immersx/issues/421) · [423](https://github.com/luca-heltai/immersx/issues/423)

[i420]: https://github.com/luca-heltai/immersx/issues/420
[i390]: https://github.com/luca-heltai/immersx/issues/390
[c390-6825033834]: https://github.com/luca-heltai/immersx/issues/390#issuecomment-6825033834
[i421]: https://github.com/luca-heltai/immersx/issues/421
[i418]: https://github.com/luca-heltai/immersx/issues/418
[i396]: https://github.com/luca-heltai/immersx/issues/396
[i411]: https://github.com/luca-heltai/immersx/issues/411
[i423]: https://github.com/luca-heltai/immersx/issues/423
