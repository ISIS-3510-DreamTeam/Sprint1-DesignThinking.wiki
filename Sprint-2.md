# Sprint 2 – App Implementation

## 1. Sprint 2 Overview

Sprint 2 focused on the implementation of BreakLoop, transforming the concepts and designs developed during Sprint 1 into a functional mobile application. During this sprint, the team implemented the application's core functionalities using Flutter and Kotlin and developed the analysis pipeline required to collect, process, and analyze user data. The implementation was guided by the business questions and the functional and architectural requirements established for the application.

The implemented solution includes features related to phone sensors, user authentication, Type 2 business questions, context aware interactions, smart features, and external services. Additionally, the team implemented the application views, the proposed architecture, architectural and design patterns, and the analysis components needed to support the implemented business questions. Each team member made specific contributions to the functionality, business questions, architecture, design patterns, and application views.

### 1.1 Backlogs

- **[Product Backlog](Product-Backlog):** all work needed to complete BreakLoop, across all sprints.
- **[Sprint 2 Backlog](Sprint-2-Backlog):** items committed for this sprint, with owners and acceptance criteria.
- **[GitHub Project board]([link]):** each backlog item is tracked as an issue under the *Sprint 2* milestone.

### 1.2 Team and Platforms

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
<table>
<thead>
<tr>
<th>Member</th>
<th>Platform</th>
<th>BQ</th>
<th>Architectural pattern</th>
<th>Design patterns</th>
<th>Views</th>
<th>Functionalities</th>
</tr>
</thead>

<tbody>
<tr>
<td><sub>Sara González</sub></td>
<td><sub>Kotlin</sub></td>
<td><sub>[BQ#]</sub></td>
<td><sub>MVVM</sub></td>
<td><sub>[Pattern 1]<br>[Pattern 2]</sub></td>
<td><sub>[V1]<br>[V2]</sub></td>
<td><sub>Context-Aware Functionality<br>Screen-Time Reduction Progress</sub></td>
</tr>

<tr>
<td><sub>Juan Felipe Camelo</sub></td>
<td><sub>Kotlin</sub></td>
<td><sub>[BQ#]</sub></td>
<td><sub>MVVM</sub></td>
<td><sub>[Pattern 1]<br>[Pattern 2]</sub></td>
<td><sub>[V1]<br>[V2]</sub></td>
<td><sub>Smart Feature<br>User Authentication</sub></td>
</tr>

<tr>
<td><sub>Valentina Jiménez</sub></td>
<td><sub>Kotlin</sub></td>
<td><sub>[BQ#]</sub></td>
<td><sub>MVVM</sub></td>
<td><sub>[Pattern 1]<br>[Pattern 2]</sub></td>
<td><sub>[V1]<br>[V2]</sub></td>
<td><sub>Backend / External Service Connection<br>Phone-checking behavior detection</sub></td>
</tr>

<tr>
<td><sub>Hernán Ramírez</sub></td>
<td><sub>Flutter</sub></td>
<td><sub>[BQ#]</sub></td>
<td><sub>MVVM</sub></td>
<td><sub>[Pattern 1]<br>[Pattern 2]</sub></td>
<td><sub>Login / Authentication View<br>[V2]</sub></td>
<td><sub>User Authentication<br>Smart Feature</sub></td>
</tr>

<tr>
<td><sub>Pablo Ramírez</sub></td>
<td><sub>Flutter</sub></td>
<td><sub>[BQ#]</sub></td>
<td><sub>MVVM</sub></td>
<td><sub>Observer<br>[Pattern 2]</sub></td>
<td><sub>Progress & Statistics View<br>[V2]</sub></td>
<td><sub>Screen-Time Reduction Progress<br>Context-Aware Functionality</sub></td>
</tr>

<tr>
<td><sub>Laura Muñoz</sub></td>
<td><sub>Flutter</sub></td>
<td><sub>[BQ#]</sub></td>
<td><sub>MVVM</sub></td>
<td><sub>Adapter<br>[Pattern 2]</sub></td>
<td><sub>Detailed Statistics View<br>[V2]</sub></td>
<td><sub>Phone-checking behavior detection<br>Backend / External Service Connection</sub></td>
</tr>
</tbody>
</table>
</div>
## 2. Business Questions

### 2.1 Implemented Business Questions

<!-- Use the Sprint 1 IDs (BQ1–BQ14). Every BQ must come from the Sprint 1 list. One BQ per member. -->

| BQ (Sprint 1 ID) | Type | Business Question | Platform | Responsible | Rationale |
|---|---|---|---|---|---|
| [BQ#] | [Type] | [Business Question] | Kotlin | [Name] | [Why this BQ was selected] |
| [BQ#] | [Type] | [Business Question] | Kotlin | [Name] | [Why this BQ was selected] |
| [BQ#] | [Type] | [Business Question] | Kotlin | [Name] | [Why this BQ was selected] |
| [BQ#] | [Type] | [Business Question] | Flutter | [Name] | [Why this BQ was selected] |
| [BQ#] | [Type] | [Business Question] | Flutter | [Name] | [Why this BQ was selected] |
| [BQ#] | [Type] | [Business Question] | Flutter | [Name] | [Why this BQ was selected] |

### 2.2 BQ Changes from Sprint 1

[Describe any wording or scope changes made to the BQs after Sprint 1 feedback. The implemented BQs must still be from the Sprint 1 list.]

| BQ | Change | Reason |
|---|---|---|
| [BQ#] | [What changed] | [Why it changed] |

---

## 3. Implemented Functionalities

### 3.1 Functionalities Overview

<!-- Only include functionalities implemented this sprint. -->

#### Kotlin

| Functionality | Requirement covered | Description | Backlog IDs | Responsible |
|---|---|---|---|---|
| User Authentication | e. Authentication | [Description] | AUTH-01 – AUTH-05, BE-05 | [Name] |
| Phone-Checking Detection | a. Sensor | [Description] | TRK-04 – TRK-06, TRK-08, STA-05 | [Name] |
| Screen-Time Reduction Progress | b. Type 2 BQ | [Description] | TRK-01 – TRK-03, STA-02 – STA-04, STA-07 | [Name] |
| Context-Aware Offline Activity Recommendations | c. Context-aware | [Description] | OFF-01 – OFF-07, BE-08, BE-10 | [Name] |
| Personalized Adaptive Screen-Time Goals | d. Smart feature | [Description] | GOAL-01 – GOAL-05, ONB-06, STA-01 | [Name] |
| Progress Cloud Sync | f. External service / backend | [Description] | BE-06, BE-07, BE-12 | [Name] |
| [Functionality] | — | [Description] | [IDs] | [Name] |

#### Flutter

| Functionality | Requirement covered | Description | Backlog IDs | Responsible |
|---|---|---|---|---|
| [Functionality] | e. Authentication | [Description] | [IDs] | [Name] |
| [Functionality] | a. Sensor | [Description] | [IDs] | [Name] |
| [Functionality] | b. Type 2 BQ | [Description] | [IDs] | [Name] |
| [Functionality] | c. Context-aware | [Description] | [IDs] | [Name] |
| [Functionality] | d. Smart feature | [Description] | [IDs] | [Name] |
| [Functionality] | f. External service / backend | [Description] | [IDs] | [Name] |

### 3.2 Phone Sensor Feature

#### Kotlin

- **Functionality:** [Name]
- **Sensor used:** [Accelerometer / other]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Explain how the sensor is used and what functionality it supports.]

**Justification:** [Explain why this functionality matters for the user, based on the problem, personas, or PAS hypotheses.]

**Evidence:** ![Kotlin sensor feature](IMAGE_URL)

#### Flutter

- **Functionality:** [Name]
- **Sensor used:** [Sensor]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Description]

**Justification:** [Justification]

**Evidence:** ![Flutter sensor feature](IMAGE_URL)

### 3.3 Type 2 Business Question Feature

#### Kotlin

- **Functionality:** [Name]
- **Business Question:** [BQ# – text]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Explain how the app gives the user information that directly answers the Type 2 BQ.]

**Justification:** [Justification]

**Evidence:** ![Kotlin Type 2 BQ feature](IMAGE_URL)

#### Flutter

- **Functionality:** [Name]
- **Business Question:** [BQ# – text]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Description]

**Justification:** [Justification]

**Evidence:** ![Flutter Type 2 BQ feature](IMAGE_URL)

### 3.4 Context-Aware Feature

#### Kotlin

- **Functionality:** [Name]
- **Context considered:** [Time / location / weather / usage / routine / etc.]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Explain how the app adapts its behavior to the user's current context.]

**Justification:** [Justification]

**Evidence:** ![Kotlin context-aware feature](IMAGE_URL)

#### Flutter

- **Functionality:** [Name]
- **Context considered:** [Context]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Description]

**Justification:** [Justification]

**Evidence:** ![Flutter context-aware feature](IMAGE_URL)

### 3.5 Smart Feature

#### Kotlin

- **Functionality:** [Name]
- **Data used:** [Data]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Explain how the feature uses data to adapt its behavior or personalize support.]

**Justification:** [Explain why it counts as a smart feature and why it matters to the user.]

**Evidence:** ![Kotlin smart feature](IMAGE_URL)

#### Flutter

- **Functionality:** [Name]
- **Data used:** [Data]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Description]

**Justification:** [Justification]

**Evidence:** ![Flutter smart feature](IMAGE_URL)

### 3.6 Authentication

#### Kotlin

- **Authentication method:** [Method / service]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Explain how users sign up, sign in, stay signed in, and sign out.]

**Justification:** [Justification]

**Evidence:** ![Kotlin authentication](IMAGE_URL)

#### Flutter

- **Authentication method:** [Method / service]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Description]

**Justification:** [Justification]

**Evidence:** ![Flutter authentication](IMAGE_URL)

### 3.7 External Service and Backend Connection

<!-- The requirement asks that at least one functionality other than authentication be connected to the backend. State it explicitly. -->

#### Kotlin

- **External service(s):** [Service name(s)]
- **Backend-connected functionality (not authentication):** [Name]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Explain how the external service is integrated and what data is exchanged with the backend.]

**Justification:** [Justification]

**Evidence:** ![Kotlin external service](IMAGE_URL)

#### Flutter

- **External service(s):** [Service name(s)]
- **Backend-connected functionality (not authentication):** [Name]
- **Responsible:** [Name]
- **Backlog IDs:** [IDs]

**Description:** [Description]

**Justification:** [Justification]

**Evidence:** ![Flutter external service](IMAGE_URL)

---

## 4. Analytics Pipeline

### 4.1 Analytics Architecture

![Analytics Pipeline Diagram](IMAGE_URL)

- **Responsible:** [Name(s)]

**Description:** [Describe how data is generated in both apps, then collected, processed, stored, and analyzed.]

**Rationale:** [Explain why the pipeline was designed this way: chosen technologies, batch vs. real-time, where aggregation happens, and privacy decisions.]

### 4.2 Data Sources

| Data Source | Platform(s) | Data Collected | Purpose (BQ) |
|---|---|---|---|
| Application Usage | [Kotlin / Flutter / Both] | [Data] | [Purpose / BQ#] |
| Phone Sensor | [Platform] | [Data] | [Purpose / BQ#] |
| Offline Activities | [Platform] | [Data] | [Purpose / BQ#] |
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
| [BQ#] | Kotlin | [Name] | [Data] | [Analysis] | [Result / link] |
| [BQ#] | Kotlin | [Name] | [Data] | [Analysis] | [Result / link] |
| [BQ#] | Kotlin | [Name] | [Data] | [Analysis] | [Result / link] |
| [BQ#] | Flutter | [Name] | [Data] | [Analysis] | [Result / link] |
| [BQ#] | Flutter | [Name] | [Data] | [Analysis] | [Result / link] |
| [BQ#] | Flutter | [Name] | [Data] | [Analysis] | [Result / link] |

#### 4.5.1 [BQ#] – [Short title] ([Name])

[Explain in detail how this BQ is answered: events, queries or calculations, and how the result is shown. Repeat this subsection for every BQ.]

---

## 5. Architectural Design

<!-- Every diagram: Description + Rationale + Responsible. -->

### 5.1 Architecture Overview

![Architecture Diagram](IMAGE_URL)

- **Responsible:** [Name(s)]

**Description:** [Describe the overall system structure: Kotlin app, Flutter app, backend, database, analytics, external services.]

**Rationale:** [Explain why this architecture was selected and how it supports the requirements and quality scenarios.]

### 5.2 Components Diagrams

#### 5.2.1 Kotlin App Components

![Kotlin Components Diagram](IMAGE_URL)

- **Responsible:** [Name(s)]

**Description:** [Explain the main components and how they communicate.]

**Rationale:** [Explain why the components were organized this way.]

#### 5.2.2 Flutter App Components

![Flutter Components Diagram](IMAGE_URL)

- **Responsible:** [Name(s)]

**Description:** [Description]

**Rationale:** [Rationale]

#### 5.2.3 Backend and Analytics Components

![Backend Components Diagram](IMAGE_URL)

- **Responsible:** [Name(s)]

**Description:** [Description]

**Rationale:** [Rationale]

### 5.3 Deployment Diagram

![Deployment Diagram](IMAGE_URL)

- **Responsible:** [Name(s)]

**Description:** [Explain where each component is deployed and how the apps, backend, database, analytics system, and external services communicate (protocols, SDKs).]

**Rationale:** [Explain the deployment decisions.]

### 5.4 Architecture Communication

[Describe the main communication flows between frontend, backend, database, analytics pipeline, sensors, and external services.]

#### 5.4.1 [Flow name, e.g. Sign-in and data restore]

![Sequence Diagram](IMAGE_URL)

- **Responsible:** [Name]

**Description:** [Description]

**Rationale:** [Rationale]

#### 5.4.2 [Flow name, e.g. Usage tracking to analytics]

![Sequence Diagram](IMAGE_URL)

- **Responsible:** [Name]

**Description:** [Description]

**Rationale:** [Rationale]

---

## 6. Architectural Patterns

<!-- Every member must contribute to implementing one architectural pattern. List all contributors per pattern. -->

### 6.0 Summary

| Pattern | Layer | Platform | Contributors |
|---|---|---|---|
| [Pattern] | Frontend | Kotlin | [Names] |
| [Pattern] | Frontend | Flutter | [Names] |
| [Pattern] | Backend | Shared | [Names] |
| [Pattern] | Analytics | Shared | [Names] |

### 6.1 Frontend Architectural Pattern – Kotlin

- **Pattern:** [Pattern name, e.g. MVVM]
- **Contributors:** [Names and what each implemented]

**Implementation:** [Explain how the pattern is implemented (packages, classes).]

**Responsibility:** [Explain the responsibility this pattern has in the architecture.]

**Rationale:** [Explain why this pattern was selected.]

### 6.2 Frontend Architectural Pattern – Flutter

- **Pattern:** [Pattern name, e.g. BLoC / Provider / MVVM]
- **Contributors:** [Names and what each implemented]

**Implementation:** [Implementation]

**Responsibility:** [Responsibility]

**Rationale:** [Rationale]

### 6.3 Backend Architectural Pattern

- **Pattern:** [Pattern name]
- **Contributors:** [Names and what each implemented]

**Implementation:** [Implementation]

**Responsibility:** [Responsibility]

**Rationale:** [Rationale]

### 6.4 Analytics Architectural Pattern

- **Pattern:** [Pattern name]
- **Contributors:** [Names and what each implemented]

**Implementation:** [Implementation]

**Responsibility:** [Responsibility]

**Rationale:** [Rationale]

---

## 7. Design Patterns

<!-- One design pattern per member (6 total), each with a code snippet. -->

### 7.0 Summary

| Pattern | Platform | Where it is used | Responsible |
|---|---|---|---|
| [Pattern] | Kotlin | [Class / module] | [Name] |
| [Pattern] | Kotlin | [Class / module] | [Name] |
| [Pattern] | Kotlin | [Class / module] | [Name] |
| [Pattern] | Flutter | [Class / module] | [Name] |
| [Pattern] | Flutter | [Class / module] | [Name] |
| [Pattern] | Flutter | [Class / module] | [Name] |

### 7.1 [Design Pattern] – Kotlin

- **Pattern:** [Pattern name]
- **Responsible:** [Name]

**Problem addressed:** [Describe the problem.]

**Implementation:** [Explain where and how the pattern is implemented.]

```kotlin
// [Code snippet]
```

**Rationale:** [Explain why the pattern was selected.]

### 7.2 [Design Pattern] – Kotlin

- **Pattern:** [Pattern name]
- **Responsible:** [Name]

**Problem addressed:** [Problem]

**Implementation:** [Implementation]

```kotlin
// [Code snippet]
```

**Rationale:** [Rationale]

### 7.3 [Design Pattern] – Kotlin

- **Pattern:** [Pattern name]
- **Responsible:** [Name]

**Problem addressed:** [Problem]

**Implementation:** [Implementation]

```kotlin
// [Code snippet]
```

**Rationale:** [Rationale]

### 7.4 [Design Pattern] – Flutter

- **Pattern:** [Pattern name]
- **Responsible:** [Name]

**Problem addressed:** [Problem]

**Implementation:** [Implementation]

```dart
// [Code snippet]
```

**Rationale:** [Rationale]

### 7.5 [Design Pattern] – Flutter

- **Pattern:** [Pattern name]
- **Responsible:** [Name]

**Problem addressed:** [Problem]

**Implementation:** [Implementation]

```dart
// [Code snippet]
```

**Rationale:** [Rationale]

### 7.6 [Design Pattern] – Flutter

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

<!-- Link each tactic to the Sprint 1 quality scenarios (Q1–Q12). -->

### 8.1 Performance

- **Tactic:** [Tactic]
- **Quality scenario(s):** [Q#]
- **Platform(s):** [Kotlin / Flutter / Backend]
- **Responsible:** [Name(s)]

**Implementation:** [Describe how performance is addressed.]

**Rationale:** [Explain why this tactic was selected.]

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

- **Tactic:** [Tactic]
- **Quality scenario(s):** [Q#]
- **Platform(s):** [Platform]
- **Responsible:** [Name(s)]

**Implementation:** [Describe how failures, connectivity problems, synchronization, or service interruptions are handled.]

**Rationale:** [Rationale]

### 8.5 Privacy

- **Tactic:** [Tactic]
- **Quality scenario(s):** [Q#]
- **Platform(s):** [Platform]
- **Responsible:** [Name(s)]

**Implementation:** [Describe how user data and sensitive usage information are protected.]

**Rationale:** [Rationale]

---

## 9. Implemented Views

<!-- Only views actually coded this sprint. Each member is responsible for at least one view. Include views not in the prototype (Login, Sign-up, Onboarding) if implemented. -->

### 9.1 Kotlin Views

| View | Description | Responsible |
|---|---|---|
| [View] | [Description] | [Name] |
| [View] | [Description] | [Name] |
| [View] | [Description] | [Name] |

### 9.2 Flutter Views

| View | Description | Responsible |
|---|---|---|
| [View] | [Description] | [Name] |
| [View] | [Description] | [Name] |
| [View] | [Description] | [Name] |

### 9.3 [View Name] – [Platform]

![View Name](IMAGE_URL)

- **Responsible:** [Name]
- **Functionalities supported:** [Links to §3]

**Description:** [Describe the view and its main interactions.]

**Justification:** [Explain the design decisions: layout, components, states (loading / empty / error), navigation, and changes from the prototype.]

<!-- Repeat 9.3 for every implemented view. -->

---

## 10. Technology Stack

| Layer | Kotlin | Flutter | Shared |
|---|---|---|---|
| UI | [Technology] | [Technology] | — |
| State management | [Technology] | [Technology] | — |
| Local storage | [Technology] | [Technology] | — |
| Networking | [Technology] | [Technology] | — |
| Backend | — | — | [Technology] |
| Database | — | — | [Technology] |
| Analytics | [SDK] | [SDK] | [Warehouse / dashboard] |

### 10.1 External Services

| Service | Purpose | Platform(s) | Integration |
|---|---|---|---|
| [Service] | [Purpose] | [Platform] | [SDK / REST / etc.] |

---

## 11. Repository and Collaboration

### 11.1 Repositories

- **Kotlin app:** [Repository link]
- **Flutter app:** [Repository link]
- **Backend:** [Repository link]
- **Analytics:** [Repository link]

### 11.2 GitHub Project

[GitHub Project link]

### 11.3 Branching Strategy

[Describe the branching strategy.]

### 11.4 Pull Requests

[Describe the pull request and peer review process.]

### 11.5 Issues and Milestones

[Describe how issues (named with backlog IDs), the Sprint 2 milestone, and the project board were used.]

### 11.6 Team Contributions

| Team Member | Platform | Contribution | Component |
|---|---|---|---|
| [Name] | Kotlin | [Contribution] | [Component] |
| [Name] | Kotlin | [Contribution] | [Component] |
| [Name] | Kotlin | [Contribution] | [Component] |
| [Name] | Flutter | [Contribution] | [Component] |
| [Name] | Flutter | [Contribution] | [Component] |
| [Name] | Flutter | [Contribution] | [Component] |

---

## 12. Testing

### 12.1 Testing Strategy

[Describe the testing strategy for both apps, the backend, and analytics.]

### 12.2 Unit Tests

| Platform | Scope | Responsible |
|---|---|---|
| Kotlin | [Scope] | [Name] |
| Flutter | [Scope] | [Name] |

### 12.3 Integration Tests

[Describe the integration tests.]

### 12.4 Analytics Validation

[Describe how the BQs and the analytics pipeline were validated.]

### 12.5 Results

[Summarize the testing results.]

---

## 13. Ethics

<!-- Keep only if Ethics is required for Sprint 2. It is not in the Sprint 2 grading list. -->

### 13.1 Ethical Considerations

[Describe the ethical considerations related to screen-time tracking, behavioral data, sensors, personalization, and privacy.]

### 13.2 Ethics Video

[Insert link to ethics video]

---

## 14. Sprint 2 Conclusions

[Summarize the main results achieved during Sprint 2.]

### 14.1 Achievements

- [Achievement 1]
- [Achievement 2]
- [Achievement 3]

### 14.2 Challenges

- [Challenge 1]
- [Challenge 2]
- [Challenge 3]

### 14.3 Future Improvements

- [Improvement 1]
- [Improvement 2]
- [Improvement 3]