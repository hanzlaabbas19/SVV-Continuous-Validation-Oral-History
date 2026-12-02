# SVV-Continuous-Validation-Oral-History

Continuous software quality validation for the **Digital Oral History Archive**.

## Problem
- Interviews can be published without the interviewee's permission.
- Private interviews can appear in public search.
- Incomplete interview information is accepted.
- Searching many interviews is slow.
- Code changes sometimes cause unexpected failures.

## Approach
Every time a developer pushes code, the CI pipeline automatically:
1. Checks out the code and records the Git commit ID.
2. Runs lint, unit, security, regression, and performance checks.
3. Compares results with the quality criteria.
4. Saves test results, a validation report, and the pipeline status as evidence.
5. Fails the pipeline if any check fails.

## Files
| File | Content |
|------|---------|
| Task1_Validation_Criteria.md | Measurable quality criteria |
| Task2_Automated_Validation_Checks.md | Automated checks and sample results |
| Task3_Continuous_Validation_Evidence.md | Evidence saved on every pipeline run |
