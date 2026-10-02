# Samuel Charry — architecture and design patterns

## Architecture pattern: MVVM in authentication

The Flutter authentication screens use MVVM. `LoginView` and `RegisterView` display form state and user actions. Their `ChangeNotifier` ViewModels validate input, expose loading and error states, and delegate the request to `AuthApi`. `AuthApi` calls the `register` and `login` Cloud Functions and opens the Firebase session with the returned custom token. `AuthGate` observes authentication state and shows either the login screen or `HomeShell`.

```mermaid
classDiagram
direction LR
class LoginView {
  <<View>>
  +build(context)
}
class RegisterView {
  <<View>>
  +build(context)
}
class LoginViewModel {
  <<ViewModel>>
  +isLoading: bool
  +error: String
  +login()
}
class RegisterViewModel {
  <<ViewModel>>
  +isLoading: bool
  +error: String
  +register()
}
class AuthApi {
  <<Service>>
  +changes: Stream~User~
  +login(email, password)
  +register(name, email, password)
  +logout()
}
class AuthGate {
  <<View>>
  +build(context)
}
class FirebaseAuth {
  <<Firebase SDK>>
}
class HomeShell {
  <<View>>
}
LoginView --> LoginViewModel : observes state
RegisterView --> RegisterViewModel : observes state
LoginViewModel --> AuthApi : requests login
RegisterViewModel --> AuthApi : requests registration
AuthApi --> FirebaseAuth : opens session
AuthGate --> AuthApi : observes changes
AuthGate --> LoginView : signed out
AuthGate --> HomeShell : signed in
```

**Rationale:** the UI does not implement HTTP or token handling. Form behavior stays in each ViewModel, while the shared service manages authentication. This keeps the screens simple and makes the login and registration flows easier to change independently.

**Implementation:** [`login_view.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/views/login_view.dart), [`register_view.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/views/register_view.dart), [`login_viewmodel.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/viewmodels/login_viewmodel.dart), [`register_viewmodel.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/viewmodels/register_viewmodel.dart), [`auth_api.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/services/auth_api.dart), and [`auth_gate.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/views/auth_gate.dart).

## Design pattern: Factory Method for planned activities

`ActivityCreator` defines the factory method `createActivity()` and the common `plan()` flow. `LibraryActivityCreator` creates a `LibraryActivity` from a library template; `CustomActivityCreator` creates a `CustomActivity` from the teacher's input. Both products implement `Activity`. The shared `plan()` flow records the `activity_selected` event with the source (`library` or `custom`), which supports BQ #4.

```mermaid
classDiagram
direction LR
class ActivityCreator {
  <<abstract creator>>
  -analytics: AnalyticsService
  +createActivity() Activity
  +plan() Activity
}
class LibraryActivityCreator {
  +template: ActivityTemplate
  +createActivity() Activity
}
class CustomActivityCreator {
  +title: String
  +subject: String
  +minutes: int
  +createActivity() Activity
}
class Activity {
  <<abstract product>>
  +source: ActivitySource
  +toEventParams() Map
}
class LibraryActivity {
  +templateId: String
  +source: ActivitySource
}
class CustomActivity {
  +source: ActivitySource
}
class ActivitiesViewModel {
  +planFromLibrary(template)
  +createCustom(title, minutes)
}
class AnalyticsService {
  +log(name, params)
}
LibraryActivityCreator --|> ActivityCreator
CustomActivityCreator --|> ActivityCreator
LibraryActivity --|> Activity
CustomActivity --|> Activity
LibraryActivityCreator ..> LibraryActivity : creates
CustomActivityCreator ..> CustomActivity : creates
ActivitiesViewModel --> ActivityCreator : calls plan()
ActivityCreator --> AnalyticsService : logs activity_selected
```

**Rationale:** library and custom activities share the same planning and event-recording flow, while each creator handles its own construction details. A new activity source can provide another creator without duplicating the shared flow.

**Implementation:** [`activity_creator.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/factories/activity_creator.dart), [`activity.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/models/activity.dart), [`activities_viewmodel.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/viewmodels/activities_viewmodel.dart), and [`analytics_service.dart`](https://github.com/ISIS3510-202620-Team14/front_end_flutter/blob/main/lib/services/analytics_service.dart).

**Responsible:** Samuel Charry.
