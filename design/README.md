# TeachKit client design — web and mobile

**Scope:** user-facing design for the two planned TeachKit clients: the React/TypeScript/Vite **web application** and the Flutter/Dart **mobile management application**. It describes what each client covers, how it is organized, the screens, and the interaction rules the screens must respect.

**Status:** **Proposed design.** This is an engineering UX proposal derived from approved requirements and implemented API contracts. It is not owner-approved product policy, it is not implemented (both `apps/web/` and `apps/mobile/` are empty), and nothing here has been usability-tested. Where this design makes a choice the sources leave open, it is labelled *Design proposal* or listed under [open design decisions](#open-design-decisions).

**Authority and provenance:** written November 30, 2026 against `main` at `d0b7e0d` (PR #23 merged). The controlling sources, in the precedence defined by the [documentation index](../docs/README.md#source-authority-and-decisions), are:

| Source | Used for |
| --- | --- |
| [SRS v0.2.1](../docs/TeachKit-SRS-v0.2.1.pdf) FR/NFR/CON requirements | Functional coverage of each screen. Requirement IDs are cited throughout. |
| [October 25 MFA](../docs/reconciliation/2026-10-25_AUTHENTICATION_MFA_AMENDMENT.md), [October 31 session/onboarding](../docs/reconciliation/2026-10-31_AUTHENTICATION_SESSION_ONBOARDING_AMENDMENT.md), [November 2 decisions](../docs/authentication/2026-11-02_AUTHENTICATION_DECISIONS.md) | Login, MFA, invitation and reset behavior. These supersede the SRS where they conflict (for example, MFA is optional for every role, including administrators; staff invitations expire after 72 hours, trainee invitations after 7 days). |
| [November 17 rubric](../docs/question-bank/2026-11-17_RUBRIC_ARCHITECTURE_AMENDMENT.md), [November 26 generation](../docs/question-bank/2026-11-26_AI_QUESTION_GENERATION_AMENDMENT.md), [November 28 structured marking](../docs/question-bank/2026-11-28_STRUCTURED_CRITERION_MARKING_AMENDMENT.md) amendments | Question Bank, rubric and generation screens. |
| [ADR-0009](../docs/adr/0009-course-and-group-scoped-authorization.md) and the [authorization matrix](../docs/reconciliation/10_AUTHORIZATION_MATRIX.md) | Who sees which screen and action. |
| [MVP architecture](../docs/reconciliation/06_TEACHKIT_ARCHITECTURE_MVP.md) and [attempt state model](../docs/reconciliation/09_ATTEMPT_STATE_MACHINE.md) | Assessment-room flow and status presentation. The state model is itself engineering-proposed. |
| [Authentication API v1](../docs/authentication/AUTHENTICATION_API_V1_CONTRACT.md), [authorization administration API](../docs/authorization/AUTHORIZATION_ADMINISTRATION_API_V1_CONTRACT.md), [course creation API](../docs/authorization/COURSE_CREATION_API_V1_CONTRACT.md), [Question Bank API](../docs/question-bank/API_CONTRACTS.md), [generation backend](../docs/question-bank/GENERATION_BACKEND.md) | API mapping and readiness of each screen. |

**Current applicability:** the documents describe the full MVP client surface. Most of that surface has **no backend API yet**; each screen states its API readiness (see [readiness labels](#api-readiness-labels)). This design does not activate gated endpoints, authorize migrations, or claim production readiness.

## Documents

| Document | Covers |
| --- | --- |
| This README | Platform split, users, product-area coverage matrix, shared design foundations, status presentation, open design decisions |
| [Web application design](WEB_APP_DESIGN.md) | Sitemap, app shells, navigation per role and every web screen: authentication, administration, courses, Question Bank, AI generation, rubrics, assessments, assignments, monitoring, review and release, trainee portal, assessment room, guest flows, operator console |
| [Mobile application design](MOBILE_APP_DESIGN.md) | Management-only mobile scope, navigation, screens per role, mobile authentication and the refusal of voice participation |

## Platform split

| | Web (React, TypeScript, Vite) | Mobile (Flutter, Dart) |
| --- | --- | --- |
| Purpose | Every workflow: management, authoring, AI generation, review, and **voice assessment taking** | **Management dashboards only** |
| Voice assessment | Yes, on qualified desktop/laptop browsers only (CON-004, ASM-003) | **Excluded.** A start attempt is refused with clear guidance to use a desktop or laptop browser (FR-MOB-001) |
| Authentication transport | Browser session cookie with CSRF (`/api/v1/auth/login`) | Bearer credential (`/api/v1/auth/mobile/login`) in platform secure storage |
| Guests | Guest assessment and guest result pages (token links) | Not supported; guests have no account |
| Authorization | Server-enforced role and course/group scope | Identical server checks; "management role/scope checks match web" (FR-MOB-001) |

## Users

The ordinary academy roles are singular: **admin**, **instructor**, **trainee**. Authority also depends on current course membership, group assignment, entitlements and resource state ([ADR-0009](../docs/adr/0009-course-and-group-scoped-authorization.md)). Hiding a menu item is a convenience, never a security control.

| User | What they do in the clients | Key limits the UI must reflect |
| --- | --- | --- |
| **Platform operator** | Provision academies, invite the initial academy admin, set academy status, recover academy-admin MFA | Separate identity, not an academy role. No implicit academy-data browsing. Operator HTTP login is **not implemented**; today these actions exist only as server CLI commands. |
| **Academy admin** | Invite staff and trainees, deactivate accounts, create courses, assign instructors to courses/groups, grant course-creation rights, set academy policy, read-only oversight of content, recordings and results, release instructor-approved results | **Cannot** author, approve or correct academic content or grades. Not a live observer by default. |
| **Instructor** (active course/group member) | Author questions and rubrics, use AI generation, build and publish assessments, assign to their groups, monitor attempts, observe live (listen-only), review, correct, approve and release results, invalidate, authorize retakes | Only within current course/group scope. Creates courses only with an admin-granted course-creation grant. Course instructors are academic peers and may self-approve. |
| **Trainee** (registered) | See assigned assessments, take voice assessments on desktop web, see **released final scores only** | No Question Bank access, no evidence portal, no self-authorized retake. |
| **Guest** | Take one assessment through an individual invitation link; view one released score through a separate result link | No account. An invitation link cannot read results and a result link cannot start an assessment (FR-RES-003). |
| **Listen-only observer** | An instructor with current group scope listening to a live attempt | Cannot speak, interrupt or control questions (FR-OBS-001). Access is revoked immediately if group scope is removed. |

## Product-area coverage

**Key:** **Full** = complete workflow. **Read** = view and lightweight actions only. **—** = not offered.

| Area | Web | Mobile | Main requirements |
| --- | --- | --- | --- |
| Sign-in, MFA, password reset, invitation activation | Full | Sign-in and MFA. Activation and reset open the web pages linked from email. | FR-IDN-006, auth amendments |
| Account security (MFA enrollment, recovery codes, password change, sessions) | Full | Full | Auth API §5 |
| Academy administration (people, invitations, deactivation, instructor assignment, course-creation grants) | Full | Full | FR-ORG-001, FR-CRS-001, ADR-0009 |
| Courses, groups, enrollment | Full | Read, plus roster changes | FR-CRS-001–003 |
| Question Bank browse and search | Full | Read | FR-BNK-001 |
| Manual question authoring and finalization | Full | — *(Design proposal: complex editing is web-only)* | FR-AUT-001, Nov 17/28 amendments |
| AI question generation | Full | — *(file uploads and long review are web-only)* | FR-AUT-009, Nov 26 amendment |
| Course tags | Full | Read | FR-BNK-002–007 |
| Rubric collections | Full | Read | Nov 17 D1–D14 |
| Assessment configuration and publication | Full | Read status | FR-CFG-*, FR-AUT-003–008, FR-AUT-011 |
| Assignments, guest invitations, retakes, scheduling | Full | Status, close, retake *(Design proposal)* | FR-ASN-001, FR-INV-001–004, FR-AUT-005/006 |
| Attempt monitoring dashboard | Full | Full | FR-RPT-012, SYS-OPS-001 |
| Live listen-only observation | Full | — *(Open decision OD-07)* | FR-OBS-001 |
| Review, correction, approval, release, invalidation | Full | Approve and release; correction *(Open decision OD-07)* | FR-RPT-*, FR-RES-002 |
| Exports (PDF, CSV, aggregate CSV) | Full | — | FR-RPT-015 |
| Trainee: my assessments and released scores | Full | Read *(Open decision OD-06)* | FR-ADM-001, FR-RPT-015 |
| **Voice assessment room** | **Full (desktop/laptop only)** | **Refused with guidance** | FR-ADM-007/011, FR-LIV-*, FR-CAP-*, FR-MOB-001 |
| Guest assessment and guest result | Full | — | FR-IDN-003, FR-RES-003 |
| Platform-operator console | Full *(separate protected surface)* | — | FR-ORG-005, auth amendment |

## Shared design foundations

These rules apply to both clients. Each one comes from a requirement or contract; the source is cited.

### Interaction rules derived from requirements

1. **Never collapse independent states.** Execution, evidence, evaluation, review, release, validity and privacy are separate dimensions. Show them side by side. Never show a single "Completed" or "Failed" badge that hides a technical termination, worker failure or held result (SYS-OPS-001, FR-RPT-012, [state model](../docs/reconciliation/09_ATTEMPT_STATE_MACHINE.md#orthogonal-dimensions)).
2. **Participants see the final score only.** Trainee and guest views never show criteria, explanations, transcript, rubric, audio or other participants (FR-RPT-002, FR-RES-003). Use separate participant view models, not filtered staff screens.
3. **Approved content is immutable.** Editing a finalized question, rubric or published assessment is not possible in place. The UI offers **Create successor** instead of an edit button on frozen versions, and always shows which exact version is in use (ADR-0002, FR-CFG-001/002).
4. **Optimistic concurrency is visible.** Every mutation sends the expected row version or academic revision. A `409` conflict opens a **conflict dialog** that shows what changed and offers *Reload latest* (never silent overwrite). Unsaved local edits are preserved for copying (FR-CFG-005).
5. **Retries are idempotent.** Creating resources sends a client-generated UUID or `Idempotency-Key`, generated once per logical action and reused on retry. Submit buttons disable while pending and recover from network failure by retrying the same key (course creation, question creation, generation admission).
6. **Reasons are mandatory where the backend requires them.** Deactivation, instructor assignment and revocation, grant changes, grade corrections, invalidation and retake authorization use a **reason dialog** with a required text field (authorization administration API, FR-RPT-014, FR-RES-002, FR-INV-002).
7. **Errors do not disclose.** A missing, foreign or unauthorized resource is shown as "Not found or no longer available", with no hint about whether it exists (`404` by design). Authentication failures use generic wording ("Email or password is incorrect") and never confirm whether an account exists. Forgot-password always shows the same confirmation.
8. **Times are unambiguous.** Every schedule shows the date, time **and timezone**, for example "Mon 7 Dec 2026, 14:00 (Africa/Cairo, UTC+02:00)". The assessment timezone is shown alongside the viewer's local time when they differ (FR-INV-003).
9. **Marks are whole numbers.** Allocations and scores are positive integers. Totals are derived from criterion allocations and are never typed by the user (November 28 amendment).
10. **Secrets never appear in URLs, logs or analytics.** Invitation and reset proofs arrive in the URL fragment (`#proof=…`). Read them once, remove them from the address bar with `history.replaceState`, and exclude them from analytics, error reports and referrers. Guest tokens are handled the same way (authorization matrix, NFR-SEC-002).
11. **Keyboard operation is required for critical tasks.** Preflight, Start, recording withdrawal and review controls must work without a pointer, with visible focus and text status/error messages (NFR-QLT-005). The full accessibility target is still open (NFR-TGT-006).
12. **AI output is always a draft.** Generated content is labelled as AI-generated until an instructor saves it as a draft and explicitly finalizes it. AI tag suggestions never become tags without an explicit instructor action (FR-AUT-009, FR-BNK-007).

### Reusable components

| Component | Behavior |
| --- | --- |
| **Status chip set** | One chip per state dimension, with fixed colour and an icon plus text label (colour is never the only signal). See [status presentation](#status-presentation). |
| **Version badge** | `v3 · Draft`, `v2 · Finalized`, `v1 · Legacy marking`. Links to version history. |
| **Conflict dialog** | Shown on `409`. Explains that someone else changed the item, offers *Reload latest*, and keeps a copy of unsaved input. |
| **Reason dialog** | Required reason field, confirmation of consequences, destructive styling for irreversible actions. |
| **Timezone-aware date/time** | Renders an instant with an explicit zone, and a relative hint ("in 2 days"). |
| **Integer marks input** | Stepper limited to positive integers. No decimal entry. |
| **Marking-conditions table** | Rows for score M down to 0, each with a required "expected evidence" text. Adding marks appends blank rows; removing marks warns before deleting evidence. |
| **Evidence citation chip** | In review, a clickable excerpt reference that highlights the cited transcript span and, where a mapping exists, offers an approximate audio seek hint labelled "approximate". |
| **Empty state** | Explains what belongs here and the next action, for example "No questions in this course yet — Create a question or Generate with AI". |
| **Unavailable state** | For gated or failed services: "This feature is not available yet" or "Temporarily unavailable — try again" (for `503` with `Retry-After`). |

### Status presentation

Proposed chip vocabulary, projected from the [attempt state model](../docs/reconciliation/09_ATTEMPT_STATE_MACHINE.md). The minimal participant-facing projection is pending, failed, ready for review, released, plus explicit invalid or held indicators (Q116).

| Dimension | Values shown to staff |
| --- | --- |
| Execution | Preparing · Active · Completed · Terminated · Preparation failed |
| Terminal reason | Normal · Ended early · Time expired · Inactivity · Technical failure · Recording withdrawn |
| Evidence | Collecting · Finalizing · Ready · Incomplete · Irrecoverable · Restricted |
| Evaluation | Not requested · Pending · Running · Ready · Unscorable · Failed |
| Review | Not required · Required · In review · Approved · Rejected |
| Release | Unreleased · Released · Withdrawn |
| Validity | Undetermined · Valid · Invalid |
| Question disposition | Answered · No answer · Not asked · Interrupted · Evidence unknown · Not selected (follow-up) |

Academic content: Draft · Finalized · Legacy marking (requires revision) · Archived. Invitations: Pending · Accepted · Expired · Revoked.

### Terminology for interface copy

| Use | Meaning | Avoid |
| --- | --- | --- |
| Question version | One exact, versioned question with its own criteria and marks | "Question" when the exact version matters |
| Rubric | A fixed collection of approved question versions from one course | "Rubric" for a single question's criteria; call those **criteria** |
| Criterion / marking conditions | A scored aspect of one question and its evidence for each score | "Weight", "range" |
| Finalize | Explicitly approve and freeze a draft | "Publish" for questions or rubrics |
| Publish | Freeze an assessment version for use | — |
| Assessment | Academic content and configuration | "Exam" in system copy |
| Assignment | Who may take an assessment and when | "Assessment" for scheduling |
| Attempt | One execution of an assessment by one participant | "Session", "submission" |
| Retake | A new attempt under a new entitlement | "Reset", "reopen" |
| Release | Make an approved final score visible to the participant | "Publish result" |

## API readiness labels

Every screen in the client documents carries one of these labels, based on source at `d0b7e0d`:

| Label | Meaning |
| --- | --- |
| **Available** | Endpoint is mapped in current source. Isolated tests exist for authentication and authorization; this is not production qualification. |
| **Gated** | Endpoint source exists but returns unavailable outside the `Qualification` environment, or requires explicit Development configuration. Academic authoring, question detail, manual creation and images are hard-gated (`Enabled => false`). AI generation is registered only in Development/Qualification with `QuestionBank:Generation` enabled. |
| **Missing** | No endpoint exists. The requirement is approved or proposed, but backend work is required before the screen can work. |

**Readiness summary:** authentication, account security, invitations, account deactivation, instructor assignment, course-creation grants and course creation are **Available**. Question Bank authoring, rubrics, assessment rubric configuration and AI generation are **Gated**. Course/group/enrollment listing, Question Bank search, tags, assessment publication, assignments, guest flows, attempts, the voice room, evaluation, review, release, exports and the operator console are **Missing**. Notably, there is no endpoint to **list** courses, accounts or questions, which every management screen needs.

## Open design decisions

These are unresolved by the sources. Each needs the owner or the responsible lead before the affected screen is built.

| ID | Decision | Why it matters | Proposed default |
| --- | --- | --- | --- |
| OD-01 | **How the client learns the academy ID for sign-in.** `LoginRequest` and `ForgotPasswordRequest` require `academyId`, but there is no discovery endpoint, and invitation emails link to one configured page. | Without it, users cannot sign in. | Academy-specific sign-in link (`/a/{academyId}/sign-in`) shared by the academy and remembered on the device. Email-based discovery risks account enumeration and needs security review. |
| OD-02 | **Interface language and right-to-left layout.** Arabic/English is product intent for assessments; interface localization is not decided. | Retrofitting RTL is expensive. | Build both clients RTL-ready (logical CSS properties, mirrored icons, Flutter `Directionality`). Ship English first unless the owner decides otherwise. |
| OD-03 | **Supported desktop browser matrix.** NFR-TGT-007 is open. | The assessment room must block unsupported browsers. | Gate on qualified builds only, from the G-12 results. |
| OD-04 | **Accessibility target.** NFR-TGT-006 is open; NFR-QLT-005 is proposed. | Affects every component. | Meet NFR-QLT-005 now and design to WCAG 2.2 AA as a working goal, without claiming conformance. |
| OD-05 | **Instructor-issued trainee invitations.** FR-ORG-001 lets instructors invite and enroll trainees in their courses, but the implemented invitation API is admin-only. | Determines who sees the invitation screen. | Show it to admins only until the API supports course-scoped instructor invitations. |
| OD-06 | **Trainee use of the mobile app.** Mobile is "management dashboards"; trainee use is not stated. | Scope of mobile trainee screens. | Read-only "My assessments" and "My results", with Start refused and redirected to desktop web. |
| OD-07 | **Evidence playback, live observation and grade correction on mobile.** | Privacy exposure and screen size. | Keep audio playback, live observation and correction web-only for MVP. Allow approve and release on mobile. |
| OD-08 | **Platform-operator console placement.** It must be a "protected platform-operator web dashboard", but operator HTTP login does not exist. | Separate origin or route, hardening. | A separate origin (for example `ops.` subdomain) with its own sign-in, never reachable from academy navigation. |
| OD-09 | **Notifications.** No requirement defines in-app or push notifications beyond email. | Mobile expectations. | No push notifications in MVP. Show counts on dashboards. |
| OD-10 | **Who may lower tag capacity and below-current-count behavior.** The authorization matrix notes this is unratified. | Admin settings screen. | Prevent lowering the limit below the active count (current FR-BNK-003 guard). |

## Maintaining these documents

- Update the relevant screen when an API contract changes, and change its readiness label only from source evidence.
- Keep requirement IDs in each screen so traceability survives. Do not copy policy text here; link to the controlling document.
- A design choice that changes product behavior needs an owner decision recorded in the [approved decision chain](../docs/reconciliation/README.md), not just an edit here.
- When visual designs (Figma or similar) exist, link them from the relevant screen rather than duplicating them.
