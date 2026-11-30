## Reduced IRCAD11 with complete MOX v3 histories

The reduced model uses 4,804 tetrahedra, 4,000 vascular triplets, 25,187 physical vessels and 186,910 coupled DoFs. The constant-radius representation preserves per-segment viscous resistance and changes reference vascular volume from 148.851 to 142.923 mL. Both runs reached an accepted full-load coupled initial state. Cached reloads reproduced the initial native arrays byte-for-byte. The selected runs restored all-field local error control at 5.595 s and used base tolerances before the final three cycles. [Configuration and full-history audit][i502]

| Forcing | Verified interval | Final three cycles | Verified final-cycle export |
| --- | --- | --- | --- |
| Normal | 0–8 s, 10 source cycles | 5.6–8 s | 7.2–8 s, 161 times in each of three visualization series |
| Hypertensive | 0–11.636 s, 16 source cycles | 9.45455–11.636 s | 10.90909–11.636 s, 147 times in each series |

The normal trial and a separate numerical reference run were compared over 481 matching outputs in the last three cycles. Relative L2 differences for area, velocity and pressure were 0.00156%, 0.01990% and 0.01150%. The pressure RMS and maximum differences were 0.606 Pa and 4.50 Pa. In the hypertensive run, final-three-cycle physical volume-budget defects were −0.09695, −0.09768 and −0.09723 mL. The budgets integrate saved physical fluxes. Exact conservation of the HLL numerical flux was not certified. [Normal comparison][c502-7119654811] · [Final package checks][c502-7121479522]

## Full IRCAD11 medium and fine campaigns

The full medium configuration is a separate target from the reduced run. The 30 November campaign report gives the last recorded full-history MPI32 progress as 1.14/8 s on the normal iterative-8 scaling retry and 10.782/11.636 s for hypertension. The earlier normal attempt stopped at 5.68 s when the true residual was 3.409e−3 against a 1e−8 target, with a smallest pivot of 1.122e−18. The campaign also records a PORD out-of-memory run, failed or censored BLR-FGMRES runs and an MPI64 run with no positive-time output after 61 minutes. The fine64 run stopped at 1.43 s after 6 h 12 min without a passing periodicity comparison. These are dated checkpoints. [Full-medium tracker][i446] · [Campaign summary][c446-7254475865]

The full medium input assumption is an 8 mmHg portal pressure in the absence of a trace. HA terminal 902 is omitted. Reported normal/hypertensive mean HA inflows were 330/326 mL/min, with peaks 778/732 mL/min. The pressure-budget-0.5 normal candidate and the Ra ×1.3984 hypertensive candidate are separate from the resistance and compliance targets in the system-level study. [Input and calibration note][c446-6967602659] · [Integration targets](https://github.com/dealii-X/dealii-X/issues/42)

A separate dense IRCAD11 campaign returned exit 0 at 8 s with a very loose diagnostic configuration and positivity constraints disabled. Its last frame still contained two non-finite pressure values and a minimum area of −2.72304e−5 m². Treat it as an endpoint diagnostic. The provenance and distinctions between dense, fine and reduced graphs are in [Liver datasets and CCO growth](https://github.com/luca-heltai/immersx/wiki/Liver-datasets-and-CCO-growth). [Dense/fine experiment][i393]

## Independent-family warmup and periodicity

For the independently grown small family, ordinary IDA initialization and a 50 ms transient passed on MPI8 with 218,199 DoFs, 10 accepted steps, 29 Newton iterations, seven Jacobian setups and 31 linear solves. Medium reached an accepted initial state at 1,212,010 DoFs. The actual-small ten-cycle attempt cited in the 12 November update was censored at t = 13.28 s. A distinct 64-bed diagnostic reached t = 15.2 s after ten cycles from t = 7.2 s. That diagnostic used an artificial mean-preserving continuous periodic extension of the finite MOX waveform. The matched-family equilibrium and whole-system periodicity requirements remain separate work. [Campaign protocol][i378] · [Small transient][c378-6806385455] · [Medium initialization][c378-6806833211] · [Ten-cycle diagnostic][c378-6807383584] · [Timeout update][c378-6822766182]

In the actual-small output-stop comparison over the first forcing cycle, 50/10 ms stops used 47/85 time steps, 32/5 Jacobian setups and ended at BDF order 1/2. Displacement and multiplier RMS differences at t = 8 s were 1.12e−6 m and 10.10 Pa. Exact output stops change the integration path. Shared-host file timestamps give only elapsed-time proxies for this comparison. [Matched comparison][c378-6823854871]

## Generated-network transmission control

The n4 and n16 rest-start reproducers developed growing terminal circulation with state transmission. With HLL and explicit flux transmission, both reached three full inflow cycles in the recorded one-rank Release experiment. Remaining near-trough reverse-flow peaks were 3.6e−8 and 8.2e−8 m³/s, or 0.2% and 0.4% of peak inflow. That run included the then-experimental MUMPS change in PR #496. [PR #509](https://github.com/luca-heltai/immersx/pull/509) sets flux in the shared IRCAD11 profile. MetricFlowX still defaults to state for inputs that omit the setting. [Reproducer][i481] · [Three-cycle control][c481-7102757497]

## Source issues

[378](https://github.com/luca-heltai/immersx/issues/378) · [393](https://github.com/luca-heltai/immersx/issues/393) · [446](https://github.com/luca-heltai/immersx/issues/446) · [481](https://github.com/luca-heltai/immersx/issues/481) · [502](https://github.com/luca-heltai/immersx/issues/502)

[i502]: https://github.com/luca-heltai/immersx/issues/502
[c502-7119654811]: https://github.com/luca-heltai/immersx/issues/502#issuecomment-7119654811
[c502-7121479522]: https://github.com/luca-heltai/immersx/issues/502#issuecomment-7121479522
[i446]: https://github.com/luca-heltai/immersx/issues/446
[c446-7254475865]: https://github.com/luca-heltai/immersx/issues/446#issuecomment-7254475865
[c446-6967602659]: https://github.com/luca-heltai/immersx/issues/446#issuecomment-6967602659
[i393]: https://github.com/luca-heltai/immersx/issues/393
[i378]: https://github.com/luca-heltai/immersx/issues/378
[c378-6806385455]: https://github.com/luca-heltai/immersx/issues/378#issuecomment-6806385455
[c378-6806833211]: https://github.com/luca-heltai/immersx/issues/378#issuecomment-6806833211
[c378-6807383584]: https://github.com/luca-heltai/immersx/issues/378#issuecomment-6807383584
[c378-6822766182]: https://github.com/luca-heltai/immersx/issues/378#issuecomment-6822766182
[c378-6823854871]: https://github.com/luca-heltai/immersx/issues/378#issuecomment-6823854871
[i481]: https://github.com/luca-heltai/immersx/issues/481
[c481-7102757497]: https://github.com/luca-heltai/immersx/issues/481#issuecomment-7102757497
