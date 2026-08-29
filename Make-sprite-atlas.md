# Rebuilding sprite atlases

Source images live in the `android/Images*` directories. The game loads generated `.atlas` and
`.png` files from `android/assets`; normally TexturePacker should not be run manually.

## From Android Studio or IntelliJ IDEA

1. Open the Gradle tool window.
2. Select `Unciv_heroes > android > Tasks > graphics`.
3. Run `packImages`.

`packImages` is incremental. Android asset merge tasks invoke it first, so Android packages the
current files from `android/assets` instead of stale build intermediates.

Run `repackImages` only when a forced rebuild is required.

## From a terminal

Windows: `gradlew.bat :android:packImages`

Linux or macOS: `./gradlew :android:packImages`

Force one atlas: `gradlew.bat :android:repackImages -Patlas=AbsoluteUnits`

Names are case-insensitive. An unknown name stops the task and prints available atlas names.

## Protection for incomplete sources

Some legacy atlases contain baked regions whose original PNG files are absent from the matching
`android/Images*` directory. Before overwriting an existing atlas, the packer compares its regions
with available sources. If files are missing, it stops before changing anything and reports
examples.

Normal incremental `packImages` safely leaves an up-to-date legacy atlas untouched. Restore the
complete source directory before forcing a rebuild. The destructive override
`-PallowIncompleteSources=true` explicitly accepts that regions without source PNGs will disappear.

For the current project, do not force-rebuild `Tilesets` until the purchased HexaRealm and Roads
source PNGs have been recovered.

## Generated files

The task updates matching files in `android/assets`, including `.atlas`, numbered `.png` pages, and
`Atlases.json`. Commit complete source images and generated atlas files together.
