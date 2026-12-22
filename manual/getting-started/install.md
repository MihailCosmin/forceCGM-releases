# Install

**Goal:** get `forceCGM` running on your computer.

## Windows

1. Install it with **forceInstaller**, or run `forcecgm-<version>-windows-x64.msi`.
   For a silent install use `msiexec /i forcecgm-<version>-windows-x64.msi /passive /norestart`.
2. The program is in `C:\Program Files\forceIPS\forceCGM\forceCGM.exe`.
3. Alternative: unpack `forcecgm-<version>-windows-x64-portable.zip` into any folder.

## Linux

Linux packages are not part of every release; see the release's files.

1. Unpack the archive, or install the `.deb`.
2. Run `forceCGM --version`.

## Check the install

1. Open a terminal.
2. Run `forceCGM --version`.

**Result:** the version, such as `forceCGM 1.0.3 (protected build)`, then the copyright line
(version 1.0.2 and earlier print only the version).

The release folder holds `forceCGM.exe`, `grants/force-suite.json`, `3rd/` (licence texts) and
`LICENSE.txt`. Keep them together. No Python is needed.

> `forceCGM.exe` is app locked: it converts only when a force app starts it. See
> [Use from a partner app](app-lock.md). `--version` and `--help` always work.
