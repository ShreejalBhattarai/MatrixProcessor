# Execution FSM-Based Processor Subsystem

This repository contains a hardware design for a **modular processor subsystem** implemented in **SystemVerilog**.  
The architecture is based on a **centralized finite state machine (FSM)** that manages instruction execution, memory access, ALU operations, and writeback over a shared **256-bit bus**.

The system integrates multiple computational modules, including a **4×4 matrix co-processor** and an **integer arithmetic unit**, executing a programmable sequence of operations defined in instruction memory.

This is an individual course project (Fall 2025) built on instructor-provided starter code by Mark W. Welker. `Top.sv`, `testBench.sv` and `Instruct.sv` come from the course, and `IntAlu.sv` is based on a course template. The main work here is the execution FSM (`execution_state_machine.sv`) and the matrix ALU (`MatrixALU.sv`).

---

## Features

### Central Execution Engine
A synchronous 16-state FSM controls the instruction lifecycle:
- Instruction fetch and decode  
- Operand request and dispatch  
- ALU invocation  
- Writeback  
- Program counter update  

**Branches are not implemented yet.** `BEQ` and `BLT` opcodes are defined in `params.vh`, but the program counter only increments.

---

### 256-Bit Shared Data Bus
- Active-low read and write signaling  
- 16-bit address bus (upper bits used for module ID)  
- Tri-state arbitration ensures a single active driver at any time  

---

### Matrix Co-Processor
Operates on **4×4, 16-bit matrices** packed into 256-bit words.

**Supported Operations:**
- Matrix multiply  
- Scalar multiply by an immediate operand (`MScaleImm`)  
- Add / Subtract  
- Transpose  

Results are written back to the shared bus when addressed.

---

### Integer ALU
Performs arithmetic on **16-bit scalar values**.

**Supported Operations:**
- Add  
- Subtract  
- Multiply  
- Divide  

---

### Memory and Register Organization
- Main memory with 256-bit entries  
- Internal register file with synchronous updates  
- Instruction ROM preloaded with a test program  

---

## Instruction Flow

The test program in `params.vh` contains matrix, integer and branch instructions. The FSM runs them in order. Branch opcodes do not change the program counter.

---

## Verification and Known Issues

`Top.sv` compares main memory and the internal registers with expected values when it sees the stop instruction on the bus. The design does not implement everything the test program needs yet:

- **Missing source file:** `MainMem.sv` is not in this repository, so the project does not build from a fresh clone. The original compile script and `Final_Project.xpr` point to `../Projects/Final_Project/MainMem.sv`.
- **Matrix result readback:** `MatrixALU.sv` clears `packed_result` on every clock instead of loading it from `matrix_result`, so matrix results read back as zero.
- **Branches:** `BEQ` and `BLT` are not implemented.
- **`MScale` (opcode `06`):** defined in `params.vh` but not handled in `MatrixALU.sv`.
- **Stop instruction:** the FSM compares the 8-bit opcode with the full 32-bit stop instruction, so it never halts.

The project report describes the intended design, including branches, which the code does not fully match yet.

---

## Directory Structure

```
Final_Project.srcs/sources_1/new/
  Top.sv                       top module and memory check (course code)
  testBench.sv                 clock and reset (course code)
  Instruct.sv                  instruction memory (course code)
  execution_state_machine.sv   execution FSM
  MatrixALU.sv                 matrix ALU
  IntAlu.sv                    integer ALU (from a course template)
  params.vh                    addresses, opcodes and test program
Final_Project.xpr              Vivado project (some paths point outside the repo)
Final_Project_Report.pdf       project report
architecture.pdf               block diagram
waveform.pdf                   simulation waveform
```
