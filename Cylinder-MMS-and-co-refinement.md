## Physical lift and relaxed IDA controls

The bidirectional series starts from one solid cube and one fluid cell. It uses source revision 39d8d12d, deal.II 9.8.0 and MetricFlowX e98b2333. The relaxed runs used ATOL 1e−7, RTOL 1e−4, BDF order 2 and the same MMS as the strict level-2 control. Errors are relative L2 percentages at T = 0.1. [Run matrix and outputs][i379]

| Case | Ranks | Solid cells / DoFs | Flow cells | Wall time | Displacement error | Multiplier error | Added-volume defect |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Level 2, strict | — | 5,104 / 20,523 | 16 | — | 1.5672% | 72.5085% | 0.00957% |
| Level 2, relaxed | 4 | 5,104 / 20,523 | 16 | 640.23 s | 1.6306% | 72.5928% | 0.24511% |
| Level 3, relaxed | 8 | 15,744 / 64,347 | 32 | 2,799.72 s | 0.6491% | 26.0738% | 0.24363% |
| Level 4, relaxed | 8 | 71,296 / 283,779 | 64 | 21,600.05 s, timeout | — | — | — |

At relaxed tolerances level 3 improved displacement and multiplier errors by factors of about 2.51 and 2.78. On the fixed level-2 mesh relaxing IDA barely changed multiplier error but increased the added-volume defect about 25.6×. Level 4 exported only t = 0. The completed cases do not establish an asymptotic pressure rate. CPU masks initially overlapped, so the elapsed times are not scaling data. The underlying study and inputs are associated with [PR #372](https://github.com/luca-heltai/immersx/pull/372). [Study and limitations][i379]

## Fitted meshes and resolved hole

A later comparison used Q1 displacement, cube half-width l, a/l = 0.0818, a radial manufactured field with h = 0 and exact jump J = −6g. Results at T = 0.1 use ImmersX a9731cd2 and MetricFlowX 4892bf6. The hole reference removes the vessel cells from the same fitted mesh and uses a consistent wall flux. Numbers are interior multiplier or jump divided by J, with MetricFlowX wall-data scaling accounted for. [Fitted comparison][c379-7163352852]

| Fitted level | h/a | Legacy static | Legacy Newmark | MFX elastodynamics | MFX elastostatic | MFX replay | Resolved hole |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 2.16 | 1.1356 | 1.1410 | 1.1413 | — | 1.1380 | 1.0547 |
| 1 | 1.10 | 1.0348 | 1.0364 | 1.0387 | 1.0380 | 1.0378 | 1.0176 |
| 2 | 0.55 | 1.0054 | — | — | — | 1.0080 | 1.0048 |

The static errors were 13.6%, 3.5% and 0.54%, with observed orders 2.0 and 2.7. The fitted level-2 multiplier with fictitious modal removal remained unmeasured in this comparison. Keep these fitted, resolved-hole and non-fitted physical-lift series separate. [Fitted paths and limits][c379-7163352852]

## Refining the wall and preserving constraints

For the legacy tensor cylinder with exact static jump −6, axis-only refinement produced mean multipliers −7.553, −7.551 and −7.551 at smallest h/a = 0.38, 0.19 and 0.096. Wall-targeted refinement produced −6.93, −6.30 and −6.17. [PR #494](https://github.com/luca-heltai/immersx/pull/494) changed the pairing to refine the wall. A separate dynamic lifting defect omitted cells whose hanging nodes inherited a boundary inhomogeneity. The 2D affine oracle went from maximum error 0.31 to below 1e−10 after correction. [Wall-resolution control][i465] · [Affine lifting control][i466]

Reusable co-refinement checks include field and ID transfer through refinement, both dimension orders, parallel ownership and an accepted solve with nonzero data. A separate vertex-index repro distinguishes a local reference-cell vertex from a global triangulation vertex. [Co-refinement design and checks][i258] · [Reference-cell indexing][i461]

## Source issues

[258](https://github.com/luca-heltai/immersx/issues/258) · [379](https://github.com/luca-heltai/immersx/issues/379) · [461](https://github.com/luca-heltai/immersx/issues/461) · [465](https://github.com/luca-heltai/immersx/issues/465) · [466](https://github.com/luca-heltai/immersx/issues/466)

[i379]: https://github.com/luca-heltai/immersx/issues/379
[c379-7163352852]: https://github.com/luca-heltai/immersx/issues/379#issuecomment-7163352852
[i465]: https://github.com/luca-heltai/immersx/issues/465
[i466]: https://github.com/luca-heltai/immersx/issues/466
[i258]: https://github.com/luca-heltai/immersx/issues/258
[i461]: https://github.com/luca-heltai/immersx/issues/461
