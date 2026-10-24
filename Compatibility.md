# Compatibility

This page describes integrations present in **3.0.0-beta.9**. A code integration is not proof that every version, map and combination has been tested in a live raid. Keep a backup and change one overlapping system at a time when investigating a problem.

## Required components

| Component | Role |
|---|---|
| SPT 4.1.x | This release targets the 4.1 server API. Use dependency builds for your exact SPT version. |
| BigBrain | Registers ORBIT's behaviour layer. |
| Waypoints | Supplies the navigation support ORBIT expects. |
| SAIN | Supplies combat AI and personality information. |
| ORBIT server component | Supplies the configuration, presets, zones, web UI and report relay. Install it with the matching client. |

Use the links and package layout in [Installation and updating](Installation-and-updating).

## Other mods and systems

| Mod or category | Integration or practical advice |
|---|---|
| SAIN | Required. Disable SAIN extraction when ORBIT is responsible for extraction. SAIN's vanilla Scav switch and ORBIT's vanilla Scav switch have different purposes. See [bot control](Bot-control-and-factions). |
| SAIN forks, including zzap | ORBIT uses SAIN's plugin identity, brain behaviour and personality API. Keeping those interfaces can allow a fork to work, but this wiki does not certify every fork release. Keep a known-working backup. Added combat behaviours and fork-specific extraction settings need separate testing. |
| Bot Healing Fixes | An explicit compatibility guard skips its medicine routine while a bot is in native Ghost. Awake healing remains the mod's responsibility. An unrecognized API must not be assumed supported. See below. |
| Raid Review | Optional. ORBIT exposes telemetry and can include RR data in a debug ZIP. A portable RR archive is requested only when the installed RR exposes the export feature. Older RR builds can have different display support. |
| Fika | Use the matching optional ORBIT Fika addon on every game instance involved. See [Fika](Fika). The ordinary server process is not a bot host. |
| PiP Disabler | Optional integration reads its active optic, zoom and freelook state for scoped waking. It uses known API members and falls back to normal reads if they are unavailable. Remote scope views need the matching Fika bridge. |
| Pack 'n' Strap | Recognizes the mod's searchable belt in the corpse's armband slot so its contents can be considered during corpse looting. This is a targeted integration, not a replacement for that mod. |
| ABPS and other spawn/loadout mods | ORBIT starts managing eligible bots after they exist. It does not create spawn waves or pick initial loadouts. A spawn problem needs spawn-mod/server evidence. New roles can still require faction mapping. |
| Faction mods | Includes role and Ghost policies for several custom factions. Some keep native duties, some can be taken over. Use [Bot control and factions](Bot-control-and-factions); a faction switch does not guarantee every external AI action can run in Ghost. |
| External AI limiters, including AILimit | Do not let two systems independently sleep or reactivate the same bots. Disable the overlapping limiter or ORBIT Ghost Mode. |
| Questing Bots / Looting Bots | Objective, movement and looting ownership can overlap. Avoid having both systems direct the same bots; also disable overlapping sleeping. ORBIT has its own objectives and looting and does not require these mods. |
| DoorDash | Not an ORBIT requirement. ORBIT implements the door interactions needed for its own routes and operations. An additional door mod still needs testing for ownership conflicts. |
| Smoothie | Users, including ORBIT's author, have reported off-screen movement/animation pauses with the combination. It is not recommended with ORBIT until isolated tests establish that the installed versions work together. This is a reported interaction, not a claim that every Smoothie setting or version is broken. |
| Interchange / Lighthouse reworks | Variant detection and separate zone keys exist for supported layouts. Use the right map variant. New geometry, relocated doors and disconnected paths still need suitable points and navigation data. |
| Fog and graphics mods | Ghost visibility reads gameplay weather and supported AI vision information. It does not sample every visual fog volume or rendered pixel. A visual mod looking darker or foggier does not prove identical Ghost vision. |
| Mods changing awake aim, reactions or healing | Those behaviours remain with SAIN/native AI and the respective mods. ORBIT does not globally rebalance awake combat. |

## Bot Healing Fixes: exact boundary

The compatibility code looks for the known asynchronous medicine method and guards it before it touches a sleeping native bot. A compatible blocked call completes without running that body's medicine work. When the bot is awake, ORBIT lets the original routine run.

If the required hook cannot be installed, the native Ghost system avoids assuming that sleeping with that integration is safe. This is deliberately narrower than disabling Bot Healing Fixes for the entire raid. A bot stuck healing while awake still needs a timeline and logs to identify the cause. [Create a debug report](Debug-reports-and-Raid-Review) with Quiet logging OFF and all log levels enabled before reproducing it.

## Compatibility decisions in the code

ORBIT combines explicit BepInEx dependencies, optional plugin detection, guarded reflection and bot-role policies. Required dependencies fail visibly at startup. Optional integrations should either bind to the known interface or leave a fallback, rather than scan every loaded assembly during each bot update.

The main boundary is **who owns the bot right now**: native AI, ORBIT travel, a loot transaction, a special operation, combat, or Ghost. Good compatibility preserves that boundary. A mod being loaded successfully is only the first check; movement, interruption, wake and raid cleanup also matter.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Plugin.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Plugin.cs)
- [Orbit/Brain/OrbitBrainLayer.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Brain/OrbitBrainLayer.cs)
- [Orbit/Patches/BotHealingFixesCompat.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Patches/BotHealingFixesCompat.cs)
- [Orbit/Interop/PipDisablerCompat.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Interop/PipDisablerCompat.cs)
- [Orbit/Looting/PackNStrapCompat.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Looting/PackNStrapCompat.cs)
- [Orbit/Systems/GhostVisibility.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/GhostVisibility.cs)
