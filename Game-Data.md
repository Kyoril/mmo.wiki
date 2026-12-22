Game data is all static content that is not an asset: spells, items, creatures, quests, maps and more. This page explains where the data is stored, how it moves from the editor to the servers and the client, and what to consider when you change it. It is for content creators and for developers who add new fields.

## How it works

Every data type has a schema in Protocol Buffers format in [src/shared/proto_data](https://github.com/Kyoril/mmo/tree/develop/src/shared/proto_data). The editor reads and writes one binary `.data` file per type. All files together form a *project*.

```mermaid
flowchart LR
    Schema["Schemas<br/>src/shared/proto_data"] --> Editor
    Editor["Game editor"] -->|"Save All"| Project["Project<br/>data/editor/data"]
    Editor -->|"Export to Client"| ClientDB["Client database<br/>data/client/ClientDB"]
    Project --> Realm["Realm server"]
    Project --> World["World server"]
    ClientDB --> Client["Game client"]
    World -.->|"Items, quests, creatures, objects"| Client
```

The servers load the project at startup. The client has its own copy of the types that it needs for display. It does not have a copy of items, quests, creatures and objects; the server sends their details when the client asks for them.

## Repositories

The data lives in two submodules:

| Submodule | Repository | Content |
|---|---|---|
| `data/editor` | [mmo-editor-data](https://github.com/Kyoril/mmo-editor-data) | The project (`data`) and server navigation data (`nav`) |
| `data/client` | [mmo-data](https://github.com/Kyoril/mmo-data) | Assets, user interface, localization and the client database (`ClientDB`) |

`project.txt` in the project folder lists the data types and their file names.

## Save and export

1. Edit entries in the [game editor](Game-Editor).
2. Select **Save All**. This writes the project.
3. Select **Export to Client** if you changed a type that the client uses. The table below shows which types these are.
4. Restart the realm server and the world server, because they read the data at startup. Restart the client after an export.

> [!TIP]
> If the server knows a new spell but the client shows nothing or an old text, the export is missing.

## Main data types

| Type | Schema | Client copy | Content |
|---|---|---|---|
| Spells | `spells.proto` | Yes | Spells, abilities, passive effects, recipes |
| Spell visualizations | `spell_visualizations.proto` | Yes | Animations, sounds and effects of spells |
| Classes, races | `classes.proto`, `races.proto` | Yes | Playable classes and races |
| Attributes | `attributes.proto` | Yes | Primary attributes such as Stamina |
| Talents | `talents.proto`, `talent_tabs.proto` | Yes | Talent trees |
| Skills | `skills.proto` | Yes | Professions and their recipe categories |
| Items | `items.proto` | No | Items and their stats |
| Creatures | `units.proto` | No | Creatures and NPCs |
| Unit classes | `unit_classes.proto` | No | Stat formulas for creatures |
| Objects | `objects.proto` | No | Chests, doors and other usable objects |
| Quests | `quests.proto` | No | Quests |
| Gossip menus | `gossip_menus.proto` | No | NPC dialogs |
| Vendors, trainers | `vendors.proto`, `trainers.proto` | No | Item and spell lists |
| Loot | `unit_loot.proto`, `loot_entry.proto` | No | Loot tables |
| Triggers | `triggers.proto` | No | Scripted behavior, see [Server Scripting](Server-Scripting) |
| Conditions | `conditions.proto` | No | Requirements for gossip menus and loot |
| Maps | `maps.proto` | Yes | Maps with their spawns |
| Area triggers | `area_triggers.proto` | Yes | Volumes that react to players |
| Zones | `zones.proto` | Yes | Zones and sub zones |
| Factions | `factions.proto`, `faction_templates.proto` | Yes | Who is friendly or hostile to whom |
| Emotes, cutscenes, sounds | `emotes.proto`, `cutscenes.proto`, `sounds.proto` | Yes | Emotes, camera flights, sound entries |

## Localized text

Texts have two sources:

| Text | Location |
|---|---|
| User interface | `data/client/Locales/<locale>/Localization.txt` |
| Names and descriptions of game data | In the data entry itself |

In game data, the plain field holds the English text. A repeated field with the suffix `_loc` holds the translations:

```protobuf
required string name = 2;
repeated LocalizedString name_loc = 200;
```

If a translation is missing, the English text is used. To translate in bulk, use the editor's **Localization** menu: **Export Translations...** writes a JSON file, and **Import Translations...** reads it back and saves the project.

## Add a field to a schema

1. Add the field as `optional` with a new field number to the schema in `src/shared/proto_data`. Never reuse or change a number, because existing files depend on it.
2. If the client needs the field, add it with the same number and type to the mirrored schema in [src/shared/client_data](https://github.com/Kyoril/mmo/tree/develop/src/shared/client_data). The export copies the files byte by byte, so both schemas have to agree. The client ignores fields that its schema does not have.
3. Rebuild the editor, the servers and the client.
4. Add an input for the field to the data editor in [src/mmo_edit/editor_windows](https://github.com/Kyoril/mmo/tree/develop/src/mmo_edit/editor_windows).

A field that the servers send to the client also changes the network protocol. See [Network Protocol](Network-Protocol).

## Work with git

The `.data` files are binary. Git cannot merge them.

- Pull both submodules before you start to edit.
- Do not edit the same data type on two branches at the same time. If it happens, keep one version and repeat the smaller change in the editor.
- Commit in the submodule first, then commit the new submodule reference in the main repository.
- Commit `data/editor` and `data/client` together when you exported data. Otherwise server and client disagree.

## See also

- [Game Editor](Game-Editor)
- [Creating a Spell](Creating-a-Spell)
- [Creating a Quest](Creating-a-Quest)
- [Server Scripting](Server-Scripting)
- [Codebase Overview](Codebase-Overview)
