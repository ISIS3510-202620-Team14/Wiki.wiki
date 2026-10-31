# ENAd Móvil — Sprint 3

## Contents
1. [Credentials](#1-credentials)
2. [Features](#2-features)
3. [Business Questions](#3-business-questions)
4. [Eventual Connectivity](#4-eventual-connectivity)
5. [Local Storage](#5-local-storage)
6. [Concurrency](#6-concurrency)
7. [Caching](#7-caching)
8. [Ethics](#8-ethics)
9. [Validation and Delivery](#9-validation-and-delivery)

| Kotlin team | Flutter team |
|---|---|
| Santiago Quiroz — [SantiagoKiki](https://github.com/SantiagoKiki) | Samuel Charry — [SamuelCharry](https://github.com/SamuelCharry) |
| Sebastián Rodríguez — [SebasRodriT](https://github.com/SebasRodriT) | Juan Triviño — [Juanesillo](https://github.com/Juanesillo) |
| Mateo Cante — [mateo-1046](https://github.com/mateo-1046) | Isabela Mantilla — [imantilla20](https://github.com/imantilla20) |

## 1. Credentials 
Profesor Credentials:
User: docente@enad.test 
Password: docente123

Admin Credentials:
User: admin@enad-movil.test
Password: Enad-CImjrIEfKrvq

## 2. Features


### 2.1 Normal features


| ID | Feature | Kotlin contributions | Flutter contributions |
|---|---|---|---|
| F01 | Student management and profiles | Mateo Cante: student UI [#11][K11]; Sebastián Rodríguez: shared CRUD [backend #2][B2]; Santiago Quiroz: scanner integration [#47][K47]. | Samuel Charry: profiles [#17][F17]; Isabela Mantilla: subject screens [#8][F8]. |
| F02 | Session attendance | Mateo Cante: initial list [#11][K11]; Santiago Quiroz: offline sync/conflicts [#48][K48], [#50][K50]. | Samuel Charry: validation, local save and conflicts [#18][F18], [#19][F19]. |
| F03 | Planned and worked hours | Sebastián Rodríguez: hours/context [#12][K12], [#52][K52]; Santiago Quiroz: flow integration [#47][K47]. | Juan Triviño: original view [#3][F3] and suggestions [#28][F28]; Samuel Charry: validation and durable save [#18][F18], [#19][F19]. |
| F04 | Reading and mathematics assessments | Mateo Cante: subject flow [#14][K14], offline evaluations [#89][K89]. | Isabela Mantilla: subject screens [#8][F8]; Samuel Charry: shared local queue [#19][F19]. |
| F05 | Classification by level | Mateo Cante: classification and timing [#14][K14], [#24][K24]. | Isabela Mantilla: subject flow and timing report [#8][F8], [#26][F26]. |
| F06 | Groups and members | Sebastián Rodríguez: groups [#26][K26], create-group dialog like Flutter [#95][K95]; Mateo Cante: shared CRUD [backend #3][B3]. | Juan Triviño: groups UI/API [#4][F4], [#11][F11]. |
| F07 | Rule-based automatic grouping | Sebastián Rodríguez: grouping [#26][K26]. | Juan Triviño: populate eligible students by level, grade and name [#30][F30]. Separate from F27's recommendation. |
| F08 | ENAd activity catalog and planning | Santiago Quiroz: activity flow [#32][K32]; Sebastián Rodríguez: activity guide [#66][K66]. Legacy custom-activity options still need scope alignment. | Samuel Charry: backend catalog [#17][F17]; Juan Triviño: library cards and visible plan [#34][F34]. |
| F09 | Teacher profile | Sebastián Rodríguez: Mis datos [#16][K16]; Santiago Quiroz: real profile data [commit][Kprofile]. | Samuel Charry: teacher profile flows [#17][F17]. |
| F10 | Submission history, pending work and retries | Santiago Quiroz: sync results [#48][K48], [#50][K50]; Sebastián Rodríguez: Mis datos [#16][K16]. | Samuel Charry: history, status and retry [#17][F17], [#19][F19]. |
| F11 | Guided teacher tasks | Sebastián Rodríguez: guide parity [#66][K66]; Santiago Quiroz: usage/step reporting [#80][K80], [#87][K87]. | Samuel Charry: hours, attendance, evaluation and planning guides [#18][F18], [#19][F19]. |
| F12 | Sync and conflict reports | Sebastián Rodríguez: grouping sync [#21][K21]; Santiago Quiroz: conflicts [#50][K50]. | Juan Triviño: grouping sync [#24][F24], [#40][F40]; Samuel Charry: conflicts [#19][F19], [#44][F44]. |
| F13 | Classification-time report | Mateo Cante: [#24][K24], [backend #10][B10]. | Isabela Mantilla: [#26][F26], [backend #19][B19]. |
| F14 | Scan quality and correction reports | Mateo Cante: [#71][K71], [#82][K82], [backend #17][B17], [#20][B20]. | Isabela Mantilla: final integration [#38][F38]. |
| F15 | Activity use and assessments by grade/subject | Mateo Cante: activity owner in matrix; Sebastián Rodríguez: assessment report [#74][K74]. | Isabela Mantilla: activity ranking [#12][F12], [#25][F25], and assessment report [#33][F33]. |
| F16 | Tutorial abandonment and skipped steps | Santiago Quiroz: [#87][K87], [backend #21][B21]. | Samuel Charry: [#44][F44]; versioned report depends on open [backend #24][B24]. |

### 2.2 Special features

F19 is an extra personal-feedback feature, not another question in the 14-BQ list.

| ID | Feature / category | Purpose | Kotlin contributions | Flutter contributions |
|---|---|---|---|---|
| F17 | Multi-page camera/OCR import — Sensor + Smart | Read paper rosters locally; review rows before importing identification. Attendance is marked separately. | Santiago Quiroz: [#20][K20], [#53][K53], duplicate handling [#86][K86]. | Samuel Charry: [#9][F9], [#19][F19], cache/cleanup [#49][F49], geometry validation [#57][F57]; Isabela Mantilla: capture/review telemetry [#38][F38]. |
| F18 | Light/motion assisted capture — Sensor | Hints, torch and optional steady-phone auto capture. | Mateo Cante: [#65][K65], [#71][K71]. | Isabela Mantilla: [#31][F31], [#38][F38]; Samuel Charry: failed sensor readings [#57][F57]; Juan Triviño: send only changed sensor readings and split focus from exposure on tap [#61][F61]. |
| F19 | Personal tutorial summary — BQ T2 | Started/completed guides and most-used guide, for this account on this device. | Santiago Quiroz: [#80][K80]; Sebastián Rodríguez: underlying guides [#66][K66]. | Samuel Charry: [#19][F19], damaged-event handling [#57][F57]. |
| F20 | Replaced attendance marks — BQ T2 | Sent/kept values, student/date and Reviewed action. | Santiago Quiroz: [#50][K50]. | Samuel Charry: [#19][F19]. |
| F21 | Weekly opens — BQ T2 | Teacher's personal weekly usage. | Santiago Quiroz: [#22][K22]. | Juan Triviño: [#24][F24], [#40][F40]. |
| F22 | Subject classification progress — BQ T2 | Assessed-student counts and percentage per subject. | Mateo Cante: matrix owner; Santiago Quiroz: earlier implementation [#33][K33]. | Isabela Mantilla: parity and calculation reuse [#50][F50]. |
| F23 | Days since last assessment — BQ T2 | Identify students needing another assessment. | Sebastián Rodríguez: [#78][K78]. | Samuel Charry: assigned; not implemented in main. |
| F24 | Session suggestion — Context-aware | Suggest institution/group using location and schedule; teacher confirms. | Sebastián Rodríguez: [#25][K25], [#52][K52]. | Juan Triviño: [#28][F28]; Isabela Mantilla: presence refresh [#29][F29]; Samuel Charry: stale/invalid GPS checks [#57][F57]. |
| F25 | Suggested hours — Context-aware | Use presence and attendance, cap to planned hours, allow correction. | Sebastián Rodríguez: [#52][K52], [backend #11][B11]. | Juan Triviño: [#28][F28]; Isabela Mantilla: context fixes [#29][F29]. |
| F26 | Next task on Today — Context-aware | Suggest a task from schedule and completed work. | Mateo Cante: [#70][K70]. | Juan Triviño: [#28][F28]; Isabela Mantilla: [#29][F29]. |
| F27 | Grouping-method recommendation — Smart / BQ T5 | Suggest automatic/manual from comparable past choices; teacher can override. | Sebastián Rodríguez: [#26][K26]. | Juan Triviño: [#10][F10], [#15][F15], [backend #8][B8]. |
| F28 | Registration and login — Auth | Firebase session, role and authorized institutions. | Santiago Quiroz: [#19][K19]; Mateo Cante: institutions [#23][K23]. | Samuel Charry: [#1][F1], [#19][F19], analytics isolation [#57][F57]; Isabela Mantilla: forms/accessibility [#32][F32]; Juan Triviño: faster first session with bounded parallel student downloads [#62][F62]. |
| F29 | Brevo welcome email — External service | Backend requests email after signup; email failure does not undo account creation. | Mateo Cante: backend client/template [backend #9][B9], [commit][Bbrevo]. | Isabela Mantilla: feedback [#27][F27]; Samuel Charry: provider acceptance versus delivery [#57][F57]; Juan Triviño: retry the email once on temporary Brevo failures [backend #26][B26] (in review). |


## 3. Business Questions


| BQ | Type | Question / purpose | Kotlin owner and evidence | Flutter owner and evidence |
|---|---|---|---|---|
| 1 | T1 | What percentage of grouping sessions takes more than 24 hours to sync or ends in error?<br>Find delivery failures. | Sebastián Rodríguez<br>[#21][K21] | Juan Triviño<br>[#24][F24], [#40][F40] |
| 2 | T1 | What percentage of attendance marks conflicts between devices, by institution, connectivity and platform?<br>Find competing attendance writes. | Santiago Quiroz<br>[#50][K50] | Samuel Charry<br>[#44][F44] |
| 3 | T2 | How many times has this teacher opened the app this week?<br>Show personal usage. | Santiago Quiroz<br>[#22][K22] | Juan Triviño<br>[#24][F24], [#40][F40] |
| 4 | T2 | Which of this teacher's attendance marks were not applied, and what value was kept for each student?<br>Review rejected marks. | Santiago Quiroz<br>[#50][K50] | Samuel Charry<br>[#19][F19] |
| 5 | T2 | How many days have passed since each student's last assessment in each subject?<br>Find students who need reassessment. | Sebastián Rodríguez<br>[#78][K78] | Samuel Charry<br>Not implemented in main |
| 6 | T2 | How many students has the teacher assessed in each subject?<br>Show assessment coverage. | Mateo Cante<br>Earlier code: Santiago Quiroz [#33][K33] | Isabela Mantilla<br>[#50][F50] |
| 7 | T3 | How long does a teacher take to classify 25 students?<br>Simplify classification. | Mateo Cante<br>[#24][K24] | Isabela Mantilla<br>[#26][F26] |
| 8 | T3 | Do well-lit, steady photos recognize more rows and fail less? How many use auto capture?<br>Evaluate capture assistance. | Mateo Cante<br>[#71][K71] | Isabela Mantilla<br>[#38][F38] |
| 9 | T3 | What share of scanned rows does the teacher edit or delete, and which field is corrected most?<br>Improve OCR and review. | Mateo Cante<br>[#82][K82] | Isabela Mantilla<br>[#38][F38] |
| 10 | T3 | At which tutorial steps do teachers leave most, and which optional steps do they skip?<br>Improve tutorial steps. | Santiago Quiroz<br>[#87][K87] | Samuel Charry<br>[#44][F44]; needs backend [#24][B24] |
| 11 | T4 | Which activity is used most?<br>Prioritize activity content. | Mateo Cante<br>Admin integration: Santiago Quiroz [#48][K48] | Isabela Mantilla<br>[#25][F25] |
| 12 | T4 | For each grade, how many assessments does each subject have, and which is used least?<br>Support underused subjects. | Sebastián Rodríguez<br>[#74][K74] | Isabela Mantilla<br>[#33][F33] |
| 13 | T5 | Given the subject and class size, which grouping method is the teacher most likely to choose?<br>Suggest a grouping method. | Sebastián Rodríguez<br>[#26][K26] | Juan Triviño<br>[#10][F10], [#15][F15], [backend #8][B8] |
| 14 | T5 | Which teachers may stop using the app soon, based on declining weekly opens, so the app can encourage them to return?<br>Offer a return-to-task reminder. | Sebastián Rodríguez<br>[#93][K93] | Juan Triviño<br>[#39][F39] |


**Changes from Sprint 1:** BQ 1 revises original #2; BQ 3 narrows #6 to the teacher; BQ 7 keeps #9; BQ 10 focuses #10 on tutorials; BQ 11–12 keep #11–12; BQ 13–14 correspond to #14–13. Current BQ 2, 4, 5, 6, 8 and 9 are revised questions without an exact original match. See the [original list][sprint1].

**Sprint 2 correction:** library-versus-own-activities is retired because the scope uses ENAd activities. F19 measures one teacher's tutorial use, not a percentage of all teachers. Current owners are listed above.

## 4. Eventual Connectivity

**NF4 — Offline-first with an outbox.** Save on the phone, then upload. A local save is not a server confirmation.

| Scenario / response | Kotlin contribution | Flutter contribution |
|---|---|---|
| First login/signup needs internet. An existing session and downloaded data allow later offline use. | Santiago Quiroz / Mateo Cante: Firebase session [#19][K19], [#23][K23]. | Samuel Charry / Isabela Mantilla: session and signup feedback [#19][F19], [#27][F27], [#57][F57]. |
| Students, attendance and hours: persist before success; retry pending work. | Santiago Quiroz: attendance [#48][K48]. Sebastián Rodríguez: hours [#52][K52]. | Samuel Charry: SQLite outbox, history and retry [#19][F19]. |
| Assessments/classification: save work and upload later. | Mateo Cante: pending evaluations and workers [#89][K89]. | Isabela Mantilla: subject flow [#8][F8]; Samuel Charry: shared queue [#19][F19]. |
| Groups, activity plans and choices: use downloaded data and retain pending changes. | Sebastián Rodríguez: groups [#26][K26]; Santiago Quiroz: activity events [#32][K32]. | Juan Triviño: groups/plans [#24][F24], [#34][F34]; Samuel Charry: shared queue [#19][F19]. |
| Guides, opens and context: calculate from saved data; allow manual choice when context is unavailable. | Santiago Quiroz: counters [#22][K22], [#80][K80]; Sebastián Rodríguez / Mateo Cante: context [#52][K52], [#70][K70]; Sebastián Rodríguez: BQ 14 from saved opens [#93][K93]. | Samuel Charry: guides [#19][F19]; Juan Triviño / Isabela Mantilla: opens/context [#24][F24], [#28][F28], [#29][F29]. |
| Scanner: OCR and review work locally; no photo upload required. | Santiago Quiroz / Mateo Cante: OCR and sensors [#53][K53], [#65][K65]. | Samuel Charry / Isabela Mantilla: scanner and sensors [#19][F19], [#31][F31], [#38][F38]. |
| Reports: show cached data or a clear error. A failed request is not a zero-valued report. | Sebastián Rodríguez: memory cache and BQ 12 file fallback [#49][K49], [#91][K91]. | Juan Triviño: cache [#24][F24]; Isabela Mantilla / Samuel Charry: report integration [#38][F38], [#44][F44]. |
| Internet drops or response is lost: retain pending work; retry without duplicates. | Santiago Quiroz / Sebastián Rodríguez / Mateo Cante: module-specific workers [#48][K48], [#26][K26], [#89][K89]. | Samuel Charry: stable operation IDs, receipts and retry backoff [#19][F19], [backend #16][B16]. |
| Conflicting attendance: keep the server value and show the rejected local mark. | Santiago Quiroz: client-side base comparison [#50][K50]. Atomic race check still needed. | Samuel Charry: transactional version checks and review history [#19][F19], [backend #16][B16]. |
| Failed refresh/account change: preserve work without exposing another user's data. | Sebastián Rodríguez: user-specific saved files [#83][K83]; Santiago Quiroz: sync metadata needs account-change testing. | Samuel Charry: UID-scoped queue and complete-snapshot replacement [#19][F19]. |
| Saved-list notice: tell the teacher when the evaluation screen shows saved data, with a refresh button, and how many changes wait to be sent. | Sebastián Rodríguez: AvisoDatosGuardados on the evaluation and classification screens [#91][K91]. | Isabela Mantilla: OfflineNotice reading the shared outbox count and download state; same saved-list text as Kotlin [#64][F64]. |

## 5. Local Storage

**NF1 — Durable storage.** Keep records and pending work after the app closes.

| Data / reason | Kotlin contribution | Flutter contribution |
|---|---|---|
| Related records and pending operations need durable queries. | Santiago Quiroz / Sebastián Rodríguez: Room databases [#48][K48], [#26][K26], [#52][K52]. | Samuel Charry: Drift/SQLite records, operations and leases [#19][F19], [code][Fdb]. |
| Small counters/settings and conflict-review state. | Santiago Quiroz: attendance/guide preferences [#50][K50], [#80][K80]. Mateo Cante: capture settings/pending evaluations [#65][K65], [#89][K89]. | Juan Triviño: opens/grouping/context preferences [#24][F24], [#28][F28]. Isabela Mantilla: capture setting [#31][F31]. Samuel Charry: SQLite conflict metadata [#19][F19]. |
| Saved responses support reads without internet. | Sebastián Rodríguez: private JSON files with timestamps [#83][K83], [#91][K91]. | Samuel Charry: downloaded snapshot and migration of old hours/drafts [#19][F19]. |
| Temporary photos support OCR, then need cleanup. | Santiago Quiroz: scanner resources [#53][K53]. | Samuel Charry: late-capture cleanup [#49][F49]; Isabela Mantilla: camera integration [#31][F31]. |
| Show when the saved list was downloaded, in Colombia time and with the same wording as Kotlin. | Sebastián Rodríguez: DatosGuardados timestamps for the saved lists [#91][K91]. | Isabela Mantilla: SavedData.when over the downloadedAt already stored in SQLite [#58][F58]. |

**Architecture:** screens → ViewModels → repositories → local storage / Firebase. Kotlin uses Room and module-specific workers. Flutter uses the shared SQLite outbox. Samuel Charry's SQLite work was added in Sprint 3, correcting the earlier Sprint 2 diagram.

| Architecture contribution | Kotlin | Flutter |
|---|---|---|
| Auth, attendance and scanner | Santiago Quiroz [#19][K19], [#48][K48], [#53][K53] | Samuel Charry [#1][F1], [#19][F19] |
| Groups and context | Sebastián Rodríguez [#26][K26], [#52][K52] | Juan Triviño [#28][F28], [#30][F30] |
| Assessments, sensors and reports | Mateo Cante [#14][K14], [#65][K65] | Isabela Mantilla [#8][F8], [#13][F13], [#38][F38] |

```mermaid
flowchart LR
    K[Kotlin screens and ViewModels] --> KR[Repositories]
    KR --> KD[(Room / private files)]
    F[Flutter screens and ViewModels] --> FR[Repositories]
    FR --> FD[(SQLite outbox)]
    KD --> KW[WorkManager]
    FD --> FW[Sync runtime]
    KW --> B[Firebase backend]
    FW --> B
```

## 6. Concurrency

**NF3 — Bounded processing.** Keep expensive scanner work away from the UI and limit simultaneous jobs.

| Work / reason | Kotlin contribution | Flutter contribution |
|---|---|---|
| OCR: avoid freezing the camera or launching one unlimited job per page. | Santiago Quiroz: dedicated 1–2 worker pool [#53][K53]. | Samuel Charry: two OCR jobs and mobile compute parser [#19][F19]. |
| Preserve capture order and discard late results. | Santiago Quiroz: ordered pages/duplicate handling [#53][K53], [#86][K86]. | Samuel Charry: order, cancellation and cleanup [#19][F19], [#49][F49]. |
| Sync: one active cycle, up to four independent sends. | Santiago Quiroz: coroutine semaphores [#48][K48]. | Samuel Charry: queue lease and per-record order [#19][F19]. |
| Background uploads must not compete with foreground saves. | Santiago Quiroz / Sebastián Rodríguez / Mateo Cante: WorkManager jobs [#48][K48], [#26][K26], [#89][K89]. | Samuel Charry: Android worker shares the queue lease [#19][F19]. |
| Independent startup reads should run together. | Sebastián Rodríguez: parallel GPS/catalog reads [#85][K85]. | Isabela Mantilla: parallel session reads [#32][F32], based on Juan Triviño's context work [#28][F28]. |
| First session download should not wait for one request per student at a time. | Not applicable: Kotlin downloads by module. | Juan Triviño: six bounded workers for student records [#62][F62]. |
| Sensor callbacks should keep capture state current without repainting the camera on every event. | Mateo Cante: sensor flow with conflate [#65][K65]. | Isabela Mantilla: sampling/integration [#38][F38]; keep only the latest reading and repaint when the light level or steadiness changes [#59][F59]. Samuel Charry: invalid readings and subscriptions [#57][F57]; Juan Triviño: send only changed readings [#61][F61]. |

Four network requests are async concurrency, not four CPU threads. Web compute does not guarantee a separate CPU isolate.

## 7. Caching

**NF2 — Thumbnail LRU cache.** Reuse small previews instead of decoding full photos repeatedly.

| Strategy / where and why | Kotlin contribution | Flutter contribution |
|---|---|---|
| Byte-bounded thumbnail LRU; previews around 200 px; clear on cleanup/memory pressure. | Santiago Quiroz: limit = 1/8 of app heap [#64][K64], [code][Kthumb]. | Samuel Charry: limit = 8 MiB [#49][F49], [code][Fthumb]. |
| Report LRU: up to 32 responses, usually five-minute TTL; refresh bypasses cache. | Sebastián Rodríguez: shared report cache [#49][K49]. | Juan Triviño: shared report cache [#24][F24]; Samuel Charry: expire conflict reports after late uploads [#44][F44]. |
| Reuse shared cache in scan/review/assessment reports. | Mateo Cante: report integration [#71][K71], [#82][K82]. | Isabela Mantilla: report integration [#33][F33], [#38][F38]. |
| Network-first with saved-response fallback; show data age. | Sebastián Rodríguez: student lists/BQ 12 files [#83][K83], [#91][K91]. | Samuel Charry: shared local-first snapshot [#19][F19]. Isabela Mantilla: BQ 12 file-fallback parity still missing. |
| Avoid repeated context reads during one screen load. | Sebastián Rodríguez: downloaded context [#52][K52]. | Isabela Mantilla: 30-second repository reuse [#29][F29], based on Juan Triviño [#28][F28]. |
| Student progress cache: two-minute memory cache per user, cleared when an evaluation is saved, the outbox changes or a download replaces the data. | Sebastián Rodríguez: memory cache [#49][K49]. | Isabela Mantilla: ProgressCache on the shared MemoryCache [#63][F63]. |

Thumbnail and report caches both use LRU. Their payloads, limits and expiration differ; instructor confirmation is still needed before counting them as different individual strategies.

## 8. Ethics

[Ethics video](https://www.youtube.com/watch?v=YTIc_UWit-A)


## 9. Validation and Delivery

### Repository tools

| Evidence | Kotlin team | Flutter team |
|---|---|---|
| Public Kanban | Santiago Quiroz, Sebastián Rodríguez, Mateo Cante: [Sprint 3 board](https://github.com/orgs/ISIS3510-202620-Team14/projects/12). | Samuel Charry, Juan Triviño, Isabela Mantilla: [Sprint 3 board](https://github.com/orgs/ISIS3510-202620-Team14/projects/13). Public access verified. |
| Issues and milestones | [Team Sprint 3 milestone](https://github.com/ISIS3510-202620-Team14/Wiki/milestone/9) tracks shared work. | Samuel Charry: [BQ fixes](https://github.com/ISIS3510-202620-Team14/front_end_flutter/milestone/1), [scanner strategies](https://github.com/ISIS3510-202620-Team14/front_end_flutter/milestone/2), and [feature contributions](https://github.com/ISIS3510-202620-Team14/front_end_flutter/milestone/3) closed. Issue #41 was cancelled, not implemented. Isabela Mantilla assigned issues and closed milestone |
| Merged work | Implementation links appear in the feature and strategy tables. | Samuel Charry: [#44][F44], [#49][F49], [#57][F57] are merged and linked to their issues. Isabela Mantilla merged PR's done by Juan Triviño and Samuel Charry|
| Open review | No open PR during this check. | Samuel Charry: backend [#24][B24] is open; [issue #23](https://github.com/ISIS3510-202620-Team14/firebase_backend/issues/23) stays open until merge. Juan Triviño: [#61][F61] and [#62][F62] are merged; backend [#26][B26] is open, and after it merges only the `register` function is redeployed. |
| Peer review | Mateo Cante: [review comment on #53](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/53#pullrequestreview-5660938975). | Samuel Charry: a submitted teammate PR review is still needed. No teammate PR was open during this check. |

Checked on 30 October 2026. Closed empty milestones do not count as completed implementation. Physical-device tests are separate from local tests and builds.

### Sprint 2 feedback and changes

| Feedback | Change |
|---|---|
| Empty links and missing login/scanner | Features F17/F28 and linked PR evidence are included. |
| Wrong BQ population | Personal feedback and team-wide metrics are separated; current BQ owners are in section 2. |
| Flutter SQLite diagram ahead of code | Samuel Charry's outbox is attributed to Sprint 3 [#19][F19]. |
| Misnamed Strategy pattern | Juan Triviño's interchangeable grouping strategies are linked [#15][F15]. |
| Weak reviews/public board evidence | The public Flutter board and repository evidence are linked above. Samuel Charry still needs a teammate PR review. |
| Context-aware suggestion | Kotlin suggests institutions instead of buildings and adds suggested hours [#52][K52]. |
| Grouping recommendation | Kotlin shows it in the new group dialog, like Flutter [#95][K95]. |

[Team matrix][matrix] · [Kotlin repository][krepo] · [Flutter repository][frepo] · [Backend repository][brepo]

[B10]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/10
[B11]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/11
[B16]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/16
[B17]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/17
[B19]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/19
[B2]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/2
[B20]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/20
[B21]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/21
[B24]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/24
[B26]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/26
[B3]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/3
[B8]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/8
[B9]: https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/9
[Bbrevo]: https://github.com/ISIS3510-202620-Team14/firebase_backend/commit/aaa1368f9222ac28c645129b17e0777b920b086a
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
[F38]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/38
[F39]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/39
[F4]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/4
[F40]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/40
[F44]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/44
[F49]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/49
[F50]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/50
[F57]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/57
[F58]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/58
[F59]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/59
[F61]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/61
[F62]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/62
[F63]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/63
[F64]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/64
[F8]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/8
[F9]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/9
[Fdb]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/00b30a906c210a6020bfb1985ff063886579d9b7/lib/data/local/offline_database.dart
[Fthumb]: https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/00b30a906c210a6020bfb1985ff063886579d9b7/lib/data/cache/thumbnail_cache.dart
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
[K93]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/93
[K95]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/95
[Kprofile]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/commit/1a286b8463d1a0bbeccbb2ee543bf16f6fd8be10
[Kthumb]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin/blob/f8404c8d3c37ba6738e95e23865cefbf646de7cb/app/src/main/java/com/enad/enadmovil/data/cache/CacheMiniaturas.kt
[brepo]: https://github.com/ISIS3510-202620-Team14/firebase_backend
[frepo]: https://github.com/ISIS3510-202620-Team14/front_end_flutter
[krepo]: https://github.com/ISIS3510-202620-Team14/front_end_kotlin
[matrix]: https://docs.google.com/spreadsheets/d/1bxyZeCtae2iF6JwpLGHPOkujyauqUYk8vfwMW-Lyr14/edit?gid=1851914021#gid=1851914021
[sprint1]: https://github.com/ISIS3510-202620-Team14/Wiki/wiki/Sprint-1#6-business-questions
