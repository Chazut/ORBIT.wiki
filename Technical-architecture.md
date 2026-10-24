# Technical architecture

ORBIT has three main deliverables: a BepInEx client plugin, an SPT server mod with a web UI, and an optional Fika bridge. Shared source files define settings and map data used on both sides.

## From configuration to a moving bot

```text
Web UI / preset library
        |
        v
Saved active preset + zones (SPT server)
        |
        v
/orbit/config and map data -> client startup / raid startup
        |
        v
Map variant + map overrides -> OrbitManager
        |
        +--> eligible bot -> agent + squad -> main plan
        |                                  |
        |                                  v
        |                         strategy -> action -> movement / loot / interaction
        |
        +--> native bot -> native AI, with supported native Ghost adapter
        |
        +--> DormancySystem -> sleep / simulate / wake
```

This is a flow of responsibility, not a separate thread for each box. Unity and game-object changes must still respect the game runtime.

## Client lifecycle and ownership

`Plugin` binds F12 settings, registers BigBrain layers and installs patches. `OrbitManager` is created for the raid and wires the agent/squad registries, waypoint field, movement, look, doors, navigation jobs, actions, strategies and dormancy.

Map variant detection and effective map overrides happen before the waypoint systems are created. Bot registration classifies the role and checks takeover policy. Controlled bots get ORBIT agents; native bots do not need an agent simply to participate in supported Ghost behaviour.

The ORBIT brain layer is priority **19**, below SAIN's normal combat layer at **20**. Ordinary travel yields when combat takes ownership. Limited sniper post-retention hooks are documented separately; this layer ordering is not a promise that no optional integration ever influences a decision.

Raid cleanup unsubscribes events, retires loot handlers, clears transient operation/sniper/Ghost state and finishes diagnostics. Death and despawn both matter: a despawn does not necessarily go through the same player-death callback.

## Data and execution

| Area | Responsibility | Main source area |
|---|---|---|
| Core / entities | Live agents, squads, registrations and lifecycle | `Orbit/Core`, `Orbit/Entities` |
| Brain / SAIN bridge | Eligibility, behaviour layer, personality mapping, main plans | `Orbit/Brain`, `Orbit/Sain` |
| Strategies and actions | Turn squad goals into individual tasks and handle completion/interruption | `Orbit/Tasks` |
| Waypoints / zones | Candidate destinations, map fields, floors, main-objective locations | `Orbit/Systems/WaypointSystem*`, `Shared` |
| Navigation | Staged path queries, doors, special exit approaches and recovery | `Orbit/Navigation`, `Orbit/Systems/MovementSystem*` |
| Loot | Value filtering, container/corpse traversal, transfers and equipment decisions | `Orbit/Looting` |
| Ghost | Sleep policy, native adapters, movement, encounters, hearing and waking | `Orbit/Systems/DormancySystem*`, `NativeGhost*` |
| Diagnostics | Journals, captures, debug ZIPs and RR snapshots | `Orbit/Helpers` |
| Server and UI | Validation, persistence, presets, addons, zones and debug relay | `Orbit.Server` |
| Fika bridge | Optional audio, door/interaction and scope messages | `Orbit.Fika` |

The code uses reusable entity/component arrays and task registries. A larger squad objective is distinct from an individual action such as reaching a position or transferring an item. That separation lets the group resume after combat or an interrupted interaction without treating every action as a new raid objective.

## Expensive work and cancellation

Path and candidate searches are staged and budgeted. Scene data and reflective metadata are cached where practical. Looting and door operations track the actor/owner and whether work is still valid when an asynchronous callback completes.

This is essential around Ghost transitions. Disabling a body while an unrelated native transaction still owns it can be unsafe, so native decisions and optional healing/loot APIs are guarded. Unsupported activity stays awake or falls back instead of being blindly simulated.

Debug HTTP/file/archive work runs in background jobs with bounded deadlines. These are different from Unity navigation and inventory work, which cannot be moved to an arbitrary background thread just to hide frame cost.

## Server persistence

The server serves the saved active preset through `/orbit/config`. The preset library is the source of truth; generated configuration and zone files are mirrors used by the game and tooling. Partial addon updates merge supplied sections without resetting unrelated user choices. Protected presets are edited through copies.

Configuration normalization and validation handle defaults, schema compatibility and bounds. The legacy JSON name **`ai_limiter`** remains the Ghost Mode section to keep existing files readable. `config_version` is a configuration schema marker, not the mod release version.

See [Presets and addons](Presets-and-addons) for export/import semantics and [Settings reference](Settings-reference) for the complete default schema.

## Public integration surfaces

`Orbit.Api` contains the public telemetry DTOs and accessors. Prefer these over reflection into internal classes.

| API | Intended use |
|---|---|
| `OrbitTelemetry.IsAvailable` | Check whether a raid manager is available before reading raid data. |
| `OrbitTelemetry.IsBotDormant(profileId)` | Sample the current Ghost state without inferring it from position. |
| Objective and hearing snapshot methods | Read current supported state; missing state can return null. |
| `DrainGhostWakes`, `DrainGhostHearing`, `DrainGhostFights` | Consume bounded event queues. They are not a non-destructive history API. |
| `OrbitEvents` | Subscribe to Ghost-fight sound resolution and stop events. |
| `OrbitScopeViews` | Provide/read supported local and remote optic information. |
| Door / interaction events | Integrate with the supported operation state transitions used by the Fika bridge. |

Queue limits are 1,024 wake events, 512 hearing events and 256 fight records. A second consumer draining the same queue can remove records before the first sees them. Snapshot availability also changes across raid teardown; null is a normal state to handle.

The manager exposes registration callbacks for components, actions and strategies. These are lower-level extension points, not a promise that any arbitrary behaviour can be hot-loaded safely. For ordinary custom rooms and destinations, use a preset/addon and the supported Rush schema first.

## Reading a feature implementation

Start at the feature page's **Source references**. Then follow four things: eligibility, plan creation, execution, and interruption/cleanup. Looking only at the successful action path misses important behaviour such as no candidate, path timeout, combat interruption, ownership loss and wake cancellation.

The wiki is pinned to beta 9. Source links use its commit so a later branch change does not silently alter the evidence behind an explanation.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Plugin.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Plugin.cs)
- [Orbit/Core/OrbitManager.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Core/OrbitManager.cs)
- [Orbit.Server/Routers/ConfigRouter.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Server/Routers/ConfigRouter.cs)
- [Orbit/Api/OrbitTelemetry.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Api/OrbitTelemetry.cs)
- [Orbit/Api/OrbitEvents.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Api/OrbitEvents.cs)
- [Orbit/Api/OrbitScopeViews.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Api/OrbitScopeViews.cs)
- [Orbit/Api/OrbitInteractionEvents.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Api/OrbitInteractionEvents.cs)
