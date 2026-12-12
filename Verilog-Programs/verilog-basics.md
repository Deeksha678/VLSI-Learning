# Verilog HDL Basics

## Introduction

Verilog HDL (Hardware Description Language) is used to design and describe digital electronic circuits. It helps engineers model and simulate digital systems.

## Basic Structure of Verilog

A Verilog program consists of modules, input ports, output ports and statements.

### Example: AND Gate

```verilog
module and_gate(
    input A,
    input B,
    output Y
);

assign Y = A & B;

endmodule
```

## Important Verilog Keywords

- `module` – Defines a design module.
- `input` – Declares input signals.
- `output` – Declares output signals.
- `wire` – Represents a connection.
- `reg` – Represents a variable used in procedural blocks.
- `assign` – Used for continuous assignment.
- `endmodule` – Ends a module.

## Types of Modelling

1. Gate-level modelling
2. Dataflow modelling
3. Behavioural modelling

## Applications

- Digital circuit design
- FPGA programming
- ASIC design
- Hardware simulation
- VLSI development

## Conclusion

Verilog HDL is an important language in VLSI engineering for designing and verifying digital circuits.
