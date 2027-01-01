# Task 4 – Timing Assumptions

## 1. Project Overview
This project documents timing and simulation results for a digital controller developed as part of the SWYNEX VLSI Design Internship.

## 2. Design Type
- Design: Digital Controller
- Logic type: Combinational
- Clock: Not used
- Reset: Active HIGH
- Enable: Active HIGH

## 3. Timing Assumptions
- Simulation timescale: 1 ns / 1 ps
- Each test vector is applied for 10 ns.
- Output is checked after each 10 ns interval.
- No clock period or frequency is defined.
- No physical propagation delay is claimed.

## 4. Boolean Expression

Y = (~Reset) & Enable & Input_A & Input_B

## 5. Expected Behaviour
Output Y becomes HIGH only when:
- Reset = 0
- Enable = 1
- Input A = 1
- Input B = 1

For all other binary combinations, output Y is LOW.

## 6. Limitations
- Results are from digital simulation only.
- No physical hardware measurements were performed.
- No timing signoff or silicon-level delay analysis was performed.
- The 10 ns interval is a testbench observation interval, not a measured circuit delay.
