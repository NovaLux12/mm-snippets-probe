# pitfall probe

## P1 front matter title
```mermaid
---
title: My report pipeline
---
flowchart LR
  A["entries"] --> B["report"]
```

## P2 init directive
```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#1f6feb22"}}}%%
flowchart LR
  A["entries"] --> B["report"]
```

## P3 HTML in label
```mermaid
flowchart LR
  A["<b>bold</b> and <br/>break"] --> B
```

## P4 backtick markdown label
```mermaid
flowchart LR
  A["`**bold** markdown`"] --> B
```

## P5 click link
```mermaid
flowchart LR
  A["entries"]
  click A "https://github.com"
```

## P6 semicolon in sequence
```mermaid
sequenceDiagram
  A->>B: step one; step two
```

## P7 indented fence inside list
- item
  ```mermaid
  flowchart LR
    A --> B
  ```
