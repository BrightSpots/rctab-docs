# Maintenance and Troubleshooting

This section is written for the election staff who maintain an RCTab computer. It describes RCTab from a maintenance point of view, the preventive maintenance to do between elections, how to diagnose and correct problems, and the parts and materials needed.

## RCTab from a maintenance point of view

An RCTab installation has no special-purpose hardware and no firmware. It is made up of:

| Component | Maintained by | Fault isolation |
|---|---|---|
| A commercial desktop or laptop computer | The jurisdiction, with the computer manufacturer's support | Faults in starting, displaying, storage or USB ports are hardware or Windows faults |
| Microsoft Windows, hardened | The jurisdiction, following the [Windows Hardening Procedure](security/windows-hardening.md) | Faults outside RCTab, such as Windows errors or failed updates |
| RCTab, including its Java runtime and libraries | The jurisdiction installs it; RCVRC supplies and supports it | Faults reported in RCTab's messages or logs |
| Removable media | The jurisdiction | Files that cannot be read or copied |

RCTab's role in the election is tabulation and reporting only: election preparation, ballot programming and vote recording are done by the voting system that produces the CVRs. RCTab's internal structure is described in the [System Overview](system-overview.md#architecture).

### How RCTab works, for maintenance

- **Network data transmission.** RCTab does not transmit or receive data over any network. Data enters and leaves on removable media only.
- **Data in memory.** When it tabulates, RCTab reads every CVR into the computer's memory, runs the count in memory, and writes the results to files. It stores no election data between runs. The largest contest RCTab can tabulate is set by the memory RCTab may use. **Tools → Increase RCTab Memory** restarts RCTab allowed to use 80% of the computer's memory, rounded down to a multiple of 512 MB. If RCTab runs out of memory while reading CVRs, it offers to restart this way. See [Errors, Messages and Recovery](operations/errors-and-recovery.md#recovering-from-abnormal-situations).
- **Data output.** Output is written only when an operator starts a tabulation or a CDF conversion. RCTab writes it to a new timestamped folder, makes each file read-only and records its hash. See [Data Formats](data-formats.md#output-file-names-and-locations).
- **Test and diagnostic information.** RCTab reports its version at start-up and every step in its log panel, operator log and audit log. The **Validate** and **Check Ballot Counts** functions and logic and accuracy testing are its diagnostics. See [Diagnostics](operations/index.md#diagnostics).

## Preventive maintenance

RCTab has no database, so it needs no database performance analysis or tuning. Its preventive maintenance is:

| Task | When | Personnel | Resources | Coordinate with |
|---|---|---|---|---|
| Back up and archive contest configurations, CVRs, results and logs | After each election | Two-person team | Prepared removable media; see [Archiving](operations/media-transport-and-storage.md#archiving) | None |
| Inspect the computer's setup | Before each election and after any maintenance | Two-person team | [Setup Inspection](setup-inspection.md) | None |
| Confirm the voting system's CVR export format is supported | When the voting system is upgraded | Two-person team; familiar with the voting system's exports | The voting system manufacturer's documentation; the [LAT test deck](operations/logic-and-accuracy-testing.md) | Voting system manufacturer and RCVRC |
| Review contest configurations against current RCV law and rules | When laws or rules change, and before each election | Election official familiar with the jurisdiction's RCV rules | The User Guide | None |
| Remove the previous election's files from the computer | After records are archived and retention requirements are met | Two-person team; basic computer skills | [Archiving](operations/media-transport-and-storage.md#archiving) | None |

## Troubleshooting and corrective maintenance

Start with the messages RCTab shows, and follow [Errors, Messages and Recovery](operations/errors-and-recovery.md) and the [Diagnostics](operations/index.md#diagnostics) order to find whether the problem is in the configuration, the CVR files, RCTab or the computer.

| Problem | Correction | Personnel and resources |
|---|---|---|
| RCTab software fault, or software that may have changed | Reinstall RCTab from the baseline installer (see [Reinstalling RCTab on demand](setup-inspection.md#reinstalling-rctab-on-demand)), then run logic and accuracy testing. If the fault persists, report it to RCVRC with the logs. | Two-person team; baseline installer media |
| Media that cannot be read | Prepare new media and copy the files again from their source. | Two-person team; prepared media |

### Upgrades

When any part of the system is upgraded, coordinate it with the other parts:

- **New RCTab release:** install it following [Software Installation](installation/index.md), record its baseline, and run [Setup Inspection](setup-inspection.md) and [Logic and Accuracy Testing](operations/logic-and-accuracy-testing.md). Contest configurations saved by earlier RCTab versions are upgraded automatically when opened; save them again and check their settings.
- **Voting system upgrades:** confirm with RCVRC that RCTab supports the new CVR export, and run logic and accuracy testing with the new export.

## Parts and materials

RCTab runs on commercial off-the-shelf hardware from any manufacturer. No special maintenance equipment is needed. The approved parts and materials are:

| Item | Type | Size, value or range                                                                                                                        | Manufacturer designation | Quantity                                                    | Source |
|---|---|---------------------------------------------------------------------------------------------------------------------------------------------|---|-------------------------------------------------------------|---|
| Computer | 64-bit (x64) desktop or laptop | Memory as in [Sizing the computer](#sizing-the-computer); at least 10 GB of free disk space plus room for audit logs; at least one USB port | Any manufacturer | 1 per RCTab installation, plus 1 prepared spare recommended | Manufacturer or authorized reseller |
| Operating system | Microsoft Windows, 64-bit | Any supported version| Microsoft | 1 license per computer                                      | Microsoft or authorized reseller |
| Removable media | USB flash drives; hardware-encrypted drives recommended | Large enough for the CVR exports and results                                                                                                | Any manufacturer | One for each election| Manufacturer or authorized reseller |

### Sizing the computer

RCTab has been tested to confidently tabulate 1,000,000 ballot contests for all supported vendors. At least 16GB of memory is recommended for the RCTab workstation. 
If memory constraints ever become an issue when tabulating, use **Tools → Increase RCTab Memory**.
