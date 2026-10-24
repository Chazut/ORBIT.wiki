# Fika

ORBIT can run where Fika owns the bots: on the hosting player's game or on a headless game client. The optional **ORBIT Fika Bridge** synchronizes additional ORBIT activity with joining players.

The addon in this source baseline is **1.2.0-rc.3**, with plugin version `1.2.0`. It requires Fika and ORBIT `3.0.0` or newer. Release-candidate status matters: a working source integration still needs testing with your actual host and client versions.

## Install in the right places

| Machine / process | What belongs there |
|---|---|
| SPT server | ORBIT server mod and shared configuration. A standalone server executable does not load BepInEx plugins. |
| Player hosting the bots | ORBIT client, its required dependencies, Fika and the ORBIT Fika addon. |
| Headless game client, when used | The same required client-side pieces and addon. This is the bot owner instead of the player host. |
| Joining players | Matching ORBIT client/dependencies and the same Fika addon version for the supported synchronization. |

Installing a client DLL on a machine that only runs the SPT server does not make it execute. The number of physical computers is less important than which game instance owns the bots.

## What the addon synchronizes

- **Ghost gunfire:** simulated fights resolved by the bot owner produce positional sounds for other players, using their own listener position. Shot schedules and stop notifications prevent obsolete bursts continuing after the fight ends.
- **ORBIT door operations:** supported doors touched by ORBIT can reconcile their state independently of whether a remote bot's animation was seen.
- **Multi-step interactions:** supported switches/readers/doors used by special operations are included in the interaction bridge.
- **Scope views:** supported remote optic/FOV information, including PiP Disabler, helps the bot owner apply scoped waking for joining players.

This is not a global replacement for Fika's bot, corpse, inventory or door replication. It does not promise to repair every invisible corpse or unrelated door desynchronization.

## Technical deep dive

The bot owner resolves Ghost fights once. Remote clients replay the sound plan; the owner does not play a second copy of its own plan. Stop events remove queued or ongoing obsolete audio, and network teardown clears pending state.

Door synchronization tracks the relevant live scene objects. State updates use identity, revisions and acknowledgements so an older ORBIT operation cannot overwrite a newer native interaction. Reconnect synchronization reconciles supported objects that still exist. Locally owned interactions and unsupported objects are not treated as unrestricted remote commands.

Scope information is rate limited to four updates per second and expires after 1.5 seconds without an update. Capability negotiation avoids sending new scope packets to peers that do not support them. Stale or missing scope data must not become a permanent wake request.

## Debug ZIPs in co-op

The core ORBIT debug relay uses the SPT server transport and is separate from the optional Fika addon. A player's report can request the matching host-side report, including the bot owner's diagnostics and RR data when available. The ZIP records missing, cached and failed parts instead of pretending they were collected.

For a door issue, include the map, door location, who hosted the bots, addon versions on each game instance, and whether the door was opened by a bot or player. Capture the report soon after the problem. See [Debug reports and Raid Review](Debug-reports-and-Raid-Review).

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit.Fika/README.md](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Fika/README.md)
- [Orbit.Fika/OrbitFikaPlugin.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Fika/OrbitFikaPlugin.cs)
- [Orbit.Fika/DoorSyncBridge.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Fika/DoorSyncBridge.cs)
- [Orbit.Fika/ScopeSyncBridge.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Fika/ScopeSyncBridge.cs)
- [Orbit/Helpers/DebugRelayTransfer.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Helpers/DebugRelayTransfer.cs)
