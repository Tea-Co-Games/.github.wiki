# Game Design Document

### Introduction

---

### Game’s Structure

---

### Gameplay Loop

**Deprecated and needs improvement:**
```mermaid
graph TD
    Start([Start]) --> LM[Loading - Menu]
    LM --> Menu{Menu - Phone}
    Menu --- |Shop| Shop
    Menu --- |Mission Select| MissionSelection{Mission Selection}
    Menu --- |Chat| DS[Dating Simulator]
    Menu --- |Inventory| Inventory
    Menu --- |Settings| Settings
    Menu --- |Achievements| Achievements
    Menu --- |Credits| Credits
    MissionSelection --> LL[Loading - Level]
    Settings --- SO[Audio
                    Video
                    Controls
                    Language
                    Gameplay
                    ____________
                    Custamization
                    Update Game]

    LL --> Dynamic[Stealth or Beat 'Em Up Dynamics]
    Dynamic --> Forage[Forage for Food]
    Forage --> Dynamic
    Forage --> Results[Results, Rewards]
    Results --> Menu

    Menu --->|Exit| End([End])

style Start fill:#242
style End fill:#422
```

---

### Mechanics

#### Achievements System

#### Attribute System

#### Behaviour Trees

#### Combo System

#### Entities

#### Saves System

#### Settings

#### Chat System

#### Dialogue System

#### Inventory System

#### Audio System

---

### Narrative

---

### Audio

---

### Soundtrack

---

### Visuals

---

### Business

---

### Critical Analysis

---

### Testing
