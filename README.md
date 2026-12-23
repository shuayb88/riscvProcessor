# RISC-V Processor

A 32-bit RISC-V (RV32I) processor written in Verilog for the Intel DE10-Lite FPGA.

![DE10-Lite running the RISC-V processor](fpga.jpg)

The core is split into a program counter, instruction memory, decoder, immediate generator, 32-register file, ALU, and 64-byte data memory. A demo program is hardcoded in `instrMem.v`. On the board, `KEY0` resets the processor, the LEDs show the program counter, and the seven-segment displays show register `x10`.

## Files

- `rv32iCore.v` — top-level core and board I/O
- `programCounter.v` — program counter
- `instrMem.v` — instruction memory and demo program
- `decode.v` — instruction decode
- `immGenerator.v` — immediate generation
- `regFile.v` — register file
- `ALU.v` — arithmetic and logic unit
- `dataMem.v` — data memory
- `sevenSeg.v` — seven-segment decoder

## Supported instructions

- Arithmetic and logic: `ADD`, `SUB`, `AND`, `OR`, `XOR`, `SLL`, `SRL`, `SRA`, `SLT`, `SLTU`, plus the matching immediate forms
- Loads and stores: `LB`, `LH`, `LW`, `LBU`, `LHU`, `SB`, `SH`, `SW`
- Branches: `BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`
- Jumps: `JAL`, `JALR`
- Upper immediates: `LUI`, `AUIPC`

## Build

Open `riscvProcessor.qpf` in Quartus Prime, compile, and program the DE10-Lite. Edit the instruction list in `instrMem.v` to change the program.
