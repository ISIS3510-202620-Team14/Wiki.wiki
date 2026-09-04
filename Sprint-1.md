# Table of Contents
1. [Micro Sprints](#micro-sprints)
2. [Deliverables — Quick Links](#deliverables--quick-links)
3. [Revenue Model](#revenue-model)
4. [Value proposal](#value--proposal)
5. [Quality Scenarios](#quality-scenarios)
6. [Ethics Video](#ethics-video)
7. [Kanban Board / Project](#kanban-board--project)
8. [Deliverable](#deliverable)

# Micro Sprints
| Micro Sprint | Page | Dates |
| --- | --- | --- |
| MS1 | [MS1 ‐ App report](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS1-%E2%80%90-App-report) | August 29th, 2026 |
| MS2 | [MS2](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS2) | August 15th, 2026 |
| MS3 | [MS3](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS3) | August 22nd, 2026 |
| MS4 | [MS4](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS4) | August 29th, 2026 |

# Deliverables
- [MS1 ‐ App report](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS1-%E2%80%90-App-report)
- [MS2 — Problem selection, interviews, journey maps, brainstorming, low-fi prototype](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS2)
- [MS3 — Empathy maps, personas, solution description](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS3)
- [MS4 — PAS, Context Canvas, Business Questions, VD Map](https://github.com/ISIS3510-202620-Team14/Wiki/wiki/MS4)

# MS4
## VD Map
# Revenue Model






# Value proposal
<img width="900" height="506" alt="High (very easy to reach) Medium Low (hard to reach) Key necessity" src="https://github.com/user-attachments/assets/56e2fee3-305e-4859-8cc7-e9cf7cc51979" />



# Quality Scenarios



| # | Scenario name | Quality Attributes | App status and context | Changes in the context | System reaction |
|---|---|---|---|---|---|
| 1 | Internet connection is lost while recording student progress | Eventual connectivity, resilience, availability, data integrity | A teacher is evaluating students and registering their Mathematics or Reading level. The phone currently has internet access. | While the teacher saves the level of a student, the internet connection is suddenly lost.  | The evaluation is saved locally and the teacher receives a clear confirmation such as “Saved on this device”. The teacher can continue evaluating other students normally. The record is marked as pending and is sent automatically or manually when connectivity is restored. |
| 2 | Connectivity returns while the teacher continues working | Eventual connectivity, data integrity, resilience, GUI responsiveness  | The teacher has been working offline and several attendance, evaluation and session records are pending. | Internet connectivity returns while the teacher is still entering new information. The application starts sending pending records at the same time. | Synchronization happens in the background without blocking the current task. New records continue to be saved locally. Already synchronized records are not duplicated, and the interface updates the pending-record count without interrupting the teacher. |
| 3 | The operating system kills the app because of memory pressure | Performance, resilience, availability, data integrity | he teacher is using ENAd on a low-end Android phone. Other applications are also open and the teacher is halfway through an attendance list.  | Android detects memory pressure and closes ENAd while it is in the background. | When ENAd is opened again, the teacher returns to a recoverable state. Attendance selections already made are preserved locally, and the app does not require the teacher to restart the complete task. |
| 4 | The phone is almost out of storage | Resilience, availability, data integrity, usability | The teacher has accumulated offline evaluations, attendance records, sessions and pending synchronization data on the device. | The phone has very little free storage available and a new record needs to be saved. | The app detects the storage problem before losing information. It warns the teacher using simple language, preserves already stored records, avoids corrupting the local database and indicates what action is needed. |
| 5 | The teacher has very low battery during class | Energy efficiency, performance, availability, usability | The teacher is using ENAd during several consecutive classes on a low-end phone without easy access to a charger. | Battery level becomes critically low while the teacher is evaluating students. | ENAd continues supporting essential tasks while minimizing unnecessary background processing, animations and network activity. Pending synchronization can be postponed while local records remain safe. |
| 6 | The teacher uses the app under strong sunlight or very low screen brightness | Accessibility, usability, GUI readability | A teacher is using the phone outdoors or in a classroom with difficult lighting conditions. | Screen visibility becomes poor because of direct sunlight, low brightness or environmental lighting changes. | Information remains readable through high contrast, sufficiently large text and clear icons. Important states never depend only on color; for example, “✓ Saved”, “Pending” or “Without level” include text or icons. |
| 7 | A blind or low-vision user uses ENAd | Accessibility, usability | A teacher or educational collaborator navigates ENAd using Android TalkBack or another screen reader. | The user accesses lists, buttons, tabs, levels and form fields without relying on the visual interface. | Interactive elements have meaningful accessibility labels, logical focus order and appropriate roles. Student name and student number are read correctly, selected levels are announced, and actions can be completed without depending on color or visual position. |
| 8 | A teacher uses the phone with one hand while managing the class | Usability, accessibility, GUI responsiveness | The teacher is standing and interacting with students while taking attendance using one hand. | The teacher needs to quickly mark several children as present or absent without precise gestures. | Main controls have large touch targets, list rows are easy to tap and attendance does not require confirmation dialogs for every child. The interface avoids hidden gestures and minimizes the number of steps required. |
| 9 | The teacher opens a very large student list | Performance, GUI responsiveness, usability | A teacher needs to search or browse students in a large school group while using a low-end device. | The student list contains significantly more records than the usual class size. | The list loads progressively and remains scrollable without freezing. Search by student name or number remains responsive, and the interface does not load unnecessary heavy media or components. |
| 10 | Several days of offline data must be uploaded at once | Scalability, performance, eventual connectivity, resilience | A rural school has had no internet connection for several days. Multiple teachers have accumulated attendance, evaluations, sessions and group changes locally. | Connectivity becomes available again and a large number of pending records must be sent to the server. | The application sends data in controlled batches instead of trying to upload everything at once. Successful records are marked as sent, failed ones remain pending, and a temporary failure does not force the whole upload process to restart. |
| 11 | Many schools synchronize at the same time | Scalability, availability, performance | The central platform serves multiple schools. Connectivity becomes available in a region after an outage or during a common synchronization period. | Many devices start uploading evaluations and attendance records almost simultaneously. | The backend handles concurrent requests without becoming unavailable. Requests can be queued or throttled when necessary, and clients retry safely without creating duplicate records. |
| 12 | The server is unavailable during synchronization | Availability, resilience, eventual connectivity | The teacher has internet access and ENAd begins sending locally stored records. | The ENAd server, Firebase service or backend temporarily becomes unavailable. | The application does not delete local records. Pending information remains on the device, synchronization is retried later, and the teacher sees a non-alarming message such as “We couldn't send it yet. Your data is still saved.” |

# Ethics Video

Link: 

# Kanban Board / Project


Link: [Projects tab](https://github.com/ISIS3510-202620-Team14/Wiki/projects)

# Deliverable


