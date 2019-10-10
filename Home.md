## Description
PixelBuilt-Quests (or PBQ) is a fully customizable quests plugin that was initially made for the PixelBuilt server. It contains several possibilities for quest requirements, tasks, rewards and etc. This wiki will help you setting up a basic to complete configuration of PBQ.

## Getting Started

### Storage Types
Before start using the plugin, you must set your storage type. This is the way that the plugin should use to store the progress of each player on quest lines, the NPC locations, the quests tied to blocks/NPCs and etc. PBQ comes with 2 available storage types, flatfile (1) and SQL (2). 

Flatfile is good for local setups, but is highly discouraged because ALL data is loaded on files, which is heavy and slow. SQL uses a database connection (by default SQLite) to store all the data. You can set the storage type (1 or 2) in the `PBQuests.conf` file. **Reload the plugin after changing storage types so it can generate the needed config values!**

### The Environment
When loading the plugin for the first time, it should generate the `tasks`, `quests` and `rewards` folders. Inside each one, guess what? They're where the tasks, quests and rewards files are stored. 

All those folders contain cataloged files, which means that they represent all the content that is available on PBQ, from the base plugin AND all addons. So, all files inside `tasks` are valid tasks for quests, all files in `rewards` are valid rewards and so on. The name of the file represents its **ID**, the name that you should use when using those tasks/rewards in quests.

Those files represent the default value of an element. For example, if you set the cost in the `cost.conf` task file to 0, all tasks in quests that don't have custom values will default to this one. The same happens with rewards and quests.

The syntax of the files is important too. If you want override the defaults (using a custom value), you must copy the content of the file and use along with the ID in the quest file, and etc. 

* **Task Files**
The **Task Files** are in the `tasks` folder named with their ID, like `cost.conf`. They are the requirements to complete a Quest. Each Task has (or may have) required config values, as an item, for example.

* **Reward Files**
The **Reward Files** are in the `rewards` folder named with their ID, and are the available rewards that you can add to quests, like a command execution for example.

* **Quest Files**
Quest files are in the `quests` folder named with their ID, that should be **numeric**, like `0.conf`. They are the main part of the PBQ configuration, see how to configure them in [Quest Files](https://github.com/Eufranio/PixelBuilt-Quests/wiki/Quest-Files). Quests are tied to **Quest Lines**, which are explained below.

### Plugin files

* **QuestLines.conf**: this is where quest lines are stored. Each quest **needs** a quest line to work. The file contains a list of quests lines as follows:
```
    questLines=[
        {
            name=default
            quests=[
                0
            ]
        },
        {
            name=storytelling
            quests=[
                1,
                2
            ]
        }
    ]
```
Each quest line has a name and a list of quests. Those quests are the numerical IDs of quests defined in the `quests` folder. Quest lines can share the same quest. After creating a new Quest, you must remember to add it here!

* **PBQuests.conf**: this is the plugin's main file, where you can edit the plugin's default messages and the storage type. 