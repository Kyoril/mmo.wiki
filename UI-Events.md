This page lists every event that the game client raises for the Lua scripts of its interface, with its arguments and the moment it fires. It is for contributors who write or change UI scripts. For the functions that you call in a handler, see [UI Lua API](UI-Lua-API).

## Contents

- [How events work](#how-events-work)
- [Register for an event](#register-for-an-event)
- [Example: warn about low health](#example-warn-about-low-health)
- [Login and character screens](#login-and-character-screens)
- [Player](#player)
- [Units](#units)
- [Casting, spells and combat](#casting-spells-and-combat)
- [Professions](#professions)
- [Items and inventory](#items-and-inventory)
- [Loot](#loot)
- [Vendor, trainer and bank](#vendor-trainer-and-bank)
- [Trade](#trade)
- [Mail](#mail)
- [Quests and gossip](#quests-and-gossip)
- [Chat, channels and emotes](#chat-channels-and-emotes)
- [Party](#party)
- [Friends](#friends)
- [Guild](#guild)
- [Pets](#pets)
- [World and system](#world-and-system)
- [Messages for the player](#messages-for-the-player)

## How events work

The C++ code calls `FrameManager::TriggerLuaEvent` with an event name and arguments. The frame manager then calls the handler of each frame that has registered for this name.

```mermaid
flowchart LR
    A["Server packet or<br/>client action"] --> B["Client system updates<br/>its data"]
    B --> C["TriggerLuaEvent<br/>(name, arguments)"]
    C --> D{"Frames registered<br/>for this name?"}
    D -->|"none"| E["Nothing happens"]
    D -->|"yes"| F["handler(self, arguments)<br/>for each frame"]
    F --> G["Handler reads the state<br/>with Lua functions"]
```

- An event tells you that something changed. Many events have no arguments, and the handler reads the new state with functions such as `GetUnit` or `GetNumLootItems`.
- Hidden frames receive events too.
- Event names are case-sensitive.
- An error in a handler is written to the log. The other handlers still run.
- The login screens and the in-game interface are loaded separately. An event reaches only the frames of the interface that is loaded.

## Register for an event

Call `RegisterEvent` in the `OnLoad` handler of a frame. The layout file runs the function of the script file:

```xml
<Script file="PlayerFrame.lua" />

<Frame name="PlayerFrame" parent="GameParent">
	<Scripts>
		<OnLoad>
			return function(self)
				PlayerFrame_OnLoad(self);
			end
		</OnLoad>
	</Scripts>
</Frame>
```

The script file registers the handlers:

```lua
function PlayerFrame_OnLoad(self)
	self:RegisterEvent("PLAYER_ENTER_WORLD", PlayerFrame_OnEnterWorld);
	self:RegisterEvent("PLAYER_HEALTH_CHANGED", PlayerFrame_Update);
	self:RegisterEvent("COMBAT_MODE_CHANGED", function(self, inCombat)
		-- inCombat is the first argument of the event
	end);
end
```

| Rule | Detail |
|---|---|
| First argument | The frame itself. The arguments in the tables below follow it. |
| One handler per frame and event | A second `RegisterEvent` for the same name replaces the first handler. |
| No XML element for events | Events are registered from Lua only. The elements inside `<Scripts>` are [frame script handlers](UI-Lua-API#frame-script-handlers). |
| No way to unregister | Lua has no function for it. Return early in the handler instead. |

## Example: warn about low health

This handler prints a line to the chat window when your health falls below 20 percent.

```lua
local wasLow = false;

local function LowHealth_Update(self)
	local player = GetUnit("player");
	if player == nil or player:GetMaxHealth() <= 0 then
		return;
	end

	local isLow = player:IsAlive() and player:GetHealth() / player:GetMaxHealth() < 0.2;
	if isLow and not wasLow then
		ChatFrame:AddMessage(Localize("LOW_HEALTH_WARNING"), 1.0, 0.2, 0.2);
	end
	wasLow = isLow;
end

function LowHealth_OnLoad(self)
	self:RegisterEvent("PLAYER_HEALTH_CHANGED", LowHealth_Update);
	self:RegisterEvent("PLAYER_ENTER_WORLD", LowHealth_Update);
end
```

Add `LOW_HEALTH_WARNING` to the `Localization.txt` of every locale.

## Login and character screens

| Event | Arguments | Fires when |
|---|---|---|
| `GLUE_SCENE_READY` | - | The login interface is loaded. |
| `GLUE_KEY_DOWN` | `key: number, isRepeat: boolean` | A key is pressed on the login screens. |
| `LOGIN_CONNECT` | - | A connection attempt to the login server starts. |
| `AUTH_SUCCESS` | - | The login server accepts the login. |
| `AUTH_FAILED` | `result: number` | The login server rejects the login, or the connection fails. The value is an `auth_result` of [auth_protocol.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/auth_protocol/auth_protocol.h). |
| `REALM_LIST` | - | The realm list was updated. Read it with `loginConnector:GetRealms()`. |
| `CONNECTING_TO_REALM` | - | The client connects to the last used realm by itself. |
| `REALM_AUTH_SUCCESS` | - | The realm accepts the session. |
| `REALM_AUTH_FAILED` | `result: number` | The realm rejects the session. The value is an `auth_result` of [game_protocol.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/game_protocol.h). |
| `REALM_DISCONNECTED` | `kickReason: number or nothing` | The realm connection is lost, also in the game. The reason is present when the realm ended the session on purpose. See the values below. |
| `GLUE_REALM_DISCONNECTED` | `kickReason: number or nothing` | The login interface was loaded after the realm connection was lost in the game. |
| `ACCOUNT_KICKED` | `reason: number` | The login server ends the session. |
| `REQUEST_CHAR_LIST` | `reason: string or nothing` | The client returns from the world to the character screen. The reason is `"WORLD_SERVER_DOWN"` or `"WORLD_CONNECTION_LOST"`, and missing after a normal logout. |
| `CHAR_LIST` | - | The character list was updated. |
| `CHAR_CREATION_FAILED` | `result: number` | The realm answers a character creation. The value is a `char_create_result` of [game_protocol.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/game_protocol.h). |
| `ENTER_WORLD_REQUESTED` | - | Enter was pressed on the character screen, or the console asked to enter the world. The script decides whether to call `EnterWorld()`. |
| `LOGIN_QUEUE_STATUS` | `position: number` | The place in the login queue changed. |
| `LOGIN_QUEUE_READY` | - | A place is free. The waiting character is selected. |

Kick reasons: 0 the account logged in somewhere else, 1 the account was banned, 2 the realm is shutting down.

## Player

These events concern your own character.

| Event | Arguments | Fires when |
|---|---|---|
| `PLAYER_ENTER_WORLD` | - | Your character appears in the world, also after a map change, and when the interface is loaded again. |
| `PLAYER_HEALTH_CHANGED` | - | Health or maximum health changed, or predicted regeneration added a whole point. |
| `PLAYER_POWER_CHANGED` | - | Mana, rage or energy changed, or predicted regeneration added a whole point. |
| `PLAYER_VIGOR_CHANGED` | - | Vigor changed. Limited to 10 times per second. |
| `PLAYER_DEAD` | - | Your character is dead, or enters the world dead. |
| `REVIVE_REQUEST` | `casterName: string` | Another player offers to revive you. Answer with `AcceptRevive` or `DeclineRevive`. The name is empty when the caster is out of sight. |
| `PLAYER_XP_CHANGED` | - | Experience changed. |
| `PLAYER_LEVEL_CHANGED` | - | The level value changed. |
| `PLAYER_LEVEL_UP` | `newLevel: number, health: number, mana: number, talentPoints: number, attributePoints: number` | Your character gained a level. The numbers after the level are gains. Read attribute gains with `GetLevelUpAttributeGain`. |
| `PLAYER_ATTRIBUTES_CHANGED` | - | Attributes, combat values or free attribute points changed. |
| `PLAYER_KNOWN_CLASSES_CHANGED` | - | The list of known classes, the active class or class experience changed. |
| `PLAYER_TALENT_UPDATE` | - | Talents or talent points changed. |
| `PLAYER_MODEL_CHANGED` | - | The display model changed. |
| `PLAYER_TARGET_CHANGED` | - | The target changed or was cleared. |
| `PLAYER_AURA_UPDATE` | - | Your auras changed. |
| `COMBAT_MODE_CHANGED` | `inCombat: boolean` | Your character enters or leaves combat. |
| `MONEY_CHANGED` | - | Your money changed. |
| `TIME_PLAYED_UPDATED` | `seconds: number` | The answer to `RequestTimePlayed` arrived. |

## Units

`unit` is a [unit name](UI-Lua-API#unit-names). Compare it in the handler, because each event serves several units.

| Event | Arguments | Fires when |
|---|---|---|
| `UNIT_HEALTH_UPDATED` | `unit: string` | Health changed. Units: `"target"`, `"pet"`, `"party1"` to `"party4"`. |
| `UNIT_POWER_UPDATED` | `unit: string` | Power changed. Same units. |
| `UNIT_LEVEL_UPDATED` | `unit: string` | The level changed. Same units. |
| `UNIT_AURA_UPDATED` | `unit: string` | The auras of the target changed. Always `"target"`. |
| `UNIT_NAME_UPDATE` | `unit: string` | A name arrived from the server or changed. Units: `"player"`, `"target"`, `"pet"`, `"party1"` to `"party4"`. |

> [!NOTE]
> Your own health, power and level have their own events in the [Player](#player) section.

## Casting, spells and combat

| Event | Arguments | Fires when |
|---|---|---|
| `PLAYER_SPELL_CAST_START` | `spell: Spell, castTime: number` | The server confirms the start of your cast. The time is in milliseconds. |
| `PLAYER_SPELL_CAST_FINISH` | `succeeded: boolean` | Your cast ended. |
| `PLAYER_SPELL_CAST_FAILED` | `errorKey: string` | A cast failed, on the client or on the server. The argument is a localization key such as `SPELL_CAST_FAILED_OUT_OF_RANGE`. |
| `PLAYER_CHANNEL_START` | `spell: Spell, duration: number` | You start to channel a spell. The time is in milliseconds. |
| `PLAYER_CHANNEL_STOP` | - | The channelled spell ended or was interrupted. |
| `PLAYER_SPELLS_CHANGED` | - | The spell list arrived, or a spell was unlearned. |
| `SPELL_LEARNED` | `spellName: string` | You learned a spell. The name is localized. |
| `SPELL_COOLDOWN_STARTED` | `spellId: number, duration: number` | A cooldown starts. The id is 0 for the global cooldown. The time is in milliseconds. |
| `SPELL_COOLDOWN_ENDED` | `spellId: number` | A cooldown ended. The id is 0 for the global cooldown. |
| `SPELL_MOD_CHANGED` | `modOp: number` | A spell modifier changed. Refresh tooltips. The value is a `spell_mod_op` of [spell.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/spell.h). |
| `ACTION_BAR_CHANGED` | - | The content of the action bar changed, or item data for it arrived. |
| `ATTACK_SWING_ERROR` | `errorKey: string` | Your automatic attack cannot hit. Repeats while the cause lasts. The keys start with `ATTACK_SWING_`, except `SPELL_CAST_FAILED_LINE_OF_SIGHT`. |
| `PLAYER_ATTACK_STOP` | - | Your automatic attack stopped. |
| `DAMAGE_DONE` | `sourceGuid: number, sourceName: string, targetGuid: number, targetName: string, amount: number, kind: string` | You or your pet dealt damage. `kind` is `"MELEE"`, `"SPELL"`, `"NON_SPELL"` or `"PERIODIC"`. |

## Professions

| Event | Arguments | Fires when |
|---|---|---|
| `TRADE_SKILLS_CHANGED` | - | The list of professions arrived, or a profession spell was learned or unlearned. |
| `TRADE_SKILL_UPDATE` | `skillId: number` | The data of one profession changed. |
| `TRADE_SKILL_INCREASED` | `skillId: number, value: number` | A profession skill went up. |

## Items and inventory

`itemQuality` uses the values of `ItemHandle:GetQuality()`.

| Event | Arguments | Fires when |
|---|---|---|
| `INVENTORY_CHANGED` | - | An inventory slot changed. |
| `EQUIPMENT_CHANGED` | - | The equipment changed. |
| `ITEM_COUNT_CHANGED` | - | An item was added, changed or removed. |
| `ITEM_RECEIVED` | `itemName: string, itemId: number, itemQuality: number, amount: number` | You received an item in another way than by loot or crafting. |
| `ITEM_CREATED` | `itemName: string, itemId: number, itemQuality: number, amount: number` | You created an item. |
| `MEMBER_ITEM_RECEIVED` | `playerName: string, itemName: string, itemId: number, itemQuality: number, amount: number` | The same for a party member. |
| `MEMBER_ITEM_CREATED` | `playerName: string, itemName: string, itemId: number, itemQuality: number, amount: number` | A party member created an item. |

## Loot

Loot slots are 1-based.

| Event | Arguments | Fires when |
|---|---|---|
| `LOOT_OPENED` | - | The loot of an object arrived, with all item data. |
| `LOOT_SLOT_CLEARED` | `slot: number` | A loot slot was emptied. |
| `LOOT_CLOSED` | - | Looting ended. |
| `LOOT_MONEY_NOTIFY` | `amount: number` | You received money from loot. |
| `LOOT_ITEM_RECEIVED` | `itemName: string, itemId: number, itemQuality: number, amount: number` | You looted an item. |
| `MEMBER_LOOT_ITEM_RECEIVED` | `playerName: string, itemName: string, itemId: number, itemQuality: number, amount: number` | A party member looted an item. |
| `START_LOOT_ROLL` | `rollId: number, itemId: number, rollTime: number, itemName: string, itemQuality: number, displayId: number` | A roll for an item starts. The time is in milliseconds. Answer with `ConfirmLootRoll`. |
| `LOOT_ROLL_RESULT` | `vote: number, roll: number, playerName: string, itemName: string, itemQuality: number, itemId: number` | A party member voted or rolled. Votes: 0 pass, 1 need, 2 greed. |
| `LOOT_ROLL_WON` | `rollId: number, itemId: number, roll: number, vote: number, itemName: string, itemQuality: number, winnerName: string` | A player won the roll. |
| `LOOT_ROLL_ALL_PASSED` | `rollId: number, itemId: number` | Everyone passed. |

## Vendor, trainer and bank

| Event | Arguments | Fires when |
|---|---|---|
| `VENDOR_SHOW` | - | The goods of a vendor arrived, with all item data. |
| `VENDOR_BUYBACK_UPDATE` | - | The list of items that you can buy back changed. |
| `VENDOR_CLOSED` | - | The vendor was closed. |
| `TRAINER_SHOW` | - | The offer of a trainer arrived. |
| `TRAINER_UPDATE` | - | The trainer list must be refreshed after a purchase attempt. |
| `TRAINER_BUY_SUCCEEDED` | `spellId: number` | You learned a spell from the trainer. |
| `TRAINER_BUY_ERROR` | `error: number` | The purchase failed: 0 level too low, 1 not enough money, 2 wrong class, 3 profession skill too low. |
| `TRAINER_CLOSED` | - | The trainer was closed. |
| `BANK_SHOW` | - | A banker opened your bank. |
| `BANK_SLOTS_CHANGED` | - | You bought a bank bag slot. |
| `BANK_CLOSED` | - | The bank was closed. |

## Trade

| Event | Arguments | Fires when |
|---|---|---|
| `TRADE_REQUEST` | `playerName: string` | A player asks to trade. |
| `TRADE_REQUEST_RESULT` | `result: number` | Your request was answered. The value is a `trade_result` of [game_protocol.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/game_protocol.h). |
| `TRADE_SESSION_OPENED` | `playerName: string` | The trade starts. |
| `TRADE_UPDATE` | - | An offered item or the offered money changed. |
| `TRADE_ACCEPT_UPDATE` | `myAccepted: boolean, otherAccepted: boolean` | A side accepted or withdrew its acceptance. |
| `TRADE_SESSION_CLOSED` | `reason: number` | The trade ended: 0 completed, 1 cancelled, 2 too far away, 3 death, 4 hostile, 5 disconnected. |

## Mail

| Event | Arguments | Fires when |
|---|---|---|
| `MAILBOX_SHOW` | - | You opened a mailbox. |
| `MAILBOX_CLOSED` | - | The mailbox was closed. |
| `MAIL_LIST_UPDATED` | - | The mail list arrived, or item data for an attachment arrived. |
| `MAIL_SENT` | - | Your mail was accepted. Errors arrive as `GAME_ERROR`. |
| `MAIL_NOTIFY` | - | The number of unread mails arrived. Read it with `GetUnreadMailCount`. |

## Quests and gossip

| Event | Arguments | Fires when |
|---|---|---|
| `GOSSIP_SHOW` | - | An NPC shows a menu without quests. |
| `GOSSIP_CLOSED` | - | The menu was closed. |
| `QUEST_GREETING` | - | An NPC shows a list with quests. |
| `QUEST_DETAIL` | - | A new quest is offered. Fires again when data for its reward items arrives. |
| `QUEST_REQUEST_ITEMS` | - | The NPC asks for quest items. |
| `QUEST_OFFER_REWARDS` | - | The NPC offers the rewards. Fires again when data for the reward items arrives. |
| `QUEST_FINISHED` | - | The quest dialog was closed. |
| `QUEST_ACCEPTED` | `title: string` | You accepted a quest. |
| `QUEST_ABANDONED` | `title: string` | You abandoned a quest. |
| `QUEST_REWARDED` | `title: string, xp: number, money: number` | You completed a quest. |
| `QUEST_LOG_UPDATE` | - | The quest log, a counter or the active class changed, or quest data arrived. |

## Chat, channels and emotes

| Event | Arguments | Fires when |
|---|---|---|
| `CHAT_MSG_SAY` | `playerName: string, message: string` | A player says something nearby. |
| `CHAT_MSG_YELL` | `playerName: string, message: string` | A player yells. |
| `CHAT_MSG_EMOTE` | `playerName: string, message: string` | A player writes a custom emote. |
| `CHAT_MSG_TEXT_EMOTE` | `message: string` | A player performs an emote. The message is a whole sentence. |
| `CHAT_MSG_PARTY` | `playerName: string, message: string` | A party message arrives. |
| `CHAT_MSG_RAID` | `playerName: string, message: string` | A raid message arrives. |
| `CHAT_MSG_GUILD` | `playerName: string, message: string` | A guild message arrives. |
| `CHAT_MSG_WHISPER` | `playerName: string, message: string` | You receive a whisper. |
| `CHAT_MSG_WHISPER_INFORM` | `playerName: string, message: string` | You sent a whisper. The name is the receiver. |
| `CHAT_MSG_CHANNEL` | `localId: number, channelName: string, playerName: string, message: string` | A channel message arrives. |
| `CHAT_MSG_SYSTEM` | `message: string` | A system message arrives, from the server or from the client. |
| `CHAT_MSG_UNIT_SAY` | `unitName: string, message: string` | An NPC says something. |
| `CHAT_MSG_UNIT_YELL` | `unitName: string, message: string` | An NPC yells. |
| `CHAT_MSG_UNIT_EMOTE` | `unitName: string, message: string` | An NPC performs an emote. |
| `CHANNEL_LIST_UPDATE` | - | The list of joined channels changed. |
| `CHANNEL_NOTIFY` | `type: number, localId: number, channelName: string` | A channel request was answered: 0 joined, 1 left, 2 no such channel, 3 already a member. |
| `EMOTES_CHANGED` | - | The list of known emotes changed. |
| `EMOTE_LEARNED` | `emoteId: number, name: string` | You learned an emote. |
| `RANDOM_ROLL_RESULT` | `playerName: string, min: number, max: number, result: number` | A player used `RandomRoll`. |
| `MOTD` | `message: string` | The message of the day of the realm arrives. |
| `HYPERLINK_CLICKED` | see below | The text of a frame contains a link, and you click it. |

`HYPERLINK_CLICKED` differs from the other events. Only the clicked frame receives it, and the first argument depends on the class of the frame:

| Frame | Handler arguments |
|---|---|
| `ScrollingMessageFrame`, `TextField` | `self, linkType: string, payload: string` |
| Other frames that show text | `linkType: string, payload: string`, without the frame |

## Party

| Event | Arguments | Fires when |
|---|---|---|
| `PARTY_INVITE_REQUEST` | `playerName: string` | A player invites you. |
| `PARTY_INVITE_SENT` | `playerName: string` | Your invitation was sent. |
| `PARTY_INVITE_DECLINED` | `playerName: string` | A player declined your invitation. |
| `PARTY_COMMAND_RESULT` | `result: number, playerName: string` | A party command failed. The value is a `party_result` of [group.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/group.h). |
| `PARTY_MEMBERS_CHANGED` | - | The member list was updated. |
| `PARTY_MEMBER_JOINED` | `playerName: string` | A member joined. |
| `PARTY_MEMBER_LEFT` | `playerName: string` | A member left. |
| `PARTY_LEADER_CHANGED` | `playerName: string` | The party has a new leader. |
| `PARTY_LOOT_METHOD_CHANGED` | - | The loot method, the master looter or the threshold changed. |
| `PARTY_LEFT` | - | You left the party. |
| `PARTY_DISBANDED` | - | The party was dissolved. |
| `PARTY_PING` | `x: number, y: number, z: number` | A ping at a world position arrives. |
| `PARTY_PING_UNIT` | `targetGuid: number` | A ping on a unit arrives. |
| `INSTANCE_RESET_RESULT` | `result: number, mapName: string` | The answer to `ResetInstances`: 0 reset, 1 players are inside, 2 you block the reset, 3 you are not the leader, 4 nothing to reset. |

## Friends

| Event | Arguments | Fires when |
|---|---|---|
| `FRIEND_INVITE` | `playerName: string` | A player sends you a friend request. |
| `FRIEND_LIST_UPDATE` | - | The friend list was updated. |
| `FRIEND_STATUS_CHANGE` | `playerName: string, online: boolean` | A friend goes online or offline. |
| `FRIEND_COMMAND_RESULT` | `result: number, playerName: string` | A friend command was answered. The value is a `friend_command_result` of [game_protocol.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/game_protocol.h). |

## Guild

| Event | Arguments | Fires when |
|---|---|---|
| `GUILD_INVITE_REQUEST` | `playerName: string, guildName: string` | A player invites you. |
| `GUILD_INVITE_SENT` | `playerName: string` | Your invitation was sent. |
| `GUILD_INVITE_DECLINED` | `playerName: string` | A player declined your invitation. |
| `GUILD_COMMAND_RESULT` | `result: number, playerName: string` | A guild command failed. The value is a `guild_command_result` of [game_protocol.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/game_protocol.h). |
| `GUILD_LEFT` | - | You left the guild. |
| `GUILD_REMOVED` | `playerName: string` | You were removed from the guild. The argument is the name of the member who removed you. |
| `GUILD_ROSTER_UPDATE` | - | The guild data or the member list was updated. |
| `GUILD_EVENT` | `event: string, arg1: string or nil, arg2: string or nil, arg3: string or nil` | Something happened in the guild. |

`event` is one of `"PROMOTION"`, `"DEMOTION"`, `"MOTD"`, `"JOINED"`, `"LEFT"`, `"REMOVED"`, `"LEADER_CHANGED"`, `"DISBANDED"`, `"LOGGED_IN"` and `"LOGGED_OUT"`. The number of additional arguments depends on it.

## Pets

The pet also uses the [unit events](#units) with `"pet"`.

| Event | Arguments | Fires when |
|---|---|---|
| `PET_CHANGED` | - | A pet appeared, disappeared or changed its data. |
| `PET_SPELLS_CHANGED` | - | The pet spells changed, or a pet cooldown started. |
| `PET_XP_UPDATE` | - | The experience of the pet changed. |
| `PET_RESULT` | `errorKey: string` | A pet command failed. The argument is a localization key. |

## World and system

| Event | Arguments | Fires when |
|---|---|---|
| `ZONE_CHANGED` | - | You entered another zone or sub-zone. Read it with `GetZoneText` and `GetSubZoneText`. |
| `GAME_TIME_UPDATED` | `hour: number, minute: number, second: number, speed: number` | The server sent the time of the game world. |
| `HOVERED_OBJECT_CHANGED` | - | Another unit or object is under the mouse, or none. |
| `CUTSCENE_STARTED` | `cutsceneId: number` | A cutscene starts. |
| `CUTSCENE_ENDED` | `cutsceneId: number, reason: number` | A cutscene ended: 0 finished, 1 skipped, 2 cancelled by the server. |
| `WORLD_NOTICE` | `notice: number` | 0 the world of your group is full, 1 you changed worlds too often to follow your group now. |
| `SUBSYSTEM_STATUS_CHANGED` | `name: string, available: boolean` | The server switched a [subsystem](UI-Lua-API#bug-reports-and-subsystems) on or off. |
| `BUG_REPORT_RESULT` | `result: string` | The answer to `SubmitBugReport`: `"ACCEPTED"`, `"RATE_LIMITED"`, `"TOO_LARGE"`, `"DISABLED"` or `"INVALID"`. |

## Messages for the player

These events ask the interface to show a message.

| Event | Arguments | Fires when |
|---|---|---|
| `UI_ERROR_MESSAGE` | `key: string` | An inventory, action bar or quest log action failed. The argument is a localization key, such as `QUEST_LOG_FULL`. |
| `GAME_ERROR` | `key: string` | A loot, mail, bank, glider or spell action failed. The argument is a localization key, such as `ERR_TOO_FAR_AWAY_TO_LOOT`. |
| `UI_INFO_MESSAGE` | `text: string` | A quest objective made progress. The text is ready to show. |

## See also

- [UI Lua API](UI-Lua-API): functions and classes for the handlers
- [Frame UI](Frame-UI): layouts, templates and frame types
- [Input Bindings](Input-Bindings): react to keys instead of events
- [Client Architecture](Client-Architecture): the client systems that raise these events
- [Network Protocol](Network-Protocol): the packets behind most events
