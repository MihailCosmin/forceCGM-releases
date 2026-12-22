# Convert SVG to CGM

**Goal:** write a binary or cleartext CGM from an SVG drawing.

1. Run `forceCGM drawing.svg figure.cgm` for binary CGM.
2. For cleartext CGM, add `--cleartext` or use a `.txt` output.
3. For S1000D, WebCGM or ATA iSpec 2200 data, add `--profile <name>` (see [Export profiles](../reference/profiles.md)).
4. To also write the hotspots as JSON, add `--hotspot-manifest`. The file is `<name>.hotspots.json`.

The profile sets the metafile version and element list, the description tokens and the `grobject`
hotspots. It encodes embedded raster images as CELL ARRAY (or tile arrays for ATA iSpec 2200) and checks
the SVG input.

Shapes styled by the rules of a `<style>` element (`rect{fill:red}`, `.st0{stroke:#000}`, `#id{...}`) keep their
style, as the illustration tool and the reference editor write it. Selectors with combinators (`g > rect`), pseudo-classes or attribute
tests are ignored.

A rectangle that fills the whole page as the first thing drawn (solid fill, no outline) becomes the CGM's
background colour, not a rectangle. An SVG that forceCGM wrote from a CGM converts back to the same CGM: a
CGM can go to SVG and back many times without its drawing, page size or text size moving.

Other direct conversions from SVG: PDF, PNG, JPEG, TIFF (`forceCGM drawing.svg drawing.pdf`).

**Result:** the CGM file exists. With a profile, the file is validated after export.
