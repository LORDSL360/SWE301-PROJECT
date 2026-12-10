# System Models and Software Architecture

**Project:** Global Football Scouting & Analytics Platform
**Group:** F
**Team:** Salman Yaqoub Yousef · Saad Khaled Saad · Fahad Ahmad Almutairi
**Related documents:** [Project Proposal](PROJECT_PROPOSAL.md) · [Sprint 1 Plan](SPRINT_1_PLAN.md)

This document gives seven connected views of the same system described in Assignment 1. All diagrams use the same actors, workflows, requirements and component names.

| Name used in all diagrams | Meaning |
| :--- | :--- |
| **Talent Scout** | Searches for players and submits standardized scout reports |
| **Club Director** | Technical Director / club decision-maker who views profiles and compares players |
| **System Administrator** | Manages user accounts, roles and reviews submitted data |
| **Player Data Source** | The structured mock player dataset (JSON) imported into the database. Real paid football data feeds are out of scope |
| **Workflow 1 (WF1)** | Search for an emerging player |
| **Workflow 2 (WF2)** | Submit a scout report |
| **Workflow 3 (WF3)** | Compare players and decide |

> All diagrams are written in [Mermaid](https://mermaid.js.org/), which GitHub renders directly in this file.

---

## 1. System Context Diagram

```mermaid
flowchart LR
    scout["👤 Talent Scout"]
    director["👤 Club Director"]
    admin["👤 System Administrator"]
    data[("Player Data Source<br/>(mock JSON dataset)")]

    system(["<b>Global Football Scouting<br/>& Analytics Platform</b>"])

    scout -- "login credentials,<br/>search filters,<br/>scout reports" --> system
    system -- "filtered player lists,<br/>player profiles,<br/>my report history" --> scout

    director -- "login credentials,<br/>search & sort requests,<br/>players to compare,<br/>transfer recommendation" --> system
    system -- "player profiles & reports,<br/>radar chart comparison" --> director

    admin -- "account & role changes,<br/>report review decisions" --> system
    system -- "user list,<br/>submitted reports" --> admin

    data -- "player profiles &<br/>season statistics (import)" --> system
```

**What it shows:** The platform as one central system, its three actors from Assignment 1, and the one external data source. Arrows show the main information that goes in and out.

**Workflows / requirements:** Search filters and player lists support WF1 (FR-03, FR-08). Scout reports support WF2 (FR-02, FR-06). Comparison requests and radar charts support WF3 (FR-04, FR-05). Account and role changes support FR-07. Login credentials support FR-01.

**Assumption:** Because live and paid data feeds are out of scope, player profiles and statistics come from a mock JSON dataset that is imported into the system. No internal components are shown here.

---

## 2. Use-Case Diagram

```mermaid
flowchart LR
    scout["👤 Talent Scout"]
    director["👤 Club Director"]
    admin["👤 System Administrator"]

    subgraph SYS["Global Football Scouting & Analytics Platform"]
        direction TB
        UC6(["UC6 View My Submitted Reports"])
        UC5(["UC5 Submit Scout Report"])
        UC4(["UC4 View Player Profile"])
        UC1(["UC1 Log In"])
        UC2(["UC2 Search and Filter Players"])
        UC3(["UC3 Sort Results by Rating"])
        UC7(["UC7 Compare Two Players"])
        UC8(["UC8 Record Transfer Recommendation"])
        UC9(["UC9 Manage User Accounts and Roles"])
        UC10(["UC10 Review Submitted Reports"])
    end

    scout --- UC6
    scout --- UC5
    scout --- UC4
    scout --- UC1
    scout --- UC2

    UC4 --- director
    UC1 --- director
    UC2 --- director
    UC3 --- director
    UC7 --- director
    UC8 --- director

    UC1 --- admin
    UC9 --- admin
    UC10 --- admin

    UC3 -. "«extend»" .-> UC2
    UC8 -. "«extend»" .-> UC7
```

**What it shows:** The three actors and ten use cases. Each use case is a user goal, not a screen action. Lines are associations. Dashed arrows are optional extensions.

**Workflows / requirements:**

| Use case | Workflow | Requirement |
| :--- | :--- | :--- |
| UC1 Log In | All | FR-01, NFR-03 |
| UC2 Search and Filter Players | **WF1** | FR-03, NFR-01 |
| UC3 Sort Results by Rating | WF1 (optional) | FR-08 |
| UC4 View Player Profile | WF2, WF3 | FR-04 |
| UC5 Submit Scout Report | **WF2** | FR-02, NFR-02 |
| UC6 View My Submitted Reports | WF2 | FR-06 |
| UC7 Compare Two Players | **WF3** | FR-05 |
| UC8 Record Transfer Recommendation | WF3 (optional) | FR-05 |
| UC9 Manage User Accounts and Roles | — | FR-07, NFR-03 |
| UC10 Review Submitted Reports | — | Proposal 4.2 (Admin checks submitted data) |

**Assumption:** Mermaid has no native use-case notation, so a flowchart is used: rounded shapes are use cases, the box is the system boundary. Club Directors can also search (UC2) because they need to find the players they want to compare.

---

## 3. Sequence Diagrams

All three diagrams use the same participants as the architecture in Section 5: **Web Client (React)**, **Auth Middleware**, the matching **service**, the matching **repository**, and the **PostgreSQL Database**.

### 3.1 Workflow 1 — Search for an emerging player

```mermaid
sequenceDiagram
    autonumber
    actor Scout as Talent Scout
    participant UI as Web Client (React)
    participant Auth as Auth Middleware
    participant PSS as Player Search Service
    participant PR as Player Repository
    participant DB as PostgreSQL Database

    Scout->>UI: Enter filters (max age 20, position, min rating)
    UI->>Auth: GET /api/players?maxAge=20&position=..&minRating=.. (JWT)
    Auth->>Auth: verifyToken() and checkRole(Scout or Director)

    alt Token missing or expired
        Auth-->>UI: 401 Unauthorized
        UI-->>Scout: Redirect to login page
    else Token valid
        Auth->>PSS: searchPlayers(filters)
        PSS->>PSS: validateFilters(filters)
        alt Invalid filter values
            PSS-->>UI: 400 Bad Request (error details)
            UI-->>Scout: Show "Please correct the filters"
        else Filters valid
            PSS->>PR: findByFilters(filters)
            PR->>DB: SELECT players JOIN statistics, reports WHERE ...
            DB-->>PR: Matching rows
            PR-->>PSS: List of Player + stats
            PSS->>PSS: markRisingTalent() and sortByAverageRating()
            alt No players match
                PSS-->>UI: 200 OK (empty list)
                UI-->>Scout: Show "No players match these filters"
            else Players found
                PSS-->>UI: 200 OK (ranked player list with brief stats)
                UI-->>Scout: Show ranked list with "Rising Talent" badges
            end
        end
    end
```

**What it shows:** A Talent Scout searches for under-21 players. The request is checked for a valid login, the filters are validated, and the database is queried. The result is a ranked list with brief stats.

**Workflow / requirements:** WF1, UC2 (and UC3 for sorting), FR-03, FR-08, NFR-01 (results within 3 seconds on the demo dataset).

**Alternative paths:** expired login (401), invalid filters (400), and no matching players (empty list).

**Assumption:** A player is marked **"Rising Talent"** when they are under 21 and their average scout rating is 7 or higher on the 1–10 scale.

### 3.2 Workflow 2 — Submit a scout report

```mermaid
sequenceDiagram
    autonumber
    actor Scout as Talent Scout
    participant UI as Web Client (React)
    participant Auth as Auth Middleware
    participant SRS as Scout Report Service
    participant PR as Player Repository
    participant RR as Report Repository
    participant DB as PostgreSQL Database

    Scout->>UI: Open player profile and fill in report form (ratings 1-10, notes)
    UI->>UI: Client-side check (required fields filled)
    UI->>Auth: POST /api/reports (report data, JWT)
    Auth->>Auth: verifyToken() and checkRole(Scout)

    alt User is not a Talent Scout
        Auth-->>UI: 403 Forbidden
        UI-->>Scout: Show "Only scouts can submit reports"
    else Role allowed
        Auth->>SRS: submitReport(scoutId, reportData)
        SRS->>SRS: validateRatings() (every score between 1 and 10)
        alt Validation fails
            SRS-->>UI: 400 Bad Request (field errors)
            UI-->>Scout: Highlight invalid fields
        else Validation passes
            SRS->>PR: findById(playerId)
            PR->>DB: SELECT player WHERE id = playerId
            DB-->>PR: Player row or nothing
            alt Player not found
                PR-->>SRS: null
                SRS-->>UI: 404 Not Found
                UI-->>Scout: Show "Player no longer exists"
            else Player exists
                PR-->>SRS: Player
                SRS->>RR: save(ScoutReport + AttributeRatings)
                RR->>DB: INSERT scout_report, attribute_ratings (one transaction)
                DB-->>RR: reportId
                RR-->>SRS: Saved ScoutReport
                SRS-->>UI: 201 Created (reportId)
                UI-->>Scout: Show confirmation, report now listed on player profile
            end
        end
    end
```

**What it shows:** A Talent Scout fills in the standardized form. The system checks the role, validates the 1–10 ratings, confirms the player exists, and saves the report linked to the player and the scout.

**Workflow / requirements:** WF2, UC5 (and UC6 to see it later), FR-02, FR-06, NFR-02.

**Alternative paths:** wrong role (403), invalid ratings (400), player not found (404).

**Assumption:** A report is visible to Club Directors as soon as it is saved. The System Administrator can review or flag it later (UC10); this does not block submission.

### 3.3 Workflow 3 — Compare players and decide

```mermaid
sequenceDiagram
    autonumber
    actor Director as Club Director
    participant UI as Web Client (React)
    participant Auth as Auth Middleware
    participant CS as Comparison Service
    participant PR as Player Repository
    participant RR as Report Repository
    participant CR as Comparison Repository
    participant DB as PostgreSQL Database

    Director->>UI: Select Player A and Player B, click Compare
    UI->>Auth: GET /api/compare?playerA=..&playerB=.. (JWT)
    Auth->>Auth: verifyToken() and checkRole(Director)

    alt User is not a Club Director
        Auth-->>UI: 403 Forbidden
        UI-->>Director: Show "Access denied"
    else Role allowed
        Auth->>CS: comparePlayers(playerA, playerB)
        alt Same player selected twice
            CS-->>UI: 400 Bad Request
            UI-->>Director: Show "Choose two different players"
        else Two different players
            CS->>PR: findWithStatistics([playerA, playerB])
            PR->>DB: SELECT players and season statistics
            DB-->>PR: Rows
            PR-->>CS: Players + statistics
            CS->>RR: averageRatingsByAttribute([playerA, playerB])
            RR->>DB: SELECT AVG(score) GROUP BY player, attribute
            DB-->>RR: Averages
            RR-->>CS: Attribute averages
            CS->>CS: buildRadarDataset() (normalize to 1-10)
            alt A player has no scout reports
                CS-->>UI: 200 OK (statistics-only radar + warning)
                UI-->>Director: Show radar chart with "No scout reports yet" warning
            else Both players have reports
                CS-->>UI: 200 OK (radar dataset for both players)
                UI-->>Director: Show side-by-side radar chart (Chart.js)
            end
        end
    end

    opt Director records a recommendation
        Director->>UI: Choose recommended player and add notes
        UI->>Auth: POST /api/comparisons (JWT)
        Auth->>CS: saveRecommendation(directorId, playerA, playerB, choice, notes)
        CS->>CR: save(PlayerComparison)
        CR->>DB: INSERT player_comparison
        DB-->>CR: comparisonId
        CS-->>UI: 201 Created
        UI-->>Director: Show "Recommendation saved"
    end
```

**What it shows:** A Club Director compares two players. The system collects both players' statistics and average scout ratings, builds one radar dataset, and the web client draws a side-by-side radar chart. The Director can then save a transfer recommendation.

**Workflow / requirements:** WF3, UC7 and UC8, FR-04, FR-05.

**Alternative paths:** wrong role (403), same player selected twice (400), a player with no scout reports (warning shown).

**Assumption:** Radar axes are the standard report attributes (e.g. Pace, Passing, Shooting, Dribbling, Defending, Physical). The Director's recommendation is internal advice only; financial deals and transfers are out of scope.

---

## 4. Class / Domain Model

```mermaid
classDiagram
    direction LR

    class User {
        <<abstract>>
        userId
        username
        passwordHash
        fullName
        email
        role
        isActive
    }
    class TalentScout {
        region
        organization
    }
    class ClubDirector {
        jobTitle
    }
    class SystemAdministrator {
        accessLevel
    }
    class Club {
        clubId
        name
        country
        league
    }
    class Player {
        playerId
        fullName
        dateOfBirth
        nationality
        position
        preferredFoot
        isRisingTalent
    }
    class PlayerStatistics {
        statsId
        season
        matchesPlayed
        minutesPlayed
        goals
        assists
        passAccuracy
    }
    class ScoutReport {
        reportId
        matchDate
        opponent
        overallRating
        strengths
        weaknesses
        submittedAt
        reviewStatus
    }
    class AttributeRating {
        attributeName
        score
    }
    class PlayerComparison {
        comparisonId
        createdAt
        recommendedPlayerId
        notes
    }

    User <|-- TalentScout
    User <|-- ClubDirector
    User <|-- SystemAdministrator

    Club "1" -- "0..*" ClubDirector : employs
    Club "0..1" -- "0..*" Player : current club
    Player "1" *-- "0..*" PlayerStatistics : has
    TalentScout "1" -- "0..*" ScoutReport : submits
    Player "1" -- "0..*" ScoutReport : is evaluated in
    ScoutReport "1" *-- "1..*" AttributeRating : contains
    ClubDirector "1" -- "0..*" PlayerComparison : creates
    PlayerComparison "0..*" -- "2" Player : compares
    SystemAdministrator "1" -- "0..*" User : manages
    SystemAdministrator "0..1" -- "0..*" ScoutReport : reviews
```

**What it shows:** Ten domain classes, their key attributes, and how they relate, with multiplicities.

**Workflows / requirements:**
- **WF1** uses `Player`, `PlayerStatistics` and the average of `AttributeRating` scores (FR-03, FR-08).
- **WF2** creates a `ScoutReport` with its `AttributeRating`s, linked to one `TalentScout` and one `Player` (FR-02, FR-06).
- **WF3** reads two `Player`s and creates a `PlayerComparison` (FR-04, FR-05).
- `User` and its subclasses support login and role-based access (FR-01, FR-07, NFR-03).

**Assumptions:**
- Inheritance is used only for real "is-a" relationships: a Talent Scout, Club Director and System Administrator **is a** User.
- A `Player` may have no current club (free agent), so the multiplicity is `0..1`.
- `overallRating` and every `score` use the 1–10 scale.
- `isRisingTalent` is derived (under 21 and average rating ≥ 7), not typed in by users.
- Composition (filled diamond) means statistics and attribute ratings cannot exist without their owner.

---

## 5. Architecture Diagram and Decision

```mermaid
flowchart LR
    scout["👤 Talent Scout"]
    director["👤 Club Director"]
    admin["👤 System Administrator"]

    subgraph L1["Presentation Layer (React)"]
        P1["Search Page"]
        P2["Scout Report Form"]
        P3["Comparison Page<br/>(Chart.js radar)"]
        P4["Admin Panel"]
    end

    subgraph L2["API Layer (Express)"]
        A2["Routes + Auth Middleware<br/>(JWT, role checks)"]
    end

    subgraph L3["Application Layer"]
        S1["<b>Player Search Service</b><br/>WF1"]
        S2["<b>Scout Report Service</b><br/>WF2"]
        S3["<b>Comparison Service</b><br/>WF3"]
        S4["User Admin Service"]
        S5["Auth Service"]
        R0{{"Domain rules<br/>1–10 ratings, Rising Talent,<br/>permissions"}}
    end

    subgraph L4["Data Layer"]
        D1["Player Repository"]
        D2["Report Repository"]
        D3["Comparison Repository"]
        D4["User Repository"]
        DB[("PostgreSQL<br/>Database")]
    end

    EXT[["Player Data Source<br/>(mock JSON dataset)"]]

    scout --> P1 & P2
    director --> P1 & P3
    admin --> P4

    P1 & P2 & P3 & P4 -- "HTTPS / JSON" --> A2

    A2 --> S1 & S2 & S3 & S4 & S5
    S1 & S2 & S3 -.-> R0

    S1 --> D1
    S2 --> D1 & D2
    S3 --> D1 & D2 & D3
    S4 --> D4 & D2
    S5 --> D4

    D1 & D2 & D3 & D4 -- "SQL" --> DB
    EXT -- "seed import" --> DB
```

**What it shows:** The system split into four layers (Presentation, API, Application, Data). Each layer only calls the layer directly next to it, and the PostgreSQL database and the Player Data Source sit at the data end. Labels show where each workflow is handled: **WF1** in the Player Search Service, **WF2** in the Scout Report Service, **WF3** in the Comparison Service.

**Architecture decision — Layered architecture**

We chose a **layered architecture** because our platform is a standard web application with clear, separate concerns: showing pages to users, checking who they are, applying scouting rules, and storing data. Our components map directly to the layers: the React pages (Search Page, Scout Report Form, Comparison Page, Admin Panel) form the **Presentation Layer**; the Express routes and Auth Middleware form the **API Layer**; the Player Search, Scout Report, Comparison, User Admin and Auth services plus the domain rules form the **Application Layer** (business services and domain rules); and the repositories with PostgreSQL form the **Data Layer**. This also fits our incremental plan, because each increment (search → reports → comparison) adds one vertical slice through the same layers.

**Benefit:** Each layer can be built and tested separately, so our three team members can work in parallel (for example, the PostgreSQL mock data can later be replaced by a real data provider by changing only the Data Layer). **Limitation:** Every request passes through several layers, which adds some extra code and a small performance cost; a simple feature such as sorting still touches the client, API, service and repository, so we must keep queries efficient to meet NFR-01 (3-second search).

---

## 6. Consistency Across Models

| Requirement | Use case | Sequence diagram | Domain class(es) | Component |
| :--- | :--- | :--- | :--- | :--- |
| FR-03 Search and filter players | UC2 Search and Filter Players | 3.1 Search for an emerging player | Player, PlayerStatistics | Player Search Service |
| FR-02 Submit evaluation report | UC5 Submit Scout Report | 3.2 Submit a scout report | ScoutReport, AttributeRating | Scout Report Service |
| FR-05 Compare two players | UC7 Compare Two Players | 3.3 Compare players and decide | PlayerComparison, Player | Comparison Service |
| FR-01 Log in | UC1 Log In | Auth step in 3.1–3.3 | User | Auth Service, Auth Middleware |
| FR-07 Manage accounts | UC9 Manage User Accounts and Roles | — | User, SystemAdministrator | User Admin Service |

## 7. Workflow Coverage Table

| Workflow | Related use case | Sequence diagram | Main architecture component |
| :--- | :--- | :--- | :--- |
| **Workflow 1** — Search for an emerging player | UC2 Search and Filter Players (UC3 Sort Results by Rating) | [3.1](#31-workflow-1--search-for-an-emerging-player) | Player Search Service |
| **Workflow 2** — Submit a scout report | UC5 Submit Scout Report (UC6 View My Submitted Reports) | [3.2](#32-workflow-2--submit-a-scout-report) | Scout Report Service |
| **Workflow 3** — Compare players and decide | UC7 Compare Two Players (UC8 Record Transfer Recommendation) | [3.3](#33-workflow-3--compare-players-and-decide) | Comparison Service |

---

## 8. Sources and AI Use

- Diagrams are written in Mermaid: https://mermaid.js.org/
- Actors, workflows and requirements come from our [Project Proposal](PROJECT_PROPOSAL.md).
- The structure follows the SWE301 Assignment 3 brief and its Equipment Borrowing System examples (used as a guide only, not copied).

**Generative AI disclosure**
- **Tool used:** Claude (Anthropic)
- **How it was used:** To help draft the Mermaid diagrams and explanations from our Assignment 1 proposal.
- **Verification and revision:** The team reviewed every diagram against our proposal, checked that names are consistent, and confirmed that each member can explain the diagrams and the architecture decision.
