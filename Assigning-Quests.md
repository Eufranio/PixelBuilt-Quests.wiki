If you've completed the setup of quests, tasks and rewards, you probably want to assign quests to the world now. PBQ can add quests to entities (like NPCs) or blocks.

* **NPCs**: PBQ can run quests when any entity is clicked, but it's prefered that you use the PBQ NPCs for this, or from another NPCs plugin. 

You can spawn an NPC by running `/pbq spawn <type>`, like `/pbq spawn minecraft:villager`, and it should spawn the NPC right in front of you. You can use `/pbq rename <text>` to rename the spawned NPC's name (supports colors).

To add a quest to this NPC, run `/pbd addQuest <quest ID> <quest line>`, and then right click the NPC that you want assign the quest to. Both quest and quest lines must be defined!

* **Blocks**: PBQ can run quests when a block is clicked or walked in. 

You can add a block trigger by looking at the block, and then running `/pbq addQuest <quest ID> <quest line> <walk/click>`. Walk/click specifies if it should trigger on walk or on click. It will add the Quest to the block right below you.

After adding the triggers, you just need the correct permissions to start enjoying your quests!