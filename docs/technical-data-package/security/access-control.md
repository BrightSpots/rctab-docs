# Access Control

RCTab has no user accounts or passwords of its own, and anyone who can start it can use all of its functions. Access to RCTab, its software and its files is controlled by who can enter the room where the RCTab computer is kept, by the computer's password, and above all by the requirement that RCTab is only ever used by a two-person team. This page sets out the access control policy RCTab was designed to operate under, a template for a jurisdiction's own policy, and the account used on the computer.

## Access control policy

RCTab was designed to operate under the following policy.

1. **Two-person team.** Every use of the RCTab computer, for any purpose, is carried out by a team of at least two people. Both are present for the whole session, and both are trained in RCTab and in the security procedures in this section, so that each can recognize when a step is skipped or done incorrectly. No one uses the computer alone.
2. **Use log.** The team records each session in a written log: the names of both team members, the purpose, and the start and end times. The log is kept with the election records for the jurisdiction's retention period.
3. **Protected password.** Signing in to the computer requires a password, which is known only to the staff authorized to use the computer and is never entered without the other team member present.
4. **Controlled physical access.** The computer and its removable media are kept in a locked room, entry to which is restricted and logged. See [Physical security](index.md#physical-security).
5. **No network access.** The computer is never connected to a network, so it can be used only by someone in the room with it.
6. **Single level of access within RCTab.** Anyone who can start RCTab can create and edit contest configurations, check ballot counts, tabulate and convert CVRs. The two-person team, the password and physical access control who can do so.

**Assumptions.** The policy assumes the computer is used only for RCTab, is physically secured, and is secured and updated by the jurisdiction under its own information security policies. See [The Windows computer](../system-overview.md#the-windows-computer).

**Hazards of deviating from this policy.** Anyone who uses the computer alone, or with a partner who does not know the procedures, could change the contest configuration, the CVRs, the RCTab software or the output files, or clear the read-only setting on outputs, without anyone noticing. See also [Hazards of not following these procedures](index.md#hazards-of-not-following-these-procedures).

## Privileged accounts

RCTab includes no accounts, privileged or otherwise, and creates none. The only account involved in using it is the Windows account the jurisdiction signs in with:

| Account | Purpose | Capabilities | How to disable |
|---|---|---|---|
| Windows account | Signing in to the computer, and installing and running RCTab | Full use of RCTab and its files, and whatever else the jurisdiction allows the account | The jurisdiction disables it in Windows when it is no longer needed. Change its password when team membership changes. |

## Access control policy template

Jurisdictions should complete and keep a copy of this template with their election records.

| Item | Jurisdiction's entry |
|---|---|
| Location of the RCTab computer and who can enter the room | |
| Staff authorized to use the RCTab computer as part of a two-person team | |
| How team members are trained in RCTab's security procedures, and when | |
| Staff who hold the Windows account password | |
| Where the use log is kept, and for how long | |
| How often the password is changed | |
| Information security policy that covers the RCTab computer | |
| Who may approve installation of RCTab updates or other software | |
| Who keeps the RCTab removable media and where | |

## Output folder

RCTab writes its results to the output folder set on the configuration's **Output** tab, and does not restrict where that folder is. Create one folder for RCTab results, such as `C:\RCTab\output`, and use it for every tabulation, so that results are kept in one known place.
