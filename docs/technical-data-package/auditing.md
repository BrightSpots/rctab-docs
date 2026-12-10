# Auditing RCTab Results

This page describes the audits RCTab supports, the records RCTab provides for them, and how to check that ballots were tabulated correctly, including by counting the RCV rounds by hand.

## Audits RCTab supports

| Audit | What it confirms | RCTab records used |
|---|---|---|
| Records check | That RCTab tabulated the intended CVRs with the approved rules, and that its results files are unchanged | Audit log (configuration contents, CVR source hashes, output file hashes), `.hash` files |
| CVR reading check | That RCTab read each ballot's rankings as the voting system recorded them | RCTab CVR file (`rctab_cvr.csv`), per-CVR round records in the audit log |
| Round-by-round hand count | That the round-by-round results are correct, by counting the paper ballots by hand round by round | Detailed report (`detailed_report.csv`) |
| Precinct or batch hand count | That the results for one precinct or batch of ballots are correct, by hand counting only that precinct or batch | Precinct or batch detailed reports, written when **Tabulate by Precinct** or **Tabulate by Batch** is on |
| Ballot-level check | How an individual ballot was counted in every round | Per-CVR round records in the audit log, RCTab CVR file |
| Independent re-tabulation | That another tabulator, or RCTab on another computer, produces the same results from the same CVRs | CDF CVR file (`cdf_cvr.json`) or RCTab CVR file, and the configuration contents in the audit log |

Which audits are required, and how ballots are sampled, are set by the jurisdiction's law. The formats of all these records are described in [Data Formats](data-formats.md) and [Audit Log](security/audit-log.md).

## Checking the records

For each tabulation being audited:

1. **Results files.** Check each results file's SHA-512 hash against the hash recorded outside the RCTab computer at the time of tabulation, as described in [Verifying a file's hash](security/software-and-data-integrity.md#verifying-a-files-hash).
2. **Rules.** Compare the configuration contents recorded in the audit log with the rules approved for the contest.
3. **Inputs.** Compare the CVR source hashes recorded in the audit log with hashes of the CVR exports taken on the voting system.
4. **Ballot counts.** Compare the total number of ballots in the summary report with the voting system's count of ballots cast in the contest.

## Checking how RCTab read the CVRs

The RCTab CVR file lists every CVR RCTab read, with the CVR's ID in the voting system and its rankings as RCTab interpreted them, one row per ballot (see [RCTab CVR CSV](data-formats.md#rctab-cvr-csv)).

1. Select ballots for review, by the method the jurisdiction's law requires.
2. For each ballot, find its row in the RCTab CVR file by its voting system ID (the `Vendor Id` column, or the voting system's ID in its source file).
3. Compare the rankings in the row with the paper ballot, applying the jurisdiction's rules for voter intent.
4. To see how the ballot was counted in each round, search the audit log for its RCTab CVR ID. The per-CVR round records show the candidate it counted for, or why it became inactive, in every round.

## Counting the RCV rounds by hand

A hand count of the RCV rounds checks RCTab's round-by-round results directly against the paper ballots. RCVRC publishes toolkits that give complete instructions, roles, tally sheets and a tabulation workbook for hand counting RCV contests:

- [Single-Winner RCV Hand Count Toolkit](https://www.rcvresources.org/sw-hand-count-toolkit)
- [Proportional RCV Hand Count Toolkit](https://rcvresources.org/prcv-hand-count), for multi-winner contests with fractional surplus transfers

A jurisdiction should adapt them to its own law and its own rules for overvotes, skipped rankings, repeat rankings and write-ins, which must be the same rules RCTab was configured with.

## Auditing a precinct or batch

To audit part of a contest, turn on **Tabulate by Precinct** or **Tabulate by Batch** in the configuration. RCTab then writes a detailed report for each precinct or batch, showing how that precinct's or batch's ballots counted in each round of the full contest. Hand count the ballots of the selected precinct or batch, round by round, following the eliminations and elections of the full contest, and compare with its report.
