# Hardware

KiCad 10 project for the pendulum's driver board. Open `pendulum.kicad_pro`.

![Current board](board_preview_2026-11-29.png)

- **Board:** 2-layer, 80 × 57 mm, GND pour on the bottom.
- **Power:** 4×AA → J1 → DFR0569 buck-boost → 5 V rail.
- **Coil drive:** IRLZ44N low-side switch, gated from D9, with a 1N5819 flyback diode. The coil connects at J2.
- **Sensing:** DRV5055 Hall sensor (U1) on the swing line → RC filter → A0. U3 is an optional second sensor (not fitted).
- **Battery monitor:** 100 k / 100 k divider → A7.
- **Test pads:** TP1 A0, TP2 coil low side, TP3 D8 timing marker, TP4 GND.

`gerbers/` is from the previous board revision. Regenerate before ordering. The pre-revision design is in `backup_2026-11-29_before-structure-changes/`.

## Layout history (first revision)

![Initial component placement with ratsnest](../docs/image.png)

![Rearranged placement to shorten connections](../docs/image-1.png)

![Final layout before routing](../docs/image-3.png)
![3d view](../docs/image-4.png)
