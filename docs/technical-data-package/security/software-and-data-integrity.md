# Software and Data Integrity

This page describes how RCTab's installed software, and the data it reads and writes, are protected from tampering and how tampering is detected.

## Protecting the RCTab software

RCTab's code is protected by a combination of controls:

- **Verified source.** RCTab is installed only from an official RCVRC release, or from a trusted build, whose SHA-512 hash is checked before installation. See [Procurement](../installation/procurement.md) and [Trusted Build](../installation/trusted-build.md).
- **Operating system protection.** Windows prevents programs from modifying each other's code in memory.
- **Two-person team.** The computer is only used by a two-person team, both aware of these procedures, so neither can change the installed software unobserved. See [Access Control](access-control.md).
- **Dedicated, offline computer.** The computer is used only for RCTab and is never connected to a network, which limits the ways other software could reach RCTab's code.
- **Locked storage.** The computer is kept in a locked room with restricted, logged entry, so that no one can replace or remove its storage unobserved. See [Physical security](index.md#physical-security).
- **Inspection and reinstallation.** Before each election's use, staff check the RCTab version and the baseline installer's hash, and they reinstall RCTab from that installer whenever the installed copy is in doubt. See [Setup Inspection](../setup-inspection.md).

## Protecting data

### Input CVRs

- **Hashes of inputs.** At the start of each tabulation, RCTab records in the audit log the SHA-512 hash of each CVR source:
    - For a source that is a single file, RCTab records the file's hash.
    - For a source that is a folder (Dominion and Hart exports), RCTab hashes every file in the folder and its subfolders, sorts the files alphabetically by their path within the folder (written with `/` as the separator), joins their raw hashes in that order and hashes the result with SHA-512. It records this folder hash and the hash of each file.

    Auditors can compare these hashes with hashes taken of the exports on the voting system to confirm that RCTab tabulated the intended files.

- **Re-check before tabulation.** When the user checks ballot counts, RCTab reads all the CVRs and counts them. When tabulation starts, RCTab reads them again; if the number of CVRs has changed, it reports an error and does not tabulate. This check compares the number of CVRs, not their contents; the input hashes in the audit log record the contents.
- **Handling.** CVRs are carried to the RCTab computer on prepared, controlled removable media. See [Media Transport and Record Storage](../operations/media-transport-and-storage.md).

### Contest configuration

RCTab writes the full contents of the contest configuration file into the audit log at the start of each tabulation. The configuration actually used can therefore always be checked against the jurisdiction's approved rules, even if the configuration file is later changed.

### Output files and audit logs

When RCTab finishes writing each results file, CVR file and audit log file, it:

1. calculates the file's SHA-512 hash;
2. writes the hash to the log: for results and CVR files, to the audit log; for audit log files, which are closed last, to the operator log (`rcv_0.log`);
3. writes the hash to a `.hash` file containing `sha512: ` followed by the hash in lowercase hexadecimal, in a `Checksums` subfolder next to the file (for example, `2026-11-03_21-15 Results Checksums\2026-11-03_21-15_summary_report.csv.hash`); and
4. sets both the file and its `.hash` file to read-only. If a file cannot be made read-only, RCTab logs a warning.

### Limits of these protections

The read-only setting can be cleared, and files deleted, by anyone using the computer, which is why the two-person team matters. The `.hash` files are stored next to the files they describe, so someone able to change a file could also change its `.hash` file. To detect this, record the hashes from the logs somewhere outside the RCTab computer, for example on the use log or in the election record, at the time of tabulation.

## Verifying a file's hash

To check a file against its recorded hash, open Command Prompt on any Windows computer and run:

```
certutil -hashfile "<path to file>" SHA512
```

Compare the result with the hash in the audit log, the operator log and the `.hash` file. They must all match. See [Auditing RCTab Results](../auditing.md).
