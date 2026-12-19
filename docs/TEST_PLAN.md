# Test Plan — OrangeHRM Manual Functional Testing

## 1. Document control
| Field | Value |
|---|---|
| Project | Week 1 Mini Project — Manual Testing |
| Application | OrangeHRM Open Source Demo |
| Prepared by | Siva Sankar |
| Version | 1.0 |
| Planned test cases | 35 |
| Status | Planned; execution pending |

## 2. Objective
Verify accessible OrangeHRM workflows against their visible expected behavior, identify reproducible functional defects, and document results with screenshots.

## 3. Application
Login URL: https://opensource-demo.orangehrmlive.com/web/index.php/auth/login
Use only credentials currently displayed or officially provided by the demo. Record the application version if visible.

## 4. Scope
**In scope:** login/logout, login validation, dashboard, navigation, PIM/employee list, search and reset, employee forms and required-field validation where permitted, Leave and Recruitment page access and available filters, browser navigation, basic responsive layout and usability.

**Out of scope:** penetration testing, vulnerability scanning, brute-force attempts, load/stress/DoS testing, destructive testing, paid features, backend/API/database testing and use of real personal data.

**Safety:** OrangeHRM's vulnerability disclosure policy excludes its hosted demo from authorized security testing. Keep this project to ordinary functional checks. Security testing, if required, must be on a self-hosted instance you own and are authorized to test. Policy: https://orangehrm.com/security/opensource/OrangeHRM-Vulnerability-Disclosure-Policy-Opensource.pdf

## 5. Test strategy
Manual black-box testing using positive, negative, field-validation, navigation and exploratory checks. Follow each case in order. Record actual results, status, date and evidence. Reproduce suspected defects where practical before reporting.

## 6. Environment
| Component | Planned value |
|---|---|
| OS | Windows 11; record actual version |
| Browser | Chrome; record exact version |
| Application | OrangeHRM public demo |
| Network | Stable internet |
| Viewport | Desktop; repeat selected checks at mobile width |
| Test data | Demo account and synthetic values only |

## 7. Entry criteria
- Demo login page is reachable.
- Current demo credentials are available.
- Browser and internet work.
- Test cases and safe test data are ready.

## 8. Exit criteria
- Every test case has a status.
- Actual observations are recorded for executed cases.
- Blocked/Not Applicable cases have reasons.
- Verified defects have reproduction steps and evidence.
- Execution totals and final conclusion are completed.

## 9. Deliverables
Test plan, 35 test cases, completed execution log, verified bug reports (if any), screenshot evidence and final summary.

## 10. Roles
Tester: prepare data, execute tests, capture evidence and report defects. Reviewer: review coverage, results and defect clarity.

## 11. Risks and mitigation
| Risk | Mitigation |
|---|---|
| Credentials change | Use current demo-provided credentials; record access blocker |
| Shared data resets | Avoid depending on persistent data; capture evidence promptly |
| Restricted module | Mark Blocked/Not Available with reason |
| UI changes | Record date and version; update steps if needed |
| Accidental shared-data changes | Avoid destructive actions and unsafe record creation |

## 12. Sign-off
The final conclusion must reflect actual executed evidence. Do not claim the application is defect-free if tests remain blocked or unexecuted.
