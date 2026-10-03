# Sprint 2 – App Implementation

## 1. Sprint 2 Overview

Sprint 2 focused on the implementation of BreakLoop, transforming the concepts and designs developed during Sprint 1 into a functional mobile application. During this sprint, the team implemented the application's core functionalities using Flutter and Kotlin and developed the analysis pipeline required to collect, process, and analyze user data. The implementation was guided by the business questions and the functional and architectural requirements established for the application.

The implemented solution includes features related to phone sensors, user authentication, Type 2 business questions, context aware interactions, smart features, and external services. Additionally, the team implemented the application views, the proposed architecture, architectural and design patterns, and the analysis components needed to support the implemented business questions. Each team member made specific contributions to the functionality, business questions, architecture, design patterns, and application views.

### 1.1 Team and Platforms

<div align="center">

| Member | Platform |
| :---: | :---: |
| Sara González | Kotlin |
| Juan Felipe Camelo | Kotlin |
| Valentina Jiménez | Kotlin |
| Hernán Ramírez | Flutter |
| Pablo Ramírez | Flutter |
| Laura Muñoz | Flutter |

</div>

### 1.3 Individual Responsibility Matrix

<div align="center">

| Member | Platform | Architectural pattern | Design patterns | Views | Functionalities |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Sara González | Kotlin | MVVM | Strategy<br>Observer | Progress & Statistics View<br>Offline Activities View<br>Activity Detail View | Context-Aware Functionality<br><br>Type 2 BQ: Screen-Time Reduction Progress (BQ3) |
| Juan Felipe Camelo | Kotlin | MVVM | State <br> Repository | Login, Sign-up, Recover Password, Home (V1) | Account Authentication; Daily Screen-Time Goal |
| Valentina Jiménez | Kotlin | MVVM | Repository <br> Adapter | Focus View <br> Detailed Statistics View | Backend / External Service Connection<br><br>Phone-checking behavior detection |
| Hernán Ramírez | Flutter | MVVM | State <br> Repository | Login, Sign-up, Recover Password, Home | User Authentication,<br> Smart-feature (personalized objectives) |
| Pablo Ramírez | Flutter | MVVM | Observer<br>[Pattern 2] | Progress & Statistics View<br>[V2] | BQ2 Screen-Time Reduction Progress<br><br>Context-Aware Functionality |
| Laura Muñoz | Flutter | MVVM | Adapter<br>Repository | Detailed Statistics View<br> Focus View  | Phone-checking behavior detection<br><br>Backend / External Service Connection |


</div>

## 2. Business Questions

### 2.1 Implemented Business Questions

<div align="center">

| Responsible | Platform | Business Question | Type | Rationale |
|:---:|:---:|:---:|:---:|:---:|
| Sara González | Kotlin | Which categories of suggested offline activities have the highest acceptance rate among users? | Type 4 | This BQ uses the activity logs produced by the context-aware recommendations. Knowing which categories (Move, Create, Relax, Socialize) users accept most often reveals aggregated preferences that can improve the recommender weights and, in a privacy-preserving form, could be valuable to organizations that offer related offline activities, supporting the partnership revenue model from Sprint 1. |
| Juan Felipe Camelo | Kotlin  | How much remaining screen time does the user have available today, based on their defined daily goal? | Type 2 | It gives the user an immediate, clear and visible number on the Home screen: how much of today's allowance is used and how much is left. It is the direct, per-day complement of BQ3, which measures the weekly reduction. |
| Valentina Jiménez | Kotlin  | How much does Focus Mode help users maintain uninterrupted study or work sessions?| Type 2 | Focus Mode helps users maintain uninterrupted study or work sessions by providing a dedicated focus timer that encourages users to stay in a session without switching to distracting activities. Its effectiveness can be evaluated by measuring the percentage of Focus sessions completed without interruption, the average duration of uninterrupted sessions, and the number of sessions abandoned before completion. |
| Hernán Ramírez | Flutter  | BQ | T  | [Why this BQ was selected] |
| Pablo Ramírez | Flutter  | How much does users' weekly screen time decrease after using the app's interventions?| Type 2  | [Why this BQ was selected] |
| Laura Muñoz | Flutter  | What percentage of active users have devices without an accelerometer, and which device models and operating systems are affected? | Type 1 | This BQ was selected to measure the coverage and compatibility of the phone-checking detection feature. Since the feature relies on the device's accelerometer, identifying users whose devices lack this sensor helps determine how many active users can use the feature and which device models or operating systems may be affected. |

</div>


### 2.2 BQ Changes from Sprint 1

Por si alguien va a agregar otra :) 

| BQ | Change | Reason |
|---|---|---|
| BQ15 (new) | Added a new Type 2 question: "How much remaining screen time does the user have available today, based on their defined daily goal?" | The Sprint 1 list had no question about the daily goal, although View 1 (Home) already showed a screen-time card with "% vs. goal" and "remaining daily allowance". The new question makes that card answer a stated BQ. |

---

## 3. Implemented Functionalities and Views

### 3.1 Functionalities Overview

The application includes several functionalities that address different user needs and demonstrate the use of sensors, contextual information, intelligent features, authentication, and external services. The main functionalities developed by the team are summarized below.

<div align="center">

| Functionality | Description |
|:---:|:---|
| Sensor | Uses device sensors to collect information and support application functionality. |
| Type 2 BQ | Implements the required Type 2 BQ functionality defined for the project. |
| Context-aware | Adapts the application behavior based on contextual information about the user or device. |
| Smart Feature | Provides intelligent or automated behavior based on collected information or predefined conditions. |
| Authentication | Allows users to authenticate and access the application securely. |
| External Service / Backend | Stores Focus Session data locally and synchronizes unsynced sessions with the Firebase Firestore backend. |

</div>

### 3.2 Phone Sensor Feature
- **Functionality:** Phone-checking behavior detection
- **Sensor used:** Accelerometer
- **Views:** Detailed Statistics View
- **Responsible:** Valentina Jiménez / Laura Muñoz

**Description:**  
The functionality uses the phone's accelerometer to detect phone pickups based on changes in acceleration. When a pickup is detected, its timestamp is stored in the repository. The collected data is then processed to calculate daily phone pickups, the average time between phone checks, and the percentage of mindful and impulsive pickups. These results are displayed in the Detailed Statistics

**Justification:**  
This functionality helps users understand their phone-checking behavior beyond total screen time. By showing the number of daily pickups, the average interval between checks, and the estimated intentionality of pickups, BreakLoop provides users with information that can help them become more aware of their habits and make more intentional decisions about checking their phone.

### Evidence

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">
      <img width="350" alt="Kotlin sensor feature" src="https://github.com/user-attachments/assets/ac9a2e7f-0de1-4af2-8a96-28c05d1363ae" />
    </td>
    <td align="center">
      <img width="350" alt="Flutter sensor feature" src="https://github.com/user-attachments/assets/0d3fd029-0b4b-405b-aa09-11041a455b62" />
    </td>
  </tr>
</table>


### 3.3 Type 2 Business Question Feature

- **Functionality:** BQ2 Screen-Time Reduction Progress
- **Views:** Progress & Statistics View
- **Responsible:** Sara González / Pablo Ramírez

**Description:**  
This functionality addresses a Type 2 Business Question by showing users how much their weekly screen time has changed compared with their first week of use. The application uses the user's daily phone usage to calculate the average screen time of each week and compares the current week against that first week. The results are presented in the Progress & Statistics view, which displays the current weekly average, a chart with the screen time of each day, and a clear message such as "X% less than your first week". If the user has not allowed access to their usage data, the view explains why it is needed and guides them to enable it.

**Justification:**  
This functionality helps users know whether their screen time is really going down, instead of only seeing the time of a single day. By providing a clear comparison against their own starting point and a day-by-day view, BreakLoop allows users to become aware of their progress, notice which days increase their usage, and decide whether to keep or adjust their habits. It directly supports the main goal of the app, which is helping students reduce their screen time and maintain that change over time.

### Evidence

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">
<img width="350" height="871" alt="Screenshot 2026-10-03 at 3 46 03 AM" src="https://github.com/user-attachments/assets/44dd6046-8b87-403b-ba1a-7d076cb1a5bd" />

    </td>
    <td align="center">
      <img width="350"  alt="image" src="https://github.com/user-attachments/assets/24397764-e942-4291-ac0c-7d5e61039804" />
    </td>
  </tr>
</table>


### 3.4 Context-Aware Feature

- **Functionality:** Context-Aware Offline Activity Recommendations
- **Contextual information used:** time of day, weekday/weekend, available time selected by the user, current weather (approximate location), user interests, and recently completed activities
- **Views:** Offline Activities View, Activity Detail View
- **Responsible:** Sara González / Pablo Ramírez

**Description:**
At the top of the Offline view, a "Suggested for right now" card recommends the single best offline activity for the user's current situation. The user selects how much time they have (5, 15 or 30 minutes), and BreakLoop builds a snapshot of the current context: time of day and day type from the device clock, current weather from the Open-Meteo API using the phone's approximate location, the interests the user selected, and the activities they completed recently.

Each activity in the catalog is first filtered by hard rules: activities longer than the available time are excluded, and outdoor activities are excluded when it is raining, snowing, or at night. The remaining activities are scored by a set of weighted rules (interest match, weather fit, time-of-day fit, how well the duration uses the available time, and a penalty for repeating a recent activity). The highest-scoring activity is shown together with the reason it was chosen (for example, "Matches your interests · Fits your 15 min").

Tapping the suggestion or any activity in the list opens the Activity Detail view, where the user can start a timer and log the activity. Each started and completed activity is stored with the context in which it happened, and recent activities feed back into the next recommendation.

**Justification:**
Interviews identified boredom and unstructured time as key triggers for excessive phone use. A generic list of alternatives is easy to ignore, while a suggestion that fits the exact moment (no outdoor walk when it rains, nothing longer than the time available) is more likely to be accepted. This allows BreakLoop to address not only the behavior of reaching for the phone but also what users can do instead, which is the core of the value proposition.

**Quality scenarios covered:**
- **Q1:** a suggestion appears in under 3 seconds (weather lookup is capped at 2.5 s) and can be started in 2 taps.
- **Q2:** without internet, suggestions still come from the catalog bundled in the app, with an "Offline-based" label and no error.
- **Q8:** a new user with no history or interests still receives suggestions, because rules without data contribute a neutral score.

**Known limitations:** the interest-selection screen (ONB-05) and syncing activity logs to Firestore are planned for the next sprint. If the user leaves the detail view while the timer runs, the session is not recovered.
### Evidence

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">
<img width="350" alt="Screenshot 2026-10-03 at 3 38 06 AM" src="https://github.com/user-attachments/assets/654920c2-f603-476a-a237-bb1191b1b370" />
    </td>
    <td align="center">
      <img width="350" alt="offline" src="https://github.com/user-attachments/assets/9aca3dfb-454a-41bc-bbab-20153c5e4df9" />
    </td>
  </tr>
</table>

### 3.5 Smart Feature

- **Functionality:** Daily Screen-Time Goal
- **Business Question:** BQ15 – How much remaining screen time does the user have available today, based on their defined daily goal?
- **Responsible:** Juan Felipe Camelo
- **Backlog IDs:** STA-01, GOAL-04 (manual goal only), GOAL-05 (current streak only), SET-04

**Description:** The Home screen shows a card with today's screen time. The user taps the gear icon on the card to set a personal daily goal in hours and minutes. Once a goal exists, the card shows the percentage of the goal already used and the time remaining, and changes color with the situation: green while under 80 % of the goal, orange from 80 % to 100 %, and red once the goal is exceeded. If no goal is set, the card invites the user to set one.

Two related behaviors use the same calculation:

- **Goal-exceeded notification.** When today's screen time passes the goal, the phone posts one notification saying how far over the goal the user is, even if BreakLoop is closed. A background task checks this about every 15 minutes and when the app opens. The notification is sent at most once per day, and again if the user changes the goal.
- **Streak.** The top bar shows how many consecutive completed days ended at or under the goal. It drops to 0 when today exceeds the goal.

**Justification:** The persona sets screen-time limits but extends them once she reaches the cap. Showing the remaining allowance before the limit is reached, and warning at 80 %, gives her the information while she can still act on it. The notification covers the case where she is in another app and never opens BreakLoop.

**Evidence:**

**Kotlin:**

| On track | Near the limit | Goal exceeded |
|---|---|---|
|<img alt="time_left_timer_green" src="https://github.com/user-attachments/assets/ea471c1d-7063-4106-beff-76fd59fec116" />|<img alt="time_left_timer_yellow" src="https://github.com/user-attachments/assets/a76a1e51-4019-426e-a85b-7b3ffc7cf1b2" /> |<img alt="time_left_timer_red" src="https://github.com/user-attachments/assets/19b7f9c8-3334-4cd5-a893-39bab23d981b" />|

| Goal configuration | Notification |
|---|---|
|<img alt="set_goal" src="https://github.com/user-attachments/assets/89872ddf-f304-4a4e-96dd-176905a5b4f6" />|<img alt="notification" src="https://github.com/user-attachments/assets/c2ceae2f-d443-467b-8b8f-34765434f031" />|


**Kotlin:**

### 3.6 Authentication

- **Functionality:** User Authentication
- **Views:** Login / Authentication View
- **Responsible:** Juan Felipe Camelo / Hernán Ramírez

**Description:**  
This functionality allows users to [create an account / log in / log out / etc.]. The application [briefly explain how authentication works, e.g., validates credentials and maintains the user's session].

**Justification:**  
Authentication allows the application to identify each user and provide a personalized experience. It also helps protect user-specific information and ensures that features associated with the user's account can be accessed appropriately.

### Evidence

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">
      <img width="350" alt="login" src="https://github.com/user-attachments/assets/ae2bffa3-38d7-42d2-8502-aea02387f11c" />
    </td>
    <td align="center">
      <img width="350" alt="image" src="https://github.com/user-attachments/assets/040370e4-deaf-4490-9112-07a0a0439588" />
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">
      <img width="350" alt="sign_up" src="https://github.com/user-attachments/assets/af558d37-183e-489f-b28b-b2034ffba7fa" />
    </td>

    <td align="center">
      <img width="350" alt="image" src="https://github.com/user-attachments/assets/040370e4-deaf-4490-9112-07a0a0439588" />
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center"> 
      <img width="350" alt="ask_for_recovery" src="https://github.com/user-attachments/assets/51bfee25-f06a-4276-9ca7-2e68ab302622" />
    </td>

    <td align="center">
      <img width="350" alt="image" src="https://github.com/user-attachments/assets/040370e4-deaf-4490-9112-07a0a0439588" />
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">      
      <img width="1550" height="952" alt="email_for_recovery" src="https://github.com/user-attachments/assets/9373e5cf-566b-4c83-9537-603381fd0527" />
    </td>

    <td align="center">
      <img width="350" alt="image" src="https://github.com/user-attachments/assets/040370e4-deaf-4490-9112-07a0a0439588" />
    </td>
  </tr>
</table>


### 3.7 External Service and Backend Connection

- **Functionality:** Focus Session Data Storage and Synchronization
- **External service / backend:** pring Boot Backend deployed on Google Cloud Run + Firebase Firestore
- **Views:** Focus Session View
- **Responsible:** Valentina Jiménez / Laura Muñoz

**Description:**  
This functionality connects the Android application with the BreakLoop backend deployed on Google Cloud Run. The Focus View sends completed or interrupted focus sessions to the backend, which stores the session information in Firebase Firestore. The application communicates with the backend through REST endpoints to save and retrieve focus session data, including the session duration, type, status, and XP earned.

**Justification:**  
Connecting the application to the backend allows focus session data to be persisted beyond the local device and associated with the user's account. This supports the Focus Mode functionality by enabling the application to store and retrieve session history, providing a foundation for tracking users' focus behavior and generating statistics over time.



### Evidence
| Kotlin | Flutter | Cloud Server |
|---|---|---|
| <img alt="imagen" src="https://github.com/user-attachments/assets/35f15e70-704c-479d-909f-d2112c881a69" width="150"/> | <img alt="imagen" src="https://github.com/user-attachments/assets/dce03199-d567-40b4-9ce2-74283641dbc4" width="200"/><br><img alt="image" src="https://github.com/user-attachments/assets/21f9fd83-84c2-4315-877f-eb9d6c81703a" width="200"/> | <img alt="imagen" src="https://github.com/user-attachments/assets/0b0dd5c7-988c-43e1-a89d-6701317ecea0" width="600"/> |
| <img alt="imagen" src="https://github.com/user-attachments/assets/5602c77e-582a-4eba-8b7d-c30c8fd028e8" width="200"/> | <img alt="imagen" src="https://github.com/user-attachments/assets/21c3144c-8c98-4ec2-9ffb-a2d0975e53ec" width="200"/> | |
---

## 4. Analytics Pipeline

### 4.1 Pipeline Diagram

![Analytics Pipeline Diagram](IMAGE_URL)

**Description:** 

**Rationale:** 

### 4.2 Data Sources

| Data Source | Platform(s) | Data Collected | Purpose (BQ) |
|---|---|---|---|
| Application Usage | Kotlin | Per-app foreground time and daily screen-time totals, derived from Android usage events; stored locally in Room (`app_usage`, `daily_usage_stats`) | Screen-time reduction progress (BQ3) |
| Offline Activities | Kotlin | Started and completed activities with source (recommended or browsed), XP, time of day, weather and available time; stored locally in Room (`activity_logs`) | Recommender history and BQ11 |
| Phone Sensor | [Platform] | [Data] | [Purpose / BQ#] |

| User Interactions (events) | [Platform] | [Data] | [Purpose / BQ#] |
| Device Telemetry | [Platform] | [Data] | [Purpose / BQ#] |
| [Source] | [Platform] | [Data] | [Purpose / BQ#] |

### 4.3 Data Processing

[Describe the transformations, calculations, aggregations, or preprocessing applied to the collected data, and where each step runs (on device, backend, or warehouse).]

### 4.4 Analytics Storage

- **Technology:** [Database / data warehouse / storage]

**Description:** [Explain what data is stored and how it is organized (collections, tables, partitions).]

**Rationale:** [Explain why this storage was chosen.]

### 4.5 Business Question Implementation

<!-- One row per implemented BQ (6 rows). Individual points: each member explains their own row. -->

| BQ | Platform | Responsible | Data Used | Analysis | Result / Visualization |
|---|---|---|---|---|---|
| BQ11 | Kotlin | Sara González | `activity_logs` (activityId, source, completedAt), joined with the activity catalog to obtain each category | For each category, acceptance = activities started from a suggestion (source = RECOMMENDED) and completed, divided by all recommended activities started in that category. Categories are ranked by this rate. | [Result / link] |
| BQ15 | Kotlin | Juan Felipe Camelo | Today's screen time (`daily_usage_stats.screenTimeMs`, local Room database) and the user's daily goal (`daily_goal_ms`, DataStore) | Remaining = goal − used; percentage = used ÷ goal; state: not set, on track (< 80 %), near limit (80–100 %), exceeded (> 100 %) | Home card with time used, % of goal and time left; notification when exceeded; streak badge in the top bar |
| [BQ#] | Kotlin | [Name] | [Data] | [Analysis] | [Result / link] |
| [BQ#] | Flutter | [Name] | [Data] | [Analysis] | [Result / link] |
| [BQ#] | Flutter | [Name] | [Data] | [Analysis] | [Result / link] |
| [BQ#] | Flutter | [Name] | [Data] | [Analysis] | [Result / link] |


---

## 5. Architectural Design

### 5.1 Overall Architecture

![Architecture Diagram](IMAGE_URL)

**Description:** 

**Rationale:**

### 5.2 Components Diagrams

#### 5.2.1 Kotlin App Components


#### 5.2.2 Flutter App Components


#### 5.2.3 Backend and Analytics Components

![Backend Components Diagram](IMAGE_URL)

**Description:**

**Rationale:**

### 5.3 Deployment Diagram

- **Responsible:** 

**Description:**

**Rationale:** 

### 5.4 Architecture Communication

---

## 6. Architectural Pattern

### 6.1 Model-View-ViewModel (MVVM)

The BreakLoop application follows the Model-View-ViewModel (MVVM) architectural pattern. This pattern was applied to both the Kotlin and Flutter implementations to provide a consistent structure for the application's functionalities and to separate the user interface from the application logic and data management.

The architecture is divided into three main components. The View is responsible for displaying the user interface and handling user interactions. The ViewModel acts as an intermediary between the View and the Model, managing the application state and the logic required to process user actions and update the interface. The Model is responsible for handling the application's data and the operations required to access or modify it.

In BreakLoop, each team member contributed to the implementation of this architecture through the development of their assigned functionalities and views. Although the specific components and classes vary between the Kotlin and Flutter implementations, both follow the same general separation between presentation, application logic, and data.

**Implementation:** 
The View interacts with its corresponding ViewModel rather than directly handling the application's main logic. The ViewModel processes the required operations and communicates with the data or Model layer when information needs to be retrieved, stored, or processed. This structure was used for functionalities such as user authentication, phone-checking behavior detection, screen-time reduction progress, context-aware features, and smart features.

**Responsibility:** 
The main responsibility of MVVM in BreakLoop is to separate the presentation logic from the user interface and data management. This allows changes to the interface to be made without modifying the underlying application logic and makes each functionality easier to organize and maintain.

**Rationale:**
MVVM was selected because BreakLoop contains several independent functionalities and views that need to interact with user and device data. Separating these responsibilities helps reduce the coupling between the interface and the underlying logic, making the application easier to maintain and extend. Additionally, applying the same architectural approach to both Kotlin and Flutter provides a consistent structure across the two implementations.

---

## 7. Design Patterns

<!-- One design pattern per member (6 total), each with a code snippet. -->

### 7.0 Summary

| **Pattern** | **Platform** | **Where it is used** | **Responsible** |
|---|---|---|---|
| Strategy | Kotlin | `RecommendActivityUseCase` and the `ScoringRule` implementations (`domain/recommendation/`) | Sara González |
| Observer | Kotlin | `StatsViewModel` (Room `Flow` → `combine` → `StateFlow`) and `StatsScreen` | Sara González |
| State | Kotlin | `GoalProgress`, `CalculateGoalProgressUseCase`, `ScreenTimeGoalCard`, `GoalExceededChecker` | Juan Felipe Camelo |
| [Pattern] | Kotlin | [Class / module] | [Name] |
| Adapter | Flutter | `SensorsPlusAccelerometerAdapter` and `IAccelerometerService` (`phone_check/`) | Laura Muñoz |
| Repository | Flutter | `FocusSessionRepository` and `PhoneCheckRepository` (`data/`) | Laura Muñoz |

### 7.1 Strategy – Kotlin

- **Pattern:** Strategy
- **Responsible:** Sara González

**Problem addressed:** The recommender has to combine several independent criteria (interests, weather, time of day, duration, repetition). Hard-coding them inside one function would make it difficult to add, remove or re-weight a criterion, and both apps must use exactly the same rules.

**Implementation:** Each criterion is a class that implements the `ScoringRule` interface, exposing its weight, the reason it contributes, and a score between 0 and 1. `RecommendActivityUseCase` receives the list of rules through its constructor and simply adds up `weight × score` for each candidate, without knowing which rules exist. The default set lives in `DefaultScoringRules`.

```kotlin
interface ScoringRule {
    val weight: Double
    val reason: ReasonTag?
    fun score(activity: OfflineActivity, context: ContextSnapshot): Double
}

class RecommendActivityUseCase(private val rules: List<ScoringRule>) {
    fun rank(catalog: List<OfflineActivity>, context: ContextSnapshot): List<Recommendation> {
        // ...hard filters...
        val score = rules.sumOf { it.weight * it.score(candidate, context) }
        val reasons = rules.filter { it.score(candidate, context) == 1.0 }.mapNotNull { it.reason }
        // ...
    }
}
```

**Rationale:** Strategy makes each rule small and testable in isolation, and new context signals (for example, location type) can be added as a new class without modifying the recommender. Negative weights turn a rule into a penalty without special cases, and keeping weights in one place makes it easy to align them with the Flutter implementation.

### 7.2 Observer – Kotlin

- **Pattern:** Observer
- **Responsible:** Sara González

**Problem addressed:** Screen-time data changes on its own: a background WorkManager job writes new totals to the database every 15 minutes. The statistics view must reflect those changes without the user refreshing manually and without the view querying the database directly.

**Implementation:** Room DAOs return `Flow`s that emit whenever a table changes. `StatsViewModel` combines three of them (today's apps, this week and last week), builds the UI state, and publishes it through a `StateFlow`. `StatsScreen` observes that state with `collectAsStateWithLifecycle` and redraws automatically.

```kotlin
combine(
    repository.observeAppUsage(todayStr),
    repository.observeDailyStats(monday.toString(), sunday.toString()),
    repository.observeDailyStats(lastMonday.toString(), lastSunday.toString())
) { apps, thisWeek, lastWeek ->
    val summary = buildWeeklySummaryUseCase.buildSummary(thisWeek, lastWeek, monday, todayStr)
    StatsUiState.Content(
        totalMs = apps.sumOf { it.foregroundMs },
        apps = apps.sortedByDescending { it.foregroundMs },
        weeklySummary = summary,
        reduction = calculateReductionUseCase.calculate(baseline, summary.weeklyAverageMs)
    )
}.collect { state -> _uiState.value = state }
```

**Rationale:** The chain Room → Flow → ViewModel → StateFlow → UI keeps the view always consistent with the stored data, decouples the background worker from the screen, and fits naturally with MVVM: the view only observes state, and the ViewModel is the only one that changes it.


### 7.3 State - Kotlin

- **Pattern:** State
- **Responsible:** Juan Felipe Camelo

**Problem addressed:** The Home goal card must look and behave differently depending on the situation: no goal defined, comfortably under the goal, close to the limit, or over it. Written as scattered `if` checks on numbers, every place that cares (the card, the notification) would repeat the thresholds and could disagree.

**Implementation:** The possible situations are modeled as a closed set of states. Each state holds only the data that makes sense for it.

```kotlin
sealed interface GoalProgress {
    data object NotSet : GoalProgress
    data class OnTrack(val usedMs: Long, val goalMs: Long) : GoalProgress {
        val remainingMs: Long get() = goalMs - usedMs
    }
    data class NearLimit(val usedMs: Long, val goalMs: Long) : GoalProgress {
        val remainingMs: Long get() = goalMs - usedMs
    }
    data class Exceeded(val usedMs: Long, val goalMs: Long) : GoalProgress {
        val exceededMs: Long get() = usedMs - goalMs
    }
}
```

One use case owns the transition rules:

```kotlin
class CalculateGoalProgressUseCase {
    fun calculate(usedMs: Long, goalMs: Long?): GoalProgress {
        return when {
            (goalMs == null || goalMs <= 0) -> GoalProgress.NotSet
            (goalMs < usedMs) -> GoalProgress.Exceeded(usedMs, goalMs)
            ((goalMs * 0.8) <= usedMs) -> GoalProgress.NearLimit(usedMs, goalMs)
            else -> GoalProgress.OnTrack(usedMs, goalMs)
        }
    }
}
```

The components then define their behavior from the state, with no numeric checks of their own. The card chooses its message and color:

```kotlin
// PASTE the `when (progress) { ... }` block from ScreenTimeGoalCard.kt here
```

and the background checker only notifies in one state:

```kotlin
if ((state !is GoalProgress.Exceeded) || (goalRepository.getLastNotifiedDate() == today)) { return }
notifier.notifyGoalExceeded(state.exceededMs)
```

**Rationale:** Kotlin's `sealed interface` makes the `when` exhaustive: if a new state is added, every component that renders or reacts to the goal stops compiling until it handles it. The thresholds live in one place, and each state can only expose valid data (there is no "remaining time" on an exceeded goal). The same idea is used for the screen itself: `HomeUiState` is `Loading`, `NoPermission` or `Content`.

**Evidence:** ![Four card states in Compose previews](IMAGE_URL)


### 7.4 Adapter – Flutter

- **Pattern:** Adapter
- **Responsible:** Laura Muñoz

**Problem addressed:**  
The phone-checking behavior feature needs to receive accelerometer data from the `sensors_plus` library, but the application should not depend directly on the library's event format. Directly using the external API throughout the application would increase coupling and make it harder to change the sensor library in the future.

**Implementation:**  
The application defines its own `IAccelerometerService` interface with the format expected by the phone-checking feature. `SensorsPlusAccelerometerAdapter` implements this interface and adapts the `AccelerometerEvent` objects provided by `sensors_plus` into a `List<double>` containing the X, Y, and Z acceleration values. `PhoneCheckService` then uses the application's interface instead of interacting directly with `sensors_plus`.

```dart
abstract class IAccelerometerService {
  Stream<List<double>> get accelerationStream;
}

class SensorsPlusAccelerometerAdapter implements IAccelerometerService {
  @override
  Stream<List<double>> get accelerationStream {
    return accelerometerEventStream(
      samplingPeriod: SensorInterval.normalInterval,
    ).map((event) {
      return [event.x, event.y, event.z];
    });
  }
}
```
**Rationale:**  
Adapter isolates the phone-checking logic from the external sensor library. This makes the service easier to maintain and test, and allows the underlying sensor implementation or library to be changed without modifying the rest of the feature. The adapter also provides a consistent data format for the application regardless of how the external library represents accelerometer events.

### 7.5 Repository – Flutter

- **Pattern:** Repository
- **Responsible:** Laura Muñoz

**Problem addressed:**  
The application needs to store and synchronize Focus Session data, but the ViewModel should not directly handle the details of local storage or communication with Firestore. Putting these responsibilities inside the ViewModel would couple the application logic to specific data sources.

**Implementation:**  
`FocusSessionRepository` provides a single interface for managing Focus Session data. It stores sessions locally using `SharedPreferences` and synchronizes unsynced sessions with Firestore through `FocusRemoteDatasource`. The `FocusViewModel` only interacts with the repository through methods such as `saveSessionLocally()` and `syncUnsyncedSessions()`.

```dart
class FocusSessionRepository {
  Future<void> saveSessionLocally(FocusSessionModel session) async {
    // Save session in local storage
  }

  Future<List<FocusSessionModel>> getUnsyncedSessions() async {
    // Retrieve sessions pending synchronization
  }

  Future<void> syncUnsyncedSessions() async {
    // Upload pending sessions to Firestore
  }
}
```
Rationale:
Repository separates the application's session logic from data access. This reduces coupling between the FocusViewModel and the storage technologies, makes the data layer easier to maintain, and allows local and remote storage to be managed through a single abstraction. It also supports synchronization by keeping unsynced sessions locally until they can be successfully uploaded to Firestore.

### 7.6 [Design Pattern] – Flutter

- **Pattern:** [Pattern name]
- **Responsible:** [Name]

**Problem addressed:** [Problem]

**Implementation:** [Implementation]

```dart
// [Code snippet]
```

**Rationale:** [Rationale]

### 7.7 [Design Pattern] – Flutter

- **Pattern:** [Pattern name]
- **Responsible:** [Name]

**Problem addressed:** [Problem]

**Implementation:** [Implementation]

```dart
// [Code snippet]
```

**Rationale:** [Rationale]

---

## 8. Architectural Tactics

### 8.1 Performance

- **Tactic:** Bounded response time (timeouts) and caching
- **Quality scenario(s):** Q1, Q10
- **Platform(s):** Kotlin
- **Responsible:** Sara González

**Implementation:** The context-aware recommendation caps the location lookup at 2 s, the weather API at 1.5 s, and the whole weather step at 2.5 s; if any is exceeded, the suggestion is still shown without weather. Weather results are cached for 30 minutes, and the activity catalog is read once and kept in memory. Screen-time tracking uses a periodic WorkManager job instead of a continuously running service, and reads Android's recorded events instead of measuring time actively.

**Rationale:** Q1 requires a suggestion in under 3 seconds regardless of network conditions, and Q10 requires tracking with minimal battery and CPU impact.

### 8.2 Scalability

- **Tactic:** [Tactic]
- **Quality scenario(s):** [Q#]
- **Platform(s):** [Platform]
- **Responsible:** [Name(s)]

**Implementation:** [Implementation]

**Rationale:** [Rationale]

### 8.3 Security

- **Tactic:** [Tactic]
- **Quality scenario(s):** [Q#]
- **Platform(s):** [Platform]
- **Responsible:** [Name(s)]

**Implementation:** [Describe how authentication, authorization, data protection, or other security concerns are addressed.]

**Rationale:** [Rationale]

### 8.4 Reliability / Availability
- **Tactic:** Graceful degradation and local-first storage
- **Quality scenario(s):** Q2, Q6, Q8, Q11
- **Platform(s):** Kotlin
- **Responsible:** Sara González

**Implementation:** The activity catalog is bundled in the app as JSON, so recommendations work without internet (with an "Offline-based" label). Missing context (no weather, no interests, no history) contributes a neutral score instead of failing. Usage data is written to Room first, and each day is recalculated from scratch, so repeated or interrupted runs never duplicate or lose data. When usage access is revoked, the Stats view shows a dedicated state with a button to restore it instead of showing zero usage.

**Rationale:** Recommendations and statistics must remain usable offline, for new users, and when permissions or services are unavailable.

### 8.5 Privacy
- **Tactic:** Data minimization
- **Quality scenario(s):** Q9
- **Platform(s):** Kotlin
- **Responsible:** Sara González

**Implementation:** Only approximate location is requested (`ACCESS_COARSE_LOCATION`), and coordinates are rounded to two decimals (about 1 km) before being sent to the weather API, so the exact position never leaves the device. Per-app usage and activity logs are stored locally. The location request explains that it is only used to check the weather.

**Rationale:** Weather only needs the user's general area, and usage data is sensitive, so BreakLoop collects and shares the minimum needed for each feature.

---

## 9 Ethics Video

[YouTube Link to the video](https://youtu.be/9Xnk0tNf0UA)
