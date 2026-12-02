# Task 3: Continuous Validation Evidence

Saved automatically on every pipeline run (as pipeline artifacts).

| Evidence required | Information to be recorded | Example (sample run) |
|---|---|---|
| Validation test results | Number of tests passed and failed | 9 passed, 1 failed (`results.xml`) |
| Quality check outcomes | Quality criteria satisfied or not satisfied | Functional, Reliability, Security, Maintainability, Usability: satisfied. Performance: not satisfied |
| Failed validation conditions | Details of unsuccessful validation checks | T7: search of 10,000 interviews took 3.4 s, limit is 2 s |
| Software version | Git commit identifier | `a1b2c3d` |
| Pipeline execution status | Successful or failed | Failed |
| Validation report | Overall validation summary | `validation_report.md`: 10 checks, 90% pass, 1 failure, merge not allowed |

## Also useful to record
- Date and time of the run
- Branch name and author
- Coverage percentage and lint output
