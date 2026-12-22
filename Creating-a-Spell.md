This tutorial shows how to create a spell in the game editor, give it effects and visuals, and test it in the game. The second half is a reference of the editor fields. It is for content creators. Abilities, passive bonuses, item effects and recipes are all spells, so the page applies to them too.

![The spell editor](images/editor-spells.jpg)
*The spell editor.*

## Prerequisites

- A working [game editor](Game-Editor).
- A [local server](Running-a-Local-Server) built with `MMO_WITH_DEV_COMMANDS=ON` and an account with a game master level of at least 2, for the test commands.

## How a spell runs

```mermaid
sequenceDiagram
    participant C as Client
    participant W as World server
    C->>W: Request to cast
    W->>W: Check level, cost, range, line of sight, target
    alt A check fails
        W-->>C: Cast failed with reason
    else All checks pass
        W-->>C: Cast started, cast time
        W->>W: Wait for the cast time, take the cost
        W-->>C: Cast succeeded
        W->>W: Apply every effect to its targets
    end
```

The server makes all decisions. The client shows the cast bar, animations and texts.

## Create the spell

This example creates a fire bolt that deals damage and then burns the target.

1. Open **Data Navigator > Spells** and select **+ Add New**. To start from a similar spell, select it and use **Duplicate Spell**.
2. In **Basic**, enter the name, set **Spell School** to `Fire`, and write the description: `Hurls a bolt of fire that deals $s0 Fire damage and another $o1 over $D.`
3. In **Casting**, set **Power Type** to `Mana`, **Cost** to `20`, **Cast Time** to `2000`, **Speed** to `25` and **Duration** to `6000`. Select a **Range** entry.
4. In **Interrupt**, enable **Movement**.
5. In **Classes / Races**, select the classes that may use the spell.
6. In **Effects**, select **+ Add Effect** and choose `School Damage`. Open **Details**, set the target to `Target Enemy` and enter **Base Points**.
7. Add a second effect of type `Apply Aura`. Set the same target, choose the aura type `PeriodicDamage`, set **Amplitude** (the tick interval) to `2000` and enter **Base Points** for one tick.
8. In **Client Only**, choose an **Icon** and a **Spell Visualization**.
9. Select **Save All**, then **Export to Client**.
10. Restart the realm server, the world server and the client.

## Give the spell to characters

| Way | Where |
|---|---|
| Automatically at a character level | Class editor, section **Spells** |
| From a trainer, for money | Trainer editor, see [Creating an NPC](Creating-an-NPC#add-services) |
| From a talent | Talent editor, as a rank of a talent |
| From another spell | An effect of type `Learn Spell` |

## Field reference

### Basic

| Field | Meaning |
|---|---|
| Rank, Base Spell ID | Rank `0` means that the spell has no ranks. See [Ranks](#ranks). |
| Description | Tooltip text. Supports [placeholders](#text-placeholders). |
| Aura Text | Tooltip of the buff or debuff icon |
| Spell School | Physical, Holy, Fire, Nature, Frost, Shadow or Arcane |
| Spell Mechanic | Kind of effect, such as stun or root. Immunities refer to it. |

### Casting

| Field | Meaning |
|---|---|
| Cost, Power Type | Mana, Rage or Energy |
| Spell Level | If higher than 1, the caster needs at least this level |
| Base Level, Max Level | Limits for points that grow with the level. A max level of `0` means no limit. |
| Cooldown | Milliseconds. By default the cooldown starts when the cast succeeds. |
| Cast Time | Milliseconds. `0` is an instant cast. |
| Speed | Projectile speed in meters per second. `0` applies the effects at once. |
| Duration | Duration of auras in milliseconds |
| Max Targets | Limit for area effects |
| Range | An entry of the **Spell Range Types** editor. Edit ranges there. |
| Threat Multiplier | Scales the threat that the spell causes |
| Facing | Target in front of the caster, or caster behind the target |

### Interrupt flags

| Flag | Effect |
|---|---|
| Movement | The cast fails when the caster moves. Instant spells can still be cast while moving. |
| Damage | The cast or channel ends when the caster takes direct damage. Periodic damage does not interrupt. |
| Auto Attack, Push Back | Stored with the spell, but the server does not evaluate them at present |

Two rules apply regardless of the flags:

- Channeled spells always end when the caster moves.
- A spell with an `Interrupt Spell Cast` effect stops any cast and locks the school for a while. To prevent this, set the attribute **Cannot Be Interrupted**.

**Aura Interrupt Flags** are different: they define what removes the auras of the spell from a unit, for example damage or movement.

### Attributes

The most important attributes are:

| Attribute | Effect |
|---|---|
| Passive | Always active while the character knows the spell |
| Channeled | The effects start at once, and the cast time is the length of the channel |
| On Next Swing | Replaces the next melee attack |
| Hidden On Client | Not shown in the spell book |
| Disabled While Active | A toggle such as Stealth. The cooldown starts when the aura ends. |
| Not In Combat | Cannot be cast in combat |
| Only Stealthed | Requires stealth |
| Castable While Sitting, Castable While Mounted, Castable While Dead | Lifts the respective restriction |
| Can Target Dead | Allows dead targets |
| Negative | Marks the spell as harmful even if its effects do not imply it |
| Cant Cancel | The player cannot remove the buff |
| Breakable By Damage | Damage removes the aura |
| Aura is Hidden | No buff icon |
| Is Talent | Marks spells that belong to a talent |
| Start Melee Combat, Stop Auto Attack | Changes auto attack when the spell is cast |
| Ignore Line of Sight | Skips the line of sight check |
| Requires Off-Hand Weapon | Requires a weapon in the off hand |
| Proc Once Per Cast | One proc for an area spell instead of one per target |

> [!WARNING]
> Do not use **Only Daytime**, **Only Night** and **Only Indoor**. The server does not check the time of day, and a caster never counts as indoors, so a spell that needs an indoor caster always fails.

### Effects

Each effect has a type, a target and points. Open **Details** to edit them.

| Field | Meaning |
|---|---|
| Target | Who is affected, for example `Caster`, `Target Enemy`, `Target Ally`, `Source Area Enemy`, `Target Area Enemy`, `Cone Enemy`, `Line Enemy` or `Caster Area Party` |
| Radius | Size of area targets |
| Condition | Optional. Applies the effect only if the target has, or lacks, an aura of this caster. |
| Base Points | Fixed part of the value |
| Per Level | Added per level, within the level limits of the spell |
| Dice Sides, Dice per Level | Random part of the value |
| Spell Power Coefficient | Share of the caster's spell power that is added |

The complete lists of effect types, aura types and targets are in [spell.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/spell.h) and [aura.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/aura.h).

### Stacking

| Rule | Behavior |
|---|---|
| Default | The standard rule of the server |
| Unique Per Target | One instance on a target |
| Unique Per Caster | One instance per caster on a target |
| Stackable Per Caster | Each caster builds up stacks |
| Single Target Per Caster | A caster can have it on one target at a time |
| Category Exclusive | Only one aura of the selected stacking category |

## Text placeholders

The client replaces placeholders in **Description** and **Aura Text**. `#` is the index of the effect, starting at `0`.

| Placeholder | Output |
|---|---|
| `$s#` | Points, as a range if they are random: `10 - 14` |
| `$m#`, `$M#` | Lowest points, highest points |
| `$o#` | Total of a periodic effect over the whole duration |
| `$t#` | Number of ticks |
| `$i#`, `$I#` | Tick interval, precise or short |
| `$d` | Duration, precise: `1.50 seconds` |
| `$D` | Duration, short: `2 seconds`, `1.5 seconds` |
| `$$` | A dollar sign |

Durations switch to minutes from 60 seconds and to hours from one hour. A number before the letter refers to another spell: `$152s0` prints the first effect of spell 152. The client shows unknown placeholders unchanged.

## Ranks

1. Finish the first rank.
2. Select **New Rank**. The editor marks the spell as rank 1, creates a copy with the next rank and connects both through **Base Spell ID**.
3. Change cost, level and points of the copy.

## Visualizations

A spell visualization describes what players see and hear. It is a separate entry, so several spells can share one.

A visualization assigns *kits* to events. A kit can hold an animation, sounds, a tint, particles, a light, a weapon trail and a mesh. It plays on the caster, the target or the impact point of the projectile.

| Event | Time |
|---|---|
| Start Cast, Casting, Cancel Cast, Cast Succeeded | During the cast |
| Channeling | While a channel runs |
| Impact | When the effects reach the target |
| Aura Applied, Aura Idle, Aura Tick, Aura Removed | During the life of an aura |
| Ground Active, Ground Expired | For persistent areas on the ground |

If the spell has a speed, the visualization also defines the projectiles and their path. Use **Sound Entries** instead of plain sound files, so that the volume settings apply.

Read the [visualization guide](https://github.com/Kyoril/mmo/blob/develop/docs/spell_visualization_animation_system.md) for details, and the [effects cookbook](https://github.com/Kyoril/mmo/blob/develop/docs/spell_effects_cookbook.md) for recipes such as slashes, projectiles and heals.

## Check the result

Open the [console](Console-Commands) in the game and use these commands:

| Command | Use |
|---|---|
| `learnspell <spell id>` | Teaches the spell to the selected player |
| `createmonster <creature id>` | Creates a target |
| `restorepower`, `resetcooldowns` | Prepares the next cast |
| `level <count>` | Raises the level to test scaling |

1. Select yourself and run `learnspell` with the ID of your spell.
2. Open the spell book and check icon, name and description.
3. Cast the spell on a target. Compare the numbers in the combat log with the tooltip.
4. Move during the cast. The cast has to stop.

## Troubleshooting

| Problem | Solution |
|---|---|
| The spell is missing in the spell book | Select **Export to Client** and restart the client. Check that the attribute **Hidden On Client** is off and that your active class may use the spell. |
| The cast fails because of the level | Check **Spell Level**. |
| The cast has no range limit | No **Range** entry is set. |
| The effects arrive at once although there is a projectile | **Speed** is `0`. |
| The tooltip shows `$x0` | The placeholder does not exist. |

## See also

- [Game Editor](Game-Editor)
- [Game Data](Game-Data)
- [Gameplay Systems](Gameplay-Systems)
- [Server Scripting](Server-Scripting)
- [Console Commands](Console-Commands)
