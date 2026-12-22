# Export profiles

Used with `--profile <name>`: on SVG to CGM export, a preset; on a CGM file, a validation.

| Name | Standard | What it sets or checks |
|---|---|---|
| `webcgm21` | WebCGM 2.1 | metafile version, element list, `ProfileId:WebCGM` and `ProfileEd:2.1`, one picture, APS types; normalized cell arrays |
| `s1000d5` | S1000D Issue 5 / WebCGM 2.0 | ICN structure, metafile version and description, APS types, hotspots, layer names, applicability, sheet names |
| `s1000d6` | S1000D Issue 6 / WebCGM 2.1 | as `s1000d5` |
| `ata-ispec2200` | ATA iSpec 2200 | metafile version, tile arrays, callout and balloon hotspot data, layer names and visibility, figure border and title block |

## Rules

- **Metafile version:** 1 to 4. The version must cover the elements of the file: tile arrays need version 3,
  application structures (layers, hotspots) version 4. A lower version is an error.
- **Designator (`webcgm21`):** the metafile description holds `"ProfileId:WebCGM"` and `"ProfileEd:2.1"`, in any
  case. Another profile, or no designator, is an error. A file that names the earlier edition 1.0 or 2.0 gets a
  warning.
- **Element list (`webcgm21`):** required. With application structures it must include `VERSION4`.
- **APS types:** `grobject`, `layer`, `para`, `subpara` and `grnode`. Any other type, also `hotspot`, gets a
  warning. A `grobject` may be a plain group, so a missing screentip or link on it is only a note.
- **ICN (`s1000d5`, `s1000d6`):** two forms are recognised. CAGE-based:
  `ICN-<CAGE>-<unique id>-<issue>-<security>`, for example `ICN-AB123-S1000D0001-001-01`. Model identification
  based: `ICN-` and 8 or 9 groups, for example `ICN-SAMPLE01XX-A-252001-A-D1131-00001-A-01-1`.

## Export

Every profile writes metafile version 4, the element list `VERSION4` and hotspots of the type `grobject`. The
WebCGM and S1000D profiles write the designators `"ProfileId:WebCGM"`, `"ProfileEd:2.1"` (`2.0` for `s1000d5`)
and `"ColourClass:colour"`. A hotspot without an id gets the id `hotspot-1`, `hotspot-2` and so on.

On export a profile can also force cleartext output, set default metadata, choose the raster encoding,
write the hotspot manifest and validate after export.
