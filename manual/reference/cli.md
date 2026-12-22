# Command line options

*Generated from `forceCGM --help` by `scripts/gen_cli_reference.py`. Do not edit.*

Version: `forceCGM 1.0.0`

Two forms: `forceCGM <input> <output> [options]` or `forceCGM -i <input> -o <output> [options]`.
An input that is a folder starts batch mode and needs `--to`.

```text
usage: forceCGM [-h] [--version] [-i INPUT] [-o OUTPUT]
                [--to {cleartext,svg,pdf,cgm,png,jpeg,tiff}] [--cleartext]
                [--multi-picture] [--hotspot-manifest] [--validate] [--json]
                [--profile PROFILE] [--acceptance-report FOLDER] [--raw]
                [--dpi DPI] [--quality QUALITY]
                [input_pos] [output_pos]

Professional CGM Converter

positional arguments:
  input_pos             Input file/folder (positional)
  output_pos            Output file/folder (positional)

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
  -i, --input INPUT     Input file or folder
  -o, --output OUTPUT   Output file or folder
  --to {cleartext,svg,pdf,cgm,png,jpeg,tiff}
                        Batch mode: output type when input is a folder.
                        "cleartext" converts CGM or SVG files to cleartext
                        CGM; "cgm" converts SVG files to binary CGM; with
                        --cleartext it writes cleartext CGM from SVG or CGM
                        input; "svg"/"pdf" convert CGM files to SVG or PDF;
                        "png"/"jpeg"/"tiff" convert CGM or SVG files to raster
                        images.
  --cleartext           File mode: write cleartext CGM (for .cgm or .svg
                        input). Batch mode: combine with --to cgm to write
                        cleartext CGM from SVG or CGM files.
  --multi-picture       Folder mode with --to cgm: combine all SVG files into
                        one multi-picture CGM (one BEGIN PICTURE / END PICTURE
                        cycle per SVG sheet).
  --hotspot-manifest    Write a JSON hotspot manifest sidecar next to CGM or
                        cleartext CGM output.
  --validate            Parse a CGM file without converting and report unknown
                        commands, unsupported precision/colour cases, and
                        other issues. File mode only. Use --json with
                        --validate for machine-readable output.
  --json                With --validate or --profile: emit the report as JSON
                        instead of plain text.
  --profile PROFILE     Apply an export preset when converting SVG->CGM, or
                        validate a CGM file against a named profile. webcgm21
                        = WebCGM 2.1 preset (VERSION4, ProfileId/ProfileEd
                        metadata, grobject hotspots, normalized cell arrays);
                        s1000d5 = S1000D Issue 5 / WebCGM 2.0; s1000d6 =
                        S1000D Issue 6 / WebCGM 2.1 (checks ICN structure,
                        METAFILE DESCRIPTION, APS types, hotspot
                        screentip/linkuri, layer names, applicability APS,
                        multi-picture sheet names). ata-ispec2200 = ATA iSpec
                        2200 IPC figure (checks tile arrays, callout/balloon
                        hotspot metadata, layer names/visibility, figure
                        border and title-block rectangles). When used while
                        exporting SVG->CGM, the preset can also force
                        cleartext output, default metadata, raster encoding,
                        hotspot manifests, and post-export validation. Use
                        --json for machine-readable output. Exit 0 = no
                        errors, 2 = issues found, 1 = runtime error.
  --acceptance-report FOLDER
                        Generate a customer-style acceptance report for all
                        CGM files in FOLDER. Summarises parse/conversion
                        success, unknown commands, profile findings,
                        hotspot/layer/applicability counts, and PDF/PNG output
                        checks. Combine with --profile to run profile
                        validation. Use --json for machine-readable JSON
                        output. Use --output to write the report to a file
                        instead of stdout.
  --raw                 Keep ATA iSpec 2200 BEGTILEARRAY/TILE/ENDTILEARRAY
                        commands as-is instead of converting them to standard
                        CELLARRAY (default: CELLARRAY for broad CGM viewer
                        compatibility)
  --dpi DPI             DPI for raster output (default: 96). Used with
                        PNG/JPEG/TIFF output.
  --quality QUALITY     JPEG quality 1-95 (default: 95). Only used for JPEG
                        output.
```
