# C4-1 Geometry Selection and Rev 09 Single-Cable Bench Design

**Date:** 2026-12-07  
**Decision:** Use C4-1 with a 35 mm setback on Rail 6 as the nominal geometry for the first six-cable prototype. Retain C12 as the backup.  
**Experimental status:** Single-cable bench CAD complete. Assembly, calibration and displacement measurements are pending.

## 1. Why C4-1 was taken forward

At the E2 stage, both C4-1 and C12 passed the nominal geometry checks at all 539 development poses. Both also passed all 24 prescribed one-at-a-time attachment perturbations. The minimum cable-to-cable centreline distance was 39.0163 mm for C4-1 and 13.5666 mm for C12.

C4-1 therefore provided approximately 25.45 mm more minimum separation under the same evaluation conditions. Its main installation issue was local: the exit for Cable 2 lay at the end of Rail 6, where the guide and frame corner hardware require mounting space.

## 2. What changed on Cable 2

| Design item | E2 parent | Selected prototype geometry |
|---|---|---|
| Frame exit A2, frame coordinates | `[140, 150, -160]` mm | `[105, 150, -160]` mm |
| Distance moved along Rail 6 | — | 35 mm inward in the negative X direction |
| Balloon attachment B2, body coordinates | Approximately `[-2.00, 34.90, -36.90]` mm | Approximately `[-4.02, 38.22, -33.26]` mm |

The 35 mm dimension locates the cable exit relative to the original corner. It is a mounting dimension. The required cable travel is determined separately from the intended motion.

The 35 mm option provided more mounting room than the 20 mm option. Their worst-core scaled minimum singular values differed by approximately 0.000004. The selected model includes both the A2 and B2 changes, so the E2-to-prototype comparison does not isolate the effect of moving A2 alone.

## 3. Numerical results and their scope

| Geometry version | Evaluation set | Result |
|---|---|---|
| C4-1 E2 parent | 539 development poses | Minimum cable-to-cable centreline distance: **39.0163 mm** |
| C4-1 with 35 mm setback | 189 core poses | Worst-core scaled minimum singular value: **0.590865**, at pose 17 |
| C4-1 with 35 mm setback | 189 core poses, all 15 cable pairs | Minimum cable-to-cable centreline distance: **37.2546 mm**, between Cables 2 and 6 at pose 172 |
| C4-1 with 35 mm setback | 378 translation, 567 rotation and 2,268 mixed paths | **3,213 / 3,213** prescribed paths passed the reported geometric checks |

For the selected 35 mm version, use **0.5909** and **37.25 mm** when reporting the two core-pose metrics in presentations. The reference-pose drawing shows the cable routing; the two worst-case values occur at different poses.

The 39.0163 mm and 37.2546 mm results refer to different geometry versions and different evaluation sets. To quantify the effect of the redesign itself, evaluate both versions on identical poses. All distances above are between ideal cable centrelines. Physical clearance also depends on cable diameter, guides, connectors and mounting tolerances.

## 4. Single-cable bench design at this milestone

**CAD revision:** Rev 09  
**STEP export name:** `Cable_Winding_Rig_09.stp`  
**Uploaded copy:** `Cable_Winding_Rig_09(1).stp`  
**Design reference:** Cable 2 of the selected C4-1 geometry

| Module | Role in the experiment |
|---|---|
| A — Motor, drum and encoder interface | Wind or pay out cable and record drum rotation. |
| B — Cable guide | Establish the exit point for the straight cable span leading to the slider. |
| C — Lockable slider | Hold the cable end at two positions whose displacement can be measured independently. |

The completed deliverable is the CAD assembly. The next evidence needed is a paired measurement from the physical rig: how far the slider moved and how far the encoder indicates the cable travelled during the same move.

## 5. First measurement to record

With the cable taut and the slider moving along the straight span:

1. Lock the slider at the start and record its position `x1` and the cumulative drum angle `theta1`.
2. Move and lock the slider at the end. Record `x2` and `theta2`.
3. Calculate reference displacement as `x2 - x1`.
4. Use a separately calibrated factor `k` to estimate cable travel as `k * (theta2 - theta1)`.
5. Record signed error as estimated cable travel minus reference displacement. Use payout as the positive direction.

The first series will measure displacement error, same-direction repeatability and payout/take-up differences. The 0.100 mm cable-length standard deviation remains a simulation assumption. Once measured Cable 2 errors are available, apply them to that channel in the C4-1 model and report the predicted position and orientation errors.

## Related records

- [Current research state](../../CURRENT_STATE2.md)
- [Research roadmap](../../08_Project_Management/Roadmap.md)
- [Prototype V1 build and validation plan](../../08_Project_Management/November/Prototype_V1_Build_and_Validation_Plan.md)
- [E2 attachment optimisation summary](../2026-11/B5_4_E2_Phase_Research_Summary.md)
