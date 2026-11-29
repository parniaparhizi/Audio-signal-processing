# 10-bit Single-Cycle CPU for EV Battery Management

A digital logic project implementing a **10-bit single-cycle processor** in **Digital** to demonstrate a simple electric-vehicle battery charging and discharging controller.

## Project overview

The processor design includes an instruction ROM, program counter, register file, ALU, control logic, and conditional branching. A small stored program is intended to manage a battery-charge cycle using threshold-based decisions.

The assignment specifies:
- Initial battery level: **80 units**
- Discharge rate: **4 units per time step**
- Recharge trigger: battery level **below 20 units**
- Charging rate: **6 units per time step**
- Stop charging at **90 units**, then return to discharge mode

These levels and rates are part of the **educational simulation**, not a physical battery-management model.

## Files

| File | Description |
| --- | --- |
| `myproj.dig` | Digital circuit project (processor implementation) |
| `assets/program-code.jpeg` | Provided image of the project program/code |
| `docs/project-specification.pdf` | Original course assignment (Persian) |

## How to open

1. Install **Digital**, the digital logic simulator by H. Neemann.
2. Open `myproj.dig` in Digital.
3. Inspect the ROM contents and control signals, then run the circuit with the simulator controls.
4. Observe the battery-related register values and the display outputs during execution.

> **Verification note:** The circuit file and project assets were inspected, but the circuit was not executed in Digital here. End-to-end functional behavior has therefore not been independently verified.

## Circuit components

The submitted `.dig` file includes a ROM, register file, program counter, arithmetic units, comparators, multiplexers, clock and output displays.

## Program image

![Project code](assets/program-code.jpeg)

## Context

Course project in computer architecture / digital systems at Sharif University of Technology.
