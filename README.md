# Final snippet probe

## sequenceDiagram of API fetch

```mermaid
sequenceDiagram
    autonumber
    participant CLI as ns-reports
    participant API as Nightscout API<br/>/api/v1
    participant DB as Mongo

    CLI->>API: GET /profile
    API->>DB: find_one(profile)
    DB-->>API: basal + ISF + tz
    API-->>CLI: 200 [profile]

    CLI->>API: GET /entries?find[date][$gte]=W0&count=5000
    Note right of CLI: window W0 = now - 7d
    API->>DB: find(entries, date >= W0)
    DB-->>API: cursor
    API-->>CLI: 200 [sgv, date, direction]

    par treatments
        CLI->>API: GET /treatments?find[date][$gte]=W0
        API-->>CLI: 200 [insulin, carbs, notes]
    and devicestatus
        CLI->>API: GET /devicestatus?count=288
        API-->>CLI: 200 [reservoir, battery, iob]
    end

    CLI->>CLI: render text report
```

## flowchart of eventType mapping

```mermaid
flowchart TD
    A["treatment record"] --> B{"eventType"}

    B -->|"bolus / correction"| C["insulin column<br/>insulin field"]
    B -->|"carbs / meal bolus"| D["carb column<br/>carbs field"]
    B -->|"note / announcement"| E["notes section<br/>notes field"]
    B -->|"site change / sensor start"| F["pump section<br/>notes field"]
    B -->|"temp basal / suspend"| G["basal section<br/>duration + absolute"]

    C --> H["hourly bucket"]
    D --> H
    E --> H
    F --> I["event log"]
    G --> I
    H --> J["daily totals + TDD"]
```

## erDiagram of four collections

```mermaid
erDiagram
    PROFILE ||--o{ ENTRIES : "governs window + targets"
    PROFILE ||--o{ TREATMENTS : "governs window"
    ENTRIES ||--o{ TREATMENTS : "time-overlap 7d"
    DEVICESTATUS }o--|| ENTRIES : "sampled alongside"

    ENTRIES {
        string _id PK
        string type "sgv | mbg | cal"
        int sgv "mg/dL"
        datetime date
        string direction "Flat, FortyFiveUp, ..."
        int filtered
        int unfiltered
    }

    TREATMENTS {
        string _id PK
        string eventType "bolus | carbs | note | temp"
        datetime created_at
        float insulin "U"
        int carbs "g"
        string notes
        int duration "min"
    }

    DEVICESTATUS {
        string _id PK
        datetime created_at
        float pump.reservoir "U remaining"
        int pump.battery "percent"
        string pump.autoMode.shieldState
        float openaps.iob.iob "U"
    }

    PROFILE {
        string _id PK
        string defaultProfile
        string store.timezone
        int store.target_low "mg/dL"
        int store.target_high "mg/dL"
        float store.isf "mg/dL per U"
        float store.carb_ratio "g per U"
    }
```

## stateDiagram-v2 run lifecycle

```mermaid
stateDiagram-v2
    [*] --> ResolveProfile

    ResolveProfile --> FetchEntries: profile ok
    ResolveProfile --> Abort: 401 / no profile

    FetchEntries --> FetchRest: 200
    FetchEntries --> Backoff: 429 / 5xx
    Backoff --> FetchEntries: retry < 3
    Backoff --> Abort: retry == 3

    FetchRest --> Clean: treatments + devicestatus
    Clean --> Render: rows > 0
    Clean --> EmptyReport: rows == 0

    Render --> [*]
    EmptyReport --> [*]
    Abort --> [*]
```

## flowchart of cleaning pipeline

```mermaid
flowchart LR
    subgraph raw["1. fetch"]
        direction TB
        F1["GET entries"] --> F2["GET treatments"]
        F2 --> F3["GET devicestatus"]
    end

    subgraph clean["2. clean"]
        direction TB
        C1["drop sgv < 39 or > 400"] --> C2["dedupe by _id"]
        C2 --> C3["UTC to store.timezone"]
        C3 --> C4["bucket to 5 min"]
    end

    subgraph out["3. emit"]
        direction TB
        O1["weekly buckets"] --> O2["text report"]
    end

    raw --> clean --> out
```

## Styling: alpha fill

```mermaid
flowchart LR
  A["entries"] --> B["treatments"]
  B --> C["devicestatus"]
  classDef store fill:#1f6feb22,stroke:#1f6feb,stroke-width:2px
  classDef out fill:#8250df22,stroke:#8250df,stroke-width:2px
  class A,B,C store
```

## Styling: base theme via init

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#1f6feb22","primaryBorderColor":"#1f6feb","primaryTextColor":"#57606a","lineColor":"#8b949e","fontFamily":"ui-monospace, monospace"}}}%%
flowchart LR
  A["entries"] --> B["report"]
```
