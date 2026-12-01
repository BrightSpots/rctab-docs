# System Security

This section describes RCTab's security architecture, the security functions RCTab provides, and the procedures a jurisdiction must follow to use RCTab securely. Security depends on both: RCTab protects the integrity of its inputs, outputs and records, and the jurisdiction protects the computer RCTab runs on and controls who can use it. Central to the jurisdiction's part is the two-person team: RCTab is only ever used by at least two people who are both fully aware of the security procedures on these pages.

## Security architecture

RCTab runs as a standalone application on a dedicated Windows computer that is never connected to a network. It exchanges data with the voting system only through files carried on removable media: CVR exports in, results files out.

The security of an RCTab installation rests on these layers:

| Layer | Protection | Provided by |
|---|---|---|
| Physical | The computer is kept in a locked, access-controlled room and its unused ports are sealed. | Jurisdiction procedure ([Physical security](#physical-security)) |
| Platform | Windows is installed offline, hardened, encrypted with BitLocker and has all networking disabled. A firmware (BIOS) password prevents booting from other media. | Jurisdiction procedure ([Windows Hardening Procedure](windows-hardening.md)) |
| Access control | Every use is by a two-person team, both trained in these security procedures, recorded in a use log. The firmware and Windows passwords are held only by authorized staff. | Jurisdiction procedure ([Access Control](access-control.md)) |
| Software integrity | RCTab is obtained from RCVRC's official releases and verified against published SHA-512 hashes before installation and during setup inspection. | RCTab release process and jurisdiction procedure ([Software and Data Integrity](software-and-data-integrity.md)) |
| Data integrity | RCTab records SHA-512 hashes of every input CVR file and every output file in its audit log, makes its output files read-only, refuses to write output inside Windows user folders, and stops if the CVRs change between checking and tabulating. | RCTab ([Software and Data Integrity](software-and-data-integrity.md)) |
| Accountability | RCTab writes a detailed audit log of each tabulation, including the operator's name, the Windows user, the full contest configuration and how every CVR was counted in every round. | RCTab ([Audit Log](audit-log.md)) |

### What RCTab does not do

RCTab has no networking, wireless or remote access functions, and it does not send or receive data over any connection. It has no user accounts of its own: it relies on the two-person team, the computer's passwords and physical security for access control, and records the operator's name in the audit log. RCTab does not encrypt or digitally sign its output files; their integrity is protected by hashes, read-only attributes and the jurisdiction's handling procedures described in this section.

## Security functions and how to use them

| Function | What it does | What the user does |
|---|---|---|
| Output protection | Each output file is made read-only when complete, and its SHA-512 hash is written to the audit log and to a `.hash` file. | Record the hashes outside the RCTab computer for later verification. |
| Output folder restriction | RCTab will not tabulate if the output folder is inside the Windows user folders (for example, `C:\Users\...\Documents`). | Choose an output folder such as `C:\RCTab\output`. |
| Input hashing | RCTab records the SHA-512 hash of each CVR file, or of each file in a CVR folder, in the audit log. | Compare the hashes with hashes of the CVR exports taken on the voting system, as part of the [audit](../auditing.md). |
| CVR re-check | RCTab counts the CVRs when the user checks ballot counts, counts them again when tabulation starts, and stops if the numbers differ. | Check ballot counts before tabulating, and compare the count with the voting system's count. |
| Operator identification | RCTab requires the operator's name before tabulating and records it, with the Windows user and computer name, in the audit log. | Enter the names of both members of the two-person team. |
| Configuration record | The full contents of the contest configuration file are written into the audit log. | Compare the recorded configuration with the jurisdiction's approved rules. |

## Procedural and operational security

The following procedures are required to maintain the integrity of an RCTab installation and its results. Each is described in the page linked.

| Procedure | When | Described in |
|---|---|---|
| Harden the Windows computer | Before RCTab is first installed, and when the computer is rebuilt | [Windows Hardening Procedure](windows-hardening.md) |
| Form two-person teams, train them and keep a use log | Before any use, and whenever team membership changes | [Access Control](access-control.md) |
| Obtain RCTab and verify its hash | Before installation and for each new version | [Procurement](../installation/procurement.md), [Trusted Build](../installation/trusted-build.md) |
| Prepare and control removable media | Whenever media are used with the RCTab computer | [Storage Media Preparation](../installation/storage-media.md), [Media Transport and Record Storage](../operations/media-transport-and-storage.md) |
| Inspect the setup | Before each election's use | [Setup Inspection](../setup-inspection.md) |
| Run logic and accuracy testing | Before each election | [Logic and Accuracy Testing](../operations/logic-and-accuracy-testing.md) |
| Two-person operation | Whenever the RCTab computer is used | [Access Control](access-control.md) |
| Keep and audit records | After each tabulation | [Audit Log](audit-log.md), [Auditing RCTab Results](../auditing.md) |
| Apply updates and maintain the computer | Between elections | [Maintenance and Troubleshooting](../maintenance.md) |

### Physical security

- Keep the RCTab computer, its removable media and any backup hardware in a locked room when not in use. Restrict entry to that room and log it.
- Seal all external ports with tamper-evident seals except those needed for power, displays and one USB port. Record the seal numbers and check them at each [setup inspection](../setup-inspection.md).
- Never connect the RCTab computer to any network, wired or wireless.

### Hazards of not following these procedures

RCTab's own protections assume the procedures above are followed. If they are not:

- Someone using the computer alone, or with a partner unaware of the procedures, can change configurations, CVRs or the RCTab software, or delete output files or clear their read-only setting, without anyone noticing.
- A computer connected to a network, or used with uncontrolled media, can be exposed to malware that could alter RCTab, its inputs or its outputs.
- Without a recorded copy of the hashes kept off the RCTab computer, a file and its `.hash` file could be changed together without detection.
