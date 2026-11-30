# type probe

## T1 sequenceDiagram
```mermaid
sequenceDiagram
  A->>B: hi
```

## T2 flowchart
```mermaid
flowchart LR
  A["find[date][$gte]"] --> B
```

## T3 erDiagram
```mermaid
erDiagram
  ENTRIES ||--o{ TREATMENTS : "w"
  ENTRIES {
    string _id
  }
```

## T4 stateDiagram-v2
```mermaid
stateDiagram-v2
  [*] --> A
  A --> [*]
```

## T5 timeline
```mermaid
timeline
  title t
  2026-11-30 : entries
```

## T6 mindmap
```mermaid
mindmap
  root((ns))
    entries
```

## T7 quadrantChart
```mermaid
quadrantChart
  title c
  x-axis L --> R
  y-axis B --> T
  quadrant-1 A
  P: [0.5, 0.5]
```

## T8 sankey-beta
```mermaid
sankey-beta
A,B,10
B,C,10
```

## T9 classDiagram
```mermaid
classDiagram
  class A
```

## T10 pie
```mermaid
pie title p
  "a" : 1
```

## T11 gantt
```mermaid
gantt
  dateFormat YYYY-MM-DD
  section S
  task :a1, 2026-01-01, 3d
```

## T12 block-beta
```mermaid
block-beta
  columns 2
  a b
```

## T13 packet-beta
```mermaid
packet-beta
  0-15: "src"
```

## T14 xychart-beta
```mermaid
xychart-beta
  x-axis [1,2]
  y-axis 0 --> 10
  bar [1,2]
```

## T15 requirementDiagram
```mermaid
requirementDiagram
  requirement r1 {
    id: 1
    text: t
    risk: low
    verifymethod: test
  }
```

## T16 C4Context
```mermaid
C4Context
  title c
  Person(p, "P")
```

## T17 journey
```mermaid
journey
  title j
  section s
    task: 5: me
```

## T18 gitGraph
```mermaid
gitGraph
  commit
```

## T19 info
```mermaid
info
```
