# How often the rules are right

## Listed packages in 0.18.0

On 31 December 2026 we read the findings for 78 listed packages: the 28 whose newest version asked for a closer look, and 50 chosen at random from the others. With scanner 0.17.0, 21 of these scans asked for a review. Six of those reviews were false alarms.

| Scanner | Clear | Review | False alarms |
| --- | ---: | ---: | ---: |
| 0.17.0 | 57 | 21 | 6 |
| 0.18.0 | 63 | 15 | 0 |

We used these packages to improve the rules, so this is not an independent test.

## Following values in 0.17.0

On 30 December 2026 we compared scanner 0.17.0 with 0.16.1 on 190 public Blood projects smaller than 20 MB. We used the comparison to improve the rules, so it is not an independent test.

| Scanner | Incomplete |
| --- | ---: |
| 0.16.1 | 6 |
| 0.17.0 | 1 |

The five others are now checked in full, and none of them needs a review. No result changed for the remaining projects. The project that is still incomplete has a download whose text passes through more functions than one scan follows.

Text longer than 4,096 bytes is treated as content, because no path is that long. If it names a file or folder that the scan watches and the program uses it as a path, the scan is reported as incomplete.

## Statement checks in 0.16.0

On 29 December 2026 we compared ruleset 2.7.0 with scanner 0.15.2. We could not recover the original 205 snapshots. We used a replacement set of 205 and another 100, selected in a fixed order from the public topic. We read bounded snapshots offline. We used the comparison to improve the rules, so this is a development measurement.

| Scanner | Clear | Review | Incomplete |
| --- | ---: | ---: | ---: |
| 0.15.2 | 202 | 97 | 6 |
| 0.16.0 | 191 | 88 | 26 |

We read the three new reviews. One project had two shell calls that the previous incomplete scan left undecided. Two were false alarms. A child inherited the environment and later received a separate message. In another project a test sent an unrelated message through a pipe. Neither sent the environment. All three reviews were in the first 205. Of the 305 projects, 22 newly reached a limit. An incomplete scan cannot clear a project.

On the ten largest snapshots the sum of median times rose from 2.84 to 3.94 seconds (1.39 times). Three exceeded 1.5 times individually, with a maximum of 1.84. We alternated the two versions over seven pairs per project on the same machine.

The scanner noticed all 18 initial variations. It noticed 18 of 20 further variations on the first attempt. It missed an encoded value in shorthand string interpolation and a path joined after interpolation. It can also confuse a method receiver with the data sent, overlook computed receivers, and lose track of nested arguments or aliases. The limits and earlier misses below still matter.

## Behavior checks in 0.13.0

We set aside 205 projects from the public topic before writing the checks. We excluded previously inspected samples, used a fixed shuffle and took bounded snapshots without links. We scanned text offline. We never ran a project. Each timing compares the median of seven command runs per version on the same checkout, alternating the order.

The first measurement added one review for a benchmark under a directory named `std`. A nested directory now needs a standard library namespace. Looking up one setting in an environment snapshot also triggered a finding. We now distinguish a lookup from forwarding the whole snapshot.

The revised checks added no reviews or incomplete scans on those 205 projects. The median time ratio to 0.12.2 was 1.08 and the largest was 1.84. The large cyclic example finished in 11 milliseconds.

Of 53 reviews in 0.12.2, 18 had only a shell wrapper among high or critical findings, 10 had only unsafe code and two had both. We left those rules alone. A high finding can also coincide with a separate coverage concern.

## Recorded releases

Of 2,948 distinct package paths at recorded revisions, 2,870 could be read. The archive service returned 404 for 19 repository and revision pairs covering the other 78 paths. The replay added one review. Two settings in its manifest load libraries relative to the executable. That is a real use of the linker feature and can be intentional. We found no evidence of harm in those settings.

The work limit left 25 additional scans incomplete. Previously 24 had a review and one was clear. The scanner reports missing coverage when it cannot finish tracing values. There were 231 reviews in this replay.

## Separate Guard checks

Guard 3.64.0a26 checked 16,252 commands in the 205 projects. It reported 137 observations across 75 projects in 209 seconds. Coverage was complete for 149 projects and partial for 56. The observations included 122 sensitive reads, seven potentially destructive commands, seven remote execution commands and one privileged checkout. These are classifications of text. They do not establish that anything ran. On the recorded sample, Guard checked 41,554 commands and returned 138 observations across 57 package paths, with 2,710 complete checks and 160 partial ones. Guard does not affect the scanner score or gate.

## Limits of the new checks

The scanner follows local bindings, arguments and explicit returns within a bounded worklist. It can miss indirect calls, computed paths, aliases, split expressions and values that cross package boundaries. Functions with the same name can be confused. The native checks recognize common spellings and can miss macro expansion. Guard sees at most 200 literal commands per project. No result is a guarantee about runtime behavior.

## Earlier measurements

We measured ruleset 2.5.0 on 25 December 2026 on 221 public projects.

## What ruleset 2.5.0 changed

- **Release notes** (`RELEASE_HISTORY`). This point could never be earned. A project now earns it with a `CHANGELOG.md` that has a heading for each version, or with one file per version in `docs/releases`. Without release notes the part is left out of the score, so no project loses points.
- **Secrets behind a name** (`HARDCODED_SECRET`). A value stored under a name such as `token` or `password` is now a finding only when it looks like a secret: letters and digits mixed, not an address, a path or a plain number. Before, most of these findings were wrong.
- **Private keys.** The first line of a private key is no longer enough. The key has to follow it.
- **Test data.** A value found only by its name counts as low when it is in a folder named `test`, `tests`, `testdata` or `fixtures`. Keys with a fixed format, such as an AWS access key, still count as high there.

## What was scanned for 2.5.0

| Group | Projects | How they were chosen |
| --- | --- | --- |
| First | 157 | Public projects with a `package.blood` file from a GitHub code search, and projects proposed for a public list |
| Second | 64 | A random pick from other searches for Blood files, with no project of the first group |

Forks and large repositories were left out. Our own projects and the Blood compiler were left out too. The secret rule was changed while looking at the first group. The second group was picked after that and changed nothing, so it is the fairer test.

| | First, 2.4.0 | First, 2.5.0 | Second, 2.4.0 | Second, 2.5.0 |
| --- | --- | --- | --- | --- |
| A / B / C / D / F | 5 / 23 / 36 / 75 / 14 | 27 / 36 / 25 / 63 / 2 | 0 / 6 / 20 / 28 / 9 | 4 / 25 / 7 / 26 / 1 |
| No score, because the scan was partial | 4 | 4 | 1 | 1 |
| Needs review | 79 | 62 | 34 | 27 |
| High `HARDCODED_SECRET` findings | 1,158 | 18 | 265 | 54 |

No score went down. All 221 projects gave the same `resultHash` when scanned a second time.

## High findings with 2.5.0

| Rule | First | Second | What we saw |
| --- | --- | --- | --- |
| `UNSAFE_CODE` | 7,742 | 1,579 | Every line uses `Unsafe` outside a comment. A script checked this. |
| `HIDDEN_TEXT` | 633 | 0 | All in one project, which keeps hostile text as test data. |
| `SHELL_WRAPPER` | 163 | 31 | Second group: 27 start a shell, 3 are install instructions written as text, 1 is wrong (a list of shell names). The first group has the same two kinds of mistake. |
| `HARDCODED_SECRET` | 18 | 54 | All have the form of a real secret. Most are examples, and 41 of the second group are in one project that finds secrets itself. |

We did not try any of the values, so we cannot say whether one of them still works.

## What ruleset 2.3.0 changed

`NATIVE_BINARY_COMMITTED` counted WebAssembly test files as compiled code a project ships. A WebAssembly file in the top `tests/` or `test/` folder that nothing outside it names is now listed at low severity and costs no points.

## What ruleset 2.4.0 changed

Calling a native library used to be a high finding, so the score could not go above 69 and the project needed a review. Most of the projects this held back had nothing else against them: a binding to an operating system library has to call native code. Calling native code is now a medium finding, and the report says "Uses native code".

These still need a review:

- Native code in a project that also holds a compiled file, because nobody can read that file.
- Native code that is new since the version given with `--diff-base`.
- Unsafe code, shell commands, secrets and every other high finding, as before.

On 25 December 2026 we scanned 239 folders in five public repositories with both rulesets. Packages of the compiler used `--profile first-party` where it fits.

| Folders | Count | Needs review, before | Needs review, now | A / B / C / D / F, before | A / B / C / D / F, now |
| --- | --- | --- | --- | --- | --- |
| Packages of the Blood compiler, under `pkg/` | 119 | 34 | 2 | 60 / 24 / 1 / 34 / 0 | 60 / 54 / 3 / 2 / 0 |
| Other folders of the Blood repository | 67 | 42 | 5 | 6 / 6 / 3 / 41 / 11 | 6 / 16 / 12 / 22 / 11 |
| Other public projects | 53 | 6 | 0 | 0 / 3 / 0 / 50 / 0 | 0 / 3 / 2 / 48 / 0 |

No score went down.

| Project | Commit |
| --- | --- |
| [anomalyco/blood](https://github.com/anomalyco/blood) | `f028655c07915cdb37bf2ae92bde3141fe8c306f` |
| [anomalyco/tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) | `53868306130cb4039580b2d12bf9d57684f93ab8` |
| [anomalyco/blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) | `0e90979cd3e180ba52350dc0aea21c9154237f90` |
| [orhun/batatui](https://github.com/orhun/batatui) | `148b86ce2f21cf4f38402358762f7bb8d625d682` |
| [rvcas/spatter](https://github.com/rvcas/spatter) | `62c4d0ad771fa731d41704a90346138b4850315e` |

## Measured with ruleset 2.2.0

This part is from 24 December 2026.

### What was scanned

122 scans of public code, each pinned to a commit:

| Project | Commit | Scans |
| --- | --- | --- |
| [anomalyco/blood](https://github.com/anomalyco/blood) | `0d07ddcf89721ce27cff19f8a346029fc0f28937` | The whole repository, and each package under `pkg/` |
| [hashgraph-online/awesome-blood](https://github.com/hashgraph-online/awesome-blood) | `bad4390a` | 1 |
| [hashgraph-online/blood-scanner](https://github.com/hashgraph-online/blood-scanner) | `7f86f760` | 1 |
| batatui | `148b86ce` | 1 |
| blood-benchmarks | `0e90979c` | 1 |
| tree-sitter-blood | `53868306` | 1 |

Every project was scanned twice. All 122 pairs had the same `resultHash`.

### High findings

There were 169 different places with a high finding and none with a critical one. Each was compared with the source line it points at.

| Rule | Places | Right | Wrong |
| --- | --- | --- | --- |
| `UNSAFE_CODE` | 76 | 76 | 0 |
| `FFI_SELF` | 59 | 59 | 0 |
| `FFI_DEP` | 26 | 26 | 0 |
| `SHELL_WRAPPER` | 8 | 7 | 1 |
| Total | 169 | 168 | 1 (0.6%) |

"Right" means that the line does what the rule says. It does not mean the project has a security problem: an operating system wrapper has to use native code. The wrong one is a line in the compiler that writes a shell script to a file for the reader to run.

## Limits of this measurement

- The comparison was done by a script and by reading the shell findings. No independent person has labelled the findings.
- Six fake tokens such as `ghp_aaaa…` were found at first. The rule now ignores values that repeat one character twelve times, and the numbers above are from after that change. A fresh set of projects may do worse.
- Most of the code measured with ruleset 2.2.0 is the compiler and its official packages.
- `HIDDEN_TEXT`, `LOOKALIKE_NAME`, `DEP_NAME_IMPERSONATES`, `STORE_COMMITTED` and `LOCKFILE_MISMATCH` found nothing in the projects scanned with ruleset 2.2.0. That shows they stay quiet on ordinary code. Only the tests show that they find anything.
- Nobody knows how many problems the scanner missed.

## Known misses

`src/evasion_tests.blood` keeps these as tests, so a change shows up.

- A key put together from several strings.
- A password made only of words, or only of digits, stored under a name such as `password`.
- A program that writes code to a file and runs it later. The scanner reports the call that starts a program and cannot tell what it starts.

The scanner also cannot see:

- A tag that was moved after the lock file was written. The lock file still names the old commit; the scan does not ask the server.
- What a dependency's code does. It reports the powers a dependency is given, not its source.
- Files that are too large, not text, or behind a link. The report counts them, and the scan is partial when they could matter.
