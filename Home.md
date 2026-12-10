*This page is updated automatically with the results of automated tests. Manual edits may be overwritten.*

Installers tested with [InstallerLG](https://github.com/sodero/InstallerLG), a reimplementation of the AmigaOS Installer. The primary source of the packages is [Aminet](https://aminet.net). The list is updated daily: new packages with installers are added, and replaced archives are tested again. Each letter page (0–9, A .. Z) has one row per package:

* **Syntax**: `Installer <script> SYNTAX`: the installer scripts are parsed, nothing is executed. PASS if every installer script in the package parses, FAIL if one of them has a syntax error, Unknown if not tested or not testable. The date is that of the last syntax test.
* **Novice**, **Average**, **Expert**: a full run of the installer at that user level, on an emulated A1200, once with Commodore's Installer 43.3 and once with InstallerLG, from the same clean system. PASS means both ran to the end and left the same result on disk, FAIL that the results differ or InstallerLG failed where Commodore's did not, Unknown if not tested yet. The date is that of the run. [How the tests are run](Execution-tests).
* **Downloads**: the download count when the row was last tested.
* **Released**: the package's release date.
* **Version**: the package's version (the `Version:` field of its readme); Unknown when it can't be found.

A * after a result links to a note about it, on the letter's notes page. Novice, Average and Expert go back to Unknown when the archive is replaced or its syntax test starts failing, since the old results no longer apply.

The tables below show what has changed since the last test run.

<!-- summary: written by the daily job, everything below is replaced -->

| Testing | |
| :-- | --: |
| Last test run | 2026-12-10 20:38 (MailDemon4_11, Novice PASS) |
| Added or reset since then, untested | 12 |
| InstallerLG commits since then | 0 |
| Added or reset in the last 30 days, untested | 201 |

| Untested since | Installer | Page | Syntax | Why | Downloads | Released |
| :-- | :-- | :-- | :-- | :-- | --: | :-- |
| 2026-12-10 | [Plumage_68k_0.50](http://aminet.net/util/wb/Plumage_68k_0.50.lha) | [P](P) | PASS | new | 78 | 2026-12-06 |
| 2026-12-10 | [Amix570](http://aminet.net/comm/amiex/Amix570.lha) | [A](A) | PASS | new | 174 | 2026-12-06 |
| 2026-12-10 | [unipad](http://aminet.net/driver/input/unipad.lha) | [U](U) | PASS | new | 57 | 2026-12-07 |
| 2026-12-10 | [webpdt](http://aminet.net/util/dtype/webpdt.lha) | [W](W) | PASS | new | 37 | 2026-12-09 |
| 2026-12-10 | [webpdt-OS4](http://aminet.net/util/dtype/webpdt-OS4.lha) | [W](W) | PASS | new | 34 | 2026-12-09 |
| 2026-12-10 | [webpdt-MOS](http://aminet.net/util/dtype/webpdt-MOS.lha) | [W](W) | PASS | new | 26 | 2026-12-09 |
| 2026-12-10 | [LumiWebP](http://aminet.net/util/dtype/LumiWebP.lha) | [L](L) | PASS | new | 36 | 2026-12-09 |
| 2026-12-10 | [LumiSVG](http://aminet.net/util/dtype/LumiSVG.lha) | [L](L) | PASS | new | 36 | 2026-12-09 |
| 2026-12-10 | [LumiPNG](http://aminet.net/util/dtype/LumiPNG.lha) | [L](L) | PASS | new | 39 | 2026-12-09 |
| 2026-12-10 | [LumiJPEG](http://aminet.net/util/dtype/LumiJPEG.lha) | [L](L) | PASS | new | 39 | 2026-12-09 |
| 2026-12-10 | [edgesnap.i386-aros](http://aminet.net/util/cdity/edgesnap.i386-aros.lha) | [E](E) | PASS | new | 291 | 2026-12-09 |
| 2026-12-10 | [edgesnap.aarch64-aros](http://aminet.net/util/cdity/edgesnap.aarch64-aros.lha) | [E](E) | PASS | new | 350 | 2026-12-09 |

| | Syntax | Novice | Average | Expert |
| :-- | --: | --: | --: | --: |
| PASS | 3723 | 2978 | 0 | 0 |
| FAIL | 15 | 18 | 0 | 0 |
| Unknown | 102 | 844 | 3840 | 3840 |

Updated 2026-12-10 22:53, InstallerLG de3896e.
