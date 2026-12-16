# Logic and Accuracy Testing

Logic and accuracy (L&A) testing confirms, before each election, that RCTab is installed correctly and tabulates ranked choice voting correctly on the computer that will be used. It is the readiness test for RCTab and the last step of [Setup Inspection](../setup-inspection.md). Run it as part of the jurisdiction's L&A testing of its whole voting system, after the voting system itself has been tested.

L&A testing is carried out by a two-person team (see [Access Control](../security/access-control.md)). Record each test in the use log.

## The RCVRC LAT test deck

RCVRC provides a test deck for RCTab L&A testing. It is the smallest set of ballots that exercises all of RCTab's round-by-round RCV logic, written so that any jurisdiction can mark the ballots on its own voting system. For each contest in the deck, RCVRC also provides the RCTab contest configuration and the expected RCTab results. Because the expected results are known in advance, comparing RCTab's round-by-round report with them is all that is needed to confirm that RCTab counted correctly.

The test deck, its ballot markings, contest configurations and expected results are in the [RCVRC LAT Test Deck](https://docs.google.com/document/d/1xJdGmyVVqXwja6oRQ6DHN2ttMQ1ehUMzcftLyQKTWpo/edit) document.

!!! warning "To do"
    Move the RCVRC LAT Test Deck document into this site.

The deck uses generic candidates `A`, `B`, `C` and `D` and a certified write-in candidate `CW`. Each ballot is identified by a number and listed with its rankings.

### Main ballots

The **Main** set, ballots 1 to 17, is tabulated on its own as the first contest. It tests RCTab's core round-by-round logic: counting first choices, eliminating candidates, transferring ballots to the voter's next continuing choice, and recording undervotes and exhausted ballots. The Main ballots also carry precinct information, so the Main contest is also used to test tabulation by precinct.

### Modules

Each **module** is a small group of extra ballots that tests one kind of edge case. Each module is tabulated as its own contest, made up of the Main ballots plus that module's ballots, with the configuration that matches the rule being tested. Comparing each module contest's results with the Main contest's results shows exactly how the module's ballots were counted.

| Module | Ballots | Rules tested, one contest each |
|---|---|---|
| Skipped rankings | 18, 19 | Any number of skipped rankings allowed; one skipped ranking allowed; no skipped rankings allowed |
| Overvotes | 20, 21, 22 | Exhaust immediately; skip to the next ranking; exhaust only if more than one overvoted candidate is continuing |
| Repeat rankings | 23 to 28, in four contests | Each with and without **Exhaust on Multiple Ranks for the Same Candidate**: a repeated continuing candidate, a repeated eliminated candidate, a non-adjacent repeat, and a repeated eliminated candidate followed by a later ranking |
| Ties | 29, 30 | A tie in a non-final round, where the operator chooses the candidate to eliminate, and a tie in the final round, where the operator chooses the candidate to elect |
| Write-ins | 31 to 35 | A write-in for a declared candidate, write-ins for the certified write-in `CW`, and undeclared write-ins, which are eliminated first regardless of their votes |

## What is needed

- The RCTab computer, after [Setup Inspection](../setup-inspection.md).
- The RCVRC LAT test deck, with its ballot markings, contest configurations and expected results.
- A test election on the voting system with RCV contests whose candidates match the test deck, allowing at least four rankings.
- Ballots marked as the test deck specifies, one ballot for each listed ballot, and counted by the voting system.
- The voting system's CVR export for each test contest, on prepared removable media (see [Storage Media Preparation](../installation/storage-media.md)).
- A separate output folder for L&A results, such as `L&A <election name>`, so that test results cannot be confused with election results.

## Procedure

1. **Check the software.** Start RCTab and confirm the version shown in the log panel.
2. **Copy the files.** Copy the CVR exports and the test deck's configurations to folders on the RCTab computer.
3. **Tabulate the Main contest.** Load the Main contest's configuration. On the **CVR Files** tab, point it to the Main contest's CVR export; on the **Output** tab, set the L&A output folder. Then:
    1. Choose **Tabulation → Validate** and confirm the log panel shows `Contest config validation successful.`
    2. Choose **Tabulation → Tabulate**, enter both team members' names and select **Check Ballot Counts**. Confirm the number of CVRs equals the number of ballots in the contest.
    3. Select **Tabulate**.
4. **Compare the results.** Open the detailed report and compare it, round by round, with the test deck's expected results: every candidate's votes, the inactive ballots by each reason, the undervotes, and the winner. Both team members check the comparison.
5. **Tabulate each module contest** in the same way, using the module's configuration and CVR export. For the tie contests, select the candidate the test deck specifies when RCTab asks. Compare each with its expected results.
6. **Tabulate by precinct.** Turn on **Tabulate by Precinct** for the Main contest, tabulate it again, and compare each precinct's report with the expected precinct results.
7. **Record** the results in the use log, with each results folder name and the output file hashes shown in the log panel.

The test deck confirms RCTab's counting logic. Separately, confirm that each election contest configuration to be used validates and matches the approved rules.

## If the results do not match

Do not use RCTab for the election until the difference is explained. Check, in order:

1. that the ballots were marked exactly as the test deck specifies, and that none are missing or extra;
2. that the voting system counted the ballots correctly and exported the right CVRs;
3. that the correct configuration was used for the contest, pointing to the correct CVR export; and
4. that the CVR settings (provider, contest ID, candidate names and aliases) match the export.

If the difference cannot be explained, keep the logs and results and contact RCVRC.

## Further testing

The test deck tests RCTab's round-by-round logic. Complete L&A testing also covers:

- **Full turnout.** On the computer to be used for the election, tabulate a contest with as many ballots as a full-turnout election, by repeating one of the test deck's contests. The rounds, eliminations, winners and inactive ballots should be the same, with every total multiplied by the same factor.
- **Results reporting.** If results are published through other systems, test the whole path from RCTab's reports to public display.
- **Bringing CVRs together.** Rehearse how CVRs will be collected and carried to the RCTab computer on election night, with the chain-of-custody steps in [Media Transport and Record Storage](media-transport-and-storage.md).
- **Write-ins.** Confirm the jurisdiction's procedures for write-in adjudication and for undeclared write-ins, and that RCTab is configured to identify undeclared write-ins in the CVRs correctly.
