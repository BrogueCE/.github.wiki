
THIS DOCUMENT IS STILL BEING DRAFTED - IT HAS NOT BEEN APPROVED BY THE MAINTAINERS
====


# Brogue CE Feature Guide
   Dec, 2026 - FIRST DRAFT

## WHAT IS THIS?

If you are interested in designing new gameplay features for Brogue CE, you are strongly advised to learn about the Brogue engine, its systems, and what kinds of features are "easy" or "hard" to incorporate into the existing game.  This document will attempt to provide an overview to quick-start the learning process.

## SYSTEMS

In game engines a "system" is a cohesive set of code and data which implements some portion of the game rules.  Some systems in Brogue are highly visible (such as the VOLUMETRIC GAS system) while others are just as important but mostly invisible (such as equations for attack and defense, or power tables for staff charges).

When considering ideas for gameplay features, designers should lean on existing systems rather than changing or creating new ones.

More advanced features can be reached by cleverly combining the mechanisms of multiple existing systems, or adding a new interaction point between them.  For example, combining spreading terrain with a status effect could provide a unique boss attack (like an earthquake attack that stuns creatures who are caught in the spreading wave).

## DESIGN RECOMMENDATIONS

While nothing is a hard rule, here are some (very) strong recommendations:
- Don't add new commands, menus, or UI elements
- Don't force the player to use a specific kind of input (eg. keyboard)
- Don't add classes, attributes, xp, skill points, gods, or character dialog (see "Brogue and Brogue-likeness")
- Don't interrupt the flow of exploration (no modal "mini-games")
- Don't require spoiler knowledge to pass a challenge
  - If the answer can be Googled, it's not a good addition to the game
- Don't require the player to read the manual
  - All features must be discoverable via normal play and documented in-game
- Death should be the obvious outcome of the player's (bad) choices


# BROGUE SYSTEM OVERVIEW

## DUNGEON GENERATION

There are other articles about how Brogue generates its dungeons [REFERENCES], so this will just cover what is needed as it relates to interactions with the other systems.

- Each cell in the dungeon is a stack of 4 terrain layers (dungeon, liquid, surface, gas)
- Each layer has a terrain type (dry grass, brimstone, deep water, floor)
- Loops are (almost) guaranteed to exist, giving players more than one path through the space
- Lakes are (almost) guaranteed to exist, opening up the dungeon for visibility and non-walking traversal
- Chokepoints are tracked (think of these as doors which block off dead-end sections of the dungeon)

These concepts are most important to MACHINES.

* [code] enum dungeonLayers, Rogue.h
* [code] enum tileType, Rogue.h

## TERRAIN PROMOTION

Brogue encodes many location-dependent, time-varying effects as "terrain promotion".  This means that due to time passing or other triggers, one layer of terrain is replaced with something different.

A common example of this is fire.  Dry grass has a chance to catch fire each turn it is exposed.  Once on fire, the flame has a chance to extinguish each turn.  Once extinguished the fire becomes glowing embers, which have a chance to cool off.  Cooled embers become ash.

There are a few events which cause tile promotion:
- Time
- Special conditions (key, creature, player actions, machine activation)
- Searching (including auto-search while walking)
- Exposed to fire

Tiles can only promote to three different types, one for time or special conditions, one for ignition, and one for searching.

This means that terrain which could change over time cannot also change to something different because you have a key, since those triggers both use the same "promotion slot".

## TERRAIN / TILES

Terrain is one of the basic units of gameplay content.  Terrain occupies one layer of a dungeon tile, can be viewed on the map (glyph, fore/back color, and optional twinkle effect), and acts as the conductor of interactions between other systems (promotion, ignition, gas, movement, ..).

Some attributes of terrain include:
- Probability to catch fire each turn exposed
- Probability to become a different terrain each turn (think brimstone igniting or floor collapsing), this is called PROMOTION
- Has both a name and a description

Terrain also has MANY flags:
- Does this terrain obstruct passibility, vision, gas, items, ..
- Does it cause creatures to fall, insta-death, poison, catch fire, entangle, ..
- Does it apply any of the gas effects (caustic, nausea, paralysis, confusion, ..)
- Is it an undiscovered secret tile (trap, lever, ..)
- Does it transform to a new tile if there is a (key, creature, electricity, ..) aka PROMOTION

(there's many more!)

* [code] enum tileType, Rogue.h
* [code] struct floorTileType, Rogue.h
* [code] enum terrainFlagCatalog, Rogue.h
* [code] enum terrainMechanicalFlagCatalog, Rogue.h
* [code] tileCatalog, Globals.c

## VOLUMETRIC GAS

One of the tile layers is GAS.  The terrain type of gas is almost blank, just tracking the color, ignition probability, and type of gas effect to apply.

Gas deviates from the tile promotion system and is instead handled as a separate system.  Gas "volume" is stored in the gas layer of the tile, and averaged over the neighbor cells (twice) each turn.  This causes gas to spread quickly from high-density to low-density areas but then slow down as the gas volume equilibrates.

Gas dissipates at varying rates until it is exhausted.  Gasses do not mix, and there are various unexpected interactions which can occur due to this engine limitation.

## DUNGEON FEATURES

Dungeon features are Brogue's name for terrain spawning engines, they are commonly abbreviated DF.  They are also one of the more complicated systems.

Dungeon features have several sets of attributes:
- Terrain type and layer to spawn
- Spawn probability, spread probability, and spread restrictions
- Optional dungeon feature to spawn afterward
- Flags for certain game effects (pushing monsters, activating dormant monsters, clear other terrain layers)

Dungeon features also have visible animations and descriptions to highlight their spawning.  This is what drives animations like bolt paths when zapping wands, or messages like "the floor is collapsing" and "the cage lowers over the altar".

Dungeon features are spawned in three phases; creating a spawn map, applying the terrain, and subsequent spawning.

Think of the SPAWN MAP phase like pouring paint onto the ground:
- Spawn probability is the "volume" of paint to pour out
- Spread probability is how "runny" the paint is; does it spread easily to the nearby tiles?
- Spread restrictions limit which terrain types the DF can spread to
- It is possible for the dungeon feature to spill back over the same set of tiles repeatedly from different directions
  - This means the start probability needs to be higher than you might expect if you want the feature to spread further, and makes the start-vs-spill probability difficult to balance.
- Spawning can "fail" if the set of flags, spawn-and-spill probabilities, and restrictions are not met.  In this case, nothing happens (spawn is aborted).

If the spawn map is successful, the terrain application phase occurs:
- Each tile in the spawn map has the appropriate layer replaced by the terrain.
- Flags are also applied immediately whenever a tile is modified (like pushing creatures or clearing other layers)
- This phase also applies "instant" effects to creatures on modified tiles; water puts out fire, lava kills, creatures fall into chasms, ..
  - Instant effects differ from environment effects, such as damage caused by being on fire, or remaining in the area of a poison gas cloud.

Finally, if there are subsequent dungeon features specified, those get spawned recursively using the same process.  Two options exist, either spawn only once at the target location, or spawn once for each location in the spawn map.
- Spawn broken glass at the location of the dewar after spawning the gas cloud
- Spawn a flash of light at the location of a secret door after replacing the wall with a door tile
- Spawn dense foliage at the center of a patch of grass

Some simple dungeon feature examples:
- Net trap spawns a net when stepped on
- Staff of obstruction spawns ephemeral crystal walls
- Thrown potion bursts into a fire bomb

[code] struct dungeonFeature, Rogue.h
[code] spawnDungeonFeature(), Architect.c
[code] spawnMapDF, Architect.c
[code] fillSpawnMap, Architect.c

## STATUS EFFECTS

Status effects apply to individual creatures, don't stack, have a current and maximum (integer) value, and can be displayed under the monster's health bar in the side-panel.  Common examples of status effects are Paralysis and Invisibility.

Status effects typically interact with the turn counter, ticking down the current value each turn, terminating when the value reaches 0.  Staff/charm of protection is an example where a status counter is affected by another interaction (eg. damage).

Many status effects interact with Negation or Potions of Life, cancelling them (such as weakness, haste, or poison).

Because status effects don't stack, the stacking behavior of poison and weakness requires an additional value to be stored in the creature.

Examples of status effects:
- Health
- Nutrition
- Paralysis
- Invisibility
- Poison
- Hallucination

## BOLTS

Bolts are the system that drive staffs, wands, throwing, spell casting, spiderwebs, whips, and spears.

Bolts have a maximum distance and can be reflected any number of times up to that distance.  Bolts are cast, reflect, and detonate instantly.  No other action or turn will occur until the bolt is resolved.

Bolts only detonate when they terminate (spawning a dungeon feature), but may also spawn a dungeon feature along the path of the bolt.  Spiderwebs are a good example of this, the trail of the web is the path DF, the splat of web at the target is the detonation DF.

Bolts can pass through some terrain, detonate just before or exactly on the target location, may detonate early on invisible targets, or fizzle if the maximum distance is reached without detonating.

Bolts target a PATH passing through a LOCATION, they DO NOT target a creature or item. This is important because the Brogue UI appears to allow targeting creatures, but is actually just targeting the creature's location.  For example, a player that believes they are targeting a creature will be disappointed when the bolt passes right through the creature because it is submerged.

These features combine to create the bolts you see in Brogue:
- Whips have a maximum distance of 5 tiles, striking the first creature along the path
- Spears pierce any number of enemies, up to 2 tiles deep
- Throwing potions detonates at the target location unless something blocks the path, in which case it detonates just before the obstacle
- Lightning passes through any number of creatures and reflects off some terrain
- Tunneling has infinite distance, but consumes one unit of power each time it dissolves a barrier

## TRIGGERS

In Brogue there are many events which can trigger terrain promotion, including any item or creature and some actions.  Actions include picking up an item, the player entering a tile, or a spark of lightning.

This allows for a wide variety of effects to occur:
- Closed doors promote to open doors when a creature enters the tile
- Locked doors promote to unlocked doors when the player enters, if holding the key
- Cages drop over the other items when an one is taken off its altar
- Stepping on glyphs activate distant mechanisms

Whether the trigger and effect are "one-way" is determined by:
- Does the promoted tile have a path back to its previous state?  (doors opening and closing vs. floor collapsing)
- Does the promotion require an item tied to the location, and consumes it for promotion? (cages over altars lift when the item is returned vs. iron doors consume a key to enter)

This mechanism is very flexible!

### TRIGGERS - KEYS

Keys are any item whose presence (or absence) is tied to a specific (set of) locations.  Brogue uses this mechanism for locked doors and item libraries.  Currently there is no mechanism to give more than one location to a key, but all the code for multi-location keys is working.

*** This is a good mechanism to look at for adding new puzzles, it is very flexible and mostly unused ***

### TRIGGERS - WIRED

Terrain generated for a machine is marked by the machine id, regardless of its location on the level.  Terrain can optionally have WIRED and CIRCUIT-BREAKER flags which make up another kind of trigger.

It works like this:
- Tiles have multiple layers of terrain
- Each terrain has separate triggers for promotion
- If one layer promotes, and the tile is part of a machine, the other layers are checked to see if any of them are WIRED
- If there are any WIRED layers, and no other tile for that machine has a CIRCUIT-BREAKER, then the terrain is promoted

*** This is a good mechanism to look at for adding new puzzles, it is very flexible and mostly unused ***

### EXAMPLE:

Brogue uses this for the lightning crystal puzzle:
- Dark orbs; promote when hit with a spark, marked as wired, marked as circuit-breaker
- Lit orbs; not marked
- Goal tiles; marked as wired

Initially, all orbs are dark and the goal is inaccessible.  When a spark hits a dark orb, that orb is promoted to a lit orb.  In the process, all the other wired tiles are checked - if any other dark orbs remain, their circuit-breaker flag terminates the promotion event.  When the last dark orb promotes to a lit orb, there are no remaining circuit-breakers and the goal tiles are promoted.

## MONSTER LIFECYCLE EFFECTS

Monsters have several effects which are tied to events affecting them:
- Dungeon feature spawns occasionally (unicorn poop, zombie gas)
- Dungeon feature spawns when damaged (spawn blood)
- Dungeon feature spawns when killed (explosions, gas)
- Carried monster is dropped if killed
- Carried item is dropped if killed, or if exposed to deep water

Here's how these mechanism are used by Brogue's monsters:
- Bloat: spawn a gas effect when killed
- Phantom: spawns ectoplasm occasionally to alert you to their presence
- Golem: spawns rubble when attacked (rubble is "golem blood", like you're chipping away pieces of the golem as you fight it)
- Phoenix: carries an egg, when killed the egg drops, the egg "summons" a new phoenix, the new phoenix picks up the egg again
- Vampire: summons a pack of vampire bats, one of the bats picks up the vampire, when that bat is killed the vampire reappears
- Zombie: always generates some rot gas, generates more when attacked (rot gas is "zombie blood"), generates a large puff when killed
- Sentinel-with-key: sentinel holds a key, trigger a flood trap to wash the key out of its grasp

## MACHINES

Ok.. now we can start the process of discussing machines, Brogue's most complex and unique system!

Machines are blueprints for spaces in the dungeon, described in ambiguous terms so they can be "fit into" any space that works.

There are several major classes of machines:
- Flavor machines; a more advanced version of dungeon features
- Room machines; they require an area which can be sealed off from the rest of the dungeon
- Vestibules; they guard the entrance to a room
- Area machines; anything else

Machines have a set of requirements that must be met before they will spawn:
- What depths does this machine spawn?
- How much space does this machine need?
- Does this machine require an item adopted from another machine?
- Should it be allowed to block passage through the level?
- Is this a metered reward room?
(and more..)

Once a blueprint's requirements are met, the set of tiles available to the machine are collected, and an appropriate "origin" tile is selected.  For a room machine, the origin is always the entry door.

First the chosen set of tiles is adjusted:
- The area may be purged of terrain, entirely regenerated (goblin warrens), enlarged, etc.
- The area may be surrounded with solid walls, or marked impregnable so the player must solve a puzzle to enter

Next, the list of machine features is stepped through one at a time, in order.  This process is complex, so let's go through some common use-cases, then we can discuss the actual mechanisms.

Early features: architectural components

Useful for building the big pieces; a path through a room of pit traps, an altar surrounded by statues, a scattering of glyphs near a door.

Pick a set of tiles for this feature to spawn in:
- Any tile in the room?
- ..or maybe near the door?
- ..or maybe far from the door?
- ..or maybe directly visible from the door?
- ..or maybe anywhere on the level?
- ..or maybe the walls of the room instead of the floor?

From that set of tiles, spawn the feature then reserve some space around it to avoid bunching things up too close.  Repeat this step as many times as required for the feature (a set number, a random range, ALL tiles in the chosen set, or just keep going until the feature can't be built any more).

Here are some examples of how these fit together:

- Altar surrounded by statues
  - Feature 1: altar, at origin, with 1 tile of space around it reserved
  - Feature 2: 4-8 statues, near the origin (the altar), each with 1 tile of space around it

- Path through pit traps to an altar
  - Feature 1: altar, at origin, 1 tile reserved around it
  - Feature 2: pit trap, everywhere, until we can't make any more of them, and a flag that says the feature must not block the level

Middle features: alternative solutions

After setting up the architecture, many machines have a "puzzle" that needs to be solved and guarantees the player a "solution" to use (usually an item or terrain feature).

These features are marked with a flag as ALTERNATIVES.  Only one of them will be selected.

Later features: window dressing

Now that the major components are in place, add some spice and interest to give the machine a story.  Spawn some luminescent fungus, ornate carpet, statues in the walls, or some hay and dung.

Machine features in detail

Ok.. let's review what a machine feature is.

Machine features can be (all optional):
- Min/max range count to spawn
- Reserved space around each spawn
- Dungeon feature (DF)
- Terrain type and layer
- Monster ID
- Horde (monster pack)
- Item category, kind, and flags
- More flags to tweak the above

A feature is constructed in the following order:
- Pick one tile from the remaining set
- Spawn the dungeon feature, if any
- Place the terrain type in the layer, if any
- Remove surrounding tiles from the remaining set, if requested
- Generate an item, or adopt the item offered, if requested
  - Place the item, unless it will be given to a monster or offered for adoption
- Recursively generate a machine, if a vestibule or item-adoption is needed
- Create the horde (monster pack), if any
- Create the monster, if any
- Connect all the monsters just created into a pack
- Give the item to the leader, if requested

There are so many possible interactions here, it's basically impossible to cover them all.  Here's a few things to consider:
- If a horde and a monster are both specified, the horde's normal leader is killed off and replaced by the monster
- Monsters can be spawned in with a specific state; sleeping, fleeing, dormant, or normal
- The set of available tiles dwindles as features are built, so later features are restricted to what is left from earlier features
- Placement restrictions can be unintuitive; it is based on distance to the origin tile, not distance to the previously placed feature(s)
- Everything happens at dungeon generation time, so a dungeon feature's spawn effects won't activate (the player isn't there to "see" them)
- If a dungeon feature and a terrain are specified, the terrain "overwrites" anything the dungeon feature spawns without any checks.  For example, the throwing tutorial spawns a "hole" as a dungeon feature then overwrites the center tile with a trigger plate.
- A single feature can do a lot -- a monkey stealing a key off an altar surrounded by statues is only 2 machine features!

* [code] enum machineFeatureFlags, Rogue.h
* [code] struct machineFeature, Rogue.h
* [code] enum blueprintFlags, Rogue.h
* [code] struct blueprint, Rogue.h


# EXAMPLES

Explain some existing gameplay mechanics:
- Item libraries (item as key, cages, etc)
- Poison gas key trap (example of alternative solutions)

Ideas of new features using existing systems to help designers:
- PUZZLE: collapsing floor potion room
- PUZZLE: a pit bloat holding a potion of life
- PUZZLE: an explosive monster holding a scroll of enchantment
- PUZZLE: wisp released into a room full of dry grass with a scroll of enchantment
- PUZZLE: invisible bridge over a chasm, fight creature nearby so blood makes it visible, or look for subtle 'twinkle' effect
- PUZZLE: arena fight; portcullis closes, boss monster appears, portcullis opens when it is dead
- PUZZLE: multiple levers; use telepathy to see monsters in walls to pick the right lever
- PUZZLE: multiple levers; pull them in the correct order (wrong order triggers traps)
- PUZZLE: force field blocks path; actually an invisible monster with weapon immunity
- PUZZLE: item hidden in granite; detect magic to see it, shattering/tunneling to reach it
- REWARD ROOM: item library, but the unchosen altars promote to lava, destroying the items
- REWARD ROOM: item exchange; item in cage next to altar, place any item on altar, it gets destroyed and the cage opens
- REWARD ROOM: multi exchange; item exchange, but sequence of altars/cages (only one available at a time)
- REWARD ROOM: panic room; key + locked door, but key is not consumed and door remains locked after passing through
- MONSTER: Monster that emits negation or shattering blast when it dies (good candidate for puzzle component)
- MONSTER: Monster spawns grass/foliage as it wanders around, which withers and dies shortly after
- MONSTER: Monster spawns darkness cloud when attacked
- MONSTER: Monster immune to fire, spawns explosive gas as it wanders, ignites when attacked
- MONSTER: Nesting dolls; monster-holding-monster-holding-monster each kill drops the next one
- EFFECT: Foliage that is constantly evolving; grows, blooms, withers, grows differently, etc..
- EFFECT: Earthquake; terrain wave pushes creatures and stuns them
- EFFECT: cave-in; rocks fall causing damage and blocking movement; bumping rocks promotes them (after several rounds) to passable rubble
- EFFECT: floating islands; deep water or lava promotes to floor for some time, then back (similar to brimstone) (eg. lava > floor > floor > floor > floor > obsidian > obsidian > lava)
- EFFECT: ephemeral walls; granite promotes to rubble for some time, then back (similar to brimstone)
- EFFECT: movable terrain; terrain obstructs movement but promotes on bumping, DF spawns the terrain again but only to where it hasn't already been placed, use in a maze as a puzzle component (pick the right path to push the terrain to reach the goal)
- EFFECT: "Traps unfolding over time and space" (Roguelike Celebration)
  - DF spawns "ephemeral" creatures which decay over time to create new DFs
  - Player should interrupt the process before it becomes a hazard


# APPENDIX

Yet more Brogue systems to discuss.

ANIMATIONS / COLOR EFFECTS
- Twinkle (terrain)
- Flare (bolts)
- Glow (lights)
- Flash (wave)

ALLIES
- Empowerment
- Feeding/Learning

MONSTERS
MONSTER SPAWNING
MONSTER AI
PACKS / LEADERS
MONSTER ABILITIES / BEHAVIORS
SCENT

PLAYER
LIGHT / DISCOVERY
STEALTH
HEALTH
FOOD / STARVATION

COMBAT
ATTACK / DEFENSE
WEAPONS
ARMOR

ITEMS
METERED ITEM GENERATION
ITEM HOPPER
RUNICS / CURSES
ITEM IDENTIFICATION "mini-game"
- Detect magic
INVENTORY
- Limited space "mini-game"
- Stacking
- Calling
EQUIPPING
- Weapon, Armor, 2x Ring
- Can't be stolen, nor lost to deep water

WINNING
ASCENSION / AMULET / WARDEN
MASTERY
LUMENSTONE "mini-game"
FEATS
