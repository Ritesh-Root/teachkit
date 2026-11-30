# TeachKit mobile application design

**Scope:** the Flutter/Dart mobile client for iOS and Android. It provides **management dashboards** for academy staff and, as a design proposal, read-only views for trainees.

**Status:** **Proposed design.** Not implemented (`apps/mobile/` is empty), not owner-approved, not usability-tested. Shared rules, users, status vocabulary, API readiness labels and open decisions (OD-xx) are defined in the [design overview](README.md).

**Authority:** CON-004 and FR-MOB-001 in [SRS v0.2.1](../docs/TeachKit-SRS-v0.2.1.pdf): "TeachKit shall provide Flutter/Dart management dashboards while voice assessment participation remains restricted to qualified desktop/laptop web browsers in MVP." Acceptance: "Management role/scope checks match web; mobile assessment start is refused with clear guidance; no mobile voice capture qualification is implied." Native authentication follows the [authentication API v1](../docs/authentication/AUTHENTICATION_API_V1_CONTRACT.md).

## 1. Scope

| In scope | Out of scope |
| --- | --- |
| Sign-in, MFA, account security, sign-out | Taking voice assessments (refused with guidance) |
| Academy administration: invitations, account deactivation, instructor assignments, course-creation grants | Guest flows (guests have no account) |
| Course, group and roster management | Manual question authoring and AI generation *(Design proposal: web-only)* |
| Question Bank, rubric and assessment **read** views | Audio playback, live observation and grade correction *(OD-07)* |
| Assignment status, close assignment, authorize retake *(Design proposal)* | File exports |
| Attempt monitoring with separate state dimensions | Platform-operator console |
| Review queue: approve and release reports | Offline editing |
| Trainee: my assessments and released scores, read-only *(OD-06)* | Push notifications *(OD-09)* |

**Principle:** mobile is for checking status and taking quick, well-bounded decisions. Anything involving long text editing, file uploads, evidence listening or irreversible academic judgement stays on the web, where the full context is visible.

## 2. Authentication on mobile

| Step | Behavior | API |
| --- | --- | --- |
| Academy | First launch asks for the academy sign-in link or scans its QR code, then remembers the academy (OD-01) | Missing (no discovery) |
| Sign in | Email and password → `POST /api/v1/auth/mobile/login`. `200` returns a **Bearer** credential; `202` returns an MFA challenge | Available |
| MFA | Six-digit code with OS one-time-code autofill, or recovery code → `/mobile/mfa/complete/totp` or `/recovery-code` | Available |
| Storage | Credential stored only in iOS Keychain or Android Keystore-backed storage; never in plain preferences, logs or crash reports | Client work pending (AUTH-E08) |
| Session | Idle expiry 7 days, absolute 21 days. On `401`, clear the credential and return to sign-in with "Your session has ended" | Available |
| App lock | Optional biometric unlock of the stored session *(Design proposal; local convenience only, not an authentication factor)* | Client only |
| Invitation and reset | Email links open the **web** activation and reset pages (they are configured HTTPS pages carrying `#proof`). The app's *Forgot password* calls `POST /password-reset/request` and then says "Check your email" | Available |
| Sign out | `/logout` (this device) and `/logout-all` (every device) | Available |
| Security settings | MFA status, enrollment (QR shown for a second device or the "open in authenticator" deep link from the provisioning URI), recovery codes shown once with copy and share-sheet save, regenerate, disable, password change | Available |

## 3. Navigation

Bottom navigation, with up to five destinations per role. Large titles, pull-to-refresh on every list, and a course switcher in the top bar where relevant.

| Admin | Instructor | Trainee |
| --- | --- | --- |
| Home | Home | Assessments |
| People | Courses | Results |
| Courses | Monitor | Account |
| Results | Review | |
| Account | Account | |

## 4. Screens

### 4.1 Shared

#### M-AUTH-01…03 Academy, sign in, MFA
As described in §2. Generic failure messages; no account-existence hints; throttling message after repeated failures.

#### M-ACC-01 Account and security
Profile summary (role, academy), session expiry, *Sign out*, *Sign out everywhere*, password change, two-step verification management. **API:** Available.

#### M-HOME-01 Home
Role-specific summary cards that link to filtered lists. Same content as web W-HOME-01, condensed. **API:** Missing.

### 4.2 Academy admin

#### M-ADM-01 People
- Segmented control: *Invitations* / *Accounts*.
- Invitations list with status chips and swipe actions *Reissue* and *Revoke* (confirm).
- Floating button **Invite**: bottom sheet with email and role (instructor or trainee).
- **API:** invitations Available; account list Missing.

#### M-ADM-02 Account detail
Role and status; *Deactivate* with a required reason in a full-screen sheet and a consequences summary. **API:** Available (lookup and deactivation).

#### M-ADM-03 Courses and instructors
- Course list; *New course* (title only; idempotent client UUID).
- Course detail with groups and instructors.
- *Assign instructor* (pick instructor, optional group, reason) and *Revoke* (reason).
- **API:** creation and assignment Available; listing Missing.

#### M-ADM-04 Course-creation grants
Grant or revoke with a reason. **API:** mutations Available; listing Missing.

#### M-ADM-05 Results oversight
- Read-only list of results across the academy, using the separate state chips.
- *Release* is available only on instructor-approved, valid, non-held reports.
- No correction or academic approval actions for admins.
- **API:** Missing.

### 4.3 Instructor

#### M-CRS-01 Courses
- My courses.
- **Course detail tabs:** *Groups* (roster with enroll/remove trainee, one-group-per-course error shown inline), *Question Bank* (read-only list and detail), *Rubrics* (read-only), *Assessments* (status and assignments).
- Edit actions on bank items show "Edit on the web" with a share link to the web URL.
- **API:** Missing (Question Bank detail Gated).

#### M-ASG-01 Assignment status
- Recipient list with participant status and window with explicit timezone.
- **Actions** *(Design proposal)*: *Close now*, *Authorize retake* (reason), copy a guest link.
- **API:** Missing.

#### M-MON-01 Monitor
- Card list of attempts; each card shows participant, assessment, time remaining and **one chip per state dimension** (never a single combined status).
- Filters in a bottom sheet. Detail page shows question dispositions and terminal reason.
- *Retry evaluation* for failed evaluations.
- *Listen live* is not offered (OD-07) and says "Available on the web."
- **API:** Missing.

#### M-REV-01 Review
- **Queue tabs:** *Needs review*, *Flagged*, *Ready to release*.
- **Report summary:** total and per-criterion scores, AI vs corrected values, limitation flags. Transcript excerpts are viewable; audio is not offered on mobile (OD-07).
- **Actions:** *Approve*, *Release*, batch *Release* with per-item results. *Correct score* and *Invalidate* show "Continue on the web" (OD-07).
- **API:** Missing.

### 4.4 Trainee (read-only, OD-06)

#### M-TRN-01 Assessments
- Lists available, upcoming and completed assessments with windows and timezone.
- Tapping an available assessment shows a **refusal sheet**: "Voice assessments can only be taken on a supported desktop or laptop browser. Open TeachKit on your computer to start." with *Copy link* and *Email me the link* *(Design proposal)*. There is never a Start button.
- **Requirement:** FR-MOB-001.

#### M-TRN-02 Results
Released final score and pass/fail only, or "Pending review". No criteria, transcript, rubric or audio (FR-RPT-002).

## 5. Mobile-specific rules

1. **Same authority as web.** The app never decides permissions; it renders what the API allows and handles `403` and `404` gracefully (FR-MOB-001).
2. **No voice capture.** The app does not request microphone permission and contains no LiveKit or recording code.
3. **No offline mutations.** Lists may show the last loaded data with a "Last updated" time, but every action requires connectivity and the server's current state. Cached academic data is cleared on sign-out.
4. **Screen privacy.** Hide app content in the OS app switcher snapshot. Show recovery codes only on an explicit screen that sets the platform secure flag (Android) and warns about screenshots (iOS).
5. **Deep links.** Universal Links / App Links open supported staff screens (for example a review item). Credential links (invitation, reset, guest) always open in the browser.
6. **Text and layout.** Support platform dynamic text sizes and an RTL-ready layout (OD-02). Use the same terminology and status vocabulary as the web.
7. **Errors.** Identical copy to the web system pages, adapted to snackbars and full-screen states.
