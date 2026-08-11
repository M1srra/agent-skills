---
name: communitydragon
description: 'Fetch LoL assets and static data from CommunityDragon (raw.communitydragon.org). Covers the RAW/CDN services, the plugins/<plugin>/<region>/<lang> client path layout, the /lol-game-data/assets/ JSON-to-URL mapping (lowercasing rule), champion asset catalogs (icons, tiles, splashes, loading screens, ability videos), item/rune/emote/TFT/event paths, and known gaps (voice lines, store prices, non-fetched assets). Use when building anything that consumes League of Legends images, icons, or game data, or when you need to resolve an asset path from champion.json / items.json fields. Not for Riot API (developer.riotgames.com) endpoints or match data.'
---

# CommunityDragon (cdragon)

Open-source project that scrapes and hosts Riot's game-client and LCU (League Client Update) data. Two asset services:

- **RAW** — `https://raw.communitydragon.org/<version>/` — everything scraped from the game client and LCU. Data is served as scraped: slightly unstructured; you often must read a JSON file first to get the exact asset path.
- **CDN** — `https://cdn.communitydragon.org/` — structured proxying of RAW. **Deprecated**: will be removed for versioned endpoints. Prefer RAW.

Versions: `latest` (current patch), `pbe` (PBE), or a specific patch like `8.23` or `14.10`.

Both the LCU export (root) and game client hashes (`game/` subdirectory) are available. Files with unknown paths land in `unknown/` subdirectories.

## Client path layout

```
plugins/<plugin>/<region>/<lang>/...
```

- `<plugin>` = client plugin name (matches the WAD directory, e.g. `rcp-be-lol-game-data`).
- `<region>` = region (`euw`...), or `global`.
- `<lang>` = language (`en_gb`...), or `default`.
- Only `fe` (frontend) plugins carry assets; `be` (backend) plugins are mostly data/ignorable. **Exception**: `rcp-be-lol-game-data` is the big common-assets plugin — most game items live there.
- The client falls back `region/lang` → `global/default`, so `global/default` is the safe path to use.

## JSON data files (the starting point)

Champion lists, skins, missions, TFT, etc. are exported as JSON:

```
https://raw.communitydragon.org/latest/plugins/rcp-be-lol-game-data/global/default/v1/
```

Key files (all under the `v1/` dir unless noted):
- `champions/` — per-champion basic data (full asset paths, abilityVideoPath, etc.) — **always check this for exact paths**
- `champion-icons/` — square portraits, base skins only
- `champion-tiles/` — square portraits, ALL skins (shop / hextech crafting)
- `champion-splashes/` — skin backgrounds, centered (profile page)
- `champion-splashes/uncentered/` — skin backgrounds, uncentered (collection tab)
- `summoner-backdrops/` — ultimate skin animated backgrounds
- `champion-chroma-images/` — chroma appearances (champion select)
- `champion-choose-vo/` / `champion-ban-vo/` — pick/ban voice line data
- `profile-icons/` — summoner icons
- `perk-images/` — rune icons (styles/ + statmods/)
- `items.json` and other game object files sometimes carry asset paths

### Mapping JSON asset paths to URLs (the #1 gotcha)

In JSON data, asset paths look like `/lol-game-data/assets/<path>`. The rule:

**`/lol-game-data/assets/<path>` → `plugins/rcp-be-lol-game-data/global/default/<path>` with the path LOWERCASED.**

Examples (all verified live):
- `/lol-game-data/assets/ASSETS/Items/Icons2D/TeleportHome.png` → `plugins/rcp-be-lol-game-data/global/default/assets/items/icons2d/teleporthome.png`
- `/lol-game-data/assets/v1/champion-icons/-1.png` → `plugins/rcp-be-lol-game-data/global/default/v1/champion-icons/-1.png`

If a path starts with `/lol-game-data/assets/v1/...` the `v1/` prefix maps directly. Otherwise lowercase everything after `assets/`. When in doubt, read the target through `curl -I` — a 404 usually means case or plugin mismatch.

## Champion assets

- **Basic data JSON**: `.../v1/champions/<name>.json` — the source of truth for every per-champion path.
- **Square portraits**: base skin `.../v1/champion-icons/<id>.png`; all skins `.../v1/champion-tiles/<id>/<id>_<skinId>.jpg` (see champion JSON for exact file names).
- **Round portraits** (all skins): `game/assets/characters/<name>/hud/` — inventory is the file list.
- **Skin splash backgrounds**: centered `.../v1/champion-splashes/<id>/<id>_<skinId>.jpg`; uncentered same path under `uncentered/`.
- **Loading screen backgrounds**: `plugins/rcp-be-lol-game-data/global/default/assets/characters/<name>/skins/` or `game/assets/characters/<name>/skins/` (e.g. `rivenloadscreen_16_le.jpg` for limited-edition borders). Layout changed recently — always confirm against the champion's JSON.
- **Spell icons** (all forms): `game/assets/characters/<name>/hud/icons2d/`.
- **Ability preview videos**: take `abilityVideoPath` from champion basic data and prefix `https://d28xe8vt774jo5.cloudfront.net/` (e.g. `.../champion-abilities/0777/ability_0777_Q1.webm`).
- **VO pick/ban**: `.../v1/champion-choose-vo/` and `.../v1/champion-ban-vo/`.

## Other assets

- **Summoner icons**: `.../v1/profile-icons/`
- **Rune icons**: `.../v1/perk-images/styles/` and `.../v1/perk-images/statmods/`
- **Ward skins**: `.../content/src/leagueclient/wardskinimages/`
- **Emotes**: `plugins/rcp-be-lol-game-data/global/default/assets/loadouts/summoneremotes/` (also `game/assets/loadouts/summoneremotes/`)
- **Game modes**: `.../content/src/leagueclient/gamemodeassets/`, loading-screen backgrounds `game/assets/ux/loadingscreen/`
- **Item icons**: `.../assets/items/icons2d/`
- **Loot / hextech**: `plugins/rcp-fe-lol-loot/global/default/assets/loot_item_icons/`, `.../assets/loot/`, `.../v1/hextech-images/`
- **Role icons**: PNG `plugins/rcp-fe-lol-clash/global/default/assets/images/position-selector/positions/`; SVG `plugins/rcp-fe-lol-static-assets/global/default/svg/`
- **Clash banners**: `.../assets/loadouts/summonerbanners/flags/`
- **Ranked crests**: `.../content/src/leagueclient/rankedcrests/` (look in each tier's `images/` subdir); mini icons `.../images/ranked-mini-crests/`; shared components `plugins/rcp-fe-lol-shared-components/global/default/`
- **Level circles**: `.../images/uikit/themed-borders/` (`theme-*-border.png`)
- **Match history**: `plugins/rcp-fe-lol-match-history/global/default/` (incl. `icon_gold.png`, `icon_minions.png`)
- **Buff/debuff icons**: `game/data/spells/icons2d/`
- **Mastery/challenge icons**: `game/assets/ux/mastery/`, `.../images/challenges-shared/`
- **In-game announcements**: `game/assets/ux/announcements/` (champion borders, multi-kill banners), non-champion portraits `game/data/images/ui/momentstimelineportraits/`

## TFT assets

- Most icons (small): `game/assets/ux/fonts/texticons.png`
- Trait icons: `game/assets/ux/traiticons/`
- Champion splash in shop: `game/assets/ux/tft/championsplashes/`
- Companions: `.../assets/loadouts/companions/`
- Map skins: `.../assets/loadouts/tftmapskins/`
- UI assets: `game/assets/ux/tft/` (subdirectories)

## Event / universe assets

Lore images and videos are NOT on raw. Use `https://universe.communitydragon.org` sorted by year/event. News and event tabs are external web pages — their assets are usually not on raw at all.

## Known gaps (don't waste time looking)

- **Voice lines / in-game audio** — not available.
- **Store data** — prices (RP/IP), sales, bundle images, chroma names: all from a separate server, not on raw.
- **Detailed champion data** — exists as `.bin.json` under `game/data/characters/` but with no unified format; only use if you must.
- **Atlas images** — spritesheets like `clarity_hudatlas.png` exist, but individual slices do not; coordinates live in bin files.
- Riot **API** (match history, live game, etc.) — that's developer.riotgames.com, has nothing to do with CDragon paths.

## Practical recipe: resolve any champion skin asset

1. `curl https://raw.communitydragon.org/latest/plugins/rcp-be-lol-game-data/global/default/v1/champions/<name>.json`
2. Read the fields for the skin id you need (`skins[].id`, `skins[].splashPath` or similar asset path field).
3. Map the returned path: lowercase + `/lol-game-data/assets/` → `plugins/rcp-be-lol-game-data/global/default/`.
4. Verify with `curl -I` before hardcoding the URL in code.

## References

- Asset paths doc: https://www.communitydragon.org/documentation/assets
- Intro/RAW vs CDN: https://www.communitydragon.org/documentation
- BIN file format: https://www.communitydragon.org/documentation/binfile
- WAD file format: https://www.communitydragon.org/documentation/wad
- Raw service: https://raw.communitydragon.org
- Universe (event assets): https://universe.communitydragon.org