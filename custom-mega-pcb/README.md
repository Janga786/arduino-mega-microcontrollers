# Custom ATmega2560 board (Eagle)

A 2-layer, 160 x 100 mm ATmega2560 board I designed in Eagle 9.6 as my
CE 351 course project at Fort Lewis College. It replaces the controller of a
self-balancing robot. I did the schematic and the layout, soldered the board and
programmed it.

The project file began as the course's Skyboard file, which I emptied
before drawing this board. The Skyboard itself is the course's board, not
my design. Many parts come from Arduino's `UNO-TH_Rev3e` and `MEGA2560_Rev3e`
Eagle libraries.

<p align="center">
<img src="docs/layout.png" alt="Eagle layout of the finished board: red traces on top, blue on the bottom, with the ATmega2560 left of center" width="80%"/>
</p>

<p align="center">
<img src="docs/schematic.png" alt="Schematic: power input and 5 V regulator, ATmega2560, audio amplifier, and connectors for the motors, motor driver, gyro and ultrasonic sensor" width="80%"/>
</p>

## The soldered board

<p align="center">
<img src="docs/assembled_front.jpg" alt="Front of the green board with its small parts soldered on" width="48%"/>
&nbsp;
<img src="docs/assembled_with_modules.jpg" alt="The board with the robot's battery, a speaker, an ultrasonic sensor and a gyro module connected" width="48%"/>
</p>

<p align="center">
<img src="docs/assembled_back.jpg" alt="Back of the board with a red TB6612FNG motor driver module in its sockets" width="30%"/>
</p>

These photos are from 11 December 2025. I soldered the ATmega2560 on after they
were taken, so its square footprint is still empty here. In the second photo the
robot's battery, a speaker, an ultrasonic sensor and an MPU-6050 gyro are
connected. The third shows the TB6612FNG motor driver on the back.

## What is on the board

| Block | Part |
| --- | --- |
| Processor | ATmega2560 (TQFP-100) |
| Clock | 16 MHz ceramic resonator (CSTNE16M0V530000R0) |
| Power | battery input with a 1N4007 diode, AMS1117-5.0 regulator |
| Audio | LM4862 amplifier with a speaker terminal |
| Motors | sockets for a TB6612FNG driver, and a 6-pin connector for each motor and its encoder |
| Sensors | sockets for an MPU-6050 gyro and an ultrasonic sensor |
| Other | reset button, status LEDs, resistor networks, decoupling capacitors |

The board file has 44 parts, 570 trace segments and 75 vias, with no unrouted
connections.

## Files

```
custom-mega-pcb/
├── schematic/custom_mega.sch, custom_mega.brd   # Eagle design files
├── gerbers/                                     # what was sent out: copper, mask, paste, silk, outline, drill, pick-and-place
└── docs/                                        # the pictures above
```

`gerbers/PnP_bottom.txt` is empty because every soldered part in the
pick-and-place list is on top.

## Limitations

- The repo has no photo of the board with the ATmega2560 on it, and no test
  record.
