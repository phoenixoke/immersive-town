# Immersive Town 0.1.0 alpha 0.3

by Sinistral, co-authored by Claude

> **This is a proof of concept mod. Not a release. Please test.**

**Implemented** : Castle Only, ON Vanilla (Grass), Snow, Dirt, Sand and Lava. Other terrains are early previews, bugged and will change soon.

Bug / Missing Texture / Weird Effect will be there. Some are intended, some are not. This mod might continue and developed into a full grown mod, but maybe not

## DESCRIPTION

Your town lives in its world. Each town screen shows the land the town was built on, the hour of the day and the weather of the day.

**Planned.** A Town will change its appearance from the terrain under the town's entrance.

**Land.** On Dirt the town stands on dusty ground by a clear lake. On Sand it stands among golden dunes and sandstone, by a turquoise oasis lake fed by a spring waterfall, with dust on the roofs and sand drifting against the walls. On Lava the roofs are grey with ash, the rocks are black, and the lava lives: the river flows into the lava lake, the lava fall pours down, the lake slowly churns, and its glow lights the town at night.

**Time of day.** Each town has it's own time each day, rolled on a new day: morning, noon, evening or midnight. The sky, the land and the buildings take the light of that hour: a low sun rising over the hills, golden evening light, a full moon at midnight with moonlit walls, glowing windows and a silver glitter on the lake and the river. Buildings cast soft shadows away from the sun or the moon. Underground will have no such time - only the warm light of the town at night.

**Lights and fire.** Lantern posts and braziers stand in the town, unlit by day and lit at evening, midnight and underground. The braziers burn with a living fire: tongues licking up from the coals into one plume, sparks flying. Rain puts an open fire out - it dies down, smokes and leaves embers cooling in the wet coals. The lanterns are sheltered and burn on in the rain.

**Weather.** Every town has its weather, new each day: clear, rain, mist, dry thunderstorm or rain thunderstorm. It follows the land: rain falls as snow on snow towns; on lava the rain hisses into steam, and a dry storm rains ash and embers; a dry storm blows dust over dirt and becomes a sandstorm over sand (driven sand, a dust veil, the brazier flames bent by the wind); mist on sand is a warm dust haze; underground only mist drifts. Rain falls in depth in front of and behind the buildings, splashing on the nearest ground; lightning forks across the sky and lights the whole town. Weather never changes the buildings themselves.

## SCREENS

Castle in the test version, one town on each land (the debug keys switch land, time and weather).

| | |
|---|---|
| ![Grass, noon](screens/01_grass_noon.jpg) Grass, noon | ![Grass, midnight](screens/02_grass_midnight.jpg) Grass, midnight |
| ![Grass, evening thunderstorm](screens/03_grass_evening_storm.jpg) Grass, evening thunderstorm | ![Snow, midnight snowfall](screens/04_snow_midnight_snowfall.jpg) Snow, midnight snowfall |
| ![Snow, morning](screens/05_snow_morning.jpg) Snow, morning | ![Dirt, evening](screens/06_dirt_evening.jpg) Dirt, evening |
| ![Dirt, noon mist](screens/07_dirt_noon_mist.jpg) Dirt, noon mist | ![Sand, noon](screens/08_sand_noon.jpg) Sand, noon |
| ![Sand, sandstorm](screens/09_sand_sandstorm.jpg) Sand, sandstorm | ![Sand, evening rain](screens/10_sand_evening_rain.jpg) Sand, evening rain |
| ![Lava, midnight](screens/11_lava_midnight.jpg) Lava, midnight | ![Lava, rain and steam](screens/12_lava_rain_steam.jpg) Lava, rain and steam |

## HOW TO USE

Unzip the release into `Heroes 3 ERA\Mods\` and enable **Immersive Town** in the Mod Manager. Open any Castle.

Settings: `Mods\Immersive Town\Data\Immersive Town.ini` - turn off the time of day and weather (`[Day] Enabled`), the sun and moon, the shadows or the smooth weather, and the lanterns and braziers (`[Lights] Enabled`, `Amount` 1 to 3). Restart the game after a change. Log: `Runtime\Immersive Town\tls_log.txt`.

### Debug keys (this test version)

In an open town screen:

- **Ctrl+Alt+T** - next terrain (starts over after the last one)
- **Ctrl+Shift+T** - choose the terrain from a list (the last page has "Real terrain")
- **Ctrl+Alt+D** - next time of day
- **Ctrl+Alt+W** - next weather

A chosen terrain lasts until you restart the game; a chosen time or weather lasts for this town until the next day.

## COMPATIBILITY

- **Towns of Day and Night: NOT COMPATIBLE.**
- Living Adventure Map: Intended to works beside it. Later will add exclusive interactions
- Mods that replace the Castle town screen or its buildings: **NOT COMPATIBLE.**
