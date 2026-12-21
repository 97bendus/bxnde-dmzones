# Changelog

## [2.1.4-beta] - 2026-12-21

### Changed
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [2.1.3-beta] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [2.1.2-beta] - 2026-12-18

> **Beta:** client performance update, not tested in game yet. Report anything that behaves differently.

### Changed
- Client performance: infinite stamina refills every 150 ms while running (was every frame), 500 ms standing, 2 s outside stamina zones.
- Client performance: the robbery check runs in the zone loop (every 500 ms) instead of its own thread; blocked exits are checked every second outside an active zone and every 200 ms near an exit; the panel watcher runs every second.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`, `.github/workflows/release.yml`
- `client/modules/stamina.lua`, `client/modules/zones.lua`, `client/modules/robbery.lua`, `client/modules/exits.lua`, `client/modules/hud.lua`

## [2.1.1] - 2026-12-18

### Fixed
- The Integrations page of the settings shows the alert, context, dispatch, input, skill check and weather modules translated in every language.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/*.json`

## [2.1.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks, unknown trigger detection, permission checks on every admin request. Violations are logged, fire `bxnde-dmzones:server:violation` and the `OnSecurityViolation` hook, and kick after a number of them.
- Permissions per action: every action (`config`, `zones`, `control`) has its own rule with ACE permissions, framework groups and jobs (`police` or `police:2`). The old single rule is copied to every action on the first start.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/guards.lua`
- `client/modules/nui.lua`
- `client/modules/points.lua`
- `client/modules/robbery.lua`
- `client/modules/state.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `server/custom.lua`
- `server/main.lua`
- `server/modules/admin.lua`
- `server/modules/robbery.lua`
- `server/modules/settings.lua`
- `server/permissions.lua`
- `server/security.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [2.0.7] - 2026-12-18

### Added
- Item pictures from the inventory in the reward picker and on the tablet (reward items with their name and picture). Long names stay on one line and end with "...".

### Fixed
- The look (layout and accent colour) is now the same in every bxnde script. Saving it in the settings of any bxnde script changes it everywhere, so all windows open with the look you picked.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `client/modules/nui.lua`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `web/*`

## [2.0.6] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `README.md`
- `server/modules/version.lua` (new)
- `web/*`

## [2.0.5] - 2026-12-15

### Fixed
- The start prompt of a zone showed up from 15 metres away. It now only shows close to the start point (use distance + 3 metres, 5 metres by default).

### Files
- `CHANGELOG.md`
- `client/modules/points.lua`
- `fxmanifest.lua`

## [2.0.4] - 2026-12-15

### Changed
- Robbery side panel: the hide command (for example `/toghud`) is now at the top right, next to the state label. The timer moved next to the zone title. The panel is a bit wider so the full state label always fits, and shorter because the bottom line is gone.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [2.0.3] - 2026-12-15

### Changed
- Tablet: the zone cards are lower and more compact (smaller padding, one line description, smaller timer box and TOP 3 list). They keep the same height.
- New zones last 30 minutes by default (was 10 minutes).
- The built-in sample zone is now called "Yacht".

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `shared/defaults.lua`
- `web/*`

## [2.0.2] - 2026-12-15

### Changed
- The robbery side panel on the right is smaller and more compact: one header line with the state and the timer, smaller rows.
- Tablet: all zone cards have the same height. The timer box is always shown, and the TOP 3 list and the route button always sit at the bottom, so the cards line up.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [2.0.1] - 2026-12-14

### Fixed
- Infinite stamina: running feels as smooth and fast as before again. Stamina is refilled every frame while running, swimming or climbing (every 250 ms otherwise), and the stamina stat is no longer changed (no clash with gym scripts).

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/stamina.lua`
- `fxmanifest.lua`
- `locales/*`

## [2.0.0] - 2026-12-14

### Changed
- Rebuilt in the bxnde layout: bxnde-bridge for every integration, modules, React settings panel and tablet, 15 languages.
- Infinite stamina can now work for every player on the whole server (default), only in zones, or be off. Very light: one refill every 400 ms.
- The panel permission is now the `bxnde-dmzones.admin` ACE (was `bxnde_dmzones.admin`), plus the ACEs and groups set on the panel.
- Settings are stored in `bxnde_dmzones_settings`; the old settings are converted on the first start. Zones and stats are kept.

### Added
- Zone editor: duplicate zone, teleport to any point, item picker from the inventory, live state and TOP 3.
- Re-entry warning with countdown and sound, side panel with factions (`/toghud` hides it).
- Exports and events for other scripts (see README).

### Removed
- File storage without oxmysql, own framework / inventory / notify detection (now in bxnde-bridge).

### Files
- `CHANGELOG.md`
- `README.md`
- `client/custom.lua` (new)
- `client/main.lua` (new)
- `client/modules/*` (new)
- `fxmanifest.lua`
- `locales/*` (new)
- `server/custom.lua` (new)
- `server/main.lua`
- `server/modules/*` (new)
- `server/bridge.lua` (deleted)
- `server/storage.lua` (deleted)
- `shared/*` (new)
- `web/*`
