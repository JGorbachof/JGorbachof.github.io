# Creator Hub

The public catalog of my mods, updates and compatibility patches. Browse it at https://jgorbachof.github.io/.

## Purpose

Find current releases, original authors, links and support channels in one place. For installation instructions, use the individual Workshop pages.

## Current structure

- `index.html` — homepage and catalog
- `assets/styles.css` — site styling
- `assets/app.js` — loads configuration and project data
- `data/site.json` — creator identity and global links, including the public Discord invite
- `data/mods.json` — mod/project catalog
- `discord/` — canonical **Gorbachof Modding Hub** server configuration, sync tooling, and read-only support-review workflow
- `docs/DISCORD_SUPPORT_REVIEW_WORKFLOW.md` — worker contract for Discord bug/support review
- `AGENTS.md` — creator-hub worker routing
- `.nojekyll` — keeps GitHub Pages deployment simple

## Catalog organization

Projects are grouped by game, then by authorship: **Original mods & tools** (original projects, including original extensions that depend on other mods) and **Compatibility patches & mod revivals** (forks, updates, combined packs and compatibility editions). Third-party contributions and original sources remain credited on individual cards. Set `projectGroup` explicitly to `original` or `maintenance` for every new catalog entry. Do not infer ownership from a dependency or asset credit alone. Unclassified entries use a neutral fallback rather than claiming authorship.

## Discord support model

The **Gorbachof Modding Hub** Discord organizes support **first by game, then by mod**. Each supported game gets its own `<GAME> — SUPPORT & REPORTS` category, and each supported mod gets one public text channel inside that category. There are no voice support channels.

Current layout:

**Victoria 3**
- Stockpile Economy Continued → `#stockpile-economy`
- Stockpile Economy Continued - Tech & Res → `#stockpile-tech-res`
- Private Sector Construction Continued → `#private-sector-construction`
- Private Sector Construction Continued - Tech & Res → `#private-sector-construction-tech-res`
- Better Politics Mod - Victorian Flavor Mod Compatch → `#bpm-vfm-compatch`
- PSC + Stockpile Replacement Pack → `#psc-stockpile-replacement`
- Private Sector Construction + Stockpile Economy - Replacement Pack (Tech & Res Compatible) → `#psc-stockpile-replacement-tech-res`
- Law Enforcement Institution Overhaul → `#law-enforcement-overhaul`
- Law Enforcement Institution Overhaul - Tech & Res → `#law-enforcement-overhaul-tech-res`
- Shattered World - Every State a Country → `#shattered-world`
- Tech & Res - 3D Model Extension (Work in Progress) → `#tech-res-3d-extension`
- Victoria 3 Native Loader → `#victoria3-native-loader`
- Home Affairs Institution Overhaul → `#home-affairs-overhaul`
- Distinct Military Weapons → `#distinct-military-weapons`
- Distinct Military Weapons - Tech & Res (Beta) → `#distinct-military-weapons-tech-res`
- Enhanced Vassalization Principle → `#enhanced-vassalization-principle`

**Hearts of Iron IV**
- Reichskommissariats Plus x Road to 56 Compatch → `#rkplus-road-to-56-compatch`

**Workers & Resources: Soviet Republic**
- Smart Workforce - Auto-Close Full Factories → `#smart-workforce`
- Foreign Workers Auto Refill (140) → `#foreign-workers-auto-refill`

**Barotrauma**
- Autonomous AI Mining - Prototype → `#autonomous-ai-mining`

The catalog stores this mapping through `discordSupportCategory`, `discordSupportChannel`, and `discordSupportUrl` in `data/mods.json`.

Project channels handle installation questions, troubleshooting, bug reports, compatibility problems, and balance/behavior feedback. Distinct issues should use a thread when practical.

## Add a mod

Add an object to `data/mods.json`:

```json
{
  "title": "Example Patch",
  "game": "Victoria 3",
  "type": "Compatibility patch",
  "projectGroup": "maintenance",
  "status": "Current",
  "summary": "Compatibility patch for two popular mods.",
  "steamUrl": "https://steamcommunity.com/...",
  "sourceUrl": "",
  "originalUrl": "",
  "projectUrl": "",
  "currentVersion": "1.x",
  "lastVerified": "2026-11-20",
  "featured": false,
  "discordSupportCategory": "VICTORIA 3 — SUPPORT & REPORTS",
  "discordSupportChannel": "example-patch",
  "discordSupportUrl": "https://discord.com/channels/..."
}
```

Suggested `type` values:
- Original project
- Revived mod
- Compatibility patch
- Maintenance fork
- Utility

Suggested `status` values:
- Current
- In development
- Testing
- Needs update
- Archived

## Configure the creator identity

Edit `data/site.json`. Keep `supportUrl` empty until the support page is ready. When it is populated, the Support navigation and support section appear automatically.

## Publishing

The site is designed to work as plain static files on GitHub Pages. GitHub Pages can publish directly from a branch, so no build framework or package install is required.

Recommended initial deployment:
1. Create a public GitHub repository for the hub.
2. Commit this folder to the default branch.
3. In repository Settings > Pages, choose Deploy from a branch.
4. Select the default branch and root folder.
5. Enforce HTTPS.
6. Add a custom domain later if desired.

## Policy / presentation approach

- Keep mods themselves free.
- Credit original authors prominently on revived/forked projects.
- Link back to original Workshop items or repositories when available.
- Use the hub for catalog, documentation, source, compatibility notes, and project history.
- Treat optional support as support for the creator's broader maintenance work, not payment for access to a specific mod.

## Mod catalog

Public projects and prereleases, grouped by game. See the linked release pages for installation, compatibility, credits and testing limitations.

### Victoria 3

- [Victoria 3 Native Loader](https://github.com/JGorbachof/Victoria3NativeLoader/releases/tag/v0.1.0-preview) — v0.1.0 Developer Preview • Windows x64 | Testing | [Source](https://github.com/JGorbachof/Victoria3NativeLoader)
- [\[1.15.2\] Stockpile Economy Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843061821) — 1.2.0-rc2 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Stockpile Economy Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843088633) — 1.2.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Private Sector Construction Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843134572) — 1.4.0-rc1 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Private Sector Construction Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843173584) — 1.4.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Better Politics Mod - Victorian Flavor Mod Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843162604) — v1.0.16 • Victoria 3 1.15.x • VFM 1.5.0 • BPM 2.5 | Current
- [\[1.15.2\] PSC + Stockpile Replacement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3843624618) — 0.1.0-rc1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Private Sector Construction + Stockpile Economy - Replacement Pack (Tech & Res Compatible)](https://steamcommunity.com/sharedfiles/filedetails/?id=3843764339) — 0.1.0-tr1-rc1 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3844339146) — 0.2.2 • Victoria 3 1.15.x | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3844380683) — 0.2.2 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Enhanced Vassalization Principle](https://steamcommunity.com/sharedfiles/filedetails/?id=3337842080) — 1.1.0 — Victoria 3 1.15.x | Current
- [\[1.15.2\] Shattered World - Every State a Country](https://steamcommunity.com/sharedfiles/filedetails/?id=3844840157) — 1.15 • Victoria 3 1.15.x | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=2879990706)
- [\[1.15.3\] Tech & Res - 3D Model Extension (Work in Progress)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845005191) — 0.3.0 • Victoria 3 1.15.x | Work in Progress
- [\[1.15.2\] Home Affairs Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3845378694) — 1.0.1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Distinct Military Weapons](https://steamcommunity.com/sharedfiles/filedetails/?id=3845051713) — 0.4.0 • Victoria 3 1.15.x | Current
- [\[1.15\] Distinct Military Weapons - Tech & Res (Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845495139) — 0.1.1-beta • Victoria 3 1.15.x • Tech & Res 1.7 | Beta
- [Black Market - Beta](https://steamcommunity.com/sharedfiles/filedetails/?id=3845688143) — 0.7.3.4-beta • Victoria 3 1.15.x | Beta
- [\[1.15.2\] Tech & Res - Dedicated Industries (DMW Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3846866782) — 0.2.0-beta • Victoria 3 1.15.x | Beta
- [Reichskommissariats Plus x Road to 56 Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843270540) — v3.0.0 • HOI4 1.20.x | Current
- [Smart Workforce - Auto-Close Full Factories](https://steamcommunity.com/sharedfiles/filedetails/?id=3839982908) — 1.4.2 • WRSR 1.2.0.9 | Current
- [Foreign Workers Auto Refill (140)](https://steamcommunity.com/sharedfiles/filedetails/?id=3831111495) — Game 1.2.0.9 • see Workshop for release details | Current
- [Ranged Pumps - Unofficial Port](https://github.com/JGorbachof/ranged-pumps-26-3/releases/tag/v2.0.0-port.1) — 2.0.0-port.1 | Alpha | [Source](https://github.com/JGorbachof/ranged-pumps-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/ranged-pumps)
- [AllTheCompressed - Unofficial Port](https://github.com/JGorbachof/allthecompressed-26-3/releases/tag/v5.0.1-port.3) — 5.0.1-port.3 | Alpha | [Source](https://github.com/JGorbachof/allthecompressed-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/allthecompressed)
- [Ocean's Delight - Unofficial Port](https://github.com/JGorbachof/oceans-delight-26-3/releases/tag/v1.0.4-port.3) — 1.0.4-port.3 | Alpha | [Source](https://github.com/JGorbachof/oceans-delight-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/oceans-delight)
- [Caelus API - Unofficial Port](https://github.com/JGorbachof/caelus-api-26-3/releases/tag/v8.0.1-port.1%2B26.3) — 8.0.1-port.1+26.3 | Alpha | [Source](https://github.com/JGorbachof/caelus-api-26-3) | [Original](https://github.com/TheIllusiveC4/Caelus)
- [Placebo - Unofficial Port](https://github.com/JGorbachof/placebo-26-3/releases/tag/v10.0.2-port.1) — 10.0.2-port.1 | Alpha | [Source](https://github.com/JGorbachof/placebo-26-3) | [Original](https://github.com/Shadows-of-Fire/Placebo)
- [Mining Gadgets - Unofficial Port](https://github.com/JGorbachof/mininggadgets-26-3/releases/tag/v1.19.3-port.1) — 1.19.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/mininggadgets-26-3) | [Original](https://github.com/Direwolf20-MC/MiningGadgets)
- [Building Gadgets 2 - Unofficial Port](https://github.com/JGorbachof/buildinggadgets2-26-3/releases/tag/v26.1.2.3-port.1) — 26.1.2.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/buildinggadgets2-26-3) | [Original](https://github.com/Direwolf20-MC/BuildingGadgets2)
- [Pure Suffering - Unofficial Port](https://github.com/JGorbachof/puresuffering-26-3/releases/tag/v1.6.8.5R-port.1) — 1.6.8.5R-port.1 | Alpha | [Source](https://github.com/JGorbachof/puresuffering-26-3) | [Original](https://github.com/TheAGamePlayer/The-Pure-Suffering-Mod)
- [Titanium - Unofficial Port](https://github.com/JGorbachof/titanium-26-3/releases/tag/v26.3-4.0.18-alpha.1) — 26.3-4.0.18-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/titanium-26-3) | [Original](https://github.com/InnovativeOnlineIndustries/Titanium)
- [CodeChickenLib - Unofficial Port](https://github.com/JGorbachof/codechickenlib-26-3/releases/tag/v4.6.1.1-alpha.1) — 4.6.1.1-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/codechickenlib-26-3) | [Original](https://github.com/TheCBProject/CodeChickenLib)
- [Autonomous AI Mining - Prototype](https://steamcommunity.com/sharedfiles/filedetails/?id=3850342363) — 0.2.5 | Barotrauma 1.15.34.1 | Prototype
- [RimPest: Infestation Ecology (Temporary 1.7 Port)](https://steamcommunity.com/sharedfiles/filedetails/?id=3851925568) — 1.7.0.1 • RimWorld 1.7 | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3738134262)
- [\[1.7\] Despicable 2 - Core (Unofficial Fork)](https://steamcommunity.com/sharedfiles/filedetails/?id=3852050655) — 1.7.0.1 / RimWorld 1.7 | Testing | [Source](https://github.com/JGorbachof/Despicable2-Core-1.7) | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3684988510)
- [Archite Immortals](https://steamcommunity.com/sharedfiles/filedetails/?id=3853572092) — 1.0.0 • RimWorld 1.7 | Current

### Hearts of Iron IV

- [Victoria 3 Native Loader](https://github.com/JGorbachof/Victoria3NativeLoader/releases/tag/v0.1.0-preview) — v0.1.0 Developer Preview • Windows x64 | Testing | [Source](https://github.com/JGorbachof/Victoria3NativeLoader)
- [\[1.15.2\] Stockpile Economy Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843061821) — 1.2.0-rc2 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Stockpile Economy Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843088633) — 1.2.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Private Sector Construction Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843134572) — 1.4.0-rc1 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Private Sector Construction Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843173584) — 1.4.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Better Politics Mod - Victorian Flavor Mod Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843162604) — v1.0.16 • Victoria 3 1.15.x • VFM 1.5.0 • BPM 2.5 | Current
- [\[1.15.2\] PSC + Stockpile Replacement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3843624618) — 0.1.0-rc1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Private Sector Construction + Stockpile Economy - Replacement Pack (Tech & Res Compatible)](https://steamcommunity.com/sharedfiles/filedetails/?id=3843764339) — 0.1.0-tr1-rc1 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3844339146) — 0.2.2 • Victoria 3 1.15.x | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3844380683) — 0.2.2 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Enhanced Vassalization Principle](https://steamcommunity.com/sharedfiles/filedetails/?id=3337842080) — 1.1.0 — Victoria 3 1.15.x | Current
- [\[1.15.2\] Shattered World - Every State a Country](https://steamcommunity.com/sharedfiles/filedetails/?id=3844840157) — 1.15 • Victoria 3 1.15.x | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=2879990706)
- [\[1.15.3\] Tech & Res - 3D Model Extension (Work in Progress)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845005191) — 0.3.0 • Victoria 3 1.15.x | Work in Progress
- [\[1.15.2\] Home Affairs Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3845378694) — 1.0.1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Distinct Military Weapons](https://steamcommunity.com/sharedfiles/filedetails/?id=3845051713) — 0.4.0 • Victoria 3 1.15.x | Current
- [\[1.15\] Distinct Military Weapons - Tech & Res (Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845495139) — 0.1.1-beta • Victoria 3 1.15.x • Tech & Res 1.7 | Beta
- [Black Market - Beta](https://steamcommunity.com/sharedfiles/filedetails/?id=3845688143) — 0.7.3.4-beta • Victoria 3 1.15.x | Beta
- [\[1.15.2\] Tech & Res - Dedicated Industries (DMW Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3846866782) — 0.2.0-beta • Victoria 3 1.15.x | Beta
- [Reichskommissariats Plus x Road to 56 Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843270540) — v3.0.0 • HOI4 1.20.x | Current
- [Smart Workforce - Auto-Close Full Factories](https://steamcommunity.com/sharedfiles/filedetails/?id=3839982908) — 1.4.2 • WRSR 1.2.0.9 | Current
- [Foreign Workers Auto Refill (140)](https://steamcommunity.com/sharedfiles/filedetails/?id=3831111495) — Game 1.2.0.9 • see Workshop for release details | Current
- [Ranged Pumps - Unofficial Port](https://github.com/JGorbachof/ranged-pumps-26-3/releases/tag/v2.0.0-port.1) — 2.0.0-port.1 | Alpha | [Source](https://github.com/JGorbachof/ranged-pumps-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/ranged-pumps)
- [AllTheCompressed - Unofficial Port](https://github.com/JGorbachof/allthecompressed-26-3/releases/tag/v5.0.1-port.3) — 5.0.1-port.3 | Alpha | [Source](https://github.com/JGorbachof/allthecompressed-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/allthecompressed)
- [Ocean's Delight - Unofficial Port](https://github.com/JGorbachof/oceans-delight-26-3/releases/tag/v1.0.4-port.3) — 1.0.4-port.3 | Alpha | [Source](https://github.com/JGorbachof/oceans-delight-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/oceans-delight)
- [Caelus API - Unofficial Port](https://github.com/JGorbachof/caelus-api-26-3/releases/tag/v8.0.1-port.1%2B26.3) — 8.0.1-port.1+26.3 | Alpha | [Source](https://github.com/JGorbachof/caelus-api-26-3) | [Original](https://github.com/TheIllusiveC4/Caelus)
- [Placebo - Unofficial Port](https://github.com/JGorbachof/placebo-26-3/releases/tag/v10.0.2-port.1) — 10.0.2-port.1 | Alpha | [Source](https://github.com/JGorbachof/placebo-26-3) | [Original](https://github.com/Shadows-of-Fire/Placebo)
- [Mining Gadgets - Unofficial Port](https://github.com/JGorbachof/mininggadgets-26-3/releases/tag/v1.19.3-port.1) — 1.19.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/mininggadgets-26-3) | [Original](https://github.com/Direwolf20-MC/MiningGadgets)
- [Building Gadgets 2 - Unofficial Port](https://github.com/JGorbachof/buildinggadgets2-26-3/releases/tag/v26.1.2.3-port.1) — 26.1.2.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/buildinggadgets2-26-3) | [Original](https://github.com/Direwolf20-MC/BuildingGadgets2)
- [Pure Suffering - Unofficial Port](https://github.com/JGorbachof/puresuffering-26-3/releases/tag/v1.6.8.5R-port.1) — 1.6.8.5R-port.1 | Alpha | [Source](https://github.com/JGorbachof/puresuffering-26-3) | [Original](https://github.com/TheAGamePlayer/The-Pure-Suffering-Mod)
- [Titanium - Unofficial Port](https://github.com/JGorbachof/titanium-26-3/releases/tag/v26.3-4.0.18-alpha.1) — 26.3-4.0.18-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/titanium-26-3) | [Original](https://github.com/InnovativeOnlineIndustries/Titanium)
- [CodeChickenLib - Unofficial Port](https://github.com/JGorbachof/codechickenlib-26-3/releases/tag/v4.6.1.1-alpha.1) — 4.6.1.1-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/codechickenlib-26-3) | [Original](https://github.com/TheCBProject/CodeChickenLib)
- [Autonomous AI Mining - Prototype](https://steamcommunity.com/sharedfiles/filedetails/?id=3850342363) — 0.2.5 | Barotrauma 1.15.34.1 | Prototype
- [RimPest: Infestation Ecology (Temporary 1.7 Port)](https://steamcommunity.com/sharedfiles/filedetails/?id=3851925568) — 1.7.0.1 • RimWorld 1.7 | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3738134262)
- [\[1.7\] Despicable 2 - Core (Unofficial Fork)](https://steamcommunity.com/sharedfiles/filedetails/?id=3852050655) — 1.7.0.1 / RimWorld 1.7 | Testing | [Source](https://github.com/JGorbachof/Despicable2-Core-1.7) | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3684988510)
- [Archite Immortals](https://steamcommunity.com/sharedfiles/filedetails/?id=3853572092) — 1.0.0 • RimWorld 1.7 | Current

### Workers & Resources: Soviet Republic

- [Victoria 3 Native Loader](https://github.com/JGorbachof/Victoria3NativeLoader/releases/tag/v0.1.0-preview) — v0.1.0 Developer Preview • Windows x64 | Testing | [Source](https://github.com/JGorbachof/Victoria3NativeLoader)
- [\[1.15.2\] Stockpile Economy Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843061821) — 1.2.0-rc2 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Stockpile Economy Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843088633) — 1.2.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Private Sector Construction Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843134572) — 1.4.0-rc1 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Private Sector Construction Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843173584) — 1.4.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Better Politics Mod - Victorian Flavor Mod Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843162604) — v1.0.16 • Victoria 3 1.15.x • VFM 1.5.0 • BPM 2.5 | Current
- [\[1.15.2\] PSC + Stockpile Replacement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3843624618) — 0.1.0-rc1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Private Sector Construction + Stockpile Economy - Replacement Pack (Tech & Res Compatible)](https://steamcommunity.com/sharedfiles/filedetails/?id=3843764339) — 0.1.0-tr1-rc1 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3844339146) — 0.2.2 • Victoria 3 1.15.x | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3844380683) — 0.2.2 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Enhanced Vassalization Principle](https://steamcommunity.com/sharedfiles/filedetails/?id=3337842080) — 1.1.0 — Victoria 3 1.15.x | Current
- [\[1.15.2\] Shattered World - Every State a Country](https://steamcommunity.com/sharedfiles/filedetails/?id=3844840157) — 1.15 • Victoria 3 1.15.x | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=2879990706)
- [\[1.15.3\] Tech & Res - 3D Model Extension (Work in Progress)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845005191) — 0.3.0 • Victoria 3 1.15.x | Work in Progress
- [\[1.15.2\] Home Affairs Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3845378694) — 1.0.1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Distinct Military Weapons](https://steamcommunity.com/sharedfiles/filedetails/?id=3845051713) — 0.4.0 • Victoria 3 1.15.x | Current
- [\[1.15\] Distinct Military Weapons - Tech & Res (Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845495139) — 0.1.1-beta • Victoria 3 1.15.x • Tech & Res 1.7 | Beta
- [Black Market - Beta](https://steamcommunity.com/sharedfiles/filedetails/?id=3845688143) — 0.7.3.4-beta • Victoria 3 1.15.x | Beta
- [\[1.15.2\] Tech & Res - Dedicated Industries (DMW Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3846866782) — 0.2.0-beta • Victoria 3 1.15.x | Beta
- [Reichskommissariats Plus x Road to 56 Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843270540) — v3.0.0 • HOI4 1.20.x | Current
- [Smart Workforce - Auto-Close Full Factories](https://steamcommunity.com/sharedfiles/filedetails/?id=3839982908) — 1.4.2 • WRSR 1.2.0.9 | Current
- [Foreign Workers Auto Refill (140)](https://steamcommunity.com/sharedfiles/filedetails/?id=3831111495) — Game 1.2.0.9 • see Workshop for release details | Current
- [Ranged Pumps - Unofficial Port](https://github.com/JGorbachof/ranged-pumps-26-3/releases/tag/v2.0.0-port.1) — 2.0.0-port.1 | Alpha | [Source](https://github.com/JGorbachof/ranged-pumps-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/ranged-pumps)
- [AllTheCompressed - Unofficial Port](https://github.com/JGorbachof/allthecompressed-26-3/releases/tag/v5.0.1-port.3) — 5.0.1-port.3 | Alpha | [Source](https://github.com/JGorbachof/allthecompressed-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/allthecompressed)
- [Ocean's Delight - Unofficial Port](https://github.com/JGorbachof/oceans-delight-26-3/releases/tag/v1.0.4-port.3) — 1.0.4-port.3 | Alpha | [Source](https://github.com/JGorbachof/oceans-delight-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/oceans-delight)
- [Caelus API - Unofficial Port](https://github.com/JGorbachof/caelus-api-26-3/releases/tag/v8.0.1-port.1%2B26.3) — 8.0.1-port.1+26.3 | Alpha | [Source](https://github.com/JGorbachof/caelus-api-26-3) | [Original](https://github.com/TheIllusiveC4/Caelus)
- [Placebo - Unofficial Port](https://github.com/JGorbachof/placebo-26-3/releases/tag/v10.0.2-port.1) — 10.0.2-port.1 | Alpha | [Source](https://github.com/JGorbachof/placebo-26-3) | [Original](https://github.com/Shadows-of-Fire/Placebo)
- [Mining Gadgets - Unofficial Port](https://github.com/JGorbachof/mininggadgets-26-3/releases/tag/v1.19.3-port.1) — 1.19.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/mininggadgets-26-3) | [Original](https://github.com/Direwolf20-MC/MiningGadgets)
- [Building Gadgets 2 - Unofficial Port](https://github.com/JGorbachof/buildinggadgets2-26-3/releases/tag/v26.1.2.3-port.1) — 26.1.2.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/buildinggadgets2-26-3) | [Original](https://github.com/Direwolf20-MC/BuildingGadgets2)
- [Pure Suffering - Unofficial Port](https://github.com/JGorbachof/puresuffering-26-3/releases/tag/v1.6.8.5R-port.1) — 1.6.8.5R-port.1 | Alpha | [Source](https://github.com/JGorbachof/puresuffering-26-3) | [Original](https://github.com/TheAGamePlayer/The-Pure-Suffering-Mod)
- [Titanium - Unofficial Port](https://github.com/JGorbachof/titanium-26-3/releases/tag/v26.3-4.0.18-alpha.1) — 26.3-4.0.18-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/titanium-26-3) | [Original](https://github.com/InnovativeOnlineIndustries/Titanium)
- [CodeChickenLib - Unofficial Port](https://github.com/JGorbachof/codechickenlib-26-3/releases/tag/v4.6.1.1-alpha.1) — 4.6.1.1-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/codechickenlib-26-3) | [Original](https://github.com/TheCBProject/CodeChickenLib)
- [Autonomous AI Mining - Prototype](https://steamcommunity.com/sharedfiles/filedetails/?id=3850342363) — 0.2.5 | Barotrauma 1.15.34.1 | Prototype
- [RimPest: Infestation Ecology (Temporary 1.7 Port)](https://steamcommunity.com/sharedfiles/filedetails/?id=3851925568) — 1.7.0.1 • RimWorld 1.7 | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3738134262)
- [\[1.7\] Despicable 2 - Core (Unofficial Fork)](https://steamcommunity.com/sharedfiles/filedetails/?id=3852050655) — 1.7.0.1 / RimWorld 1.7 | Testing | [Source](https://github.com/JGorbachof/Despicable2-Core-1.7) | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3684988510)
- [Archite Immortals](https://steamcommunity.com/sharedfiles/filedetails/?id=3853572092) — 1.0.0 • RimWorld 1.7 | Current

### Minecraft

- [Victoria 3 Native Loader](https://github.com/JGorbachof/Victoria3NativeLoader/releases/tag/v0.1.0-preview) — v0.1.0 Developer Preview • Windows x64 | Testing | [Source](https://github.com/JGorbachof/Victoria3NativeLoader)
- [\[1.15.2\] Stockpile Economy Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843061821) — 1.2.0-rc2 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Stockpile Economy Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843088633) — 1.2.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Private Sector Construction Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843134572) — 1.4.0-rc1 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Private Sector Construction Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843173584) — 1.4.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Better Politics Mod - Victorian Flavor Mod Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843162604) — v1.0.16 • Victoria 3 1.15.x • VFM 1.5.0 • BPM 2.5 | Current
- [\[1.15.2\] PSC + Stockpile Replacement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3843624618) — 0.1.0-rc1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Private Sector Construction + Stockpile Economy - Replacement Pack (Tech & Res Compatible)](https://steamcommunity.com/sharedfiles/filedetails/?id=3843764339) — 0.1.0-tr1-rc1 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3844339146) — 0.2.2 • Victoria 3 1.15.x | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3844380683) — 0.2.2 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Enhanced Vassalization Principle](https://steamcommunity.com/sharedfiles/filedetails/?id=3337842080) — 1.1.0 — Victoria 3 1.15.x | Current
- [\[1.15.2\] Shattered World - Every State a Country](https://steamcommunity.com/sharedfiles/filedetails/?id=3844840157) — 1.15 • Victoria 3 1.15.x | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=2879990706)
- [\[1.15.3\] Tech & Res - 3D Model Extension (Work in Progress)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845005191) — 0.3.0 • Victoria 3 1.15.x | Work in Progress
- [\[1.15.2\] Home Affairs Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3845378694) — 1.0.1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Distinct Military Weapons](https://steamcommunity.com/sharedfiles/filedetails/?id=3845051713) — 0.4.0 • Victoria 3 1.15.x | Current
- [\[1.15\] Distinct Military Weapons - Tech & Res (Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845495139) — 0.1.1-beta • Victoria 3 1.15.x • Tech & Res 1.7 | Beta
- [Black Market - Beta](https://steamcommunity.com/sharedfiles/filedetails/?id=3845688143) — 0.7.3.4-beta • Victoria 3 1.15.x | Beta
- [\[1.15.2\] Tech & Res - Dedicated Industries (DMW Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3846866782) — 0.2.0-beta • Victoria 3 1.15.x | Beta
- [Reichskommissariats Plus x Road to 56 Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843270540) — v3.0.0 • HOI4 1.20.x | Current
- [Smart Workforce - Auto-Close Full Factories](https://steamcommunity.com/sharedfiles/filedetails/?id=3839982908) — 1.4.2 • WRSR 1.2.0.9 | Current
- [Foreign Workers Auto Refill (140)](https://steamcommunity.com/sharedfiles/filedetails/?id=3831111495) — Game 1.2.0.9 • see Workshop for release details | Current
- [Ranged Pumps - Unofficial Port](https://github.com/JGorbachof/ranged-pumps-26-3/releases/tag/v2.0.0-port.1) — 2.0.0-port.1 | Alpha | [Source](https://github.com/JGorbachof/ranged-pumps-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/ranged-pumps)
- [AllTheCompressed - Unofficial Port](https://github.com/JGorbachof/allthecompressed-26-3/releases/tag/v5.0.1-port.3) — 5.0.1-port.3 | Alpha | [Source](https://github.com/JGorbachof/allthecompressed-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/allthecompressed)
- [Ocean's Delight - Unofficial Port](https://github.com/JGorbachof/oceans-delight-26-3/releases/tag/v1.0.4-port.3) — 1.0.4-port.3 | Alpha | [Source](https://github.com/JGorbachof/oceans-delight-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/oceans-delight)
- [Caelus API - Unofficial Port](https://github.com/JGorbachof/caelus-api-26-3/releases/tag/v8.0.1-port.1%2B26.3) — 8.0.1-port.1+26.3 | Alpha | [Source](https://github.com/JGorbachof/caelus-api-26-3) | [Original](https://github.com/TheIllusiveC4/Caelus)
- [Placebo - Unofficial Port](https://github.com/JGorbachof/placebo-26-3/releases/tag/v10.0.2-port.1) — 10.0.2-port.1 | Alpha | [Source](https://github.com/JGorbachof/placebo-26-3) | [Original](https://github.com/Shadows-of-Fire/Placebo)
- [Mining Gadgets - Unofficial Port](https://github.com/JGorbachof/mininggadgets-26-3/releases/tag/v1.19.3-port.1) — 1.19.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/mininggadgets-26-3) | [Original](https://github.com/Direwolf20-MC/MiningGadgets)
- [Building Gadgets 2 - Unofficial Port](https://github.com/JGorbachof/buildinggadgets2-26-3/releases/tag/v26.1.2.3-port.1) — 26.1.2.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/buildinggadgets2-26-3) | [Original](https://github.com/Direwolf20-MC/BuildingGadgets2)
- [Pure Suffering - Unofficial Port](https://github.com/JGorbachof/puresuffering-26-3/releases/tag/v1.6.8.5R-port.1) — 1.6.8.5R-port.1 | Alpha | [Source](https://github.com/JGorbachof/puresuffering-26-3) | [Original](https://github.com/TheAGamePlayer/The-Pure-Suffering-Mod)
- [Titanium - Unofficial Port](https://github.com/JGorbachof/titanium-26-3/releases/tag/v26.3-4.0.18-alpha.1) — 26.3-4.0.18-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/titanium-26-3) | [Original](https://github.com/InnovativeOnlineIndustries/Titanium)
- [CodeChickenLib - Unofficial Port](https://github.com/JGorbachof/codechickenlib-26-3/releases/tag/v4.6.1.1-alpha.1) — 4.6.1.1-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/codechickenlib-26-3) | [Original](https://github.com/TheCBProject/CodeChickenLib)
- [Autonomous AI Mining - Prototype](https://steamcommunity.com/sharedfiles/filedetails/?id=3850342363) — 0.2.5 | Barotrauma 1.15.34.1 | Prototype
- [RimPest: Infestation Ecology (Temporary 1.7 Port)](https://steamcommunity.com/sharedfiles/filedetails/?id=3851925568) — 1.7.0.1 • RimWorld 1.7 | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3738134262)
- [\[1.7\] Despicable 2 - Core (Unofficial Fork)](https://steamcommunity.com/sharedfiles/filedetails/?id=3852050655) — 1.7.0.1 / RimWorld 1.7 | Testing | [Source](https://github.com/JGorbachof/Despicable2-Core-1.7) | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3684988510)
- [Archite Immortals](https://steamcommunity.com/sharedfiles/filedetails/?id=3853572092) — 1.0.0 • RimWorld 1.7 | Current

### Barotrauma

- [Victoria 3 Native Loader](https://github.com/JGorbachof/Victoria3NativeLoader/releases/tag/v0.1.0-preview) — v0.1.0 Developer Preview • Windows x64 | Testing | [Source](https://github.com/JGorbachof/Victoria3NativeLoader)
- [\[1.15.2\] Stockpile Economy Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843061821) — 1.2.0-rc2 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Stockpile Economy Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843088633) — 1.2.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Private Sector Construction Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843134572) — 1.4.0-rc1 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Private Sector Construction Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843173584) — 1.4.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Better Politics Mod - Victorian Flavor Mod Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843162604) — v1.0.16 • Victoria 3 1.15.x • VFM 1.5.0 • BPM 2.5 | Current
- [\[1.15.2\] PSC + Stockpile Replacement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3843624618) — 0.1.0-rc1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Private Sector Construction + Stockpile Economy - Replacement Pack (Tech & Res Compatible)](https://steamcommunity.com/sharedfiles/filedetails/?id=3843764339) — 0.1.0-tr1-rc1 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3844339146) — 0.2.2 • Victoria 3 1.15.x | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3844380683) — 0.2.2 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Enhanced Vassalization Principle](https://steamcommunity.com/sharedfiles/filedetails/?id=3337842080) — 1.1.0 — Victoria 3 1.15.x | Current
- [\[1.15.2\] Shattered World - Every State a Country](https://steamcommunity.com/sharedfiles/filedetails/?id=3844840157) — 1.15 • Victoria 3 1.15.x | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=2879990706)
- [\[1.15.3\] Tech & Res - 3D Model Extension (Work in Progress)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845005191) — 0.3.0 • Victoria 3 1.15.x | Work in Progress
- [\[1.15.2\] Home Affairs Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3845378694) — 1.0.1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Distinct Military Weapons](https://steamcommunity.com/sharedfiles/filedetails/?id=3845051713) — 0.4.0 • Victoria 3 1.15.x | Current
- [\[1.15\] Distinct Military Weapons - Tech & Res (Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845495139) — 0.1.1-beta • Victoria 3 1.15.x • Tech & Res 1.7 | Beta
- [Black Market - Beta](https://steamcommunity.com/sharedfiles/filedetails/?id=3845688143) — 0.7.3.4-beta • Victoria 3 1.15.x | Beta
- [\[1.15.2\] Tech & Res - Dedicated Industries (DMW Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3846866782) — 0.2.0-beta • Victoria 3 1.15.x | Beta
- [Reichskommissariats Plus x Road to 56 Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843270540) — v3.0.0 • HOI4 1.20.x | Current
- [Smart Workforce - Auto-Close Full Factories](https://steamcommunity.com/sharedfiles/filedetails/?id=3839982908) — 1.4.2 • WRSR 1.2.0.9 | Current
- [Foreign Workers Auto Refill (140)](https://steamcommunity.com/sharedfiles/filedetails/?id=3831111495) — Game 1.2.0.9 • see Workshop for release details | Current
- [Ranged Pumps - Unofficial Port](https://github.com/JGorbachof/ranged-pumps-26-3/releases/tag/v2.0.0-port.1) — 2.0.0-port.1 | Alpha | [Source](https://github.com/JGorbachof/ranged-pumps-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/ranged-pumps)
- [AllTheCompressed - Unofficial Port](https://github.com/JGorbachof/allthecompressed-26-3/releases/tag/v5.0.1-port.3) — 5.0.1-port.3 | Alpha | [Source](https://github.com/JGorbachof/allthecompressed-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/allthecompressed)
- [Ocean's Delight - Unofficial Port](https://github.com/JGorbachof/oceans-delight-26-3/releases/tag/v1.0.4-port.3) — 1.0.4-port.3 | Alpha | [Source](https://github.com/JGorbachof/oceans-delight-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/oceans-delight)
- [Caelus API - Unofficial Port](https://github.com/JGorbachof/caelus-api-26-3/releases/tag/v8.0.1-port.1%2B26.3) — 8.0.1-port.1+26.3 | Alpha | [Source](https://github.com/JGorbachof/caelus-api-26-3) | [Original](https://github.com/TheIllusiveC4/Caelus)
- [Placebo - Unofficial Port](https://github.com/JGorbachof/placebo-26-3/releases/tag/v10.0.2-port.1) — 10.0.2-port.1 | Alpha | [Source](https://github.com/JGorbachof/placebo-26-3) | [Original](https://github.com/Shadows-of-Fire/Placebo)
- [Mining Gadgets - Unofficial Port](https://github.com/JGorbachof/mininggadgets-26-3/releases/tag/v1.19.3-port.1) — 1.19.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/mininggadgets-26-3) | [Original](https://github.com/Direwolf20-MC/MiningGadgets)
- [Building Gadgets 2 - Unofficial Port](https://github.com/JGorbachof/buildinggadgets2-26-3/releases/tag/v26.1.2.3-port.1) — 26.1.2.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/buildinggadgets2-26-3) | [Original](https://github.com/Direwolf20-MC/BuildingGadgets2)
- [Pure Suffering - Unofficial Port](https://github.com/JGorbachof/puresuffering-26-3/releases/tag/v1.6.8.5R-port.1) — 1.6.8.5R-port.1 | Alpha | [Source](https://github.com/JGorbachof/puresuffering-26-3) | [Original](https://github.com/TheAGamePlayer/The-Pure-Suffering-Mod)
- [Titanium - Unofficial Port](https://github.com/JGorbachof/titanium-26-3/releases/tag/v26.3-4.0.18-alpha.1) — 26.3-4.0.18-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/titanium-26-3) | [Original](https://github.com/InnovativeOnlineIndustries/Titanium)
- [CodeChickenLib - Unofficial Port](https://github.com/JGorbachof/codechickenlib-26-3/releases/tag/v4.6.1.1-alpha.1) — 4.6.1.1-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/codechickenlib-26-3) | [Original](https://github.com/TheCBProject/CodeChickenLib)
- [Autonomous AI Mining - Prototype](https://steamcommunity.com/sharedfiles/filedetails/?id=3850342363) — 0.2.5 | Barotrauma 1.15.34.1 | Prototype
- [RimPest: Infestation Ecology (Temporary 1.7 Port)](https://steamcommunity.com/sharedfiles/filedetails/?id=3851925568) — 1.7.0.1 • RimWorld 1.7 | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3738134262)
- [\[1.7\] Despicable 2 - Core (Unofficial Fork)](https://steamcommunity.com/sharedfiles/filedetails/?id=3852050655) — 1.7.0.1 / RimWorld 1.7 | Testing | [Source](https://github.com/JGorbachof/Despicable2-Core-1.7) | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3684988510)
- [Archite Immortals](https://steamcommunity.com/sharedfiles/filedetails/?id=3853572092) — 1.0.0 • RimWorld 1.7 | Current

### RimWorld

- [Victoria 3 Native Loader](https://github.com/JGorbachof/Victoria3NativeLoader/releases/tag/v0.1.0-preview) — v0.1.0 Developer Preview • Windows x64 | Testing | [Source](https://github.com/JGorbachof/Victoria3NativeLoader)
- [\[1.15.2\] Stockpile Economy Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843061821) — 1.2.0-rc2 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Stockpile Economy Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843088633) — 1.2.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3249228964)
- [\[1.15.2\] Private Sector Construction Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3843134572) — 1.4.0-rc1 • Victoria 3 1.15.2 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Private Sector Construction Continued - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3843173584) — 1.4.0-tr1-rc1 • Victoria 3 1.15.2 • Tech & Res 1.7 | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3420714166)
- [\[1.15.2\] Better Politics Mod - Victorian Flavor Mod Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843162604) — v1.0.16 • Victoria 3 1.15.x • VFM 1.5.0 • BPM 2.5 | Current
- [\[1.15.2\] PSC + Stockpile Replacement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3843624618) — 0.1.0-rc1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Private Sector Construction + Stockpile Economy - Replacement Pack (Tech & Res Compatible)](https://steamcommunity.com/sharedfiles/filedetails/?id=3843764339) — 0.1.0-tr1-rc1 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3844339146) — 0.2.2 • Victoria 3 1.15.x | Current
- [\[1.15.2\] Law Enforcement Institution Overhaul - Tech & Res](https://steamcommunity.com/sharedfiles/filedetails/?id=3844380683) — 0.2.2 • Victoria 3 1.15.x • Tech & Res 1.7 | Current
- [\[1.15.2\] Enhanced Vassalization Principle](https://steamcommunity.com/sharedfiles/filedetails/?id=3337842080) — 1.1.0 — Victoria 3 1.15.x | Current
- [\[1.15.2\] Shattered World - Every State a Country](https://steamcommunity.com/sharedfiles/filedetails/?id=3844840157) — 1.15 • Victoria 3 1.15.x | Current | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=2879990706)
- [\[1.15.3\] Tech & Res - 3D Model Extension (Work in Progress)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845005191) — 0.3.0 • Victoria 3 1.15.x | Work in Progress
- [\[1.15.2\] Home Affairs Institution Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3845378694) — 1.0.1 • Victoria 3 1.15.2 | Current
- [\[1.15.2\] Distinct Military Weapons](https://steamcommunity.com/sharedfiles/filedetails/?id=3845051713) — 0.4.0 • Victoria 3 1.15.x | Current
- [\[1.15\] Distinct Military Weapons - Tech & Res (Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845495139) — 0.1.1-beta • Victoria 3 1.15.x • Tech & Res 1.7 | Beta
- [Black Market - Beta](https://steamcommunity.com/sharedfiles/filedetails/?id=3845688143) — 0.7.3.4-beta • Victoria 3 1.15.x | Beta
- [\[1.15.2\] Tech & Res - Dedicated Industries (DMW Beta)](https://steamcommunity.com/sharedfiles/filedetails/?id=3846866782) — 0.2.0-beta • Victoria 3 1.15.x | Beta
- [Reichskommissariats Plus x Road to 56 Compatch](https://steamcommunity.com/sharedfiles/filedetails/?id=3843270540) — v3.0.0 • HOI4 1.20.x | Current
- [Smart Workforce - Auto-Close Full Factories](https://steamcommunity.com/sharedfiles/filedetails/?id=3839982908) — 1.4.2 • WRSR 1.2.0.9 | Current
- [Foreign Workers Auto Refill (140)](https://steamcommunity.com/sharedfiles/filedetails/?id=3831111495) — Game 1.2.0.9 • see Workshop for release details | Current
- [Ranged Pumps - Unofficial Port](https://github.com/JGorbachof/ranged-pumps-26-3/releases/tag/v2.0.0-port.1) — 2.0.0-port.1 | Alpha | [Source](https://github.com/JGorbachof/ranged-pumps-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/ranged-pumps)
- [AllTheCompressed - Unofficial Port](https://github.com/JGorbachof/allthecompressed-26-3/releases/tag/v5.0.1-port.3) — 5.0.1-port.3 | Alpha | [Source](https://github.com/JGorbachof/allthecompressed-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/allthecompressed)
- [Ocean's Delight - Unofficial Port](https://github.com/JGorbachof/oceans-delight-26-3/releases/tag/v1.0.4-port.3) — 1.0.4-port.3 | Alpha | [Source](https://github.com/JGorbachof/oceans-delight-26-3) | [Original](https://www.curseforge.com/minecraft/mc-mods/oceans-delight)
- [Caelus API - Unofficial Port](https://github.com/JGorbachof/caelus-api-26-3/releases/tag/v8.0.1-port.1%2B26.3) — 8.0.1-port.1+26.3 | Alpha | [Source](https://github.com/JGorbachof/caelus-api-26-3) | [Original](https://github.com/TheIllusiveC4/Caelus)
- [Placebo - Unofficial Port](https://github.com/JGorbachof/placebo-26-3/releases/tag/v10.0.2-port.1) — 10.0.2-port.1 | Alpha | [Source](https://github.com/JGorbachof/placebo-26-3) | [Original](https://github.com/Shadows-of-Fire/Placebo)
- [Mining Gadgets - Unofficial Port](https://github.com/JGorbachof/mininggadgets-26-3/releases/tag/v1.19.3-port.1) — 1.19.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/mininggadgets-26-3) | [Original](https://github.com/Direwolf20-MC/MiningGadgets)
- [Building Gadgets 2 - Unofficial Port](https://github.com/JGorbachof/buildinggadgets2-26-3/releases/tag/v26.1.2.3-port.1) — 26.1.2.3-port.1 | Alpha | [Source](https://github.com/JGorbachof/buildinggadgets2-26-3) | [Original](https://github.com/Direwolf20-MC/BuildingGadgets2)
- [Pure Suffering - Unofficial Port](https://github.com/JGorbachof/puresuffering-26-3/releases/tag/v1.6.8.5R-port.1) — 1.6.8.5R-port.1 | Alpha | [Source](https://github.com/JGorbachof/puresuffering-26-3) | [Original](https://github.com/TheAGamePlayer/The-Pure-Suffering-Mod)
- [Titanium - Unofficial Port](https://github.com/JGorbachof/titanium-26-3/releases/tag/v26.3-4.0.18-alpha.1) — 26.3-4.0.18-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/titanium-26-3) | [Original](https://github.com/InnovativeOnlineIndustries/Titanium)
- [CodeChickenLib - Unofficial Port](https://github.com/JGorbachof/codechickenlib-26-3/releases/tag/v4.6.1.1-alpha.1) — 4.6.1.1-alpha.1 | Alpha | [Source](https://github.com/JGorbachof/codechickenlib-26-3) | [Original](https://github.com/TheCBProject/CodeChickenLib)
- [Autonomous AI Mining - Prototype](https://steamcommunity.com/sharedfiles/filedetails/?id=3850342363) — 0.2.5 | Barotrauma 1.15.34.1 | Prototype
- [RimPest: Infestation Ecology (Temporary 1.7 Port)](https://steamcommunity.com/sharedfiles/filedetails/?id=3851925568) — 1.7.0.1 • RimWorld 1.7 | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3738134262)
- [\[1.7\] Despicable 2 - Core (Unofficial Fork)](https://steamcommunity.com/sharedfiles/filedetails/?id=3852050655) — 1.7.0.1 / RimWorld 1.7 | Testing | [Source](https://github.com/JGorbachof/Despicable2-Core-1.7) | [Original](https://steamcommunity.com/sharedfiles/filedetails/?id=3684988510)
- [Archite Immortals](https://steamcommunity.com/sharedfiles/filedetails/?id=3853572092) — 1.0.0 • RimWorld 1.7 | Current

[ModHub](https://jgorbachof.github.io/) | [Discord](https://discord.gg/3zPAp2vk6Q)
