# Troubleshooting

**The command prints nothing and the exit code is 1.**
The caller is not granted. Start `forceCGM` from a force app, and check that `grants/force-suite.json` is
next to the exe and not expired. See [Use from a partner app](../getting-started/app-lock.md).

**`--version` works but a conversion does not.** Same cause.

**`forceCGM: error: ...`, exit code 2.** An option is wrong. Run `forceCGM --help`. Abbreviations such as
`--qual` are accepted.

**An element is missing in the SVG.** Run `forceCGM figure.cgm --validate`. Unknown commands are listed.

**An ATA figure shows nothing in my viewer.** Tile arrays are the cause. Convert without `--raw`.

**The help text has the wrong width.** Set `COLUMNS` to the width you want.
