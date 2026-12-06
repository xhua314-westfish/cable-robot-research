# Current Research State — Six-Cable Passive Balloon Sensing

**Last reviewed:** 2026-12-07  
**Selected geometry for prototype design:** C4-1 with a 35 mm setback on Rail 6 for Cable 2.  
**Backup geometry:** C12.  
**Current experimental stage:** Single-cable bench CAD design complete. Assembly, calibration and displacement testing are pending. Detailed mechanical design of the six-cable rig is the next design task.

## 1. Research question

How accurately can changes in six cable lengths recover the position and orientation of a passively moving balloon?

The current model treats the balloon as a rigid body with six fixed surface attachments. The immediate experimental question is narrower: when the end of one cable moves by a known distance, how accurately does drum rotation reproduce that displacement?

## 2. How the six-cable geometry was selected

| Stage | Method and result |
|---|---|
| Define candidate locations | Restrict frame anchors to the 12 edges of a 280 × 300 × 320 mm frame. Sample five positions per rail. Generate 100 candidate attachment points on the spherical balloon model using Fibonacci sampling. |
| Generate layouts and pairings | Form 18 anchor layouts from three families. For each layout, generate five sets of six distinct attachments and evaluate all 720 one-to-one pairings per set. |
| Screen at the reference pose | Of 64,800 trials, 670 passed the cable–sphere check. All 670 also passed the cable-pair contact and Jacobian rank checks. Retain the pairing with the largest scaled minimum singular value for each anchor layout. |
| Evaluate motion and refine candidates | Evaluate the 18 retained configurations across 189 core poses. Subsequent E1a/E1b work refined anchor choices; E2 refined spherical attachment locations for selected candidates. |
| Select the prototype branch | Four refined candidates passed nominal geometry checks at all 539 development poses. C4-1 and C12 also passed all 24 prescribed one-at-a-time attachment perturbations. C4-1 provided the larger minimum cable-to-cable centreline distance and was selected for prototype design. C12 remains the backup. |

## 3. Selected C4-1 geometry and verified results

The C4-1 E2 parent placed the Cable 2 exit near a frame corner. In the selected design, A2 moves 35 mm inward along Rail 6, from `[140, 150, -160]` to `[105, 150, -160]` mm. The corresponding surface attachment B2 was also adjusted. The 35 mm setback provides more mounting room than the 20 mm option, with a difference of approximately 0.000004 in worst-core scaled minimum singular value.

| Geometry and evaluation set | Metric | Result |
|---|---|---:|
| C4-1 E2 parent, 539 development poses | Minimum cable-to-cable centreline distance | 39.0163 mm |
| C12 E2 backup, 539 development poses | Minimum cable-to-cable centreline distance | 13.5666 mm |
| Selected C4-1, 35 mm setback, 189 core poses | Worst-core scaled minimum singular value | 0.590865 at pose 17 |
| Selected C4-1, 35 mm setback, 189 core poses | Minimum cable-to-cable centreline distance | 37.2546 mm at pose 172, Cables 2 and 6 |
| Selected C4-1, 35 mm setback, prescribed paths | Paths passing the reported geometric checks | 3,213 / 3,213 |

The path set comprises 378 translation paths, 567 rotation paths and 2,268 mixed paths. Centreline distances describe ideal straight cable segments. Installed clearance also depends on cable diameter, guide and connector dimensions, and mounting tolerances.

The 539 poses were used during development and repair. Independent pose measurements will be needed to establish prototype accuracy.

## 4. Single-cable bench design

**Current CAD reference:** `Cable_Winding_Rig_09.stp` (STEP AP214).  
**First test channel:** Cable 2 of the selected C4-1 geometry.

| Module | Role in the measurement |
|---|---|
| A — Motor, drum and encoder | Wind or pay out the cable and measure drum rotation. |
| B — Cable guide | Define the cable exit point and the start of the straight measurement span. |
| C — Lockable slider | Hold the cable end at two independently measured positions. |

For each move, record the slider positions `x1`, `x2` and the corresponding drum angles `θ1`, `θ2`. Keep the span taut and align slider travel with the cable. Define payout as positive.

- Reference displacement: `Δx = x2 − x1`
- Encoder-estimated cable travel: `ΔL = k × (θ2 − θ1)`
- Signed measurement error: `e = ΔL − Δx`

Calibrate `k` on a separate set of moves. Use cumulative angle for travel spanning more than one drum revolution. The 0.100 mm cable-length standard deviation used in simulation remains an assumption pending bench measurements.

## 5. Immediate next steps

1. **Build the single-cable rig.** Fabricate and assemble the Rev 09 components. Check drum retention, encoder coupling, guide alignment and slider locking.
2. **Measure single-channel performance.** Calibrate the angle-to-travel factor, then use independent test moves to measure signed error, repeatability and payout/take-up differences.
3. **Start six-cable mechanical design.** Use the selected C4-1 exit and attachment coordinates as design inputs. Check physical guide locations, mounting access, connector envelopes and routing for all six channels.
4. **Connect the bench result to the model.** Apply measured Cable 2 errors to the C4-1 pose estimator. Report predicted position error in millimetres and orientation error in degrees.
5. **Validate the assembled system.** Compare six-channel rigid-body pose estimates against an independent reference before investigating deformation of an inflated balloon.

## 6. Open research items

- Agree on target position and orientation accuracy, then determine the allowable cable-length error for C4-1.
- Establish the usable workspace with installed hardware and evaluate how cable tension disturbs the passive target.
- The selected Cable 2 redesign includes changes to both A2 and B2. A controlled comparison of baseline, anchor-only, attachment-only and jointly optimised variants remains open. Full E4 optimisation across rail assignments and pairings remains paused.

## Project records

- [Research and collaboration rules](AGENTS2.md)
- [Project roadmap](08_Project_Management/Roadmap.md)
- [Prototype V1 build and validation plan](08_Project_Management/November/Prototype_V1_Build_and_Validation_Plan.md)
- [E2 attachment optimisation research summary](06_Research_Log/2026-11/B5_4_E2_Phase_Research_Summary.md)
- [Archived optimisation plan and E4 scope](08_Project_Management/November/B5_3_B5_6_Active_Research_Plan_Six_Cable_Sensing.md)
