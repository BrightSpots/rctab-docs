# Audit Log

RCTab records what it does in logs that election staff, auditors and test laboratories can read with any text editor. This page describes each log, where it is written, what it records, its format and how it is protected. How to use the logs in an audit is described in [Auditing RCTab Results](../auditing.md).

## Logs RCTab keeps

| Log | Contents | Location and name |
|---|---|---|
| **Audit log** | A complete record of one tabulation, including how every CVR was counted in every round | In the tabulation's results folder: `<timestamp> Results\Log\<timestamp>_audit_0.log` |
| **Operator log** | Every message shown to the user, across all sessions, plus the hashes of finished audit log files | The folder RCTab is started from: `rcv_0.log` and `rcv_1.log` |
| **On-screen log** | The messages shown in the log panel at the bottom of the RCTab window | Not saved separately; the same messages are in the operator log |

Windows also keeps its own event logs, viewable in the Windows Event Viewer.

`<timestamp>` is the date and time the tabulation started, in the form `yyyy-MM-dd_HH-mm`. It is the same timestamp used in the names of the tabulation's output files; see [Data Formats](../data-formats.md#output-file-names-and-locations).

### Audit log

RCTab starts a new audit log each time a user tabulates a contest. Each audit log file is limited to 50 MB. When a file reaches that size, RCTab renames the existing files, increasing each number by one (`_audit_0.log` becomes `_audit_1.log`, and so on), and continues in a new `_audit_0.log`. A tabulation can therefore produce several audit log files, of which `_audit_0.log` holds the most recent entries. Up to 1,000 files are kept per tabulation. Keep every audit log file from a tabulation.

The audit log records, in order:

1. The computer name, the Windows user name, the operator name entered by the user, and the path of the contest configuration file.
2. The full contents of the contest configuration file.
3. For each CVR source: its SHA-512 hash, the number of CVRs read, and any problems found.
4. The candidates and the votes each received in each round, the winning threshold, eliminations, tie-breaks, winners and surplus transfers.
5. For every CVR in every round, the candidate it counted for or the reason it became inactive.
6. The path and SHA-512 hash of each output file written.
7. Any warnings and errors, including the errors that stopped a tabulation.

### Operator log

The operator log is written to the folder RCTab is started from. It records every informational, warning and error message RCTab shows the user, for every session, including configuration loads and saves, ballot count checks, and tabulation summaries. It does not contain the per-CVR round records, which are only in the audit log. Each operator log file is limited to 50 MB; RCTab keeps two files, `rcv_0.log` (most recent) and `rcv_1.log`, and discards older entries once both are full.

!!! warning "To do"
    State the exact folder the operator log is written to for the v2.1.1 installation method.

## Log format

Both logs are plain text files encoded in UTF-8. Each entry starts on a new line in this form:

```
<date> <time> <time zone> <level>: <message>
```

For example:

```
2026-11-03 21:15:08 EST INFO: Operator name: J. Smith
```

| Part | Format |
|---|---|
| `<date> <time> <time zone>` | When the entry was written: `yyyy-MM-dd HH:mm:ss` and the time zone abbreviation of the computer's clock |
| `<level>` | `SEVERE`, `WARNING`, `INFO` or `AUDIT` (described below) |
| `<message>` | The text of the entry. A message can continue onto following lines; every line that does not begin with a date and time belongs to the entry above it. |

| Level | Meaning | Written to |
|---|---|---|
| `SEVERE` | An error. RCTab stops the operation in progress. | Audit log (during a tabulation), operator log, on-screen log |
| `WARNING` | A problem that does not stop the operation, but that the user should review | Audit log (during a tabulation), operator log, on-screen log |
| `INFO` | Information about the operation in progress | Audit log (during a tabulation), operator log, on-screen log |
| `AUDIT` | Detailed audit records: configuration file contents, per-CVR round records, per-file hashes within a CVR folder, and memory statistics | Audit log only |

The full list of `SEVERE`, `WARNING` and `INFO` messages, with their meanings and what to do about them, is in [Errors, Messages and Recovery](../operations/errors-and-recovery.md).

### Audit records

These entries have fixed forms so that software can parse them.

**Session identification** (`INFO`):

```
Computer machine name: <name>
Computer user name: <Windows user>
Operator name: <operator name entered>
Config file: <path>
```

**Configuration contents** (`AUDIT`): the line `Begin config file contents:`, then one entry per line of the configuration file, then `End config file contents.`

**CVR source hashes** (`INFO`, with per-file hashes as `AUDIT`). `<n>` is the source's position in the configuration, starting at 1:

```
CVR Source <n> | File hash (SHA-512) of <path>: <hash>
CVR Source <n> | Folder hash (SHA-512) of <path>: <hash>
CVR Source <n> | File hash (SHA-512) of <path within folder>: <hash>
```

The method used to compute a folder hash is described in [Software and Data Integrity](software-and-data-integrity.md#input-cvrs) and is also written into the log.

**Per-CVR round records** (`AUDIT`), one for each CVR in each round in which it is counted, transferred or becomes inactive:

```
[Round] <round> [CVR] <CVR ID> [counted for] <candidate>
[Round] <round> [CVR] <CVR ID> [transferred to] <candidate>
[Round] <round> [CVR] <CVR ID> [became inactive] <reason>
```

- `[counted for]` is used in round 1, `[transferred to]` in later rounds.
- `<CVR ID>` is RCTab's ID for the CVR, the same value as the `RCTab CVR Id` column of the [RCTab CVR CSV](../data-formats.md#rctab-cvr-csv).
- `<reason>` is one of `Inactive Ballots by Overvotes`, `Inactive Ballots by Skipped Rankings`, `Inactive Ballots by Exhausted Choices`, `Inactive Ballots by Repeated Rankings` or `Did Not Rank Any Candidates`, sometimes followed by more detail.
- When the CVR carries less than one full vote, after a surplus transfer, the record ends with ` [value] <fraction of a vote>`.

**Output file hashes** (`INFO`):

```
File <path> written with hash <SHA-512 hash>
```

## Voter privacy

The logs contain no information that identifies a voter. They record CVRs only by the IDs in the voting system's export and the rankings they contain.

## Protection of the logs

Each audit log file is protected in the same way as RCTab's other output files: when the tabulation ends, RCTab makes the file read-only, writes its SHA-512 hash to the operator log, and writes a `.hash` file in `Log\Log Checksums`. See [Software and Data Integrity](software-and-data-integrity.md#output-files-and-audit-logs), including the limits of these protections, and [Access Control](access-control.md).

The operator log is not made read-only, because RCTab keeps adding to it. Copy it to the election record at the end of each use.

## Viewing and exporting logs

Logs can be opened at any time, including while RCTab is running, with any text editor. In the on-screen log, select one or more messages and right-click to copy them. To export logs, copy the files to prepared removable media; see [Media Transport and Record Storage](../operations/media-transport-and-storage.md).
