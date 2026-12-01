# Windows Hardening Procedure

This procedure prepares a Windows computer to run RCTab. It is performed by a two-person team before RCTab is first installed, and again whenever the computer is rebuilt. Hardening removes or turns off everything the computer does not need, so that nothing on it can be used to reach or alter RCTab, its inputs or its outputs.

!!! warning "To do"
    Confirm the supported Windows versions and editions for v2.1.1 and review each step below against them. The steps were written for Windows 10 Pro.

## Before you begin

You need:

- the computer, meeting the requirements in [Approved parts](../maintenance.md);
- a Windows installation USB drive, made from Microsoft's official installation media;
- a separate computer with internet access, used only to download updates and installers; and
- removable media prepared as described in [Storage Media Preparation](../installation/storage-media.md), for moving files from the internet-connected computer to the RCTab computer.

The computer must contain only this software:

| Software | Purpose |
|---|---|
| Microsoft Windows | Operating system |
| RCTab | Tabulation |
| LibreOffice | Viewing CVR exports and RCTab's CSV output |
| XML Notepad | Viewing XML CVR files, for example to find a contest ID |

Command Prompt and Notepad, which are part of Windows, must remain available. No other software may be installed unless the jurisdiction authorizes it.

!!! warning "To do"
    Confirm the LibreOffice and XML Notepad versions and their published SHA-256 hashes for v2.1.1.

Like every use of the computer, this procedure is carried out by a two-person team; see [Access Control](access-control.md). Choose the staff who will hold the firmware password and the Windows account password. Use strong passwords and record them securely.

## 1. Set the firmware password and startup settings

1. Start the computer and open its firmware (BIOS or UEFI) settings. The key to press varies by manufacturer.
2. Set an administrator password for the firmware settings. If this password is lost, it cannot be recovered.
3. Turn on Secure Boot.
4. Allow startup from USB only for as long as it takes to install Windows (step 2), then turn it off again.
5. Turn off any network boot (PXE), wireless and Bluetooth options the firmware provides.

## 2. Install Windows offline

1. Start the computer from the Windows installation USB drive and install Windows, erasing the existing contents of the drive.
2. Do not connect to a network. When setup asks to connect, choose the option to continue without internet.
3. Create a local Windows account when asked who will use the computer, with a strong password. This is the only account used on the computer.
4. Turn off all optional diagnostic data, location, advertising and other privacy options when asked.
5. When setup is complete, restart, enter the firmware settings and turn off startup from USB.

!!! note "Screenshot placeholder"
    Windows setup screen where the option to continue without internet is chosen.

## 3. Prepare updates on the internet-connected computer

On the separate internet-connected computer, download to the prepared removable media:

- current Windows updates for the RCTab computer's Windows version, from the Microsoft Update Catalog;
- current Microsoft Defender Antivirus definitions, from Microsoft's security intelligence download page;
- any hardware drivers the RCTab computer needs, from the computer manufacturer; and
- the LibreOffice and XML Notepad installers, from their official websites.

Verify each installer's SHA-256 hash against the hash its publisher provides before copying it.

## 4. Apply updates and install supporting software

On the RCTab computer:

1. Install the Windows updates and drivers from the removable media, restarting when asked.
2. Run the Defender definitions file to update Microsoft Defender Antivirus. Open **Virus & threat protection** and confirm that protection updates show as up to date.
3. Install LibreOffice and XML Notepad with their default settings.

## 5. Encrypt the drive

1. Open **Control Panel → System and Security → BitLocker Drive Encryption**.
2. Select **Turn on BitLocker** for the operating system drive.
3. Save the recovery key to removable media, not to the computer itself, and store it securely with the jurisdiction's other passwords.
4. Choose to encrypt the entire drive, and choose **New encryption mode**.
5. Select **Run BitLocker system check**, continue and restart when asked.

## 6. Turn off networking and remote access

1. Press **Windows+R**, enter `ncpa.cpl`, and disable every network connection listed (right-click each, then **Disable**).
2. Open Command Prompt as administrator and run:

    ```
    netsh interface show interface
    ```

    For each interface listed, run the following, replacing `<name>` with the interface name:

    ```
    netsh interface set interface "<name>" disable
    ```

3. Open **Settings → System → Remote Desktop** and confirm Remote Desktop is off.
4. Open **Control Panel → System and Security → Windows Defender Firewall** and confirm the firewall is on for all network profiles.
5. Turn Bluetooth off in **Settings**.

## 7. Seal unused ports

Seal every external port with tamper-evident seals except those needed for power, displays, and one USB port for removable media. Record the seal numbers. See [Physical security](index.md#physical-security).

## 8. Continue to installation

Create the output folder described in [Access Control](access-control.md#output-folder), then install RCTab as described in [Software Installation](../installation/index.md).

!!! note
    Some of these settings are hard to reverse once applied. Install and configure all software before turning off networking and sealing ports. For questions about non-RCTab software, follow its manufacturer's current guidance or consult an information security professional.
