# OSC Dev M007 board reference

This file describes Rev. A. It lists the connectors and controls on the silkscreen and the design targets of the board. A Rev. A board was built. It powers up, and its motor drive and current sensing work. The other figures here are design targets.

## Board tour

Every connector is labelled on the silkscreen:

| Silk label | What it is |
| --- | --- |
| `+` `-` (JST, top left) | Battery input, 6.5-15 V, reverse-polarity protected |
| `A B C` (screw terminal) | Motor. A brushed motor uses A and B. A BLDC uses all three |
| `DATA VS GND` (two JSTs) | The servo bus. There are two jacks so that boards can daisy-chain. `VS` is the raw supply rail |
| `POT 5V GND` | Servo potentiometer (wiper to `POT`) |
| `ENC 5V GND` | Encoder input, analog voltage or PWM (for example an AS5600) |
| `INT NTC EXT` | Temperature source jumper. `INT` selects the onboard sensor. `EXT` selects an external thermistor on the `NTC GND` header |
| `SWDIO G 5V G RST` | Debug and flash header for the WCH-LinkE |
| `G VRG G VS G 5V` | Power-rail probe header. Every second pin is ground |
| `NTC POS ENC LED GND DATA` | Signal breakout for a scope or logic analyzer |
| `DB0` `DB1` `DB2` + `GND` | Firmware timing probe pads |
| `RGB` | WS2812 status LED |
| `VS` / `5V` LEDs | Power indicators for the motor rail (`VS`) and the logic rail (`5V`) |
| `RESET` | Reset button |

## Specs

| | |
| --- | --- |
| Controller | CH32M007E8U7 with a 48 MHz RISC-V MCU, gate driver, current-sense amplifier and 5 V regulator in one QFN-26 |
| Supply | 6.5-15 V (2S/3S LiPo) |
| Motor | Brushed H-bridge or 3-phase BLDC, about 2 A continuous / 3 A burst |
| Current sense | Two 75 mOhm shunts into the internal amplifier of the chip, about 1 mA resolution, not optimized |
| Overcurrent | Hardware comparator trip at about 2.5-2.75 A |
| Feedback | Potentiometer, analog/PWM encoder, NTC (onboard or external) |
| Bus | Single-wire half-duplex, 5 V logic, 0.5-3 Mbaud |
| Size | 50 x 50 mm, 6-layer, M2 mounting holes |

The design rules in `hardware/osc-dev-m007.kicad_dru` follow the JLC06161H-3313 6-layer stackup from JLCPCB. Every via has a 0.3 mm drill and is resin filled and capped.

The six MOSFETs are three complementary N+P pairs. The MOSFETs are sized for roughly 2 A continuous and 3 A bursts. That is enough for SG90, MG90 and MG996R class servos. The hardware comparator is designed to cut the bridge at about 2.5-2.75 A on its own, with no firmware involved.

The board measures motor current through two small shunt resistors and the internal programmable-gain amplifier (PGA) of the chip. The resolution is about 1 mA per ADC count. This is an older design, and it is not optimized. The common-mode rejection of the internal PGA limits the accuracy. Newer OpenServoCore boards use an op-amp with an external resistor network instead.
