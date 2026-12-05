# electromagnetic-pendulum

A pendulum that keeps swinging on its own. A Hall sensor spots the magnet in the bob as it passes, and an Arduino Nano fires a short pulse through an electromagnet under the swing to give it a small push on each swing.

| Folder | What's in it | Status |
|---|---|---|
| [`hardware/`](hardware/) | KiCad schematic and PCB (80 × 57 mm, 2-layer) | Routed and DRC-clean, not ordered yet |
| [`mech/`](mech/) | 3D-printed frame, pendulum and base | Structure decided, CAD not started |
| [`firmware/`](firmware/) | Nano code: sensing, pulse timing, logging | Scheme decided, not written yet |

**How it works:** 4×AA → buck-boost to 5 V → Nano + Hall sensor (DRV5055) + coil (Adafruit 3873), switched by a logic-level MOSFET.
