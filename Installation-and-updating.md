# Installation and updating

## Requirements

This version targets **SPT 4.1.x**. Install compatible versions of:

- [BigBrain](https://sp-mod.com/mod/902/bigbrain)
- [Waypoints](https://sp-mod.com/mod/827/waypoints-expanded-navmesh)
- [SAIN](https://sp-mod.com/mod/791/sain-solarints-ai-modifications-full-ai-combat-system-replacement)

These are hard client dependencies. ORBIT also needs its own **server mod** for the web UI, saved presets and matching client configuration. Fika, Raid Review, ABPS, APBS and DoorDash are **not** hard dependencies of ORBIT.

## Install

1. Close the game and stop your SPT server normally.
2. Install the dependencies for your SPT version.
3. Obtain the matching ORBIT 3.0 package. Check the package version; the latest stable release can be older than this wiki.
4. Extract the complete package into the **game root**, where `EscapeFromTarkov.exe` is located. Merge its folders with the existing ones.
5. Start the SPT server, then the launcher and game.
6. In F12, open **ORBIT > Open web config UI**. The usual local address is `https://127.0.0.1:6969/orbit`; use your actual server address if it differs.
7. Follow [Quick start](Quick-start) before your first test.

The normal 4.1 layout contains:

```text
<game root>/
  BepInEx/plugins/ORBIT/ORBIT.dll
  SPT_Runtime/user/mods/ORBIT/Orbit.Server.dll
```

Do not extract a folder such as `ORBIT-3.0.0-beta.9` into the game and leave the real `BepInEx` folder one level too deep. Do not install two copies of `ORBIT.dll` in different plugin folders.

For a remote server, put the server part on that machine and the client part on each relevant game installation. [Fika](Fika) explains the additional multiplayer setup.

## SAIN setup

Turn **SAIN Extract Behavior OFF** so it does not compete with ORBIT's extraction. In the SAIN web UI this is under **Global Settings > General > Extract**. Save the selected SAIN preset. Menu wording can differ in forks.

SAIN chooses personalities; ORBIT reads them. You can keep your preferred SAIN combat difficulty and personality distribution. A preset that assigns only a few personality types will naturally produce less variety in ORBIT. Changing ORBIT's personality values does not change SAIN's aiming or reaction times.

## Update without losing presets

1. Export any presets you want to share or keep separately from the web UI.
2. Close the game and server.
3. Back up the existing ORBIT plugin folder, the **whole** server `ORBIT` folder and `BepInEx/config/com.chazut.orbit.cfg` if present.
4. Replace the client and server binaries together using the new package's folder structure. Keep your configuration, presets, zones and addon folders.
5. Start the server and check the active preset. Start the game and check the startup log for the expected release version.

The preset library is `SPT_Runtime/user/mods/ORBIT/presets/library.json`. The server also writes `config.json` and `zones/` mirrors. Backing up only `config.json` is not a full preset backup. See [Presets and addons](Presets-and-addons).

Existing saved values are retained; an update does not silently turn every old preset into the new defaults. Newly missing fields are filled from the current schema. Use a fresh Default-derived preset when comparing default behaviour.

## Remove or roll back

With game and server closed, remove the ORBIT client plugin and server mod folders, or restore their matching backup versions. Remove the optional ORBIT Fika addon if it was installed. Keep the backup outside active plugin/mod directories. Dependencies may be needed by your other mods, so do not remove them automatically.

For a rollback, restore the matching preset/config backup too. A newer preset schema is not guaranteed to load in an older build. No profile reset is required by this installation procedure.

## Technical deep dive

The BepInEx entry declares the three hard dependencies and registers the client patches and BigBrain layer. `OrbitServerMetadata` declares the SPT range `~4.1.0` and the `/orbit` web entry. The client fetches server configuration at startup and again at raid start. Faction exclusions are registered during client startup, which is why those changes need a game restart.

Fallback defaults allow the client to remain defensive after a failed request. They are not a substitute for installing the server mod: a client using fallback settings may run without using the preset you intended.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Plugin.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Plugin.cs)
- [Orbit.Server/ModMetadata.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Server/ModMetadata.cs)
- [Orbit.Server/Presets/PresetService.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Server/Presets/PresetService.cs)
