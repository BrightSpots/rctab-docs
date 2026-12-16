# Development, Testing and Quality Assurance

This page describes how RCTab is developed, reviewed, tested and released, how its software is divided into modules, and the testing RCVRC performs on each change.

## Development practices

RCTab is developed in the open at [github.com/BrightSpots/rcv](https://github.com/BrightSpots/rcv). These practices keep defects out of each release:

- **Every line of code is reviewed before it enters RCTab.** RCVRC maintains complete control over every line of code that goes into RCTab. No change reaches RCTab's `master` or `develop` branches without a pull request in which a trusted RCTab developer, other than its author, has reviewed every line of the change and approved it. Reviewers check the change against RCTab's design, its coding standards and its tests. GitHub enforces this on both branches:
    - changes can be made only through a pull request, never by pushing directly to the branch;
    - each pull request needs at least one approval from a trusted RCTab developer other than its author before it can be merged; and
    - no one, including repository administrators, can bypass these rules.
- **Version control and branching.** All source code, test data and build scripts are kept in Git. Development follows the GitFlow branching model: changes are made on feature branches, merged into the `develop` branch, and released from tagged commits.
- **Coding standards.** RCTab follows the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html). Checkstyle enforces it on every build, and any warning fails the build.
- **Static analysis.** SpotBugs analyzes every build for common coding defects; a defect fails the build.
- **Automated tests on every change.** Each pull request, and each merge into `develop`, runs the full build, style checks, static analysis and the automated test suite described below, and shows the results on the pull request for the reviewer.
- **Defect tracking.** Defects and requested changes are tracked as issues at [github.com/BrightSpots/rcv/issues](https://github.com/BrightSpots/rcv/issues).
- **Release.** Releases are built by an automated workflow from a tagged commit, on GitHub's hosted build computers, using the exact versions of Java and every library set in the source code. The build is reproducible, and each release publishes SHA-512 hashes of its files and the checksums of every library it was built from. See [Procurement](installation/procurement.md#files-in-each-release) and [Trusted Build](installation/trusted-build.md).

### Components from outside suppliers

RCTab's third-party libraries and Java runtime are obtained only from their maintainers' official distribution channels, at fixed versions, and their checksums are published with each release; see [Provenance of procured software](system-overview.md#provenance-of-procured-software). A new library version is adopted only through a reviewed pull request that passes the full test suite. The [Windows computer](system-overview.md#the-windows-computer) RCTab runs on is a commercial product the jurisdiction obtains from its manufacturer or an authorized reseller; see [Parts and materials](maintenance.md#parts-and-materials).

## Modularity

RCTab's application logic is one Java module, `network.brightspots.rcv`, divided into the functional groups listed in the [System Overview](system-overview.md#architecture). The groups connect only through defined interfaces:

| Group | Interface it provides | Used by |
|---|---|---|
| Contest configuration | `ContestConfig`: validated, read-only access to every setting in a configuration file | All other groups |
| CVR readers | `BaseCvrReader`: each format's reader reads its files and returns a list of `CastVoteRecord` objects | Tabulator session |
| Tabulation | `Tabulator`: takes the list of CVRs and the configuration and returns the round-by-round tallies, transfers and winners | Tabulator session, output |
| Output | `OutputWriter`: takes the tabulation results and writes the report files | Tabulator session |
| Integrity and logging | `AuditableFile`, `Logger`: write files read-only with hashes, and write log entries | All other groups |
| Tabulator session | `TabulatorSession`: runs a complete validation, ballot count, tabulation or conversion | Graphical interface, command line |
| Graphical interface | JavaFX controllers that call `TabulatorSession` | Operators |

Each CVR format has its own reader, and every reader implements the same `BaseCvrReader` interface, so readers can be added or replaced without changing the tabulation code. The tabulation code does not read files or depend on any CVR format, and the interface code does not tabulate.

## Manufacturer testing

RCVRC tests RCTab with an automated regression suite of 99 tests, run on every change as described above. The tabulation tests use real elections from jurisdictions that use RCV, synthetic contests built to exercise specific rules and voter errors, and CVRs in every supported format.

### How the tests are reported

Every test is defined by the following, which together form the manufacturer test report:

| Item | For RCTab's automated tests |
|---|---|
| Requirement under test | The RCTab function or rule the test exercises, given by the test's name in the catalog below |
| Items under test | The RCTab build being tested, and the test's data: a contest configuration and CVR files, kept in the source code under `src/test/resources/network/brightspots/rcv/test_data/<test name>` |
| Pass-fail criteria | For tabulation and conversion tests, every file RCTab writes must match the expected file stored with the test data, and a test of an invalid input must stop with the expected error. For other tests, the test's assertions must pass. |
| Evidence | The files RCTab writes, compared with the expected files, and the test's log |
| Test procedure | The suite runs with `gradlew check` from the source code, automatically on every pull request and merge, and can be run by anyone on their own computer |
| Causes of variation | The only expected differences between runs are the date and time and the RCTab version written into each output file |
| Data normalization | When comparing files, lines and fields holding the generation date and time and the RCTab version are ignored, and JSON files are compared by content rather than by key order. Nothing else is changed. |
| Actual results | See [Test results for v2.1.1](#test-results-for-v211) |
| Tests that cannot be fully performed | The graphical interface tests cover loading configurations and the interface's handling of them; operating the interface by hand is covered by logic and accuracy testing and by the test laboratory. |

### Test results for v2.1.1

!!! warning "To do"
    Record the results of the automated test suite on the v2.1.1 release commit: the commit, the date, the build environment, and the number of tests run and passed.

### Test catalog

The tables below list every automated test, generated from RCTab's source code. Test data folders link to the files on GitHub.

!!! warning "To do"
    Map each RCV variation in the implementation statement to the tests that cover it.

### Tabulation and conversion (`TabulatorTests`, 84 tests)

| Test | Test data |
|---|---|
| Test CVRs with same data but different formats produce same results | — |
| Test Convert to CDF works for CDF | [`conversions_from_cdf`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/conversions_from_cdf) |
| Test Convert to CDF works for Dominion | [`conversions_from_dominion`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/conversions_from_dominion) |
| Test Convert to CDF works for ES&amp;S | [`conversions_from_ess`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/conversions_from_ess) |
| Test Convert to rctab_cvr works for CDF | [`conversions_from_cdf`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/conversions_from_cdf) |
| Test Convert to rctab_cvr works for Dominion | [`conversions_from_dominion`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/conversions_from_dominion) |
| Test Convert to rctab_cvr works for ES&amp;S | [`conversions_from_ess`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/conversions_from_ess) |
| aliases (CDF JSON format) | [`aliases_cdf_json`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/aliases_cdf_json) |
| aliases (ES&amp;S XLSX format) | [`aliases_ess_xlsx`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/aliases_ess_xlsx) |
| NIST XML CDF 2 | [`nist_xml_cdf_2`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/nist_xml_cdf_2) |
| unisyn_xml_cdf_city_tax_collector | [`unisyn_xml_cdf_city_tax_collector`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/unisyn_xml_cdf_city_tax_collector) |
| unisyn_xml_cdf_city_mayor | [`unisyn_xml_cdf_city_mayor`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/unisyn_xml_cdf_city_mayor) |
| unisyn_xml_cdf_city_council_member | [`unisyn_xml_cdf_city_council_member`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/unisyn_xml_cdf_city_council_member) |
| unisyn_xml_cdf_city_chief_of_police | [`unisyn_xml_cdf_city_chief_of_police`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/unisyn_xml_cdf_city_chief_of_police) |
| unisyn_xml_cdf_city_coroner | [`unisyn_xml_cdf_city_coroner`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/unisyn_xml_cdf_city_coroner) |
| unisyn_xml_cdf_county_sheriff | [`unisyn_xml_cdf_county_sheriff`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/unisyn_xml_cdf_county_sheriff) |
| unisyn_xml_cdf_county_coroner | [`unisyn_xml_cdf_county_coroner`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/unisyn_xml_cdf_county_coroner) |
| Clear Ballot - Kansas Primary | [`clear_ballot_kansas_primary`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/clear_ballot_kansas_primary) |
| Clear Ballot - Inline Comma Parsing | [`clear_ballot_with_inline_comma`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/clear_ballot_with_inline_comma) |
| Hart - Travis County Officers | [`hart_travis_county_officers`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/hart_travis_county_officers) |
| Hart - Cedar Park School Board | [`hart_cedar_park_school_board`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/hart_cedar_park_school_board) |
| Dominion test - Alaska test data | [`dominion_alaska`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/dominion_alaska) |
| Dominion test - Alaska 2024 Partial Ballot Test | [`2024_alaska_dominion`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2024_alaska_dominion) |
| Dominion test - Kansas test data | [`dominion_kansas`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/dominion_kansas) |
| Dominion test - Wyoming test data | [`dominion_wyoming`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/dominion_wyoming) |
| Dominion - No Precinct Data | [`dominion_no_precinct_data`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/dominion_no_precinct_data) |
| More winners allowed than total candidates running is okay | [`more_winners_than_candidates`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/more_winners_than_candidates) |
| multi-cvr file dominion test | [`dominion_multi_file`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/dominion_multi_file) |
| test invalid params in config file | — |
| test invalid source files | — |
| 2015 Portland Mayor | [`2015_portland_mayor`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2015_portland_mayor) |
| 2015 Portland Mayor Candidate Codes | [`2015_portland_mayor_codes`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2015_portland_mayor_codes) |
| 2013 Minneapolis Mayor Scale | [`2013_minneapolis_mayor_scale`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2013_minneapolis_mayor_scale) |
| Continue Until Two Candidates Remain | [`continue_tabulation_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/continue_tabulation_test) |
| Continue Until Two Candidates Remain with Batch Elimination | [`continue_until_two_with_batch_elimination_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/continue_until_two_with_batch_elimination_test) |
| 2017 Minneapolis Mayor | [`2017_minneapolis_mayor`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2017_minneapolis_mayor) |
| 2013 Minneapolis Mayor | [`2013_minneapolis_mayor`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2013_minneapolis_mayor) |
| 2013 Minneapolis Park | [`2013_minneapolis_park`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2013_minneapolis_park) |
| 2018 Maine Governor Democratic Primary | [`2018_maine_governor_primary`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2018_maine_governor_primary) |
| testMinneapolisMultiSeatThreshold | [`minneapolis_multi_seat_threshold`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/minneapolis_multi_seat_threshold) |
| test for overvotes | [`duplicate_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/duplicate_test) |
| test excluding candidates in config file | [`excluded_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/excluded_test) |
| test skipping to next candidate after overvote | [`skip_to_next_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/skip_to_next_test) |
| test stopping tabulation early | [`stop_tabulation_early_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/stop_tabulation_early_test) |
| test Hare quota | [`2013_minneapolis_park_hare`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2013_minneapolis_park_hare) |
| test sequential multi-seat logic | [`2013_minneapolis_park_sequential`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2013_minneapolis_park_sequential) |
| test bottoms-up multi-seat logic | [`2013_minneapolis_park_bottoms_up`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/2013_minneapolis_park_bottoms_up) |
| test bottoms-up multi-seat with static threshold logic | [`multi_seat_bottoms_up_with_static_threshold`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/multi_seat_bottoms_up_with_static_threshold) |
| test bottoms-up multi-seat with dynamic threshold logic | [`multi_seat_bottoms_up_with_dynamic_threshold`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/multi_seat_bottoms_up_with_dynamic_threshold) |
| test bottoms-up multi-seat with cutoff eliminate logic | [`multi_seat_bottoms_up_with_cutoff_eliminate`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/multi_seat_bottoms_up_with_cutoff_eliminate) |
| test allow only one winner per round logic | [`test_set_allow_only_one_winner_per_round`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_allow_only_one_winner_per_round) |
| tabulate by precinct | [`precinct_example`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/precinct_example) |
| tabulate by batch | [`batch_example`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/batch_example) |
| missing precinct example | [`missing_precinct_example`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/missing_precinct_example) |
| test tiebreak seed | [`tiebreak_seed_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/tiebreak_seed_test) |
| skipped first choice | [`test_set_0_skipped_first_choice`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_0_skipped_first_choice) |
| exhaust at overvote rule | [`test_set_1_exhaust_at_overvote`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_1_exhaust_at_overvote) |
| overvote skips to next rank | [`test_set_2_overvote_skip_to_next`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_2_overvote_skip_to_next) |
| skipped choice exhausts option | [`test_set_3_skipped_choice_exhaust`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_3_skipped_choice_exhaust) |
| skipped choice next option | [`test_set_4_skipped_choice_next`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_4_skipped_choice_next) |
| two skipped ranks exhausts option | [`test_set_5_two_skipped_choice_exhaust`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_5_two_skipped_choice_exhaust) |
| duplicate rank exhausts | [`test_set_6_duplicate_exhaust`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_6_duplicate_exhaust) |
| duplicate rank skips to next option | [`test_set_7_duplicate_skip_to_next`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_7_duplicate_skip_to_next) |
| multi-cdf tabulation | [`test_set_8_multi_cdf`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_8_multi_cdf) |
| multi-seat whole number threshold | [`test_set_multi_winner_whole_threshold`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_multi_winner_whole_threshold) |
| multi-seat fractional number threshold | [`test_set_multi_winner_fractional_threshold`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_multi_winner_fractional_threshold) |
| tiebreak using permutation in config | [`tiebreak_use_permutation_in_config_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/tiebreak_use_permutation_in_config_test) |
| tiebreak using generated permutation | [`tiebreak_generate_permutation_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/tiebreak_generate_permutation_test) |
| tiebreak using previousRoundCountsThenRandom | [`tiebreak_previous_round_counts_then_random_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/tiebreak_previous_round_counts_then_random_test) |
| treat ES&amp;S images as undeclared write-in | [`test_set_treat_images_as_undeclared_write_in`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_treat_images_as_undeclared_write_in) |
| undeclared write-in (UWI) cannot win test | [`uwi_cannot_win_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/uwi_cannot_win_test) |
| multi-seat UWI test | [`multi_seat_uwi_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/multi_seat_uwi_test) |
| overvote delimiter test | [`test_set_overvote_delimiter`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/test_set_overvote_delimiter) |
| sequential with batch elimination test | [`sequential_with_batch`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/sequential_with_batch) |
| sequential with continue until two test | [`sequential_with_continue_until_two`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/sequential_with_continue_until_two) |
| continue until two threshold freeze test | [`continue_until_two_threshold_freeze`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/continue_until_two_threshold_freeze) |
| first round determine threshold test | [`first_round_determines_threshold_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/first_round_determines_threshold_test) |
| first round determine threshold and tiebreaker runs test | [`first_round_determines_threshold_tiebreaker_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/first_round_determines_threshold_tiebreaker_test) |
| overvote exhaust if multiple continuing test | [`exhaust_if_multiple_continuing`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/exhaust_if_multiple_continuing) |
| generic CSV test | [`generic_csv_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/generic_csv_test) |
| CSV missing header test | [`csv_missing_header_test`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/csv_missing_header_test) |
| gracefully fail when tabulate-by-precinct option set without any precincts in CVR | [`tabulate_by_precinct_without_precincts`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/tabulate_by_precinct_without_precincts) |
| halting error when CVRs have a ranking larger than the max-configured value | [`max_ranking_enforcement`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/max_ranking_enforcement) |
| ES&amp;S correctly ignores empty CVRs in multi-contest CVR | [`ess_multi_contest`](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/ess_multi_contest) |

### Contest configuration (`ContestConfigTests`, 3 tests)

| Test | Test data |
|---|---|
| test isVersionNewer | — |
| test numDecimalsInString | — |
| test isConfigFileInTestDir | — |

### Security functions (`SecurityTests`, 7 tests)

| Test | Test data |
|---|---|
| Succeeds using the default, valid files | — |
| Verification fails when the signature is incorrect | — |
| Exception is thrown when the data file is modified | — |
| Succeeds when data file is in a different folder (but has the right filename) | — |
| Exception is thrown when the filenames differ | — |
| Exception is thrown when the file is signed with an unsupported key | — |
| Users may not save output files to their Users directory | — |

### File hashing (`FileUtilsTests`, 2 tests)

| Test | Test data |
|---|---|
| folder hash is the hash of each file's hash, alphabetized by relative path | — |
| folder hash changes when a file's contents change | — |

### Graphical interface (`GuiFunctionalityTests`, 3 tests)

| Test | Test data |
|---|---|
| test autoload when all candidates are present in config | — |
| test autoload when one candidate is missing | — |
| test autoload when candidates list is empty | — |
