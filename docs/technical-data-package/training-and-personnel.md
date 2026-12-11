# Training and Personnel

This page describes the staff and training a jurisdiction needs to operate and maintain RCTab, and which functions are carried out by the jurisdiction and which by RCVRC.

## Personnel

Every function that uses the RCTab computer is carried out by a two-person team, both members trained in RCTab and in its security procedures (see [Access Control](security/access-control.md)). A jurisdiction should train more than one team, so that a trained team is always available. The jurisdiction's rules on who may take part in tabulation, such as rules on partisan balance, also apply.

| Function | What it involves for RCTab                                                                                                                                                                | Personnel | Skills                                                                                                                                         |
|---|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---|------------------------------------------------------------------------------------------------------------------------------------------------|
| Election preparation | Creating each RCV contest's RCTab configuration and having it approved. | Two-person team, and the approving election official | Knowledge of the jurisdiction's RCV rules                                                                                                      |
| Central count operations | Setup inspection, logic and accuracy testing, tabulation, and copying out results                                                                                                         | Two-person team | Using a desktop application; copying files between folders and removable media; reading RCV round-by-round results                             |
| Diagnosing faults in hardware or software | Reading RCTab's messages and logs, and running the [Diagnostics](operations/index.md#diagnostics)                                                                                         | Two-person team | Using a desktop application; reading log files; familiarity with this TDP's [Errors, Messages and Recovery](operations/errors-and-recovery.md) |
| Corrective maintenance | Reinstalling RCTab from the baseline installer; correcting Windows faults or rebuilding the computer; replacing hardware                                                                  | Two-person team | Installing software from a verified installer; Windows administration for rebuilds                                                             |
| Testing to verify a correction | Setup inspection and logic and accuracy testing after the correction                                                                                                                      | Two-person team | As for central count operations                                                                                                                |

RCTab has no functions at polling places, so no polling place staff operate it.

## Functions carried out by the jurisdiction and by RCVRC

The jurisdiction's staff carry out every function on the RCTab computer, including installation, operation, maintenance and audits. No function requires RCVRC staff to be present.

Only RCVRC:

- produces and publishes RCTab releases
- supplies RCTab on encrypted USB drives, when a jurisdiction requests it; and
- provides training and technical support on request.

Jurisdictions must not modify RCTab's software.

## Training

Staff who operate and maintain RCTab need training in:

- ranked choice voting and the jurisdiction's RCV rules;
- creating, checking and approving contest configurations, and running and verifying tabulations, using the User Guide and [System Operations](operations/index.md);
- the security procedures in the [Security](security/index.md) section, including the two-person team, the use log and media handling;
- setup inspection, logic and accuracy testing with the RCVRC LAT test deck, and auditing; and
- for staff who maintain the computer, the [Windows Hardening Procedure](security/windows-hardening.md), [Software Installation](installation/index.md) and [Maintenance and Troubleshooting](maintenance.md).

RCVRC provides training on request, by video call, in person or through tutorial videos, as agreed with the jurisdiction. Training typically takes 2 to 6 hours. Teams should practise a complete tabulation, from loading CVRs to verifying results, before their first election, for example by running the LAT test deck.
