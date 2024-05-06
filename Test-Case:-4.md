| Test Case ID | SPS-04 |
|--------------|--------|
| Test Case Description | LSTM model selection |
| Created By | Vamshi Gunnala |
| Reviewed By | Naga Jyothi Dronamraju |
| Version | 1.0 |
| QA Tester’s Log | LSTM model selection by Vamsi |
| Tester's Name | Vamsi |
| Date Tested | May 3, 2024 |
| Test Case (Pass/Fail/Not Executed) | Pass |

| S # | Prerequisites: | S # | Test Data |
|-----|----------------|-----|-----------|
| 1   | Access to System | 1   | Selecting LSTM model |
| 2   |                | 2   | Selecting incorrect model |
| 3   |                | 3   | Providing invalid input |

Test Scenario: Verify the selection of the LSTM model

| Step # | Step Details              | Expected Results           | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|---------------------------|-----------------------------|----------------|----------------------------------------|
| 1      | Select LSTM model   | The selected model is the LSTM model | As Expected    | Pass  |
| 2      | Select incorrect model   | Error message displayed indicating incorrect model selected | As Expected    | Pass  |
| 3      | Provide invalid input   | Error message displayed indicating invalid input | As Expected    | Pass  |
