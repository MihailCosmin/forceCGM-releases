# forceCGM

forceCGM converts and checks CGM (Computer Graphics Metafile, ISO/IEC 8632) technical illustrations. It is a
component of the force applications: they start it to show, convert and publish CGM figures. It has no window,
and it does not run when you start it yourself.

- CGM (binary, clear text, character encoding) to SVG, PDF, PNG, JPEG, TIFF and clear-text CGM
- SVG to CGM, AI to SVG (best effort), whole folders in one call
- Checks against S1000D, WebCGM 2.1 and ATA iSpec 2200 rules, acceptance reports, hotspot manifests

## System requirements

- Windows, 64-bit (x64). No other runtime.
- A force application that uses forceCGM, with a valid licence for that application.
- Linux packages are not published yet.

## Install

Install it with forceInstaller, or download the MSI or the portable ZIP from
[Releases](https://github.com/MihailCosmin/forceCGM-releases/releases). `SHA256SUMS.txt` holds the checksums;
the MSI and the program are signed.

## Documentation

- [User manual](manual/README.md)
- [Changelog](CHANGELOG.md)
- [Licence](LICENSE.txt): proprietary. The licences of the open-source components are in the `3rd` folder of
  every package.

## Support and security

- Problems and feature requests: [open an issue](https://github.com/MihailCosmin/forceCGM-releases/issues/new/choose).
  Do not attach confidential drawings: issues are public.
- Private questions: support@forceips.com or https://forceips.com
- Security problems: see [SECURITY.md](SECURITY.md). Security fixes for at least 5 years from the release date
  of each version.

Copyright (c) 2026 MIHAIL-COSMIN MUNTEANU S.R.L. and its licensors. All rights reserved.
