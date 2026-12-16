# Baseline Image and Replication

The baseline for each version of RCTab is the verified RCTab release itself

- **The installer hash:** the SHA-512 hash of the Windows installer, `rctab_<version>_Windows_X64.exe`, published with the release in `rctab_<version>_Windows_X64.exe.sha512`. Every RCTab computer is set up from an installer with this hash.

The computer and its Windows configuration are not part of the baseline: RCTab does not depend on a particular computer or Windows configuration (see [The Windows computer](../system-overview.md#the-windows-computer)). What is replicated is the RCTab installation.

!!! warning "To do"
    Decide how to address the requirement that the baseline be verified with a digital signature.

## Recording the baseline

When a jurisdiction first installs a version of RCTab:

1. Verify the installer against its published hash, as described in [Installing RCTab](index.md#installing-rctab).
2. Record, in the use log and in the jurisdiction's election records kept outside the RCTab computer, the RCTab version, the installer hash and the golden hash. Both team members check the recorded values against the release page.
3. Keep the verified installer and its `.sha512` file on trusted, write-protected media (see [Storage Media Preparation](storage-media.md)), labeled as the RCTab baseline for that version, and store it with the jurisdiction's other RCTab media.

## Replicating the configuration on other computers

To set up another RCTab computer:

1. Choose any [Windows computer](../system-overview.md#the-windows-computer).
2. Take the installer from the baseline media and confirm that its SHA-512 hash matches the recorded installer hash.
3. Install RCTab from it, following [Installing RCTab](index.md#installing-rctab), and confirm the version shown when RCTab starts.

Every computer set up this way runs RCTab from the same verified installer as the baseline.
