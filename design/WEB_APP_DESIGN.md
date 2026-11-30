# TeachKit web application design

**Scope:** the React/TypeScript/Vite web client: every staff workflow, the trainee portal, the desktop voice assessment room, guest flows and the platform-operator console.

**Status:** **Proposed design.** Not implemented (`apps/web/` is empty), not owner-approved, not usability-tested. Shared rules, users, status vocabulary, readiness labels and open decisions (OD-xx) are defined in the [design overview](README.md) and are not repeated here.

**Authority:** requirement IDs refer to [SRS v0.2.1](../docs/TeachKit-SRS-v0.2.1.pdf) as amended by later approved decisions; API paths refer to current source at `d0b7e0d`. Where a screen needs a backend capability that does not exist, it is labelled **Missing**.

## 1. App shells

The web client is one application with five visually distinct shells, plus a separately hosted operator console.

| Shell | Who | Layout | Notes |
| --- | --- | --- | --- |
| **Public** | Anyone | Centered single-column card on a neutral background, academy name shown when known | Sign-in, MFA, forgot/reset password, invitation activation, system pages |
| **Staff workspace** | Admin, instructor | Left sidebar navigation, top bar (course switcher, account menu), content area with page header and actions | Desktop-first, responsive down to tablet width |
| **Trainee portal** | Trainee | Top navigation with two sections, simple cards | Must stay usable on small screens for viewing; starting an assessment requires a qualified desktop browser |
| **Assessment room** | Trainee, guest | Full-screen, distraction-free; no navigation chrome | Locked flow: introduction → disclosure → preflight → ready → live → outcome |
| **Guest** | Guest (no account) | Public-shell styling, no sign-in | Entry only via individual token links |
| **Operator console** | Platform operator | Separate origin and sign-in (OD-08) | Never linked from academy navigation |

## 2. Sitemap and routes

Routes are a *Design proposal*. The `/a/{academyId}` prefix on public routes reflects OD-01. Signed-in routes take the academy from the session (`GET /api/v1/auth/me`).

```text
Public
  /a/{academyId}/sign-in                 W-AUTH-01 Sign in
  /a/{academyId}/sign-in/verify          W-AUTH-02 MFA challenge
  /a/{academyId}/forgot-password         W-AUTH-03 Forgot password
  /reset-password#proof=…                W-AUTH-04 Reset password (configured PasswordResetPage)
  /accept-invitation#proof=…             W-AUTH-05 Accept invitation (configured InvitationPage)

Staff workspace (admin, instructor)
  /home                                   W-HOME-01 Staff dashboard
  /account/security                       W-ACC-01 Security and sessions
  /admin/people                           W-ADM-01 People and invitations
  /admin/people/{accountId}               W-ADM-02 Account detail
  /admin/course-creation                  W-ADM-03 Course-creation grants
  /admin/settings                         W-ADM-04 Academy settings
  /courses                                W-CRS-01 Courses
  /courses/new                            W-CRS-02 Create course
  /courses/{courseId}                     W-CRS-03 Course overview
  /courses/{courseId}/groups/{groupId}    W-CRS-04 Group and roster
  /courses/{courseId}/instructors         W-CRS-05 Instructor assignments
  /courses/{courseId}/bank                W-QB-01 Question Bank
  /courses/{courseId}/bank/new            W-QB-03 Question editor (new)
  /courses/{courseId}/bank/{q}/v/{v}      W-QB-02 Question detail / W-QB-03 editor
  /courses/{courseId}/tags                W-QB-04 Course tags
  /courses/{courseId}/generate            W-GEN-01 New generation
  /courses/{courseId}/generate/{jobId}    W-GEN-02 Progress / W-GEN-03 Review results
  /courses/{courseId}/rubrics             W-RUB-01 Rubrics
  /courses/{courseId}/rubrics/{r}/v/{v}   W-RUB-02 Rubric editor
  /courses/{courseId}/assessments         W-ASM-01 Assessments
  /courses/{courseId}/assessments/{a}     W-ASM-02 Assessment editor / W-ASM-03 Publish
  /assignments/{assignmentId}             W-ASG-02 Assignment detail
  /monitor                                W-MON-01 Attempt monitor
  /monitor/live/{attemptId}               W-MON-02 Live observation
  /review                                 W-REV-01 Review queue
  /review/{attemptId}                     W-REV-02 Report review
  /review/cases                           W-REV-04 Review requests
  /reports                                W-REV-05 Exports

Trainee portal
  /my/assessments                         W-TRN-01 My assessments
  /my/results                             W-TRN-02 My results
  /account/security                       W-ACC-01 (shared)

Assessment room (trainee and guest)
  /take/{entitlementId}                   W-RUN-01…08
  /guest#token=…                          W-GST-01 Guest invitation landing
  /guest/result#token=…                   W-GST-02 Guest result

Operator console (separate origin)
  /sign-in, /academies, /academies/{id}   W-OPS-01…03
```

## 3. Navigation per role

| Admin sidebar | Instructor sidebar | Trainee top bar |
| --- | --- | --- |
| Home | Home | My assessments |
| People | Courses (switcher) → Bank, Generate, Rubrics, Assessments, Groups | My results |
| Courses | Monitor | Account menu → Security, Sign out |
| Course-creation grants | Review | |
| Monitor (read-only) | Reports | |
| Results and reports (read-only plus release) | Account menu → Security, Sign out | |
| Academy settings | | |
| Account menu → Security, Sign out | | |

Instructors with a course-creation grant see **New course** on the Courses page (`GET /api/v1/course-creation-grants/current` returns the grant, or `204` if none).

## 4. Screen specifications

Each screen lists purpose, content, actions, states and rules, API readiness and requirements.

### 4.1 Authentication and account

#### W-AUTH-01 Sign in
- **Purpose:** registered academy users sign in.
- **Content:** academy name, email, password (show/hide), *Forgot password?* link, *Sign in* button.
- **Behavior:** fetch a CSRF token (`GET /api/v1/auth/csrf`), then `POST /api/v1/auth/login` with `academyId`, `email`, `password`. `200` → go to the role home. `202 mfa_required` → W-AUTH-02, keeping the challenge in memory only.
- **States:** generic failure "Email or password is incorrect" (`401 authentication_failed`); throttling is enforced server-side from the third failure, so show "Too many attempts — wait and try again" without revealing account existence; `503` → "Sign-in is temporarily unavailable".
- **Rules:** no registration link (invitation-only, no public sign-up). Passwords are not trimmed.
- **API:** Available. **Requirements:** FR-IDN-006, October 31 amendment B–G.

#### W-AUTH-02 MFA challenge
- **Content:** six-digit code input (numeric, auto-advance, paste support), *Use a recovery code instead* toggle (16-character input), *Verify*.
- **Behavior:** `POST /api/v1/auth/mfa/complete/totp` or `/mfa/complete/recovery-code` with the challenge. When the challenge expires, return to sign-in with "Your sign-in timed out".
- **States:** `401 mfa_verification_failed` → "Code not accepted"; `429` → "Too many attempts".
- **API:** Available. **Requirements:** FR-IDN-006, October 25 amendment.

#### W-AUTH-03 Forgot password
- **Content:** email input, *Send reset link*.
- **Behavior:** `POST /api/v1/auth/password-reset/request`. Always show the same confirmation: "If an account exists for this address, a reset link has been sent. The link expires in 30 minutes."
- **API:** Available. **Requirements:** October 31 amendment (30-minute single-use links, send throttles).

#### W-AUTH-04 Reset password
- **Content:** new password and confirm fields with live length guidance (10–64 characters, no composition rules), *Set new password*.
- **Behavior:** read `#proof`, strip it from the URL, `POST /api/v1/auth/password-reset/redeem`. On `204` show "Password changed. All your sessions were signed out. MFA remains enabled." and link to sign-in (no automatic sign-in).
- **States:** `400 credential_unavailable` → "This link has expired or was already used — request a new one."
- **API:** Available.

#### W-AUTH-05 Accept invitation
- **Content:** welcome text naming TeachKit, password and confirm fields, password guidance, *Activate account*.
- **Behavior:** read and strip `#proof`, `POST /api/v1/auth/invitations/accept`. `204` → "Account activated. Your email is verified." and go to sign-in. Opening the link alone must not activate anything.
- **States:** expired, revoked or used → "This invitation is no longer valid. Ask your administrator to reissue it." (staff and admin invitations last 72 hours; trainee invitations last 7 days).
- **API:** Available. **Requirements:** FR-ORG-001, October 31 amendment.

#### W-ACC-01 Security and sessions
- **Sections:**
  - **Session:** current session idle and absolute expiry (`GET /api/v1/auth/session`), *Sign out* (`/logout`), *Sign out everywhere* (`/logout-all`).
  - **Password:** current password, new password, plus TOTP or recovery code when MFA is enabled (`POST /password/change`). Success signs the user out everywhere; explain that before submitting.
  - **Two-step verification:** status from `GET /mfa/status`, including remaining recovery codes.
    - **Enable:** password → `begin` returns the provisioning URI → show QR code and manual key → enter code → `confirm` returns eight recovery codes.
    - **Recovery-code screen:** codes are shown **once**, with *Copy* and *Download .txt* and a required "I have saved these codes" checkbox. Then sign in again (all sessions revoked).
    - **Regenerate codes** and **Disable** require password plus a TOTP or recovery code and warn that all sessions will be signed out.
- **Rules:** MFA is optional for every role; do not nag admins as if it were mandatory (October 25 amendment supersedes the SRS).
- **API:** Available.

### 4.2 Home dashboards

#### W-HOME-01 Staff dashboard
- **Admin:** counts of pending invitations, recently deactivated accounts, courses without instructors, results awaiting release (approved, unreleased), attempts with technical termination.
- **Instructor:** my courses; drafts awaiting finalization; running generation jobs; upcoming assignment windows with timezone; attempts needing review; failed evaluations; review requests assigned to me.
- **Rules:** every tile links to a filtered list. Counts must respect the same authorization as lists (no hidden-content counts).
- **API:** Missing (no aggregate or list endpoints).

### 4.3 Academy administration (admin only)

#### W-ADM-01 People and invitations
- **Tabs:** *Invitations* and *Accounts*.
- **Invitations table:** email, role, created, expires, status chip (Pending / Accepted / Expired / Revoked). Keyset pagination of 25 (`GET /api/v1/auth/invitations?after=&limit=`).
- **Actions:** *Invite* (dialog: email, role = instructor or trainee) → `POST /invitations` → "Invitation queued for delivery". *Reissue* on Expired or Pending (`/reissue`; shows that a new link replaces the old one). *Revoke* (`/revoke`, confirm).
- **Accounts table:** name or email, role, status, courses. **Missing** — there is no account list endpoint; only lookup by ID exists.
- **Rules:** academy-admin invitations are created only by platform operators; this screen cannot invite admins. See OD-05 for instructor-issued trainee invitations.
- **API:** Invitations Available; account list Missing. **Requirements:** FR-ORG-001.

#### W-ADM-02 Account detail
- **Content:** role, status, row version (`GET /api/v1/accounts/{id}`), course and group memberships *(Missing)*, MFA enabled flag *(Missing)*.
- **Actions:** *Deactivate* (reason dialog; explains sessions end and current course access is removed while history is preserved) → `POST /accounts/{id}/deactivate` with `expectedVersion`. *Recover MFA* after identity check (**Missing**; the destructive recovery endpoint is not exposed).
- **API:** lookup and deactivation Available. **Requirements:** FR-CRS-003, November 2 decisions.

#### W-ADM-03 Course-creation grants
- **Content:** instructors with active grants *(list Missing)*.
- **Actions:** *Grant* (choose instructor, reason) → `POST /api/v1/course-creation-grants` with a client UUID. *Revoke* (reason, expected version).
- **API:** mutations Available; listing Missing. **Requirements:** ADR-0009.

#### W-ADM-04 Academy settings
- **Sections:** result release policy (default: human approval; optional automatic release of valid, complete, unflagged results only); course tag capacity per course (OD-10); guest invitation expiry bounds; disclosure text versions (read-only, platform-managed).
- **API:** Missing. **Requirements:** FR-RPT-004, FR-RPT-007, FR-BNK-003, FR-INV-004, FR-ADM-008.

### 4.4 Courses and groups

#### W-CRS-01 Courses
- List of courses the user can access, with group count, instructor count and status (Active / Archived). Search by title. *New course* button for admins and grant holders.
- **API:** Missing (no course list).

#### W-CRS-02 Create course
- **Fields:** title. Instructors also send their active grant ID and version (fetched silently).
- **Behavior:** `POST /api/v1/courses` with a client-generated `courseId`, reused on retry. `409 course_creation_unavailable` → "You no longer have permission to create courses."
- **API:** Available. **Requirements:** FR-CRS-001.

#### W-CRS-03 Course overview
- Header with title and status; tabs **Overview · Groups · Instructors · Question Bank · Rubrics · Assessments**.
- Overview shows schedule, counts and recent activity. *Archive course* (admin, reason) preserves history.
- **API:** Missing. **Requirements:** FR-CRS-001, FR-CRS-003.

#### W-CRS-04 Group and roster
- Group name, schedule, assigned instructors, trainee roster with enrollment status.
- **Actions:** enroll trainee (one group per course enforced, with a clear error when the trainee already has a group), remove enrollment (explain that unused enrollment-dependent entitlements are revoked permanently and history is kept).
- **API:** Missing. **Requirements:** FR-CRS-002, FR-ASN-001.

#### W-CRS-05 Instructor assignments (admin)
- Table of instructors on the course and their groups.
- **Actions:** *Assign* (instructor, optional group, reason) → `POST /api/v1/courses/{courseId}/instructor-assignments` with a client `assignmentId`. *Revoke* (reason). Show that revocation immediately removes evidence access and ends any live observation.
- **API:** Available (listing Missing). **Requirements:** FR-CRS-001, ADR-0009.

### 4.5 Question Bank (instructors; admins read-only)

#### W-QB-01 Question Bank
- **Layout:** filter panel plus results list.
- **Filters:** text search; state (Draft / Finalized / Legacy marking / Archived); ownership and sharing; tags (match **all** selected); *Untagged only* (cannot be combined with tags — the UI disables the contradiction).
- **Result row:** title, version badge, total marks, criteria count, image indicator, tags, last edited by and date.
- **Actions:** *New question*, *Generate with AI*, select approved versions → *Add to rubric*.
- **Rules:** results, counts, facets and pagination respect the same authorization. Stale or archived tag associations count as untagged. Admin view has no edit actions.
- **API:** Missing on `/api/v1` (only a Development-only legacy list exists). **Requirements:** FR-BNK-001, FR-SHR-001.

#### W-QB-02 Question detail
- **Content:** title, question text, image (if any) marked *Essential*, expected answer, criteria with marking conditions (score M → 0), total marks, mandatory concepts, rubric notes, tags, version history timeline, where used (rubrics and assessments).
- **Actions by state:** Draft → *Edit*, *Finalize*. Finalized → *Create successor*, *Add to rubric*. Legacy → banner "This version uses the retired scoring model. Create a successor and author whole-mark conditions before reuse." with *Create successor*.
- **API:** Gated (`GET /api/v1/question-bank/questions/{q}` and `/versions/{v}`). **Requirements:** ADR-0002, November 28 amendment.

#### W-QB-03 Question editor (manual authoring)
- **Two-column layout:** left = content, right = sticky completeness checklist and total marks.
- **Fields:**
  - Title (required), question text, expected answer, rubric notes (optional), language policy (optional; empty = no restriction).
  - **Image:** zero or one. Upload PNG/JPEG, preview, *Replace*, *Remove*, and a required "This image is essential to answer the question" confirmation.
  - **Criteria list (reorderable):** description, **allocated marks** (integer ≥ 1), **marking-conditions table** with one required evidence field per score from M down to 0, mandatory concepts (one per line), *Remove criterion*.
  - **Total marks:** derived, read-only.
- **Save draft:** incomplete drafts are allowed. Single new draft: `POST /questions`. Edits with images: one atomic multipart `PUT …/draft` carrying expected row version and academic revision.
- **Finalize:** enabled only when the checklist passes: at least one criterion, every score 0…M has evidence, content present, image classified. The confirm dialog says finalized content becomes immutable. `POST …/finalize`. `422 incomplete` lists missing items next to the fields.
- **States:** `409 conflict` → conflict dialog; `409 frozen` → "This version was finalized by someone else — create a successor to change it."
- **Rules:** no fractional marks, ranges or weights. Unsaved-changes guard on navigation. Peers may finalize their own work (D3, D14).
- **API:** Gated. **Requirements:** FR-AUT-001, FR-AUT-007, FR-CFG-005, November 17 and 28 amendments, one-image rule.

#### W-QB-04 Course tags
- Inline tag selector in the editor and bank filters, with *Create tag* inline. A management view lists active and archived tags with usage counts and capacity ("14 of 20 active").
- **Actions:** rename (confirm, showing affected usage), archive, restore (consumes capacity). At capacity, new-tag creation is disabled with an explanation, but existing tags still work.
- **Rules:** names are unique per course after normalization; Arabic diacritics and synonyms are not merged. Tag changes never change academic approval.
- **API:** Missing. **Requirements:** FR-BNK-002–006, FR-BNK-009.

### 4.6 AI question generation (instructors)

A separate interface from manual authoring (authorization matrix). It mirrors the standalone playground controls in `tests/question-bank-console/`.

#### W-GEN-01 New generation
- **Sources:** drag-and-drop list of PDF, PPTX, DOCX, PNG, JPEG or TXT files, showing name, type, size and *Remove*. Limits are shown from server configuration. A prompt-only request is allowed.
- **Instructions:** free-text assessor instructions. Note that structured controls take precedence over conflicting free text.
- **Requested questions:** integer.
- **Controls (all default Automatic):**
  - *Image-based questions:* Automatic / None / Exact count / Minimum count; *Allow image reuse* (on by default).
  - *Difficulty:* Automatic / Uniform (Easy, Medium, Hard) / Distribution (three counts that must sum to the requested total, with live validation).
  - *Marks:* Automatic / Uniform marks per question / Individual (one whole number per slot).
  - *Criteria per question:* Automatic / Exact / Range.
  - Infeasible combinations (for example fewer marks than the minimum criteria) are flagged before submission.
- **Submit:** multipart `POST /api/v1/question-bank/generation/jobs` with an `Idempotency-Key`. Show an explicit notice: "Your materials are sent to the configured AI provider and are not stored after processing."
- **API:** Gated. **Requirements:** FR-AUT-009, November 26 amendment, assessor controls.

#### W-GEN-02 Generation progress
- **Content:** live status from the event stream (`GET …/jobs/{jobId}/events`: `snapshot`, `progress`, `terminal`). Stage stepper: Processing documents → Generating → Retrying (if any) → Validating. Counters for requested, validated and accepted.
- **Actions:** *Cancel* (`POST …/cancel`; keeps valid completed drafts).
- **Rules:**
  - Leaving the page does not stop the job; a *Running jobs* list on W-HOME-01 lets the user return.
  - On disconnect, reconnect and render the fresh snapshot; there is no event replay.
  - Terminal states: Completed · Partial · Cancelled · Failed · Interrupted, each with a plain-language explanation of its safe error code.
  - Failed source files are identified by name when the server reports their part ID.
- **API:** Gated.

#### W-GEN-03 Review generated drafts
- **Requirements report:** requested vs achieved (questions, image-based questions, difficulty, marks, criteria) and missing slots.
- **Candidate cards:** each card is a full editor (same fields as W-QB-03) labelled *AI-generated — review before saving*. Shows slot number and difficulty label; the image is shown with a required *Essential* confirmation.
- **Actions:**
  - Select candidates → *Save selected as drafts*: one atomic batch (multipart `POST /questions/batch`). Saved items open in the bank as drafts that still need finalization.
  - *Discard*.
  - Optional tag suggestions are shown as *Suggested* chips needing explicit accept.
- **Rules:** results are temporary. If they expire (`410`), say "These results are no longer available — run the generation again." No field-level AI assistance.
- **API:** Gated. **Requirements:** FR-AUT-009, FR-BNK-007.

### 4.7 Rubrics (instructors)

#### W-RUB-01 Rubrics
- List of rubric versions in the course: title, version badge (Draft / Finalized), member count, total marks, used by.
- **API:** Missing (list).

#### W-RUB-02 Rubric editor
- **Content:** title, collection instructions, member list of approved question versions from this course (picker from W-QB-01 filtered to Finalized), total marks.
- **Rules:** no ordering here (assessments own order). At most one version per logical question; adding a second version offers *Replace version*. Legacy-marking members block saving with a link to revise them.
- **Actions:** *Save* (`PUT …/membership`), *Finalize* (at least one approved question; `POST …/finalize`), *Copy as new rubric* (title), *Create successor*.
- **API:** Gated. **Requirements:** Nov 17 D1, D6–D12.

### 4.8 Assessments (instructors)

#### W-ASM-01 Assessments
- List per course: title, version, status (Draft / Published / Cancelled), assignments count, next window.
- **API:** Missing.

#### W-ASM-02 Assessment editor
- **Sections:**
  1. **Content:** select one finalized rubric version, then order its questions with drag and drop and keyboard reordering (`PUT /assessment-versions/{v}/rubric`).
  2. **Timing:** overall duration; warning times; final-answer grace (bounded platform values).
  3. **Scoring interpretation:** passing threshold; unanswered treatment; mandatory concepts.
  4. **Optional follow-up:** at most one prewritten conditional follow-up for the whole attempt, shown only when a qualified trigger type exists.
  5. **Preview:** question text and image as the participant will see them.
- **Duration-plausibility warning:** advisory text when content looks too large or small for the duration (FR-AUT-003).
- **API:** rubric configuration Gated; everything else Missing. **Requirements:** FR-AUT-003/004/011, FR-FUP-001, Nov 17 D11/D13.

#### W-ASM-03 Publish
- Pre-publication checklist with pass/fail per gate: finalized rubric, coherent scoring, ready images, non-empty executable plan, your current permission. Confirm dialog states that the published version is immutable and later edits create a new version.
- *Cancel assessment* (owner or authorized admin) blocks new starts; started attempts finish within their frozen limits.
- **API:** Missing. **Requirements:** FR-CFG-004, FR-AUT-008, FR-AUT-006.

### 4.9 Assignments, invitations and retakes

#### W-ASG-01 Create assignment
- **Recipients:** a group (roster is snapshotted now), individual trainees, and/or guests by email.
- **Fields:** window open/close with explicit timezone (optional), guest invitation expiry (within bounds, separate from the window).
- **Rules:** a later joiner is not added automatically; state that clearly. Registered trainees get no link — it appears on their dashboard.
- **API:** Missing. **Requirements:** FR-ASN-001, FR-AUT-005, FR-INV-003.

#### W-ASG-02 Assignment detail
- **Tabs:** *Recipients* (status per participant), *Guest invitations*, *Schedule*.
- **Actions:**
  - Add a recipient late (audited, reason).
  - Issue, copy or revoke a guest link. Email delivery shows "queued" and retries never create a second invitation.
  - Edit the schedule (does not change academic content or running deadlines).
  - *Close now*.
  - *Authorize retake* for a participant (reason; original version pinned; guests get a new link).
- **API:** Missing. **Requirements:** FR-INV-001/002/004, FR-ADM-004.

### 4.10 Monitoring and live observation

#### W-MON-01 Attempt monitor
- **Table:** participant, assessment, assignment, then **one column per state dimension** (execution, reason, evidence, evaluation, review, release, validity), started at, time remaining.
- **Filters:** course, group, assignment, date, any dimension value. Auto-refresh while live attempts exist.
- **Row actions:** *Listen live* (active, in group scope), *Open report*, *Retry evaluation* (failed), *Accept partial work* (terminated, after review), *Invalidate* (reason; separate technical vs misconduct reasons).
- **API:** Missing. **Requirements:** FR-RPT-012, SYS-OPS-001, FR-EVL-012, FR-RES-002.

#### W-MON-02 Live observation (listen-only)
- **Content:** participant name, current question number and text, overall countdown, connection and capture health, received audio.
- **Rules:** no microphone permission is requested, no control buttons, and an "You are listening only" banner. If group access is revoked, the session ends with an explanation. Observation is audited.
- **API:** Missing. **Requirements:** FR-OBS-001.

### 4.11 Review, correction and release

#### W-REV-01 Review queue
- Tabs: *Needs review*, *Flagged* (unscorable, evidence incomplete, integrity), *Approved — not released*, *Released*.
- Bulk select → *Release*. The results dialog lists each item as Released or Blocked with its reason; a batch never forces blocked items through.
- **API:** Missing. **Requirements:** FR-RPT-004, FR-RPT-007.

#### W-REV-02 Report review
- **Three-pane layout:**
  - **Left:** questions with dispositions and per-question marks.
  - **Center:** criteria for the selected question, showing allocated marks, AI score or *Unscorable*, the matched marking condition, explanation, uncertainty and evidence citation chips.
  - **Right:** transcript with highlighted cited spans, plus the audio player.
- **Audio:** streamed playback only, with no download button. Seek hints are labelled *approximate* and hidden when no mapping exists.
- **Limitations banner:** evidence defects, interrupted questions, not-asked questions. The full mark domain always stays visible; nothing is silently reduced.
- **Actions:**
  - *Correct score* (integer within allocation, required reason) creates a new report revision; the original AI judgment stays visible as "AI original".
  - *Approve report*.
  - *Release*.
  - *Invalidate attempt*.
  - Version selector for report revisions.
- **Admin view:** read-only, with *Release* enabled only for instructor-approved, valid, non-held reports.
- **Rules:** no transcript editing and no "re-grade with AI" button. A stale revision triggers the conflict dialog.
- **API:** Missing. **Requirements:** FR-RPT-001–005, FR-RPT-014, FR-EVL-003/006/007, FR-PRV-006.

#### W-REV-03 Retake and result selection notes
- On a participant's history, show every attempt. The **current result** is the latest valid completed attempt; a newer pending attempt shows "Pending", and an older released score is labelled *Historical*.
- **API:** Missing. **Requirements:** FR-RES-001.

#### W-REV-04 Review requests
- Simple case list: requester, attempt, assignee, status. Actions: assign, reassign (for example when a reviewer is deactivated), resolve with a correction or no change.
- **API:** Missing. **Requirements:** FR-RPT-011.

#### W-REV-05 Exports
- Per-attempt PDF (internal full report, or score-only participant version). Aggregate CSV filtered by assessment, course and date range, streamed directly; oversized requests ask for narrower filters.
- **API:** Missing. **Requirements:** FR-RPT-015.

### 4.12 Trainee portal

#### W-TRN-01 My assessments
- **Sections:** *Available now* (window and timezone, duration, *Start*), *Upcoming*, *Completed*.
- **Before Start:** device check. On a phone, tablet or unsupported browser, Start is replaced with "Voice assessments need a supported desktop or laptop browser."
- **API:** Missing. **Requirements:** FR-ADM-001, CON-004, FR-INV-003.

#### W-TRN-02 My results
- Per assignment: final score and pass/fail when released, "Pending review" otherwise, plus a correction notice if a released score changed. Historical scores remain visible after unenrollment.
- **Rules:** no criteria, transcript, rubric or audio.
- **API:** Missing. **Requirements:** FR-RPT-002, FR-RPT-015, FR-CRS-003.

### 4.13 Assessment room (desktop web only)

A locked, step-by-step flow. The progress indicator shows the steps; there is no back navigation once live.

| Step | Screen | Content and behavior | Requirements |
| --- | --- | --- | --- |
| 1 | **W-RUN-01 Introduction** | Assessment title, duration, number of questions, how it works: spoken answers, visible question text, up to two spoken repeat requests per question, verbal early finish, no Skip/Back, timer keeps running through interruptions. Headphones recommended, not required. | FR-ADM-007, FR-LIV-003, FR-LIV-017/018 |
| 2 | **W-RUN-02 Disclosure** | Recording, AI processing and external-provider disclosure of the exact version. Required affirmative checkbox *I understand and agree*. Declining exits without consuming the attempt. | FR-ADM-008, FR-ADM-002 |
| 3 | **W-RUN-03 Device preflight** | Microphone permission, live level meter, speaker test ("Play sound" then "I heard it"), connectivity check, browser support check. Each check shows Pass/Fail with an actionable fix. All failures block Start. | FR-ADM-007, FR-LIV-018, ASM-003 |
| 4 | **W-RUN-04 Getting ready** | Waiting screen while the backend prepares the room, agent, transcription, recording and images. "Your attempt has not started; the timer is not running." Failures offer *Try again* while the entitlement is still unconsumed. | FR-ADM-005, FR-ADM-011, FR-RET-003 |
| 5 | **W-RUN-05 Start** | Single prominent **Start assessment** button. Pressing it is the deliberate activation. A second tab is refused: "This assessment is already open in another window." | FR-ADM-007, FR-LIV-009 |
| 6 | **W-RUN-06 Live session** | See [live session layout](#live-session-layout). | FR-LIV-*, FR-CAP-* |
| 7 | **W-RUN-07 Reconnecting overlay** | On network or microphone loss: "Reconnecting… 12 s" with a countdown to 15 s. The timer keeps running. Two qualifying recoveries are allowed; a third, or exceeding 15 s, ends the attempt technically. | FR-LIV-011 |
| 8 | **W-RUN-08 Outcome** | Classified result: *Completed*, *Ended early*, *Time expired*, *Ended after no response* (no misconduct wording), *Stopped because of a technical problem*, *Recording withdrawn*. States what happens next (review, results release) and the available next step. No score is shown here. | FR-RET-003, FR-LIV-005, FR-LIV-019 |

#### Live session layout
- **Top bar:** assessment title, **overall countdown** (warning colour and spoken warnings at configured times), connection and recording health indicator (Recording · Uploading · Problem), *Withdraw recording* (secondary, confirm dialog: "This stops the assessment").
- **Main area:**
  - Question number ("Question 3 of 8") and **question text** exactly as published, with the essential image when present (click to enlarge).
  - Agent state indicator: *Speaking* / *Listening* / *Waiting for you* with an animated audio level.
  - Text fallback banner when question audio failed: "Audio unavailable for this question — please read it and answer aloud."
- **Not present:** Next, Skip, Back, Finish-answer buttons, typed-answer box, hints.
- **Integrity:** tab or window switching shows a non-blocking warning and is logged. It never ends the attempt or labels misconduct. No webcam.
- **Accessibility:** status changes are announced through a polite live region; withdrawal and all dialogs are keyboard operable (NFR-QLT-005).
- **Requirements:** FR-LIV-002/003/017/019/020/021/022, FR-CAP-001–004, FR-CTL-001.

### 4.14 Guest flows

#### W-GST-01 Guest invitation landing
- **Behavior:** read the token from the fragment and strip it. Show assessment title, academy name, window with timezone and expiry. Ask for the guest's name only if required. Then enter the assessment room (W-RUN-01…08).
- **States:** expired, revoked or used link → neutral "This link is no longer valid. Contact the person who invited you." A result link opened here cannot start anything.
- **API:** Missing. **Requirements:** FR-IDN-003, FR-ADM-001, FR-INV-004.

#### W-GST-02 Guest result
- **Behavior:** separate result token. Shows the final released score and release date only. Invalid or withdrawn results show "This result is no longer available."
- **API:** Missing. **Requirements:** FR-RES-003, FR-RPT-002.

### 4.15 Platform-operator console (separate origin)

| Screen | Content | Current backend |
| --- | --- | --- |
| **W-OPS-01 Sign in** | Operator credentials and MFA | Missing (operator HTTP login not exposed) |
| **W-OPS-02 Academies** | List with status (active, suspended); *Provision academy* (name and initial admin email; the operator never sets passwords) | CLI only: `--provision-academy`, `--set-academy-status` |
| **W-OPS-03 Academy detail** | Initial admin invitation status, *Reissue initial admin invitation*, *Recover academy-admin MFA* (with recorded identity-verification basis) | CLI only: `--reissue-initial-admin`; recovery not exposed |

- **Rules:** no browsing of academy academic data or evidence. Every action audited. **Requirements:** FR-ORG-005, October 31 amendment, AUTH-E02.

### 4.16 System pages

| Page | When | Copy |
| --- | --- | --- |
| Not found | `404`, foreign or unauthorized IDs | "Not found or no longer available." |
| Access denied | `403 access_denied` | "You don't have permission to do this." |
| Session ended | `401 authentication_required` | "Your session has ended. Sign in again." Return to the same page after sign-in. |
| Temporarily unavailable | `503`, honoring `Retry-After` | "Temporarily unavailable. We'll retry automatically." |
| Feature not available | Gated endpoints | "This feature is not available yet." |
| Unsupported device | Phone, tablet or unqualified browser for the assessment room | "Use a supported desktop or laptop browser to take this assessment." |

## 5. Web-specific technical notes

- **Session:** browser cookie (`Secure`, `HttpOnly`, `SameSite=Strict`) plus CSRF header from `/csrf` or `/session/csrf`. Never store session credentials in `localStorage`. Idle expiry is 7 days and absolute expiry is 21 days.
- **Uploads:** multipart with progress bars. Validate type and size client-side for feedback only; the server remains authoritative.
- **Live updates:** Server-Sent Events for generation; polling for dashboards until an event contract exists.
- **Audio:** recording uses an independent browser capture path (AudioWorklet is a candidate) separate from LiveKit; the room must surface capture and upload health but never let the participant control segments.
- **Internationalization:** RTL-ready layout (OD-02); store user-entered academic text exactly as typed.
