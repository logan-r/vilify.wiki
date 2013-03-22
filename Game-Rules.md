**Game Overview:**

You are a mad scientist, who has just completed a doomsday device! In 24 hours the device will erupt, destroying the world! Unfortunately, those pesky Super Heroes have discovered your evil plan, and now they are invading your lab! (Why can't they just mind their own business for once! All you're trying to do is destroy the world!) Now you must build electronic defense towers, mix poisonous potions, and raise the dead! Protect your lab!


***


If you don't know what a tower defense game is, read [wikipedia.org/wiki/Tower_defence](http://en.wikipedia.org/wiki/Tower_defence)


***


**Game Objective:**

Don't let the Super Heroes get to your doomsday device or they will destroy it! (and you lose) Kill all 24 waves of Super Heroes (one per hour) to win!


***


**Game Interface:**

The game takes place on a 10x10 grid of which some are part of a path that leads from the lab entrance (where the Super Heroes spawn) to the doomsday device. Super Heroes **can not** leave the path. Also there are shop and lab buttons.


***


**Shop and Items:**

In the shop there are 2 different categories of items:
- Chemicals
- Electronics Pieces


***


**Lab:**

When you kill heroes they drop materials. Materials come in two categories: Chemicals and Electronic Pieces (possibly to be renamed?). They each have a value measuring their worth from 1 to 5 (5 being the best).

Over on the side of the screen you have a "lab", which is just 3 boxes stacked vertically. When you pick up a material (by clicking on it), it goes into the 1st open box. When all 3 boxes are filled, they combined together, creating a new Tower, Monster, or Potion for you to place on the map.

Their should be 8 Towers, 8 Monsters, and 8 Potions (we currently need 3 more Monsters and 2 more Potions). Each increasing in rank/level (so the 8th tower would be much better than the 1st tower).

* If all 3 of the materials are Chemicals you get a Potion
* If all 3 of the materials are Electronic Pieces you get a Tower
* If 2 of the materials are Chemicals and 1 is an Electronic Piece there is a 50% chance you will get a Potion and a 50% chance you will get a Monster
* If 2 of the materials are Electronic Pieces and 1 is a Chemical there is a 67% chance you will get a Tower and a 33% chance you will get a Monster

This creates a 5/16 Potion, 5/16 Monster, and 6/16 Tower split.

To find the rank/level of the Tower/Potion/Monster, add the value/worth of the 3 materials and set that equal to `V`.

    3 <= V <= 15
    V += randint(1, 4)
    V -= 3
    1 <= V <= 16

Use the following table to find the rank/level `R` (if there are 2 values there is a 67% chance it will be the last value and a 33% chance that it will be the first):

    V | R
    ========
     1| 1
     2| 2, 1
     3| 1, 2
     4| 3, 2
     5| 2, 3
     6| 4, 3
     7| 3, 4
     8| 5, 4
     9| 4, 5
    10| 6, 5
    11| 5, 6
    12| 7, 6
    13| 6, 7
    14| 8, 7
    15| 7, 8
    16| 8

***


**Electronic Defense Towers:**

Damage: **Least** (as compared to monsters and potions)

Life: **Most** (as compared to monsters and potions). *Lasts forever unless you choose to remove it.*

Defense Towers are placed **off** the path. They shoot bullets, rays, freeze rays, etc. at Super Heroes that pass within their attack range.
*Example:
Ray Tower (shoots out rays to damage Super Heroes)*


***


**Monsters:**

Damage: **Medium** (as compared to towers and potions)

Life: **Medium** (as compared to towers and potions)

Monsters are placed **on** the path, When a super hero gets within one square of it they start fighting. Each deals damage though some sort of combat system, until one of them is dead. Monster are usually much stronger than super heroes of the same level of game play.
*Example:
Zombie (a high life low, level monster)*


***


**Potions:**

Damage: **High** (as compared to towers and monsters)

Life: **Low** (as compared to towers and monsters). *Can only be used once.*

To uses a potion select it (from some inventory menu), and then select a square on the map. You (the mad scientist) will fire the potion out of a cannon, from a square by the doomsday machine (this square will be off the path so you (the mad scientist), or the cannon **can not** be attacked by super heroes). The potion will be aimed at the square you selected. When it hits that square it will effect the super hero(es) on and/or around that square.
*Example #1:
Poison Potion (any super hero(es) on the targeted square will be poisoned (take a small amount of damage for the rest of the game, or until they die))*

*Example #2:
Fireball Potion (when it hits the targeted square it explodes, any super hero(es) on or within one square will take a high amount of damage)*