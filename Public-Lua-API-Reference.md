# Public Lua API Reference (`_G.GuildLedgerAPI`)

Starting with **v1.7.6**, **Guild Ledger: Forever** exposes a stable, read-only global Lua API (`_G.GuildLedgerAPI`) for **WeakAuras**, **companion addons**, and **macros**.

> **Security Policy:** `GuildLedgerAPI` is strictly **read-only** plus safe local GPS/waypoint helpers. Internal network broadcast and policy mutation methods are never exposed. All external event callbacks run inside `pcall` isolation.

---

## Quick Check

Always guard your integration in case a user does not have Guild Ledger installed:

```lua
local GLF_API = _G.GuildLedgerAPI
if not GLF_API then return end

print("Guild Ledger v" .. GLF_API:GetVersion() .. " (API v" .. GLF_API:GetAPIVersion() .. ")")
```

---

## 1. Version & Metadata

| Method | Returns | Description |
| :--- | :--- | :--- |
| `GuildLedgerAPI:GetVersion()` | `string` | Installed Guild Ledger version (e.g. `"1.7.6"`). |
| `GuildLedgerAPI:GetAPIVersion()` | `number` | Numeric public API schema version (`1`). |

---

## 2. Main / Alt Identity & Rank Badges

Ideal for chat addons, loot council tools, raid frames, and WeakAuras.

| Method | Parameters | Returns | Description |
| :--- | :--- | :--- | :--- |
| `GetMain(charName)` | `string` | `string \| nil` | Returns the linked Main character name for an alt, or `nil` if unlinked / already a Main. |
| `GetAlts(mainName)` | `string` | `string[]` | Returns a sorted list of all linked alt names belonging to `mainName`. |
| `IsSameAccount(nameA, nameB)` | `string, string` | `boolean` | Returns `true` if both characters resolve to the same Main / player. |
| `GetRankBadge(playerOrRankIdx)` | `string \| number` | `texturePath, badgeName` | Returns the custom PvP rank crest texture path and badge name for a guild member or rank index (`0` = GM). |

### Example: Show Main Name in a WeakAura or Tooltip
```lua
local api = _G.GuildLedgerAPI
if api then
    local main = api:GetMain("Lexi Cute")
    if main then
        print("Alt of: " .. main)
    end
end
```

---

## 3. Multimodal Travel GPS & Transit

Allows quest guides, map addons, WeakAuras, or macros to trigger Guild Ledger's offline navmesh GPS.

| Method | Parameters | Returns | Description |
| :--- | :--- | :--- | :--- |
| `SetWaypoint(mapID, x, y, label)` | `number, number, number, string?` | `boolean` | Sets a waypoint and starts Multimodal GPS routing. Accepts `x, y` in either `0..1` or `0..100` format. |
| `ClearWaypoint()` | — | `boolean` | Clears the active GPS route and map pin. |
| `RouteToGuildMember(playerName, label)` | `string, string?` | `boolean` | Starts GPS navigation toward an online guild member's known position. |
| `GetActiveJourney()` | — | `table \| nil` | Returns `{ label, totalETA, stepsCount }` for the current route, or `nil`. |
| `GetTransitNextArrival(kind, id, side)` | `string, number, string` | `number \| nil` | Returns seconds until the next arrival for a tracked boat, zeppelin, or Deeprun Tram. |
| `GetTransitCaption(kind, id, side)` | `string, number, string` | `string \| nil` | Returns the formatted live status caption for a transit route. |

### Example: Macro to Route to Stormwind Trade District
```lua
/run if GuildLedgerAPI then GuildLedgerAPI:SetWaypoint(1453, 62.5, 72.0, "Auction House") end
```

---

## 4. Guild State (Treasury, Leveling & Layering)

| Method | Parameters | Returns | Description |
| :--- | :--- | :--- | :--- |
| `GetGuildBankBalance()` | — | `copper, updatedAt` | Last synced Guild Bank balance in copper and Unix timestamp. |
| `GetActiveCampaign()` | — | `table \| nil` | Returns `{ active, title, collectedCopper, goalCopper, progressPercent }`. |
| `GetGuildLevel()` | — | `level, inLevelXP, neededXP, ratio, totalXP, tierTitle` | Current guild level, XP progress, and tier title. |
| `GetCurrentLayer()` | — | `layerNum, shardID` | Local player's detected layer number and shard ID. |
| `GetMemberLayer(playerName)` | `string` | `number \| nil` | Last reported layer number for a guild member. |

### Example: WeakAura Custom Text (Guild Level & Layer)
```lua
function()
    local api = _G.GuildLedgerAPI
    if not api then return "" end
    local lvl, _, _, _, _, tier = api:GetGuildLevel()
    local layer = api:GetCurrentLayer()
    return string.format("Guild Lv.%d (%s) | Layer %d", lvl, tier, layer)
end
```

---

## 5. RBAC Permissions & Roles

| Method | Parameters | Returns | Description |
| :--- | :--- | :--- | :--- |
| `HasPermission(playerName, permKey)` | `string \| nil, string` | `boolean` | Evaluates the active Guild Policy (pass `nil` for the local player). Keys: `CAMP_SET`, `RAID_MANAGE`, `BADGE_EDIT`, `BANK_MANUAL`, `WORDER_POST`, `LFG_POST`, `QHELP_POST`, `RUN_SCHEDULE`, `POLICY_EDIT`. |
| `GetMemberRole(playerName)` | `string \| nil` | `string` | Returns `"GM"`, `"OFFICER"`, or `"MEMBER"`. |

---

## 6. Event Callbacks (`RegisterCallback`)

Subscribe to live updates without polling:

```lua
local api = _G.GuildLedgerAPI
if api then
    api:RegisterCallback("GLF_LEDGER_UPDATED", function(eventName)
        local copper = api:GetGuildBankBalance()
        print("Guild Bank updated:", GetCoinTextureString(copper))
    end)
end
```

### Supported Public Events
- `GLF_LEDGER_UPDATED` — Guild bank balance or transaction ledger updated.
- `GLF_ALTS_UPDATED` — Main/Alt directory mappings changed.
- `GLF_ACHIEVEMENT_UNLOCKED` — A guild achievement was completed.
- `GLF_POLICY_UPDATED` — Guild RBAC permission policy revision changed.
- `GLF_RANK_BADGES_UPDATED` — Custom guild rank chat badges updated.
- `GLF_SYNC_STATE_CHANGED` — General guild sync state refreshed.