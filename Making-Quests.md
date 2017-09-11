Quests are the main feature of this plugin, and creating them is relactively simple. The default config comes with an example of how to make quests and define what it should do. Here is the default Quest:

```
quests {
  default {  // Quest line
    1 {  // Quest ID
      requiredItem="minecraft:map"
      denyMovement: true
      progressRequired: 1
      progressRequiredMessage="Hey, you should have progress 1 at least to complete this quest!"
      progressAfter: 2
      teleportTo {
        x: 1000
        y: 64
        z: 1000
        world="world"
      }
      timeBetweenMessages: 1
      messages=[
        "Oak: Hello, %player%!"
        "Oak: How are you going?"
        "&eOak: Hi!"
        "&e&lOak: WTF"
      ]
      runOnComplete=[
        "give %player% stone 1"
      ]
    }
  }
}
```

## What do those fields do?

* `default {`: this is the first line of the `quests` block. It means the `default` quest line (it can be named anything), and progress levels are bound to it. So, if a player has level **5** of progress in the **default** quest line, he will have DIFFERENT progress on other quest lines.

* `1 {`: this is the quest ID. It should be different for every quest, and is inside the quest line block. You'll use it later, when adding a trigger.

* `requiredItem="minecraft:map"`: this is the **cost** of the quest, represented as an ITEM. If there is a valid item ID here, the player will need to have this item in order to start a quest. If you don't want a cost, just set it to `""`.

* `denyMovement: true`: this is where you define if you want to allow movement during the execution of a quest. If set to true, the player will NOT be able to move when listening to the messages.

* `progressRequired: 1`: this is the progress level that the player MUST have in order to start a quest. This depends of the **quest line**, so if player has progress 1 on other quest line and has progress 0 on the `default` quest line (or the line that this quest is on), he will NOT be able to run the quest.

* `progressRequiredMessage="msg"`: this is the message that will be sent to the player if he do NOT have a sufficient progress level to run the quest.

* `progressAfter: 2`: this is the progress level that the plugin will SET to the player's progress to, once he completed the quest. This is **NOT** add, use exact values here.

* ```
teleportTo {
        x: 1000
        y: 64
        z: 1000
        world="world"
      }
```: this is the location that the player should be teleported once he completed the quest.

* `timeBetweenMessages: 1`: this is the time between every message sent on the conversation, in SECONDS.

* `messages=[ ]`: this is the list of messages that will be sent to the player, use the %player% placeholder to replace it with the player name.

* `runOnComplete=[ ]`: this is the list of commands that will be ran on console, use the %player% placeholder to replace it with the player name.

So, let's make two new quests, by example: one in the `default` quest line, and one in the `vip` quest line:

```
quests {

  default {  // Quest line
    1 {  // Quest ID
      requiredItem="minecraft:map"
      denyMovement: true
      progressRequired: 1
      progressRequiredMessage="Hey, you should have progress 1 at least to complete this quest!"
      progressAfter: 2
      teleportTo {
        x: 1000
        y: 64
        z: 1000
        world="world"
      }
      timeBetweenMessages: 1
      messages=[
        "Oak: Hello, %player%!"
        "Oak: How are you going?"
        "&eOak: Hi!"
        "&e&lOak: WTF"
      ]
      runOnComplete=[
        "give %player% stone 1"
      ]
    }
  }

  vip {  // Quest line
    1 {  // Quest ID
      requiredItem="minecraft:redstone"
      denyMovement: true
      progressRequired: 2
      progressRequiredMessage="You need at lest progress 2 to run this!"
      progressAfter: 3
      teleportTo {
        x: 0
        y: 64
        z: 0
        world="DIM-1"
      }
      timeBetweenMessages: 1
      messages=[
        "NPC: You're lucky, %player%!"
        "NPC: You just got 2 diamonds!"
      ]
      runOnComplete=[
        "give %player% diamond 2"
      ]
    }
  }

}
```

So, if we have this quest block, we would have two quests: one in the `default` quest line, and one in the `vip` quest line. The player's progress will be, then, different for each line. If you want more quests, just copy and paste the ID block where you want, replacing the quest ID with a new one.