## Brain inputs and material verification

The [v0.3 assets](https://github.com/luca-heltai/immersx/releases/tag/v0.3) include BG001_skull_back_actuator.inp, BG001_back_actuator.inp, BG0001_alex_scale.vtk and BG001_vessels.vtk. The skull .inp is UCD and has 13 volume material IDs. The reported brain parameters now include the explicit mapping of these IDs to tags. [Material audit][i360] · [Original parameter attachment][c360-7259582486]

The two-cell material regression imports IDs 1 and 99 in both UCD and VTK. ID 1 selects the stiff material and unmapped 99 uses the default. For u = (x, 0), the independent mass, stiffness and damping forms are 19/24, 17.5 and 8.75. The persisted checks passed Debug/Release in serial and on two ranks in [PR #424](https://github.com/luca-heltai/immersx/pull/424). In the historical VTK probe, an incorrect material-array name led to ID 0 and homogeneous default coefficients. That probe does not explain the UCD skull observation. [Imported-material checks][c360-6875324008] · [Format and fallback audit][c360-6855166329]

## Moving-boundary elastodynamics

On the historical one-material brain test, four steps took 37.8 s with Newmark, 121 s with elastodynamics, 36.0 s with the displacement-only experiment and 67.7 s with block preconditioning. The original seven-material case reported about 700, 150 and 50 iterations per step at dt = 1e−4, 1e−5 and 1e−6. [One-material timings][c293-6476336508] · [Seven-material counts][c293-6480843485]

The corrected named seven-region synthetic fixture has IDs 1–7 and five viscoelastic material sets. It passed the same step sizes in 5–6 iterations per step. Earlier unnamed Gmsh fixtures imported every cell as ID 0, invalidating their timings as a material test. The synthetic result does not establish a speedup on the original brain problem. [Moving-boundary audit][i293]

Two historical brain input files isolate distinct tensor-coupling refinement failures: an exterior wave with zero inclusion forcing, and an inclusion-driven sinusoid with no exterior wave. Increasing the maximum refinement level from 0 to 1 triggered displacement growth in both reported setups. The attachments preserve the two forcing controls. [Refinement reproducers][i203]

## Harmonic reinforcement at 50 Hz

The Release comparison used FGMRES with outer absolute tolerance 1e−7. The composed preconditioner applies two inverses of P0 = K + ω²M + ωD around the transpose harmonic action, using CG/AMG inner solves. Reported memory is peak aggregate rank RSS. [Full comparison and settings][c338-6667808717]

| Reinforcement grid | Solver | Host / ranks | Result | Wall time | Peak RSS |
| --- | --- | --- | --- | ---: | ---: |
| Original generated grid | Composed normal | Mac / 4 | Converged, 81 iterations | 607.70 s | 13.91 GiB |
| Original generated grid | Composed normal | Server / 32 | Converged, 81 iterations | 206.13 s | 18.46 GiB |
| Original generated grid | MUMPS-BLR, 1e−5 | Server / 32 | Converged, 3 iterations | 730.60 s | 222.15 GiB |
| Imported BG0001_alex_scale.vtk | Composed normal | Mac / 4 | Timed out, last logged iteration 25 | 3,600.88 s | 13.85 GiB |
| Imported BG0001_alex_scale.vtk | Composed normal | Server / 32 | Timed out, last logged iteration 100 | 3,602.86 s | 18.99 GiB |
| Imported BG0001_alex_scale.vtk | MUMPS-BLR, 1e−5 | Server / 32 | Converged, 59 iterations | 801.53 s | 237.40 GiB |

The generated grid retained zero reinforcement measure. The imported grid retained 0.0343393598 m³ of summed quadrature measure, including overlapping lifted sections. The VTK radius array was not automatically used in that setup. The imported-grid BLR solve reached true residual 8.11963803e−8, with 524.47 s in preconditioner setup. The timed-out normal runs have no final verified residual. The public legacy brain parameter file does not contain the complete harmonic benchmark setup. [Solver limits][i338]

An earlier 32-rank Release profile built the system in 25.36 s, including 24.15 s of explicit matrix assembly. It then failed after 1,000 FGMRES iterations and exited after 551.29 s with no displacement or stress output. The ~220 GB memory report for a different brain run predates merged [PR #320](https://github.com/luca-heltai/immersx/pull/320), which removed retained per-term matrices. That run was not remeasured. [Assembly profile][i337] · [Historical RAM issue][i306]

An earlier strict-support case failed point location because some vessel nodes lay outside the background skull. The downloadable input records the original case. Check vessel placement and the quadrature measure actually retained before interpreting a timing or solver comparison. [Point-location report][i305]

A separate legacy elasticity comparison on the brain mesh with vessels reported an increase of approximately 200 MB per rank after dynamic sparsity pattern changes. A later commit reused the stiffness sparsity graph and limited AMG allocation. The original memory measurement was not repeated. [Legacy elasticity memory baseline][i170]

## Source issues

[170](https://github.com/luca-heltai/immersx/issues/170) · [203](https://github.com/luca-heltai/immersx/issues/203) · [293](https://github.com/luca-heltai/immersx/issues/293) · [305](https://github.com/luca-heltai/immersx/issues/305) · [306](https://github.com/luca-heltai/immersx/issues/306) · [337](https://github.com/luca-heltai/immersx/issues/337) · [338](https://github.com/luca-heltai/immersx/issues/338) · [360](https://github.com/luca-heltai/immersx/issues/360)

[i360]: https://github.com/luca-heltai/immersx/issues/360
[c360-7259582486]: https://github.com/luca-heltai/immersx/issues/360#issuecomment-7259582486
[c360-6875324008]: https://github.com/luca-heltai/immersx/issues/360#issuecomment-6875324008
[c360-6855166329]: https://github.com/luca-heltai/immersx/issues/360#issuecomment-6855166329
[c293-6476336508]: https://github.com/luca-heltai/immersx/issues/293#issuecomment-6476336508
[c293-6480843485]: https://github.com/luca-heltai/immersx/issues/293#issuecomment-6480843485
[i293]: https://github.com/luca-heltai/immersx/issues/293
[i203]: https://github.com/luca-heltai/immersx/issues/203
[c338-6667808717]: https://github.com/luca-heltai/immersx/issues/338#issuecomment-6667808717
[i338]: https://github.com/luca-heltai/immersx/issues/338
[i337]: https://github.com/luca-heltai/immersx/issues/337
[i306]: https://github.com/luca-heltai/immersx/issues/306
[i305]: https://github.com/luca-heltai/immersx/issues/305
[i170]: https://github.com/luca-heltai/immersx/issues/170
