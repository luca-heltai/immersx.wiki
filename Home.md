This wiki collects benchmark results, datasets, numerical baselines, and reproducibility notes from the ImmersX issue tracker.

For installation, tutorials and the API, see the [ImmersX documentation](https://luca-heltai.github.io/immersx/).

The pages cite the original issues and run records. Benchmark entries identify their revision, build, ranks and simulated interval where those details were recorded. Dataset entries distinguish what can be downloaded from the checks that have actually passed.

## Liver datasets and simulations

- [Liver datasets and CCO growth](https://github.com/luca-heltai/immersx/wiki/Liver-datasets-and-CCO-growth). Release assets, anatomical preparation, growth statistics and coverage checks.
- [Coupled liver simulations](https://github.com/luca-heltai/immersx/wiki/Coupled-liver-simulations). Reduced and full IRCAD11, campaign outcomes, initialization and periodicity.
- [Liver runtime and MUMPS baselines](https://github.com/luca-heltai/immersx/wiki/Liver-runtime-and-MUMPS-baselines). Profiling, comparable Release timings, wall output and memory.

## Numerical benchmarks and validation

- [Brain elastodynamics and harmonic solvers](https://github.com/luca-heltai/immersx/wiki/Brain-elastodynamics-and-harmonic-solvers). Brain inputs, material checks and the normal/BLR comparison.
- [Cylinder MMS and co-refinement](https://github.com/luca-heltai/immersx/wiki/Cylinder-MMS-and-co-refinement). Manufactured solutions, fitted references, errors and timeout limits.
- [Vessel pressure and coupling diagnostics](https://github.com/luca-heltai/immersx/wiki/Vessel-pressure-and-coupling-diagnostics). Sign, stress, boundary, modal and 1D exchange checks.
- [Weak-term assembly and native benchmarks](https://github.com/luca-heltai/immersx/wiki/Weak-term-assembly-and-native-benchmarks). Assembly ratios, deal.II parity and independent regression oracles.

## Reproducing results

- [Build, CI and dependency baselines](https://github.com/luca-heltai/immersx/wiki/Build-CI-and-dependency-baselines). Build and test timings, and dependency checks.
- [Vascular inputs and visualization](https://github.com/luca-heltai/immersx/wiki/Vascular-inputs-and-visualization). ParaView tube validation, archived parameter fixes and input checks.
