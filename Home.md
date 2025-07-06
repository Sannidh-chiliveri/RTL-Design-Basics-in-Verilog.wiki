"RTL Design Basics in Verilog"

🔷 Overview

This project contains a foundational set of RTL design modules using Verilog HDL. These modules serve as building blocks in ASIC and FPGA design, covering combinational logic, sequential circuits, memory blocks, and FSM-based control.
---
🧠 Arithmetic & Logic Units

✅ Ripple Carry Adder:
->4-bit and 8-bit versions
->Cascades full adders using basic gate-level logic
->Simple, but slower due to carry propagation

✅ Carry Lookahead Adder (CLA)
->Faster alternative to ripple adder
->Implements generate and propagate logic
->Reduces delay with parallel carry calculation

✅ Carry Skip Adder
->Improves performance using carry-skip blocks
->Balances between ripple and CLA in complexity

✅ Barrel Shifter
->Performs logical shifts in one cycle
->Useful in DSP and arithmetic pipelines

✅ Zero and One Detectors
->Outputs 1 if all bits are zero or one, respectively
->Used in status flag generation in ALUs

---
🧮 Memory & Registers

✅ Registers
->Single-bit and multi-bit registers
->With/without enable and reset
->Includes IO register and access-controlled versions

✅ SRAM & RAM Modules
->1D and 2D RAMs (8x64, 16x16, 128x256 etc.)
->With and without enable, read/write control
->Dual-port RAM for simultaneous access

✅ FIFO
->Two versions: push/pop and rd/wr logic
->Useful in buffering and inter-module communication

✅ 4-Way Set Associative Cache
->Demonstrates cache memory logic
->Includes tag comparison and memory allocation logic

---
🔁 Sequential Circuits & FSMs

✅ Johnson Counter (using FSM)
->Rotating shift counter with a pattern
->Implemented using a finite state machine


✅ Sequence Detector (FSM)
->Detects specific binary sequences
->Uses Mealy or Moore state transition diagrams


✅ LFSR (Linear Feedback Shift Register)
->Pseudo-random number generator
->Used in scrambling, error checking, etc.

---
🛠 Tools & Simulation

Language: Verilog HDL

Tools: Xilinx Vivado, ModelSim
