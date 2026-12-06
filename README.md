# OSC Dev M007

[![License: CERN-OHL-P-2.0](https://img.shields.io/badge/license-CERN--OHL--P--2.0-blue)](LICENSE-HARDWARE)

OSC Dev M007 is a KiCad development board built around the CH32M007 servo controller chip. It was built for [OpenServoCore](https://github.com/OpenServoCore), an open smart-servo project.

The CH32M007 is one 3 x 3 mm chip. It holds the microcontroller, the motor gate driver, the current-sense amplifier and a 5 V regulator. With six small MOSFETs, the chip drives a brushed servo motor (SG90 / MG90 class) or a small 3-phase BLDC. It also measures motor current and reads a potentiometer or an encoder. It talks on a three-wire servo bus (one data wire plus power and ground) in the [OSC protocol](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md). This board spreads that circuit out on 50 x 50 mm for bench work. Every signal is on a labelled connector or test point, the motor connects to screw terminals and there is room to probe. This repository holds the KiCad project of the board. A Rev. A board was built. It powers up, and its motor drive and current sensing work. It has no OpenServoCore firmware. The board is meant for future BLDC work. The current sensing uses the internal amplifier of the chip. This is an older design, and it is not optimized. [hardware/CHANGELOG.md](hardware/CHANGELOG.md) gives the state of each revision.

![Front](hardware/docs/front.webp)
![Back](hardware/docs/back.webp)

KiCad renders of Rev. A, front and back.

## Highlights

- The CH32M007E8U7 has a 48 MHz RISC-V MCU, a gate driver, a current-sense amplifier and a 5 V regulator in one QFN-26.
- Drives a brushed motor or a 3-phase BLDC, about 2 A continuous.
- Hardware overcurrent trip at about 2.5-2.75 A, independent of firmware.
- 6.5-15 V supply (2S or 3S LiPo) and a 5 V single-wire bus at up to 3 Mbaud.
- [OSC Dev V006](https://github.com/OpenServoCore/osc-dev-v006) is the board for servo work with the OpenServoCore firmware. This board has no OpenServoCore firmware.

## Getting started

1. Open `hardware/osc-dev-m007.kicad_pro` in KiCad 10.
2. Order the bare board from JLCPCB as a 6-layer board, 50 x 50 mm, with "Epoxy Filled & Capped" vias. Every via has a 0.3 mm drill. That order forces an ENIG (gold) finish. ENIG also helps hand assembly.
3. Assemble the board by hand:
   - Every part has its LCSC number in the schematic. The passives are 0805.
   - The QFN-26 center pad connects to the inner copper planes. The planes absorb heat, so hot air from the top alone usually cannot reflow the pad. Heat the board from below with a hotplate. Apply the paste with a stencil, place the chip and reflow the whole side. Use hot air on top only to finish.
   - Parts marked DNP in the schematic are options and tuning pads. The standard build leaves them empty. Some of them change how the board behaves (shunt value, sense filtering).
4. Connect a WCH-LinkE to the debug header. Connect at least `SWDIO` and `G` (ground). If the LinkE powers the board, also connect `5V`.
5. Connect the motor to the screw terminal. Connect a 6.5-15 V supply to the battery jack, as described under [Using the board](#using-the-board).

## Using the board

### The 6.5 V floor

The gate driver does not switch below about 6.5 V. This is a protection built into the chip. It does not mean that the board has a fault. The 5 V from the LinkE powers the logic and not the motor. A 1S battery (4.2 V) can never drive the motor, so the minimum is 2S.

### Power inputs

Three inputs can be combined:

1. The battery jack takes a 2S or 3S LiPo. A protection diode makes a reversed pack harmless. The diode drops about 0.4 V, so a nearly empty 2S pack can dip under the 6.5 V floor early.
2. The `VS` pin of the bus jack connects straight to the rail, with no diode. A servo in a robot gets its power this way. It is also the better path for high-current bench work.
3. The 5 V from the LinkE comes in through the debug header and powers the logic only.

### Hooking up a servo

1. Open the servo and unsolder its factory PCB.
2. Solder the motor wires to the screw terminals `A` and `B`.
3. Connect the potentiometer to the `POT 5V GND` header, with the wiper on `POT`.
4. Connect power and the bus to one of the JST bus jacks.

### Temperature

With the jumper on `INT`, the onboard sensor reads the board temperature. For motor temperature, a 10 kOhm NTC thermistor taped to the motor can connects to the `NTC GND` header, and the jumper goes on `EXT`.

### The bus

All servos on the bus share one 5 V data wire plus power and ground. Each servo has its own address. The bus runs at up to 3 Mbaud. The bus speaks the OSC protocol. The [osc-protocol specification](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md) describes it. On the host side, a WCH-LinkE flashed with the [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) adapter firmware is the USB-to-bus interface.

## Further reading

- [docs/board-reference.md](docs/board-reference.md) - every connector on the silkscreen, and the specs.
- [hardware/CHANGELOG.md](hardware/CHANGELOG.md) - the board revisions and their state.
- [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006) - the development board for the CH32V006.
- [osc-protocol](https://github.com/OpenServoCore/osc-protocol) - the bus protocol.
- [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) - the USB adapter for the bus.

## Contributing

The board is edited in KiCad 10. Parts that are not in the KiCad standard libraries go into the board library, as described below.

### Adding a part

The KiCad project is `hardware/osc-dev-m007.kicad_pro`. Its parts that are not in the KiCad standard libraries are in the board library under `hardware/lib/`. The symbols are in `osc-dev-m007.kicad_sym`, the footprints are in `osc-dev-m007.pretty/` and the 3D models are in `osc-dev-m007.3dshapes/`. The `sym-lib-table` and `fp-lib-table` of the project load the library under the nickname `osc-dev-m007`.

To import a part from LCSC with [easyeda2kicad](https://github.com/uPesy/easyeda2kicad.py), run this in `hardware/`:

```bash
easyeda2kicad --full --lcsc_id <LCSC_ID> --output lib/osc-dev-m007 --overwrite --project-relative
```

Then check the new part:

- The `Footprint` property of the symbol reads `osc-dev-m007:<FOOTPRINT_NAME>`.
- The 3D model path of the footprint reads `${KIPRJMOD}/lib/osc-dev-m007.3dshapes/<MODEL_NAME>.wrl`. If easyeda2kicad wrote another form, correct the path by hand.
- The symbol has an `LCSC` property with the part number. easyeda2kicad writes the property as `LCSC Part`, so rename it.
- Every pin has a type. Supply and ground pins are power_in, signals are input or output, and connectors are passive. No pin is `unspecified`.
- The 3D model shows correctly in the KiCad 3D viewer.

## License

The hardware design files in `hardware/` (schematics, layout and the board library) are licensed under [CERN-OHL-P v2.0](LICENSE-HARDWARE).
