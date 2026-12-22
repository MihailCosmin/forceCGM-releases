# Work with ATA iSpec 2200 tile arrays

**Goal:** convert or check IPC figures that use tile arrays.

ATA iSpec 2200 CGM files use `BEGTILEARRAY`, `TILE` and `ENDTILEARRAY`. Many viewers cannot show them.

1. Convert as usual: `forceCGM ipc.cgm ipc.svg`. The tile arrays become standard **CELL ARRAY** elements.
2. To keep the tile commands as they are, add `--raw`.
3. To check an IPC figure, run `forceCGM ipc.cgm --profile ata-ispec2200`. It checks tile arrays,
   callout and balloon hotspot data, layer names and visibility, and the figure border and title block.
4. To write a CGM from SVG for ATA, add `--profile ata-ispec2200` to the export.

**Result:** SVG with the image data intact, or a report of the issues.
