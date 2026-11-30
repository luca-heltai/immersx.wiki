## Dataset index

HA, PV and HV denote hepatic artery, portal vein and hepatic vein. A CCO territory groups terminals from the three roles. Keep the anatomy case, tissue mesh, physical vessel network and numerical flow mesh in the run record.

| Dataset | What is available | Verified scope |
| --- | --- | --- |
| [IRCAD12 starting case](https://github.com/luca-heltai/immersx/releases/tag/liver-icar-start-2026-11-05) | Tissue meshes, compact three-role pilot network, inputs, checksums and report | The 132,932-DoF run completed one 0.8 s beat and passed the audits at all 81 saved times. Its feeder stubs are synthetic. [Source][i343] |
| IRCAD12 pilot network scaling | The three tissue meshes are in the public starting release. The separate scaling archive is still a draft. Mesh targets are 12, 4.5 and 1.8 mm, with 13,351, 111,250 and 1,222,373 tetrahedra. | Measured coupled sizes 132,932, 992,584 and 10,207,700 DoFs. Medium passed 2 ms on MPI32/direct and 20 ms on MPI8/iterative. Large passed initialization and 2 ms on MPI112. The independently remeshed tissue domains make these performance cases. [Source][i343] |
| [IRCAD12 rigid resistance references](https://github.com/luca-heltai/immersx/releases/tag/liver-resistance-reference-2026-11-10) | 512- and 2,048-territory networks, meshes, profiles, perfusion diagnostics | Hydraulic reference solutions. Earlier setup sizes of 162,924 / 1,131,924 / 10,395,520 DoFs reuse a fixed 2,048-territory graph. [Scope correction][c343-6780982677] |
| [Independently grown liver families](https://github.com/luca-heltai/immersx/releases/tag/liver-h-scaled-2026-11-10) | Separate small and medium native networks, meshes, provenance, audits and portable inputs | Small has 2,316 tetrahedra and terminals per role, 13,968 physical vessels, and 200.26 s generation on MPI8. Medium has 13,351 tetrahedra and terminals per role, 80,178 vessels, and 4,555.16 s on MPI32 with initial SMT contention. Large growth was incomplete in the reported campaign. [Small][c343-6781332529] · [Medium][c343-6791487797] · [Large][c343-6822855672] |
| [IRCAD11 reproducibility snapshot](https://github.com/luca-heltai/immersx/releases/download/liver-h-scaled-2026-11-10/ircad-case11-reproducibility-2026-11-11-v2.zip) | Preparation scripts, templates, manifests, audit reports and figures | The separately released dense graph has 4,804 triplets and 30,011 physical segments. The ZIP excludes anatomical meshes, native binaries and large run outputs. [Source][i393] |

Replacement systemic boundary histories for the IRCAD12 pilot are pending.

The [anatomical CCO inspection release](https://github.com/luca-heltai/immersx/releases/tag/liver-icar-cco-inspection-2026-11-07) preserves intermediate anatomical-growth snapshots and their checksums. The archived partial graphs document generation and hydraulic failures before the later independent-family runs. [Campaign record][i343]

## IRCAD11 preparation and coverage

The [original IRCAD surfaces](https://www.ircad.fr/research-and-development/data-sets/liver-segmentation-3d-ircadb-01/) are in millimetres. The preparation scripts preserve originals and convert coordinates once to metres. VMTK found no usable extracted arterial points inside this liver mesh, so the model uses a 15 mm arterial feeder with radius 2.2 mm. The complete dense graph uses 3 mm PV and 4 mm HV terminal offsets. Equal 4 mm offsets reproduced coincident endpoints. [Preparation and controls][i393]

The dense graph passed topology and hydraulic checks with geometric admissibility disabled. Point location did not find 197 PV and 271 HV terminal positions inside the tissue. All coarse cells passed the conservative terminal-distance test within two cell diameters for each role. This bound measures proximity. The per-role global terminal target does not imply one terminal in every cell. The fine target of 1,052,000 terminals per role had no completed graph when its 64-rank run was stopped. [Dense results][i393] · [Fine stop][c393-6980363158]

The independently grown 2,316-cell family also passed the whole-cell proximity certificate, even though median physical branch lengths were only 0.118–0.125 times the midpoint cell diameter and maximum terminal occupancy reached 5–6 per cell. The certificate does not establish the lower edge-length band or an inf-sup bound. [Length and occupancy audit][c343-6782259542]

## Interpreting growth failures

| Stage | Example | Diagnostic |
| --- | --- | --- |
| Insertion budget | One 1,000-pair case exhausted eight candidate vessels and passed with sixteen | Record the seed, rank count, candidate/sample budgets and rejection counters. |
| Geometry | A venous startup failed at 1 mm terminal spacing and passed at 3 mm. Dense VMTK segments can also block new branches against the existing tube. | Check spacing, segment representation, containment and collisions independently. |
| Hydraulic closure | Four three-system cases generated geometry but rejected common-bed pressures. In the cited model the rigid PV drop bound was 635 Pa for 437 Pa of available head. | Check the pressure and resistance budget independently of graph completion. |
| Resource guards | The large run hit its free-disk guard after completed arterial/portal growth. The last coherent checkpoint reported 45,083 venous terminals. | Use native registry checkpoints with continuation metadata. VTK alone does not retain terminal, territory or demand state. |

Merged [PR #424](https://github.com/luca-heltai/immersx/pull/424) added counters for infeasible starts and length, geometry and boundary rejections. Cross-system collision handling and a spatial rejection map were still open in the investigation. [Failure analysis][i389] · [Counter scope][c389-6875090120] · [Checkpoint evidence][c343-6822855672]

For solver outcomes on these and related datasets, see [Coupled liver simulations](https://github.com/luca-heltai/immersx/wiki/Coupled-liver-simulations).

## Source issues

[343](https://github.com/luca-heltai/immersx/issues/343) · [389](https://github.com/luca-heltai/immersx/issues/389) · [393](https://github.com/luca-heltai/immersx/issues/393)

[i343]: https://github.com/luca-heltai/immersx/issues/343
[c343-6780982677]: https://github.com/luca-heltai/immersx/issues/343#issuecomment-6780982677
[c343-6781332529]: https://github.com/luca-heltai/immersx/issues/343#issuecomment-6781332529
[c343-6791487797]: https://github.com/luca-heltai/immersx/issues/343#issuecomment-6791487797
[c343-6822855672]: https://github.com/luca-heltai/immersx/issues/343#issuecomment-6822855672
[i393]: https://github.com/luca-heltai/immersx/issues/393
[c393-6980363158]: https://github.com/luca-heltai/immersx/issues/393#issuecomment-6980363158
[c343-6782259542]: https://github.com/luca-heltai/immersx/issues/343#issuecomment-6782259542
[i389]: https://github.com/luca-heltai/immersx/issues/389
[c389-6875090120]: https://github.com/luca-heltai/immersx/issues/389#issuecomment-6875090120
