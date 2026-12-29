# ATmega2560 microcontroller projects

Coursework from CE 351 at Fort Lewis College: a custom ATmega2560 board I
designed in Eagle, and five folders of Arduino sketches. Most of the sketches
set up the chip's timers, ADC and serial ports by writing their registers
directly. They were written for the course's own ATmega2560 board, the Skyboard,
which I soldered and brought up. Two silent videos show it running one of the
music box sketches and the melody player. The fixes of December 2026 were
compiled, not run on the board.

Everything here is small. Each folder's README says what the code does, what its
limits are, and what is not in the repo.

<p align="center">
<img src="custom-mega-pcb/docs/layout.png" alt="Eagle layout of the custom ATmega2560 board" width="49%"/>
&nbsp;
<img src="custom-mega-pcb/docs/assembled_with_modules.jpg" alt="The soldered board with battery, speaker, ultrasonic sensor and gyro connected, before its main chip was added" width="44%"/>
</p>

The custom board: its layout, and the soldered board in December 2025 before the
main chip went on.

## Projects

| Folder | What it is |
| --- | --- |
| [`custom-mega-pcb/`](custom-mega-pcb/README.md) | 2-layer, 160 x 100 mm board for a self-balancing robot: schematic, board file, Gerbers, drill and pick-and-place files. |
| [`bare-metal-adc-sampler/`](bare-metal-adc-sampler/README.md) | A hardware timer set to 40 kHz starts the ADC conversions. An interrupt stores 256 samples, and the main loop works out the tone's frequency. It loses samples, and its README shows why. |
| [`ir-link-layer-protocol/`](ir-link-layer-protocol/README.md) | Text messages over a 38 kHz infrared carrier at 2400 baud, with source and destination addresses and a checksum. |
| [`interrupt-music-box/`](interrupt-music-box/README.md) | Three timer-interrupt sketches: a tone generator, a song player, and a game where you repeat a rhythm on a button. |
| [`tone-melody-player/`](tone-melody-player/README.md) | A button press plays a 25-note melody with software delay loops. |
| [`self-balancing-validation/`](self-balancing-validation/README.md) | Two test sketches for the robot's parts: the MPU-6050 gyro and one motor driver. |

## What is mine and what is the course's

- The board in `custom-mega-pcb/` is my design. It uses parts from Arduino's
  Eagle libraries. The Skyboard, which both videos show, is the course's board.
- The course's labs are adapted from
  [EENG 383 at Colorado School of Mines](https://coulston.github.io/Embedded-Systems/).
- The ADC sampler and the music box are mine; the course set the assignments.
  The sampler follows the lab closely: 25 µs between samples, two trigger
  thresholds, three states, and the way it finds the frequency. The three note
  values in `music_box.ino` come from the lab.
- `ir_link`, `music_game` and `music_game_advanced` started from the course's
  templates, and I completed them.
- `gyro_test` uses Adafruit's MPU6050 library.

## Building the sketches

With the Arduino IDE 2.x: install the *Arduino AVR Boards* package, open the
`.ino` file, select **Arduino Mega or Mega 2560**, pick the port and upload.
`gyro_test` also needs the *Adafruit MPU6050* library.

With [arduino-cli](https://arduino.github.io/arduino-cli/), without a board:

```bash
arduino-cli core update-index
arduino-cli core install arduino:avr@1.8.8
arduino-cli lib install "Adafruit MPU6050@2.2.9"
for sketch in */src/*/ self-balancing-validation/*/; do
  arduino-cli compile --fqbn arduino:avr:mega "$sketch"
done
```

The [compile job](.github/workflows/compile.yml) does the same on every pull
request. It shows that the sketches build, not that they work. These changes
have not been tried on a board: the missing `else` in `music_game_advanced` and
the two array limits in `adc_sampler` and `ir_link`.

To open the board files, use Eagle 9.x or import them into KiCad.

## License

My code is under the [MIT license](LICENSE). It does not cover the template code
that came from the course. The board files derive from Arduino's reference design
and are under CC BY-SA 4.0.
