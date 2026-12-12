
# THIS DOC IS VERY ROUGH AND INCOMPLETE; MORE TO COME

# What is Brogue, what is Brogue-like?

Brogue -- "Brian's Rogue" -- is a roguelike game written by Brian Walker (aka Pender), released in 2009.

Brogue CE (Community Edition) began in 2019 as a long-term stable fork offering bug-fixes, game balance, and Quality of Life improvements.

This document is an articulation of Brogue's design choices, culled from primary sources, in an attempt to provide guidance on what makes something "Brogue-like".


---------------------------------------------
---------------------------------------------
TODO: Verify that the quotes are Brian speaking, since they are pulled from transcripts without speaker names

References

* [PG&G] 2016 - Roguelike Celebration - Proc gen & gameplay - Brian Walker (https://www.youtube.com/watch?v=lfb6uehmrWo)
* [EGG] Eggplant : Exploring Brogue with Brian Walker
* [RR] Roguelike Radio

---------------------------------------------
---------------------------------------------


---

## I. Character and progression

### Items are the character

    "There's no line of code that refers to a fire mage or distinguishes a fire mage from a berserker."
    -- Brian (PG&G)

No classes, skill trees, or skill points.  Reusable items are the character's abilities (eg. weapons, staves, rings).  Scrolls of enchantment level them up.

    "When I played diablo 2 decades ago I just looked up the best build for the sorceress and 
      then I just built it and all of that other content was wasted"
    -- Brian (PG&G)

Usually one class ends up stronger, and even when balanced there is usually one dominant build per class.  Item-based advancement dodges this because only a subset of items may spawn each run.  The player is forced to improvise a build using what the dungeon offers.

### Advancement decoupled from combat

Experience points and leveling were removed so progression rewards exploration and planning, not killing. This favors builds built around avoiding or incapacitating monsters, and makes cleverness the expression of skill.

    Brogue "really rewards trickery, resourcefulness, scheming, and being a scoundrel"
    -- Brian (PG&G)

    Unlike being strong, "being devious is something that you can express by poking at a keyboard"
    -- Brian (PG&G)

    Enchantment scrolls and potions of strength are "essentially a way of having you level up by exploring"
    -- Brian (RR)

    "There was no real point to experience points and leveling up if you already have enchantment scrolls"
    -- Brian (EGG)

**Progression is a gamble on the future**: knowing which half-built thing is worth investing in is what differentiates experienced players. Yet no build is complete, and no build is safe.  Spending every scroll in the game on a maxed out staff of lightning can take down anything in the dungeon but leaves you helpless to reflective monsters.

### Strength: the single stat

Strength is Brogue's only statistic.  It works as an "elastic constraint" for wielding more powerful weapons and armor.  Metered through potions of strength distributed over the depths of the dungeon, it lets item generation stay uniform with respect to depth.  You might find the most powerful weapon on depth 1 but simply cannot wield it yet.

Enchantment scrolls offer an alternative way to lower the strength requirement, at the cost of investing some of the limited supply of enchantments.

### Power balanced by situationality, not numbers

Rather than dial powerful abilities down, Brogue turns them up and balances them with how narrow their circumstances are. Spiderwebs make every attack auto-hit; a weapon of slaying kills its target type in one blow; armor of respiration makes you immune to all gasses. Each is overwhelming -- but only where and when the situation allows. The result is many overlapping axes of difficulty, so every run has real strengths and real weaknesses, and no run feels like "a soup of spreadsheet randomness."

    "make things as overpowered as you can ... but make sure you can't bring that overwhelming power
      to bear in all the places in the level, or in all the circumstances."
    -- Brian [EGG]

    "in game design, you hear people talk about double it or half it ... but 10 or 0 is way more simple"
    -- Brian [EGG]

Brogue avoids buffing a build by tweaking stats.

    "The goal there was to make the weapons more tactically interesting."
    -- Brian [RR]

    "Melee builds have a very monotonous feel, adding weapons that interact with the environment
      makes them more interesting to play"
    -- Brian [RR]

    "A player wielding an axe might discover that standing in a doorway permits him to attack
      the 3 enemies on the other side, whereas only the one directly in front of him can return fire"
    -- Brian [RR]

    "It encourages players to use more of the level geography"
    -- Brian [RR]

The same rule governs monsters, adjust tactics not stats.

    "the staff of conjuration creates this cloud of blades and immobilizes the monster 
      but that was too powerful so I added the ability to attack everything that's adjacent 
      to a couple of monsters that I felt should be the weak point of that build"
    -- Brian [EGG]

---

## II. Space and generation

### Terrain is the real gameplay

    "Terrain is just fundamentally more interesting than monsters"
    -- Brian [PG&G]

    "A path through the space tells a story"
    -- Brian [PG&G]

The grid is a design choice, not a constraint. There are usually many distinct equal-cost paths between two points; but soft constraints (gas, light, terrain effects, tactical advantage) makes path selection a real decision.

Terrain is self-explanatory - dry grass burns, water puts out fire.  Terrain types interact with each other and with items in combinatorial ways -- fire spreads, bridges collapse, gas diffuses.

    "Terrain is a lot easier to make plans around and the plans are more satisfying"
    Terrain "lets the player concoct more convoluted plans, more MacGyver moments if you will"
    It's "a really satisfying kind of emergent narrative"
    -- Brian [PG&G]

    "At some point I added bridges and then the obvious question is maybe bridges should 
      be able to burn, and once a bridge tile burns you can have that propagate so the whole 
      bridge collapses and leaves chasm tiles behind it, and any creature that's on a chasm 
      tile immediately falls to the next level. You can lure a bunch of monsters onto a bridge 
      and then use a fire staff to burn the bridge out from under them and drop them all down"
    -- Brian [PG&G]

    "The strongest part of a roguelike is generally going to be the geography of the level"
    -- Brian [RR]

    "Channel as many elements of character progression into that physical level design as possible"
    -- Brian [RR]

### Zones of influence -- the chess principle

    "Combinatorially overlapping zones with qualitatively different advantages and disadvantages"
    -- Brian [PG&G]

Chess pieces have no stats, no inventory, no progression: just overlapping shapes of control and jeopardy, yet produce inexhaustible depth.  Brogue applies the same principle: populate the space with zones that grant advantages and impose penalties, overlap them so every permutation appears.


------------
------------

TBD

------------
------------


## III. Information and interface

### Radical transparency, spoiler resistance

### Unidentified items are fun, not fatal

### A streamlined, mouse-first interface

### Color and light as atmosphere

---

## IV. Challenge and meaning

### Punishing difficulty, short and meaningful runs

### Urgency and the economy of wild cards

### Meritocratic, story-generating play

### Distinct monsters and tactical variety

### Allies and emergent relationships

### Permadeath, seeds, and the community

### Knowledge is not progression

### The dungeon as honest opponent

### Emergence over authorship

### Monsters that think in desires, not scripts

### The game waits for you


