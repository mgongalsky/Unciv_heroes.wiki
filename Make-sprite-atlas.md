# Rebuilding sprite atlases

The source images live in the `android/Images*` directories. The game loads the generated `.atlas`
and `.png` files from `android/assets`; normally you should not run TexturePacker manually or copy
its output yourself.

## From Android Studio or IntelliJ IDEA

1. Open the Gradle tool window.
2. Select `Unciv_heroes > android > Tasks > graphics`.
3. Run `packImages`.

`packImages` is incremental and rebuilds only atlases whose source images changed. Android
assemble/package tasks also invoke it automatically.

Run `repackImages` when you need to rebuild every atlas regardless of timestamps.

## From a terminal

Windows:

`gradlew.bat :android:packImages`

Linux or macOS:

`./gradlew :android:packImages`

Force a complete rebuild:

`gradlew.bat :android:repackImages`

Rebuild only one atlas by passing its source folder suffix:

`gradlew.bat :android:repackImages -Patlas=AbsoluteUnits`

`gradlew.bat :android:repackImages -Patlas=Tilesets`

Names are case-insensitive. If the name is unknown, the task prints the available atlas names and
stops without silently doing the wrong work.

## Editing terrain graphics

Terrain source images are under `android/Images.Tilesets/TileSets/<tileset>/Tiles`. Keep the
existing naming scheme because image lookup uses these paths as keys. Numbered variants such as
`Grassland2.png`, `Grassland3.png`, and `Grassland4.png` are recognized by the tileset renderer.

If a source needs geometric resizing, edit it before running `packImages`. ImageMagick is optional
and is not required for atlas generation itself.

## Generated files

The task updates matching files in `android/assets`, for example:

- `AbsoluteUnits.atlas`, `AbsoluteUnits.png`, `AbsoluteUnits2.png`, ...
- `Tilesets.atlas`, `Tilesets.png`, `Tilesets2.png`, ...
- `Atlases.json`

Commit source images and the generated atlas files together so desktop and mobile builds see the
same graphics.
