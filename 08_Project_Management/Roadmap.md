# Research Roadmap — Cable-Based Sensing of a Passive Balloon

**Revised:** 2026-12-07  
**Current milestone:** Build and calibrate the Rev 09 single-cable test rig. In parallel, develop the six-cable mechanical layout using the selected C4-1 geometry.  
**Primary configuration:** C4-1 with a 35 mm setback for Cable 2 on Rail 6.  
**Backup configuration:** C12.

## 1. Research goal

Estimate the position and orientation of a passively moving balloon-like object from changes in cable length in a stomach-inspired test environment.

The experimental programme starts with one measurement channel, progresses to a six-cable rigid reference body and then introduces an inflated balloon. This sequence allows cable-length measurement error, rigid-body pose error and deformation-related effects to be investigated separately.

## 2. P0 — Geometry selection and single-cable design

| Stage | Completed work | Result used in the next stage |
|---|---|---|
| Phase 0 and Phase A | Defined the sensing objective and reproduced selected literature methods. | Established the application and modelling assumptions. |
| B1–B5.3 | Built the cable-length model and scaled Jacobian. Evaluated frame-edge anchors, spherical attachments and cable pairings. | Retained 18 layouts after reference-pose screening and compared them across 189 core poses. |
| B5.4 E1–E3 | Refined anchor and attachment locations and evaluated sensing, cable interference and installation constraints. | Selected C4-1 for prototype design and retained C12 as the backup. |
| Cable 2 installation refinement | Moved the C4-1 Cable 2 exit 35 mm inward along Rail 6 and adjusted its balloon attachment. | Established the nominal geometry for six-cable mechanical design. |
| Single-cable bench design | Completed the Rev 09 CAD assembly with a motor and drum, encoder interface, cable guide and lockable slider. | Established the design for fabrication and the method for measuring cable-travel error. |

The selected 35 mm geometry has a worst-core scaled minimum singular value of **0.590865** and a minimum cable-to-cable centreline distance of **37.2546 mm** across the 189 core poses. It passed the reported geometric checks on **3,213 prescribed paths**. These results describe the modelled geometry. The installed rig will require measured exit coordinates, hardware-clearance checks and an experimentally supported operating region.

The current single-cable CAD export is `Cable_Winding_Rig_09.stp`. Detailed configuration results and their evaluation sets are recorded in [Current research state](../CURRENT_STATE2.md).

## 3. P1–P3 — From one measurement channel to six-channel design

| Stage | Next work | Evidence needed for the next decision |
|---|---|---|
| P1 — Build the single-cable rig | Fabricate and assemble Rev 09. Check drum retention, encoder coupling, cable routing and slider locking. Establish an independent reference for slider displacement. | A repeatable start position and a usable travel range over which slider displacement and drum angle can both be recorded. |
| P2 — Characterise cable-length measurement | Calibrate the drum-angle-to-travel factor. On separate test moves, compare estimated cable travel with known slider displacements. Repeat at several distances in both payout and take-up. | Measured bias, repeatability and direction-dependent error. Apply the measured Cable 2 error to the C4-1 model to predict its effect on position and orientation estimates. |
| P3 — Design the six-cable mechanical assembly | Begin frame, guide and module placement using the selected C4-1 coordinates. Check access, guide angles, required travel and routing for all six channels. Incorporate P2 results before freezing the repeated module design. | An assembly layout with six labelled cable paths, identifiable exit and attachment points, and documented dimensions for the parts to fabricate or replicate. |

**Work that can start now:** P1 fabrication and the P3 frame and routing layout can proceed in parallel.

**Decision before replicating six modules:** Agree on target position and orientation accuracy. Use the C4-1 model to derive a cable-length error target and compare it with the P2 measurements. Assess reliable take-up, slack and balloon-side tension before choosing operating settings for passive-object experiments.

## 4. P4–P6 — Validate the assembled sensing system

| Stage | Experimental work | Research output |
|---|---|---|
| P4 — Assemble and calibrate six channels | Label cables 1–6, measure installed exit and attachment coordinates, calibrate length offsets and synchronise encoder readings. Recheck interference using installed geometry and component dimensions. | An as-built model, calibration record and initial test region. |
| P5 — Validate rigid-body pose estimates | Move a rigid reference body through known positions, orientations and trajectories. Compare estimated pose against an independent reference using evaluation data separate from calibration data. | Position error in millimetres, orientation error in degrees, repeatability and the experimentally supported operating region. |
| P6 — Introduce the inflated balloon | Track balloon motion and attachment movement under documented inflation and cable-tension conditions. | Evidence of how deformation, attachment slip and cable loading affect pose estimates and disturb the object. |

## 5. Open design studies and longer-term work

- **Installed workspace:** Map the connected operating region using measured hardware dimensions. Recheck limiting poses, cable pairs and guide or connector interference. Use independent poses or paths for validation.
- **Joint anchor–attachment optimisation:** The selected Cable 2 redesign changed both A2 and B2. A controlled comparison of baseline, anchor-only, attachment-only and jointly optimised variants remains open. Preserve rail assignments and pairing when comparing these variants. Full E4 optimisation remains paused.
- **C12 backup:** Retain C12 for comparison if the installed C4-1 geometry exposes a mounting, routing or sensing limitation.
- **B6–B9:** Use measured six-cable performance to guide hardware refinement, deformation studies and later comparisons with seven- and eight-cable configurations.

## 6. Project records

- [Current research state](../CURRENT_STATE2.md)
- [Prototype V1 build and validation plan](November/Prototype_V1_Build_and_Validation_Plan.md)
- [E2 attachment optimisation summary](../06_Research_Log/2026-11/B5_4_E2_Phase_Research_Summary.md)
- [MATLAB simulations](../03_Simulation/MATLAB/)
- [Research logs](../06_Research_Log/)
