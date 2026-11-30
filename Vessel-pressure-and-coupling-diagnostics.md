## Multiplier sign and interior response

In MetricFlowX coupling, the solid residual contains +Bλ and the flow receives −λ. With an outward vessel normal, λ is the exterior-minus-interior normal stress jump, or fictitious interior pressure minus exterior pressure. After the interior response is removed in the modal MMS, −λ is the exterior pressure. The independent axisymmetric check reported −5.2670 against an analytical jump of −5.2083. [Sign derivation and control][i391] · [Pressure conventions](https://luca-heltai.github.io/immersx/concepts/vessel-pressure.html)

The optional projection in [PR #369](https://github.com/luca-heltai/immersx/pull/369) removes two fictitious interior elastic and viscous modes for a straight uniform-radius vessel while retaining inertia. Its paired refinement sequence reported relative multiplier L2 errors of 538.79%, 91.40% and 55.02%. Those values use the paired configuration documented in the issue. [Model, energy checks and measured errors][i368]

The legacy plane-strain pressure postprocessor uses the radial correction 2(λL + μL) uₙ/r. For an axial strain h it omits λL h. In the reported 16³-cell cylinder the computed pressure was −2.1106 both at h = 0 and h = 0.25 although the exact tissue normal stresses were −1 and −0.75. The issue also derives the omitted Kelvin–Voigt and Rayleigh terms. In a separate near-incompressible bifurcation, the mother-vessel result with correction enabled changed from −317 Pa at λL = 1,200 Pa to +2,047 Pa at λL = 59,000 Pa. The latter is a reproducible cancellation/sign failure. [Axial and viscous control][i464] · [Near-incompressible sweep][i521]

## Exchange with the legacy one-dimensional solver

Check placement, units and sign on each transfer direction before interpreting a vessel end or junction. The exchange audit describes the mapping and checks available at that revision. In the mode-1 junction reproducer, the three junction-adjacent cells each received 1,825 Pa, about 35% below neighboring values, because cell values were evaluated at shared support points. [Exchange audit][i512] · [Cell-centred reproducer][i516]

The restart-time control uses tIni = 4 s, tEnd = 6 s and dt = 1e−3 s. The standalone one-dimensional path performed 6,000 calls, with 4,000 extra output rows at t = 6, instead of the expected 2,000 steps and 2,001 file rows. Through the endpoint the reference coupled path in no-exchange mode agrees exactly. [Restart control][i522]

## Boundary and modal validation cases

| Control | Independent check and observed failure |
| --- | --- |
| Tilted vessel | For rigid u = g = (0.1, −0.2, 0.3) and axis (1,2,2)/3, the coupling gave B u = (0.02, −0.36, 0.10) = Rᵀg. The old RHS read the global components. The test also includes a z-aligned control. [Point frame][i456] · [Earlier tensor rotation][i165] |
| Modal amplitude | A prescribed 0.1 transverse amplitude gave about 0.14 before maximum-absolute-value normalization was restored in PR #302. For the unscaled Fourier modes, the constant has squared L2 norm equal to the section measure, and sine/cosine modes on a circle have half that measure. [Amplitude reproducer][i285] · [Basis discussion][i66] |
| Affine boundary traction | For u = (0.1x + 0.2y, −0.05y), μ = λ = 1 on the unit square, the x = 1 and y = 1 tractions are (0.25, 0.2) and (0.2, −0.05). The old stress used the full gradient and MPI omitted the reduction of u·n. [Traction oracle][i451] |
| Static and dynamic Neumann data | The same prescribed traction (3, 1 + y) gave RHS max difference 2.25 before using the same vector-traction weak form in both paths. The regression compares the RHS to 1e−12. [Neumann parity][i454] |
| Normal flux and hanging nodes | A plane-strain cylinder shell with normal flux at the end faces failed in serial with local hanging nodes and on MPI2/4 even after global refinement. The exact displacement on all faces was an independent control. [Cylinder fixture][i458] |
| Repeated symbolic components | A cylinder RHS with two identical nonzero expressions exposed de-duplication in the symbolic optimizer and a zero second component in the old path. With an uncolorized cube, every boundary ID is 0. [Input and diagnosis][i129] |

## Source issues

[66](https://github.com/luca-heltai/immersx/issues/66) · [129](https://github.com/luca-heltai/immersx/issues/129) · [165](https://github.com/luca-heltai/immersx/issues/165) · [285](https://github.com/luca-heltai/immersx/issues/285) · [368](https://github.com/luca-heltai/immersx/issues/368) · [391](https://github.com/luca-heltai/immersx/issues/391) · [451](https://github.com/luca-heltai/immersx/issues/451) · [454](https://github.com/luca-heltai/immersx/issues/454) · [456](https://github.com/luca-heltai/immersx/issues/456) · [458](https://github.com/luca-heltai/immersx/issues/458) · [464](https://github.com/luca-heltai/immersx/issues/464) · [512](https://github.com/luca-heltai/immersx/issues/512) · [516](https://github.com/luca-heltai/immersx/issues/516) · [521](https://github.com/luca-heltai/immersx/issues/521) · [522](https://github.com/luca-heltai/immersx/issues/522)

[i391]: https://github.com/luca-heltai/immersx/issues/391
[i368]: https://github.com/luca-heltai/immersx/issues/368
[i464]: https://github.com/luca-heltai/immersx/issues/464
[i521]: https://github.com/luca-heltai/immersx/issues/521
[i512]: https://github.com/luca-heltai/immersx/issues/512
[i516]: https://github.com/luca-heltai/immersx/issues/516
[i522]: https://github.com/luca-heltai/immersx/issues/522
[i456]: https://github.com/luca-heltai/immersx/issues/456
[i165]: https://github.com/luca-heltai/immersx/issues/165
[i285]: https://github.com/luca-heltai/immersx/issues/285
[i66]: https://github.com/luca-heltai/immersx/issues/66
[i451]: https://github.com/luca-heltai/immersx/issues/451
[i454]: https://github.com/luca-heltai/immersx/issues/454
[i458]: https://github.com/luca-heltai/immersx/issues/458
[i129]: https://github.com/luca-heltai/immersx/issues/129
