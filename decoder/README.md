# 2-to-4 Decoder

## Overview
This project implements a 2-to-4 Decoder in Verilog.

A decoder converts binary input into one active output line.

## Truth Table

| A1 | A0 | Y3 | Y2 | Y1 | Y0 |
|----|----|----|----|----|----|
| 0 | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 |

## Files

- `src/decoder_2to4.v` - Decoder design
- `testbench/decoder_2to4_tb.v` - Testbench
- `simulation/` - Waveforms and simulation output

## Tools

- Icarus Verilog
- GTKWave

## Simulation

Compile

```bash
iverilog -o decoder src/decoder_2to4.v testbench/decoder_2to4_tb.v
```

Run

```bash
vvp decoder
```

Open Waveform

```bash
gtkwave decoder.vcd
```