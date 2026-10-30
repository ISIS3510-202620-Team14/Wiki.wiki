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
| 7 | Each week, what percentage of attendance outcomes are conflicts because another device saved a different value first, by institution, connectivity and platform? | Type 1 | Helps the team find sync problems. | Admin: Reportes, "Conflictos" | Santiago Quiroz (Kotlin and backend); Samuel Charry (Flutter parity) | Sprint 3 | Implemented in both apps |
| 8 | Which attendance marks did this teacher send this week that were not applied, and what value was kept for each student? | Type 2 | Gives the teacher a clear list to review. | Attendance: Marcas reemplazadas | Santiago Quiroz (Kotlin); Samuel Charry (Flutter parity) | Sprint 3 | Implemented in both apps |
| 9 | Which tutorial have I used most on this device, and how many tutorial runs have I started and completed? | Type 2 | Shows the signed-in teacher their own use of guided tasks. | Today: Help, usage summary | Samuel Charry (Flutter); Santiago Quiroz (Kotlin parity) | Sprint 3 | Implemented in both apps |
| 10 | Do scanned pages taken with good light and a steady phone (or with the automatic torch or auto capture) give more rows and fewer OCR failures than the rest, and how many scans use auto capture? | Type 3 | Decides whether the sensor-assisted capture of the scanner is kept, simplified or removed, based on how well the OCR actually reads under each capture condition. | Teacher: scanner camera (each page records its capture conditions). Admin: Reportes, "Escaneo". | Mateo Cante | Sprint 3 | Implemented |
| 11 | Of the rows the scanner reads, what share does the teacher edit or delete in the review before importing, and which field (name, code, grade, age) is corrected the most? | Type 3 | Decides whether the scan review step is simplified, or whether the roster parser has to be improved for a specific field or filter out rows that are not students. | Teacher: "Lista escaneada" review dialog (the import records what was kept, edited or deleted). Admin: Reportes, "Revisión del escaneo". | Mateo Cante | Sprint 3 | Implemented |
| 12 | In each grade, how many formative assessments does each subject (reading and math) have, and which subject is used the least? | Type 4 | Tells the foundation and partner institutions which subject needs more content or support in each grade. | Admin: Reportes, "Evaluaciones" | Sebastian Rodriguez | Sprint 3 | Implemented in Kotlin |
| 13 | In each guided task, at which step do teachers abandon the guide most, and which optional steps do they skip most? | Type 3 | Decides which steps of each guide are simplified, rewritten or removed, and whether a whole guide is worth keeping. | Admin: Reportes, "Guías" | Santiago Quiroz (Kotlin and backend); Samuel Charry (Flutter view) | Sprint 3 | Implemented in Kotlin, Flutter view pending |
 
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
| Parallel startup on Today | `ContextoHoyViewModel`, `ContextoRepository`, `Medicion` | The catalog of schools and groups downloads in parallel with the GPS read, so Today shows its card sooner. | Sebastian Rodriguez | Implemented |
 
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

#### Strategy: byte-sized LRU cache of scanned page thumbnails

**Implemented by:** Santiago Quiroz. **Status:** Implemented, merged into main in [PR #64](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/64).

**Where.** Roster scanner (SF #3). Each scanned page shows a thumbnail of its photo in the page list and inside the camera.

**Classes where it is implemented.**

| Class | File | Role in the strategy |
|---|---|---|
| `CacheMiniaturas` (new) | `data/cache/CacheMiniaturas.kt` | The cache. An `android.util.LruCache<String, Bitmap>` sized in kilobytes with `sizeOf`, limited to 1/8 of the app memory. Has `obtener`, `guardar`, `limpiar`, `recortar` for low memory, and the Logcat line with hits and misses. |
| `LectorMiniaturas` (new) | `data/imagen/LectorMiniaturas.kt` | Loads the photo already reduced. Reads only the size first (`inJustDecodeBounds`), decodes with `inSampleSize`, scales to 200 px and rotates it with the EXIF orientation. |
| `ScanViewModel` | `screens/teacher/scan/ScanViewModel.kt` | `miniatura()` looks in the cache first. On a miss it loads the photo on `Dispatchers.IO` and saves it. Clears the cache in `limpiar()` and listens to `onTrimMemory` with a `ComponentCallbacks2`. |
| `PaginaEscaneada` | `screens/teacher/scan/ScanUiState.kt` | Each page keeps the `Uri` of its photo, which is the cache key. |
| `EscanerListaSheet` | `screens/teacher/scan/EscanerListaSheet.kt` | `MiniaturaPagina` shows the thumbnail with `produceState`, and a grey box while it loads. |
| `CameraCapture` | `screens/teacher/scan/CameraCapture.kt` | Shows the last 4 pages already taken. Every time the camera opens, these come from the cache. |
| `LectorMiniaturasTest` (new) | `app/src/test/.../data/imagen/LectorMiniaturasTest.kt` | Unit tests of how much the photo is reduced. |

**Problem.** The scanner only showed text per page ("Página 2 · leyendo"), so the teacher could not tell which photo was which or whether one came out blurry. Showing the photo is expensive. A camera photo opened at full size takes around 40 MB of memory, and opening it from disk every time the list or the camera is drawn would repeat that work again and again.

**Solution.**

1. **Load once, reduced.** The first time a page needs its thumbnail, `LectorMiniaturas` reads only the size of the photo, then decodes it skipping pixels with `inSampleSize` and scales it to 200 px on its longest side. This runs on `Dispatchers.IO`, never on the main thread.
2. **Keep it in memory.** The thumbnail goes into `CacheMiniaturas` with the photo `Uri` as key.
3. **Read from memory first.** Every later request (opening the camera again, coming back to the screen) gets the thumbnail from the cache without touching the disk.
4. **Limit in bytes, not in entries.** The limit is 1/8 of the memory Android gives the app, measured with `sizeOf = bitmap.byteCount`. When it is full, the least recently used thumbnail is dropped (LRU).
5. **No expiration.** The photo of a page never changes, so a thumbnail does not need a time to live. It only leaves the cache by LRU, when the scan ends, or when memory is low.
6. **Invalidation.** When the teacher imports or cancels, the cache is cleared because those photos are not shown again.
7. **Low memory.** If Android warns that memory is low, the cache keeps half of the thumbnails when the app is hidden, and drops all of them when the app goes to the background.

**Why this strategy.**
* `LruCache` sized in bytes is the structure Android recommends for caching bitmaps. Counting entries does not work for images, because the same number of entries can use very different amounts of memory.
* Reducing the photo before caching keeps each entry small (about 120 KB instead of about 40 MB), so many pages fit in the limit.
* It is different from the reports cache: that one stores network responses with a 5-minute TTL, and this one stores images without expiration, bounded by memory.

**Evidence.** Each lookup writes a line in Logcat (tag `CacheMiniaturas`) with the result, the hit and miss count and the memory used, for example `ACIERTO lista_1761525600000.jpg (aciertos 2, fallos 2, 240 de 24576 KB)`. With two pages already scanned, opening the camera again gives two hits.

**Diagram.**

```mermaid
flowchart LR
    A[Page needs its thumbnail] --> B{In CacheMiniaturas?}
    B -- hit --> C[Show it]
    B -- miss --> D[Dispatchers.IO: read size, decode with inSampleSize, scale to 200 px, rotate]
    D --> E[Save in the LRU cache]
    E --> C
    F[Import or cancel] --> G[Clear the cache]
    H[onTrimMemory] --> I[Keep half or clear]
```

**Tests.** `LectorMiniaturasTest` covers the sample size for landscape and portrait photos, small photos that are not reduced, and that the result never goes below the requested size.

#### Other caching in the Kotlin app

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

### Kotlin subgroup




