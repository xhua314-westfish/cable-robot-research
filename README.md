# Cable-Robot-Based Sensing for a Passive Deformable Balloon

**Master’s research project · Primary modelling tool: MATLAB**  
**Last reviewed:** 2026-12-07

Can changes in six cable lengths reveal how a balloon-like object moves and rotates inside a stomach-inspired test frame? Each cable connects a fixed exit on the frame to a known attachment on the object. The locations of these endpoints and the way they are paired determine how strongly the measured lengths respond to translation and rotation.

The first six-channel experiment will use a rigid reference body so that pose estimates can be compared with independent measurements. A later inflated-balloon experiment will examine the effects of attachment movement, deformation and cable tension.

## Current status

| Workstream | Progress |
|---|---|
| Six-cable geometry | **C4-1 with a 35 mm setback on Rail 6** is the selected geometry for prototype design. C12 is the backup. |
| Single-cable test rig | **Rev 09 CAD is complete.** The design includes a motor-driven drum with an encoder interface, a cable guide and a lockable slider. Fabrication, assembly and calibration are pending. |
| Six-cable mechanical design | Frame and module layout can proceed using the selected exit and attachment coordinates. Single-channel measurements will inform the choice of components to replicate. |

## How the six-cable configuration was selected

The search began with 12 frame-edge rails and 100 candidate attachment points on a spherical model. For each of 18 anchor layouts, five sets of six attachments were tested. Each set allowed 720 one-to-one pairings, giving **64,800 reference-pose trials**.

Of these, 670 passed the cable–sphere check. All 670 also passed the cable-pair contact and Jacobian rank checks. The pairing with the largest scaled minimum singular value was retained for each layout. The resulting 18 configurations were then evaluated across 189 core poses.

Subsequent anchor and attachment refinement produced four candidates that passed nominal geometry checks at all 539 development poses. At this stage, C4-1 and C12 both passed all 24 prescribed attachment perturbations. C4-1 offered greater minimum cable separation and was selected for prototype design. To provide mounting room near the frame corner, the Cable 2 exit was moved 35 mm inward along Rail 6 and its balloon attachment was adjusted.

### Selected C4-1 geometry

| Model result | Value | Evaluation scope |
|---|---:|---|
| Worst-core scaled minimum singular value | 0.5909 | Lowest value across 189 core poses, at pose 17 |
| Minimum cable-to-cable centreline distance | 37.25 mm | Closest of 15 cable pairs across 189 core poses, between Cables 2 and 6 at pose 172 |
| Prescribed paths passing geometric checks | 3,213 / 3,213 | Translation, rotation and mixed paths |

These results describe the nominal 35 mm geometry. Installed clearances depend on the physical cables, guides, connectors and mounting tolerances. Pose accuracy will be measured against an independent reference.

## First bench experiment

**Question:** When the cable end moves by a known distance, how accurately does drum rotation reproduce that displacement?

The Rev 09 rig uses Cable 2 as its design reference. The slider moves along the taut cable span and locks at two independently measured positions. The encoder records drum rotation over the same move. A conversion factor obtained from separate calibration moves gives estimated cable travel.

**Signed length error = encoder-estimated cable travel − measured slider displacement.**

Repeated moves will quantify bias and repeatability. Payout and take-up over equal distances will show whether the error changes with direction. The measured Cable 2 errors can then be applied to the C4-1 model to predict their effect on estimated balloon position and orientation.

## Engineering baseline

| Quantity | Definition |
|---|---|
| Computational frame | 280 × 300 × 320 mm |
| Rigid reference model | Sphere of radius 50.8266 mm, corresponding to a nominal volume of 550 mL |
| Measurement geometry | Six frame exits paired with six known body attachments |
| Estimated state | Three position and three orientation coordinates |
| Intended operation | Passive object motion under low positive cable tension. Cable-induced disturbance remains to be measured. |
| Simulation noise assumption | Cable-length standard deviation of 0.100 mm. The single-channel experiment will provide measured error data. |

## Start here

| Question | Project record |
|---|---|
| What has been verified, and what remains open? | [Current research state](CURRENT_STATE2.md) |
| How does the single-cable test lead to six-channel and balloon experiments? | [Research roadmap](08_Project_Management/Roadmap.md) |
| How will the Rev 09 rig be assembled, calibrated and tested? | [Prototype V1 build and validation plan](08_Project_Management/November/Prototype_V1_Build_and_Validation_Plan.md) |
| How were the attachment-refinement candidates evaluated? | [E2 research summary](06_Research_Log/2026-11/B5_4_E2_Phase_Research_Summary.md) |
| Which conventions govern modelling and research records? | [Research and collaboration rules](AGENTS2.md) |
| How are weekly research presentations prepared? | [Weekly presentation template](08_Project_Management/Weekly_Presentation_Template.md) |

## Repository structure

| Directory | Contents |
|---|---|
| [01_Learning](01_Learning/) | Foundational methods and learning notes |
| [02_Paper_Reading](02_Paper_Reading/) | Literature reviews and research evidence |
| [03_Simulation](03_Simulation/) | MATLAB models, evaluation scripts and simulation data |
| [04_Code_Exercises](04_Code_Exercises/) | Coding and mathematical exercises |
| [05_My_Research](05_My_Research/) | Technical research models and design studies |
| [06_Research_Log](06_Research_Log/) | Completed studies, numerical results and decisions |
| [07_Resources](07_Resources/) | Supporting research resources |
| [08_Project_Management](08_Project_Management/) | Roadmap, experimental plans and presentation materials |
