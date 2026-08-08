# Universal Shift Register Using Verilog HDL

## About

This project implements a **4-bit Universal Shift Register** using Verilog HDL.

A Universal Shift Register is a sequential circuit that can perform multiple operations such as:

* Hold data
* Shift right
* Shift left
* Parallel load

## Operation Selection

The `sel` input selects the required operation.

| `sel` | Operation     |
| :---: | ------------- |
|  `00` | Hold          |
|  `01` | Shift Right   |
|  `10` | Shift Left    |
|  `11` | Parallel Load |

## Working

### Hold

```text
Q → Q
```

The existing data remains unchanged.

### Shift Right

```text
serial_right → Q3 Q2 Q1 Q0
```

Example:

```text
1010 → 1101
```

### Shift Left

```text
Q3 Q2 Q1 Q0 ← serial_left
```

Example:

```text
1101 → 1010
```

### Parallel Load

All four bits are loaded simultaneously.

```text
parallel_in = 1100
Q = 1100
```

## Inputs

* `clk` – Clock signal
* `reset` – Active-high reset
* `sel[1:0]` – Operation selection
* `serial_right` – Serial input for right shift
* `serial_left` – Serial input for left shift
* `parallel_in[3:0]` – Parallel data input

## Output

* `q[3:0]` – 4-bit register output

## Project Structure

```text
Universal-Shift-Register/
│
├── universal_shift_register.v
├── universal_shift_register_tb.v
└── README.md
```

## Simulation Output

```text
Time=0  | Reset=1 | Sel=00 | Q=0000
Time=10 | Reset=0 | Sel=11 | Q=1010
Time=20 | Reset=0 | Sel=00 | Q=1010
Time=30 | Reset=0 | Sel=01 | Q=1101
Time=40 | Reset=0 | Sel=10 | Q=1010
Time=50 | Reset=0 | Sel=11 | Q=1100
Time=60 | Reset=1 | Sel=11 | Q=0000
```

## Tools Used

* Verilog HDL
* Icarus Verilog
* GTKWave
* ModelSim
* Vivado

## Applications

Universal Shift Registers are used in:

* Data storage
* Serial-to-parallel conversion
* Parallel-to-serial conversion
* Data transfer
* Digital communication
* FPGA projects
* Digital systems

## Learning Outcome

This project demonstrates:

* Shift register operations
* Serial data transfer
* Parallel data loading
* Multiplexer-based selection
* Sequential logic design
* Verilog RTL coding
* Testbench verification

