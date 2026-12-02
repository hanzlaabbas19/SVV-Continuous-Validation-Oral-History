# Task 2: Automated Validation Checks

> Results below are from a sample pipeline run (commit `a1b2c3d`).

| ID | Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| T1 | Functional correctness | Unit test: publish interview with no consent | Publish blocked, error returned | Publish blocked | Pass |
| T2 | Functional correctness | Unit test: publish interview with consent | Interview becomes public | Interview became public | Pass |
| T3 | Functional correctness / Security | Integration test: search public site for a private interview | 0 private interviews in results | 0 found | Pass |
| T4 | Security | API test: non-admin user opens private interview URL | HTTP 403 | HTTP 403 | Pass |
| T5 | Reliability | Unit test: save interview with missing title/date/name | Record rejected, error shown | Record rejected | Pass |
| T6 | Reliability | Run full regression suite (all existing tests) | 100% pass | 100% pass | Pass |
| T7 | Performance | Load test: search 10,000 interviews | 2 seconds or less | 3.4 seconds | **Fail** |
| T8 | Maintainability | Coverage check (pytest-cov) | 80% or more | 84% | Pass |
| T9 | Maintainability | Lint check (flake8) | 0 errors | 0 errors | Pass |
| T10 | Usability | UI test: submit form with missing field | Message names the missing field | Message named the field | Pass |

**Summary:** 10 checks run, 9 passed, 1 failed (T7). Pipeline fails until search speed is fixed.
