Quest Files are the files that store what each Quest should do. They are **not** tied to a NPC/block, they just describe the behavior of a quest. To add new quests, follow the syntax of the default file, and copy it to a new file in the `quests` folder. The name of the file must be the **numerical** ID (like `0.conf`). After creating the file and pasting the syntax, make sure to set the correct ID in the file and edit it as you want. Add it to the game by reloading the plugin or restarting the server.

### Contents of a Quest File
* `executorType=pbq:default": the quest executor to use. Keep this if you're not using plugins that add new Quest Executors.
* `denyMovement=true`: states if this Quest should stop players from moving while the messages are displayed.
* `displayName=""`: the name of the quest that is shown to the player. This is **not** the quest ID!
* `id=0`: the ID of this quest. This should be the same ID in the name of the file.
* `messages=[]`: a list of messages that are sent to the player while this Quest is running. This field sends messages in a configurable interval, so it's only useful in storytelling, for example. You can leave it empty for instant quests.
* `timeBetweenMessages=1`: the interval, in seconds, between every message sent from the `messages` field of this config.
* `rewards={}`: an list of rewards that this quest will give to the player after completion. The type of the reward is it's ID (the name of the file, with an `pbq:` at the start). Rewards are added using the syntax of the file of the reward. For example, command and message rewards would be added like this:
```
    rewards=[
        {
            type="pbq:command"
            value {
                commands=[
                    "give %player% minecraft:stone"
                ]
            }
        },
        {
            type="pbq:message"
            value {
                messages=[
                    "&aSuccessfully completed quest!"
                ]
            }
        }
    ]
```
See that it's using the ID of the reward (`command` and `message` are the name of the files in the `rewards` folder. They must be prefixed with `pbq:`), and next to it, a config block with the contents of the reward file to be overwritten. 

You can add as many rewards as you want from any available reward type. They're rewarded in the order of the config.

* `tasks={}`: just like the rewards, it's an list of tasks that are required to complete this quest. This follows the same logic from rewards, you can add available tasks here and use their config syntax to use custom values, for example:
```
    tasks=[
        {
            type="pbq:cost"
            value {
                cost=0
            }
        },
        {
            type="pbq:item"
            value {
                amount=1
                item="minecraft:stone"
            }
        }
    ]
```

An example of a complete config:
```
config {
    denyMovement=true
    displayName="First Quest"
    executorType="pbq:default"
    id=0
    messages=[]
    # reward <-> options mapping
    rewards=[
        {
            type="pbq:command"
            value {
                commands=[
                    "give %player% minecraft:stone"
                ]
            }
        },
        {
            type="pbq:message"
            value {
                messages=[
                    "&aSuccessfully completed quest!"
                ]
            }
        },
        {
            type="pbq:progress"
            value {
                progressAfter=1
                # 1 = set, 2 = add
                progressMode=2
            }
        },
        {
            type="pbq:teleport"
            value {
                location="0,0,0,world"
            }
        },
        {
            type="pbq:one_time_reward"
            value {
                sendMessage=true
            }
        }
    ]
    # task <-> options mapping
    tasks=[
        {
            type="pbq:cost"
            value {
                cost=0
            }
        },
        {
            type="pbq:item"
            value {
                amount=1
                item="minecraft:stone"
            }
        },
        {
            type="pbq:one_time_task"
            value {
                sendMessage=true
            }
        },
        {
            type="pbq:permission"
            value {
                permission="pbq.quest.%line%.%id%"
            }
        },
        {
            type="pbq:progress_required"
            value {
                # 1 = min, 2 = exact, 3 = max
                progressCheckMode=3
                progressRequired=0
                sendMessage=true
            }
        }
    ]
    timeBetweenMessages=1
}
```

### Remember to read the default task/reward/quest files to see the config comments!