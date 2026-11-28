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
| Focus | Focus Mode / Pomodoro, soundscapes | 2, 3 | Structured focus sessions give users a concrete way to study or work without the phone, instead of only being told to use it less. |
| Offline alternatives | Offline activities, activity timer, screen time avoided (BQ6) | 2, 3 | Boredom and unstructured time are replaced with real activities, and users see how much screen time each activity helped them avoid. |
| Social motivation | My Profile, Friend Profile, pet and mood in the Friends list | 4 | Users can see a friend's streak and how their pet is doing, which turns progress into encouragement between friends instead of competition. The own profile gives each user an identity (name and photo) in their circle, and both profiles open without connection. |
| Turning habits into milestones| Achievements and badges | 4 | Users can now unlock different badges corresponding to achievements acquired by interacting with the app's functionalities, providing tangible visual rewards that reinforce consistent behavior and long-term motivation.|
| ☐ _Other Sprint 4 features_ | ☐ _To complete_ | 4 | ☐ _To complete_ |

</div>

### 2.3 Business Questions that Support It

<div align="center">

| BQ | Type | What it shows about the value proposition |
|:---|:---:|:---|
| BQ2 – Screen-time reduction progress | Type 2 | Whether the user's screen time is actually going down compared with their baseline, which is the core promise of the app. |
| BQ6 – Screen time avoided with offline activities | Type 2 | How much screen time is replaced by offline activities, which validates offering practical alternatives instead of only limits. |
| BQ8 – Active virtual pet vs. focus session length | Type 3 | Whether users with a pet complete longer focus sessions, which tests if the main gamification element supports the intended behavior. |
| BQ12 – Acceptance by time and place | Type 4 | When and where each category of offline activity is accepted, which supports personalized recommendations and the partnership revenue model. |
| BQ17 – Focus session success by duration and time block | Type 2 | Which session lengths and times of day lead to completed sessions, which helps users plan focus time that actually works for them. |
| BQ18 – Personalized daily target for a 7-day streak | Type 2 | Which daily goal gives each user a realistic chance of keeping a streak, which makes reduction achievable instead of discouraging. |
| BQ20 – Friend profile load time by source | Type 1 | How much faster a friend's profile is shown from the memory cache or local storage than from the network. It shows that the social features stay fast and available without connection, which matters for an app users are meant to open briefly and often. |
| BQ21 – Most acquired achievements | Type 3 | How many users unlock each achivement? This BQ reveals which milestones resonate most with users and successfully drive consistent habit formation, while identifying overly difficult or unappealing achievements that fail to sustain engagement. |
| ☐ _Other Sprint 4 BQs_ | ☐ | ☐ _To complete_ |

</div>

### 2.4 Revenue Model
As defined in [Sprint 1 (1.3 Revenue Model)](Sprint-1#13-revenue-model), BreakLoop follows a **freemium** model. The basic version includes usage tracking, Focus Mode, Pomodoro sessions, challenges and a selection of offline activities, and a premium subscription unlocks advanced personalization, detailed analytics, more challenges and pet customization. A second source of revenue comes from **partnerships** with organizations that offer offline activities, which can be prioritized in the recommendations according to the user's interests and context.

☐ _To complete: how the implemented features and BQs support this model (for example, BQ12 acceptance data for partners and the detailed statistics as premium content)._

### 2.5 Collected Data

<div align="center">

| Data | Where it is collected | Number of users / records | What it shows |
|:---|:---|:---:|:---|
| Friend profile load events (BQ20) | `users/{uid}/profileLoadEvents`, written by the Flutter app on each friend profile opening | 87 loads (42 memory, 9 disk, 36 network) (so far) | Memory median 0.15 ms (about 4,500× faster than the network), disk median 83 ms (about 8× faster), network median 675 ms. (so far)|
| ☐ _To complete_ | ☐ _To complete_ | ☐ | ☐ _To complete_ |

</div>

### 2.6 Initial Proposal vs. Final Implementation

<div align="center">

| Aspect | Initially proposed (Sprint 1) | Final implementation | Reason for the change |
|:---|:---|:---|:---|
| Challenges before opening distracting apps | Complete a challenge before accessing selected apps | ☐ _To complete_ | ☐ _To complete_ |
| Personalized goals | Personalized screen-time goals | A Monte Carlo simulation is used to estimate a user's probability of success when selecting a goal. | Rather than assigning a single, personalized objective, we evaluate the likelihood of success for each available goal based on the user's history. This gives users greater freedom to define what they want to strive for. |
| Focus | Focus Mode and Pomodoro sessions | ☐ _To complete_ | ☐ _To complete_ |
| Offline activities | Recommendations based on the user's interests | ☐ _To complete_ | ☐ _To complete_ |
| Gamification | Virtual pet, points, streaks and achievements | ☐ _To complete_ | ☐ _To complete_ |
| Partnerships | Activities offered by partner organizations | ☐ _To complete_ | ☐ _To complete_ |

</div>

---

## 3. Micro-optimization Strategies

### 3.1 Summary

<div align="center">

| Member | Platform | View / Feature | Micro-optimization | Profiling tool | Metric | Before | After |
|:---:|:---:|:---|:---|:---|:---|:---:|:---:|
| Sara González | Kotlin | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Juan Felipe Camelo | Kotlin | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Valentina Jiménez | Kotlin | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Hernán Ramírez | Flutter | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Pablo Ramírez | Flutter | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Laura Muñoz | Flutter | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

</div>

### 3.2 Sara González – ☐ _Optimization name_
**Problem detected:** ☐ _To complete_

**Strategy and justification:** ☐ _To complete_

**Code before:**
```kotlin
// ☐ To complete
```

**Code after:**
```kotlin
// ☐ To complete
```

**Profiling evidence:**

| Before | After |
|:---:|:---:|
| ☐ _Screenshot / log_ | ☐ _Screenshot / log_ |

**Impact:** ☐ _To complete_

### 3.3 Juan Felipe Camelo – ☐ _Optimization name_
_Same structure as 3.2._

### 3.4 Valentina Jiménez – ☐ _Optimization name_
_Same structure as 3.2._

### 3.5 Hernán Ramírez – ☐ _Optimization name_
_Same structure as 3.2, with `dart` code blocks._

### 3.6 Micro-optimization: decoding images at their display size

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

### 3.7 Laura Muñoz – ☐ _Optimization name_
_Same structure as 3.2, with `dart` code blocks._

---

## 4. New Views (Sprint 4)

<div align="center">

| Member | Platform | View | Description | Screenshot |
|:---:|:---:|:---|:---|:---:|
| Sara González | Kotlin | ☐ _To complete_ | ☐ _To complete_ | ☐ |
| Juan Felipe Camelo | Kotlin | ☐ _To complete_ | ☐ _To complete_ | ☐ |
| Valentina Jiménez | Kotlin | ☐ _To complete_ | ☐ _To complete_ | ☐ |
| Hernán Ramírez | Flutter | ☐ _To complete_ | ☐ _To complete_ | ☐ |
| Pablo Ramírez | Flutter | My Profile (view and edit) | Shows the user's photo, name, streak, friend code and pet with its mood. The same screen switches to edit mode to change the name and to take, choose or remove the photo. Opened from the Friends view. | <table><tr><td><img alt="My Profile" src="https://github.com/user-attachments/assets/179df7b2-850b-40f9-918e-8c1734f8f90c" width="180"/></td><td><img alt="Friend Profile" src="https://github.com/user-attachments/assets/e7474b77-f302-4872-b96c-a3502a7e6321" width="180"/></td></tr></table> |
| Pablo Ramírez | Flutter | Friend Profile | Read-only profile of a friend with photo, name, streak and pet with its mood, and when it was last updated. Opened by tapping a friend in the Friends view. | <img alt="vista3" src="https://github.com/user-attachments/assets/e1069a2d-6500-4285-9e1d-308599d0a44b" width="180"/> |
| Laura Muñoz | Flutter | ☐ _To complete_ | ☐ _To complete_ | ☐ |

</div>

---

## 5. Features, Views and Business Questions

### 5.1 Features and Views Matrix

<div align="center">

| Member | Sprint 2 | Sprint 3 | Sprint 4 | Views |
|:---:|:---|:---|:---|:---|
| Sara González | Context-aware offline activities<br>Type 2 BQ: Screen-Time Reduction Progress (BQ3) | Flagged apps with daily limits (ONB-04)<br>Activity logs sync and timer recovery (V10)<br>Daily usage sync, including time on flagged apps<br>Friends MVP<br>Type 4 BQ: acceptance by time and place (BQ12) | ☐ _To complete_ | Progress & Statistics View<br>Flagged Apps View + daily limit sheet<br>Offline Activities View<br>Activity Detail View<br>Active activity banner<br>Friends View<br>☐ _Sprint 4 view_ |
| Juan Felipe Camelo | Account Authentication<br>Daily Screen-Time Goal | Virtual pet: selection, mood and backend sync<br>Type 3 BQ: active virtual pet vs. focus session length (BQ8) | ☐ _To complete_ | Login<br>Sign-up<br>Recover Password<br>Home (V1) with pet card<br>Pet selection dialog<br>BQ8 section in the analytics dashboard<br>☐ _Sprint 4 view_ |
| Valentina Jiménez | Backend / External Service Connection<br>Phone-checking Behavior Detection | ☐ _To complete_ | ☐ _To complete_ | Focus View<br>Detailed Statistics View<br>☐ _Sprint 4 view_ |
| Hernán Ramírez | User Authentication<br>Smart Feature (Personalized Objectives) | Smart Feature with streak simulation (BQ18)<br>Virtual pet: selection, mood and backend sync | ☐ _To complete_ | Login<br>Sign-up<br>Recover Password<br>Home (goal and pet management)<br>☐ _Sprint 4 view_ |
| Pablo Ramírez | Type 2 BQ: Screen-Time Reduction Progress (BQ2)<br>Context-aware offline activities | Activity logs sync and timer recovery<br>Type 2 BQ: screen time avoided with offline activities (BQ6)<br>Type 4 BQ: acceptance by time and place (BQ12)<br>Flagged apps with daily limits<br>Daily usage sync, including time on flagged apps<br>Friends | Profile: own profile with editable name and photo (camera, gallery or remove), friend profile with streak and pet mood<br>Pet and mood shown in the Friends list<br>Type 1 BQ: friend profile load time by source (BQ20) | Progress & Statistics View<br>Flagged Apps View + daily limit sheet<br>Offline Activities View<br>Activity Detail View<br>Active activity banner<br>Friends View<br>My Profile View<br>Friend Profile View<br>BQ20 section in the analytics dashboard |
| Laura Muñoz | Phone-checking Behavior Detection<br>Backend / External Service Connection | Focus sessions success rate (BQ17)<br>Intentional vs. impulsive check-ins | ☐ _To complete_ | Detailed Statistics View<br>Focus View<br>☐ _Sprint 4 view_ |

</div>

### 5.2 BQs Matrix

<div align="center">

| Responsible | Platform | Business Question | Type | Rationale |
|:---:|:---:|:---|:---:|:---|
| Sara González | Kotlin | ☐ _To complete_ | ☐ | ☐ _To complete_ |
| Juan Felipe Camelo | Kotlin | ☐ _To complete_ | ☐ | ☐ _To complete_ |
| Valentina Jiménez | Kotlin | ☐ _To complete_ | ☐ | ☐ _To complete_ |
| Hernán Ramírez | Flutter | ☐ _To complete_ | ☐ | ☐ _To complete_ |
| Pablo Ramírez | Flutter | How much faster are a friend's profile details (name, streak and pet) shown when they come from the memory cache or local storage than when they come from the network? (BQ20) | Type 1 | Measures whether the caching and local storage strategies of the profile feature make a real difference for the user. Each time a friend's profile is opened, the app logs the first source shown (memory LRU or SQLite) and, when online, the time until Firestore answered, in `users/{uid}/profileLoadEvents` (source, loadMs, timestamp). Logging the network time on every opening gives each load a baseline to compare with. The analytics service reads the events with a collection group query and shows, for each source, the number of loads, the median and average time, and how many times faster it is than the network. The median is used so one slow answer does not distort the result. Photos and pet images are loaded separately and are not included. |
| Laura Muñoz | Flutter | ☐ _To complete_ | ☐ | ☐ _To complete_ |

</div>

### 5.3 BQ Changes from Sprint 3

| BQ | Change | Reason |
|---|---|---|
| ☐ _To complete_ | ☐ _To complete_ | ☐ _To complete_ |

---

## 6. Eventual Connectivity
_Sprint 2 and 3 strategies are described in [Sprint 3 (3. Eventual Connectivity)](Sprint-3#3-eventual-connectivity). This table lists the strategies added in Sprint 4._

| Member | Platform | Functionalities | Implemented strategies | Justification |
|:---|:---:|:---|:---|:---|
| Sara González | Kotlin | ☐ | ☐ | ☐ |
| Juan Felipe Camelo | Kotlin | ☐ | ☐ | ☐ |
| Valentina Jiménez | Kotlin | ☐ | ☐ | ☐ |
| Hernán Ramírez | Flutter | ☐ | ☐ | ☐ |
| Pablo Ramírez | Flutter | Own profile; Friend profile; Profile photo | **Local-first own profile:** the last profile is saved on the device and shown first; it is then refreshed from Firestore when there is connection.<br>**Deferred changes:** a name or photo changed offline is saved on the device (pending name, photo file and a pending flag) and sent by `ProfileSyncWorker` (workmanager, network constraint, replace unique work, linear backoff from 10 s). A pending photo means the server must match the device, so the file is uploaded, or the photo is removed if there is no file.<br>**Friend profile:** memory cache → local database → Firestore stream. Snapshots from Firestore's own cache are skipped so an empty offline snapshot never replaces the saved profile.<br>**Prefetch:** when the Friends list loads, the profiles of friends not saved yet are downloaded so they can be opened offline.<br>**Connection changes:** `connectivity_plus` updates the screen and reloads the own profile when the network returns. | The profile must open and be editable without connection, while Firestore and Storage need the network. Changes that can wait are queued, and WorkManager sends them even if the app was closed. Messages explain each case instead of a generic error. |
| Laura Muñoz | Flutter | ☐ | ☐ | ☐ |

## 7. Local Storage
_Sprint 2 and 3 strategies are described in [Sprint 3 (4. Local Storage)](Sprint-3#4-local-storage)._

| Member | Platform | Functionalities | Information stored | Mechanisms used | Justification |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | ☐ | ☐ | ☐ | ☐ |
| Juan Felipe Camelo | Kotlin | ☐ | ☐ | ☐ | ☐ |
| Valentina Jiménez | Kotlin | ☐ | ☐ | ☐ | ☐ |
| Hernán Ramírez | Flutter | ☐ | ☐ | ☐ | ☐ |
| Pablo Ramírez | Flutter | Own profile; Friend profile; Profile photo | **Relational (sqflite):** `friend_profiles` (uid, displayName, photoUrl, friendCode, streak, petId, petMood, updatedAt).<br>**Key-value (SharedPreferences):** own profile as JSON, pending name and pending photo flag.<br>**File:** compressed profile photo in `profile/{uid}.jpg` inside the app support directory. | `sqflite`, `shared_preferences`, `dart:io` with `path_provider` | Friend profiles are records with the same fields and are looked up by uid, so a relational table fits them and keeps `updatedAt` for "Updated X ago". The own profile is a single small object, read once per screen, so key-value storage is enough. The photo is binary data that is shown offline and read by the worker to upload it, so it is kept as a file instead of inside a database. |
| Laura Muñoz | Flutter | ☐ | ☐ | ☐ | ☐ |

## 8. Multi-threading and Concurrency
_Sprint 2 and 3 strategies are described in [Sprint 3 (5. Multi-threading and Concurrency)](Sprint-3#5-multi-threading-and-concurrency)._

| Member | Platform | Functionalities | Concurrent or asynchronous operations | Background task management | Justification |
|:---|:---:|:---|:---|:---|:---|
| Sara González | Kotlin | ☐ | ☐ | ☐ | ☐ |
| Juan Felipe Camelo | Kotlin | ☐ | ☐ | ☐ | ☐ |
| Valentina Jiménez | Kotlin | ☐ | ☐ | ☐ | ☐ |
| Hernán Ramírez | Flutter | ☐ | ☐ | ☐ | ☐ |
| Pablo Ramírez | Flutter | Own profile; Friend profile; Profile photo | **Isolate:** the picked photo is decoded, rotated, cropped to 512 × 512 and encoded as JPG (quality 80) with `Isolate.run` and the pure Dart `image` package.<br>**Future with handler:** the photo upload uses `.then` / `.catchError`, so the screen is not blocked and a failed upload is queued for the worker.<br>**async / await:** loading and saving the profile, reading the device first and then Firestore.<br>**Stream:** the friend profile listens to Firestore `snapshots()` of the profile and progress documents.<br>**Parallel reads:** `Future.wait` reads both documents at the same time and prefetches several friend profiles. | `ProfileSyncWorker` runs in a background isolate started by WorkManager and notifies the screen through an `IsolateNameServer` port when it finishes. | Decoding and compressing a camera photo takes long enough to drop frames on the main isolate. The upload can take seconds, so the photo is shown right away while it runs. The stream keeps a friend's streak and pet up to date while the screen is open. |
| Laura Muñoz | Flutter | ☐ | ☐ | ☐ | ☐ |

## 9. Caching
_Sprint 2 and 3 strategies are described in [Sprint 3 (6. Caching)](Sprint-3#6-caching)._

| Member | Platform | Functionalities | Cached information | Mechanisms used | Update / Invalidation | Justification |
|:---|:---:|:---|:---|:---|:---|:---|
| Sara González | Kotlin | ☐ | ☐ | ☐ | ☐ | ☐ |
| Juan Felipe Camelo | Kotlin | ☐ | ☐ | ☐ | ☐ | ☐ |
| Valentina Jiménez | Kotlin | ☐ | ☐ | ☐ | ☐ | ☐ |
| Hernán Ramírez | Flutter | ☐ | ☐ | ☐ | ☐ | ☐ |
| Pablo Ramírez | Flutter | Friend profile; Profile photos; Pet images | **Friend profiles** in memory.<br>**Profile photos and pet images** downloaded from Storage and the backend. | **LRU cache** built on a `LinkedHashMap`, where reading an entry moves it to the end, and when it is full, the first one (least recently used) is removed. Capacity 30 profiles, time to live 5 minutes. The repository is shared by the whole app, so the cache outlives each screen.<br>**`cached_network_image`** with `memCacheWidth`, so images are decoded at the size they are shown. | A profile older than 5 minutes is ignored and downloaded again; each new version from the stream replaces it. Photos are cached by URL, and a new upload creates a new URL with another token, so the old image is never shown. | Opening the same friend several times is instant and does not hit Firestore. 30 covers a typical friend list without much memory, and 5 minutes keeps the streak reasonably fresh. Images are shown offline after the first time and do not waste memory at full resolution. |
| Laura Muñoz | Flutter | ☐ | ☐ | ☐ | ☐ | ☐ |


## 10. Ethics Video

[YouTube Link to the video]()