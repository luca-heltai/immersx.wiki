## Build and test cost

| Comparison | Before | After | Scope |
| --- | ---: | ---: | --- |
| Hosted Release build, cold to warm | 25 min 52 s | 38 s | Same commit, 184/184 hits |
| Hosted Debug build, cold to warm | 22 min 30 s | 63 s | Same commit, 184/184 hits |
| Local quick CTest, one to two slots and configure-only overhead reductions | 683.89 s | 322.00 s | Warm local run, all 37 CTests passed |
| Debug circle quadrature body | 22.198 s | 1.371 s | Smaller fixture, same analytical check |
| Debug issue #209 serial test body | 53.064 s | 2.420 s | Same analytical values and eight time steps |
| Debug issue #209 MPI2 test body | 36.976 s | 2.140 s | Same analytical values and eight time steps |

The 23 October 2026 hosted baseline had 18m06s/25m16s builds and 2m52s/1m59s quick tests in Debug/Release. Preserve the distinction between controlled local timings, same-commit cache comparisons and variable hosted runners. The work preserved 94 stand-alone header translation units and used an injected bad predictor to confirm the reduced numerical test could still detect the original defect. A full 57-test run exposed a diagnostics CSV race that quick selection missed. Rank-local XML revealed the premature read. A barrier preserved the existing file assertions and synchronized the readers. [Benchmark and validation record][i278] · [Race diagnosis][c278-6370595380]

The earlier test audit distinguishes dormant print-only debugging drivers from tests with numerical assertions and records the original disablement rationale and recheck costs. Use the active test manifest for current inventory. [Disabled-test audit][i300]

## Dependency compatibility and link checks

- In the single-config DebugRelease build, verify the generated link line for each actual shared library. A successful configure formerly linked Release MetricFlowX and both deal.II variants into the Debug path. The paired package fix prefers explicit Debug and Release imported targets and covers legacy single-variant packages. The reported 17 package/linkage cases passed per parent configuration, with an additional real dual-package build. [Reproducer and validation][i266] · [ImmersX PR #269](https://github.com/luca-heltai/immersx/pull/269)
- The deal.II IDA compatibility backport was tested for control settings, consistent initialization, constraints, vector operations and header coexistence. The recorded deal.II 9.7.1 check passed 10 serial and three MPI2 cases. The focused suite on that version and the full native builds are separate evidence. The SUNDIALS 7.1.1 KINSOL build failure has its own API-version gate and reproducer. [IDA backport baseline][i267] · [SUNDIALS 7.1.1 case][i452]
- With deal.II's Gmsh API reader enabled, the linked C++ API must provide gmsh::isInitialized(). The configure probe uses the actual imported deal.II target. Old-API and compatible builds were probed separately. A supported Gmsh installation or a deal.II build without the API reader is required. Replacing the session-ownership check with a constant can affect an externally initialized Gmsh session. [Build report and probes][i341] · [Merged configure check](https://github.com/luca-heltai/immersx/pull/424)

## Source issues

[266](https://github.com/luca-heltai/immersx/issues/266) · [267](https://github.com/luca-heltai/immersx/issues/267) · [278](https://github.com/luca-heltai/immersx/issues/278) · [300](https://github.com/luca-heltai/immersx/issues/300) · [341](https://github.com/luca-heltai/immersx/issues/341) · [452](https://github.com/luca-heltai/immersx/issues/452)

[i278]: https://github.com/luca-heltai/immersx/issues/278
[c278-6370595380]: https://github.com/luca-heltai/immersx/issues/278#issuecomment-6370595380
[i300]: https://github.com/luca-heltai/immersx/issues/300
[i266]: https://github.com/luca-heltai/immersx/issues/266
[i267]: https://github.com/luca-heltai/immersx/issues/267
[i452]: https://github.com/luca-heltai/immersx/issues/452
[i341]: https://github.com/luca-heltai/immersx/issues/341
