Welcome to the SourceEngineStorybook wiki!

Forked off the original release of MapBase, check out the new entities and entity changes [here](https://github.com/mapbase-source/source-sdk-2013/wiki/Entity-List). Updating to the newest version of MapBase is currently on going.

Here's what's different about this and normal HL2/SDK Base 2013 that most people will want to know about:

* Use of Slammin Source Map Tools

* A lot more control over I/O on almost every single entity

* game_metadata, Discord integration

* point_keypad, this entity allows you to place a keypad in your map that the player needs to enter a combination into in order to trigger. Great for locked doors and puzzles

* game_end, use the EndGameSP to have the player return to the main menu. Proper way to end your map

* game_text now supports newline character `/n`

* Model fix up on various ammo items

* item_item_create now supports custom models

* logic_console, send text to your console for debugging purposes

* logic_convar, returns then value of a convar

* logic_entity_position, gets the position of an entity

* logic_mirror_movement, mirrors movement to another entity. NOT the same as parenting

* logic_skill, gets the players set difficulty. Make actual changes to your map based on difficulty!

* prop_flare, the flare has it's own entity now

* NPC's can now use more weapons!