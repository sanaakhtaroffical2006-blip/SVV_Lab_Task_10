# SVV_Lab_Task_10
# SVV-Continuous-Validation-Oral-History

**Lab:** Continuous Validation Evidence in CI Pipelines
**Role:** Software Quality Validation Engineer
**System under validation:** Digital Oral History Archive

## Scenario Summary

The Digital Oral History Archive stores interview recordings, manages publication permissions, and publishes approved interviews to the public. The organization reported these quality problems:

1. Interviews can be published without the interviewee's permission.
2. Private interviews can appear in public search results.
3. Incomplete interview records are accepted.
4. Searching a large number of interviews is too slow.
5. Code changes sometimes introduce unexpected failures.

To address them, every code push triggers a CI pipeline that runs automated quality checks and preserves evidence of the results.

## Repository Contents

| File | Description |
| --- | --- |
| `README.md` | Overview of the lab and repository |
| `Task1_Validation_Criteria.md` | Measurable quality criteria |
| `Task2_Automated_Validation_Checks.md` | Automated checks with an example pipeline run |
| `Task3_Continuous_Validation_Evidence.md` | Evidence preserved on every pipeline execution |

## How the Problems Map to Quality Attributes

| Reported problem | Quality attribute | Task 1 criterion |
| --- | --- | --- |
| Published without permission | Functional correctness | FC-1 |
| Private interviews in public search | Security | SEC-1, SEC-2 |
| Incomplete interview information accepted | Functional correctness / Reliability | FC-2, REL-1 |
| Slow search over many interviews | Performance | PERF-1 |
| Changes cause unexpected failures | Reliability / Maintainability | REL-2, MNT-1 |

## Pipeline Flow

Developer push / pull request
-> Checkout code and install dependencies
-> Lint, coverage and unit tests
-> Integration, security and performance tests
-> Generate validation report and record commit ID
-> Upload artifacts (kept for every run)
-> Pass / Fail gate
