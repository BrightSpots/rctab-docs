# Baseline Image and Replication

The baseline for each version of RCTab is the verified RCTab release itself, identified by two hashes:

- **The installer hash:** the SHA-512 hash of the Windows installer, `rctab_<version>_Windows_X64.exe`, published with the release in `rctab_<version>_Windows_X64.exe.sha512`. Every RCTab computer is set up from an installer with this hash.
- **The golden hash:** the hash of the contents of the release's application image, published in `rctab_<version>_Windows_X64.zip.golden.sha512`. A [trusted build](trusted-build.md) of the published source code produces the same golden hash, which ties the release to its source code.

The Windows configuration of each RCTab computer is reproduced by following the [Windows Hardening Procedure](../security/windows-hardening.md).

!!! warning "To do"
    Decide how to address the requirement that the baseline be verified with a digital signature.

## Recording the baseline

When a jurisdiction first installs a version of RCTab:

1. Verify the installer against its published hash, as described in [Installing RCTab](index.md#installing-rctab).
2. Record, in the use log and in the jurisdiction's election records kept outside the RCTab computer, the RCTab version, the installer hash and the golden hash. Both team members check the recorded values against the release page.
3. Keep the verified installer and its `.sha512` file on trusted, write-protected media (see [Storage Media Preparation](storage-media.md)), labeled as the RCTab baseline for that version, and store it with the jurisdiction's other RCTab media.

## Replicating the configuration on other computers

To set up another RCTab computer:

1. Harden the computer with the [Windows Hardening Procedure](../security/windows-hardening.md).
2. Take the installer from the baseline media and confirm that its SHA-512 hash matches the recorded installer hash.
3. Install RCTab from it, following [Installing RCTab](index.md#installing-rctab), and confirm the version shown when RCTab starts.

Every computer set up this way runs RCTab from the same verified installer as the baseline.
