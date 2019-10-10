## Description
PixelBuilt-Quests (or PBQ) is a fully customizable quests plugin that was initially made for the PixelBuilt server. It contains several possibilities for quest requirements, tasks, rewards and etc. This wiki will help you setting up a basic to complete configuration of PBQ.

## Getting Started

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
Quest files are in the `quests` folder named with their ID, that should be **numeric**, like `0.conf`. They are the main part of the PBQ configuration, see how to configure them in Quest Files.