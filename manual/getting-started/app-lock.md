# Use from a partner app (app lock)

forceCGM is **app locked**. It converts only when a program named in a signed *app grant* starts it.
There is no free build and no machine licence for forceCGM itself.

- Every release holds the suite grant `grants/force-suite.json`. It names all force apps
  (forceViewer, forcePublisher, forceCSDB and the others).
- A force app that needs a machine licence must have it on the same computer.
- On Linux, the force app needs its `<exe>.forcesig` file next to it.
- A partner app can drop its own grant file in `grants/` next to `forceCGM.exe`, or in
  `%PROGRAMDATA%\forcelicenses\grants`.
- forceLicenseManager issues the grants.

If the caller is not granted, `forceCGM.exe` exits with code 1 and **prints nothing**.
This is the usual reason why a command typed in a plain terminal does nothing.
`--version` and `--help` are answered in every case.

**Calling it from your own program:** start `forceCGM` as a child process with the arguments in
[Command line options](../reference/cli.md), read the exit code ([Exit codes](../reference/exit-codes.md)),
and read the JSON of `--validate --json` for reports.
