# Keyboard Controller Hardware

A replacement controller board for IBM Model M 101/102-key keyboards, designed
in KiCad around the AT90USB1286, the microcontroller used on the Teensy++ 2.0.

The firmware is in a separate repository:
**[hustav/keyboard-controller](https://github.com/hustav/keyboard-controller)**.

![Front of the board](docs/board-top.png)
![Back of the board](docs/board-bottom.png)

## Files

| Path | Contents |
|------|----------|
| `M102.kicad_pro`, `M102.kicad_sch`, `M102.kicad_pcb` | KiCad 10 project, schematic and board |
| [`docs/schematic.pdf`](docs/schematic.pdf) | Schematic as a PDF |
| [`bom.csv`](bom.csv) | Parts list |
| `gerbers/` | Gerber and drill files |

The board has two layers, measures about 145 x 37 mm and is 1.6 mm thick.

KiCad's design rule check reports no short circuits. It does flag the
mounting holes next to the USB socket (courtyard overlap), the USB socket's
outline running past the board edge, and the unconnected USB shield pads. It
also warns that some footprints differ from, or are missing from, the current
KiCad libraries. The footprints used are stored in the board file.

## Firmware

Use the `m102_leds` build, or `m102_leds_trackball` with a PS/2 trackball or
mouse. The firmware's default build, `m102_mmm`, is for a different keyboard
matrix, so name the build explicitly:

```sh
pio run -e m102_leds -t upload
```

A new chip needs the bootloader and fuses programmed through the ISP header
(J4) first. See the comments at the end of the firmware's
[`platformio.ini`](https://github.com/hustav/keyboard-controller/blob/main/platformio.ini).

## Connectors

Pin numbers in the "Firmware pins" column are Teensy++ 2.0 numbers, as used in
the firmware and on the board's silkscreen.

| Connector | Purpose | Firmware pins |
|-----------|---------|---------------|
| J1 | USB B | |
| J2 | Matrix strobes (pins 5 to 12) | 28 to 35 |
| J2 | Lock LED outputs (pins 4, 2, 1) and VCC (pin 3) | 45, 44, 43 |
| J3 | Matrix senses (pins 1 to 16) | 2 to 17 |
| J4 | ISP programming | |
| J5 | Speaker: GND, VCC, signal | 0 |
| J6 | PS/2 mouse: GND, data, clock, VCC | 1, 36 |
| J7 | Connects ISP pin 5 to Reset or SS | |
| J11 | Spare pins, AREF and GND | 1, 18, 19, 24 to 27, 36 to 42 |

J11 shares pins 1 and 36 with J6. The `m102_leds` builds use pin 24 for a
solenoid, which needs its own driver circuit.

## License

Designed by Gustavo Batista (hustav@gmail.com).

Released under the [MIT License](LICENSE), which here covers the design files
and documentation as well as the files generated from them.

The symbols and footprints come from the KiCad libraries, whose
[license](https://www.kicad.org/libraries/license/) has an exception for
designs that use them.
