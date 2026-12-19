# Test Execution Log and Bug Report

## 1. Environment record
| Field | Actual value |
|---|---|
| Tester | Siva Sankar |
| Execution date | Fill on test day |
| Operating system | Record actual version |
| Browser/version | Record exact version |
| Viewport | Record resolution |
| Application | https://opensource-demo.orangehrmlive.com/web/index.php/auth/login |
| Demo access | Available / Unavailable — choose actual |

## 2. Initial execution summary
| Status | Initial count |
|---|---:|
| Total planned | 35 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Applicable | 0 |
| Not Run | 35 |

These are template values, not test results. Update after execution.

## 3. Execution log
Use one row per case and record observed behavior.

| Test Case | Actual result / observation | Status | Date | Evidence file | Remarks |
|---|---|---|---|---|---|
| TC-001 to TC-035 | Pending execution | Not Run | — | — | Complete each row individually |

Allowed status values: Pass, Fail, Blocked, Not Applicable, Not Run.

## 4. Bug report template
Create a separate copy for every verified defect. Do not invent defects or IDs.

- Bug ID: BUG-001 (assign after discovery)
- Title: [Module] concise description
- Application/build: OrangeHRM demo; record version if visible
- Environment: OS, browser/version, viewport
- Related test case: TC-___
- Reported by: Siva Sankar
- Date: YYYY-MM-DD
- Severity: Critical / High / Medium / Low
- Priority: P1 / P2 / P3 / P4
- Status: New
- Preconditions: Required login/module/data state
- Test data: Synthetic, non-sensitive values only
- Steps to reproduce: 1. ... 2. ... 3. ...
- Expected result: What should happen
- Actual result: What actually happened
- Reproducibility: Always / Sometimes / Once; include attempts such as 3/3
- Evidence: evidence/screenshots/BUG-001.png
- Impact: User/business impact
- Notes: Relevant observations only

## 5. Severity guide
| Severity | Meaning |
|---|---|
| Critical | Core application unusable or major data integrity issue with no reasonable workaround |
| High | Major feature unavailable or key workflow cannot be completed |
| Medium | Feature partially works or incorrect behavior has a workaround |
| Low | Minor visual, wording or usability issue |

## 6. Priority guide
| Priority | Meaning |
|---|---|
| P1 | Fix immediately |
| P2 | Fix in next release/cycle |
| P3 | Fix when scheduled |
| P4 | Cosmetic/low urgency |

Severity measures impact; priority measures urgency.

## 7. Screenshot evidence checklist
- Capture the relevant application area and enough context to identify page/module.
- For a defect, capture the incorrect result and, if useful, the input/steps separately.
- Keep page context visible where possible.
- Never include passwords, session tokens, private employee data or confidential information.
- Save PNG files in evidence/screenshots/ with descriptive names.
- Link evidence from the relevant execution row or bug report.
- Preserve original evidence; do not alter screenshots to change what they show.

Suggested names: TC-001-login-page.png, TC-003-login-success.png, TC-011-dashboard.png, BUG-001-validation-message.png.

## 8. Final report template
Execution period: [start] to [end]

- Total test cases: 35
- Passed: [actual]
- Failed: [actual]
- Blocked: [actual]
- Not Applicable: [actual]
- Not Run: [actual]
- Verified defects: [actual]

### Summary
[Modules tested, successful workflows and key observations.]

### Defects
[List verified bug IDs, titles, severity and status. State no defects observed only if the full relevant test cycle was executed.]

### Limitations
[Unavailable modules, demo resets, credentials/access problems, shared-data restrictions or blockers.]

### Conclusion
[State whether the executed scope met expectations. Do not claim the whole application is defect-free; conclusion applies only to executed scope.]

## 9. Submission checklist
- [ ] Test plan reviewed.
- [ ] All 35 cases executed or assigned justified status.
- [ ] Actual results recorded.
- [ ] Failed cases reproduced and documented.
- [ ] Bug reports created only for verified defects.
- [ ] Screenshots saved and referenced.
- [ ] Execution totals verified.
- [ ] Final report completed.
- [ ] Repository access is available to reviewer.
