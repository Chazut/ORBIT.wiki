<p align="center"><img src="https://raw.githubusercontent.com/Chazut/ORBIT/c6284485bb7f0842a27702d680674c1b13e50815/branding/orbit-logo-1024.png" width="120" alt="ORBIT logo"></p>

# ORBIT 3.0

**Objective-driven Raid Bot Intelligence Tactics** gives bots plans for their raid: travel as a squad, search useful places, loot, upgrade equipment and leave through an extract. Ghost Mode keeps distant activity running while reducing the cost of the bots' physical simulation.

This wiki covers **ORBIT 3.0 for SPT 4.1.x**, including its client, server configuration and optional Fika addon. Technical explanations and default-value tables remain pinned to [the beta 9 snapshot at c628448](https://github.com/Chazut/ORBIT/tree/c6284485bb7f0842a27702d680674c1b13e50815); each feature page lists its source references. Check your installed version and its changelog for later fixes.

## Start here

| I want to... | Read this |
|---|---|
| Install, update or remove ORBIT | [Installation and updating](Installation-and-updating) |
| Set up my first raid | [Quick start](Quick-start) |
| Understand the web UI and F12 | [Configuration guide](Configuration-guide) |
| Find a setting and its default | [Settings reference](Settings-reference) |
| Check another mod | [Compatibility](Compatibility) |
| Fix a problem or send a report | [Troubleshooting](Troubleshooting) and [Debug reports](Debug-reports-and-Raid-Review) |
| Make and share a preset | [Presets and addons](Presets-and-addons) |
| Add a room for bots to rush | [Door capture](Door-capture) |
| Find built-in Rush candidates | [Map and Rush catalogue](Map-and-rush-catalogue) |
| Understand the implementation | [Technical architecture](Technical-architecture) and the deep dive on each feature page |
| Learn about the developer, AI usage and ORBIT's origins | [About ORBIT](About-ORBIT) |

## Feature guide

| System | What it does |
|---|---|
| [Bot control and factions](Bot-control-and-factions) | Decide which bots ORBIT directs and which keep their original behaviour. |
| [Personalities](Personalities) | Use SAIN personalities to vary goals, looting, travel and extraction. |
| [Objectives](Objectives) | Choose quest visits, kill hotspots, loot areas and special objectives. |
| [Squads and travel](Squads-and-travel) | Split nearby tasks, cover a looter, rally to danger and choose travel styles. |
| [Looting](Looting) | Search containers, collect loose loot and loot bodies with value and capacity rules. |
| [Equipment upgrades](Equipment-upgrades) | Compare and equip useful weapons, armour and carrying equipment. |
| [Extraction](Extraction) | Leave for loot, time, completed goals or a wounded emergency. |
| [Rush objectives](Rush-objectives) | Rush spawn sectors, boss sites, rooms or custom destinations. |
| [Sniper objectives](Sniper-objectives) | Send a suitable scoped PMC to a firing post while squadmates cover. |
| [Ambush and camping](Ambush-and-camping) | Hold kill hotspots or camp an extract after other goals. |
| [Airdrops](Airdrops) | Approach a falling crate, cover it, loot it and resume the raid. |
| [Multi-step operations](Multi-step-operations) | Use power, switches, doors and readers to reach special loot or exits. |
| [Ghost Mode](Ghost-mode) | Sleep distant bodies, keep supported activity running and wake safely. |
| [Native Ghost behaviour](Native-ghost-behaviour) | Keep supported vanilla and faction behaviour moving without takeover. |
| [Ghost combat and vision](Ghost-combat-and-vision) | Resolve distant encounters with visibility, equipment, wounds and casualties. |
| [Ghost hearing](Ghost-hearing) | Let eligible groups investigate real and simulated gunfire. |
| [Zones and map settings](Zones-and-map-settings) | Tune attraction, repulsion, floors, bot filters and map overrides. |
| [Doors and navigation](Doors-and-navigation) | Route through doors and recover from failed or interrupted movement. |
| [Fika](Fika) | Synchronize supported Ghost audio, door and switch operations across clients. |
| [Performance](Performance) | Understand CPU savings and measure frame-time problems. |

## What ORBIT does not do

ORBIT does not spawn bots, choose their initial loadouts, change spawn waves or complete the human player's quests. SAIN or the native AI still handles awake aiming, shooting and ordinary combat decisions. ORBIT's simulated Ghost fights are a separate system. The sniper feature has a limited post-retention integration, explained on its page.

There is no promise of a fixed FPS gain or universal compatibility with every mod. The [compatibility page](Compatibility) separates direct integrations, ordinary coexistence and overlapping systems.

## Project links

- [GitHub repository](https://github.com/Chazut/ORBIT)
- [Releases](https://github.com/Chazut/ORBIT/releases), checking the version and SPT target before downloading
- [Issues](https://github.com/Chazut/ORBIT/issues)
- [ORBIT Discord thread](https://discord.com/channels/875684761291599922/1509314495019745451)
- [About ORBIT, project history and credits](About-ORBIT)
- [License](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/LICENSE)

## Terms used here

**Awake** means the physical bot is active. **Ghost** means ORBIT has put its body to sleep. **Native** means its original AI or faction mod chooses its behaviour. **Takeover** means ORBIT directs its activities outside combat. These are different choices: a native bot can still be in Ghost.

**Main objective** is a squad's larger goal. **Point of interest (POI)** is a smaller destination such as a container or a patrol point. **PlayerScav** in settings means an AI bot marked as a simulated player scav, not the human playing a scav raid.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Plugin.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Plugin.cs)
- [Orbit.Server/ModMetadata.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Server/ModMetadata.cs)
- [Orbit/Core/OrbitManager.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Core/OrbitManager.cs)
