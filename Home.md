
---

## `WIKI.md`

```markdown
# AruLib Wiki

Welcome to the AruLib wiki! This documentation provides details on the backported and stubbed APIs, how to extend the library, and guidelines for porting addons from Retail to WoW 3.3.5

## Table of Contents

- [Home](#home)
- [Installation](#installation)
- [API Reference – Backported](#api-reference--backported)
- [API Reference – Stubbed](#api-reference--stubbed)
- [How to Extend AruLib](#how-to-extend-arulib)
- [Porting Guide: Retail to Wrath](#porting-guide-retail-to-wrath)
- [FAQ](#faq)
- [Contributing](#contributing)

---

## Home

AruLib is a compatibility library that aims to bridge the gap between Retail WoW (Midnight) and Wrath of the Lich King (3.3.5). It provides real implementations for APIs that can be emulated in Lua and safe stubs for APIs that cannot.

The library is designed to be lightweight and modular. Addons can opt in by depending on AruLib and using the backported functions directly.

---

## Installation

1. Copy the `AruLib` folder into `World of Warcraft\Interface\AddOns\`.
2. Ensure LibStub is available (or remove the LibStub dependency in `AruLib.toc` and manually set up the global).
3. In your addon's `.toc`, add:
4. Use the APIs in your Lua files.

---

## API Reference – Backported

These functions are fully implemented and can be used safely.

### C_Timer

| Function | Description |
|----------|-------------|
| `C_Timer.After(seconds, callback, arg)` | Schedules a one-time callback after `seconds`. Returns a timer ID. |
| `C_Timer.Cancel(timerId)` | Cancels a timer created by `After`. Returns `true`. |
| `C_Timer.NewTimer(seconds, callback, arg)` | Returns a timer object with a `Cancel` method. |
| `C_Timer.NewTicker(seconds, callback, arg)` | Returns a ticker object that repeats every `seconds`. Has a `Cancel` method. |

### String

| Function | Description |
|----------|-------------|
| `string.split(sep)` | Splits a string into a table by separator. Empty separator splits into characters. |
| `string.trim()` | Removes leading/trailing whitespace. |
| `string.join(sep, ...)` | Joins arguments into a string with `sep` between them. |

### Table

| Function | Description |
|----------|-------------|
| `table.wipe(t)` | Removes all keys from a table. Returns the table. |
| `table.clone(t, deep)` | Creates a shallow or deep copy of a table. |
| `table.contains(t, value)` | Returns `true` if `value` is present as a value. |
| `table.getn(t)` | Alias for `#t`. |
| `table.unpack(t)` | Alias for global `unpack`. |

### Math

| Function | Description |
|----------|-------------|
| `math.round(num, decimals)` | Rounds a number to a specified number of decimal places. |

### C_Item

| Function | Description |
|----------|-------------|
| `C_Item.GetItemInfo(item)` | Wrapper around `GetItemInfo`. Accepts item ID or item link. |
| `C_Item.GetItemIcon(item)` | Returns the item icon texture path. |
| `C_Item.GetItemQualityColor(quality)` | Returns a table with `r`, `g`, `b`, and `colorStr`. |

### C_Spell

| Function | Description |
|----------|-------------|
| `C_Spell.GetSpellInfo(spell)` | Wrapper around `GetSpellInfo`. Accepts spell ID or spell link. |

### C_Container

| Function | Description |
|----------|-------------|
| `C_Container.GetContainerNumSlots(bagID)` | Returns the number of slots in a container. |
| `C_Container.GetContainerItemInfo(bagID, slot)` | Returns item info for a container slot. |

### C_CurrencyInfo

| Function | Description |
|----------|-------------|
| `C_CurrencyInfo.GetCurrencyListInfo(index)` | Returns a formatted table with currency info. |

### C_AddOns

| Function | Description |
|----------|-------------|
| `C_AddOns.GetAddOnInfo(index)` | Returns addon info from `GetAddOnInfo`. |
| `C_AddOns.GetNumAddOns()` | Returns the number of installed addons. |
| `C_AddOns.IsAddOnLoaded(index)` | Checks if an addon is loaded. |

### AuraUtil

| Function | Description |
|----------|-------------|
| `AuraUtil.ForEachAura(unit, filter, maxAuras, func)` | Iterates over auras on a unit, calling `func` for each with a formatted aura table. |

### C_GossipInfo

| Function | Description |
|----------|-------------|
| `C_GossipInfo.GetOptions()` | Returns a list of available gossip options. |

### C_QuestLog

| Function | Description |
|----------|-------------|
| `C_QuestLog.GetNumQuestWatches()` | Returns number of watched quests. |
| `C_QuestLog.GetQuestWatchInfo(index)` | Returns a formatted table with quest watch info. |

---

## API Reference – Stubbed

These functions are defined but return `nil` because they cannot be implemented in 3.3.5. Their usage is tracked in `AruLib.unavailable`.
```
| Namespace | Function |
|-----------|----------|
| C_Map | `GetBestMapForUnit`, `GetPlayerMapPosition`, `SetMapToCurrentZone`, `GetMapInfo`, `GetMapChildrenInfo` |
| C_Spell | `RequestLoadSpellData`, `GetSpellTexture`, `GetSpellCooldown`, `GetSpellDescription` |
| C_Item | `RequestLoadItemData`, `GetItemIconByID`, `GetItemCount`, `GetItemCooldown`, `GetItemDescription`, `GetItemStats`, `GetItemSpell` |
| C_SpecializationInfo | `GetSpecializationInfo` |
| C_ClassColor | `GetClassColor` |
| C_PlayerInfo | `GetPlayerInfoByGUID`, `GetClassColor` |
| C_FriendList | `GetFriendInfo` |
| C_PartyInfo | `GetPartyMembers` |
| C_LFGList | `GetSearchResults` |
| C_TradeSkillUI | `GetTradeSkillLine` |
| C_SpellBook | `GetSpellBookItemInfo` |
| C_ArtifactUI | `GetArtifactInfo` |
| C_TransmogCollection | `GetItemInfo` |
| C_Transmog | `GetSlotInfo` |
| C_Soulbinds | `GetSoulbindData` |
| C_ConduitCollection | `GetConduitInfo` |
| C_Covenants | `GetCovenantData` |
| C_WeeklyRewards | `GetActivities` |
| C_AdventureJournal | `GetSuggestions` |
| C_EncounterJournal | `GetEncounterJournalInfo` |
| C_Garrison | `GetGarrisonInfo` |
| C_OrderHall | `GetOrderHallInfo` |
| C_IslandsQueue | `GetIslandsQueueInfo` |
| C_Warfronts | `GetWarfrontInfo` |
| C_RecruitAFriend | `GetRecruitInfo` |
| C_StorePublic | `GetStoreInfo` |
| C_ChallengeMode | `GetChallengeModeInfo` |
| C_MythicPlus | `GetCurrentAffixes` |
| C_LootHistory | `GetLootHistoryInfo` |
| C_Reputation | `GetFactionDataByID`, `GetFactionParagonInfo` |
| C_CurrencyInfo | `GetCurrencyInfo` |
| C_UnitAuras | `GetAuraDataByIndex`, `GetPlayerAuraBySpellID`, `GetAuraDataByAuraInstanceID`, `GetAuraDataBySpellName`, `GetAuraDataBySlot`, `GetAuraDataByUnit`, `GetAuraSlots` |

```
---

## How to Extend AruLib

You can add new backports or stubs in `AruLib.lua` or create separate module files.

### Adding a real backport

Use `AruLib:RegisterAPI(namespace, name, impl)`:

```lua
if not C_Item then C_Item = {} end
if not C_Item.GetItemIcon then
 AruLib:RegisterAPI("C_Item", "GetItemIcon", function(item)
     local _, _, _, _, _, _, _, _, _, icon = GetItemInfo(item)
     return icon
 end)
end
```

This will create C_Item.GetItemIcon and mark it as backported.

Adding a stub
Use AruLib:StubAPI(namespace, name):

```lua
AruLib:StubAPI("C_Map", "GetBestMapForUnit")
```


Porting Guide: Retail to Wrath
When porting an addon from Retail to Wrath, follow these steps:

Identify dependencies: List all Retail-only APIs used by the addon.

Replace C_Timer with backported versions (they should work as-is).

Wrap item/spell/currency calls with the provided C_Item, C_Spell, etc.

Handle missing data: If an API is stubbed, your code should gracefully handle nil returns.

Test thoroughly: Use the AruLib.unavailable table to see which stubbed functions were called during testing.

Common patterns:

Instead of C_Item.RequestLoadItemData(itemID, callback), use:

local itemInfo = C_Item.GetItemInfo(itemID)
if itemInfo then
    -- use data
else
    -- item not cached, retry later or handle nil
end


Instead of C_Map.GetBestMapForUnit(unit), use GetCurrentMapZone() or GetZonePVPInfo().





FAQ
Q: Can AruLib fully emulate Retail APIs?
A: No. Many Retail APIs depend on engine features or data that do not exist in Wrath. AruLib provides as many real backports as possible and safe stubs for the rest.

Q: How do I know if an API is supported?
A: Check AruLib.backported or AruLib.stubbed.

Q: Can I use AruLib without LibStub?
A: Yes. Remove the LibStub line from AruLib.toc and manually define the global AruLib table before loading the file.

Q: How do I contribute a new backport?
A: Fork the repo, add your implementation using AruLib:RegisterAPI, and submit a pull request.

Q: Why does C_Item.GetItemInfo sometimes return nil?
A: In Wrath, GetItemInfo returns nil if the item is not in the client cache. You may need to wait for the item to be loaded (e.g., by hovering over it or logging in).

Contributing
We welcome contributions of any kind: new backports, improved stubs, documentation, and bug reports.
Please follow the existing code style and document any new APIs in this wiki.

