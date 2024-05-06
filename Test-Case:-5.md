| Test Case ID | SPS-05 |
|--------------|--------|
| Test Case Description | Data partitioning into training and testing sets |
| Created By | Kelifa KC |
| Reviewed By | Naga Jyothi Dronamraju |
| Version | 1.0 |
| QA Tester’s Log | Data partitioning into training and testing sets by Naga Jyothi Dronamraju |
| Tester's Name | Kelifa KC |
| Date Tested | May 2, 2024 |
| Test Case (Pass/Fail/Not Executed) | Pass |

| S # | Prerequisites: | S # | Test Data |
|-----|----------------|-----|-----------|
| 1   | Access to System | 1   | Randomly partitioned data |
| 2   |                | 2   | Unequally partitioned data |
| 3   |                | 3   | Small dataset for partitioning |

Test Scenario: Test the partitioning of data into training and testing sets

| Step # | Step Details              | Expected Results           | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|---------------------------|-----------------------------|----------------|----------------------------------------|
| 1      | Randomly partition data into training and testing sets   | Data partitioned correctly with appropriate sizes for training and testing sets | Pass    | Pass  |
| 2      | Unequally partition data into training and testing sets   | Error message displayed indicating unequal partitioning of data | Pass    | Pass  |
| 3      | Partition small dataset into training and testing sets   | Data partitioned correctly even with a small dataset | Pass    | Pass  |
