 ENAd Móvil — Sprint 4

## Contents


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


### 2.2 Special features




## 3. Business Questions


| BQ | Type | Question / purpose | Kotlin owner and evidence | Flutter owner and evidence |
|---|---|---|---|---|
| 1 | T1 | What percentage of grouping sessions takes more than 24 hours to sync or ends in error?<br>Find delivery failures. | Sebastián Rodríguez<br>[#21][K21] | Juan Triviño<br>[#24][F24], [#40][F40] |
| 2 | T1 | What percentage of attendance marks conflicts between devices, by institution, connectivity and platform?<br>Find competing attendance writes. | Santiago Quiroz<br>[#50][K50] | Samuel Charry<br>[#44][F44] |
| 3 | T2 | How many times has this teacher opened the app this week?<br>Show personal usage. | Santiago Quiroz<br>[#22][K22] | Juan Triviño<br>[#24][F24], [#40][F40] |
| 4 | T2 | Which of this teacher's attendance marks were not applied, and what value was kept for each student?<br>Review rejected marks. | Santiago Quiroz<br>[#50][K50] | Samuel Charry<br>[#19][F19] |
| 5 | T2 | How many days have passed since each student's last assessment in each subject?<br>Find students who need reassessment. | Sebastián Rodríguez<br>[#78][K78] |  |
| 6 | T2 | How many students has the teacher assessed in each subject?<br>Show assessment coverage. | Mateo Cante<br>Earlier code: Santiago Quiroz [#33][K33] | Isabela Mantilla<br>[#50][F50] |
| 7 | T3 | How long does a teacher take to classify 25 students?<br>Simplify classification. | Mateo Cante<br>[#24][K24] | Isabela Mantilla<br>[#26][F26] |
| 8 | T3 | Do well-lit, steady photos recognize more rows and fail less? How many use auto capture?<br>Evaluate capture assistance. | Mateo Cante<br>[#71][K71] | Isabela Mantilla<br>[#38][F38] |
| 9 | T3 | What share of scanned rows does the teacher edit or delete, and which field is corrected most?<br>Improve OCR and review. | Mateo Cante<br>[#82][K82] | Isabela Mantilla<br>[#38][F38] |
| 10 | T3 | At which tutorial steps do teachers leave most, and which optional steps do they skip?<br>Improve tutorial steps. | Santiago Quiroz<br>[#87][K87] | Samuel Charry<br>[#44][F44]; needs backend [#24][B24] |
| 11 | T4 | Which activity is used most?<br>Prioritize activity content. | Mateo Cante<br>Admin integration: Santiago Quiroz [#48][K48] | Isabela Mantilla<br>[#25][F25] |
| 12 | T4 | For each grade, how many assessments does each subject have, and which is used least?<br>Support underused subjects. | Sebastián Rodríguez<br>[#74][K74] | Isabela Mantilla<br>[#33][F33] |
| 13 | T5 | Given the subject and class size, which grouping method is the teacher most likely to choose?<br>Suggest a grouping method. | Sebastián Rodríguez<br>[#26][K26] | Juan Triviño<br>[#10][F10], [#15][F15], [backend #8][B8] |
| 14 | T5 | Which teachers may stop using the app soon, based on declining weekly opens, so the app can encourage them to return?<br>Offer a return-to-task reminder. | Sebastián Rodríguez<br>[#93][K93] | Juan Triviño<br>[#39][F39] |


