# Storage Media Preparation

RCTab is installed, and Windows updates and supporting software are brought to the RCTab computer, on removable storage media, usually USB drives. This page describes how those media are kept trusted and how they are erased before use. How media are handled when moving CVRs and results during an election is described in [Media Transport and Record Storage](../operations/media-transport-and-storage.md).

## Trusted storage media

Install software on the RCTab computer only from trusted storage media. Storage media are trusted when all of the following are true:

- **Dedicated.** The media are used only for RCTab and the RCTab computer, and are labeled as such.
- **Obtained new or erased.** The media are new from the manufacturer or an authorized reseller, or an RCVRC-supplied RCTab USB drive, and have been erased as described below before first use.
- **Controlled.** When not in use, the media are kept with the RCTab computer in the locked room, and they are handled only by a two-person team. See [Physical security](../security/index.md#physical-security).
- **Write-protected when possible.** If the media have a write-protect switch, switch it on after loading the software and before inserting the media into the RCTab computer. Read-only media such as a finalized CD-R are also suitable.
- **Verified.** Every installer copied from the media is checked against its published hash on the RCTab computer before it is used. See [Installing RCTab](index.md#installing-rctab).

RCVRC-supplied RCTab USB drives are hardware-encrypted and PIN-protected. Keep the PIN separately from the drive.

## Erasing storage media before use

Before media are first used for RCTab, and before media are reused for a different purpose (for example, to carry software updates after carrying CVRs), remove everything previously stored on them:

1. On the computer used to prepare the media, open **File Explorer** and select **This PC**.
2. Right-click the drive and select **Format**.
3. Leave the settings as they are, but clear the **Quick Format** check box so that the whole drive is overwritten.
4. Select **Start** and confirm the warning that all data will be erased.
5. When formatting finishes, label the media with its purpose and the date it was prepared.

For an RCVRC-supplied encrypted USB drive, unlock it with its PIN before formatting.

Then copy onto the media only the files needed for the task, such as the RCTab installer and its hash file.
