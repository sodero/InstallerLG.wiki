*This page is updated automatically with the results of automated tests. Manual edits may be overwritten.*

Installers tested with [InstallerLG](https://github.com/sodero/InstallerLG), a reimplementation of the AmigaOS Installer. The primary source of the packages is [Aminet](https://aminet.net). The list is updated daily: new packages with installers are added, and replaced archives are tested again. Each letter page (0–9, A .. Z) has one row per package:

* **Syntax**: `Installer <script> SYNTAX`: the installer scripts are parsed, nothing is executed. PASS if every installer script in the package parses, FAIL if one of them has a syntax error, Unknown if not tested or not testable. The date is that of the last syntax test.
* **Novice**, **Average**, **Expert**: a full run of the installer at that user level, on an emulated A1200, once with Commodore's Installer 43.3 and once with InstallerLG, from the same clean system. PASS means both ran to the end and left the same result on disk, FAIL that the results differ or InstallerLG failed where Commodore's did not, Unknown if not tested yet. The date is that of the run. [How the tests are run](#how-the-execution-tests-are-run).
* **Downloads**: the download count when the row was last tested.
* **Released**: the package's release date.
* **Version**: the package's version (the `Version:` field of its readme); Unknown when it can't be found.

A * after a result links to a note about it, on the letter's notes page. Novice, Average and Expert go back to Unknown when the archive is replaced or its syntax test starts failing, since the old results no longer apply.

## How the execution tests are run

Each package is installed twice on an emulated Amiga, once with Commodore's Installer 43.3 and once with InstallerLG, starting from the same clean system both times. Then the two results are compared. The tests run unattended, and nobody clicks anything by hand.

### The machine

* [FS-UAE](https://fs-uae.net) emulating an A1200 with a 68030, 2 MB chip RAM, 64 MB Zorro III RAM and a Picasso96 graphics board, Kickstart 3.1 (40.68) and Workbench 3.1, with MUI and the usual libraries installed.
* The hard disks are copies of a working system: System:, Work: and a volume of the test itself. Every run gets fresh copies, so no run sees what an earlier one did.
* The emulator runs in warp mode, with its window hidden.

### Getting the package

* The archive is downloaded from Aminet and unpacked on the Amiga with its own LhA, so protection bits and file comments are kept as a user would get them.
* A disk image (.adf, .dms) is put in DF0: and copied to the hard disk. The script then finds its files under the disk's volume name, which is assigned to the copy.
* An archive inside the archive is unpacked in place when the package has no installer script outside it.
* The script is the package's one Install script. When a package has several, one is chosen by hand, the same for both Installers.

### Running an Installer

* The Installer is started from the Shell in the script's own drawer, as double-clicking its icon would:

      Installer <script> APPNAME <name> MINUSER NOVICE DEFUSER NOVICE LOGFILE <log> NOPRETEND

  APPNAME comes from the script icon's tool types, or else from the package's name. At Average and Expert, MINUSER and DEFUSER are AVERAGE or EXPERT.
* InstallerLG is a build of the commit named in each result's note. Commodore's Installer is version 43.3.
* 43.3 ignores `(set @user-level N)`, which some scripts use to show their questions. Commodore's run therefore gets a copy of the script with `(user N)` in its place, so both Installers ask the same questions. The rewritten script is left out of the comparison.

### Answering the dialogs

A program on the host looks at the Amiga's screen through a small helper on the Amiga, which takes the screenshots and makes the clicks. No keyboard or mouse input comes from the host.

* Buttons are recognised by their pictures: Proceed, Yes, OK, the script's own first choice, Save in a program the script starts, and the like. The rule is to go on with the installation, the way a user who accepts every default would. Abort is never pressed. The one exception is InstallerLG's requester for a script's own `(abort)`, where it is the only button.
* At Average and Expert, `(askbool)` shows the script's own labels. They are found on the screen by drawing them in the Amiga's own fonts, and the script's default answer is clicked, the one Novice takes without asking.
* A request for a disk or volume that isn't there ("Please insert volume X") is cancelled, and the comparison then covers how each Installer handles that.
* A run that hasn't finished after 100 seconds (more for very large packages) stops with a timeout. The last screen is kept and checked.

### Comparing the results

After each run, these are listed with each file's contents, protection bits and comment: System:, Work:, RAM:, the package's drawer, ENV:, and the assigns. The two lists are then compared.

Some differences are not counted, because they are not the script's doing:
* InstallerLG's MUI settings file in ENV:mui.
* Commodore's log file in RAM:.
* An icon whose tool types differ only in order or by an empty list.
* A difference in the case of a name alone.

### What the results mean

* **PASS**: both Installers ran to the end and left the same files, protection bits, comments and assigns. A note explains anything worth knowing, such as a volume request that was cancelled.
* **PASS** also covers these cases, each with a note saying which applies:
  * Both end alike with nothing installed.
  * Both stop at the same point (the same disk request, or the same program waiting for its user) with the same files on disk.
  * Commodore's Installer hangs or crashes, and InstallerLG's run alone looks right.
  * The script uses an Installer 44 function that 43.3 lacks, and InstallerLG goes on.
  * InstallerLG creates a destination drawer that 43.3 fails on.
* **FAIL**: the results differ, or InstallerLG fails where Commodore's doesn't. The note lists every difference, and what was on the screen if an Installer stopped.
* **Unknown**: not run yet, or no result that could be judged.

The date in a cell is the day of the run. The note and the commit that wrote the result name the script, the InstallerLG commit and the runs.

The tables below show what has changed since the last test run.

<!-- summary: written by the daily job, everything below is replaced -->

| Testing | |
| :-- | --: |
| Last test run | 2026-12-11 14:46 (CyberVision64_3D_install, Novice PASS) |
| Added or reset since then, untested | 8 |
| InstallerLG commits since then | 0 |
| Added or reset in the last 30 days, untested | 1182 |

| Untested since | Installer | Page | Syntax | Why | Downloads | Released |
| :-- | :-- | :-- | :-- | :-- | --: | :-- |
| 2026-12-11 | Art Department Professional v2.3.0 | [A](A) | PASS | new |  |  |
| 2026-12-11 | ArtioDactyl Block Editor v3.056A | [A](A) | PASS | new |  |  |
| 2026-12-11 | [DOpus5_os3](http://aminet.net/util/dopus/DOpus5_os3.lha) | [D](D) | PASS | reset (was Novice PASS) | 1005 | 2026-12-11 |
| 2026-12-11 | [DOpus5_os3-68000](http://aminet.net/util/dopus/DOpus5_os3-68000.lha) | [D](D) | PASS | reset (was Novice PASS) | 601 | 2026-12-11 |
| 2026-12-11 | [NG-nfs-handler](http://aminet.net/comm/net/NG-nfs-handler.lha) | [N](N) | PASS | new | 154 | 2026-12-10 |
| 2026-12-11 | [ngnfs.aarch64-aros](http://aminet.net/comm/net/ngnfs.aarch64-aros.lha) | [N](N) | PASS | new | 62 | 2026-12-10 |
| 2026-12-11 | [ngnfs.i386-aros](http://aminet.net/comm/net/ngnfs.i386-aros.lha) | [N](N) | PASS | new | 70 | 2026-12-10 |
| 2026-12-11 | [ngnfs.x86_64-aros](http://aminet.net/comm/net/ngnfs.x86_64-aros.lha) | [N](N) | PASS | new | 75 | 2026-12-10 |

| | Syntax | Novice | Average | Expert |
| :-- | --: | --: | --: | --: |
| PASS | 4736 | 2234 | 854 | 0 |
| FAIL | 24 | 25 | 1 | 0 |
| Unknown | 102 | 2603 | 4007 | 4862 |

Updated 2026-12-11 14:46, InstallerLG de3896e.
