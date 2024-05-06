| Test Case ID | SPS-02 |
|--------------|--------|
| Test Case Description | System rejects incorrect credentials |
| Created By | Naga Jyothi Dronamraju |
| Reviewed By | Naga Jyothi Dronamraju|
| Version | 1.0 |
| QA Tester’s Log | System rejects incorrect credentials by Jyothi |
| Tester's Name | Naga Jyothi Dronamraju |
| Date Tested | May 2, 2024 |
| Test Case (Pass/Fail/Not Executed) | Pass |

| S # | Prerequisites: | S # | Test Data |
|-----|----------------|-----|-----------|
| 1   | Access to System | 1   | Userid = valid username, incorrect password |
| 2   |                | 2   | Userid = invalid username |
| 3   |                | 3   | Userid = long string input, Password = long string input |

Test Scenario: Verify that the system rejects incorrect credentials

| Step # | Step Details              | Expected Results           | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|---------------------------|-----------------------------|----------------|----------------------------------------|
| 1      | Enter Userid & Incorrect Password   | Error message displayed indicating incorrect credentials | As Expected    | Pass  |
| 2      | Enter Invalid Username   | Error message displayed indicating invalid username | As Expected    | Pass  |
| 3      | Enter Long String Inputs for Username and Password   | Error message displayed indicating invalid input or maximum input length exceeded | As Expected    | Pass  |
