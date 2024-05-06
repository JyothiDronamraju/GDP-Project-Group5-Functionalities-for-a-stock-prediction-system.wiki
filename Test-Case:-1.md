| Test Case ID | SPS-01 |
|--------------|--------|
| Test Case Description | System authenticates correct credentials |
| Created By | Aarthi Reddy Tumu |
| Reviewed By | Naga Jyothi Dronamraju|
| Version | 1.0 |
| QA Tester’s Log | System authenticates correct credentials by Aarthi |
| Tester's Name | Aarthi Reddy Tumu |
| Date Tested | May 1, 2024 |
| Test Case (Pass/Fail/Not Executed) | Pass |

| S # | Prerequisites: | S # | Test Data |
|-----|----------------|-----|-----------|
| 1   | Access to Chrome Browser | 1   | Userid = admin |
| 2   |                | 2   | Password = admin |

Test Scenario: Verify on entering valid userid and password, the customer can login

| Step # | Step Details              | Expected Results           | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|---------------------------|-----------------------------|----------------|----------------------------------------|
| 1      | Navigate to Menu          | Site should open           | As Expected    | Pass                                   |
| 2      | Enter Userid & Password   | Credential can be entered | As Expected    | Pass                                   |
| 3      | Click Submit              | Customer is logged in      | As Expected    | Pass                                   |
| 4      | Enter invalid Userid & Password   | Error message displayed indicating invalid credentials | As Expected    | Pass                                   |
| 5      | Leave both username and password fields empty | Error message displayed indicating required fields | As Expected    | Pass |
