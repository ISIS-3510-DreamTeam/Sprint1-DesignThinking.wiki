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

| Member | Platform | Architectural pattern | Design patterns | Views | Functionalities |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Sara González | Kotlin | MVVM | [Pattern 1]<br>[Pattern 2] | [V1]<br>[V2] | Context-Aware Functionality<br><br> BQ2 Screen-Time Reduction Progress |
| Juan Felipe Camelo | Kotlin | MVVM | [Pattern 1]<br>[Pattern 2] | [V1]<br>[V2] | Smart Feature<br>User Authentication |
| Valentina Jiménez | Kotlin | MVVM | [Pattern 1]<br>[Pattern 2] | [V1]<br>[V2] | Backend / External Service Connection<br><br>Phone-checking behavior detection |
| Hernán Ramírez | Flutter | MVVM | [Pattern 1]<br>[Pattern 2] | Login / Authentication View<br>[V2] | User Authentication<br>Smart Feature |
| Pablo Ramírez | Flutter | MVVM | Observer<br>[Pattern 2] | Progress & Statistics View<br>[V2] | BQ2 Screen-Time Reduction Progress<br><br>Context-Aware Functionality |
| Laura Muñoz | Flutter | MVVM | Adapter<br>[Pattern 2] | Detailed Statistics View<br>[V2] | Phone-checking behavior detection<br><br>Backend / External Service Connection |

</div>

## 2. Business Questions

### 2.1 Implemented Business Questions

<div align="center">

| Responsible | Platform | Business Question | Type | Rationale |
|:---:|:---:|:---:|:---:|:---:|
| Sara González | Kotlin  | BQ | T | [Why this BQ was selected] |
| Juan Felipe Camelo | Kotlin  | BQ | T  | [Why this BQ was selected] |
| Valentina Jiménez | Kotlin  | BQ | T  | [Why this BQ was selected] |
| Hernán Ramírez | Flutter  | BQ | T  | [Why this BQ was selected] |
| Pablo Ramírez | Flutter  | How much does users' weekly screen time decrease after using the app's interventions?| Type 2  | [Why this BQ was selected] |
| Laura Muñoz | Flutter  | What percentage of active users have devices without an accelerometer, and which device models and operating systems are affected? | Type 1 | [Why this BQ was selected] |

</div>


### 2.2 BQ Changes from Sprint 1

Por si alguien va a agregar otra :) 

| BQ | Change | Reason |
|---|---|---|
| [BQ#] | [What changed] | [Why it changed] |

---

## 3. Implemented Functionalities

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
| External Service / Backend | Connects the application with an external service or backend to exchange or process data. |

</div>

### 3.2 Phone Sensor Feature
- **Functionality:** Phone-checking behavior detection
- **Sensor used:** Accelerometer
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
      <img width="350" alt="Kotlin sensor feature" src="KOTLIN_IMAGE_URL" />
    </td>
    <td align="center">
      <img width="350" alt="Flutter sensor feature" src="https://github.com/user-attachments/assets/0d3fd029-0b4b-405b-aa09-11041a455b62" />
    </td>
  </tr>
</table>


### 3.3 Type 2 Business Question Feature

- **Functionality:** BQ2 Screen-Time Reduction Progress
- **Responsible:** Sara González / Pablo Ramírez

**Description:**  
This functionality addresses a Type 2 Business Question by [briefly explain what the application calculates, analyzes, or provides]. The application uses [data/input] to [main process] and presents the results through [view/screen].

**Justification:**  
This functionality helps users [user benefit]. By providing [specific information/result], BreakLoop allows users to [decision/action/awareness related to the problem].

### Evidence

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">
      <img width="350" alt="Kotlin Type 2 BQ" src="KOTLIN_IMAGE_URL" />
    </td>
    <td align="center">
      <img width="350"  alt="image" src="https://github.com/user-attachments/assets/24397764-e942-4291-ac0c-7d5e61039804" />
    </td>
  </tr>
</table>


### 3.4 Context-Aware Feature

- **Functionality:** [Name]
- **Contextual information used:** [Accelerometer / screen state / time / location / etc.]
- **Responsible:** Sara González / Pablo Ramírez

**Description:**  
This functionality uses [contextual information] to identify [context/situation]. Based on this information, BreakLoop [what the application does in response].

**Justification:**  
This functionality allows BreakLoop to adapt its behavior to the user's context instead of providing the same experience at all times. This helps [explain user benefit and connection to the problem].

### Evidence

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">
      <img width="350" alt="Kotlin context-aware feature" src="KOTLIN_IMAGE_URL" />
    </td>
    <td align="center">
      <img width="350" alt="Flutter context-aware feature" src="FLUTTER_IMAGE_URL" />
    </td>
  </tr>
</table>

### 3.5 Smart Feature

- **Functionality:** [Name]
- **Responsible:** Juan Felipe Camelo / Hernán Ramírez

**Description:**  
This functionality uses [logic/data/algorithm/etc.] to [what the feature does]. Based on [input or user information], the application [action/result].

**Justification:**  
This functionality provides a more personalized or intelligent experience by [explain why it is "smart"]. It helps users [benefit] by [specific outcome].

### Evidence

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">
      <img width="350" alt="Kotlin smart feature" src="KOTLIN_IMAGE_URL" />
    </td>
    <td align="center">
      <img width="350" alt="Flutter smart feature" src="FLUTTER_IMAGE_URL" />
    </td>
  </tr>
</table>

### 3.6 Authentication

- **Functionality:** User Authentication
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
      <img width="350" alt="Kotlin authentication" src="KOTLIN_IMAGE_URL" />
    </td>
    <td align="center">
      <img width="350" alt="image" src="https://github.com/user-attachments/assets/040370e4-deaf-4490-9112-07a0a0439588" />
    </td>
  </tr>
</table>


### 3.7 External Service and Backend Connection

- **Functionality:** [Name]
- **External service / backend:** [Name of service]
- **Responsible:** Valentina Jiménez / Laura Muñoz

**Description:**  
This functionality connects the application with [backend / API / external service] to [retrieve, store, or process data]. The application [briefly explain the interaction between the app and the service].

**Justification:**  
Connecting the application to an external service allows [main benefit]. This supports the functionality by enabling [specific capability] and allows the application to [user-facing result].

### Evidence

<table align="center">
  <tr>
    <th>Kotlin</th>
    <th>Flutter</th>
  </tr>
  <tr>
    <td align="center">
      <img width="350" alt="Kotlin backend connection" src="KOTLIN_IMAGE_URL" />
    </td>
    <td align="center">
      <img width="350" alt="Flutter backend connection" src="FLUTTER_IMAGE_URL" />
    </td>
  </tr>
</table>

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