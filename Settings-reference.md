# Settings reference

These are the **compiled defaults of ORBIT 3.0.0-beta.9**, not a recommendation to overwrite your active preset. The values were obtained by instantiating the versioned configuration classes. A preset, map override or addon can change them.

Use the web UI for routine changes. The exact JSON paths below help preset authors and troubleshooting. The UI can display a fractional probability as a percentage: `0.25` is 25%. Keys ending in `_pct` already store a percentage. Weights are relative, not guaranteed percentages. Durations are seconds unless stated otherwise; world distances are metres.

**Jump to:** [General](#general) | [Factions](#factions) | [Non-PMC movement](#non-pmc-movement) | [Loot and loot extraction](#loot-and-loot-extraction) | [PlayerScav goals](#playerscav-goals) | [Main objectives](#main-objectives) | [POI guard](#poi-guard) | [Zone multipliers](#zone-multipliers) | [Personalities and travel styles](#personalities-and-travel-styles) | [Rush and sniper styles](#rush-and-sniper-styles) | [Ambush, camping and airdrops](#ambush-camping-and-airdrops) | [Multi-step operations](#multi-step-operations) | [Ghost Mode](#ghost-mode) | [Map overrides](#map-overrides) | [Rush-point schema](#rush-point-schema) | [F12](#f12)

`config_version` defaults to `2`: this is the schema marker, not ORBIT 2.0.

The legacy key `ai_limiter` is still used for Ghost Mode. Keep it when editing JSON. Saved fields for old Extract Camp durations remain in the schema but no longer set the final camp duration.

## General

Behaviour and technical explanation: [General](Squads-and-travel).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>general.<wbr>squad_<wbr>rally</code> | `true` | Let squadmates react to a member calling for support. |
| <code>general.<wbr>emergency_<wbr>extract_<wbr>enabled</code> | `true` | Allow wounded emergency extraction. |

## Factions

Behaviour and technical explanation: [Factions](Bot-control-and-factions).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>factions.<wbr>take_<wbr>over_<wbr>untar</code> | `false` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| <code>factions.<wbr>take_<wbr>over_<wbr>ruaf</code> | `false` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| <code>factions.<wbr>take_<wbr>over_<wbr>black_<wbr>division</code> | `false` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| <code>factions.<wbr>take_<wbr>over_<wbr>isb</code> | `true` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| <code>factions.<wbr>take_<wbr>over_<wbr>combine_<wbr>soldiers</code> | `false` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| <code>factions.<wbr>vanilla_<wbr>scavs</code> | `false` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| <code>factions.<wbr>vanilla_<wbr>goons</code> | `false` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| <code>factions.<wbr>vanilla_<wbr>cultists</code> | `false` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| <code>factions.<wbr>vanilla_<wbr>raiders</code> | `true` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| <code>factions.<wbr>vanilla_<wbr>rogues</code> | `true` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| <code>factions.<wbr>vanilla_<wbr>bloodhounds</code> | `false` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| <code>factions.<wbr>scav_<wbr>area_<wbr>roaming_<wbr>pct</code> | `20` | Chance in percent of wider area roaming for this category. |
| <code>factions.<wbr>goon_<wbr>area_<wbr>roaming_<wbr>pct</code> | `100` | Chance in percent of wider area roaming for this category. |
| <code>factions.<wbr>bloodhound_<wbr>area_<wbr>roaming_<wbr>pct</code> | `100` | Chance in percent of wider area roaming for this category. |

## Non-PMC movement

Behaviour and technical explanation: [Non-PMC movement](Squads-and-travel).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Scav</code> | `0` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>PlayerScav</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Raider</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Rogue</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Boss</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Follower</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Goons</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Cultist</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Bloodhound</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>UNTAR</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>RUAF</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>BlackDivision</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>ISB</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Combine</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| <code>movement.<wbr>sprint_<wbr>by_<wbr>type.<wbr>Other</code> | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |

## Loot and loot extraction

Behaviour and technical explanation: [Loot and loot extraction](Looting).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>loot.<wbr>loot_<wbr>pmc</code> | `true` | Enable ORBIT looting for this controlled category. |
| <code>loot.<wbr>loot_<wbr>scav</code> | `true` | Enable ORBIT looting for this controlled category. |
| <code>loot.<wbr>loot_<wbr>player_<wbr>scav</code> | `true` | Enable ORBIT looting for this controlled category. |
| <code>loot.<wbr>loot_<wbr>goons</code> | `false` | Enable ORBIT looting for this controlled category. |
| <code>loot.<wbr>detect_<wbr>distance</code> | `80` | Ordinary loot detection range from the leader, in metres. Zero removes that ordinary limit; specialized searches have their own gates. |
| <code>loot.<wbr>corpse_<wbr>requires_<wbr>sight_<wbr>or_<wbr>squad_<wbr>kill</code> | `true` | Require eligible corpse visibility or a squad kill before ordinary corpse looting. |
| <code>loot.<wbr>keep_<wbr>spawn_<wbr>weapons</code> | `false` | Keep initial weapons instead of replacing them through upgrades. |
| <code>loot.<wbr>extract_<wbr>pmc</code> | `true` | Enable the corresponding loot-driven extraction category. |
| <code>loot.<wbr>extract_<wbr>player_<wbr>scav</code> | `true` | Enable the corresponding loot-driven extraction category. |
| <code>loot.<wbr>allow_<wbr>no_<wbr>backpack_<wbr>exfils</code> | `true` | Allow supported no-backpack exits with an actual bag drop. |
| <code>loot.<wbr>solo_<wbr>loot_<wbr>extract_<wbr>chance_<wbr>pct</code> | `50` | One-time solo loot-extraction roll in percent. |
| <code>loot.<wbr>scav_<wbr>loot_<wbr>chance_<wbr>pct</code> | `30` | Per-item pickup chance for regular Scavs, in percent; value-bypass items use separate rules. |

## PlayerScav goals

Behaviour and technical explanation: [PlayerScav goals](Objectives).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>player_<wbr>scav.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>player_<wbr>scav.<wbr>main_<wbr>count_<wbr>min</code> | `1` | Minimum: Main-objective count. |
| <code>player_<wbr>scav.<wbr>main_<wbr>count_<wbr>max</code> | `5` | Maximum: Main-objective count. |
| <code>player_<wbr>scav.<wbr>main_<wbr>mix_<wbr>quest</code> | `0.1` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>player_<wbr>scav.<wbr>main_<wbr>mix_<wbr>kills</code> | `0.3` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>player_<wbr>scav.<wbr>main_<wbr>mix_<wbr>loot_<wbr>value</code> | `0.6` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>player_<wbr>scav.<wbr>time_<wbr>extract_<wbr>window_<wbr>min</code> | `10` | Minimum: Percentage of total raid time remaining at the planned departure. |
| <code>player_<wbr>scav.<wbr>time_<wbr>extract_<wbr>window_<wbr>max</code> | `30` | Maximum: Percentage of total raid time remaining at the planned departure. |
| <code>player_<wbr>scav.<wbr>extract_<wbr>at_<wbr>loot_<wbr>value</code> | `200000` | PlayerScav looted-value target in roubles. |

## Main objectives

Behaviour and technical explanation: [Main objectives](Objectives).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>main_<wbr>objectives.<wbr>quest_<wbr>weight_<wbr>scale</code> | `1` | Multiplier for this ordinary main-objective type. |
| <code>main_<wbr>objectives.<wbr>kills_<wbr>weight_<wbr>scale</code> | `1` | Multiplier for this ordinary main-objective type. |
| <code>main_<wbr>objectives.<wbr>loot_<wbr>weight_<wbr>scale</code> | `1` | Multiplier for this ordinary main-objective type. |
| <code>main_<wbr>objectives.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>main_<wbr>objectives.<wbr>enabled_<wbr>for_<wbr>pmc</code> | `true` | Give eligible PMCs a main-objective sequence. |
| <code>main_<wbr>objectives.<wbr>extract_<wbr>on_<wbr>all_<wbr>completed</code> | `true` | Allow departure after completing the main-objective sequence. |
| <code>main_<wbr>objectives.<wbr>attraction_<wbr>magnitude</code> | `4` | Routing attraction toward the active main objective. |
| <code>main_<wbr>objectives.<wbr>kills_<wbr>roam_<wbr>force_<wbr>magnitude</code> | `3` | Local routing force used by Kills roaming. |
| <code>main_<wbr>objectives.<wbr>loot_<wbr>value_<wbr>timeout_<wbr>seconds</code> | `300` | Loot-main timeout in seconds. |
| <code>main_<wbr>objectives.<wbr>combat_<wbr>caller_<wbr>grace_<wbr>seconds</code> | `5` | Grace period for the combat caller, in seconds. |
| <code>main_<wbr>objectives.<wbr>roam_<wbr>splinter_<wbr>radius</code> | `50` | Nearby squad task/splinter radius in metres. |
| <code>main_<wbr>objectives.<wbr>same_<wbr>floor_<wbr>loot_<wbr>y_<wbr>tolerance</code> | `2.5` | Vertical tolerance for same-floor loot tasks, in metres. |
| <code>main_<wbr>objectives.<wbr>cross_<wbr>floor_<wbr>splinter_<wbr>chance</code> | `0.1` | Chance, 0-1, of allowing a cross-floor splinter. |
| <code>main_<wbr>objectives.<wbr>time_<wbr>extract_<wbr>window_<wbr>min</code> | `10` | Minimum: Percentage of total raid time remaining at the planned departure. |
| <code>main_<wbr>objectives.<wbr>time_<wbr>extract_<wbr>window_<wbr>max</code> | `30` | Maximum: Percentage of total raid time remaining at the planned departure. |
| <code>main_<wbr>objectives.<wbr>pmc_<wbr>loot_<wbr>cell_<wbr>cooldown_<wbr>seconds</code> | `600` | Cooldown before revisiting a PMC loot cell. |
| <code>main_<wbr>objectives.<wbr>synthetic_<wbr>visit_<wbr>cooldown_<wbr>seconds</code> | `180` | Cooldown before revisiting a virtual patrol point. |
| <code>main_<wbr>objectives.<wbr>opportunistic_<wbr>corpse_<wbr>scan_<wbr>interval_<wbr>seconds</code> | `2.5` | Interval between opportunistic corpse checks. |

## POI guard

Behaviour and technical explanation: [POI guard](Squads-and-travel).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>poi_<wbr>guard.<wbr>guard_<wbr>duration_<wbr>min</code> | `60` | Minimum: Ordinary POI guard duration, in seconds. |
| <code>poi_<wbr>guard.<wbr>guard_<wbr>duration_<wbr>max</code> | `180` | Maximum: Ordinary POI guard duration, in seconds. |
| <code>poi_<wbr>guard.<wbr>synthetic_<wbr>guard_<wbr>duration_<wbr>min</code> | `3.5` | Minimum: Virtual patrol-point guard duration, in seconds. |
| <code>poi_<wbr>guard.<wbr>synthetic_<wbr>guard_<wbr>duration_<wbr>max</code> | `6.5` | Maximum: Virtual patrol-point guard duration, in seconds. |
| <code>poi_<wbr>guard.<wbr>guard_<wbr>duration_<wbr>cut_<wbr>min</code> | `0.2` | Minimum: Remaining guard-time fraction after the squad arrives, 0-1. |
| <code>poi_<wbr>guard.<wbr>guard_<wbr>duration_<wbr>cut_<wbr>max</code> | `0.5` | Maximum: Remaining guard-time fraction after the squad arrives, 0-1. |

## Zone multipliers

Behaviour and technical explanation: [Zone multipliers](Zones-and-map-settings).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>zones.<wbr>zone_<wbr>radius_<wbr>scale</code> | `1` | Multiplier for zone influence radii. |
| <code>zones.<wbr>zone_<wbr>force_<wbr>scale</code> | `1` | Multiplier for zone attraction/repulsion; zero removes the contribution. |
| <code>zones.<wbr>zone_<wbr>falloff_<wbr>scale</code> | `1` | Multiplier for the field falloff exponent. |
| <code>zones.<wbr>convergence_<wbr>enabled</code> | `false` | Enable player convergence where the selected map supports it. |
| <code>zones.<wbr>convergence_<wbr>radius_<wbr>scale</code> | `1` | Multiplier for player-convergence range. |
| <code>zones.<wbr>convergence_<wbr>force_<wbr>scale</code> | `1` | Multiplier for player-convergence force; a negative value repels. |

## Personalities and travel styles

Behaviour and technical explanation: [Personalities and travel styles](Personalities).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>personalities.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>personalities.<wbr>timmy_<wbr>extras_<wbr>enabled</code> | `true` | Enable Timmy mistakes such as choosing a wrong cell or forgetting a goal. |
| <code>personalities.<wbr>brains_<wbr>timmy</code> | `"Timmy"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| <code>personalities.<wbr>brains_<wbr>cautious</code> | `"Rat, Coward, SnappingTurtle"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| <code>personalities.<wbr>brains_<wbr>average</code> | `"Normal"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| <code>personalities.<wbr>brains_<wbr>aggressive</code> | `"Wreckless, Chad"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| <code>personalities.<wbr>brains_<wbr>very_<wbr>aggressive</code> | `"GigaChad"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| <code>personalities.<wbr>timmy.<wbr>travel.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>personalities.<wbr>timmy.<wbr>travel.<wbr>cover_<wbr>preference</code> | `0.5` | Weight of exposed path length in route scoring. |
| <code>personalities.<wbr>timmy.<wbr>travel.<wbr>max_<wbr>detour_<wbr>ratio</code> | `1.3` | Maximum path-length ratio for a preferred covered detour. |
| <code>personalities.<wbr>timmy.<wbr>travel.<wbr>pause_<wbr>chance</code> | `0.65` | Chance, 0-1, of a travel pause when eligible. |
| <code>personalities.<wbr>timmy.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>min</code> | `1.5` | Minimum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>timmy.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>max</code> | `3.5` | Maximum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>timmy.<wbr>travel.<wbr>pause_<wbr>interval</code> | `22` | Travel pause-check interval in seconds. |
| <code>personalities.<wbr>timmy.<wbr>travel.<wbr>exposed_<wbr>sprint_<wbr>chance</code> | `0.35` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| <code>personalities.<wbr>timmy.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>cover_<wbr>chance</code> | `0.7` | Chance, 0-1, of providing cover while a squadmate loots. |
| <code>personalities.<wbr>timmy.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>stay_<wbr>behind_<wbr>chance</code> | `0.45` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| <code>personalities.<wbr>timmy.<wbr>main_<wbr>mix_<wbr>quest</code> | `0.29` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>timmy.<wbr>main_<wbr>mix_<wbr>kills</code> | `0.29` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>timmy.<wbr>main_<wbr>mix_<wbr>loot_<wbr>value</code> | `0.42` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>timmy.<wbr>main_<wbr>count_<wbr>min</code> | `1` | Minimum: Main-objective count. |
| <code>personalities.<wbr>timmy.<wbr>main_<wbr>count_<wbr>max</code> | `2` | Maximum: Main-objective count. |
| <code>personalities.<wbr>timmy.<wbr>extract_<wbr>threshold_<wbr>min</code> | `100000` | Minimum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>timmy.<wbr>extract_<wbr>threshold_<wbr>max</code> | `300000` | Maximum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>timmy.<wbr>loot_<wbr>coverage_<wbr>min</code> | `0.3` | Minimum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>timmy.<wbr>loot_<wbr>coverage_<wbr>max</code> | `0.5` | Maximum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>timmy.<wbr>sprint_<wbr>propensity</code> | `0` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| <code>personalities.<wbr>timmy.<wbr>locked_<wbr>door_<wbr>chance</code> | `0.1` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| <code>personalities.<wbr>timmy.<wbr>mini_<wbr>loot_<wbr>threshold</code> | `0` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| <code>personalities.<wbr>timmy.<wbr>scavenge_<wbr>sweep_<wbr>radius</code> | `10` | Local scavenge sweep radius in metres. |
| <code>personalities.<wbr>timmy.<wbr>splinter_<wbr>search_<wbr>radius</code> | `30` | Individual nearby search radius in metres. |
| <code>personalities.<wbr>timmy.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>min</code> | `30` | Minimum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>timmy.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>max</code> | `150` | Maximum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>timmy.<wbr>top_<wbr>loot_<wbr>cells_<wbr>max</code> | `10` | Number of top loot-cell candidates considered for this style. |
| <code>personalities.<wbr>cautious.<wbr>travel.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>personalities.<wbr>cautious.<wbr>travel.<wbr>cover_<wbr>preference</code> | `1` | Weight of exposed path length in route scoring. |
| <code>personalities.<wbr>cautious.<wbr>travel.<wbr>max_<wbr>detour_<wbr>ratio</code> | `1.6` | Maximum path-length ratio for a preferred covered detour. |
| <code>personalities.<wbr>cautious.<wbr>travel.<wbr>pause_<wbr>chance</code> | `0.35` | Chance, 0-1, of a travel pause when eligible. |
| <code>personalities.<wbr>cautious.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>min</code> | `1` | Minimum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>cautious.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>max</code> | `2.5` | Maximum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>cautious.<wbr>travel.<wbr>pause_<wbr>interval</code> | `30` | Travel pause-check interval in seconds. |
| <code>personalities.<wbr>cautious.<wbr>travel.<wbr>exposed_<wbr>sprint_<wbr>chance</code> | `0.9` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| <code>personalities.<wbr>cautious.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>cover_<wbr>chance</code> | `0.9` | Chance, 0-1, of providing cover while a squadmate loots. |
| <code>personalities.<wbr>cautious.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>stay_<wbr>behind_<wbr>chance</code> | `0.7` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| <code>personalities.<wbr>cautious.<wbr>main_<wbr>mix_<wbr>quest</code> | `0.23` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>cautious.<wbr>main_<wbr>mix_<wbr>kills</code> | `0.06` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>cautious.<wbr>main_<wbr>mix_<wbr>loot_<wbr>value</code> | `0.71` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>cautious.<wbr>main_<wbr>count_<wbr>min</code> | `2` | Minimum: Main-objective count. |
| <code>personalities.<wbr>cautious.<wbr>main_<wbr>count_<wbr>max</code> | `4` | Maximum: Main-objective count. |
| <code>personalities.<wbr>cautious.<wbr>extract_<wbr>threshold_<wbr>min</code> | `200000` | Minimum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>cautious.<wbr>extract_<wbr>threshold_<wbr>max</code> | `500000` | Maximum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>cautious.<wbr>loot_<wbr>coverage_<wbr>min</code> | `0.85` | Minimum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>cautious.<wbr>loot_<wbr>coverage_<wbr>max</code> | `0.95` | Maximum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>cautious.<wbr>sprint_<wbr>propensity</code> | `0.2` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| <code>personalities.<wbr>cautious.<wbr>locked_<wbr>door_<wbr>chance</code> | `0.1` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| <code>personalities.<wbr>cautious.<wbr>mini_<wbr>loot_<wbr>threshold</code> | `5000` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| <code>personalities.<wbr>cautious.<wbr>scavenge_<wbr>sweep_<wbr>radius</code> | `15` | Local scavenge sweep radius in metres. |
| <code>personalities.<wbr>cautious.<wbr>splinter_<wbr>search_<wbr>radius</code> | `18` | Individual nearby search radius in metres. |
| <code>personalities.<wbr>cautious.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>min</code> | `30` | Minimum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>cautious.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>max</code> | `150` | Maximum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>cautious.<wbr>top_<wbr>loot_<wbr>cells_<wbr>max</code> | `10` | Number of top loot-cell candidates considered for this style. |
| <code>personalities.<wbr>average.<wbr>travel.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>personalities.<wbr>average.<wbr>travel.<wbr>cover_<wbr>preference</code> | `0.35` | Weight of exposed path length in route scoring. |
| <code>personalities.<wbr>average.<wbr>travel.<wbr>max_<wbr>detour_<wbr>ratio</code> | `1.2` | Maximum path-length ratio for a preferred covered detour. |
| <code>personalities.<wbr>average.<wbr>travel.<wbr>pause_<wbr>chance</code> | `0.12` | Chance, 0-1, of a travel pause when eligible. |
| <code>personalities.<wbr>average.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>min</code> | `0.5` | Minimum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>average.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>max</code> | `1.5` | Maximum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>average.<wbr>travel.<wbr>pause_<wbr>interval</code> | `40` | Travel pause-check interval in seconds. |
| <code>personalities.<wbr>average.<wbr>travel.<wbr>exposed_<wbr>sprint_<wbr>chance</code> | `0.65` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| <code>personalities.<wbr>average.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>cover_<wbr>chance</code> | `0.7` | Chance, 0-1, of providing cover while a squadmate loots. |
| <code>personalities.<wbr>average.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>stay_<wbr>behind_<wbr>chance</code> | `0.4` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| <code>personalities.<wbr>average.<wbr>main_<wbr>mix_<wbr>quest</code> | `0.34` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>average.<wbr>main_<wbr>mix_<wbr>kills</code> | `0.33` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>average.<wbr>main_<wbr>mix_<wbr>loot_<wbr>value</code> | `0.33` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>average.<wbr>main_<wbr>count_<wbr>min</code> | `1` | Minimum: Main-objective count. |
| <code>personalities.<wbr>average.<wbr>main_<wbr>count_<wbr>max</code> | `5` | Maximum: Main-objective count. |
| <code>personalities.<wbr>average.<wbr>extract_<wbr>threshold_<wbr>min</code> | `500000` | Minimum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>average.<wbr>extract_<wbr>threshold_<wbr>max</code> | `1000000` | Maximum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>average.<wbr>loot_<wbr>coverage_<wbr>min</code> | `0.65` | Minimum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>average.<wbr>loot_<wbr>coverage_<wbr>max</code> | `0.75` | Maximum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>average.<wbr>sprint_<wbr>propensity</code> | `0.5` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| <code>personalities.<wbr>average.<wbr>locked_<wbr>door_<wbr>chance</code> | `0.3` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| <code>personalities.<wbr>average.<wbr>mini_<wbr>loot_<wbr>threshold</code> | `10000` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| <code>personalities.<wbr>average.<wbr>scavenge_<wbr>sweep_<wbr>radius</code> | `10` | Local scavenge sweep radius in metres. |
| <code>personalities.<wbr>average.<wbr>splinter_<wbr>search_<wbr>radius</code> | `30` | Individual nearby search radius in metres. |
| <code>personalities.<wbr>average.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>min</code> | `60` | Minimum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>average.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>max</code> | `300` | Maximum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>average.<wbr>top_<wbr>loot_<wbr>cells_<wbr>max</code> | `10` | Number of top loot-cell candidates considered for this style. |
| <code>personalities.<wbr>aggressive.<wbr>travel.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>personalities.<wbr>aggressive.<wbr>travel.<wbr>cover_<wbr>preference</code> | `0.12` | Weight of exposed path length in route scoring. |
| <code>personalities.<wbr>aggressive.<wbr>travel.<wbr>max_<wbr>detour_<wbr>ratio</code> | `1.1` | Maximum path-length ratio for a preferred covered detour. |
| <code>personalities.<wbr>aggressive.<wbr>travel.<wbr>pause_<wbr>chance</code> | `0.04` | Chance, 0-1, of a travel pause when eligible. |
| <code>personalities.<wbr>aggressive.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>min</code> | `0.3` | Minimum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>aggressive.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>max</code> | `1` | Maximum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>aggressive.<wbr>travel.<wbr>pause_<wbr>interval</code> | `50` | Travel pause-check interval in seconds. |
| <code>personalities.<wbr>aggressive.<wbr>travel.<wbr>exposed_<wbr>sprint_<wbr>chance</code> | `0.9` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| <code>personalities.<wbr>aggressive.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>cover_<wbr>chance</code> | `0.65` | Chance, 0-1, of providing cover while a squadmate loots. |
| <code>personalities.<wbr>aggressive.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>stay_<wbr>behind_<wbr>chance</code> | `0.2` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| <code>personalities.<wbr>aggressive.<wbr>main_<wbr>mix_<wbr>quest</code> | `0.18` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>aggressive.<wbr>main_<wbr>mix_<wbr>kills</code> | `0.64` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>aggressive.<wbr>main_<wbr>mix_<wbr>loot_<wbr>value</code> | `0.18` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>aggressive.<wbr>main_<wbr>count_<wbr>min</code> | `2` | Minimum: Main-objective count. |
| <code>personalities.<wbr>aggressive.<wbr>main_<wbr>count_<wbr>max</code> | `4` | Maximum: Main-objective count. |
| <code>personalities.<wbr>aggressive.<wbr>extract_<wbr>threshold_<wbr>min</code> | `1000000` | Minimum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>aggressive.<wbr>extract_<wbr>threshold_<wbr>max</code> | `1500000` | Maximum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>aggressive.<wbr>loot_<wbr>coverage_<wbr>min</code> | `0.5` | Minimum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>aggressive.<wbr>loot_<wbr>coverage_<wbr>max</code> | `0.6` | Maximum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>aggressive.<wbr>sprint_<wbr>propensity</code> | `0.8` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| <code>personalities.<wbr>aggressive.<wbr>locked_<wbr>door_<wbr>chance</code> | `0.45` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| <code>personalities.<wbr>aggressive.<wbr>mini_<wbr>loot_<wbr>threshold</code> | `15000` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| <code>personalities.<wbr>aggressive.<wbr>scavenge_<wbr>sweep_<wbr>radius</code> | `8` | Local scavenge sweep radius in metres. |
| <code>personalities.<wbr>aggressive.<wbr>splinter_<wbr>search_<wbr>radius</code> | `39` | Individual nearby search radius in metres. |
| <code>personalities.<wbr>aggressive.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>min</code> | `90` | Minimum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>aggressive.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>max</code> | `450` | Maximum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>aggressive.<wbr>top_<wbr>loot_<wbr>cells_<wbr>max</code> | `5` | Number of top loot-cell candidates considered for this style. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>travel.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>travel.<wbr>cover_<wbr>preference</code> | `0` | Weight of exposed path length in route scoring. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>travel.<wbr>max_<wbr>detour_<wbr>ratio</code> | `1` | Maximum path-length ratio for a preferred covered detour. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>travel.<wbr>pause_<wbr>chance</code> | `0` | Chance, 0-1, of a travel pause when eligible. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>min</code> | `0` | Minimum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>travel.<wbr>pause_<wbr>duration_<wbr>max</code> | `0` | Maximum: Travel pause duration, in seconds. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>travel.<wbr>pause_<wbr>interval</code> | `60` | Travel pause-check interval in seconds. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>travel.<wbr>exposed_<wbr>sprint_<wbr>chance</code> | `1` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>cover_<wbr>chance</code> | `0.45` | Chance, 0-1, of providing cover while a squadmate loots. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>squad_<wbr>loot_<wbr>wait.<wbr>stay_<wbr>behind_<wbr>chance</code> | `0.1` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>main_<wbr>mix_<wbr>quest</code> | `0.06` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>main_<wbr>mix_<wbr>kills</code> | `0.83` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>main_<wbr>mix_<wbr>loot_<wbr>value</code> | `0.11` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>main_<wbr>count_<wbr>min</code> | `2` | Minimum: Main-objective count. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>main_<wbr>count_<wbr>max</code> | `5` | Maximum: Main-objective count. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>extract_<wbr>threshold_<wbr>min</code> | `1500000` | Minimum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>extract_<wbr>threshold_<wbr>max</code> | `3000000` | Maximum: Individual looted-value extraction target, in roubles. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>loot_<wbr>coverage_<wbr>min</code> | `0.3` | Minimum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>loot_<wbr>coverage_<wbr>max</code> | `0.45` | Maximum: Fraction of the loot area to cover, 0-1. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>sprint_<wbr>propensity</code> | `1` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>locked_<wbr>door_<wbr>chance</code> | `0.6` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>mini_<wbr>loot_<wbr>threshold</code> | `20000` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>scavenge_<wbr>sweep_<wbr>radius</code> | `5` | Local scavenge sweep radius in metres. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>splinter_<wbr>search_<wbr>radius</code> | `45` | Individual nearby search radius in metres. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>min</code> | `150` | Minimum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>kills_<wbr>roam_<wbr>duration_<wbr>max</code> | `750` | Maximum: Kills roaming duration, in seconds. |
| <code>personalities.<wbr>very_<wbr>aggressive.<wbr>top_<wbr>loot_<wbr>cells_<wbr>max</code> | `3` | Number of top loot-cell candidates considered for this style. |

## Rush and sniper styles

Behaviour and technical explanation: [Rush and sniper styles](Rush-objectives).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>rush.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>rush.<wbr>travel_<wbr>timeout</code> | `600` | Maximum applicable approach time, in seconds. |
| <code>rush.<wbr>own_<wbr>spawn_<wbr>exclusion</code> | `80` | Own-spawn exclusion distance in metres, combined with the point radius. |
| <code>rush.<wbr>spawn_<wbr>sectors</code> | `2` | Maximum sectors in a Spawn rush. |
| <code>rush.<wbr>spawn_<wbr>deadline</code> | `300` | Spawn-rush deadline in raid seconds. |
| <code>rush.<wbr>sniper_<wbr>min_<wbr>zoom</code> | `4` | Minimum available suitable optic magnification. |
| <code>rush.<wbr>sniper_<wbr>disengage_<wbr>distance</code> | `60` | Close-threat distance in metres for the sniper post. |
| <code>rush.<wbr>sniper_<wbr>combat_<wbr>hold</code> | `true` | Allow the limited sniper post-retention combat integration. |
| <code>rush.<wbr>sniper_<wbr>catalogue_<wbr>version</code> | `1` | Internal catalogue migration marker, not a difficulty setting. |
| <code>rush.<wbr>timmy.<wbr>chance</code> | `0.05` | Opening Rush roll for this personality, expressed as 0-1. |
| <code>rush.<wbr>timmy.<wbr>spawn_<wbr>weight</code> | `0` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>timmy.<wbr>boss_<wbr>weight</code> | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>timmy.<wbr>marked_<wbr>weight</code> | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>timmy.<wbr>custom_<wbr>weight</code> | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>timmy.<wbr>sniper_<wbr>weight</code> | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>timmy.<wbr>sniper_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>timmy.<wbr>sniper_<wbr>hold_<wbr>min</code> | `120` | Minimum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>timmy.<wbr>sniper_<wbr>hold_<wbr>max</code> | `240` | Maximum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>timmy.<wbr>spawn_<wbr>start_<wbr>window</code> | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>timmy.<wbr>boss_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>timmy.<wbr>marked_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>timmy.<wbr>custom_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>timmy.<wbr>search_<wbr>scale</code> | `1` | Multiplier for the Rush search duration. |
| <code>rush.<wbr>cautious.<wbr>chance</code> | `0.15` | Opening Rush roll for this personality, expressed as 0-1. |
| <code>rush.<wbr>cautious.<wbr>spawn_<wbr>weight</code> | `0` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>cautious.<wbr>boss_<wbr>weight</code> | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>cautious.<wbr>marked_<wbr>weight</code> | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>cautious.<wbr>custom_<wbr>weight</code> | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>cautious.<wbr>sniper_<wbr>weight</code> | `6` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>cautious.<wbr>sniper_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>cautious.<wbr>sniper_<wbr>hold_<wbr>min</code> | `240` | Minimum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>cautious.<wbr>sniper_<wbr>hold_<wbr>max</code> | `480` | Maximum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>cautious.<wbr>spawn_<wbr>start_<wbr>window</code> | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>cautious.<wbr>boss_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>cautious.<wbr>marked_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>cautious.<wbr>custom_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>cautious.<wbr>search_<wbr>scale</code> | `1` | Multiplier for the Rush search duration. |
| <code>rush.<wbr>average.<wbr>chance</code> | `0.25` | Opening Rush roll for this personality, expressed as 0-1. |
| <code>rush.<wbr>average.<wbr>spawn_<wbr>weight</code> | `0` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>average.<wbr>boss_<wbr>weight</code> | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>average.<wbr>marked_<wbr>weight</code> | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>average.<wbr>custom_<wbr>weight</code> | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>average.<wbr>sniper_<wbr>weight</code> | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>average.<wbr>sniper_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>average.<wbr>sniper_<wbr>hold_<wbr>min</code> | `180` | Minimum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>average.<wbr>sniper_<wbr>hold_<wbr>max</code> | `360` | Maximum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>average.<wbr>spawn_<wbr>start_<wbr>window</code> | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>average.<wbr>boss_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>average.<wbr>marked_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>average.<wbr>custom_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>average.<wbr>search_<wbr>scale</code> | `1` | Multiplier for the Rush search duration. |
| <code>rush.<wbr>aggressive.<wbr>chance</code> | `0.5` | Opening Rush roll for this personality, expressed as 0-1. |
| <code>rush.<wbr>aggressive.<wbr>spawn_<wbr>weight</code> | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>aggressive.<wbr>boss_<wbr>weight</code> | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>aggressive.<wbr>marked_<wbr>weight</code> | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>aggressive.<wbr>custom_<wbr>weight</code> | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>aggressive.<wbr>sniper_<wbr>weight</code> | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>aggressive.<wbr>sniper_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>aggressive.<wbr>sniper_<wbr>hold_<wbr>min</code> | `90` | Minimum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>aggressive.<wbr>sniper_<wbr>hold_<wbr>max</code> | `180` | Maximum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>aggressive.<wbr>spawn_<wbr>start_<wbr>window</code> | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>aggressive.<wbr>boss_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>aggressive.<wbr>marked_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>aggressive.<wbr>custom_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>aggressive.<wbr>search_<wbr>scale</code> | `1` | Multiplier for the Rush search duration. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>chance</code> | `0.8` | Opening Rush roll for this personality, expressed as 0-1. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>spawn_<wbr>weight</code> | `5` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>boss_<wbr>weight</code> | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>marked_<wbr>weight</code> | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>custom_<wbr>weight</code> | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>sniper_<wbr>weight</code> | `0.5` | Relative selection weight for this Rush type; zero disables that type for this style. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>sniper_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>sniper_<wbr>hold_<wbr>min</code> | `60` | Minimum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>sniper_<wbr>hold_<wbr>max</code> | `120` | Maximum: Sniper hold duration, in seconds. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>spawn_<wbr>start_<wbr>window</code> | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>boss_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>marked_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>custom_<wbr>start_<wbr>window</code> | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| <code>rush.<wbr>very_<wbr>aggressive.<wbr>search_<wbr>scale</code> | `1` | Multiplier for the Rush search duration. |

## Ambush, camping and airdrops

Behaviour and technical explanation: [Ambush, camping and airdrops](Ambush-and-camping).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>ambush.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>ambush.<wbr>pmc</code> | `true` | Allow this feature for eligible PMCs. |
| <code>ambush.<wbr>player_<wbr>scav</code> | `true` | Allow eligible AI PlayerScavs; credential and objective restrictions still apply. |
| <code>ambush.<wbr>require_<wbr>cover</code> | `true` | Require valid cover for the applicable ambush formation; airdrops have a direct-loot fallback. |
| <code>ambush.<wbr>check_<wbr>interval</code> | `60` | Interval between ordinary ambush checks, in seconds. |
| <code>ambush.<wbr>cooldown</code> | `300` | Ambush cooldown in seconds. |
| <code>ambush.<wbr>travel_<wbr>timeout</code> | `120` | Maximum applicable approach time, in seconds. |
| <code>ambush.<wbr>member_<wbr>spacing</code> | `4` | Spacing between formation members, in metres. |
| <code>ambush.<wbr>hotspots.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>ambush.<wbr>hotspots.<wbr>distance_<wbr>min</code> | `10` | Minimum: Distance from the ambush target, in metres. |
| <code>ambush.<wbr>hotspots.<wbr>distance_<wbr>max</code> | `35` | Maximum: Distance from the ambush target, in metres. |
| <code>ambush.<wbr>hotspots.<wbr>search_<wbr>radius</code> | `200` | Candidate search range, in metres. |
| <code>ambush.<wbr>extracts.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>ambush.<wbr>extracts.<wbr>distance_<wbr>min</code> | `20` | Minimum: Distance from the ambush target, in metres. |
| <code>ambush.<wbr>extracts.<wbr>distance_<wbr>max</code> | `45` | Maximum: Distance from the ambush target, in metres. |
| <code>ambush.<wbr>extracts.<wbr>search_<wbr>radius</code> | `200` | Candidate search range, in metres. |
| <code>ambush.<wbr>airdrops.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>ambush.<wbr>airdrops.<wbr>distance_<wbr>min</code> | `15` | Minimum: Distance from the ambush target, in metres. |
| <code>ambush.<wbr>airdrops.<wbr>distance_<wbr>max</code> | `40` | Maximum: Distance from the ambush target, in metres. |
| <code>ambush.<wbr>airdrops.<wbr>search_<wbr>radius</code> | `500` | Candidate search range, in metres. |
| <code>ambush.<wbr>timmy.<wbr>kill_<wbr>ambush_<wbr>chance</code> | `0.15` | Chance, 0-1, of an eligible Kills ambush. |
| <code>ambush.<wbr>timmy.<wbr>extract_<wbr>main_<wbr>chance</code> | `0.05` | Chance, 0-1, reserved for the final Extract Camp main. |
| <code>ambush.<wbr>timmy.<wbr>extract_<wbr>duration_<wbr>min</code> | `30` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>timmy.<wbr>extract_<wbr>duration_<wbr>max</code> | `90` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>timmy.<wbr>airdrop_<wbr>chance</code> | `0.2` | Chance, 0-1, of an eligible airdrop response. |
| <code>ambush.<wbr>timmy.<wbr>airdrop_<wbr>duration_<wbr>min</code> | `20` | Minimum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>timmy.<wbr>airdrop_<wbr>duration_<wbr>max</code> | `60` | Maximum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>cautious.<wbr>kill_<wbr>ambush_<wbr>chance</code> | `0.65` | Chance, 0-1, of an eligible Kills ambush. |
| <code>ambush.<wbr>cautious.<wbr>extract_<wbr>main_<wbr>chance</code> | `0.25` | Chance, 0-1, reserved for the final Extract Camp main. |
| <code>ambush.<wbr>cautious.<wbr>extract_<wbr>duration_<wbr>min</code> | `120` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>cautious.<wbr>extract_<wbr>duration_<wbr>max</code> | `300` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>cautious.<wbr>airdrop_<wbr>chance</code> | `0.65` | Chance, 0-1, of an eligible airdrop response. |
| <code>ambush.<wbr>cautious.<wbr>airdrop_<wbr>duration_<wbr>min</code> | `90` | Minimum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>cautious.<wbr>airdrop_<wbr>duration_<wbr>max</code> | `180` | Maximum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>average.<wbr>kill_<wbr>ambush_<wbr>chance</code> | `0.3` | Chance, 0-1, of an eligible Kills ambush. |
| <code>ambush.<wbr>average.<wbr>extract_<wbr>main_<wbr>chance</code> | `0.1` | Chance, 0-1, reserved for the final Extract Camp main. |
| <code>ambush.<wbr>average.<wbr>extract_<wbr>duration_<wbr>min</code> | `60` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>average.<wbr>extract_<wbr>duration_<wbr>max</code> | `150` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>average.<wbr>airdrop_<wbr>chance</code> | `0.4` | Chance, 0-1, of an eligible airdrop response. |
| <code>ambush.<wbr>average.<wbr>airdrop_<wbr>duration_<wbr>min</code> | `45` | Minimum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>average.<wbr>airdrop_<wbr>duration_<wbr>max</code> | `120` | Maximum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>aggressive.<wbr>kill_<wbr>ambush_<wbr>chance</code> | `0.15` | Chance, 0-1, of an eligible Kills ambush. |
| <code>ambush.<wbr>aggressive.<wbr>extract_<wbr>main_<wbr>chance</code> | `0.05` | Chance, 0-1, reserved for the final Extract Camp main. |
| <code>ambush.<wbr>aggressive.<wbr>extract_<wbr>duration_<wbr>min</code> | `30` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>aggressive.<wbr>extract_<wbr>duration_<wbr>max</code> | `90` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>aggressive.<wbr>airdrop_<wbr>chance</code> | `0.25` | Chance, 0-1, of an eligible airdrop response. |
| <code>ambush.<wbr>aggressive.<wbr>airdrop_<wbr>duration_<wbr>min</code> | `20` | Minimum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>aggressive.<wbr>airdrop_<wbr>duration_<wbr>max</code> | `60` | Maximum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>very_<wbr>aggressive.<wbr>kill_<wbr>ambush_<wbr>chance</code> | `0.05` | Chance, 0-1, of an eligible Kills ambush. |
| <code>ambush.<wbr>very_<wbr>aggressive.<wbr>extract_<wbr>main_<wbr>chance</code> | `0.02` | Chance, 0-1, reserved for the final Extract Camp main. |
| <code>ambush.<wbr>very_<wbr>aggressive.<wbr>extract_<wbr>duration_<wbr>min</code> | `20` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>very_<wbr>aggressive.<wbr>extract_<wbr>duration_<wbr>max</code> | `60` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>very_<wbr>aggressive.<wbr>airdrop_<wbr>chance</code> | `0.15` | Chance, 0-1, of an eligible airdrop response. |
| <code>ambush.<wbr>very_<wbr>aggressive.<wbr>airdrop_<wbr>duration_<wbr>min</code> | `10` | Minimum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>very_<wbr>aggressive.<wbr>airdrop_<wbr>duration_<wbr>max</code> | `40` | Maximum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>player_<wbr>scav_<wbr>style.<wbr>kill_<wbr>ambush_<wbr>chance</code> | `0.25` | Chance, 0-1, of an eligible Kills ambush. |
| <code>ambush.<wbr>player_<wbr>scav_<wbr>style.<wbr>extract_<wbr>main_<wbr>chance</code> | `0.1` | Chance, 0-1, reserved for the final Extract Camp main. |
| <code>ambush.<wbr>player_<wbr>scav_<wbr>style.<wbr>extract_<wbr>duration_<wbr>min</code> | `45` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>player_<wbr>scav_<wbr>style.<wbr>extract_<wbr>duration_<wbr>max</code> | `120` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| <code>ambush.<wbr>player_<wbr>scav_<wbr>style.<wbr>airdrop_<wbr>chance</code> | `0.45` | Chance, 0-1, of an eligible airdrop response. |
| <code>ambush.<wbr>player_<wbr>scav_<wbr>style.<wbr>airdrop_<wbr>duration_<wbr>min</code> | `30` | Minimum: Airdrop hold duration, in seconds. |
| <code>ambush.<wbr>player_<wbr>scav_<wbr>style.<wbr>airdrop_<wbr>duration_<wbr>max</code> | `90` | Maximum: Airdrop hold duration, in seconds. |

## Multi-step operations

Behaviour and technical explanation: [Multi-step operations](Multi-step-operations).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>multi_<wbr>step.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>multi_<wbr>step.<wbr>pmc</code> | `true` | Allow this feature for eligible PMCs. |
| <code>multi_<wbr>step.<wbr>player_<wbr>scav</code> | `true` | Allow eligible AI PlayerScavs; credential and objective restrictions still apply. |
| <code>multi_<wbr>step.<wbr>step_<wbr>timeout</code> | `600` | Timeout for an operation step, in seconds. |
| <code>multi_<wbr>step.<wbr>loot_<wbr>duration</code> | `90` | Operation loot duration in seconds. |
| <code>multi_<wbr>step.<wbr>regroup_<wbr>timeout</code> | `45` | Operation regroup wait in seconds. |
| <code>multi_<wbr>step.<wbr>customs_<wbr>extraction_<wbr>multiplier</code> | `0.5` | Multiplier for the normal Customs operation-extraction roll. |
| <code>multi_<wbr>step.<wbr>customs_<wbr>nearby_<wbr>exit_<wbr>distance</code> | `50` | Distance in metres used for the Customs nearby-exit check. |
| <code>multi_<wbr>step.<wbr>timmy.<wbr>loot_<wbr>main_<wbr>chance</code> | `0.15` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| <code>multi_<wbr>step.<wbr>timmy.<wbr>extraction_<wbr>chance</code> | `0.25` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| <code>multi_<wbr>step.<wbr>timmy.<wbr>disable_<wbr>alarm_<wbr>chance</code> | `0.8` | Chance, 0-1, of the optional supported alarm-disabling step. |
| <code>multi_<wbr>step.<wbr>cautious.<wbr>loot_<wbr>main_<wbr>chance</code> | `0.4` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| <code>multi_<wbr>step.<wbr>cautious.<wbr>extraction_<wbr>chance</code> | `0.5` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| <code>multi_<wbr>step.<wbr>cautious.<wbr>disable_<wbr>alarm_<wbr>chance</code> | `1` | Chance, 0-1, of the optional supported alarm-disabling step. |
| <code>multi_<wbr>step.<wbr>average.<wbr>loot_<wbr>main_<wbr>chance</code> | `0.35` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| <code>multi_<wbr>step.<wbr>average.<wbr>extraction_<wbr>chance</code> | `0.5` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| <code>multi_<wbr>step.<wbr>average.<wbr>disable_<wbr>alarm_<wbr>chance</code> | `0.65` | Chance, 0-1, of the optional supported alarm-disabling step. |
| <code>multi_<wbr>step.<wbr>aggressive.<wbr>loot_<wbr>main_<wbr>chance</code> | `0.5` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| <code>multi_<wbr>step.<wbr>aggressive.<wbr>extraction_<wbr>chance</code> | `0.5` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| <code>multi_<wbr>step.<wbr>aggressive.<wbr>disable_<wbr>alarm_<wbr>chance</code> | `0.25` | Chance, 0-1, of the optional supported alarm-disabling step. |
| <code>multi_<wbr>step.<wbr>very_<wbr>aggressive.<wbr>loot_<wbr>main_<wbr>chance</code> | `0.6` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| <code>multi_<wbr>step.<wbr>very_<wbr>aggressive.<wbr>extraction_<wbr>chance</code> | `0.4` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| <code>multi_<wbr>step.<wbr>very_<wbr>aggressive.<wbr>disable_<wbr>alarm_<wbr>chance</code> | `0.1` | Chance, 0-1, of the optional supported alarm-disabling step. |
| <code>multi_<wbr>step.<wbr>player_<wbr>scav_<wbr>style.<wbr>loot_<wbr>main_<wbr>chance</code> | `0.25` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| <code>multi_<wbr>step.<wbr>player_<wbr>scav_<wbr>style.<wbr>extraction_<wbr>chance</code> | `0` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| <code>multi_<wbr>step.<wbr>player_<wbr>scav_<wbr>style.<wbr>disable_<wbr>alarm_<wbr>chance</code> | `0.75` | Chance, 0-1, of the optional supported alarm-disabling step. |
| <code>multi_<wbr>step.<wbr>weights.<wbr>kiba</code> | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| <code>multi_<wbr>step.<wbr>weights.<wbr>ultra</code> | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| <code>multi_<wbr>step.<wbr>weights.<wbr>object21ws</code> | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| <code>multi_<wbr>step.<wbr>weights.<wbr>object14</code> | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| <code>multi_<wbr>step.<wbr>weights.<wbr>saferoom-loot</code> | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| <code>multi_<wbr>step.<wbr>weights.<wbr>saferoom-extract</code> | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| <code>multi_<wbr>step.<wbr>weights.<wbr>d2</code> | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| <code>multi_<wbr>step.<wbr>weights.<wbr>hermetic</code> | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| <code>multi_<wbr>step.<wbr>weights.<wbr>zb013</code> | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |

## Ghost Mode

Behaviour and technical explanation: [Ghost Mode](Ghost-mode).

| JSON path | Default | Meaning / units |
|---|---|---|
| <code>ai_<wbr>limiter.<wbr>wake_<wbr>for_<wbr>spectators</code> | `true` | Wake bots when the remaining humans are spectators so the world stays visible to them. |
| <code>ai_<wbr>limiter.<wbr>enabled</code> | `true` | Enable this section. Eligibility and other feature gates still apply. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>movement</code> | `true` | Continue supported ORBIT-controlled movement while bodies sleep. |
| <code>ai_<wbr>limiter.<wbr>native_<wbr>ghost_<wbr>movement</code> | `true` | Continue supported native/faction behaviour in Ghost without ORBIT takeover. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>fights_<wbr>mode</code> | `"simulated"` | `simulated`, `real` or `off`. Real wakes encounters for physical combat. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>awake_<wbr>behavior</code> | `"sleep_awake"` | `sleep_awake` or `wake_ghost`: how Ghost/awake bot contacts are handled. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>fight_<wbr>sounds</code> | `true` | Play weapon audio for simulated Ghost fights. |
| <code>ai_<wbr>limiter.<wbr>dormant_<wbr>scavs</code> | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| <code>ai_<wbr>limiter.<wbr>dormant_<wbr>goons</code> | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| <code>ai_<wbr>limiter.<wbr>dormant_<wbr>bosses</code> | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| <code>ai_<wbr>limiter.<wbr>dormant_<wbr>cultists</code> | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| <code>ai_<wbr>limiter.<wbr>dormant_<wbr>raiders</code> | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| <code>ai_<wbr>limiter.<wbr>dormant_<wbr>bloodhounds</code> | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| <code>ai_<wbr>limiter.<wbr>dormant_<wbr>others</code> | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| <code>ai_<wbr>limiter.<wbr>full_<wbr>sleep</code> | `true` | Remove the standard-policy awake-population floor. |
| <code>ai_<wbr>limiter.<wbr>min_<wbr>awake_<wbr>bots</code> | `6` | Background awake target when Full sleep is OFF; the effective target is capped by population. |
| <code>ai_<wbr>limiter.<wbr>sleep_<wbr>distance</code> | `250` | Standard-policy sleep distance from humans, in metres. |
| <code>ai_<wbr>limiter.<wbr>wake_<wbr>distance</code> | `200` | Wake radius around humans, in metres; also informs the tighter type policy. |
| <code>ai_<wbr>limiter.<wbr>hostile_<wbr>wake_<wbr>distance</code> | `75` | Proximity wake threshold for relevant hostile contacts, in metres. |
| <code>ai_<wbr>limiter.<wbr>wake_<wbr>interval_<wbr>ms</code> | `50` | Spacing of ordinary wake activations in milliseconds; urgent wakes can bypass it. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>looting</code> | `true` | Allow supported looting during Ghost activity. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing</code> | `true` | Allow eligible Ghost groups to investigate gunfire. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>players_<wbr>range</code> | `350` | Hearing distance in metres for this listener category and weapon sound type. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>players_<wbr>suppressed_<wbr>range</code> | `120` | Hearing distance in metres for this listener category and weapon sound type. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>vanilla_<wbr>range</code> | `200` | Hearing distance in metres for this listener category and weapon sound type. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>vanilla_<wbr>suppressed_<wbr>range</code> | `80` | Hearing distance in metres for this listener category and weapon sound type. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>factions_<wbr>range</code> | `350` | Hearing distance in metres for this listener category and weapon sound type. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>factions_<wbr>suppressed_<wbr>range</code> | `120` | Hearing distance in metres for this listener category and weapon sound type. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>min_<wbr>shots</code> | `4` | Minimum clustered shots for a hearing event. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>cooldown_<wbr>seconds</code> | `150` | Cooldown between eligible investigation decisions. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>memory_<wbr>seconds</code> | `45` | Lifetime of a remembered sound event. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>cluster_<wbr>radius</code> | `60` | Radius in metres for grouping nearby shots. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>very_<wbr>aggressive_<wbr>pct</code> | `85` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>aggressive_<wbr>pct</code> | `60` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>average_<wbr>pct</code> | `30` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>cautious_<wbr>pct</code> | `8` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>timmy_<wbr>pct</code> | `3` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>player_<wbr>scav_<wbr>pct</code> | `20` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>scav_<wbr>pct</code> | `30` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>goons_<wbr>pct</code> | `75` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>bosses_<wbr>pct</code> | `30` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>cultists_<wbr>pct</code> | `0` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>raiders_<wbr>pct</code> | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>rogues_<wbr>pct</code> | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>bloodhounds_<wbr>pct</code> | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>untar_<wbr>ruaf_<wbr>hunters_<wbr>pct</code> | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>rogues_<wbr>vs_<wbr>raiders_<wbr>pct</code> | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>army_<wbr>of_<wbr>two_<wbr>pct</code> | `75` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>isb_<wbr>pct</code> | `75` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>hearing_<wbr>black_<wbr>division_<wbr>pct</code> | `75` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>fight_<wbr>frequency</code> | `"normal"` | `rare`, `normal` or `frequent`: encounter odds and pair cooldown. |
| <code>ai_<wbr>limiter.<wbr>ghost_<wbr>fight_<wbr>lethality</code> | `1` | Simulated casualty multiplier, 0.5-2. Affects both sides. |
| <code>ai_<wbr>limiter.<wbr>scoped_<wbr>wake</code> | `true` | Wake eligible visible distant bots through a supported optic. |
| <code>ai_<wbr>limiter.<wbr>scoped_<wbr>wake_<wbr>max_<wbr>distance</code> | `800` | Maximum scoped wake range in metres. |

## Map overrides

`map_overrides` is `{}` by default. Each map or variant entry can contain the fields below. Every field defaults to `null`, meaning **inherit**, in the order global -> base map -> detected variant. Empty and zero are not synonyms.

| Path inside `map_overrides.<map>` | Default | Meaning |
|---|---|---|
| `sleep_distance` | `null` | Standard-policy sleep distance from humans, in metres. |
| `wake_distance` | `null` | Wake radius around humans, in metres; also informs the tighter type policy. |
| `hostile_wake_distance` | `null` | Proximity wake threshold for relevant hostile contacts, in metres. |
| `scoped_wake_max_distance` | `null` | Maximum scoped wake range in metres. |
| `guard_duration_min` | `null` | Minimum: Ordinary POI guard duration, in seconds. |
| `guard_duration_max` | `null` | Maximum: Ordinary POI guard duration, in seconds. |
| `synthetic_guard_duration_min` | `null` | Minimum: Virtual patrol-point guard duration, in seconds. |
| `synthetic_guard_duration_max` | `null` | Maximum: Virtual patrol-point guard duration, in seconds. |
| `quest_weight_scale` | `null` | Multiplier for this ordinary main-objective type. |
| `kills_weight_scale` | `null` | Multiplier for this ordinary main-objective type. |
| `loot_weight_scale` | `null` | Multiplier for this ordinary main-objective type. |

Map override validation allows sleep 50-1,500 m, wake 25-1,500 m, hostile wake 0-150 m, scoped wake 200-1,500 m, guard durations 0-1,800 s and goal multipliers 0-5. Wake must not exceed sleep; minimum durations must not exceed maximums. These are schema limits, not claims that every extreme is a useful preset.

## Rush-point schema

`rush.maps` contains a complete point list per map. See the [built-in catalogue](Map-and-rush-catalogue). A new point starts with the schema defaults below; built-in or captured points override these values. A blank ID is not a valid saved point: every point needs a unique ID within its map.

| Field | New-object default | Meaning |
|---|---|---|
| `id` | `""` | Stable unique point ID within the map. |
| `name` | `"Rush point"` | Display name. |
| `kind` | `"Custom"` | Spawn, Boss, Marked, Custom or Sniper. Custom is shown as Other in the UI. |
| `enabled` | `true` | Allow selection when other conditions are satisfied. |
| `boss` | `""` | Resident boss role for a Boss point. |
| `door_id` | `""` | Exact scene door ID for Marked points. |
| `x` | `0` | Approach/post world X. |
| `y` | `0` | Approach/post world height. |
| `z` | `0` | Approach/post world Z. |
| `loot_x` | `0` | Room loot centre X. |
| `loot_y` | `0` | Room loot centre height. |
| `loot_z` | `0` | Room loot centre Z. |
| `radius` | `20` | Search/approach area radius, metres. |
| `search_seconds` | `25` | Base search duration, seconds. |
| `custom_mode` | `"Search"` | Other-point mode: Search, Camp, Loot or CampThenLoot. |
| `camp_seconds` | `60` | Other-point hold time, seconds. |
| `loot_radius` | `20` | Loot-area radius, metres. |
| `loot_seconds` | `120` | Loot phase time limit, seconds. |
| `weight` | `1` | Relative candidate selection weight. |
| `floor_id` | `null` | Optional floor filter. |
| `watch_yaw` | `0` | Sniper horizontal watch bearing, degrees. |
| `watch_arc` | `120` | Sniper horizontal watch cone, degrees. |
| `watch_distance` | `150` | Sniper sightline survey distance, metres. |
| `watch_pitch` | `-5` | Sniper vertical watch angle, degrees. |
| `elevated` | `false` | Allow an authored ground seed to search for a reachable roof 3-16 m higher. |

The catalogue supports up to 40 map entries and 256 points per map. Marked points need an exact door ID; Boss points need a supported resident role. Validation also checks finite coordinates, names, weights, radii and timers. Prefer [Door capture](Door-capture) and the UI over hand-writing a point from guessed coordinates.

## F12

These client-local controls are separate from the server preset. See [Configuration guide](Configuration-guide) and [Debug reports](Debug-reports-and-Raid-Review).

| Control | Default | Purpose |
|---|---|---|
| Quiet logging | ON | Suppress ordinary verbose messages, regardless of selected levels. |
| Log levels | Info, Warning, Error | Levels used when Quiet is OFF; enable all levels for a behaviour report. |
| Performance logging | OFF | Record slow frames and diagnostic captures. |
| Capture Rush door | OFF | Allow the authoring shortcut. Stored under the older key `Capture Marked Rush doors`. |
| Capture door shortcut | Left Ctrl + F8 | Capture the door whose interaction menu is visible. |
| Create debug ZIP | Action | Export available diagnostics; it is not a behaviour setting. |

The editor also includes preset metadata, zone geometry and import/export controls. Zone files use the `orbit-zones/1` contract rather than the snake_case behaviour schema. See [Zones and map settings](Zones-and-map-settings) and [Presets and addons](Presets-and-addons).

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit.Server/Config/OrbitServerConfig.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Server/Config/OrbitServerConfig.cs)
- [Shared/BehaviorSettings.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/BehaviorSettings.cs)
- [Shared/TravelStyle.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/TravelStyle.cs)
- [Shared/SquadLootWaitStyle.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/SquadLootWaitStyle.cs)
- [Shared/AmbushSettings.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/AmbushSettings.cs)
- [Shared/MultiStepSettings.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/MultiStepSettings.cs)
- [Shared/RushSettings.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/RushSettings.cs)
- [Orbit/Plugin.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Plugin.cs)
