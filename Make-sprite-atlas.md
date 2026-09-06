# Sprite atlas workflow

## Source directories

The custom terrain and unit source trees are now in the project:

- `graphics/base/Tilesets`: imported from `TilesKitchen/Images.Tilesets`.
- `graphics/base/AbsoluteUnits`: imported from `UnitsKitchen/Images.AbsoluteUnits`.
- `graphics/overrides/<atlas>`: new and replacement sprites for routine editing.

The external Kitchen directories were copied, not moved. Six road regions ending
in `003` were recovered from the installed Tilesets atlas, retaining their runtime
names. Kitchen's `00end` source files are also preserved.

The old `android/Images.Tilesets` and `android/Images.AbsoluteUnits` trees are not
the authoritative sources for this custom graphics workflow.

## Editing and publishing

Put replacement sprites under the same relative path as the base image, for example:

`graphics/overrides/AbsoluteUnits/TileSets/AbsoluteUnits/Units/Swordsman.png`

Keep filename, extension and letter case identical when replacing an image.
A new relative path adds a sprite; deleting an override reverts to the base image.
Base files are never edited by preview or publication.

From the repository root on Windows:

1. `./gradlew.bat :android:previewImages`
2. Read the printed preview directory ID, such as `preview-123456789`.
3. `./gradlew.bat :android:publishImages -Ppreview=preview-123456789`
4. Restart Desktop with working directory `android/assets` and inspect the graphics.
5. When satisfied: `./gradlew.bat :android:backupImages`

On Linux/macOS use `./gradlew` instead of `./gradlew.bat`.
All tasks appear in the Android module's Gradle `graphics` group. They can also
be invoked through an IDE Gradle run configuration with the corresponding task
and `-P` argument.

Use `-Patlas=Tilesets` or `-Patlas=AbsoluteUnits` with `previewImages` to rebuild
only one atlas. Without it, preview includes both imported source trees.
Publication uses the atlas selection recorded in that preview.

Preview outputs go under `build/graphics/previews`; merged sources go under
`build/graphics/sources`. Preview currently repacks the selected atlases each time.
Source fingerprints prevent publication of a preview after its sources change;
they do not yet implement an incremental packing cache.

Preview checks atlas readability, PNG bounds and preservation of existing region
names/indices. These checks do not prove pixel equality or visual correctness.
TexturePacker may change page counts, region positions, padding and filtering.

Publication checks preview hashes and source fingerprints before installing only
its selected atlases into `android/assets`. It preserves other atlases and the
existing order of `Atlases.json`, appending newly introduced atlas names if needed.
Old pages belonging only to the replaced atlases are removed. Each publication
creates a new recovery snapshot first, and attempts rollback if a write fails.
Stop the game and avoid simultaneous graphics operations during publication or restore.

## Backup and restore

`./gradlew.bat :android:backupImages` creates a separate immutable snapshot in
`graphics/backups/<id>`. It includes all installed `.atlas` descriptors, PNG pages
referenced by them, and `Atlases.json` when present, with SHA-256 checksums.

Snapshots are outside `build`, survive Gradle clean and are excluded from Git.
Copy important snapshots elsewhere if protection against disk loss is needed.
These snapshots do not include source sprites, ExtraImages, fonts or game saves.
Track source sprites and ExtraImages separately in Git.

List snapshots:

`./gradlew.bat :android:listImageBackups`

Restore an explicit snapshot:

`./gradlew.bat :android:restoreImages -Pbackup=<id>`

Restore verifies the snapshot, saves the current installed graphics in a new
snapshot, then restores the selected files and removes obsolete atlas pages.
It does not change base sprites or overrides. Restart the game afterwards.
Restore currently requires the installed atlas set to be complete enough to back up.

The initial working snapshot from this migration is `20260906-123129-8e404d4e`.
Keep it until the new graphics have been accepted.

## Legacy tasks

`packImages`, `repackImages` and the `texturePacker` alias still use the legacy
`android/Images*` trees. Do not use them to rebuild custom Tilesets or AbsoluteUnits.
Their incomplete-source protection checks names, not whether same-name images
are the right artwork. Do not bypass it with `-PallowIncompleteSources=true`.

Desktop startup no longer automatically repacks built-in atlases. Android builds
still invoke the legacy packer before merging assets; integration with the new
source workflow is pending.

## One-time road recovery

`./gradlew.bat :android:recoverRoadSources` recovers the six legacy `003` road PNGs
from the installed atlas. Existing matching files are kept; differing files cause
an error. This migration step has already been run and is not part of routine editing.
