# Sprint 3 – App Implementation and Definition

## 1. Sprint 3 Overview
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

## 2. Features, views and Business Questions
### 2.1 Features and views Matrix
| Member | Functionalities | Views |
|:---:|:---|:---|
| Sara González | Flagged apps with daily limits (ONB-04)<br>Context-aware offline activities: activity logs sync and timer recovery (V10)<br>Daily usage sync, including time on flagged apps<br>Friends MVP (Kotlin, backed by the Spring Boot backend)<br>Type 4 BQ: acceptance by time and place (BQ12) | Progress & Statistics View (flagged apps card)<br>Flagged Apps View + daily limit sheet<br>Offline Activities View (place selector)<br>Activity Detail View (recoverable timer, one activity at a time)<br>Active activity banner (global)<br>Friends View |
| Juan Felipe Camelo | Account Authentication<br>Daily Screen-Time Goal | Login<br>Sign-up<br>Recover Password<br>Home (V1) |
| Valentina Jiménez | Backend / External Service Connection<br>Phone-checking Behavior Detection | Focus View<br>Detailed Statistics View |
| Hernán Ramírez | User Authentication<br>Smart Feature (Personalized Objectives) | Login<br>Sign-up<br>Recover Password<br>Home |
| Pablo Ramírez | BQ2: Screen-Time Reduction Progress<br>Context-aware offline activities: activity logs sync and timer recovery<br>Type 2 BQ: screen time avoided with offline activities (BQ6)<br>Type 4 BQ: acceptance by time and place (BQ12)<br>Flagged apps with daily limits<br>Daily usage sync, including time on flagged apps<br>Friends MVP (Flutter, backed by Firestore) | Progress & Statistics View (flagged apps card, screen time avoided card)<br>Flagged Apps View + daily limit sheet<br>Offline Activities View (place selector)<br>Activity Detail View (recoverable timer, one activity at a time)<br>Active activity banner (global)<br>Friends View |
| Laura Muñoz | Phone-checking Behavior Detection<br>Backend / External Service Connection | Detailed Statistics View<br>Focus View |

### 2.2 BQs Matrix


<div align="center">

| Responsible | Platform | Business Question | Type | Rationale |
|:---:|:---:|:---|:---:|:---|
| Sara González | Kotlin | At which times and places do users accept each category of offline activity the most? (BQ12) | Type 4 | Aggregated and anonymized acceptance rates by category × time of day × place could be valuable for partners (gyms, cafés, parks) to know when and where to offer activities. Computed as accepted ÷ shown suggestions per visit to the Offline view. Groups with fewer than 5 users are hidden (k-anonymity), and coordinates are never shown in the dashboard. |
| Juan Felipe Camelo | Kotlin | - | - | - |
| Valentina Jiménez | Kotlin | How much does Focus Mode help users maintain uninterrupted study or work sessions? | Type 2 | Focus Mode helps users maintain uninterrupted study or work sessions by providing a dedicated focus timer that encourages users to stay in a session without switching to distracting activities. Its effectiveness can be evaluated by measuring the percentage of Focus sessions completed without interruption, the average duration of uninterrupted sessions, and the number of sessions abandoned before completion. |
| Valentina Jiménez | Kotlin | What is the completion success rate of focus sessions across different duration categories, and during which time blocks of the day do users successfully complete the highest number of focus sessions? | Type 2 | Measures productivity trends and success rates across different session durations and time intervals to help users optimize their focus periods. |
| Hernán Ramírez | Flutter | - | - | - |
| Pablo Ramírez | Flutter | How much screen time does the user avoid after accepting a personalized offline activity recommendation? (BQ6) | Type 2 | Shows the user the direct effect of the offline activities on their phone use, which reinforces the habit. For each completed activity, the screen time actually used during it is subtracted from the planned duration. The result is summed for the current week and compared with the previous one. Shown in Stats below "Reduction vs. baseline". |
| Laura Muñoz | Flutter | - | - | - |
</div>


### 2.3 BQ Changes from Sprint 2


| BQ | Change | Reason |
|---|---|---|
| BQ17 (new) | Added a new Type 2 question: "What is the completion success rate of focus sessions across different duration categories, and during which time blocks of the day do users successfully complete the highest number of focus sessions?" | Aligned with the Pomodoro (Focus Session) feature, enabling the system to measure productivity success rates and peak focus hours based on actual user sessions stored in Firestore. |
| BQ12 | "Place" defined as a label chosen by the user (Home / University / Other), asked when entering the Offline view and remembered. Approximate coordinates (rounded to ~1 km on the device and again on the server) are stored but never shown in analytics. | The Sprint 2 privacy tactic (Q9) said location never leaves the phone; a user label answers the question without exposing real location. Asking on entry, not on acceptance, avoids biasing the rate (non-accepted visits also get a place). |
| BQ12 | Acceptance rate = accepted ÷ **shown** suggestions, recorded per visit (`suggestionInteractions`). A visit left open is inferred as "no activity" after 2 h on the server. | A rate needs a denominator; logging only accepted activities would not be enough. Android does not reliably notify when a user abandons the app. |
| BQ12 | Dashboard includes synthetic users marked `test_user_*`. | The team does not have enough real users to pass the 5-user threshold yet. The pipeline is the same for real and synthetic data. |
---

## 3. Eventual Connectivity

| Member | Platform | Functionalities | Implemented strategies | Justification | Scenarios considered and application behavior |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | Activity logs; Suggestion interactions (BQ12); Daily usage + flagged apps time; Friends; Activity timer | **Local-first queue:** every write goes to Room first with `synced = false`; a `CoroutineWorker` uploads pending rows to the backend with a `NetworkType.CONNECTED` constraint and `APPEND_OR_REPLACE` unique work.<br>**Idempotent upload:** the client generates the UUID (or the date for usage), so retries never duplicate.<br>**Conditional "mark as synced":** only if the row did not change during the upload (`completedAt IS :x` for logs, `updatedAt = :x` for interactions and usage).<br>**Friends:** last list saved locally with "updated X ago"; friend codes added offline are queued and sent when the connection returns (`NetworkCallback` as a `Flow`).<br>**Timer and flagged apps:** work fully offline. | Users must be able to log activities without connection; WorkManager survives app closing and reboots. Different strategies by need: *degrade* (weather → neutral value) when the answer is needed now, *defer* (queue) when it can wait. | **No connection:** data saved in Room/DataStore; worker stays *Enqueued*.<br>**Connection lost mid-upload:** `IOException` → `Result.retry()`, exponential backoff (retry observed after 30 s).<br>**Connection restored:** pending work runs and uploads everything.<br>**Server rejects (400/403):** `Result.failure()` with the error logged.<br>**Token expired / server error (401, 5xx):** retry.<br>**No session:** success without retry; data waits until login.<br>**App killed during a timer:** recovered from `startedAt` on next open. |
| Juan Felipe Camelo | Kotlin | Account Authentication; Daily Screen-Time Goal | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Valentina Jiménez | Kotlin | Backend / External Service Connection; Phone-Checking Behavior Detection; Focus; Detailed Statistics | **Focus:** Offline-first storage using Room and background synchronization with WorkManager and Retrofit. **Detailed Statistics:** Local phone pickup recording and batch synchronization with Firebase Firestore using WorkManager. | To preserve user-generated data when internet access is unavailable and synchronize pending information when connectivity is restored. | **No connection:** Focus sessions and phone pickups are stored locally. **Connection restored:** WorkManager executes pending synchronization tasks. **Synchronization failure:** Workers return `Result.retry()` so the operation can be attempted again. |
| Hernán Ramírez | Flutter | User Authentication; Smart Feature (Personalized Objectives) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Pablo Ramírez | Flutter | Activity logs; Suggestion interactions (BQ12); Daily usage + flagged apps time; Flagged apps; Friends; Activity timer | **Local-first queue:** every write is saved locally first with `synced = false` (shared_preferences for logs and interactions, sqflite for daily usage and flagged apps).<br>**Retry triggers:** pending items are sent after each write, when the Offline view opens and when the connection returns (`connectivity_plus` `onConnectivityChanged`).<br>**Same backend as Kotlin:** `POST /activity-logs/batch`, `/suggestion-interactions/batch` and `/usage` with the Firebase ID token; flagged apps go to Firestore.<br>**Idempotent upload:** the client generates the UUID (or uses the date for usage), so retries never duplicate.<br>**Conditional "mark as synced":** only if the item did not change during the upload (`completedAt` / `updatedAt`).<br>**Friends:** friend codes added offline are queued and sent when the connection returns. | Users must be able to log activities and see their progress without connection. Data that can wait is queued and sent later; data needed now (weather) degrades to a neutral value. | **No connection:** data saved locally; Stats and Offline views still show it.<br>**Connection restored:** pending items are sent automatically.<br>**Upload fails:** error logged, items stay pending for the next trigger.<br>**No session:** nothing is sent; data waits until login.<br>**App killed during a timer:** recovered from the open log (`startedAt`) on next open. |
| Laura Muñoz | Flutter | Phone-Checking Behavior Detection; Backend / External Service Connection; Focus; Detailed Statistics | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |


## 4. Local Storage

| Member | Platform | Functionalities | Information stored | Mechanisms used | Justification |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | Flagged apps; Offline activities; BQ12; Statistics; Friends | **Room:** `flagged_apps` (package, daily limit, date), `activity_log` (+ `interactionId`, `placeLabel`, `synced`), `suggestion_interaction` (shown suggestions as JSON, outcome, `updatedAt`, `synced`), `daily_usage_stats` (+ `flaggedTimeMs`, `synced`), `app_usage`.<br>**DataStore Preferences:** interests, last chosen place, friends profile and code, last friends list + time, pending friend codes (keys include the uid). | Room entities + DAOs (suspend functions and `Flow`), DataStore with JSON via kotlinx.serialization, one shared DataStore file. | Room for structured data with history, queries and sync state. DataStore for a few key-value items that are always read whole. Only the total time on flagged apps is uploaded, never which apps the user flagged. |
| Juan Felipe Camelo | Kotlin | Account Authentication; Daily Screen-Time Goal | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Valentina Jiménez | Kotlin | Backend / External Service Connection; Phone-Checking Behavior Detection; Focus; Detailed Statistics | **Focus:** Focus sessions and their synchronization status (`synced`). **Detailed Statistics:** Phone pickup timestamps, pickup records, intentionality classification, and synchronization status (`isSynced`). | **Focus:** Room Database (SQLite), using `FocusSessionEntity` and `FocusSessionDao`. **Detailed Statistics:** SharedPreferences with JSON serialization, using `PhoneCheckRepository`. | **Focus:** Room provides structured and persistent local storage for focus sessions until they are successfully synchronized with the backend. **Detailed Statistics:** SharedPreferences allows phone pickup records and related information to remain locally available, even without an internet connection. |
| Hernán Ramírez | Flutter | User Authentication; Smart Feature (Personalized Objectives) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Pablo Ramírez | Flutter | Screen-Time Progress; Flagged apps; Offline activities; BQ12; Friends | **sqflite:** `daily_usage` (date, `screenTimeMs`, `flaggedTimeMs`, `updatedAt`, `isSynced`), `flagged_apps` (package, daily limit, `isSynced`, `isDeleted`).<br>**shared_preferences:** activity logs (+ `interactionId`, `placeLabel`, `avoidedScreenMs`, `synced`), suggestion interactions (shown suggestions, outcome, `updatedAt`, `synced`), interests, last chosen place, friends profile/code, last friends list and pending friend codes (keys include the uid). | sqflite tables with versioned migrations and transactions; shared_preferences with JSON lists. | sqflite for structured data with history and per-day queries (screen time keeps days Android already forgot). shared_preferences for small lists that are always read whole. Only the **total** time on flagged apps is uploaded with the usage. |
| Laura Muñoz | Flutter | Phone-Checking Behavior Detection; Backend / External Service Connection; Focus; Detailed Statistics | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |


## 5. Multi-threading and Concurrency

| Member | Platform | Functionalities | Concurrent or asynchronous operations | Background task management | Justification |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | Flagged apps; Activity detail timer; Active activity banner; Sync; Friends | **Flagged apps:** installed apps read with `withContext(Dispatchers.IO)` inside `viewModelScope`; app icons loaded per row in background (`produceState`), only visible rows.<br>**Timer:** recalculated from `endAt` on every tick, not decremented; `startJob.join()` makes "finish" wait until the log exists.<br>**Banner:** `combine` of the open log (Room `Flow`) with a 1-second tick `Flow`.<br>**Friends:** profile and list requested in parallel (`async`); in-memory cache protected with a `Mutex`.<br>**Race conditions:** conditional `markSynced` so concurrent updates are never lost. | Three sync workers (`SyncActivityLogsWorker`, `SyncSuggestionInteractionsWorker`, `SyncDailyUsageWorker`) as `CoroutineWorker`, each with its own unique work name; errors classified (retry / failure / success); cancellation is rethrown. | System calls and network never run on the main thread; work is tied to the ViewModel lifecycle and cancelled when the user leaves. Workers run even if the app is closed. The `Mutex` and conditional updates avoid inconsistent state when two operations overlap. |
| Juan Felipe Camelo | Kotlin | Account Authentication; Daily Screen-Time Goal | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Valentina Jiménez | Kotlin | Backend / External Service Connection; Phone-Checking Behavior Detection; Focus; Detailed Statistics | **Focus:** Kotlin Coroutines with `viewModelScope.launch`, and timer management using `Job` and `delay`. **Detailed Statistics:** Coroutines and Kotlin Flows to process sensor events and update statistics asynchronously. A `Mutex` prevents concurrent synchronization operations. | **Focus:** `FocusSessionWorker`, implemented as a `CoroutineWorker`, synchronizes pending sessions using WorkManager. **Detailed Statistics:** `PhonePickupWorker` performs background batch synchronization with Firebase Firestore. | Asynchronous execution prevents long-running operations from blocking the UI. Background workers handle synchronization independently of the user interface, while the Mutex protects local synchronization from concurrent executions. |
| Hernán Ramírez | Flutter | User Authentication; Smart Feature (Personalized Objectives) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Pablo Ramírez | Flutter | Screen-Time Progress; Flagged apps; Offline activities (BQ6); Activity timer; Friends | **Native threads:** `getDailyUsage`, `getScreenTimeBetween`, installed apps, icons and today's app usage run in a background `Thread` in `MainActivity.kt` and return to Flutter with `runOnUiThread`.<br>**Shared in-flight read:** Home and Stats asking for screen time at the same time share one `Future`, so Android is read only once.<br>**Friends:** profile and friends' progress requested in parallel (`Future.wait`); friend code reserved with a Firestore transaction and friendship written with a batch.<br>**Timer:** recalculated from `endAt` on every tick; stale results ignored with a request id.<br>**Race conditions:** a `_syncing` flag avoids two uploads at once, and the conditional "mark as synced" never loses an update. | Sync runs with `unawaited` after each write and on connectivity changes, without blocking the UI. | Reading thousands of usage events or the package manager is slow, so it never runs on the UI thread. The shared future, the flag and the conditional updates avoid duplicated work and inconsistent state when two operations overlap. |
| Laura Muñoz | Flutter | Phone-Checking Behavior Detection; Backend / External Service Connection; Focus; Detailed Statistics | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |



## 6. Caching

| Member | Platform | Functionalities | Cached information | Mechanisms used | Update / Invalidation | Justification |
|:---|:---:|:---|:---|:---|:---|:---|
| Sara González | Kotlin | Friends; Offline activities | **Friends:** friends list (name, streak, pet level) and own friend code.<br>**Offline:** context snapshot (weather, location, history) for the recommender. | **Friends:** in-memory cache in the repository (with owner uid and time) + persisted copy in DataStore.<br>**Offline:** last snapshot kept in `OfflineViewModel`. | **Friends:** valid for 5 minutes; forced refresh when the connection returns or after adding a friend; the code never changes, so it is read locally after the first time.<br>**Offline:** the snapshot is refreshed only on screen start or when the location permission changes; changing time or category reuses it. | Avoids repeating network calls on every visit, shows data immediately (also offline), and keeps the recommender responsive (< 3 s, Q1). |
| Juan Felipe Camelo | Kotlin | Account Authentication; Daily Screen-Time Goal | Not specified in the current Sprint 3 information. | Not specified. | Not specified. | Not specified. |
| Valentina Jiménez | Kotlin | Backend / External Service Connection; Focus; Soundscapes | Audio files (MP3 soundscapes) downloaded from the backend. | Custom disk-based cache implemented through `SoundscapeCache`, using the application's internal storage (`filesDir/soundscapes`). | When a soundscape is requested, the application first checks whether a valid local file already exists. If it does, the cached file is reused. Otherwise, the audio is downloaded and saved locally. Temporary `.tmp` files are used during downloads and renamed after successful validation. | Audio files can be large, so caching avoids repeated network requests and downloads, reduces loading time and data consumption, and allows previously downloaded soundscapes to be accessed locally. |
| Hernán Ramírez | Flutter | User Authentication; Smart Feature (Personalized Objectives) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. | Not specified. |
| Pablo Ramírez | Flutter | Screen-Time Progress; Offline activities; Friends | **Screen time:** daily records read from Android.<br>**Offline:** current weather and the activity catalog.<br>**Friends:** friends list (name, streak, pet stage). | In-memory caches in the repositories (value + time), backed by the local storage. | **Screen time:** valid for 1 minute (Home refreshes every minute and Stats reuses the same read).<br>**Weather:** valid for 30 minutes.<br>**Catalog:** loaded once from the bundled asset.<br>**Friends:** valid for 5 minutes; refreshed after adding a friend or when the connection returns. | Avoids repeating slow system reads and network calls on every visit, and keeps the views and the recommender responsive. |
| Laura Muñoz | Flutter | Phone-Checking Behavior Detection; Backend / External Service Connection | Not specified in the current Sprint 3 information. | Not specified. | Not specified. | Not specified. |




## 7. Ethics Video