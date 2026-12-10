# Media Transport and Record Storage

RCTab's data reaches the RCTab computer, and leaves it, only on removable media. This page describes how those media, and the RCTab computer, are handled when moved and stored, and how RCTab's records are archived. Preparing media for use is described in [Storage Media Preparation](../installation/storage-media.md).

## Removable media during an election

Use separate, labeled media for each purpose, prepared as described in [Storage Media Preparation](../installation/storage-media.md):

| Media | Carries | From → to |
|---|---|---|
| CVR media | CVR exports | Voting system → RCTab computer |
| Results media | Results folders, including audit logs and `.hash` files | RCTab computer → publication and archive |

- Handle media only as a two-person team. Keep each piece of media in sight of both team members, or sealed, from the time it is loaded until it is used.
- Before moving media between rooms or buildings, place it in a tamper-evident bag or container, seal it, and record the seal number, the contents, the date and time, and the names of both team members on a chain-of-custody form. On arrival, check the seal and number before opening and record the check.
- Remove media from the RCTab computer as soon as the files are copied.
- Never connect media used with the RCTab computer to any computer other than the voting system workstation it exchanges files with and, for software, the computer used to prepare it.

## Moving the RCTab computer

RCTab requires no special handling beyond that of any desktop or laptop computer. When the RCTab computer is moved:

- shut it down fully before moving it;
- move it in a sealed case or with its ports' seals intact, accompanied by a two-person team, and record the move on a chain-of-custody form; and
- on arrival, check the seals and perform [Setup Inspection](../setup-inspection.md) before using it.

Protect the computer and media from extremes of temperature and humidity, moisture, strong magnetic fields and physical shock, following their manufacturers' instructions.

## Storage

- Store the RCTab computer, all RCTab media and the baseline installer media in a locked room with restricted, logged entry. See [Physical security](../security/index.md#physical-security).
- Store passwords and the BitLocker recovery key separately from the computer, under the jurisdiction's procedures for election passwords.
- Store encrypted RCVRC-supplied USB drives separately from their PINs.

## Archiving

After each election, archive the RCTab records with the jurisdiction's other election records:

- the contest configurations used for the election and for L&A testing;
- the CVR exports that were tabulated;
- every results folder, including those of tabulations that were not accepted, with their audit logs and `.hash` files;
- the operator log (`rcv_0.log` and `rcv_1.log`);
- the recorded output file hashes, the use log, setup inspection and L&A records, and chain-of-custody forms; and
- a note of the RCTab version used and its installer and golden hashes.

Copy the records to at least two pieces of prepared media, verify that the copies' hashes match the recorded hashes (see [Software and Data Integrity](../security/software-and-data-integrity.md#verifying-a-files-hash)), seal and label them, and store them in separate secure locations.

Keep the archived records for the jurisdiction's retention period. For elections that include federal offices, federal law requires election records to be kept for 22 months. RCTab's files are plain text, CSV and JSON, which can be read without RCTab in future.

After the records are archived and the retention requirements are met, the RCTab computer can be cleared of the election's files: delete the folders holding the election's configurations, CVRs and results. RCTab itself can stay installed for future elections.
