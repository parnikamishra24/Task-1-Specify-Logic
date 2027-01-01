# Task 01: Specify logic

## Truth table
Y = NOT reset AND enable AND input_a AND input_b, sampled at the rising edge of clk.
X means either value.

| reset | enable | input_a | input_b | Y after edge |
|---|---|---|---|---|
| 1 | X | X | X | 0 |
| 0 | 0 | X | X | 0 |
| 0 | 1 | 0 | X | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 |

All 16 rows are in `truth-table.csv`.

## Clock and reset assumptions
The supplied data has no clock or timing information, so these are design assumptions.
- Single clock; output registered on the rising edge.
- Reset is active-high, synchronous, and has priority over enable.
- Disabled means output 0, not hold.
- Inputs meet setup and hold times (the testbench changes them on the falling edge).
- Output is unknown before the first edge; apply reset at startup.

## Inputs
- `inputs/practice-data.csv`, `inputs/data-dictionary.csv`: supplied.
- `inputs/synthetic-invalid.csv`: synthetic rows S01 (blank enable) and S02 (reset=2), made to test rejection.

## Reproduce
Needs Python 3 and Icarus Verilog. Run `python3 run.py` from this folder.

## Workflow
practice-data.csv -> input checks -> test vectors -> Verilog simulation -> truth-table.csv, validation-results.csv, logs

## Results
See `validation-results.csv` and `evidence/`. The simulation covers all 16 rows plus a check that reset waits for the clock edge.

## Limitations
- Simulation only: no synthesis, timing analysis or hardware test.
- Input rejection (T02, T03) is done by the Python script, not by the circuit.
- The clock is 10 ns for simulation only and is not a performance claim.
