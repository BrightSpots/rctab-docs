# System Operations

This section is the operations document for RCTab. It is written for the election officials and staff who prepare, run and check RCTab tabulations, and for those who write a jurisdiction's own procedures and training. It describes what RCTab does, who operates it, how to run and verify a tabulation, what to do when something goes wrong, and when each task happens in the election calendar.

Step-by-step instructions for each screen and setting are in the User Guide; this section links to it rather than repeating it. The meaning of every message RCTab shows is in [Errors, Messages and Recovery](errors-and-recovery.md).

## Functions and modes

RCTab has one purpose: to tabulate a ranked choice voting contest from the cast vote records (CVRs) exported by a voting system. Its functions are:

| Function | What it does |
|---|---|
| Create, open and save a contest configuration | Records the contest's details, the CVR files to read, the candidates, the tabulation rules and where to write results, in a configuration file (JSON) |
| Validate | Checks that a contest configuration is complete and consistent, without reading CVRs |
| Check ballot counts | Reads every CVR file in the configuration and shows how many CVRs were read from each |
| Tabulate | Reads the CVRs again, confirms the count has not changed, runs the round-by-round count and writes the results, CVR file and audit log |

RCTab runs in two modes:

- **Graphical interface (GUI):** the normal mode, used for all of the functions above.
- **Command line (CLI):** tabulates, or converts to CDF, a saved contest configuration without the graphical interface. It produces the same output files and audit log as the GUI.

!!! warning "To do"
    Confirm how the command-line mode is started from the v2.1.1 Windows installation.

### Tabulation options

RCTab supports single-winner and multi-winner ranked choice voting, with options for the winning threshold, tiebreaks, and the handling of overvotes, skipped rankings and repeated rankings. Each option is described in the User Guide under [Winning Rules](../../user_guide/user_guide.md#winning-rules-tab) and [Voter Error Rules](../../user_guide/user_guide.md#voter-error-rules-tab).

### Capabilities and constraints

- One configuration tabulates one contest. A configuration can read CVRs from several files and from more than one supported format.
- RCTab reads CVRs in the formats listed in [Data Formats](../data-formats.md). Candidate names in the configuration must match the CVRs exactly, or be listed as aliases.
- RCTab keeps no election data between runs. Each tabulation starts from the configuration and CVR files.
- The largest contest RCTab can tabulate depends on the computer's memory. If RCTab runs out of memory while reading CVRs, it offers to restart with more memory.
- RCTab does not print. Reports are files that can be opened and printed with LibreOffice.

## Roles

RCTab has one level of access: anyone who can start it can use every function. The roles that matter are those of the jurisdiction's staff and RCVRC:

| Role | Responsibilities | Modes used |
|---|---|---|
| Two-person team (election staff) | Prepare the computer, install RCTab, perform setup inspection, create and check contest configurations, run logic and accuracy testing, tabulate, verify and archive results. Both members are trained in RCTab and its security procedures and are present for every use. | GUI and CLI |
| Approving election official | Approves the contest configuration's rules against the jurisdiction's law, and accepts the results | None; reviews the configuration summary and reports |
| RCVRC | Provides RCTab releases, documentation, training and technical support | None on the jurisdiction's computer |

See [Access Control](../security/access-control.md) and [Training and Personnel](../training-and-personnel.md).

## Inputs, outputs and displays

- **Inputs:** CVR files exported from the voting system, and contest configuration files. See [Data Formats](../data-formats.md) and, in the User Guide, [Setting up a configuration file](../../user_guide/user_guide.md#setting-up-a-configuration-file-for-rctab).
- **Outputs:** results reports, CVR files, an audit log and `.hash` files, written to a new timestamped folder in the configured output folder. See [Data Formats](../data-formats.md#output-file-names-and-locations), [Audit Log](../security/audit-log.md) and, in the User Guide, [Output files](../../user_guide/user_guide.md#output-files). Sample configurations and CVRs are installed in RCTab's `sample_input` folder.
- **Displays and controls:** the main window, menus, configuration tabs and log panel are described in the User Guide under [RCTab layout](../../user_guide/user_guide.md#rctab-layout); the tabulation window under [Pre-tabulation checks](../../user_guide/user_guide.md#pre-tabulation-checks) and [Check ballot counts](../../user_guide/user_guide.md#check-ballot-counts); and tiebreaks under [Tiebreaking](../../user_guide/user_guide.md#tiebreaking).
- **Status indicators and messages:** messages in the log panel, the tabulation window's progress indicator, and required fields outlined in red. Every message is listed in [Errors, Messages and Recovery](errors-and-recovery.md#message-catalog).

## Running a tabulation

These steps run a tabulation and confirm it worked. Detailed instructions for each setting are in the User Guide.

1. **Start.** Sign in to Windows and start RCTab from the Start menu or desktop shortcut. Check the version in the first log message.
2. **Copy the inputs.** Copy the CVR exports and the approved contest configuration from removable media to folders on the computer. See [Media Transport and Record Storage](media-transport-and-storage.md).
3. **Load or create the configuration.** Use **File → Load…** to open the approved configuration, or **File → New** to create one. Confirm every setting against the approved rules.
4. **Validate.** Choose **Tabulation → Validate**. The log panel shows `Contest config validation successful.` or lists each problem to fix.
5. **Tabulate.** Choose **Tabulation → Tabulate**. In the tabulation window, save the configuration, enter both team members' names, and select **Check Ballot Counts**. Compare the number of CVRs read from each file with the voting system's count. If they agree, select **Tabulate**.
6. **Respond to prompts.** If a tie must be resolved by the operator, use the tiebreaker window as described above.
7. **Confirm completion.** The log panel reports each round and ends with `Results written to: <folder>`. Select **Open Results Folder**.
8. **Verify.** Review the summary report: the winners, the number of ballots and the round-by-round counts. Record the SHA-512 hashes of the output files, shown in the log panel, outside the RCTab computer. See [Software and Data Integrity](../security/software-and-data-integrity.md).
9. **Copy out the results.** Copy the results folder to prepared removable media for publication and archiving.
10. **Record** the session in the use log.

If any step reports an error, see [Errors, Messages and Recovery](errors-and-recovery.md).

## External interfaces

RCTab's only interfaces with other systems are files:

- **From the voting system:** CVR exports, carried on removable media. Use the voting system's own procedures to export them.
- **To other systems:** the results reports `summary_report.csv`, `detailed_report.csv` and `detailed_report.json`, carried on removable media, for publication, results websites and audits. Their formats are in [Data Formats](../data-formats.md#results-report-csv).

RCTab has no network, printer or device interfaces to enable or control.

## Administrative and off-line duties

These duties are performed outside RCTab and are part of operating it:

- keeping the use log for every session;
- recording the hashes of output files outside the RCTab computer;
- having the approving election official approve each contest configuration;
- keeping chain-of-custody records for removable media; and
- archiving the election's RCTab records.

## Election calendar

Exact dates depend on the jurisdiction's laws and its voting system's schedule. A typical schedule is:

| When | Task | Described in |
|---|---|---|
| Well before the election, or when a new RCTab version is adopted | Prepare and harden the computer; install RCTab and record its baseline | [Windows Hardening Procedure](../security/windows-hardening.md), [Software Installation](../installation/index.md) |
| Before the election | Train two-person teams | [Training and Personnel](../training-and-personnel.md) |
| After ballot definition is final | Create each RCV contest's configuration and have it approved | User Guide |
| Before the voting system's logic and accuracy test | Perform setup inspection | [Setup Inspection](../setup-inspection.md) |
| With the voting system's logic and accuracy test, before voting starts | Run RCTab logic and accuracy testing | [Logic and Accuracy Testing](logic-and-accuracy-testing.md) |
| When the jurisdiction releases RCV results (election night and during canvass) | Export CVRs and tabulate | [Running a tabulation](#running-a-tabulation) |
| Before certification | Audit the RCV results | [Auditing RCTab Results](../auditing.md) |
| After certification | Archive the RCTab records | [Media Transport and Record Storage](media-transport-and-storage.md) |

## Diagnostics

| Diagnostic | What it checks |
|---|---|
| Version message at start-up | That the expected RCTab version is running |
| Installer hash check | That the baseline installer is unchanged; see [Setup Inspection](../setup-inspection.md) |
| Validate | That a configuration is complete and consistent |
| Check Ballot Counts | That every CVR file can be read, and how many CVRs each holds |
| Logic and accuracy testing | That RCTab produces the expected results on this computer with this configuration |
| Operator log and audit log | The full record of what RCTab did and every warning and error; see [Audit Log](../security/audit-log.md) |

To isolate a problem, run these in order: check the version, validate the configuration, check ballot counts, then tabulate a known test set such as the sample in `sample_input`. The first one to fail shows where the problem is. To confirm a correction, repeat the same diagnostic.

## Support and updates

- **Technical support:** contact RCVRC at info@rcvresources.org.
- **Defects:** report them to RCVRC, which tracks them publicly at [github.com/BrightSpots/rcv/issues](https://github.com/BrightSpots/rcv/issues).
- **New RCTab releases:** RCVRC announces each release. A jurisdiction adopts a new release by following [Software Installation](../installation/index.md), then [Setup Inspection](../setup-inspection.md) and [Logic and Accuracy Testing](logic-and-accuracy-testing.md) after completing jurisdiction processes for certification and approval of new versions.
- **Hardware upgrades and maintenance:** see [Maintenance and Troubleshooting](../maintenance.md).

## Reference documents

- This Technical Data Package (TDP)
- The [RCTab User Guide](../../user_guide/user_guide.md)
- `README.md` and `config_file_documentation.txt`, installed with RCTab in its `docs` folder
- The voting system manufacturer's documentation for exporting CVRs
- The jurisdiction's laws, rules and procedures for ranked choice voting, tiebreaks, audits and record retention
- [NIST SP 1500-103, *Cast Vote Records Common Data Format Specification*](https://doi.org/10.6028/NIST.SP.1500-103)
- [*Voluntary Voting System Guidelines 2.0*, U.S. Election Assistance Commission](https://www.eac.gov/voting-equipment/voluntary-voting-system-guidelines)

## Training

The information in this section, the User Guide and the [Security](../security/index.md) section is what jurisdictions need to write their own operating procedures and to train their teams. See [Training and Personnel](../training-and-personnel.md).
