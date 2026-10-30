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
| Sara González | Context-Aware Functionality<br>Type 2 BQ: Screen-Time Reduction Progress (BQ3) | Progress & Statistics View<br>Offline Activities View<br>Activity Detail View |
| Juan Felipe Camelo | Account Authentication<br>Daily Screen-Time Goal | Login<br>Sign-up<br>Recover Password<br>Home (V1) |
| Valentina Jiménez | Backend / External Service Connection<br>Phone-checking Behavior Detection | Focus View<br>Detailed Statistics View |
| Hernán Ramírez | User Authentication<br>Smart Feature (Personalized Objectives) | Login<br>Sign-up<br>Recover Password<br>Home |
| Pablo Ramírez | BQ2: Screen-Time Reduction Progress<br>Context-Aware Functionality | Progress & Statistics View<br>Offline Activities View<br>Activity Detail View |
| Laura Muñoz | Phone-checking Behavior Detection<br>Backend / External Service Connection | Detailed Statistics View<br>Focus View |

### 2.2 BQs Matrix


<div align="center">

| Responsible | Platform | Business Question | Type | Rationale |
|:---:|:---:|:---|:---:|:---|
| Sara González | Kotlin | - | - | - |
| Juan Felipe Camelo | Kotlin | - | - | - |
| Valentina Jiménez | Kotlin | How much does Focus Mode help users maintain uninterrupted study or work sessions? | Type 2 | Focus Mode helps users maintain uninterrupted study or work sessions by providing a dedicated focus timer that encourages users to stay in a session without switching to distracting activities. Its effectiveness can be evaluated by measuring the percentage of Focus sessions completed without interruption, the average duration of uninterrupted sessions, and the number of sessions abandoned before completion. |
| Valentina Jiménez | Kotlin | What is the completion success rate of focus sessions across different duration categories, and during which time blocks of the day do users successfully complete the highest number of focus sessions? | Type 2 | Measures productivity trends and success rates across different session durations and time intervals to help users optimize their focus periods. |
| Hernán Ramírez | Flutter | - | - | - |
| Pablo Ramírez | Flutter | - | - | - |
| Laura Muñoz | Flutter | - | - | - |
</div>


### 2.2 BQ Changes from Sprint 2


| BQ | Change | Reason |
|---|---|---|
| BQ17 (new) | Added a new Type 2 question: "What is the completion success rate of focus sessions across different duration categories, and during which time blocks of the day do users successfully complete the highest number of focus sessions?" | Aligned with the Pomodoro (Focus Session) feature, enabling the system to measure productivity success rates and peak focus hours based on actual user sessions stored in Firestore. |
---

## 3. Eventual Connectivity

| Member | Platform | Functionalities | Implemented strategies | Justification | Scenarios considered and application behavior |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | Context-Aware Functionality; Screen-Time Reduction Progress (BQ3) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Juan Felipe Camelo | Kotlin | Account Authentication; Daily Screen-Time Goal | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Valentina Jiménez | Kotlin | Backend / External Service Connection; Phone-Checking Behavior Detection; Focus; Detailed Statistics | **Focus:** Offline-first storage using Room and background synchronization with WorkManager and Retrofit. **Detailed Statistics:** Local phone pickup recording and batch synchronization with Firebase Firestore using WorkManager. | To preserve user-generated data when internet access is unavailable and synchronize pending information when connectivity is restored. | **No connection:** Focus sessions and phone pickups are stored locally. **Connection restored:** WorkManager executes pending synchronization tasks. **Synchronization failure:** Workers return `Result.retry()` so the operation can be attempted again. |
| Hernán Ramírez | Flutter | User Authentication; Smart Feature (Personalized Objectives) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Pablo Ramírez | Flutter | Screen-Time Reduction Progress (BQ2); Context-Aware Functionality | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Laura Muñoz | Flutter | Phone-Checking Behavior Detection; Backend / External Service Connection; Focus; Detailed Statistics | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |


## 4. Local Storage

| Member | Platform | Functionalities | Information stored | Mechanisms used | Justification |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | Context-Aware Functionality; Screen-Time Reduction Progress (BQ3) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Juan Felipe Camelo | Kotlin | Account Authentication; Daily Screen-Time Goal | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Valentina Jiménez | Kotlin | Backend / External Service Connection; Phone-Checking Behavior Detection; Focus; Detailed Statistics | **Focus:** Focus sessions and their synchronization status (`synced`). **Detailed Statistics:** Phone pickup timestamps, pickup records, intentionality classification, and synchronization status (`isSynced`). | **Focus:** Room Database (SQLite), using `FocusSessionEntity` and `FocusSessionDao`. **Detailed Statistics:** SharedPreferences with JSON serialization, using `PhoneCheckRepository`. | **Focus:** Room provides structured and persistent local storage for focus sessions until they are successfully synchronized with the backend. **Detailed Statistics:** SharedPreferences allows phone pickup records and related information to remain locally available, even without an internet connection. |
| Hernán Ramírez | Flutter | User Authentication; Smart Feature (Personalized Objectives) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Pablo Ramírez | Flutter | Screen-Time Reduction Progress (BQ2); Context-Aware Functionality | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Laura Muñoz | Flutter | Phone-Checking Behavior Detection; Backend / External Service Connection; Focus; Detailed Statistics | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |


## 5. Multi-threading and Concurrency

| Member | Platform | Functionalities | Concurrent or asynchronous operations | Background task management | Justification |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | Context-Aware Functionality; Screen-Time Reduction Progress (BQ3) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Juan Felipe Camelo | Kotlin | Account Authentication; Daily Screen-Time Goal | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Valentina Jiménez | Kotlin | Backend / External Service Connection; Phone-Checking Behavior Detection; Focus; Detailed Statistics | **Focus:** Kotlin Coroutines with `viewModelScope.launch`, and timer management using `Job` and `delay`. **Detailed Statistics:** Coroutines and Kotlin Flows to process sensor events and update statistics asynchronously. A `Mutex` prevents concurrent synchronization operations. | **Focus:** `FocusSessionWorker`, implemented as a `CoroutineWorker`, synchronizes pending sessions using WorkManager. **Detailed Statistics:** `PhonePickupWorker` performs background batch synchronization with Firebase Firestore. | Asynchronous execution prevents long-running operations from blocking the UI. Background workers handle synchronization independently of the user interface, while the Mutex protects local synchronization from concurrent executions. |
| Hernán Ramírez | Flutter | User Authentication; Smart Feature (Personalized Objectives) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Pablo Ramírez | Flutter | Screen-Time Reduction Progress (BQ2); Context-Aware Functionality | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |
| Laura Muñoz | Flutter | Phone-Checking Behavior Detection; Backend / External Service Connection; Focus; Detailed Statistics | Not specified in the current Sprint 3 information. | Not specified. | Not specified. |



## 6. Caching

| Member | Platform | Functionalities | Cached information | Mechanisms used | Update / Invalidation | Justification |
|:---|:---:|:---|:---|:---|:---|:---|
| Sara González | Kotlin | Context-Aware Functionality; Screen-Time Reduction Progress (BQ3) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. | Not specified. |
| Juan Felipe Camelo | Kotlin | Account Authentication; Daily Screen-Time Goal | Not specified in the current Sprint 3 information. | Not specified. | Not specified. | Not specified. |
| Valentina Jiménez | Kotlin | Backend / External Service Connection; Focus; Soundscapes | Audio files (MP3 soundscapes) downloaded from the backend. | Custom disk-based cache implemented through `SoundscapeCache`, using the application's internal storage (`filesDir/soundscapes`). | When a soundscape is requested, the application first checks whether a valid local file already exists. If it does, the cached file is reused. Otherwise, the audio is downloaded and saved locally. Temporary `.tmp` files are used during downloads and renamed after successful validation. | Audio files can be large, so caching avoids repeated network requests and downloads, reduces loading time and data consumption, and allows previously downloaded soundscapes to be accessed locally. |
| Hernán Ramírez | Flutter | User Authentication; Smart Feature (Personalized Objectives) | Not specified in the current Sprint 3 information. | Not specified. | Not specified. | Not specified. |
| Pablo Ramírez | Flutter | Screen-Time Reduction Progress (BQ2); Context-Aware Functionality | Not specified in the current Sprint 3 information. | Not specified. | Not specified. | Not specified. |
| Laura Muñoz | Flutter | Phone-Checking Behavior Detection; Backend / External Service Connection | Not specified in the current Sprint 3 information. | Not specified. | Not specified. | Not specified. |




## 7. Ethics Video