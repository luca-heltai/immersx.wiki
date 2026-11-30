## ParaView Variable Radius Tube

The plugin shipped in [PR #424](https://github.com/luca-heltai/immersx/pull/424) accepts radius or cross-sectional area on Point Data and Cell Data. Automatic interprets a name matching radius case-insensitively as a radius, preserving the real array name for VTK lookup. For area it computes r = √(A/π). Select the association and interpretation explicitly for other names or ambiguous data. If cell values share a point, conversion to Point Data averages the incident cell values before tube sizing. [Current how-to](https://luca-heltai.github.io/immersx/how-to/paraview-area-tube.html) · [Feature and acceptance criteria][i377]

The persistent geometry suite includes 120 combinations of association, input type, field name, selection and interpretation. The ParaView 6.1.0 validation also exercised the actual filter proxy and its default Automatic sentinel. The geometry checks use an independent tube construction and confirm that the calculator is skipped for radius input. [Proxy and checks][c377-6876450416]

## Archived liver parameters

Combined flow–tissue profiles before the parsing fixes could still set the removed Elastodynamics/Number of refinement cycles. The similarly named MetricFlowSystem entry remains valid. For the published family overlay remove the solid entry from profiles/small-common.prm.in and profiles/medium-common.prm.in after extracting the original verified archive. The repair is documented beside its download. [Issue and archive details][i422] · [Liver tutorial](https://luca-heltai.github.io/immersx/tutorials/liver-vascularization.html)

The parse-only mode checks the real application parameters without downloading meshes. [PR #424](https://github.com/luca-heltai/immersx/pull/424) covered the four pilot profiles; [PR #432](https://github.com/luca-heltai/immersx/pull/432) added the three IRCAD11 profiles. Fourteen Debug/Release parse checks passed after the second fix. An earlier release can still contain its original archived parameter files.

For shortened time windows the IDA ramp requires Initial time + Hold duration < End time ≤ Final time. The updated diagnostic prints all four values. The tiny runner's MPI preparation check covered one and four ranks, with bounded iterative setup for multiple ranks. Those checks cover parsing and preparation. [Parse, runner and ramp evidence][c422-6875324992]

## Checking effective configuration

A VTK import reproducer uses two point scalars, path_distance and radius. The historical reader loaded only the first scalar, so swapping their order changed which field reached elasticity. When checking legacy VTK imports, verify that both fields survive in both orders. The matching reader option is ReadAllScalarsOn() before Update(). [Two-field reproducer][i171]

The historical parameter audit documents a round-trip regression pattern worth preserving. When two registered names share one destination, dumping both defaults and reading the generated file can silently restore the second default. Test the effective configuration and emitted statistics as well as parser success. The audit includes a historical IDA example in which the adapter ran with maximum BDF order 1 while the native statistics printed 5. Consult its revision for the original parameter names. [Parameter round-trip audit][i371]

## Source issues

[171](https://github.com/luca-heltai/immersx/issues/171) · [371](https://github.com/luca-heltai/immersx/issues/371) · [377](https://github.com/luca-heltai/immersx/issues/377) · [422](https://github.com/luca-heltai/immersx/issues/422)

[i377]: https://github.com/luca-heltai/immersx/issues/377
[c377-6876450416]: https://github.com/luca-heltai/immersx/issues/377#issuecomment-6876450416
[i422]: https://github.com/luca-heltai/immersx/issues/422
[c422-6875324992]: https://github.com/luca-heltai/immersx/issues/422#issuecomment-6875324992
[i171]: https://github.com/luca-heltai/immersx/issues/171
[i371]: https://github.com/luca-heltai/immersx/issues/371
