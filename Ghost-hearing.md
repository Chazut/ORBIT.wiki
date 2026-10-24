# Ghost hearing

Eligible sleeping groups can investigate real gunfire and simulated Ghost fights. This creates off-screen reactions without giving every bot a permanent target on the human player.

## Controls

**Investigate gunfire while in Ghost** defaults ON. Both Ghost movement and the appropriate native movement support are needed for groups that must travel.

| Listener group | Unsuppressed range | Suppressed range |
|---|---|---|
| PMCs / PlayerScavs | 350 m | 120 m |
| Vanilla categories | 200 m | 80 m |
| Supported modded factions | 350 m | 120 m |

These ranges belong to the **listener category**, not the shooter. They are simulation eligibility ranges, separate from the player's audio volume settings.

Default rules are **4 real shots**, **150 s investigation cooldown**, **45 s gunfire memory** and **60 m grouping radius**. A simulated fight already counts as combat activity. Nearby real shots are grouped into a remembered event rather than producing a fresh roll for every bullet.

PMC base chances are 3% Timmy, 8% Cautious, 30% Average, 60% Aggressive and 85% Very aggressive. PlayerScavs default to 20%. Other supported categories have their own controls in the [settings reference](Settings-reference).

Distance reduces the final chance to half of its base at the hearing limit. A configured 100% therefore does not guarantee investigation at every distance. Zero disables investigation for that category.

## Who keeps their post?

Sniper Scavs never investigate through this system. UNTAR/RUAF checkpoint guards retain their post; supported hunters can investigate. Unknown custom hunt owners are not automatically granted a generic Raider hearing policy. Existing rushes, operations, extraction and other committed activities can prevent a detour.

## Technical deep dive

The system hooks real gunfire and records bounded spatial noise events. It tracks source profiles, source squads, last-shot time and which groups already rolled. A group does not investigate its own fire, and it rolls once per remembered firefight whether it accepts or rejects.

The effective roll is approximately:

```text
chance = category/personality base chance * lerp(1, 0.5, distance / hearing range)
```

On success, an ORBIT squad gets a temporary noise position and expiry/cooldown state. Native groups use a separate detour adapter that can restore their original movement intent. The temporary target is the recorded noise area; it is not continuous tracking of an unseen shooter.

Category detection recognizes supported faction roles, hunt markers and checkpoint ownership. Optional reflection accessors are cached and bounded. Telemetry records the actual roll and reason rather than generating another random result for Raid Review.

Use `GHOST HEARING` diagnostics and the replay hearing data to distinguish out-of-range, cooldown, category exclusion, a failed probability roll and a blocked route.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Systems/DormancySystem.Hearing.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/DormancySystem.Hearing.cs)
- [Orbit/Systems/GhostHearingPolicy.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/GhostHearingPolicy.cs)
- [Orbit/Systems/NativeGhostSystem.Hearing.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/NativeGhostSystem.Hearing.cs)
