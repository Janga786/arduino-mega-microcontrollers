# ADC sampler with a hardware timer set to 40 kHz

An ATmega2560 sketch that measures the frequency of a tone on analog input A0.
It does not use `analogRead()`: a timer interrupt starts each conversion, and
the ADC's own interrupt collects the result. On the course board, A0 is the
microphone.

## How it works

- `ADMUX` selects A0 with the AVCC reference and a left-adjusted result, so the
  interrupt reads only the 8-bit `ADCH`. `ADCSRA` turns on the ADC and its
  interrupt, with a 1 MHz ADC clock (prescaler 16).
- Timer1 runs in CTC mode with no prescaler and `OCR1A = 399`. Its interrupt
  fires every 400 clock cycles, which is 25 µs, and starts one conversion.
- The ADC interrupt is a small state machine: idle, wait for trigger, acquire.
  When the main loop asks for data, it waits until a sample leaves the band 150
  to 170, then stores 256 samples.
- One flag, `fillBuffer`, says who owns the buffer. The interrupt writes only
  while it is set. The main loop reads only after it is cleared.
- Send `f` over serial at 9600 baud. The sketch prints the 256 samples, finds
  where the signal rises through 160, and prints the average period (µs) and
  frequency (Hz).

## Limits

**It loses samples.** The timer is set to 40 kHz, which leaves 400 clock cycles
for each sample (16 MHz / 40 kHz). One sample takes more than that:

| Step | Cycles |
| --- | --- |
| Timer interrupt, up to the line that starts the conversion | 108 |
| Conversion: 13 ADC clocks of 16 cycles | 208 |
| ADC interrupt, storing one sample | 96 |
| **Sum** | **412** |

- So each sample ends a little later than the one before, until two timer
  interrupts run back to back. The second one then asks for a conversion while
  the first is still running, or has just finished.
- If it is still running, the request does nothing. If it has just finished,
  `ADCSRA |= (1 << ADSC)` also clears the "finished" flag, and the ADC interrupt
  never runs. Either way a sample is missing.
- With samples missing, the frequency it prints is too high.
- About half of the 108 cycles go to `digitalWrite`, which pulses pin 14 so the
  timing can be seen on a scope. With a direct port write there, the sum is 347.
  That change is not in the sketch, because it has not been tried on a board.
- The loss itself was not measured on the board.

To repeat the count, list the compiled code:

```bash
arduino-cli compile --fqbn arduino:avr:mega --output-dir /tmp/adc bare-metal-adc-sampler/src/adc_sampler
$(find ~/.arduino15 -name avr-objdump) -d /tmp/adc/adc_sampler.ino.elf > /tmp/adc/listing.txt
```

`__vector_17` is the timer interrupt and `__vector_29` the ADC interrupt. Add up
the cycles of each instruction from the AVR Instruction Set Manual, and 8 for
entering an interrupt (5 to respond, 3 for the jump in the vector table). The
numbers above are for the AVR core 1.8.8.

**Other limits**

- In silence, `f` waits forever. There is no timeout.
- 256 samples cover 6.4 ms, so a low tone may not rise through 160 twice. Then
  there is no answer.
- Noise around the level 160 adds false crossings, and the frequency comes out
  too high.

## Hardware

An ATmega2560 board with an analog signal on A0.