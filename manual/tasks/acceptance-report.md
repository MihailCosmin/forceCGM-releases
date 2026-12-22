# Make an acceptance report

**Goal:** get one report for all CGM files of a folder, for a customer or a release check.

1. Run `forceCGM --acceptance-report <folder>`.
2. Optional: add `--profile <name>` to include the profile findings.
3. Optional: add `--json` for JSON, and `-o report.json` to write to a file instead of the terminal.

The report covers: parse and conversion success, unknown commands, profile findings, counts of hotspots,
layers and applicability, and PDF and PNG output checks of every file.

**Result:** the report. Exit code 0 when there are no issues, 2 when there are.
