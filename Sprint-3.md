## Table of Contents
 
1. [Features](#1-features)
2. [Business Questions](#2-business-questions)
3. [Eventual Connectivity](#3-eventual-connectivity)
4. [Local Storage](#4-local-storage)
5. [Multi-threading and Concurrency](#5-multi-threading-and-concurrency)
6. [Caching](#6-caching)
7. [Ethics Video](#7-ethics-video)
8. [Repositories and App Distribution](#8-repositories-and-app-distribution)
9. [Work Distribution](#9-work-distribution)
### Subgroups
 
| Subgroup | Members |
|---|---|
| Kotlin | Santiago Quiroz, Sebastian Rodriguez, Mateo Cante |
| Flutter | Samuel Charry, Isabela Mantilla, Juan Triviño |
 
---
 
## 1. Features
 
### Special features and associated functionalities (Sprint 2 and Sprint 3)
 
| Feature # | Special Feature | Functionality # | Functionality | View | Requirement(s) met | Rationale | Contributor |
|---|---|---|---|---|---|---|---|
| SF #1 | Context-aware session suggestion by location and schedule | SF1.1 | When the teacher opens the app within 150 m of one of their campuses on a day with planned hours, the app suggests the campus and group of the day. The teacher confirms or changes it. The app also suggests the worked hours of the day only if the teacher was at the campus and recorded attendance, capped by the time spent at the campus. The teacher can edit the value and must give a reason if it is lower than planned. | Teacher: Today screen (suggestion card) and Hours screen (register hours). | Sensor (location with the fused provider, a single foreground reading, no background tracking), local storage (campuses, group schedules, presence, daily context and hours in Room), eventual connectivity (works offline from the downloaded catalog, hours are synced later), privacy (coordinates are never stored or sent, only the time at the campus). | It saves the teacher from setting up the session and reporting hours by hand, using context the app already has. The suggestion is only a proposal, the teacher always decides. | Sebastian Rodriguez |
| SF #2 | Welcome email through an external email service (Brevo) | SF2.1 | When a teacher registers, the backend builds a welcome email with their name and the institutions and campuses they chose, and sends it through the Brevo transactional email API. If the email fails, the account is still created. The registration response tells the app whether the email was sent, and the app shows the teacher a notice to check their inbox only when it really was sent. | Teacher: registration (Login screen in register mode, and the notice right after registering). | External service (Brevo REST API over HTTPS), security (the API key lives in Secret Manager, never in the app or the code), resilience (a failed email never breaks the registration), input safety (user names are escaped before going into the HTML), eventual connectivity (registration needs a connection and the app never claims an email was sent if it was not). | It confirms to new teachers that their account and institutions were set up correctly, without adding any step for them, and a missing email is not confused with a failed registration. | Mateo Cante |
| SF #3 | Attendance roster import with the camera and offline OCR | SF3.1 | In the attendance screen the teacher takes a photo of the paper roster. The app reads it on the phone with ML Kit text recognition, rebuilds each row (name, code, grade and age) and shows the detected students so the teacher can review them before importing. | Teacher: Attendance screen (camera and "Lista escaneada" dialog). | Sensor (camera with CameraX, the permission is explained before it is requested and detected again when the teacher grants it from Settings), smart feature (on-device text recognition plus a parser that groups the text fragments into rows and ignores headers), eventual connectivity (the model is embedded, so it works without internet). | Many rural schools keep the roster on paper. Importing it by photo saves typing the whole class, and the photo never leaves the phone. | Santiago Quiroz |
| SF #4 | Subject classification progress (Type 2 BQ) | SF4.1 | Shows each subject's real classification percentage on the Today tab, computed live from the students the backend actually returns for that teacher. | Teacher: Today tab (subject progress cards) | Answers a Type 2 question | Turns raw classification data into a shortcut for the teacher, improving their experience. | Isabela Mantilla |
| SF #5 | Authentication with email and password | SF5.1 | The teacher registers or signs in with email and password. The backend validates the credentials and returns a custom token, the app opens the Firebase Auth session with it, and the profile in users/{uid} gives the teacher's school. Registration lets the teacher choose their institutions and campuses. After sign-in the app routes by role (teacher, admin or volunteer), and accounts whose role has no screen yet see a notice instead of entering. "Cambiar usuario" clears the back stack so the previous session cannot be reopened with the back button. The session stays on the device. | Teacher and admin: Login and Register screens | Authentication, security (the ID token is sent in the Authorization header of every backend request and renewed by Firebase), external service (Firebase Auth), eventual connectivity (first sign-in needs internet; after that the session stays on the device and the app opens offline) | Student data is private, so every request is tied to a verified teacher with a role, and the role decides which portal opens. | Samuel Charry, Mateo Cante |
| SF #6 | Smart grouping recommendation | SF6.1 | When the teacher creates a group, the app recommends the grouping method (automatic or manual) that teachers most often chose for the same subject and a similar class size, shows it with its confidence percentage and pre-selects it. The recommendation only appears when there are at least 3 comparable past groupings. | Flutter: Groups tab, "Nuevo grupo" dialog | Smart feature (recommendation computed from the grouping events of the teachers), Type 5 BQ, external backend (POST and GET /analytics/grouping-events) | Teachers who are unsure which method to use get a suggestion backed by what teachers with a similar class actually chose. | Juan Triviño |
| SF #7 | Multi-page roster scan (Flutter, F04) | SF7.1 | Take up to 20 photos, read two pages at a time on the phone, keep photo order, remove duplicates and review names, codes, grades and ages before import. Import adds identification; the teacher still marks attendance. | Attendance and Manage students | Camera sensor, on-device OCR, offline use, NF3 | Paper lists are common in remote schools. Review keeps the teacher in control and avoids typing the whole list. | Samuel Charry |
| SF #8 | Guided teacher tasks (Flutter, BQ04) | SF8.1 | Open Help and follow a real hours, attendance, evaluation or activity task. A soft blur and cream overlay highlight the next control. Optional scanning and adding students can be skipped. | Today: Help, then the selected task | Type 2 BQ, local usage counts, offline support after initial download | Teachers can complete daily work without learning the whole app first. Saving locally is shown separately from server confirmation. | Samuel Charry |
| SF #9 | Sensor-assisted roster capture with light and motion sensors | SF9.1 | While the scanner camera is open, the ambient light sensor and the accelerometer guide the photo. A hint on the preview says when there is too little light, too much glare or the phone is moving, and turns green when the photo will come out well. In the dark the torch turns on by itself unless the teacher already used the torch button. With the optional "Automática" mode, the photo is taken by itself once the light is good and the phone has been steady for a moment, after 1.5 s to frame the list; moving the phone or losing the light cancels the countdown. Each scanned page records the conditions it was taken with (lux, light level, steadiness, torch, auto capture) and the OCR result (rows read, failure, time) as a scan_page event. | Teacher: Attendance screen, scanner camera ("Linterna" and "Automática" buttons) | Sensor (ambient light and accelerometer through SensorManager, listened to only while the camera is open), sensor-driven automation (auto torch and auto capture), local storage (auto capture preference in SharedPreferences), eventual connectivity (the Firestore SDK keeps the scan_page event on the phone and sends it when there is a connection), privacy (no photo or OCR text is sent), graceful fallback (phones without one of the sensors keep the previous camera behavior) | The OCR fails most with dark or blurry photos, which are common in rural classrooms. Fixing the photo before it is taken is cheaper than reading a bad one, and the recorded conditions let the team check whether the sensor help actually improves the reading. | Mateo Cante |
| SF #10 | Context-aware next step on the Today screen | SF10.1 | A card at the top of Today proposes the next step of the day from context: the hours the group schedule has today, the time of day, whether attendance and hours were already recorded today, and the time spent at the campus. It moves through "Toma la asistencia", "Clase en curso" (formative evaluation), "Registra tus horas", "No registraste asistencia" and "Todo listo por hoy", and its button opens the right screen. It is recalculated each time Today is shown again. | Teacher: Today screen (top card) | Context-aware (time, schedule and the teacher's own activity, with no input from the teacher), local storage (everything is read from Room), eventual connectivity (works fully offline; if the schedule was never downloaded it asks to connect once instead of saying there is no class, and retries the download when Today is shown again) | The teacher does not have to remember what is pending. The app shows the one action that matters at that moment of the day. | Mateo Cante |


### Flutter subgroup — core functionalities

| ID | Functionality | View | Implementation | Contributor | Status |
|---|---|---|---|---|---|
| F01 | Registration and access | Login and Register | Firebase session, role handling and account-isolated local data; first login requires internet | Samuel Charry | Implemented |
| F04 | Multi-page roster scan | Attendance and Manage students | Two readers, capture order, duplicate removal and teacher review before import | Samuel Charry | Implemented |
| F05 | Attendance | Attendance | Local drafts, explicit save, queued uploads and conflict review | Samuel Charry | Implemented |
| F10 | Teaching-hours reports | Hours | Input and reason validation, durable local save, version checks and distinct server confirmation | Samuel Charry | Implemented |
| F11 | Context-aware session and hours suggestions (Flutter version of SF #1 and SF #10) | Today and Hours | One location reading finds the school (any campus within 150 m counts). Today shows the next step of the day and suggests the group with class today; the teacher accepts, changes or picks it. Hours pre-fills the planned hours from the schedule and the worked hours from the time at the campus. Works offline from the downloaded data | Juan Triviño | Implemented, [PR #28](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/28) in review |

For F11 I followed the Kotlin rules so both apps suggest the same thing: the suggestion only happens on a day the group has planned hours, worked hours are only suggested if the teacher was at the campus and took attendance that day, they are rounded down to half hours and never go over the planned hours. If the teacher keeps the suggested value it is sent with `origin: suggested` and `presentAtCampus: true`; if they change it, it is sent as manual. The coordinates are only compared with the campuses and are never saved; the phone only keeps the first and last time the teacher was seen at each school.

**Code (F11):** [ContextRepository](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/fe1860e59886879f781e9b5e4e549f38d47855f1/lib/data/repository/context_repository.dart), [day moment rules](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/fe1860e59886879f781e9b5e4e549f38d47855f1/lib/domain/model/day_moment.dart), [Today card](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/fe1860e59886879f781e9b5e4e549f38d47855f1/lib/ui/components/day_moment_card.dart), [group suggestion card](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/fe1860e59886879f781e9b5e4e549f38d47855f1/lib/ui/components/session_context_card.dart).

**Code:** [Login ViewModel](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/screens/auth/login_viewmodel.dart) and [session handling](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/screens/auth/session_viewmodel.dart). [Hours repository](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/data/repository/hours_repository.dart).

---

## 2. Business Questions
 
The table keeps the numbering of this page. Rows 1–6 describe Sprint 2; rows 7–14 describe Sprint 3 or pending team work. The implementation matrix uses different IDs: **BQ04 = tutorials (row 9), BQ15 = conflict metrics (row 7), BQ16 = replaced marks (row 8)**. The old activity-library question is kept in row 2 as Sprint 2 history. This mapping avoids changing another member's BQ number.
 
### 2.1 Summary table
 
| № | Business question | Type | Rationale | View where it is implemented | Contributor | Sprint | Status |
|---|---|---|---|---|---|---|---|
| 1 | Each week, what percentage of grouping sessions created on a device are not synced with the backend within 24 hours (or end in an error), by platform (Kotlin/Flutter), app version and connectivity at creation (online/offline)? | Type 1 | Teachers work in rural schools with intermittent connectivity, so grouping sessions are created offline and uploaded later. This metric shows the admin how reliable that offline-first sync is and whether failures concentrate on a platform, an app version or offline creation, so they can be fixed. | Teacher: creating a group registers the session locally and uploads it in the background. Admin: Reportes, sync report (weekly share, with a breakdown by platform, version and connectivity). | Sebastian Rodriguez (Kotlin); Juan Triviño (Flutter parity) | Sprint 2 | Implemented in both apps |
| 2 | For this teacher, what share of planned activities came from the library and what share were created by the teacher? | Type 2 | Measures one teacher’s own activity choices, not a percentage of all teachers. | Activities usage card (Sprint 2) | Samuel Charry | Sprint 2 | Wording corrected; Sprint 3 tutorial question is row 9 |
| 3 | How many times has the teacher opened the app this week? | Type 2 | Shows each teacher how many times they opened the app this week and reminds them to come back while they are below two opens, turning a habit metric into feedback they see in daily use. | Today tab of the teacher home screen (weekly usage card). Admin: Reportes, "Uso semanal". | Santiago Quiroz (Kotlin); Juan Triviño (Flutter parity) | Sprint 2 | Implemented in both apps |
| 4 | How long does it take to classify 25 students? | Type 3 | Shows the time each teacher spends on average classifying students within an institution, so we can see if the classification helps the process or slows it down. | Teacher: classification screen. Admin: Reportes, "Clasificación". | Mateo Cante | Sprint 2 | Implemented |
| 5 | What is the most-used activity for kids? | Type 4 | Analyzes which activities children favor the most, so non-profits and institutions can focus their resources on the activities that work. | Admin report (TopActivitiesView in Flutter, Reportes "Actividades" in Kotlin) | Isabela Mantilla | Sprint 2 | Implemented |
| 6 | Based on a teacher's subject and class size, which grouping method (automatic or manual) is most likely to be adopted, so the app can pre-select the recommended option and increase feature adoption? | Type 5 | Tracks which grouping method teachers actually choose given their subject and class size, so the app can pre-select the most likely option and reduce friction in the group creation flow. | Group creation dialog in the Groups tab: "Recomendado" badge with a confidence percentage. | Juan Triviño | Sprint 2 | Implemented |
| 7 | Each week, what percentage of attendance outcomes are conflicts because another device saved a different value first, by institution, connectivity and platform? | Type 1 | Helps the team find sync problems. | Admin: Conflicts report | Santiago Quiroz (Kotlin); Samuel Charry (Flutter parity) | Sprint 3 | Implemented in Flutter; backend integration noted below |
| 8 | Which attendance marks did this teacher send this week that were not applied, and what value was kept for each student? | Type 2 | Gives the teacher a clear list to review. | Attendance: Marcas reemplazadas | Santiago Quiroz (Kotlin); Samuel Charry (Flutter parity) | Sprint 3 | Implemented in Flutter |
| 9 | Which tutorial have I used most on this device, and how many tutorial runs have I started and completed? | Type 2 | Shows the signed-in teacher their own use of guided tasks. | Today: Help, usage summary | Samuel Charry | Sprint 3 | Implemented |
| 10 | Do scanned pages taken with good light and a steady phone (or with the automatic torch or auto capture) give more rows and fewer OCR failures than the rest, and how many scans use auto capture? | Type 3 | Decides whether the sensor-assisted capture of the scanner is kept, simplified or removed, based on how well the OCR actually reads under each capture condition. | Teacher: scanner camera (each page records its capture conditions). Admin: Reportes, "Escaneo". | Mateo Cante | Sprint 3 | In progress |
| 11 | In what share of the times the next-step card of the Today screen is shown does the teacher tap the suggested action, and in which moment of the day (start, in class, wrap-up, missed attendance) is it followed the most and the least? | Type 3 | Decides whether the context-aware Today card is kept, updated (for example the 5 p.m. wrap-up time or its wording) or removed, based on how often teachers actually follow it. | Teacher: Today screen (the card records when it is shown and when its action is tapped). Admin: Reportes, "Hoy". | Mateo Cante | Sprint 3 | Pending |
| 12 | Of the rows the scanner reads, what share does the teacher edit or delete in the review before importing, and which field (name, code, grade, age) is corrected the most? | Type 3 | Decides whether the scan review step is simplified, or whether the roster parser has to be improved for a specific field or filter out rows that are not students. | Teacher: "Lista escaneada" review dialog (the import records what was kept, edited or deleted). Admin: Reportes, "Revisión del escaneo". | Mateo Cante | Sprint 3 | Pending |
| 13 | | | | | | Sprint 3 | Pending |
| 14 | | | | | | Sprint 3 | Pending |
 
### 2.2 Question types
 
* **Type 1:** internal telemetry (stability, performance, usage) meant for the development team.
* **Type 2:** direct user experience improvement. The answer is presented to the user inside the app, and the question can be asked for a single user in their own context.
* **Type 3:** product decisions about features (keep, improve, simplify or remove).
* **Type 4:** insights aimed at third parties.
* **Type 5:** a combination of types, or a smart feature driven by collected data that changes the app's own behavior.
### 2.3 Detail of each BQ
 
#### BQ 1 (Type 1) — Sebastian Rodriguez
 
**Question:** Each week, what percentage of grouping sessions created on a device are not synced with the backend within 24 hours (or end in an error), by platform (Kotlin/Flutter), app version and connectivity at creation (online/offline)?
 
**Why this is a Type 1 question:** The answer cannot be calculated on a single phone. A session is created on the teacher's device, and it only counts as late when the backend receives it more than 24 hours after it was created. So the metric needs the sessions of all teachers in one place, and it is read by the admin, not by the teacher who created them.
 
**Expected usage of the answer:** ENAd works in rural schools where connectivity is intermittent, so grouping sessions are often created offline and uploaded later. The admin and the team use the weekly percentage to see whether offline-first sync is reliable. They also use the breakdown to see whether late or failed sessions concentrate on one platform, one app version or sessions created offline, and fix that first.
 
**Implementation:** The report is available only to admins and starts from the first week with data. The current week is marked as provisional because its sessions still have time to sync. A session counts as late when the time between its creation on the device and its arrival at the backend is more than 24 hours, and a session the backend rejected counts as an error. Code: GruposViewModel, SesionAgrupacionRepository, SyncWorker, the admin report and the backend function agrupaciones.
 
#### BQ 2 (Type 2) — Samuel Charry

**Question:** For this teacher, what share of planned activities came from the library and what share were created by the teacher?

**Why Type 2:** The answer belongs to one teacher and was shown in their Activities view.

**Sprint 2 feedback:** The old question said “percentage of teachers”, but the code counted one teacher’s activities. The wording now uses the correct unit. For each source, the share is `activities from that source / this teacher's recorded activities × 100`. With no activities, there is no percentage to interpret. This is not a survey of all teachers.

**Sprint 3 change:** The agreed BQ04 scope is guided tutorials. Row 9 documents the new question, events and view. The old activity-library metric is not presented as the new tutorial feature.

#### BQ 3 (Type 2) — Santiago Quiroz
 
**Question:** How many times has the teacher opened the app this week?
 
**Why this is a Type 2 question:**
 
* It focuses on one teacher and their own use of the app.
* The answer is shown to that teacher inside the app, in the weekly usage card of the Today tab, and not only to the team.
* It relies on measurable internal data: the app opens recorded since Monday of the current week, ignoring opens that happen less than five minutes after the previous one.
* The count is read from the local database, so it is available even without connectivity.
**Expected usage of the answer:** The teacher sees how close they are to the weekly goal of two opens. While they are below it, the app reminds them to come back and keep their students' progress up to date.
 
**Implementation:** RegistrarAperturaEffect, AperturasRepository (Room), SyncWorker and the backend function appOpens.
 
#### BQ 4 (Type 3) — Mateo Cante
 
**Question:** How long does it take to classify 25 students?
 
**Why this is a Type 3 question:** It is about how teachers actually use a specific feature of the app, the student classification module, rather than about app performance (Type 1) or information shown back to the teacher (Type 2). The answer comes from telemetry collected silently while teachers classify, and the ENAd team uses it to judge whether the feature is worth keeping as it is, improving, or redesigning.
 
**Expected usage of the answer:** For each institution, the admin report shows the average minutes each teacher needs to classify 25 students, plus the per-teacher breakdown. If the time is shorter or similar to the paper-based process, the module helps. If it is longer, the team should simplify it (for example fewer taps per student, or bulk classification).
 
**Implementation:** The classification screen times only foreground time, EnviarClasificacionWorker sends the session, the backend function clasificaciones stores it, and the admin sees it in Reportes, "Clasificación".
 
#### BQ 5 (Type 4) — Isabela Mantilla
 
**Question:** What is the most-used activity for kids?
 
**Why this is a Type 4 question:** The most used activity is collected across many users and benefits outsiders. It shows the most effective or liked activity, so non-profits and education institutions can use their resources better or use it as a case study.
 
**Expected usage of the answer:** Through the admin report, any administrator can see the top activities ranked across all teachers. Institutions can focus funding on the activities that truly work for students.
 
**Implementation:** activity_selected events in Firestore, GET /analytics/top-activities (admin only) and TopActivitiesView.
 
#### BQ 6 (Type 5) — Juan Triviño
 
**Question:** Based on a teacher's subject and class size, which grouping method (automatic or manual) is most likely to be adopted, so the app can pre-select the recommended option and increase feature adoption?
 
**Why this is a Type 5 question:**
 
* The answer is not a number displayed to the user or a metric for the team. It is a prediction that changes the app's default behavior.
* Every time a teacher creates a group, the app records the chosen method, subject and class size (groupingEvents). When the next teacher opens the group creation dialog, the service filters those events by the same subject and a similar class size, computes the automatic vs manual ratio and pre-selects the majority method.
* The teacher can still override the pre-selection. The choice is recorded and feeds future recommendations.
**Expected usage of the answer:** With at least three similar past events, the widget pre-selects the recommended method and shows the confidence badge. This reduces taps for teachers who follow the majority pattern and increases adoption of the grouping feature.
 
**Implementation:** GroupingAnalyticsService, GroupingMethodSelector and POST and GET /analytics/grouping-events.
 
#### BQ 7 (Type 1) — Santiago Quiroz
 
**Question:** Each week, what percentage of the attendance marks sent by a device are not applied because another device had already recorded a different value for the same student and day, by institution, connectivity at marking time and platform?
 
**Why this is a Type 1 question:**
 
* It is telemetry about how the app behaves internally (a synchronization conflict rate).
* It is meant for the development team and the admin, not shown to the teacher.
* One phone cannot compute it. A conflict only exists when two devices write the same student and day, so every device's uploads are needed in one place.
**Expected usage of the answer:** If the rate stays under 2% a week, the current optimistic sync ("first writer wins") stays. If it goes over, or concentrates in one institution or in marks made offline, the team adds a lock per student and day in the backend.
 
**Implementation:**
 
* Each sync writes one `attendance_sync` event per institution, week and connectivity to Firestore (`events`), with `sent` and `conflicts` (EventosSincronizacion).
* The Cloud Function `attendanceConflicts` (`GET /attendanceConflicts/report?week=`) aggregates them by institution, connectivity and platform.
* The admin sees the result in Reportes, "Conflictos", and as a KPI in Resumen.
**Flutter update (Samuel, matrix BQ15):** `AttendanceConflicts.recordOutcome` writes one stable `attendance_sync` event per operation outcome. A local receipt prevents duplicate metrics after retries. `sent` counts confirmed marks; `conflicts` counts rejected marks. The denominator is `sent + conflicts`, and the rate is `100 * conflicts / (sent + conflicts)`. Pending uploads and validation failures do not count as confirmed outcomes. No outcomes means no rate, not evidence of zero conflicts.

The Flutter admin screen uses `GET attendanceConflicts/report?week=...` and shows errors instead of an empty successful report. **Status:** Flutter code merged in PR #19. This endpoint is not exported in the shared backend revision checked for this update; its deployment/availability still needs team verification. The aggregate `analytics/export` source is a separate endpoint and does not replace that report contract.
 
#### BQ 8 (Type 2) — Santiago Quiroz
 
**Question:** Which of the attendance marks a teacher recorded this week were replaced by another device's earlier record, and what value was kept for each student?
 
**Why this is a Type 2 question:**
 
* It is about the signed-in teacher and their own marks.
* The answer is shown to them inside the app.
* It changes what they do next, because they check or correct each student.
**Expected usage of the answer:** The teacher reviews the list ("you marked absent, present was kept"), corrects the student if needed, and marks the row as reviewed.
 
**Implementation:** The sync keeps the last 50 replaced marks on the device (ControlSincronizacion, SharedPreferences). Attendance shows the "Marcas reemplazadas" panel with a "Revisada" button per row. No backend change was needed.
 
**Flutter update (Samuel, matrix BQ16):** `AttendanceConflicts` stores the last 50 review entries per account in SQLite metadata. The panel filters by week and institution and shows student, date, sent value, kept value and **Revisada**. Review survives reopening and only acknowledges the notice; it does not overwrite attendance. Rejected operations remain in the outbox history even when the short review list reaches its limit.

**Status:** Flutter code merged in PR #19 and local tests pass. A real two-phone test is still pending.
 
#### BQ 9 (Type 2) — Samuel Charry

**Question:** Which tutorial have I used most on this device, and how many tutorial runs have I started and completed?

**Why Type 2:** The signed-in teacher sees their own usage in Help. The answer helps them see which tasks they use with guidance. A separate aggregate export can help the team improve the guides; that export alone is not the Type 2 feature.

**Flow:** Help asks “¿Qué puedes hacer?”. The teacher chooses hours, attendance, evaluation or activities. The guide highlights real controls with a soft blur and cream overlay. It validates required fields and advances after the action succeeds. Attendance includes optional scan and add-student steps. The scanner imports identification, not attendance marks. The guide never invents activities when the downloaded catalog is empty.

**Data and calculation:** Events are `tutorial_started`, `tutorial_step_completed`, `tutorial_step_skipped`, `tutorial_completed` and `tutorial_abandoned`. Each run has a stable run ID and tutorial ID. The local summary counts unique started runs, counts matching completed runs, excludes rejected events and reports tied most-used guides. The scope is this account on this device over its retained history; it is not a global percentage of teachers or a weekly metric.

**Save meaning:** A completed task can be saved locally while offline. The guide distinguishes that from a Firebase acknowledgement. A failed local save does not complete the task.

**Status:** Implemented in Flutter, merged in PR #19. Controller tests cover local versus confirmed saves, failed saves, unknown guides and unique usage counts. Kotlin tutorial parity remains a coordination item with Sebastián; it is not claimed as complete here.

#### BQ 10 (Type 3) — Mateo Cante
 
**Question:** Do scanned pages taken with good light and a steady phone (or with the automatic torch or auto capture) give more rows and fewer OCR failures than the rest, and how many scans use auto capture?
 
**Why this is a Type 3 question:**
 
* It is about a new feature of the app, the sensor-assisted capture of the scanner (SF #9), and its answer decides what happens to that feature: keep it, simplify it or remove parts of it.
* It does not measure app performance for its own sake (Type 1) and it is not shown back to the teacher (Type 2). The data is collected silently on every scanned page and is read by the ENAd team and the admin.
* One phone cannot answer it. It needs the scans of every teacher, under many different light conditions, in one place.
 
**Expected usage of the answer:**
 
* If pages taken with "Listo" conditions (good light and a steady phone) read clearly more rows and fail less, the light and motion hints stay.
* If there is no real difference, the hints are simplified and only the automatic torch is kept.
* If almost no teacher turns on "Automática", the auto capture button is removed to keep the camera simple.
 
**Implementation:**
 
* Each scanned page writes one scan_page event to Firestore (events) with the lux, the light level (dark, low, good, glare), whether the phone was steady, whether the torch was on, whether it was an auto capture, the rows read, whether the OCR failed and the OCR time (EventosEscaneo, ScanViewModel). The Firestore SDK keeps the event on the phone and sends it when there is a connection.
* The backend function analytics (GET /analytics/scan-quality, admin only) groups the events of the last weeks by light level, steadiness and auto capture, and returns the pages, the average rows per page and the failure rate of each group.
* The admin sees the comparison in Reportes, "Escaneo", with the same 5-minute cache and refresh button as the other reports.
 
**Status:** In progress. The capture of the scan_page events is implemented; the backend report and the admin view are pending.
 

**Implementation:**
 
**Status:** Pending
 
#### BQ 10 (Type 3) — Mateo Cante
 
**Question:** Do scanned pages taken with good light and a steady phone (or with the automatic torch or auto capture) give more rows and fewer OCR failures than the rest, and how many scans use auto capture?
 
**Sprint:** Sprint 2 catch-up. The sensor feature (SF #9) and this question replace the Sprint 2 sensor work that was missing.
 
**Why this is a Type 3 question:**
 
* It is about a new feature of the app, the sensor-assisted capture of the scanner (SF #9), and its answer decides what happens to that feature: keep it, simplify it or remove parts of it.
* It does not measure app performance for its own sake (Type 1) and it is not shown back to the teacher (Type 2). The data is collected silently on every scanned page and is read by the ENAd team and the admin.
* One phone cannot answer it. It needs the scans of every teacher, under many different light conditions, in one place.
 
**Expected usage of the answer:**
 
* If pages taken with "Listo" conditions (good light and a steady phone) read clearly more rows and fail less, the light and motion hints stay.
* If there is no real difference, the hints are simplified and only the automatic torch is kept.
* If almost no teacher turns on "Automática", the auto capture button is removed to keep the camera simple.
 
**Implementation:**
 
* Each scanned page writes one scan_page event to Firestore (events) with the lux, the light level (dark, low, good, glare), whether the phone was steady, whether the torch was on, whether it was an auto capture, the rows read, whether the OCR failed and the OCR time (EventosEscaneo, ScanViewModel). The Firestore SDK keeps the event on the phone and sends it when there is a connection.
* The backend function analytics (GET /analytics/scan-quality, admin only) reads the events of the last 8 weeks, compares the pages taken ready with the rest, and groups them by light level, steadiness, torch and capture mode, each with the pages, the average rows and the share of pages the OCR could not use. It also returns how many pages and teachers use auto capture.
* The admin sees the comparison in Reportes, "Escaneo". The conclusion ("Las páginas listas leen X filas más en promedio") only appears once both sides have at least 5 pages. The report uses the same 5-minute cache and refresh button as the other reports.
 
**Status:** Implemented (backend arreglos branch, Kotlin feature/bq10-calidad-escaneo). Backend tests pass. The backend still has to be deployed so the report has data.
 
#### BQ 11 (Type 3) — Mateo Cante
 
**Question:** In what share of the times the next-step card of the Today screen is shown does the teacher tap the suggested action, and in which moment of the day (start, in class, wrap-up, missed attendance) is it followed the most and the least?
 
**Why this is a Type 3 question:**
 
* It is about a new feature, the context-aware next-step card of the Today screen (SF #10), and its answer decides whether the feature stays as it is, is updated or is removed.
* It is not shown to the teacher (Type 2) and it is not about app stability (Type 1). It is collected silently and read by the team and the admin.
* It needs the cards of every teacher in one place, because one phone only shows how one teacher reacts.
 
**Expected usage of the answer:**
 
* If the action is followed in most moments, the card stays.
* If one moment is rarely followed (for example "Registra tus horas" in the wrap-up), that moment is updated: a different wrap-up time than 5 p.m., a different wording or a different action.
* If the card is almost never followed, it is removed and Today goes back to the fixed list of shortcuts.
 
**Implementation (planned):**
 
* The app writes a today_card_shown event the first time each moment is shown in a day (so coming back to Today does not inflate the count) and a today_card_action event when the teacher taps the button, both with the moment and the action, to Firestore (events). The Firestore SDK keeps them on the phone and sends them when there is a connection.
* A backend endpoint in analytics (GET /analytics/today-card, admin only) computes, per moment, the times shown, the times followed and the share followed.
* The admin sees it in Reportes, "Hoy".
 
**Status:** Pending
 
#### BQ 12 (Type 3) — Mateo Cante
 
**Question:** Of the rows the scanner reads, what share does the teacher edit or delete in the review before importing, and which field (name, code, grade, age) is corrected the most?
 
**Why this is a Type 3 question:**
 
* It is about an existing feature, the review step of the roster scanner, and its answer decides whether that step is simplified or whether the parser has to be improved.
* It is not shown to the teacher (Type 2). It is collected silently when the teacher imports and read by the team and the admin.
* It needs the imports of every teacher, with many different paper rosters, in one place.
 
**Expected usage of the answer:**
 
* If almost no row is corrected, the review is simplified (for example a direct "Importar todo").
* If one field is corrected often (for example the age), the parser is improved for that field.
* If many rows are deleted, the parser is reading things that are not students (headers, signatures) and has to filter them better.
 
**Implementation (planned):**
 
* When the teacher imports, the app compares what the OCR read with what is imported and writes one scan_review event to Firestore (events) with the rows read, the rows imported unchanged, the rows edited (with the count per field) and the rows deleted. Only counts are sent, never names or codes. The Firestore SDK keeps the event on the phone and sends it when there is a connection.
* A backend endpoint in analytics (GET /analytics/scan-review, admin only) adds them up and returns the share of rows kept, edited and deleted, and the corrections per field.
* The admin sees it in Reportes, "Revisión del escaneo".
 
**Status:** Pending
 
#### BQ 13 (Type _) — _Contributor_
 
**Question:**
 
**Why this is a Type _ question:**
 
**Expected usage of the answer:**
 
**Implementation:**
 
**Status:** Pending
 
#### BQ 14 (Type _) — _Contributor_
 
**Question:**
 
**Why this is a Type _ question:**
 
**Expected usage of the answer:**
 
**Implementation:**
 
**Status:** Pending

### 2.4 Flutter analytics pipeline

| Question / metric | Capture | Storage and sync | Processing | View |
|---|---|---|---|---|
| BQ04 tutorials (row 9) | Start, step, skip, abandonment and completion with run ID | Local outbox and event upload | Unique starts and completions for this account on this device | Help usage summary |
| BQ15 conflicts (row 7) | Confirmed or conflicting attendance outcome | Stable event ID and outcome receipt | Conflicts divided by confirmed plus conflicting outcomes | Admin conflict report |
| BQ16 replaced marks (row 8) | Sent and server-kept values | Per-user review entries and operation history | Filter by week and institution | Teacher review panel |
| BQ02 grouping sync (row 1) | Each grouping session created in the Groups tab, with platform, app version and connectivity at creation | Saved on the phone first (GroupingSessionsStore) and sent to POST /groupings; pending ones are retried when Groups loads | The backend measures the delay with the phone's createdAt and sentAt and groups by week | Admin: Reportes, "Sincronización" |
| BQ06 weekly opens (row 3) | One open per app start, ignoring opens less than 5 minutes apart | Saved on the phone first (AppOpensStore) and sent in batches of up to 200 to POST /appOpens | The weekly card is a local count; the admin report counts teachers with more than one open per week | Today: weekly usage card. Admin: Reportes, "Uso semanal" |
| BQ14 grouping method (row 6) | Method, subject and class size of each new group | groupingEvents through the shared sync queue | Majority vote over at least 3 similar events | Groups: "Recomendado" badge |
| NF3 scanner timing | OCR, parse and total milliseconds, row count and status | Queued telemetry without photos or OCR text | Counts and timing percentiles | Performance analysis |

**Code:** [Tutorial flow and usage](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/feature/tutorials/task_tutorial_controller.dart). [Conflict metrics and review persistence](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/data/repository/attendance_conflicts.dart), [review panel](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/ui/components/attendance_conflicts_panel.dart), [admin report](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/screens/admin/attendance_conflicts_report_state.dart).

**Code (BQ02, BQ06):** [GroupingSessionService](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/8893bb1ad3496f48ab566f2106eca696de1dda7a/lib/data/telemetria/grouping/grouping_session_service.dart), [sync report](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/8893bb1ad3496f48ab566f2106eca696de1dda7a/lib/screens/admin/grouping_sync_report.dart), [AppOpensRepository](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/8893bb1ad3496f48ab566f2106eca696de1dda7a/lib/data/repository/app_opens_repository.dart), [weekly opens report](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/8893bb1ad3496f48ab566f2106eca696de1dda7a/lib/screens/admin/weekly_opens_report.dart).

**Report integration:** The Flutter conflict report UI is implemented. Its `attendanceConflicts/report` endpoint must be verified in the shared deployed backend. Private Sheets/Looker export is separate aggregate analysis; it is not the in-app Type 2 answer. The Looker visualization has not been validated.

---

## 3. Eventual Connectivity
 
Each functionality of each app has its own eventual connectivity strategy. ENAd is used in rural schools with intermittent connectivity, so the daily work of the teacher is offline-first: it is written on the device first and synced when there is a connection.
 
### 3.1 Kotlin subgroup
 
**Design decisions.** Room is the source of truth. The screens read Room, and WorkManager uploads what is pending when there is a connection. Only these actions need a connection: registration and first login, evaluating a student, and admin reports (which keep the last result in memory for 5 minutes).
 
| ID | Title | Event Description | System Response | Possible Antipatterns | Caching and Retrieving Strategy | Stored Data Type | Responsible | Status |
|---|---|---|---|---|---|---|---|---|
| K1 | No connectivity on login or registration | The teacher tries to sign in or register without Wi-Fi or mobile data. | Network only. The app says there is no connection and nothing is half-created. After the first login the Firebase session stays on the device, so the app opens offline. | Redirection without connectivity check | Doesn't apply | Firebase Auth session | Santiago Quiroz, Mateo Cante | Implemented |
| K2 | Taking attendance offline | The teacher marks students without connection. | Each mark is saved in Room as PENDING, and a unique WorkManager job (`sync_asistencia`, network CONNECTED) uploads it when the connection returns. | Lost content | Local first, then network | Attendance rows (student, date, status, sync status) | Santiago Quiroz | Implemented |
| K3 | Two devices mark the same student and day | Two phones mark the same student on the same day and at least one is offline. | First writer wins. The app compares the server value with the value it saw when the teacher marked. If another device changed it, the server value is kept, the teacher gets a notice and the mark goes to "Marcas reemplazadas". Each sync logs the conflicts (BQ 7). | Lost content (silent overwrite) | Base value of each mark kept on the device | Base value and connectivity of each mark, replaced marks (JSON) | Santiago Quiroz | Implemented |
| K4 | Connection drops in the middle of a sync | The upload starts and the network is lost. | The marks that were not confirmed stay PENDING and WorkManager retries with backoff. Only one sync runs at a time, so nothing is sent twice. | Lost content | Doesn't apply | Sync status of each row | Santiago Quiroz | Implemented |
| K5 | Creating or deleting groups offline | The teacher creates a group or moves students without connection. | The group is created in Room and the sync worker creates or deletes it in the backend later. Each grouping session is also saved and uploaded later (BQ 1). | Lost content | Local first | Groups, students per group, remote id, sync status, soft delete, grouping sessions | Sebastian Rodriguez | Implemented |
| K6 | Context-aware suggestion offline (SF #1) | The teacher arrives at the campus without connection. | Campuses and groups are downloaded to Room when there is a connection, and GPS works offline, so the suggestion is computed on the phone. | Doesn't apply | Local catalog, refreshed when online | Campuses, group schedules, presence per day | Sebastian Rodriguez | Implemented |
| K7 | Reporting worked hours offline | The teacher saves the hours of the day without connection. | They are saved in Room and uploaded by WorkManager. The app says "Horas guardadas. Se envían en cuanto haya conexión." | Non-informative message | Local first | Hours report (date, school, hours, origin, reason) | Sebastian Rodriguez | Implemented |
| K8 | Classifying students offline | The teacher opens the evaluation without connection. | The student list and the evaluation need the backend, so the app says "No pudimos cargar los estudiantes. Revisa tu conexión." The classification timing session (BQ 4) is queued in WorkManager and sent later. | Non-informative message | Doesn't apply | Classification session (JSON in the work request) | Mateo Cante | Implemented |
| K9 | Opening the app offline (BQ 3) | The teacher opens the app without connection. | The open is saved in Room and the weekly card is a local count, so it updates offline. Opens are uploaded in batches later. | Doesn't apply | Local only for the card | App opens (week, sync status) | Santiago Quiroz | Implemented |
| K10 | Planning activities offline | The teacher plans an activity without connection. | The event is written with the Firestore SDK, which keeps pending writes on the device and sends them later. | Lost content | Firestore local cache | `activity_selected` events | Santiago Quiroz | Implemented |
| K11 | Scanning a paper roster offline (SF #3) | The teacher takes a photo of the roster without connection. | ML Kit reads the text on the phone. The imported students are saved in Room and uploaded with the attendance sync. | Doesn't apply | Local first | Students (name, code, grade, age) | Santiago Quiroz | Implemented |
| K12 | Admin reports offline | The admin opens a report without connection. | If the same report was loaded in the last 5 minutes, it comes from the cache. If not, the app says "No se pudo cargar el reporte. Revisa tu conexión e intenta de nuevo." and shows a retry button. | Non-informative message | Cache then network (LRU, 5 min) | Report responses in memory | Sebastian Rodriguez, Santiago Quiroz | Implemented |
 
**Sync triggers**
 
* When something is saved, the repository calls `SyncScheduler.programar`, a unique WorkManager job (`APPEND_OR_REPLACE`) that only runs with network.
* Each classification session has its own unique job (`KEEP`), so the same session is never sent twice.
* When Attendance opens, the week is downloaded from the backend and the base values are refreshed.
**Diagrams:** Pending, one per scenario.
 
### 3.2 Flutter subgroup

**Design decisions.** The Flutter app uses a common Drift/SQLite outbox. Changes are saved locally and sent by a shared sync runtime. Flutter PR #19 is merged; the shared backend contract is in PR #16.

| Scenario | Response | Data / strategy | Risk avoided |
|---|---|---|---|
| First login or registration offline (F01) | Requires internet. A previous Firebase session and completed download allow later offline use. | Firebase session plus account-scoped downloaded records | Showing an empty download as real data |
| Save attendance (F05) or hours (F10) offline | Save the local operation before showing success. Keep it after restart. | SQLite records, operations and metadata; drafts stay drafts until Save | Lost work and false server confirmation |
| Two devices save incompatible marks | Keep the server record. Preserve the rejected local payload and show both values in the review panel. | Stable operation ID and server base version | Silent overwrite |
| Connection fails after the server writes | Retry the same operation ID. The backend returns its stored result. | Transactional receipt with the write | Duplicate records and metrics |
| Scan a roster (F04) offline | OCR runs on the phone. The teacher reviews identification before import. Attendance is marked separately. | Temporary photos, reviewed rows and local student operations | Sending private photos or importing unreviewed marks |
| Save dependent records | Create the student or group before sending operations that refer to it. | Dependencies and strict order per record | Sending a mark before its student exists |
| Wi-Fi has no internet | Connectivity is only a retry signal. Failed HTTP calls keep the operation pending. | Backoff from 2 seconds up to 5 minutes, jitter and Retry-After | Treating Wi-Fi as a server confirmation |
| Session expires or user changes | Pause/reject sending for the old account. Keep its pending work isolated. | UID-scoped database rows, active-user check and worker cancellation | Cross-account uploads or exposure |
| Download fails | Keep the previous complete snapshot and pending changes. Show the failure. | Paginated download; replace cache only after success | Replacing real data with an empty list |
| Create a group offline (BQ02) | The grouping session is saved on the phone with connectivity "offline" and sent later, so the 24 h metric also covers sessions created without signal. A final rejection (400, 409) is marked as failed and not retried. | GroupingSessionsStore (SharedPreferences, up to 100 per teacher) | Lost content and endless retries |
| Open the app offline (BQ06) | The open is counted locally, so the weekly card updates without signal. Pending opens are sent in batches when there is a connection and the card shows how many are still unsent with a retry button. | AppOpensStore (SharedPreferences; sent opens are kept 8 weeks, pending ones until sent) | Non-informative message |
| Arrive at the campus offline (F11) | Campuses and group schedules come from the last download and GPS works without internet, so the suggestion and the day card are computed on the phone. If the schedule was never downloaded the card asks to connect once. | Downloaded records plus DayContextStore | Saying "no class today" when the schedule is just missing |
| Admin reports offline | A report loaded in the last 5 minutes opens from the memory cache; otherwise the report shows the error with a retry button. | MemoryCache in ReportsRepository | Non-informative message |
| App goes to background on Android | A network-constrained WorkManager task uses the same queue and lease. | BackgroundSync and OfflineRuntime | Competing foreground/background senders |

**User feedback:** “Guardado en este celular” is local persistence. “Confirmado por Firebase” requires acknowledgement. Sending, attention and conflict are separate states. Mis datos shows pending work and history with retry. No read/seen status is used.

**Sync triggers:** save, connectivity changes, app resume and a foreground timer. Android also schedules background work. iOS/web do not use this Android worker. Android scheduling is controlled by the OS; immediate background delivery is not guaranteed. Camera and background behavior still need physical-device checks.

```mermaid
sequenceDiagram
    participant T as Teacher
    participant V as Flutter screen
    participant D as SQLite
    participant S as Sync runtime
    participant B as Firebase backend
    T->>V: Save a real task
    V->>D: Persist pending operation
    D-->>V: Local transaction complete
    V-->>T: Saved on this phone
    S->>D: Acquire account lease and read eligible operations
    S->>B: Send operation ID and base version
    alt Server confirms
        B-->>S: Stored receipt and records
        S->>D: Confirm and update local records
        V-->>T: Confirmed by Firebase
    else Network fails
        S->>D: Keep pending and schedule retry
    else Record changed
        B-->>S: Conflict and current server record
        S->>D: Keep rejected payload and server value
        V-->>T: Review sent and kept values
    end
```



---

## 4. Local Storage
 
### 4.1 Kotlin subgroup
 
| Mechanism | Package / API | What is stored | Where and why | Implemented by | Classes (where it is implemented) | Status |
|---|---|---|---|---|---|---|
| Room `AppDatabase` v6 (relational) | `androidx.room` | Students, attendance with sync status, grouping sessions, app opens, campuses, group schedules, presence at a campus, day context, hours reports, grouping events | The records the teacher creates offline need queries by week, status and school, and migrations between versions. | Santiago Quiroz, Sebastian Rodriguez | `AppDatabase`, `AsistenciaDao`, `EstudianteDao`, `AperturaDao`, `ContextoDao`, `SesionAgrupacionDao`, `EventoAgrupacionDao` | Implemented |
| Room `EnadDatabase` v2 (relational) | `androidx.room` | Groups, children and the group and child relation (remote id, sync status, soft delete) | Groups are created offline and synced later. | Sebastian Rodriguez | `EnadDatabase`, `GruposDao`, `GruposRepository` | Implemented |
| SharedPreferences (key-value) | `enad_asistencia_base`, `enad_asistencia_avisos`, `enad_asistencia_reemplazadas` | Base value and connectivity of each pending mark, the conflict notice and the last 50 replaced marks | Small values that only the attendance sync needs, read before and after each upload. | Santiago Quiroz | `ControlSincronizacion` | Implemented |
| WorkManager input data | `androidx.work` | Classification session JSON | The session waits inside the job until there is network. | Mateo Cante | `EnviarClasificacionWorker`, `ClasificacionRepository` | Implemented |
| Firebase Auth session | Firebase SDK | Signed-in session | The app opens offline after the first login. | Santiago Quiroz | `AuthRepository`, `AuthFacade` | Implemented |
 
### 4.2 Flutter subgroup

| Mechanism | Package | What is stored | Where and why | Implemented by | Classes (where it is implemented) | Status |
|---|---|---|---|---|---|---|
| SQLite | drift, drift_flutter | Records, operations, metadata and leases, scoped by UID | Durable work, ordered retries and account isolation | Samuel Charry | OfflineDatabase, OfflineRuntime | Implemented |
| SharedPreferences migration | shared_preferences | Previous hours reports and attendance drafts | Preserve work during upgrades without submitting drafts | Samuel Charry | OfflineRuntime, AttendanceDraftStore, HoursStore | Implemented |
| Firebase Auth session | firebase_auth | Existing signed-in session | Open downloaded data after first online login | Samuel Charry | AuthApi, session screens | Implemented |
| SQLite conflict metadata | drift | Last 50 review entries per account and reviewed flag | Keep both values and review state after reopening | Samuel Charry | AttendanceConflicts | Implemented |
| Temporary camera files | image_picker | Photos during OCR | Read locally and release files after processing or closing | Samuel Charry | StudentListScanner | Implemented |
| SharedPreferences (JSON per teacher) | shared_preferences | Grouping sessions not yet confirmed by the backend (BQ02) | Small queue that only this metric needs; it survives closing the app | Juan Triviño | GroupingSessionsStore, GroupingSessionService | Implemented |
| SharedPreferences (JSON per teacher) | shared_preferences | App opens and whether each was sent; sent ones are dropped after 8 weeks (BQ06) | The weekly card counts locally and works offline | Juan Triviño | AppOpensStore, AppOpensRepository | Implemented |
| SharedPreferences (JSON per teacher) | shared_preferences | First and last time at each school per day and the group confirmed for the day, kept 14 days (F11). No coordinates | Hours suggestion and day card without signal | Juan Triviño | DayContextStore, ContextRepository | Implemented, PR #28 |

The database stores downloaded records and pending operations. First use requires a successful online download.

**Architecture.**

```mermaid
flowchart TD
    V[Views: auth, attendance, scan, hours, Help] --> M[ViewModels and tutorial controller]
    M --> R[Repositories and API client]
    M --> SC[Scanner service]
    SC --> OCR[On-device ML Kit and native workers]
    SC --> CP[Dart compute parser]
    R --> G[Offline gateway and runtime]
    G --> D[(Drift / SQLite: records, operations, metadata, leases)]
    W[Android WorkManager] --> G
    G --> API[Versioned Firebase sync API]
    API --> TX[Firestore transaction: data and operation receipt]
    A[Firebase Auth] --> R
```

| Folder | Responsibility |
|---|---|
| `screens` and `feature` | Screens and their feature logic |
| `data` | Auth, remote API, local storage, repositories, OCR, sync and telemetry |
| `domain` | Shared models and activity factory |
| `ui` | Reusable components, state helpers and theme |
| `app` | Application setup |

The Flutter layout follows MVVM with repositories. Shared data work uses an outbox, worker queues and optimistic concurrency. Activity creation uses Factory Method. Platform folders keep the native setup required by Flutter.

**Code:** [Local database](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/data/local/offline_database.dart), [sync coordinator](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/data/sync/offline_runtime.dart), [Android scheduler](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/data/sync/background_sync.dart).

---

## 5. Multi-threading and Concurrency
 
### 5.1 Kotlin subgroup
 
#### Strategy: multi-page roster scanning on a dedicated thread pool
 
**Implemented by:** Santiago Quiroz. **Status:** Implemented (branch `feature/escaner-multihilo`).
 
**Where.** Roster scanner (SF #3), used from Attendance and from "Gestionar estudiantes".
 
**Classes where it is implemented.**
 
| Class | File | Role in the strategy |
|---|---|---|
| `HilosOcr` (new) | `data/ocr/HilosOcr.kt` | Fixed pool of named threads (`enad-ocr-1`, `enad-ocr-2`) turned into a coroutine dispatcher. Closes the pool with `close()`. |
| `TextRecognizerDataSource` | `data/ocr/TextRecognizerDataSource.kt` | Opens the photo on `Dispatchers.IO`, gives the pool to ML Kit with `setExecutor` and releases the model with `cerrar()`. |
| `ScanViewModel` | `screens/teacher/scan/ScanViewModel.kt` | Producer and consumers. It has the `Channel` of photos, one reader per pool thread, the jump to the pool with `withContext`, the page order, the failure isolation, the cancellation in `limpiar()` and `onCleared()`, and the Logcat line per page. |
| `ScanUiState`, `PaginaEscaneada`, `EstadoPagina` | `screens/teacher/scan/ScanUiState.kt` | State of each page: in queue, reading, done or failed. |
| `FusionFilas` (new) | `domain/parser/FusionFilas.kt` | Merges the rows of a new page with the ones already read, without repeating students. |
| `EscanerListaSheet` | `screens/teacher/scan/EscanerListaSheet.kt` | Keeps the camera button available and shows one line per page. |
| `FusionFilasTest` (new) | `app/src/test/.../domain/parser/FusionFilasTest.kt` | Unit tests of the merge between pages. |
 
**Problem.** Rosters in rural schools usually take more than one page. Before this change the scanner read one photo at a time, and the camera button stayed blocked until the page was done. Reading a photo is heavy work: the photo is decoded from disk at full resolution, ML Kit runs text recognition over it, and the parser groups the text into rows. Part of that work also ran on the main thread, which made the screen stutter while it waited.
 
**Solution.** The scanner works as a producer and consumers over a fixed pool of worker threads.
 
1. **Dedicated thread pool (`HilosOcr`).** It is a `Executors.newFixedThreadPool` turned into a coroutine dispatcher with `asCoroutineDispatcher()`. The pool has one thread less than the phone's cores, between 1 and 2. Its threads are called `enad-ocr-1` and `enad-ocr-2`, and they have a lower priority than the UI.
2. **Producer.** Every time the teacher takes a photo, the camera puts it in a `Channel` and returns at once. The camera button is never blocked, so the teacher can keep taking photos.
3. **Consumers.** There is one reader per thread in the pool. Each reader takes the next photo from the channel and jumps to the pool with `withContext(hilos.dispatcher)` to read it. With three photos, two are read at the same time and the third waits in the queue ("en cola").
4. **Each kind of work goes to its own thread.**
   * Opening and decoding the photo goes to `Dispatchers.IO`.
   * ML Kit recognition runs on the pool's threads, because the recognizer is built with `TextRecognizerOptions.Builder().setExecutor(...)`.
   * The parser also runs on the pool.
   * Only the result comes back to the main thread.
5. **Thread confinement for the state.** The readers live on the main thread and only jump to the pool for the heavy work. So the screen state is always changed from the same thread, and two pages never overwrite each other. No locks are needed.
6. **Order and duplicates.** Page 2 can finish before page 1 because they are read in parallel. Its rows wait until every earlier page is done, so the list always follows the order of the photos. `FusionFilas` drops a student who was already read from another page (same code, or same name without accents and capitals).
7. **Failure isolation and cancellation.** A photo that fails only marks its own page as "no se pudo leer", and the other pages keep going. When the scanner closes, the readers and the queue are cancelled. When the screen is destroyed, the pool and the ML Kit model are released, so no threads stay alive.
**What the teacher sees.** The camera button stays available, with a small spinner while pages are being read. Under it there is one line per photo: "Página 1 · 12 estudiantes", "Página 2 · leyendo…", "Página 3 · en cola".
 
**Why this strategy.**
* The work is CPU-bound, so it belongs on a bounded pool of worker threads, not on the main thread.
* `Dispatchers.IO` is meant for waiting on disk and network, which is why it only opens the file.
* A fixed pool keeps the number of parallel readings under control. Two full-resolution photos at the same time is the limit before memory and CPU start to compete with the camera.
* The channel decouples the speed of the teacher taking photos from the speed of reading them.
**Evidence.** Each page writes a line in Logcat (tag `ScanViewModel`) with the page number, the number of rows, the time it took and the thread that read it, for example `Página 2: 14 filas en 1830 ms (enad-ocr-2)`.
 
**Diagram.**
 
```mermaid
sequenceDiagram
    participant UI as Main thread (UI)
    participant Q as Channel (queue of photos)
    participant R1 as Reader 1 (enad-ocr-1)
    participant R2 as Reader 2 (enad-ocr-2)
    participant IO as Dispatchers.IO
    UI->>Q: photo 1
    UI->>Q: photo 2
    UI->>Q: photo 3 (waits)
    Q->>R1: photo 1
    Q->>R2: photo 2
    R1->>IO: decode photo 1
    R2->>IO: decode photo 2
    R1->>R1: ML Kit + parser
    R2->>R2: ML Kit + parser
    R2-->>UI: rows of page 2 (held until page 1 is done)
    R1-->>UI: rows of page 1, then page 2
    Q->>R1: photo 3
```
 
**Tests.** `FusionFilasTest` covers the merge between pages: same code, same name without accents, duplicates inside the same page, and order.
 
#### Other multi-threading in the Kotlin app
 
| Strategy | Classes (where it is implemented) | Why | Implemented by | Status |
|---|---|---|---|---|
| `async` and `awaitAll` | `MisDatosViewModel`, progress per student | Student progress is loaded in parallel batches instead of one by one. | Santiago Quiroz | Implemented |
| WorkManager `CoroutineWorker` | `SyncWorker`, `EnviarClasificacionWorker` | Uploads run in a background thread, survive the app being closed and wait for network. | Sebastian Rodriguez, Mateo Cante | Implemented |
| `withContext(Dispatchers.IO)` | `CloudFunctionsApi`, all HTTP calls | HTTP requests run on the IO thread pool, never on the main thread. | Santiago Quiroz | Implemented |
| Coroutines in `viewModelScope` and Room `Flow` | All ViewModels and Room DAOs (for example `AsistenciaViewModel` and `AsistenciaDao`) | Database and network work runs off the main thread, and the UI updates by itself when Room changes. | Kotlin subgroup | Implemented |
| `launch(Dispatchers.IO)` | `RegistrarAperturaEffect` | Saving an app open does not delay the first frame. | Santiago Quiroz | Implemented |
 
### 5.2 Flutter subgroup

| Strategy | Classes (where it is implemented) | Why | Implemented by | Status |
|---|---|---|---|---|
| Two page jobs and a bounded queue | ScannerViewModel, ScannerOcr | Keep the camera responsive and limit concurrent image work | Samuel Charry | Implemented |
| Worker isolate with compute | StudentListScanner | Parse text geometry outside the UI isolate | Samuel Charry | Implemented |
| Up to four independent uploads | OfflineRuntime | Send independent records concurrently and keep each record ordered | Samuel Charry | Implemented |
| Database lease and Android worker | OfflineRuntime, BackgroundSync | Coordinate foreground and background access to the queue | Samuel Charry | Implemented |
| Single in-flight send and serialized writes | GroupingSessionService, AppOpensRepository, GroupingSessionsStore, AppOpensStore, DayContextStore | A second sync call waits for the one already running instead of sending the same items twice; store writes are chained one after the other so two writes never overwrite each other | Juan Triviño | Implemented |

**Scanner flow (NF3 / F04).** The scanner uses two page jobs and a queue, with a maximum of 20 photos per review session. Android decodes images and prepares OCR results in a native two-thread executor. ML Kit reads text on the phone. Dart `compute` parses plain text geometry away from the UI isolate. UI state is updated on the main Dart isolate.

A finished page waits for earlier pages before its rows are displayed. Duplicate codes, or normalized names when there is no code, are removed. A failed page does not discard successful pages. Closing the scanner rejects late results and releases native resources and temporary files.

| Responsibility | Kotlin reference | Flutter implementation |
|---|---|---|
| Bound page processing | Channel and two coroutine readers | ScannerViewModel queue and at most two active jobs |
| Native image/OCR work | Dedicated pool and Dispatchers for file work | Android ScannerOcr executor and ML Kit |
| Parse away from UI | Worker dispatcher | compute in StudentListScanner |
| Keep capture order | Hold results until previous pages finish | `_finished` map and `_delivered` index |
| Remove duplicates | FusionFilas | Normalized row keys and a set |
| Release resources | Cancel scope and close recognizer/pool | Dispose scanner, stop executor and delete temporary photos |

The behavior is aligned, but isolates and coroutines are different mechanisms. `Future.wait` for up to four independent network uploads is asynchronous concurrency, not four CPU threads. A database lease prevents foreground and background runtimes from sending the same queue at once; changes to one record remain ordered.

```mermaid
sequenceDiagram
    participant U as Flutter UI
    participant Q as ScannerViewModel queue
    participant N as Android OCR workers (max 2)
    participant P as Dart compute parser
    U->>Q: Capture pages 1, 2, 3
    Q->>N: Start pages 1 and 2
    N->>P: Text geometry for page 2
    P-->>Q: Page 2 rows (hold)
    N->>P: Text geometry for page 1
    P-->>Q: Page 1 rows
    Q-->>U: Ordered unique rows from pages 1 and 2
    Q->>N: Read next queued page
    U->>Q: Review, edit and import
```

**Microoptimizations:** Photos are bounded to 2000 pixels and quality 90; at most two pages run at once; duplicate checks use a set. The code marks these with `// # micro opt`. These bounds reduce unnecessary work, but no measured battery or camera speed improvement is claimed.

**Measurement:** On 2026-10-27, the local parser benchmark used 200 synthetic rows, 10 warmups and 100 samples: median **1.723 ms**, p95 **2.819 ms**. It ran in Flutter tests on Windows and excludes camera, OCR and isolate startup. This is a parser measurement, not physical Android performance or a before/after speedup.

**Tests:** Page order, bounded concurrency, duplicates, empty input, failure isolation, cancellation, provisional identifiers and parsing pass locally. Physical camera, memory, smoothness and background scheduling remain pending.

**Code:** [Scanner queue](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/screens/teacher/scan/scanner_viewmodel.dart), [parser and cleanup](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/lib/data/ocr/student_list_scanner.dart), [native Android worker](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/9f600be2111780a7aebb872cb4e972afa20b4653/android/app/src/main/kotlin/com/example/front_end_flutter/ScannerOcr.kt).

**Local validation (2026-10-27, revision `9f600be`).**

| Check | Result |
|---|---|
| Flutter automated tests | 47 passed; scanner, tutorials, hours, attendance, persistence, account isolation and queue leases |
| Flutter static analysis | No issues found |
| Backend contract tests | 2 passed; conflict/no-op rules and private aggregate export |
| Android debug and web release builds | Passed during feature integration |

Tests are local and are not versioned. Physical camera, airplane-mode/reopen, two-phone conflicts, memory and background scheduling have not been tested on a phone. iOS has not been built in this Windows environment.

---

## 6. Caching
 
### 6.1 Kotlin subgroup
 
| Strategy | Classes (where it is implemented) | Structure / Parameters | Why | Implemented by | Status |
|---|---|---|---|---|---|
| In-memory LRU cache with expiration | `CacheMemoria`, used by `ReportesRepository` | `android.util.LruCache` with 32 entries and a 5-minute TTL. One key per report and filter (for example `conflictos:<week>`). The refresh button passes `forzar = true` and skips the cache. Reports of the current week can expire earlier. The cache is cleared on login and logout. | Admin reports are heavy queries over every device's data, and the admin moves between tabs often. The cache avoids repeating the same request and lets a report open offline for 5 minutes. | Sebastian Rodriguez | Implemented |
| Local-first reads | `AsistenciaRepository`, `HorasRepository`, `GruposRepository`, `AperturasRepository`, `ContextoRepository` | Screens read Room and downloads update it. | Room works as the cache of the backend data, so screens open at once and offline. | Kotlin subgroup | Implemented |
 
### 6.2 Flutter subgroup

| Strategy | Classes (where it is implemented) | Structure / Parameters | Why | Implemented by | Status |
|---|---|---|---|---|---|
| Durable downloaded records | OfflineRuntime, OfflineDatabase | Paginated data; refresh after 5 minutes; replace only after a complete download | Open downloaded data offline and retain it if refresh fails | Samuel Charry | Implemented |
| Pending-change projection | OfflineProjection, OfflineRuntime | Apply local operations over the server snapshot while keeping the queue | Show saved local work before sync | Samuel Charry | Implemented |
| Hours fallback and migration | HoursRepository, HoursStore | Account-scoped reports and legacy migration | Keep previous reports across upgrades and failed requests | Samuel Charry | Implemented |
| In-memory LRU cache with expiration (NF4) | MemoryCache, used by ReportsRepository | 32 entries and a 5-minute TTL, the same parameters as CacheMemoria in Kotlin. One key per report and filter (for example `conflictos:<week>`). The refresh button skips the cache. Reports of a closed week do not expire because they no longer change. The cache is cleared on login and logout | Admin reports are heavy queries and the admin moves between weeks and chips often. Changing chips does not repeat the request, and a recent report opens without signal | Juan Triviño | Implemented |

**Code (NF4):** [MemoryCache](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/8893bb1ad3496f48ab566f2106eca696de1dda7a/lib/data/cache/memory_cache.dart), [ReportsRepository](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/8893bb1ad3496f48ab566f2106eca696de1dda7a/lib/data/repository/reports_repository.dart). In debug builds each read prints a hit or miss line with the running counts, which is how I checked it works.

The SQLite snapshot is durable local storage used as a cache. It is not the same as Kotlin’s in-memory LRU, and it does not guarantee fresh server data while offline.

---

## 7. Ethics Video
 
Pending: link to the video.

### Flutter subgroup

**Privacy and social impact.** OCR stays on the phone and teachers review the detected rows before import. Guided tasks support teachers with limited app experience. Local and server save states are distinct, so a teacher can see whether a report has been delivered. Analytics exports exclude student names, IDs, photos and OCR text.

**Environmental impact.** Bounded photo size, two scanner readers, cached downloads and retry backoff limit unnecessary work. Battery and memory savings have not been measured on a physical phone.

---

## 8. Repositories and App Distribution
 
* [Kotlin client](https://github.com/ISIS3510-202620-Team14/front_end_kotlin)
* [Flutter client](https://github.com/ISIS3510-202620-Team14/front_end_flutter)
* [Backend (Firebase Cloud Functions)](https://github.com/ISIS3510-202620-Team14/firebase_backend)
* Kotlin APK (Firebase App Distribution): Pending
* Flutter APK (Firebase App Distribution): Pending

### Flutter subgroup

| Delivery | Evidence | Status |
|---|---|---|
| Flutter features and folder structure | [PR #19](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/19), revision `9f600be` | Merged into main |
| Shared sync contract and aggregate export | [Backend PR #16](https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/16), revision `41bf106` | Implemented; PR open for review |
| BQ02, BQ06, NF4 and admin portal reports | [PR #24](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/24) | Merged into main |
| F11 context-aware suggestions | [PR #28](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/28) | Open for review |
| Tutorial implementation | [Issue #57](https://github.com/ISIS3510-202620-Team14/Wiki/issues/57) | Closed |
| Hours implementation | [Issue #67](https://github.com/ISIS3510-202620-Team14/Wiki/issues/67) | Closed |
| Offline sync and scanner concurrency | [Issue #69](https://github.com/ISIS3510-202620-Team14/Wiki/issues/69), [Issue #71](https://github.com/ISIS3510-202620-Team14/Wiki/issues/71) | Closed |

**Backend code:** [Backend operation receipts and downloads](https://github.com/ISIS3510-202620-Team14/firebase_backend/blob/41bf1065b9bc66586c08799d95d7b5347f44a02e/functions/sync/index.js), [conflict validation](https://github.com/ISIS3510-202620-Team14/firebase_backend/blob/41bf1065b9bc66586c08799d95d7b5347f44a02e/functions/sync/mutations.js), [aggregate export](https://github.com/ISIS3510-202620-Team14/firebase_backend/blob/41bf1065b9bc66586c08799d95d7b5347f44a02e/functions/analitica/export.js).

---

## 9. Work Distribution
 
### Kotlin subgroup
 
| Member | BQ Sprint 3 | Eventual connectivity | Local storage | Multi-threading | Caching |
|---|---|---|---|---|---|
| Santiago Quiroz | BQ 7 (Type 1), BQ 8 (Type 2) | Attendance offline, conflicts between devices, app opens, activities, roster scan | SharedPreferences for the attendance sync | Multi-page scanner on a dedicated thread pool, `async` in Mis datos | |
| Sebastian Rodriguez | Pending | Groups offline, context catalog, hours | Room `EnadDatabase` | WorkManager sync | LRU cache for admin reports |
| Mateo Cante | Pending | Classification offline | WorkManager input data | Classification worker | |
 
### Flutter subgroup
 
| Member | BQ Sprint 3 | Eventual connectivity | Local storage | Multi-threading | Caching |
|---|---|---|---|---|---|
| Samuel Charry | Row 9 / BQ04 tutorials; Flutter parity for rows 7–8 / BQ15–BQ16 | F01 session, F04 scan, F05 attendance, F10 hours, NF1 shared queue and Android worker | Drift/SQLite, migration, conflict review | NF3: two scanner jobs, compute parser, four independent uploads and queue lease | Durable downloaded records and hours fallback |
| Isabela Mantilla | Pending | Subject screens (pending) | Pending | Pending | Pending |
| Juan Triviño | Flutter parity for rows 1 and 3 / BQ02 grouping sync and BQ06 weekly opens; F11 context-aware suggestions | Grouping sessions, app opens, F11 offline suggestion, admin reports | SharedPreferences stores for grouping sessions, app opens and day context | Single in-flight send and serialized store writes | NF4 in-memory LRU cache for admin reports |
