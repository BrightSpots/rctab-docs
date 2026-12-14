# Change Notes (v1.3.1 to v2.1.1)

Changes to RCTab between v1.3.1 and v2.1.1, the version submitted for testing.

## Summary

v2.0 is the first major release after v1.3.1. It adds vendor-neutral candidate aliases, new and more detailed results files, read-only output files with SHA-512 hashes, tabulation by batch, more tabulation options and a reworked interface. v2.0.1 and v2.1.0 add features and fixes on top of v2.0. v2.1.1 adds the changes made while preparing RCTab for VVSG 2.0 testing.

Most changes were made at the request of jurisdictions and election officials using RCTab, or to support additional voting system vendors' CVR formats. The changes in v2.1.1 respond to VVSG 2.0 requirements.

| Version | Date | Notes |
| --- | --- | --- |
| v1.3.1 | April 2023 | [Release](https://github.com/BrightSpots/rcv/releases/tag/v1.3.1) |
| v2.0.0 | September 2025 | Replaced by v2.0.1. |
| v2.0.1 | December 17, 2025 | [Release notes](https://github.com/BrightSpots/rcv/releases/tag/v2.0.1) cover all of v2.0. |
| v2.1.0 | July 7, 2026 | [Release notes](https://github.com/BrightSpots/rcv/releases/tag/v2.1.0) |
| v2.1.1 | In development | Version submitted for testing. Changes below are on the `develop` branch. |

## v2.0.1
The changes in v2.0.1 are listed in the [v2.0.1 release notes](https://github.com/BrightSpots/rcv/releases/tag/v2.0.1), which cover everything since v1.3.1.

## v2.1.0

The changes in v2.1.0 are listed in the [v2.1.0 release notes](https://github.com/BrightSpots/rcv/releases/tag/v2.1.0).

## v2.1.1

Changes made while preparing RCTab for VVSG 2.0 testing. These are on the `develop` branch and will be in the v2.1.1 release.

- **Input files are hashed in the audit log** ([#1009](https://github.com/BrightSpots/rcv/issues/1009)). Before reading each CVR source, RCTab records its SHA-512 hash in the audit log with its full path. For a folder of CVR files, RCTab logs a hash of the folder and the hash of each file in it. See [Audit log](auditing.md).
- **Results files show when they were generated** ([#1010](https://github.com/BrightSpots/rcv/issues/1010)). The summary and detailed reports now include `Generated At` (CSV) and `generatedAt` (JSON), the same time as in the file names. The CSV and JSON format versions are now 2. See [Data Formats](data-formats.md).
- **Method length limit** ([#1011](https://github.com/BrightSpots/rcv/issues/1011)). The two methods longer than 180 lines were split up, and the build now rejects any method longer than 180 lines.
- **Running out of memory** ([#1012](https://github.com/BrightSpots/rcv/issues/1012)). If RCTab runs out of memory while reading CVRs, it stops reading, logs the problem and suggests increasing RCTab's memory from the Tools menu.

## Changes to the documentation

This TDP completely replaces the previous RCTab TDP. It is organized around the documentation requirements of VVSG 2.0, which the [Requirements Crosswalk](requirements-crosswalk.md) maps to pages. The previous TDP is kept in this repository's `docs/tdp` folder for reference. The User Guide was rewritten for v2.0 and is published on Read the Docs.

## Testing of these changes

Every change above went through RCTab's development process: review by a trusted developer and automated tests on each pull request. See [Development, Testing and Quality Assurance](development-and-quality-assurance.md).
