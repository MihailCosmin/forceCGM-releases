# Introduction

forceCGM is a command line tool. It reads and writes Computer Graphics Metafile (CGM) files, binary and
cleartext (ISO/IEC 8632; character-encoded files are read too), and converts between CGM, SVG, PDF, PNG, JPEG and TIFF. It has no window.

Use it to:

- turn CGM figures from S1000D and ATA iSpec 2200 data into SVG, PDF or raster images;
- turn SVG drawings into binary or cleartext CGM;
- convert a whole folder in one command;
- check a CGM file against S1000D, WebCGM 2.1 or ATA iSpec 2200 rules.

The program is `forceCGM.exe` (Windows) or `forceCGM` (Linux). It is one native file with no other
runtime. Other force apps (forceViewer, forceCSDB, forcePublisher and others) call it for their own CGM work;
see [Use from a partner app](getting-started/app-lock.md).

You do not run forceCGM yourself: a force app runs it for you. The commands in this manual are what such a
program starts. Typed in a plain terminal, a conversion does nothing (see
[Use from a partner app](getting-started/app-lock.md)).

Copyright (c) 2026 MIHAIL-COSMIN MUNTEANU S.R.L. and its licensors. All rights reserved. See [Licence and copyright](reference/licence.md).
