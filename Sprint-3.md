# Sprint 3

> **Nota para el equipo (borrar antes de entregar).** Este borrador sigue el índice del ejemplo 2 (secciones 1 a 9 con la numeración de la rúbrica) y las tablas por plataforma del ejemplo 1 (a. Features, b. BQs por integrante, c. EC, d. Local storage, e. Multi-threading, f. Caching). Une lo que ya estaba en la wiki de Sprint 2.
>
> Estados: **Implemented** = ya está en `main`. **Partial** = existe, pero en una rama sin mergear o solo en una plataforma. **Pending** = falta hacerlo.
>
> El curso no permite contenido generado por IA en la entrega final. Úsenlo como guía y redacten el texto final con sus palabras.

## Sprint 3 Wiki – Index

1. [List of Implemented Features (IF)](#1-list-of-implemented-features-if)
2. [Business Questions (BQ)](#2-business-questions-bq)
3. [Eventual Connectivity](#3-eventual-connectivity)
4. [Concurrency or Multi-Threading](#4-concurrency-or-multi-threading)
5. [Local Storage](#5-local-storage)
6. [Caching](#6-caching)
7. [Ethics Video](#7-ethics-video)
8. [Repository Links](#8-repository-links)
9. [Work Distribution](#9-work-distribution)

---

## 1. List of Implemented Features (IF)

### 9.a List of implemented features, Sprint 2 and 3

Features from Sprint 2 are kept and still work in Sprint 3. Items added in this sprint are tagged **[Sprint 3]**.

| id | Feature | View | Description | Requirements met | Contributor | Status |
|---|---|---|---|---|---|---|
| F1 | Grouping sessions sync and report (BQ #2) | Teacher: Groups tab. Admin: Reportes → "Sincronización" | Each grouping session is saved on the device, uploaded in the background, and the admin sees the weekly share not synced within 24 h. | Type 1 BQ, local storage, eventual connectivity, asynchronous work | Sebastian Rodriguez | Implemented |
| F1.2 | Groups synced with the backend | Teacher: Groups tab | Groups are created on the device first, then created or deleted in the backend when there is a connection. | Local storage, eventual connectivity, external backend | Sebastian Rodriguez | Implemented |
| F2 | Weekly app opens card (BQ #6) | Teacher: Today tab, "Uso de la app esta semana" | Shows how many times the teacher opened the app this week out of a goal of two. | Type 2 BQ, local storage, eventual connectivity, asynchronous work | Santiago Quiroz | Implemented |
| F2.2 | Login and role-based access | Login screen | Email and password sign-in; the app opens the teacher or admin home depending on the role. | Authentication, security | Santiago Quiroz | Implemented |
| F3 | Activity library and library usage (BQ #4) | Flutter: Today → "Planear actividades" | Plans activities from the shared library or the teacher's own, and shows the share of each. | Type 2 BQ, external services (Firestore, Analytics), Factory Method | Samuel Charry | Implemented |
| F4 | Subject screens and classification by level | Flutter: Matemáticas and Lectura | Students grouped by level for each subject, with a grade filter. | Shared ViewModel | Isabela Mantilla | Implemented |
| F4.2 | Most-used activities (BQ #11) | Admin: "Actividades más usadas" | Ranks the activities by how many times they were planned. | Type 4 BQ, external backend | Isabela Mantilla | Implemented |
| F5 | Smart grouping recommendation (BQ #14) | Flutter: Groups → "Nuevo grupo" | Recommends automatic or manual grouping from what similar classes chose, with its confidence. | Smart feature, Type 5 BQ, external backend | Juan Triviño | Implemented |
| F6 | Classification time (BQ #9) | Teacher: Classification. Admin: Reportes → "Clasificación" | Times how long classifying takes and shows the average minutes for 25 students. | Type 3 BQ, eventual connectivity, asynchronous work | Mateo Cante | Implemented |
| SF1 | Context-aware session and hours suggestion | Teacher: Today tab, Hours | Within 150 m of a campus on a day with planned hours, suggests the campus and group, and later the worked hours. | Context-aware (GPS), local storage | Sebastian Rodriguez | Implemented |
| SF2 | Welcome email (Brevo) | Registration | The backend sends a welcome email through Brevo; the app says so only if it was really sent. | External service, security | Mateo Cante | Implemented |
| SF3 | Attendance roster import with the camera and offline OCR (Kotlin) | Teacher: Attendance → scanner | Reads a paper roster with ML Kit on the phone and lets the teacher review the rows before importing. | Sensor (camera), offline OCR | Santiago Quiroz | Implemented |
| SF4 | Subject classification progress | Teacher: Today tab | Real classification percentage per subject. | Type 2 question | Isabela Mantilla | Implemented |
| S3-1 | **[Sprint 3]** Kotlin UI aligned with the Flutter design | All Kotlin screens | Same colors, fonts (Lexend, Work Sans), components and navigation as the Flutter app. | UI/UX consistency between platforms | Santiago Quiroz | Implemented |
| S3-2 | **[Sprint 3]** Admin portal (Kotlin) | Admin: Resumen, Instituciones, Reportes | KPIs, institutions with their teachers, and the reports of BQ #2, #6, #9, #11, hours and conflicts. | External backend, caching | Santiago Quiroz | Implemented |
| S3-3 | **[Sprint 3]** Mis datos (Kotlin) | Teacher: Mis datos | Real teacher data, institutions, progress, and the attendance marks not sent yet by date. | Local storage, multi-threading | Santiago Quiroz | Implemented |
| S3-4 | **[Sprint 3]** Attendance sync with semaphores | Teacher: Attendance → Guardar | One sync at a time per device, up to 4 marks uploaded in parallel, and "first writer wins" between devices. | Multi-threading, eventual connectivity | Santiago Quiroz (Kotlin), Samuel Charry (Flutter) | Implemented |
| S3-5 | **[Sprint 3]** Attendance conflicts report (BQ S3-1) | Admin: Reportes → "Conflictos", KPI in Resumen | Weekly share of marks replaced by another device, by institution, connectivity and platform. | Type 1 BQ, external backend, caching | Santiago Quiroz | Implemented in Kotlin and backend, pending in Flutter events |
| S3-6 | **[Sprint 3]** Replaced marks panel (BQ S3-2) | Teacher: Attendance → "Marcas reemplazadas" | Lists the marks another device recorded first, with what the teacher sent and what was kept. | Type 2 BQ, local storage | Santiago Quiroz | Implemented in Kotlin, partial in Flutter (sync panel on branch) |
| S3-7 | **[Sprint 3]** In-memory LRU cache for admin reports | Admin: every report | Reports are kept 5 minutes in an LRU cache; refresh buttons skip it and logout clears it. | Caching | Sebastian Rodriguez | Implemented |
| S3-8 | **[Sprint 3]** Context-aware by institution | Teacher: Today tab | The location suggestion now works with institutions instead of buildings. | Context-aware | Sebastian Rodriguez | Implemented |
| S3-9 | **[Sprint 3]** Camera roster import (Flutter) | Flutter: Students → scanner | Imports students from a photo of the paper list. | Sensor (camera), OCR | Samuel Charry | Implemented |
| S3-10 | **[Sprint 3]** Guided task tutorial (Flutter) | Flutter: Today tab | Overlay that walks the teacher through the main tasks. | UX | Samuel Charry | Implemented |
| S3-11 | **[Sprint 3]** Offline hours with shared sync (Flutter) | Flutter: Hours | Hours are saved on the device, retried every 30 s, and saved reports are shown without connection. | Local storage, eventual connectivity | Samuel Charry | Implemented |
| S3-12 | **[Sprint 3]** Offline-first outbox and sync panel (Flutter + backend `sync`) | Flutter: Profile → sync panel | Local SQLite (drift) with an operations queue, retries with backoff, and a panel that shows each pending, sent or rejected change. | Local storage, eventual connectivity, multi-threading | Samuel Charry | Partial, branch `feature/eventual-connectivity`, not merged |

---

## 2. Business Questions (BQ)

### 3 & 9b. Business Questions

Each member implements one BQ in Sprint 3, different from the one they implemented in Sprint 2. The Sprint 2 BQs stay in the app and keep working.

#### b. Business Questions per member

| Member | Sprint 2 | Sprint 3 | Status (Sprint 3) |
|---|---|---|---|
| Sebastian Rodriguez | BQ #2 · Each week, what percentage of grouping sessions created on a device are not synced with the backend within 24 hours (or end in an error), by platform, app version and connectivity? (Type 1) | BQ S3-6 · Which students have missed 3 or more sessions in the last 2 weeks? (Type 5: 2 & 4) | Pending |
| Samuel Charry | BQ #4 · What percentage of teachers use the activity library versus creating their own activities? (Type 2) | BQ S3-4 · In the last 4 weeks, did teachers keep the suggested hours in at least 60% of the reported days, or should the suggestion be changed or removed? (Type 3) | Pending |
| Santiago Quiroz | BQ #6 · How many times has the teacher opened the app this week? (Type 2) | BQ S3-1 · Each week, what percentage of attendance marks are not applied because another device had already recorded a different value for the same student and day? (Type 1) | Implemented |
| Mateo Cante | BQ #9 · How long does it take to classify 25 students? (Type 3) | BQ S3-3 · How many students does the teacher still need to classify in each subject to complete this period? (Type 2) | Pending |
| Isabela Mantilla | BQ #11 · What is the most-used activity for kids? (Type 4) | BQ S3-5 · How many students per institution are still at the lowest reading or mathematics level after the midline evaluation? (Type 4) | Pending |
| Juan Triviño | BQ #14 · Based on a teacher's subject and class size, which grouping method is most likely to be adopted? (Type 5) | BQ S3-7 · How many attendance, hours and grouping records has the teacher not sent to the server yet, and since which date? (Type 2) | Pending |

Extra BQ already implemented: **BQ S3-2 (Type 2)**, built together with S3-1 on the same sync data (Santiago Quiroz).

#### Summary table, Sprint 3

| № | Business question | Type | Rationale | View in which it was implemented | Contributor | Status |
|---|---|---|---|---|---|---|
| S3-1 | Each week, what percentage of the attendance marks sent by a device are not applied because another device had already recorded a different value for the same student and day, by institution, connectivity at marking time and platform? | Type 1 | Measures how often the sync race condition happens in the field, so the team knows if "first writer wins" is enough or a backend lock is needed. | Admin: Reportes → "Conflictos" and a KPI in Resumen | Santiago Quiroz | Implemented in Kotlin and backend, pending in Flutter |
| S3-2 | Which of the attendance marks a teacher recorded this week were replaced by another device's earlier record, and what value was kept for each student? | Type 2 | The teacher who lost the race gets a concrete list to review instead of a generic notice. | Teacher: Attendance → "Marcas reemplazadas" | Santiago Quiroz | Implemented in Kotlin, partial in Flutter |
| S3-3 | How many students does the teacher still need to classify in each subject to complete this period? | Type 2 | Turns the classifications already made into a clear next step per subject. | Teacher: Today tab, "Te faltan N estudiantes" per subject | Mateo Cante | Pending |
| S3-4 | In the last 4 weeks, did teachers keep the suggested hours in at least 60% of the reported days, or should the suggestion be changed or removed? | Type 3 | The hours suggestion is a feature we built; if teachers rarely keep it, it must be improved or removed. | Admin: Reportes → "Horas" (suggested vs manual and reasons) | Samuel Charry | Pending |
| S3-5 | How many students per institution are still at the lowest reading or mathematics level after the midline evaluation? | Type 4 | Education departments and donors can see where tutoring is most needed; the foundation can share it to get funding. | Admin: Reportes → "Niveles" (anonymous, exportable) | Isabela Mantilla | Pending |
| S3-6 | Which students have missed 3 or more sessions in the last 2 weeks? | Type 5 (2 & 4) | Type 2: warns the teacher before a student drops out. Type 4: an anonymous count per institution for the Education department. | Teacher: alert in Attendance. Admin: count per institution | Sebastian Rodriguez | Pending |
| S3-7 | How many attendance, hours and grouping records has the teacher not sent to the server yet, and since which date? | Type 2 | Teachers work offline for days; showing what has not been sent, and since when, reminds them to sync. | Teacher: Mis datos and a reminder on Today | Juan Triviño | Partial Kotlin shows pending attendance by date; hours, groups and the reminder are missing |

#### Sprint 2 BQs (kept)

| № | Business question | Type | View | Contributor |
|---|---|---|---|---|
| BQ #2 | Each week, what percentage of grouping sessions created on a device are not synced with the backend within 24 hours (or end in an error), by platform, app version and connectivity? | Type 1 | Admin: Reportes → "Sincronización" | Sebastian Rodriguez |
| BQ #4 | What percentage of teachers use the activity library versus creating their own activities? | Type 2 | Flutter: "Planear actividades" | Samuel Charry |
| BQ #6 | How many times has the teacher opened the app this week? | Type 2 | Teacher: Today tab | Santiago Quiroz |
| BQ #9 | How long does it take to classify 25 students? | Type 3 | Admin: Reportes → "Clasificación" | Mateo Cante |
| BQ #11 | What is the most-used activity for kids? | Type 4 | Admin: "Actividades más usadas" | Isabela Mantilla |
| BQ #14 | Based on a teacher's subject and class size, which grouping method (automatic or manual) is most likely to be adopted? | Type 5 | Flutter: Groups → "Nuevo grupo" | Juan Triviño |

#### Detail of each Sprint 3 BQ

##### Question S3-1 (Type 1) · Santiago Quiroz · Implemented in Kotlin and backend

Each week, what percentage of the attendance marks sent by a device are not applied because another device had already recorded a different value for the same student and day, by institution, connectivity at marking time and platform?

**Why this is a Type 1 question:**
- It is telemetry about how the app behaves internally (a sync conflict rate).
- It is meant for the development team, not shown to the teacher.
- One phone cannot compute it: a conflict only exists when two devices write the same student and day, so every device's uploads are needed in one place.

**Expected usage of the answer:** if the rate stays under 2% a week, the current optimistic sync stays. If it goes over, or concentrates in an institution or under offline marking, the team adds a lock per student and day in the backend.

**Implementation:** each sync writes one `attendance_sync` event per institution, week and connectivity to Firestore (`events`), with `sent` and `conflicts`. The Cloud Function `attendanceConflicts` (`GET /attendanceConflicts/report?week=`) aggregates them. The admin sees it in Reportes → Conflictos.

**Pending:** Flutter does not send `attendance_sync` events yet, so the platform breakdown only shows Kotlin. Evidence screenshots for the wiki.

##### Question S3-2 (Type 2) · Santiago Quiroz · Implemented in Kotlin, partial in Flutter

Which of the attendance marks a teacher recorded this week were replaced by another device's earlier record, and what value was kept for each student?

**Why this is a Type 2 question:** it is about the signed-in teacher, the answer is shown to them inside the app, and it changes what they do next (check or fix each student).

**Expected usage of the answer:** the teacher reviews the list ("you marked absent, present was kept"), corrects the student if needed, and marks the row as reviewed.

**Implementation:** the sync keeps the last 50 replaced marks on the device (SharedPreferences). Attendance shows the "Marcas reemplazadas" panel with a "Revisada" button per row. No backend change.

**Pending:** in Flutter, the sync panel on `feature/eventual-connectivity` lists changes "No enviado: el registro cambió", but the branch is not merged.

##### Question S3-3 (Type 2) · Mateo Cante · Pending

How many students does the teacher still need to classify in each subject to complete this period?

**Why this is a Type 2 question:** it is computed for the signed-in teacher with their own students, and shown to them to guide their next task.

**Expected usage of the answer:** the Today tab shows "Te faltan N estudiantes" per subject, so the teacher finishes the period's classification.

**What exists:** SF4 already computes the classification percentage per subject. **To do:** show the missing count per subject and implement it in both apps.

##### Question S3-4 (Type 3) · Samuel Charry · Pending

In the last 4 weeks, did teachers keep the suggested hours in at least 60% of the reported days, or should the suggestion be changed or removed?

**Why this is a Type 3 question:** the answer decides whether a feature we built (the hours suggestion) is kept, changed or removed. It is not shown to the teacher.

**Expected usage of the answer:** under 60%, the suggestion is redesigned or removed; the reasons given when hours are lower than planned show what the plan misses.

**What exists:** both apps save the origin of each hours report (suggested or manual) and the reason. **To do:** a backend report with the share and the reasons, and its view in the admin portal.

##### Question S3-5 (Type 4) · Isabela Mantilla · Pending

How many students per institution are still at the lowest reading or mathematics level after the midline evaluation?

**Why this is a Type 4 question:** the answer is for third parties (Education departments, donors, allied non-profits) and helps the foundation get funding. It is anonymous.

**Expected usage of the answer:** the foundation shares the count per institution and subject to direct tutoring resources.

**To do:** a backend endpoint aggregated by institution, subject and level (no names), and an exportable admin view.

##### Question S3-6 (Type 5: 2 & 4) · Sebastian Rodriguez · Pending

Which students have missed 3 or more sessions in the last 2 weeks?

**Why this is a Type 5 question:** it mixes Type 2 (an alert shown to the teacher that guides them) and Type 4 (an anonymous count per institution shared with the Education department).

**Expected usage of the answer:** the teacher contacts the student's family before they drop out; the foundation shares the dropout risk per institution.

**What exists:** attendance is already stored per student and day in Room and in the backend. **To do:** the local query and alert in Attendance, and the count per institution in the backend.

##### Question S3-7 (Type 2) · Juan Triviño · Partial
How many attendance, hours and grouping records has the teacher not sent to the server yet, and since which date?

**Why this is a Type 2 question:** it is about one teacher in their own context, shown to them, read from the local database (works offline).

**Expected usage of the answer:** the teacher sees what is still only on the phone; if something is pending for more than 2 days, Today reminds them to connect.

**What exists:** Kotlin Mis datos shows pending attendance by date. **To do:** add hours and grouping sessions, the reminder on Today, and the Flutter version.

---

## 3. Eventual Connectivity

### 1, 6 & 9c. Eventual Connectivity

#### Design decisions

ENAd is used in rural schools with intermittent connectivity, so the teacher's daily work is **offline-first**: it is written on the device first and synced later. Only these actions strictly need a connection:
- First registration and login (Firebase Auth and the backend issue the session).
- Evaluating a student (the evaluation is saved by the backend).
- Admin reports (they aggregate data from every device; Kotlin keeps the last result 5 minutes in memory).

#### Scenarios handled

| ID | Title | Event Description | System Response | Possible Antipatterns | Caching and Retrieving Strategy | Stored Data Type | Status |
|---|---|---|---|---|---|---|---|
| EC1 | No connectivity on login or registration | The teacher tries to sign in or register without Wi-Fi or mobile data. | Network only. The request fails and the app shows that there is no connection; nothing is half-created. After the first login the Firebase session stays on the device, so the app opens offline. | #6 and #10 Redirection without connectivity check | Doesn't apply | Firebase Auth session (local) | Implemented Both |
| EC2 | Taking attendance offline | The teacher marks students present or absent without connection. | Kotlin: each mark is saved in Room as PENDING and a WorkManager job (`sync_asistencia`, network CONNECTED) uploads it when the connection returns. Flutter: the marks are saved as a draft in SharedPreferences and sent on the next save with network. | #4 Lost content | Local first, then network | Attendance rows (student, date, status, sync status) | Implemented in Kotlin, implemented in Flutter (draft) |
| EC3 | Two devices mark the same student and day | Two phones mark the same student on the same day, at least one offline. | First writer wins: before writing, the app compares the server value with the value it saw when the teacher marked. If another device changed it, the server value is kept, the teacher gets a notice, and the mark goes to "Marcas reemplazadas". Each sync logs the conflicts (BQ S3-1). | #4 Lost content (silent overwrite) | Base value per mark kept on the device | Base value and connectivity per mark, replaced marks (JSON) | Implemented in Kotlin, implemented in Flutter (`expectedStatus`) |
| EC4 | Connection drops in the middle of a sync | The upload starts and the network is lost. | Marks not confirmed stay PENDING; WorkManager retries with backoff. Only one sync runs at a time per device, so nothing is sent twice. | #4 Lost content | Doesn't apply | Sync status per row | Implemented in Kotlin, partial in Flutter (outbox on branch) |
| EC5 | Reporting worked hours offline | The teacher saves the hours of the day without connection. | Kotlin: saved in Room and uploaded by WorkManager ("Horas guardadas. Se envían en cuanto haya conexión."). Flutter: saved in SharedPreferences, retried every 30 s, and the saved reports are shown with "Sin conexión. Mostrando los reportes guardados en este dispositivo." | #3 Non-informative message, #4 Lost content | Cache then network (Flutter shows the stored week if the request fails) | Hours report (date, school, hours, origin, reason) | Implemented Both |
| EC6 | Creating or deleting groups offline | The teacher creates a group or moves students without connection. | Kotlin: the group is created in Room and the sync worker creates or deletes it in the backend later. Flutter: needs connection on `main`; queued on the outbox branch. | #4 Lost content | Local first | Groups, students per group, remote id, sync status | Implemented in Kotlin, partial in Flutter |
| EC7 | Opening the app offline (BQ #6) | The teacher opens the app without connection. | The open is saved in Room and the weekly card is a local count, so it updates offline. Opens are uploaded in batches later. | Doesn't apply | Local only for the card | App opens (week, sync status) | Implemented in Kotlin |
| EC8 | Classifying students offline | The teacher opens the evaluation without connection. | The student list and the evaluation need the backend: the app shows "No pudimos cargar los estudiantes. Revisa tu conexión." The classification timing session (BQ #9) is queued in WorkManager and sent later. | #3 Non-informative message avoided | Doesn't apply | Classification session (JSON in the work request) | Implemented in Kotlin (message + queued timing), pending offline evaluation |
| EC9 | Context-aware suggestion offline | The teacher arrives at the campus without connection. | The campuses and groups are downloaded to Room when there is a connection, and GPS works offline, so the suggestion is computed on the phone. | Doesn't apply | Local catalog, refreshed when online | Campuses with coordinates, groups with schedule, presence per day | Implemented in Kotlin |
| EC10 | Planning activities offline | The teacher plans an activity without connection. | The activity event is written with the Firestore SDK, which keeps pending writes on the device and sends them when the connection returns. | #4 Lost content | Firestore local cache | `activity_selected` events | Implemented Both (Firestore SDK) |
| EC11 | Admin reports offline | The admin opens a report without connection. | If the same report was loaded in the last 5 minutes, it is shown from the cache. Otherwise: "No se pudo cargar el reporte. Revisa tu conexión e intenta de nuevo." with a retry button. | #3 Non-informative message | Cache then network (LRU, 5 min) | Report responses in memory | Implemented in Kotlin, pending in Flutter |
| EC12 | Scanning a paper roster offline | The teacher takes a photo of the roster without connection. | ML Kit reads the text on the phone, so the scan works offline. In Kotlin the imported students are saved in Room and uploaded with the attendance sync. | Doesn't apply | Local first | Students (name, code, grade, age) | Implemented in Kotlin, partial in Flutter (import needs network on `main`) |

#### Sync triggers (Kotlin)

- **When something is saved:** each repository calls `SyncScheduler.programar`, a unique WorkManager job (`APPEND_OR_REPLACE`) that only runs with network.
- **Classification sessions:** a separate unique job per session (`KEEP`) so the same session is never sent twice.
- **When the attendance screen opens:** it downloads the week from the backend and refreshes the base values.

#### Sync triggers (Flutter)

- **Attendance:** on save, if there is network; one sync at a time (`AttendanceSyncControl.tryAcquire`).
- **Hours:** a 30-second `Timer.periodic` retries pending reports.
- **Outbox branch (not merged):** `connectivity_plus` triggers a sync when the connection returns, plus a 2-second timer and when the app comes back to the foreground.

#### Eventual Connectivity Diagrams

Pending One diagram per scenario (EC1 to EC12) still has to be added.

---

## 4. Concurrency or Multi-Threading

### 4 & 9e. Concurrency

#### e. Multi-threading / Concurrency Strategy — Kotlin

| Strategy | Where | Why |
|---|---|---|
| Coroutines in `viewModelScope` | Every ViewModel | Network and database calls run without blocking the UI and are cancelled when the screen closes. |
| `withContext(Dispatchers.IO)` | `CloudFunctionsApi` (all HTTP calls) | HTTP requests run on the IO thread pool, never on the main thread. |
| `Semaphore(1)` (one sync per device) | `ControlSincronizacion.turno`, used by `AsistenciaRepository` | If the worker and the Save button try to sync at the same time, only one runs; the other tells the teacher a sync is already running. |
| `Semaphore(4)` with `async` / `awaitAll` | `ControlSincronizacion.envios`, attendance upload | Up to 4 marks are uploaded in parallel, so a full class syncs faster without flooding the backend. |
| `async` / `awaitAll` | `MisDatosViewModel` (progress per student) | The progress of the students is loaded in parallel batches instead of one by one. |
| WorkManager `CoroutineWorker` | `SyncWorker`, `EnviarClasificacionWorker` | Uploads run in the background, survive the app being closed, and wait for network. |
| Room `Flow` | Attendance, hours, groups, opens | Queries run off the main thread and the UI updates by itself when the data changes. |
| `launch(Dispatchers.IO)` | `RegistrarAperturaEffect` | Saving an app open does not delay the first frame. |
| ML Kit / CameraX executors | Roster scanner | Text recognition runs on ML Kit's background thread. |

#### e. Multi-threading / Concurrency Strategy — Flutter

| Strategy | Where | Why |
|---|---|---|
| `Future` with `async` / `await` | All repositories and services | I/O runs on the Dart event loop without blocking the UI. |
| Worker pool of 4 with `Future.wait` | `AttendanceSyncControl.send` | Up to 4 attendance marks are sent at the same time, like the Kotlin `Semaphore(4)`. |
| Single-flight flag | `AttendanceSyncControl.tryAcquire / release` | Only one attendance sync runs at a time. |
| Chained futures (write queue) | `AttendanceDraftStore._writes`, `HoursStore._operations` | Writes to SharedPreferences happen in order, so a late write never overwrites a newer one. |
| `Future.wait` | `TeacherMetricsViewModel`, `AnalyticsService` | Independent requests are launched in parallel and awaited together. |
| `Timer.periodic` | `HorasViewModel` | Retries pending hours every 30 s without blocking the UI. |
| Background isolate (drift) and up to 4 parallel sends | `OfflineRuntime` (branch) | SQLite runs off the UI isolate; a lease in the database makes sure only one sync owns the queue. Partial, not merged |

#### Backend

`PUT /students/:id/attendance` receives `expectedStatus` and writes inside a Firestore transaction: it only writes when the stored value is still the one the device saw, and otherwise answers `409 attendance-conflict`. This keeps "first writer wins" safe when two requests arrive at the same time.

Pending Diagram or screenshot of the semaphore flow.

---

## 5. Local Storage

### 5 & 9d. Local Storage

#### d. Local Storage Strategy — Kotlin

| Mechanism | Package / API | What is stored |
|---|---|---|
| Room (relational DB) `AppDatabase` v6 | `androidx.room` | Students, attendance (with sync status), grouping sessions, app opens, campuses, group schedules, presence at a campus, day context, hours reports, grouping events. |
| Room `EnadDatabase` v2 | `androidx.room` | Groups, children, and the group–child relation (with remote id, sync status and soft delete). |
| SharedPreferences | `enad_asistencia_base`, `enad_asistencia_avisos`, `enad_asistencia_reemplazadas` | Base value and connectivity of each pending mark, the conflict notice, and the last 50 replaced marks. |
| Firebase Auth session | Firebase SDK | The signed-in session, so the app opens offline. |
| Firestore local cache | Firestore SDK | Pending `activity_selected` writes. |

**Rationale:** Room holds the records the teacher creates offline and needs to query (by week, by status, by school) with migrations between versions. SharedPreferences holds small key-value data that only the sync needs.

#### d. Local Storage Strategy — Flutter

| Mechanism | Package | What is stored |
|---|---|---|
| SharedPreferences | `shared_preferences` | Attendance drafts per user (`enad_attendance_v1_<uid>`), base values and failures, the conflict notice, and hours reports (`enad_hours_v1_<uid>`). |
| Firebase Auth session | `firebase_auth` | The signed-in session. |
| Firestore local cache | `cloud_firestore` | Pending activity events. |
| SQLite (drift) | `drift`, `drift_flutter` | `records`, `operations` (outbox with state, attempts, next attempt), `metadata`, `leases`. Partial, branch `feature/eventual-connectivity` |

**Rationale:** Pending the team writes why SharedPreferences was enough on `main` and why the outbox moves to SQLite.

---

## 6. Caching

### 7 & 9f. Caching

#### f. Caching Strategy — Kotlin

| Strategy | Where | Structure / Parameters |
|---|---|---|
| In-memory LRU cache with expiration | `CacheMemoria`, used by `ReportesRepository` | `android.util.LruCache` with 32 entries and a 5-minute TTL. Key per report and filter (for example `conflictos:<week>`). The refresh button passes `forzar = true` and skips the cache; reports of the current week can expire earlier (`vence`). Cleared on login and logout. |
| Local-first reads (Room) | Attendance, hours, groups, opens, context | Room acts as the cache of the backend data: screens read Room, and downloads update it. |

#### f. Caching Strategy — Flutter

| Strategy | Where | Structure / Parameters |
|---|---|---|
| Stored reports as fallback | `HoursRepository` | If the request fails, the week is read from `HoursStore` and a "Sin conexión" message is shown. |
| Local records (branch) | `OfflineRuntime.download` | Downloads the teacher's data at most every 5 minutes into the `records` table. Partial |
| In-memory cache | Pending | Pending: Flutter has no in-memory cache yet (for example an LRU for admin reports or the activity catalog). |

---

## 7. Ethics Video

Pending Link to the video.

---

## 8. Repository Links

- Kotlin client: https://github.com/ISIS3510-202620-Team14/front_end_kotlin
- Flutter client: https://github.com/ISIS3510-202620-Team14/front_end_flutter
- Backend (Firebase Cloud Functions): https://github.com/ISIS3510-202620-Team14/firebase_backend
- Pending Kotlin APK / release
- Pending Flutter APK / release

---

## 9. Work Distribution

| Member | Sprint 3 work | BQ Sprint 3 | Wiki sections |
|---|---|---|---|
| Santiago Quiroz | Kotlin UI aligned with Flutter, admin portal, Mis datos, attendance sync with semaphores, conflicts report and replaced marks | S3-1 (Type 1) Implemented, S3-2 (Type 2) Implemented | Pending |
| Sebastian Rodriguez | LRU cache for admin reports, context-aware by institution | S3-6 (Type 5) Pending | Pending |
| Samuel Charry | Flutter camera import, tutorial, offline hours, attendance sync with parallel sends, offline outbox (branch) | S3-4 (Type 3) Pending | Pending |
| Mateo Cante | Pending | S3-3 (Type 2) Pending | Pending |
| Isabela Mantilla | Pending | S3-5 (Type 4) Pending | Pending |
| Juan Triviño | Pending | S3-7 (Type 2) Pending | Pending |
