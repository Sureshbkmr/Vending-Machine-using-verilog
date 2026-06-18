# Vending Machine Controller (FSM Design)

## Description
A Verilog implementation of a Vending Machine controller using a Finite State Machine (FSM). The design manages coin inputs (e.g., 5, 10 units) and dispenses an item when the target amount is reached.

## Features
- Implements Mealy/Moore FSM logic.
- Handles coin accumulation and change calculation.
- Modular RTL design for easy scalability.

## Files
- `vending_machine.v`: Main FSM logic.
- `vending_machine.tb.v`: Testbench to simulate different coin insertion sequences.

## Verification Strategy
- Simulated using Icarus Verilog and visualized using GTKWave.
- Verified state transitions for various input combinations.

## FSM State Diagram
![FSM Diagram](Vending_FSM.png)

## Simulation Waveform
![Waveform](Vendingmachine_waveform.png)

## How to run
1. Clone the repository.
2. Compile: `iverilog -o sim vending_machine.v vending_machine_tb.v`
3. Run: `vvp sim`
4. Open the `.vcd` file in GTKWave.
