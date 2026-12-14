# Access Control

RCTab has no user accounts or passwords of its own, and anyone who can start it can use all of its functions. Access to RCTab, its software and its files is controlled by who can enter the room where the RCTab computer is kept, by the computer's passwords, and above all by the requirement that RCTab is only ever used by a two-person team. This page sets out the access control policy RCTab was designed to operate under, a template for a jurisdiction's own policy, and the passwords that protect the computer.

## Access control policy

RCTab was designed to operate under the following policy.

1. **Two-person team.** Every use of the RCTab computer, for any purpose, is carried out by a team of at least two people. Both are present for the whole session, and both are trained in RCTab and in the security procedures in this section, so that each can recognize when a step is skipped or done incorrectly. No one uses the computer alone.
2. **Use log.** The team records each session in a written log: the names of both team members, the purpose, and the start and end times. The log is kept with the election records for the jurisdiction's retention period.
3. **Protected passwords.** The firmware (BIOS) password and the Windows account password are known only to the staff authorized to use the computer, and are never entered without the other team member present.
4. **Controlled physical access.** The computer and its removable media are kept in a locked room, entry to which is restricted and logged. See [Physical security](index.md#physical-security).
5. **No network access.** The computer is never connected to a network, so the only ways in are physical: the keyboard, display and the one unsealed USB port.
6. **Single level of access within RCTab.** Anyone who can start RCTab can create and edit contest configurations, check ballot counts, tabulate and convert CVRs. The two-person team, the passwords and physical access control who can do so.

**Assumptions.** The policy assumes the computer is dedicated to RCTab, is physically secured, and has been hardened as described in the [Windows Hardening Procedure](windows-hardening.md).

**Hazards of deviating from this policy.** Anyone who uses the computer alone, or with a partner who does not know the procedures, could change the contest configuration, the CVRs, the RCTab software or the output files, or clear the read-only setting on outputs, without anyone noticing. If the firmware password is not set, anyone with physical access can start the computer from other media and bypass Windows. See also [Hazards of not following these procedures](index.md#hazards-of-not-following-these-procedures).

## Privileged accounts and passwords

| Account or password | Purpose | Capabilities | How to disable |
|---|---|---|---|
| Firmware (BIOS) administrator password | Protects the computer's startup settings | Change boot order and firmware security settings | Cannot be disabled. If lost, it cannot be recovered; the computer's manufacturer must reset it. |
| Windows account (created during Windows setup) | The only account used on the computer: install and update Windows and RCTab, and run RCTab | Full control of the computer | Do not disable; it is required to use the computer. Change its password when team membership changes. |
| Windows built-in `Administrator` account | Not used | Full control of the computer | Disabled by default in Windows. Leave it disabled. |

## Access control policy template

Jurisdictions should complete and keep a copy of this template with their election records.

| Item | Jurisdiction's entry |
|---|---|
| Location of the RCTab computer and who can enter the room | |
| Staff authorized to use the RCTab computer as part of a two-person team | |
| How team members are trained in RCTab's security procedures, and when | |
| Staff who hold the firmware password and the Windows account password | |
| Where the use log is kept, and for how long | |
| How often passwords are changed | |
| Who may approve installation of RCTab updates or other software | |
| Who keeps the RCTab removable media and where | |

## Output folder

RCTab writes its results to the output folder set on the configuration's **Output** tab, and does not restrict where that folder is. Create one folder for RCTab results, such as `C:\RCTab\output`, and use it for every tabulation, so that results are kept in one known place.
