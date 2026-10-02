# ENAd Móvil — Team 14

Mobile app (Kotlin and Flutter clients) that helps teachers in under-resourced rural schools track the learning progress of their students. This wiki contains the Sprint 2 deliverables: business questions, analytics pipeline, architectural design, implemented features, implementation links, ethics video, milestones and contributions.

## Table of contents

* [Micro Sprints](#micro-sprints)
* [1. Business Questions](#1-business-questions)
  * [1.1 Summary table](#11-summary-table)
  * [1.2 Question types](#12-question-types)
  * [1.3 Detail of each BQ](#13-detail-of-each-bq)
* [2. Analytics Pipeline](#2-analytics-pipeline)
  * [2.1 Data Source](#21-data-source)
  * [2.2 Data Ingestion](#22-data-ingestion)
  * [2.3 Data Integration](#23-data-integration)
  * [2.4 Data Storage](#24-data-storage)
  * [2.5 Data Computation](#25-data-computation)
  * [2.6 Data Visualization](#26-data-visualization)
  * [2.7 BQs in the analytics pipeline](#27-bqs-in-the-analytics-pipeline)
* [3. Architectural Design](#3-architectural-design)
  * [3.1 Technology stack overview](#31-technology-stack-overview)
  * [3.2 Architecture](#32-architecture)
  * [3.3 Architecture design](#33-architecture-design)
  * [3.4 Design patterns and architectural tactics](#34-design-patterns-and-architectural-tactics)
* [4. Functionalities and Features](#4-functionalities-and-features)
* [5. Implementation](#5-implementation)
* [6. Ethics Video](#6-ethics-video)
* [7. Milestones](#7-milestones)
* [8. Contributions](#8-contributions)

## Micro Sprints

| Micro Sprint | Page | Dates |
| --- | --- | --- |
| MS6 | [MS6](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS6) | September 12th, 2026 |
| MS7 | [MS7](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS7) | September 19th, 2026 |

---

## 1. Business Questions

Every member implemented at least one business question (BQ), and all of them come from the list submitted in the Sprint 1 deliverable. Each BQ states its type, who implemented it, a short rationale and the view of the app where its answer can be seen.

### 1.1 Summary table

| BQ # | Business Question | Type | Rationale | View where it is implemented | Contributor |
| --- | --- | --- | --- | --- | --- |
| BQ #2 | How many grouping sessions are created by teachers each week? | Type 1 | _TODO_ | _TODO_ | Sebastian Rodriguez |
| BQ #4 | What percentage use the activity librarys vs create their own? | Type 2 | _TODO_ | _TODO_ | Samuel Charry |
| BQ #6 | How many times has the teacher opened the app this week? | Type 2 | Shows each teacher how many times they opened the app this week and reminds them to come back while they are below two opens, so a habit metric becomes feedback they see in daily use. | Today tab of the teacher home screen (weekly usage card) | Santiago Quiroz |
| BQ #9 | How long does it take to clasify 25 students? | Type 3 | _TODO_ | _TODO_ | Mateo Cante |
| BQ #11 | What is most used activity for kids? | Type 4 | _TODO_ | _TODO_ | Isabela Mantilla |
| BQ #14 | Base on a teacher's subject and class size. Which grouping method (automatic or manual) is most likely to be adopted, so the app can pre-select the recommended option and increase feature adoption? | Type 5 | _TODO_ | _TODO_ | Juan Triviño |

### 1.2 Question types

Short working summary of the types used in this wiki (replace with the course definitions if they differ):

* **Type 1:** internal telemetry (stability, performance, usage) meant for the development team.
* **Type 2:** direct user experience improvement. The answer is presented to the user inside the app, and the question can be asked for a single user in their own context.
* **Type 3:** product decisions about features (keep, improve, simplify or remove).
* **Type 4:** insights aimed at third parties.
* **Type 5:** _TODO: copy the course definition._

### 1.3 Detail of each BQ

#### BQ #2 (Type 1) — Sebastian Rodriguez

**Question:** How many grouping sessions are created by teachers each week?

**Why this is a Type 1 question:** _TODO_

**Expected usage of the answer:** _TODO_

#### BQ #4 (Type 2) — Samuel Charry

**Question:** What percentage use the activity librarys vs create their own?

**Why this is a Type 2 question:** _TODO_

**Expected usage of the answer:** _TODO_

#### BQ #6 (Type 2) — Santiago Quiroz

**Question:** How many times has the teacher opened the app this week?

**Why this is a Type 2 question:**

* It focuses on one teacher and their own use of the app.
* The answer is shown to that teacher inside the app, in the weekly usage card of the Today tab, and not only to the team.
* It relies on measurable internal data: the app opens recorded since Monday of the current week, ignoring opens that happen less than five minutes after the previous one.
* The count is read from the local database, so it is available even without connectivity.

**Expected usage of the answer:** the teacher sees how close they are to the weekly goal of two opens. While they are below it, the app reminds them to come back and keep their students' progress up to date. The team-level count (how many teachers opened the app more than once in a week) is available as an admin report and complements this question, but it is not the question itself.

#### BQ #9 (Type 3) — Mateo Cante

**Question:** How long does it take to clasify 25 students?

**Why this is a Type 3 question:** _TODO_

**Expected usage of the answer:** _TODO_

#### BQ #11 (Type 4) — Isabela Mantilla

**Question:** What is most used activity for kids?

**Why this is a Type 4 question:** _TODO_

**Expected usage of the answer:** _TODO_

#### BQ #14 (Type 5) — Juan Triviño

**Question:** Base on a teacher's subject and class size. Which grouping method (automatic or manual) is most likely to be adopted, so the app can pre-select the recommended option and increase feature adoption?

**Why this is a Type 5 question:** _TODO_

**Expected usage of the answer:** _TODO_

[↑ Back to top](#table-of-contents)

---

## 2. Analytics Pipeline

The pipeline follows the offline-first design of the app: data is written on the device first and travels to the cloud when there is connectivity. It is organized in six stages, and section 2.7 shows how each BQ goes through them.

### Analytics Pipeline Diagram

![Analytics Pipeline Diagram](#todoimagen.png)

Better visualization: [Analytics Pipeline Diagram]()

**Rationale:** the target schools have intermittent 4G and Wi-Fi, so the pipeline never depends on a live connection: every record is stored in the local SQLite database with a pending status and a sync worker uploads it later. The backend is serverless (Firebase), which avoids running our own servers, and both clients (Kotlin and Flutter) use the same endpoints, so the data of both platforms ends up in the same collections and can be compared through a platform field.

### 2.1 Data Source

Teacher interactions and domain data captured by the clients: app opens, grouping sessions, attendance records and student evaluations. Each BQ uses one or more of these sources. _TODO: adjust to the sources your BQs really use._

### 2.2 Data Ingestion

Each event is written first to the local database (Room on Kotlin, sqflite on Flutter) with a pending sync status, which acts as an outbox. Nothing is lost when the connection drops. A background sync worker (WorkManager on Kotlin) picks up the pending rows when the network is available and retries when an upload fails.

### 2.3 Data Integration

Pending rows are converted to JSON and sent over HTTPS to Cloud Functions endpoints, with the Firebase ID token of the user as bearer. The functions validate the token and the payload and map the data to Firestore documents. Each record carries an id generated on the device, so a retried upload does not create duplicates, and common fields such as platform (kotlin or flutter) and app version.

### 2.4 Data Storage

Cloud Firestore is the central store, with one collection per type of data. On the device, SQLite works as a local buffer and as the source for reads that must work offline.

### 2.5 Data Computation

Computation happens in two places. On the device, local queries answer the Type 2 questions of a single user, which have to work offline. On the backend, Cloud Functions endpoints aggregate Firestore data for team-level answers, restricted to administrators.

### 2.6 Data Visualization

Type 2 answers are shown inside the app, as cards in the screen where the teacher already works. Aggregated answers for the team are served through admin-only endpoints and shown in the admin Reports tab. _TODO: confirm which BQs have an admin view._

### 2.7 BQs in the analytics pipeline

| BQ # | Business Question | Type | Transformation / Queries | Implemented visualization | Contributor |
| --- | --- | --- | --- | --- | --- |
| BQ #2 | How many grouping sessions are created by teachers each week? | Type 1 | _TODO_ | _TODO_ | Sebastian Rodriguez |
| BQ #4 | What percentage use the activity librarys vs create their own? | Type 2 | _TODO_ | _TODO_ | Samuel Charry |
| BQ #6 | How many times has the teacher opened the app this week? | Type 2 | Each open is stored locally with the Monday date of its week and a sync status. The count of the current week is a local query. Pending opens are uploaded to the `appOpens` Cloud Function and stored in Firestore (`app_opens`). The team-level count of teachers with more than one open comes from the admin report endpoint of the same function. | Weekly usage card in the Today tab: opens out of the goal of two, plus a reminder while the teacher is below it. | Santiago Quiroz |
| BQ #9 | How long does it take to clasify 25 students? | Type 3 | _TODO_ | _TODO_ | Mateo Cante |
| BQ #11 | What is most used activity for kids? | Type 4 | _TODO_ | _TODO_ | Isabela Mantilla |
| BQ #14 | Base on a teacher's subject and class size. Which grouping method (automatic or manual) is most likely to be adopted, so the app can pre-select the recommended option and increase feature adoption? | Type 5 | _TODO_ | _TODO_ | Juan Triviño |

[↑ Back to top](#table-of-contents)

---

## 3. Architectural Design

The architecture of the system is described with several diagrams. Each diagram comes with the rationale of the decisions it shows and why they were made.

### 3.1 Technology stack overview

| Layer | Kotlin client | Flutter client |
| --- | --- | --- |
| User interface | Jetpack Compose screens | Flutter widgets |
| State and presentation logic | ViewModel with StateFlow | ViewModel with ChangeNotifier |
| Local storage | Room over SQLite | sqflite over SQLite |
| Background sync | WorkManager | workmanager |

Both clients share the same backend on Google Cloud (Firebase project `enad-movil`, region `us-central1`): Firebase Authentication (email and password), Cloud Firestore, and Cloud Functions (2nd generation, Node.js 22 with Express) exposing the REST endpoints used by the apps.

### 3.2 Architecture

#### Architecture Diagram (deployment view)

<img width="900" height="428" alt="ENAd-Movil-diagrams-VF-Deployment" src="https://github.com/user-attachments/assets/613d95a2-66e7-4f5d-95ee-48a400c4f9c5" />

Better visualization: [Deployment Diagram](https://drive.google.com/file/d/1j3whZOFTTdK0uTT1EK25mGPJInE6W2S8/view?usp=sharing)

**Rationale:** the system has two clients that share one Firebase backend. Both run the same MVVM structure and keep a local SQLite database, because the target schools have intermittent connectivity: every write lands in the device first and waits in the outbox until the sync worker can reach Cloud Functions. Authentication goes through Firebase Authentication and its ID token is sent as bearer to Cloud Functions, which validate it before touching Firestore. Using Firebase managed services keeps the operational load of the team low, and having two clients on the same endpoints avoids duplicating business logic on the server.

#### Domain Model

<img width="900" height="387" alt="ENAd-Movil-diagrams-VF-Domain model" src="https://github.com/user-attachments/assets/59a44938-2cc7-434c-bf0b-69303da2b405" />

Better visualization: [Domain Model](https://drive.google.com/file/d/1j3whZOFTTdK0uTT1EK25mGPJInE6W2S8/view?usp=sharing)

**Rationale:** a Region contains Schools, and each School has Students and Users (teachers and administrators). A User leads StudentGroups, each one for a subject (math or reading) with a target level, and a Student can belong to at most one group per subject. Evaluations (baseline, midline, endline or specific) link a Student, a User and a level taken from the math or reading level scales, and the current level of the student is derived from them. AttendanceRecord stores presence per student and day, and SessionDay stores the planned and actual hours logged by a User. Keeping groups, evaluations and attendance as separate entities lets each feature evolve without changing the others.

### 3.3 Architecture design

#### Architectural Patterns Diagram

![Architectural Patterns Diagram](images/architectural-patterns.png)

Better visualization: [Architectural Patterns Diagram]()

**Rationale:** _TODO: describe the architectural patterns and styles the team drew (for example MVVM as the client structure, offline-first with an outbox, and a serverless client-server backend) and why they fit the connectivity of rural schools._

#### Component Interaction Diagram

![Component Interaction Diagram (Kotlin)](images/component-diagram-kotlin.png)

Better visualization: [Component Interaction Diagram]()

**Rationale:** the Kotlin client is organized in four layers: View, ViewModel, Model and Firebase. Each screen has its own ViewModel that exposes a UI state, and the ViewModels reach the data through repositories using interfaces, so screens never touch Room or the network directly. The repositories read and write the local data source (Room, DAOs and the outbox), call the Cloud Functions API over HTTPS, and use the Firebase module for sign-in. The sync worker is triggered when pending data appears and uploads it when there is connectivity. Dependencies only point downward, which makes each layer replaceable and testable on its own.

_TODO: add the Flutter component diagram and its rationale._

> [!NOTE]
> **Scope:** the patterns and tactics documented in this section are implemented in the **Kotlin client** and in the shared backend. Only *MVVM* and *Offline-first with outbox* are also present in the Flutter client, and the table below shows the Flutter equivalent of each one. The diagrams use the app opens feature (BQ #6) as the example, and the class names are those of the Kotlin code.

![Design patterns and architectural tactics (Kotlin client)](images/patterns-and-tactics.png)

Better visualization: [Design patterns and architectural tactics Diagram]()

**Rationale:** the target schools have intermittent connectivity, so *Offline-first with outbox* and *Local cache and retries* guarantee that no record is lost when the network drops. *MVVM*, *Repository* and *DAO* separate screens, business logic and storage, so each layer can change or be tested on its own. The *Singleton* database avoids opening several Room instances, and the *Observer* (Flow / StateFlow) keeps the screens in sync with the local data without manual refreshes. On the backend, *Authenticate and authorize actors* protects student data by verifying the Firebase ID token and the role before any read or write. *Asynchronous I/O* keeps the UI responsive on low-end devices, and *Schema migrations* preserve teachers' data when the database changes between versions. The Flutter client shares the architectural patterns (MVVM and offline-first) but does not use the Kotlin-specific design patterns, which depend on Room, Kotlin Flow and WorkManager.

| Name | Kind | Platform | Where it appears | Flutter equivalent | Responsible |
| --- | --- | --- | --- | --- | --- |
| MVVM | Architectural pattern | Kotlin, Flutter | View → ViewModel (UI state) → repositories / model | Same structure: widgets → ViewModel with `ChangeNotifier` | Sebastian Rodriguez |
| Offline-first with outbox | Architectural pattern | Kotlin, Flutter | Local database first, sync worker uploads pending rows | sqflite outbox + `workmanager` | Santiago Quiroz |
| Repository | Design pattern | Kotlin | One repository per area of data (attendance, groupings, app opens, …) | Not applied in Flutter | Samuel Charry |
| Singleton | Design pattern | Kotlin | Single instance of the Room database | Not applied in Flutter | Mateo Cante |
| Observer | Design pattern | Kotlin | `Flow` / `StateFlow` observed by the screens | `ChangeNotifier` (same idea, different API) | Isabela Mantilla |
| DAO (Data Access Object) | Design pattern | Kotlin | Room `@Dao` interfaces (attendance, groupings, app opens, …) that hide the SQL queries from the repositories and expose results as `Flow` | Not applied in Flutter (sqflite has no DAO layer) | Juan Triviño |
| Local cache and retries | Availability tactic | Kotlin | Local database as buffer; sync worker retries failed uploads | `workmanager` retries | Santiago Quiroz |
| Authenticate and authorize actors | Security tactic | Backend (both clients) | Firebase ID token verified by Cloud Functions; role checks for admin endpoints | Same backend | Sebastian Rodriguez |
| Asynchronous I/O | Performance tactic | Kotlin | Database and network work off the main thread | Dart `async` / `await` | Mateo Cante |
| Schema migrations | Maintainability tactic | Kotlin | Room migrations keep existing data when the schema changes | sqflite `onUpgrade` | Samuel Charry |

#### MVVM — Sebastian Rodriguez

The screen only observes a UI state exposed by its ViewModel, and the ViewModel asks the repository for data, so the UI never touches storage or the network.

```mermaid
classDiagram
direction LR
class TodayScreen {
  <<Composable>>
  +TodayScreen(viewModel)
}
class TodayViewModel {
  -repository: AppOpenRepository
  +uiState: StateFlow~TodayUiState~
  +onScreenOpened()
}
class TodayUiState {
  +opensThisWeek: Int
  +weeklyGoal: Int
  +showReminder: Boolean
}
class AppOpenRepository {
  <<Model>>
}
TodayScreen --> TodayViewModel : observes uiState
TodayViewModel --> TodayUiState : exposes
TodayViewModel --> AppOpenRepository : requests data
```

#### Offline-first with outbox — Santiago Quiroz

Every event is saved first in the local database as a pending row. The sync worker uploads the pending rows when there is connectivity and the backend confirms them.

```mermaid
classDiagram
direction LR
class AppOpenRepository {
  +recordOpen()
}
class AppOpenEntity {
  <<Outbox row>>
  +id: String
  +weekStart: String
  +openedAt: Long
  +syncStatus: String
}
class AppOpenDao {
  +insert(open)
  +getPending() List~AppOpenEntity~
  +markSynced(id)
}
class SyncWorker {
  <<WorkManager>>
  +doWork() Result
}
class AppOpensApi {
  <<Cloud Functions>>
  +uploadOpens(list)
}
AppOpenRepository ..> AppOpenDao : 1. save as PENDING
SyncWorker ..> AppOpenDao : 2. read pending rows
SyncWorker ..> AppOpensApi : 3. upload over HTTPS
AppOpensApi ..> AppOpenDao : 4. mark SYNCED
AppOpenDao --> AppOpenEntity
```

#### Repository (Kotlin client) — Samuel Charry

The ViewModel depends on a repository interface. The implementation decides whether the data comes from the local database or from the remote API.

```mermaid
classDiagram
direction TB
class TodayViewModel
class AppOpenRepository {
  <<interface>>
  +observeWeeklyOpens() Flow~Int~
  +recordOpen()
}
class AppOpenRepositoryImpl {
  -dao: AppOpenDao
  -api: AppOpensApi
}
class AppOpenDao {
  <<Local data source>>
}
class AppOpensApi {
  <<Remote data source>>
}
TodayViewModel --> AppOpenRepository : depends on interface
AppOpenRepositoryImpl ..|> AppOpenRepository
AppOpenRepositoryImpl --> AppOpenDao
AppOpenRepositoryImpl --> AppOpensApi
```

#### Singleton (Kotlin client) — Mateo Cante

A single Room database instance is shared by all repositories, which avoids several open connections to the same file.

```mermaid
classDiagram
direction TB
class RoomDatabase {
  <<abstract>>
}
class AppDatabase {
  <<Singleton>>
  -INSTANCE: AppDatabase
  +getInstance(context) AppDatabase
  +appOpenDao() AppOpenDao
  +attendanceDao() AttendanceDao
  +groupingDao() GroupingDao
}
class AppOpenRepositoryImpl
class AttendanceRepositoryImpl
AppDatabase --|> RoomDatabase
AppOpenRepositoryImpl ..> AppDatabase : getInstance()
AttendanceRepositoryImpl ..> AppDatabase : getInstance()
```

#### Observer (Kotlin client) — Isabela Mantilla

The DAO emits a new value every time the table changes, the ViewModel republishes it as UI state, and the screen recomposes without any manual refresh. In Flutter the same idea is implemented with `ChangeNotifier`.

```mermaid
classDiagram
direction LR
class AppOpenDao {
  <<Subject>>
  +observeOpensSince(weekStart) Flow~Int~
}
class TodayViewModel {
  <<Observer>>
  +uiState: StateFlow~TodayUiState~
}
class TodayScreen {
  <<Observer>>
  +collectAsState()
}
AppOpenDao ..> TodayViewModel : emits on every change
TodayViewModel ..> TodayScreen : emits new UI state, recomposes
```

#### DAO (Kotlin client) — Juan Triviño

Each DAO is an interface with annotated methods. Room generates the SQL code, so the repositories call plain methods and never write queries.

```mermaid
classDiagram
direction LR
class AppOpenRepositoryImpl
class AppOpenDao {
  <<Dao interface>>
  +insert(open: AppOpenEntity)
  +observeOpensSince(weekStart: String) Flow~Int~
  +getPending() List~AppOpenEntity~
  +markSynced(id: String)
}
class AppOpenEntity {
  <<Entity>>
  +id: String
  +weekStart: String
  +openedAt: Long
  +syncStatus: String
}
class AppDatabase {
  <<Singleton>>
}
AppOpenRepositoryImpl --> AppOpenDao : calls methods, no SQL
AppOpenDao ..> AppOpenEntity : reads and writes
AppDatabase --> AppOpenDao : provides
```

#### Architectural tactics

**Local cache and retries (availability, Kotlin client).** The local database buffers every write, and the sync worker retries failed uploads until the backend confirms them.

**Authenticate and authorize actors (security, backend).** Each request carries the Firebase ID token. The Cloud Function checks the token and then the role before touching Firestore. It applies to both clients because they share the backend.

```mermaid
classDiagram
direction LR
class ClientRequest {
  +Authorization: Bearer idToken
}
class VerifyToken {
  <<Middleware>>
  +verifyIdToken()
}
class RequireAdmin {
  <<Middleware>>
  +checkRole()
}
class Handler {
  <<Cloud Function>>
}
class Firestore {
  <<External service>>
}
ClientRequest --> VerifyToken
VerifyToken --> RequireAdmin : valid token
RequireAdmin --> Handler : admin role (admin endpoints)
Handler --> Firestore
```

**Asynchronous I/O (performance, Kotlin client).** Database and network calls run in coroutines on the IO dispatcher, so the main thread only draws the UI.

**Schema migrations (maintainability, Kotlin client).** Each schema change ships with a Room `Migration`, so existing teacher data survives app updates.

```mermaid
classDiagram
direction LR
class AppDatabase {
  <<Singleton>>
  +version: Int
}
class Migration_1_2 {
  <<Migration>>
  +migrate(db)
}
class SchemaV1 {
  <<Old schema>>
}
class SchemaV2 {
  <<New schema>>
}
SchemaV1 --> Migration_1_2 : existing data
Migration_1_2 --> SchemaV2 : data preserved
AppDatabase ..> Migration_1_2 : addMigrations()
```

_TODO: keep only the patterns and tactics the team really implemented, and assign each one to a member._


The screen only observes a UI state exposed by its ViewModel, and the ViewModel asks the repository for data, so the UI never touches storage or the network.

#### Architectural tactics

**Local cache and retries (availability).** The local database buffers every write, and the sync worker retries failed uploads until the backend confirms them.

**Authenticate and authorize actors (security).** Each request carries the Firebase ID token. The Cloud Function checks the token and then the role before touching Firestore.


[↑ Back to top](#table-of-contents)

---

## 4. Functionalities and Features

### Features and associated functionalities

| Feature # | Feature | Functionality # | Functionality | View | Requirement(s) met | Rationale | Contributor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F #1 | | F1.1 | | | | | |
| F #1 | | F1.2 | | | | | |
| F #2 | | F2.1 | | | | | |
| F #2 | | F2.2 | | | | | |
| F #3 | | F3.1 | | | | | |
| F #4 | | F4.1 | | | | | |
| F #5 | | F5.1 | | | | | |
| F #5 | | F5.2 | | | | | |
| F #6 | | F6.1 | | | | | |

### Special Features and associated functionalities

| Feature # | Special Feature | Functionality # | Functionality | View | Requirement(s) met | Rationale | Contributor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SF #1 | | SF1.1 | | | | | |
| SF #1 | | SF1.2 | | | | | |
| SF #2 | | SF2.1 | | | | | |
| SF #3 | | SF3.1 | | | | | |
| SF #4 | | SF4.1 | | | | | |
| SF #5 | | SF5.1 | | | | | |
| SF #6 | | SF6.1 | | | | | |

"View" is the screen where the feature can be found. "Requirement(s) met" lists what the functionality satisfies (uses a sensor, uses an external service, answers a Type 2 question, is context-aware, is a smart feature, or handles authentication).

[↑ Back to top](#table-of-contents)

---

## 5. Implementation

### 5.1 Repositories

* [Kotlin client repository]()
* [Flutter client repository]()
* [Backend repository (Firebase Cloud Functions)]()

### 5.2 BQs Implementation

#### Business Question Implementation in the backend

* [BQ #2 · Type 1 — Sebastian Rodriguez]()
* [BQ #6 · Type 2 — Santiago Quiroz]()
* [BQ #4 · Type 2 — Samuel Charry]()
* [BQ #11 · Type 4 — Isabela Mantilla]()
* [BQ #14 · Type 5 — Juan Triviño]()
* [BQ #9 · Type 3 — Mateo Cante]()

### 5.3 Analytics pipeline Implementation

* [Analytics pipeline · BQ #2 · Type 1 — Sebastian Rodriguez]()
* [Analytics pipeline · BQ #6 · Type 2 — Santiago Quiroz]()
* [Analytics pipeline · BQ #4 · Type 2 — Samuel Charry]()
* [Analytics pipeline · BQ #11 · Type 4 — Isabela Mantilla]()
* [Analytics pipeline · BQ #14 · Type 5 — Juan Triviño]()
* [Analytics pipeline · BQ #9 · Type 3 — Mateo Cante]()

### 5.4 Proposed Architecture Implementation

#### Architecture Pattern Implementation

* [Architecture Pattern — Sebastian Rodriguez]()
* [Architecture Pattern — Santiago Quiroz]()
* [Architecture Pattern — Samuel Charry]()
* [Architecture Pattern — Isabela Mantilla]()
* [Architecture Pattern — Juan Triviño]()
* [Architecture Pattern — Mateo Cante]()

#### Design Pattern Implementation

* [Design Pattern — Sebastian Rodriguez]()
* [Design Pattern — Santiago Quiroz]()
* [Design Pattern — Samuel Charry]()
* [Design Pattern — Isabela Mantilla]()
* [Design Pattern — Juan Triviño]()
* [Design Pattern — Mateo Cante]()

### 5.5 Features and functionalities Implementation

#### Features Implementation

* **Features Sebastian Rodriguez**
  * [Feature 1 — Sebastian Rodriguez]()
  * [Feature 2 — Sebastian Rodriguez]()
* **Features Santiago Quiroz**
  * [Feature 1 — Santiago Quiroz]()
  * [Feature 2 — Santiago Quiroz]()
* **Features Samuel Charry**
  * [Feature 1 — Samuel Charry]()
  * [Feature 2 — Samuel Charry]()
* **Features Isabela Mantilla**
  * [Feature 1 — Isabela Mantilla]()
  * [Feature 2 — Isabela Mantilla]()
* **Features Juan Triviño**
  * [Feature 1 — Juan Triviño]()
  * [Feature 2 — Juan Triviño]()
* **Features Mateo Cante**
  * [Feature 1 — Mateo Cante]()
  * [Feature 2 — Mateo Cante]()

### 5.6 Special Features Implementation

* [Special Feature — Sebastian Rodriguez]()
* [Special Feature — Santiago Quiroz]()
* [Special Feature — Samuel Charry]()
* [Special Feature — Isabela Mantilla]()
* [Special Feature — Juan Triviño]()
* [Special Feature — Mateo Cante]()

[↑ Back to top](#table-of-contents)

---

## 6. Ethics Video

#### [Ethics Video]()

---

## 7. Milestones

* [Projects Kanban Boards](https://github.com/orgs/ISIS3510-202620-Team14/projects)
* [Wiki Milestones](https://github.com/ISIS3510-202620-Team14/Wiki/milestones)
* [Wiki Issues](https://github.com/ISIS3510-202620-Team14/Wiki/issues)

---

## 8. Contributions

### Sebastian Rodriguez
* **MS6**:
* **MS7**:
* **Sprint 2**:

### Isabela Mantilla
* **MS6**: Navigation Patterns and Wiki organization
* **MS7**:
* **Sprint 2**:

### Juan Triviño
* **MS6**:
* **MS7**:
* **Sprint 2**:

### Samuel Charry
* **MS6**:
* **MS7**:
* **Sprint 2**:

### Santiago Quiroz
* **MS6**:
* **MS7**:
* **Sprint 2**:

### Mateo Cante
* **MS6**:
* **MS7**:
* **Sprint 2**:

[↑ Back to top](#table-of-contents)