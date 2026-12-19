# OrangeHRM — Test Execution Log and Bug Report

Application: https://opensource-demo.orangehrmlive.com/web/index.php/auth/login  
Tester: Siva Sankar  
Execution date: 2026-12-19 (based on the testing session)  
Environment: Browser and operating-system versions were not recorded.  
Scope: Manual functional and navigation testing of the public OrangeHRM demo.

> **Execution integrity note:** This report maps observations to the original 35 test cases in `docs/TEST_CASES.md`. Some exploratory checks discussed during the session did not match the original test-case IDs. Those observations are recorded separately and are not falsely counted as completed formal test cases. The public demo appeared to change its employee/account data between sessions; this is recorded as an environment limitation, not automatically classified as a product defect.

## 1. Execution summary

| Status | Count |
|---|---:|
| Passed | 29 |
| Failed | 0 |
| Blocked | 0 |
| Not Applicable | 0 |
| Not Run | 6 |
| **Total planned** | **35** |

TC-004 is marked Pass based on the observed rejection of invalid credentials, but the exact error wording was not captured. It should be repeated if precise error-text evidence is required.

## 2. Test execution log

| Test Case | Actual result / observation | Status | Evidence |
|---|---|---|---|
| TC-001 | Login page loaded successfully. | Pass | Screenshot not yet supplied |
| TC-002 | Logo, username field, password field, Login button and Forgot Password link were visible. | Pass | Screenshot not yet supplied |
| TC-003 | Demo credentials were accepted and the dashboard opened. | Pass | Screenshot not yet supplied |
| TC-004 | Invalid login was rejected and an error was shown. Exact error wording was not recorded. | Pass | Screenshot not yet supplied |
| TC-005 | Submitting both login fields empty triggered required-field validation. | Pass | Screenshot not yet supplied |
| TC-006 | Submitting username only triggered password-required validation. | Pass | Screenshot not yet supplied |
| TC-007 | Submitting password only triggered username-required validation. | Pass | Screenshot not yet supplied |
| TC-008 | Password characters were masked while typing. | Pass | Screenshot not yet supplied |
| TC-009 | Logout returned the browser to the login page. | Pass | Screenshot not yet supplied |
| TC-010 | Refreshing after login returned to/retained the dashboard. | Pass | Screenshot not yet supplied |
| TC-011 | Dashboard loaded and displayed its available widgets. | Pass | Screenshot not yet supplied |
| TC-012 | Sidebar navigation labels were visible, including Dashboard, PIM, Leave, Time, Recruitment, My Info, Performance, Directory, Maintenance, Claim and Buzz. | Pass | Screenshot not yet supplied |
| TC-013 | PIM opened and displayed the employee list (132 records observed during that visit). | Pass | Screenshot not yet supplied |
| TC-014 | Leave page loaded. Leave filters were visible, including date range, status, type, employee, ID and sub-unit controls, plus Reset and Search. An empty-state message was also observed. | Pass | Screenshot not yet supplied |
| TC-015 | Recruitment page loaded. Candidate filters and Add Candidate control were visible; 11 records were observed during that visit. | Pass | Screenshot not yet supplied |
| TC-016 | Admin page loaded. System Users and administration categories were visible. | Pass | Screenshot not yet supplied |
| TC-017 | Dashboard navigation worked. Widgets observed included Time at Work, My Actions, Quick Launch, Buzz Latest Posts, Employees on Leave Today and employee distribution charts. | Pass | Screenshot not yet supplied |
| TC-018 | Employee list loaded. The number of records differed between visits (132 on one visit and 141 on another). Repeated names were observed, but duplicate records were not verified using employee IDs. | Pass | Screenshot not yet supplied |
| TC-019 | Searching for a visible employee name (John David) returned a matching result. | Pass | Screenshot not yet supplied |
| TC-020 | Searching for `XYZ_NonExisting_98765` displayed “No Records Found”. | Pass | Screenshot not yet supplied |
| TC-021 | Reset cleared the employee search field and restored the default list. | Pass | Screenshot not yet supplied |
| TC-022 | Employee-list pagination was present and Next Page worked. | Pass | Screenshot not yet supplied |
| TC-023 | Opening an employee record navigated to the employee details/profile page. | Pass | Screenshot not yet supplied |
| TC-024 | Add Employee form opened. Photo upload, First Name, Middle Name, Last Name and Employee ID were visible, along with the Create Login Details toggle. JPG/PNG image formats were indicated for the photo. | Pass | Screenshot not yet supplied |
| TC-025 | Submitting the empty Add Employee form identified First Name and Last Name as required. Middle Name was optional. Employee ID was automatically populated in the observed configuration. | Pass | Screenshot not yet supplied |
| TC-026 | A profile was created after entering first and last name and using the Create Login Details option. The resulting profile displayed employee sections. No username/password fields were observed. The record later disappeared after the demo data changed; persistence cannot be concluded from this session. | Pass | Screenshot not yet supplied |
| TC-027 | Formal duplicate employee-ID validation was **not tested**. An exploratory attempt to open an optional employee-profile section resulted in an unexpected logout; the exact section and repeatability were not established. | Not Run | No screenshot supplied |
| TC-028 | Cancel employee form was not tested. | Not Run | — |
| TC-029 | Leave page was observed to load successfully during the earlier module-navigation check. | Pass | Screenshot not yet supplied |
| TC-030 | Leave filter controls were observed, but filtering and reset behavior were not executed as a dedicated test. | Not Run | — |
| TC-031 | Recruitment page was observed to load successfully during the earlier module-navigation check. | Pass | Screenshot not yet supplied |
| TC-032 | Candidate search was not tested. | Not Run | — |
| TC-033 | Required-field message clarity was checked through the Add Employee form. First Name and Last Name were identified as required; Middle Name was not required. | Pass | Screenshot not yet supplied |
| TC-034 | Browser Back/Forward navigation was not tested as a dedicated case. | Not Run | — |
| TC-035 | Narrow viewport/responsive layout was not tested. | Not Run | — |

## 3. Exploratory observations requiring follow-up

These observations occurred during exploratory profile navigation and demo use. They are not counted as additional completed formal test cases.

### OBS-001 — Unexpected logout from employee profile section
- Observation: After opening an optional employee-profile section, the application logged the user out.
- Follow-up needed: Repeat the exact navigation path, record the section name, capture the URL/page and determine whether it is reproducible.
- Current classification: Unconfirmed issue; do not publish as a verified defect yet.

### OBS-002 — Demo employee/account data changed between sessions
- Observation: After logging out and logging in again, account details and employee records appeared different. The employee record created during testing was no longer present.
- Follow-up needed: Check whether the public demo is periodically reset or shared by other demo users. Avoid creating further records.
- Current classification: Demo-environment instability / data reset observation, not a confirmed application defect.

### OBS-003 — Create Login Details behavior
- Observation: The Create Login Details option was used during employee creation, but the user did not observe username/password fields before the profile opened.
- Follow-up needed: Retest only if the demo environment is stable and the workflow can be checked without creating additional shared records.
- Current classification: Needs verification; not a confirmed defect.

### OBS-004 — Empty employee profile sections
- Observation: Contact Details showed fields such as Street 1/2, City, State/Province, ZIP/Postal Code, Country, Telephone and Email, but values were empty. Emergency Contacts, Dependents and Immigration displayed “No Records Found”. Job fields such as Joined Date, Job Title, Job Specification, Job Category, Sub Unit, Location and Employment Status were empty.
- Assessment: Empty fields or empty related-record tables are not defects by themselves when no data has been populated.

## 4. Verified bug reports

**No verified defects are being filed at this stage.** The unexpected logout needs a controlled retest before it can be assigned a bug ID, severity and priority. The changing demo data is currently treated as an environment limitation.

Bug report template for any defect confirmed during retest:

- Bug ID:
- Title:
- Related test case / observation:
- Environment:
- Preconditions:
- Steps to reproduce:
- Expected result:
- Actual result:
- Reproducibility (for example, 3/3 attempts):
- Severity:
- Priority:
- Evidence:
- Impact:

## 5. Environment and test limitations

- The application under test is a public demo. Its employee/account data appeared to change between sessions.
- A record created during the session later disappeared. Do not assume persistence or use public demo data for destructive testing.
- No further employee records should be created for this test cycle.
- Browser version, operating-system version and viewport dimensions were not recorded.
- No genuine screenshots have been uploaded to the repository yet.
- TC-027, TC-028, TC-030, TC-032, TC-034 and TC-035 remain Not Run.

## 6. Evidence checklist

- [ ] Capture login page and login validation.
- [ ] Capture dashboard and sidebar.
- [ ] Capture PIM employee list, search results and pagination.
- [ ] Capture Add Employee form and required-field validation.
- [ ] Capture the unexpected logout only if it can be reproduced safely.
- [ ] Save genuine screenshots in `evidence/screenshots/`.
- [ ] Use descriptive filenames and avoid passwords, tokens or private employee information.
- [ ] Link each screenshot from the corresponding execution row or observation.

No screenshots are claimed as attached until the actual image files are supplied and committed.

## 7. Current conclusion

The manual session recorded 29 passing test cases and 6 not-run cases out of the original 35. No defect is yet classified as verified. The main follow-up is to reproduce the unexpected logout, investigate the demo's changing data behavior, execute the six remaining cases where safe, and attach genuine screenshot evidence. This conclusion applies only to the recorded scope and does not establish that the whole application is defect-free.

## 8. Submission checklist

- [x] Original test plan and 35 test cases exist in `docs/`.
- [x] Actual observations from the session have been recorded.
- [x] Unverified observations are separated from confirmed defects.
- [ ] Retest unexpected logout.
- [ ] Execute remaining six cases where safe and applicable.
- [ ] Capture and upload genuine screenshots.
- [ ] Verify final execution totals after remaining work.
- [ ] Complete final repository review before submission.
