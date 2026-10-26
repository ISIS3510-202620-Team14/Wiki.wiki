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
 
### Special Features and associated functionalities (Sprint 2)
 
| Feature # | Special Feature | Functionality # | Functionality | View | Requirement(s) met | Rationale | Contributor |
|---|---|---|---|---|---|---|---|
| SF #1 | Context-aware session suggestion by location and schedule | SF1.1 | When the teacher opens the app within 150 m of one of their campuses on a day with planned hours, the app suggests the campus and group of the day. The teacher confirms or changes it. The app also suggests the worked hours of the day only if the teacher was at the campus and recorded attendance, capped by the time spent at the campus. The teacher can edit the value and must give a reason if it is lower than planned. | Teacher: Today screen (suggestion card) and Hours screen (register hours). | Sensor (location with the fused provider, a single foreground reading, no background tracking), local storage (campuses, group schedules, presence, daily context and hours in Room), eventual connectivity (works offline from the downloaded catalog, hours are synced later), privacy (coordinates are never stored or sent, only the time at the campus). | It saves the teacher from setting up the session and reporting hours by hand, using context the app already has. The suggestion is only a proposal, the teacher always decides. | Sebastian Rodriguez |
| SF #2 | Welcome email through an external email service (Brevo) | SF2.1 | When a teacher registers, the backend builds a welcome email with their name and the institutions and campuses they chose, and sends it through the Brevo transactional email API. If the email fails, the account is still created. | Teacher: registration (Login screen in register mode). | External service (Brevo REST API over HTTPS), security (the API key lives in Secret Manager, never in the app or the code), resilience (a failed email never breaks the registration), input safety (user names are escaped before going into the HTML). | It confirms to new teachers that their account and institutions were set up correctly, without adding any step for them. | Mateo Cante |
| SF #2 | | SF2.2 | The registration response tells the app whether the email was sent, and the app shows the teacher a notice to check their inbox only when it really was sent. | Teacher: Login screen, right after registering. | External service feedback to the user, eventual connectivity (registration needs a connection and the app never claims an email was sent if it was not). | The teacher knows what to expect, so a missing email is not confused with a failed registration. | Mateo Cante |
| SF #3 | Attendance roster import with the camera and offline OCR (Kotlin) | SF3.1 | In the attendance screen the teacher takes a photo of the paper roster. The app reads it on the phone with ML Kit text recognition, rebuilds each row (name, code, grade and age) and shows the detected students so the teacher can review them before importing. | Teacher: Attendance screen (camera and "Lista escaneada" dialog). | Sensor (camera with CameraX, the permission is explained before it is requested and detected again when the teacher grants it from Settings), smart feature (on-device text recognition plus a parser that groups the text fragments into rows and ignores headers), eventual connectivity (the model is embedded, so it works without internet). | Many rural schools keep the roster on paper. Importing it by photo saves typing the whole class, and the photo never leaves the phone. | Santiago Quiroz |
| SF #4 | Subject classification progress (Type 2 BQ) | SF4.1 | Shows each subject's real classification percentage on the Today tab, computed live from the students the backend actually returns for that teacher. | Teacher: Today tab (subject progress cards) | Answers a Type 2 question | Turns raw classification data into a shortcut for the teacher, improving their experience. | Isabela Mantilla |
| SF #5 | Authentication with email and password (Flutter) | SF5.1 | The teacher registers or signs in with email and password. The backend validates the credentials and returns a custom token, and the app opens the Firebase Auth session with it. The session stays on the device, and accounts whose role has no screen yet see a notice instead of entering. | Flutter: Login and Register screens | Authentication, security (the ID token is sent to every backend request), external service (Firebase Auth) | Student data is private, so every request is tied to a verified teacher with a role. | Samuel Charry |
| SF #6 | Smart grouping recommendation | SF6.1 | When the teacher creates a group, the app recommends the grouping method (automatic or manual) that teachers most often chose for the same subject and a similar class size, shows it with its confidence percentage and pre-selects it. The recommendation only appears when there are at least 3 comparable past groupings. | Flutter: Groups tab, "Nuevo grupo" dialog | Smart feature (recommendation computed from the grouping events of the teachers), Type 5 BQ, external backend (POST and GET /analytics/grouping-events) | Teachers who are unsure which method to use get a suggestion backed by what teachers with a similar class actually chose. | Juan Triviño |
 
"View" is the screen where the feature can be found. "Requirement(s) met" lists what the functionality satisfies (uses a sensor, uses an external service, answers a Type 2 question, is context-aware, is a smart feature, or handles authentication).
 
---
 
## 2. Business Questions
 
The following table lists the 14 business questions of the project. BQ 1 to 6 were implemented in Sprint 2 and keep working in Sprint 3. BQ 7 to 14 belong to Sprint 3, one per member, and each one is different from the Sprint 2 BQs.
 
### 2.1 Summary table
 
| № | Business question | Type | Rationale | View where it is implemented | Contributor | Sprint | Status |
|---|---|---|---|---|---|---|---|
| 1 | Each week, what percentage of grouping sessions created on a device are not synced with the backend within 24 hours (or end in an error), by platform (Kotlin/Flutter), app version and connectivity at creation (online/offline)? | Type 1 | Teachers work in rural schools with intermittent connectivity, so grouping sessions are created offline and uploaded later. This metric shows the admin how reliable that offline-first sync is and whether failures concentrate on a platform, an app version or offline creation, so they can be fixed. | Teacher: creating a group registers the session locally and uploads it in the background. Admin: Reportes, sync report (weekly share, with a breakdown by platform, version and connectivity). | Sebastian Rodriguez | Sprint 2 | Implemented |
| 2 | What percentage of teachers use the activity library versus creating their own activities? | Type 2 | Shows the share of a teacher's planned activities from the library and from their own creations. | Activities view, usage card | Samuel Charry | Sprint 2 | Implemented |
| 3 | How many times has the teacher opened the app this week? | Type 2 | Shows each teacher how many times they opened the app this week and reminds them to come back while they are below two opens, turning a habit metric into feedback they see in daily use. | Today tab of the teacher home screen (weekly usage card) | Santiago Quiroz | Sprint 2 | Implemented |
| 4 | How long does it take to classify 25 students? | Type 3 | Shows the time each teacher spends on average classifying students within an institution, so we can see if the classification helps the process or slows it down. | Teacher: classification screen. Admin: Reportes, "Clasificación". | Mateo Cante | Sprint 2 | Implemented |
| 5 | What is the most-used activity for kids? | Type 4 | Analyzes which activities children favor the most, so non-profits and institutions can focus their resources on the activities that work. | Admin report (TopActivitiesView in Flutter, Reportes "Actividades" in Kotlin) | Isabela Mantilla | Sprint 2 | Implemented |
| 6 | Based on a teacher's subject and class size, which grouping method (automatic or manual) is most likely to be adopted, so the app can pre-select the recommended option and increase feature adoption? | Type 5 | Tracks which grouping method teachers actually choose given their subject and class size, so the app can pre-select the most likely option and reduce friction in the group creation flow. | Group creation dialog in the Groups tab: "Recomendado" badge with a confidence percentage. | Juan Triviño | Sprint 2 | Implemented |
| 7 | Each week, what percentage of the attendance marks sent by a device are not applied because another device had already recorded a different value for the same student and day, by institution, connectivity at marking time and platform? | Type 1 | Measures how often the attendance sync race condition happens in the field, so the team knows if "first writer wins" is enough or a lock in the backend is needed. | Admin: Reportes, "Conflictos", and a KPI in Resumen | Santiago Quiroz | Sprint 3 | Implemented in Kotlin and backend, pending in Flutter |
| 8 | Which of the attendance marks a teacher recorded this week were replaced by another device's earlier record, and what value was kept for each student? | Type 2 | The teacher whose marks were replaced gets a concrete list to review instead of a generic notice, so they can check or correct each student. | Teacher: Attendance, "Marcas reemplazadas" panel | Santiago Quiroz | Sprint 3 | Implemented in Kotlin, pending in Flutter |
| 9 | | | | | | Sprint 3 | Pending |
| 10 | | | | | | Sprint 3 | Pending |
| 11 | | | | | | Sprint 3 | Pending |
| 12 | | | | | | Sprint 3 | Pending |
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
 
**Question:** What percentage of teachers use the activity library versus creating their own activities?
 
**Why this is a Type 2 question:** The answer appears in the teacher's Activities view. The teacher can see which source they use more often.
 
**Expected usage of the answer:** The answer helps the teacher choose the next activity. It can also show the team whether the library is useful.
 
**Implementation:** The view counts planned activities for the signed-in teacher over the full event history available to the app. Code: ActivityCreator, AnalyticsService, ActivitiesViewModel and ActivitiesView.
 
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
**Status:** Implemented in Kotlin and backend. Pending in Flutter, because it does not send `attendance_sync` events yet.
 
#### BQ 8 (Type 2) — Santiago Quiroz
 
**Question:** Which of the attendance marks a teacher recorded this week were replaced by another device's earlier record, and what value was kept for each student?
 
**Why this is a Type 2 question:**
 
* It is about the signed-in teacher and their own marks.
* The answer is shown to them inside the app.
* It changes what they do next, because they check or correct each student.
**Expected usage of the answer:** The teacher reviews the list ("you marked absent, present was kept"), corrects the student if needed, and marks the row as reviewed.
 
**Implementation:** The sync keeps the last 50 replaced marks on the device (ControlSincronizacion, SharedPreferences). Attendance shows the "Marcas reemplazadas" panel with a "Revisada" button per row. No backend change was needed.
 
**Status:** Implemented in Kotlin. Pending in Flutter.
 
#### BQ 9 (Type _) — _Contributor_
 
**Question:**
 
**Why this is a Type _ question:**
 
**Expected usage of the answer:**
 
**Implementation:**
 
**Status:** Pending
 
#### BQ 10 (Type _) — _Contributor_
 
**Question:**
 
**Why this is a Type _ question:**
 
**Expected usage of the answer:**
 
**Implementation:**
 
**Status:** Pending
 
#### BQ 11 (Type _) — _Contributor_
 
**Question:**
 
**Why this is a Type _ question:**
 
**Expected usage of the answer:**
 
**Implementation:**
 
**Status:** Pending
 
#### BQ 12 (Type _) — _Contributor_
 
**Question:**
 
**Why this is a Type _ question:**
 
**Expected usage of the answer:**
 
**Implementation:**
 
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
 
**Design decisions.** On `main`, attendance and hours are saved on the device and sent when there is a connection. The other screens need the network. The branch `feature/eventual-connectivity` moves every write to a local SQLite outbox, but it is not merged yet.
 
| ID | Title | Event Description | System Response | Possible Antipatterns | Caching and Retrieving Strategy | Stored Data Type | Responsible | Status |
|---|---|---|---|---|---|---|---|---|
| F1 | No connectivity on login or registration (SF #5) | The teacher tries to sign in or register without connection. | Network only. The app says "No pudimos abrir la sesión. Revisa tu conexión." After the first login the Firebase session stays on the device. | Redirection without connectivity check | Doesn't apply | Firebase Auth session | Samuel Charry | Implemented |
| F2 | Taking attendance offline | The teacher marks students without connection. | The marks are saved as a draft in SharedPreferences and sent on the next save with network. | Lost content | Local first | Attendance drafts per date | Samuel Charry | Implemented |
| F3 | Two devices mark the same student and day | Two phones mark the same student on the same day. | Each mark is sent with `expectedStatus`. If the backend answers 409, the server value is kept and the teacher gets a notice. | Lost content (silent overwrite) | Base value of each mark in the draft | Drafts, bases and failures (JSON) | Samuel Charry | Implemented |
| F4 | Reporting worked hours offline | The teacher saves hours without connection. | They are saved in SharedPreferences and retried every 30 s. The saved reports are shown with "Sin conexión. Mostrando los reportes guardados en este dispositivo." | Non-informative message | Cache then network | Hours reports per date and school | Samuel Charry | Implemented |
| F5 | Planning activities offline (BQ 2) | The teacher plans an activity without connection. | The Firestore SDK keeps the pending write and sends it later. | Lost content | Firestore local cache | Activity events | Samuel Charry | Implemented |
| F6 | Creating groups offline (SF #6, BQ 6) | The teacher creates a group without connection. | On `main` it needs the connection. On the branch it is queued in the outbox and the recommendation uses the last downloaded data. | Lost content | Local first (branch) | Operations queue, records | Juan Triviño | Partial (branch not merged) |
| F7 | Subject screens and progress offline (SF #4) | The teacher opens Matemáticas, Lectura or the progress cards without connection. | On `main` it needs the connection. On the branch the students come from the local records downloaded in the last session. | Non-informative message | Local records (branch) | Students and levels | Isabela Mantilla | Partial (branch not merged) |
| F8 | Evaluations, students and profile offline | The teacher evaluates, adds a student or edits the profile without connection. | On the branch each change is queued and shown in the sync panel ("Guardado en este celular", "Enviando", "Confirmado", "No enviado: el registro cambió"). | Lost content | Local first (branch) | Operations queue | Samuel Charry | Partial (branch not merged) |
| F9 | Connection returns | The phone reconnects. | On the branch `connectivity_plus` triggers a sync. Failed sends are retried with exponential backoff (up to 5 min) and jitter. | Doesn't apply | Doesn't apply | Attempts and next attempt per operation | Samuel Charry | Partial (branch not merged) |
| F10 | Admin report of most-used activities offline (BQ 5) | The admin opens the report without connection. | Pending. | Non-informative message | Pending | Pending | Isabela Mantilla | Pending |
 
**Sync triggers**
 
* Attendance is sent on save when there is network.
* Hours are retried by a 30-second `Timer.periodic`.
* On the branch, a sync starts when the connection returns, every 2 seconds while the app is open, and when the app comes back to the foreground.
**Diagrams:** Pending, one per scenario.
 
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
| SharedPreferences (key-value) | `shared_preferences` | Attendance drafts per user (`enad_attendance_v1_<uid>`) with base values and failures, the conflict notice, and hours reports (`enad_hours_v1_<uid>`) | Attendance and hours are taken in the classroom, often without connection, and must survive closing the app. | Samuel Charry | `AttendanceDraftStore`, `HoursStore` | Implemented |
| Firebase Auth session | `firebase_auth` | Signed-in session | The app opens offline after the first login. | Samuel Charry | `AuthApi` | Implemented |
| SQLite (drift) | `drift`, `drift_flutter` | `records`, `operations` (outbox with state, attempts and next attempt), `metadata`, `leases` | Every write is queued locally and every screen can read the downloaded data offline. | Samuel Charry | `OfflineDatabase`, `OfflineRuntime` | Partial (branch not merged) |
| Pending |  |  |  | Isabela Mantilla and Juan Triviño | Pending | Pending |
 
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
| Worker pool of 4 with `Future.wait` | `AttendanceSyncControl.send` | Up to 4 attendance marks are sent at the same time. | Samuel Charry | Implemented |
| Single-flight flag | `AttendanceSyncControl.tryAcquire` and `release` | Only one attendance sync runs at a time. | Samuel Charry | Implemented |
| Chained futures (write queue) | `AttendanceDraftStore._writes`, `HoursStore._operations` | Writes to SharedPreferences happen in order, so a late write never overwrites a newer one. | Samuel Charry | Implemented |
| `Future.wait` | `TeacherMetricsViewModel`, `AnalyticsService` | Independent requests are launched in parallel and awaited together. | Samuel Charry | Implemented |
| `Timer.periodic` | `HorasViewModel` | Pending hours are retried every 30 s without blocking the UI. | Samuel Charry | Implemented |
| Background isolate (drift), lease and up to 4 parallel sends | `OfflineRuntime` | SQLite runs off the UI isolate, and a lease in the database makes sure only one sync owns the queue. | Samuel Charry | Partial (branch not merged) |
| Pending |  |  | Isabela Mantilla and Juan Triviño | Pending |
 
**Diagram:** Pending.
 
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
| Stored reports as fallback | `HoursRepository`, `HoursStore` | If the request fails, the week is read from `HoursStore` and a "Sin conexión" message is shown. | The teacher can check their hours offline. | Samuel Charry | Implemented |
| Local records | `OfflineRuntime.download`, `OfflineDatabase` | The teacher's data is downloaded at most every 5 minutes into the `records` table. | Screens read the local copy and only refresh it when it is old. | Samuel Charry | Partial (branch not merged) |
| In-memory cache | Pending | Pending | Pending | Isabela Mantilla and Juan Triviño | Pending |
 
---
 
## 7. Ethics Video
 
Pending: link to the video.
 
---
 
## 8. Repositories and App Distribution
 
* [Kotlin client](https://github.com/ISIS3510-202620-Team14/front_end_kotlin)
* [Flutter client](https://github.com/ISIS3510-202620-Team14/front_end_flutter)
* [Backend (Firebase Cloud Functions)](https://github.com/ISIS3510-202620-Team14/firebase_backend)
* Kotlin APK (Firebase App Distribution): Pending
* Flutter APK (Firebase App Distribution): Pending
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
| Samuel Charry | Pending | Login, attendance, conflicts, hours, activities, offline outbox (branch) | SharedPreferences, SQLite outbox (branch) | Worker pool of 4, write queues, isolate (branch) | Hours fallback, local records (branch) |
| Isabela Mantilla | Pending | Subject screens (pending) | Pending | Pending | Pending |
| Juan Triviño | Pending | Groups (pending) | Pending | Pending | Pending |