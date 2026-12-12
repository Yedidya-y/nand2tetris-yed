# Nand to Tetris: a 16-bit computer from logic gates

My hardware projects from [Nand to Tetris](https://www.nand2tetris.org/), based on *The Elements of Computing Systems* by Nisan and Schocken. Starting from a single NAND gate, each project builds on the previous one until the result is a working design of the 16-bit Hack computer, written in HDL.

## Contents

| Folder | What it contains |
| --- | --- |
| `01-boolean-logic` | Basic gates, multiplexers and demultiplexers |
| `02-boolean-arithmetic` | Half adder, full adder, 16-bit adder, incrementer, ALU |
| `03-memory` | 1-bit cell, register, RAM8 to RAM16K, program counter |
| `05-computer-architecture` | Memory map, CPU and the complete computer |

Project 4 (machine language) is not included.

## Where to start

- **`02-boolean-arithmetic/ALU.hdl`**: the arithmetic logic unit, with zero and negative flags.
- **`05-computer-architecture/CPU.hdl`**: instruction decoding, A and D registers, and jump logic.
- **`05-computer-architecture/Memory.hdl`**: one address space shared by RAM, screen and keyboard.

## Running the tests

1. Open the [Nand2Tetris Web IDE](https://nand2tetris.github.io/web-ide/) or the desktop Hardware Simulator.
2. Load a chip's `.hdl` file.
3. Load the matching `.tst` script and run it. The output is compared with the `.cmp` file.

## Credits

The chip interfaces, test scripts and compare files come from the course. The implementations are mine.
