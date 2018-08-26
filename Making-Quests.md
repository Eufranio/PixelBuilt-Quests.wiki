Quests are the main feature of this plugin, and creating them is relactively simple. The default config comes with an example of how to make quests and define what it should do. Here is the default quest lines config:

```
questLines=[
    {
        name=default
        quests=[
            {
                commands=[
                    "give %player% minecraft:stone 1 0 {display:{Name:\"§aRegular Stone\",Lore:[\"§cRegular\",\"§dStone\"]}}"
                ]
                cost=0
                denyMovement=true
                enforcePermission=false
                item="minecraft:stone"
                messages=[
                    "good day"
                ]
                oneTime=false
                progressAfter=0
                progressRequired=0
                progressRequiredMessage=none
                questId=0
                questLine=default
                teleportTo="0,0,0,world"
                timeBetweenMessages=1
            }
        ]
    }
]
```

## What do those fields do?

* `questLines` holds a list of quest lines. Every quest line has a `name` and a list of `quests`. Quests are defined inside the `quests` block of a quest line, so the quest is bound to this line. On our config, we have a `default` quest line, and a quest inside it.

Every quest has this format: 
```
{
                commands=[
                    "give %player% minecraft:stone 1 0 {display:{Name:\"§aRegular Stone\",Lore:[\"§cRegular\",\"§dStone\"]}}"
                ]
                cost=0
                denyMovement=true
                enforcePermission=false
                item="minecraft:stone"
                messages=[
                    "good day"
                ]
                oneTime=false
                progressAfter=0
                progressRequired=0
                progressRequiredMessage=none
                questId=0
                questLine=default
                teleportTo="0,0,0,world"
                timeBetweenMessages=1
            }
```
* `commands` holds a list of commands that will be executed after the completion of this quest. It has a %player% placeholder that is replaced with the player's name.

* `cost` is the money needed to execute this quest. If set to 0, the quest will be free (so anyone can run it).

* `denyMovement` defines if the players are able to move when completing an quest. If true, players can't move.

* `enforcePermission` defines if the plugin should check for the quest specific permission. If true, the player must have the `pbq.quest.<questLine>.<questId>` permission to run the quest. 

* `item` is the item needed to execute this quest. Leave blank if you don't want to charge an item to the player.

* `messages` is a list of messages that will be sent to the player when he's running the quest. The quest will end after all messages are delivered.

* `oneTime` defines if an quest can be ran more than once. If false, players can run this quest how many times he wants to.

* `progressAfter` is the progress that the player will have after completing the quest.

* `progressRequired` is the progress level that the player needs to run this quest.

* `questId` is the ID/name of the quest. It should be unique, and can be any text (not only numbers).

* `questLine` is the quest line that this quest is part of.

* `teleportTo` is the location that the player should be teleported after completing the quest. It's format is `x.y.z.world`.

* `timeBetweenMessages` is the time, in seconds, between every message from `messages` sent to the player while running the quest.
