# Native Ghost behaviour

You can keep a bot's original behaviour and still use Ghost Mode. **Native movement does not assign ORBIT objectives or make the bot follow ORBIT zones.**

## Setup

1. Leave the faction's takeover OFF, or turn the appropriate Vanilla switch ON.
2. Enable Ghost Mode and the relevant dormant category.
3. Enable both **Ghost movement** and **Vanilla / faction movement**.
4. Save. Restart the game if you changed takeover/Vanilla switches, then test a new raid.

If native movement is OFF, native sleepers hold their position. An unsupported native action may instead keep a bot awake or request a wake. That is a safety fallback, not proof that the limiter is broken.

## Supported activity families

The beta 9 code has explicit handling for ordinary patrol/follower/hold decisions; supported native cover, loot and corpse work; selected boss-specific behaviours; MoreBotsAPI hunt, regroup and search; UNTAR/RUAF checkpoints; ISB checkpoint/tactical movement; supported Raiders vs Rogues behaviour; and recognized Black Division patrols.

These are targeted adapters for recognized runtime actions, not a promise that every action in every future version of those mods can remain asleep. Sniper Scavs can retain a firing position. A boss that normally waits may correctly remain stationary.

Native storage looting can retain its original item-selection and transaction sequence. Equipment changes that require physical hand/body work wake the bot. Ordinary unlocked doors can be handled during Ghost travel; special access and unsupported interactions require physical handling.

## Medical compatibility

Simulated Ghost wounds can receive simulated self-care. Physical care, surgery and other body operations must run with a valid awake body. **Bot Healing Fixes is not disabled globally:** its normal awake replacement remains active. ORBIT guards the relevant asynchronous entry while native bots are Ghost.

If the optional Bot Healing Fixes API binding fails, native bots remain awake and a warning identifies the fallback. Do not assume a visible awake healing loop is fixed by ORBIT's Ghost compatibility. Send a [debug report](Debug-reports-and-Raid-Review).

## Technical deep dive

`NativeGhostSystem` records the original bot, mover, brain and supported adapter without registering a normal ORBIT `Agent`. Its decision bridge captures native movement orders and advances a lightweight route while preserving the originating behaviour's intent.

`NativeGhostPolicy` admits specific decision/custom-logic combinations. It does not blindly execute arbitrary mod code on an inactive body. Body-dependent paths defer and request waking. Native navigation, follower regrouping, doors, loot transactions and boss-specific constraints have separate guards and cleanup.

Supported native decisions are evaluated on a paced loop; the physical brain tick is also staggered. On wake or removal, the bridge restores standby and navigation state, releases temporary hearing goals and clears retained transaction state. A changed optional API can therefore reduce sleep coverage rather than forcing a broken action.

The Bot Healing Fixes bridge binds `MedUtils.ApplyMedicineAsync` by its expected signature. It prevents body-touching medicine work from starting while retained as a native Ghost, and allows normal native decisions to retry after wake. Other patches from that mod are not blanket-disabled.

## Reading Raid Review

A native bot can show vanilla actions while also having Ghost samples. That combination is valid. A missing ORBIT main objective is expected for bots that retain native behaviour. A report should include the bot's actual role and controlling layer, not only its display name.

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Systems/NativeGhostSystem.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/NativeGhostSystem.cs)
- [Orbit/Systems/NativeGhostPolicy.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/NativeGhostPolicy.cs)
- [Orbit/Systems/NativeGhostAdapters.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/NativeGhostAdapters.cs)
- [Orbit/Systems/NativeGhostLoot.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/NativeGhostLoot.cs)
- [Orbit/Patches/BotHealingFixesCompat.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Patches/BotHealingFixesCompat.cs)
