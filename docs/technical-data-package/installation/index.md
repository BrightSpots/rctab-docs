# Software Installation

This section lists the software installed on an RCTab computer and describes how to install RCTab. Installation is done by a two-person team (see [Access Control](../security/access-control.md)) after the computer has been prepared with the [Windows Hardening Procedure](../security/windows-hardening.md).

## Where RCTab may be installed

RCTab can be installed in any folder on the RCTab computer. The folder RCTab writes its results to is the only one restricted: RCTab refuses to tabulate if the output folder is anywhere under `C:\Users`, which includes the Windows user folders such as Desktop, Documents and Downloads. See [Output folder](../security/access-control.md#output-folder).

## Software installed on an RCTab computer

| Software | How it is installed | Election-specific |
|---|---|---|
| Microsoft Windows, its updates and Microsoft Defender definitions | [Windows Hardening Procedure](../security/windows-hardening.md) | No |
| LibreOffice and XML Notepad | [Windows Hardening Procedure](../security/windows-hardening.md) | No |
| RCTab, including its Java runtime and libraries | This page | Yes |

The full identification of each piece of software, including versions and manufacturers, is in the [System Overview](../system-overview.md#software-inventory).

### Election-specific software

RCTab is the only election-specific software on the computer. It is the same software for every election: nothing is programmed or installed for a particular election. The contest configuration files and CVR files used for an election are data that RCTab reads; they are not installed software.

## Software and hardware needed to install RCTab

- The RCTab Windows installer for the version being installed, `rctab_<version>_Windows_X64.exe`, and its hash file, `rctab_<version>_Windows_X64.exe.sha512`, obtained as described in [Procurement](procurement.md). The installer contains everything RCTab needs, including its Java runtime; nothing else has to be installed first.
- Trusted removable media holding the installer and hash file, prepared as described in [Storage Media Preparation](storage-media.md).
- The RCTab computer, hardened and with the [output folder created](../security/access-control.md#output-folder).
- Windows Command Prompt, which is part of Windows, to verify hashes.

## Installing RCTab

1. **Verify the installer.** Insert the removable media into the RCTab computer. Open Command Prompt and run:

    ```
    certutil -hashfile "<path to installer>" SHA512
    ```

    Compare the result with the hash in the `.sha512` file and with the hash published for the installer in the release (see [Procurement](procurement.md)). Both team members compare it, character by character. If the hashes do not match, stop and do not install; contact RCVRC.

2. **Run the installer.** Double-click the installer. Because the installer comes from the internet, Windows may show a "Windows protected your PC" warning; select **More info**, then **Run anyway**. Do this only after the hash has been verified in step 1.

3. **Choose the installation folder.** When the installer asks where to install RCTab, accept the suggested folder or choose another. Record the folder used.

    !!! note "Screenshot placeholder"
        RCTab installer screen for choosing the installation folder.

4. **Finish the installation.** The installer adds RCTab to the Start menu and creates a desktop shortcut.

5. **Confirm the version.** Start RCTab. The first lines of the log panel at the bottom of the window show `Launching RCTab version <version>...`. Confirm the version is the one you intended to install, then close RCTab.

    !!! note "Screenshot placeholder"
        RCTab window showing the version in the log panel after launch.

6. **Record the baseline.** Record the installer's verified hash and the release's golden hash as the baseline for this version, as described in [Baseline Image and Replication](baseline-image.md).

7. **Record the installation** in the use log: the date, the team members, the RCTab version, the installer's hash and the installation folder.

!!! warning "To do"
    Confirm the installer's folder-selection behavior and the installed folder layout for v2.1.1, and confirm the exact text of the launch message.

## Updating or removing RCTab

To install a new version, follow this page again with the new version's installer, and record the new version's baseline. To remove RCTab, open **Settings → Apps → Installed apps**, select RCTab and choose **Uninstall**. Removing RCTab does not delete contest configurations, CVRs or results stored in other folders.
