# Check a CGM file

**Goal:** find unknown commands and rule violations in a CGM file without converting it.

1. Run `forceCGM figure.cgm --validate`. It lists unknown commands, unsupported precision or colour cases
   and reader messages.
2. To check against a rule set, run `forceCGM figure.cgm --profile s1000d6`
   (or `s1000d5`, `webcgm21`, `ata-ispec2200`).
3. For machine-readable output, add `--json`.

`--validate` works on single files only.

**Result:** exit code 0 means no issues, 2 means issues were found, 1 means an error.
