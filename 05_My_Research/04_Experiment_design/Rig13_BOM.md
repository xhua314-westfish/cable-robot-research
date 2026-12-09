# Cable Winding Rig 13 — Bill of Materials

Quantity per single-cable rig. Fastener lengths are measured under the head. Counts follow the Rig 13 assembly, with the four sensor screws revised to M3 × 10 and one M5 × 12 carriage lock added to the planned build. The CAD file has not been revised. No spares are included.

## Purchased fasteners — consolidated quantities

| Item | Size | Qty | Allocation |
|---|---|---:|---|
| Socket head cap screw | M5 × 10 | 38 | Frame 32, A_Motor 2, B_Guide 2, C_Slider 2 |
| Socket head cap screw | M5 × 20 | 1 | B_Guide, wheel axle |
| Socket head cap screw | M5 × 12 | 1 | C_Slider, proposed friction lock; check available travel before use |
| Socket head cap screw | M3 × 8 | 4 | A_Motor |
| Socket head cap screw | M3 × 5 | 4 | A_Motor |
| Socket head cap screw | M3 × 10 | 4 | C_Slider, two fixed-end and two load-end sensor screws; check engagement and end clearance |
| T-slot nut | M5, to suit the actual 20-series extrusion slot | 38 | Frame 32, A_Motor 2, B_Guide 2, C_Slider 2; frame and module nuts have different modeled bodies |
| Flat washer | M5 | 6 | A_Motor 2, B_Guide 2, C_Slider 2 |

Total screws: 52. Bearing spacers and the retaining disc are listed separately below.

## Frame and module parts

| Module | Item | Size or identification | Qty |
|---|---|---|---:|
| Frame | Aluminium T-slot extrusion | 20 × 20; 320 mm nominal | 5 |
| Frame | Aluminium T-slot extrusion | 20 × 20; 390 mm nominal | 4 |
| Frame | Aluminium T-slot extrusion | 20 × 20; 480 mm nominal | 4 |
| Frame | Right-angle corner bracket | For 20 × 20 extrusion | 16 |
| A_Motor | Stepper motor | Four-wire motor | 1 |
| A_Motor | Motor mounting bracket | Bracket | 1 |
| A_Motor | Winding drum | Pulley | 1 |
| A_Motor | Encoder mounting frame | Sensor_frame | 1 |
| A_Motor | Magnetic encoder PCB assembly | PCB and AS5600 chip modeled separately; count once as a populated board | 1 |
| A_Motor | Encoder magnet | Magnet | 1 |
| B_Guide | Guide wheel base | Wheel_base_M5 | 1 |
| B_Guide | Grooved guide wheel | Grooved_wheel | 1 |
| B_Guide | Ball bearing | 688 type, 8 × 16 × 5 mm | 1 |
| B_Guide | Metal sleeve | OD 7.98, ID 5.20, length 9.00 mm | 1 |
| B_Guide | Lower spacer | OD 9.40, ID 8.10, thickness 2.50 mm | 1 |
| B_Guide | Upper spacer | OD 9.40, ID 8.10, thickness 1.70 mm | 1 |
| B_Guide | Retaining disc | OD 18, ID 5.50, thickness 1.00 mm | 1 |
| C_Slider | Fixed dovetail plate with scale | Fixed_dovetail_1mm_scale | 1 |
| C_Slider | Load-cell carriage | M5 × 0.8 locking thread | 1 |
| C_Slider | Miniature load cell | TAL221, 100 g, including gauge coating | 1 |
| C_Slider | Cable attachment eye | Centre_eye_print_2xM3x0p5 | 1 |
| Cable | Braided PE line | One continuous length; cut to suit routing and termination | 1 |
| Assembly root | Cable guide plate | Cable_guide_plate_datum; confirm whether needed as a physical part | 1 modeled |

Extrusion lengths are from the source STEP profiles, including the transverse member in the 320 mm group. Confirm actual end-to-end lengths in Rig 13 before cutting stock. The assembly tree contains empty transverse-beam joint components; no fasteners have been added to the count for those empty entries. Confirm how both ends of the crossmember will be fixed before ordering. Controller, driver, wiring, power supply and test instruments are outside the modeled assembly.
