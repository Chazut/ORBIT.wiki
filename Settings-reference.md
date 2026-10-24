# Settings reference

These are the **compiled defaults of ORBIT 3.0.0-beta.9**, not a recommendation to overwrite your active preset. The values were obtained by instantiating the versioned configuration classes. A preset, map override or addon can change them.

Use the web UI for routine changes. The exact JSON paths below help preset authors and troubleshooting. The UI can display a fractional probability as a percentage: `0.25` is 25%. Keys ending in `_pct` already store a percentage. Weights are relative, not guaranteed percentages. Durations are seconds unless stated otherwise; world distances are metres.

**Jump to:** [General](#general) | [Factions](#factions) | [Non-PMC movement](#movement) | [Loot and loot extraction](#loot) | [PlayerScav goals](#player-scav) | [Main objectives](#main-objectives) | [POI guard](#poi-guard) | [Zone multipliers](#zones) | [Personalities and travel styles](#personalities) | [Rush and sniper styles](#rush) | [Ambush, camping and airdrops](#ambush) | [Multi-step operations](#multi-step) | [Ghost Mode](#ai-limiter) | [Map overrides](#map-overrides) | [Rush-point schema](#rush-point-schema) | [F12](#f12)

`config_version` defaults to `2`: this is the schema marker, not ORBIT 2.0.

The legacy key `ai_limiter` is still used for Ghost Mode. Keep it when editing JSON. Saved fields for old Extract Camp durations remain in the schema but no longer set the final camp duration.

<a name="general"></a>
## General

Behaviour and technical explanation: [General](Squads-and-travel).

| JSON path | Default | Meaning / units |
|---|---|---|
| `general.squad_rally` | `true` | Let squadmates react to a member calling for support. |
| `general.emergency_extract_enabled` | `true` | Allow wounded emergency extraction. |

<a name="factions"></a>
## Factions

Behaviour and technical explanation: [Factions](Bot-control-and-factions).

| JSON path | Default | Meaning / units |
|---|---|---|
| `factions.take_over_untar` | `false` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| `factions.take_over_ruaf` | `false` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| `factions.take_over_black_division` | `false` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| `factions.take_over_isb` | `true` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| `factions.take_over_combine_soldiers` | `false` | Let ORBIT direct this faction outside combat. Requires the corresponding bots/mod. |
| `factions.vanilla_scavs` | `false` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| `factions.vanilla_goons` | `false` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| `factions.vanilla_cultists` | `false` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| `factions.vanilla_raiders` | `true` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| `factions.vanilla_rogues` | `true` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| `factions.vanilla_bloodhounds` | `false` | Leave this category with its native behaviour when true. Ghost policy is separate. |
| `factions.scav_area_roaming_pct` | `20` | Chance in percent of wider area roaming for this category. |
| `factions.goon_area_roaming_pct` | `100` | Chance in percent of wider area roaming for this category. |
| `factions.bloodhound_area_roaming_pct` | `100` | Chance in percent of wider area roaming for this category. |

<a name="movement"></a>
## Non-PMC movement

Behaviour and technical explanation: [Non-PMC movement](Squads-and-travel).

| JSON path | Default | Meaning / units |
|---|---|---|
| `movement.sprint_by_type.Scav` | `0` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.PlayerScav` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.Raider` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.Rogue` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.Boss` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.Follower` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.Goons` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.Cultist` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.Bloodhound` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.UNTAR` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.RUAF` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.BlackDivision` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.ISB` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.Combine` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |
| `movement.sprint_by_type.Other` | `0.5` | Non-PMC category sprint tendency, 0-1; does not grant takeover or override combat. |

<a name="loot"></a>
## Loot and loot extraction

Behaviour and technical explanation: [Loot and loot extraction](Looting).

| JSON path | Default | Meaning / units |
|---|---|---|
| `loot.loot_pmc` | `true` | Enable ORBIT looting for this controlled category. |
| `loot.loot_scav` | `true` | Enable ORBIT looting for this controlled category. |
| `loot.loot_player_scav` | `true` | Enable ORBIT looting for this controlled category. |
| `loot.loot_goons` | `false` | Enable ORBIT looting for this controlled category. |
| `loot.detect_distance` | `80` | Ordinary loot detection range from the leader, in metres. Zero removes that ordinary limit; specialized searches have their own gates. |
| `loot.corpse_requires_sight_or_squad_kill` | `true` | Require eligible corpse visibility or a squad kill before ordinary corpse looting. |
| `loot.keep_spawn_weapons` | `false` | Keep initial weapons instead of replacing them through upgrades. |
| `loot.extract_pmc` | `true` | Enable the corresponding loot-driven extraction category. |
| `loot.extract_player_scav` | `true` | Enable the corresponding loot-driven extraction category. |
| `loot.allow_no_backpack_exfils` | `true` | Allow supported no-backpack exits with an actual bag drop. |
| `loot.solo_loot_extract_chance_pct` | `50` | One-time solo loot-extraction roll in percent. |
| `loot.scav_loot_chance_pct` | `30` | Per-item pickup chance for regular Scavs, in percent; value-bypass items use separate rules. |

<a name="player-scav"></a>
## PlayerScav goals

Behaviour and technical explanation: [PlayerScav goals](Objectives).

| JSON path | Default | Meaning / units |
|---|---|---|
| `player_scav.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `player_scav.main_count_min` | `1` | Minimum: Main-objective count. |
| `player_scav.main_count_max` | `5` | Maximum: Main-objective count. |
| `player_scav.main_mix_quest` | `0.1` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `player_scav.main_mix_kills` | `0.3` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `player_scav.main_mix_loot_value` | `0.6` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `player_scav.time_extract_window_min` | `10` | Minimum: Percentage of total raid time remaining at the planned departure. |
| `player_scav.time_extract_window_max` | `30` | Maximum: Percentage of total raid time remaining at the planned departure. |
| `player_scav.extract_at_loot_value` | `200000` | PlayerScav looted-value target in roubles. |

<a name="main-objectives"></a>
## Main objectives

Behaviour and technical explanation: [Main objectives](Objectives).

| JSON path | Default | Meaning / units |
|---|---|---|
| `main_objectives.quest_weight_scale` | `1` | Multiplier for this ordinary main-objective type. |
| `main_objectives.kills_weight_scale` | `1` | Multiplier for this ordinary main-objective type. |
| `main_objectives.loot_weight_scale` | `1` | Multiplier for this ordinary main-objective type. |
| `main_objectives.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `main_objectives.enabled_for_pmc` | `true` | Give eligible PMCs a main-objective sequence. |
| `main_objectives.extract_on_all_completed` | `true` | Allow departure after completing the main-objective sequence. |
| `main_objectives.attraction_magnitude` | `4` | Routing attraction toward the active main objective. |
| `main_objectives.kills_roam_force_magnitude` | `3` | Local routing force used by Kills roaming. |
| `main_objectives.loot_value_timeout_seconds` | `300` | Loot-main timeout in seconds. |
| `main_objectives.combat_caller_grace_seconds` | `5` | Grace period for the combat caller, in seconds. |
| `main_objectives.roam_splinter_radius` | `50` | Nearby squad task/splinter radius in metres. |
| `main_objectives.same_floor_loot_y_tolerance` | `2.5` | Vertical tolerance for same-floor loot tasks, in metres. |
| `main_objectives.cross_floor_splinter_chance` | `0.1` | Chance, 0-1, of allowing a cross-floor splinter. |
| `main_objectives.time_extract_window_min` | `10` | Minimum: Percentage of total raid time remaining at the planned departure. |
| `main_objectives.time_extract_window_max` | `30` | Maximum: Percentage of total raid time remaining at the planned departure. |
| `main_objectives.pmc_loot_cell_cooldown_seconds` | `600` | Cooldown before revisiting a PMC loot cell. |
| `main_objectives.synthetic_visit_cooldown_seconds` | `180` | Cooldown before revisiting a virtual patrol point. |
| `main_objectives.opportunistic_corpse_scan_interval_seconds` | `2.5` | Interval between opportunistic corpse checks. |

<a name="poi-guard"></a>
## POI guard

Behaviour and technical explanation: [POI guard](Squads-and-travel).

| JSON path | Default | Meaning / units |
|---|---|---|
| `poi_guard.guard_duration_min` | `60` | Minimum: Ordinary POI guard duration, in seconds. |
| `poi_guard.guard_duration_max` | `180` | Maximum: Ordinary POI guard duration, in seconds. |
| `poi_guard.synthetic_guard_duration_min` | `3.5` | Minimum: Virtual patrol-point guard duration, in seconds. |
| `poi_guard.synthetic_guard_duration_max` | `6.5` | Maximum: Virtual patrol-point guard duration, in seconds. |
| `poi_guard.guard_duration_cut_min` | `0.2` | Minimum: Remaining guard-time fraction after the squad arrives, 0-1. |
| `poi_guard.guard_duration_cut_max` | `0.5` | Maximum: Remaining guard-time fraction after the squad arrives, 0-1. |

<a name="zones"></a>
## Zone multipliers

Behaviour and technical explanation: [Zone multipliers](Zones-and-map-settings).

| JSON path | Default | Meaning / units |
|---|---|---|
| `zones.zone_radius_scale` | `1` | Multiplier for zone influence radii. |
| `zones.zone_force_scale` | `1` | Multiplier for zone attraction/repulsion; zero removes the contribution. |
| `zones.zone_falloff_scale` | `1` | Multiplier for the field falloff exponent. |
| `zones.convergence_enabled` | `false` | Enable player convergence where the selected map supports it. |
| `zones.convergence_radius_scale` | `1` | Multiplier for player-convergence range. |
| `zones.convergence_force_scale` | `1` | Multiplier for player-convergence force; a negative value repels. |

<a name="personalities"></a>
## Personalities and travel styles

Behaviour and technical explanation: [Personalities and travel styles](Personalities).

| JSON path | Default | Meaning / units |
|---|---|---|
| `personalities.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `personalities.timmy_extras_enabled` | `true` | Enable Timmy mistakes such as choosing a wrong cell or forgetting a goal. |
| `personalities.brains_timmy` | `"Timmy"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| `personalities.brains_cautious` | `"Rat, Coward, SnappingTurtle"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| `personalities.brains_average` | `"Normal"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| `personalities.brains_aggressive` | `"Wreckless, Chad"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| `personalities.brains_very_aggressive` | `"GigaChad"` | Comma-separated SAIN personality names mapped to this ORBIT archetype; restart the game after changes. |
| `personalities.timmy.travel.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `personalities.timmy.travel.cover_preference` | `0.5` | Weight of exposed path length in route scoring. |
| `personalities.timmy.travel.max_detour_ratio` | `1.3` | Maximum path-length ratio for a preferred covered detour. |
| `personalities.timmy.travel.pause_chance` | `0.65` | Chance, 0-1, of a travel pause when eligible. |
| `personalities.timmy.travel.pause_duration_min` | `1.5` | Minimum: Travel pause duration, in seconds. |
| `personalities.timmy.travel.pause_duration_max` | `3.5` | Maximum: Travel pause duration, in seconds. |
| `personalities.timmy.travel.pause_interval` | `22` | Travel pause-check interval in seconds. |
| `personalities.timmy.travel.exposed_sprint_chance` | `0.35` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| `personalities.timmy.squad_loot_wait.cover_chance` | `0.7` | Chance, 0-1, of providing cover while a squadmate loots. |
| `personalities.timmy.squad_loot_wait.stay_behind_chance` | `0.45` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| `personalities.timmy.main_mix_quest` | `0.29` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.timmy.main_mix_kills` | `0.29` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.timmy.main_mix_loot_value` | `0.42` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.timmy.main_count_min` | `1` | Minimum: Main-objective count. |
| `personalities.timmy.main_count_max` | `2` | Maximum: Main-objective count. |
| `personalities.timmy.extract_threshold_min` | `100000` | Minimum: Individual looted-value extraction target, in roubles. |
| `personalities.timmy.extract_threshold_max` | `300000` | Maximum: Individual looted-value extraction target, in roubles. |
| `personalities.timmy.loot_coverage_min` | `0.3` | Minimum: Fraction of the loot area to cover, 0-1. |
| `personalities.timmy.loot_coverage_max` | `0.5` | Maximum: Fraction of the loot area to cover, 0-1. |
| `personalities.timmy.sprint_propensity` | `0` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| `personalities.timmy.locked_door_chance` | `0.1` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| `personalities.timmy.mini_loot_threshold` | `0` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| `personalities.timmy.scavenge_sweep_radius` | `10` | Local scavenge sweep radius in metres. |
| `personalities.timmy.splinter_search_radius` | `30` | Individual nearby search radius in metres. |
| `personalities.timmy.kills_roam_duration_min` | `30` | Minimum: Kills roaming duration, in seconds. |
| `personalities.timmy.kills_roam_duration_max` | `150` | Maximum: Kills roaming duration, in seconds. |
| `personalities.timmy.top_loot_cells_max` | `10` | Number of top loot-cell candidates considered for this style. |
| `personalities.cautious.travel.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `personalities.cautious.travel.cover_preference` | `1` | Weight of exposed path length in route scoring. |
| `personalities.cautious.travel.max_detour_ratio` | `1.6` | Maximum path-length ratio for a preferred covered detour. |
| `personalities.cautious.travel.pause_chance` | `0.35` | Chance, 0-1, of a travel pause when eligible. |
| `personalities.cautious.travel.pause_duration_min` | `1` | Minimum: Travel pause duration, in seconds. |
| `personalities.cautious.travel.pause_duration_max` | `2.5` | Maximum: Travel pause duration, in seconds. |
| `personalities.cautious.travel.pause_interval` | `30` | Travel pause-check interval in seconds. |
| `personalities.cautious.travel.exposed_sprint_chance` | `0.9` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| `personalities.cautious.squad_loot_wait.cover_chance` | `0.9` | Chance, 0-1, of providing cover while a squadmate loots. |
| `personalities.cautious.squad_loot_wait.stay_behind_chance` | `0.7` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| `personalities.cautious.main_mix_quest` | `0.23` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.cautious.main_mix_kills` | `0.06` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.cautious.main_mix_loot_value` | `0.71` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.cautious.main_count_min` | `2` | Minimum: Main-objective count. |
| `personalities.cautious.main_count_max` | `4` | Maximum: Main-objective count. |
| `personalities.cautious.extract_threshold_min` | `200000` | Minimum: Individual looted-value extraction target, in roubles. |
| `personalities.cautious.extract_threshold_max` | `500000` | Maximum: Individual looted-value extraction target, in roubles. |
| `personalities.cautious.loot_coverage_min` | `0.85` | Minimum: Fraction of the loot area to cover, 0-1. |
| `personalities.cautious.loot_coverage_max` | `0.95` | Maximum: Fraction of the loot area to cover, 0-1. |
| `personalities.cautious.sprint_propensity` | `0.2` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| `personalities.cautious.locked_door_chance` | `0.1` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| `personalities.cautious.mini_loot_threshold` | `5000` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| `personalities.cautious.scavenge_sweep_radius` | `15` | Local scavenge sweep radius in metres. |
| `personalities.cautious.splinter_search_radius` | `18` | Individual nearby search radius in metres. |
| `personalities.cautious.kills_roam_duration_min` | `30` | Minimum: Kills roaming duration, in seconds. |
| `personalities.cautious.kills_roam_duration_max` | `150` | Maximum: Kills roaming duration, in seconds. |
| `personalities.cautious.top_loot_cells_max` | `10` | Number of top loot-cell candidates considered for this style. |
| `personalities.average.travel.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `personalities.average.travel.cover_preference` | `0.35` | Weight of exposed path length in route scoring. |
| `personalities.average.travel.max_detour_ratio` | `1.2` | Maximum path-length ratio for a preferred covered detour. |
| `personalities.average.travel.pause_chance` | `0.12` | Chance, 0-1, of a travel pause when eligible. |
| `personalities.average.travel.pause_duration_min` | `0.5` | Minimum: Travel pause duration, in seconds. |
| `personalities.average.travel.pause_duration_max` | `1.5` | Maximum: Travel pause duration, in seconds. |
| `personalities.average.travel.pause_interval` | `40` | Travel pause-check interval in seconds. |
| `personalities.average.travel.exposed_sprint_chance` | `0.65` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| `personalities.average.squad_loot_wait.cover_chance` | `0.7` | Chance, 0-1, of providing cover while a squadmate loots. |
| `personalities.average.squad_loot_wait.stay_behind_chance` | `0.4` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| `personalities.average.main_mix_quest` | `0.34` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.average.main_mix_kills` | `0.33` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.average.main_mix_loot_value` | `0.33` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.average.main_count_min` | `1` | Minimum: Main-objective count. |
| `personalities.average.main_count_max` | `5` | Maximum: Main-objective count. |
| `personalities.average.extract_threshold_min` | `500000` | Minimum: Individual looted-value extraction target, in roubles. |
| `personalities.average.extract_threshold_max` | `1000000` | Maximum: Individual looted-value extraction target, in roubles. |
| `personalities.average.loot_coverage_min` | `0.65` | Minimum: Fraction of the loot area to cover, 0-1. |
| `personalities.average.loot_coverage_max` | `0.75` | Maximum: Fraction of the loot area to cover, 0-1. |
| `personalities.average.sprint_propensity` | `0.5` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| `personalities.average.locked_door_chance` | `0.3` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| `personalities.average.mini_loot_threshold` | `10000` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| `personalities.average.scavenge_sweep_radius` | `10` | Local scavenge sweep radius in metres. |
| `personalities.average.splinter_search_radius` | `30` | Individual nearby search radius in metres. |
| `personalities.average.kills_roam_duration_min` | `60` | Minimum: Kills roaming duration, in seconds. |
| `personalities.average.kills_roam_duration_max` | `300` | Maximum: Kills roaming duration, in seconds. |
| `personalities.average.top_loot_cells_max` | `10` | Number of top loot-cell candidates considered for this style. |
| `personalities.aggressive.travel.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `personalities.aggressive.travel.cover_preference` | `0.12` | Weight of exposed path length in route scoring. |
| `personalities.aggressive.travel.max_detour_ratio` | `1.1` | Maximum path-length ratio for a preferred covered detour. |
| `personalities.aggressive.travel.pause_chance` | `0.04` | Chance, 0-1, of a travel pause when eligible. |
| `personalities.aggressive.travel.pause_duration_min` | `0.3` | Minimum: Travel pause duration, in seconds. |
| `personalities.aggressive.travel.pause_duration_max` | `1` | Maximum: Travel pause duration, in seconds. |
| `personalities.aggressive.travel.pause_interval` | `50` | Travel pause-check interval in seconds. |
| `personalities.aggressive.travel.exposed_sprint_chance` | `0.9` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| `personalities.aggressive.squad_loot_wait.cover_chance` | `0.65` | Chance, 0-1, of providing cover while a squadmate loots. |
| `personalities.aggressive.squad_loot_wait.stay_behind_chance` | `0.2` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| `personalities.aggressive.main_mix_quest` | `0.18` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.aggressive.main_mix_kills` | `0.64` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.aggressive.main_mix_loot_value` | `0.18` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.aggressive.main_count_min` | `2` | Minimum: Main-objective count. |
| `personalities.aggressive.main_count_max` | `4` | Maximum: Main-objective count. |
| `personalities.aggressive.extract_threshold_min` | `1000000` | Minimum: Individual looted-value extraction target, in roubles. |
| `personalities.aggressive.extract_threshold_max` | `1500000` | Maximum: Individual looted-value extraction target, in roubles. |
| `personalities.aggressive.loot_coverage_min` | `0.5` | Minimum: Fraction of the loot area to cover, 0-1. |
| `personalities.aggressive.loot_coverage_max` | `0.6` | Maximum: Fraction of the loot area to cover, 0-1. |
| `personalities.aggressive.sprint_propensity` | `0.8` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| `personalities.aggressive.locked_door_chance` | `0.45` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| `personalities.aggressive.mini_loot_threshold` | `15000` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| `personalities.aggressive.scavenge_sweep_radius` | `8` | Local scavenge sweep radius in metres. |
| `personalities.aggressive.splinter_search_radius` | `39` | Individual nearby search radius in metres. |
| `personalities.aggressive.kills_roam_duration_min` | `90` | Minimum: Kills roaming duration, in seconds. |
| `personalities.aggressive.kills_roam_duration_max` | `450` | Maximum: Kills roaming duration, in seconds. |
| `personalities.aggressive.top_loot_cells_max` | `5` | Number of top loot-cell candidates considered for this style. |
| `personalities.very_aggressive.travel.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `personalities.very_aggressive.travel.cover_preference` | `0` | Weight of exposed path length in route scoring. |
| `personalities.very_aggressive.travel.max_detour_ratio` | `1` | Maximum path-length ratio for a preferred covered detour. |
| `personalities.very_aggressive.travel.pause_chance` | `0` | Chance, 0-1, of a travel pause when eligible. |
| `personalities.very_aggressive.travel.pause_duration_min` | `0` | Minimum: Travel pause duration, in seconds. |
| `personalities.very_aggressive.travel.pause_duration_max` | `0` | Maximum: Travel pause duration, in seconds. |
| `personalities.very_aggressive.travel.pause_interval` | `60` | Travel pause-check interval in seconds. |
| `personalities.very_aggressive.travel.exposed_sprint_chance` | `1` | Chance, 0-1, of sprinting through exposed travel when eligible. |
| `personalities.very_aggressive.squad_loot_wait.cover_chance` | `0.45` | Chance, 0-1, of providing cover while a squadmate loots. |
| `personalities.very_aggressive.squad_loot_wait.stay_behind_chance` | `0.1` | Conditional chance, 0-1, of staying behind after choosing to cover. |
| `personalities.very_aggressive.main_mix_quest` | `0.06` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.very_aggressive.main_mix_kills` | `0.83` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.very_aggressive.main_mix_loot_value` | `0.11` | Relative share of this ordinary main-goal type before global/map scales and eligible special goals. |
| `personalities.very_aggressive.main_count_min` | `2` | Minimum: Main-objective count. |
| `personalities.very_aggressive.main_count_max` | `5` | Maximum: Main-objective count. |
| `personalities.very_aggressive.extract_threshold_min` | `1500000` | Minimum: Individual looted-value extraction target, in roubles. |
| `personalities.very_aggressive.extract_threshold_max` | `3000000` | Maximum: Individual looted-value extraction target, in roubles. |
| `personalities.very_aggressive.loot_coverage_min` | `0.3` | Minimum: Fraction of the loot area to cover, 0-1. |
| `personalities.very_aggressive.loot_coverage_max` | `0.45` | Maximum: Fraction of the loot area to cover, 0-1. |
| `personalities.very_aggressive.sprint_propensity` | `1` | Ordinary sprint tendency, 0-1. Movement safety/stamina gates still apply. |
| `personalities.very_aggressive.locked_door_chance` | `0.6` | Chance, 0-1, used for ordinary eligible locked-door behaviour; dedicated Rush/operation plans have their own logic. |
| `personalities.very_aggressive.mini_loot_threshold` | `20000` | Minimum ordinary item value per occupied slot, in roubles; some item classes bypass it. |
| `personalities.very_aggressive.scavenge_sweep_radius` | `5` | Local scavenge sweep radius in metres. |
| `personalities.very_aggressive.splinter_search_radius` | `45` | Individual nearby search radius in metres. |
| `personalities.very_aggressive.kills_roam_duration_min` | `150` | Minimum: Kills roaming duration, in seconds. |
| `personalities.very_aggressive.kills_roam_duration_max` | `750` | Maximum: Kills roaming duration, in seconds. |
| `personalities.very_aggressive.top_loot_cells_max` | `3` | Number of top loot-cell candidates considered for this style. |

<a name="rush"></a>
## Rush and sniper styles

Behaviour and technical explanation: [Rush and sniper styles](Rush-objectives).

| JSON path | Default | Meaning / units |
|---|---|---|
| `rush.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `rush.travel_timeout` | `600` | Maximum applicable approach time, in seconds. |
| `rush.own_spawn_exclusion` | `80` | Own-spawn exclusion distance in metres, combined with the point radius. |
| `rush.spawn_sectors` | `2` | Maximum sectors in a Spawn rush. |
| `rush.spawn_deadline` | `300` | Spawn-rush deadline in raid seconds. |
| `rush.sniper_min_zoom` | `4` | Minimum available suitable optic magnification. |
| `rush.sniper_disengage_distance` | `60` | Close-threat distance in metres for the sniper post. |
| `rush.sniper_combat_hold` | `true` | Allow the limited sniper post-retention combat integration. |
| `rush.sniper_catalogue_version` | `1` | Internal catalogue migration marker, not a difficulty setting. |
| `rush.timmy.chance` | `0.05` | Opening Rush roll for this personality, expressed as 0-1. |
| `rush.timmy.spawn_weight` | `0` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.timmy.boss_weight` | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.timmy.marked_weight` | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.timmy.custom_weight` | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.timmy.sniper_weight` | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.timmy.sniper_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.timmy.sniper_hold_min` | `120` | Minimum: Sniper hold duration, in seconds. |
| `rush.timmy.sniper_hold_max` | `240` | Maximum: Sniper hold duration, in seconds. |
| `rush.timmy.spawn_start_window` | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.timmy.boss_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.timmy.marked_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.timmy.custom_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.timmy.search_scale` | `1` | Multiplier for the Rush search duration. |
| `rush.cautious.chance` | `0.15` | Opening Rush roll for this personality, expressed as 0-1. |
| `rush.cautious.spawn_weight` | `0` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.cautious.boss_weight` | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.cautious.marked_weight` | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.cautious.custom_weight` | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.cautious.sniper_weight` | `6` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.cautious.sniper_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.cautious.sniper_hold_min` | `240` | Minimum: Sniper hold duration, in seconds. |
| `rush.cautious.sniper_hold_max` | `480` | Maximum: Sniper hold duration, in seconds. |
| `rush.cautious.spawn_start_window` | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.cautious.boss_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.cautious.marked_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.cautious.custom_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.cautious.search_scale` | `1` | Multiplier for the Rush search duration. |
| `rush.average.chance` | `0.25` | Opening Rush roll for this personality, expressed as 0-1. |
| `rush.average.spawn_weight` | `0` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.average.boss_weight` | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.average.marked_weight` | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.average.custom_weight` | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.average.sniper_weight` | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.average.sniper_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.average.sniper_hold_min` | `180` | Minimum: Sniper hold duration, in seconds. |
| `rush.average.sniper_hold_max` | `360` | Maximum: Sniper hold duration, in seconds. |
| `rush.average.spawn_start_window` | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.average.boss_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.average.marked_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.average.custom_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.average.search_scale` | `1` | Multiplier for the Rush search duration. |
| `rush.aggressive.chance` | `0.5` | Opening Rush roll for this personality, expressed as 0-1. |
| `rush.aggressive.spawn_weight` | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.aggressive.boss_weight` | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.aggressive.marked_weight` | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.aggressive.custom_weight` | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.aggressive.sniper_weight` | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.aggressive.sniper_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.aggressive.sniper_hold_min` | `90` | Minimum: Sniper hold duration, in seconds. |
| `rush.aggressive.sniper_hold_max` | `180` | Maximum: Sniper hold duration, in seconds. |
| `rush.aggressive.spawn_start_window` | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.aggressive.boss_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.aggressive.marked_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.aggressive.custom_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.aggressive.search_scale` | `1` | Multiplier for the Rush search duration. |
| `rush.very_aggressive.chance` | `0.8` | Opening Rush roll for this personality, expressed as 0-1. |
| `rush.very_aggressive.spawn_weight` | `5` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.very_aggressive.boss_weight` | `3` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.very_aggressive.marked_weight` | `2` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.very_aggressive.custom_weight` | `1` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.very_aggressive.sniper_weight` | `0.5` | Relative selection weight for this Rush type; zero disables that type for this style. |
| `rush.very_aggressive.sniper_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.very_aggressive.sniper_hold_min` | `60` | Minimum: Sniper hold duration, in seconds. |
| `rush.very_aggressive.sniper_hold_max` | `120` | Maximum: Sniper hold duration, in seconds. |
| `rush.very_aggressive.spawn_start_window` | `120` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.very_aggressive.boss_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.very_aggressive.marked_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.very_aggressive.custom_start_window` | `600` | Latest raid elapsed time in seconds at which this Rush type may be selected. |
| `rush.very_aggressive.search_scale` | `1` | Multiplier for the Rush search duration. |

<a name="ambush"></a>
## Ambush, camping and airdrops

Behaviour and technical explanation: [Ambush, camping and airdrops](Ambush-and-camping).

| JSON path | Default | Meaning / units |
|---|---|---|
| `ambush.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `ambush.pmc` | `true` | Allow this feature for eligible PMCs. |
| `ambush.player_scav` | `true` | Allow eligible AI PlayerScavs; credential and objective restrictions still apply. |
| `ambush.require_cover` | `true` | Require valid cover for the applicable ambush formation; airdrops have a direct-loot fallback. |
| `ambush.check_interval` | `60` | Interval between ordinary ambush checks, in seconds. |
| `ambush.cooldown` | `300` | Ambush cooldown in seconds. |
| `ambush.travel_timeout` | `120` | Maximum applicable approach time, in seconds. |
| `ambush.member_spacing` | `4` | Spacing between formation members, in metres. |
| `ambush.hotspots.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `ambush.hotspots.distance_min` | `10` | Minimum: Distance from the ambush target, in metres. |
| `ambush.hotspots.distance_max` | `35` | Maximum: Distance from the ambush target, in metres. |
| `ambush.hotspots.search_radius` | `200` | Candidate search range, in metres. |
| `ambush.extracts.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `ambush.extracts.distance_min` | `20` | Minimum: Distance from the ambush target, in metres. |
| `ambush.extracts.distance_max` | `45` | Maximum: Distance from the ambush target, in metres. |
| `ambush.extracts.search_radius` | `200` | Candidate search range, in metres. |
| `ambush.airdrops.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `ambush.airdrops.distance_min` | `15` | Minimum: Distance from the ambush target, in metres. |
| `ambush.airdrops.distance_max` | `40` | Maximum: Distance from the ambush target, in metres. |
| `ambush.airdrops.search_radius` | `500` | Candidate search range, in metres. |
| `ambush.timmy.kill_ambush_chance` | `0.15` | Chance, 0-1, of an eligible Kills ambush. |
| `ambush.timmy.extract_main_chance` | `0.05` | Chance, 0-1, reserved for the final Extract Camp main. |
| `ambush.timmy.extract_duration_min` | `30` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.timmy.extract_duration_max` | `90` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.timmy.airdrop_chance` | `0.2` | Chance, 0-1, of an eligible airdrop response. |
| `ambush.timmy.airdrop_duration_min` | `20` | Minimum: Airdrop hold duration, in seconds. |
| `ambush.timmy.airdrop_duration_max` | `60` | Maximum: Airdrop hold duration, in seconds. |
| `ambush.cautious.kill_ambush_chance` | `0.65` | Chance, 0-1, of an eligible Kills ambush. |
| `ambush.cautious.extract_main_chance` | `0.25` | Chance, 0-1, reserved for the final Extract Camp main. |
| `ambush.cautious.extract_duration_min` | `120` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.cautious.extract_duration_max` | `300` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.cautious.airdrop_chance` | `0.65` | Chance, 0-1, of an eligible airdrop response. |
| `ambush.cautious.airdrop_duration_min` | `90` | Minimum: Airdrop hold duration, in seconds. |
| `ambush.cautious.airdrop_duration_max` | `180` | Maximum: Airdrop hold duration, in seconds. |
| `ambush.average.kill_ambush_chance` | `0.3` | Chance, 0-1, of an eligible Kills ambush. |
| `ambush.average.extract_main_chance` | `0.1` | Chance, 0-1, reserved for the final Extract Camp main. |
| `ambush.average.extract_duration_min` | `60` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.average.extract_duration_max` | `150` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.average.airdrop_chance` | `0.4` | Chance, 0-1, of an eligible airdrop response. |
| `ambush.average.airdrop_duration_min` | `45` | Minimum: Airdrop hold duration, in seconds. |
| `ambush.average.airdrop_duration_max` | `120` | Maximum: Airdrop hold duration, in seconds. |
| `ambush.aggressive.kill_ambush_chance` | `0.15` | Chance, 0-1, of an eligible Kills ambush. |
| `ambush.aggressive.extract_main_chance` | `0.05` | Chance, 0-1, reserved for the final Extract Camp main. |
| `ambush.aggressive.extract_duration_min` | `30` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.aggressive.extract_duration_max` | `90` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.aggressive.airdrop_chance` | `0.25` | Chance, 0-1, of an eligible airdrop response. |
| `ambush.aggressive.airdrop_duration_min` | `20` | Minimum: Airdrop hold duration, in seconds. |
| `ambush.aggressive.airdrop_duration_max` | `60` | Maximum: Airdrop hold duration, in seconds. |
| `ambush.very_aggressive.kill_ambush_chance` | `0.05` | Chance, 0-1, of an eligible Kills ambush. |
| `ambush.very_aggressive.extract_main_chance` | `0.02` | Chance, 0-1, reserved for the final Extract Camp main. |
| `ambush.very_aggressive.extract_duration_min` | `20` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.very_aggressive.extract_duration_max` | `60` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.very_aggressive.airdrop_chance` | `0.15` | Chance, 0-1, of an eligible airdrop response. |
| `ambush.very_aggressive.airdrop_duration_min` | `10` | Minimum: Airdrop hold duration, in seconds. |
| `ambush.very_aggressive.airdrop_duration_max` | `40` | Maximum: Airdrop hold duration, in seconds. |
| `ambush.player_scav_style.kill_ambush_chance` | `0.25` | Chance, 0-1, of an eligible Kills ambush. |
| `ambush.player_scav_style.extract_main_chance` | `0.1` | Chance, 0-1, reserved for the final Extract Camp main. |
| `ambush.player_scav_style.extract_duration_min` | `45` | Minimum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.player_scav_style.extract_duration_max` | `120` | Maximum: Legacy extract hold field; final Extract Camp now waits for time-based departure. |
| `ambush.player_scav_style.airdrop_chance` | `0.45` | Chance, 0-1, of an eligible airdrop response. |
| `ambush.player_scav_style.airdrop_duration_min` | `30` | Minimum: Airdrop hold duration, in seconds. |
| `ambush.player_scav_style.airdrop_duration_max` | `90` | Maximum: Airdrop hold duration, in seconds. |

<a name="multi-step"></a>
## Multi-step operations

Behaviour and technical explanation: [Multi-step operations](Multi-step-operations).

| JSON path | Default | Meaning / units |
|---|---|---|
| `multi_step.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `multi_step.pmc` | `true` | Allow this feature for eligible PMCs. |
| `multi_step.player_scav` | `true` | Allow eligible AI PlayerScavs; credential and objective restrictions still apply. |
| `multi_step.step_timeout` | `600` | Timeout for an operation step, in seconds. |
| `multi_step.loot_duration` | `90` | Operation loot duration in seconds. |
| `multi_step.regroup_timeout` | `45` | Operation regroup wait in seconds. |
| `multi_step.customs_extraction_multiplier` | `0.5` | Multiplier for the normal Customs operation-extraction roll. |
| `multi_step.customs_nearby_exit_distance` | `50` | Distance in metres used for the Customs nearby-exit check. |
| `multi_step.timmy.loot_main_chance` | `0.15` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| `multi_step.timmy.extraction_chance` | `0.25` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| `multi_step.timmy.disable_alarm_chance` | `0.8` | Chance, 0-1, of the optional supported alarm-disabling step. |
| `multi_step.cautious.loot_main_chance` | `0.4` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| `multi_step.cautious.extraction_chance` | `0.5` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| `multi_step.cautious.disable_alarm_chance` | `1` | Chance, 0-1, of the optional supported alarm-disabling step. |
| `multi_step.average.loot_main_chance` | `0.35` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| `multi_step.average.extraction_chance` | `0.5` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| `multi_step.average.disable_alarm_chance` | `0.65` | Chance, 0-1, of the optional supported alarm-disabling step. |
| `multi_step.aggressive.loot_main_chance` | `0.5` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| `multi_step.aggressive.extraction_chance` | `0.5` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| `multi_step.aggressive.disable_alarm_chance` | `0.25` | Chance, 0-1, of the optional supported alarm-disabling step. |
| `multi_step.very_aggressive.loot_main_chance` | `0.6` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| `multi_step.very_aggressive.extraction_chance` | `0.4` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| `multi_step.very_aggressive.disable_alarm_chance` | `0.1` | Chance, 0-1, of the optional supported alarm-disabling step. |
| `multi_step.player_scav_style.loot_main_chance` | `0.25` | Chance, 0-1, of replacing an eligible Loot main with a multi-step operation. |
| `multi_step.player_scav_style.extraction_chance` | `0` | Normal operation-extraction chance, 0-1. Reserve has a separate no-usable-exit fallback. |
| `multi_step.player_scav_style.disable_alarm_chance` | `0.75` | Chance, 0-1, of the optional supported alarm-disabling step. |
| `multi_step.weights.kiba` | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| `multi_step.weights.ultra` | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| `multi_step.weights.object21ws` | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| `multi_step.weights.object14` | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| `multi_step.weights.saferoom-loot` | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| `multi_step.weights.saferoom-extract` | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| `multi_step.weights.d2` | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| `multi_step.weights.hermetic` | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |
| `multi_step.weights.zb013` | `1` | Relative selection weight for this operation; zero removes it from weighted selection. |

<a name="ai-limiter"></a>
## Ghost Mode

Behaviour and technical explanation: [Ghost Mode](Ghost-mode).

| JSON path | Default | Meaning / units |
|---|---|---|
| `ai_limiter.wake_for_spectators` | `true` | Wake bots when the remaining humans are spectators so the world stays visible to them. |
| `ai_limiter.enabled` | `true` | Enable this section. Eligibility and other feature gates still apply. |
| `ai_limiter.ghost_movement` | `true` | Continue supported ORBIT-controlled movement while bodies sleep. |
| `ai_limiter.native_ghost_movement` | `true` | Continue supported native/faction behaviour in Ghost without ORBIT takeover. |
| `ai_limiter.ghost_fights_mode` | `"simulated"` | `simulated`, `real` or `off`. Real wakes encounters for physical combat. |
| `ai_limiter.ghost_awake_behavior` | `"sleep_awake"` | `sleep_awake` or `wake_ghost`: how Ghost/awake bot contacts are handled. |
| `ai_limiter.ghost_fight_sounds` | `true` | Play weapon audio for simulated Ghost fights. |
| `ai_limiter.dormant_scavs` | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| `ai_limiter.dormant_goons` | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| `ai_limiter.dormant_bosses` | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| `ai_limiter.dormant_cultists` | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| `ai_limiter.dormant_raiders` | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| `ai_limiter.dormant_bloodhounds` | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| `ai_limiter.dormant_others` | `true` | Use the tighter default-dormant policy for this category; not an ORBIT takeover switch. |
| `ai_limiter.full_sleep` | `true` | Remove the standard-policy awake-population floor. |
| `ai_limiter.min_awake_bots` | `6` | Background awake target when Full sleep is OFF; the effective target is capped by population. |
| `ai_limiter.sleep_distance` | `250` | Standard-policy sleep distance from humans, in metres. |
| `ai_limiter.wake_distance` | `200` | Wake radius around humans, in metres; also informs the tighter type policy. |
| `ai_limiter.hostile_wake_distance` | `75` | Proximity wake threshold for relevant hostile contacts, in metres. |
| `ai_limiter.wake_interval_ms` | `50` | Spacing of ordinary wake activations in milliseconds; urgent wakes can bypass it. |
| `ai_limiter.ghost_looting` | `true` | Allow supported looting during Ghost activity. |
| `ai_limiter.ghost_hearing` | `true` | Allow eligible Ghost groups to investigate gunfire. |
| `ai_limiter.ghost_hearing_players_range` | `350` | Hearing distance in metres for this listener category and weapon sound type. |
| `ai_limiter.ghost_hearing_players_suppressed_range` | `120` | Hearing distance in metres for this listener category and weapon sound type. |
| `ai_limiter.ghost_hearing_vanilla_range` | `200` | Hearing distance in metres for this listener category and weapon sound type. |
| `ai_limiter.ghost_hearing_vanilla_suppressed_range` | `80` | Hearing distance in metres for this listener category and weapon sound type. |
| `ai_limiter.ghost_hearing_factions_range` | `350` | Hearing distance in metres for this listener category and weapon sound type. |
| `ai_limiter.ghost_hearing_factions_suppressed_range` | `120` | Hearing distance in metres for this listener category and weapon sound type. |
| `ai_limiter.ghost_hearing_min_shots` | `4` | Minimum clustered shots for a hearing event. |
| `ai_limiter.ghost_hearing_cooldown_seconds` | `150` | Cooldown between eligible investigation decisions. |
| `ai_limiter.ghost_hearing_memory_seconds` | `45` | Lifetime of a remembered sound event. |
| `ai_limiter.ghost_hearing_cluster_radius` | `60` | Radius in metres for grouping nearby shots. |
| `ai_limiter.ghost_hearing_very_aggressive_pct` | `85` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_aggressive_pct` | `60` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_average_pct` | `30` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_cautious_pct` | `8` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_timmy_pct` | `3` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_player_scav_pct` | `20` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_scav_pct` | `30` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_goons_pct` | `75` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_bosses_pct` | `30` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_cultists_pct` | `0` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_raiders_pct` | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_rogues_pct` | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_bloodhounds_pct` | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_untar_ruaf_hunters_pct` | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_rogues_vs_raiders_pct` | `50` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_army_of_two_pct` | `75` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_isb_pct` | `75` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_hearing_black_division_pct` | `75` | Base investigation chance in percent for this listener type; distance reduces the actual roll. |
| `ai_limiter.ghost_fight_frequency` | `"normal"` | `rare`, `normal` or `frequent`: encounter odds and pair cooldown. |
| `ai_limiter.ghost_fight_lethality` | `1` | Simulated casualty multiplier, 0.5-2. Affects both sides. |
| `ai_limiter.scoped_wake` | `true` | Wake eligible visible distant bots through a supported optic. |
| `ai_limiter.scoped_wake_max_distance` | `800` | Maximum scoped wake range in metres. |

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
