# Task 2: Automated Validation Checks

Each check runs automatically in the CI pipeline on every push and pull request.

Note: The Actual result and Pass/Fail columns come from an example pipeline run (commit a3f9c21). One failure is included on purpose to show how failed conditions are reported.

| Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
| --- | --- | --- | --- | --- |
| Functional correctness (FC-1) | Unit test test_publish_requires_consent: try to publish interviews with consent PENDING, DENIED and NULL, then with GRANTED (pytest). | Publish fails for PENDING, DENIED and NULL. It succeeds only for GRANTED. | Publish was rejected for all three non-granted cases and succeeded for GRANTED. | Pass |
| Functional correctness (FC-2) | Unit test test_reject_incomplete_interview: submit 5 records, each missing one mandatory field. | All 5 are rejected with an error naming the missing field. 0 records saved. | 4 records were rejected. The record with missing recording_date was saved. | Fail |
| Reliability (REL-1) | Integration test test_malformed_input_handling: send empty strings, invalid date, unsupported file type and a 10,000-character text. | Every request returns HTTP 400 or 422 with a readable message. No HTTP 500, no crash. | All malformed requests returned HTTP 422 with clear messages. | Pass |
| Reliability (REL-2) | Regression suite: pytest tests/ on every commit. | 100% of regression tests pass. | 142 of 143 tests passed. The only failure is the FC-2 test. | Fail |
| Performance (PERF-1) | Load test test_search_performance: seed 10,000 interviews, run 200 keyword searches, measure response time. | p95 is 2.0 s or less. Average is 1.0 s or less. | p95 = 1.34 s, average = 0.62 s. | Pass |
| Security (SEC-1) | Integration test test_public_search_excludes_private: seed 50 public and 50 private interviews, run anonymous searches. | 0 private or unpublished interviews in any result. | 0 private results returned. | Pass |
| Security (SEC-2) | Access-control test test_unauthorized_access_denied: anonymous request for a private interview and anonymous call to POST /admin/publish. | Private record returns 403 or 404. Admin call returns 401 or 403. | Private record returned 404. Admin call returned 401. | Pass |
| Maintainability (MNT-1) | Static analysis: flake8 (lint), radon cc (complexity), pytest --cov --cov-fail-under=80. | 0 lint errors, complexity 10 or less, coverage of at least 80%. | 0 lint errors, highest complexity 8, coverage 86%. | Pass |
| Usability (USE-1) | Run axe-core on public search and admin pages, and assert validation messages contain the field name. | 0 critical accessibility violations. All messages name the field. | 0 critical violations. All checked messages name the field. | Pass |

## Summary of the Example Run

| Metric | Value |
| --- | --- |
| Checks executed | 9 |
| Passed | 7 |
| Failed | 2 (FC-2 and REL-2, caused by the same defect) |
| Pipeline outcome | Failed (merge blocked until FC-2 is fixed) |

## Example CI Configuration (GitHub Actions)

```yaml
name: continuous-validation
on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -r requirements.txt pytest pytest-cov pytest-benchmark flake8 radon

      - name: Lint and complexity (MNT-1)
        run: |
          flake8 src/
          radon cc src/ -n C

      - name: Run validation tests with coverage
        run: |
          mkdir -p reports
          pytest tests/ --cov=src --cov-fail-under=80 \
            --junitxml=reports/results.xml \
            --cov-report=xml:reports/coverage.xml

      - name: Record version and write summary
        if: always()
        run: |
          echo "commit: ${{ github.sha }}" > reports/validation_report.txt
          echo "status: ${{ job.status }}" >> reports/validation_report.txt

      - name: Preserve evidence
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: validation-evidence-${{ github.sha }}
          path: reports/
          retention-days: 90
```
