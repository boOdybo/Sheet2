# Engineering Drawing — Illustrated Guide

![Overview: Engineering Drawing Guide](readme-assets/overview.svg)

**Interactive Arabic step-by-step drawing reference**

A browsable guide to technical drawing from the first line. It breaks the drawing sequence into preparation, objectives and detailed execution steps.

[**Open the existing interactive website →**](https://boodybo.github.io/Sheet2/)

## 01 · Drawing-study sequence

The illustrated guide breaks the learning process into ordered drawing steps with an objective and detailed execution guidance for each step.

```mermaid
flowchart LR
    S0["Prepare drawing sheet"]:::input
    S1["Select illustrated step"]:::logic
    S2["Read the objective"]:::logic
    S3["Follow execution<br/>instructions"]:::logic
    S4["Continue and review<br/>drawing sequence"]:::output
    S0 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    classDef input fill:#123E43,stroke:#2DD4BF,color:#E6FFFB,stroke-width:2px
    classDef logic fill:#173C62,stroke:#60A5FA,color:#EFF6FF,stroke-width:2px
    classDef data fill:#553E20,stroke:#F59E0B,color:#FFF7DB,stroke-width:2px
    classDef output fill:#184A36,stroke:#4ADE80,color:#ECFDF5,stroke-width:2px
    classDef guard fill:#334155,stroke:#94A3B8,color:#F1F5F9,stroke-width:2px
```

**Color key:** Teal = input · Blue = processing / learning · Amber = reference / storage · Green = output · Slate = review / constraints

## 02 · What to explore

- Illustrated drawing-sheet preparation.
- Progressive step-by-step sequence.
- Purpose and execution guidance for each step.

## 03 · Run locally

Clone or download this repository and open [`index.html`](index.html) in a modern browser. Keep the source and adjacent asset paths intact.

- [`index.html`](index.html)

## 04 · Scope and attribution

Learning resource. Preserve the adjacent drawing assets and check their attribution before redistribution. Existing media and third-party licensing should be reviewed before further redistribution.
