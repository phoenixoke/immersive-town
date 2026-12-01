# Immersive Town 0.1.0 alpha 0.4

by Sinistral, co-authored by Claude

> **This is a proof of concept mod. Not a release. Please test.**

**Implemented** : Castle Only, on every land: Vanilla (Grass), Snow, Dirt, Sand, Lava, Swamp, Rough, Highlands and Subterranean.

Bug / Missing Texture / Weird Effect will be there. Some are intended, some are not. This mod might continue and developed into a full grown mod, but maybe not

## DESCRIPTION

**Different Terrain, Different Town** : Your town lives in its world. Each town screen shows the land the town was built on, the hour of the day and the weather of the day.

**Water.** The water lives: rivers flow into the lake, the lake drifts calm with the wind (choppier in rain and storms), and the waterfall crashes down with spray and mist (frozen on snow, a lava fall on lava). At midnight the moon casts a glittering column of light on the moving water.

**Time of day.** Each town has it's own time each day, rolled on a new day: morning, noon, evening or midnight.

**Lights and fire.** Lantern posts and braziers stand in the town, unlit by day and lit at evening, midnight and underground. The braziers burn with a living fire.

**Weather.** Every town has its weather, new each day: clear, rain, mist, dry thunderstorm or rain thunderstorm. It follows the terrain characteristic.

## HOW TO USE

Unzip the release into `Heroes 3 ERA\Mods\` and enable **Immersive Town** in the Mod Manager. Open any Castle.

Settings: `Mods\Immersive Town\Data\Immersive Town.ini` - turn off the time of day and weather (`[Day] Enabled`), the moon, the shadows, the smooth weather or the underground light shafts (`[Day] CaveEffects`), and the lanterns and braziers (`[Lights] Enabled`, `Amount` 1 to 3). The moving water and the moonlight are two add-on plugins with their own settings, `Data\WaterFlow.ini` and `Data\MoonlightCast.ini` (`Enabled = 0` = the water as before; `Falls = 0` = the game's own waterfall). Restart the game after a change. Log: `Runtime\Immersive Town\tls_log.txt`.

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
