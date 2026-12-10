# Errors, Messages and Recovery

This page explains how RCTab reports its status, what operators should do when something goes wrong, and lists every message RCTab can show.

## How RCTab reports status

RCTab reports everything it does as messages in the log panel at the bottom of its window, and writes the same messages to the operator log and, during a tabulation, to the audit log (see [Audit Log](../security/audit-log.md)). Each message has a level:

| Level | Meaning | What the operator does |
|---|---|---|
| `INFO` | Normal progress: a file loaded, a round counted, results written | Read it to follow progress. No action needed. |
| `WARNING` | Something unusual that did not stop the operation, such as a CVR that was skipped or a setting that was adjusted | Read it and decide, with the approving election official if needed, whether the result can be accepted. Record the decision in the use log. |
| `SEVERE` | An error. RCTab stopped the operation in progress. | Find and fix the cause using the guidance below, then run the operation again. |

A few situations also open a dialog box that must be answered before RCTab continues, such as running out of memory or a tiebreak that the operator must resolve.

## Decision criteria

- **If a tabulation stops with a `SEVERE` message,** RCTab does not complete it. Correct the cause and tabulate again. Each attempt writes its own results folder, so a failed attempt's folder and audit log remain for the record. Note in the use log which results folder holds the accepted results; it is the one opened by **Open Results Folder** after the tabulation succeeds.
- **Review every `WARNING` before accepting results.** Warnings during CVR reading usually mean some CVRs were read differently from what the operator might expect; compare the ballot counts with the voting system before continuing.
- **If the number of CVRs differs from the voting system's count,** stop. Check that every CVR export file is listed in the configuration, that the exports are complete, and that the contest ID and candidate names are correct.
- **If the cause cannot be found,** stop, record what happened, keep the logs, and contact RCVRC.

## Recovering from abnormal situations

| Situation | What happened                                                                                                         | Recovery                                                                                                                                                                                                                                                                                                                                          |
|---|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Configuration does not validate | A required setting is missing or settings conflict                                                                    | Each problem is listed in the log panel. Correct the settings in the tabs named and validate again.                                                                                                                                                                                                                                               |
| A CVR file cannot be read | The file is missing, in the wrong format, or does not match the configuration (provider, contest ID, columns or rows) | Check the file path and CVR settings on the **CVR Files** tab against the export. Re-export or re-copy the file if it may be damaged.                                                                                                                                                                                                             |
| Unknown candidate names | The CVRs contain names not in the configuration                                                                       | Add the candidates, or list the CVR spelling as an alias, on the **Candidates** tab. Confirm the full candidate list with the ballot definition.                                                                                                                                                                                                  |
| CVR count changed between checking and tabulating | The CVR files changed after **Check Ballot Counts**                                                                   | Do not proceed. Find out why the files changed, restore the correct exports, and check ballot counts again.                                                                                                                                                                                                                                       |
| Out of memory | The contest is too large for the memory RCTab is using                                                                | RCTab offers to restart with more memory. Accept, then load the configuration and tabulate again. To increase memory beforehand, use **Tools → Increase RCTab Memory**. If RCTab is already using the most memory recommended for the computer, use a computer with more memory.                                                                  |
| Tiebreak cancelled | The operator selected **Cancel** in the tiebreaker window                                                             | Tabulation stops. Tabulate again and resolve the tie as the jurisdiction's procedure requires.                                                                                                                                                                                                                                                    |
| Output cannot be written | The output folder is under `C:\Users`, or RCTab cannot create or write to it                                          | Choose an output folder outside `C:\Users` on the **Output** tab, on a drive with free space.                                                                                                                                                                                                                                                     |
| RCTab stops responding | Impending OOM                                                                                                         | In the leadup to running out of memory, RCTab will slow down so much that it seems stopped. Eventually, an OOM Exception occurs, RCTab restores itself to working order, alerts the user and offers to increase memory. Alternatively, you can force stop RCTab, restart it, use the menu option to allocate more memory, and re-run the contest. |
| The computer fails | A hardware or Windows fault                                                                                           | See [Maintenance and Troubleshooting](../maintenance.md). After repair, perform [Setup Inspection](../setup-inspection.md) before using RCTab again.                                                                                                                                                                                              |

## Message catalog

The tables below list every message RCTab can write, grouped by the part of RCTab that writes it, with `SEVERE` messages first. `<value>` stands for details filled in when the message is written, such as a file name, candidate name, round number or setting. A small number of messages pass on the text of an error reported by Windows or by one of RCTab's libraries; these appear in the log with that text and are not listed separately.

!!! warning "To do"
    Add a short explanation and recommended action for each message, or for each group of related messages.

### Starting RCTab, memory and the application

| Level | Message |
|---|---|
| SEVERE | <code>Could not create directory &lt;value&gt;: &lt;value&gt;</code> |
| SEVERE | <code>Failed to restart application (IO error): &lt;value&gt;</code> |
| SEVERE | <code>Failed to restart application: &lt;value&gt;</code> |
| SEVERE | <code>Must supply --name as a CLI argument, or run via an interactive shell and actually provide operator name(s)!</code> |
| SEVERE | <code>Restart interrupted: &lt;value&gt;</code> |
| WARNING | <code>Cannot calculate recommended memory: total physical memory unknown</code> |
| WARNING | <code>Java executable not found at &lt;value&gt;, falling back to 'java' from PATH</code> |
| WARNING | <code>jdk.module.path not set. Restart may not work correctly.</code> |
| WARNING | <code>Progress Bar error: numBallotsTabulated exceeds numBallotsToTabulate!</code> |
| WARNING | <code>Progress Bar error: numFilesRead exceeds numFilesToRead!</code> |
| WARNING | <code>Unable to determine total physical memory: &lt;value&gt;</code> |
| INFO | <code>Enter operator name(s), for auditing purposes:</code> |
| INFO | <code>Host system: &lt;value&gt; version &lt;value&gt;</code> |
| INFO | <code>Launching &lt;value&gt; version &lt;value&gt;...</code> |
| INFO | <code>Max heap size: &lt;value&gt; MB</code> |
| INFO | <code>Memory calculation: Total RAM = &lt;value&gt; MB, 80%% = &lt;value&gt; MB, Rounded = &lt;value&gt; MB</code> |
| INFO | <code>New RCTab process started with PID &lt;value&gt;</code> |
| INFO | <code>Restart command: &lt;value&gt;</code> |
| INFO | <code>Restarting RCTab with &lt;value&gt; MB heap. Shutting down current instance...</code> |
| INFO | <code>Tabulator is being used via the CLI</code> |
| INFO | <code>Using classpath fallback: &lt;value&gt;</code> |
| INFO | <code>Using module path: &lt;value&gt;</code> |

### Contest configuration

| Level | Message |
|---|---|
| SEVERE | <code>"&lt;value&gt;" can't be used as &lt;value&gt; if it's also being used as &lt;value&gt;!</code> |
| SEVERE | <code>"&lt;value&gt;" is a reserved term and can't be used for &lt;value&gt;!</code> |
| SEVERE | <code>batchColumnIndex is required when tabulateByBatch is enabled: &lt;value&gt;</code> |
| SEVERE | <code>batchElimination can't be true in a multi-seat contest unless the winner election mode is multi-pass IRV!</code> |
| SEVERE | <code>batchElimination can't be true when winnerElectionMode is "&lt;value&gt;"!</code> |
| SEVERE | <code>Cast vote record file not found: &lt;value&gt;</code> |
| SEVERE | <code>CDF source files must be .json or .xml! Unexpected file extension for: &lt;value&gt;</code> |
| SEVERE | <code>Contest config must contain at least 1 cast vote record file!</code> |
| SEVERE | <code>Contest config must contain at least 1 declared candidate!</code> |
| SEVERE | <code>Contest config must contain at least 1 non-excluded candidate!</code> |
| SEVERE | <code>Contest config validation failed! Modify the contest config file and try again. See config_file_documentation.txt for more details.</code> |
| SEVERE | <code>contestId must be defined for CVR source with provider "&lt;value&gt;"!&lt;value&gt;</code> |
| SEVERE | <code>contestName is required!</code> |
| SEVERE | <code>continueUntilTwoCandidatesRemain can't be true in a multi-seat contest unless the winner election mode is multi-pass IRV!</code> |
| SEVERE | <code>doesFirstRoundDetermineThreshold can't be true in a multi-seat contest!</code> |
| SEVERE | <code>Duplicate candidate names or aliases are not allowed: &lt;value&gt;</code> |
| SEVERE | <code>Duplicate cast vote record filePaths are not allowed: &lt;value&gt;</code> |
| SEVERE | <code>Error checking if output directory was in Users directory: &lt;value&gt;</code> |
| SEVERE | <code>Error migrating config to current version: &lt;value&gt;</code> |
| SEVERE | <code>Error opening file: &lt;value&gt; &lt;value&gt; Check file path and permissions and make sure they are correct!</code> |
| SEVERE | <code>Error parsing JSON file: &lt;value&gt; &lt;value&gt; Check file formatting and values and make sure they are correct! It might help to try surrounding values causing problems with quotes (e.g. &lt;value&gt;). See config_file_documentation.txt for more details.</code> |
| SEVERE | <code>Error processing candidate data: &lt;value&gt;</code> |
| SEVERE | <code>Error saving file: &lt;value&gt; &lt;value&gt;</code> |
| SEVERE | <code>Failed to load contest config: &lt;value&gt;</code> |
| SEVERE | <code>filePath is required for each cast vote record file!</code> |
| SEVERE | <code>hareQuota can't be true when winnerElectionMode is "&lt;value&gt;"!</code> |
| SEVERE | <code>If numberOfWinners is zero, winnerElectionMode must be "&lt;value&gt;"!</code> |
| SEVERE | <code>Invalid multiSeatBottomsUpPercentageThreshold: &lt;value&gt;</code> |
| SEVERE | <code>Invalid overvoteRule!</code> |
| SEVERE | <code>Invalid provider for source: &lt;value&gt;</code> |
| SEVERE | <code>Invalid tiebreakMode!</code> |
| SEVERE | <code>Invalid winnerElectionMode!</code> |
| SEVERE | <code>maxRankingsAllowed must either be "&lt;value&gt;" or an integer from &lt;value&gt; to &lt;value&gt;!</code> |
| SEVERE | <code>maxSkippedRanksAllowed must either be "&lt;value&gt;" or an integer from &lt;value&gt; to &lt;value&gt;!</code> |
| SEVERE | <code>No contest config path specified!</code> |
| SEVERE | <code>nonIntegerWinningThreshold and hareQuota can't both be true at the same time!</code> |
| SEVERE | <code>nonIntegerWinningThreshold can't be true when winnerElectionMode is "&lt;value&gt;"!</code> |
| SEVERE | <code>numberOfWinners must be zero if winnerElectionMode is "&lt;value&gt;"!</code> |
| SEVERE | <code>Overvote label must be defined and unique from other labels for CVR source: &lt;value&gt;</code> |
| SEVERE | <code>overvoteDelimiter and overvoteLabel can't both be supplied.</code> |
| SEVERE | <code>overvoteDelimiter is invalid.</code> |
| SEVERE | <code>overvoteDelimiter is required for an ES&amp;S CVR source when overvoteRule is set to "&lt;value&gt;".</code> |
| SEVERE | <code>precinctColumnIndex is required when tabulateByPrecinct is enabled: &lt;value&gt;</code> |
| SEVERE | <code>Tabulate-by-&lt;value&gt; has not yet been implemented for CDF files.</code> |
| SEVERE | <code>tabulatorVersion &lt;value&gt; not supported!</code> |
| SEVERE | <code>tabulatorVersion is required!</code> |
| SEVERE | <code>tabulatorVersion must be set to &lt;value&gt;!</code> |
| SEVERE | <code>To ensure read-only access to RCTab output files, users must not set the output path to user account folders like Documents, Desktop, etc. -- any path under "&lt;value&gt;" is prohibited. Specify a new path outside this folder in the Output tab of the app (e.g. C:\\RCTab\\output).</code> |
| SEVERE | <code>Unable to process a config file with version &lt;value&gt; using older version &lt;value&gt; of the app!</code> |
| SEVERE | <code>Undeclared write-in label must be defined and unique from other labels for CVR source: &lt;value&gt;</code> |
| SEVERE | <code>When overvoteLabel is supplied, overvoteRule must be either "&lt;value&gt;" or "&lt;value&gt;"!</code> |
| SEVERE | <code>When tiebreakMode involves a random element, randomSeed must be supplied!</code> |
| SEVERE | <code>winnerElectionMode can't be "&lt;value&gt;" in a single-seat contest!</code> |
| SEVERE | <code>winnerElectionMode is required but was not found in the config! Supply a valid winnerElectionMode.</code> |
| WARNING | <code>Migrating config to v2.1.0 - the previously configured undervote label "&lt;value&gt;" is not compatible with the ES&amp;S default of "undervote". Please review your CVR to ensure undervotes are properly identified with "undervote".</code> |
| WARNING | <code>There are more winners than candidates -- is this acceptable?</code> |
| WARNING | <code>tiebreakMode "&lt;value&gt;" is unrecognized! Supply a valid tiebreakMode.</code> |
| WARNING | <code>winnerElectionMode "&lt;value&gt;" is unrecognized! Supply a valid winnerElectionMode.</code> |
| INFO | <code>Contest config validation successful.</code> |
| INFO | <code>Migrated tabulator config version from &lt;value&gt; to &lt;value&gt;.</code> |
| INFO | <code>Successfully loaded contest config: &lt;value&gt;</code> |
| INFO | <code>Successfully saved file: &lt;value&gt;</code> |
| INFO | <code>Validating contest config...</code> |

### Reading CVRs

| Level | Message |
|---|---|
| SEVERE | <code>&lt;value&gt; "&lt;value&gt;" appears multiple times</code> |
| SEVERE | <code>A cryptographic signature is required at &lt;value&gt;, but it was not found.</code> |
| SEVERE | <code>Blank cells are not allowed unless the entire row is blank (CVR &lt;value&gt;)</code> |
| SEVERE | <code>Candidate ID "&lt;value&gt;" in Contest Selection "&lt;value&gt;" is not in the candidate list.</code> |
| SEVERE | <code>Candidate ID '&lt;value&gt;' is not valid for contest '&lt;value&gt;'!</code> |
| SEVERE | <code>Candidate name at the top of column &lt;value&gt; cannot be empty!</code> |
| SEVERE | <code>CandidateId "&lt;value&gt;" from ContestSelectionId "&lt;value&gt;" not found!</code> |
| SEVERE | <code>CandidateSelection "&lt;value&gt;" has no CandidateIds!</code> |
| SEVERE | <code>Cast vote record file not found! &lt;value&gt;</code> |
| SEVERE | <code>Cast vote record identifier missing on row &lt;value&gt; in file &lt;value&gt;. This may be due to an incorrectly formatted xlsx file. Try copying your cvr data into a new xlsx file to fix this.</code> |
| SEVERE | <code>Contest "&lt;value&gt;" from config file not found!</code> |
| SEVERE | <code>Contest ID '&lt;value&gt;' had no candidates!</code> |
| SEVERE | <code>ContestSelection "&lt;value&gt;" from CVR not found!</code> |
| SEVERE | <code>Current snapshot has no CVRContests.</code> |
| SEVERE | <code>CVR "&lt;value&gt;" has a ranking &lt;value&gt;, but contest "&lt;value&gt;" has max ranking &lt;value&gt;!</code> |
| SEVERE | <code>Data format error while parsing source file: &lt;value&gt;</code> |
| SEVERE | <code>Error gathering Unknown Candidates &lt;value&gt;</code> |
| SEVERE | <code>Error loading manifest data: &lt;value&gt;</code> |
| SEVERE | <code>Error parsing candidate manifest: &lt;value&gt;</code> |
| SEVERE | <code>Error parsing cast vote record: &lt;value&gt;</code> |
| SEVERE | <code>Error parsing contest manifest: &lt;value&gt;</code> |
| SEVERE | <code>Error parsing precinct manifest: &lt;value&gt;</code> |
| SEVERE | <code>Error parsing source file &lt;value&gt;</code> |
| SEVERE | <code>Error reading candidate names: &lt;value&gt;</code> |
| SEVERE | <code>Failed to create output directory: &lt;value&gt; Check the directory name and permissions.</code> |
| SEVERE | <code>Failed to get the &lt;value&gt; algorithm&lt;value&gt;</code> |
| SEVERE | <code>Failed to list files in directory: &lt;value&gt;</code> |
| SEVERE | <code>Failed to read file: &lt;value&gt;</code> |
| SEVERE | <code>Failure while trying to verify hash &lt;value&gt; of &lt;value&gt;: &lt;value&gt;</code> |
| SEVERE | <code>Field "GPUnit" missing from CDF CVR file! This is common with older, unsupported formats.</code> |
| SEVERE | <code>GpUnit "&lt;value&gt;" for CVR "&lt;value&gt;" not found!</code> |
| SEVERE | <code>GpUnit "&lt;value&gt;" not found!</code> |
| SEVERE | <code>If a cell contains multiple candidates split by the overvote delimiter, it's not valid for any of them to be blank or an explicit skipped ranking.</code> |
| SEVERE | <code>Image at row &lt;value&gt;, col &lt;value&gt; was never visited during parsing</code> |
| SEVERE | <code>Incorrect hash &lt;value&gt; of &lt;value&gt;</code> |
| SEVERE | <code>Invalid cell address: &lt;value&gt;</code> |
| SEVERE | <code>Multiple images found in cell at row &lt;value&gt;, col &lt;value&gt;</code> |
| SEVERE | <code>No candidate data found!</code> |
| SEVERE | <code>No cast vote record data found!</code> |
| SEVERE | <code>No choice columns found in cast vote record file: &lt;value&gt;</code> |
| SEVERE | <code>No contest data found!</code> |
| SEVERE | <code>No header row found in cast vote record file: &lt;value&gt;</code> |
| SEVERE | <code>No precinct data found!</code> |
| SEVERE | <code>No precinct portion data found!</code> |
| SEVERE | <code>No Rank found on CVR "&lt;value&gt;" Contest "&lt;value&gt;"!</code> |
| SEVERE | <code>One or more keys were not unique.</code> |
| SEVERE | <code>Precinct ID "&lt;value&gt;" from CVR not found in manifest data!</code> |
| SEVERE | <code>Precinct portion ID "&lt;value&gt;" from CVR not found in manifest data!</code> |
| SEVERE | <code>Required fields are missing from CDF CVR file: &lt;value&gt;</code> |
| SEVERE | <code>Row &lt;value&gt; expected number at column &lt;value&gt;, but got "&lt;value&gt;" instead.</code> |
| SEVERE | <code>Unable to find any files in directory: &lt;value&gt;</code> |
| SEVERE | <code>Unknown contest ID '&lt;value&gt;' found while parsing CVR!</code> |
| SEVERE | <code>Unknown error. Cannot load file.</code> |
| SEVERE | <code>Wrong number of choice header fields in cast vote record file: &lt;value&gt;</code> |
| WARNING | <code>Batch identifier not found for cast vote record: &lt;value&gt;</code> |
| WARNING | <code>CandidateSelection "&lt;value&gt;" has multiple CandidateIds. Only the first one will be processed.</code> |
| WARNING | <code>CVR has no adjudicated rankings, skipping: Tabulator ID: &lt;value&gt; Batch ID: &lt;value&gt; Record ID: &lt;value&gt;</code> |
| WARNING | <code>Ignored &lt;value&gt; rows because the ES&amp;S CVR format indicates the configured contest did not appear on those ballots.</code> |
| WARNING | <code>IOException reading candidate list from CVR: &lt;value&gt;</code> |
| WARNING | <code>Precinct identifier not found for cast vote record: &lt;value&gt;</code> |
| WARNING | <code>Unexpected XML data: &lt;value&gt; %b &lt;value&gt;</code> |
| INFO | <code>Actual error: &lt;value&gt;</code> |
| INFO | <code>Contest Selection needs adjudication. Skipping.</code> |
| INFO | <code>ES&amp;S cast vote record files must be Microsoft Excel Workbook format. Strict Open XML and Open Office are not supported.</code> |
| INFO | <code>Most recent .config load/save was done at path &lt;value&gt;. This path no longer exists. Falling back to current working directory.</code> |
| INFO | <code>Parsed &lt;value&gt; cast vote records.</code> |
| INFO | <code>Parsed &lt;value&gt; cast vote records...</code> |
| INFO | <code>See the log for details.</code> |
| INFO | <code>Signature validation successful for &lt;value&gt;</code> |

### Tabulation

| Level | Message |
|---|---|
| SEVERE | <code>"Tabulate by &lt;value&gt;" enabled, but CVRs don't list &lt;value&gt;s.</code> |
| SEVERE | <code>&lt;value&gt; "&lt;value&gt;" is not among the &lt;value&gt; known &lt;value&gt;(s).</code> |
| SEVERE | <code>Aborting conversion due to cast vote record errors!</code> |
| SEVERE | <code>Aborting tabulation due to cast vote record errors!</code> |
| SEVERE | <code>Can't use a config with older version &lt;value&gt; in newer version &lt;value&gt; of the app! To automatically migrate the config to the newer version, load it in the graphical version of the app (i.e. don't use the --cli flag when starting the tabulator).</code> |
| SEVERE | <code>CDF JSON generation failed due to missing snapshot for &lt;value&gt;</code> |
| SEVERE | <code>CVR data has changed between loading the CVRs and reading them!</code> |
| SEVERE | <code>Error logging config file: &lt;value&gt; &lt;value&gt;</code> |
| SEVERE | <code>Error opening cast vote record file: &lt;value&gt;</code> |
| SEVERE | <code>Error writing summary files: &lt;value&gt;</code> |
| SEVERE | <code>Expected to find exactly one new winner and found &lt;value&gt;!</code> |
| SEVERE | <code>Failed to configure logger!</code> |
| SEVERE | <code>Failed to configure tabulation logger! &lt;value&gt;</code> |
| SEVERE | <code>Failed to convert CVR(s) to CDF!</code> |
| SEVERE | <code>Failed to convert CVR(s) to CDF: &lt;value&gt;</code> |
| SEVERE | <code>Failed to eliminate any candidates!</code> |
| SEVERE | <code>Failed to get tiebreaker! &lt;value&gt;</code> |
| SEVERE | <code>Failed to open: &lt;value&gt;: &lt;value&gt;.</code> |
| SEVERE | <code>Found multiple candidates when explicit overvote label was provided!</code> |
| SEVERE | <code>Invalid overvote rule "&lt;value&gt;" selected when explicit overvote label was provided!</code> |
| SEVERE | <code>No cast vote records found!</code> |
| SEVERE | <code>Null &lt;value&gt; found in &lt;value&gt; list: &lt;value&gt;</code> |
| SEVERE | <code>Operator name is required for the audit logs!</code> |
| SEVERE | <code>Parsing cast vote records failed!</code> |
| SEVERE | <code>RCTab is using up to &lt;value&gt; of memory. Use "Increase RCTab Memory" in the Tools menu, or restart RCTab with a larger -Xmx value, and try again.</code> |
| SEVERE | <code>RCTab ran out of memory while reading cast vote records from: &lt;value&gt;</code> |
| SEVERE | <code>Source file contains unrecognized candidate(s): &lt;value&gt;</code> |
| SEVERE | <code>Unexpected error parsing source file: &lt;value&gt; &lt;value&gt;</code> |
| SEVERE | <code>Unrecognized candidate "&lt;value&gt;" appears &lt;value&gt; time(s)!</code> |
| SEVERE | <code>Unrecognized provider "&lt;value&gt;" in source file: &lt;value&gt;</code> |
| WARNING | <code>Config specifies more winners than candidates. Everyone is now elected.</code> |
| WARNING | <code>Invalid selection! Try again.</code> |
| INFO | <code>&lt;value&gt; had residual surplus of &lt;value&gt;.</code> |
| INFO | <code>&lt;value&gt;&lt;value&gt;</code> |
| INFO | <code>Batch-eliminated candidate "&lt;value&gt;" in round &lt;value&gt;. The running total was &lt;value&gt; vote(s) and the next-lowest count was &lt;value&gt; vote(s).</code> |
| INFO | <code>Beginning parsing of all cast vote records from &lt;value&gt; configured sources...</code> |
| INFO | <code>Beginning tabulation for seat #&lt;value&gt;...</code> |
| INFO | <code>Candidate "&lt;value&gt;" got &lt;value&gt; vote(s).</code> |
| INFO | <code>Candidate "&lt;value&gt;" lost a tie-breaker in round &lt;value&gt; against &lt;value&gt;. Each candidate had &lt;value&gt; vote(s). &lt;value&gt;</code> |
| INFO | <code>Candidate "&lt;value&gt;" was elected in round &lt;value&gt; with &lt;value&gt; votes.</code> |
| INFO | <code>Candidate "&lt;value&gt;" was elected with a surplus fraction of &lt;value&gt;.</code> |
| INFO | <code>Candidate "&lt;value&gt;" was eliminated in round &lt;value&gt; with &lt;value&gt; vote(s).</code> |
| INFO | <code>Candidate "&lt;value&gt;" won a tie-breaker in round &lt;value&gt; against &lt;value&gt;. Each candidate had &lt;value&gt; vote(s). &lt;value&gt;</code> |
| INFO | <code>Cast Vote Record summary:</code> |
| INFO | <code>CDF conversion session completed.</code> |
| INFO | <code>Check config settings for candidate names, firstVoteRowIndex, firstVoteColumnIndex, and precinctColumnIndex to make sure they are correct!</code> |
| INFO | <code>Check file path and permissions and make sure they are correct!</code> |
| INFO | <code>Completed parsing all cast vote records. Parsed &lt;value&gt; valid cast vote records successfully from &lt;value&gt; configured CVR sources.</code> |
| INFO | <code>Computer machine name: &lt;value&gt;</code> |
| INFO | <code>Computer user name: &lt;value&gt;</code> |
| INFO | <code>Config file: &lt;value&gt;</code> |
| INFO | <code>Converting CVR(s) to CDF...</code> |
| INFO | <code>CVR Source &lt;value&gt; &#124; File hash (SHA-512) of &lt;value&gt;: &lt;value&gt;</code> |
| INFO | <code>CVR Source &lt;value&gt; &#124; Folder hash (SHA-512) of &lt;value&gt;: &lt;value&gt;</code> |
| INFO | <code>CVR Source &lt;value&gt; &#124; Parsed &lt;value&gt; valid cast vote records.</code> |
| INFO | <code>CVR Source &lt;value&gt; &#124; Reading &lt;value&gt; cast vote records from: &lt;value&gt;...</code> |
| INFO | <code>CVR Source &lt;value&gt; &#124; The folder hash was computed by hashing each of the folder's &lt;value&gt; file(s) (searched recursively) with SHA-512, sorting the files alphabetically by their path relative to the folder, concatenating the raw per-file hashes in that order, and hashing the concatenation with SHA-512.</code> |
| INFO | <code>Eliminated candidate "&lt;value&gt;" in round &lt;value&gt; because it represents undeclared write-ins. It had &lt;value&gt; votes.</code> |
| INFO | <code>Excluding &lt;value&gt; from the remaining tabulations.</code> |
| INFO | <code>Operator name: &lt;value&gt;</code> |
| INFO | <code>Randomly generated candidate permutation for tie-breaking:</code> |
| INFO | <code>Read &lt;value&gt; cast vote records</code> |
| INFO | <code>Results written to: &lt;value&gt;</code> |
| INFO | <code>Round: &lt;value&gt;</code> |
| INFO | <code>See config_file_documentation.txt for more details.</code> |
| INFO | <code>Source &lt;value&gt;: &lt;value&gt;</code> |
| INFO | <code>Starting CDF conversion session...</code> |
| INFO | <code>Starting tabulation session...</code> |
| INFO | <code>Successfully converted CVR(s) to CDF.</code> |
| INFO | <code>Tabulating '&lt;value&gt;'...</code> |
| INFO | <code>Tabulation for seat #&lt;value&gt; completed.</code> |
| INFO | <code>Tabulation session completed.</code> |
| INFO | <code>There are &lt;value&gt; declared candidates for this contest:</code> |
| INFO | <code>This is a multi-pass IRV contest.</code> |
| INFO | <code>Tie in round &lt;value&gt; for the following candidates, each of whom has &lt;value&gt; votes: &lt;value&gt;</code> |
| INFO | <code>Use the pop-up window to select the candidate who should &lt;value&gt;win&lt;value&gt;lose&lt;value&gt; this tiebreaker.</code> |
| INFO | <code>Uses Provider: &lt;value&gt;</code> |
| INFO | <code>Winning threshold set to &lt;value&gt;.</code> |

### Output files

| Level | Message |
|---|---|
| SEVERE | <code>Could not create directory &lt;value&gt;: &lt;value&gt;</code> |
| SEVERE | <code>Could not write to file &lt;value&gt;: &lt;value&gt;</code> |
| SEVERE | <code>Error creating CSV file: &lt;value&gt; &lt;value&gt; Check the file path and permissions!</code> |
| SEVERE | <code>Error saving file: &lt;value&gt; &lt;value&gt;</code> |
| SEVERE | <code>Error writing cast vote records in generic format to output path: &lt;value&gt; &lt;value&gt;</code> |
| SEVERE | <code>Error writing to JSON file: &lt;value&gt; &lt;value&gt; Check the file path and permissions!</code> |
| WARNING | <code>Failed to set file to read-only: &lt;value&gt;</code> |
| WARNING | <code>The sanitized filename for Precinct &lt;value&gt; results is not unique and has been renamed to &lt;value&gt;</code> |
| INFO | <code>File &lt;value&gt; written with hash &lt;value&gt;&lt;value&gt;</code> |
| INFO | <code>Generating cast vote record CDF JSON file: &lt;value&gt;...</code> |
| INFO | <code>Generating summary JSON file: &lt;value&gt;...</code> |
| INFO | <code>Generating summary spreadsheet: &lt;value&gt;...</code> |
| INFO | <code>JSON file generated successfully.</code> |
| INFO | <code>Successfully wrote: &lt;value&gt;</code> |
| INFO | <code>Summary spreadsheet generated successfully.</code> |
| INFO | <code>Writing cast vote records in generic format to file: &lt;value&gt;...</code> |

### Graphical interface

| Level | Message |
|---|---|
| SEVERE | <code>Cannot convert an empty contest config!</code> |
| SEVERE | <code>Config file could not be read from disk! Did you move it?</code> |
| SEVERE | <code>Could not delete temporary config file: &lt;value&gt;</code> |
| SEVERE | <code>Could not find required function &lt;value&gt;</code> |
| SEVERE | <code>Encountered &lt;value&gt; error(s) during tabulation!</code> |
| SEVERE | <code>Error during validation: &lt;value&gt; Validation failed!</code> |
| SEVERE | <code>Error loading text file: &lt;value&gt; &lt;value&gt;</code> |
| SEVERE | <code>Error when trying to auto-load candidates: &lt;value&gt; Auto-load failed!</code> |
| SEVERE | <code>Failed to open: &lt;value&gt;: &lt;value&gt;.</code> |
| SEVERE | <code>Failed to read source file "&lt;value&gt;":</code> |
| SEVERE | <code>Invalid contestDate: &lt;value&gt;!</code> |
| SEVERE | <code>No output directory found to open.</code> |
| SEVERE | <code>Unrecognized provider "&lt;value&gt;" in source file "&lt;value&gt;": &lt;value&gt;</code> |
| SEVERE | <code>User exited tabulator before it was finished!</code> |
| SEVERE | <code>Validation failed!</code> |
| WARNING | <code>Autoloaded candidate &lt;value&gt; but did not pass validation. (&lt;value&gt;)</code> |
| WARNING | <code>Cannot change memory while an operation is in progress.</code> |
| WARNING | <code>Failed to delete temporary config file: &lt;value&gt;</code> |
| WARNING | <code>Failed to open file explorer: &lt;value&gt;</code> |
| WARNING | <code>Load a contest config file before attempting to convert to CDF!</code> |
| WARNING | <code>No CVR files specified!</code> |
| WARNING | <code>Unable tell if saving is necessary, but everything should work fine anyway! Prompting for save just in case... &lt;value&gt;</code> |
| WARNING | <code>Unable to set emptyConfigString, but everything should work fine anyway! &lt;value&gt;</code> |
| INFO | <code>Auto-loaded &lt;value&gt; candidates.</code> |
| INFO | <code>Auto-loading candidates from CVR files...</code> |
| INFO | <code>Creating new contest config...</code> |
| INFO | <code>Exiting tabulator GUI...</code> |
| INFO | <code>Opening tabulator GUI...</code> |
| INFO | <code>Tabulation took &lt;value&gt; seconds.</code> |
| INFO | <code>Validation canceled.</code> |
| INFO | <code>Welcome to &lt;value&gt; version &lt;value&gt;!</code> |
