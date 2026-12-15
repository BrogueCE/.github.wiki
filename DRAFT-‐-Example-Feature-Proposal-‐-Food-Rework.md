# Food rework proposal

## BRIEF:

Adjust spawn rate and nutrition content of food to improve game flow.


## CURRENT BEHAVIOR:

Players in Brogue are required to eat food regularly to avoid health loss due to starvation.  Brogue provides food items at semi-regular intervals during dungeon exploration to ensure the player has food as they progress.

Players are required to spend an action to eat food.  Players are alerted to nutrition levels, warning them of low nutrition levels or lack of food.

Players that run out of food begin to take damage, eventually killing them.


### REASON FOR CURRENT BEHAVIOR:

Food limits the total number of turns available in a run to force players to engage with the game at a consistent rate game-to-game, regardless of what situation is encountered in any one game.

This means that waiting to heal between battles isn't "free".  Those turns are being spent on healing instead of exploration.  Encounters with monsters have a "turn cost", not just a health cost.

Players with more total turns (eg. health charm to counteract starvation) could use that time to farm the monster spawns for items before delving deeper (grinding).  Brogue CE v1.16 added an anti-grind feature which ramps up starvation damage so high-level healing items won't keep you alive indefinitely.


### ISSUES WITH CURRENT BEHAVIOR:

The act of eating food has essentially no gameplay benefit, offers no interesting decisions, and provides no buff after eating.

It is essentially a once per 1800-turn tax.

However, missing the food that is generated is usually fatal.  A ration provides nutrition for 1800 turns, roughly enough to explore 3-4 depths.  

Food can hide in a single unexplored tile making it easy to miss.  By the time you KNOW you missed food, it is likely too late to go back to look for it.  Instead, the player must quickly shift strategies to uncover the maximum amount of unexplored region in the minimum number of turns hoping to spot food.


## ALTERNATIVE BEHAVIORS:

The original game Rogue also required food and the player died instantly when the food ran out (starvation = instant death).  This ensured players could not escape the food clock and avoided the healing-through-starvation bypass, but provided no leeway to explore for food while starving.

One potential quality-of-life improvement is to notify the player when they leave a depth if food that was discovered on that depth was forgotten.  In some cases, the player may have seen the food but forgot to collect it or was forced to escape a situation and did not circle back to recover the food afterward.  A reminder when changing depths would prevent some games from ending in starvation unnecessarially.

Another option considered was to link healing to food more directly.  For example, healing 1 HP would consume 1 unit of nutrition.  All forms of healing would be affected (magical or natural).  Starvation would no longer cause damage, but healing would stop working.

Another idea might be to tie more interesting decisions to the food consumption process:
- Increasing negative effects due to low nutrition, such as reducing strength or causing confusion.
- Positive effects for a short time after eating, such as added strength, regeneration, or poison resistance.


## RECOMMENDATION:

TLDR:  More but smaller food.  Stackable.  Auto-consumed.

More but smaller food:
- Make food 3x more frequent, but 1/3 as nutritous
- Approximately 1 food per level, 600 turns of nutrition each

Stackable
- Since you will now have a lot more food to carry, make each kind stackable

Auto-consumed
- Remove the "turn tax" required to eat food
- Eat "for free" whenever food could be consumed to keep nutrition at max

Notifications
- Immediately notify when no food is avaialable to auto-consume
- Keep the other notification schedules as-is

The recommended approach corrects the issues with the current behavior:
- With more food, it is easier to find, arrives more frequently, and missing one is unlikely to be fatal
- Auto-consumption eliminates an action which provided no interesting decision factors, allowing the player to remain focused on exploration
- It is does not affect game balance, adding about 10 free turns to an ascension-length run

### WHY NOT: Rogue instant-death on starvation?
- Goes against existing behavior, poor QoL

### WHY NOT: QoL notify found-but-uncollected food?
- Does not answer the issues with current behavior
- Incremental improvement, would synergize well with this proposal

### WHY NOT: Direct link nutrition to healing?
- Answers some of the issues with current behavior
- Compatable with this proposal


## CONCERNS:

### CONCERN: Frequent, small food may make dive-mastery easier to execute.

LINK: Provided by proposal author.

ANSWER: Unlikely to cause issues - a dive-mastery already requires a skilled player and more frequent food won't make dive-mastery more accessible to less-skilled players, only easier for some runs.


## IMPLEMENTATION:

Making food stackable is a very small change.

Functions which interact with food would need to be adjusted to account for the quantity of food in a stack.  For example, manually eating food must be checked to ensure that it does not eat a 'stack' of food, but rather a single quantity.

Food generation is rubber-banded using the metered items table.  This table needs to be recalculated for the new food spawn rate.

Auto-consumption would need to be added, but the change is small and localized.  All existing food-related actions would remain.  For example, immediately eating food when it is picked up while starving.

A new food warning will need to be added when auto-consumption fails due to lack of food, so the player knows to be on the lookout for food long before any reprecussions will occur.
