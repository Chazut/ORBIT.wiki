# Extraction

ORBIT-controlled **PMCs and AI PlayerScavs** can leave the raid. Regular Scavs do not use this extraction system. Turn SAIN extraction OFF to avoid two systems trying to direct the same bot.

## Departure triggers

| Trigger | Behaviour |
|---|---|
| All main objectives complete | The squad heads for an eligible exit if this switch is enabled. |
| Loot threshold | Successful gained loot is compared with the living members' resolved thresholds. |
| Solo loot threshold | A member crossing its own threshold rolls once to leave alone; default chance is 50%. |
| Time window | Each squad rolls a remaining-time threshold; defaults are 10-30% of total raid time left. |
| Wounded emergency | A badly wounded eligible bot without usable meds can break off; recovery can cancel the emergency and rejoin the group. |

**PMCs may extract** and **PlayerScavs may extract** gate these triggers. Disabling only emergency extraction does not disable loot, time or completed-objective departures.

For a 40-minute raid, the default time window means a sampled departure threshold between **4 and 12 minutes remaining**. It is not a promise to extract successfully before the clock ends: travel, combat and exit availability still matter.

## Exit choice

ORBIT checks category permissions, current exit state, requirements and spawn-side eligibility. An extract close to the bot is not necessarily allowed. A missing profile entry point can be derived from the nearest appropriate spawn marker.

Long routes can be approached through connected intermediate legs. A failed path does not authorize an exit on the wrong spawn side. Shared-timer exits can coordinate arriving bots. Conditional routes such as D-2 and ZB-013 use [multi-step operations](Multi-step-operations).

On Reserve, this baseline permits supported multi-step exits, suitable no-backpack exits and **Scav Lands converted to a paid SharedTimer/TransferItem exit**. Ordinary co-op extraction requirements are still rejected. That is conditional support for the converted runtime requirement, not a claim that every possible extraction overhaul works.

## No-backpack exits

The default **Allow no-backpack exits with an empty bag or in an emergency** switch allows planning when the bot has no bag, an empty bag, or a wounded emergency departure. For a squad departure, every member remaining with the squad must qualify.

The bot drops its **real backpack** near the entrance using the inventory throw operation. Contents remain lootable. It must actually have an empty backpack slot before completing the exit; the setting does not make a full bag disappear.

## Technical deep dive

Loot triggers use successful gained-loot stats and sum living members' individual thresholds. After a member dies, a departure caused only by loot can be cancelled if the survivors are now below their recomputed total. Time-based or completed-goal departures do not disappear for that reason. Valuable dead-member recovery can then become a detour.

Solo loot chance is rolled once per member after its threshold is crossed. Repeated pickups do not keep rerolling a failed chance into eventual certainty. While a Marked room is being collected, normal loot-threshold departures wait for that room handoff; urgent/time paths retain their priority.

The exit search filters unsupported requirements before route work. Train, ordinary scav cooperation, item/skill and other special requirements without an implemented path remain excluded. No-backpack preparation is a specific supported exception. Do not assume a Red Rebel or every new special exit is supported just because a zone can be drawn near it.

Near the exit, physical arrival, trigger state and required preparation are checked. Ghost travel can continue toward an exit, with a wake close enough for the physical extraction stage. Multi-step operations keep their power/gate state separate from ordinary routing.

## If a bot will not leave

Check its departure reason, category switch, remaining time, active combat, carried backpack and eligible exits. A Raid Review disappearance alone is not proof of extraction; death and external despawn are distinct. Include the map, spawn side and report when an authorized exit cannot be reached.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Tasks/Actions/LootContainerAction.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Tasks/Actions/LootContainerAction.cs)
- [Orbit/Tasks/RaidTimeExtraction.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Tasks/RaidTimeExtraction.cs)
- [Orbit/Systems/WaypointSystem.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/WaypointSystem.cs)
- [Orbit/Navigation/NoBackpackExfil.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Navigation/NoBackpackExfil.cs)
- [Orbit/Core/OrbitManager.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Core/OrbitManager.cs)
