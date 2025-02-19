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

### Characters

* Layton Dupond
* Real world nationality equivalent: Belgian, French
* Occupation: ex-accountant, unemployed
* Natural hair color: light brown (considers dying his hair white to resemble his favorite anime character)
* Eye color: green with a hint of red (full red when enraged)
* Inspirations: Gideon Graves (Scott Pilgrim), Kazuma Kiryu (Yakuza/Like A Dragon), Sanji (One Piece), Akihiko (Persona 3)
* Description: Cares much about appearances when in front of women, when they're not around – still cares, to an extent, but significantly less. Easygoing, charming guy – wants to be, that is. Desperate to find a girlfriend after a past break up from his university days that he doesn't want to talk about. Can be cold and uncaring with people that don't interest him much. Not exceedingly intelligent, however, can be surprisingly resourceful when it comes to moment-moment decisions.
In terms of clothing, he wants to always look classy and stylish while, at the same time wearing something practical and cheap enough to wear into a street fight.
A natural sycophant and trickster – prefers to keep his thoughts to himself and pamper with what they would either love or hate to hear. Tends to get overly excited in fights and occasionally can open up to a worthy opponent before knocking them unconscious. Has a no-hitting-women policy he won’t break unless absolutely forced to.
Hates cooking – does it only when in an already bad mood. Likes spicy food. Trains in martial arts but has no formal training and doesn’t hit the gym. Isn’t a weeb but watches shonen anime on occasion (in this world, anime and manga are the equivalent of historic chronicles)

***

Garret Jenkins
 
Real world nationality equivalent: Scottish
Age: 55
Occupation: hobo, CEO of “Wealth-Industries” (part-time)
Natural hair color: Gray
Eye Color: Orange
Favorite philosopher: Diogenes
Inspirations: Bacchus (Yakuza 0), Grius (Metaphor: ReFantazio), Ron Perlman
  
A prime example of a success story in the world of hobos with immense experience in various activities (often violent and/or illegal) that had often required him to deal with logistics. Always willing to help Layton. Serves as a mentor and a guide to the protagonist.
Surprisingly buff for a homeless, has a couple of small scars – reminders of past adventures. An insanely rich person who prefers the hobo’s way of life. Once sought to become “the strongest creature on the planet”. Learned to survive in almost every environment as a part of his training. Refuses to believe in any form of conventional wisdom due to his contempt for the concept of civilization.
Despite being a hobo, Jenkins prefers to keep his clothes and himself clean by using ponds and discarded laundry machines. Shaves once in 3-4 months.

***

Gregorius Stone
Real world nationality equivalent: Russian
Age: 49
Occupation: Layton’s ex-boss
Natural hair color: bald
Eye Color: yellow
Inspirations: Mundus (DmC reboot), Masayoshi Shido (Persona 5), Senator Armstrong (Metal Gear Rising)

A cruel and amoral businessman with the heart of a savage. Hails from a long line of Mafia members. Decided to gain power within the law system, not outside. Each person’s head is but a stepping stone to him. Serves as thematic antithesis to Garret Jenkins (Jenkins used his fighting spirit and martial prowess to liberate himself from the shackles of society, while Stone uses them to subjugate others). He is an example of what Layton could’ve become if he didn’t quit his job.
Extremely muscular, hides it well with his usual business suit.


***

* Veronika Chambers
* Real world nationality equivalent: British
* Age: 28
* Occupation: Hair Stylist
* Natural hair color: black
* Eye Color: green
* Inspirations: Katherine (Catherine), Bayonetta, Eva Green
* Description: Veronica is a strict, but also kind and romantic person. She has a keen sense of responsibility and expects Layton to take notes from her. She was suspicious of him at first but has warmed up to Layton due to his passionate attitude and “amusing” character. Always acts reserved, expressing her emotions with subtle hints and expressions. Gets annoyed when anyone feigns ignorance while talking to her. Prefers black clothing. She has a cunning and cruel side to her, which she doesn’t show unless in the moments of a severe crisis.

***

* Amelia Johnson
* Real world nationality equivalent: Australian
* Age: 28
* Occupation: Mechanic
* Natural hair color and length: Auburn, shoulder length
* Eye color: Grey
* Build: Athletic-slim
* Height: 166 cm
* Clothing: Jeans, T-shirts,
* Inspirations: Cindy (Final Fantasy XV), Chloe Frazer (Uncharted 2), Rubi (Wet)
* Description: An easy-going and cheerful mechanic with simple tastes and a light attitude towards everything except her work. Goes out with Layton more out of curiosity than anything else.
Trains in martial arts as a hobby and as means blow off steam. Becomes an unstoppable fighting machine when agitated.

 
***

* Mercedes Laurent
* Real world nationality equivalent: French
* Age: 39
* Occupation: Chef
* Natural hair color and length: Cold light brown (look at inspirations), long
* Eye color: Pale blue
* Build: Thicc (you know what I mean; :)
* Height: 175cm
* Clothing: Long skirt and white shirt
* Inspirations: Mercedes (Fire Emblem: Three Houses), Lisa (Genshin Impact), Chihaya (Persona 5)
* Description: Layton's longtime friend and somewhat of an aunt figure to him. Often seems annoyed by his romantic escapades but know that’s just how he is. By default, she’s just a support NPC but can be romanced via the SECRET ROUTE. She is the only one of Layton girlfriends who is aware of his other relationships.

 
***

* Brad Kim
* Real world nationality equivalent: American
* Age: 27
* Occupation: Restaurant owner
* Natural hair color and length: Blonde, shoulder length
* Eye color: Yellow
* Build: Average
* Height: 172cm
* Clothing: Fancy, expensive business suit
* Inspirations: Akira Nishikiyama (Yakuza Kiwami), Goro Akechi (Persona 5), Patrick Bateman (American Psycho)
* Description: A successful and arrogant person who just happens to be Layton's childhood rival. Always smug and willing to sabotage Layton's dates to further assert his dominance. Is a little psychotic and gets obsessed with beating Layton.

 
***

* Iris Ariti
* Real world nationality equivalent: Greek
* Age: 26
* Occupation: Comic book artist
* Natural hair color and length: Blonde, short
* Eye color: Green
* Build: Slim
* Height: 157cm
* Clothing: tracksuits, T-shirts
* Inspirations: Chie (Persona 4), Josephine (Dragon Age: Inquisition), Alyx Vance (Half-Life)
* Description: A passionate artist who likes early 2000s comic books and cartoons. Has a strong opinion on almost everything. Views Layton firstly as a friend and can be oblivious to his advances.

***

 
* Jonas Mickus
* Real world nationality equivalent: Lithuanian
* Age: 32
* Occupation: Bouncer
* Natural hair color and length: Black, short
* Eye color:
* Build: Heavy muscular
* Height: 190+cm
* Clothing: Black and White formal suit
* Inspirations: Jackie (Cyberpunk 2077), Niko Bellic (GTA 4), Charlie Cutter (Uncharted 3)
* Description: A bulky, straight-to-the-point kind of a person who gets easily irritated by unwanted guests at whatever public event he's been assigned to. Has quite strained, but still somewhat of a friendly relationship with Layton. Although he doesn't enjoy Layton's company, he still can be persuaded into given the right reason. Thematic contrast to Brad, being a friendly kind of rival instead of a bitter one.

***
* Yurena Blanco
* Real world nationality equivalent: Spanish
* Age: 28
* Occupation: Scammer, femme fatale
* Natural hair color and length: Blonde, long
* Eye color: Red
* Build: Lean and athletic
* Height: 174 cm
* Clothing: Mirrors Layton’s style
* Inspirations: Sylvia (No More Heroes), Trish (Devil May Cry), Yang (RWBY)
* Description: She’s the twisted reflection of Layton and his kindred spirit. Yurena sees the world of relationships as an arena for her to prove herself. She charms Layton to rob him blind and outsmart him and his own game. She’s not a bad person, per se, but a deeply problematic one with questionable views on morality. She initially plays Layton, seeing him as “too predictable to fall over”, but can genuinely warm up to him throughout the story.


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
