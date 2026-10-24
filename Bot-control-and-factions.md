# Bot control and factions

Two independent questions matter: **who chooses the bot's activity**, and **whether its body is awake**.

| State | Who chooses destinations? | Does it follow ORBIT zones? |
|---|---|---|
| ORBIT-controlled, awake | ORBIT outside combat; SAIN/native combat takes priority | Yes, where the objective uses zones |
| ORBIT-controlled, Ghost | ORBIT's objectives and movement | Yes |
| Native, awake | The game's AI or faction mod | No |
| Native, Ghost | Supported native decisions, through ORBIT's Ghost adapters | No |

## Default control

ORBIT directs ordinary PMCs and eligible Scavs/PlayerScavs. Goons, Cultists and Bloodhounds have Vanilla opt-outs. **Vanilla raiders** and **Vanilla rogues** are ON by default, so those categories retain native behaviour.

Faction takeover defaults are OFF for UNTAR, RUAF, Black Division and Combine Soldiers, and ON for ISB. These toggles only matter if the corresponding mod is present. **ISB White Tusks always retain their original behaviour**, regardless of the ISB toggle. Gluhar and his scout role are also explicitly excluded from ORBIT takeover even though their brain names are used by other supported bots.

Turning takeover ON does not change a faction's spawn system, equipment or identity. It changes who directs its eligible non-combat activities. It does not turn every boss or faction bot into a full PMC objective user: main-objective generation is restricted to PMCs and AI PlayerScavs.

## Scavs, PlayerScavs and SAIN's Vanilla option

**Vanilla scavs in ORBIT** means ORBIT leaves regular bot Scavs to their original activity system. AI PlayerScavs are explicitly separate. **Vanilla Scavs in SAIN** controls SAIN's own participation. They are not the same switch, and SAIN not managing a Scav does not by itself prove that ORBIT cannot control it.

A native loot label such as `Go To Loot Point Node` can be correct for a native Scav. If an apparently eligible Scav never receives an ORBIT task, use a report to inspect its actual role, brain, layer changes and ORBIT registration. Do not diagnose this from the nickname or a single Raid Review colour alone.

## Area roaming and sprint

Area roaming is rolled once per squad per raid. Defaults are **20% Scavs**, **100% Goons**, **100% Bloodhounds**. A failed roaming roll keeps a squad local; it does not disable ORBIT or freeze the squad.

Non-PMC sprint propensity defaults to **0 for Scavs** and **0.5 for the other listed categories**. It affects travel while ORBIT controls movement, not a fixed percentage of total raid time. PMC travel uses its personality settings. Native and SAIN combat movement retain their own rules.

Save and restart the game after changing takeover or Vanilla switches.

## Technical deep dive

`Plugin` registers `OrbitBrainLayer` at BigBrain priority **19**, below the normal SAIN combat layer at **20**. The layer's constructor evaluates role exclusions before creating an ORBIT `Agent`. An excluded bot has no normal ORBIT objective agent, but the dormancy system can still track it as a native bot.

Role checks distinguish AI PlayerScavs from regular Scavs even when both use `assault`. Faction plugin GUIDs and role-name markers identify supported integrations. MoreBotsAPI hunt squads also use ownership information from their spawn marker, so an UNTAR hunter is not accidentally treated as a generic vanilla Raider. Unknown hunt owners keep native behaviour.

When a higher-priority layer takes over, ORBIT releases its movement ownership and prepares the native mover to resume. The same physical bot is retained. A runtime brain recreation reuses its existing ORBIT agent instead of adding a second squad member.

See [Native Ghost behaviour](Native-ghost-behaviour) for the separate support rules used when bodies sleep.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Plugin.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Plugin.cs)
- [Orbit/Brain/OrbitBrainLayer.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Brain/OrbitBrainLayer.cs)
- [Orbit/Core/OrbitManager.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Core/OrbitManager.cs)
- [Orbit.Server/Config/OrbitServerConfig.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Server/Config/OrbitServerConfig.cs)
