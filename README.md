# XNOR Gate Design Using Verilog

## Project Overview
This project implements a 2-input XNOR gate using Verilog HDL.

The design demonstrates basic combinational logic design and functional verification using a Verilog testbench.

## Design Specifications
- **Design:** 2-Input XNOR Gate
- **Language:** Verilog HDL
- **EDA Tool:** Xilinx Vivado
- **Design Type:** Combinational Logic

## Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## Project Files
- `xnor_gate.v` – RTL design.
- `xnor_gate_tb.v` – Testbench for functional verification.

## Logic Expression

`Y = ~(A ^ B)`

## Verification
A Verilog testbench is included to apply all possible input combinations and observe the output.

## Learning Outcomes
- Understanding XNOR gate operation.
- Understanding exclusive NOR logic.
- RTL coding using Verilog HDL.
- Writing basic Verilog testbenches.
- Functional simulation using Vivado.

## Author
Sosanka Saikia

B.Tech Electronics and Communication Engineering (ECE)
