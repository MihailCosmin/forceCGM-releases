# Convert a CGM file

**Goal:** convert one binary or cleartext CGM file to another format.

**Prerequisite:** forceCGM is started from a granted caller.

1. Run `forceCGM <input> <output>`. The extension of `<output>` selects the format:
   `.svg`, `.pdf`, `.png`, `.jpg` or `.jpeg`, `.tif` or `.tiff`, `.txt`, `.asc`.
2. For raster output, add `--dpi <n>` (default 96). For JPEG, add `--quality <1-95>` (default 95).
   A page that would be larger than 100 megapixels (for example a large drawing at `--dpi 300`) is scaled down to 100 megapixels, keeping its proportions, and a warning on stderr says so.
3. To write **cleartext CGM** from a binary CGM, use a `.txt` output, or a `.cgm` output with `--cleartext`.
4. To write **binary CGM** from a cleartext CGM, give a `.cgm` output without `--cleartext`.

| You want | Command |
|---|---|
| SVG | `forceCGM in.cgm out.svg` |
| PDF | `forceCGM in.cgm out.pdf` |
| PNG, 300 DPI | `forceCGM in.cgm out.png --dpi 300` |
| JPEG, quality 90 | `forceCGM in.cgm out.jpg --quality 90` |
| TIFF | `forceCGM in.cgm out.tiff` |
| Cleartext CGM | `forceCGM in.cgm out.txt` or `forceCGM in.cgm out.cgm --cleartext` |
| Binary CGM from cleartext | `forceCGM in.txt out.cgm` |

You can also name the files with `-i <input>` and `-o <output>`.

**Files with several pictures (sheets):** every picture is converted.

| Output | Result |
|---|---|
| `.svg` | `out.svg`, `out_p2.svg`, ... and the sheet list `out_sheets.json` |
| `.pdf` | one file, one page per picture, each page with the size of its picture |
| `.tif`, `.tiff` | one file, one page per picture |
| `.png`, `.jpg`, `.jpeg` | `out.png`, `out_p2.png`, ... (the same for JPEG); a line on stderr names the files |

A PDF page has the real size of the drawing: a 100 x 50 mm picture gives a 100 x 50 mm page, so printing
at actual size keeps the scale.

The cleartext and CGM outputs always keep all pictures in one file.

**Result:** the output file exists and the exit code is 0. A failed conversion prints `Error: <message>`
and exits with code 1.

**Links in the SVG:** names, identifiers and links from the CGM are escaped. A hotspot whose first link
starts with `javascript:`, `vbscript:` or `data:` gets `href="#"`, so the link does not run when the
SVG is opened; all links stay listed in its `data-hotspot-links` attribute.
