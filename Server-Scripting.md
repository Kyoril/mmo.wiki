This page explains how to script NPCs, bosses, objects and dungeons. It is for content creators and server developers. It is a reference of the trigger system and describes the other two ways: combat scripts in C++ and Lua scripts.

## Which way to use

| Way | Use it for | Needs a build |
|---|---|---|
| [Triggers](#triggers) | Almost everything: dialog, ambushes, boss phases, doors, escorts, instance logic | No |
| [Combat scripts](#combat-scripts-in-c) | Boss behavior that triggers cannot express | Yes |
| [Lua scripts](#lua-scripts) | Reactions to gossip, quests and object use. Few functions so far | No |

## Triggers

A trigger is a data entry: *when an event happens and the condition is true, run these actions in order*. You create triggers in **Data Navigator > Triggers**. The editor shows a trigger as a form or as a graph (**Blueprint View**).

```mermaid
flowchart TD
    Event["Event raised<br/>for the owner"] --> Match{"Event data<br/>matches?"}
    Match -->|yes| Prob{"Probability<br/>roll"}
    Prob -->|passed| Cond{"Condition<br/>true?"}
    Cond -->|yes| Action["Run next action"]
    Action --> Delay{"Is it a Delay?"}
    Delay -->|yes| Wait["Wait, then continue"]
    Wait --> Action
    Delay -->|no| More{"More actions?"}
    More -->|yes| Action
    More -->|no| Done["Done"]
```

### Attach a trigger

A trigger does nothing until something owns it.

| Owner | Where to assign it |
|---|---|
| All creatures of an entry | Creature editor, section **Scripting** |
| One spawn point | Spawn properties in the world editor |
| An object | Object editor, section **Triggers** |
| A map instance | Map editor, **Instance Triggers** |
| An area | **On Enter Script** of an area trigger. The data also has an exit trigger, but the editor has no field for it. |
| Every player | Flag **Player Trigger**. No assignment is needed. |

### Flags

| Flag | Effect |
|---|---|
| Cancel On Owner Death | Stops the trigger when the owner dies |
| Only In Combat | Runs only while the owner is in combat |
| Only One Instance | Does not start again while it is still running |
| Player Trigger | Applies to every player |

### Example: a boss calls for help

1. Create a trigger with the flags **Cancel On Owner Death** and **Only In Combat**.
2. Add the event `OnHealthDroppedBelow` with the data `50`.
3. Add the action `Yell` with the target `OwningObject` and a text.
4. Add the action `Delay` with `2000`.
5. Add the action `SummonCreature` with the creature entry, the position `0, 0, 0`, the despawn time `60000` and `1` to attack the nearest player.
6. Assign the trigger to the boss in the creature editor.

### Events

Data in square brackets is optional.

| Event | Raised when | Data |
|---|---|---|
| `OnSpawn` | The creature spawned | |
| `OnAggro` | It enters combat | |
| `OnDamaged`, `OnHealed` | It takes damage or healing | |
| `OnHealthDroppedBelow` | Its health falls below a limit | percent |
| `OnKilled` | It dies | |
| `OnKill` | It kills another unit | |
| `OnDespawn` | The creature is about to leave the world | |
| `OnAttackSwing` | It performs an auto attack on its victim | |
| `OnReset` | It leaves combat and returns | |
| `OnReachedHome` | It is back at its spawn point | |
| `OnReachedTriggeredTarget` | It reached the target of a `MoveTo` action | |
| `OnSpellHit` | A spell hits it | spell |
| `OnSpellCast` | It casts a spell | spell |
| `OnSpellAuraRemoved` | An aura of a spell left it. Not raised for passive auras or if the aura was only refreshed | [spell] |
| `OnEmote` | A player within 50 m uses an emote on it | [emote] |
| `OnInteraction` | A player uses the object | |
| `OnGossipAction` | A player selects a gossip option of type **Trigger Event** | menu, option |
| `OnQuestAccept`, `OnQuestReward` | A player accepts or turns in a quest | quest |
| `OnSummonedUnitDied` | A creature summoned by the owner dies | |
| `OnTimer` | Repeatedly after an interval | milliseconds, [maximum] |
| `OnHourOfDay` | The in-game clock reaches an hour | [hour 1-24] |
| `OnInstanceCreated` | A map instance starts | |
| `OnPlayerEnterInstance`, `OnPlayerLeaveInstance` | A player enters or leaves the instance | |
| `OnAllPlayersDead` | All players in the instance are dead | |
| `OnEncounterStateChanged` | An encounter changes its state | [encounter], [state] |
| `OnPlayerLevelUp` | A player reaches a level | [level] |
| `OnPlayerStandStateChanged` | A player sits down, stands up and so on | [stand state] |

### Actions

| Group | Action | Data |
|---|---|---|
| Flow | `Delay` | milliseconds |
| | `Trigger` | trigger |
| | `RandomTrigger` | several triggers, one is picked |
| Speech | `Say`, `Yell` | sound, language; text |
| | `Emote` | sound; text |
| | `BroadcastMessage` | text, sent to all players of the instance |
| Movement | `MoveTo` | x, y, z, [1 = wait for the arrival] |
| | `SetFollowTarget`, `ClearFollowTarget` | [distance in tenths of a meter] |
| | `Teleport` | map, x, y, z, [facing] |
| | `SetMount`, `Dismount` | mount display |
| Combat | `CastSpell` | spell, target (0 = caster, 1 = current target, 2 = triggering unit) |
| | `CancelCast`, `StopAutoAttack` | |
| | `SetCombatMovement` | 0 or 1 |
| | `SetSpellCooldown` | spell, milliseconds |
| | `SetPhase` | phase |
| | `Taunt`, `ResetThreat` | |
| | `ModifyThreat` | amount |
| | `ApplyAura`, `RemoveAura` | spell |
| | `SetFaction` | faction template (0 = original), [1 = attack] |
| Spawns | `SummonCreature` | creature, [x, y, z], [despawn milliseconds], [1 = attack] |
| | `Despawn` | |
| | `SetSpawnState` | 0 or 1, [1 = remove living creatures] |
| | `SetRespawnState` | 0 or 1 |
| Appearance | `SetStandState` | stand state |
| | `SetVirtualEquipmentSlot` | slot, item display |
| | `PlaySpellVisual` | visualization, [event] |
| | `PlaySound` | sound, x, y, z, radius, [count], [interval] |
| | `PlayCutscene` | cutscene |
| Objects | `SetWorldObjectState` | state, for example an open door |
| Quests | `QuestKillCredit` | creature |
| | `QuestExplorationCredit`, `QuestEventOrExploration`, `QuestFailQuest` | quest |
| | `DeliverFollowers` | creature, [radius], [despawn delay] |
| State | `SetVariable` | variable, value |
| | `SetInstanceVariable` | key, value |
| | `SetEncounterState` | encounter, state |

Encounter states are `0` not started, `1` in progress, `2` done and `3` failed.

Rules to remember:

- Data values are whole numbers, so positions have a precision of one meter.
- `Delay` as the last action has no effect.
- A `MoveTo` that waits for the arrival ends the trigger if something interrupts the movement.
- A faction set by `SetFaction` ends when the creature resets or respawns.
- Texts for `Say`, `Yell` and `Emote` can be localized. `$N` stands for the name of the player.

### Targets

| Target | Meaning |
|---|---|
| `None` | No target |
| `OwningObject` | The owner of the trigger |
| `OwningUnitVictim`, `HighestThreat` | Whom the owner attacks |
| `TriggeringUnit` | Who caused the event |
| `NamedCreature`, `NamedWorldObject` | A spawn with the given **Spawn Name** |
| `RandomUnit` | A random unit of the instance |
| `RandomPlayer`, `NearestPlayer`, `AllPlayers` | Players of the instance |
| `RandomPlayerNotVictim` | A random player, but not the one the owner attacks |

### Conditions

A condition compares two values. Values are constants or functions. Conditions can be combined with *and* and *or*.

| Function | Value | Data |
|---|---|---|
| `Health`, `HealthPct`, `Mana`, `ManaPct` | Of the owner | |
| `TargetHealthPct` | Health of the owner's target | |
| `Phase` | Set by `SetPhase` | |
| `IsInCombat`, `TriggeringUnitInCombat` | 0 or 1 | |
| `HasAura` | 0 or 1 | spell |
| `RandomValue` | A random number | [maximum] or [minimum, maximum] |
| `EncounterState` | State of an encounter | encounter |
| `InstanceVariable` | A variable of the instance | key |
| `PlayerCount` | Players in the instance | |
| `LivingCreatureCount` | Living creatures of an entry | creature |
| `HourOfDay` | 0 to 23 | |
| `QuestStatus` | Status of a quest of the player | quest |

> [!TIP]
> To limit the number of summoned creatures, use `LivingCreatureCount` instead of counting in a variable. A counter drifts when a creature despawns.

The definitions with full comments are in [trigger_helper.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/proto_data/trigger_helper.h). The implementation is in [trigger_handler.cpp](https://github.com/Kyoril/mmo/blob/develop/src/world_server/trigger_handler.cpp).

## Combat scripts in C++

A combat script controls one creature while it fights.

1. Create a class in [src/shared/game_server/ai/scripts](https://github.com/Kyoril/mmo/tree/develop/src/shared/game_server/ai/scripts) that derives from [`CreatureCombatScript`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_server/ai/creature_combat_script.h).
2. Override the hooks that you need.
3. Register it with a unique name in `CreatureCombatScriptRegistry::RegisterBuiltinScripts()`.
4. Rebuild the world server.
5. Enter the name in the field **Combat Script** of the creature.

| Hook | Called when |
|---|---|
| `OnCombatStart`, `OnCombatEnd` | Combat begins or ends |
| `OnChooseAction` | The AI decides what to do. Return `true` to skip the default behavior. |
| `OnDamageTaken` | The creature takes damage |
| `OnSpellCastEnded` | A cast finished or failed |
| `OnHealthThresholdReached` | The health passes a registered limit |
| `OnTimerExpired` | A timer of the script expires |
| `OnPhaseChanged` | The phase changes |
| `OnTargetDied` | The target dies |

`example_dungeon_boss` and `training_dummy` are working examples.

## Lua scripts

At startup, the world server loads every `.lua` file of the folder [data/scripts](https://github.com/Kyoril/mmo/tree/develop/data/scripts). The configuration key `scripts` in the table `folders` changes the path. Two global functions exist:

```lua
RegisterCreatureScript(entryId, scriptTable)
RegisterObjectScript(entryId, scriptTable)
```

The server calls these functions of the table, if they exist:

| Function | Script | Called when |
|---|---|---|
| `OnGossipHello(creature, player)` | Creature | A player talks to the creature |
| `OnGossipSelect(creature, player, optionId)` | Creature | A player selects a gossip option |
| `OnQuestAccept(creature, player, questId)` | Creature | A player accepts a quest from the creature |
| `OnQuestComplete(creature, player, questId)` | Creature | A player turns in a quest at the creature |
| `OnUse(worldObject, player)` | Object | A player uses the object |

The files `example_npc.lua` and `example_object.lua` show both kinds. Their registration is commented out, so they do nothing until you enter an id and enable the last line.

> [!WARNING]
> Scripts can only read names and health: `GetName`, `GetHealth` and `GetMaxHealth`, for creatures and players. To change something in the world, use triggers.

The binding is in [lua_script_mgr.cpp](https://github.com/Kyoril/mmo/blob/develop/src/world_server/lua_script_mgr.cpp). Lua in the client's user interface is a different, complete system, see [UI Lua API](UI-Lua-API).

## Check the result

1. Save with **Save All** and restart the world server.
2. Cause the event in the game.
3. If nothing happens, read the log of the world server. Actions with wrong data or a missing target write a message that starts with `TRIGGER_ACTION`.

You can test scripted content automatically with end-to-end scenarios, see [Testing](Testing).

## Troubleshooting

| Problem | Solution |
|---|---|
| The trigger never starts | Check that it is assigned to an owner, or that **Player Trigger** is set for player events. |
| It starts only sometimes | Check **Probability**. |
| It starts, but does nothing | Check the condition, the action targets and the spawn names. |
| The actions stop in the middle | The owner died or left combat and a flag stops the trigger, or a waiting `MoveTo` was interrupted. |

## See also

- [Creating an NPC](Creating-an-NPC)
- [Creating a Quest](Creating-a-Quest)
- [Game Data](Game-Data)
- [Testing](Testing)
