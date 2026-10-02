# BQ 4 and analytics pipeline — Samuel Charry

The original question asks what percentage of teachers use the activity library instead of creating their own activities. The current Flutter view measures planned activities for the signed-in teacher. It does not calculate a percentage of teachers across the app.

This is a Type 2 question because the answer appears in the teacher's Activities view. The teacher can see which source they use more often and decide whether to explore the library or make a new activity.

When a teacher plans an activity, `ActivityCreator` records an `activity_selected` event. The event contains `source` as `library` or `custom`. `AnalyticsService` saves the event in Firestore with the teacher ID and also sends it to Firebase Analytics.

`ActivitiesViewModel` asks Firestore for the two counts for the current teacher. It divides each count by the total number of planned activities and shows the rounded percentages in `ActivitiesView`. When the total is zero, the view shows zero instead of dividing by zero. The period is the full event history currently available.

```mermaid
flowchart LR
  A[Plan activity] --> B[activity_selected event]
  B --> C[Firestore events]
  C --> D[Count library and custom]
  D --> E[Activities view]
```

The implementation is in [ActivityCreator](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/factories/activity_creator.dart), [AnalyticsService](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/services/analytics_service.dart), [ActivitiesViewModel](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/viewmodels/activities_viewmodel.dart), and [ActivitiesView](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/views/activities_view.dart).

The diagram shows the implemented Flutter path. This path needs a connection to write and read Firestore events. The current Flutter client does not store these events in a local outbox.
