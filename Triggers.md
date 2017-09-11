Triggers are things that, basically, **trigger**. They trigger the execution of a quest, and they can be either a block or a  entity.

## Block Triggers:
Block Triggers run their assigned quest to the player when he walks over the block location. Block Triggers can be bound to any location or blocks, but for performance purposes, the trigger blocks should be defined on your config, see:

```
triggers=[
  "minecraft:stone"
  "minecraft:hardened_clay"
]
```

Here, we have `minecraft:stone` and `minecraft:hardened_clay` defined as trigger blocks. This does NOT mean that EVERY stone/clay is a trigger, but means that ONLY those blocks will be checked if it has a trigger. That was made because a lot of useless checks would be made, for every single block around players, and with no reason.

If you want, say a `iron_block` to be a trigger, just add `minecraft:iron_block` to this list. It SHOULD contain the block before creating the trigger.

To assign a trigger to a block, you must have the **pbq.admin** permission. Right click the block you want to set as trigger using an **ARROW**, while sneaking. You'll receive a message asking for what you want to do (newquest | delete). Type the option in the chat to procced:

    * `newquest`: assigns a new quest to this block. It will ask you for the **line** and **id** of the quest, you can find them on your config (take a look [here](https://github.com/Eufranio/PixelBuilt-Quests/wiki/Making-Quests) if you still don't know what's your id and line). If everything is correct, the selected quest will be assigned to the block location, and it will run when a player walks over the location.

    * `delete`: as the command says, deletes the quest assigned to this block from the database.

## Entity Triggers:
See [Creating NPCs](https://github.com/Eufranio/PixelBuilt-Quests/wiki/Creating-NPCs)