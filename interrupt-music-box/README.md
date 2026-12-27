# Timer-Interrupt Music Box

Three CE 351 sketches that play notes on a speaker from timer interrupts on
the ATmega2560. Commands come in over the serial monitor (9600 baud).
`music_game.ino` and `music_game_advanced.ino` started from the course's
template; the "Inside here, you need to..." comments in both, and the
`// Your Code //` markers in `music_game.ino`, come from it. The three note
values in `music_box.ino` come from the lab as well.

A 12-second clip of the course board running one of these sketches is in
[`docs/speaker_demo.mp4`](docs/speaker_demo.mp4). The clip has no audio track.

## The sketches

| Sketch | What it does |
| --- | --- |
| `src/music_box/music_box.ino` (108 lines) | Timer1 overflow interrupt toggles the speaker pin, reloading `TCNT1` with a half-period from a 3-entry table. Serial `n`/`N` start and stop the note, `i` steps to the next note. |
| `src/music_game_advanced/music_game_advanced.ino` (184 lines) | Song player. Timer1 (no prescaler) sets the pitch; Timer3 (prescaler 256, 62 500 counts = 1 s) runs a note/rest state machine through note and duration tables. Serial `p` plays a 17-note song. |
| `src/music_game/music_game.ino` (240 lines) | The song player plus a rhythm-copy game. Serial `r` plays a 3-note pattern, then the player repeats it on the button; each press interval must be within ±10 000 Timer3 counts (160 ms) of the pattern. It then plays a win or lose tune. |

Despite its name, `music_game_advanced` is the simpler song-player version.

## Limits

- In the game, Timer3 wraps around every 1.05 s, so a press that comes exactly
  that much too late counts as correct. The button is not debounced.
- The note names in the sketches are off: `music_box.ino` says A4, G#4, G4 and
  plays B5, A5, G5.
- An earlier version of `music_game_advanced.ino` did not compile, because an
  `else {` was missing. The corrected one compiles and has not been tried on a
  board.

## Hardware

An ATmega2560 board, a speaker on pin 5 (PE3), and a push-button on pin 9
(input pull-up). Pin 13 pulses in the `music_box` Timer1 interrupt for scope
checks.
