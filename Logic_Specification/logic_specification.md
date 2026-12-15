# Task 1 – Logic Specification

## 1. Project Overview

**Project Name:** Digital Controller (Simulated)

**Task:** Specify Logic

The objective of this task is to define and validate the logical behaviour of a simulated digital controller using the supplied practice dataset.

## 2. Input and Output Signals

| Signal | Type | Description |
|---|---|---|
| reset | Input | Active-HIGH reset signal |
| enable | Input | Active-HIGH enable signal |
| input_a | Input | First binary input |
| input_b | Input | Second binary input |
| output | Output | Controller output |

## 3. Functional Requirements

1. When reset = 1, the output must be LOW.
2. When reset = 0 and enable = 0, the output must be LOW.
3. When reset = 0 and enable = 1, the output depends on input_a and input_b.
4. The output must be HIGH only when both input_a and input_b are HIGH.
5. For all other valid binary input combinations, the output must be LOW.

## 4. Boolean Expression

The specified logic is:

**Y = NOT(reset) AND enable AND input_a AND input_b**

Where:
- Y represents the output.
- reset is the active-HIGH reset input.
- enable is the active-HIGH enable input.
- input_a and input_b are binary data inputs.

## 5. Truth Table

| reset | enable | input_a | input_b | output |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 |

## 6. Assumptions and Decisions

1. Reset is considered active HIGH.
2. Enable is considered active HIGH.
3. Input_a and input_b accept binary values 0 and 1.
4. Reset has priority over enable and data inputs.
5. The controller is treated as combinational logic because no clock behaviour is specified in the supplied dataset.
6. Missing or non-binary input values are rejected, with output forced LOW as an additional fail-safe assumption.

## 7. Validation Approach

The supplied practice dataset contains 16 binary input combinations.

The expected output is compared against the calculated output for every test combination.

Additional validation cases are documented separately:
- Normal input.
- Missing or empty input.
- Constraint violation.

## 8. Limitations

- The dataset contains only 16 binary test combinations.
- No clock frequency or timing information is provided.
- Propagation delay and reset recovery behaviour are not specified.
- Invalid-input handling is an additional fail-safe assumption and is not established by the supplied binary dataset.

## 9. Conclusion

The digital controller logic has been specified using a Boolean expression and a complete 16-row truth table. The defined behaviour ensures that the output becomes HIGH only when reset is LOW, enable is HIGH, and both data inputs are HIGH. The logic is documented for validation and reproducibility.
