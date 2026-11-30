## Comparing ImmersX with deal.II

Pair timings only when the two paths compute the same discrete operation with matching geometry, mapping, quadrature, affine constraints, matrix representation and MPI ranks. Record support construction and point search, cold assembly, warm assembly and application separately. Use MatrixCreator or VectorTools on matching meshes, deal.II NonMatching for equivalent independent-mesh pairings, and the documented independent quadrature or analytical oracle where no equivalent native assembler exists. [Benchmark protocol][i239]

The [performance viewer](https://luca-heltai.github.io/immersx/performance/index.html) plots paired warm medians as ImmersX/native with a 1× reference. It also offers absolute timings. Compare commits within a compatible series. A singleton is one measurement and cannot show a trend. Failed and unavailable pairs do not produce ratio points. [Viewer design and resolution][i270]

## Historical assembly baselines

Checkpoint measurements in the table use deal.II 9.8.0-rc1 as recorded in the source. Ratios are ImmersX/native within the indicated build and phase. The table describes the cited checkpoints. [Complete series and settings][i239]

| Operation | Numerical check | Timing observation |
| --- | --- | --- |
| 256-cell baseline, 289 DoFs | Zero error | Debug/Release cold 3.53×/1.67×, warm 1.89×/1.26× |
| Matching mass and Poisson, 1D/2D/3D | Maximum matrix error 1.97e−17 and zero RHS error | Release warm mass 1.14×/1.06×/2.39× and Laplace 1.04×/1.22×/2.67× |
| Boundary flux, 2D/3D | Errors 4.07e−16 and 3.36e−16 | Release warm 3.71×/12.36× |
| Independent 1D support in 2D, 81/9 DoFs | Zero relative matrix error in both directions | Warm reverse/forward 1.20×/1.05× |
| Frozen nonlinear residual and Jacobian | Residual error 1.37e−16, Q1/Q2 Jacobian and action error zero | Release warm ratio 5,212× before reuse and 2.59× after, for the 40-repetition checkpoint |
| Independent immersed trace and physical lift | Analytical trace error ≤ 4.45e−16. Physical-lift action and measure checked using a separate reference | No equivalent native bulk-to-bulk assembler for these cases |

The independent penalty oracle covers scalar and vector values on 1-in-2, 2-in-3, 1-in-3, independent 2D and independent 3D supports. The largest reported relative errors were 1.85e−16 for the Frobenius matrix norm and 2.09e−16 for nonconstant action. The distributed fixture checks owned quadrature counts and partition of unity for duplicate integration. [Penalty parity and MPI evidence][i256]

## Regression oracles

- Keep an assembled-versus-analytic action check when a solver can converge with incorrect coupling coefficients. The mixed-field Navier–Stokes constraint reproducer still accepted two IDA steps with the defective stack. The isolated pre-stack baseline at ba01fac passed four Debug/Release × serial/MPI checks. [Constraint regression and reproduction][i255]
- For Poisson modal parity, compare both the constraint row and the section-weighted multiplier mass. Modal targets are imposed on the representative domain with section measure. For static elasticity parity, exercise pressure and multiplier loading separately, including heterogeneous materials and inhomogeneous boundary lifting. The issue descriptions give the acceptance oracles and their intended scope. [Poisson parity specification][i261] · [Static lifted elasticity specification][i260]
- For the IDA/Newmark boundary discrepancy, preserve the independent predictor oracle when shrinking the fixture. The smaller mesh still rejected the deliberately incorrect predictor in Debug/Release and serial/MPI. [Boundary discrepancy][i209] · [Negative-control evidence][c278-6370164601]

## Source issues

[209](https://github.com/luca-heltai/immersx/issues/209) · [239](https://github.com/luca-heltai/immersx/issues/239) · [255](https://github.com/luca-heltai/immersx/issues/255) · [256](https://github.com/luca-heltai/immersx/issues/256) · [260](https://github.com/luca-heltai/immersx/issues/260) · [261](https://github.com/luca-heltai/immersx/issues/261) · [270](https://github.com/luca-heltai/immersx/issues/270) · [278](https://github.com/luca-heltai/immersx/issues/278)

[i239]: https://github.com/luca-heltai/immersx/issues/239
[i270]: https://github.com/luca-heltai/immersx/issues/270
[i256]: https://github.com/luca-heltai/immersx/issues/256
[i255]: https://github.com/luca-heltai/immersx/issues/255
[i261]: https://github.com/luca-heltai/immersx/issues/261
[i260]: https://github.com/luca-heltai/immersx/issues/260
[i209]: https://github.com/luca-heltai/immersx/issues/209
[c278-6370164601]: https://github.com/luca-heltai/immersx/issues/278#issuecomment-6370164601
