# First conversion

**Goal:** get a CGM figure converted.

**Prerequisite:** forceCGM is [installed](install.md), and a force app that uses it is installed and licensed.

1. Open your force app.
2. Open or publish data that holds a CGM figure.

**Result:** the app shows or writes the figure. It started forceCGM for you.

forceCGM does not convert when you start it from a terminal, a script or a file manager: it exits with code 1
and prints nothing. See [Use from a partner app](app-lock.md).

## The command a granted program runs

The output type comes from the extension of the output file.

```text
forceCGM figure.cgm figure.svg
forceCGM figure.cgm figure.pdf
forceCGM figure.cgm figure.png --dpi 300
forceCGM figure.cgm figure.txt --cleartext
```

Next: [Convert a CGM file](../tasks/convert-cgm.md), [Convert a folder](../tasks/batch.md).
