# VLSI Design Internship – Task 01: Specify Logic

## Objective
Specify and verify a simple digital controller using the supplied fictional practice data.

## Inputs
- reset: active-high reset input (0 or 1)
- enable: enable input (0 or 1)
- input_a: binary input A (0 or 1)
- input_b: binary input B (0 or 1)
- expected_output: supplied expected output (0 or 1)

`case_id` is a synthetic identifier and is preserved as text.

## Logic specification
The output is 1 only when reset=0, enable=1, input_a=1 and input_b=1.

Boolean expression: `Y = NOT(reset) AND enable AND input_a AND input_b`.

## Clock and reset assumptions
The supplied task does not define clock/reset timing. For this solution, reset is assumed active-high and synchronous, sampled on the rising edge of the clock. At a rising edge with reset=1, Y is set to 0. Otherwise, Y is assigned the combinational expression above. The supplied CSV has no clock field, so the 16-row truth table describes the input/output function evaluated at the sampling edge; it does not validate timing behavior.

## Validation and results
See `validation_results.csv` for three cases: one normal case from the supplied data and two clearly labeled synthetic cases (missing input and out-of-range binary value). Invalid/missing binary inputs are rejected and no logic output is calculated.

See `working_output.csv` for all 16 original practice cases with calculated `observed_output` and PASS/FAIL comparison. The supplied `expected_output` values are retained.

## Files
- `original_practice-data.csv`: unchanged supplied input
- `original_data-dictionary.csv`: unchanged field definitions
- `original_validation-template.csv`: unchanged supplied template
- `truth_table.csv`: complete 16-combination truth table
- `working_output.csv`: calculated results for supplied practice data
- `validation_results.csv`: validation cases, expected/observed results and evidence

## Tools
CSV files can be opened in Microsoft Excel or LibreOffice Calc. Python/pandas was used to calculate and compare outputs.

## Limitations
This is a logic-specification exercise, not physical VLSI implementation or chip fabrication. Clock/reset timing is an explicit assumption because it is not defined in the task files. Synthetic validation cases are illustrative and are not part of the original practice data.
