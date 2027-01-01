# SWYNEX Task 4 – Simulation Report

## 1. Objective
To document timing assumptions and simulation results for the digital controller.

## 2. Design Description
The controller uses four inputs:
- Reset
- Enable
- Input A
- Input B

It produces one output: Output Y.

## 3. Logic Expression

Y = (~Reset) & Enable & Input_A & Input_B

## 4. Simulation Setup
- HDL: Verilog
- Simulator: Icarus Verilog
- Timescale: 1 ns / 1 ps
- Test interval: 10 ns per vector
- Total binary combinations: 16

## 5. Expected Results
Output Y is HIGH only when Reset is LOW and all three other conditions are HIGH.

## 6. Timing Observation
Each input combination is applied for 10 ns.
The output is observed after each interval.
The design is combinational and does not use a clock.

## 7. Simulation Results
The 16 binary input combinations are checked against their expected outputs.

Results will be recorded after running the Task 4 testbench.

## 8. Limitations
- Simulation only.
- No physical hardware testing.
- No measured propagation delay.
- No physical timing signoff.

## 9. Conclusion
The simulation documents the functional behaviour and timing assumptions of the digital controller.
