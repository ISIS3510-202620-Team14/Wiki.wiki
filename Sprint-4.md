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
| 15 | T2 | What attendance percentage did each institution have each day this week, and which one dropped the most compared to last week?<br>Show the admin at a glance where attendance is falling. |-----| Samuel Charry |

### New view
#### Samuel Charry:
<p align="center">
  <img width="365" height="756" alt="Screenshot 2026-11-17 at 9 41 09 AM" src="https://github.com/user-attachments/assets/5e79f7ea-f55a-493e-a91c-e6fd17f18e21" />
</p>

### a) New feature per teammate in your app
| FT | purpose | Kotlin contributor | Flutter contributor |
|:---:|---|---|---|
| -- |   **Attendance Map:** a new admin view, opened from the "Weekly attendance" card in the Summary. It shows, in a color grid, the attendance percentage of every institution for each day of the current week: green ≥85%, amber 70–85%, red <70%. It shows the lowest-attendance schools first |-----| Samuel Charry |

### b) multi-threading/concurrency
#### Samuel Charry:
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
#### Samuel Charry:
**App-specific files.** The admin can save the map as a text report inside the app. The "Reportes guardados" screen lists all the reports. Each one opens without internet and can be shared or deleted.

### d) caching
#### Samuel Charry:
**Cache then network.** When the map opens, the last saved map shows right away with "Actualizando…". At the same time the app asks the network. When the answer arrives, the map updates by itself and shows "Conectado".

### e) eventual connectivity strategy FOR EVERY FEATURE
#### Samuel Charry:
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
  <img width="300" alt="Screenshot 2026-11-17 at 11 11 50 AM" src="https://github.com/user-attachments/assets/9c585b8d-fc0a-4f57-ad34-88cb0646fbed" />
</p>

- **Without internet:** the app shows the last saved copy with the notice "Sin conexión · datos guardados".

<p align="center">
  <img width="300" alt="Screenshot 2026-11-17 at 11 12 56 AM" src="https://github.com/user-attachments/assets/9bda1f4c-d2c1-48ec-9ebd-0ce590046e41" />
</p>

- **When the internet comes back:** the map reloads by itself and the notice changes back to "Conectado".

SAME SS ON TOP OF Without internet

---

## 5. Micro-optimizations and profiling

### Profiling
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
  <img width="958" height="824" alt="Screenshot 2026-11-17 at 11 47 02 AM" src="https://github.com/user-attachments/assets/33c9311d-a8c1-4f3a-bf42-5618434c5c77" />
</p>

<p align="center">
  <img width="951" height="439" alt="Screenshot 2026-11-17 at 11 50 29 AM" src="https://github.com/user-attachments/assets/24c41b42-554a-4ef8-8175-b9ee8dc53207" />
</p>

### Micro-optimizations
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
