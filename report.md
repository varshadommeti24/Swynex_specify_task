# Task 01 Report – Specify Logic

## Result
The 16 supplied practice records were evaluated using `Y = NOT(reset) AND enable AND input_a AND input_b`. The calculated outputs match the supplied expected outputs for all 16 records.

## Truth-table conclusion
Only the combination reset=0, enable=1, input_a=1, input_b=1 produces Y=1. All other 15 combinations produce Y=0.

## Validation
V01 normal case: PASS. V02 missing input: correctly rejected. V03 non-binary input value 2: correctly rejected. See `validation_results.csv` for expected/observed results and evidence descriptions.

## Assumptions
Reset is assumed active-high and synchronous on the rising clock edge. The task did not specify timing behavior; this assumption must be confirmed with the supervisor if a different reset convention is required.
