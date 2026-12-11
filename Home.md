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
| Last test run | 2026-12-11 01:58 (TurboTomatoDemo.adf, Novice PASS) |
| Added or reset since then, untested | 1032 |
| InstallerLG commits since then | 0 |
| Added or reset in the last 30 days, untested | 1214 |

| Untested since | Installer | Page | Syntax | Why | Downloads | Released |
| :-- | :-- | :-- | :-- | :-- | --: | :-- |
| 2026-12-10 | 4gb_hstwb_1.6.3 | [0–9](0–9) | PASS | new |  |  |
| 2026-12-10 | 4xEIDE'99 v4.7 | [0–9](0–9) | PASS | new |  |  |
| 2026-12-10 | A-Max II v2.53 | [A](A) | PASS | new |  |  |
| 2026-12-10 | A-Max II v2.56 | [A](A) | PASS | new |  |  |
| 2026-12-10 | A-Max IV v4.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | A-Max IV v4.0 1993 ReadySoft WB emulator | [A](A) | PASS | new |  |  |
| 2026-12-10 | A2386 PC Bridgeboard Install Disk | [A](A) | PASS | new |  |  |
| 2026-12-10 | A2386 PC Bridgeboard Install Disk A2000-A3000 Commodore 1992 | [A](A) | PASS | new |  |  |
| 2026-12-10 | A4091 SCSI Controller Install Disk | [A](A) | PASS | new |  |  |
| 2026-12-10 | A4091 SCSI Controller Install Disk Commodore 1993 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AAText.OS3.0.45 | [A](A) | PASS | new |  |  |
| 2026-12-10 | ADPro v2.1.5 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AE PowerEffects for ArtEffect | [A](A) | PASS | new |  |  |
| 2026-12-10 | AE PowerPC-Effects for ArtEffect v2.x | [A](A) | PASS | new |  |  |
| 2026-12-10 | AFS - Ami-FileSafe Pro v2.1 Rev 14.03 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AFS - Ami-FileSafe Pro v2.2 Rev 15.7 (1995-08-16)(Fourth Level Developments) | [A](A) | PASS | new |  |  |
| 2026-12-10 | AFS - Ami-FileSafe Pro v2.2 Rev 15.7 (1995-08-18)(Fourth Level Developments)(DE) | [A](A) | PASS | new |  |  |
| 2026-12-10 | AFS - Ami-FileSafe Pro v2.2 Rev 15.9 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AFS - Ami-FileSafe Pro v2.4 Rev 16.15 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AFS - Ami-FileSafe User v2.2 Rev 15.7 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AFS - Ami-FileSafe User v2.2 Rev 15.9 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AMOSPro AGA Extension v1.00 build 312 | [A](A) | PASS | new |  |  |
| 2026-12-10 | ANIM Workshop v1.00 | [A](A) | PASS | new |  |  |
| 2026-12-10 | ANIM Workshop v1.03 | [A](A) | PASS | new |  |  |
| 2026-12-10 | APlayer - AccessiblePlayer v2.10 | [A](A) | PASS | new |  |  |
| 2026-12-10 | ASM-One v1.15 (1993-03-11)(The Flame Arrows) | [A](A) | PASS | new |  |  |
| 2026-12-10 | ASM-One v1.15 (1993-03-13)(The Flame Arrows) | [A](A) | PASS | new |  |  |
| 2026-12-10 | ASM-One v1.25 | [A](A) | PASS | new |  |  |
| 2026-12-10 | ASM-One v1.29 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AccessX v2.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AccuPoint - WACOM Edition v37.20 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Alpha Accounts v1.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Alpha Sound v1.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmbianceMC.OS3.0.9.2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmbianceMC.OS3.0.9.4 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmbianceMC.OS3.0.9.5 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmbianceMC.OS3.0.9.6 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Ami-Back Plus Tools | [A](A) | PASS | new |  |  |
| 2026-12-10 | Ami-Back Tools v1.00 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Ami-Back Tools v1.02 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Ami-Back Tools v1.04 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Ami-Back Tools v1.05 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Ami-Back v2.0f.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiAtlas Pro - Germany Special | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiAtlas Pro - Switzerland | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiAtlas Pro v2.2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiAtlas v1.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiCloud.OS3.0.10 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiDevIDE.OS3.0.5 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiExpress Professional v4.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiHASS.OS3.0,2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiHASS.OS3.0.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiHASS.OS3.0.3 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiMAIL.OS3.2.3.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiNotis.OS3.0.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiOwnCloud.OS3.0.10 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiRocket.OS3.0.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiRocket.OS3.0.2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-4.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS3_5.19 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS3_5.20 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS3_5.22 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS3_5.23 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS3_5.24 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS3_5.25 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS4_5.19 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS4_5.20 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS4_5.22 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS4_5.23 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS4_5.24 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v5-OS4_5.25 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v6-OS3.6.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSSL-v6-OS4.6.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiSnip.OS3.1.2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiTCP v4.22 1994 NSDi cr NetGods Disk 1 of 2 HD | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiTCP-IP Pro v4.3 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiTCP-IP v4.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiTCP-IP v4.2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmiVCS.OS3.0.10 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Amiga Client Software for Novell NetWare v1.4 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Amiga Envoy 3 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Amiga-Cluster v2.00 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaCash Professional v1.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaCash Professional v1.0 1994-08-30 Individual Software Solutions Disk 2 of 2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.10.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.11.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.11.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.11.12 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.11.2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.12.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.13.2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.16.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.3.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.3.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.4.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.5.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.6.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.7.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.8.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.8.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaGPT_2.9.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaKonto 2.2 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaVision Professional v2.04 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaVision Professional v2.04 1992 IMSATT Corp Disk 1 of 5 HD | [A](A) | PASS | new |  |  |
| 2026-12-10 | AmigaVision Professional v2.04 1992 IMSATT Corp Disk 5 of 5 HD | [A](A) | PASS | new |  |  |
| 2026-12-10 | Amilopedia v1.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AnCoS v1.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Anim Workshop v2.01 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Archos Overdrive-CD OverCD v10.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Archos Overdrive-CD OverCD v11.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Archos Overdrive-CD OverCD v9 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Archos Overdrive-CD OverCD v9.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Art Department Professional v2.0.5 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Art Department Professional v2.2.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Art Department Professional v2.5.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Art Department Professional v2.5.1 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Art Effect v1.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Art Expression v1.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | Art Expression v1.04 | [A](A) | PASS | new |  |  |
| 2026-12-10 | ArtEffect v2.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | ArtEffect v2.0 Effect Addon | [A](A) | PASS | new |  |  |
| 2026-12-10 | ArtioDactyl Block Editor v3.057D | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v2.0 (1993-09-01)(Asimware Innovations) | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v2.0 (1993-12-02)(Asimware Innovations) | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v2.0 (1994-03-11)(Asimware Innovations) | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v2.0 (1994-03-30)(Asimware Innovations) | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v2.0 (1994-07-11)(Asimware Innovations) | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v2.0 (1994-10-27)(Asimware Innovations) | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v3.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v3.4 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v3.5 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v3.6 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v3.6b | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v3.6c | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v3.7 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AsimCDFS v3.9 | [A](A) | PASS | new |  |  |
| 2026-12-10 | [AudioPlayer](http://aminet.net/dev/mui/AudioPlayer.lha) | [A](A) | PASS | reset (was Novice PASS) | 585 | 2026-12-07 |
| 2026-12-10 | Australian Graphic Atlas v3.5 | [A](A) | PASS | new |  |  |
| 2026-12-10 | AutoTrader Project, The v1.0 | [A](A) | PASS | new |  |  |
| 2026-12-10 | ace_ftp | [A](A) | PASS | new |  |  |
| 2026-12-10 | Beam68-0.1.OS3 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Beam68.OS3.0.3 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Beam68.OS3.0.4 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Beam68.OS3.0.5 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Beam68.OS3.0.6 | [B](B) | PASS | new |  |  |
| 2026-12-10 | BeeBase-1.0 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Blacks Editor v1.01 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Blitz Support Suite v2.5 | [B](B) | PASS | new |  |  |
| 2026-12-10 | BootUte v2.4 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Brief Deluxe II v1.12 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Brilliance v1.0 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Brilliance v2.0 | [B](B) | PASS | new |  |  |
| 2026-12-10 | Brilliance v2.0 199x - cr Skid Row Disk 1 of 3 | [B](B) | PASS | new |  |  |
| 2026-12-10 | BurnIt v1.00 | [B](B) | PASS | new |  |  |
| 2026-12-10 | BurnIt v1.07 | [B](B) | PASS | new |  |  |
| 2026-12-10 | BurnIt v1.20 | [B](B) | PASS | new |  |  |
| 2026-12-10 | BurnIt v1.21 (1997-04-08)(DnS)(SW-R) | [B](B) | PASS | new |  |  |
| 2026-12-10 | BurnIt v1.21 (demo) (1997-04-08)(DnS)(SW) | [B](B) | PASS | new |  |  |
| 2026-12-10 | Button Menu v1.21 - Magic Selector v1.30 - Virtual | [B](B) | PASS | new |  |  |
| 2026-12-10 | bitskim.OS3.0.1 | [B](B) | PASS | new |  |  |
| 2026-12-10 | bitskim.OS3.0.2 | [B](B) | PASS | new |  |  |
| 2026-12-10 | CD-Write v1.2 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CD-Write v1.3 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CD32-Emulator | [C](C) | PASS | new |  |  |
| 2026-12-10 | CDBoot v1.04 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CNet Pro v3.03 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CNet Pro v3.05c | [C](C) | PASS | new |  |  |
| 2026-12-10 | CacheCDFS v2.0 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CacheCDFS v2.11 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CacheCDFS v2.5 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CacheCDFS v2.7 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Caligari 24 v3.0 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Caligari 24 v3.0a | [C](C) | PASS | new |  |  |
| 2026-12-10 | Caligari Broadcast v3.1 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Caligari v2.1 (1991-12)(Octree Software) | [C](C) | PASS | new |  |  |
| 2026-12-10 | Caligari v2.1 (1992-04)(Octree Software) | [C](C) | PASS | new |  |  |
| 2026-12-10 | Caligari v2.4 19xx - AGA Disk 1 of 3 HD | [C](C) | PASS | new |  |  |
| 2026-12-10 | Camouflage v1.03 Basic | [C](C) | PASS | new |  |  |
| 2026-12-10 | Camouflage v1.11 Basic | [C](C) | PASS | new |  |  |
| 2026-12-10 | Camouflage v1.28 Basic | [C](C) | PASS | new |  |  |
| 2026-12-10 | Camouflage v1.35 Basic | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanDo v2.00 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanDo v2.01 (1992-09)(Inovatronics) | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanDo v2.01 (1992-09)(Inovatronics)(DE) | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanDo v2.03 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanDo v2.51 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanDo v2.511 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanDo v3.0 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanDo v3.0 1994-11 Inovatronics Disk 1 of 4 HD | [C](C) | PASS | new |  |  |
| 2026-12-10 | Canon Driver Disk v2.00 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Canon Driver Disk v3.40 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanonDisk v3.01 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanonDisk v3.10 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanonDisk v3.50 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanonDisk v3.95 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanonDisk v3.97 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanonDisk v3.98 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CanonDisk v3.99 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Cinemorph v1.0 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Cinemorph v1.01 | [C](C) | PASS | new |  |  |
| 2026-12-10 | ClassicWB_UAE_v28 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Cocolino PS-2 Mouse Interface v1.3 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Cocolino PS-2 Mouse Interface v1.3c | [C](C) | PASS | new |  |  |
| 2026-12-10 | Codecraft v1.15 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Communications Unlimited v1.0 | [C](C) | PASS | new |  |  |
| 2026-12-10 | Composite Studio v1.0 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 6 Professional v6.00 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 6 Professional v6.02 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 6 Professional v6.03 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 6 Professional v6.06 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 6 Professional v6.06 Patch | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 7 Gold v7.00 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 7 Gold v7.01 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 7 Gold v7.02 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 7 Gold v7.04 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS 7 Gold v7.04 1998 Consultron | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS Plus v5.05 (1992-08-18)(Consultron) | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS Plus v5.05 (1992-09-22)(Consultron) | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS Plus v5.05 19xx | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS Plus v5.06 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossDOS Plus v5.07 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossMAC v1.0 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossMAC v1.04 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CrossMAC v1.05 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CubicIDE_HW71 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CyberGraphX v3 - BlizzardVisionPPC v2.8 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CyberGraphX v3 - CyberVisionPPC v2.8 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CyberVision64 Install Disk v1.31 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CyberVision64 Install Disk v1.36 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CyberVision64 Install Disk v1.37 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CyberVision64 Install Disk v1.62 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CygnusED Professional 3.5 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CygnusEd Professional v3.5 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CygnusEd Professional v4.2 | [C](C) | PASS | new |  |  |
| 2026-12-10 | CygnusEd Professional v4.2 1997 ASDG HD | [C](C) | PASS | new |  |  |
| 2026-12-10 | cfd.v20261115.OS3.20261115 | [C](C) | PASS | new |  |  |
| 2026-12-10 | D-Access v2.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DCTV v1.1b | [D](D) | PASS | new |  |  |
| 2026-12-10 | DCTV v1.1c | [D](D) | PASS | new |  |  |
| 2026-12-10 | DFAddress v2.104 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DMS Intuition Interface v1.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_AGA_074010 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_AGA_074011 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_AGA_074012 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_AGA_074013 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_AGA_074014 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_RTG_074009 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_RTG_074010 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_RTG_074011 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_RTG_074012 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_RTG_074013 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_RTG_074014 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOSBox_RTG_074016 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOpus5_i386-aros.5.105 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOpus5_mos.5.105 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOpus5_os3-68000.5.105 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOpus5_os3.5.105 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DOpus5_os4.5.105 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DRAW 2000 v2.62 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DV Lab - Digital Video Laboratory v0.79 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DataChrome v1.0a | [D](D) | PASS | new |  |  |
| 2026-12-10 | Datastore v1.0r2 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Datastore v1.1 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Datastore v2.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DePack! v38.411 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DePack! v38.893 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Dear Diary 3 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DefBrowser.OS3.1.3 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Delitracker v2.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Deluxe Music II v2.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Deluxe Music II v2.0 1993 Eletronics Arts Disk 1 of 2 Program | [D](D) | PASS | new |  |  |
| 2026-12-10 | Deluxe Paint IV v4.61 Update | [D](D) | FAIL | new |  |  |
| 2026-12-10 | Deluxe Paint V v5.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Deluxe Paint V v5.2 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Demo Mania v1.80 (1994)(Black Legend)(DE) | [D](D) | PASS | new |  |  |
| 2026-12-10 | Demo Mania v1.80 (1995)(Silicon Motion)(SW) | [D](D) | PASS | new |  |  |
| 2026-12-10 | Demo Mania v1.80 1994 Black Legend Disk 1 of 2 Program | [D](D) | PASS | new |  |  |
| 2026-12-10 | DesktopMAGIC v2.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DesktopMAGIC v3.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Device-Masher System - DMS v2.03 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Device-Masher System - DMS v2.04 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Diavolo Backup Pro v3.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Diavolo Backup Pro v3.2 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Diavolo Backup Pro v3.4 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Diavolo Backup v1.10 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Diavolo Backup v1.12 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Diavolo Backup v1.22 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Diavolo Backup v1.7 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Diavolo Backup v1.9 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Dice C v3 - Amiga Shopper Cutdown | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiffMaster.OS3.1.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiffMaster.OS3.1.1 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiffMaster.OS3.1.2 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DigiLab v2.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DigiLab v3.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Digita Organiser | [D](D) | PASS | new |  |  |
| 2026-12-10 | Digita Organiser 96 Plus Pack | [D](D) | PASS | new |  |  |
| 2026-12-10 | Digita Organiser v1.1 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Digita Organiser v2.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Digita Print Manager v2 AGA | [D](D) | PASS | new |  |  |
| 2026-12-10 | Digital Image | [D](D) | PASS | new |  |  |
| 2026-12-10 | Digital Sound Studio v2.03 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Digital Universe v1.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DirWork v2.1 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Direct Templates | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v4.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v4.01 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v4.10 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v4.11 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v4.12 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v4.12A | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v5.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v5.11 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v5.5 (1996)(GP Software) | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v5.5 (1996-08-20)(GP Software) | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v5.5 Magellan Update | [D](D) | PASS | new |  |  |
| 2026-12-10 | Directory Opus v5.61 Magellan Update | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiskExpander v2.1 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiskMAGIC v1.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiskMAGIC v2.96 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiskSalv 3 v12.10 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiskSalv 3 v12.11 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiskSalv Four v13.6f | [D](D) | PASS | new |  |  |
| 2026-12-10 | DiskSalv v2 rev11.31 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Distant Suns v4.2 | [D](D) | PASS | new |  |  |
| 2026-12-10 | Distant Suns v5.0 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DosControl v4.0 | [D](D) | FAIL | new |  |  |
| 2026-12-10 | DosControl v5.0f | [D](D) | PASS | new |  |  |
| 2026-12-10 | DosControl v5.1c | [D](D) | PASS | new |  |  |
| 2026-12-10 | DosControl v5.2 | [D](D) | PASS | new |  |  |
| 2026-12-10 | DosControl v6.0m | [D](D) | PASS | new |  |  |
| 2026-12-10 | DrawStudio v1.0.2 | [D](D) | PASS | new |  |  |
| 2026-12-10 | dopus422 | [D](D) | PASS | new |  |  |
| 2026-12-10 | EGS Spectrum Software 110-24 v6.5 | [E](E) | PASS | new |  |  |
| 2026-12-10 | EGS-ImageFX | [E](E) | PASS | new |  |  |
| 2026-12-10 | ENLAN-DFS v2.0 | [E](E) | PASS | new |  |  |
| 2026-12-10 | ES3000 AMIGA Image Receiver Utility v1.0 | [E](E) | PASS | new |  |  |
| 2026-12-10 | EaglePlayer v1.50 | [E](E) | PASS | new |  |  |
| 2026-12-10 | EaglePlayer v1.52 | [E](E) | PASS | new |  |  |
| 2026-12-10 | EaglePlayer v1.52b | [E](E) | PASS | new |  |  |
| 2026-12-10 | EasyLedgers 2 rev C1.05 | [E](E) | PASS | new |  |  |
| 2026-12-10 | EasyLife v1.10 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Edge v1.704 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Edge v1.721 (1994-01-31)(Inovatronics)(DE) | [E](E) | PASS | new |  |  |
| 2026-12-10 | Edge v1.721 (1994-02-01)(Inovatronics) | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation Lite v1.0 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation Pro v1.4 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation Pro v1.4 1996-05-21 Utilities Unlimited HD emulator | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation v3.7 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation v3.9 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation v3.91 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation v4.0 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation v4.2 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation v4.6 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation v5.0 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant MAC Emulation v5.5 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant e586DX v1.0 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant e586DX v1.1 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant e586DX v2.0 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant e586DX v2.1 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant e586DX v2.2 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Emplant e586DX v2.3 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Enigma II Project | [E](E) | PASS | new |  |  |
| 2026-12-10 | Epson ES-600C Install | [E](E) | PASS | new |  |  |
| 2026-12-10 | Essence Vol 1 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Essence Vol 2 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Euro Uebersetzer v1.2 | [E](E) | PASS | new |  |  |
| 2026-12-10 | eTeacher angielski | [E](E) | PASS | new |  |  |
| 2026-12-10 | [edgesnap](http://aminet.net/util/cdity/edgesnap.lha) | [E](E) | PASS | reset (was Novice PASS) | 352 | 2026-12-09 |
| 2026-12-10 | edgesnap.OS4-MorphOS.0.64 | [E](E) | PASS | new |  |  |
| 2026-12-10 | edgesnap.aarch64-aros.0.53 | [E](E) | PASS | new |  |  |
| 2026-12-10 | edgesnap.aarch64-aros.0.54 | [E](E) | PASS | new |  |  |
| 2026-12-10 | edgesnap.i386-aros.0.53 | [E](E) | PASS | new |  |  |
| 2026-12-10 | edgesnap.i386-aros.0.54 | [E](E) | PASS | new |  |  |
| 2026-12-10 | edgesnap.m68k-amigaos.0.53beta | [E](E) | PASS | new |  |  |
| 2026-12-10 | edgesnap.m68k-amigaos.0.54beta | [E](E) | PASS | new |  |  |
| 2026-12-10 | edgesnap.m68k-amigaos.OS3.0.51-beta | [E](E) | PASS | new |  |  |
| 2026-12-10 | emplant_macsw_55 | [E](E) | PASS | new |  |  |
| 2026-12-10 | emplant_prosw_14 | [E](E) | PASS | new |  |  |
| 2026-12-10 | Fast Deluxe Stripper v1.06d | [F](F) | PASS | new |  |  |
| 2026-12-10 | Fast Deluxe Stripper v4.0 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Fast Deluxe Stripper v4.5 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Fast Deluxe Stripper v4.7 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Fast Deluxe Stripper v5.0 | [F](F) | PASS | new |  |  |
| 2026-12-10 | FastATA 1200 MK-V CF-SATA Controller v11.5 | [F](F) | PASS | new |  |  |
| 2026-12-10 | FastATA 4000 and FastATA ZIV Controllers v3.1 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Calc 19xx - cr Trini Disk 1 of 4 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Calc v1.0 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Copy II r1 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Copy II r1 1992 SoftWood Disk 2 of 3 program | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Copy v1.2 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Data r1 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Data r1.1 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Data r2 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Data r3 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer 1996 Softwood Disk 1 of 9 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer 19xx - Disk 1 of 9 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer 97 (1997-03)(SoftWood)(US) | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer 97 (1997-05)(SoftWood)(DE) | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer r1 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer r3 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer r4 (1995-07)(SoftWood)(US) | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer r4 (1995-08)(SoftWood)(GB) | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer r4 (1995-08)(SoftWood)(US) | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer r5.03 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer r5.05 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer v2.1 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer v2.1 Sample Fonts | [F](F) | PASS | new |  |  |
| 2026-12-10 | Final Writer v2.B | [F](F) | PASS | new |  |  |
| 2026-12-10 | FinalFax95 & FinalWriter Patch for 68030 | [F](F) | PASS | new |  |  |
| 2026-12-10 | FinalWrapper v3.0 | [F](F) | PASS | new |  |  |
| 2026-12-10 | FindPlus.OS3.1.1.0 | [F](F) | PASS | new |  |  |
| 2026-12-10 | FindPlus.OS3.1.1.1 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Firma v6.1E | [F](F) | PASS | new |  |  |
| 2026-12-10 | FlashMandelNG_OS4_5.3-30-dec-2024 | [F](F) | PASS | new |  |  |
| 2026-12-10 | FlashMandelNG_OS4_5.4_27-jul-2025 | [F](F) | PASS | new |  |  |
| 2026-12-10 | FolioworX Player | [F](F) | PASS | new |  |  |
| 2026-12-10 | FontDesigner v2.28 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Forge - Texture Designer | [F](F) | PASS | new |  |  |
| 2026-12-10 | Forge - Texture Designer v1.0 | [F](F) | PASS | new |  |  |
| 2026-12-10 | FrameMachine v1.0 | [F](F) | PASS | new |  |  |
| 2026-12-10 | FrameMachine v2.0 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Full_AmigaOS 3.9 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Fusion v3.1 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Fusion v3.2 | [F](F) | PASS | new |  |  |
| 2026-12-10 | Fusion-Forty Plug & Go 3.2 | [F](F) | PASS | new |  |  |
| 2026-12-10 | fat95.v20261115.OS3.20261115 | [F](F) | PASS | new |  |  |
| 2026-12-10 | fat95.v20261127.OS3 | [F](F) | PASS | new |  |  |
| 2026-12-10 | fpc-3.2.0a-i386-aros | [F](F) | PASS | new |  |  |
| 2026-12-10 | fpc-3.2.0a-m68k-amiga | [F](F) | PASS | new |  |  |
| 2026-12-10 | fpc-3.2.0a-ppc-amiga | [F](F) | PASS | new |  |  |
| 2026-12-10 | fpc-3.2.0a-ppc-morphos | [F](F) | PASS | new |  |  |
| 2026-12-10 | fpc-install.3.2.m68k_320 | [F](F) | PASS | new |  |  |
| 2026-12-10 | fpc-install.3.2.ppc-ami_320 | [F](F) | PASS | new |  |  |
| 2026-12-10 | fpc-install.3.2.ppc-mos_320 | [F](F) | PASS | new |  |  |
| 2026-12-10 | [GCC6.5.0b-Native](http://aminet.net/dev/gcc/GCC6.5.0b-Native.lha) | [G](G) | PASS | reset (was Novice PASS) | 391 | 2026-12-07 |
| 2026-12-10 | GPFax v2.01 | [G](G) | PASS | new |  |  |
| 2026-12-10 | GPFax v2.3 | [G](G) | PASS | new |  |  |
| 2026-12-10 | GVP A1200 SCSI-RAM Install Disk | [G](G) | PASS | new |  |  |
| 2026-12-10 | GVP A1230 Turbo+ Performance Series II Install Disk v1.00 (1993-09)(Great Valley Products) | [G](G) | PASS | new |  |  |
| 2026-12-10 | GVP A1230 Turbo+ Performance Series II Install Disk v1.00 (1993-09)(Great Valley Products)(DE) | [G](G) | PASS | new |  |  |
| 2026-12-10 | GVP A1291 SCSI kit Perfomance Series II Install Disk v1.0 | [G](G) | PASS | new |  |  |
| 2026-12-10 | GVP A4008 Install Disk v2.07 | [G](G) | PASS | new |  |  |
| 2026-12-10 | GVP IOExtender Install Disk v1.1 | [G](G) | PASS | new |  |  |
| 2026-12-10 | GVP IOExtender Install Disk v1.11 | [G](G) | PASS | new |  |  |
| 2026-12-10 | GameSmith | [G](G) | PASS | new |  |  |
| 2026-12-10 | Geografia | [G](G) | PASS | new |  |  |
| 2026-12-10 | GigaMem v3.0 | [G](G) | PASS | new |  |  |
| 2026-12-10 | GigaMem v3.12 | [G](G) | PASS | new |  |  |
| 2026-12-10 | Graphics Workbench v1.0 | [G](G) | PASS | new |  |  |
| 2026-12-10 | HWP_AVCodec_1.5 | [H](H) | PASS | new |  |  |
| 2026-12-10 | HWP_RapaGUI_2.1 | [H](H) | PASS | new |  |  |
| 2026-12-10 | HWP_RapaGUI_2.2 | [H](H) | PASS | new |  |  |
| 2026-12-10 | HWP_VectorGfx_12 | [H](H) | PASS | new |  |  |
| 2026-12-10 | HWP_XMP_10 | [H](H) | PASS | new |  |  |
| 2026-12-10 | HWP_hURL_10 | [H](H) | PASS | new |  |  |
| 2026-12-10 | HWP_hURL_11 | [H](H) | PASS | new |  |  |
| 2026-12-10 | HWP_hURL_2.0 | [H](H) | PASS | new |  |  |
| 2026-12-10 | Helm v1.46 | [H](H) | PASS | new |  |  |
| 2026-12-10 | Helm v1.46 1993 Eagle Tree Software Disk 1 of 3 HD | [H](H) | PASS | new |  |  |
| 2026-12-10 | HiSoft BASIC v2.00 | [H](H) | FAIL | new |  |  |
| 2026-12-10 | HiSoft BASIC v2.00 1994 HiSoft | [H](H) | FAIL | new |  |  |
| 2026-12-10 | HiSoft C++ v4.0 | [H](H) | PASS | new |  |  |
| 2026-12-10 | High Speed Pascal 2 v1.20 | [H](H) | FAIL | new |  |  |
| 2026-12-10 | Hiper Slownik - Angielsko-Polski | [H](H) | PASS | new |  |  |
| 2026-12-10 | Hiper Slownik - Polsko-Angielski | [H](H) | PASS | new |  |  |
| 2026-12-10 | Hisoft C v4.0 1997 Hisoft Disk 1 of 7 | [H](H) | PASS | new |  |  |
| 2026-12-10 | HotHelp v3.00 | [H](H) | PASS | new |  |  |
| 2026-12-10 | Hothelp 3.1 | [H](H) | PASS | new |  |  |
| 2026-12-10 | Hothelp 3.3 | [H](H) | PASS | new |  |  |
| 2026-12-10 | Humanoid v1.0 | [H](H) | PASS | new |  |  |
| 2026-12-10 | HyperCache v2.0 | [H](H) | PASS | new |  |  |
| 2026-12-10 | high speed pascal v1.20 1994 hisoft disk 1 of 2 | [H](H) | FAIL | new |  |  |
| 2026-12-10 | IBrowse2.3-Documentation | [I](I) | PASS | new |  |  |
| 2026-12-10 | IDEfix v104.2 | [I](I) | PASS | new |  |  |
| 2026-12-10 | IdentifyUsr.OS3.45.2 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Image Studio v2.0.0 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Image2PDF_26 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Image2PDF_27 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Image2PDF_AK_2.8 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Image2PDF_AROS_2.8 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Image2PDF_MOS_2.8 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Image2PDF_OS3_2.8 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Image2PDF_OS4_2.8 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageDesk v1.2 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageDesk v1.5 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageFX v1.03.163 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageFX v1.50.1265 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageFX v1.50.1339 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageFX v2.0.1758 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageFX v2.1.1978 Update | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageFX v2.6.2106 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageMaster RT v1.50b | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageMaster v9.20 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ImageStudio v2.3.0 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Imagine v3.0 (1994)(Impulse) | [I](I) | PASS | new |  |  |
| 2026-12-10 | Imagine v3.0 (1994)(Impulse)(NTSC) | [I](I) | PASS | new |  |  |
| 2026-12-10 | Imagine v3.0 (1994)(Impulse)(PAL) | [I](I) | PASS | new |  |  |
| 2026-12-10 | Imagine v3.1 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Imagine v3.1 Update | [I](I) | PASS | new |  |  |
| 2026-12-10 | Imagine v3.2 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Imagine v3.3 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Imagine v4.0 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Infonexus v2.2 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Install-PGP5 | [I](I) | PASS | new |  |  |
| 2026-12-10 | Installer v43.3 1996 Amiga International | [I](I) | Unknown | new |  |  |
| 2026-12-10 | Installer v43.3 | [I](I) | Unknown | new |  |  |
| 2026-12-10 | InstallerLG.i386-aros_0.1.0-alpha.36 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.i386-aros_0.1.0-alpha.37 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.i386-aros_010-alpha | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.i386-aros_010_alpha_20180928 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.i386-aros_010alpha34 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.ppc-morphos_0.1.0-alpha.36 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.ppc-morphos_0.1.0-alpha.37 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.ppc-morphos_010_alpha20180928 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.ppc-morphos_010alpha34 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_0.1.0-alpha.36 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_0.1.0-alpha.37 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_010-alpha | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_01003302019 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_010_2 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_010_alpha20180928 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_101alpha34 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_20181012 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_20181023 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_20181109 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_20181229 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_20190920 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_20191112 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InstallerLG.src_20200728 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InterBase Pro | [I](I) | PASS | new |  |  |
| 2026-12-10 | InterBase v1.02 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InterBase v2.0 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InterChange Plus v3.0 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InterSpread Pro v1.00 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InterTalk Pro v1.04 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InterTalk v1.04 | [I](I) | PASS | new |  |  |
| 2026-12-10 | InterWord Pro | [I](I) | PASS | new |  |  |
| 2026-12-10 | Internet Surfer Package | [I](I) | PASS | new |  |  |
| 2026-12-10 | Internet Surfer Package 1996 Amiga Technologies Disk 1 of 3 HD | [I](I) | PASS | new |  |  |
| 2026-12-10 | ignition_1.00beta6 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ignition_101 | [I](I) | PASS | new |  |  |
| 2026-12-10 | ignition_OS4_1.30 | [I](I) | PASS | new |  |  |
| 2026-12-10 | J4th1of3 | [J](J) | PASS | new |  |  |
| 2026-12-10 | JpegLibraryPrefsItaCat_11 | [J](J) | PASS | new |  |  |
| 2026-12-10 | LHArchiver_1.11 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LHArchiver_WOS_1.13 | [L](L) | PASS | new |  |  |
| 2026-12-10 | Leto v2.1 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LightRAVE v3.1 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LightWave v3.5 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LumiGram.OS3.0.2 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LumiGram.OS3.0.3 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LumiGram.OS3.0.4 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LumiGram_MOS.0.2 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LumiGram_MOS.0.3 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LumiGram_MOS.0.4 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LumiGram_OS4.0.2 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LumiGram_OS4.0.3 | [L](L) | PASS | new |  |  |
| 2026-12-10 | LumiGram_OS4.0.4 | [L](L) | PASS | new |  |  |
| 2026-12-10 | Lupa.OS3.1.1.10 | [L](L) | PASS | new |  |  |
| 2026-12-10 | Lupa.OS3.1.1.11 | [L](L) | PASS | new |  |  |
| 2026-12-10 | Lupa.OS3.1.1.6 | [L](L) | PASS | new |  |  |
| 2026-12-10 | Lupa.OS3.1.1.7 | [L](L) | PASS | new |  |  |
| 2026-12-10 | Lupa.OS3.1.1.9 | [L](L) | PASS | new |  |  |
| 2026-12-10 | MMULib.OS3.47.12 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MMV8_302_Disk_1 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MMV8_Disk_1 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MMV8_Disk_1_303 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MUIbase-4.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MaVi Preview 1 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Macro68 v3.165 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Magic Expansion v1.3 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Magic Workbench Extras Volume 2 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MainActor Broadcast v1.00 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Mainactor Broadcast v1.04 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maple V r3 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Master Virus Killer Professional The v3.1378 1993-12-06 BAYS Ste | [M](M) | PASS | new |  |  |
| 2026-12-10 | Master Virus Killer Professional, The v3.1378 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MasterISO v1.26 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MasterISO v1.29 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MasterISO v2.5 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MaxDOS v2.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Basic v3.00 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Basic v3.00 1994-10-25 MAXON Computer DE Disk 1 of 2 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon C++ Light v3.00.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon C++ v1.01.6 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Cinema 4D Professional v2.1 (1995)(MAXON Computer) | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Cinema 4D Professional v2.1 (1995)(MAXON Computer)(DE) | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Cinema 4D Professional v2.1 (demo) (1995)(MAXON Computer) | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Cinema 4D Professional v3.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Cinema 4D Professional v3.1 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Cinema 4D v1.5 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Magic v2.0 (1993)(MAXON Computer)(DE) | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Magic v2.0 (1994)(MAXON Computer) | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Magic v3.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Multimedia | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Pascal v3.00.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Pascal v3.00.0 1994-07-27 MAXON Computer DE Disk 1 of 3 HD | [M](M) | PASS | new |  |  |
| 2026-12-10 | Maxon Word v0.985 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MaxonCAD v2.5 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MediaMAGIC | [M](M) | PASS | new |  |  |
| 2026-12-10 | MediaPoint v3.5 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MediaPoint v3.5 1993 MediaPoint International Disk 1 of 6 HD | [M](M) | PASS | new |  |  |
| 2026-12-10 | MegaloSound v1.35 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MegaloSound v1.37 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MegaloSound v1.39 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Merlin Install | [M](M) | PASS | new |  |  |
| 2026-12-10 | Merlin Install v1.36 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Merlin Install v1.40 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Merlin Install v1.44 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Miser Print v1.14 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Money Matters v3.01 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Money Matters v4.02 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Money Matters v4.02 1996 Digita HD | [M](M) | PASS | new |  |  |
| 2026-12-10 | Montage 24 AGA | [M](M) | PASS | new |  |  |
| 2026-12-10 | Montage Postscript Module | [M](M) | PASS | new |  |  |
| 2026-12-10 | Montage v1.02 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Moonlight-Amiga.OS3.0.3.38 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Morph Plus | [M](M) | PASS | new |  |  |
| 2026-12-10 | MovieGuide Pro v1.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MovieGuide Pro v1.02 - Update Disk | [M](M) | PASS | new |  |  |
| 2026-12-10 | MovieGuide Pro v1.1 - Update Disk | [M](M) | PASS | new |  |  |
| 2026-12-10 | MovieGuide Pro v2.0 - Update Disk | [M](M) | PASS | new |  |  |
| 2026-12-10 | MovieGuide Pro v2.0c | [M](M) | PASS | new |  |  |
| 2026-12-10 | MovieGuide v3.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MovieShop v2.1 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MovieShop v3.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MovieShop v4.2 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Multi Fax Professional v4.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Multi Fax Professional v4.0 1995 TKR Disk 1 of 3 WB | [M](M) | PASS | new |  |  |
| 2026-12-10 | Multi File Zoo Randomizer | [M](M) | PASS | new |  |  |
| 2026-12-10 | Multi Icons v2.1 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MultiConnect v1.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | MultiLayer v1.730 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Multitudinous v4.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | Music-X v2.0 | [M](M) | PASS | new |  |  |
| 2026-12-10 | NOG2 - No Guru 2.1 | [N](N) | PASS | new |  |  |
| 2026-12-10 | Nauka Jazdy | [N](N) | PASS | new |  |  |
| 2026-12-10 | Net&Web | [N](N) | PASS | new |  |  |
| 2026-12-10 | NetworkPC v3.8 | [N](N) | PASS | new |  |  |
| 2026-12-10 | Nucleus Menu Designer v1.0a | [N](N) | PASS | new |  |  |
| 2026-12-10 | Nucleus Menu Designer v1.1a | [N](N) | PASS | new |  |  |
| 2026-12-10 | netsurf_039 | [N](N) | PASS | new |  |  |
| 2026-12-10 | netsurf_310 | [N](N) | PASS | new |  |  |
| 2026-12-10 | netsurf_38 | [N](N) | PASS | new |  |  |
| 2026-12-10 | netsurf_os3_039beta | [N](N) | PASS | new |  |  |
| 2026-12-10 | netsurf_os3_310beta | [N](N) | PASS | new |  |  |
| 2026-12-10 | novadock.OS3.0.1 | [N](N) | PASS | new |  |  |
| 2026-12-10 | novadock.OS3.0.2 | [N](N) | PASS | new |  |  |
| 2026-12-10 | novadock.OS3.0.3 | [N](N) | PASS | new |  |  |
| 2026-12-10 | novadock.OS3.0.4 | [N](N) | PASS | new |  |  |
| 2026-12-10 | novadock.OS3.0.5 | [N](N) | PASS | new |  |  |
| 2026-12-10 | novadock.OS3.0.6 | [N](N) | PASS | new |  |  |
| 2026-12-10 | Oberon v3.2 | [O](O) | FAIL | new |  |  |
| 2026-12-10 | Oberon v3.2 1994 A L Disk 1 of 4 WB | [O](O) | FAIL | new |  |  |
| 2026-12-10 | OctaMED SoundStudio v1.00 | [O](O) | PASS | new |  |  |
| 2026-12-10 | OctaMED SoundStudio v1.00 1996 RBF Software Disk 1 of 2 | [O](O) | PASS | new |  |  |
| 2026-12-10 | PC-Task v3.00 r1.00 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PC-Task v3.10 r2.00 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PC-Task v3.10 r2.00 Updater | [P](P) | PASS | new |  |  |
| 2026-12-10 | PC-Task v4.00 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PCx - The Professional x86 Emulator v1.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PEGGER v1.2 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PEGGER v2.06 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PLATOTerm v0.1 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageMonster v1.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageSetter III | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageSetter III v3.1 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 - Gary's Effects | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 - JPEG Filter v1.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 - Postscript Printer Drivers | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 - TrueType Font Engine | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 - WordsWorth Filter v1.0a | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 v1.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 v1.0a | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 v3.0h - Update Disk | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 v3.0i | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream 3 v3.2 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PageStream v2.2 Hot Links | [P](P) | PASS | new |  |  |
| 2026-12-10 | Pagesetter III v3.1 1992 Gold Disk Inc. AGA Disk 3 of 3 Install | [P](P) | PASS | new |  |  |
| 2026-12-10 | ParBENCH - ParNET & SerNET Installation Scripts Disk v3.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ParBENCH - ParNET Installation Scripts Disk v3.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ParBENCH - ParNET Installation Scripts Disk v3.1 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Personal Paint v6.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Personal Paint v6.1 (1994)(Cloanto) | [P](P) | PASS | new |  |  |
| 2026-12-10 | Personal Paint v6.1 (1994)(Cloanto)(DE) | [P](P) | PASS | new |  |  |
| 2026-12-10 | Personal Paint v6.3 (1994)(Cloanto) | [P](P) | PASS | new |  |  |
| 2026-12-10 | Personal Paint v6.3 (1994)(Cloanto)(IT) | [P](P) | PASS | new |  |  |
| 2026-12-10 | Personal Paint v6.4 (1995)(Cloanto) | [P](P) | PASS | new |  |  |
| 2026-12-10 | Personal Paint v6.4 (1995)(Cloanto)(M3) | [P](P) | PASS | new |  |  |
| 2026-12-10 | Personal Paint v6.4 1995 Cloanto Disk 2 of 2 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PhotoWorkX v1.71 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Photogenics v1.0 rev 1.161 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Photogenics v1.1 rev 1.177 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Photogenics v1.1 rev 1.177 Update | [P](P) | PASS | new |  |  |
| 2026-12-10 | Photogenics v1.1a rev 1.179 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Photogenics v1.2 rev 1.252 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Photogenics v1.2a rev 1.307 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Photogenics v2.0a rev 1.338 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Picasso Software v1.7 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Picasso Software v1.71 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Picasso Software v2.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Picasso Software v2.2 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Picasso96 Install v1.33 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Picasso96-2_1.e | [P](P) | PASS | new |  |  |
| 2026-12-10 | Pisarz v3.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Pixel 3D Professional v2.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PixooLib.OS3.1.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PlaySID v3.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Plumage.OS3.0.48-preview | [P](P) | PASS | new |  |  |
| 2026-12-10 | Power Player v4.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PowerCache v37.104 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PowerTablet Driver for Genius Newsketch v1.1 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PowerUP and 060 Accelerator Disk - Install Disk v2.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | PowerUP and 060 Accelerator Disk - Install Disk v2.0b | [P](P) | PASS | new |  |  |
| 2026-12-10 | PowerUP and 060 Accelerator Disk - Install Disk v2.0d | [P](P) | PASS | new |  |  |
| 2026-12-10 | Presentation Master v1.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ProCONTROL v1.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ProTracker v3.32 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ProTracker v3.33 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ProTracker v3.50 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ProTracker v3.55 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ProTracker v3.58 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ProWrite v3.3 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Professional Conversion Pack v2.3.0b | [P](P) | PASS | new |  |  |
| 2026-12-10 | Professional Conversion Pack v2.3.0c | [P](P) | PASS | new |  |  |
| 2026-12-10 | Professional Conversion Pack v2.5.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Professional Draw v3.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Professional Page v4.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Professional Page v4.0 1993 Gold Disk Disk 1 of 4 HD | [P](P) | PASS | new |  |  |
| 2026-12-10 | Professional Page v4.0a | [P](P) | PASS | new |  |  |
| 2026-12-10 | Professional Page v4.1 Update | [P](P) | PASS | new |  |  |
| 2026-12-10 | Professional Page v4.1 Update 1993 Gold Disk update disk | [P](P) | PASS | new |  |  |
| 2026-12-10 | Proper Grammer 2.0 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Protext v6.10 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Protext v6.11 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Protext v6.11 1993 Arnor Disk 1 of 4 Program | [P](P) | PASS | new |  |  |
| 2026-12-10 | ptable.OS3.v20261115 | [P](P) | PASS | new |  |  |
| 2026-12-10 | ptable.v20261115.OS3 | [P](P) | PASS | new |  |  |
| 2026-12-10 | Quarterback v5.04 | [Q](Q) | PASS | new |  |  |
| 2026-12-10 | Quarterback v6.0 | [Q](Q) | PASS | new |  |  |
| 2026-12-10 | quarterback_src | [Q](Q) | PASS | new |  |  |
| 2026-12-10 | RadeonGL.OS3.0.15 | [R](R) | PASS | new |  |  |
| 2026-12-10 | RadeonGL.OS3.0.4 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReOrg v3.11 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReSource v6.06 | [R](R) | PASS | new |  |  |
| 2026-12-10 | Real 3D v2.47 | [R](R) | PASS | new |  |  |
| 2026-12-10 | Real 3D v3.11 | [R](R) | PASS | new |  |  |
| 2026-12-10 | Reflections v3.05 | [R](R) | PASS | new |  |  |
| 2026-12-10 | Reflections v3.06 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_712 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_714 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_72 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_721 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_73 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_74 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_741 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_75 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_751 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_752 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_753 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_76 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_77 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_771 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_78 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_781 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_79 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_791 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_792 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_793 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_8.5 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_8.6 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_8.62 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_8.63 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_8.64 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_8.65 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_8.66 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_8.67 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_8.68 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_80 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_802 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus-OS4_803 | [R](R) | PASS | new |  |  |
| 2026-12-10 | ReportPlus71 | [R](R) | PASS | new |  |  |
| 2026-12-10 | RetroArchCores_Inst_3x_v.21beta10 | [R](R) | PASS | new |  |  |
| 2026-12-10 | RetroArchWos_1.21r1 | [R](R) | PASS | new |  |  |
| 2026-12-10 | Rexecute | [R](R) | PASS | new |  |  |
| 2026-12-10 | S.A.M. Sample Synthesizer | [S](S) | PASS | new |  |  |
| 2026-12-10 | SAS C Compiler v6.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | SAS C Compiler v6.50 (1993-10-01)(SAS Institute) | [S](S) | PASS | new |  |  |
| 2026-12-10 | SAS C Compiler v6.50 (1993-10-31)(SAS Institute) | [S](S) | PASS | new |  |  |
| 2026-12-10 | SAS C v6.50 19xx | [S](S) | PASS | new |  |  |
| 2026-12-10 | SCSI Tool Disk v1.3 (1995-05)(Phase 5)(DE) | [S](S) | PASS | new |  |  |
| 2026-12-10 | SCSI Tool Disk v1.3 (1996-04)(Phase 5)(DE) | [S](S) | PASS | new |  |  |
| 2026-12-10 | SCSI Tool Disk v2.2b (1997-01-10)(Phase 5)(DE)(de-en) | [S](S) | PASS | new |  |  |
| 2026-12-10 | SCSI Tool Disk v2.2b (1997-01-17)(Phase 5)(DE)(de-en) | [S](S) | PASS | new |  |  |
| 2026-12-10 | SCSI Tool Disk v2.4 | [S](S) | PASS | new |  |  |
| 2026-12-10 | SIGMAth v2.2 | [S](S) | PASS | new |  |  |
| 2026-12-10 | SPIMasterBus Installer v1.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | SPIMasterBus Installer v1.2 | [S](S) | PASS | new |  |  |
| 2026-12-10 | STFax Professional v3.1 | [S](S) | PASS | new |  |  |
| 2026-12-10 | SWO_28_Amiga | [S](S) | PASS | new |  |  |
| 2026-12-10 | Scala InfoChannel IC400 v48.3 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Scala InfoChannel IC500 v51.27 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Scala MPEG Decoder MD100 EX | [S](S) | PASS | new |  |  |
| 2026-12-10 | Scala Multimedia MM200 v2.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Scala Multimedia MM300 (1993)(Scala AS) | [S](S) | PASS | new |  |  |
| 2026-12-10 | Scala Multimedia MM300 (1993)(Scala AS)(NO) | [S](S) | PASS | new |  |  |
| 2026-12-10 | Scala Multimedia MM400 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Schreibmaschine v2.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | ScreamerNet v3.42b | [S](S) | PASS | new |  |  |
| 2026-12-10 | Secal v1.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Sequencer 32 Professional | [S](S) | PASS | new |  |  |
| 2026-12-10 | SerNet | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried AWAC v1.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried AWAC v1.2 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried Alpha v1.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried Antivirus Professional v1.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried Antivirus Professional v1.4 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried Antivirus Professional v1.4 1995-08-03 Siegfried Soft DE de-en | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried-Copy v1.3 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried-Copy v1.4 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried-Copy v1.5 (1994-10-10)(Siegfried Soft)(DE)(de-en) | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried-Copy v1.5 (1995-01-30)(Siegfried Soft)(DE)(de-en) | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried-Copy v1.7 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Siegfried-Copy v2.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | [SkinPatch](http://aminet.net/util/wb/SkinPatch.lha) | [S](S) | PASS | reset (was Novice PASS) | 336 | 2026-12-07 |
| 2026-12-10 | SkinPatch.OS3.1.1 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Soft-Cat v2.03 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Sound Probe v1.72 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Sound Probe v1.76 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Sound Probe v2.11 | [S](S) | PASS | new |  |  |
| 2026-12-10 | SpectraPaint v1.2 - Upgrade Disk | [S](S) | PASS | new |  |  |
| 2026-12-10 | Speedup v3.00 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Speedup v4.00 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Speedup v5.00 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Spot v1.2d | [S](S) | PASS | new |  |  |
| 2026-12-10 | Squirrel Jaz Tools v1.53 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Squirrel SCSI Installer v1.07 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Squirrel SCSI Installer v1.10 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Squirrel SCSI Interface v1.12 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Squirrel Zip Tools v1.5 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Star Driver Disk | [S](S) | PASS | new |  |  |
| 2026-12-10 | StereoScopic v2.4E | [S](S) | PASS | new |  |  |
| 2026-12-10 | Storm C v1.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Storm C v1.1 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Storm C v2.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Storm C v3.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | StormDJ.OS3.1.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | StormDJ.OS3.1.1 | [S](S) | PASS | new |  |  |
| 2026-12-10 | StormDJ.OS3.1.2 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Studio Printer Utility v1.0 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Studio Professional v2.00 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Studio Professional v2.03 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Studio Professional v2.04 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Studio Professional v2.08 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Studio Professional v2.10 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Studio v1.15 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Super DMS v2.001 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Super Play v1.02 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Surf Squirrel Interface 2.01 | [S](S) | PASS | new |  |  |
| 2026-12-10 | Surf Squirrel Interface v2.03 | [S](S) | PASS | new |  |  |
| 2026-12-10 | sfx-bin_20 | [S](S) | PASS | new |  |  |
| 2026-12-10 | sfx-bin_20m | [S](S) | PASS | new |  |  |
| 2026-12-10 | sfx-bin_30 | [S](S) | PASS | new |  |  |
| 2026-12-10 | sfx-bin_30m | [S](S) | PASS | new |  |  |
| 2026-12-10 | sfx-bin_40m | [S](S) | PASS | new |  |  |
| 2026-12-10 | sfx-bin_60m | [S](S) | PASS | new |  |  |
| 2026-12-10 | TURBOPrint Professional v4.0 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TURBOPrint Professional v4.10 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TURBOPrint Professional v5.0 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TURBOPrint Professional v5.1 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TURBOPrint Professional v6.0 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TURBOPrint Professional v7.0 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TURBOPrint Professional v7.05 | [T](T) | PASS | new |  |  |
| 2026-12-10 | Take-2 V.1.7b | [T](T) | PASS | new |  |  |
| 2026-12-10 | TapeWorm-FS v1.0 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TeleGazeta v1.39 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TeleGazeta v1.57 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TeleGazeta v1.59 beta | [T](T) | PASS | new |  |  |
| 2026-12-10 | TeleGazeta v2.04 test | [T](T) | PASS | new |  |  |
| 2026-12-10 | Termite | [T](T) | PASS | new |  |  |
| 2026-12-10 | Toaster Toolkit 4000 | [T](T) | PASS | new |  |  |
| 2026-12-10 | ToasterFX | [T](T) | PASS | new |  |  |
| 2026-12-10 | ToolsDaemon v2.1 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TrapFAX v1.1 | [T](T) | PASS | new |  |  |
| 2026-12-10 | Trasfondo.OS3.2.9.5 | [T](T) | PASS | new |  |  |
| 2026-12-10 | Trueprint v1.0.2 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TuneFinderMUI_0.1beta | [T](T) | PASS | new |  |  |
| 2026-12-10 | TuneFinderMUI_0.2beta | [T](T) | PASS | new |  |  |
| 2026-12-10 | TuneFinderMUI_0.6beta | [T](T) | PASS | new |  |  |
| 2026-12-10 | TuneFinderMUI_0.7beta | [T](T) | PASS | new |  |  |
| 2026-12-10 | TurboCalc v3.5 (1995)(Scatztruhe) | [T](T) | PASS | new |  |  |
| 2026-12-10 | TurboCalc v3.5 (1995)(Schatztruhe)(DE) | [T](T) | PASS | new |  |  |
| 2026-12-10 | TurboText v2.0 | [T](T) | PASS | new |  |  |
| 2026-12-10 | Twist v1.10 | [T](T) | PASS | new |  |  |
| 2026-12-10 | Twist2 v2.08 | [T](T) | PASS | new |  |  |
| 2026-12-10 | Twist2 v2.11 | [T](T) | PASS | new |  |  |
| 2026-12-10 | Twist3 v3.00 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TypeSmith v1.0 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TypeSmith v2.5 | [T](T) | PASS | new |  |  |
| 2026-12-10 | TypeSmith v2.5b | [T](T) | PASS | new |  |  |
| 2026-12-10 | TypeSmith v2.5b 1995-10 Relog HD | [T](T) | PASS | new |  |  |
| 2026-12-10 | tucanstudio-amiga.OS3.0.11.0 | [T](T) | PASS | new |  |  |
| 2026-12-10 | tucanstudio-amiga.OS3.0.11.1 | [T](T) | PASS | new |  |  |
| 2026-12-10 | Upper Disk Tools v1.00 | [U](U) | PASS | new |  |  |
| 2026-12-10 | Upper Disk Tools v1.01 | [U](U) | PASS | new |  |  |
| 2026-12-10 | Vertex v2.01.1 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Video Backup System v3.0 (1994-09-07)(Lyppens Software Productions)(PAL) | [V](V) | PASS | new |  |  |
| 2026-12-10 | Video Backup System v3.0 (1995-01-22)(Lyppens Software Productions)(PAL) | [V](V) | PASS | new |  |  |
| 2026-12-10 | Video Backup System v3.1 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Video Toaster v4.04 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Video Toaster v4.3 Bundle Pack | [V](V) | PASS | new |  |  |
| 2026-12-10 | VideoBackupSystem | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.0-i386-aros_801427 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.0-mos_801427 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-i386-aros_811099 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-i386-aros_812146 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-i386-aros_81341 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-i386-aros_81347 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-i386-aros_81401 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-i386-aros_81490 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-i386-aros_81527 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-i386-aros_81662 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-i386-aros_81932 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-mos_81342 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-mos_81347 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-ppc-amigaos_812146 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-ppc-morphos_811099 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-ppc-morphos_812146 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-ppc-morphos_81401 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-ppc-morphos_81490 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-ppc-morphos_81527 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-ppc-morphos_81662 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.1-ppc-morphos_81932 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-i386-aros_821583 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-i386-aros_822000 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-i386-aros_822121 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-i386-aros_822148 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-i386-aros_8225 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-amigaos_821583 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-amigaos_822000 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-amigaos_822121 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-amigaos_822148 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-amigaos_8225 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-morphos_821583 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-morphos_822000 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-morphos_822121 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-morphos_822148 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_8.2-ppc-morphos_8225 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_9.1-i386-aros_9.1.1869 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_9.1-ppc-amigaos_9.1.1869 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_9.1-ppc-morphos_9.1.1869 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vim_9.1-x86_64-aros_9.1.1869 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusChecker v6.45 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusScanner v2.1 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusScanner v2.4 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusWorkshop v5.8 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusWorkshop v5.9 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusWorkshop v6.0 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusWorkshop v6.4 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusWorkshop v6.5 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusWorkshop v6.6 | [V](V) | PASS | new |  |  |
| 2026-12-10 | VirusWorkshop v6.7 | [V](V) | PASS | new |  |  |
| 2026-12-10 | Vista Pro v3.05 | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_amigaos68k_09f | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_amigaos68k_09g | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_amigaosppc_09f | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_amigaosppc_09g | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_morphos_09f | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_morphos_09g | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_powerup_09f | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_powerup_09g | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_warpos_09f | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_bin_warpos_09g | [V](V) | PASS | new |  |  |
| 2026-12-10 | vbcc_target_m68k-amigaos | [V](V) | PASS | new |  |  |
| 2026-12-10 | WaveLink v1.0 | [W](W) | PASS | new |  |  |
| 2026-12-10 | WaveMaker v2.0 | [W](W) | PASS | new |  |  |
| 2026-12-10 | WhiteBox - Final Version | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wicher Accelerators Software v2.3 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wicher Software v1.3 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wicher Software v2.5 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wicher Software v2.7 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wicher Software v2.8b3 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wordworth v3.0 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wordworth v3.0a | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wordworth v3.1SE | [W](W) | FAIL | new |  |  |
| 2026-12-10 | Wordworth v4SE (1995)(Digita) | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wordworth v4SE (1995)(Digita)(DE) | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wordworth v5.0 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wordworth v7.0 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wordworth v7.0 1998 Digita International cr FTH Disk 1 of 4 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Workbench v2.1 rev 38.30 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Workbench v2.1 rev 38.35 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Workbench v2.1 rev 38.36 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Workbench v3.0 rev 39.29 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Workbench v3.1 rev 40.29 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Workbench v3.1 rev 40.42 (1994)(Commodore)(M10) | [W](W) | PASS | new |  |  |
| 2026-12-10 | Workbench v3.1 rev 40.42 (1994)(Commodore)(beta) | [W](W) | PASS | new |  |  |
| 2026-12-10 | Workbench v3.1 rev 40.42 (1996)(ESCOM)(M10) | [W](W) | PASS | new |  |  |
| 2026-12-10 | World Construction Set v1.092 | [W](W) | PASS | new |  |  |
| 2026-12-10 | World Construction Set v1.1 | [W](W) | PASS | new |  |  |
| 2026-12-10 | World Construction Set v1.25 | [W](W) | PASS | new |  |  |
| 2026-12-10 | World Construction Set v1.26 | [W](W) | PASS | new |  |  |
| 2026-12-10 | World Construction Set v2.04 | [W](W) | PASS | new |  |  |
| 2026-12-10 | World Construction Set v2.04 1996-04-10 Questar Productions Disk 1 of 7 HD | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wzonka-Lad.OS3.1.10.00 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wzonka-Lad.OS3.1.11.00 | [W](W) | PASS | new |  |  |
| 2026-12-10 | Wzonka-Lad.OS3.1.12.00 | [W](W) | PASS | new |  |  |
| 2026-12-10 | wb31-install | [W](W) | PASS | new |  |  |
| 2026-12-10 | wirenet_1999 | [W](W) | PASS | new |  |  |
| 2026-12-10 | X-CAD 2000 v3.1 | [X](X) | PASS | new |  |  |
| 2026-12-10 | X-DVE v3.10 | [X](X) | PASS | new |  |  |
| 2026-12-10 | XenoLink z4 v1.90 | [X](X) | PASS | new |  |  |
| 2026-12-10 | XenoLink z4 v1.90 1994-03 Xenomiga Technology Disk 1 of 2 cr Medellin | [X](X) | PASS | new |  |  |
| 2026-12-10 | xad_libarchive_31 | [X](X) | PASS | new |  |  |
| 2026-12-10 | Zeus BBS v0.145 | [Z](Z) | PASS | new |  |  |
| 2026-12-10 | Zeus BBS v0.145 1995 - Disk 1 of 3 HD | [Z](Z) | PASS | new |  |  |
| 2026-12-10 | Zune68.OS3.2026-11-18beta4 | [Z](Z) | PASS | new |  |  |
| 2026-12-10 | Zune68.OS3.20261122b5 | [Z](Z) | PASS | new |  |  |
| 2026-12-10 | Zune68.OS3.2026116-beta3 | [Z](Z) | PASS | new |  |  |
| 2026-12-10 | [Plumage_68k_0.50](http://aminet.net/util/wb/Plumage_68k_0.50.lha) | [P](P) | PASS | new | 81 | 2026-12-06 |
| 2026-12-10 | [Amix570](http://aminet.net/comm/amiex/Amix570.lha) | [A](A) | PASS | new | 179 | 2026-12-06 |
| 2026-12-10 | [unipad](http://aminet.net/driver/input/unipad.lha) | [U](U) | PASS | new | 59 | 2026-12-07 |
| 2026-12-10 | [webpdt](http://aminet.net/util/dtype/webpdt.lha) | [W](W) | PASS | new | 39 | 2026-12-09 |
| 2026-12-10 | [webpdt-OS4](http://aminet.net/util/dtype/webpdt-OS4.lha) | [W](W) | PASS | new | 36 | 2026-12-09 |
| 2026-12-10 | [webpdt-MOS](http://aminet.net/util/dtype/webpdt-MOS.lha) | [W](W) | PASS | new | 28 | 2026-12-09 |
| 2026-12-10 | [LumiWebP](http://aminet.net/util/dtype/LumiWebP.lha) | [L](L) | PASS | new | 39 | 2026-12-09 |
| 2026-12-10 | [LumiSVG](http://aminet.net/util/dtype/LumiSVG.lha) | [L](L) | PASS | new | 39 | 2026-12-09 |
| 2026-12-10 | [LumiPNG](http://aminet.net/util/dtype/LumiPNG.lha) | [L](L) | PASS | new | 42 | 2026-12-09 |
| 2026-12-10 | [LumiJPEG](http://aminet.net/util/dtype/LumiJPEG.lha) | [L](L) | PASS | new | 42 | 2026-12-09 |
| 2026-12-10 | [edgesnap.i386-aros](http://aminet.net/util/cdity/edgesnap.i386-aros.lha) | [E](E) | PASS | new | 293 | 2026-12-09 |
| 2026-12-10 | [edgesnap.aarch64-aros](http://aminet.net/util/cdity/edgesnap.aarch64-aros.lha) | [E](E) | PASS | new | 352 | 2026-12-09 |

| | Syntax | Novice | Average | Expert |
| :-- | --: | --: | --: | --: |
| PASS | 4728 | 2987 | 0 | 0 |
| FAIL | 24 | 18 | 0 | 0 |
| Unknown | 104 | 1851 | 4856 | 4856 |

Updated 2026-12-11 01:58, InstallerLG de3896e.
