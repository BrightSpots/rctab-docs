# System Overview

## What RCTab does

RCTab is an open-source application that tabulates ranked choice voting (RCV) contests. It reads cast vote record (CVR) files exported from a voting system, runs the round-by-round RCV count according to the rules the jurisdiction configures, and produces results reports and an audit log.

RCTab is a tabulation component, not a complete voting system. It does not design, mark, scan, print or adjudicate ballots, and it has no voter-facing interface. Those functions are performed by the voting system that produces the CVRs. RCTab has no networking or wireless functions and does not connect to the voting system: CVR files are moved to the RCTab computer on removable media.

RCTab is developed and maintained by the Ranked Choice Voting Resource Center (RCVRC), a nonprofit organization, and its source code is published at [github.com/BrightSpots/rcv](https://github.com/BrightSpots/rcv) under the Mozilla Public License 2.0.

## How RCTab is used

1. Election staff export CVR files from the voting system and copy them to removable media.
2. On a dedicated, offline Windows computer running RCTab, staff load the CVR files and create or open a contest configuration file that records the contest's candidates and tabulation rules.
3. RCTab validates the configuration, reads every CVR and tabulates the contest round by round.
4. RCTab writes the results reports and audit log to an output folder. Each output file is made read-only and its hash is recorded in the audit log.

RCTab supports CVR exports in these formats: NIST Common Data Format, Clear Ballot, Dominion, ES&S, Hart, and a generic CSV format. The formats RCTab reads and writes are described in [Data Formats](data-formats.md). Step-by-step operation is described in [System Operations](operations/index.md) and the User Guide.

!!! note "Screenshot placeholder"
    RCTab main window with a contest configuration loaded.

## Architecture

RCTab is a single Java application built from one in-house module, `network.brightspots.rcv`. It runs in one of two modes:

- **Graphical interface (GUI):** the default. Staff create and edit contest configurations, then validate and tabulate them.
- **Command line (CLI):** tabulates a saved contest configuration without the graphical interface.

Both modes use the same configuration, CVR reading, tabulation and output code. The in-house module is organized into these functional groups:

| Group | Classes | Function |
|---|---|---|
| Entry point and session | `Main`, `TabulatorSession`, `Progress` | Start the application in GUI or CLI mode, and run a tabulation from configuration to finished output. |
| Contest configuration | `RawContestConfig`, `ContestConfig`, `ContestConfigMigration`, `JsonParser` | Read, validate, save and upgrade contest configuration files (JSON). |
| CVR readers | `BaseCvrReader`, `CommonDataFormatReader`, `ClearBallotCvrReader`, `DominionCvrReader`, `StreamingCvrReader` (ES&S), `HartCvrReader`, `CsvCvrReader` | Read each supported CVR format into RCTab's internal representation of a cast vote record. |
| Vote data | `CastVoteRecord`, `CandidateRankingsList`, `CandidatesAtRanking` | Hold each cast vote record's rankings and track which candidate it counts for in each round. |
| Tabulation | `Tabulator`, `RoundTally`, `TallyTransfers`, `Tiebreak` | Count votes round by round, apply overvote, skipped-ranking and other voter error rules, eliminate candidates, elect winners, transfer surplus votes and resolve ties. |
| Output | `OutputWriter` | Write the results reports, including per-precinct and per-batch reports when configured. |
| Integrity and logging | `AuditableFile`, `Logger`, `SecuritySignatureValidation`, `SecurityXmlParsers`, `SecurityConfig` | Make output files read-only and record their hashes, and write the audit and operator logs. |
| Graphical interface | `GuiApplication`, `GuiConfigController`, `GuiTabulateController`, `GuiTiebreakerController`, `GuiContext`, `EditableTableCellInline`, `EditableTableCellPopup` | Provide the screens for editing configurations, tabulating and entering tiebreak choices. |
| Utilities | `FileUtils`, `Utils`, `MemoryManager`, `ApplicationRestarter` | File and folder handling, system checks, and memory sizing, including restarting RCTab with more memory when needed. |

## The Windows computer

RCTab runs on any 64-bit (x64) Windows computer with a version of Windows that Microsoft supports. It does not require a particular manufacturer, model, Windows edition or Windows configuration. Suggested memory is in [Sizing the computer](maintenance.md#sizing-the-computer).

The computer and Windows are not part of RCTab. The jurisdiction provides, secures, updates and maintains them under its own information security policies. The procedures in this TDP ask only that the computer is used only for RCTab, is never connected to a network, and is kept in a locked room when not in use.

Each time RCTab starts, it records the Windows name and version in its operator log, so the platform used is always on record.

## Software inventory

This section identifies every piece of software that makes up RCTab or is used to build and install it, and states where each was obtained.

### RCTab application (written in-house)

All of RCTab's application logic is written in-house by RCVRC.

| Field | Value |
|---|---|
| Product name | RCTab |
| Version | 2.1.1 |
| Manufacturer | Ranked Choice Voting Resource Center (RCVRC) |
| Manufacturer contact | info@rcvresources.org, [rcvresources.org/rctab](https://rcvresources.org/rctab) |
| Type of software | Application logic |
| Election-specific | True |
| Documentation | This TDP; the User Guide; `README.md` and `config_file_documentation.txt`, included with RCTab |
| Source code | [github.com/BrightSpots/rcv](https://github.com/BrightSpots/rcv), Java source in `src/main/java/network/brightspots/rcv` (source code) |
| Distributed components (Windows) | `rctab_v2.1.1_Windows_X64.exe`, the installer (executable code); `rctab_v2.1.1_Windows_X64.zip`, the installable application image (executable code, data) |

The application image contains the RCTab module, the third-party libraries and the Java runtime listed below, linked into a single reduced Java runtime image. It also contains RCTab's documentation (`docs`) and sample CVRs and configurations (`sample_input`, data).

### Third-party software included in RCTab (COTS, unmodified)

RCTab includes the following third-party open-source software. None of it is modified, and none of its default configuration options are changed. All of it is general-purpose software, not election-specific.

| Product name | Version | Manufacturer | Manufacturer contact | Type | Function in RCTab | Documentation |
|---|---|---|---|---|---|---|
| Eclipse Temurin (OpenJDK) Java runtime | 21.0.7 | Eclipse Adoptium | [adoptium.net](https://adoptium.net) | COTS software | Runs RCTab. Included as a reduced runtime containing only the Java modules RCTab needs. | [adoptium.net/docs](https://adoptium.net/docs/) |
| OpenJFX (JavaFX) | 21.0.7 | OpenJFX project (Gluon) | [openjfx.io](https://openjfx.io) | Third-party logic | Graphical interface | [openjfx.io](https://openjfx.io) |
| Apache Commons CLI | 1.9.0 | Apache Software Foundation | [commons.apache.org/proper/commons-cli](https://commons.apache.org/proper/commons-cli/) | Third-party logic | Command-line argument parsing | Project site |
| Apache Commons CSV | 1.14.0 | Apache Software Foundation | [commons.apache.org/proper/commons-csv](https://commons.apache.org/proper/commons-csv/) | Third-party logic | Reading and writing CSV files | Project site |
| Apache POI OOXML | 5.4.1 | Apache Software Foundation | [poi.apache.org](https://poi.apache.org) | Third-party logic | Reading Excel (.xlsx) CVR files | Project site |
| Jackson Core | 2.19.0 | FasterXML | [github.com/FasterXML/jackson-core](https://github.com/FasterXML/jackson-core) | Third-party logic | JSON and XML reading and writing | Project site |
| Jackson Annotations | 2.19.0 | FasterXML | [github.com/FasterXML/jackson-annotations](https://github.com/FasterXML/jackson-annotations) | Third-party logic | Data mapping annotations | Project site |
| Jackson Databind | 2.19.0 | FasterXML | [github.com/FasterXML/jackson-databind](https://github.com/FasterXML/jackson-databind) | Third-party logic | Mapping JSON and XML to Java objects | Project site |
| Jackson Dataformat XML | 2.19.0 | FasterXML | [github.com/FasterXML/jackson-dataformat-xml](https://github.com/FasterXML/jackson-dataformat-xml) | Third-party logic | Reading XML CVR and signature files | Project site |

These libraries depend in turn on other open-source libraries (for example, Apache POI uses Apache Commons libraries, and Jackson Dataformat XML uses the Woodstox XML parser). Each RCTab release publishes the complete list of every library used to build it, with its version and checksums; see [Provenance of procured software](#provenance-of-procured-software).

!!! warning "To do"
    Add the complete list of transitive runtime libraries and versions for v2.1.1, from `./gradlew dependencies --configuration runtimeClasspath` or the release's dependency checksum file.

### Operating system (COTS, unmodified)

RCTab runs on Microsoft Windows, which comes with the computer the jurisdiction provides. It is not distributed with RCTab and is not election-specific.

| Product name | Version | Manufacturer | Manufacturer contact | Type | Documentation |
|---|---|---|---|---|---|
| Microsoft Windows, 64-bit (x64) | Any version supported by Microsoft | Microsoft | [microsoft.com](https://www.microsoft.com) | COTS software | [support.microsoft.com](https://support.microsoft.com) |

### Build and installation software

The following software is used to build RCTab from source and to create its installer. It is used during the [Trusted Build](installation/trusted-build.md) and is not part of the installed application. None of it is election-specific.

| Product name | Version | Manufacturer | Type | Function |
|---|---|---|---|---|
| Eclipse Temurin JDK | 21.0.7 | Eclipse Adoptium | Installation software | Compiles RCTab, builds the reduced runtime image (jlink) and creates the Windows installer (jpackage) |
| Gradle | 8.14 | Gradle Inc. | Installation software | Build automation, run through the Gradle wrapper included in the source code |
| Badass JLink Gradle plugin | 3.1.1 | Beryx | Installation software | Builds the runtime image and installer |
| JavaFX Gradle plugin | 0.0.14 | OpenJFX project | Installation software | Adds JavaFX to the build |
| Checkstyle | 10.23.1 | Checkstyle project | Installation software | Checks source code against RCTab's coding standards |
| SpotBugs and SpotBugs Gradle plugin | 4.9.3 and 6.1.10 | SpotBugs project | Installation software | Static analysis for common coding defects |

## Provenance of procured software

RCVRC declares that every procured software item in RCTab was obtained directly from its manufacturer's official distribution channel:

- **Java libraries**, including JavaFX, are downloaded by the build from Maven Central (repo1.maven.org), the official repository where their maintainers publish them.
- **The Java development kit and runtime** are Eclipse Temurin builds published by Eclipse Adoptium.
- **Gradle** is downloaded from services.gradle.org by the Gradle wrapper.
- **Microsoft Windows** is procured by the jurisdiction, usually with the computer, from the manufacturer or a licensed reseller; see [Procurement of RCTab and COTS Software](installation/procurement.md).

Each RCTab release publishes, for each platform, a dependency checksum file (`rctab_<version>_<platform>.checksums.csv`). It lists every library used to build that release with its SHA-1 and SHA-256 checksums and a link to the checksum Maven Central publishes for the same file, so anyone can confirm that the libraries in RCTab match those published by their maintainers.
