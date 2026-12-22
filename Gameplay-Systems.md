This page is an overview of the gameplay systems that players can use, with a link to the code and the detailed documentation of each one. It is for developers and designers who want to know what exists before they build something new.

```mermaid
mindmap
  root((Gameplay))
    Character
      Classes and levels
      Attributes
      Talents
      Professions
      Pets
    Combat
      Spells and auras
      Creature AI
      Dungeons
    World
      Quests
      World map
      Cutscenes
      Gliding
    Items
      Inventory
      Loot
      Vendors and bank
      Trade and mail
    Social
      Parties
      Guilds and friends
      Chat and emotes
```

![The game interface during play](images/ui-hud.jpg)
*The game interface with target frame, friend list, chat, action bars, minimap and quest tracker. Rendered with [`ui_test`](Testing), which does not draw the 3D world.*

## Where a system runs

The world server is the authority for the game world. The realm server owns everything that has to work across world nodes. [Server Architecture](Server-Architecture) explains the split.

| Tier | Systems |
|---|---|
| World server | Movement, combat, spells, AI, inventory, loot, quests, vendors, trade, professions |
| Realm server | Character list, parties, guilds, friends, chat channels, mail storage, storage of characters and pets |
| Client | Display, input, user interface |

Most content of these systems is [game data](Game-Data).

## Classes and levels

A character can learn several classes and switches between them. One class is active at a time.

- The *character level* determines the base values. It rises with experience.
- Every class has its own *class level* with its own experience. Kills and quests give class experience to the active class.
- Talents, spent attribute points and the action bar are stored per class.
- To switch, the player casts a class change spell outside of combat. The race has to allow the class.
- Quests can unlock further classes.

Documentation: [multi-class system](https://github.com/Kyoril/mmo/blob/develop/docs/multi_class_system.md). Source: [game_player_s.cpp](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_server/objects/game_player_s.cpp).

## Attributes and stats

Primary attributes such as Stamina are data. You can add or rename them without a code change. Classes define how attributes turn into health, mana, armor and attack power. Players receive attribute points and spend them freely per class.

![The character window](images/ui-character.jpg)
*The character window with equipment and stats.*

Creatures can use the same kind of formulas through [unit classes](https://github.com/Kyoril/mmo/blob/develop/docs/creature_stat_system.md). Schema: [attributes.proto](https://github.com/Kyoril/mmo/blob/develop/src/shared/proto_data/attributes.proto).

## Talents

Every class has talent trees, drawn as a constellation. A talent has one or more ranks, and each rank is a spell. A talent can require points in the tree and other talents. Talent points come from the class level.

![A talent tree](images/ui-talents.jpg)
*A talent tree.*

Schema: [talents.proto](https://github.com/Kyoril/mmo/blob/develop/src/shared/proto_data/talents.proto).

## Spells and auras

Every ability, item effect and passive bonus is a spell with one or more effects. Auras are effects that stay on a unit. The system supports cast times, channels, projectiles, area and cone targets, ground areas, procs, cooldowns, stacking rules and ranks.

- To make one, read [Creating a Spell](Creating-a-Spell).
- Source: [src/shared/game_server/spells](https://github.com/Kyoril/mmo/tree/develop/src/shared/game_server/spells).

## Combat and creature AI

Combat has auto attacks with main hand and off hand, spells, threat, dodge, block and critical hits. Resources are mana, rage and energy.

A creature runs a state machine with the states idle, alert, combat, reset and death. In combat it behaves as a melee fighter, a caster or a ranged fighter, and it chooses its target by threat. Bosses add [triggers or combat scripts](Server-Scripting).

- [Creature movement abilities](https://github.com/Kyoril/mmo/blob/develop/docs/creature_movement_abilities.md) describe which creatures can swim.
- [Unit spawns](https://github.com/Kyoril/mmo/blob/develop/docs/unit_spawns.md) describe respawn times and mixed spawns.
- Source: [src/shared/game_server/ai](https://github.com/Kyoril/mmo/tree/develop/src/shared/game_server/ai).

## Quests

Quests have up to four objectives: items, kills and object interactions. Exploration goals and escorts work through triggers. There are chains, time limits, repeatable, daily and weekly quests. The quest log holds 20 quests. The quest tracker shows the progress on the screen, and the maps show the area of an objective.

To make one, read [Creating a Quest](Creating-a-Quest).

## Loot

Loot tables consist of groups, and each group yields at most one item. A creature can combine several tables. In a party, the leader chooses the loot rule and the quality from which it applies:

| Rule | Behavior |
|---|---|
| Free For All | Every member who was near the kill can take anything |
| Round Robin | Corpses belong to the members in turn |
| Group Loot | Like Round Robin, but valuable items are rolled for with Need, Greed or Pass |
| Master Loot | The loot master hands out valuable items |

Documentation: [loot design](https://github.com/Kyoril/mmo/blob/develop/docs/loot_design.md). Source: [loot_instance.cpp](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_server/loot_instance.cpp).

## Inventory, vendors, bank, trade and mail

| System | What players can do | Source |
|---|---|---|
| Inventory | Use bags and equipment, split, move and sort items | [inventory.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_server/inventory.h) |
| Vendors | Buy, sell and buy back items. Stock can be limited. | [vendors.proto](https://github.com/Kyoril/mmo/blob/develop/src/shared/proto_data/vendors.proto) |
| Bank | Store items at a banker and buy more bag slots | [bank.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/bank.h) |
| Trade | Exchange items and money with another player | [trade_client.h](https://github.com/Kyoril/mmo/blob/develop/src/mmo_client/systems/trade_client.h) |
| Mail | Send text, money and up to 12 items from a mailbox, for a postage | [mail.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/mail.h) |

Every change of the inventory is a command object that the server validates first.

## Professions

A profession is a skill with a value and a list of recipes. Recipes are spells that use reagents and create items. Their color shows the difficulty and with it the chance to improve the skill. Trainers and items teach recipes.

Documentation: [professions](https://github.com/Kyoril/mmo/blob/develop/docs/professions.md).

## Pets

| Kind | Behavior |
|---|---|
| Temporary pet | Summoned by a spell, alone or as a swarm. Disappears after its duration. |
| Persistent pet | Stored with the character and bound to one class. The player can name and dismiss it and control it with a pet bar. Some creatures can be tamed. |

Documentation: [pets](https://github.com/Kyoril/mmo/blob/develop/docs/pets.md).

## Parties, guilds and friends

- **Party**: up to five players with shared loot rules. The party frame, the minimap and the world map show the members.
- **Guild**: roster, ranks, guild chat and a message of the day. Members see each other on the maps.
- **Friends**: a friend list with invitations and online status.
- **Chat**: say, yell, whisper, party, guild and channels, with item links.

Guilds and friends are [realm modules](https://github.com/Kyoril/mmo/tree/develop/src/realm_server/modules). An operator can switch these modules off while the realm runs.

## World map

The world map is one continuous map from the whole continent down to single buildings. The painted map changes into minimap tiles when you zoom in. It shows zone names, quest areas, party and guild members.

Documentation: [world map](https://github.com/Kyoril/mmo/blob/develop/docs/world-map.md).

## Dungeons and world shards

- A dungeon map creates its own instance per group. The group stays bound to it, and the leader can reset it when nobody is inside. Encounters, instance variables and doors are controlled by [triggers](Server-Scripting).
- A map of the open world can run in several parallel copies, called shards. The realm assigns players and keeps groups together. With one shard per map, which is the default for deployments, all players share the same world.

Documentation: [world shards](https://github.com/Kyoril/mmo/blob/develop/docs/world-shards.md).

## Cutscenes

A cutscene is a camera flight with sounds and subtitles. It plays for new characters or when a trigger starts it. The character is protected while it runs, and the server sends the player what the camera sees.

Documentation: [cutscenes](https://github.com/Kyoril/mmo/blob/develop/docs/cutscenes.md).

## Emotes

| Kind | Example |
|---|---|
| One-shot | A wave with a chat line |
| Pose | Sitting or sleeping |
| Mood | A face expression over the normal animation |
| Pose variants | Different ways to stand, sit or sleep |

Some emotes are known from the start, others are unlocked by quests or spells. Schema: [emotes.proto](https://github.com/Kyoril/mmo/blob/develop/src/shared/proto_data/emotes.proto).

## Gliding and dashing

Characters who know the respective spells can open a glider while they fall and can dash. Both use *Vigor*, a resource that refills on the ground and out of combat. Area triggers can be updrafts that lift a glider. Gliders are items with their own stats, such as speed and turn rate.

Source: [traversal.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/traversal.h) and [glide_rules.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_server/movement/glide_rules.h).

## Environment

![Path through a valley with a lantern and an inn](images/world-valley.jpg)
*A valley in the sample game.*

- The time of day is the same for the whole realm. Triggers can react to it, for example with a day and night routine for a town.
- Water has a depth. Deep water makes characters swim.
- [Campfires and other hazards](https://github.com/Kyoril/mmo/blob/develop/docs/campfires.md) hurt players who stand in them.
- [World objects](https://github.com/Kyoril/mmo/blob/develop/docs/world_object_usability_system.md) such as chests, doors, mailboxes and quest objects can require a quest or a lock skill.

## See also

- [Server Architecture](Server-Architecture)
- [Game Data](Game-Data)
- [Server Scripting](Server-Scripting)
- [Creating a Spell](Creating-a-Spell)
- [Codebase Overview](Codebase-Overview)
