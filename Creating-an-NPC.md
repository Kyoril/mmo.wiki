This tutorial shows how to create a creature or NPC, give it services and a dialog, and place it in the world. It is for content creators. In the data, friendly NPCs and hostile monsters are the same thing: a creature entry.

![The creature editor](images/editor-creatures.jpg)
*The creature editor.*

## Prerequisites

- A working [game editor](Game-Editor).
- A [local server](Running-a-Local-Server) to test on.

## How the parts belong together

```mermaid
flowchart LR
    Spawn["Spawn point<br/>on a map"] --> Creature["Creature"]
    Creature --> Look["Model and faction"]
    Creature --> Stats["Level, stats,<br/>spells, loot"]
    Creature --> Services["Vendor, trainer,<br/>banker"]
    Creature --> Gossip["Gossip menus"]
    Creature --> Quests["Offered and<br/>completed quests"]
    Creature --> Triggers["Triggers"]
    Gossip -.->|"opens"| Services
```

The creature entry describes *what* it is. The spawn point describes *where* it stands, how it moves and how it respawns. One creature can have many spawn points.

## Create the creature

1. Open **Data Navigator > Creatures** and select **+ Add New**. To start from a similar creature, use **Duplicate Creature**.
2. In **Basic**, enter **Name** and **Subname**. The subname is the title under the name, for example `Blacksmith`.
3. In **Factions**, select a **Faction Template**. It decides whom the creature attacks and who can talk to it.
4. In **Visuals**, select **Male Model** and optionally **Female Model**, and set the **Scale**. **Random Gender** needs both models.
5. In **Movement**, set the run speed and whether it can swim.
6. In **Level & Stats**, set the level range, health, damage and experience. **Calculate XP** suggests a value.
7. Select **Save All**.

### Stats from a unit class

Instead of fixed values, a creature can calculate its stats from formulas. In **Stat-Based System (v2)**, enable **Use Stat-Based System** and select a **Unit Class**. The elite multiplier scales the result:

| Button | Multiplier |
|---|---|
| Normal | 1.0 |
| Elite | 1.5 |
| Rare Elite | 2.0 |
| Boss | 3.0 |

The preview shows the results per level. Details are in the [creature stat system](https://github.com/Kyoril/mmo/blob/develop/docs/creature_stat_system.md).

### Combat

- **Creature Spells** lists the spells that the creature uses in combat.
- **Loot Tables** in **Basic** assigns loot. A creature can have several tables, and each one is rolled on its own. **Simulate Loot** shows the resulting drop rates.
- **Scripting** assigns triggers and a combat script, see [Server Scripting](Server-Scripting).

Create loot tables in **Data Navigator > Unit Loot**. A table consists of groups, and a group yields at most one item. An item with chance `0` shares its group equally with the other items of chance `0`. The [loot design rules](https://github.com/Kyoril/mmo/blob/develop/docs/loot_design.md) explain the roll in detail.

## Add services

Create the list first, then select it in the section **Npcs** of the creature.

| Service | List editor | Notes |
|---|---|---|
| Vendor | **Vendors** | **Max Count** and **Interval** limit the stock of an item and define how fast it returns |
| Trainer | **Trainers** | Types: class, mount, skill and pet trainer. Every spell has a cost, a minimum level and optionally a required skill value. |
| Banker | none | Enable the check box **Banker** |
| Innkeeper | none | Enable the check box **Inn Keeper** |

Quests are assigned in the section **Quests**, see [Creating a Quest](Creating-a-Quest).

## Create a dialog

A gossip menu is a text with options. You need one when an NPC says more than a greeting or offers more than one service. An NPC that is only a vendor or only a trainer opens the window directly and does not need a menu.

1. Open **Data Navigator > Gossip** and select **+ Add New**.
2. Enter a **Name** for the editor and the **Greeting Text**. `$N` stands for the name of the player.
3. Enable **Show Quest Menu for this page** if the page should also list quests.
4. In **Gossip Options**, select **Add Option** for every choice and fill in the columns.
5. Open the creature, section **Npcs**, and add the menu to its list of gossip menus.

| Action type | Effect |
|---|---|
| None | Closes the dialog |
| Show Vendor Menu | Opens the vendor window |
| Show Trainer Menu | Opens the trainer window |
| Show Gossip Menu | Opens the menu with the ID in **Parameter** |
| Trigger Event | Raises the trigger event `OnGossipAction` on the NPC |
| Show Bank | Opens the bank |

### Conditions

Menus and options can have a condition from **Data Navigator > Conditions**. An option without a fulfilled condition is not shown.

| Condition type | Checks |
|---|---|
| Class | The active class of the player |
| Level | Minimum and maximum level. A maximum of `0` means no limit. |
| Quest | The status of a quest |
| Skill | A profession and its value |
| Group | Several conditions, combined with AND or OR |

If a creature has several menus, the server shows the first one whose condition is met. Put menus with a condition before the menu without one.

## Place it in the world

![Spawn points in the world editor](images/editor-spawns.jpg)
*A creature spawn with its settings in the world editor.*

The world needs a map entry. The editor finds it through the folder name: the world `Worlds/MyWorld/MyWorld.hwld` belongs to the map whose **World File Path** is `MyWorld`. If there is none, create it in **Data Navigator > Maps**. Enter only the folder name, not a full path.

1. Open the world and press `F4` for the mode **Spawn Editor**.
2. Search for the creature in **Available Units** and drag it into the viewport.
3. Select the spawn. Move and rotate it with the gizmo.
4. Set its properties in the details panel.
5. Select **Save All**. Spawns belong to the map entry, so they are part of the game data and not of the world file.

| Property | Meaning |
|---|---|
| Spawn Name | A name for [triggers](Server-Scripting) that refer to this creature |
| Is Active | An inactive spawn waits until a trigger activates it |
| Respawn, Respawn Delay | Whether and how fast it returns, in milliseconds |
| Dynamic Respawn | Respawns faster when many players are near. Switch it off for rare creatures. |
| Stand State | Stand, sit, sleep, dead or kneel |
| Movement | Stationary, random movement or patrol |
| Mixed Spawn | Spawns one of several creatures by weight |

For a patrol, set **Movement** to **Patrol**, select **Edit Patrol Waypoints** and click the route on the ground. Press `Escape` to finish.

The behavior of respawns and mixed spawns is described in [unit spawns](https://github.com/Kyoril/mmo/blob/develop/docs/unit_spawns.md).

> [!NOTE]
> Creatures walk on the navigation mesh of the map. In a new world, build it with `nav_builder` first, see [Command-Line Tools](Command-Line-Tools).

## Check the result

1. Restart the realm server and the world server.
2. Log in and go to the spawn point. With a game master account, `worldport <map id> <x> <y> <z>` takes you there.
3. Check name, model, reaction color and level.
4. Talk to the NPC and try every option.

To test a creature without a spawn point, use the [console command](Console-Commands) `createmonster <creature id>`. This creature is not saved. `targetinfo` prints the entry, level and position of your target.

## Troubleshooting

| Problem | Solution |
|---|---|
| "No map entry found for this world file" | Create a map entry whose **World File Path** equals the folder name of the world. |
| The NPC is both vendor and trainer, but no window opens | It needs a gossip menu with one option for each service. |
| The wrong menu appears | A menu without a condition stands before the one you expect. |
| The creature does not appear | Check **Is Active**, save with **Save All** and restart the world server. |
| The creature does not move | The map has no navigation mesh, or the spawn is **Stationary**. |

## See also

- [Creating a Quest](Creating-a-Quest)
- [Server Scripting](Server-Scripting)
- [Game Data](Game-Data)
- [Gameplay Systems](Gameplay-Systems)
- [Pets: authoring guide](https://github.com/Kyoril/mmo/blob/develop/docs/pets.md)
