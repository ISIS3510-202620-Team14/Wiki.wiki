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
| Delivery | Evidence | Status |
|---|---|---|
| Attendance conflicts, BQ 7 and BQ 8 | [PR #50](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/50), [backend PR #15](https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/15) | Merged into main |
| Multi-page scanner on a thread pool | [PR #53](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/53) | Merged into main |
| LRU cache of scanned page thumbnails | [PR #64](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/64) | Merged into main |
| Guided help aligned with Flutter | [PR #66](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/66) | Merged into main |
| Next step on Today (SF #10) | [PR #70](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/70) | Merged into main |
| BQ 10, scan quality | [PR #71](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/71), [backend PR #17](https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/17) | Merged into main |
| BQ 12, assessments by subject and grade | [PR #74](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/74), [backend PR #18](https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/18) | Merged into main |
| Offline notices in Attendance | [PR #77](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/77) | Merged into main |
| Days since the last assessment | [PR #78](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/78) | Merged into main |
| BQ 9 usage summary (Kotlin parity) | [PR #80](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/80) | Merged into main |
| Blank screen when navigating back twice | [PR #81](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/81) | Merged into main |
| BQ 11, scan review | [PR #82](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/82), [backend PR #20](https://github.com/ISIS3510-202620-Team14/firebase_backend/pull/20) | Merged into main |
| Private files for offline lists | [PR #83](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/83) | Merged into main |
| Parallel startup on Today | [PR #85](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/85) | Merged into main |
| Duplicate students in the scanner and BQ 13 | [PR #86](https://github.com/ISIS3510-202620-Team14/front_end_kotlin/pull/86) | Open for review |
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
| Santiago Quiroz | BQ 7 (Type 1), BQ 8 (Type 2), BQ 13 (Type 3), BQ 9 Kotlin parity | Attendance offline, conflicts between devices, app opens, activities, roster scan | SharedPreferences for the attendance sync and the guide usage | Multi-page scanner on a dedicated thread pool, `async` in Mis datos | LRU cache of scanned page thumbnails |
| Sebastian Rodriguez | BQ 12 (Type 4) | Groups offline, context catalog, hours, saved student lists | Room `EnadDatabase`, private files for offline lists | WorkManager sync, parallel startup on Today | LRU cache for admin reports |
| Mateo Cante | BQ 10 (Type 3), BQ 11 (Type 3) | Classification offline | WorkManager input data | Classification worker | |
 
### Flutter subgroup
 
| Member | BQ Sprint 3 | Eventual connectivity | Local storage | Multi-threading | Caching |
|---|---|---|---|---|---|
| Samuel Charry | Row 9 / BQ04 tutorials, Flutter parity for rows 7–8 / BQ15–BQ16, BQ 13 Flutter view (pending) | F01 session, F04 scan, F05 attendance, F10 hours, NF1 shared queue and Android worker | Drift/SQLite, migration, conflict review | NF3: two scanner jobs, compute parser, four independent uploads and queue lease | Durable downloaded records and hours fallback |
| Isabela Mantilla | Pending | Subject screens (pending) | Pending | Pending | Pending |
| Juan Triviño | Flutter parity for rows 1 and 3 / BQ02 grouping sync and BQ06 weekly opens; F11 context-aware suggestions | Grouping sessions, app opens, F11 offline suggestion, admin reports | SharedPreferences stores for grouping sessions, app opens and day context | Single in-flight send and serialized store writes | NF4 in-memory LRU cache for admin reports |␍