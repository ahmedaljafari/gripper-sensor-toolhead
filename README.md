# Gripper Smart Sensor & Toolhead Board — rev B (KiCad 10.0)

A 45 × 35 mm, 4-layer board for a robot gripper toolhead. It combines a load-cell amplifier, a time-of-flight distance sensor, an IMU, limit-switch inputs and a CAN interface, powered from 24 V.

![3D view of the board](docs/gripper_sensor_toolhead_3d_iso.png)

> **Status: design only.** ERC and DRC are clean, but the board has not been fabricated or tested yet, and load-cell noise has not been measured. Review the design before you order boards.

| Top | Bottom |
|---|---|
| ![Top view](docs/gripper_sensor_toolhead_3d_top.png) | ![Bottom view](docs/gripper_sensor_toolhead_3d_bottom.png) |

[Schematic (PDF)](docs/gripper_sensor_toolhead_schematic.pdf) · [All images](docs/png/) · [Fabrication files](fab/)

Native KiCad 10.0 project (file format 20260101) with a schematic, a PCB and fabrication outputs.

| File | Content |
|---|---|
| `gripper_sensor_toolhead.kicad_pro` | Project. Net classes, design rules, and `.kicad_dru` custom rules |
| `gripper_sensor_toolhead.kicad_sch` | One A3 landscape sheet in 4 columns, with explicit orthogonal wires |
| `gripper_sensor_toolhead.kicad_pcb` | 45 × 35 mm, 4-layer board |
| `Gripper.kicad_sym` + `sym-lib-table` | Project symbols that the KiCad 10 stock libraries lack: MP1584EN, NAU7802, BMI270 |
| `3d/` | Envelope STEP bodies for J1 and U6 |
| `fab/` | Gerbers (zip), Excellon drill, pick-and-place CSV, BOM CSV, STEP 3D model |
| `docs/png/` | PNG images: schematic, every board layer, assembly drawings and 14 3D views |
| `docs/` | Schematic PDF, PCB layer PDF, 3D renders (top, iso, bottom), ERC and DRC reports |

## Schematic

- **Layout.** Single A3 landscape sheet. Four dashed columns, left to right:
  1. Power input & protection
  2. Power regulation
  3. MCU
  4. Sensors & interfaces
- **Signal wiring.** Every signal connection is a drawn, orthogonal wire. No floating net labels or global labels replace a wire.
  - Net labels appear only on top of an existing wire, to name the net for the PCB.
  - Every T-connection has a junction dot.
- **Power rails.** The power rails are also wired. GND runs as a bus along the bottom of the sheet.
  - One power-port symbol per rail names the net: GND, +3V3, +5V, +24V_PROT.
  - PWR_FLAGs sit on the GND, +24V_PROT and +5V rails.
- **I²C.** Two continuous vertical trunk wires, SCL and SDA, with 4.7 kΩ pull-ups (R10, R11) to +3V3.
  - Horizontal wire taps go to the MCU (PB6/PB7), U5 NAU7802, U6 VL53L0X and U7 BMI270.
- **CAN.**
  - CAN_H and CAN_L run as direct horizontal wires from J1 across the top of the sheet to U4 and the R9/JP1 terminator.
  - CAN_TX and CAN_RX run from U4 to the MCU (PB9/PB8).
- **Checks.** ERC: 0 errors, 0 warnings. The exported netlist matches the design table net for net.

## Circuit summary

| Block | Parts | Notes |
|---|---|---|
| Input | J1 Molex Micro-Fit 3.0 43045-0812 (2×4) | Row A: 1 CAN_H, 2 CAN_L, 3 +24V, 4 +24V. Row B: 5 CAN_GND, 6 spare, 7 GND, 8 GND |
| Protection | F1 1.5 A hold PTC (1812L150/33DR), D2 SMBJ28A TVS, D1 SS34 series diode | Order: PTC, then TVS clamp, then reverse-polarity diode, giving +24V_PROT |
| Buck converter | U1 MP1584EN, L1 10 µH SRN4018, D3 SS24 | 24 V in, 5 V out. FB divider 52.3 k / 10 k gives 4.98 V. R2 100 k sets FREQ to about 1 MHz. R3 100 k + C4 150 pF compensate COMP |
| LDO | U2 AMS1117-3.3 | 5 V in, 3.3 V out. 10 µF input and 22 µF output capacitors |
| MCU | U3 **STM32F413CHU6** (UFQFPN-48) | 8 MHz HSE crystal (Y1). BOOT0 10 k pull-down. NRST 100 nF |
| Debug | J4 SWD, 1.27 mm 1×4 | Pins: 3V3, SWDIO (PA13), SWCLK (PA14), GND |
| Status LEDs | LED1 green STATUS on PB0, LED2 red FAULT on PB1 | 1 k series resistors |
| CAN | U4 TJA1051T/3 | VCC = 5 V, VIO = 3.3 V. S tied low (normal mode). R9 120 Ω terminator, enabled by solder jumper JP1 |
| Load cell | U5 NAU7802 (I²C 0x2A, DRDY on PA3), J3 JST-GH 4-pin (E+, S+, S−, E−) | Internal LDO powers the bridge (AVDD = REFP). 47 Ω + 100 nF input RC filter. 330 pF PGA filter capacitor on VIN2 |
| Time-of-flight | U6 VL53L0X (I²C 0x29) | XSHUT on PA6, GPIO1 (interrupt) on PB15, both with 10 k pull-ups. Sits at the front edge |
| IMU | U7 BMI270 (I²C 0x68) | CSB tied high for I²C. SDO low. INT1 on PA4 |
| Limit switches | J2 JST-GH 4-pin (3V3, LIM1, LIM2, GND) | 10 k pull-ups at the connector. 1 k series resistor and 100 nF to the MCU (PB12/PB13) |

### Departures from the brief

- **MCU: STM32F413CHU6 instead of STM32F401CCU6.** The F401 has no CAN controller, so it could not drive the TJA1051.
  - The F413CHU6 comes in the same UFQFPN-48 package. Its power, reset, boot and HSE pins sit on the same pin numbers.
  - It adds bxCAN. CAN1 is on PB8 (RX) and PB9 (TX). Check the alternate-function number in the STM32F413 datasheet when writing firmware.
- **Load-cell ADC: NAU7802 chosen of "NAU7802/HX711".** The HX711 has no I²C, and the brief asks for I²C taps to U5.
- **Part status.** The MP1584EN is marked *not recommended for new designs* by MPS. It is used here because the brief names it.

### Known limit: input surges

The TVS does not fully protect the buck converter. D2 (SMBJ28A) starts to conduct at 31.1 V or more and clamps at up to 45.4 V at its rated pulse current, while U1 (MP1584EN) has an absolute maximum input of 30 V (28 V recommended). A surge on the 24 V line can therefore damage U1 before D2 limits it. Until this is changed, use a clean 24 V supply without motors or relays on the same line. For a revision, use a buck converter rated above the clamping voltage.

## PCB

- **Outline.** 45 × 35 mm rounded rectangle with 3 mm corner radius.
- **Mounting holes.** 4 × M3 plated holes with via rings (`MountingHole_3.2mm_M3_Pad_Via`), tied to GND, 3.5 mm in from each corner.
- **Stack-up** (4 layers, 1.6 mm FR-4):

  | Layer | Use |
  |---|---|
  | F.Cu | Components, signals, GND pour |
  | In1.Cu | Solid GND plane |
  | In2.Cu | Power pours: +3V3 everywhere, plus a +24V_PROT island (input and buck input) and a +5V island (buck output). A few signal traces that could not fit on F.Cu/B.Cu also run here; the pours fill around them |
  | B.Cu | Secondary routing, test points TP1–TP4, GND pour |

- **Net classes:**

  | Class | Settings | Nets |
  |---|---|---|
  | Default | 0.20 mm track, 0.20 mm clearance, 0.60/0.30 mm via | All other nets |
  | Power_24V | 0.50 mm track, 0.25 mm clearance, 0.35 mm minimum width (`.kicad_dru` rule) | VIN_RAW, VIN_F, +24V_PROT |
  | Power | 0.40 mm track | +5V, BUCK_SW, NAU_AVDD |
  | CAN_Diff | 0.25 mm width, 0.20 mm gap (differential-pair settings) | CAN_H, CAN_L. The autorouter routed the two nets as separate tracks, so they are not length-matched or tightly coupled. At 1 Mbit/s over this short run that is acceptable; re-route them with KiCad's differential-pair router if you want them coupled |

- **Placement.**
  - The buck converter (U1, L1, D3) sits in the top-right corner. The load-cell amplifier (U5, J3) sits in the opposite, bottom-left corner.
  - J1 is on the rear edge.
  - U6 VL53L0X is centred on the front edge. A rule area (`TOF_WINDOW`) over the package centre between the two pad rows forbids vias and copper pour. One short GND track that ties the sensor's own GND pads crosses it; under the opaque LGA package this has no optical effect. No silkscreen is placed there.
  - 100 nF decoupling capacitors sit next to every STM32 VDD, VDDA and VBAT pin.
- **GND stitching.** A ring of GND vias runs around the board perimeter, and more stitching vias fill free interior space.

## Regenerating

The schematic and the board were generated by scripts and then checked with `kicad-cli` and the KiCad MCP:

- `kicad-cli sch erc` and `kicad-cli pcb drc --schematic-parity`
- MCP checks: `run_erc`, `run_drc`, `sch_visual_qa`, `pcb_visual_qa`, `validate_footprints_vs_schematic`, `project_quality_gate`

You can open and edit every file normally in KiCad 10. After hand edits, re-run DRC with zone refill.

## Verification results (final board)

| Check | Result |
|---|---|
| `kicad-cli sch erc` (all severities) | 0 errors, 0 warnings |
| `kicad-cli pcb drc --schematic-parity` (all severities, zones refilled) | 0 violations, 0 unconnected pads, 0 parity issues |
| 100 nF within 2 mm of every supply pin (copper-edge distance) | PASS on all 14 supply pins checked |
| MCP `run_erc` / `run_drc` | PASS / PASS (0 violations, 0 unconnected, 0 courtyard issues) |
| MCP `sch_visual_qa` | PASS |
| MCP `validate_footprints_vs_schematic` | PASS (84 of 84 references) |
| MCP `project_quality_gate` | Schematic, PCB, PCB transfer (267/267 pad nets), DFM (JLCPCB standard) and footprint parity gates PASS |

The overall `project_quality_gate` verdict is FAIL. Each FAIL comes from a heuristic, and each was reviewed:

- **Fiducials have no net.** FID1–FID3 are optical fiducials and are never connected.
- **Footprint "overlaps".** TP1–TP4 are bottom-side test points that sit under top-side parts. The J3/R13 overlap is a body bounding-box estimate. KiCad's courtyard DRC passes.
- **"Connector JP1 is far from the edge".** JP1 is the CAN termination solder jumper, not a connector.
- **Decoupling distance.** The gate measures from footprint centres. The pad-level check above passes.
- **J3 overhang.** The JST-GH body overhangs the front edge by 0.12 mm, which is intended for an edge connector.

`pcb_visual_qa` warns that some parts reach outside the outline. Checking each flagged part's courtyard shows they are all inside the board, except the J3 overhang noted above.

### Notes

- **3D models.** KiCad 10's library has no models for some of these footprints, so they are substituted:
  - U3 QFN-48 and U1 SOIC-8-EP use the library model with the same body and a slightly different exposed-pad size. The pad is hidden under the body.
  - F1 uses the 1812 resistor body, which is the same 4.5 x 3.2 mm case.
  - J1 (Micro-Fit 43045-0812) and U6 (VL53L0X) use simple envelope boxes in `3d/`, referenced through `${KIPRJMOD}`. The J1 box is approximately 15.9 x 9.6 x 9.4 mm. Replace it with Molex's own STEP before you do enclosure fit checks.
  - Mounting holes, test points, fiducials and JP1 are flat copper features and need no models.
- Some silkscreen reference designators were hidden where there was no room. Every reference still appears on the F.Fab / B.Fab layers and in the assembly CPL.
- A few signal traces run on In2 between the power pours, because the board is too dense to route everything on the outer layers. The In2 pours for +3V3, +5V and +24V_PROT stay continuous around them.

## License

Copyright (c) 2026 Ahmed Osama Mohamed Ibrahim.

This project is licensed under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (`CERN-OHL-P-2.0`). You may use, modify, make and sell it if you keep the copyright and licence notices. It comes with no warranty.
