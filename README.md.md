**TASK 01 – SPECIFY LOGIC**



**1. Project Objective**



The objective of this project is to specify and validate the logic of a simulated digital controller using the supplied practice dataset.



The project focuses on developing a Boolean logic expression, preparing a truth table, documenting assumptions and verifying the controller behavior through test cases.



**2. Tools Used**



\- LibreOffice Calc

\- CSV files for input and validation data

\- Text Editor for documentation



**3. Input and Output Signals**



**Input Signals**



|**Signal** |**Description** |
|-|-|
|Reset |Reset Control Input |
|Enable |Controller Enable Input |
|Input\_a  |First Logic Input|
|Input\_b|Second Logic Input|





**Output Signal**



|**Signal** |**Description** |
|-|-|
|Expected\_ output |Expected Controller Output|



**4. Logic Specification**



The controller produces a HIGH output only when reset is LOW, enable is HIGH, input\_a is HIGH and input\_b is HIGH.



&nbsp;Boolean Expression



Y = NOT(reset) AND enable AND input\_a AND input\_b



&nbsp;Logic Description



\- When reset = 1, output = 0.

\- When enable = 0, output = 0.

\- When input\_a = 0 or input\_b = 0, output = 0.

\- When reset = 0, enable = 1, input\_a = 1 and input\_b = 1, output = 1.



**5. Truth Table**



A complete 16-row truth table is provided in:



`Working\_Data/Truth\_table.xlsx`



The output becomes HIGH for only one input combination:



reset = 0, enable = 1, input\_a = 1, input\_b = 1.



All other combinations produce LOW output.



**6. Reset and Clock Assumptions**



\- Reset is assumed to be active HIGH.

\- Enable is assumed to be active HIGH.

\- Input signals accept binary values (0 and 1).

\- The controller is treated as combinational logic.

\- Clock behavior is not specified in the supplied dataset.

\- No synchronous or asynchronous reset timing is assumed.



**7. Validation Methodology**



Three validation cases were performed to demonstrate the controller logic.



|Test ID |Test Case |Expected Output |Observed Output |Status |
|-|-|-|-|-|
|T01 |Normal Input |1|1|Pass |
|T02 |Missing or Empty Input |0|0|Pass |
|T03 |Constraint Violation |0|0|Pass|





The missing-input and invalid-input cases use additional fail-safe validation rules.



The validation execution is available in:



`Working\_Data/validation\_execution.xlsx`



The validation results are available in:



`Validation/validation-results.csv`



**8. Validation Evidence**



A screenshot of the validation execution is saved in:



`Validation/Evidence/validation\_execution\_evidence.png`



The original 16 binary test combinations were also checked against the derived Boolean expression.



**9. Assumptions and Limitations**



\- Reset is active HIGH.

\- Input signals are expected to be binary.

\- Missing and non-binary inputs are rejected under the additional validation rules.

\- The supplied dataset contains 16 test combinations.

\- Clock frequency, propagation delay and timing characteristics are not provided.

\- No physical hardware implementation or timing simulation was performed.



**10. Conclusion**



The digital controller logic was specified using the supplied practice dataset.



The Boolean expression and complete truth table were documented. The logic was checked against all 16 supplied test combinations, and three additional validation scenarios were performed.



The results demonstrate the expected controller behavior under the documented assumptions and limitations.



**11. Project Folder Structure**



\- Original\_Data: Original supplied datasets and assignment documents.

\- Working\_Data: Working dataset, truth table, logic assumptions and validation execution.

\- Validation: Validation results and supporting evidence.

\- README.md: Project documentation.

