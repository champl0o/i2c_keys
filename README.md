# I2C Keys

8 buttons on I2C. One PCF8574T, two Qwiic ports. All keys info is passed within 1 byte.

![3D render](docs/render-iso.png)

| Top                         | Bottom                            |
| --------------------------- | --------------------------------- |
| ![top](docs/render-top.png) | ![bottom](docs/render-bottom.png) |

## Spec

- Board: 50 × 52 mm, 2 layers, GND pour both sides, 4× M3 holes
- Supply: 3.3 V
- Chip: PCF8574T, 8-bit I/O expander (SOIC-16W)
- Keys: 8× 6 mm THT tactile, 2 × 4 grid
- Address: 0x20 default, 0x20–0x27 via jumpers
- Rev A. ERC + DRC clean.

## Connectors

**J2, J3:** Qwiic / STEMMA QT (JST SH 4-pin). Same bus, so boards chain.

| Pin | Signal |
| --- | ------ |
| 1   | GND    |
| 2   | 3.3V   |
| 3   | SDA    |
| 4   | SCL    |

**J1:** 2.54 mm header, 5 pins: `GND 3.3V SDA SCL INT`. Only J1 has INT.

## Keys

Key press pulls pin to GND. Pressed = `0`.

| Key | Pin | Bit |
| --- | --- | --- |
| SW1 | P0  | 0   |
| SW2 | P1  | 1   |
| SW3 | P2  | 2   |
| SW4 | P3  | 3   |
| SW5 | P4  | 4   |
| SW6 | P5  | 5   |
| SW7 | P6  | 6   |
| SW8 | P7  | 7   |

Top row is SW1–SW4, left to right. Bottom row is SW8–SW5, left to right.

## Jumpers

All solder jumpers ship bridged. Cut a trace to change one.

| Jumper        | Does                      | Default | Change                                                    |
| ------------- | ------------------------- | ------- | --------------------------------------------------------- |
| JP1, JP2      | 4.7k pull-up on SCL / SDA | on      | Cut both if another board on the bus already has pull-ups |
| JP5, JP4, JP3 | A0, A1, A2                | GND (0) | Cut pads 1–2, bridge 2–3 → 3.3V (1)                    |

Address = `0x20 + (A2<<2 | A1<<1 | A0)`. Fit a PCF8574AT instead to get 0x38–0x3F (same footprint).

## INT

`INT` is active low and open drain, pulled up by R3 (10k). It goes low when any key changes state and goes high again after a read. Poll it instead of the bus.

## BOM

| Ref      | Value        | Footprint             |
| -------- | ------------ | --------------------- |
| U1       | PCF8574T     | SOIC-16W 7.5×10.3 mm |
| SW1–SW8 | Tactile push | 6 mm THT              |
| R1, R2   | 4.7k         | 0805                  |
| R3       | 10k          | 0805                  |
| C1       | 100nF        | 0805                  |
| J1       | 1×5 header  | 2.54 mm               |
| J2, J3   | JST SH 4-pin | SM04B-SRSS-TB         |

## Files

- `i2c_keys.kicad_sch`: schematic
- `i2c_keys.kicad_pcb`: layout
- `docs/`: renders

Made in KiCad 10. Re-render:

```sh
kicad-cli pcb render --quality high --perspective --rotate '-40,0,30' --zoom 0.9 \
  -w 1600 -h 1200 -o docs/render-iso.png i2c_keys.kicad_pcb
```
