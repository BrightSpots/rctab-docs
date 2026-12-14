# VVSG 2.0 Requirements Crosswalk

This page maps each VVSG 2.0 requirement that RCTab meets through its documentation to the TDP pages that meet it. Requirements that RCTab meets through its functions are verified by the test laboratory's testing and are not listed here, except where a TDP page supports the test.

The **Basis** column shows how RCTab meets each requirement:

- **Documentation:** the TDP pages listed contain the information the requirement asks for.
- **Procedural:** the requirement is met by a procedure that the jurisdiction follows, described on the pages listed.
- **Tested:** the requirement is verified by testing; the pages listed describe the procedure or information the test relies on.

| Requirement | Title | Basis | TDP pages |
|---|---|---|---|
| 1.1.2-C | Use of test ballots | Tested | [Logic and Accuracy Testing](operations/logic-and-accuracy-testing.md) |
| 1.3-A | Reporting of manufacturer-performed tests | Documentation | [Development, Testing and Quality Assurance](development-and-quality-assurance.md) |
| 1.3-B | Coverage of manufacturer-performed tests | Documentation | [Development, Testing and Quality Assurance](development-and-quality-assurance.md) |
| 2.1.1-A | General build quality | Documentation | [Development, Testing and Quality Assurance](development-and-quality-assurance.md) |
| 2.4-A | Modularity | Tested | [Development, Testing and Quality Assurance](development-and-quality-assurance.md); [System Overview](system-overview.md) |
| 2.5.1-C | Prevent tampering with code | Procedural | [Software and Data Integrity](security/software-and-data-integrity.md); [Windows Hardening](security/windows-hardening.md); [Setup Inspection](setup-inspection.md); [Trusted Build](installation/trusted-build.md) |
| 2.5.1-D | Prevent tampering with data | Procedural | [Software and Data Integrity](security/software-and-data-integrity.md); [Audit Log](security/audit-log.md) |
| 3.1.1-D | Identify software and firmware by origin | Documentation | [System Overview](system-overview.md); [Procurement of RCTab and COTS Software](installation/procurement.md) |
| 3.1.1-E | Traceability of procured software | Documentation | [System Overview](system-overview.md); [Procurement of RCTab and COTS Software](installation/procurement.md) |
| 3.1.3-A | System security documentation | Documentation | [System Security](security/index.md) |
| 3.1.3-B | Access control implementation | Documentation | [Access Control](security/access-control.md); [Windows Hardening](security/windows-hardening.md) |
| 3.1.3-D | Audit procedures | Documentation | [Auditing RCTab Results](auditing.md); [Audit Log](security/audit-log.md) |
| 3.1.4-A | Software installation documentation | Documentation | [Software Installation](installation/index.md) |
| 3.1.4-B | Software information | Documentation | [System Overview](system-overview.md) |
| 3.1.4-D | Election specific software identification | Documentation | [Software Installation](installation/index.md) |
| 3.1.4-E | Installation software and hardware | Documentation | [Software Installation](installation/index.md) |
| 3.1.4-F | Software installation procedures | Documentation | [Software Installation](installation/index.md) |
| 3.1.4-G | Baseline image creation | Documentation | [Baseline Image and Replication](installation/baseline-image.md); [Trusted Build](installation/trusted-build.md) |
| 3.1.4-H | Programmed device configuration replication | Documentation | [Baseline Image and Replication](installation/baseline-image.md) |
| 3.1.4-J | Procurement of voting system software | Documentation | [Procurement of RCTab and COTS Software](installation/procurement.md) |
| 3.1.4-K | Open market procurement of COTS software | Documentation | [Procurement of RCTab and COTS Software](installation/procurement.md) |
| 3.1.4-L | Erasable storage media preparation | Documentation | [Storage Media Preparation](installation/storage-media.md) |
| 3.1.4-M | Trusted storage media | Documentation | [Storage Media Preparation](installation/storage-media.md) |
| 3.1.5-A | System operations documentation | Documentation | [System Operations](operations/index.md) |
| 3.1.5-B | Support training | Documentation | [System Operations](operations/index.md); [Training and Personnel](training-and-personnel.md) |
| 3.1.5-C | Functions and modes | Documentation | [System Operations](operations/index.md) |
| 3.1.5-D | Roles | Documentation | [System Operations](operations/index.md); [Training and Personnel](training-and-personnel.md) |
| 3.1.5-E | Conditional actions | Documentation | [Errors, Messages and Recovery](operations/errors-and-recovery.md) |
| 3.1.5-F | References | Documentation | [System Operations](operations/index.md) |
| 3.1.5-H | Readiness testing | Documentation | [Logic and Accuracy Testing](operations/logic-and-accuracy-testing.md); [Setup Inspection](setup-inspection.md) |
| 3.1.5-I | Features | Documentation | [Inputs, outputs and displays](operations/index.md#inputs-outputs-and-displays); [Data Formats](data-formats.md) |
| 3.1.5-J | Support | Documentation | [Errors, Messages and Recovery](operations/errors-and-recovery.md) |
| 3.1.5-K | Transportation and storage | Documentation | [Media Transport and Record Storage](operations/media-transport-and-storage.md) |
| 3.1.6-C | Maintenance viewpoint | Documentation | [Maintenance and Troubleshooting](maintenance.md) |
| 3.1.6-D | Equipment overview details | Documentation | [Maintenance and Troubleshooting](maintenance.md) |
| 3.1.6-E | Maintenance procedures | Documentation | [Maintenance and Troubleshooting](maintenance.md) |
| 3.1.6-F | Preventive maintenance procedures | Documentation | [Maintenance and Troubleshooting](maintenance.md) |
| 3.1.6-G | Troubleshooting procedure details | Documentation | [Maintenance and Troubleshooting](maintenance.md) |
| 3.1.6-I | Parts and materials | Documentation | [Parts and materials](maintenance.md#parts-and-materials) |
| 3.1.6-J | Approved parts list | Tested | [Parts and materials](maintenance.md#parts-and-materials) |
| 3.1.7-A | Training documentation | Documentation | [Training and Personnel](training-and-personnel.md) |
| 3.1.7-B | Personnel | Documentation | [Training and Personnel](training-and-personnel.md) |
| 3.1.7-C | User functions versus manufacturer functions | Documentation | [Training and Personnel](training-and-personnel.md) |
| 3.2-B | Minimum properties included in the setup inspection process | Documentation | [Setup Inspection](setup-inspection.md) |
| 3.2-E | Software integrity verification procedure | Documentation | [Setup Inspection](setup-inspection.md) |
| 3.2-H | Variable value inspection procedure | Documentation | [Setup Inspection](setup-inspection.md) |
| 3.2-M | Communications on/off status inspection procedure | Procedural | [Setup Inspection](setup-inspection.md); [Windows Hardening](security/windows-hardening.md) |
| 3.3-A | System security, system event logging | Documentation | [Audit Log](security/audit-log.md) |
| 3.3-B | Specification of common data format usage | Documentation | [Data Formats](data-formats.md) |
| 4.2-B | Public documented manufacturer formats | Documentation | [Data Formats](data-formats.md) |
| 9.1.4-B | Documented procedure | Documentation | [Auditing RCTab Results](auditing.md) |
| 9.2-A | Audit support documentation | Documentation | [Auditing RCTab Results](auditing.md); [Audit Log](security/audit-log.md) |
| 9.3-A | Data protection requirements for audit records | Procedural | [Audit Log](security/audit-log.md); [Software and Data Integrity](security/software-and-data-integrity.md) |
| 14.1-D | Procedural and operational security | Documentation | [Procedural and operational security](security/index.md#procedural-and-operational-security); [Access Control](security/access-control.md) |
