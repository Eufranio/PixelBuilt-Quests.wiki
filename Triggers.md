Triggers are things that, basically, **trigger**. They trigger the execution of a quest, and they can be either a block or a  entity.

## Block Triggers:
Block Triggers run their assigned quest to the player when he walks over the block location. To create a block trigger, right click a block holding the quest settings item (defined on your config, arrow by default) while sneaking. You'll be prompted for an action (newquest, delete).

## Entity Triggers
They're triggers that run quests when clicked by players. They're created just like block triggers, but instead right clicking a block, hit (left click) the entity.

Type your option in the chat and procced with the configuration:

* `newquest`: assigns a new quest to this block. It will ask you for the **line** and **id** of the quest, you can find them on your config (take a look [here](https://github.com/Eufranio/PixelBuilt-Quests/wiki/Making-Quests) if you still don't know what's your id and line). If everything is correct, the selected quest will be assigned to the block location, and it will run when a player walks over the location.

* `delete`: as the command says, deletes the quest assigned to this block from the database.

## Entity Triggers:
See [Creating NPCs](https://github.com/Eufranio/PixelBuilt-Quests/wiki/Creating-NPCs)