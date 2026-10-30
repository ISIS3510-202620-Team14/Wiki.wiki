# ENAd Móvil — Sprint 3

ENAd helps teachers manage students, attendance, assessments and teaching hours in schools with limited connectivity.

**Source of truth:** [team implementation matrix][matrix], **BQ MATRIX** tab, reviewed on **30 October 2026**. This page uses its current F01–F29, BQ 1–14 and NF1–NF4 IDs. Older PR titles keep their original IDs; match them by feature name.

**Evidence:** “Merged” means code is in `main`, not that it was deployed or tested on a phone. Matrix ownership and implementation contributions are listed separately when they differ. Samuel Charry is the editor of this update, not the author of every feature.

## Table of Contents

1. [Features](#1-features)
2. [Business Questions](#2-business-questions)
3. [Eventual Connectivity](#3-eventual-connectivity)
4. [Local Storage and Architecture](#4-local-storage-and-architecture)
5. [Multi-threading and Concurrency](#5-multi-threading-and-concurrency)
6. [Caching](#6-caching)
7. [Ethics](#7-ethics)
8. [Validation and Delivery](#8-validation-and-delivery)
9. [Work Distribution](#9-work-distribution)

### Subgroups

| Kotlin | GitHub | Flutter | GitHub |
|---|---|---|---|
| Santiago Quiroz | [SantiagoKiki](https://github.com/SantiagoKiki) | Samuel Charry | [SamuelCharry](https://github.com/SamuelCharry) |
| Sebastián Rodríguez | [SebasRodriT](https://github.com/SebasRodriT) | Juan Triviño | [Juanesillo](https://github.com/Juanesillo) |
| Mateo Cante | [mateo-1046](https://github.com/mateo-1046) | Isabela Mantilla | [imantilla20](https://github.com/imantilla20) |

---

## 1. Features

### 1.1 Normal features

These are user tasks and reports, including Sprint 2 features retained in Sprint 3. Storage, caching and concurrency are implementation strategies, not extra user features. Links identify contributions; section 8 records delivery limits.

| ID | Feature | Kotlin contributions | Flutter contributions |
|---|---|---|---|
| F01 | Student management and profiles | Mateo Cante: student UI [PR #11][K11]; Sebastián Rodríguez: shared CRUD [backend #2][B2]; Santiago Quiroz: scanner integration [#47][K47]. | Samuel Charry: profiles [PR #17][F17]; Isabela Mantilla: subject screens [#8][F8]. |
| F02 | Session attendance | Mateo Cante: initial list [PR #11][K11]; Santiago Quiroz: offline sync/conflicts [#48][K48], [#50][K50]. | Samuel Charry: validation, local save and conflicts [PR #18][F18], [#19][F19]. |
| F03 | Planned and worked hours | Sebastián Rodríguez: hours/context [PR #12][K12], [#52][K52]; Santiago Quiroz: flow integration [#47][K47]. | Juan Triviño: original view [PR #3][F3] and suggestions [#28][F28]; Samuel Charry: validation and durable save [#18][F18], [#19][F19]. |
| F04 | Reading and mathematics assessments | Mateo Cante: subject flow [PR #14][K14], offline evaluations [#89][K89]. | Isabela Mantilla: subject screens [PR #8][F8]; Samuel Charry: shared local queue [#19][F19]. |
| F05 | Classification by level | Mateo Cante: classification and timing [PR #14][K14], [#24][K24]. | Isabela Mantilla: subject flow and timing report [PR #8][F8], [#26][F26]. |
| F06 | Groups and members | Sebastián Rodríguez: groups [PR #26][K26]; Mateo Cante: shared CRUD [backend #3][B3]. | Juan Triviño: groups UI/API [PR #4][F4], [#11][F11]. |
| F07 | Rule-based automatic grouping | Sebastián Rodríguez: grouping [PR #26][K26]. | Juan Triviño: populate eligible students by level, grade and name [PR #30][F30]. Separate from F27's recommendation. |
| F08 | ENAd activity catalog and planning | Santiago Quiroz: activity flow [PR #32][K32]; Sebastián Rodríguez: activity guide [#66][K66]. Legacy custom-activity options still need scope alignment. | Samuel Charry: backend catalog [PR #17][F17]; Juan Triviño: library cards and visible plan [#34][F34]. |
| F09 | Teacher profile | Sebastián Rodríguez: Mis datos [PR #16][K16]; Santiago Quiroz: real profile data [commit][Kprofile]. | Samuel Charry: teacher profile flows [PR #17][F17]. |
| F10 | Submission history, pending work and retries | Santiago Quiroz: sync results [PR #48][K48], [#50][K50]; Sebastián Rodríguez: Mis datos [#16][K16]. | Samuel Charry: history, status and retry [PR #17][F17], [#19][F19]. |
| F11 | Guided teacher tasks | Sebastián Rodríguez: guide parity [PR #66][K66]; Santiago Quiroz: usage/step reporting [#80][K80], [#87][K87]. | Samuel Charry: hours, attendance, evaluation and planning guides [PR #18][F18], [#19][F19]. |
| F12 | Sync and conflict reports | Sebastián Rodríguez: grouping sync [PR #21][K21]; Santiago Quiroz: conflicts [#50][K50]. | Juan Triviño: grouping sync [PR #24][F24], [#40][F40]; Samuel Charry: conflicts [#19][F19], [#44][F44]. |
| F13 | Classification-time report | Mateo Cante: [PR #24][K24], [backend #10][B10]. | Isabela Mantilla: [PR #26][F26], [backend #19][B19]. |
| F14 | Scan quality and correction reports | Mateo Cante: [PR #71][K71], [#82][K82], [backend #17][B17], [#20][B20]. | Isabela Mantilla: final integration [PR #38][F38]. Juan Triviño's earlier [#35][F35] was reverted by [#37][F37]. |
| F15 | Activity use and assessments by grade/subject | Mateo Cante: activity owner in matrix; Sebastián Rodríguez: assessment report [PR #74][K74]. | Isabela Mantilla: activity ranking [PR #12][F12], [#25][F25], and assessment report [#33][F33]. |
| F16 | Tutorial abandonment and skipped steps | Santiago Quiroz: [PR #87][K87], [backend #21][B21]. | Samuel Charry: [PR #44][F44]; versioned report depends on open [backend #24][B24]. |

### 1.2 Special features

Required categories: **sensor, Type 2 BQ, context-aware, smart, authentication and external service**. One feature can meet more than one category. F19 remains a Type 2 feature but is **not an additional question in the current 14-BQ list**.

| ID | Feature / category | Purpose | Kotlin contributions | Flutter contributions |
|---|---|---|---|---|
| F17 | Multi-page camera/OCR import — Sensor + Smart | Read paper rosters locally; review rows before importing identification. Attendance is marked separately. | Santiago Quiroz: [PR #20][K20], [#53][K53], duplicate handling [#86][K86]. | Samuel Charry: [PR #9][F9], [#19][F19], cache/cleanup [#49][F49], geometry validation [#57][F57]; Isabela Mantilla: capture/review telemetry [#38][F38]. |
| F18 | Light/motion assisted capture — Sensor | Hints, torch and optional steady-phone auto capture. | Mateo Cante: [PR #65][K65], [#71][K71]. | Isabela Mantilla: [PR #31][F31], [#38][F38]; Samuel Charry: failed sensor readings [#57][F57]. |
| F19 | Personal tutorial summary — BQ T2 | Started/completed guides and most-used guide, for this account on this device. | Santiago Quiroz: [PR #80][K80]; Sebastián Rodríguez: underlying guides [#66][K66]. | Samuel Charry: [PR #19][F19], damaged-event handling [#57][F57]. |
| F20 | Replaced attendance marks — BQ T2 | Sent/kept values, student/date and Reviewed action. | Santiago Quiroz: [PR #50][K50]. | Samuel Charry: [PR #19][F19]. |
| F21 | Weekly opens — BQ T2 | Teacher's personal weekly usage. | Santiago Quiroz: [PR #22][K22]. | Juan Triviño: [PR #24][F24], [#40][F40]. |
| F22 | Subject classification progress — BQ T2 | Assessed-student counts and percentage per subject. | Mateo Cante: matrix owner; Santiago Quiroz: earlier implementation [PR #33][K33]. | Isabela Mantilla: parity and calculation reuse [PR #50][F50]. |
| F23 | Days since last assessment — BQ T2 | Identify students needing another assessment. | Sebastián Rodríguez: [PR #78][K78]. Matrix owner still unconfirmed. | Samuel Charry: current owner; no merged implementation found. Juan Triviño's [PR #36][F36] was closed without merge. |
| F24 | Session suggestion — Context-aware | Suggest institution/group using location and schedule; teacher confirms. | Sebastián Rodríguez: [PR #25][K25], [#52][K52]. | Juan Triviño: [PR #28][F28]; Isabela Mantilla: presence refresh [#29][F29]; Samuel Charry: stale/invalid GPS checks [#57][F57]. |
| F25 | Suggested hours — Context-aware | Use presence and attendance, cap to planned hours, allow correction. | Sebastián Rodríguez: [PR #52][K52], [backend #11][B11]. | Juan Triviño: [PR #28][F28]; Isabela Mantilla: context fixes [#29][F29]. |
| F26 | Next task on Today — Context-aware | Suggest a task from schedule and completed work. | Mateo Cante: [PR #70][K70]. | Juan Triviño: [PR #28][F28]; Isabela Mantilla: [#29][F29]. |
| F27 | Grouping-method recommendation — Smart / BQ T5 | Suggest automatic/manual from comparable past choices; teacher can override. | Sebastián Rodríguez: [PR #26][K26]. | Juan Triviño: [PR #10][F10], [#15][F15], [backend #8][B8]. |
| F28 | Registration and login — Auth | Firebase session, role and authorized institutions. | Santiago Quiroz: [PR #19][K19]; Mateo Cante: institutions [#23][K23]. | Samuel Charry: [PR #1][F1], [#19][F19], analytics isolation [#57][F57]; Isabela Mantilla: forms/accessibility [#32][F32]. |
| F29 | Brevo welcome email — External service | Backend requests email after signup; email failure does not undo account creation. | Mateo Cante: backend client/template [backend #9][B9], [commit][Bbrevo]. | Isabela Mantilla: feedback [PR #27][F27]; Samuel Charry: provider acceptance versus delivery [#57][F57]. |

Samuel Charry's [PR #57][F57] marks his six scoped corrections with `# samuel charry contribution`. It does not replace credit for the original features.

---

## 2. Business Questions

### 2.1 Current questions and owners

The matrix has **14 questions: T1 = 2, T2 = 4, T3 = 4, T4 = 2, T5 = 2**. These IDs are its **Orden** values.

| BQ | Type | Question | Kotlin owner | Flutter owner |
|---|---|---|---|---|
| 1 | T1 | What percentage of grouping sessions takes more than 24 hours to sync or ends in error? | Sebastián Rodríguez | Juan Triviño |
| 2 | T1 | What percentage of attendance marks conflicts between devices, by institution, connectivity and platform? | Santiago Quiroz | Samuel Charry |
| 3 | T2 | How many times has this teacher opened the app this week? | Santiago Quiroz | Juan Triviño |
| 4 | T2 | Which of this teacher's attendance marks were not applied, and what value was kept for each student? | Santiago Quiroz | Samuel Charry |
| 5 | T2 | How many days have passed since each student was last assessed in each subject? | Unconfirmed in matrix; implementation: Sebastián Rodríguez | Samuel Charry |
| 6 | T2 | How many students has the teacher assessed in each subject? | Mateo Cante | Isabela Mantilla |
| 7 | T3 | How long does a teacher take to classify 25 students? | Mateo Cante | Isabela Mantilla |
| 8 | T3 | Do well-lit, steady photos recognize more rows and fail less? How many use auto capture? | Mateo Cante | Isabela Mantilla |
| 9 | T3 | What share of scanned rows does the teacher edit or delete, and which field is corrected most? | Mateo Cante | Isabela Mantilla |
| 10 | T3 | At which tutorial steps do teachers leave most, and which optional steps do they skip? | Santiago Quiroz | Samuel Charry |
| 11 | T4 | Which activity is used most? | Mateo Cante | Isabela Mantilla |
| 12 | T4 | For each grade, how many assessments does each subject have, and which is used least? | Sebastián Rodríguez | Isabela Mantilla |
| 13 | T5 | Given the subject and class size, which grouping method is the teacher most likely to choose? | Sebastián Rodríguez | Juan Triviño |
| 14 | T5 | Which teachers may stop using the app soon, based on declining weekly opens, so the app can encourage them to return? | Sebastián Rodríguez | Juan Triviño |

### 2.2 Data, calculation and use

T1 measures technical behavior. T2 gives personal feedback to the teacher. T3 informs a feature-design decision. T4 supports foundation/content decisions. T5 predicts a choice or risk and changes an app suggestion; a chart alone is not Type 5.

| BQ | Capture/storage → calculation | Answer and rationale | Evidence / state |
|---|---|---|---|
| 1 | Local grouping sessions retain timestamps, connectivity, platform and version; uploads feed the weekly delayed/error share. | Admin sync report: locate delivery problems; current weeks are provisional. | Sebastián: [Kotlin #21][K21], [Backend #5][B5]; Juan: [Flutter #24][F24], [Flutter #40][F40]. Merged. |
| 2 | Attendance outcome events; `100 × conflicts / (confirmed + conflicts)`. Zero outcomes means no rate. Flutter receipts prevent duplicate retry counts. | Admin conflict report: identify sync problems. Pending/validation failures are not confirmations. | Santiago: [Kotlin #50][K50], [Backend #15][B15]; Samuel: [Flutter #19][F19], [Flutter #44][F44]. Merged; two-phone validation needed. |
| 3 | Opens saved locally, uploaded later; local current-week count. | Today: personal usage offline. Distinct from the admin's global weekly-use percentage. | Santiago: [Kotlin #22][K22], [Backend #6][B6]; Juan: [Flutter #24][F24], [Flutter #40][F40]. Merged. |
| 4 | Retain rejected and server-kept attendance values with student/date. | Teacher review panel. Reviewed acknowledges the notice, not a new overwrite. | Santiago: [Kotlin #50][K50]; Samuel: [Flutter #19][F19]. Merged; Flutter review state is account-scoped. |
| 5 | `levels.{subject}.date` → days in Colombia time. Kotlin highlights >30 days and sorts older assessments first; never-assessed is separate. | Student/subject cards: find who needs assessment. Foundation agreement on the 30-day threshold is still needed. | Sebastián: [Kotlin #78][K78], merged. Samuel: Flutter parity assigned, not found in main. Juan's [Flutter #36][F36] is closed/unmerged. |
| 6 | Assessed active students per subject / eligible roster; show counts and percentage. | Evaluation menu: personal coverage. Empty data must not imply complete coverage. | Mateo: matrix owner; Santiago: [Kotlin #33][K33]. Isabela: [Flutter #50][F50], merged. |
| 7 | Classification-session duration and completed-student count → report for the 25-student task. | Admin Classification: decide whether to simplify the flow, not rank teacher quality. | Mateo: [Kotlin #24][K24], [Backend #10][B10]; Isabela: [Flutter #26][F26], [Backend #19][B19]. Merged. |
| 8 | `scan_page`: light, steadiness, torch, auto capture, row count and OCR failure → comparison by capture conditions. | Admin Scan: retain or simplify capture assistance. Association alone does not prove a causal benefit. | Mateo: [Kotlin #71][K71], [Backend #17][B17]; Isabela: [Flutter #38][F38]. Merged. |
| 9 | `scan_review` at import: kept/edited/deleted counts and edited fields, never names or OCR text. | Admin Review: improve parser fields or simplify review. Cancelled scans are not completed imports. | Mateo: [Kotlin #82][K82], [Backend #20][B20]; Isabela: [Flutter #38][F38]. Merged. |
| 10 | Tutorial events with run IDs → distinct runs, skips and abandonment, separated by platform/step version. | Admin Guides: improve difficult steps; small samples give no conclusion. | Santiago: [Kotlin #87][K87], [Backend #21][B21]. Samuel: [Flutter #44][F44], merged; [Backend #24][B24] still needs merge/deployment for Flutter's versioned report. |
| 11 | `activity_selected` counts → activity ranking. | Admin Activities: content support. Use is not evidence of children's preference or learning impact. | Mateo: Kotlin owner; Santiago: admin integration [Kotlin #48][K48]. Isabela: [Flutter #12][F12], [Flutter #25][F25], [Backend #12][B12]. |
| 12 | Assessments of active students grouped by grade/subject, optionally by school. | Admin Assessments: foundation support for underused subjects. | Sebastián: [Kotlin #74][K74], [Kotlin #91][K91], [Backend #18][B18]; Isabela: [Flutter #33][F33]. Merged. Flutter lacks K91's durable file fallback. |
| 13 | Similar subject/class-size grouping history → majority method, with at least three comparable events. | Group creation: explain confidence, preselect and allow override. A history-based rule, not a trained model. | Sebastián: [Kotlin #26][K26]; Juan: [Flutter #10][F10], [Flutter #15][F15], [Backend #8][B8]. Merged. |
| 14 | Last complete week's opens versus previous three weeks; flag established habits dropping by at least half. No prediction without enough history. | Optional Today card with attendance shortcut and dismiss; log display/use to evaluate it. | Juan: [Flutter #39][F39], merged. Sebastián: Kotlin owner, equivalent not found. Multi-week physical trial not evidenced. |

Short contributor names in this table refer to the full names in section 2.1 and the subgroup table.

### 2.3 Traceability and Sprint 2 corrections

The historical [Sprint 1 list][sprint1] is unchanged. The matrix is the current team list; it does not by itself prove course approval of every reformulation.

| Current BQ | Sprint 1 origin/change | Reason and responsibility |
|---|---|---|
| 1 | Original #2: grouping count → delayed/error share. | Offline delivery reliability. Sebastián Rodríguez / Juan Triviño. |
| 2, 4 | New conflict-rate and personal review questions. | Expose competing writes. Santiago Quiroz / Samuel Charry. |
| 3 | Original #6: global weekly use → this teacher's count. | Align Type 2 with the individual. Santiago Quiroz / Juan Triviño. |
| 5, 6 | Revised personal assessment questions. | Recency/coverage. BQ 5: Kotlin owner unconfirmed, Samuel Charry in Flutter; BQ 6: Mateo Cante / Isabela Mantilla. |
| 7 | Original #9: time to classify 25 students. | Retain usability question. Mateo Cante / Isabela Mantilla. |
| 8, 9 | New scanner-quality/review questions. | Evaluate capture/OCR. Mateo Cante / Isabela Mantilla. |
| 10 | Original #10: workflow drop-off → tutorial-step abandonment/skips. | Focus the design decision. Santiago Quiroz / Samuel Charry. |
| 11, 12 | Original #11/#12: activity/assessment use. | Foundation content planning; reading and mathematics. Mateo Cante / Isabela Mantilla; Sebastián Rodríguez / Isabela Mantilla. |
| 13, 14 | Original #14/#13, respectively. | Grouping choice and re-engagement. Sebastián Rodríguez / Juan Triviño. |

The old library-versus-own-activities question (original #4, old Sprint 3 row 2) is **retired from the active list** because teachers use ENAd activities. Samuel Charry's F19 describes one account/device's tutorial usage, not a global share of teachers. It remains a feature without increasing the current four Type 2 BQs.

**Historical IDs:** BQ02 → current BQ 1; BQ15 → 2; BQ06 → 3; BQ16 → 4; BQ09 → 7; BQ11 → 11; BQ14 → 13. Old wiki row 13 → current BQ 10. Legacy BQ04/tutorials → F11/F19, not current BQ 5. Older PRs also use different feature and NF numbers.

---

## 3. Eventual Connectivity

### 3.1 Current strategy IDs

| Matrix ID | Strategy | Kotlin owner | Flutter owner |
|---|---|---|---|
| NF1 | Durable local storage, extending Sprint 2 | Santiago Quiroz | Samuel Charry |
| NF2 | Byte-bounded thumbnail cache | Santiago Quiroz | Samuel Charry |
| NF3 | Bounded camera/OCR concurrency | Santiago Quiroz | Samuel Charry |
| NF4 | Offline-first saves, persistent outbox and retry | Santiago Quiroz | Samuel Charry |

These are the owners in **BQ MATRIX**. Sebastián Rodríguez, Mateo Cante, Juan Triviño and Isabela Mantilla also contributed strategies in their modules, credited below.

**Why offline-first:** a network-only save can block a class or lose work. Save on the device first, then upload. Local persistence confirms the phone save; only a backend response confirms delivery. Connectivity is a retry signal, not proof of internet access.

### 3.2 Scenarios

| Features / scenario | Kotlin behavior and contributors | Flutter behavior and contributors | Reason / limit |
|---|---|---|---|
| F28–F29: first login/signup offline | Network required; existing Firebase session persists. Santiago Quiroz / Mateo Cante [Kotlin #19][K19], [Kotlin #23][K23], [Backend #9][B9]. | Network required; existing session/download supports later offline use. Samuel Charry / Isabela Mantilla [Flutter #19][F19], [Flutter #27][F27], [Flutter #32][F32], [Flutter #57][F57]. | Never claim an account/email was created offline. First installation needs online setup. |
| F01–F05, F20: student/attendance/assessment/hours work offline | Room-backed attendance/hours; pending evaluations in preferences/WorkManager. Santiago Quiroz / Sebastián Rodríguez / Mateo Cante [Kotlin #48][K48], [Kotlin #52][K52], [Kotlin #89][K89]. | Eligible mutations saved to SQLite before success. Samuel Charry's queue [Flutter #19][F19] supports Isabela Mantilla's subject flow [Flutter #8][F8]. | Survive closure; drafts remain drafts until Save. |
| F06–F07, F27, BQ 1: groups/choices offline | Room records/events and scheduled upload. Sebastián Rodríguez [Kotlin #26][K26]. | Shared outbox plus grouping-sync metric store. Juan Triviño [Flutter #24][F24], [Flutter #30][F30]; Samuel Charry [Flutter #19][F19]. | Respect record dependencies; insufficient cached history means no recommendation. |
| F08: activity planning offline | Firestore selected-activity events. Santiago Quiroz [Kotlin #32][K32]. | Downloaded catalog, queued plans/events. Samuel Charry [Flutter #17][F17], [Flutter #19][F19]; Juan Triviño [Flutter #34][F34]. | Missing download is not an empty catalog. Kotlin's legacy custom options need scope review. |
| F09–F10: profile/history | Real profile and pending summaries. Santiago Quiroz / Sebastián Rodríguez [Kprofile], [Kotlin #16][K16], [Kotlin #48][K48]. | Downloaded profile and local history/retry. Samuel Charry [Flutter #17][F17], [Flutter #19][F19]. | Pending work is not confirmed work. |
| F11, F19, F21–F23: guides/personal feedback | Local guide/open counts and saved student lists. Santiago Quiroz [Kotlin #22][K22], [Kotlin #80][K80]; Sebastián Rodríguez [Kotlin #78][K78], [Kotlin #83][K83]; Mateo Cante owns F22. | Local guides/opens and downloaded coverage. Samuel Charry [Flutter #19][F19], Juan Triviño [Flutter #24][F24], Isabela Mantilla [Flutter #50][F50]. F23 missing in main. | Feedback reflects available data, not necessarily a fresh server snapshot. |
| F17–F18: scan offline | Camera/sensors/on-device OCR, import to Room. Santiago Quiroz [Kotlin #53][K53], [Kotlin #86][K86]; Mateo Cante [Kotlin #65][K65]. | Local OCR/review/import and explicit sensor errors. Samuel Charry [Flutter #19][F19], [Flutter #49][F49], [Flutter #57][F57]; Isabela Mantilla [Flutter #31][F31], [Flutter #38][F38]. | No photo upload; mobile camera flow is not a verified web feature. |
| F24–F26: context offline | Downloaded schedules/campuses and foreground location. Sebastián Rodríguez [Kotlin #52][K52], Mateo Cante [Kotlin #70][K70]. | Downloaded data/day context. Juan Triviño [Flutter #28][F28], Isabela Mantilla [Flutter #29][F29], Samuel Charry [Flutter #57][F57]. | Denied location/missing data permits manual choice; no GPS movement history. |
| F12–F16: reports offline | Memory cache; BQ 12 also has a timestamped private file. Sebastián Rodríguez [Kotlin #49][K49], [Kotlin #91][K91]; Mateo Cante [Kotlin #71][K71], [Kotlin #82][K82]; Santiago Quiroz [Kotlin #50][K50], [Kotlin #87][K87]. | Memory cache, explicit errors/retry. Juan Triviño [Flutter #24][F24], Isabela Mantilla [Flutter #33][F33], [Flutter #38][F38], Samuel Charry [Flutter #44][F44]. | Cache miss is not a valid zero report. K91 file fallback is not yet in Flutter. |
| BQ 14: prediction offline | No equivalent found; owner Sebastián Rodríguez. | Saved weekly opens; no prediction without enough history. Juan Triviño [Flutter #39][F39]. | Never fabricate a risk score for a new user. |
| Network drops / Wi-Fi without internet | WorkManager retries pending work. Santiago Quiroz / Sebastián Rodríguez / Mateo Cante [Kotlin #48][K48], [Kotlin #26][K26], [Kotlin #89][K89]. | Persistent pending queue; backoff, jitter and Retry-After. Samuel Charry [Flutter #19][F19], [Backend #16][B16]. | Avoid lost work and immediate retry loops. |
| Response lost after server write | Module-specific retries; no universal operation-receipt guarantee. Santiago Quiroz / Sebastián Rodríguez / Mateo Cante. | Retry same operation ID; transactional stored receipt. Samuel Charry [Backend #16][B16], [Flutter #19][F19]. | One sender alone does not guarantee idempotency. |
| Conflicting attendance on two phones | Compare remembered base with downloaded server value; record replaced mark. Santiago Quiroz [Kotlin #50][K50]. | Server version check and write in one transaction; retain rejected payload. Samuel Charry [Backend #14][B14], [Backend #16][B16], [Flutter #19][F19]. | Kotlin's read-then-write check is not equivalent atomic protection; parity test required. |
| Closure, expired session or account change | Module-specific database/preferences/workers; account-change test required. Santiago Quiroz / Sebastián Rodríguez / Mateo Cante. | UID-scoped queue, session checks and shared worker lease. Samuel Charry [Flutter #19][F19]. | Retain pending work without exposing/sending it as another teacher. |
| Failed download/refresh | Keep saved lists/report timestamp. Sebastián Rodríguez [Kotlin #83][K83], [Kotlin #91][K91]. | Keep last complete snapshot and pending changes. Samuel Charry [Flutter #19][F19]. | Do not replace a failed download with a successful empty list. |

**Flutter feedback — Samuel Charry ([Flutter #19][F19]):** one check means saved on this phone; two mean confirmed by Firebase. Sending, attention and conflict are separate states. No “seen” state.

**Triggers:** Kotlin repositories schedule network-constrained WorkManager jobs. Flutter retries on save, connectivity change, resume and a foreground timer; Android WorkManager also uses the shared queue. Background execution is OS-controlled, not an immediate-delivery guarantee.

### 3.3 Save and retry flow

Samuel Charry's Flutter/shared-backend implementation ([Flutter #19][F19], [Backend #16][B16]). Kotlin's module-specific workers do not all use this same contract.

```mermaid
sequenceDiagram
    participant T as Teacher
    participant D as Local SQLite
    participant S as Sync runtime
    participant B as Firebase backend
    T->>D: Save pending operation
    D-->>T: Saved on this phone
    S->>B: Operation ID and base version
    alt Confirmed
        B-->>S: Result or stored receipt
        S->>D: Mark confirmed
    else Network failure
        S->>D: Keep pending and retry later
    else Version conflict
        B-->>S: Keep server value
        S->>D: Keep rejected local change for review
    end
```

---

## 4. Local Storage and Architecture

### 4.1 What is persisted and why

| App / mechanism | Data and location | Where and why | Contributors / evidence |
|---|---|---|---|
| Kotlin: Room | `AppDatabase` v6: students, attendance, opens, schedules, context, hours and grouping events; `EnadDatabase`: groups/membership. | Query related records and durable pending states. | Santiago Quiroz / Sebastián Rodríguez [Kotlin #48][K48], [Kotlin #26][K26], [Kotlin #52][K52]. |
| Kotlin: private preferences | Attendance base values/review list; account-specific guide counters. | Small sync metadata and Help counters; review list limited to 50 marks. | Santiago Quiroz [Kotlin #50][K50], [Kotlin #80][K80]. |
| Kotlin: private JSON files | Downloaded student lists and assessment report with timestamps. | Network-first reads can fall back to saved responses, scoped to user. | Sebastián Rodríguez [Kotlin #83][K83], [Kotlin #91][K91]. |
| Kotlin: preferences/durable jobs | Auto-capture setting, pending evaluations and classification task data. | Preserve small settings and unfinished uploads. | Mateo Cante [Kotlin #65][K65], [Kotlin #24][K24], [Kotlin #89][K89]. |
| Flutter: Drift/SQLite | Downloaded records, operations, metadata and leases, scoped by UID. | Save work and queued action transactionally; preserve ordering/dependencies. | Samuel Charry [Flutter #19][F19], [database][Fdb], [runtime][Fruntime]. |
| Flutter: migration/review metadata | Legacy hours/drafts and rejected attendance/Reviewed state. | Keep work through upgrades without submitting drafts. | Samuel Charry [Flutter #19][F19]. |
| Flutter: account-specific preferences | Opens, grouping-sync sessions, daily presence/selected group. | Small module records; context stores times, not coordinates. | Juan Triviño [Flutter #24][F24], [Flutter #28][F28]. |
| Flutter: settings/queued events | Auto-capture preference; scan/review counters through shared telemetry. | Retain camera choice and send counts later, without names/photos. | Isabela Mantilla [Flutter #31][F31], [Flutter #38][F38]; Samuel Charry's queue [Flutter #19][F19]. |
| Both: temporary camera files | Photos for local OCR and thumbnails. | Short-lived processing, not a student-photo archive. | Santiago Quiroz [Kotlin #53][K53], [Kotlin #64][K64]; Samuel Charry [Flutter #49][F49]. |

**Sprint 2 correction:** Flutter's old deployment diagram claimed a SQLite outbox before it existed. The current outbox is evidenced by Samuel Charry's Sprint 3 [Flutter #19][F19]/[Backend #16][B16], not retroactive evidence for Sprint 2.

### 4.2 Architecture

**Kotlin:** Santiago Quiroz (attendance/auth/guides/scanner), Sebastián Rodríguez (groups/hours/context/cache), Mateo Cante (evaluations/classification/sensors). Evidence: [Kotlin #48][K48], [Kotlin #53][K53], [Kotlin #83][K83], [Kotlin #85][K85], [Kotlin #89][K89], [Kotlin #91][K91].

```mermaid
flowchart LR
    V[Compose screens] --> M[ViewModels]
    M --> R[Repositories]
    R --> D[(Room / preferences / files)]
    W[WorkManager workers] --> R
    R --> A[Firebase Auth and backend APIs]
    M --> C[Camera and on-device OCR]
    C --> P[Bounded coroutine dispatcher]
```

**Flutter:** Samuel Charry (shared offline infrastructure/auth/scanner), Juan Triviño (grouping/opens/context), Isabela Mantilla (assessments/sensors/admin reports). Evidence: [Flutter #19][F19], [Flutter #24][F24], [Flutter #28][F28], [Flutter #33][F33], [Flutter #38][F38], [Flutter #49][F49].

```mermaid
flowchart LR
    V[Screens] --> M[ViewModels / controllers]
    M --> R[Repositories / API client]
    R --> G[Offline gateway and runtime]
    G --> D[(Drift / SQLite)]
    W[Android WorkManager] --> G
    G --> B[Versioned Firebase sync API]
    B --> T[Firestore transaction and receipt]
    M --> C[Camera / ML Kit / compute parser]
```

The folder layout uses `screens`/`feature` for UI and feature logic, `data` for repositories/infrastructure, `domain` for models/rules and `ui` for shared components. Flutter's platform folders contain platform setup, not additional architecture layers.

**Patterns:** Samuel Charry's login uses MVVM [Flutter #1][F1] and activity creation uses Factory Method [Flutter #17][F17]; Isabela Mantilla added Adapter/Repository work [Flutter #13][F13]; Juan Triviño's grouping recommendation uses interchangeable strategies [Flutter #15][F15]. An automatic button or an if-statement alone is not evidence of the Strategy pattern.

---

## 5. Multi-threading and Concurrency

| Work | Kotlin | Flutter | Why / attribution |
|---|---|---|---|
| Multi-page scanner, NF3 | `HilosOcr`: dedicated 1–2 worker pool; close dispatcher when done. | At most two OCR jobs; mobile `compute` parses geometry outside the UI isolate; native ML Kit recognizes text. | Santiago Quiroz [Kotlin #53][K53] / Samuel Charry [Flutter #19][F19]. Avoid UI freezes and unbounded photo jobs. |
| Page order/cancellation | Preserve page identity/order and review duplicates. | Restore capture order after out-of-order completion; ignore late results and delete late captures. | Santiago Quiroz [Kotlin #53][K53], [Kotlin #86][K86] / Samuel Charry [Flutter #19][F19], [Flutter #49][F49], [Flutter #57][F57]. |
| Attendance/sync uploads | One sync permit and four HTTP permits with coroutine semaphores. | One account queue lease, four independent async uploads and strict per-record order. | Santiago Quiroz [Kotlin #48][K48] / Samuel Charry [Flutter #19][F19]. I/O concurrency is not four CPU threads. |
| Background uploads | Network-constrained core, evaluation and classification workers. | Android WorkManager uses the same durable queue/lease. | Santiago Quiroz / Sebastián Rodríguez / Mateo Cante [Kotlin #48][K48], [Kotlin #26][K26], [Kotlin #89][K89]; Samuel Charry [Flutter #19][F19]. Avoid competing senders. |
| Startup/context | Independent GPS/catalog reads use async/await; calculate presence afterward. | Parallel session/profile/school reads and reuse of context reads. | Sebastián Rodríguez [Kotlin #85][K85]; Isabela Mantilla [Flutter #32][F32], [Flutter #29][F29], based on Juan Triviño [Flutter #28][F28]. |
| Sensor stream | Light/motion callbacks feed capture state. | UI sampling rate, invalid-value handling and listener-scoped subscriptions. | Mateo Cante [Kotlin #65][K65]; Isabela Mantilla [Flutter #31][F31], [Flutter #38][F38]; Samuel Charry [Flutter #57][F57]. |

**Scanner flow — Santiago Quiroz / Samuel Charry ([Kotlin #53][K53], [Flutter #19][F19], [Flutter #49][F49]):**

```mermaid
flowchart LR
    A[Capture pages] --> Q[Bounded queue]
    Q --> O[On-device OCR]
    O --> P[Parse rows]
    P --> R[Restore order and review duplicates]
    R --> T[Teacher confirms import]
    T --> D[Durable local students]
```

Web `compute` does not guarantee a separate CPU isolate. The mobile camera/OCR flow is not claimed as a web feature. Sebastián Rodríguez reports one physical-phone startup measurement in [Kotlin #85][K85]; it is not a benchmark of every screen.

---

## 6. Caching

| Strategy | Where / policy | Invalidation and reason | Contributors / evidence |
|---|---|---|---|
| NF2: byte-bounded LRU thumbnails | Scanner: Kotlin budget = 1/8 of heap; Flutter = 8 MiB. Decode reduced previews around 200 px. | Evict least recently used entries when full; release on cleanup/memory pressure. Immutable scan photos need no TTL. | Santiago Quiroz [Kotlin #64][K64], [Kthumb]; Samuel Charry [Flutter #49][F49], [Fthumb]. |
| Cache-aside reports: LRU + TTL | Up to 32 responses, usually 5-minute TTL; report/filter key; refresh bypasses cache. | Avoid repeated heavy queries; clear on account changes. Flutter conflict reports expire even for past weeks because uploads may arrive late. | Sebastián Rodríguez [Kotlin #49][K49]; Juan Triviño [Flutter #24][F24]; Samuel Charry's correction [Flutter #44][F44]. |
| Shared report-cache reuse | Scan, review and assessment views. | Reuse avoids separate copies per screen; it is not a new eviction algorithm. | Mateo Cante [Kotlin #71][K71], [Kotlin #82][K82]; Isabela Mantilla [Flutter #33][F33], [Flutter #38][F38]. |
| Network-first with durable fallback | Kotlin student lists/BQ 12: private timestamped files. | On network failure show saved data and its age. Flutter BQ 12 lacks this file fallback. | Sebastián Rodríguez [Kotlin #83][K83], [Kotlin #91][K91]. |
| Local-first downloaded snapshot | Flutter SQLite records and pending-change projection. | Refresh only replaces a complete download; failed refresh does not erase local work. | Samuel Charry [Flutter #19][F19], [Fruntime]. |
| Short-lived context reuse | Flutter schools/groups cached within repository for 30 seconds. | Reduce repeated requests during one Today load. | Isabela Mantilla [Flutter #29][F29], based on Juan Triviño [Flutter #28][F28]. |

Thumbnail and report caches **both use LRU**, with different payloads, size limits, expiration and lifecycle. Do not describe them as different eviction algorithms. Whether they count separately for individual grading needs instructor confirmation; both original implementations remain credited.

Cache hit/miss diagnostics and local thumbnail tests are described in [Kotlin #64][K64] (Santiago Quiroz) and [Flutter #49][F49] (Samuel Charry). Fewer requests/reduced decoding are design benefits; battery savings need actual measurement.

---

## 7. Ethics

The matrix contains a **script**, not a verified final video URL. Isabela Mantilla coordinates recording collection. The script assigns the following topics:

| Contributor | Concrete topic/choice | Evidence and boundary |
|---|---|---|
| Santiago Quiroz | Teacher control: conflict notices and OCR review. | [Kotlin #50][K50], [Kotlin #86][K86]. Keeping the server value does not prove it is educationally correct. |
| Sebastián Rodríguez | Data minimization: private files and no location history. | [Kotlin #52][K52], [Kotlin #83][K83]. Very small aggregates can still identify a person. |
| Mateo Cante | Measure the tool, not staff performance: scan conditions/correction counts. | [Kotlin #71][K71], [Kotlin #82][K82], [Backend #20][B20]. No names/OCR text in scan metrics; timing is not a teacher ranking. |
| Samuel Charry | Honest save states and inclusion through guided real tasks. | [Flutter #19][F19], [Flutter #57][F57], [Backend #16][B16]. Neither a network icon nor an email request proves delivery. |
| Juan Triviño | Autonomy: explain recommendations and allow dismiss/override. | [Flutter #15][F15], [Flutter #39][F39]. Majority choice does not prove best teaching practice. |
| Isabela Mantilla | Fair content support: aggregate reports without labeling children. | [Flutter #25][F25], [Flutter #33][F33], [Flutter #38][F38]. Usage does not establish learning impact. |

**Environmental/social trade-offs:** Santiago Quiroz and Samuel Charry bound scanner work and cache thumbnails [Kotlin #53][K53], [Kotlin #64][K64], [Flutter #49][F49]. Sebastián Rodríguez and Juan Triviño reduce report requests [Kotlin #49][K49], [Flutter #24][F24]. Mateo Cante and Isabela Mantilla keep capture/review local [Kotlin #65][K65], [Flutter #31][F31], [Flutter #38][F38]. These choices support older phones and paid mobile data, but no measured energy saving is claimed.

The six members still need evidence of foundation agreements on consent, lost/shared devices, retention and access to small-school aggregates. A script does not establish legal compliance or completed policy work.

---

## 8. Validation and Delivery

### 8.1 Evidence

Reviewed snapshots: Flutter `00b30a9`, Kotlin `f8404c8`, backend `651b4d2`. This is a wiki-only update, not a code change or deployment.

| Evidence | Contributor | Verified scope |
|---|---|---|
| [Flutter #57][F57], implementation `54c0608` | Samuel Charry | 83 local tests passed, clean analysis, Android debug and web builds passed; physical sensor/GPS checks pending. |
| [Flutter #49][F49] | Samuel Charry | 68 local tests, analysis/builds at that revision; cache, cleanup and offline/scanner behavior. Do not add this count to the newer 83 tests. |
| [Flutter #50][F50], [#38][F38] | Isabela Mantilla | Subject progress parity; scan/review events and report contracts. |
| [Flutter #39][F39], [#40][F40] | Juan Triviño | Local re-engagement rule and Kotlin-aligned reports; multi-week physical trial not evidenced. |
| [Kotlin #78][K78], [#85][K85] | Sebastián Rodríguez | Recency tests; reported real-phone startup sample about 4.1 s concurrent versus 6.7 s sequential sum. One observation, not a controlled benchmark. |
| [Kotlin #53][K53], [#64][K64], [#86][K86] | Santiago Quiroz | Scanner pool, thumbnail cache and duplicate handling. Device end-to-end evidence should accompany the demo. |
| [Kotlin #89][K89] | Mateo Cante | Offline evaluation merged; physical acceptance evidence was not supplied in the PR. |
| [Backend #14][B14], [#16][B16] | Samuel Charry | Merged validation/idempotent sync. Merge alone does not identify the production deployment revision. |
| [Backend #24][B24] | Samuel Charry | Open PR: platform/version guide metrics, pagination and index; PR reports eight local tests. |

Cited Flutter tests were run locally and are not committed under the project's current test-publication choice. They do not replace reviewer-visible CI or physical-device evidence.

### 8.2 Delivery checks

| Requirement/check | Current evidence or gap | Responsible |
|---|---|---|
| Current 14-BQ list and reformulations | Section 2 follows matrix, explains types and traces Sprint 1. BQ 5 Kotlin ownership still needs a matrix decision. | Sebastián Rodríguez / Santiago Quiroz confirm ownership; Samuel Charry documents. |
| F23/BQ 5 Flutter parity | Not found in main; closed/unmerged PR is not delivery. | Samuel Charry, current matrix owner. |
| BQ 14 Kotlin parity | Flutter implementation exists; Kotlin equivalent not found. | Sebastián Rodríguez; Juan Triviño's [Flutter #39][F39] is reference. |
| Versioned Flutter tutorial report | Backend #24 needs review/merge, index/function deployment and permitted-data verification. | Samuel Charry, contract review with Santiago Quiroz. |
| Assessment report after offline refresh/restart | Kotlin #91 now has private-file fallback; Flutter does not. | Sebastián Rodríguez / Isabela Mantilla. |
| Two-phone conflicts/account isolation | Flutter transaction/queue tests exist; Kotlin base comparison is not equivalent atomic protection. Preference-based review metadata needs account-change validation. | Santiago Quiroz / Samuel Charry. |
| Airplane mode → save → close → reopen → reconnect | Demonstrate retained work, true status and no duplication on physical phones. | Santiago Quiroz / Samuel Charry: sync; Mateo Cante / Isabela Mantilla: assessments; Sebastián Rodríguez / Juan Triviño: groups/context. |
| Camera/GPS/memory/background behavior | Android/web compile; physical acceptance is incomplete. iOS not built in the Windows validation run. | All six members, demonstrating their assigned modules. |
| Ethics video | Script found; final recording link not supplied. | All six members; Isabela Mantilla coordinates. |
| Distribution and Viva Voce | Add working installation invitations/links and verify a real phone per presenter. No verified distribution link in reviewed page. | Kotlin: Santiago Quiroz, Sebastián Rodríguez, Mateo Cante. Flutter: Samuel Charry, Juan Triviño, Isabela Mantilla. |

These are evidence limits, not extra feature claims. Documentation cannot substitute for missing implementation, deployment or a device demonstration.

### 8.3 Sprint 2 feedback addressed

| Feedback | Correction / evidence | Attribution |
|---|---|---|
| Empty links and outdated/tiny diagrams | Replace templates with PR/source links and readable Mermaid diagrams; identify absent evidence explicitly. | Samuel Charry edits; implementation authors credited above. |
| Missing login/camera in feature table | F28/F17 explicitly included with all 29 matrix features. | Samuel Charry / Santiago Quiroz; later auth/sensor work by Mateo Cante / Isabela Mantilla. |
| BQ wording used wrong population | Retire library/custom from active list; F19 is personal/device-scoped; use 14 current matrix questions. | Samuel Charry documents; owners in section 2. |
| Flutter SQLite outbox claimed too early | Attribute actual outbox to Sprint 3 [Flutter #19][F19]/[Backend #16][B16], not Sprint 2. | Samuel Charry. |
| Misnamed Strategy pattern | Cite interchangeable grouping strategies [Flutter #15][F15]; distinguish design patterns from cache/connectivity policies. | Juan Triviño implements; Samuel Charry clarifies documentation. |
| Weak issue use, vague commits, missing reviews/private board | Link actual work. [Flutter #57][F57] closed #51–#56 on merge. A merge is not a peer review. The nine Flutter PRs sampled in this audit have no submitted reviews; public board visibility is not verified. | Samuel Charry: [Flutter #44][F44], [Flutter #49][F49], [Flutter #57][F57]; every member owns their review/issue history. |
| General environmental/social claims | Specific decisions, beneficiaries and unmeasured limits in section 7. | All six named contributors. |

**Peer-review evidence:** Mateo Cante left a [review comment on Santiago Quiroz's scanner PR](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/53#pullrequestreview-5660938975). Its state is Commented, not Approved. The reviewed Flutter sample was #19, #24, #33, #38, #39, #44, #49, #50 and #57. Do not count merges as submitted reviews.

**Repositories:** [Kotlin][krepo] · [Flutter][frepo] · [Firebase backend][brepo].

**Tracking:** Samuel Charry's “Feature contributions” milestones: [Flutter][fmile], [backend][bmile], [wiki][wmile]. No application PR is approved or merged by this wiki update.

---

## 9. Work Distribution

| Member | Current matrix responsibilities | Other evidenced contributions |
|---|---|---|
| Santiago Quiroz | Kotlin BQ 2, 3, 4, 10; NF1–NF4 mirror for Samuel. | Auth, attendance, scanner, guide usage/conflicts/admin: [Kotlin #19][K19], [Kotlin #48][K48], [Kotlin #50][K50], [Kotlin #53][K53], [Kotlin #64][K64], [Kotlin #80][K80], [Kotlin #87][K87]. Earlier F22: [Kotlin #33][K33]. |
| Sebastián Rodríguez | Kotlin BQ 1, 12, 13, 14; BQ 5 owner still unconfirmed in matrix. | BQ 5 [Kotlin #78][K78]; groups/context/guides/files/cache/parallel startup [Kotlin #26][K26], [Kotlin #52][K52], [Kotlin #66][K66], [Kotlin #83][K83], [Kotlin #85][K85], [Kotlin #91][K91]. BQ 14 parity still missing. |
| Mateo Cante | Kotlin BQ 6, 7, 8, 9, 11. | Assessment/classification/sensors/Today/Brevo/offline evaluation: [Kotlin #14][K14], [Kotlin #24][K24], [Kotlin #65][K65], [Kotlin #70][K70], [Kotlin #71][K71], [Kotlin #82][K82], [Kotlin #89][K89], [Backend #9][B9]. |
| Samuel Charry | Flutter BQ 2, 4, 5, 10; NF1–NF4 mirror for Santiago. | Auth/scanner/attendance/hours/guides/queue/conflicts/cache and six scoped corrections: [Flutter #18][F18], [Flutter #19][F19], [Flutter #44][F44], [Flutter #49][F49], [Flutter #57][F57]. BQ 5 missing in main. Editor of this page. |
| Juan Triviño | Flutter BQ 1, 3, 13, 14. | Groups/hours/context, opens storage, report cache and activity UI: [Flutter #3][F3], [Flutter #4][F4], [Flutter #24][F24], [Flutter #28][F28], [Flutter #30][F30], [Flutter #34][F34], [Flutter #39][F39], [Flutter #40][F40]. |
| Isabela Mantilla | Flutter BQ 6, 7, 8, 9, 11, 12. | Subjects/progress/reports/sensors/email/auth/context: [Flutter #8][F8], [Flutter #26][F26], [Flutter #27][F27], [Flutter #29][F29], [Flutter #31][F31], [Flutter #32][F32], [Flutter #33][F33], [Flutter #38][F38], [Flutter #50][F50]. |

The matrix assigns responsibility; PRs/commits establish specific contributions. Assignment, merging or editing this wiki does not prove sole authorship of a shared feature.

[B10]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/10
[B11]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/11
[B12]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/12
[B14]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/14
[B15]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/15
[B16]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/16
[B17]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/17
[B18]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/18
[B19]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/19
[B2]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/2
[B20]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/20
[B21]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/21
[B24]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/24
[B3]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/3
[B5]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/5
[B6]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/6
[B8]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/8
[B9]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/9
[F1]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/1
[F10]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/10
[F11]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/11
[F12]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/12
[F13]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/13
[F15]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/15
[F17]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/17
[F18]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/18
[F19]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/19
[F24]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/24
[F25]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/25
[F26]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/26
[F27]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/27
[F28]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/28
[F29]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/29
[F3]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/3
[F30]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/30
[F31]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/31
[F32]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/32
[F33]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/33
[F34]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/34
[F35]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/35
[F36]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/36
[F37]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/37
[F38]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/38
[F39]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/39
[F4]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/4
[F40]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/40
[F44]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/44
[F49]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/49
[F50]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/50
[F57]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/57
[F8]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/8
[F9]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/9
[K11]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/11
[K12]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/12
[K14]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/14
[K16]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/16
[K19]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/19
[K20]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/20
[K21]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/21
[K22]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/22
[K23]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/23
[K24]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/24
[K25]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/25
[K26]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/26
[K32]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/32
[K33]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/33
[K47]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/47
[K48]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/48
[K49]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/49
[K50]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/50
[K52]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/52
[K53]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/53
[K64]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/64
[K65]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/65
[K66]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/66
[K70]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/70
[K71]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/71
[K74]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/74
[K78]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/78
[K80]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/80
[K82]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/82
[K83]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/83
[K85]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/85
[K86]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/86
[K87]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/87
[K89]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/89
[K91]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/91
[Fdb]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/00b30a906c210a6020bfb1985ff063886579d9b7/lib/data/local/offline_database.dart
[Fruntime]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/00b30a906c210a6020bfb1985ff063886579d9b7/lib/data/sync/offline_runtime.dart
[Fthumb]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/00b30a906c210a6020bfb1985ff063886579d9b7/lib/data/cache/thumbnail_cache.dart
[Kthumb]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/blob/f8404c8d3c37ba6738e95e23865cefbf646de7cb/app/src/main/java/com/enad/enadmovil/data/cache/CacheMiniaturas.kt
[Kprofile]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/commit/1a286b8463d1a0bbeccbb2ee543bf16f6fd8be10
[Bbrevo]: https://github.com/ISIS3510-202620-Team14/firebase_backend/commit/aaa1368f9222ac28c645129b17e0777b920b086a
[matrix]: https://docs.google.com/spreadsheets/d/1bxyZeCtae2iF6JwpLGHPOkujyauqUYk8vfwMW-Lyr14/edit?gid=1851914021#gid=1851914021
[sprint1]: https://github.com/ISIS3510-202620-Team14/Wiki/wiki/Sprint-1#6-business-questions
[krepo]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin
[frepo]: https://github.com/ISIS3510-202620-Team14/front_end_flutter
[brepo]: https://github.com/ISIS3510-202620-Team14/firebase_backend
[fmile]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/milestone/3
[bmile]: https://github.com/ISIS3510-202620-Team14/firebase_backend/milestone/3
[wmile]: https://github.com/ISIS3510-202620-Team14/Wiki/milestone/12
