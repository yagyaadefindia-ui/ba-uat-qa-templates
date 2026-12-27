# Bug Report & CI Triage Template

## Summary
[Concise one-line description of the defect and its impact]

## Details
- **Severity / Priority:** [Critical / High / Medium / Low]
- **Environment / Build:** [e.g., QA / UAT / Staging, build number, browser/OS]
- **Related Story / Ticket:** [e.g., PROJ-101]

## Reproduction Steps
1. [Navigate to ...]
2. [Perform action with specific test data ...]
3. [Observe the failure]

## Expected vs. Actual Result
- **Expected Result:** [What should happen according to acceptance criteria]
- **Actual Result:** [What actually occurred]

## Evidence & CI Triage Notes
- **Pipeline Link (Jenkins / Azure DevOps):** [URL to failing build or test run]
- **Error Log Excerpt:**
```text
[Paste relevant stack trace, HTTP status, or assertion failure]
```
- **Root-Cause Category:** [Product Defect / Test Script / Flaky Timing / Test Data / Environment]
- **Attachments:** [Screenshots, Playwright trace zip, HAR file, or screen recording]
