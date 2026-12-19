# OrangeHRM — 35 Manual Test Cases

Application: https://opensource-demo.orangehrmlive.com/web/index.php/auth/login

Precondition for authenticated cases: current demo credentials and the relevant module are available. Record actual results only after execution. If a feature is inaccessible, mark Blocked or Not Applicable with a reason.

| ID | Test scenario | Priority |
|---|---|---|
| TC-001 | Login page loads | High |
| TC-002 | Login labels and controls | Medium |
| TC-003 | Valid demo login | High |
| TC-004 | Invalid credentials | High |
| TC-005 | Both login fields empty | High |
| TC-006 | Username only | Medium |
| TC-007 | Password only | Medium |
| TC-008 | Password masking | Medium |
| TC-009 | Logout | High |
| TC-010 | Refresh after login | Medium |
| TC-011 | Dashboard loads | High |
| TC-012 | Sidebar visibility | Medium |
| TC-013 | Navigate to PIM | High |
| TC-014 | Navigate to Leave | Medium |
| TC-015 | Navigate to Recruitment | Medium |
| TC-016 | Navigate to Admin | Medium |
| TC-017 | Return to Dashboard | Low |
| TC-018 | Employee list loads | High |
| TC-019 | Search employee by name | High |
| TC-020 | Search unmatched employee | Medium |
| TC-021 | Reset employee search | Medium |
| TC-022 | Employee list pagination | Low |
| TC-023 | Open employee record | Medium |
| TC-024 | Add employee form opens | High |
| TC-025 | Required employee fields validation | High |
| TC-026 | Valid synthetic employee data | High |
| TC-027 | Duplicate employee ID validation | Medium |
| TC-028 | Cancel employee form | Low |
| TC-029 | Leave page loads | Medium |
| TC-030 | Leave search/filter | Medium |
| TC-031 | Recruitment page loads | Medium |
| TC-032 | Recruitment candidate search | Medium |
| TC-033 | Required-field message clarity | Medium |
| TC-034 | Browser back/forward navigation | Low |
| TC-035 | Narrow viewport layout | Low |

## Detailed test procedures

### TC-001 — Login page loads
Steps: 1. Open the login URL. 2. Wait for load.
Expected: Login page renders; username, password and Login controls are visible.

### TC-002 — Login labels and controls
Steps: 1. Open login page. 2. Inspect labels, inputs and Login button.
Expected: Labels correctly identify fields; controls are readable and usable.

### TC-003 — Valid demo login
Precondition: current demo credentials available.
Steps: 1. Enter valid demo username. 2. Enter matching password. 3. Click Login.
Expected: Authentication succeeds and dashboard opens. Never expose credentials in evidence.

### TC-004 — Invalid credentials
Steps: 1. Open login page. 2. Enter deliberately invalid username/password. 3. Click Login.
Expected: Login is rejected, a clear error appears and protected dashboard is not shown.

### TC-005 — Both login fields empty
Steps: 1. Leave both fields empty. 2. Click Login.
Expected: Authentication is rejected and required-field validation or suitable error appears.

### TC-006 — Username only
Steps: 1. Enter username. 2. Leave password empty. 3. Click Login.
Expected: Login is rejected and password-required validation appears.

### TC-007 — Password only
Steps: 1. Leave username empty. 2. Enter a sample password. 3. Click Login.
Expected: Login is rejected and username-required validation appears.

### TC-008 — Password masking
Steps: 1. Type sample text in password field. 2. Observe characters.
Expected: Password is masked by default.

### TC-009 — Logout
Precondition: logged in.
Steps: 1. Open user menu. 2. Select Logout.
Expected: Session ends and login page appears.

### TC-010 — Refresh after login
Precondition: logged in.
Steps: 1. Open dashboard. 2. Refresh browser.
Expected: Session remains valid or expired session is safely redirected to login; no broken page.

### TC-011 — Dashboard loads
Precondition: logged in.
Steps: 1. Complete login. 2. Inspect dashboard.
Expected: Dashboard heading and available widgets render without blocking error.

### TC-012 — Sidebar visibility
Precondition: logged in.
Steps: 1. Inspect left navigation. 2. Scroll through menu.
Expected: Available labels/icons are readable and do not overlap.

### TC-013 — Navigate to PIM
Precondition: PIM access.
Steps: 1. Select PIM. 2. Wait for load.
Expected: PIM page heading and content appear.

### TC-014 — Navigate to Leave
Precondition: Leave module available.
Steps: 1. Select Leave. 2. Wait for load.
Expected: Leave page opens without unexpected error.

### TC-015 — Navigate to Recruitment
Precondition: Recruitment module available.
Steps: 1. Select Recruitment. 2. Wait for load.
Expected: Recruitment page opens without unexpected error.

### TC-016 — Navigate to Admin
Precondition: Admin access.
Steps: 1. Select Admin. 2. Wait for load.
Expected: Admin page opens for authorized account. Otherwise mark Blocked.

### TC-017 — Return to Dashboard
Precondition: on another module.
Steps: 1. Select Dashboard.
Expected: Dashboard opens.

### TC-018 — Employee list loads
Precondition: PIM access.
Steps: 1. Open PIM. 2. Inspect employee list.
Expected: List and available search controls render.

### TC-019 — Search employee by name
Precondition: visible demo employee exists.
Steps: 1. Enter a known visible employee name. 2. Click Search.
Expected: Matching record(s) appear. Use only names already visible in demo.

### TC-020 — Search unmatched employee
Steps: 1. Enter a clearly synthetic, non-existent name. 2. Click Search.
Expected: No matching record appears and empty state is clear.

### TC-021 — Reset employee search
Steps: 1. Enter a filter. 2. Search. 3. Click Reset.
Expected: Filters clear and default list is restored.

### TC-022 — Pagination
Steps: 1. Open employee list. 2. Use Next/Previous if enabled.
Expected: Correct page of records appears. If only one page, mark Not Applicable.

### TC-023 — Open employee record
Precondition: visible demo record exists.
Steps: 1. Select a visible employee row. 2. Open its record.
Expected: Details page corresponds to selected employee.

### TC-024 — Add employee form opens
Precondition: Add Employee action available.
Steps: 1. Open PIM. 2. Select Add Employee.
Expected: Form opens with expected fields. If unavailable, mark Blocked.

### TC-025 — Required employee fields
Precondition: Add Employee form available.
Steps: 1. Open form. 2. Leave mandatory fields empty. 3. Attempt save.
Expected: Save is prevented and required fields are identified. Do not create a record.

### TC-026 — Valid synthetic employee data
Precondition: demo explicitly permits safe record creation.
Steps: 1. Enter synthetic test values. 2. Complete required fields. 3. Save only if permitted and safe.
Expected: Valid form is accepted and success/record view appears. Otherwise mark Blocked; do not change shared data.

### TC-027 — Duplicate employee identifier
Precondition: safe test record and editable identifier available.
Steps: 1. Open Add Employee. 2. Enter an already-used visible test identifier. 3. Attempt save only if safe and authorized.
Expected: Duplicate is rejected with clear validation. Otherwise mark Blocked.

### TC-028 — Cancel employee form
Precondition: form available.
Steps: 1. Open form. 2. Enter unsaved non-sensitive sample text. 3. Select Cancel/back.
Expected: Return to previous page without saving.

### TC-029 — Leave page loads
Precondition: Leave access.
Steps: 1. Select Leave. 2. Inspect page.
Expected: Page heading and available controls render.

### TC-030 — Leave search/filter
Precondition: search/filter controls available.
Steps: 1. Enter safe filter. 2. Search. 3. Inspect results. 4. Reset if available.
Expected: Results match filter and reset clears it. If feature absent, Not Applicable.

### TC-031 — Recruitment page loads
Precondition: Recruitment access.
Steps: 1. Select Recruitment. 2. Inspect landing page.
Expected: Recruitment page and available controls render.

### TC-032 — Candidate search
Precondition: candidate list and search controls available.
Steps: 1. Enter visible candidate name or safe unmatched value. 2. Click Search.
Expected: Matching candidates or clear no-results state appears.

### TC-033 — Required-field message clarity
Precondition: accessible form with mandatory fields.
Steps: 1. Open form. 2. Submit with required field empty. 3. Inspect message.
Expected: Message is visible, understandable and associated with correct field.

### TC-034 — Browser back/forward
Precondition: visited at least two modules.
Steps: 1. Navigate Dashboard to a module. 2. Use browser Back. 3. Use Forward.
Expected: Navigation behaves consistently without blank/broken page; session rules remain respected.

### TC-035 — Narrow viewport layout
Steps: 1. Open responsive developer tools. 2. Set viewport to about 390 × 844. 3. Inspect login page or dashboard.
Expected: Main content and controls remain usable without overlap or inaccessible controls. Record horizontal overflow.

## Allowed statuses
Pass, Fail, Blocked, Not Applicable, Not Run. Pass only when observed behavior matches expected behavior. Fail only for a reproducible mismatch.
