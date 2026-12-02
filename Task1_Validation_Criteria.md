# Task 1: Software Quality Validation Criteria

| Quality attribute | Validation criterion | Expected result |
|---|---|---|
| Functional correctness | An interview can be published only if interviewee consent is recorded. | Publishing without consent is blocked (100% of cases); with consent it is published. |
| Functional correctness | Interview status is "Private" or "Public". Public search must show only approved, public interviews. | 0 private interviews appear in public search results. |
| Reliability | Interview records must contain all required fields (title, interviewee name, date, consent status, recording file). | Incomplete records are rejected with an error; 0 incomplete records saved. |
| Reliability | All existing tests (regression suite) run after each code change. | 100% of regression tests pass; no new failures. |
| Performance | Search is run on a database of 10,000 interviews. | Search returns results in 2 seconds or less. |
| Security | Unauthenticated or non-admin users try to access private interviews or publish them. | Access denied (HTTP 401/403) in 100% of attempts. |
| Maintainability | Automated test code coverage is measured. | Coverage is 80% or more. |
| Maintainability | Code style (lint) check is run. | 0 lint errors. |
| Usability | A user submits a form with missing fields. | Error message names the missing field(s) clearly. |
