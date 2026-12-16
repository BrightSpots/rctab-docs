# Setup Inspection

Before RCTab is used for an election, a two-person team inspects the RCTab computer to confirm it is set up as intended: the right RCTab software from a verified installer, no leftover election data, the correct date and time, and communications turned off. Do this inspection before logic and accuracy testing for each election, and again after any maintenance or repair.

Record the inspection in the use log: the date, the team members, the result of each step below, and anything found and corrected.

## 1. Check the date and time

Sign in to the computer and confirm that the date, time and time zone are correct. RCTab uses the computer's clock to name its output files and to timestamp its logs.

## 2. Inspect the RCTab software

1. Start RCTab and confirm that the log panel shows the expected version.
2. Insert the baseline media holding the RCTab installer for that version (see [Baseline Image and Replication](installation/baseline-image.md)). Open Command Prompt and run:

    ```
    certutil -hashfile "<path to installer>" SHA512
    ```

    Both team members confirm that the result matches the installer hash recorded for that version, and that the recorded golden hash matches the release. If the installer hash does not match, stop and contact RCVRC.

### Reinstalling RCTab on demand

When the integrity of the installed RCTab software needs to be confirmed, reinstall it from the verified baseline installer. The reinstalled copy is then known to come from that installer. Reinstall on demand, for example:

- after maintenance or repair of the computer;
- if the computer may have been used outside the two-person procedure, or anything else suggests the software may have changed; or
- when the jurisdiction, an auditor or a test laboratory asks for it.

To reinstall, verify the baseline installer's hash as in step 2, uninstall RCTab, install RCTab from the baseline installer following [Installing RCTab](installation/index.md#installing-rctab), and confirm the version shown when RCTab starts. Record the reinstallation in the use log.

## 3. Inspect election information storage

RCTab keeps no vote totals, counters or other election state between runs. Each tabulation reads its contest configuration and CVR files from scratch and writes its results and audit log to a new, timestamped folder. There are therefore no stored values inside RCTab to inspect or reset before an election.

The election information that changes during an election is held in files, which the team inspects:

1. Open the output folder to be used for the election and confirm that it holds no results for the election being conducted. Keep the results of logic and accuracy testing in a separate output folder.
2. Confirm that the contest configuration files to be used are the approved versions, as described in [Logic and Accuracy Testing](operations/logic-and-accuracy-testing.md).

## 4. Inspect communications

RCTab has no communications functions; this step confirms that the computer's own communications are turned off.

1. Confirm that no network cable is connected to the computer.
2. Open the computer's network settings and confirm that Wi-Fi and Bluetooth, if present, are off and that the computer is not connected to any network.

If any communication capability is on, turn it off and record what was found.

## 5. Run logic and accuracy testing

Complete the inspection by running [Logic and Accuracy Testing](operations/logic-and-accuracy-testing.md), which confirms that RCTab tabulates correctly on this computer with this election's configuration.

## If something is wrong

If any step finds a problem, stop, record it, and do not use the computer for the election until the cause is understood and corrected. If the RCTab software may have been tampered with, reinstall it from the baseline installer. If the computer itself may have been tampered with, use a different [Windows computer](system-overview.md#the-windows-computer) and install RCTab on it from the baseline installer.
