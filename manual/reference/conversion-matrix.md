# Conversion matrix

| Input / Output | Cleartext CGM | Binary CGM | SVG | PDF | PNG | JPEG | TIFF |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Binary CGM** | yes | - | yes | yes | yes | yes | yes |
| **Cleartext CGM** (3) | - | yes | yes | yes | yes | yes | yes |
| **Character CGM** (2) | yes | - | yes | yes | yes | yes | yes |
| **SVG** | yes | yes | - | yes | yes | yes | yes |
| **AI** (1) | - | - | yes | yes | yes | yes | yes |

(1) Best effort. AI files are PostScript based; the result depends on the file.

(2) The ISO/IEC 8632-2 character encoding of older UK and European writers (the UK CGM library, the CAD program, GKS
drivers). It is recognised from the file content and read like a binary CGM, point lists in
incremental mode (chain code) included; only a POLYGON SET in incremental mode is dropped with an
`unsupported` message.

(3) The ISO/IEC 8632-4 clear text encoding as forceCGM writes it and as other writers use it
(the CALS test network files, the plotting library): element names in any letter case, strings in single
or double quotes, points in parentheses or as two bare numbers (`Text 100,200,final,"A"`),
elements over several lines, `%` comments anywhere.

**Not supported:** PDF as input (to SVG or CGM), DWG and DXF, WebP as output. These give
`Unsupported conversion` or `PDF input is not supported` and exit code 1.

An SVG that is not well-formed XML is refused by the native program.
