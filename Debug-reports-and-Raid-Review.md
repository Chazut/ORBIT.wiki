# Debug reports and Raid Review

ORBIT can create a ZIP containing its diagnostics and available context for the current or retained raid. Raid Review is optional; its absence does not prevent an ORBIT report.

## Create a report

1. In **F12 -> ORBIT**, set **Quiet logging OFF** and tick **all Log levels** before reproducing a behaviour bug.
2. For frame-time problems, also turn **Performance logging ON** before the raid. It works even with Quiet ON for a performance-only test.
3. Reproduce the problem and note the bot name, map and approximate raid time.
4. Press **Create debug ZIP** in F12. Wait for the status to finish, then use **Open debug folder**.
5. Send the generated ZIP with a short description and the relevant mod versions.

Reports are written under `BepInEx/ORBIT/debug`. Performance journals and captures live under `BepInEx/ORBIT/diagnostics`. Export promptly: the local retained-raid mechanism is not an unlimited history browser.

## What is collected

The exporter gathers available ORBIT configuration/context, client logs, diagnostics and the selected raid's records. A report manifest describes which sections were collected, missing, cached or failed. The exact contents depend on what was recorded and which integrations are installed.

Server startup and spawn errors may need the SPT server log as well. Do not assume a client ZIP contains every log from a separate machine. Logs and replays can contain player/bot names and local paths; check them before posting a report publicly.

## Raid Review integration

ORBIT uses RR's read-only HTTP API rather than opening its SQLite database from the game. It matches the raid using available identity, profile, map and time information. It refuses to silently choose an ambiguous unrelated raid.

Depending on the installed RR version, the report can include positions, loot, objectives, switches, airdrops, Ghost wake/hearing/fight records and other available data. **The portable `raid-export.zip` is requested only when RR exposes that export feature.** It is not a new mandatory dependency and older clients are not assumed to support it.

A finished raid may have a cached snapshot. An in-progress snapshot is provisional and can be refreshed. Slow or unavailable endpoints are recorded as partial results so useful local evidence is still available.

### Reading RR correctly

An ORBIT main objective, an immediate behaviour and an awake/Ghost flag describe different layers. A bot can travel for a larger goal, interrupt it to fight, then resume. Native bots do not gain ORBIT main goals merely because Ghost Mode moves them. Conversely, a missing display label can be an RR integration problem rather than a missing runtime action. Check versions and logs before deciding which.

## Co-op and host evidence

The joining player's report can ask the server relay for the matching bot owner's report. Local evidence remains separate from the host section. This relay is part of core ORBIT and does not require the optional Fika audio/door addon.

The relay uses bounded chunks of **128 KiB**, paced to about **1 MiB/s per direction**, with a **256 MiB** compressed transfer limit. Server cache retention is bounded by **24 hours**, **32 raids** and **1 GiB**. A cache entry still needs to match the raid identity. Older sessions without shared identity can remain local-only.

If the host is unavailable and no matching cached report exists, the exporter reports the missing section. The UI can cancel a host transfer while keeping the local ZIP. It does not promise retrieval of any arbitrarily old raid.

## Technical deep dive

ZIP creation, file reads and RR HTTP downloads run through background export work rather than blocking a Unity frame with a full archive operation. Downloads have header, inactivity and total deadlines, size limits and cancellation. Returned archive/raid identities are checked before inclusion.

ORBIT's public telemetry supplies read-only snapshots and bounded event queues for consumers such as RR. Queue drains consume their entries, so addon authors must coordinate consumers instead of assuming unlimited replay. The API is described in [Technical architecture](Technical-architecture).

Logging is also bounded. Verbose Info/Debug messages are queued for background writing, while warnings and errors remain immediate. Sustained overload can drop verbose messages and reports that fact. Turning on every level helps reproduce a behaviour issue, but cannot guarantee every message survives unlimited logging pressure.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Helpers/DebugExport.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Helpers/DebugExport.cs)
- [Orbit/Helpers/DebugArchive.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Helpers/DebugArchive.cs)
- [Orbit/Helpers/RaidReviewDebug.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Helpers/RaidReviewDebug.cs)
- [Orbit/Helpers/DebugRelayTransfer.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Helpers/DebugRelayTransfer.cs)
- [Orbit.Server/Debugging/DebugRelayStore.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Server/Debugging/DebugRelayStore.cs)
- [Shared/DebugRelayProtocol.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/DebugRelayProtocol.cs)
- [Orbit/Api/OrbitTelemetry.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Api/OrbitTelemetry.cs)
