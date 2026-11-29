# Zuse

Vehicle dynamics controller (VDC) of the [unimoc](https://github.com/Tecnologic/unimoc)
cart: arms the wheel drives, distributes the torque, reads the IMU, the
steering angle and the driver controls, switches the lights and talks to the
display. The firmware lives in the unimoc repository.

| | |
|---|---|
| Board directory (firmware) | `boards/unimoc/zuse/` |
| Board name | `unimoc_zuse` |
| Cyphal node name | `org.unimoc.zuse` |
| Plan | `docs/zuse_plan.md` in the unimoc repository |

Konrad Zuse built the first working programmable computer (Z3, 1941): this
board is the computer of the cart.

## Boards

A stack of two boards, 80 × 80 mm each, joined by four M3 standoffs in the
corners and a board-to-board header:

- **Logic board**: STM32H743VIT6 (the MCU of Jacobi, LQFP100), 20 MHz
  oscillator, four layers.
- **Light board**: six Infineon BTS high-side switches (PROFET) for the
  lamps, two layers.

All parts on the top side, 0603 and larger, made and assembled at JLCPCB.
Mounted at the bottom in the middle of the cart, in a 3D-printed enclosure
(ABS or ASA, still to be drawn, `mechanical/enclosure/`).

## Connectors

| Connector | Signals |
|---|---|
| Micro-Fit 3.0, 2-pin | Supply in: 12 V aux net (9 to 60 V tolerant), GND |
| JST PH 4-pin horizontal (S4B-PH-K), ×2 | CAN in, CAN out, the pinout of Jacobi: 1 GND (through 11 Ω), 2 CANL, 3 CANH, 4 not connected |
| JST PH 2-pin | E-stop loop sense (DC link, 10 to 60 V, current-limited optocoupler input) |
| JST PH 4-pin | Display (WT32-SC01 Plus): RS-485 A, B, GND, +5 V (switched) |
| JST PH 3-pin | Steering angle sensor (AS5048A PWM): +5 V, GND, PWM |
| JST PH 6-pin | Universal port (GNSS or other): +5 V, GND, UART TX, RX, I2C SCL, SDA; PPS on the spare of a 7-pin |
| JST PH, 9 contacts | Driver inputs to GND: key, engage, light, indicator left, indicator right, brake switch, 2 spare, GND |
| Micro-Fit 3.0, 2 × 6 | Gear buttons R, N, 1, 2, 3 (to GND) and their 5 V lamps (low-side MOSFETs), lamp supply, GND |
| Micro-Fit 3.0 (light board) | Six lamp outputs at 12 V and their returns |
| microSD | Logging |
| USB-C | DFU recovery |
| Tag-Connect TC2050 | SWD, SWO, NRST |

## LEDs

RUN, ERROR, CAN and MODE, placed so that they shine through a window of
transparent PETG in the enclosure.

## Pins

The pin assignment is the devicetree `boards/unimoc/zuse/unimoc_zuse.dts`
in the unimoc repository (written before the schematic, built by twister);
the table is in `docs/zuse_plan.md`, section 2.9, there. The schematic
follows it, or changes it there too.

## Repository

KiCad 10. Own footprints in `footprints/zuse.pretty`, everything else from
the KiCad standard libraries, as in
[unimoc_jacobi](https://github.com/Tecnologic/unimoc_jacobi). Datasheets in
`datasheets/`, the enclosure in `mechanical/enclosure/`, the JLCPCB data in
`production/jlcpcb/`. The rules for schematics and layout are in
`AGENTS.md`.

## License

The hardware design (schematics, layout, footprints, production data and
the enclosure) is released under the CERN Open Hardware Licence Version 2 -
Permissive (CERN-OHL-P-2.0), see `LICENSE`. The firmware in the unimoc
repository is Apache-2.0. Datasheets in `datasheets/` belong to their
manufacturers and are not covered.

### Why permissive

Use it, copy it, build it into your own product, commercial or not: that is
what the licence is for, and you owe nothing back. The design is not secret
know-how; much of it was made together with AI tools, and protecting it is
worth less than making it easy to use.

If you improve the board or fix a mistake, a pull request is very welcome,
even a rough one. If you would rather not share it, that is fine too: a good
idea we see in use gets rebuilt here, and maybe better. Either way the
project gains, so just open a pull request.
