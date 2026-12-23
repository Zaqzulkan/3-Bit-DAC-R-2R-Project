# 3-bit R-2R DAC

Three pins, seven resistors and one sine wave. A sine wave with only eight possible levels, so squint a little.

This lab for the TM4C1294XL makes an analog signal out of digital pins. I wanted to know how a DAC works, and buying one would have been far too easy.

## How it works

- `SineWave[16]` holds one full wave in 16 steps.
- SysTick fires 1,600 times per second (16 MHz / 10,000).
- Every interrupt writes the next step to PK1, PK2 and PK3.
- The R-2R ladder adds the bits up to a voltage, with each bit worth twice the one below it.

16 steps at 1,600 Hz give a wave of 100 Hz.

## Parts

- TM4C1294XL LaunchPad
- 5 resistors of 30k and 2 of 15k
- A 3.5 mm audio jack, or an oscilloscope if you are fancy

## Build it

Open `3bit.uvprojx` in Keil uVision, build and flash. Everything I wrote is in `MainCode.c`, with register addresses straight from the datasheet.

It grew up and became a piano: [Piano-DAC-3Bit](https://github.com/Zaqzulkan/Piano-DAC-3Bit).
