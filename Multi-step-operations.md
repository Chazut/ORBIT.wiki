# Multi-step operations

Some destinations need more than a walk to a point. ORBIT can activate power, operate a switch or reader, open a door, loot and then regroup or extract.

## Included operations

| Map | Operation | Main stages |
|---|---|---|
| Interchange | KIBA | Power, optional alarm disable, outer and inner access, loot. |
| Interchange | ULTRA Medical | Power, medical-room access, loot. |
| Interchange | Object 21WS | Power, card reader, loot. |
| Interchange | Saferoom loot | Power, optional alarm disable, urinal switch, 11SR reader, loot. |
| Interchange | Object 14 | Power, access to Saferoom, Object 14 lever, wait for its door, loot. |
| Interchange | Saferoom extraction | Access chain, loot, regroup inside, close where possible, extract. |
| Reserve | D-2 | Bunker power, gate button, wait for gate, extract. |
| Reserve | Bunker Hermetic Door | Lever activation, reach the active exit. |
| Customs | ZB-013 | Warehouse power, Factory-door access, extract. |

PlayerScavs can be enabled for the system, but **never select operations marked as requiring a key or keycard**. In this catalogue, the Reserve D-2/Hermetic operations are the credential-free routes. Other eligibility rules still apply.

## Settings

The system, PMC gate and PlayerScav gate default ON. Every operation has a weight; **0 disables that operation's selection**. Personality settings define the chance for a loot main, a prepared extraction and optional alarm disabling.

Defaults are **600 s step timeout**, **90 s loot duration** and **45 s regroup timeout**. Customs has an additional prepared-extraction multiplier of **0.5** and nearby ordinary-exit distance of **50 m**. These influence selection; they do not change the exit's game rules.

## Keys and physical interaction

This is a simulated access capability for eligible bots. The operation invokes the native unlock/card-success path **without creating or consuming an inventory key/card**. It does not mean that every bot carries the key as loot.

Power and the sequence are still meaningful. The actor must reach the correct interaction position with physical reach and obstruction checks. A bot underneath ULTRA cannot use the reader through the floor. Protected powered doors are kept out of generic forced-unlock and Marked Rush paths.

## Technical deep dive

`MultiStepCatalog` resolves known scene IDs at raid initialization and builds steps of type **Switch, Access, Wait, Loot, Regroup or Extract**. If a required object is missing, the operation is unavailable and logged. The catalogue is not a general editor for arbitrary new access chains.

`OperationPlan` chooses an actor, assigns supporting squad positions and advances only when the current stage is satisfied. Routes can use connected intermediate approaches, floor-aware searches and bounded retry state. Access to a card reader uses its proxy interaction position rather than the door centre alone.

`OperationInteraction` tracks the actor and operation ownership through asynchronous native animations. It waits for the object to settle, limits retries and can restore only the door transition it still owns. A new human/native interaction supersedes old cleanup; ORBIT must not overwrite it. Native switch chains are allowed to complete.

Operation state is integrated with ordinary loot and extraction rather than faking success by removing the bot at the destination. Conditional exit status is rechecked. The optional [Fika addon](Fika) synchronizes the resulting supported switch and door interactions.

## Limitations

Custom map changes can move or replace these objects. Variant detection and approach recovery help, but do not guarantee every overhaul has identical scene IDs and navigation. A new Marked room is not a substitute for authoring a new powered operation. Train and item-gated exits outside supported handling remain separate limitations.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Systems/MultiStepCatalog.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/MultiStepCatalog.cs)
- [Orbit/Systems/OperationPlan.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/OperationPlan.cs)
- [Orbit/Systems/OperationInteraction.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/OperationInteraction.cs)
- [Orbit/Navigation/OperationSwitchReach.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Navigation/OperationSwitchReach.cs)
- [Shared/MultiStepSettings.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/MultiStepSettings.cs)
