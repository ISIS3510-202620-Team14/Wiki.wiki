# ENAd Móvil — Sprint 4
 
**Contents**
 
- [Team](#team)
- [1. Value proposition](#1-value-proposition)
- [2. Features by sprint](#2-features-by-sprint)
  - [2.1 Sprint 4 (new)](#21-sprint-4-new)
  - [2.2 Sprint 3](#22-sprint-3)
  - [2.3 Sprint 2](#23-sprint-2)
  - [2.4 Changes after the Sprint 3 oral exam](#24-changes-after-the-sprint-3-oral-exam)
- [3. Business questions](#3-business-questions)
- [4. New Things](#4-new-things)
  - [4.1 New business question per teammate](#41-new-business-question-per-teammate)
  - [4.2 New view](#42-new-view)
  - [4.3 a) New feature per teammate in your app](#43-a-new-feature-per-teammate-in-your-app)
  - [4.4 b) Multi-threading/concurrency](#44-b-multi-threadingconcurrency)
  - [4.5 c) Local storage](#45-c-local-storage)
  - [4.6 d) Caching](#46-d-caching)
  - [4.7 e) Eventual connectivity strategy FOR EVERY FEATURE](#47-e-eventual-connectivity-strategy-for-every-feature)
- [5. Micro-optimizations and profiling](#5-micro-optimizations-and-profiling)
  - [5.1 Kotlin](#51-kotlin)
  - [5.2 Flutter](#52-flutter)
- [6. Ethics video](#6-ethics-video)
- [7. Additional links](#7-additional-links)
---
 
# Team
 
| Kotlin team | Flutter team |
|:---:|:---:|
| Santiago Quiroz [SantiagoKiki](https://github.com/SantiagoKiki) | Samuel Charry [SamuelCharry](https://github.com/SamuelCharry) |
| Sebastián Rodríguez [SebasRodriT](https://github.com/SebasRodriT) | Juan Triviño [Juanesillo](https://github.com/Juanesillo) |
| Mateo Cante [mateo-1046](https://github.com/mateo-1046) | Isabela Mantilla [imantilla20](https://github.com/imantilla20) |
 
---
 
# 1. Value proposition
 
<p align="center"><img width="800" alt="value-proposition" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/value-proposition.png" /></p>
We think the app delivers most of what we promised. Teachers can work without internet: attendance, hours, assessments and groups are saved on the phone and sync later, and the scanner reads paper class lists offline. Each student has one code, and the import checks for duplicates. Math and reading have their own assessments, levels and groups, and a student's history stays when they change group.
 
The BQs help us check it: BQ 7 (time to classify 25 students), BQ 14 (teachers about to stop using the app), BQ 15 (where attendance is dropping) and BQ 16 (where the app crashes).
 
The app is funded by donations from foundations, companies and public programs (Sprint 1). They want results they can see, and the admin reports are what the foundation shows them.
 
Compared to our first idea, the core didn't change. The admin side grew more than we planned, and we added the scanner because typing class lists took too long. What's still hard is what the proposal already marked as hard: we only reach teachers through the foundation, and areas without signal have to wait for the phone to sync.
 
---
 
# 2. Features by sprint
 
This is the full list of what the app delivers and the sprint where each feature first came in. The PRs and the contributions of each teammate for F01 to F29 are in [Sprint 3, section 2](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/Sprint-3#2-features).
 
## 2.1 Sprint 4 (new)
 
| ID | Feature | Kotlin | Flutter |
|:---:|---|---|---|
| F30 | **Attendance map (BQ 15):** attendance of every institution for each day of the week and the one that dropped the most | Santiago Quiroz | Samuel Charry [#100](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/100) |
| F31 | **Crash report (BQ 16):** crash-free sessions, crashes per week and where they happen | Santiago Quiroz | Samuel Charry [#102](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/102) |
| F32 | **Levels by institution (BQ 17):** how many students are at each level, per institution | Mateo Cante | Isabela Mantilla [#94](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/94) |
| F33 | **Teachers at risk (BQ 14):** teachers whose weekly opens dropped | Sebastián Rodríguez | Juan Triviño [#70](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/70) |
| F34 | **Hours CSV:** the hours report saved as a CSV, with a preview before sharing it | Sebastián Rodríguez |  |
 
## 2.2 Sprint 3
 
| ID | Feature |
|:---:|---|
| F01 | Student management and profiles |
| F02 | Session attendance |
| F03 | Planned and worked hours |
| F07 | Rule-based automatic grouping |
| F09 | Teacher profile |
| F10 | Submission history, pending work and retries |
| F11 | Guided teacher tasks |
| F14 | Scan quality and correction reports |
| F16 | Tutorial abandonment and skipped steps |
| F17 | Multi-page camera/OCR import |
| F18 | Light/motion assisted capture |
| F19 | Personal tutorial summary |
| F20 | Replaced attendance marks |
| F22 | Subject classification progress |
| F23 | Days since last assessment |
| F24 | Session suggestion (context-aware) |
| F25 | Suggested hours (context-aware) |
| F26 | Next task on Today (context-aware) |
| F29 | Brevo welcome email |
 
## 2.3 Sprint 2
 
| ID | Feature |
|:---:|---|
| F04 | Reading and mathematics assessments |
| F05 | Classification by level |
| F06 | Groups and members |
| F08 | ENAd activity catalog and planning |
| F12 | Grouping sync report |
| F13 | Classification-time report |
| F15 | Most-used activities and assessments by grade/subject |
| F21 | Weekly opens |
| F27 | Grouping-method recommendation |
| F28 | Registration and login |
 
## 2.4 Changes after the Sprint 3 oral exam
 
### 2.4.1 Samuel Charry (Flutter) [#101](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/101)
 
**Thumbnails stay when you close the scanner.**
 
**A different multi-threading strategy.**
 
With developer mode on, the sheet shows how many pages the worker has read and the thumbnail cache hits and misses.
 
### 2.4.2 Juan Triviño (Flutter) [#71](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/71) [#72](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/72)
 
**Screens that showed nothing or the wrong thing.** The feedback was about states that were not clear. The opens card showed 0/2 before reading the phone, "Cambiar" in the day context card could leave an empty list with no way out, the new group dialog showed its errors under the name field and Actividades said there were no plans while it was still loading. Each one now has a loading state, a way out and a message for each case.
 
**Admin reports without internet.** Uso semanal and Sincronización only said "No pudimos cargar el reporte". They now show the last saved copy with "No se pudo actualizar · datos guardados el …" and reload by themselves when the connection comes back.
 
### 2.4.3 Isabela Mantilla Mora (Flutter) [#88](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/88) [#89](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/89) [#95](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/95) [#91](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/91)
 
**Local storage that is easy to see.** The feedback was that the local storage of my admin reports was not evident. Now the last answer of each report (Clasificación, Escaneo, Revisión, Actividades and Evaluaciones) is saved as a JSON file in the app's private folder, one file per account and report (`<app support>/respuestas/<uid>_<report>.json`). It is written to a `.tmp` file first and then renamed, so it is never left half written.
 
**Reports without internet.** Before, they only showed an error. Now they ask the network first and, if there is no internet or the request fails, they show the saved file with "Sin conexión. Datos guardados …". Without a saved file the message says why and offers "Reintentar", and when the connection comes back a SnackBar says "Volvió la conexión. Actualizando el reporte…" and the report reloads by itself.
 
**Multi-threading with Futures.** Saving the file no longer makes the screen wait: it runs with `then` / `catchError`. When the admin portal opens, the five reports are downloaded one after another in a chain of Futures, so they are ready without internet, and a SnackBar says how many were saved.
 
**A cache built like an ArrayMap.** `ProgressCache` was a second LRU like the team's `MemoryCache`. Now it keeps each student's progress for 2 minutes in a sorted array of hashes plus an array of keys and values, searched with binary search (64 entries at most, the oldest one leaves first).
 
Issues [#75](https://github.com/ISIS3510-202620-Team14/front_end_flutter/issues/75) [#76](https://github.com/ISIS3510-202620-Team14/front_end_flutter/issues/76) [#77](https://github.com/ISIS3510-202620-Team14/front_end_flutter/issues/77) [#78](https://github.com/ISIS3510-202620-Team14/front_end_flutter/issues/78)
 
---
 
# 3. Business questions
 
| BQ | Type | Question / purpose | Kotlin contributor | Flutter contributor |
|:---:|:---:|---|---|---|
| 1 | T1 | What percentage of grouping sessions takes more than 24 hours to sync or ends in error? · Find delivery failures. | Sebastián Rodríguez | Juan Triviño |
| 2 | T1 | What percentage of attendance marks conflicts between devices, by institution, connectivity and platform? · Find competing attendance writes. | Santiago Quiroz | Samuel Charry |
| 3 | T2 | How many times has this teacher opened the app this week? · Show personal usage. | Santiago Quiroz | Juan Triviño |
| 4 | T2 | Which of this teacher's attendance marks were not applied, and what value was kept for each student? · Review rejected marks. | Santiago Quiroz | Samuel Charry |
| 5 | T2 | How many days have passed since each student's last assessment in each subject? · Find students who need reassessment. | Sebastián Rodríguez |  |
| 6 | T2 | How many students has the teacher assessed in each subject? · Show assessment coverage. | Mateo Cante · Earlier code: Santiago Quiroz | Isabela Mantilla |
| 7 | T3 | How long does a teacher take to classify 25 students? · Simplify classification. | Mateo Cante | Isabela Mantilla |
| 8 | T3 | Do well-lit, steady photos recognize more rows and fail less? How many use auto capture? · Evaluate capture assistance. | Mateo Cante | Isabela Mantilla |
| 9 | T3 | What share of scanned rows does the teacher edit or delete, and which field is corrected most? · Improve OCR and review. | Mateo Cante | Isabela Mantilla |
| 10 | T3 | At which tutorial steps do teachers leave most, and which optional steps do they skip? · Improve tutorial steps. | Santiago Quiroz | Samuel Charry |
| 11 | T4 | Which activity is used most? · Prioritize activity content. | Mateo Cante · Admin integration: Santiago Quiroz | Isabela Mantilla |
| 12 | T4 | For each grade, how many assessments does each subject have, and which is used least? · Support underused subjects. | Sebastián Rodríguez | Isabela Mantilla |
| 13 | T5 | Given the subject and class size, which grouping method is the teacher most likely to choose? · Suggest a grouping method. | Sebastián Rodríguez | Juan Triviño |
| 14 | T5 | Which teachers may stop using the app soon, based on declining weekly opens, so the app can encourage them to return? · Offer a return-to-task reminder. | Sebastián Rodríguez | Juan Triviño |
 
---
 
# 4. New Things
 
## 4.1 New business question per teammate
 
| BQ | Type | Question / purpose | Kotlin contributor | Flutter contributor |
|:---:|:---:|---|---|---|
| 15 | T2 | What attendance percentage did each institution have each day this week, and which one dropped the most compared to last week? · Show the admin at a glance where attendance is falling. | Santiago Quiroz | Samuel Charry |
| 16 | T1 | Each week, what percentage of app sessions end in a crash, and in which screen, app version, Android version and phone model do the crashes concentrate? · Find where the app fails so the team can fix it first. | Santiago Quiroz | Samuel Charry |
| 17 | T4 | For each institution, what percentage of assessed students is still at the Beginner level in Reading and Math, and which institution needs the most support? · Show the foundation where to send support. | Mateo Cante | Isabela Mantilla |
 
### 4.1.1 BQ 16 (Santiago Quiroz, Kotlin)
 
**How it is answered:** every time the app opens it records an `app_session` event in Firestore. If the app closes because of an error, `RegistroFallos` saves the crash in a file on the phone, and on the next start it uploads it as an `app_crash` event with the screen, app version, Android version and phone model. Saving it first on the phone means no crash is lost, even if there was no internet when the app failed.
 
The backend module `crashes` (`GET /crashes/report`) groups the last 8 weeks and returns the crash rate per week and per screen, version, model and Android version.
 
**Where to see it:** admin portal > Reportes > Fallos. It shows the percentage of crash-free sessions, the number of crashes, a line with the crash rate per week and bars per screen, version, model and Android version.
 
### 4.1.2 BQ 16 (Samuel Charry, Flutter) [#102](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/102)
 
I did the same as Santiago so both apps send the same data. Every time the app opens it saves an `app_session` event, and when there's an error nobody catches it saves an `app_crash` with the screen, app version, phone model and system version. Both go to the same `events` collection as Kotlin, so the backend report counts both apps together.
 
A few things work a bit differently in Flutter:
- An error in Flutter doesn't always close the app, so I count any error that nobody catches as a crash (layout overflow warnings don't count). Only the first one in each session counts, since the report counts sessions.
- Flutter doesn't name its screens the way Kotlin's navigation does, so the screen comes from the file where the error happened (for example `attendance_map_view`).
- On iPhone the system version is sent as "iOS 26.5".
The crash is written to a file first and uploaded when someone is signed in, so it isn't lost if there's no internet. You can see it in Reportes > Fallos, with the same view as in Kotlin.
 
### 4.1.3 BQ 17 (Mateo Cante, Kotlin)
 
**How it is answered:** the app downloads the students of every institution from the backend (`GET /students?schoolId=`), counts how many students are at each ENAd level in Reading and Math, by grade, and keeps those counts in SQLite on the phone. From the counts it calculates the share of assessed students still at Beginner in each institution, and sorts the institutions so the one that needs the most support comes first. It is a type 4 question because its answer is for the ENAd foundation, which decides where to send support, not for the teacher who uses the app.
 
**Where to see it:** admin portal > Reportes > Niveles, or the "Niveles por institución" card in Resumen.
 
**Code:** local storage [#120](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/120) · multi-threading [#124](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/124) · caching [#128](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/128) · view and eventual connectivity [#132](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/132)
 
### 4.1.4 BQ 17 (Isabela Mantilla Mora, Flutter) [#94](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/94)
 
I answered the same question as Mateo with the same data, so both apps show the same result. The app downloads the students of every institution (`GET /students?schoolId=`), counts how many are at each ENAd level in Reading and Math, by grade, and keeps the counts in SQLite on the phone. From them it calculates the share of assessed students still at Beginner and sorts the institutions so the one that needs the most support comes first.
 
A few things work differently in Flutter:
 
- The counting runs in another isolate with `Isolate.run` (Kotlin uses `Dispatchers.Default`).
- The database is Drift (SQLite) instead of Room, and the answers of the backend are cached with `flutter_cache_manager`.
- The view opens from the "Niveles por institución" card in Resumen (in Kotlin it is also in Reportes > Niveles).
**Where to see it:** admin portal > Resumen > "Niveles por institución".
 
**Code:** local storage [#90](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/90) · multi-threading [#92](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/92) · caching [#93](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/93) · view and eventual connectivity [#94](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/94) · fixes [#97](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/97)
 
## 4.2 New view
 
### 4.2.1 Samuel Charry (Flutter)
 
<p align="center"><img width="300" alt="Screenshot 2026-11-17 at 9 41 09 AM" src="https://github.com/user-attachments/assets/5e79f7ea-f55a-493e-a91c-e6fd17f18e21" /></p>
**Attendance map (BQ 15).** You open it from the "Asistencia de la semana" card in the admin Resumen. It's a color grid with each school's attendance for every day of this week (green ≥85%, amber 70–85%, red <70%), with the lowest schools at the top, and it tells you which school dropped the most compared to last week. You can also save the map as a text report, open it later without internet, share it or delete it.
 
### 4.2.2 Sebastián Rodríguez (Kotlin)
 
<p align="center"><img width="300" alt="vista-previa-tabla" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/sebastian-vista-previa-tabla.png" /> <img width="300" alt="vista-previa-texto" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/sebastian-vista-previa-texto.png" /></p>
**Hours CSV preview.** In Reportes > Horas, "Exportar" now opens a full-screen preview before sharing. It reads the exported file on an IO thread, so it shows exactly what will be shared: the file name, where it was saved, how many weeks and columns it has, a **Tabla** tab and a **Texto** tab with the raw CSV. "Compartir" opens the share sheet and "Cerrar" goes back.
 
### 4.2.3 Mateo Cante (Kotlin)
 
<p align="center"><img width="300" alt="mateo-niveles-vista" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/mateo-niveles-vista.png" /></p>
**Levels by institution (BQ 17).** You open it from Reportes > Niveles or from the "Niveles por institución" card in the admin Resumen. At the top it shows what percentage of the assessed students is still at Beginner and which institution needs the most support. Below, each institution has a bar with its 6 levels and its Beginner share, in red when it is 50% or more. You can filter by subject (Lectura or Matemáticas) and grade (Todos, 3°, 4°, 5°), and the last filter is kept after closing the app. [#132](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/132) · Issues [#129](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/129) [#131](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/131)
 
### 4.2.4 Juan Triviño (Flutter)
 
<p align="center"><img width="300" alt="Teachers at risk" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/juan-en-riesgo-conectado.jpg" /></p>
**Teachers at risk (BQ 14).** You open it from Reportes > En riesgo in the admin portal. It lists the teachers who opened the app half as much or less last week than in the three weeks before, with how many times they opened it and how many times they usually do, with the biggest drop first. It tells the admin which teachers to contact before they stop using the app. [#70](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/70)
 
### 4.2.5 Isabela Mantilla Mora (Flutter)
 
<p align="center"><img width="300" alt="isabela-niveles-en-linea" src="https://github.com/user-attachments/assets/535e905d-f515-4ef7-807b-4a259eb83ecd" /></p>
**Levels by institution (BQ 17).** You open it from the "Niveles por institución" card in the admin Resumen. At the top it shows the percentage of assessed students still at Beginner, the institution that needs the most support, a bar with the 6 levels of all the institutions together and how many students are in each level. Below, under "Instituciones", each institution has its position (the first one in red), a bar with its 6 levels and its Beginner share, in red when it is 50% or more. You can filter by subject (Lectura or Matemáticas) and grade (Todos, 3°, 4°, 5°), and the last filter is kept for each admin. [#94](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/94) · [#97](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/97) · Issue [#84](https://github.com/ISIS3510-202620-Team14/front_end_flutter/issues/84)
 
## 4.3 a) New feature per teammate in your app
 
| FT | Purpose | Kotlin contributor | Flutter contributor |
|:---:|---|---|---|
| 1 | **Attendance map:** a new admin view, opened from the "Asistencia de la semana" card in Resumen. It shows, in a color grid, the attendance percentage of every institution for each day of the current week: green ≥85%, amber 70–85%, red <70%. It shows the lowest-attendance schools first. | Santiago Quiroz | Samuel Charry |
| 2 | **Crash report:** a new admin report (Reportes > Fallos) that answers BQ 16. It shows the crash-free sessions, the crashes per week and where they concentrate. | Santiago Quiroz | Samuel Charry |
| 3 | **Levels by institution:** a new admin view (Reportes > Niveles and a card in Resumen) that answers BQ 17. It shows the % of assessed students still at Beginner, the institution that needs the most support and a bar with the 6 levels per institution, filtered by subject and grade. It works offline. | Mateo Cante | Isabela Mantilla |
| 4 | **Teachers at risk:** a new admin view (Reportes > En riesgo) that answers BQ 14. It lists the teachers whose opens last week were half or less of their usual weekly opens, with the biggest drop first. It works offline with the last saved list. | Sebastián Rodríguez | Juan Triviño |
 
## 4.4 b) Multi-threading/concurrency
 
### 4.4.1 Santiago Quiroz (Kotlin)
 
**Flow pipeline in the attendance map.** Before, the app downloaded every school, waited for all of them and only then built the table. Now the download and the table run at the same time in two stages:
 
1. **Producer:** one coroutine per school inside a `channelFlow`, on network threads (`flowOn(Dispatchers.IO)`). As soon as a school has all its days, it is sent.
2. **Buffer:** `buffer(Channel.UNLIMITED)` connects both stages, so the producer never waits for the consumer.
3. **Consumer:** on calculation threads (`withContext(Dispatchers.Default)`), it takes each school, recalculates the percentages and publishes the partial table in a `MutableStateFlow`.
The screen fills school by school and shows "Cargando 2 de 3 instituciones…". Logcat (tag `MapaAsistencia`) shows producer and consumer on different threads:
 
```
Pipeline: Demostración Samuel (1 de 3) a los 1711 ms, productor DefaultDispatcher-worker-8, consumidor DefaultDispatcher-worker-1
Pipeline: rogelio (2 de 3) a los 1840 ms, productor DefaultDispatcher-worker-5, consumidor DefaultDispatcher-worker-21
Pipeline: I.E.R. La Esperanza (3 de 3) a los 1979 ms, productor DefaultDispatcher-worker-4, consumidor DefaultDispatcher-worker-13
Tiempos: primera institución en pantalla a los 1711 ms, mapa completo a los 1986 ms (3 instituciones)
```
 
| | Before | After |
|:---|:---:|:---:|
| First school on screen | same time as the full map | 125 to 275 ms before the full map |
 
### 4.4.2 Sebastián Rodríguez (Kotlin)
 
**Fire-and-forget with `launch`.** The lists that keep an offline copy (institutions, students and the evaluations BQ) used to write the JSON file before returning the data, so the screen waited for a disk write it did not need. Now the copy is written with `launch` in an app-level scope, on one IO thread, and the screen gets the data right away:
 
```kotlin
private val ESCRITURA = Dispatchers.IO.limitedParallelism(1)
private val ESCRITOR = CoroutineScope(
    SupervisorJob() + ESCRITURA +
        CoroutineExceptionHandler { _, e -> Log.w("ArchivoRespuestas", "No se pudo guardar la copia", e) }
)
 
fun guardarEnSegundoPlano(uid: String, nombre: String, json: String) {
    ESCRITOR.launch { escribir(uid, nombre, json) }
}
```
 
- **Why here:** the copy is only needed the next time there is no internet, so nobody has to wait for it.
- `viewModelScope` is not used because it would cancel the write when the teacher leaves the screen. One thread keeps the writes in order, so "Cerrar sesión" (`borrarTodo`) runs after any pending write and never leaves a file behind.
- A failed write is only logged; the screen already has its data.
### 4.4.3 Mateo Cante (Kotlin)
 
**Count each institution on `Dispatchers.Default`** [#124](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/124) · Issues [#121](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/121) [#122](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/122) [#123](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/123)
 
Counting the levels means decoding the JSON of hundreds of students for every institution, which is CPU work. On the main thread the screen would freeze while the admin waits, so each institution is counted with `withContext(Dispatchers.Default)`, the thread pool for CPU work, and the UI keeps drawing and showing the progress. The function only receives the JSON text and returns a new `IntArray`, so it does not share state with other threads. It is the Kotlin version of `Isolate.run` in Flutter.
 
`app/src/main/java/com/enad/enadmovil/data/niveles/ContarNiveles.kt`
```kotlin
suspend fun contarEnSegundoPlano(
    estudiantesJson: String,
    dispatcher: CoroutineDispatcher = Dispatchers.Default,
    contar: (String) -> IntArray = ::contarNiveles
): IntArray = withContext(dispatcher) { contar(estudiantesJson) }
```
 
Logcat, tag `niveles` (one line per institution):
```
Dispatchers.Default: <institución> contada en <N> µs (<KB> KB de JSON)
```
 
### 4.4.4 Samuel Charry (Flutter)
 
In the attendance map I use two things, and each one does a different job:
 
1. **Concurrency with `Future.wait`.** To build the map I need the students of every school for every day (last week plus this week up to today). Instead of asking one by one, I start all the requests at once and `Future.wait` waits for all of them. This stays on the main isolate, because the app is only waiting for the network, and one isolate can wait for many requests at the same time.
2. **Multi-threading with `compute`.** Once the answers arrive, `buildAttendanceMap` calculates the percentages in another isolate with `compute()`, so the screen keeps responding while it calculates.
```dart
// Start one request per school and per day, all at the same time
for (final school in schools) {
  for (final String day in asked) {
    requests.add(_api.request('GET', 'students',
        query: {'schoolId': school['id'], 'date': day}));
  }
}
final responses = await Future.wait(requests);
 
// Calculate the percentages in another isolate
final AttendanceMap map = await compute(buildAttendanceMap, {
  'days': thisWeek,
  'schools': schools,
});
```
 
The logs panel (developer mode) shows both steps. With 3 schools and 10 days:
```
22:30:00  GET schools → 3 instituciones
22:30:00  Future.wait: 30 peticiones en paralelo
22:30:01  Future.wait terminó en 1060 ms
22:30:01  compute(): calculando en otro isolate
22:30:01  compute() terminó en 3 ms
```
 
### 4.4.5 Juan Triviño (Flutter)
 
I used two different things, one in the report and one in the screens that were waiting for work they did not need.
 
1. **`Future.wait` and `compute` in the teachers at risk report.** The rule needs the opens of the last four complete weeks, so the four requests start at the same time and `Future.wait` waits for all of them. Then `TeacherAtRisk.findAtRisk` applies the risk rule in another isolate with `compute()`, so the screen keeps responding. [#70](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/70)
2. **Fire and forget in the opens card, the new group dialog and the report copy.** The card waited for the network send (up to 20 seconds without signal) before showing the count, the dialog waited for the grouping session to be sent and the report waited to write its saved copy. Now the data is saved on the phone first, the screen shows the result and the rest goes on in the background with `unawaited`. A failure is written to the log and a send that fails stays pending. It is Dart async in the same isolate, not another thread. [#86](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/86)
```dart
// Four weeks at the same time, then the rule in another isolate
final answers = await Future.wait([
  for (final String week in weeks)
    _api.request('GET', 'appOpens/teachers', query: {'week': week}),
]);
final teachers = await compute(TeacherAtRisk.findAtRisk, answers);
 
// Opens card: save, show the count and send in the background
await repository.recordOpen();
await _refresh();
unawaited(_sendInBackground());
```
 
### 4.4.6 Isabela Mantilla Mora (Flutter)
 
**`Isolate.run` to count the levels.** Counting one institution means decoding the JSON of all its students, which is CPU work. Each institution is counted in a new isolate with `Isolate.run`, so the screen keeps drawing and shows "Actualizando… N de M instituciones". The isolate only receives the JSON text and returns an `Int32List` with the 42 counts, so it does not share memory with the screen. The institutions are processed one after another with a chain of Futures, so a weak connection is not saturated and one that fails does not stop the others. [#92](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/92)
 
`lib/data/levels/count_levels.dart`
```dart
Future<Int32List> countInIsolate(String studentsJson) {
  return Isolate.run(() => countLevels(studentsJson));
}
```
 
`lib/data/repository/levels_repository.dart`
```dart
Future<void> chain = Future<void>.value();
for (final Map<String, dynamic> school in schools) {
  chain = chain.then((_) => oneSchool(school));
}
await chain;
```
 
Terminal, tag `[niveles]` (one line per institution):
```
Isolate.run: Demostración Samuel — no es una institución real contada en 45 ms
Isolate.run: I.E.R. La Esperanza contada en 50 ms
Isolate.run: rogelio contada en 43 ms
```
 
<p align="center"><img width="800" alt="isabela-isolate-logs" src="https://github.com/user-attachments/assets/73ab6cd4-496b-4f74-8ebc-4b5a72f4b931" /></p>
**Futures with `then` / `catchError` in my admin reports (Sprint 3 fix).** Saving the copy of a report does not make the screen wait, and when the admin portal opens the five reports are prefetched one after another, so they are ready without internet. [#95](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/95)
 
`lib/data/repository/report_loader.dart`
```dart
return next('${MyReports.classification}_todas', () => reports.classification())
    .then((_) => next(MyReports.scanQuality, () => scans.scanQuality()))
    .then((_) => next(MyReports.scanReview, () => scans.scanReview()))
    .then((_) => next(MyReports.activities, () => reports.topActivities()))
    ...
```
 
## 4.5 c) Local storage
 
### 4.5.1 Santiago Quiroz (Kotlin)
 
**App-specific files.** The attendance map keeps a JSON copy on the phone (`ArchivoRespuestas`, in `filesDir`). The admin can also save the map as a text report (`ReportesAsistencia`, in `filesDir/reportes_asistencia`). The saved reports panel lists them, and each one opens without internet and can be shared or deleted. The crash report also keeps a JSON copy on the phone.
 
### 4.5.2 Sebastián Rodríguez (Kotlin)
 
**Hours report as a CSV file (internal + external app storage).** Every time the admin "Horas" report loads, it is saved as a CSV in the app's internal storage (`filesDir/reporte_horas/`), one file per admin that is replaced on each update. It is written to a temp file and renamed, so it is never left half written. "Exportar" checks that external storage is mounted and copies the CSV to the app's external Documents folder (`getExternalFilesDir(DIRECTORY_DOCUMENTS)`); if it is not available, it uses the internal file. The file is shared through a `FileProvider`.
 
- **Why files:** the data is structured and meant to be shared (CSV opens in Excel or Sheets), it is small and it must persist.
- **Why internal first:** the report must be exportable at any time, even without internet.
- **Why external for the export:** it is the only part of the app that uses it, and other apps cannot read it on Android 10+.
### 4.5.3 Mateo Cante (Kotlin)
 
**Relational database (Room/SQLite) + SharedPreferences** [#120](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/120) [#132](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/132) · Issues [#117](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/117) [#118](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/118) [#119](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/119) [#131](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/131)
 
The counts are structured (institution, subject, grade and level) and the view filters them by subject and grade, so a relational database fits: each filter is one `GROUP BY` query, also without internet. I used a separate Room database so `AppDatabase` did not need a migration. Each institution is saved in one transaction, so it is never left half written, and the data is separated by teacher uid. The last subject and grade the admin chose are small key-value data, so they go in SharedPreferences, and the view opens with the same filter after closing the app.
 
- Database: `enad_niveles_v1.db` (`NivelesDatabase`), separate from `AppDatabase`.
- Table `conteos_nivel`: one row per institution, subject, grade and level, with an index for the filters.
- SharedPreferences `enad_niveles`: last subject and grade per admin (`niveles_materia_<uid>`, `niveles_grado_<uid>`).
`data/local/niveles/NivelesDao.kt`
```kotlin
@Query(
    "SELECT schoolId, nombreInstitucion, nivel, SUM(estudiantes) AS estudiantes, MIN(guardadoEn) AS guardadoEn " +
        "FROM conteos_nivel " +
        "WHERE docenteUid = :uid AND materia = :materia AND (:grado = 0 OR grado = :grado) " +
        "GROUP BY schoolId, nombreInstitucion, nivel"
)
abstract suspend fun sumasPorNivel(uid: String, materia: String, grado: Int): List<SumaNivel>
 
@Transaction
open suspend fun guardarInstitucion(uid: String, schoolId: String, nombre: String, conteos: IntArray, guardadoEn: Long)
```
 
`screens/admin/NivelesViewModel.kt`
```kotlin
prefs.edit().putString(claveMateria(), estado.materia).putInt(claveGrado(), estado.grado).apply()
```
 
### 4.5.4 Samuel Charry (Flutter)
 
The attendance map uses two kinds of local storage:
 
1. **SharedPreferences (key-value).** Every time the map is calculated I save it as JSON, one copy per user. That's the copy the map shows when there's no internet.
2. **App files.** The admin can save the map as a text report (`attendance_reports/<uid>/reporte_asistencia_<date>.txt`). "Reportes guardados" lists them, and each one can be opened without internet, shared or deleted.
The crash report (BQ 16) also writes each crash to a JSON file before uploading it.
 
I used key-value for the map because it's small and it's always read as a whole, and files for the reports because they're documents meant to be shared.
 
### 4.5.5 Juan Triviño (Flutter)
 
**SharedPreferences (key-value).** The last answer of each admin report is saved as JSON together with the time it was saved, one copy per account and report (`enad_saved_report_v1_<uid>_<report>`). It is the copy shown when there is no internet: teachers at risk, weekly opens and grouping sync. A damaged copy is ignored instead of failing. The opens of the teacher are also kept on the phone until the server confirms them.
 
I used key-value because each copy is small, it is always read as a whole and it has to be separated by account.
 
### 4.5.6 Isabela Mantilla Mora (Flutter)
 
**Relational database (SQLite with Drift) + SharedPreferences for the levels.** The counts are structured (institution, subject, grade and level) and the view filters them by subject and grade, so each filter is one `GROUP BY` query, also without internet. It is a separate database, so the offline database of the teachers did not need a migration, and the data is separated by uid. Each institution is replaced in one batch, so it is never left half written. The last subject and grade the admin chose are small key-value data, so they go in SharedPreferences and the view opens with the same filter. [#90](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/90)
 
- Database: `enad_niveles_v1` (`LevelsDatabase`), separate from `OfflineDatabase`.
- Table `level_counts`: one row per institution, subject, grade and level, with the index `level_counts_filter (uid, subject, grade)`.
- SharedPreferences: last subject and grade per admin (`niveles_materia_<uid>`, `niveles_grado_<uid>`).
`lib/data/local/levels_database.dart`
```dart
'SELECT school_id, school_name, level, SUM(students) AS students, '
'MIN(saved_at) AS saved_at '
'FROM level_counts '
'WHERE uid = ? AND subject = ? AND (? = 0 OR grade = ?) '
'GROUP BY school_id, school_name, level'
```
 
Terminal, tag `[niveles]`:
```
SQLite: I.E.R. La Esperanza guardada en 4 ms
SQLite: 1 instituciones (matematicas, grado 5) en 2 ms
```
 
**App-specific files for my admin reports (Sprint 3 fix).** The last answer of Clasificación, Escaneo, Revisión, Actividades and Evaluaciones is saved as JSON in the app's private folder (`<app support>/respuestas/<uid>_<report>.json`), written to a `.tmp` file and then renamed. [#88](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/88)
 
## 4.6 d) Caching
 
### 4.6.1 Santiago Quiroz (Kotlin)
 
**Request coalescing (in-memory).** If the map is requested again while it is still downloading (for example from the Resumen card and from Reportes), the second request waits for the download already in progress instead of starting another one. `MapaAsistenciaRepository` keeps the download in progress in RAM per user (a `ConcurrentHashMap` with a `Deferred`) and removes it when it finishes. Logcat shows `ACIERTO` when a download is reused and `FALLO` when a new one starts.
 
| | Before | After |
|:---|:---:|:---:|
| Downloads when the map is opened twice while loading | 2 | 1 |
| Requests (30 per download) | 60 | 30 |
 
### 4.6.2 Sebastián Rodríguez (Kotlin)
 
**`SparseArray` cache for the grouping recommendation (BQ 13).** Every time "Crear grupo" opened, the app downloaded all the grouping events of the subject (`GET /grouping-events`) and read Room again to recommend a method, even for the same class size. Now each subject keeps a `SparseArrayCompat<Recomendacion>` keyed by class size:
 
```kotlin
private val porMateria = HashMap<String, SparseArrayCompat<Recomendacion>>(2)
 
fun obtener(materia: String, tamano: Int): Recomendacion? = porMateria[materia]?.get(tamano)
```
 
- **Why `SparseArray`:** the key is an `Int` and there are few class sizes. It keeps the keys as primitives (no autoboxing), so it uses less memory than a `HashMap` for under a thousand entries.
- Only a recommendation computed with the backend events is cached, so a partial offline result never sticks. The subject is invalidated when a group is created, and the cache is cleared on sign-in and sign-out.
- Without internet, a cached recommendation is still shown.
Logcat, tag `CacheRecomendaciones`:
```
FALLO matematicas tamaño 8 (aciertos 0, fallos 1, 0 tamaños guardados)
ACIERTO matematicas tamaño 8 (aciertos 1, fallos 1, 1 tamaños guardados)
FALLO lectura tamaño 8 (aciertos 1, fallos 2, 0 tamaños guardados)
ACIERTO lectura tamaño 8 (aciertos 2, fallos 2, 1 tamaños guardados)
ACIERTO lectura tamaño 8 (aciertos 3, fallos 2, 1 tamaños guardados)   <- airplane mode
```
 
| | Before | After |
|:---|:---:|:---:|
| Backend requests when "Crear grupo" opens again | 1 | 0 |
 
### 4.6.3 Mateo Cante (Kotlin)
 
**Files in the app's cache folder, cache falling back to network** [#128](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/128) · Issues [#125](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/125) [#126](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/126) [#127](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/127)
 
Each backend answer is kept as a file in the app's cache folder. The view first looks for a valid file and goes to the network only when there is none or it expired (cache, falling back to network). Levels only change when a teacher assesses students, so an admin report can be 30 minutes old: reopening the view within that time downloads nothing and saves mobile data. Institutions are downloaded one after another, not all at once, so a weak rural connection is not saturated, and if one fails the next one goes on. The cache is temporary on purpose, because the persistent copy is in SQLite. The refresh button skips the cache.
 
| Rule | Value |
|:---|:---:|
| Valid for | 30 min |
| Deleted when not refreshed for | 7 days |
| Files at most | 60 |
| Folder | `cacheDir/enad_niveles_cache` |
 
`data/repository/NivelesRepository.kt`
```kotlin
suspend fun cacheORed(clave: String, etiqueta: String, pedir: suspend () -> String): String {
    if (!forzar) {
        cache.fresco(clave)?.let { desdeCache++; return it }
    }
    peticiones++
    val cuerpo = pedir()
    cache.guardar(clave, cuerpo)
    return cuerpo
}
```
 
Logcat, tag `niveles`, second opening within 30 minutes:
```
TOTAL: <N> instituciones en <ms> ms · peticiones=0 · desde caché=<N> · ...
```
 
### 4.6.4 Samuel Charry (Flutter)
 
**Cache then network.** When the map opens, the last saved map shows right away with "Actualizando…". At the same time the app asks the network. When the answer arrives, the map updates by itself and shows "Conectado".
 
There are two layers: first it looks for the map in memory (`ReportsRepository.cache`), and if the app was closed, it uses the copy saved on the phone. `load()` is a Stream, so it can send the saved map first (`cache`) and then the fresh one (`red`) without making the screen wait. When the memory copy is used, the logs panel shows `Caché en memoria (RAM): ACIERTO`.
 
### 4.6.5 Juan Triviño (Flutter)
 
**Cache then network.** When the report opens, the saved copy shows right away with "Actualizando…". When the answer arrives it replaces the list and the notice changes to "Conectado". If the request fails, the saved copy stays with "No se pudo actualizar · datos guardados el …".
 
There are two layers: the copy saved on the phone and, on the network call, `MemoryCache` (`ReportsRepository.cache`), which keeps each answer for 5 minutes so changing report chips does not ask again. The refresh button skips it.
 
<p align="center"><img width="300" alt="Teachers at risk while updating" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/juan-en-riesgo-actualizando.jpg" /></p>
The list is already on screen while it updates.
 
### 4.6.6 Isabela Mantilla Mora (Flutter)
 
**`flutter_cache_manager`, cache falling back to network.** The answer of each institution is kept as a file in the app's cache folder. The download first looks for a valid file and goes to the network only when there is none or it expired. Levels only change when a teacher assesses students, so an answer can be 30 minutes old: opening the view again within that time downloads nothing. The cache is temporary on purpose, because the persistent copy is in SQLite. Pulling down to refresh skips the cache. [#93](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/93)
 
| Rule | Value |
|:---|:---:|
| Valid for | 30 min |
| Deleted when not used for | 7 days |
| Files at most | 60 |
| Cache key | `enad_niveles_cache` |
 
`lib/data/cache/levels_file_cache.dart`
```dart
static final CacheManager manager = CacheManager(
  Config(key, stalePeriod: const Duration(days: 7), maxNrOfCacheObjects: 60),
);
 
static Future<String?> fresh(String cacheKey) async {
  final FileInfo? info = await manager.getFileFromCache(cacheKey);
  if (info == null || info.validTill.isBefore(DateTime.now())) {
    ...
    return null; // go to the network
  }
  ...
  return info.file.readAsString();
}
```
 
The info button of the view shows how it loaded. Opening it again within 30 minutes, nothing is requested:
```
Caché: instituciones (archivo válido, no se pide a la red)
Caché: Demostración Samuel — no es una institución real (archivo válido, no se pide a la red)
Caché: I.E.R. La Esperanza (archivo válido, no se pide a la red)
```
 
<p align="center"><img width="300" alt="isabela-niveles-como-se-cargo" src="https://github.com/user-attachments/assets/2479c43c-72ea-4282-b4c8-23082cfa5f00" /></p>
**ArrayMap for the student progress (Sprint 3 fix).** `ProgressCache` keeps each student's progress for 2 minutes in a sorted array of hashes and an array with the keys and values, searched with binary search, 64 entries at most. [#91](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/91)
 
## 4.7 e) Eventual connectivity strategy FOR EVERY FEATURE
 
### 4.7.1 Santiago Quiroz (Kotlin)
 
#### 4.7.1.1 Attendance map
 
| Field | Value |
|---|---|
| Event | The admin opens the attendance map without internet |
| System response | Shows the last saved map with the "Mapa guardado" notice and the date it was saved. It reloads by itself when the connection comes back |
| Caching + retrieving strategy | 5. Cache then network |
| Storage type | 1.d Files (app-specific) + saved copy on the phone |
| Stored data type | Text file and JSON |
 
#### 4.7.1.2 Crash report
 
| Field | Value |
|---|---|
| Event | The admin opens Reportes > Fallos without internet |
| System response | Shows the last saved report with the "Reporte guardado" notice and the date it was saved |
| Caching + retrieving strategy | 3. Network falling back to cache |
| Storage type | 1.d Files (app-specific) |
| Stored data type | JSON |
 
#### 4.7.1.3 Crash telemetry
 
| Field | Value |
|---|---|
| Event | The app crashes without internet |
| System response | The crash is saved in a file on the phone and uploaded on the next start with internet |
| Caching + retrieving strategy | Local first, upload later |
| Storage type | 1.d Files (app-specific) |
| Stored data type | Text file |
 
### 4.7.2 Mateo Cante (Kotlin)
 
**Levels view** [#132](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/132) · Issue [#130](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/130)
 
The view never needs the network to show something: it always shows what is saved in SQLite first and uses the network only when the cache expired or the admin taps refresh (cache, falling back to network). It checks the connection before asking, so the progress never gets stuck. Institutions that fail keep their saved data and are marked "sin actualizar", so no content is lost. With nothing saved and no internet, it explains what to do instead of showing a blank screen (generic fallback). When the internet comes back, it offers "Actualizar", so the admin decides when to spend mobile data.
 
| Situation | What the view shows |
|:---|:---|
| Downloading | "Actualizando… N de M instituciones" |
| No internet, saved levels | "Sin conexión. Niveles guardados hoy a las …" |
| No internet, nothing saved | "Aún no hay niveles guardados en este celular. Conéctate a internet y toca Actualizar…" |
| Some institutions failed | "N sin actualizar · se muestran sus datos guardados" |
| Internet comes back | "Volvió la conexión. Toca Actualizar para traer los niveles nuevos." |
 
`screens/admin/NivelesViewModel.kt`
```kotlin
mostrar() // what is saved in SQLite first
if (enLinea()) actualizar() else _uiState.update { it.copy(estado = estadoSinConexion(it.filas.isNotEmpty())) }
 
override fun onAvailable(network: Network) { // the internet came back
    if (estado == EstadoNiveles.SIN_CONEXION || estado == EstadoNiveles.VACIO) _uiState.update { it.copy(volvioConexion = true) }
}
```
 
### 4.7.3 Samuel Charry (Flutter)
 
#### 4.7.3.1 Attendance map
 
| Field | Value |
|---|---|
| Event | The admin opens the attendance map without internet |
| System response | Shows the last saved map with "Sin conexión · datos guardados"; reloads by itself when the connection comes back |
| Caching + retrieving strategy | 5. Cache then network |
| Storage type | 3.c Other: SharedPreferences (key-value) + app-specific files |
| Stored data type | Text file and JSON |
 
- **With internet:** the map is downloaded and a copy is saved on the phone. The screen shows "Conectado".
<p align="center"><img width="300" alt="Screenshot 2026-11-17 at 11 11 50 AM" src="https://github.com/user-attachments/assets/9c585b8d-fc0a-4f57-ad34-88cb0646fbed" /></p>
- **Without internet:** the app shows the last saved copy with the notice "Sin conexión · datos guardados".
<p align="center"><img width="300" alt="Screenshot 2026-11-17 at 11 12 56 AM" src="https://github.com/user-attachments/assets/9bda1f4c-d2c1-48ec-9ebd-0ce590046e41" /></p>
- **When the internet comes back:** the map reloads by itself and the notice changes back to "Conectado".
#### 4.7.3.2 Crash report
 
| Field | Value |
|---|---|
| Event | The admin opens Reportes > Fallos without internet |
| System response | Shows the last saved report with "Sin conexión. Datos guardados" and the date. It reloads by itself when the connection comes back |
| Caching + retrieving strategy | 3. Network falling back to cache |
| Storage type | 3.c Other: app-specific files |
| Stored data type | JSON |
 
#### 4.7.3.3 Crash telemetry
 
| Field | Value |
|---|---|
| Event | The app has an error without internet |
| System response | The crash is saved in a file and uploaded when someone is signed in. Firestore keeps the event on the phone until there's internet |
| Caching + retrieving strategy | Local first, upload later |
| Storage type | 3.c Other: app-specific files |
| Stored data type | JSON |
 
### 4.7.4 Juan Triviño (Flutter)
 
#### 4.7.4.1 Teachers at risk
 
| Field | Value |
|---|---|
| Event | The admin opens Reportes > En riesgo without internet |
| System response | Shows the last saved list with "No se pudo actualizar · datos guardados el …"; reloads by itself when the connection comes back. Without a saved copy it shows an error message that says why |
| Caching + retrieving strategy | 5. Cache then network |
| Storage type | 3.c Other: SharedPreferences (key-value) |
| Stored data type | JSON |
 
#### 4.7.4.2 Weekly opens report and grouping sync report (same behavior)
 
| Field | Value |
|---|---|
| Event | The admin opens Uso semanal or Sincronización without internet |
| System response | Shows the last saved report with the same notice, and keeps the content while it refreshes. It reloads by itself when the connection comes back |
| Caching + retrieving strategy | 5. Cache then network |
| Storage type | 3.c Other: SharedPreferences (key-value) |
| Stored data type | JSON |
 
#### 4.7.4.3 Opens card on Hoy
 
| Field | Value |
|---|---|
| Event | The teacher opens the app without internet |
| System response | The open is saved on the phone and the card shows the count right away. It says how many opens are waiting and has an "Enviar ahora" button; they are sent when the connection comes back |
| Caching + retrieving strategy | Local first, send later |
| Storage type | 3.c Other: SharedPreferences (key-value) |
| Stored data type | JSON |
 
To check it: open Reportes > En riesgo once with internet so the copy is saved, then turn on airplane mode and open it again. The list is still there with the notice, and it reloads by itself when the connection comes back.
 
### 4.7.5 Isabela Mantilla Mora (Flutter)
 
#### 4.7.5.1 Levels by institution
 
| Field | Value |
|---|---|
| Event | The admin opens Niveles por institución without internet |
| System response | Shows the levels saved in SQLite with "Sin conexión · niveles guardados …". When the internet comes back it offers "Actualizar". With nothing saved it explains how to download them instead of showing a blank page |
| Caching + retrieving strategy | 1. Cache, falling back to network + 6. Generic fallback |
| Storage type | 3.a SQLite (Drift) + 3.b Cache Manager (`flutter_cache_manager`) + 3.c Other: SharedPreferences |
| Stored data type | Counts per institution, subject, grade and level; JSON answers |
 
| Situation | What the view shows |
|:---|:---|
| Downloading | "Actualizando… N de M instituciones" |
| No internet, saved levels | "Sin conexión · niveles guardados …" |
| No internet, nothing saved | "Aún no hay niveles guardados en este celular. Conéctate a internet y desliza hacia abajo para descargarlos; después podrás verlos sin conexión." |
| Some institutions failed | "N sin actualizar · se muestran sus datos guardados", and those institutions say "sin actualizar" |
| Internet comes back | "Volvió la conexión. Toca Actualizar para traer los niveles nuevos." |
 
`lib/screens/admin/levels/level_map_viewmodel.dart`
```dart
await _show(); // what is saved in SQLite first
if (await _online()) {
  await refresh();
} else {
  status = rows.isEmpty ? LevelsStatus.empty : LevelsStatus.offline;
}
```
 
<p align="center"><img width="300" alt="isabela-niveles-sin-conexion" src="https://github.com/user-attachments/assets/83a7d658-e7a9-4ef3-a416-8fb2eea9da75" /></p>
To check it: open Niveles por institución once with internet, turn on airplane mode and open it again. The levels are still there with the notice.
 
#### 4.7.5.2 Admin reports (Clasificación, Escaneo, Revisión, Actividades, Evaluaciones)
 
| Field | Value |
|---|---|
| Event | The admin opens one of these reports without internet |
| System response | Shows the saved copy with "Sin conexión. Datos guardados …" and "Se actualizará solo cuando vuelva internet." Without a copy it says why and offers "Reintentar". When the connection comes back, a SnackBar says "Volvió la conexión. Actualizando el reporte…" and the report reloads by itself |
| Caching + retrieving strategy | 3. Network falling back to cache |
| Storage type | 3.c Other: app-specific files |
| Stored data type | JSON |
 
<p align="center"><img width="300" alt="isabela-reporte-sin-conexion" src="https://github.com/user-attachments/assets/b0a47447-e016-40d0-a7bf-a8d3df66bb01" /> <img width="300" alt="isabela-reporte-sin-copia" src="https://github.com/user-attachments/assets/4a221dfd-7a09-4d6d-bee4-cc088fb36a2c" /> <img width="300" alt="isabela-reporte-volvio-conexion" src="https://github.com/user-attachments/assets/2c772ec0-5589-4ad9-b10d-0420a5c1ae57" /></p>
To check it: open Clasificación once with internet, turn on airplane mode and open it again. The saved copy is shown with the notice, and it updates by itself when the internet comes back.
 
---
 
# 5. Micro-optimizations and profiling
 
## 5.1 Kotlin
 
### 5.1.1 Profiling
 
#### 5.1.1.1 Santiago Quiroz
 
All measurements were taken on the same phone (Xiaomi 24049RN28L) with the same account and the same steps before and after each change. Each optimization has two commits: the first one only adds a measurement log, and the second one adds the change. This way the before and the after run exactly the same code except for the optimization.
 
Tools used:
- **Logcat timers:** debug logs that count work and time (`DescargaSemana`, `EtiquetaFecha`, `AsistenciaLista`).
- **APK Analyzer** (Build > Analyze APK): APK size, download size and dex files.
- **Logcat `Displayed`:** the time Android takes to show the first screen on a cold start.
| Step | What we found |
|:---|:---|
| Downloading the attendance week | 260 Room queries and 2,212 ms of local work for 46 students |
| Release APK | R8 was turned off, so the APK shipped every class of every library (31.6 MB, 7 dex files) |
| Date label in Attendance | A new `DateTimeFormatter` was created every time the label was drawn |
| Attendance list | We suspected the list was rebuilt on every recomposition. The measurement showed it was not (see K1) |
 
#### 5.1.1.2 Sebastián Rodríguez
 
Measured on the same phone (OPPO CPH2625, debug build), with the same account and steps before and after each change. As in Santiago's, each optimization has a log commit first and the change after, so both versions run the same code except for the optimization.
 
Tools used:
- **Android Studio Memory Profiler** (Track Memory Consumption, Java/Kotlin allocations): objects created during the action, filtered by class.
- **Logcat counters:** debug logs that count the repeated work and the time (`DescartarCambios`, `ImportarEscaneo`, `LecturaPagina`).
- **JVM benchmark tests:** the same fixed data in both versions, 50 warm-up runs and 300 measured runs.
| Step | What we found |
|:---|:---|
| Discard the day's attendance (K8) | One Room query and one preferences write per mark: 47 queries for 46 students |
| Match scanned rows to known students (K5) | Every row normalized every known name again and compiled two `Regex` each time |
| Read a scanned page (K6) | The OCR parser compiled a new `Regex` for every row and name |
 
#### 5.1.1.3 Mateo Cante
 
I measured the level counting on an Android emulator (API 37) with an on-device benchmark, so the before and the after use exactly the same data. As in Santiago's and Sebastián's, the first commits only add the measurement (the µs log and the benchmark) and the last one adds the change, so both versions run the same code except for the optimization. Each version was run several times.
 
Tools used:
- **On-device benchmark** (`app/src/androidTest/java/com/enad/enadmovil/ConteoNivelesBenchmark.kt`): 20 institutions of 400 students (136 KB of JSON each), 3 warm-up rounds and 5 measured rounds, on an Android emulator (API 37). It also checks that the result does not change.
- **ART runtime stats** (`Debug.getRuntimeStat`): `art.gc.bytes-allocated` and `art.gc.gc-count`, read with `adb logcat -s niveles-bench`.
- **Logcat timer** (tag `niveles`): counting time per institution in µs.
### 5.1.2 Micro-optimizations
 
#### 5.1.2.1 Santiago Quiroz
 
##### 1. Attendance week download: one Room query per day instead of one per student (K7)
 
When Attendance downloads the week, the app asked Room, for every student and every day, whether that student had unsynced changes (`porId`) and whether that mark was still pending (`buscar`). With 46 students that was 260 queries.
 
Now each day loads the pending ids once with two queries into a `HashSet`, and every student is checked in memory.
 
```kotlin
// Before: one or two queries per student per day
if (estudiantes.porId(r.id)?.syncStatus != SyncStatus.PENDING) { ... }
asistencias.buscar(r.id, fecha)?.syncStatus != SyncStatus.PENDING
 
// After: two queries per day, then the checks are done in memory
val estudiantesPendientes = estudiantes.idsPendientes().toHashSet()
val marcasPendientes = asistencias.idsPendientesDelDia(fecha).toHashSet()
```
 
Logcat, tag `DescargaSemana`:
```
Before  Semana procesada: 260 consultas a Room en 2212 ms (230 filas en 5 días)
After   Semana procesada: 10 consultas a Room en 410 ms (230 filas en 5 días)
```
 
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| Room queries | 260 | 10 | -96% |
| Local work | 2,212 ms | 410 ms | -81% |
 
##### 2. Release build with R8 and resource shrinking (K11)
 
The release build had `optimization { enable = false }`, so the APK carried every class and resource from every library even if the app never used them. We turned on `isMinifyEnabled` and `isShrinkResources`. R8 removed the ML Kit classes the scanner loads by reflection, so the scanner crashed in release. We fixed it with keep rules for ML Kit in `proguard-rules.pro`.
 
Before, APK Analyzer on the release without R8 (31.6 MB, 7 dex files):
 
<p align="center"><img width="800" alt="k11-antes-apk" src="https://github.com/user-attachments/assets/5a4d6515-2004-4cc7-99f0-745165f5bda3" /></p>
After, APK Analyzer with R8 (16.3 MB, 2 dex files). The Logcat below shows the 5 cold starts (`Displayed`):
 
<p align="center"><img width="800" alt="k11-despues-apk-y-arranque" src="https://github.com/user-attachments/assets/e5ee2e16-3f0c-4034-8dd0-e49403f2cc3b" /></p>
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| APK size | 31.6 MB | 16.3 MB | -48% |
| Download size | 24.1 MB | 9.2 MB | -62% |
| Dex files | 7 | 2 | -71% |
| Cold start (average of 5) | 799 ms | 699 ms | -13% |
 
Cold starts (Logcat `Displayed`), before: 871, 803, 687, 812, 821 ms. After: 688, 689, 757, 684, 678 ms.
 
##### 3. Reuse the date formatter in Attendance (K12)
 
The date label ("Lun 23/11/2026") created a new `DateTimeFormatter.ofPattern(...)` each time it was drawn. `DateTimeFormatter` is immutable and thread safe, so now it is a constant created once.
 
```kotlin
// Before: a new formatter on every label
return "$dia ${fecha.format(DateTimeFormatter.ofPattern("dd/MM/yyyy"))}"
 
// After: one formatter created once and reused
private val FORMATO_FECHA = DateTimeFormatter.ofPattern("dd/MM/yyyy")
val etiqueta = "$dia ${fecha.format(FORMATO_FECHA)}"
```
 
Logcat, tag `EtiquetaFecha`, same 8 labels:
 
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| Formatters created | 8 | 1 | -88% |
| Time for 8 labels | 10,641 µs | 9,651 µs | -9% |
| Time per label after the first | 390 µs | 320 µs | -18% |
 
The first label takes about 7.5 ms in both versions because Java loads the locale data the first time. The gain comes from not building the formatter again.
 
##### 4. Discarded: remember the filtered attendance list (K1)
 
We thought the Attendance list was filtered and sorted again on every recomposition, so we wrapped it in `remember` + `derivedStateOf`. We measured it with a log that counts how many times the list is built, following the same script in both versions: open Attendance, type and delete a search, tap "Mostrar registrados" 4 times and mark 2 students.
 
The script was done on the Attendance screen with 46 students:
 
<p align="center"><img width="300" alt="k1-pantalla-asistencia" src="https://github.com/user-attachments/assets/cb7a88a8-b61f-42d1-8f14-2c98b2becf14" /></p>
Before, Logcat `AsistenciaLista` without the change (the list was built 11 times):
 
<p align="center"><img width="800" alt="k1-antes-logcat" src="https://github.com/user-attachments/assets/fabeeea7-086e-4b6f-8965-28b1d65ac901" /></p>
After, Logcat `AsistenciaLista` with `remember` + `derivedStateOf` (the list was built 14 times):
 
<p align="center"><img width="800" alt="k1-despues-logcat" src="https://github.com/user-attachments/assets/6ce43d9b-6673-4b2b-bccc-59d74a6ad878" /></p>
| | Before | After |
|:---|:---:|:---:|
| Times the list was built | 11 | 14 |
| Time per build | ≈ 1.5 ms | ≈ 1.5 ms |
 
It did not improve, so we did not merge it. Compose already runs again only the part of the screen that reads the state that changed. The list was only rebuilt when the search or the marks changed, which is exactly when it has to be rebuilt. There was no extra work to save. We kept it here because the measurement is what told us to drop it.
 
#### 5.1.2.2 Sebastián Rodríguez
 
##### 1. Discard the day's changes in Attendance with one query and one write (K8)
 
"Descartar cambios" looked up each student in a `List` and, for every mark, asked Room again (`buscar`) and wrote its base to SharedPreferences with its own `edit().apply()`. Now it reuses the rows it already read, looks up ids in a `Set` and saves every base in one `edit()`.
 
```kotlin
// Before: one query and one write per mark
.filter { it.estudianteId in ids && … }
for (m in conMarca) { if (recordarBase(m.estudianteId, m.fecha)) escrituras++ }
 
// After: the day's rows once, a Set and one edit for every base
val seleccionados = ids.toSet()
.filter { it.estudianteId in seleccionados && … }
ControlSincronizacion.recordarBases(appContext, bases, conectividad)
```
 
Logcat, tag `DescartarCambios` (46 students):
```
Before  Día descartado: 46 marcas de 46 estudiantes, 47 consultas a Room, 46 escrituras a preferencias en 419 ms
After   Día descartado: 46 marcas de 46 estudiantes, 1 consultas a Room, 1 escrituras a preferencias (46 bases) en 79 ms
```
 
Memory Profiler, `SQLiteCursor` (one per Room query) in the whole recording. The recording also counts the queries of the screen redrawing and the sync, so the exact number comes from Logcat:
 
<p align="center"><img width="800" alt="k8-antes" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/sebastian-k8-antes.png" /></p>
<p align="center"><img width="800" alt="k8-despues" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/sebastian-k8-despues.png" /></p>
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| Room queries | 47 | 1 | -98% |
| Preferences writes | 46 | 1 | -98% |
| Time (average of 3) | 401 ms | 96 ms | -76% |
| `SQLiteCursor` in the recording | 215 | 162 | -25% |
 
##### 2. Normalize the known students once when importing a scanned list (K5)
 
For every scanned row, the matching normalized the names of all the known students again, and every normalization compiled two new `Regex`. Now the two `Regex` are constants and the known names are normalized once per import (`Padron`).
 
```kotlin
// Before: two Regex per normalization, and every known name again for every row
.replace(Regex("\\p{M}+"), "").replace(Regex("\\s+"), " ")
conocidos.firstOrNull { normalizar(it.nombre) == nombre … }
 
// After: constants, and the known names normalized once
private val MARCAS = Regex("\\p{M}+")
private val ESPACIOS = Regex("\\s+")
class Padron(conocidos: List<EstudianteConocido>) {
    private val entradas = conocidos.map { it to normalizar(it.nombre) }.toMutableList()
}
```
 
Logcat, tag `ImportarEscaneo` (no student was created: every row already existed):
```
Before  Lista importada: 6 filas contra 57 conocidos (6 ya existían, 0 nuevos), 103 normalizaciones, 206 Regex creados, búsqueda en 99.1 ms
After   Lista importada: 11 filas contra 57 conocidos (11 ya existían, 0 nuevos), 68 normalizaciones, 0 Regex creados, búsqueda en 47.9 ms
```
 
Memory Profiler, `Pattern` (one per `Regex`) while importing:
 
<p align="center"><img width="800" alt="k5-antes" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/sebastian-k5-antes.png" /></p>
<p align="center"><img width="800" alt="k5-despues" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/sebastian-k5-despues.png" /></p>
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| `Pattern` allocated (phone) | 208 | 2 | -99% |
| Normalizations per import (JVM, 30 rows vs 46 known) | 1,150 | 76 | -93% |
| `Regex` per import (JVM) | 2,300 | 0 | -100% |
| Time per import (JVM, average of 300) | 3.01 ms | 0.94 ms | -69% |
 
##### 3. Compile the OCR parsing `Regex` once (K6)
 
`ListaAsistenciaParser` and `FusionFilas` created a new `Regex` every time they split a row or normalized a name. Now they are constants.
 
```kotlin
// Before
.replace(Regex("\\p{M}+"), "").replace(Regex("\\s+"), " ")
val tokens = texto.split(Regex("\\s+"))
 
// After
private val MARCAS = Regex("\\p{M}+")
private val ESPACIOS = Regex("\\s+")
val tokens = texto.split(ESPACIOS)
```
 
Memory Profiler, `Pattern` while reading one page (6 rows before, 13 rows after):
 
<p align="center"><img width="800" alt="k6-antes" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/sebastian-k6-antes.png" /></p>
<p align="center"><img width="800" alt="k6-despues" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/sebastian-k6-despues.png" /></p>
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| `Pattern` allocated (phone) | 119 | 14 | -88% |
| `Regex` per page (JVM, 125 OCR pieces) | 122 | 0 | -100% |
| Time per page (JVM, average of 300) | 0.48 ms | 0.37 ms | -23% |
 
The time gain is small because the OCR itself takes hundreds of ms per page; what disappears is the repeated work. After the change the page with 13 rows still allocates far fewer `Pattern` than the one with 6 rows before.
 
#### 5.1.2.3 Mateo Cante
 
##### 1. Count the levels with a streaming JSON reader, without per-student objects (K9) [#137](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/137) · Issue [#136](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/issues/136)
 
Before, counting one institution parsed the whole `GET /students` JSON with `JSONObject`, which creates an object for every field of every student (name, campus, age…), even though only four values are needed. Then each student was copied into an `EstudianteNivel` with a `HashMap`, and that list was walked again to count. Now `JsonReader` reads the JSON in streaming, in one pass, takes only `grade`, `retired` and `orden`, and adds each student straight into the `IntArray` with a function that receives primitives. These are two strategies from the class: avoid creating unnecessary objects and use primitives instead of wrappers. With fewer objects the garbage collector works much less while the admin downloads the levels: the memory allocated per institution went down 91% and the GC ran 3 times instead of about 30. The benchmark also checks that the 42 counts are exactly the same as before.
 
`app/src/main/java/com/enad/enadmovil/data/niveles/ContarNiveles.kt`
```kotlin
// Before (LectorEstudiantes.kt, now removed): JSONObject builds every field, then one EstudianteNivel + HashMap per student
fun contarNiveles(estudiantesJson: String): IntArray = contarEstudiantes(leerEstudiantes(estudiantesJson))
val ordenes = HashMap<String, Int?>(NivelesInstitucion.MATERIAS.size)
estudiantes += EstudianteNivel(grado = o.optInt("grade", 0), retirado = o.optBoolean("retired", false), ordenPorMateria = ordenes)
 
// After: one streaming pass, only grade, retired and orden, straight into the IntArray
JsonReader(StringReader(estudiantesJson)).use { r ->
    ...
    while (r.hasNext()) sumarDelJson(r, conteos)
}
sumarEstudiante(conteos, grado, retirado, lectura, matematicas) // primitives, no object per student
```
 
Logcat, tag `niveles-bench` (20 institutions × 400 students):
```
Before  tiempo por institución: mediana=23515 µs · min=22120 µs · max=26249 µs
Before  memoria asignada por institución=955 KB · GC durante la medición=32
After   tiempo por institución: mediana=13518 µs · min=9377 µs · max=18281 µs
After   memoria asignada por institución=86 KB · GC durante la medición=3
```
 
Benchmark output on the device (`adb logcat -s niveles-bench`), 3 runs before and 3 runs after:
 
<p align="center"><img width="800" alt="k9-logcat" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/mateo-k9-logcat.png" /></p>
Before and after, from the same benchmark runs:
 
<p align="center"><img width="300" alt="k9-memoria" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/mateo-k9-memoria.png" /> <img width="300" alt="k9-gc" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/mateo-k9-gc.png" /> <img width="300" alt="k9-tiempo" src="https://github.com/ISIS3510-202620-Team14/Wiki/wiki/images/sprint4/mateo-k9-tiempo.png" /></p>
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| Memory allocated per institution | 953–955 KB | 86–87 KB | -91% |
| GC during the measurement | 29–32 | 3 | -90% |
| Time per institution (median) | 23.5–36 ms | 13.5–23.7 ms | lower (emulator noise) |
 
## 5.2 Flutter
 
### 5.2.1 Profiling
 
#### 5.2.1.1 Samuel Charry
 
I timed each step of the map load with Stopwatch and checked the app with Flutter DevTools.
 
The slow part was the network, not the computation:
 
| Step | Time |
|:---|:---:|
| Network | ≈ 1823 ms |
| Computation | ≈ 3 ms |
 
Developer logs: 21 requests and the time of each step.
 
<p align="center"><img width="800" alt="Screenshot 2026-11-17 at 11 47 02 AM" src="https://github.com/user-attachments/assets/33c9311d-a8c1-4f3a-bf42-5618434c5c77" /></p>
<p align="center"><img width="800" alt="Screenshot 2026-11-17 at 11 50 29 AM" src="https://github.com/user-attachments/assets/24c41b42-554a-4ef8-8175-b9ee8dc53207" /></p>
DevTools — Performance: while the map reloads, the app stays at 120 FPS, with frames of about 3 ms and no slow frames.
 
#### 5.2.1.2 Juan Triviño
 
I used two tools, both on the Dart VM on my computer: a Stopwatch in a benchmark that gives the same input before and after each change (median of several runs), and the CPU profiler of the VM, which gives the same samples as the CPU Profiler tab of DevTools (one sample every 100 µs). For the opens card I also counted how many times the saved list is read and decoded on each refresh.
 
Stopwatch, before:
```
[BENCH pick] students=200 median=4259 us (15 runs)
[BENCH pick] students=1000 median=30658 us (15 runs)
[BENCH pick] students=5000 median=203529 us (15 runs)
[BENCH opens] reads per refresh=6 median=2559 us (30 runs, 100 stored opens)
```
 
Stopwatch, after:
```
[BENCH pick] students=200 median=1324 us (15 runs)
[BENCH pick] students=1000 median=3699 us (15 runs)
[BENCH pick] students=5000 median=11839 us (15 runs)
[BENCH opens] reads per refresh=1 median=953 us (30 runs, 100 stored opens)
```
 
CPU profiler, sort of the automatic grouping with 5000 students (15 runs):
 
| | Before | After |
|:---|:---:|:---:|
| Samples | 19,968 | 1,133 |
| Compiling the `RegExp` | 1,478 (7.4%) | 0 |
| `replaceAll` (matching the regex) | 15,249 (76.4%) | 647 (57.1%) |
| `levelOrder` | 2,520 (12.6%) | 107 (9.4%) |
| Time of the 15 runs | 3,272 ms | 185 ms |
 
Before, most of the time went into `replaceAll` and into compiling the `RegExp`, both repeated in every comparison of the sort. After the change the regex is compiled once and runs once per student; `replaceAll` is still the largest part, but it now runs 5,000 times per run instead of in every comparison.
 
#### 5.2.1.3 Isabela Mantilla Mora
 
I measured on a physical phone (Samsung Galaxy A33, Android 16) with `flutter run --profile`, doing the same steps before and after each change. Each optimization has its own commit, so the before and the after run the same code except for that change.
 
The phone used, and one commit per optimization:
 
<p align="center"><img width="800" alt="isabela-celular-profile" src="https://github.com/user-attachments/assets/2834db74-2c01-48cc-8eae-6509bf9fe669" /></p>
<p align="center"><img width="800" alt="isabela-commits-mo" src="https://github.com/user-attachments/assets/bfeec99d-5cd9-4193-9ebe-868c7ead06ec" /></p>
Tools used:
 
- **Flutter DevTools — Performance:** UI time of each frame (with its build, layout and paint phases) and the average FPS.
- **Terminal logs (`[niveles]`):** the `TOTAL` line of each refresh says how long SQLite took (`SQLite=… ms`).
- **Linter:** `prefer_const_constructors`, turned on only to measure, because `flutter_lints` 6 no longer includes it.
| Step | What we found |
|:---|:---|
| Classification of a course (teacher) | Every build filtered all the students 8 times and created 8 new lists. The heaviest frame took 11.1 ms of UI, 8.3 ms of it in build |
| Saving the levels in SQLite | 1 DELETE and up to 42 INSERTs awaited one by one for each institution: 34.2 ms per refresh (3 institutions) |
| Levels list | All the rows built at once and new `EdgeInsets`, `BorderRadius` and `ColoredBox` objects on every build; 2 linter infos |
 
### 5.2.2 Micro-optimizations
 
#### 5.2.2.1 Samuel Charry
 
##### 1. Request both weeks at the same time
 
Before, for each school, last week's requests started only after this week's requests had finished. Now all days of both weeks go in a single `Future.wait`.
 
```dart
// Before: two waits in a row per school
 
'thisWeek': await Future.wait([for (final day in days) _students(id, day)]),
'lastWeek': await Future.wait([for (final day in lastWeek) _students(id, day)]),
 
// After: one wait for every school and every day
 
for (final school in schools) {
  for (final String day in asked) {
    requests.add(_api.request('GET', 'students',
        query: {'schoolId': school['id'], 'date': day}));
  }
}
final responses = await Future.wait(requests);
```
 
##### 2. Skip future days
 
Days of this week that have not happened yet have no attendance, so they are no longer requested.
 
**Result**
 
| | Before | After |
|:---|:---:|:---:|
| Requests | 30 | 21 |
| Network time | ≈ 1823 ms | ≈ 775 ms |
 
The map now loads ≈57% faster.
 
#### 5.2.2.2 Juan Triviño [#81](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/81)
 
##### 1. Automatic grouping: work out the level and the grade once per student
 
When the teacher creates a group with the Automática method, the students are sorted by level, grade and name. Before, each comparison of the sort worked out both levels again and compiled a `RegExp` to read the grade. With 200 students that is about 1,500 comparisons.
 
```dart
// Before: the level and the regex are rebuilt in every comparison
int grade(Student s) => int.tryParse(s.grade.replaceAll(RegExp(r'[^0-9]'), '')) ?? 0;
free.sort((a, b) {
  final int byLevel = rank(a).compareTo(rank(b)); // rank() calls levelOrder()
  ...
});
 
// After: the regex is a constant and each student is worked out once
static final RegExp _nonDigits = RegExp(r'[^0-9]');
final keyed = [
  for (final Student s in free)
    (student: s, rank: _rank(s, subject), grade: _grade(s)),
];
keyed.sort((a, b) { ... }); // compares keyed values, nothing is recalculated
```
 
| Students | Before | After | Change |
|:---|:---:|:---:|:---:|
| 200 | 4.3 ms | 1.3 ms | -69% |
| 1000 | 30.7 ms | 3.7 ms | -88% |
| 5000 | 203.5 ms | 11.8 ms | -94% |
 
CPU profiler with 5000 students: 19,968 samples before and 1,133 after (-94%).
 
##### 2. Weekly opens card: read the saved list once
 
Each refresh asked for this week's opens, the pending ones and the four weeks before as three separate questions, and every question read and decoded the whole saved list again.
 
```dart
// Before: three questions, six reads
count = await repository.weeklyCount();
pending = await repository.pendingCount();
risk = EngagementRisk.fromWeeklyOpens(await repository.completedWeeksOpens(4));
 
// After: one read, everything is counted in memory
final summary = await repository.weekSummary(4);
```
 
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| Reads of the saved list | 6 | 1 | -83% |
| Time per refresh (100 saved opens) | 2.6 ms | 1.0 ms | -63% |
 
I checked that nothing changes: the new order matches the old algorithm on random students and `weekSummary` gives the same numbers as the three separate questions. A normal class has about 200 students, so the clear change in practice is the number of repeated calls and reads.
 
#### 5.2.2.3 Isabela Mantilla Mora [#104](https://github.com/ISIS3510-202620-Team14/front_end_flutter/pull/104)
 
##### 1. Classification: group the students once, with an indexed loop
 
Every time a student card was opened, the screen was built again and `pendingStudents` and `studentsIn()` filtered all the students 8 times (pending, 6 levels and withdrawn), creating 8 new lists. Now the students are grouped by level once, in one indexed pass, and the groups are reused until the students or the course change. These are two strategies from the class: avoid creating unnecessary objects and use indexed loops.
 
```dart
// Before: 8 filters and 8 new lists on every build
return _visibleStudents.where((s) {
  return levelOf(s) == levelName;
}).toList();
 
// After: one indexed pass, reused until the students or the course change
for (int i = 0; i < all.length; i++) {
  final Student student = all[i];
  if (!everyCourse && student.grade != _selectedCourse) continue;
  (groups[levelOf(student) ?? _pendingKey] ??= <Student>[]).add(student);
}
```
 
Before (DevTools):
 
<p align="center"><img width="800" alt="isabela-mo1-antes" src="https://github.com/user-attachments/assets/3d0b40fb-551c-4605-9dbb-d831b3e1b644" /></p>
After (DevTools):
 
<p align="center"><img width="800" alt="isabela-mo1-despues" src="https://github.com/user-attachments/assets/a5e637cc-c0e1-4fc9-81e0-8d4d6fae6f85" /></p>
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| Heaviest UI frame (opening cards and changing the course) | 11.1 ms (build 8.3 ms) | 7.0 ms (no build phase) | -37% |
| Average FPS | 88 | 89 | — |
| New lists per build | 8 | 0 | -100% |
 
After the change, the heaviest frame is only paint: the build no longer shows up in it.
 
##### 2. Levels: save each institution in one SQLite batch
 
Drift runs SQLite in a background isolate, so every awaited statement is one trip. Before, each institution was saved with 1 DELETE and up to 42 INSERTs awaited one by one. Now they all go in one `batch` (one trip, one transaction).
 
```dart
// Before: one awaited statement per row
return transaction(() async {
  await customStatement('DELETE FROM level_counts WHERE uid = ? AND school_id = ?', [uid, schoolId]);
  ...
  await customStatement('INSERT INTO level_counts VALUES (?, ?, ?, ?, ?, ?, ?, ?)', [...]);
});
 
// After: all the statements of one institution in one batch
return batch((Batch b) {
  b.customStatement('DELETE FROM level_counts WHERE uid = ? AND school_id = ?', [uid, schoolId]);
  ...
  b.customStatement('INSERT INTO level_counts VALUES (?, ?, ?, ?, ?, ?, ?, ?)', [...]);
});
```
 
Terminal, `TOTAL` line of 3 refreshes (3 institutions):
```
Before  SQLite=35.6 ms · SQLite=27.5 ms · SQLite=39.4 ms
After   SQLite=15.3 ms · SQLite=13.0 ms · SQLite=16.6 ms
```
 
<p align="center"><img width="800" alt="isabela-mo2-antes" src="https://github.com/user-attachments/assets/42e5c86d-051e-4e80-ad5c-dfcc59fd32c5" /></p>
<p align="center"><img width="800" alt="isabela-mo2-despues" src="https://github.com/user-attachments/assets/c2095d16-811f-4907-81bf-0d748f18d7d8" /></p>
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| Time saving 3 institutions (average of 3 refreshes) | 34.2 ms | 15.0 ms | -56% |
| Trips to SQLite per institution | up to 43 | 1 | — |
 
##### 3. Levels list: `ListView.builder` and `static const` objects
 
The list built every institution at once, and each row created new `EdgeInsets`, `BorderRadius` and `ColoredBox` objects on every build (like creating objects in `onDraw`). Now `ListView.builder` only builds the rows on screen, and those objects are `static const`, created once.
 
```dart
// Before
child: ListView(children: [ ..., for (int i = 0; i < rows.length; i++) _SchoolLevelsRow(...) ]),
padding: EdgeInsets.only(bottom: 12),
borderRadius: BorderRadius.circular(6),
? ColoredBox(color: AppTheme.line)
 
// After
child: ListView.builder(itemCount: rows.length + 1, itemBuilder: ...),
static const EdgeInsets _spacing = EdgeInsets.only(bottom: 12);
static const BorderRadius _barRadius = BorderRadius.all(Radius.circular(6));
static const Widget _emptyBar = ColoredBox(color: AppTheme.line);
```
 
<p align="center"><img width="800" alt="isabela-mo3-antes" src="https://github.com/user-attachments/assets/d98e87c7-44a3-444c-88ea-2e970ae17b1c" /></p>
<p align="center"><img width="800" alt="isabela-mo3-despues" src="https://github.com/user-attachments/assets/4f42d846-5f55-4080-bade-532ca32d25bf" /></p>
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| Heaviest UI frame scrolling the list | 6.2 ms (build 3.5 ms) | 4.5 ms (build 1.8 ms) | -27% (build -49%) |
| Average FPS | 90 | 90 | — |
| `prefer_const_constructors` infos in `level_map_view.dart` | 2 | 0 | -100% |
 
`flutter analyze` with the rule on, before and after:
 
<p align="center"><img width="800" alt="isabela-mo3-linter-antes" src="https://github.com/user-attachments/assets/c3d24d8d-b998-403b-aa94-726b76e34e19" /></p>
<p align="center"><img width="800" alt="isabela-mo3-linter-despues" src="https://github.com/user-attachments/assets/ebcc2248-b9b1-49d1-8638-3609c762bf6a" /></p>
One run per case on the same phone; frame times can change a few ms between runs. With 3 institutions and one course the gains in the frames are small; what disappears is the repeated work.
 
---
 
# 6. Ethics video
 
https://youtu.be/pknty_U9ICM?si=aQZMBoDnWW_2Xqwv
 
---
 
# 7. Additional links
 
**Releases and repositories**
 
- Kotlin release: [v.3.0.0](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/releases/tag/v.3.0.0)
- Kotlin repository: [github.com/ISIS3510-202620-Team14/front_end_kotlin](https://github.com/ISIS3510-202620-Team14/front_end_kotlin)
- Flutter release: [v4.0](https://github.com/ISIS3510-202620-Team14/front_end_flutter/releases/tag/v4.0)
- Flutter repository: [github.com/ISIS3510-202620-Team14/front_end_flutter](https://github.com/ISIS3510-202620-Team14/front_end_flutter)
**Project and milestones**
 
- Sprint 4 Sub-Group 14 Flutter project: [github.com/orgs/ISIS3510-202620-Team14/projects/15](https://github.com/orgs/ISIS3510-202620-Team14/projects/15)
- Sprint 4 milestone (Wiki): [github.com/ISIS3510-202620-Team14/Wiki/milestone/13](https://github.com/ISIS3510-202620-Team14/Wiki/milestone/13)
- Sprint 4 milestones (Flutter front end): [github.com/ISIS3510-202620-Team14/front_end_flutter/milestones](https://github.com/ISIS3510-202620-Team14/front_end_flutter/milestones)
 