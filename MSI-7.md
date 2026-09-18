### 1.1 Smart Features

### 1. Phone Usage Tracking

- **Data used:** Individual application usage and screen-time data.
- **How it works:** BreakLoop tracks the time users spend on individual applications and identifies which applications contribute most to their total screen time.
- **Value generated:** Users can understand which applications are consuming most of their time and become more aware of their specific usage patterns. This information can also support personalized interventions.

### 2. Phone-Checking Detection

- **Data used:** Accelerometer data and phone-checking events.
- **How it works:** The application uses the device's accelerometer to detect how frequently the user picks up or checks their phone.
- **Value generated:** Users can identify habitual phone-checking behavior that may not be reflected by total screen-time measurements, helping them become more aware of automatic checking patterns.

### 3. Adaptive Interventions

- **Data used:** Application usage patterns, screen-time behavior, phone-checking behavior, and user routines.
- **How it works:** BreakLoop analyzes the user's usage patterns and can adapt interventions according to their behavior, such as activating grayscale mode or applying additional restrictions when excessive or habitual use is detected.
- **Value generated:** The app provides more personalized support instead of applying the same restriction to every user. This helps users maintain intentional control over their phone use according to their individual needs and behaviors.

### 4. Personalized Offline Activity Recommendations

- **Data used:** User interests, available time, and potentially location or context.
- **How it works:** When the system identifies situations in which the user may be likely to return to distracting applications, it can suggest non-technology-related activities that match their interests and context.
- **Value generated:** Users receive concrete alternatives to phone use, helping address boredom and unstructured time rather than simply telling them to reduce screen time.

### 5. Adaptive Challenge Difficulty

- **Data used:** User interactions with unlock challenges and previous challenge outcomes.
- **How it works:** The difficulty or length of the challenge can increase when the user repeatedly bypasses an application limit within the same day.
- **Value generated:** The intervention can provide an appropriate level of friction before accessing distracting applications, making access more intentional rather than relying on a single easily dismissed warning.

### 6. Personalized Screen-Time Goals

- **Data used:** Previous screen-time behavior and user-defined goals.
- **How it works:** The application uses the user's previous usage to establish or adjust gradual screen-time goals.
- **Value generated:** Users can work toward realistic reductions based on their own behavior instead of relying only on generic limits.
---

### 1.2 CAS Features


### 1. Context-Aware Offline Activity Recommendations

- **Context used:** User interests, available time, time of day, and potentially location.
- **How it works:** BreakLoop considers the user's current context to recommend non-technology-related activities that are appropriate for the moment. For example, the application can suggest a short activity when the user has free time and may be likely to return to a distracting application.
- **Value generated:** Users receive relevant alternatives to phone use instead of generic recommendations. By adapting suggestions to the user's situation, BreakLoop can help address boredom and unstructured time and make it easier to choose an offline activity.

### 2. Context-Aware Wind-Down Mode

- **Context used:** Time of day, user's configured bedtime, and current phone usage.
- **How it works:** BreakLoop activates Wind-Down Mode according to the user's scheduled bedtime. Shortly before the configured time, the application can remind the user and then reduce stimulating interactions by lowering screen brightness and minimizing unnecessary notifications.
- **Value generated:** The feature adapts to the user's daily routine and helps reduce late-night phone interaction without requiring the user to manually activate the intervention every night.

### 3. Context-Aware Focus Mode

- **Context used:** User's selected activity, scheduled focus period, and distracting applications.
- **How it works:** When the user starts a study or work session, BreakLoop adapts the phone environment to support concentration by limiting access to selected distracting applications and managing non-priority notifications.
- **Value generated:** Users can maintain access to information and communication that they need while reducing distractions during periods when sustained attention is important.

### 4. Context-Aware Application Challenges

- **Context used:** Current application being accessed, user's usage limit, and recent attempts to bypass the limit.
- **How it works:** When a user reaches the configured limit for a flagged application, BreakLoop introduces a challenge before granting access. The intervention can become more demanding when the user repeatedly attempts to bypass the limit within the same day.
- **Value generated:** The system responds to the user's current behavior instead of applying the same intervention every time. This creates a more intentional decision point before accessing distracting applications.

### 5. Context-Aware Screen-Time Interventions

- **Context used:** Screen-time behavior, application usage patterns, phone-checking behavior, and user routine.
- **How it works:** BreakLoop analyzes the user's behavior and determines when an intervention may be appropriate. Depending on the detected usage pattern or routine, the application can activate interventions such as grayscale mode or additional restrictions.
- **Value generated:** Users receive interventions that are adapted to their individual habits and circumstances rather than receiving identical restrictions regardless of their behavior.
---

## 2. Prototype
### 2.1 Prototype Overview

The BreakLoop prototype presents the main interactions and features of the application, focusing on helping users reduce excessive screen time through intentional phone use, focus sessions, gamification, personalized progress tracking, offline activities, and social accountability.

The prototype includes 12 views that represent the main navigation paths and interactions available to the user, from the main dashboard to focus sessions, personal progress, offline activities, and social challenges.

### 2.2 Prototype Views

#### View 1 - Homepage

<img alt="Homepage" src="https://github.com/user-attachments/assets/74d2b8b0-59ec-43b9-963c-5ffe25faaba7" />

#### View 2 - Sprout Pet & Cabin

<img alt="Sprout Pet and Cabin" src="https://github.com/user-attachments/assets/e658287c-dae5-41a8-9eb6-0dbd0a7782f7" />

#### View 3 - Focus Session Setup

<img alt="Focus Session Setup" src="https://github.com/user-attachments/assets/735ec357-c069-4527-baf5-bdeef61071ea" />

#### View 4 - Active Focus Session

<img alt="Active Focus Session" src="https://github.com/user-attachments/assets/e6f7a92a-c94b-47b7-accc-c1314c339a03" />

#### View 5 - Focus Session Summary

<img alt="Focus Session Summary" src="https://github.com/user-attachments/assets/786d2bfd-a010-4735-9be8-8ef617168251" />

#### View 6 - Badges & Milestones

<img alt="Badges and Milestones" src="https://github.com/user-attachments/assets/56a92d78-9d24-4bab-813b-9fb1134ec597" />

#### View 7 - Progress & Statistics

<img alt="Progress and Statistics" src="https://github.com/user-attachments/assets/748fbe19-8405-4f6b-affe-d7c4f7a861fc" />

#### View 8 - Detailed Statistics

<img alt="Detailed Statistics" src="https://github.com/user-attachments/assets/61fe3ee4-01b8-4db3-b3b5-b4270e6d755c" />

#### View 9 - Offline Activities

<img alt="Offline Activities" src="https://github.com/user-attachments/assets/5a750e2a-6be6-42c3-bc44-c023123e38c6" />

#### View 10 - Activity Details

<img alt="Activity Details" src="https://github.com/user-attachments/assets/936217e9-6e81-4f6f-acc0-f8b6930aa376" />

#### View 11 - Friends & Goals

<img alt="Friends and Goals" src="https://github.com/user-attachments/assets/41de3f41-26f4-4cfe-98cd-ccf49fbbfe4e" />

#### View 12 - Group Quest

<img alt="Group Quest" src="https://github.com/user-attachments/assets/c16aa4b1-ea49-4a8d-babd-10d3b16dd2c8" />

---

## 3. Product Backlog

The product backlog is managed through **GitHub Projects and Issues**.

### 3.1 Repositories

- **Frontend:** [Repository link]
- **Backend:** [Repository link]
- **Analytics:** [Repository link]

### 3.2 GitHub Project

[GitHub Projects link]

### 3.3 Milestones

| Milestone | Deadline | Description |
| --------- | -------- | ----------- |
| [Milestone 1] | [Date] | [Description] |
| [Milestone 2] | [Date] | [Description] |
| [Milestone 3] | [Date] | [Description] |

---

## 4. Architectural Design

### 4.1 Architecture Overview

[Brief description of the architecture selected for BreakLoop.]

### 4.2 Components Diagram

[Insert Components Diagram]

**Description:**

[Explain the main components and how they communicate.]

### 4.3 Deployment Diagram

[Insert Deployment Diagram]

**Description:**

[Explain where the components are deployed and how the mobile application, backend, database, and external services communicate.]

### 4.4 Class Diagram

[Insert Class Diagram]

**Description:**

[Explain the main classes and their relationships.]

### 4.5 Architecture Rationale

#### [Architectural Decision 1]

[Explain the decision and why it was made.]

#### [Architectural Decision 2]

[Explain the decision and why it was made.]

#### [Architectural Decision 3]

[Explain the decision and why it was made.]

---

## 5. Architectural Patterns

### 5.1 Frontend

**Architectural Pattern:** [Pattern name]

**Implementation:**

[Explain how the pattern was implemented in the frontend.]

**Rationale:**

[Explain why this pattern was selected.]

### 5.2 Backend

**Architectural Pattern:** [Pattern name]

**Implementation:**

[Explain how the pattern was implemented in the backend.]

**Rationale:**

[Explain why this pattern was selected.]

---

## 6. Development Process

### 6.1 Gitflow Workflow

[Describe how the team follows Gitflow.]