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

* OBJECTIVE

The narrative purpose of Bum Romance is to tell a funny, charming, and emotionally engaging story of romance and adventure. The player is meant to root for Layton’s success in his endeavors while realizing that he is not on the bright side of the moral spectrum. Layton’s conflicting personality is to foster conflict both within the story and the player.
* THEMES

Rebellion/Man VS Society. Layton has been cast down the social ladder in a matter of minutes, left to fend for himself. If he stayed true to the standards of “normalcy”, the journey would’ve ended here and there, for there wouldn’t be anything worth telling. Instead, he finds his way to freedom by embracing his inner self - the fighter. He stops caring about the opinions of the people he doesn’t care about and punches his way straight towards his objective, however morally dubious that objective actually is.

Romance/Man VS Relationships. Layton’s passion for wooing ladies is what drives him throughout the story. He’s single-mindedly pursuing every skirt with genuine passion without taking much time for self-reflection. Of course, that has to bite him in the ass at some point. By embracing his inner fighter, Layton gains the means to reach his goal and then decides for himself what that goal really is, which shall be his ultimate challenge. Whether he’s in for it out of sheer hedonism or love or stupidity is going to be up to the player’s choices over the course of the game (maybe, I’m still thinking about it). An important part of that will be facing the consequences of playing with others’ feelings and taking responsibility.
* STRUCTURE

The game’s narrative will be separated into story arcs, each with its own love interest and antagonist. For now there are 4 arcs in the planning:

Veronica arc. 

Antagonist: Ex-Boss Gregorious Stone.

Synopsis: Layton gets fired from his job and learns ways of the streets from Garret to get revenge on his boss and secure a date with Veronica.
Amelia arc. 

Antagonist: Childhood Rival Brad Kim.

Synopsis: Layton’s in love with the local mechanic, Amelia, and enters a conflict with his rival, Brad, who owns one of the local restaurants.

Iris Arc. 

Antagonist: Friendly Rival and Bouncer Jonas Mickus.

Synopsis: To impress Iris, Layton seeks to gain access to a prestige club guarded by Jonas.

Mercedes Arc (Final arc). 

Antagonist: To be Decided (All of the former/Garret Jenkins/Layton himself).

Synopsis: Layton has to deal with all of the consequences of his mischief from previous arcs with the help of his friend Mercedes.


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
