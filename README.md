# 3-bit R-2R DAC

A DAC made from resistors, driven by three pins (PK1, PK2, PK3) of a TM4C1294XL. It outputs a 100 Hz sine wave.

The wave is an array of 16 values. SysTick fires 1600 times per second and writes the next value to the port, and 1600 / 16 = 100 Hz. With 3 bits there are only 8 levels, so on a scope it looks more like stairs than a sine.

**Parts:** TM4C1294XL, 5x 30k resistors, 2x 15k resistors, 3.5mm audio jack.

Open `3bit.uvprojx` in Keil uVision to build it. The code is in `MainCode.c`, everything is direct register access.

I used this later to make a [3-note piano](https://github.com/Zaqzulkan/Piano-DAC-3Bit).
