# style probe

## S1 8-digit hex alpha, no color:
```mermaid
flowchart LR
  A["entries"] --> B["treatments"]
  classDef cli fill:#1f6feb22,stroke:#1f6feb,stroke-width:2px
  class A,B cli
```

## S2 no styling at all
```mermaid
flowchart LR
  A["entries"] --> B["treatments"]
```

## S3 init directive theme base
```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#dbeafe","primaryTextColor":"#0b1f33"}}}%%
flowchart LR
  A["entries"] --> B["treatments"]
```

## S4 themeVariables dark-agnostic?
```mermaid
%%{init: {"theme":"dark"}}%%
flowchart LR
  A["entries"] --> B["treatments"]
```

## S5 lowercase end pitfall
```mermaid
flowchart LR
  A["report end"] --> B
```

## S6 o/x edge pitfall
```mermaid
flowchart LR
  dev---oB
```

## S7 erDiagram with bracket and dollar attrs
```mermaid
erDiagram
  ENTRIES {
    string _id PK
    int sgv "mg/dL"
    date date
  }
  TREATMENTS {
    string _id PK
    string eventType
    float insulin
  }
  ENTRIES ||--o{ TREATMENTS : window
```

## S8 dotted keys in erDiagram attr name
```mermaid
erDiagram
  DEVICESTATUS {
    string _id
    string pump.autoMode.shieldState
    int pump.reservoir
  }
```
