# RV32I CPU (TL-Verilog)
A single-cycle RV32I CPU implemented in TL-Verilog, focusing on understanding CPU microarchitecture and RISC-V execution flow.
This project was built as part of a RISC-V CPU design exercise and demonstrates a working
instruction fetch, decode, execution, and branch mechanism.

## ✨ Features
- RV32I base instruction support (partial)
- Single-cycle CPU architecture
- Instruction Fetch and Program Counter logic
- Immediate generation (I, S, B, U, J types)
- Register file (32 × 32-bit)
- Arithmetic Logic Unit (ADD, ADDI)
- Branch instructions (BEQ, BNE, BLT, BGE, BLTU, BGEU)
- Integrated Makerchip testbench (`m4+tb`)
- Simulation passes successfully (`Simulation PASSED`)

## 🧪 Testing
The CPU is tested using Makerchip’s built-in testbench.
- The test program executes a sequence of instructions
- Correct execution results in register x30 = 1
- Successful execution is reported as: Simulation PASSED!!!
Waveform and visualization tools (VIZ) were used for debugging and verification.

## 📊 Visualization
Makerchip’s visualization tools were used to inspect:
- Program Counter updates
- Register file reads and writes
- ALU operations
- Branch decisions
![CPU Visualization](screenshots/viz.png)
*(Visualization screenshot from Makerchip VIZ)*

## 🛠️ Tools & Technologies
- TL-Verilog
- Makerchip
- RISC-V RV32I ISA
- Verilator (via Makerchip)

## 📌 Project Status
✔ Core functionality implemented  
✔ Branch logic verified  
🚧 Load/Store and full RV32I support not yet implemented

## 🚀 Future Work
- Implement remaining RV32I instructions
- Add load/store memory support
- Introduce pipelining
- Improve test coverage

## 🧠 What I Learned
This project helped me understand how high-level ISA concepts translate into
hardware logic, including PC control flow, instruction decoding, and branch execution.
I also gained experience debugging hardware designs using simulation and visualization tools.

## 👩‍💻 Author
Bermet Egimbaeva