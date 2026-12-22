This tutorial shows how to create a quest, connect it to NPCs and test it. It is for content creators. You need a creature that gives the quest; [Creating an NPC](Creating-an-NPC) shows how to make one.

![The quest editor](images/editor-quests.jpg)
*The quest editor.*

## Prerequisites

- A working [game editor](Game-Editor).
- A quest giver that is placed in the world.
- A [local server](Running-a-Local-Server) to test on.

## Life of a quest

```mermaid
stateDiagram-v2
    [*] --> Unavailable
    Unavailable --> Available: All requirements met
    Available --> Incomplete: Player accepts
    Incomplete --> Complete: All objectives done
    Incomplete --> Failed: Time over or trigger
    Complete --> Rewarded: Player turns it in
    Rewarded --> Available: Repeatable, daily or weekly
    Rewarded --> [*]
```

## Create the quest

1. Open **Data Navigator > Quests** and select **+ Add New**, or copy a quest with **Duplicate Quest**.
2. In **Quest Information**, enter the **Internal Name** (only shown in the editor) and the **Quest Title**.
3. Set **Quest Level** and **Min Level**. The quest level controls how rewards scale.
4. In **Quest Text**, write the texts of the table below.
5. In **Objectives**, add up to four objectives.
6. In **Rewards**, set experience, class experience, money and items.
7. Open the creature that gives the quest. In its section **Quests**, select **Add Offered Quest** and choose the quest.
8. Open the creature that takes the quest back and select **Add Completed Quest**. This can be the same creature.
9. Select **Save All**.

Objects can give and take quests too. The object editor has the same two lists.

## Texts

| Field | Shown |
|---|---|
| Details | When the NPC offers the quest |
| Objectives | In the offer and in the quest log, as a short task |
| Request Items | When the player returns before the quest is complete |
| Offer Reward | When the player turns the quest in |

`$N` stands for the name of the player.

## Objectives

| Type | Completed when |
|---|---|
| Item | The player carries the number of items. They are taken at the turn-in. |
| Creature | The creature was killed the number of times, or a trigger gave credit for it |
| Object | The object was used the number of times, or the given spell was cast on it |

**Custom Text** replaces the automatic text of an objective, for example `Signal fires lit` instead of an object name.

For goals such as "find the ruins" or "escort the merchant", set the flag **Exploration** and complete the objective with a [trigger](Server-Scripting):

| Trigger action | Effect |
|---|---|
| `QuestExplorationCredit` | Completes the exploration goal. Other objectives remain open. |
| `QuestEventOrExploration` | Completes the whole quest, including kill and object counters |
| `QuestKillCredit` | Counts as one kill of a creature |
| `QuestFailQuest` | Fails the quest, for example when an escorted NPC dies |

Place an [area trigger](Game-Editor#edit-modes) with an **On Enter Script** to react to a player who reaches a place.

## Requirements

| Field | Effect |
|---|---|
| Min Level, Max Level | Level range of the character. A max level of `0` means no limit. |
| Required Races, Required Classes | Only for the selected races or classes |
| Required Previous Quest | This quest has to be rewarded first |
| Unlocks Next Quest | The next part of the chain |
| Exclusive Group | Quests of the same group exclude each other |
| Unlocks Class | The quest is not offered to players who already know the class |

A quest with a class requirement makes no progress while the character plays another class.

## Flags

| Flag | Effect |
|---|---|
| Stay Alive | The player has to survive |
| Exploration | The quest needs an event to complete |
| Auto Rewarded | Rewards are given as soon as the quest is complete, without a turn-in |
| Repeatable, Daily, Weekly | The quest can be done again |
| Class Unlock | The client highlights the quest as part of a class chain |

A **Time Limit** in seconds makes the quest fail when it is over. The time also runs while the player is offline. An **Initial Quest Item** is given with the quest and removed at the turn-in.

> [!NOTE]
> The flags **Party Accept** and **Can Be Shared** can be set, but neither server nor client evaluates them at present.

## Rewards

| Reward | Notes |
|---|---|
| Experience | **Auto-Calculate XP** suggests a value for the quest level |
| Class Experience Points | Goes to the class that is active at the turn-in |
| Money | In copper |
| Item Rewards | Every player receives all of them |
| Reward Emote | Unlocks an emote for the character |

> [!WARNING]
> Set class experience for every quest. Normal quest experience does not level the class, so without it the class falls behind the character. Outside of quests, only kills give class experience.

Experience is full up to five levels above the quest level. Beyond that, it falls to 80, 60, 40 and 20 percent per level and stays at 10 percent. Class experience compares the class level with the quest level in the same way. It is also reduced when the class is more than five levels below the quest, but never to less than a third.

The schema [quests.proto](https://github.com/Kyoril/mmo/blob/develop/src/shared/proto_data/quests.proto) has more rewards, such as a choice between items or a spell. The editor has no fields for them yet.

## Check the result

1. Restart the realm server and the world server.
2. Visit the quest giver. A yellow exclamation mark appears above its head.
3. Accept the quest. It appears in the quest log and in the quest tracker.
4. Complete the objectives and watch the counters.
5. Return to the NPC with the yellow question mark and check the rewards.

![The quest log](images/ui-quest-log.jpg)
*The quest log in the game.*

With a game master account, these [console commands](Console-Commands) save time: `level <count>`, `additem <item id> <count>` and `createmonster <creature id>`.

## Troubleshooting

| Problem | Solution |
|---|---|
| The NPC does not offer the quest | Check level, class, race and previous quest. Check that the quest is in **Offered Quest** of the creature. |
| The quest cannot be turned in | Add it to **Completed Quest** of the receiving creature. |
| The quest never completes although all counters are full | The flag **Exploration** is set, but no trigger gives the credit. |
| Kills do not count | The character plays a class that the quest does not allow. |

## See also

- [Creating an NPC](Creating-an-NPC)
- [Server Scripting](Server-Scripting)
- [Gameplay Systems](Gameplay-Systems)
- [Game Data](Game-Data)
