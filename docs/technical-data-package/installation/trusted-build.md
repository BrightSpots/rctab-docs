# Trusted Build

A trusted build produces RCTab from its reviewed source code under controlled conditions, so that a test laboratory or jurisdiction can confirm that the RCTab they install was built from that source code and nothing else. RCTab's build is reproducible: the same source code and the same build tools produce an application whose files are identical to those in RCVRC's release, which can be confirmed with the release's golden hash.

## What is needed

| Item | Source |
|---|---|
| RCTab source code for the release | The release's tag at [github.com/BrightSpots/rcv](https://github.com/BrightSpots/rcv). The release page names the commit; GitHub shows whether the commit carries a verified signature. |
| Eclipse Temurin JDK 21.0.7 | [adoptium.net](https://adoptium.net), verified against the checksum published there |
| Gradle 8.14 | Downloaded automatically by the Gradle wrapper included with the source code, or, for an offline build, from [gradle.org/releases](https://gradle.org/releases/) |
| Libraries and build plugins | Downloaded by Gradle from Maven Central, or, for an offline build, the release's `cache.zip` file with its `checksums.csv` file |
| Build computer | A Windows computer with no other development tools installed, dedicated to the build |

## Building with internet access

1. Install the Temurin JDK 21.0.7 and confirm that `java -version` reports it.
2. Download and extract the source code for the release tag.
3. Open Command Prompt in the extracted source folder and run:

    ```
    gradlew.bat jlinkZip
    ```

    This builds the RCTab application image as `build\rcv.zip`.

4. To also build the Windows installer, run:

    ```
    gradlew.bat jpackage
    ```

    The installer is written to `build\jpackage`.

## Building without internet access

For a build on an air-gapped computer, bring the following on trusted media (see [Storage Media Preparation](storage-media.md)): the JDK installer, Gradle, the source code, and the release's `cache.zip` and `checksums.csv` files with their `.sha512` files. Verify each file's hash before use. Then:

1. Install the JDK and Gradle, and put Gradle on the system path.
2. Run `gradle --stop` to stop any running Gradle process.
3. Delete the folder `%USERPROFILE%\.gradle\caches` if it exists.
4. Extract `cache.zip` so that its `caches` folder is at `%USERPROFILE%\.gradle\caches`.
5. Optionally, check each library in the cache against `checksums.csv`, according to the jurisdiction's or laboratory's policy.
6. In the source folder, run `gradle assemble --offline` and confirm it completes without errors.
7. Run `gradle jlinkZip --offline` to build the application image, and `gradle jpackage --offline` to build the installer.

## Verifying the build against the release

Zip files record the time each file was created, so the hash of a zip file changes every time it is built. To compare builds, RCTab uses a *golden hash* of the zip file's contents: each file in the zip is hashed, the list of files and their hashes is sorted, and the sorted list is hashed. The release publishes this value as `rctab_<version>_Windows_X64.zip.golden.sha512`.

1. In the source folder, run:

    ```
    .github\actions\sha-of-zip.bat build\rcv.zip 512
    ```

    The first line of output is the golden hash of the build. The script then lists the hash of every file it included.

2. Compare the golden hash with the contents of the release's `.golden.sha512` file. If they match, the files in the trusted build are identical to those in the release.
3. Record the trusted build: the date, the people present, the source commit, the tool versions, and the golden hash.

!!! warning "To do"
    Confirm whether the Windows installer is byte-for-byte reproducible, and agree with SLI how the trusted build will be witnessed and recorded.
