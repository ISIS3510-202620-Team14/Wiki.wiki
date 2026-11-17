# ENAd Móvil — Sprint 4


## Team

| Kotlin team | Flutter team |
|---|---|
| Santiago Quiroz [SantiagoKiki](https://github.com/SantiagoKiki) | Samuel Charry [SamuelCharry](https://github.com/SamuelCharry) |
| Sebastián Rodríguez [SebasRodriT](https://github.com/SebasRodriT) | Juan Triviño  [Juanesillo](https://github.com/Juanesillo) |
| Mateo Cante [mateo-1046](https://github.com/mateo-1046) | Isabela Mantilla [imantilla20](https://github.com/imantilla20) |

## 1. Value proposition


## 2. Features by sprint


## 3. Business questions

| BQ | Type | Question / purpose | Kotlin contributor | Flutter contributor |
|---|---|---|---|---|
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

## 4. New Things

### New business question per teammate

 BQ | Type | Question / purpose | Kotlin contributor | Flutter contributor |
|---|---|---|---|---|
| 15 | T2 | What attendance percentage did each institution have each day this week, and which one dropped the most compared to last week?<br>how the admin at a glance where attendance is falling|-----| Samuel Charry |

### New view

Samuel Charry

<img width="365" height="756" alt="Screenshot 2026-11-17 at 9 41 09 AM" src="https://github.com/user-attachments/assets/5e79f7ea-f55a-493e-a91c-e6fd17f18e21" />

### New feature per teammate in your app

 FT |   purpose | Kotlin contributor | Flutter contributor |
|---|---|---|---|
| -- |   the admin portal now shows, in a color grid, the attendance percentage of every institution for each day of the current week (green ≥85%, amber 70–85%, red <70%), with the lowest-attendance schools frist |-----| Samuel Charry |

#### multi-threading/concurrency

for the BQ 15 and Samuels new view 

I use concurrency with Future.wait to make many requests at the same time, a bunch of GETS:<br>`[`<br>&nbsp;&nbsp;`{name: "I.E.R. La Esperanza", thisWeek: [lista lun, lista mar, ...], lastWeek: [...]},`<br>&nbsp;&nbsp;`{name: "Demostración Samuel", thisWeek: [...], lastWeek: [...]},`<br>&nbsp;&nbsp;`{name: "rogelio", ...},`<br>`]`<br>and multithreading with `compute` to run the heavy calculation on another thread, so the user interface never freezes. 

#### local storage

#### caching

#### eventual connectivity strategy FOR EVERY FEATURE :(



## 5. Micro-optimizations and profiling




## 6. Implementation strategies



## 7. Real-device testing and reviewer access



## 8. Repository evidence

