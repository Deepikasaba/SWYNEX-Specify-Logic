# Task 1 – Specify Logic

## 1. Objective
To specify and validate the logic of a simulated digital controller.

## 2. Methodology
- Analysed the supplied practice dataset.
- Identified input and output signals.
- Defined the Boolean expression.
- Created the truth table.
- Recorded assumptions and decisions.
- Performed validation using test cases.

## 3. Results
The controller output is HIGH only when:
- reset = 0
- enable = 1
- input_a = 1
- input_b = 1

## 4. Validation
Three additional validation cases were documented:
- Normal input
- Missing or empty input
- Constraint violation

## 5. Limitations
The supplied dataset does not contain clock timing,
propagation delay or reset recovery information.

## 6. Conclusion
The digital controller logic was specified,
documented and validated against the available
practice dataset.
