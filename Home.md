*This page is updated automatically with the results of automated tests. Manual edits may be overwritten.*

![Test results: PASS, FAIL and Unknown per user level and for the explorative, update and pretend runs, tests per hour and the success rate](results.svg)


The primary sources of installers are [Aminet](https://aminet.net), [OS4Depot](https://os4depot.net), the [AROS Archives](https://archives.arosworld.org) and [WHDLoad](https://whdload.de). Once a week the new uploads to these, as listed in [amiga-news.de](https://amiga-news.de)'s weekly upload posts, are downloaded: packages with installers are added, and a package whose archive was replaced is tested again. The results are filled in continuously, as the tests run. Each letter page, 0–9, A .. Z, has one row per package. A result is PASS, FAIL, N/A or Unknown:

* **Syntax**: `Installer <script> SYNTAX`: the installer scripts are parsed, nothing is executed. PASS if every installer script in the package parses, FAIL if one of them has a syntax error, Unknown if not tested or not testable. A script with a syntax error that Commodore's Installer rejects too counts as PASS, with a note naming its version: neither installer can run it, and InstallerLG agrees. The date is that of the last syntax test.
* **Novice**, **Average**, **Expert**: a full run of the installer at that user level, on an emulated A1200, once with Commodore's Installer and once with InstallerLG, from the same clean system. Commodore's Installer is 44.10 (AmigaOS 3.9) since 2026-12-13, 43.3 (AmigaOS 3.1) before; each note names the version. PASS means both ran to the end and left the same result on disk, FAIL that the results differ or InstallerLG failed where Commodore's did not, Unknown if not tested yet, N/A if the package can't be installed at all: every installer script has a syntax error that Commodore's Installer 44.10 rejects too (see the Syntax note), or, in one column only, if nothing can be compared at that level (its note says why). The date is that of the run. [How the tests are run](#how-the-execution-tests-are-run).
* **Explorative**: a full run as above, but with answers other than the defaults: the script's defaults are replaced by other values (another destination drawer, other choices and options), picked for each package by a seed, the same for both Installers and kept with the run, so a rerun gives the same answers. PASS, FAIL, Unknown and N/A as for the user levels. New on 2026-12-19: Unknown until these runs start.
* **Update**: the installer run a second time over what the first install left, as when a package is updated. Commodore's Installer first installs the package at Novice on a clean system; then each Installer runs the script again on a copy of that, and only this second run is compared. PASS, FAIL, Unknown and N/A as for the user levels; Unknown if the first install doesn't finish. New on 2026-12-19: Unknown until these runs start.
* **Pretend**: a run at Average with "Pretend to Install" chosen, a dry run that should change nothing. PASS when both Installers leave the disk the same, normally untouched. PASS, FAIL, Unknown and N/A as for the user levels; also N/A when Commodore's Installer offers no "Pretend to Install" for the script (it offers it only on its welcome screens), since then it installs for real and there is no dry run to compare. New on 2026-12-19: Unknown until these runs start.
* **Version**: the package's version (the `Version:` field of its readme); Unknown when it can't be found.

A * after a result links to a note about it, on the letter's notes page. Novice, Average, Expert, Explorative, Update and Pretend go back to Unknown when the archive is replaced or its syntax test starts failing, since the old results no longer apply.

## How tests are run

Each package is installed twice on an emulated Amiga, once with Commodore's Installer and once with InstallerLG, starting from the same clean system both times. Then the two results are compared. The tests run unattended.

### The machine

* [FS-UAE](https://fs-uae.net) emulating an A1200 with a 68030, 2 MB chip RAM, 64 MB Zorro III RAM and a Picasso96 graphics board, Kickstart 3.1 (40.68) and AmigaOS 3.9 (Workbench 3.1 before 2026-12-13), with MUI and the usual libraries installed.
* A second machine has run AmigaOS 3.2 since 2026-12-24, as a complement to the first: a stock A1200 with a 68020, AGA and no graphics board, 2 MB chip RAM and 64 MB Zorro III RAM, Kickstart 3.2.3 (47.115), Workbench 47.5 and MUI 3.8 (muimaster.library 19.35). There, Commodore's Installer is 3.2's own, 47.19, against the same InstallerLG build. Its results are not in the tables here. A fault of InstallerLG that it finds goes to an issue, and the checks it is used for go in the pull request they belong to, such as (effect) on an AGA screen in [#232](https://github.com/sodero/InstallerLG/pull/232).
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
* InstallerLG is a build of the commit named in each result's note. Commodore's Installer is version 44.10 on AmigaOS 3.9; results from before 2026-12-13 were run with 43.3 on Workbench 3.1, and each note names the version.
* 43.3 ignores `(set @user-level N)`, which some scripts use to show their questions. Commodore's run therefore gets a copy of the script with `(user N)` in its place, so both Installers ask the same questions; the rig does the same for 44.10. The rewritten script is left out of the comparison.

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
* The rig's own run script, which AmigaDOS copies to T: and a script that copies all of T: takes along.

### What the results mean

* **PASS**: both Installers ran to the end and left the same files, protection bits, comments and assigns. A note explains anything worth knowing, such as a volume request that was cancelled.
* **PASS** also covers these cases, each with a note saying which applies:
  * Both end alike with nothing installed.
  * Both stop at the same point (the same disk request, or the same program waiting for its user) with the same files on disk.
  * Commodore's Installer hangs or crashes, and InstallerLG's run alone looks right.
  * On 43.3: the script uses an Installer 44 function that 43.3 lacks, and InstallerLG goes on. Such rows are rerun on 44.10, which has them.
  * InstallerLG creates a destination drawer that Commodore's Installer fails on.
* **FAIL**: the results differ, or InstallerLG fails where Commodore's doesn't. The note lists every difference, and what was on the screen if an Installer stopped.
* **Unknown**: not run yet, or no result that could be judged.

The date in a cell is the day of the run. The note and the commit that wrote the result name the script, the InstallerLG commit and the runs.

<!-- summary: written by the daily job, everything below is replaced -->
