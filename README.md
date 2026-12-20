<div align="center">

# bxnde-dmzones

**DM zones with robberies — guards, blocked exits, a no-return rule, TOP 3 killers and server-wide infinite stamina.**

![version](https://img.shields.io/badge/version-2.1.3--beta-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

DM zones with robberies: start a robbery at a point, survive until the timer ends and get the reward. Guards, blocked exits, a no-return rule for players who died, TOP 3 killers per zone, a player tablet and server-wide infinite stamina. No config file: everything is set in game and stored in the database.

## Features

- **Zones**: circle areas with a map blip (and see-through area), start point, duration, cooldown, enable switch. Add, edit, duplicate and delete them in game, "My position" and teleport buttons for every point.
- **Robbery**: press E at the start point. Players who stay inside alive until the end get the reward (money split between survivors or full amount each, plus items). Announcement to everyone / zone only / nobody, dispatch alert to chosen jobs, optional abort when the starter leaves.
- **No return**: a player who dies in a running robbery cannot go back into that zone. Only they see a red bubble around it; if they go in anyway, a warning with a countdown appears and they die when it ends.
- **Guards**: NPC guards on set points (model, weapon, accuracy, fire rate, health, armour) appear when the robbery starts and attack every player.
- **Blocked exits**: points (e.g. doors) the players inside cannot pass during a robbery.
- **Side panel**: factions (gang, job) in the zone with member counts, state and timer. Players can hide it with `/toghud`.
- **TOP 3** killers per zone (kills during robberies).
- **Player tablet** (`/teruletek`): every zone with state, countdown, reward, guards, last robbery and TOP 3, waypoint button.
- **Infinite stamina**: everywhere (every player, whole server), only in zones, or off. Refills every frame only while running, swimming or climbing (smooth full-speed sprint), every 250 ms otherwise.
- In-game settings panel (`/dmzonaconfig`) with zone editor, admin actions (test start, stop, clear cooldown, clear TOP 3) and step-by-step tutorial.
- 15 languages.

## Requirements
- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.19.0 or newer
- A framework: QBCore, Qbox, ESX or qs-core
- Optional: bxnde-interface (the bxnde look for notifications, menus, key hints...)

## Installation

1. **Download** `bxnde-dmzones` from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) (Granted assets) and unzip it.
2. **Put the folder** in your resources, for example `resources/[bxnde]/bxnde-dmzones`. Keep the folder name `bxnde-dmzones`: exports and events use it.
3. **Install bxnde-bridge** 0.19.0 or newer (free, it connects the script to your framework, inventory, notify...) and [oxmysql](https://github.com/overextended/oxmysql) if you have not yet.
4. **server.cfg**: start it after oxmysql, your framework, your inventory and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure qb-core              # your framework: qb-core / qbx_core / es_extended / qs-core
   ensure ox_inventory         # your inventory (any supported one)
   ensure bxnde-bridge
   ensure bxnde-interface      # optional: the bxnde UI
   ensure bxnde-dmzones
   ```
5. **Permissions**: the settings panel opens for players with the `command` ACE (usually admins); the `bxnde-dmzones.admin` ACE always has full access:
   ```cfg
   add_ace group.admin command allow
   add_principal identifier.fivem:1234567 group.admin   # you
   ```
   Who can do what is then set in game. Locked out? Server console: `bxnde-dmzones:resetperms`.
6. **Start the server.** No SQL import: the `bxnde_dmzones_*` tables are created automatically. The console shows `[bxnde-dmzones] started (v2.0.7)`.
7. **Set it up in game**:
   - `/dmzonaconfig`: five sample zones are made on the first start; move them, set rewards and guards.

**Updating**: download the new version, replace the `bxnde-dmzones` folder and restart it. Settings and data stay in the database (older data is converted on the first start). The server console tells you when an update is out.

## Commands

| Command | Description |
|---|---|
| `/dmzonaconfig` | Settings panel and zone editor (name configurable) |
| `/teruletek` | Zone tablet for players (name configurable) |
| `/toghud` | Hide / show the robbery side panel (name configurable) |
| `bxnde-dmzones:resetperms` | Server console: resets the panel permission |

## Permissions

Every action has its own rule on the **Permissions** page of the panel: ACE permissions, framework groups and jobs (`police` = every grade, `police:2` = grade 2 and up). A player matching any part of a rule may do the action. By default every rule allows the `command` ACE (older single rules are copied to every action on the first start).

| Action | What it allows |
|---|---|
| `config` | Open and save the settings window. |
| `zones` | Create, save and delete zones. |
| `control` | Stop a robbery, reset cooldown and stats, test start. |

The `bxnde-dmzones.admin` ACE and the server console may always do everything. `bxnde-dmzones:resetperms` (server console) restores the defaults.

```
add_ace group.admin bxnde-dmzones.admin allow
```

## Security

Every request from a client is checked by the server before it runs (settings on the **Security** page):

- session token per player on every callback and server event
- rate limit per player and smallest gap per request type (spam)
- payload checks: types, size, nesting, numbers
- unknown requests, wrong tokens and actions without any permission are violations
- violations are logged to the console, fire `bxnde-dmzones:server:violation` (src, kind, detail, count) and the `OnSecurityViolation` hook, and kick the player after a number of them (default 5 in 10 minutes)

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` hook cancels the action.

| Hook | Side | Description |
|---|---|---|
| `Custom.CanStartRobbery(src, zone)` | server | `false` blocks the start (not called for admin test starts) |
| `Custom.OnRobberyStarted(zone, src)` | server | after a robbery started |
| `Custom.OnRobberyEnded(zone, success, survivors, reason)` | server | reason: `time`, `stopped`, `left`, `deleted` |
| `Custom.GetFaction(src)` | server | name shown in the side panel; `nil` = gang, then job |
| `Custom.OnSecurityViolation(src, kind, detail, count)` | server | after a security violation (kind: `token`, `rate`, `payload`, `unknown`, `permission`) |

## Server exports

```lua
exports['bxnde-dmzones']:GetSettings()                 -- current settings
exports['bxnde-dmzones']:OpenSettings(source)          -- opens the panel (permission checked)
exports['bxnde-dmzones']:GetZones()                    -- every zone
exports['bxnde-dmzones']:GetZone(id)                   -- one zone or nil
exports['bxnde-dmzones']:GetZoneState(id)              -- 'available' | 'active' | 'cooldown', seconds left
exports['bxnde-dmzones']:GetPlayerZone(source)         -- zone id the player stands in, or nil
exports['bxnde-dmzones']:IsRobberyActive(id)
exports['bxnde-dmzones']:StartRobbery(source, id, force?)  -- force = skip distance, cooldown and hooks
exports['bxnde-dmzones']:StopRobbery(id)               -- no reward
exports['bxnde-dmzones']:ResetCooldown(id)
exports['bxnde-dmzones']:GetTopKillers(id)             -- { name, kills }[]
```

## Client exports

```lua
exports['bxnde-dmzones']:IsOpen()                      -- a window of this resource is open
exports['bxnde-dmzones']:Close()
exports['bxnde-dmzones']:GetCurrentZone()              -- zone id or nil
exports['bxnde-dmzones']:IsInZone(id?)                 -- any zone when id is nil
exports['bxnde-dmzones']:GetZones()                    -- public zone data
exports['bxnde-dmzones']:HasDiedIn(id)                 -- died in the running robbery of the zone
exports['bxnde-dmzones']:OpenTablet()
```

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-dmzones:server:settingsSaved', function(settings) end)
AddEventHandler('bxnde-dmzones:server:zoneSaved', function(zone) end)
AddEventHandler('bxnde-dmzones:server:zoneDeleted', function(id) end)
AddEventHandler('bxnde-dmzones:server:robberyStarted', function(zoneId, src) end)
AddEventHandler('bxnde-dmzones:server:robberyEnded', function(zoneId, success, survivors, reason) end)
AddEventHandler('bxnde-dmzones:server:kill', function(zoneId, killer, victim) end)
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-dmzones:client:menuOpened', function(view) end)   -- config | tablet
AddEventHandler('bxnde-dmzones:client:menuClosed', function(view) end)
AddEventHandler('bxnde-dmzones:client:refresh', function() end)          -- settings synced
AddEventHandler('bxnde-dmzones:client:zonesUpdated', function() end)
AddEventHandler('bxnde-dmzones:client:enteredZone', function(zoneId) end)
AddEventHandler('bxnde-dmzones:client:leftZone', function(zoneId) end)
AddEventHandler('bxnde-dmzones:client:deathsUpdated', function() end)
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
