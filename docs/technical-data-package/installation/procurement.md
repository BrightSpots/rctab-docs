# Procurement of RCTab and COTS Software

This page describes where RCTab and the commercial off-the-shelf (COTS) software it runs with must be obtained, and how to confirm that what was obtained is authentic.

## RCTab

RCTab must be obtained from one of these trusted sources:

- **RCTab's official release page,** [github.com/BrightSpots/rcv/releases](https://github.com/BrightSpots/rcv/releases), where RCVRC publishes each version of RCTab.
- **A USB drive supplied by RCVRC** on request. RCVRC supplies RCTab on hardware-encrypted, PIN-protected USB drives that RCVRC has fully formatted before loading. RCVRC sends the PIN separately from the drive.
- **A trusted build** of RCTab made from its published source code, as described in [Trusted Build](trusted-build.md).

Do not install RCTab obtained from any other source.

### Files in each release

Each RCTab release on the official release page includes, for Windows:

| File | Contents |
|---|---|
| `rctab_<version>_Windows_X64.exe` | The RCTab installer, used for installation |
| `rctab_<version>_Windows_X64.exe.sha512` | The SHA-512 hash of the installer |
| `rctab_<version>_Windows_X64.zip` | The RCTab application image, used to check a trusted build |
| `rctab_<version>_Windows_X64.zip.sha512` | The SHA-512 hash of the zip file |
| `rctab_<version>_Windows_X64.zip.golden.sha512` | The *golden hash* of the zip file's contents, independent of file timestamps; see [Trusted Build](trusted-build.md) |
| `rctab_<version>_Windows_X64.cache.zip` and its `.sha512` | The libraries and build tools needed to build RCTab without internet access |
| `rctab_<version>_Windows_X64.checksums.csv` and its `.sha512` | SHA-1 and SHA-256 checksums of every library in the cache, with links to the checksums Maven Central publishes for the same files |

The release page also identifies the source code commit the release was built from.

### Confirming authenticity

Before installation, confirm the installer's SHA-512 hash matches the hash published with the release, as described in [Installing RCTab](index.md#installing-rctab). Download the hash file directly from the release page, not from another copy, so that a tampered installer cannot be matched by a tampered hash file. When RCTab comes on an RCVRC-supplied USB drive, compare its hash with the hash on the official release page.

## COTS software and hardware

All COTS software and hardware used with RCTab is obtained on the open market, directly from its manufacturer or an authorized reseller:

| Item | Source |
|---|---|
| Microsoft Windows | Microsoft or an authorized reseller; installation media made with Microsoft's official tools |
| Windows updates and Microsoft Defender definitions | Microsoft Update Catalog and Microsoft's security intelligence download page |
| LibreOffice | [libreoffice.org](https://www.libreoffice.org), verified against the SHA-256 hash published there |
| XML Notepad | Its official Microsoft project site, verified against the published SHA-256 hash |
| Computer and removable media | The manufacturer or an authorized reseller; see [Maintenance and Troubleshooting](../maintenance.md) |

RCTab's own third-party libraries are part of the RCTab release and are not obtained separately; their sources are described in [Provenance of procured software](../system-overview.md#provenance-of-procured-software).
