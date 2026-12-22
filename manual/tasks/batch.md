# Convert a folder (batch)

**Goal:** convert every file of a folder in one command.

1. Run `forceCGM <input folder> <output folder> --to <type>`.
2. `<type>` is one of `cleartext`, `svg`, `pdf`, `cgm`, `png`, `jpeg`, `tiff`.

| `--to` | Input files | Output |
|---|---|---|
| `svg`, `pdf` | CGM | SVG, PDF |
| `png`, `jpeg`, `tiff` | CGM, SVG (and AI) | raster images |
| `cleartext` | CGM, SVG | cleartext CGM |
| `cgm` | SVG | binary CGM; with `--cleartext`, cleartext CGM |

Examples:

```text
forceCGM figures/ out/ --to svg
forceCGM figures/ out/ --to png --dpi 150
forceCGM drawings/ out/ --to cgm --profile s1000d6
forceCGM sheets/ out/ --to cgm --multi-picture
```

`--multi-picture` writes all SVG files of the folder into **one** CGM, one picture per SVG sheet.

**Result:** one output file per input file. A file that fails prints `FAILED: <name> (<reason>)`; the other
files are still converted.
