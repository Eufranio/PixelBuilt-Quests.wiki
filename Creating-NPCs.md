PixelBuilt-Quests comes with a included NPC creator, quick and easy to use. In order to create a new NPC, you must have the **pbq.admin** permission, check out how to create your NPCs:

* The command syntax is `/pbq spawnnpc type`, with `type` being the entity type of the NPC you want to create. So, if you want a blaze NPC, you'd use `/pbq spawnnpc minecraft:blaze`. The NPC will be spawned above the block you're looking.

Note that NPCs have no movement, no AI and no gravity, so it's frozen and won't work to gameplay!

* **Left** click the NPC you just created using the quest settings item (defined on your config, arrow by default), while sneaking. You'll receive a message asking for what you want to do (newquest | rename | delete) Type the option in the chat to procced:

    * **newquest**: assigns a new quest to this NPC. It will ask you for the **line** and **id** of the quest, you can find them on your config (take a look [here](https://github.com/Eufranio/PixelBuilt-Quests/wiki/Making-Quests) if you still don't know what's your id and line). If everything is correct, the selected quest will be assigned to the NPC, and it will run when a player interacts with the NPC.

    * **rename**: changes the name of the NPC. It will ask you for a name, type in in the chat. Color codes/formats are supported.

    * **delete**: as the command says, deletes the NPC and, if there is, his assigned quest from the database.

