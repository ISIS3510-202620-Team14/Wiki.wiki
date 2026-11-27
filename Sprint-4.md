# ENAd Móvil — Sprint 4
 
---
 
## Team
 
| Kotlin team | Flutter team |
|:---:|:---:|
| Santiago Quiroz [SantiagoKiki](https://github.com/SantiagoKiki) | Samuel Charry [SamuelCharry](https://github.com/SamuelCharry) |
| Sebastián Rodríguez [SebasRodriT](https://github.com/SebasRodriT) | Juan Triviño  [Juanesillo](https://github.com/Juanesillo) |
| Mateo Cante [mateo-1046](https://github.com/mateo-1046) | Isabela Mantilla [imantilla20](https://github.com/imantilla20) |
 
---
 
## 1. Value proposition
 
---
 
## 2. Features by sprint
 
---
 
## 3. Business questions
 
| BQ | Type | Question / purpose | Kotlin contributor | Flutter contributor |
|:---:|:---:|---|---|---|
| 1 | T1 | What percentage of grouping sessions takes more than 24 hours to sync or ends in error?<br>Find delivery failures. | Sebastián Rodríguez | Juan Triviño |
| 2 | T1 | What percentage of attendance marks conflicts between devices, by institution, connectivity and platform?<br>Find competing attendance writes. | Santiago Quiroz | Samuel Charry |
| 3 | T2 | How many times has this teacher opened the app this week?<br>Show personal usage. | Santiago Quiroz | Juan Triviño |
| 4 | T2 | Which of this teacher's attendance marks were not applied, and what value was kept for each student?<br>Review rejected marks. | Santiago Quiroz | Samuel Charry |
| 5 | T2 | How many days have passed since each student's last assessment in each subject?<br>Find students who need reassessment. | Sebastián Rodríguez | To confirm |
| 6 | T2 | How many students has the teacher assessed in each subject?<br>Show assessment coverage. | Mateo Cante<br>Earlier code: Santiago Quiroz | Isabela Mantilla |
| 7 | T3 | How long does a teacher take to classify 25 students?<br>Simplify classification. | Mateo Cante | Isabela Mantilla |
| 8 | T3 | Do well-lit, steady photos recognize more rows and fail less? How many use auto capture?<br>Evaluate capture assistance. | Mateo Cante | Isabela Mantilla |
| 9 | T3 | What share of scanned rows does the teacher edit or delete, and which field is corrected most?<br>Improve OCR and review. | Mateo Cante | Isabela Mantilla |
| 10 | T3 | At which tutorial steps do teachers leave most, and which optional steps do they skip?<br>Improve tutorial steps. | Santiago Quiroz | Samuel Charry  |
| 11 | T4 | Which activity is used most?<br>Prioritize activity content. | Mateo Cante<br>Admin integration: Santiago Quiroz | Isabela Mantilla |
| 12 | T4 | For each grade, how many assessments does each subject have, and which is used least?<br>Support underused subjects. | Sebastián Rodríguez | Isabela Mantilla |
| 13 | T5 | Given the subject and class size, which grouping method is the teacher most likely to choose?<br>Suggest a grouping method. | Sebastián Rodríguez | Juan Triviño |
| 14 | T5 | Which teachers may stop using the app soon, based on declining weekly opens, so the app can encourage them to return?<br>Offer a return-to-task reminder. | Sebastián Rodríguez | Juan Triviño |
 
---
 
## 4. New Things
 
### New business question per teammate
 
| BQ | Type | Question / purpose | Kotlin contributor | Flutter contributor |
|:---:|:---:|---|---|---|
| 15 | T2 | What attendance percentage did each institution have each day this week, and which one dropped the most compared to last week?<br>Show the admin at a glance where attendance is falling. | Santiago Quiroz | Samuel Charry |
| 16 | T1 | Each week, what percentage of app sessions end in a crash, and in which screen, app version, Android version and phone model do the crashes concentrate?<br>Find where the app fails so the team can fix it first. | Santiago Quiroz | To confirm |
 
#### BQ 16 (Santiago Quiroz)
**How it is answered:** every time the app opens it records an `app_session` event in Firestore. If the app closes because of an error, `RegistroFallos` saves the crash in a file on the phone, and on the next start it uploads it as an `app_crash` event with the screen, app version, Android version and phone model. Saving it first on the phone means no crash is lost, even if there was no internet when the app failed.
 
The backend module `crashes` (`GET /crashes/report`) groups the last 8 weeks and returns the crash rate per week and per screen, version, model and Android version.
 
**Where to see it:** admin portal > Reportes > Fallos. It shows the percentage of crash-free sessions, the number of crashes, a line with the crash rate per week and bars per screen, version, model and Android version.
 
### New view
#### Samuel Charry:
<p align="center">
  <img width="300" height="621" alt="Screenshot 2026-11-17 at 9 41 09 AM" src="https://github.com/user-attachments/assets/5e79f7ea-f55a-493e-a91c-e6fd17f18e21" />
</p>
### a) New feature per teammate in your app
| FT | Purpose | Kotlin contributor | Flutter contributor |
|:---:|---|---|---|
| 1 | **Attendance Map:** a new admin view, opened from the "Weekly attendance" card in the Summary. It shows, in a color grid, the attendance percentage of every institution for each day of the current week: green ≥85%, amber 70–85%, red <70%. It shows the lowest-attendance schools first. | Santiago Quiroz | Samuel Charry |
| 2 | **Crash report:** a new admin report (Reportes > Fallos) that answers BQ 16. It shows the crash-free sessions, the crashes per week and where they concentrate. | Santiago Quiroz | To confirm |
 
### b) multi-threading/concurrency
#### Santiago Quiroz (Kotlin):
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
 
#### Samuel Charry (Flutter):
I use concurrency with Future.wait to make many requests at the same time, a bunch of GETS:
 
```dart
[
  {name: "I.E.R. La Esperanza", thisWeek: [lista lun, lista mar, ...], lastWeek: [...]},
  {name: "UMATEO", thisWeek: [...], lastWeek: [...]},
  {name: "UJUANES", ...},
]
```
 
and multithreading with compute to run the heavy calculation on another thread, so the user interface never freezes.
 
### c) local storage
#### Santiago Quiroz (Kotlin):
**App-specific files.** The attendance map keeps a JSON copy on the phone (`ArchivoRespuestas`, in `filesDir`). The admin can also save the map as a text report (`ReportesAsistencia`, in `filesDir/reportes_asistencia`). The saved reports panel lists them, and each one opens without internet and can be shared or deleted. The crash report also keeps a JSON copy on the phone.
 
#### Samuel Charry (Flutter):
**App-specific files.** The admin can save the map as a text report inside the app. The "Reportes guardados" screen lists all the reports. Each one opens without internet and can be shared or deleted.
 
### d) caching
#### Santiago Quiroz (Kotlin):
**Request coalescing (in-memory).** If the map is requested again while it is still downloading (for example from the Summary card and from Reportes), the second request waits for the download already in progress instead of starting another one. `MapaAsistenciaRepository` keeps the download in progress in RAM per user (a `ConcurrentHashMap` with a `Deferred`) and removes it when it finishes. Logcat shows `ACIERTO` when a download is reused and `FALLO` when a new one starts.
 
| | Before | After |
|:---|:---:|:---:|
| Downloads when the map is opened twice while loading | 2 | 1 |
| Requests (30 per download) | 60 | 30 |
 
#### Samuel Charry (Flutter):
**Cache then network.** When the map opens, the last saved map shows right away with "Actualizando…". At the same time the app asks the network. When the answer arrives, the map updates by itself and shows "Conectado".
 
### e) eventual connectivity strategy FOR EVERY FEATURE
#### Santiago Quiroz (Kotlin):
attendance map
 
| Field | Value |
|---|---|
| Event | The admin opens the attendance map without internet |
| System response | Shows the last saved map with the "Mapa guardado" notice and the date it was saved. It reloads by itself when the connection comes back |
| Caching + retrieving strategy | 5. Cache then network |
| Storage type | 3.c Other: app-specific files + saved copy on the phone |
| Stored data type | Text file and JSON |
 
crash report
 
| Field | Value |
|---|---|
| Event | The admin opens Reportes > Fallos without internet |
| System response | Shows the last saved report with the "Reporte guardado" notice and the date it was saved |
| Caching + retrieving strategy | Network first, falling back to the saved copy |
| Storage type | 3.c Other: app-specific files |
| Stored data type | JSON |
 
crash telemetry
 
| Field | Value |
|---|---|
| Event | The app crashes without internet |
| System response | The crash is saved in a file on the phone and uploaded on the next start with internet |
| Caching + retrieving strategy | Local first, upload later |
| Storage type | 3.c Other: app-specific files |
| Stored data type | Text file |
 
#### Samuel Charry (Flutter):
attendance map
 
| Field | Value |
|---|---|
| Event | The admin opens the attendance map without internet |
| System response | Shows the last saved map with "Sin conexión · datos guardados"; reloads by itself when the connection comes back |
| Caching + retrieving strategy | 5. Cache then network |
| Storage type | 3.c Other: app-specific files + saved copy on the phone |
| Stored data type | Text file and JSON |
 
- **With internet:** the map is downloaded and a copy is saved on the phone. The screen shows "Conectado".
<p align="center">
  <img width="300" alt="Screenshot 2026-11-17 at 11 11 50 AM" src="https://github.com/user-attachments/assets/9c585b8d-fc0a-4f57-ad34-88cb0646fbed" />
</p>
- **Without internet:** the app shows the last saved copy with the notice "Sin conexión · datos guardados".
<p align="center">
  <img width="300" alt="Screenshot 2026-11-17 at 11 12 56 AM" src="https://github.com/user-attachments/assets/9bda1f4c-d2c1-48ec-9ebd-0ce590046e41" />
</p>
- **When the internet comes back:** the map reloads by itself and the notice changes back to "Conectado".
---
 
## 5. Micro-optimizations and profiling
 
### Kotlin
 
#### Profiling
#### Santiago Quiroz:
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
 
#### Micro-optimizations
#### Santiago Quiroz:
 
**1. Attendance week download: one Room query per day instead of one per student (K7)**
 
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
 
**2. Release build with R8 and resource shrinking (K11)**
 
The release build had `optimization { enable = false }`, so the APK carried every class and resource from every library even if the app never used them. We turned on `isMinifyEnabled` and `isShrinkResources`. R8 removed the ML Kit classes the scanner loads by reflection, so the scanner crashed in release. We fixed it with keep rules for ML Kit in `proguard-rules.pro`.
 
Before, APK Analyzer on the release without R8 (31.6 MB, 7 dex files):
 
<p align="center">
  <img width="800" height="449" alt="k11-antes-apk" src="https://github.com/user-attachments/assets/5a4d6515-2004-4cc7-99f0-745165f5bda3" />
</p>
After, APK Analyzer with R8 (16.3 MB, 2 dex files). The Logcat below shows the 5 cold starts (`Displayed`):
 
<p align="center">
  <img width="800" height="447" alt="k11-despues-apk-y-arranque" src="https://github.com/user-attachments/assets/e5ee2e16-3f0c-4034-8dd0-e49403f2cc3b" />
</p>
| | Before | After | Change |
|:---|:---:|:---:|:---:|
| APK size | 31.6 MB | 16.3 MB | -48% |
| Download size | 24.1 MB | 9.2 MB | -62% |
| Dex files | 7 | 2 | -71% |
| Cold start (average of 5) | 799 ms | 699 ms | -13% |
 
Cold starts (Logcat `Displayed`), before: 871, 803, 687, 812, 821 ms. After: 688, 689, 757, 684, 678 ms.
 
**3. Reuse the date formatter in Attendance (K12)**
 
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
 
**4. Discarded: remember the filtered attendance list (K1)**
 
We thought the Attendance list was filtered and sorted again on every recomposition, so we wrapped it in `remember` + `derivedStateOf`. We measured it with a log that counts how many times the list is built, following the same script in both versions: open Attendance, type and delete a search, tap "Mostrar registrados" 4 times and mark 2 students.
 
The script was done on the Attendance screen with 46 students:
 
<p align="center">
  <img width="300" height="684" alt="k1-pantalla-asistencia" src="https://github.com/user-attachments/assets/cb7a88a8-b61f-42d1-8f14-2c98b2becf14" />
</p>
Before, Logcat `AsistenciaLista` without the change (the list was built 11 times):
 
<p align="center">
  <img width="800" height="414" alt="k1-antes-logcat" src="https://github.com/user-attachments/assets/fabeeea7-086e-4b6f-8965-28b1d65ac901" />
</p>
After, Logcat `AsistenciaLista` with `remember` + `derivedStateOf` (the list was built 14 times):
 
<p align="center">
  <img width="800" height="412" alt="k1-despues-logcat" src="https://github.com/user-attachments/assets/6ce43d9b-6673-4b2b-bccc-59d74a6ad878" />
</p>
| | Before | After |
|:---|:---:|:---:|
| Times the list was built | 11 | 14 |
| Time per build | ≈ 1.5 ms | ≈ 1.5 ms |
 
It did not improve, so we did not merge it. Compose already runs again only the part of the screen that reads the state that changed. The list was only rebuilt when the search or the marks changed, which is exactly when it has to be rebuilt. There was no extra work to save. We kept it here because the measurement is what told us to drop it.
 
### Flutter
 
#### Profiling
#### Samuel Charry:
I timed each step of the map load with Stopwatch and checked the app with Flutter DevTools.
 
The slow part was the network, not the computation:
 
| Step | Time |
|:---|:---:|
| Network  | ≈ 1823 ms |
| Computation| ≈ 3 ms |
 
Developer logs: 21 requests and the time of each step.
 
DevTools — Performance: while the map reloads, the app stays at 120 FPS, with frames of about 3 ms and no slow frames.
 
<p align="center">
  <img width="958" height="824" alt="Screenshot 2026-11-17 at 11 47 02 AM" src="https://github.com/user-attachments/assets/33c9311d-a8c1-4f3a-bf42-5618434c5c77" />
</p>
<p align="center">
  <img width="951" height="439" alt="Screenshot 2026-11-17 at 11 50 29 AM" src="https://github.com/user-attachments/assets/24c41b42-554a-4ef8-8175-b9ee8dc53207" />
</p>
#### Micro-optimizations
#### Samuel Charry:
1. Request both weeks at the same time.
Before, for each school, last week's requests started only after this week's requests had finished. Now all days of both weeks go in a single Future.wait.
 
```dart
// Before: two waits in a row per school
 
'thisWeek': await Future.wait([for (final day in days) _students(id, day)]),
'lastWeek': await Future.wait([for (final day in lastWeek) _students(id, day)]),
 
// After: one wait for all days
 
final lists = await Future.wait([for (final day in asked) _students(id, day)]);
```
 
2. Skip future days.
Days of this week that have not happened yet have no attendance, so they are no longer requested.
 
**Result**
 
| | Before | After |
|:---|:---:|:---:|
| Requests | 30 | 21 |
| Network time | ≈ 1823 ms | ≈ 775 ms |
 
The map now loads ≈57% faster.
 
---
 
## 6. Ethics video
 