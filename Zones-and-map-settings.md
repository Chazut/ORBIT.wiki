# Zones and map settings

Zones steer **ORBIT-controlled** movement. They do not spawn bots, create loot, rewrite navigation meshes or redirect bots that retain native behaviour.

## Draw and tune zones

Open the **Zone editor**, select the correct map/variant and floor, then choose a native zone or draw a custom one. Give custom zones clear names. Adjust position, radius, force, falloff, bot filters and floor selection, then save and test next raid.

- Positive force attracts eligible routing toward an area.
- Negative force repels it.
- Radius controls the influence area.
- Falloff controls how quickly influence fades with distance.
- **Kill mains** allows an eligible positive zone to host a Kills goal. It is not an order to instantly fight there.
- Bot filters limit which ORBIT categories see the zone. A native category is not taken over just because you select its name.

The editor's arrow preview helps show the combined field. A zone is a preference in routing, not a teleport or a hard command for every bot.

## Floors and variants

X/Z are horizontal world coordinates; Y is height. A top-down overlap does not prove that a stairway or door provides a route. Use floor filters for multi-storey buildings. Reserve and Customs include their additional upper-floor metadata in this baseline.

Interchange and Lighthouse reworks can use a separate `@rework` key, with base-map fallback. Select the layout actually loaded. A saved zone on the wrong variant can point at a different building or an unreachable area.

## Global field settings

**Zones and convergence** multiplies per-map radii, force and falloff. A force scale of zero disables that field contribution; a negative scale reverses attractions and repulsions.

**Player convergence is OFF by default.** When enabled for a map with convergence support, it adds a pull toward human positions. Ordinary main-objective selection is player-blind; enabling convergence deliberately changes the movement field. A negative convergence force pushes away instead.

## Per-map behaviour

**Map settings** can override sleep/wake/hostile/scoped distances, ordinary and patrol guard durations, and Quest/Kills/Loot multipliers. Other settings remain global in this baseline.

The inheritance order is **global -> base map -> detected variant**. Resetting a map restores inheritance. This is different from setting a value to zero. Effective wake distance cannot exceed sleep distance, and minimum durations cannot exceed maximums.

## Technical deep dive

The map is divided into waypoint cells for practical routing and loot indexing. Native and custom zone definitions build an advection field, with independent scope information for bot types and floors. Radius and force are sampled from their configured ranges when that field is built. They are not a start-of-raid/end-of-raid timeline. Several influences, including a main objective and optional convergence, contribute to dispatch.

Shared `ZoneScope` treats a missing/null bot-type list as all categories, and an empty list as none. Floor membership uses map-specific vertical extents and, where needed, X/Z bounds. This is more precise than applying one universal Y height to every building.

Map variant detection reads loaded scene/plugin signals only for the current map. Behaviour override resolution happens once per raid. Field attraction still needs a valid candidate and reachable route; no force can join disconnected NavMesh islands.

Zone packs use `orbit-zones/1` and include map definitions. In 3.0, the export can also carry `RushPoints`, so [captured doors](Door-capture) travel with the zone side of an addon. See [Presets and addons](Presets-and-addons).

## Source references

The implementation linked here is pinned to ORBIT 3.0.0-beta.9.

- [Orbit/Systems/WaypointSystem.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Systems/WaypointSystem.cs)
- [Shared/ZoneScope.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/ZoneScope.cs)
- [Shared/FloorCatalog.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/FloorCatalog.cs)
- [Shared/BehaviorSettings.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Shared/BehaviorSettings.cs)
- [Orbit/Helpers/MapVariants.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit/Helpers/MapVariants.cs)
- [Orbit.Server/Zones/ZoneModels.cs](https://github.com/Chazut/ORBIT/blob/c6284485bb7f0842a27702d680674c1b13e50815/Orbit.Server/Zones/ZoneModels.cs)
