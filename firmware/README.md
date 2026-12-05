Firmware files to pulse my pendulum 
Arduino nano

## Plan (not written yet)

- **Sense:** sample the Hall sensor on A0 at 1–2 kHz with a timer-triggered ADC, and find the zero crossing as the magnet passes over the sensor.
- **Time:** two crossings per swing give direction, amplitude and when the bob will reach the bottom.
- **Drive:** fire a short coil pulse on D9 as the bob approaches the coil, ending at or just before the bottom. Ignore the sensor while the pulse is on. A hard maximum pulse width applies.
- **States:** IDLE → TRACKING → DRIVING, plus LOST and FAULT. Start it with a hand push.
- **Log:** period, pulse count and width, Hall peak and battery voltage (A7), so the runtime and stability claims can be backed up.
