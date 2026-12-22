# Exit codes and messages

| Code | Meaning |
|---|---|
| 0 | Success; for reports, no issues |
| 1 | Runtime error (`Error: <message>`), or the caller is not granted (nothing printed) |
| 2 | Usage error (`forceCGM: error: ...`), option not available in this build, or a report with issues |

| Message | Cause |
|---|---|
| `Error: [Errno 2] No such file or directory: ...` | The input file does not exist |
| `Error: Unsupported conversion: .x -> .y` | The matrix has no path; see [Conversion matrix](conversion-matrix.md) |
| `Error: PDF input is not supported. ...` | PDF cannot be read |
| `forceCGM: <option> is not available in this build` | The option value is not supported, for example `--dpi 0` or `--quality 0`; use a value in the range |
| `FAILED: <name> (<reason>)` | One file of a folder run failed; the others are done |
