# Prototype V1 — Build and Validation Plan

**Version:** 1.2  
**Updated:** 2026-12-07  
**Selected six-cable geometry:** C4-1 with a 35 mm setback for Cable 2 on Rail 6  
**Backup geometry:** C12  
**Single-cable CAD:** `Cable_Winding_Rig_09.stp` (STEP AP214)  
**Current stage:** Single-cable CAD complete. Fabrication, assembly, calibration and displacement testing are pending. Six-cable mechanical layout can proceed in parallel.

## 1. Purpose of the first experiment

The six-cable model estimates rigid-body pose from cable lengths. The first bench experiment tests one input to that model: how closely does cable travel estimated from drum rotation agree with an independently measured displacement of the cable end?

Use Cable 2 of C4-1 as the design reference. The first test should establish three quantities before the channel is replicated: signed length error, repeatability and the difference between payout and take-up.

## 2. P0 — Geometry and design inputs

| Design input | Value or decision |
|---|---|
| Computational frame | 280 × 300 × 320 mm. Determine extrusion cut lengths from the physical assembly and effective cable exit locations. |
| Reference body | Nominal 550 mL sphere with radius 50.8266 mm. |
| Cable 2 installation | A2 moves from `[140, 150, -160]` to `[105, 150, -160]` mm on Rail 6. Use the paired B2 coordinates from the same 35 mm configuration. |
| Worst-core scaled minimum singular value | 0.590865 at core pose 17. |
| Minimum cable-to-cable centreline distance | 37.2546 mm between Cables 2 and 6 at core pose 172, evaluated across 189 core poses. |
| Prescribed path checks | 3,213/3,213 geometric checks passed for the selected geometry. Physical guide, connector and frame clearances still require verification. |
| Measurement-noise assumption | The simulation uses a cable-length standard deviation of 0.100 mm. Bench data will establish the actual channel error. |

Use the 35 mm dimension to locate the Cable 2 exit on the frame. Determine the required slider travel separately from the displacement range to be tested. Preserve the six anchor–attachment pairs when transferring the geometry to CAD.

C12 remains available if physical assembly or testing reveals a limitation in C4-1. The controlled comparison of anchor-only, attachment-only and joint refinement remains an open research study. Its scope and the earlier E2 results are recorded in [Current research state](../../CURRENT_STATE2.md).

## 3. P1 — Assemble the Rev 09 single-cable rig

| Module | Function | Assembly check |
|---|---|---|
| A — Motor, drum and encoder | Wind or pay out cable and measure drum rotation. | Verify that the drum is secured to the shaft, the cable termination holds and encoder readings follow actual rotation in both directions. |
| B — Cable guide | Establish the exit for the straight span leading to the slider. | Check guide alignment, cable seating and rubbing over the intended travel. |
| C — Lockable slider | Hold the cable end at independently measurable positions. | Check that the slider travels along the free cable span and that its position can be read after locking. |

Record the installed motor and encoder, drum dimensions, cable used, termination method, reference instrument and its resolution. Measure the usable slider travel after assembly. Record any printed part or mounting dimension that differs from Rev 09.

**P1 output:** An as-built photograph or annotated drawing, a component list and one recorded move showing both a slider displacement and a corresponding encoder angle change.

## 4. P2 — Calibrate and test cable-length measurement

### 4.1 Record one move

1. Lock the slider at its starting position. Record reference position `x1` and cumulative encoder angle `theta1`.
2. Move the slider along the taut cable span. Lock it at the end position and record `x2` and `theta2`.
3. Use payout as the positive direction for both readings. Preserve cumulative angle across complete drum revolutions.
4. Record the direction, winding condition and any observed slack, slip or rubbing.

| Quantity | Calculation | Unit |
|---|---|---|
| Reference displacement | `dx = x2 - x1` | mm |
| Drum rotation | `dtheta = theta2 - theta1` | degrees |
| Estimated cable travel | `dL = k * dtheta` | mm |
| Signed length error | `e = dL - dx` | mm |

Estimate the scale factor `k` in mm/degree using dedicated calibration moves. Keep that value fixed when evaluating separate test moves. The reference displacement must come from the slider measurement independently of motor commands and encoder readings.

### 4.2 Run the test series

| Test | Procedure | Output |
|---|---|---|
| Displacement accuracy | Test several displacements within the measured usable travel. | Signed error for each move, mean signed error and maximum absolute error over the tested range. |
| Repeatability | Repeat the same move in the same direction under the same winding conditions. | Number of repeats, mean error and standard deviation for each condition. |
| Direction reversal | Compare payout and take-up between the same two locked positions. | Compare `abs(dL) - abs(dx)` by direction so that the reversal of sign does not obscure a difference in travel magnitude. |
| Take-up and disturbance | Record slack and the conditions needed for reliable take-up. When a low-range force reference is available, measure balloon-side tension at representative guide angles and speeds. | A documented take-up range and measured tension under the tested conditions. |

Use one row per move in the trial record:

`trial ID, calibration/test, direction, x1_mm, x2_mm, theta1_deg, theta2_deg, k_mm_per_deg, dx_mm, dL_mm, error_mm, observations`

Retain failed moves and their observations. If an error changes with winding position or direction, record that dependence before choosing a calibration or mechanical change.

### 4.3 Connect the result to C4-1

Apply the measured Cable 2 errors first to the Cable 2 input of the C4-1 pose estimator. Report predicted position error in millimetres and orientation error in degrees. Label these as model predictions. Six-channel pose accuracy will be measured at P5.

## 5. P3 — Develop the six-cable mechanical design

**Work that can start during P1–P2**

- Place the six labelled effective exit points and six paired body attachments in the assembly model.
- Route each cable from drum to guide to body. Dimension each bracket mounting point and the corresponding effective exit separately.
- Check the 35 mm Cable 2 setback against the actual extrusion, corner fittings and fastener access.
- Inspect all 15 cable pairs with physical cable diameters and component envelopes. Give particular attention to Cables 2 and 6 around core pose 172.
- Derive travel and guide-angle requirements separately for each channel. Record which parts can be shared and which mounts need different geometry.

**Decision before replicating six modules:** Review the measured single-channel error, reversal behaviour and take-up conditions against the intended position and orientation accuracy. Record which drum, guide, encoder interface and mounting dimensions are ready to replicate. Repeat affected geometry and sensing checks if an installed exit moves.

**P3 output:** Six-channel assembly CAD, cable-to-channel mapping, preliminary bill of materials and a record of the evidence supporting component replication.

## 6. P4–P6 — Validate the complete system

| Stage | Main work | Evidence |
|---|---|---|
| P4 — Assemble and calibrate six channels | Measure installed exits and attachments, calibrate length offsets and synchronise the six measurements with the independent reference. | As-built geometry, channel calibration records and an initial test region. |
| P5 — Validate rigid-body pose | Use held-out poses and trajectories. Select evaluation targets before testing and record all attempted trials. | Position and orientation error, repeatability, 95th-percentile error, failed estimates and the experimentally supported operating region. |
| P6 — Test the inflated balloon | Track surface markers and attachment motion under documented inflation and tension conditions. | Evidence of extra measurement error and motion disturbance during deformation. |

## 7. Immediate next action and records

Fabricate and assemble one Rev 09 channel. Identify the slider displacement reference and record its resolution. The first bench milestone is a paired set of before-and-after readings from the slider and encoder. Six-cable CAD layout can proceed while those measurements are collected.

- [Current research state](../../CURRENT_STATE2.md)
- [Research roadmap](../Roadmap.md)
- [E2 research summary](../../06_Research_Log/2026-11/B5_4_E2_Phase_Research_Summary.md)
- [MATLAB simulations](../../03_Simulation/MATLAB/)
- [Research logs](../../06_Research_Log/)
