# Sprint 4 – App Implementation and Definition
 
## 1. Sprint 4 Overview
In this sprint we continued building functionalities and Business Questions in the app and the analytics dashboard, and we added micro-optimization strategies measured with profiling tools, together with the multi-threading, local storage, caching and eventual connectivity strategies of each feature.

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

---

## 2. Value Proposition Delivery

### 2.1 Original Value Proposition
As defined in [Sprint 1 (1.4 Value Proposition)](Sprint-1#14-value-proposition), BreakLoop helps university students reduce excessive screen time without requiring them to completely disconnect from their phones. It combines intentional access mechanisms, personalization, gamification and offline alternatives, so the app does not simply tell users to "use their phone less" but gives them motivation, intentionality and practical alternatives.

### 2.2 Implemented Features that Deliver It

<div align="center">

| Value proposition pillar | Implemented features | Sprint | How it delivers the value |
|:---|:---|:---:|:---|
| Awareness of screen-time habits | Screen-Time Progress (BQ2), Detailed Statistics, Phone-checking behavior detection | 2, 3 | Users see their real daily usage, how it compares with their own baseline and when they pick up the phone impulsively, so they know what to change instead of guessing. |
| Intentional access to distracting apps | Flagged apps with daily limits | 3 | Users choose which apps distract them and set a daily limit for each one, so opening them becomes a conscious decision instead of an automatic habit. |
| Personalization | Smart feature (personalized objectives), context-aware offline activities | 2, 3 | Goals are suggested from the user's own usage history, with a realistic chance of keeping a 7-day streak, and offline activities are matched to the time of day and place, so recommendations fit each student. |
| Gamification and motivation | Virtual pet and mood, streaks, Friends | 3 | Progress has a visible consequence, so the pet is happy or sad depending on the XP earned today, and the streak grows with each day under the goal, which keeps users motivated over time. |
| Focus | Focus Mode / Pomodoro, soundscapes | 2, 3, 4 | Structured focus sessions give users a concrete way to study or work without the phone. Session recovery allows users to resume an active focus session after leaving and reopening the application, preserving their progress instead of losing the session. |
| Offline alternatives | Offline activities, activity timer, screen time avoided (BQ6) | 2, 3 | Boredom and unstructured time are replaced with real activities, and users see how much screen time each activity helped them avoid. |
| Social motivation | My Profile, Friend Profile, pet and mood in the Friends list | 4 | Users can see a friend's streak and how their pet is doing, which turns progress into encouragement between friends instead of competition. The own profile gives each user an identity (name and photo) in their circle, and both profiles open without connection. |
| Turning habits into milestones| Achievements and badges | 4 | Users can now unlock different badges corresponding to achievements acquired by interacting with the app's functionalities, providing tangible visual rewards that reinforce consistent behavior and long-term motivation.|

</div>

### 2.3 Business Questions that Support It

<div align="center">

| BQ | Type | What it shows about the value proposition |
|:---|:---:|:---|
| BQ2 – Screen-time reduction progress | Type 2 | Whether the user's screen time is actually going down compared with their baseline, which is the core promise of the app. |
| BQ4 – Focus session effectiveness | Type 2 | Whether Focus Mode helps users maintain uninterrupted study or work sessions, showing how effectively the feature supports sustained concentration. |
| BQ5 – Focus session recovery after reopening the application | Type 2 | How effectively BreakLoop recovers users' active focus sessions after they leave and reopen the application, ensuring that their progress is preserved and they can continue focusing without losing their session. |
| BQ6 – Screen time avoided with offline activities | Type 2 | How much screen time is replaced by offline activities, which validates offering practical alternatives instead of only limits. |
| BQ8 – Active virtual pet vs. focus session length | Type 3 | Whether users with a pet complete longer focus sessions, which tests if the main gamification element supports the intended behavior. |
| BQ12 – Acceptance by time and place | Type 4 | When and where each category of offline activity is accepted, which supports personalized recommendations and the partnership revenue model. |
| BQ17 – Focus session success by duration and time block | Type 2 | Which session lengths and times of day lead to completed sessions, which helps users plan focus time that actually works for them. |
| BQ18 – Personalized daily target for a 7-day streak | Type 2 | Which daily goal gives each user a realistic chance of keeping a streak, which makes reduction achievable instead of discouraging. |
| BQ19 – Friend profile visits vs. streak length | Type 3 | Whether users who visit their friends' profiles at least 3 times a week keep longer streaks, which tests if the social feature supports the intended behavior change and should be kept or expanded. |
| BQ20 – Friend profile load time by source | Type 1 | How much faster a friend's profile is shown from the memory cache or local storage than from the network. It shows that the social features stay fast and available without connection, which matters for an app users are meant to open briefly and often. |
| BQ21 – Most acquired achievements | Type 3 | How many users unlock each achivement? This BQ reveals which milestones resonate most with users and successfully drive consistent habit formation, while identifying overly difficult or unappealing achievements that fail to sustain engagement. |
| BQ22 – User Focus Habits and Consistency | Type 2 | How frequently users complete focus sessions and how their engagement evolves over time. This shows whether BreakLoop encourages consistent focus habits and supports its core value proposition of helping users reduce distractions and use their time more intentionally. |
| BQ23 – Screen time before vs. after the first achievement | Type 3 | Whether users spend less time on their phone after unlocking their first achievement, which tests if the achievements feature supports the core promise of the app instead of only adding engagement. |



</div>

### 2.4 Revenue Model
As defined in [Sprint 1 (1.3 Revenue Model)](Sprint-1#13-revenue-model), BreakLoop follows a **freemium** model. The basic version includes usage tracking, Focus Mode, Pomodoro sessions, challenges and a selection of offline activities, and a premium subscription unlocks advanced personalization, detailed analytics, more challenges and pet customization. A second source of revenue comes from **partnerships** with organizations that offer offline activities, which can be prioritized in the recommendations according to the user's interests and context.

### 2.5 Collected Data

<div align="center">

| Data | Where it is collected | Number of users / records | What it shows |
|:---|:---|:---:|:---|
| Friend profile load events (BQ20) | `users/{uid}/profileLoadEvents`, written by the Flutter app on each friend profile opening | 87 loads (42 memory, 9 disk, 36 network) (so far) | Memory median 0.15 ms (about 4,500× faster than the network), disk median 83 ms (about 8× faster), network median 675 ms. (so far)|
| Friend profile visits (BQ19) | users/{uid}/profileViews, one document per visit with only viewedAt, written by the backend when the Kotlin app syncs its local queue | [N] visits from [N] users, plus 15 synthetic users test_user_bq19_* | [Average streak of each group: 3+ visits/week vs. fewer]. Synthetic data, so it does not answer the business question yet; the pipeline is the same for real data. |
| Focus session effectiveness (BQ4) | `users/{uid}/focusSessions`, recorded by the app and synchronized with the backend | [N] focus sessions from [N] users | Whether Focus Mode supports sustained concentration by allowing users to structure their work into dedicated sessions, track their progress, and complete tasks with fewer interruptions. |
| Focus session recovery (BQ5) | `users/{uid}/focusSessions`, using the `recoveryCount` field, collected by the Flutter app and queried by the backend | 15 eligible sessions; 5 recovered sessions | Whether the app preserves focus-session progress when users leave and reopen the application, allowing them to resume an interrupted session instead of losing their progress or having to start over. |
| Achievement unlocks and daily screen time (BQ23) | users/{uid}/achievements/{achievementId} with unlockedAt, written by the backend when the apps sync an unlock (AchievementSyncWorker in the Kotlin app), and users/{uid}/usage/{date} with screenTimeMs, written by the daily usage sync | 8 users compared out of 17 users with at least one unlock. The 8 are the synthetic users test_user_bq23_*; the other 9 do not have at least 3 complete days on both sides of their first unlock yet | Whether unlocking and interacting with achievements is indeed related to a user reducing their screen time, this helps us understand the relevance of this feature. |
| User focus habits and consistency (BQ22) | `users/{uid}/focusSessions`, read directly from Firestore by the Spring Boot backend and aggregated by `BQ22Aggregator` | 44 focus sessions from 5 users | Number of completed focus sessions and how user engagement changes over time, including daily and weekly activity. This helps evaluate whether BreakLoop encourages users to build consistent focus habits. |

</div>

### 2.6 Initial Proposal vs. Final Implementation


<div align="center">

| Aspect | Initially proposed (Sprint 1) | Final implementation | Reason for the change |
|:---|:---|:---|:---|
| Challenges before opening distracting apps | Complete a challenge before accessing selected apps | Not implemented. Access to distracting apps is handled with flagged apps and their daily limits, and the effort went into the virtual pet, streaks and achievements. | The team dropped the challenge in favor of features that motivate users with positive reinforcement, such as the pet and the achievements, instead of adding a barrier every time an app is opened. The flagged apps with daily limits keep the intentional access pillar of the value proposition. |
| Personalized goals | Personalized screen-time goals | A Monte Carlo simulation is used to estimate a user's probability of success when selecting a goal. | Rather than assigning a single, personalized objective, we evaluate the likelihood of success for each available goal based on the user's history. This gives users greater freedom to define what they want to strive for. |
| Focus | Focus Mode and Pomodoro sessions | Focus Mode with Pomodoro sessions, soundscapes, and active session recovery. | We expanded the original implementation to provide a more complete focus experience. Soundscapes support concentration during work sessions, while session recovery preserves users' progress if they leave and reopen the application. This prevents interruptions from causing users to lose their progress or restart their sessions. |
| Offline activities | Recommendations based on the user's interests | Context-aware recommendations that combine the user's interests with the time of day, the weather, the time available and the activities done recently, so the same activity is not suggested again and again. Outdoor activities are not suggested when it rains, snows or at night. It also includes an activity timer, activity logs and the screen time avoided (BQ6). | Interests were kept, and the context of the moment was added so the suggestion is something the user can actually do right then. Offline activities became one of the main features of the app, because they give users a practical alternative to the phone instead of only limits. |
| Gamification | Virtual pet, points, streaks and achievements | Virtual pet whose mood depends on the XP earned today, a daily streak of days under the screen-time goal, and five achievements evaluated on the device and synced to the user's account. | Points were replaced by XP, which has a visible consequence on the pet instead of being a separate score. The achievements reward days under the limit, streaks and completed focus sessions, never time spent in the app, so every reward points back to using the phone less. |
| Partnerships | Activities offered by partner organizations | Not implemented. The activities come from the app's own catalog. | Partnerships require agreements with external organizations, which was outside the scope of the project. The data that would support them is already collected: BQ12 shows, in aggregated form, at which times and places each category of activity is accepted, which is the information a partner would need. |

</div>

---

## 3. Micro-optimization Strategies

### 3.1 Summary

<div align="center">

| Member | Platform | View / Feature | Micro-optimization | Profiling tool | Metric | Before | After |
|:---:|:---:|:---|:---|:---|:---|:---:|:---:|
| Sara González | Kotlin | Edit Profile (profile photo) | Downsampled decoding and JPEG compression before storing the photo | Android Studio Profiler (Memory) + Logcat | Decoded bitmap, native memory increase, stored file, save time | 3024 × 4032, 46 MB, +120 MB, 5,591 KB, 880 ms | 384 × 512, 0.75 MB, +10 MB, 32 KB, 325 ms |
| Juan Felipe Camelo | Kotlin | Achievements (rule evaluation when Home or the Achievements view is shown) | Evaluate only the rules affected by what changed: unlocked achievements are skipped, and the usage rules reuse their last result while the day, the daily goal and whether today is over the goal stay the same | Android Studio Profiler (System Trace) + Perfetto UI (SQL) | Average evaluation time and CPU time of AchievementRepository.evaluate over 10 evaluations | 35.7 ms, 48.6 ms of CPU | 20.6 ms (−42.3%), 24.5 ms of CPU (−49.6%) |
| Valentina Jiménez | Kotlin | Focus Mode (session progress bar) | Updated the session progress bar every 5 seconds instead of every second, while keeping the session timer updating every second. This reduces unnecessary UI recompositions without affecting timer accuracy. | Android Studio Layout Inspector (Recomposition Counts) | `FocusProgressBar` recompositions during a 60-second focus session | 58 recompositions, 1 skip | 11 recompositions, 47 skips (approximately 81% fewer recompositions) |
| Hernán Ramírez | Flutter | Home header and sync indicator | Use context.select instead of context.watch, so widgets rebuild only when the value they show changes | Flutter DevTools (Performance → Track widget builds) | AppHeader rebuilds during 5 idle minutes | [pending] | [pending] |
| Pablo Ramírez | Flutter | Friends list, My Profile, Friend Profile (pet and profile images) | Decode images at their display size (`memCacheWidth` / `cacheWidth` = size × devicePixelRatio) | Flutter DevTools (Inspector → Highlight Oversized Images) + `imageCache.currentSizeBytes` | Oversized images, image cache size | 7 images, 7.58 MB | 0 images, 6.34 MB (−16.4%) |
| Laura Muñoz | Flutter | Focus Sessions (active session view) | Used the `child` parameter in the outer `ListenableBuilder` to preserve static content and separated the timer and progress bar into individual `ListenableBuilder`s, preventing unnecessary rebuilds of the main screen. | Flutter DevTools (Performance → Rebuild Stats) | `Scaffold` rebuilds during the same focus session interval | 43 rebuilds | 6 rebuilds (−86.0%) |

</div>

### 3.2 Sara González – Downsampled profile photo
**Problem detected:** A photo picked from the gallery is usually 12 MP or more (about 4000 × 3000 px). Decoding it at full size takes about 48 MB of memory (4 bytes per pixel) just to show a 112 dp avatar, and storing it at quality 100 produces a file of several MB that later has to be uploaded to Storage and downloaded by every friend.

**Strategy and justification:** The photo is decoded in two passes. The first pass uses inJustDecodeBounds = true to read only the width and height without allocating the bitmap. With those values, inSampleSize is calculated as the largest power of two that keeps the longest side above 1024 px, so the second pass decodes an already reduced bitmap. Then the bitmap is scaled to a longest side of 512 px and compressed as JPEG with quality 80. The avatar never needs more than 512 px, and quality 80 is visually the same at that size. All of this runs on Dispatchers.IO, and the file is written first as .tmp and renamed to .jpg so a half-written photo is never used.

**Code before:**
```kotlin
val bitmap = context.contentResolver.openInputStream(uri)?.use {
    BitmapFactory.decodeStream(it)          // full resolution in memory
} ?: return@withContext null
FileOutputStream(tmp).use { out ->
    bitmap.compress(Bitmap.CompressFormat.JPEG, 100, out)
}
```

**Code after:**
```kotlin
val options = BitmapFactory.Options()
options.inJustDecodeBounds = true            // pass 1: only the size
context.contentResolver.openInputStream(uri)?.use {
    BitmapFactory.decodeStream(it, null, options)
}
options.inSampleSize = calculateSample(options.outWidth, options.outHeight, 1024)
options.inJustDecodeBounds = false           // pass 2: reduced bitmap
val bitmap = context.contentResolver.openInputStream(uri)?.use {
    BitmapFactory.decodeStream(it, null, options)
} ?: return null
// scale to 512 px on the longest side, then
bitmap.compress(Bitmap.CompressFormat.JPEG, 80, out)
```

**Profiling evidence:**

Native memory (where bitmap pixels are stored since Android 8) went from 56.6 MB to 177.1 MB while saving
the photo before the optimization, and from 28.4 MB to 38.6 MB after it. Both sessions started from a
different baseline, so the comparison uses the increase during the save, not the total.

| Before | After |
|:---:|:---:|
| <img width="600" alt="Screenshot 2026-11-28 at 1 23 12 AM" src="https://github.com/user-attachments/assets/cd9521aa-8c1c-48ab-9683-5c9b9c54cfde" /> | <img width="600" alt="Screenshot 2026-11-28 at 1 27 28 AM" src="https://github.com/user-attachments/assets/3ace744f-a087-4378-9847-20b842beff50" /> |

| Metric | Before | After | Change |
|:---|:---:|:---:|:---:|
| Decoded bitmap | 3024 × 4032 px | 384 × 512 px | — |
| Bitmap memory (`bitmap.byteCount`) | 46 MB | 0.75 MB | about 61 times less |
| Native memory increase while saving | ~120 MB | ~10 MB | about 92% less |
| Stored file | 5,591 KB | 32 KB | about 175 times smaller |
| Save time | 880 ms | 325 ms | 63% faster |

Measured with the same 12 MP camera photo on a physical device. Native memory is where bitmap pixels are stored
since Android 8; both sessions started from a different baseline, so the comparison uses the increase during the save.


**Impact:** Decoding the photo at the size it is actually used cut the bitmap from 46 MB to 0.75 MB and the native memory
spike from about 120 MB to about 10 MB, which removes the risk of an out-of-memory crash on low-end phones.
The stored file went from 5,591 KB to 32 KB, so the upload to Storage and the download on each friend's phone
are about 175 times smaller, and the save is 63% faster (880 ms to 325 ms), so the user waits less after
picking a photo.

### 3.3 Juan Felipe Camelo – Evaluating only the affected achievement rules
**Problem detected:** The achievements are evaluated on the device every time Home or the Achievements view is shown, so the count on the Home card is always up to date. Before the optimization, each evaluation checked the last 7 days for missing records, read the last 60 days of usage from Room, recalculated the streak, counted the completed focus sessions and ran the five rules, even when nothing that affects them had changed since the previous evaluation. Going to the Achievements view and back to Home repeats all of this work twice, although within the same day the result is the same.

**Strategy and justification:** The evaluation now runs only the rules affected by what changed since the previous one. An unlocked achievement is never evaluated again, because unlocks are permanent (they are stored in Room with OnConflictStrategy.IGNORE). The usage rules (first day in control, 7 and 30-day streaks and week under 80%) only depend on finished days, the daily goal and whether today already went over the goal, since CalculateStreakUseCase returns 0 in that case. These three values form a key that is kept per user in a ConcurrentHashMap shared by every repository instance (Home and the Achievements view each create one). If the key did not change, the last result of those rules is taken from the LruCache and the usage history is not read at all, so the backfill, the 60-day query and the streak calculation are skipped. The focus rule is always evaluated, because a session may have just finished and it only costs one COUNT query. When the app process starts, the key is empty, so the first evaluation is always a full one.

**Code before:**
```kotlin
val input = withContext(Dispatchers.IO) {
    coroutineScope {
        val days = async {
            usageRepository.backfillMissingDays(today.minusDays(BACKFILL_DAYS), today.minusDays(1))
            loadDays(today)                      // last 60 days from Room, on every evaluation
        }
        val goalMs = async { goalRepository.observeDailyGoalMs().first() }
        val focus = async { db.focusSessionDao().countCompleted(uid) }
        val streak = async { calculateStreak.calculate(days.await(), goalMs.await(), today) }
        AchievementInput(/* days, daily limit, streak, focus sessions */)
    }
}
// The five rules, every time
val evaluated = withContext(Dispatchers.Default) {
    evaluateAchievements.evaluate(catalog, input)
}
```

**Code after:**
```kotlin
// Usage rules only change when one of these changes.
private data class UsageKey(val day: LocalDate, val goalMs: Long?, val todayOverGoal: Boolean)

// What changed since the last evaluation: unlocked ids, daily goal and today's screen time
val (unlockedIds, usageKey) = withContext(Dispatchers.IO) { }
val usageChanged = lastUsageKey[uid] != usageKey

val toEvaluate = catalog.filter { achievement ->
    achievement.id !in unlockedIds && (
        achievement.rule == AchievementRule.FOCUS_SESSIONS_COMPLETED ||
            usageChanged ||
            AchievementProgressCache.get(uid, achievement.id) == null
        )
}
val needsUsage = toEvaluate.any { it.rule != AchievementRule.FOCUS_SESSIONS_COMPLETED }
val needsFocus = toEvaluate.any { it.rule == AchievementRule.FOCUS_SESSIONS_COMPLETED }
// The backfill, the 60-day query and the streak only run when needsUsage is true,
// the focus COUNT only when needsFocus is true, and only toEvaluate runs on Dispatchers.Default.
// Achievements that were not evaluated keep their last result from the LruCache.
```

**Profiling evidence:**

The first attempt used the Android Studio Profiler task Find CPU Hotspots (Java/Kotlin Method Recording). It records every method call of the app, and in a Compose app the trace was so large that Android Studio ran out of memory and could not parse it, even for a 5-second recording. The measurement was therefore done with a system trace (Capture System Activities), which records much less data. Since the evaluation moves between threads (I/O, Default and I/O again), evaluate was wrapped in an asynchronous trace section named AchievementsEvaluate (Trace.beginAsyncSection and Trace.endAsyncSection), which, unlike a normal section, can start and end on different threads. Android Studio does not draw asynchronous sections in its thread view, so the traces were exported and opened in the Perfetto UI, where two SQL queries gave the duration of each evaluation (slice table) and the CPU time of the coroutine (DefaultDispatcher) and Room (arch_disk_io) threads while it was running (sched_slice table).

The same scenario was recorded before and after the change on a Samsung Galaxy A55 (SM-A556E, Android 14), starting the system trace with the app already open: open the Achievements view and go back to Home five times. Each recording contains 11 evaluations. The first one was left out, so both averages are calculated over the 10 evaluations triggered by the five rounds. The same evaluate wrapper and the AchievementsPerf log were present in both versions.

| Before (Perfetto, query results) | After (Perfetto, query results) |
|:---:|:---:|
| <img alt="o1" src="https://github.com/user-attachments/assets/79c67065-7dc4-480c-9169-d37d3de14ab6" /> <img alt="o2" src="https://github.com/user-attachments/assets/2dc8791d-b05a-4e9e-8d02-283599a47fc8" /> | <img alt="n1" src="https://github.com/user-attachments/assets/ca9232cd-5beb-479a-986a-6e299ece0ce6" /> <img alt="n2" src="https://github.com/user-attachments/assets/ad27e60f-f99f-4c62-8d7d-489347378e88" /> |

| Evaluation | Before: duration | Before: CPU time | After: duration | After: CPU time |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 34.4 ms | 46.5 ms | 14.6 ms | 16.3 ms |
| 2 | 40.8 ms | 55.2 ms | 11.3 ms | 14.3 ms |
| 3 | 25.5 ms | 33.7 ms | 11.7 ms | 15.5 ms |
| 4 | 34.2 ms | 46.8 ms | 28.7 ms | 35.8 ms |
| 5 | 39.5 ms | 56.3 ms | 21.5 ms | 28.3 ms |
| 6 | 39.6 ms | 53.5 ms | 25.4 ms | 30.2 ms |
| 7 | 35.6 ms | 49.0 ms | 20.0 ms | 21.5 ms |
| 8 | 36.6 ms | 50.5 ms | 31.1 ms | 36.0 ms |
| 9 | 33.3 ms | 44.7 ms | 13.0 ms | 14.7 ms |
| 10 | 37.9 ms | 49.8 ms | 28.9 ms | 32.1 ms |

| Metric | Before | After | Change |
|:---|:---:|:---:|:---:|
| Average evaluation time | 35.7 ms | 20.6 ms | 42.3% less |
| Average CPU time | 48.6 ms | 24.5 ms | 49.6% less |
| Queries for the usage history per evaluation | Backfill check + 60-day query, every time | Only when the day, the goal or today's goal status changes | — |

CPU time is higher than the evaluation time because the metrics are loaded by child coroutines that run in parallel on several threads, so their CPU time adds up. It is measured on the coroutine and Room threads during each evaluation, so it can also include other work running on those threads at the same moment.

**Impact:** The evaluation runs every time Home is shown, so it is one of the most frequent pieces of work in the app. Skipping the rules that could not have changed reduced the average evaluation time from 35.7 ms to 20.6 ms (42.3% less) and the CPU time from 48.6 ms to 24.5 ms (49.6% less), which means less battery used on each return to Home. The result for the user is the same, because an evaluation still runs completely whenever the day changes, the goal changes, today goes over the goal or the app process starts, and the focus rule is always checked.

### 3.4 Valentina Jiménez – Optimizing Focus session progress updates
Problem detected: The progress bar in the Focus session screen was being updated every second, even though such frequent visual updates were not necessary to communicate the user's progress. This caused unnecessary recompositions of the progress bar during an active focus session, increasing UI work without providing a meaningful visual benefit.

Strategy and justification: The progress bar update frequency was reduced from once every second to once every five seconds. The session timer continues updating every second, preserving the accuracy of the displayed time, while the progress bar refreshes less frequently. This separates the timer's need for precise updates from the progress bar's visual needs, reducing unnecessary UI recompositions without changing the session functionality.

Implementation:
- Before: The progress bar was updated every second along with the session timer.
- After: The progress bar is updated every five seconds, while the session timer continues updating every second.

Profiling evidence:

The experiment was conducted during a 60-second Focus session using Android Studio Layout Inspector and its recomposition counters. The number of recompositions of FocusProgressBar was recorded before and after the optimization.
<img alt="imagen" src="https://github.com/user-attachments/assets/4193bb02-500e-49bf-9848-cea3a1b75dc7" />
<img  alt="imagen" src="https://github.com/user-attachments/assets/8ded44f3-d475-40cd-8045-e2474356cfdc" />

Metric	Before	After	Change
Progress bar update interval	1 second	5 seconds	5× less frequent
FocusProgressBar recompositions	58	11	Approximately 81% fewer recompositions
Session timer update interval	1 second	1 second	No change

<img alt="imagen" src="https://github.com/user-attachments/assets/0f4d673b-b561-4f10-8c05-e070e1c94f5a" />

Impact: Reducing the progress bar update frequency decreased its recompositions from 58 to 11 during the 60-second test, an approximately 81% reduction. This avoids unnecessary UI work while preserving the timer's one-second updates and the user's ability to monitor the focus session. The optimization makes the Focus screen more efficient without changing its functionality or visual design.

### 3.5 Hernán Ramírez – Rebuilding only when the shown value changes

**Problem detected:** `AppHeader` and `SyncIndicator` watch the whole `GoalsViewModel` and `AchievementsViewModel`. `GoalsViewModel` calls `notifyListeners()` every minute, when its usage data refreshes, even if the streak did not change. As a result, the header rebuilds every minute with no visible change.

**Strategy and justification:** `context.select` reads a single value and rebuilds the widget only when that value changes. The header only needs the streak, and the indicator only needs two values, so the rest of the notifications are ignored.

**Code before:**
```dart
// AppHeader
final goalsVm = context.watch<GoalsViewModel>();
final streak = goalsVm.goal.currentStreak;

// SyncIndicator
final streakPending = context.watch<GoalsViewModel>().streakPendingSync;
final pendingUnlocks = context.watch<AchievementsViewModel>().pendingUnlocks;
```

**Code after:**
```dart
// AppHeader
final streak = context.select<GoalsViewModel, int>((vm) => vm.goal.currentStreak);

// SyncIndicator
final streakPending = context.select<GoalsViewModel, bool>((vm) => vm.streakPendingSync);
final pendingUnlocks = context.select<AchievementsViewModel, int>((vm) => vm.pendingUnlocks);
```

**Profiling evidence:** Run the app in profile mode (`flutter run --profile`), open DevTools → Performance, enable "Track widget builds", stay on Home for 5 minutes without interacting, and count the rebuilds of `AppHeader` and `SyncIndicator`. Then repeat the same procedure with the change.

| Metric | Before | After |
|---|---|---|
| `AppHeader` rebuilds in 3 idle minutes | 3| 1 |
| `SyncIndicator` rebuilds in 3 idle minutes | 4 | 1 |    

**Before**   
<img width="808" height="40" alt="WhatsApp Image 2026-11-28 at 4 30 47 AM" src="https://github.com/user-attachments/assets/e8355fea-9ef3-4670-bb06-01d43c1a025d" />    
<img width="1108" height="67" alt="WhatsApp Image 2026-11-28 at 4 29 15 AM" src="https://github.com/user-attachments/assets/27d1669c-a035-446a-bbb6-3e664e217ab4" />     


**after**    
<img width="810" height="42" alt="WhatsApp Image 2026-11-28 at 4 37 24 AM" src="https://github.com/user-attachments/assets/4713d1aa-0a42-4e17-ad6c-81d6a1be50bf" />    
<img width="798" height="32" alt="WhatsApp Image 2026-11-28 at 4 37 41 AM" src="https://github.com/user-attachments/assets/3bbba8ca-4b41-4d5d-b5e5-c1a6b670827b" />    



**Impact:** The CPU saving is small, so the value of this change is in the number of unnecessary rebuilds avoided, not in the time saved per frame.

### 3.6 Pablo Ramírez – Decoding images at their display size

**Problem.** Flutter decodes a network image at its full resolution and keeps it in the in-memory `ImageCache`, even if it is shown much smaller. The pet images come from the backend at 256×256 px but are shown at 44–64 dp (≈116–168 px on a 2.625 DPR device), and profile photos are 512×512 px but shown at 96 dp (≈252 px). Every decoded image uses `width × height × 4` bytes, so each pet thumbnail used ~262 KB instead of ~54 KB.

**Strategy.** Decode each image at the size it is actually drawn, so `cacheSize = size (dp) × devicePixelRatio`, passed as `memCacheWidth` to `CachedNetworkImage` and as `cacheWidth` to `Image.memory`. The image is downscaled once while decoding, so the cache stores a smaller bitmap and there is less pixel data to upload and draw on every frame.

**Profiling tool and scenario.** Flutter DevTools → Widget Inspector → **Highlight Oversized Images**, which inverts and flips every image decoded larger than needed and logs the extra memory it uses. We also read `PaintingBinding.instance.imageCache.currentSizeBytes` from the debug console. The same scenario was run before and after: hot restart (empty cache) → Friends list (5 pets) → My profile.

<img width="600" src="https://github.com/user-attachments/assets/24eeec87-fab7-4c93-af1c-8d47eb651608" />

#### Before

`lib/src/features/pet/view/pet_thumbnail.dart`
```dart
@override
Widget build(BuildContext context) {
  return Container(
    width: size,
    height: size,
    clipBehavior: Clip.antiAlias,
    decoration: BoxDecoration(
      color: AppColors.inputFill,
      borderRadius: BorderRadius.circular(size * 0.23),
      border: Border.all(color: AppColors.darkCoffee, width: 2),
    ),
    child: FutureBuilder<String?>(
      future: _imageUrl(petId, petMood),
      builder: (context, snapshot) {
        final url = snapshot.data;
        if (url == null) return _buildPaw();
        return CachedNetworkImage(
          imageUrl: url,
          fit: BoxFit.contain,
          // Pixel art, so it is scaled without blur
          filterQuality: FilterQuality.none,
          placeholder: (_, _) => _buildPaw(),
          errorWidget: (_, _, _) => _buildPaw(),
        );
      },
    ),
  );
}
```

`lib/src/features/profile/view/profile_avatar.dart`
```dart
final Widget content;
if (localPhoto != null) {
  content = Image.memory(localPhoto!, fit: BoxFit.cover);
} else if (url != null) {
  // Downloaded once and then read from the disk cache, also without connection
  content = CachedNetworkImage(
    imageUrl: url,
    fit: BoxFit.cover,
    placeholder: (_, _) => _initials(),
    errorWidget: (_, _, _) => _initials(),
  );
}
```

All pet thumbnails and the profile photo were flagged as oversized (inverted colors):

| Friends list | My profile |
|---|---|
| <img src="https://github.com/user-attachments/assets/152707e2-2c4d-4729-a13a-3e2613910b7d" width="250"> | <img src="https://github.com/user-attachments/assets/b029e753-1082-4139-aa3f-a5b255a8e694" width="250"> |


The console reports each pet decoded at 256×256 while drawn at 105×105, wasting ~283 KB per image:

<img src="https://github.com/user-attachments/assets/19bbf537-789d-4d50-b5b2-e89363475d68" width="800">


Image cache size after the scenario:

<img src="https://github.com/user-attachments/assets/e83bfe03-32b3-49b9-8e6d-3318e966cecf" width="500">


#### After

Lines marked with `+` are the ones added.

`lib/src/features/pet/view/pet_thumbnail.dart`
```diff
 @override
 Widget build(BuildContext context) {
+  // Decode the image at the size it is shown, not at its full resolution
+  final cacheSize = (size * MediaQuery.devicePixelRatioOf(context)).round();
+
   return Container(
     width: size,
     height: size,
     clipBehavior: Clip.antiAlias,
     decoration: BoxDecoration(
       color: AppColors.inputFill,
       borderRadius: BorderRadius.circular(size * 0.23),
       border: Border.all(color: AppColors.darkCoffee, width: 2),
     ),
     child: FutureBuilder<String?>(
       future: _imageUrl(petId, petMood),
       builder: (context, snapshot) {
         final url = snapshot.data;
         if (url == null) return _buildPaw();
         return CachedNetworkImage(
           imageUrl: url,
           fit: BoxFit.contain,
+          memCacheWidth: cacheSize,
           // Pixel art, so it is scaled without blur
           filterQuality: FilterQuality.none,
           placeholder: (_, _) => _buildPaw(),
           errorWidget: (_, _, _) => _buildPaw(),
         );
       },
     ),
   );
 }
```

`lib/src/features/profile/view/profile_avatar.dart`
```diff
+// Decode the image at the size it is shown, not at its full resolution
+final cacheSize = (size * MediaQuery.devicePixelRatioOf(context)).round();
+
 final Widget content;
 if (localPhoto != null) {
-  content = Image.memory(localPhoto!, fit: BoxFit.cover);
+  content = Image.memory(localPhoto!, fit: BoxFit.cover, cacheWidth: cacheSize);
 } else if (url != null) {
   // Downloaded once and then read from the disk cache, also without connection
   content = CachedNetworkImage(
     imageUrl: url,
     fit: BoxFit.cover,
+    memCacheWidth: cacheSize,
     placeholder: (_, _) => _initials(),
     errorWidget: (_, _, _) => _initials(),
   );
 }
```

No image is flagged anymore and no oversized warnings appear in the console:

| Friends list | My profile |
|---|---|
| <img src="https://github.com/user-attachments/assets/3f444da4-e047-45cd-a36c-281d026a41b8" width="250"> | <img src="https://github.com/user-attachments/assets/8ef98a77-ddfe-4d6e-87f3-fb1d1cc2e5d7" width="250"> |


Image cache size after the same scenario:

<img src="https://github.com/user-attachments/assets/ffa063a2-b97d-427c-a78b-827f1e45abe2" width="500">


#### Results

| Metric | Before | After |
|---|---|---|
| Images flagged as oversized | 7 (5 pets in Friends, pet and photo in profile) | 0 |
| Decoded size of one pet thumbnail | 256×256 px ≈ 262 KB | 116×116 px ≈ 54 KB (−79%) |
| `imageCache.currentSizeBytes` | 7,952,896 B (7.58 MB) | 6,646,272 B (6.34 MB) |
| Memory saved | | 1,306,624 B ≈ 1.25 MB (−16.4%) |

The −16.4% is measured over the whole image cache, which also holds images that were not changed (logo, icons, navigation art). The saving grows linearly with the number of friends, because every pet thumbnail and friend photo saves ~200 KB–750 KB of decoded memory. A smaller cache also means fewer evictions, so images already seen are less likely to be decoded again when the user scrolls or navigates back.


### 3.7 Laura Muñoz – Reducing unnecessary widget rebuilds in Focus Sessions

**Problem detected:** During an active Focus Session, the `FocusViewModel` notifies its listeners every second to update the remaining time and elapsed time. The main `ListenableBuilder` in `FocusScreen` listens to these notifications and rebuilds the entire screen, including the `Scaffold`, `Expanded`, and `ActiveFocusContent`. However, most of the content in the active session view does not change every second. Rebuilding these static widgets repeatedly creates unnecessary UI work.

**Strategy and justification:** The optimization separates the static content from the elements that need frequent updates. The `child` parameter of `ListenableBuilder` is used to preserve the `ActiveFocusContent` widget instead of recreating it every time the outer listener is notified. Inside `ActiveFocusContent`, individual `ListenableBuilder`s listen to the timer and progress bar values. This allows these dynamic elements to update independently, while the rest of the screen avoids unnecessary rebuilds. The timer continues updating every second, preserving its accuracy.

**Code before:**
```dart
@override
Widget build(BuildContext context) {
  return ListenableBuilder(
    listenable: widget.viewModel,
    builder: (context, _) {
      final state = widget.viewModel.state;

      return Scaffold(
        backgroundColor: AppColors.snow,
        body: Column(
          children: [
            Expanded(
              child: state.isTimerRunning
                  ? ActiveFocusContent(
                      state: state,
                      onStopFocus: widget.viewModel.cancelSession,
                    )
                  : FocusSetupContent(
                      state: state,
                      goalController: _goalController,
                      customDurationController: _customDurationController,
                      viewModel: widget.viewModel,
                    ),
            ),
          ],
        ),
      );
    },
  );
}
```

**Code after:**
```dart
@override
Widget build(BuildContext context) {
  return ListenableBuilder(
    listenable: widget.viewModel,
    child: ActiveFocusContent(
      viewModel: widget.viewModel,
      onStopFocus: widget.viewModel.cancelSession,
    ),
    builder: (context, activeContent) {
      final state = widget.viewModel.state;

      return Scaffold(
        backgroundColor: AppColors.snow,
        body: Column(
          children: [
            Expanded(
              child: state.isTimerRunning
                  ? activeContent!
                  : FocusSetupContent(
                      state: state,
                      goalController: _goalController,
                      customDurationController: _customDurationController,
                      viewModel: widget.viewModel,
                    ),
            ),
          ],
        ),
      );
    },
  );
}
```

Inside `ActiveFocusContent`, separate `ListenableBuilder`s were also implemented for the timer and progress bar, allowing them to update independently from the static content.

**Profiling evidence:**

The optimization was evaluated using Flutter DevTools → Performance → Rebuild Stats, with **Count widget builds** enabled. The before and after measurements were collected during the same focus-session interval. The rebuild counts were compared to identify how often the main screen and its children were rebuilt.

| Before | After |
|:---:|:---:|
| ![Before optimization](https://github.com/user-attachments/assets/98caf7bb-352d-41b4-abb7-18e582cf6149) | ![After optimization](https://github.com/user-attachments/assets/e0f37862-f4e3-429a-b5ba-bf5d53721c19) |

**Results:**

| Metric | Before | After | Change |
|:---|---:|---:|---:|
| `Scaffold` rebuilds | 43 | 6 | 86.0% fewer |
| Outer `ListenableBuilder` rebuilds | 43 | 6 | 86.0% fewer |
| `Expanded` rebuilds | 43 | 6 | 86.0% fewer |
| `ActiveFocusContent` | 43 | Not repeatedly rebuilt | — |
| Timer `ListenableBuilder` updates | Not separated | 6 | Dedicated listener |
| Progress bar `ListenableBuilder` updates | Not separated | 6 | Dedicated listener |

**Impact:** The optimization reduced the number of `Scaffold` rebuilds from 43 to 6 during the measured interval, an 86% reduction. By preserving `ActiveFocusContent` through the `child` parameter and separating the timer and progress bar listeners, the screen avoids rebuilding static content unnecessarily. The timer and progress bar continue to respond to session updates, improving UI rebuild efficiency without changing the focus session functionality.


## 4. New Views (Sprint 4)

<div align="center">

| Member | Platform | View | Description | Screenshot |
|:---:|:---:|:---|:---|:---:|
| Sara González | Kotlin | My Profile | Shows the user's photo (or initials), name, current streak, pet and latest badges. If a change has not reached the server yet, it shows "Saved on this phone. We'll sync it when you're back online." Opened from the user icon in the top bar. |<img alt="Friend Profile" src="https://github.com/user-attachments/assets/883cb59c-0975-4361-a482-045ce585d76a" width="180"/> |
| Sara González | Kotlin | Edit Profile | Changes the name and the photo (system Photo Picker). The photo is compressed and saved on the device before anything is uploaded, and a progress indicator is shown while it is processed. | <img alt="Screenshot 2026-11-28 at 1 52 32 AM" src="https://github.com/user-attachments/assets/d3dc9a6f-7ae5-4150-b563-87e23261aa4c" width="180"/> |
| Sara González | Kotlin | Friend Profile | Read-only profile of a friend with photo, name, streak, pet level and badges. Offline it shows the last saved version with "You're offline. Showing what you saw X ago", or a dedicated empty state if the profile was never opened. Opened by tapping a friend in the Friends view. | <img alt="Screenshot 2026-11-28 at 2 05 04 AM" src="https://github.com/user-attachments/assets/e8a7d1cb-6a00-4380-b12f-f360d88bf46f" width="180"/> |
| Juan Felipe Camelo | Kotlin | Achievements | Two-column grid with the five badges and "X of 5 unlocked". Locked badges are shown in gray with a progress bar and their progress (for example 3/7), and unlocked ones in color with "Unlocked dd/MM/yyyy". The medal images come from the backend and are cached on the device. If there is no connection, a notice explains whether the saved or the built-in achievements are shown, and if loading fails it offers "Try again". Opened from the achievements card on Home. |  <img alt="achiv_grid" src="https://github.com/user-attachments/assets/3cc12574-d4e1-4ca5-a736-ee96023a1b9e" /> |
| Juan Felipe Camelo | Kotlin | Achievement Detail | Large medal, name and description. A locked achievement shows a progress bar with "x/target · n to go"; an unlocked one shows its unlock date and whether it is "Saved to your account." or "Saved on this phone. It will be added to your account when you're online." Opened by tapping a badge in the grid; it shows the progress already calculated, read from the LruCache. | <img alt="achiv_detail" src="https://github.com/user-attachments/assets/83bf8bb4-2356-40bf-8333-22c5d25153d1" /> |
| Juan Felipe Camelo | Kotlin | Achievement Unlocked (celebration) | Dialog shown once for each new badge, on Home or in the Achievements view, with the medal, its name and its description. If several badges unlock at the same time, they are shown one after the other. Without connection, it explains that the unlock is saved on the phone and will be added to the account later. | <img alt="celebrate_achiv" src="https://github.com/user-attachments/assets/e1e1f4f6-fa92-4df8-b2e8-46aecfd90a5b" /> |
| Juan Felipe Camelo | Kotlin | Home (achievements card) | Card under the pet with "X of 5 unlocked" that opens the Achievements view. The count is recalculated every time Home is shown, and Home shows its own offline notice. The three cards fit on the screen without scrolling. | <img alt="achiv_button" src="https://github.com/user-attachments/assets/9dca977b-1055-477d-88f6-f9e54c675ef3" /> |
| Valentina Jiménez | Kotlin | Focus Mode | Allows users to start and manage Pomodoro focus sessions, track their progress through a visual progress bar, and monitor the remaining time. The app detects when a focus session is interrupted and displays a recovery screen with the option to continue the previous session, start a new one, or abandon it. When a session is completed, a completion screen displays the total focus time and XP earned. | <img width="287" height="570" alt="imagen" src="https://github.com/user-attachments/assets/d9571291-2c88-4d93-9a8c-268e3786bdb1"  /> <img width="293" height="553" alt="imagen" src="https://github.com/user-attachments/assets/8d8aca88-33e7-4572-8f45-446aa60b2b6f" /> |
| Hernán Ramírez | Flutter | Achievements (Logros) | Grid of five badges, each one showing its progress (for example 3/7) or its unlock date. The medal images come from the backend and are cached on the device. If the catalog was loaded from the local copy, the screen shows an offline banner. If unlocks are waiting to upload, it shows a pending-sync note. Opened from the achievements card on Home. Developer tools are hidden behind a seven-tap gesture on the title and only work in debug or profile builds. |<img width="287" height="570" alt="WhatsApp Image 2026-11-28 at 4 12 17 AM" src="https://github.com/user-attachments/assets/ee75d846-891f-4704-8981-854673b813f1" /> <img width="287" height="570" alt="WhatsApp Image 2026-11-28 at 4 10 08 AM" src="https://github.com/user-attachments/assets/932740da-bdd1-4820-ac36-40cac6bdfb20" /> <img width="287" height="570" alt="WhatsApp Image 2026-11-28 at 4 10 08 AM (1)" src="https://github.com/user-attachments/assets/19d02cd0-c38a-45c8-bb7e-f500c7d2774b" /> <img width="437" height="897" alt="pendiente por sync" src="https://github.com/user-attachments/assets/02c2d0ab-4d62-44ee-8617-14d3bdf35f89" />|
| Pablo Ramírez | Flutter | My Profile (view and edit) | Shows the user's photo, name, streak, friend code and pet with its mood. The same screen switches to edit mode to change the name and to take, choose or remove the photo. Opened from the Friends view. | <table><tr><td><img alt="My Profile" src="https://github.com/user-attachments/assets/179df7b2-850b-40f9-918e-8c1734f8f90c" width="180"/></td><td><img alt="Friend Profile" src="https://github.com/user-attachments/assets/e7474b77-f302-4872-b96c-a3502a7e6321" width="180"/></td></tr></table> |
| Pablo Ramírez | Flutter | Friend Profile | Read-only profile of a friend with photo, name, streak and pet with its mood, and when it was last updated. Opened by tapping a friend in the Friends view. | <img alt="vista3" src="https://github.com/user-attachments/assets/e1069a2d-6500-4285-9e1d-308599d0a44b" width="180"/> |
| Laura Muñoz | Flutter | Focus Sessions – Recovery and Completion | When a focus session is interrupted, users are presented with a recovery screen where they can choose to continue the previous session, start a new one, or abandon it. If they complete the Pomodoro, a separate completion screen summarizes their focus time and displays the XP earned. These views help users manage interruptions and recognize their progress after completing a focus session. | <img width="220" alt="Recovery screen" src="https://github.com/user-attachments/assets/a669e988-0ed4-47d1-b948-f21e5531185e" /> <img width="220" alt="Completion screen" src="https://github.com/user-attachments/assets/93a9a926-5551-4375-870a-f356af109a36" /> |



</div>

---

## 5. Features, Views and Business Questions

### 5.1 Features and Views Matrix

<div align="center">

| Member | Sprint 2 | Sprint 3 | Sprint 4 | Views |
|:---:|:---|:---|:---|:---|
| Sara González | Context-aware offline activities<br>Type 2 BQ: Screen-Time Reduction Progress (BQ3) | Flagged apps with daily limits (ONB-04)<br>Activity logs sync and timer recovery (V10)<br>Daily usage sync, including time on flagged apps<br>Friends MVP<br>Type 4 BQ: acceptance by time and place (BQ12) | Profile: own profile with editable name and photo, friend profile with streak, pet level and badges<br>Offline sync of profile changes and friend visits<br>Type 3 BQ: friend profile visits vs. streak (BQ19) | Progress & Statistics View<br>Flagged Apps View + daily limit sheet<br>Offline Activities View<br>Activity Detail View<br>Active activity banner<br>Friends View<br>My Profile View<br>Edit Profile View<br>Friend Profile View<br>BQ19 section in the analytics dashboard |
| Juan Felipe Camelo | Account Authentication<br>Daily Screen-Time Goal | Virtual pet: selection, mood and backend sync<br>Type 3 BQ: active virtual pet vs. focus session length (BQ8) | Achievements and badges in Kotlin: catalog from the backend with local fallbacks, rule evaluation on the device and five unlockable badges<br>Unlock celebration, shown once per badge<br>Background sync of unlocks with WorkManager<br>Micro-optimization of the rule evaluation<br>Type 3 BQ: screen time before vs. after the first achievement (BQ23) | Login<br>Sign-up<br>Recover Password<br>Home (V1) with pet card and achievements card<br>Pet selection dialog<br>BQ8 section in the analytics dashboard<br>Achievements View<br>Achievement Detail View<br>Achievement Unlocked dialog<br>BQ23 section in the analytics dashboard |
| Valentina Jiménez | Backend / External Service Connection<br>Phone-checking Behavior Detection | Focus Mode with Pomodoro sessions and soundscapes<br>Visual session progress tracking with optimized progress bar updates<br>Focus session interruption detection and recovery<br>Session completion screen with focus time and XP earned<br>Type 2 BQ: Focus session effectiveness (BQ4)<br>Type 2 BQ: Focus session recovery (BQ5) | Focus session persistence and recovery after leaving and reopening the app<br>Focus session recovery analytics through the backend<br>Progress bar micro-optimization to reduce unnecessary recompositions<br>Type 2 BQ: Focus session effectiveness (BQ4)<br>Type 2 BQ: Focus session recovery (BQ5) | Focus View<br>Detailed Statistics View<br>Active Focus Session View<br>Focus Interrupted / Recovery Screen<br>Focus Session Completed Screen<br>BQ4 and BQ5 sections in the analytics dashboard |
| Hernán Ramírez | User Authentication<br>Smart Feature (Personalized Objectives) | Smart Feature with streak simulation (BQ18)<br>Virtual pet: selection, mood and backend sync | Achievements and badges: catalog from the backend, local evaluation and five unlockable badges<br>Streak and longest streak synced to the cloud<br>Password policy checklist and clearer sign-up and login errors<br>Sync indicator and pending-sync notes | Login<br>Sign-up<br>Recover Password<br>Home (goal and pet management, achievements card)<br>Achievements View (Logros)<br>Sync indicator in the header<br>Pending-sync notes on Home and Achievements |
| Pablo Ramírez | Type 2 BQ: Screen-Time Reduction Progress (BQ2)<br>Context-aware offline activities | Activity logs sync and timer recovery<br>Type 2 BQ: screen time avoided with offline activities (BQ6)<br>Type 4 BQ: acceptance by time and place (BQ12)<br>Flagged apps with daily limits<br>Daily usage sync, including time on flagged apps<br>Friends | Profile: own profile with editable name and photo (camera, gallery or remove), friend profile with streak and pet mood<br>Pet and mood shown in the Friends list<br>Type 1 BQ: friend profile load time by source (BQ20) | Progress & Statistics View<br>Flagged Apps View + daily limit sheet<br>Offline Activities View<br>Activity Detail View<br>Active activity banner<br>Friends View<br>My Profile View<br>Friend Profile View<br>BQ20 section in the analytics dashboard |
| Laura Muñoz | Phone-checking Behavior Detection<br>Backend / External Service Connection | Focus sessions success rate (BQ17) Type 2<br>Intentional vs. impulsive check-ins (BQ16)Type 2 | Focus session recovery and persistence after leaving and reopening the app<br>Focus session completion screen with focus time and XP earned<br>Micro-optimization of unnecessary widget rebuilds in the active focus session view<br>Type 2 BQ: User Focus Habits and Consistency (BQ22) | Detailed Statistics View<br>Focus View<br>Focus Session Recovery View<br>Focus Session Completed View<br>BQ16, BQ17 and BQ22 sections in the analytics dashboard |

</div>

### 5.2 BQs Matrix

<div align="center">

| Responsible | Platform | Business Question | Type | Rationale |
|:---:|:---:|:---|:---:|:---|
| Sara González | Kotlin | Do users who visit their friends' profiles at least 3 times a week maintain longer streaks than users who don't? (BQ19) | Type 3 | Evaluates whether the social feature contributes to the intended behavior change, to decide if it should be kept or expanded. Each time a friend's profile is opened, the app stores the visit locally and a worker sends it to the backend, which saves only viewedAt in users/{uid}/profileViews (who was visited is never stored). The analytics service takes users with at least one friend, counts their visits in the last 7 days and splits them into two groups (3 or more vs. fewer). For each group it shows the number of users and the average and median streak from progress/current. Groups with fewer than 5 users are shown with a "Small sample" note, since this is an internal product analysis and only aggregates are displayed. The dashboard currently includes synthetic users test_user_bq19_*. |
| Juan Felipe Camelo | Kotlin | Does daily screen time go down after users unlock their first achievement? (BQ23) | Type 3 | Evaluates whether the achievements feature contributes to the intended behavior change, to decide if it should be kept or redesigned. The app evaluates each achievement on the device and AchievementSyncWorker uploads every unlock, which the backend stores in users/{uid}/achievements/{achievementId}; the daily screen time is already synced to users/{uid}/usage/{date}. The analytics service takes each user's first unlock and compares their average daily screen time in the 7 days before it with the 7 days after it, excluding the unlock day, the current day (which is not finished yet) and days without data. A user is only counted with at least 3 valid days on each side. It shows the average before and after, the average and median change, and how many users went down or up. With fewer than 5 users nothing is shown, and the uid is used only to group each user's data and is never returned. Limits: it shows a relation, not a cause (the first achievement already requires a good day), and only synced data is counted. The dashboard currently includes synthetic users test_user_bq23_* created with a seed script. |
| Valentina Jiménez | Kotlin | How effectively does BreakLoop recover users' active focus sessions after they leave and reopen the application? (BQ5) | Type 2 | Evaluates whether users can resume an interrupted focus session without losing their progress. The app stores focus-session information locally and uses the `recoveryCount` field to track recoveries. The backend retrieves eligible focus-session records from Firestore and calculates the number of sessions recovered, total recoveries, and average recovery count. This helps determine whether session persistence and recovery work as intended, allowing users to continue focusing instead of restarting their sessions. |
| Hernán Ramírez | Flutter | Which achievements do users unlock the most? (BQ21) | Type 3 | Shows which milestones users reach and which ones nobody reaches, so the team can tell whether the achievements motivate consistent use or are too difficult to be useful. The app evaluates each achievement on the device and, when an unlock is synced, the backend stores it in users/{uid}/achievements/{achievementId}. The analytics service reads that collection group and counts the distinct users who unlocked each achievement, together with their share of the users who have at least one unlock. All catalog achievements are listed, including those with zero unlocks. The uid is used only to count users and is never returned. Limits: only synced unlocks are counted, and the share is calculated over users with at least one unlock, not over all users. |
| Pablo Ramírez | Flutter | How much faster are a friend's profile details (name, streak and pet) shown when they come from the memory cache or local storage than when they come from the network? (BQ20) | Type 1 | Measures whether the caching and local storage strategies of the profile feature make a real difference for the user. Each time a friend's profile is opened, the app logs the first source shown (memory LRU or SQLite) and, when online, the time until Firestore answered, in `users/{uid}/profileLoadEvents` (source, loadMs, timestamp). Logging the network time on every opening gives each load a baseline to compare with. The analytics service reads the events with a collection group query and shows, for each source, the number of loads, the median and average time, and how many times faster it is than the network. The median is used so one slow answer does not distort the result. Photos and pet images are loaded separately and are not included. |
| Laura Muñoz | Flutter | How frequently do users complete focus sessions, and how does their engagement change over time? (BQ22) | Type 2 | Analyzes whether users are building consistent focus habits through BreakLoop's Focus Sessions feature. The backend reads focus-session records from Firestore (`users/{uid}/focusSessions`) and aggregates the total number of sessions, the number of unique users, and session activity by day and week. This allows the team to observe how frequently users complete focus sessions and how their engagement evolves over time. The dashboard also shows engagement per user to identify usage patterns. Only data already synced to Firestore is included; no additional events are required. |

</div>

### 5.3 BQ Changes from Sprint 3

| BQ | Change | Reason |
|---|---|---|
| BQ5 (new) | Added a new Type 2 question: "How effectively does BreakLoop recover users' active focus sessions after they leave and reopen the application?" | The Focus feature was expanded to detect session interruptions and allow users to resume an active session without losing their progress. No existing question specifically evaluated whether this recovery mechanism works as intended. This question measures the effectiveness of session persistence and recovery using the `recoveryCount` data collected by the app. |
| BQ19 (new) | Added a new Type 3 question: "Do users who visit their friends' profiles at least 3 times a week maintain longer streaks than users who don't?" | The Sprint 1 list had no question about the social features. Since Friends and profiles are now part of the gamification pillar, this question checks whether they support the behavior change. Type 2 already had many questions, so a feature-analysis question was preferred. |
| BQ20 (new) | Added a new Type 1 question: "How much faster are a friend's profile details shown when they come from the memory cache or local storage than when they come from the network?" | The profile feature added a memory LRU cache and local storage, and no existing question measured whether they make a difference for the user. A Type 1 question checks it with real load times collected by the app. |
| BQ21 (new) | Added a new Type 3 question: "Which achievements do users unlock the most??" | Achievements are a new feature that we added and thus we're interested in how to design our achievements so that they are the mmost helpful and atainable by our users. In that sense, we count for each achivement how many users have achieved it.|
| BQ22 (new) | Added a new Type 2 question: "How frequently do users complete focus sessions, and how does their engagement change over time?" | The existing BQs did not analyze users' focus-session habits or whether they develop consistency over time. BQ22 uses focus-session data already stored in Firestore to aggregate completed sessions and user activity by day and week, without requiring new events or data collection. |
| BQ23 (new) | Added a new Type 3 question: "Does daily screen time go down after users unlock their first achievement?" | BQ21 counts how many users unlock each achievement, but no question checked whether unlocking achievements goes together with less screen time, which is what the feature is for. It reuses data the apps already sync (unlocks and daily usage), so no new event was needed. |

---

## 6. Eventual Connectivity
_Sprint 2 and 3 strategies are described in [Sprint 3 (3. Eventual Connectivity)](Sprint-3#3-eventual-connectivity). This table lists the strategies added in Sprint 4._

| Member | Platform | Functionalities | Implemented strategies | Justification |
|:---|:---:|:---|:---|:---|
| Sara González | Kotlin | Own profile; Profile photo; Friend profile; Friend visits (BQ19) | Local-first own profile: name and photo path are saved in DataStore with pending = true and an updatedAt timestamp, and the photo file is stored on the device, so My Profile and Edit Profile work fully offline.<br>Deferred upload: MyProfileSyncWorker (CoroutineWorker, NetworkType.CONNECTED, unique work) uploads the photo to Firebase Storage and sends name and photo URL with PUT /api/users/me/profile. It is marked as synced only if updatedAt did not change during the upload, so an edit made meanwhile is not lost.<br>Friend profile: memory cache → network → Room. With network, both requests run in parallel and the result is saved; without network, or if the request fails, the last saved profile is shown with "You're offline. Showing what you saw X ago"; if it was never opened, a dedicated empty state with Retry is shown. A 404 shows its own state.<br>Friend visits: every visit is stored in Room (pending_profile_view_log) and ProfileViewSyncWorker (network constraint, APPEND_OR_REPLACE, exponential backoff from 30 s) sends them, keeping the original viewedAt. 401 and 5xx are retried; 400 is discarded. | The profile must open and be editable without connection, while Storage and the backend need the network. Changes and visits can wait, so they are queued and WorkManager sends them even if the app was closed. Each view explains its own offline situation instead of a generic error. Known limitation: if the server stores a visit but the response is lost, the retry counts it twice; using viewedAt as the document id would make it idempotent. |
| Juan Felipe Camelo | Kotlin | Achievements View; Achievement Detail; Unlock celebration; Home with pet (achievements card); Unlock upload (BQ23) | Catalog: network first, and the response is saved as achievements_catalog.json in filesDir. Without network, the saved file is used, and on a first launch without network, the copy bundled in assets/achievements.json, so the five achievements are always shown.<br>Local-first unlocks: the rules run on the device, so progress, unlocks and celebrations work fully offline. Each unlock is stored in Room (user_achievements) with synced = false and the date the phone unlocked it.<br>Deferred upload: after every evaluation that leaves pending rows, AchievementSyncWorker (CoroutineWorker, NetworkType.CONNECTED, unique work achievement-sync with REPLACE, linear backoff from 10 s) sends each pending row with PUT /api/users/{uid}/achievements/{achievementId}. A 2xx answer marks the row as synced; a 404 (achievement no longer in the catalog) is also marked, so it is never retried; any other error makes the worker return retry.<br>Reconnection: the ViewModel observes the connection with the same ConnectivityObserver as the Focus tab, and when the network returns while the Achievements view shows an offline copy, the catalog is loaded again from the server.<br>Own messages per view, using the same notice style as the Focus tab, which also shows "Internet connection restored" for 3 s: Home says "No internet connection. Your screen time, streak and achievements keep counting on this phone."; the Achievements view says it is showing the saved achievements, or the built-in ones with medal images pending; the detail says the achievement is saved on this phone and will be added to the account (or that progress is calculated on the phone), and also shows "Saved to your account." or "Saved on this phone. It will be added to your account when you're online." according to the sync state; the celebration dialog explains that the unlock is saved on the phone. A medal that was never downloaded shows a trophy placeholder, and the detail adds "The medal image will appear when you're online." | The achievements must work without connection, because they depend on data that is already on the phone (usage, goal and focus sessions), while the catalog, the medal images and the account need the network. The catalog has three sources so the screen is never empty, and unlocks are queued so WorkManager uploads them even if the app was closed. The backend keeps the earliest unlock date, so sending the same unlock twice is safe. Each view explains its own offline situation instead of a generic error. Known limitations: the unlock date is the moment the app evaluated the rules (when Home or the Achievements view is shown), not the exact moment the condition was met; if the server fails while the phone has connection, the saved catalog is shown without a message, because the notice depends on the connection state; and the Kotlin app does not download unlocks made on another device yet. |
| Valentina Jiménez | Kotlin | Focus Mode; Pomodoro sessions; Focus session progress tracking; Interruption detection and session recovery; Session completion and XP tracking (BQ5) | **Local session persistence:** Focus session data is stored locally using Room, allowing the application to preserve session progress when users leave or close the app.<br>**Interruption detection and recovery:** The app detects when an active focus session is interrupted and displays a recovery screen with options to resume the previous session, start a new one, or abandon it.<br>**Session completion:** When the timer reaches the end of the session, a completion screen displays the total focus time and XP earned.<br>**Background synchronization:** WorkManager and `FocusSessionWorker` handle synchronization of unsynced focus-session records when network connectivity is available.<br>**Progress bar optimization:** The progress bar updates every five seconds instead of every second, while the session timer continues updating every second. | Focus sessions must remain available even when users leave the application or temporarily lose connectivity. Local persistence prevents session progress from being lost, while interruption detection provides a clear way to resume focusing. WorkManager supports reliable synchronization without requiring the user to keep the app open. Finally, reducing progress bar updates avoids unnecessary UI recompositions while preserving timer accuracy and the overall user experience. |
| Hernán Ramírez | Flutter | Achievements (unlocks and catalog); Streak and longest streak | Achievements: unlocks are saved locally first in SQLite with isSynced = 0. After each evaluation, pending unlocks are uploaded with PUT /api/users/{uid}/achievements/{id}, and each successful upload marks its row as synced. If the upload fails, the row stays pending and the next evaluation retries it. When the screen opens, the cloud unlocks are downloaded and merged, and the earliest date wins. Reset deletes in the cloud first; if that fails, the local data is kept.<br>Streak: a change sets streakPendingSync. The flag is cleared before the request and set again if the request fails. The upload is retried on each one-minute refresh. If the device has no local history on first launch, the cloud streak is restored. | Both are queued locally, so the screens work offline and nothing is lost if the app is closed. The backend makes retries safe: each achievement has its own document, and the backend keeps the earliest unlock date, so sending the same unlock twice does not create duplicates. Known limitations: pending achievements are retried only when the screen is evaluated, with no background worker or connectivity listener. The streak is retried only while the app is open. |
| Pablo Ramírez | Flutter | Own profile; Friend profile; Profile photo | **Local-first own profile:** the last profile is saved on the device and shown first; it is then refreshed from Firestore when there is connection.<br>**Deferred changes:** a name or photo changed offline is saved on the device (pending name, photo file and a pending flag) and sent by `ProfileSyncWorker` (workmanager, network constraint, replace unique work, linear backoff from 10 s). A pending photo means the server must match the device, so the file is uploaded, or the photo is removed if there is no file.<br>**Friend profile:** memory cache → local database → Firestore stream. Snapshots from Firestore's own cache are skipped so an empty offline snapshot never replaces the saved profile.<br>**Prefetch:** when the Friends list loads, the profiles of friends not saved yet are downloaded so they can be opened offline.<br>**Connection changes:** `connectivity_plus` updates the screen and reloads the own profile when the network returns. | The profile must open and be editable without connection, while Firestore and Storage need the network. Changes that can wait are queued, and WorkManager sends them even if the app was closed. Messages explain each case instead of a generic error. |
| Laura Muñoz | Flutter | Focus Sessions; Pomodoro session persistence and recovery; Session synchronization with Firestore | **Local storage:** Focus-session information is saved locally using SharedPreferences, allowing the app to preserve the session state when the user leaves the application or loses connectivity.<br>**Session recovery:** When the user returns, the app checks for a saved session and displays options to continue it, start a new one, or abandon it.<br>**Deferred synchronization:** Focus-session information is synchronized with Firestore when connectivity is available, allowing locally saved session data to reach the user's account once the device is online. | Focus sessions should remain usable even when the user temporarily loses internet connectivity or leaves the application. Saving session information locally prevents progress from being lost, while synchronization with Firestore ensures that session records are eventually stored in the user's account when connectivity returns. |

## 7. Local Storage
_Sprint 2 and 3 strategies are described in [Sprint 3 (4. Local Storage)](Sprint-3#4-local-storage)._

| Member | Platform | Functionalities | Information stored | Mechanisms used | Justification |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | Own profile; Profile photo; Friend profile; Friend visits | DataStore Preferences: own profile in five keys that include the uid (profile_name_, profile_local_photo_, profile_remote_photo_, profile_pending_, profile_updated_at_), in the shared user_preferences file.<br>File: compressed photo avatar_<timestamp>.jpg in filesDir/profile, written as .tmp and renamed when complete; older photos are deleted.<br>Room: friend_profiles (uid, displayName, photoUrl, streak, petLevel, badgesJson, fetchedAt) with @Upsert, and pending_profile_view_log (viewedAt). | DataStore exposed as a Flow, internal storage files, Room entities and DAOs with suspend functions. | The own profile is a few small values always read together, so key-value storage is enough, and uid-based keys keep accounts on the same phone apart. The photo is binary, so it is a file and not a database value; filesDir is used instead of cacheDir because Android can clear the cache. Friend profiles and pending visits are records looked up by key, so Room fits them. |
| Juan Felipe Camelo | Kotlin | Achievements (unlocks, catalog, celebrations and medal images) | Room: user_achievements (uid, achievementId, unlockedAt, synced) with primary key (uid, achievementId), inserted with OnConflictStrategy.IGNORE.<br>DataStore Preferences: file achievement_prefs with a string set seen_celebrations_<uid> that holds the ids whose celebration was already shown.<br>File: achievements_catalog.json in filesDir with the last catalog received, written as .tmp and renamed when complete. The file achievements.json is bundled in assets as a read-only copy of the backend catalog.<br>Medal images: PNG files kept by Coil's disk cache in cacheDir/achievement_icons (see Caching). | Room entity and DAO with suspend functions (insertAll, getForUser, getUnsynced, markSynced), DataStore Preferences read with first(), internal storage files and AssetManager, Coil DiskCache. | Unlocks are records per user and achievement that need a sync flag, so a Room table fits them, and IGNORE keeps the first unlock date, so an achievement stays unlocked even if the streak breaks later. The seen celebrations are a small set read once per evaluation, so key-value storage is enough, and the uid in the key keeps different accounts on the same phone apart. The catalog is read as one unit and can change on the server, so it is a file; filesDir is used instead of cacheDir because Android can clear the cache, and writing to a temporary file first means a crash never leaves half a catalog. The bundled copy guarantees a catalog on a first launch without network. |
| Valentina Jiménez | Kotlin | Focus Mode; Pomodoro sessions; Detailed Statistics; Phone-checking behavior tracking | **Room:** Focus session records, including session progress and synchronization status (`synced`), stored in `FocusSessionEntity`.<br>**SharedPreferences:** Phone-checking records containing pickup timestamps, intentionality classification, and synchronization status (`isSynced`), stored as JSON. | Room database with `FocusSessionEntity` and `FocusSessionDao`; SharedPreferences with JSON serialization through `PhoneCheckRepository`. | Focus sessions contain structured information that must remain available when the application is closed or the device is offline, making Room suitable for persistent storage and later synchronization. Phone-checking events are stored as JSON in SharedPreferences, allowing the app to retain records locally and synchronize them with the backend when connectivity is available. |
| Hernán Ramírez | Flutter | Achievements; Streak and longest streak; Achievement catalog | SharedPreferences: daily limit, pending limit, current streak, longest streak, last evaluation date, streakBrokenToday and streakPendingSync.<br>SQLite (achievements.db): table achievements(uid, achievementId, unlockedAt, isSynced) with primary key (uid, achievementId).<br>File: the catalog JSON in the application support directory, written to a temporary file and then renamed. | shared_preferences, sqflite, dart:io with path_provider | The streak and its flags are a few small values read together, so key-value storage fits. Unlocks are records per user and achievement, and they need an isSynced flag to be uploaded later, so a relational table fits. The uid in the key keeps different accounts on the same phone apart. The catalog can grow and is read as one unit, so it is stored as a file instead of in SharedPreferences. Writing to a temporary file first means a crash never leaves a half-written catalog. |
| Pablo Ramírez | Flutter | Own profile; Friend profile; Profile photo | **Relational (sqflite):** `friend_profiles` (uid, displayName, photoUrl, friendCode, streak, petId, petMood, updatedAt).<br>**Key-value (SharedPreferences):** own profile as JSON, pending name and pending photo flag.<br>**File:** compressed profile photo in `profile/{uid}.jpg` inside the app support directory. | `sqflite`, `shared_preferences`, `dart:io` with `path_provider` | Friend profiles are records with the same fields and are looked up by uid, so a relational table fits them and keeps `updatedAt` for "Updated X ago". The own profile is a single small object, read once per screen, so key-value storage is enough. The photo is binary data that is shown offline and read by the worker to upload it, so it is kept as a file instead of inside a database. |
| Laura Muñoz | Flutter | Focus Sessions; Pomodoro session persistence and recovery | **SharedPreferences:** Focus sessions are stored under the `local_focus_sessions` key as a JSON array. Each session contains its `id`, `userId`, `startTime`, `duration`, `sessionType`, `sessionStatus`, `xpEarned`, `isSynced`, `focusGoal`, `pausedAt`, `totalPausedSeconds`, `elapsedSeconds`, `remainingSeconds` and `lastUpdatedAt`. | `shared_preferences`, `FocusSessionRepository` and `FocusSessionModel`. The repository serializes sessions using `jsonEncode()` and `toMap()`, and retrieves them using `jsonDecode()` and `FocusSessionModel.fromMap()`. Date values are stored as epoch milliseconds. Existing sessions are updated by their id, and the local JSON array is rewritten after changes. | SharedPreferences is suitable for this implementation because the app stores the session list locally as a single JSON value. This allows session information, including elapsed time, remaining time and pause state, to be recovered when the user returns to the application. The `isSynced` field also tracks whether a session has been synchronized with Firestore, allowing the app to distinguish between locally saved and synchronized records. |

## 8. Multi-threading and Concurrency
_Sprint 2 and 3 strategies are described in [Sprint 3 (5. Multi-threading and Concurrency)](Sprint-3#5-multi-threading-and-concurrency)._

| Member | Platform | Functionalities | Concurrent or asynchronous operations | Background task management | Justification |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | Friend profile; Profile photo; Profile sync | Nested coroutines with I/O: the friend profile is loaded inside withContext(Dispatchers.IO), where a coroutineScope starts two async children (public profile and badges) that run in parallel, so the wait is the slowest request instead of the sum of both. If one fails, the scope cancels the other.<br>One coroutine on Main and one on I/O: when a photo is picked, viewModelScope.launch runs on Main to show the saving state, and the decoding, compression and file writing run on Dispatchers.IO inside the data source.<br>Visit logging: started in its own launch, so it never delays the profile.<br>Race conditions: "mark as synced" is a single atomic DataStore edit that checks updatedAt. | MyProfileSyncWorker and ProfileViewSyncWorker are CoroutineWorkers scheduled through WorkManagerSyncScheduler. Cancellation is not caught, so a cancelled coroutine stops instead of being treated as a network error. | Network, file and image work never run on the main thread. Parallel requests shorten the friend profile load, and work tied to viewModelScope is cancelled when the user leaves. |
| Juan Felipe Camelo | Kotlin | Achievement evaluation; Catalog loading; Unlock sync | Nested coroutines with I/O: AchievementRepository.evaluate first reads, inside withContext(Dispatchers.IO), what changed since the last evaluation (unlocked ids, daily goal and today's screen time). Then a second withContext(Dispatchers.IO) opens a coroutineScope whose async children run in parallel: one fills the missing days of the last week in Room and reads the last 60 days of usage, one counts the completed focus sessions, and one calculates the streak after awaiting the days. If one child fails, the scope cancels the others.<br>CPU work on Default: the rules run on Dispatchers.Default, since they are calculations and not I/O.<br>One coroutine on Main and one on I/O: AchievementsViewModel launches on Main with viewModelScope, the catalog download, the file and the Room writes run on Dispatchers.IO, and the result comes back to Main to update the StateFlow and show the celebrations one after the other.<br>Cancellation: a new load cancels the previous job, and CancellationException is rethrown everywhere, so leaving the screen is not treated as an error.<br>Race conditions: Home and the Achievements view create separate repositories, so the key of the last usage evaluation is kept in a ConcurrentHashMap in the companion object; Room inserts with IGNORE, so two evaluations inserting the same unlock keep a single row with the first date. | AchievementSyncWorker is a CoroutineWorker scheduled as unique work (achievement-sync, REPLACE) with a network constraint, so only one upload job is queued and it reads every pending row from Room. CancellationException is rethrown, so a stopped worker is not treated as a failed upload. | Room, DataStore, files and the network never run on the main thread. Loading the metrics in parallel makes the wait the slowest query instead of the sum of all of them, and moving the rules to Default keeps the I/O threads for I/O. Work tied to viewModelScope stops when the user leaves the screen. |
| Valentina Jiménez | Kotlin | Focus session persistence and recovery; Focus session synchronization; Progress bar optimization | **Session recovery:** The app restores the saved focus-session state when the user returns to an interrupted session, allowing the session to continue without restarting.<br>**Progress updates:** The session timer updates every second, while the progress bar updates every five seconds, reducing unnecessary UI recompositions.<br>**Asynchronous synchronization:** Unsynchronized focus-session records are submitted to the backend without blocking the user interface. | WorkManager schedules `FocusSessionWorker` with a network connectivity constraint to synchronize pending focus-session records. Unique work with `ExistingWorkPolicy.KEEP` prevents duplicate synchronization work from being enqueued while an equivalent task is already pending or running. | Session recovery must preserve the user's progress when the application is closed or interrupted. Background synchronization allows stored records to reach the backend when connectivity is available without requiring the user to keep the application open. Updating the progress bar less frequently also reduces unnecessary UI work while maintaining the timer's one-second accuracy. |
| Hernán Ramírez | Flutter | Achievement evaluation; Achievement sync; Streak sync | Isolate: Isolate.run evaluates the rules with plain input and output. Database writes stay on the main isolate, because plugin channels are not available inside isolates.<br>async / await: AchievementsViewModel.load() runs the steps in order: catalog, input, evaluation, upload, download.<br>Unawaited work: the streak upload runs in the background during the one-minute refresh, without blocking the UI.<br>Guards and request ids: re-entrancy flags (_isProcessingRollover, _syncingStreak, _syncing) prevent two runs from overlapping. Request ids discard results from older requests that finish later. | No background task for achievements yet. WorkManager is used only by the pet. The one-minute Timer.periodic in GoalsViewModel triggers the streak upload while the app is open. | Rule evaluation runs on the isolate so long histories do not drop frames. Flags and request ids keep overlapping refreshes from writing the same data twice or showing a result from an older request. |
| Pablo Ramírez | Flutter | Own profile; Friend profile; Profile photo | **Isolate:** the picked photo is decoded, rotated, cropped to 512 × 512 and encoded as JPG (quality 80) with `Isolate.run` and the pure Dart `image` package.<br>**Future with handler:** the photo upload uses `.then` / `.catchError`, so the screen is not blocked and a failed upload is queued for the worker.<br>**async / await:** loading and saving the profile, reading the device first and then Firestore.<br>**Stream:** the friend profile listens to Firestore `snapshots()` of the profile and progress documents.<br>**Parallel reads:** `Future.wait` reads both documents at the same time and prefetches several friend profiles. | `ProfileSyncWorker` runs in a background isolate started by WorkManager and notifies the screen through an `IsolateNameServer` port when it finishes. | Decoding and compressing a camera photo takes long enough to drop frames on the main isolate. The upload can take seconds, so the photo is shown right away while it runs. The stream keeps a friend's streak and pet up to date while the screen is open. |
| Laura Muñoz | Flutter | Focus session timer; Session recovery; Local persistence and cloud sync | **Periodic timer & throttled checkpointing:** `Timer.periodic` ticks every second in `FocusViewModel` to update remaining/elapsed time, while local checkpoints are persisted every 5 seconds (`_persistSessionProgress`) and `ListenableBuilder` scopes isolate rebuilds in `FocusScreen`.<br>**async / await (local-first storage):** `FocusSessionRepository` reads and writes sessions asynchronously via `SharedPreferences` (`saveSessionLocally`, `getRecoverableSession`, `syncUnsyncedSessions`) and broadcasts updates through a broadcast `StreamController`.<br>**Unawaited background sync & stream listener:** Finished sessions are saved locally first and synced to Firestore via `unawaited(_syncPendingSessions())` without blocking UI transitions, while a `StreamSubscription` listens to `Connectivity().onConnectivityChanged`.<br>**State guards & cleanup:** Guards such as `if (_state.isTimerPaused) return`, `if (_state.isTimerRunning || _state.isRecoveryPending) return`, `_timer?.cancel()` in `_resetTimerState()`/`dispose()`, and `_connectivitySubscription?.cancel()` prevent overlapping/invalid transitions and timer or stream leaks. | Active countdowns run on a 1-second `Timer.periodic` in `FocusViewModel`, saving periodic progress snapshots in `SharedPreferences` so interrupted sessions can be restored (`restoreActiveSession`) accounting for time away or paused duration. Completed or abandoned sessions are queued locally with `isSynced: false` and uploaded asynchronously to Firestore (`syncUnsyncedSessions`) without blocking the UI thread, marking each succeeded session as synced. | Throttling disk writes to every 5 seconds and running `SharedPreferences` and Firestore operations asynchronously avoids excessive I/O and frame drops during the 1-second timer tick. Local-first persistence with elapsed/paused time recovery preserves session progress across interruptions, and explicit timer/stream cancellation prevents leaks and inconsistent state transitions. |

## 9. Caching
_Sprint 2 and 3 strategies are described in [Sprint 3 (6. Caching)](Sprint-3#6-caching)._

| Member | Platform | Functionalities | Cached information | Mechanisms used | Update / Invalidation | Justification |
|:---|:---:|:---|:---|:---|:---|:---|
| Sara González | Kotlin | Friend profile; Profile photos | Friend profiles in memory.<br>Profile photos, local and remote. | androidx.collection.LruCache with a capacity of 20 entries (counted by entries, not bytes) and a 5-minute time to live checked on each get. It is a Kotlin object, so it outlives the ViewModel and is shared by the whole app.<br>Coil for the own photo (local file) and friends' photos (Storage URL), requested at the avatar size. | An entry older than 5 minutes is removed and loaded again from the network. When the cache is full, the least recently used profile is evicted. Every new photo gets a new file name (avatar_<timestamp>.jpg locally and {uid}_{timestamp}.jpg in Storage), so Coil never shows an old cached image. | Opening the same friend several times is instant and does not call the backend. A profile is a few small values, so 20 entries cost very little memory, and 5 minutes matches the Friends list cache from Sprint 3. LRU keeps the friends the user visits most. Photos are loaded once and reused. |
| Juan Felipe Camelo | Kotlin | Achievement progress (detail view and micro-optimization); Medal images | Progress of each achievement for the current user (current value, unlocked, unlock date and sync state).<br>Medal images downloaded from the backend. | android.util.LruCache with a capacity of 32 entries (counted by entries, not bytes), keyed by uid/achievementId, in the object AchievementProgressCache, so it outlives the ViewModels and is shared by Home, the Achievements view and the detail.<br>Coil 3 with its own ImageLoader for the medals (a single instance for the whole app): memory cache of 8 MB and disk cache of 20 MB in cacheDir/achievement_icons. | Every evaluation writes the new progress of the achievements it evaluated, replacing the old entries, and when the cache is full the least recently used entry is evicted. The detail reads the cache and evaluates again only on a miss (for example, after the app was killed). Since the micro-optimization, the usage rules reuse their cached progress only while the day, the goal and whether today is over the goal stay the same. Medal images are keyed by URL; Coil evicts the least recently used images when a cache is full, and Android may clear cacheDir if it runs low on space. | Opening the detail from the grid shows the progress already calculated, without querying Room or running the rules again. Five achievements per user take a few hundred bytes each, so 32 entries leave room for several accounts on the same phone. The medals are small pixel-art PNGs, so 8 MB holds all of them decoded, and the disk cache lets a medal downloaded once appear without connection. |
| Hernán Ramírez | Flutter | Achievement catalog; Medal images | Catalog: JSON file in the application support directory.<br>Images: medal PNGs cached on disk by cached_network_image. | File written to a temporary path and renamed, and cached_network_image with its default disk cache. | The catalog is replaced after each successful download. If the download fails, the last saved file is used and the screen shows an offline banner. Images are keyed by URL, so a new URL loads a new image. Progress is not cached: it is recalculated from the local data on every open. | The catalog is small and changes rarely, so a file keeps it available offline. Images are binary and do not need to be parsed. Progress is cheap to recalculate and is always consistent with the local data, so caching it would only add a second copy that could get out of date. |
| Pablo Ramírez | Flutter | Friend profile; Profile photos; Pet images | **Friend profiles** in memory.<br>**Profile photos and pet images** downloaded from Storage and the backend. | **LRU cache** built on a `LinkedHashMap`, where reading an entry moves it to the end, and when it is full, the first one (least recently used) is removed. Capacity 30 profiles, time to live 5 minutes. The repository is shared by the whole app, so the cache outlives each screen.<br>**`cached_network_image`** with `memCacheWidth`, so images are decoded at the size they are shown. | A profile older than 5 minutes is ignored and downloaded again; each new version from the stream replaces it. Photos are cached by URL, and a new upload creates a new URL with another token, so the old image is never shown. | Opening the same friend several times is instant and does not hit Firestore. 30 covers a typical friend list without much memory, and 5 minutes keeps the streak reasonably fresh. Images are shown offline after the first time and do not waste memory at full resolution. |



## 10. Ethics Video

(https://drive.google.com/file/d/1fpW2uK2De0W_ce79p2fa1FrZYJ8n728h/view?usp=sharing)
