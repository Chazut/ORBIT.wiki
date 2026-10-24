# Quick start

## A reliable first setup

1. Install both ORBIT parts and its [dependencies](Installation-and-updating).
2. Disable SAIN extraction and save the SAIN preset.
3. Start the SPT server and open **F12 > ORBIT > Open web config UI**.
4. On **Presets**, use Default or save a personal copy. Keep default behaviour for the first raid.
5. Leave **Ghost Mode**, **Ghost movement** and **Vanilla / faction movement** enabled.
6. Check **Factions**. A checked **Vanilla** switch means ORBIT does not take over that category's ordinary behaviour. It can still use Ghost Mode.
7. Click **Save**. Start a new raid. Restart the game first if you changed faction takeover, Vanilla switches or personality brain-name mappings.

ORBIT does not need a spawning mod to load. If you use one, it controls population and waves independently. Raid Review is optional but useful for understanding what happened off-screen.

## What to look for

- PMCs travel to different goals instead of all following the same route.
- A squad can spread near a destination and regroup or cover a looter.
- Bodies can carry loot gathered during the raid and upgraded equipment.
- Distant gunfire can come from a simulated Ghost encounter.
- Some bots keep native behaviour by design. A boss holding its usual area is not automatically stuck.

Not every squad rolls a rush, sniper post, ambush or multi-step operation. Chance, equipment, time windows, map objects and path availability all matter.

## Simple tuning recipes

| Goal | Start with |
|---|---|
| Keep more distant bots alive | **Ghost fights: Simulated**, **Frequency: Rare**, lower **Lethality**, for example 0.5x. This affects both sides, not only PMCs. |
| Reduce off-screen combat CPU cost | Use Simulated rather than Real fights. Keep Ghost Mode enabled. |
| Preserve a faction mod's behaviour | Leave its takeover OFF; keep supported native Ghost movement enabled. |
| Keep regular Scavs local | Lower **Scavs area roaming**. This is different from the Vanilla switch. |
| Make PMCs search more carefully | Adjust personality loot coverage and value thresholds. Coverage is not a global search-speed setting. |
| Make squads stay longer | Review completion, loot and time extraction triggers together. Disabling wounded emergency extraction alone does not disable the others. |
| Bring more travel toward the player | Enable **Player convergence** deliberately. It is OFF by default. |
| Add a custom locked or unlocked room | Use [Door capture](Door-capture), review the point and test it next raid. |

These are starting points, not guaranteed FPS or survival presets. Change one system at a time and keep a copy of the previous preset.

## A short first test

Use a familiar map, normal raid duration and a known population. Play long enough for objectives and extraction triggers to run. For an ordinary test, leave Quiet logging ON. For a problem reproduction, follow [Debug reports](Debug-reports-and-Raid-Review) before entering the raid.

If bots do not spawn, check the server and spawning mod first. If bots spawn but stop, identify whether they are awake or Ghost and whether ORBIT or another layer controls them. That distinction makes a report much more useful.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit.Server/Config/OrbitServerConfig.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Server/Config/OrbitServerConfig.cs)
- [Orbit/Plugin.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Plugin.cs)
