# Task 1: Software Quality Validation Criteria

Each criterion is measurable: it has a defined check and a numeric or yes/no expected result that an automated test can verify.

| ID | Quality attribute | Validation criterion | Expected result |
| --- | --- | --- | --- |
| FC-1 | Functional correctness | Publish an interview whose consent_status is not GRANTED (pending, denied, or missing). | The publish request is rejected with an error and the interview stays UNPUBLISHED. Publishing with GRANTED succeeds. |
| FC-2 | Functional correctness | Submit an interview record with a missing mandatory field (title, interviewee name, recording date, recording file, or consent status). | The record is rejected with a validation error naming the missing field. Zero incomplete records are saved. |
| REL-1 | Reliability | Submit malformed input (empty strings, wrong date format, oversized or unsupported file type, special characters). | The system returns a controlled error message with no crash and no unhandled exception. Existing data is unchanged. |
| REL-2 | Reliability | Run the full regression suite (all previously passing tests) on every code change. | 100% of regression tests pass. Any previously working feature that now fails blocks the pipeline. |
| PERF-1 | Performance | Search a dataset of 10,000 interviews by keyword. | The 95th-percentile response time is 2 seconds or less. The average is 1 second or less. |
| SEC-1 | Security | Search the public archive as an anonymous user, with a dataset containing private and unpublished interviews. | 0 private or unpublished interviews appear in public search results. |
| SEC-2 | Security | Request a private interview directly by URL or ID as an anonymous user, and call the admin publish endpoint without logging in. | HTTP 403 or 404 for private records, and HTTP 401 or 403 for the unauthenticated admin call. No data is exposed. |
| MNT-1 | Maintainability | Run static analysis, linting and code coverage on the codebase. | Zero lint errors, line coverage of at least 80%, and no function with cyclomatic complexity above 10. |
| USE-1 | Usability | Check that error messages and form labels are clear and accessible (accessibility scan of the public search and admin pages). | Every validation error message names the field and the problem. The accessibility scan reports 0 critical violations. |

## Coverage of the Reported Problems

| Reported problem | Criteria that detect it |
| --- | --- |
| Published without permission | FC-1, SEC-2 |
| Private interviews in public search | SEC-1, SEC-2 |
| Incomplete information accepted | FC-2, REL-1 |
| Slow search | PERF-1 |
| Unexpected failures after code changes | REL-2, MNT-1 |
