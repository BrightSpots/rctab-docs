# TDP Overview and Scope

This Technical Data Package (TDP) documents RCTab v2.1.1 for review by a voting system test laboratory and by election jurisdictions. It covers what RCTab is, how it is built, installed, secured, operated, audited and maintained, and how it was developed and tested. RCTab is a ranked choice voting tabulation component: it reads cast vote record (CVR) files exported from a voting system and produces round-by-round results. Functions performed by the voting system that produces the CVRs, or by the jurisdiction's deployment environment, are outside RCTab and are noted as such where relevant. The step-by-step operation of RCTab's interface is in the User Guide; this TDP links to it rather than repeating it. The [Requirements Crosswalk](requirements-crosswalk.md) maps each VVSG 2.0 documentation requirement to the page that satisfies it.

## Scope

| | |
|---|---|
| System | RCTab, a ranked choice voting tabulator |
| Version | v2.1.1 |
| Platform | Windows, 64-bit (x64) |
| Manufacturer | Ranked Choice Voting Resource Center (RCVRC) |
| Standard | Voluntary Voting System Guidelines (VVSG) 2.0, for the requirements that apply to RCTab |

## How this TDP is organized

| Section | What it covers |
|---|---|
| [System Overview](system-overview.md) | What RCTab does, its architecture and components, the software it is built from, and the environment it runs in. |
| [Data Formats](data-formats.md) | Each CVR format RCTab reads and each results and CVR file it writes. |
| [System Security](security/index.md) | RCTab's security architecture and functions, and the procedures a jurisdiction follows to use RCTab securely: [Access Control](security/access-control.md), [Software and Data Integrity](security/software-and-data-integrity.md), the [Audit Log](security/audit-log.md) and the [Windows Hardening Procedure](security/windows-hardening.md). |
| [Software Installation](installation/index.md) | Obtaining and installing RCTab and the software it runs with: [Procurement](installation/procurement.md), [Storage Media Preparation](installation/storage-media.md), the [Baseline Image](installation/baseline-image.md) and the [Trusted Build](installation/trusted-build.md). |
| [Setup Inspection](setup-inspection.md) | Confirming before each election that the RCTab computer is set up as intended. |
| [System Operations](operations/index.md) | Running RCTab for an election, with [Errors, Messages and Recovery](operations/errors-and-recovery.md), [Logic and Accuracy Testing](operations/logic-and-accuracy-testing.md) and [Media Transport and Record Storage](operations/media-transport-and-storage.md). |
| [Auditing RCTab Results](auditing.md) | The records RCTab provides for audits and how to check its results, including by hand. |
| [Maintenance and Troubleshooting](maintenance.md) | Maintaining an RCTab computer, diagnosing problems, and the parts and materials needed. |
| [Training and Personnel](training-and-personnel.md) | The staff and training a jurisdiction needs, and which functions the jurisdiction and RCVRC each perform. |
| [Development, Testing and Quality Assurance](development-and-quality-assurance.md) | How RCTab is developed, reviewed, tested and released, and the tests RCVRC runs on every change. |
| [Change Notes](change-notes.md) | Changes to RCTab between v1.3.1 and v2.1.1. |
| [Requirements Crosswalk](requirements-crosswalk.md) | Each VVSG 2.0 requirement met through documentation, and the pages that meet it. |

## Related documents

- [RCTab User Guide](../user_guide/user_guide.md): step-by-step operation of RCTab's interface, with an [extended guide](../user_guide/user_guide_extended.md) to every setting.
- [RCTab source code and releases](https://github.com/BrightSpots/rcv) on GitHub, including the published installer and its SHA-512 checksums for each release.
- [VVSG 2.0](https://www.eac.gov/voting-equipment/voluntary-voting-system-guidelines), published by the U.S. Election Assistance Commission.
