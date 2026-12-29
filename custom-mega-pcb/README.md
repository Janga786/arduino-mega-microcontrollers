# Custom ATmega2560 Board (Eagle)

A 2-layer, 160 x 100 mm ATmega2560 board I designed in Eagle 9.6 as my
CE 351 course project at Fort Lewis College. The Gerber job file names
the project `Jangas_Course_Project`. Many parts come from Arduino's
`UNO-TH_Rev3e` and `MEGA2560_Rev3e` Eagle libraries.

The project file began as the course's Skyboard file, which I emptied
before drawing this board. The Skyboard itself is the course's board, not
my design.

<p align="center">
<img src="docs/schematic.png" alt="Schematic" width="46%"/>
&nbsp;
<img src="docs/layout.png" alt="An earlier board layout" width="46%"/>
</p>

## The assembled board

<p align="center">
<img src="docs/assembled_front.jpg" alt="The green board with its parts soldered on and the microcontroller's footprint still empty" width="48%"/>
&nbsp;
<img src="docs/assembled_with_modules.jpg" alt="The board with the battery, speaker, ultrasonic sensor and gyro module connected" width="48%"/>
</p>

I took these photos in December 2025, before I soldered the ATmega2560 on, so its
square footprint in the middle is empty. On the right, the battery pack, speaker,
ultrasonic sensor and MPU-6050 gyro are plugged in. The motor driver sits on the
back.

## What is on the board

From the pick-and-place file that goes with the Gerbers (`gerbers/PnP_top.txt`):

| Block | Part |
| --- | --- |
| MCU | ATmega2560 (TQFP-100) |
| Clock | 16 MHz ceramic resonator (CSTNE16M0V530000R0) |
| Regulator | AMS1117-5.0 |
| Audio | LM4862 audio amplifier |
| Other | reset/tactile switch, status LEDs, resistor networks, decoupling capacitors |

All parts are on the top side, so `PnP_bottom.txt` is empty.

The silkscreen in the Gerbers also labels sockets for an MPU-6050 gyro, a left
and a right motor driver and an ultrasonic sensor, and a 6-pin connector for each
of the two motors.

## Files

```
custom-mega-pcb/
├── schematic/custom_mega.sch, custom_mega.brd   # Eagle design files
├── gerbers/                               # copper, mask, paste, silk, outline, drill, job file, pick-and-place
└── docs/
    ├── schematic.png                      # schematic of this board
    ├── assembled_front.jpg                # soldered board, before the ATmega2560
    ├── assembled_with_modules.jpg         # the same board with battery, speaker and sensors
    ├── layout.png                         # earlier layout of this board, with a different outline
    ├── layout_with_copper.png             # earlier CE 351 board (see note)
    ├── layout_traces_only.png             # earlier CE 351 board (see note)
    └── erc_clean.png                      # ERC window for the earlier board (see note)
```

## Limitations

- The `.sch`, `.brd` and Gerber files are not all from the same revision.
  The schematic also has a TB6612FNG motor driver and an ultrasonic-sensor
  header; the board file has a USB-B connector and an OPA344 op-amp; the
  Gerber pick-and-place adds the AMS1117 regulator.
- `schematic/custom_mega.brd` has parts placed but no routed copper: 0 traces,
  0 vias and 79 airwires on 28 nets. The routed copper exists only in
  `docs/layout.png` (which still shows a few yellow airwires) and in the
  Gerbers.
- `layout_with_copper.png`, `layout_traces_only.png` and `erc_clean.png`
  show a different, earlier CE 351 board (an adjustable supply with an LED
  bar graph, built around an LT3080 and TLC274 op-amps). The ERC window in
  `erc_clean.png` lists 9 errors and 22 warnings for that board.
- I assembled and programmed this board as the controller for a
  self-balancing robot. The repo has no photo of the board with the ATmega2560
  on it and no test record.
