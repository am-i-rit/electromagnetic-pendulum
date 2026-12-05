CAD files for my pendulum (hopefully)

## High-level structure

![Side and plan view of the structure](structure.svg)

The side view is what the camera sees, looking at the coil-side (x = 80) edge of the board. The plan view uses the PCB's coordinates.

### Parts

| Part | What it does | Key numbers |
|---|---|---|
| **Frame** (1 print, lying flat) | Upside-down L: an upright beyond the board's top edge, a beam over to the pivot, and a foot under the board that carries the coil. One part sets the pivot-to-coil distance, and with it the magnet-to-coil gap. | About 245 mm tall, about 22–24 mm thick. Upright at y ≈ −60 to −47, frame centred on x = 60.5 |
| **Pivot** | Two opposed M3 cone-point set screws in a fork on the frame, seated in printed conical dimples in the pendulum hub | 0.5 mm of sideways (x) adjustment per turn |
| **Pendulum** (1 print) | Hub, arm and bob in one part, with the magnet embedded using a pause during the print (N facing down) | 12 mm thick. 200 mm from pivot to magnet. About 63 g. T ≈ 0.80 s |
| **Bob underside** | An arc centred on the pivot, so nothing dips below the magnet face mid-swing | Bob about 45 mm wide |
| **Coil** | 3873, face up. It sits on the frame foot and comes up through the PCB cutout. | Coil face about 3.25 mm above the PCB |
| **Gap** | Printed shims under the coil | 6 mm from magnet face to coil face. Shims 2 mm nominal, 0–4 mm |
| **PCB** | Not structural. Sits on printed bosses on the base. | 80 × 57 mm. Nothing taller than 6 mm in the corridor x 50–71, except U1 |
| **Base** (printed) | Carries the frame, the PCB bosses and the battery pocket (behind the board, away from the camera) | 3 feet, 2 of them M3 levelling screws |

### Rules

- **Swing line:** along the board's y axis at x = 60.5, directly over U1. Lateral tolerance ±3 mm.
- **No steel within about 20 mm** of the coil, U1 or the magnet path.

### Placeholders in the drawing

These aren't decided yet: base, foot and frame-top thicknesses, the bob's shape, and the battery pocket's size.

### Still to measure before modelling

1. The 3873's back fixing (stud or hole, thread size). This decides how the coil seats on the foot.
2. U1's Hall element height once soldered. This sets the boss and shim heights.
3. The Adafruit 830 battery holder's dimensions.

The full reasoning is in the Decisions section of `AGENTS.md`.
