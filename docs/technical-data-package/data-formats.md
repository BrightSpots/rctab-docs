# Data Formats

RCTab reads cast vote records (CVRs) exported by voting systems and writes results reports and CVR files. This page describes each format RCTab reads and writes.

- **Inputs** use the NIST Cast Vote Records Common Data Format (CDF), a public, non-proprietary standard, or the export formats defined by voting system manufacturers. This page describes how RCTab implements the CDF and what RCTab reads from each manufacturer format.
- **Outputs** use the CDF where one exists (CVR export) and otherwise use formats defined by RCTab. This page is the specification for those RCTab-defined formats.

The audit log is described separately in [Audit Log](security/audit-log.md).

## CVR input formats

Each CVR source in a contest configuration names its format (the `provider` setting) and the file or folder to read.

| Format | `provider` value | What RCTab reads |
|---|---|---|
| NIST CVR Common Data Format | `cdf` | One CVR report file, XML (`.xml`) or JSON (`.json`). See [How RCTab implements the NIST CVR CDF](#how-rctab-implements-the-nist-cvr-cdf). |
| Clear Ballot | `clearBallot` | One Clear Ballot CVR export file (`.csv`). The header row identifies each choice column as a candidate and rank; each following row is one CVR. |
| Dominion | `dominion` | A Dominion export folder containing `CvrExport.json` (or numbered files `CvrExport_1.json`, `CvrExport_2.json` and so on), `CandidateManifest.json`, `ContestManifest.json`, `PrecinctManifest.json` and `PrecinctPortionManifest.json`. |
| ES&S | `ess` | One ES&S CVR export file (`.xlsx`). The configuration gives the column of the first ranking, the row of the first CVR, and optionally the CVR ID and precinct columns. |
| Hart | `hart` | A folder of Hart CVR files (`.xml`), one file per CVR. Files ending in `.sig.xml` are signature files and are not read as CVRs. |
| Generic CSV | `genericCsv` | One CSV file (`.csv`) in the format described under [Generic CSV input format](#generic-csv-input-format). |

The manufacturer formats (Clear Ballot, Dominion, ES&S, Hart) are defined and documented by their manufacturers. RCTab reads them as exported, without changes. The contest configuration settings for each format are described in the User Guide and in `config_file_documentation.txt`, which is included with RCTab.

!!! warning "To do"
    Confirm, for each manufacturer format, the voting system versions whose exports RCTab v2.1.1 has been tested with.

### Generic CSV input format

The generic CSV format lets a jurisdiction provide CVRs from any source that can produce a simple spreadsheet. RCTab reads it as follows:

- The file is comma-separated text with one row per CVR.
- A header row gives one candidate name per ranking column, starting at the configured first ranking column.
- In each CVR row, the cell under a candidate holds the rank the voter gave that candidate (`1`, `2`, `3` and so on). A blank cell means the voter did not rank that candidate. Any other non-numeric value is an error and stops the read.
- A column whose header matches the configured undeclared write-in label holds rankings for undeclared write-ins.
- Optional columns, set in the configuration, give each CVR's ID, precinct and batch. A blank precinct or batch cell is reported as `no precinct id` or `no batch id`.

## How RCTab implements the NIST CVR CDF

RCTab reads and writes CVRs in the format defined by NIST SP 1500-103, *Cast Vote Records Common Data Format Specification*, in both its XML and JSON forms. RCTab uses the elements and attributes listed below and ignores all others. RCTab does not use or require any extensions to the CDF.

### Reading CDF files

**Finding the contest.** Each CDF source in the configuration names a contest ID. RCTab tabulates the `Contest` element, under `Election`, whose `Name` equals that contest ID. If no contest matches, RCTab reports an error and stops.

**Elements and attributes used:**

| Element | Attributes used | How RCTab uses them |
|---|---|---|
| `CastVoteRecordReport` | `CVR`, `Election`, `GpUnit` | The report's CVRs, election definition and geopolitical units. In XML files, `ReportGeneratingDeviceIds`, `ReportingDevice` and `Party` must also be present, although RCTab does not use their contents. |
| `Election` | `Contest`, `Candidate` | Contest definitions and candidates. Candidates are collected from every `Election` in the report. |
| `Candidate` | ID (`ObjectId` in XML, `@id` in JSON), `Name` | The candidate's name is the name RCTab uses in tabulation and reports. |
| `Contest` | `Name`, ID, `ContestSelection` | Identifies the contest to tabulate and its selections. |
| `ContestSelection` | ID, `CandidateIds`, `IsWriteIn` | Links a selection to a candidate. If `IsWriteIn` is `true`, the selection is counted as an undeclared write-in. If a selection lists more than one candidate, RCTab uses the first and logs a warning. |
| `GpUnit` | ID, `Name` | The `Name` of the unit a CVR refers to is used as the CVR's precinct. |
| `CVR` | `CurrentSnapshotId`, `CVRSnapshot`, `BallotStyleUnitId`, `BatchSequenceId`, `UniqueId` (XML) or `BallotPrePrintedId` (JSON) | RCTab reads only the snapshot named by `CurrentSnapshotId`. `BallotStyleUnitId` gives the precinct, `BatchSequenceId` the batch, and the ID is recorded as the vendor's CVR ID. |
| `CVRSnapshot` | ID, `CVRContest` | The contests on the CVR. Only the `CVRContest` whose `ContestId` matches the contest being tabulated is read. A CVR without that contest is skipped. |
| `CVRContestSelection` | `ContestSelectionId`, `Rank`, `SelectionPosition`, `Status` | Each selection is one candidate ranked by the voter. If `Rank` is present on the selection it is used; otherwise the ranks come from its `SelectionPosition` elements. In XML files, a selection with `Status` `needs-adjudication` is skipped. |
| `SelectionPosition` | `Rank`, `HasIndication`, `IsAllocable`, `CVRWriteIn` | Each position gives one rank for the selection. Positions with `HasIndication` or `IsAllocable` equal to `no` are ignored. A position with a `CVRWriteIn` is counted as an undeclared write-in. |

**Constraints:**

- IDs of `Candidate`, `ContestSelection` and `GpUnit` elements must be unique. A duplicate ID is an error.
- Every reference must resolve: each `ContestSelectionId`, `CandidateIds` entry and `BallotStyleUnitId` must match an element in the file. An unresolved reference is an error.
- Every counted selection must have a whole-number `Rank`, on the selection or on its `SelectionPosition`.
- If the configuration sets an overvote label, a candidate whose `Name` equals that label is treated as an overvote at that rank.

When reading fails because of an error, RCTab logs the cause and does not tabulate.

### Writing CDF files

RCTab writes a CDF CVR report in JSON when the configuration's **Generate CDF JSON** option is on, and when a user converts CVRs to CDF without tabulating. The file is named `<timestamp>_cdf_cvr.json`; see [Output file names and locations](#output-file-names-and-locations).

RCTab writes one `CastVoteRecordReport` with:

- `Version` `1.0.0`, `GeneratedDate` (the date and time of the run, in ISO 8601 with time zone offset), and one `ReportingDevice` with ID `rd-001` listed in `ReportGeneratingDeviceIds`.
- One `Election` (ID `election-001`) with its `Candidate` list and one `CandidateContest` (ID `contest-001`) whose `ContestSelection` elements each reference one candidate.
- `GpUnit` elements: one for the election jurisdiction (ID `gpu-election`, `Type` `other`, `OtherType` `Election Scope Jurisdiction`) and one of `Type` `precinct` for each precinct found in the CVRs.
- One `CVR` element per CVR read, with `BallotPrePrintedId`, `ElectionId`, `BallotStyleUnitId` (its precinct, when known) and these snapshots:
    - an `original` snapshot holding the voter's rankings as read; and
    - when the file is written after tabulation, one `interpreted` snapshot per round, recording for each selection whether it counted toward that candidate in that round (`IsAllocable` `yes` or `no`) and the votes it contributed (`NumberVotes`, with `FractionalVotes` when a surplus transfer gives a fraction of a vote).
- `CurrentSnapshotId` pointing to the snapshot for the final round.

Each `SelectionPosition` has `HasIndication` `yes` and the `Rank` the voter gave. If a voter ranked the same candidate more than once, only the first ranking is marked allocable. Writing is limited to the one contest being tabulated, and IDs are fixed values within each file, not identifiers shared with the source voting system.

## Output file names and locations

Each tabulation writes its files to a new folder named `<timestamp> Results`, inside the output folder set in the contest configuration. `<timestamp>` is the date and time the run started, in the form `yyyy-MM-dd_HH-mm`. Every file name starts with the same timestamp. In a sequential multi-seat contest, each seat's files also carry the seat number.

| File | Written | Format |
|---|---|---|
| `<timestamp>_summary_report.csv` | Every tabulation | [Results report CSV](#results-report-csv) |
| `<timestamp>_detailed_report.csv` | Every tabulation | [Results report CSV](#results-report-csv) |
| `<timestamp>_detailed_report.json` | Every tabulation | [Results report JSON](#results-report-json) |
| `<timestamp>_rctab_cvr.csv` | Every tabulation | [RCTab CVR CSV](#rctab-cvr-csv) |
| `<timestamp>_cdf_cvr.json` | When Generate CDF JSON is on, or when converting to CDF | [Writing CDF files](#writing-cdf-files) |
| `Log\<timestamp>_audit_<n>.log` | Every tabulation | [Audit Log](security/audit-log.md) |

When tabulation by precinct or by batch is turned on, RCTab also writes a detailed report CSV and JSON for each precinct or batch, in a subfolder named `Tabulate by Precinct` or `Tabulate by Batch`. These files are named `<timestamp>_<precinct or batch ID>_<precinct|batch>_detailed_report.csv` (and `.json`), with characters that are not allowed in file names replaced.

When each output file is complete, RCTab makes it read-only, records its hash in the audit log and writes the hash to a `.hash` file in a `Checksums` subfolder; see [Software and Data Integrity](security/software-and-data-integrity.md#output-files-and-audit-logs).

## Results report CSV

The summary report and the detailed report are comma-separated text files in CSV Format Version 2. The detailed report has the same layout as the summary report plus rows that break down inactive ballots by reason. The User Guide shows an annotated example of the detailed report.

Rows appear in this order:

1. **Contest Information**, one item per row: `Generated By` (RCTab and its version), `Generated At` (ISO 8601 date and time with time zone offset), `CSV Format Version`, `Type of Election` (`Single-Winner` or `Multi-Winner`), `Contest`, `Jurisdiction`, `Office`, `Date`, `Winner(s)` in the order elected, then `Final Threshold`. In a precinct or batch report, the precinct or batch ID replaces `Final Threshold`.
2. **Contest Summary**: `Number to be Elected`, `Number of Candidates`, `Total Number of Ballots` and `Number of Undervotes (No Rankings)`.
3. **Round table.** A header row (`Rounds`, then three columns per round: `Round N Votes`, `% of vote`, `transfer`), followed by:
    - `Eliminated` and `Elected`: the candidates eliminated or elected in each round, separated by semicolons.
    - One row per candidate: the candidate's votes in each round, percentage of the vote, and the votes transferred to or from the candidate going into the next round. Percentages are truncated, not rounded, to two decimal places.
    - `Active Ballots` in each round.
    - `Current Round Threshold`: the winning threshold in each round (not in precinct or batch reports).
    - Detailed report only: inactive ballots in each round by reason: `Inactive Ballots by Overvotes`, `Inactive Ballots by Skipped Rankings`, `Inactive Ballots by Exhausted Choices` and `Inactive Ballots by Repeated Rankings`.
    - `Inactive Ballots Total` in each round, excluding ballots with no rankings, which are reported as undervotes.
    - `Residual surplus`, when the final round has one (not in precinct or batch reports), and `Final Round Surplus`, in contests that transfer surplus votes.
4. **Footnotes**, when they apply: `*` marks a candidate elected or eliminated by a tiebreak ("Tie resolved in accordance with election law"). `†` marks rows in a precinct or batch report whose elect and eliminate decisions come from the full contest.

Vote counts may contain decimals in contests that transfer fractional surplus votes.

## Results report JSON

The detailed report JSON (JSON Format Version 2) holds the same results in a form for other software to read. It is one JSON object:

| Key | Contents |
|---|---|
| `jsonFormatVersion` | `"2"` |
| `config` | `generatedBy`, `generatedAt`, `contest`, `jurisdiction`, `office`, `date`, and in a precinct or batch report, `precinct` or `batch` with its ID |
| `summary` | `finalThreshold`, `numWinners`, `numCandidates`, `totalNumBallots`, `undervotes` |
| `results` | One object per round, described below |

Each round object contains:

| Key | Contents |
|---|---|
| `round` | Round number, starting at 1 |
| `tally` | Each candidate's name and votes in the round |
| `tallyResults` | One object per candidate elected or eliminated in the round, with `elected` or `eliminated` set to the candidate's name and `transfers` giving the votes moved from that candidate going into the next round: to each other candidate, to `exhausted` (ballots with no continuing candidate ranked), or to `residual surplus` |
| `threshold` | The winning threshold in the round |
| `inactiveBallots` | Inactive ballots by reason: `overvotes`, `skippedRankings`, `exhaustedChoices`, `repeatedRankings`, plus `finalRoundSurplus` in the final round of contests that transfer surplus votes |

## RCTab CVR CSV

During every tabulation, RCTab writes every CVR it read, from all sources, to one CSV file in a single simple format. Election staff and auditors can use it to compare RCTab's reading of the CVRs against the voting system's records.

Columns, in order:

| Column | Contents |
|---|---|
| `Source Filepath` | The CVR file or folder the record was read from |
| `CVR Provider` | The format of that source |
| `Contest Id` | The contest ID from the source |
| `RCTab CVR Id` | The ID RCTab assigned to the record |
| `Tabulator Id` | The tabulator ID from the source, when the format provides one |
| `Batch Id` | The batch, when known |
| `Vendor Id` | The CVR's own ID in the source, when the format provides one |
| `Precinct` | The precinct, when known |
| `Precinct Portion` | The precinct portion, when the format provides one |
| `Rank 1` … `Rank N` | One column per ranking. N is the maximum number of rankings allowed, or the number of declared candidates when rankings are unlimited. |

Each rank cell holds the name of the candidate ranked there; `undervote` if nothing was ranked; `overvote` for a ranking marked as an overvote in the source; or the source's undeclared write-in label. When a voter ranked more than one candidate at the same rank, each candidate's name appears on its own line within the cell.

!!! warning "To do"
    Confirm what `RCTab CVR Id` contains for each CVR format.
