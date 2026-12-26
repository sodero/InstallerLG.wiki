Notes for the [O](O) table.

### <a name="util-wb-obworkbench-update"></a>OBWorkbench · Update

OBWorkbench/Install Workbench, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-wb-obworkbench-pretend"></a>OBWorkbench · Pretend

OBWorkbench/Install Workbench, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-misc-oc413pro-novice"></a>OC413pro · Novice

ONline_Check413/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc413pro-average"></a>OC413pro · Average

ONline_Check413/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc413pro-expert"></a>OC413pro · Expert

ONline_Check413/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc413pro-explorative"></a>OC413pro · Explorative

ONline_Check413/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc413pro-update"></a>OC413pro · Update

ONline_Check413/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc413pro-pretend"></a>OC413pro · Pretend

ONline_Check413/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-olga_v1-23-update"></a>OLGA_v1-23 · Update

olga/Install-Olga, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-misc-olga_v1-23-pretend"></a>OLGA_v1-23 · Pretend

olga/Install-Olga, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-irc-on-pretend"></a>ON · Pretend

ON/Install_ON, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-os4emu-novice"></a>OS4Emu · Novice

OS4Emu/Install, InstallerLG de3896e. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:S/user-startup (content 1326 -> 1326 bytes). Cause: only the case of the name of the block the script adds to S:User-Startup differs: Commodore's Installer 43.3 writes ;BEGIN OS4EMU, InstallerLG ;BEGIN OS4Emu. The script's (startup) has no name; InstallerLG takes the application name, and 43.3 takes a value one of the statement's options leaves behind (here the (help) text; with other options it stops with an error instead). Commodore finds such a block again without regard to case. Counted as PASS (the user's decision, 2026-12-12).

### <a name="misc-emu-os4emu-average"></a>OS4Emu · Average

OS4Emu/Install, InstallerLG d20775f. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed System:S/user-startup (content 946 -> 946 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="misc-emu-os4emu-expert"></a>OS4Emu · Expert

OS4Emu/Install, InstallerLG 236e30a. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed System:S/user-startup (content 946 -> 946 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="misc-emu-os4emu-explorative"></a>OS4Emu · Explorative

OS4Emu/Install, InstallerLG 91b22c0. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed System:S/user-startup (content 946 -> 946 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="misc-emu-os4emu-update"></a>OS4Emu · Update

OS4Emu/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-os4emu-pretend"></a>OS4Emu · Pretend

OS4Emu/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="oberon-v3-2-syntax"></a>Oberon v3.2 · Syntax

Install-Oberon lines 15-21: one (set) of several names and values, with a stray character after its first name, so the names and values are out of step and a value stands where a name must be; InstallerLG rejects the statement (it reports line 21). Commodore's Installer 44.10 stops at the same statement when run ("SET: Symbol name expected in line 16", the test machine). Neither installer can run the script; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-14).

### <a name="oberon-v3-2-1994-a-l-disk-1-of-4-wb-syntax"></a>Oberon v3.2 1994 A L Disk 1 of 4 WB · Syntax

Install-Oberon lines 15-21: one (set) of several names and values, with a stray character after its first name, so the names and values are out of step and a value stands where a name must be; InstallerLG rejects the statement (it reports line 21). Commodore's Installer 44.10 stops at the same statement when run ("SET: Symbol name expected in line 16", the test machine). Neither installer can run the script; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-14).

### <a name="util-arc-objarc14usr-average"></a>ObjArc14usr · Average

ObjectArchive/Install-ObjectArchive, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-objarc14usr-expert"></a>ObjArc14usr · Expert

ObjectArchive/Install-ObjectArchive, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-objarc14usr-update"></a>ObjArc14usr · Update

ObjectArchive/Install-ObjectArchive, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-arc-objarc14usr-pretend"></a>ObjArc14usr · Pretend

ObjectArchive/Install-ObjectArchive, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-arc-objectarchive-expert"></a>ObjectArchive · Expert

ObjectArchive/Install-ObjectArchive, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-objectarchive-explorative"></a>ObjectArchive · Explorative

ObjectArchive/Install-ObjectArchive, InstallerLG 91b22c0. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-objectarchive-update"></a>ObjectArchive · Update

ObjectArchive/Install-ObjectArchive, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-arc-objectarchive-pretend"></a>ObjectArchive · Pretend

ObjectArchive/Install-ObjectArchive, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-objectview210-update"></a>ObjectView210 · Update

ObjectView/InstallOV, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-objectview210-pretend"></a>ObjectView210 · Pretend

ObjectView/InstallOV, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-data-oboyworms-pretend"></a>OboyWorms · Pretend

OboyWorms/OboyWorms.Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-wb-obtainpens-update"></a>ObtainPens · Update

ObtainPens/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-wb-obtainpens-pretend"></a>ObtainPens · Pretend

ObtainPens/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="octamed-soundstudio-v1-00-novice"></a>OctaMED SoundStudio v1.00 · Novice

Not judged: the run of 2026-12-13 17:1x started A and B from different systems (the rig's test copy of AmigaOS 3.9 was being changed); its FAIL is withdrawn and the row is queued for a rerun.

### <a name="octamed-soundstudio-v1-00-update"></a>OctaMED SoundStudio v1.00 · Update

HD_Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "OctaMED_Soundstudio2:Rexx" in line 158.".

### <a name="octamed-soundstudio-v1-00-pretend"></a>OctaMED SoundStudio v1.00 · Pretend

HD_Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "OctaMED_Soundstudio2:Rexx" in line 158.".

### <a name="octamed-soundstudio-v1-00-1996-rbf-software-disk-1-of-2-novice"></a>OctaMED SoundStudio v1.00 1996 RBF Software Disk 1 of 2 · Novice

HD_Install, Commodore's Installer 44.10 and InstallerLG e467770. Both stop at the same point: after the same 23 changes, each asks for the set's second disk, which this entry does not include, and waits (200 s). The compare finds no difference on disk.

### <a name="comm-misc-octocontrolspeak-update"></a>OctoControlSpeak · Update

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-misc-octocontrolspeak_en-update"></a>OctoControlSpeak_EN · Update

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="dev-misc-offset-update"></a>Offset · Update

Offset/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="dev-misc-offset-pretend"></a>Offset · Pretend

Offset/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="biz-dbase-onform_v20-novice"></a>OnForm_V20 · Novice

OnF_Install, InstallerLG 75ed5d2. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "OnFormV2.0:libs/Amos.library" in line 92.".

### <a name="biz-dbase-onform_v20-expert"></a>OnForm_V20 · Expert

OnF_Install, InstallerLG 236e30a. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "OnFormV2.0:libs/Amos.library" in line 92.". The rig cancelled the request for volume "OnFormV2.0" in both runs.

### <a name="biz-dbase-onform_v20-explorative"></a>OnForm_V20 · Explorative

OnF_Install, InstallerLG 91b22c0. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "OnFormV2.0:libs/Amos.library" in line 92.". The rig cancelled the request for volume "OnFormV2.0" in both runs.

### <a name="biz-dbase-onform_v20-update"></a>OnForm_V20 · Update

OnF_Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "OnFormV2.0:libs/Amos.library" in line 92.". The rig cancelled the request for volume "OnFormV2.0" in both runs.

### <a name="biz-dbase-onform_v20-pretend"></a>OnForm_V20 · Pretend

OnF_Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "OnFormV2.0:libs/Amos.library" in line 92.". The rig cancelled the request for volume "OnFormV2.0" in both runs.

### <a name="util-cdity-ongo-novice"></a>OnGo · Novice

OnGo/Install-OnGo, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-cdity-ongo-expert"></a>OnGo · Expert

OnGo/Install-OnGo, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-cdity-ongo-explorative"></a>OnGo · Explorative

OnGo/Install-OnGo, InstallerLG 145bf72. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-cdity-ongo-update"></a>OnGo · Update

OnGo/Install-OnGo, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-cdity-ongo-pretend"></a>OnGo · Pretend

OnGo/Install-OnGo, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-cli-onefont_v1-1-average"></a>OneFont_v1.1 · Average

OneFont/OneFont.install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-cli-onefont_v1-1-expert"></a>OneFont_v1.1 · Expert

OneFont/OneFont.install, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-misc-oneline-novice"></a>OneLine · Novice

OneLine/Install_OneLine, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine/Fonts/" in line 69.".

### <a name="text-misc-oneline-average"></a>OneLine · Average

OneLine/Install_OneLine, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine/Fonts/" in line 69.".

### <a name="text-misc-oneline-expert"></a>OneLine · Expert

OneLine/Install_OneLine, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine/Fonts/" in line 69.".

### <a name="text-misc-oneline-explorative"></a>OneLine · Explorative

OneLine/Install_OneLine, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine/Fonts/" in line 69.".

### <a name="text-misc-oneline-update"></a>OneLine · Update

OneLine/Install_OneLine, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine/Fonts/" in line 69.".

### <a name="text-misc-oneline-pretend"></a>OneLine · Pretend

OneLine/Install_OneLine, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine/Fonts/" in line 69.".

### <a name="text-misc-oneline_mui-novice"></a>OneLine_MUI · Novice

OneLine14/Install_OneLine, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine14/OneLine" in line 72.".

### <a name="text-misc-oneline_mui-expert"></a>OneLine_MUI · Expert

OneLine14/Install_OneLine, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine14/OneLine" in line 72.".

### <a name="text-misc-oneline_mui-explorative"></a>OneLine_MUI · Explorative

OneLine14/Install_OneLine, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine14/OneLine" in line 72.".

### <a name="text-misc-oneline_mui-update"></a>OneLine_MUI · Update

OneLine14/Install_OneLine, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine14/OneLine" in line 72.".

### <a name="text-misc-oneline_mui-pretend"></a>OneLine_MUI · Pretend

OneLine14/Install_OneLine, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine14/OneLine" in line 72.".

### <a name="biz-dbase-onyxbase-pretend"></a>OnyxBase · Pretend

OnyxBase/OnyxBase-Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-opaque2-4-explorative"></a>Opaque2.4 · Explorative

OpaqueMove/Install/Install-OpaqueMove, InstallerLG 91b22c0. The script copies into Work:Explore New/Sub/Opaque2.4, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't create directory "Work:Explore New/Sub/Opaque2.4" in line 146.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Prefs/Env-Archive/OpaqueMove (dir ----rwed); only in B System:Prefs/Env-Archive/OpaqueMove/OM-Dir (20 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/Opaque2.4 (dir ----rwed); only in B Work:Explore New/Sub/Opaque2.4.info (2811 bytes ----rwed); only in B Work:Explore New/Sub/Opaque2.4/Brushes (dir ----rwed); only in B Work:Explore New/Sub/Opaque2.4/Brushes.info (2657 bytes ----rwed); only in B Work:Explore New/Sub/Opaque2.4/Brushes/Flat (dir ----rwed); only in B Work:Explore New/Sub/Opaque2.4/Brushes/Flat.info (2657 bytes ----rwed); and 115 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-cdity-opaque2-4-pretend"></a>Opaque2.4 · Pretend

OpaqueMove/Install/Install-OpaqueMove, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-www-openurl-7-18-explorative"></a>OpenURL-7.18 · Explorative

OpenURL/Install, InstallerLG 91b22c0. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Prefs/OpenURL.info (11024 bytes ----rwed). Cause: line 203's (foreach) over the package's Prefs drawer gives both the program and OpenURL.info (as on both Installers, a probe of 2026-12-21), and each goes through (copylib) into SYS:Prefs; the icon has no version, and Commodore's Installer 44.10 skips it without a log line or a question, InstallerLG copies it. PASS under the rule of issue #83 (the user, 2026-12-16: "PASS with a note.") and the user's decision on issue #171 ("Copy versionless when destination is missing").

### <a name="comm-www-openurl-7-18-update"></a>OpenURL-7.18 · Update

OpenURL/Install, InstallerLG 4f89436. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Prefs/OpenURL.info (11024 bytes ----rwed). Cause, as at Explorative: line 203's (foreach) over the package's Prefs drawer gives both the program and OpenURL.info, and each goes through (copylib) into SYS:Prefs; the icon has no version, and Commodore's Installer 44.10 skips it without a log line or a question (its base install left none), InstallerLG copies it. PASS under the rule of issue #83 (the user, 2026-12-16: "PASS with a note.") and the user's decision on issue #171 ("Copy versionless when destination is missing").

### <a name="comm-www-openurl-7-18-pretend"></a>OpenURL-7.18 · Pretend

OpenURL/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-dopus-opusftp-novice"></a>OpusFTP · Novice

opusftp/Install_OpusFTP, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-opusftp-average"></a>OpusFTP · Average

opusftp/Install_OpusFTP, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-opusftp-expert"></a>OpusFTP · Expert

opusftp/Install_OpusFTP, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester. Commodore's run is 20261219-233835-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="util-dopus-opusftp-explorative"></a>OpusFTP · Explorative

opusftp/Install_OpusFTP, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-opusftp-update"></a>OpusFTP · Update

opusftp/Install_OpusFTP, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-opusftp-pretend"></a>OpusFTP · Pretend

opusftp/Install_OpusFTP, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-opusmpega-novice"></a>OpusMPEGA · Novice

Both time out at the same point: the script shows the Opus MPEGA picture screen, which waits, and the disks are the same. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="util-dopus-opusmpega-expert"></a>OpusMPEGA · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both open the package's own picture screen and wait there; no change on disk.

### <a name="util-dopus-opusmpega-explorative"></a>OpusMPEGA · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the same full-screen Opus MPEGA picture until the timeout, with the same files on disk.

### <a name="util-dopus-opusmpega_star-novice"></a>OpusMPEGA_Star · Novice

opusmpega.startrek/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.StarTrek" in line 105.".

### <a name="util-dopus-opusmpega_star-average"></a>OpusMPEGA_Star · Average

opusmpega.startrek/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.StarTrek" in line 105.".

### <a name="util-dopus-opusmpega_star-expert"></a>OpusMPEGA_Star · Expert

opusmpega.startrek/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.StarTrek" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_star-explorative"></a>OpusMPEGA_Star · Explorative

opusmpega.startrek/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.StarTrek" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_star-update"></a>OpusMPEGA_Star · Update

opusmpega.startrek/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.StarTrek" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_star-pretend"></a>OpusMPEGA_Star · Pretend

opusmpega.startrek/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.StarTrek" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_comm-novice"></a>OpusMPEGA_comm · Novice

opusmpega.commodore/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.commodore" in line 105.".

### <a name="util-dopus-opusmpega_comm-average"></a>OpusMPEGA_comm · Average

opusmpega.commodore/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.commodore" in line 105.".

### <a name="util-dopus-opusmpega_comm-expert"></a>OpusMPEGA_comm · Expert

opusmpega.commodore/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.commodore" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_comm-explorative"></a>OpusMPEGA_comm · Explorative

opusmpega.commodore/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.commodore" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_comm-update"></a>OpusMPEGA_comm · Update

opusmpega.commodore/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.commodore" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_comm-pretend"></a>OpusMPEGA_comm · Pretend

opusmpega.commodore/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.commodore" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_digi-novice"></a>OpusMPEGA_digi · Novice

opusmpega.digital/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.digital" in line 106.".

### <a name="util-dopus-opusmpega_digi-average"></a>OpusMPEGA_digi · Average

opusmpega.digital/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.digital" in line 106.".

### <a name="util-dopus-opusmpega_digi-expert"></a>OpusMPEGA_digi · Expert

opusmpega.digital/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.digital" in line 106.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_digi-explorative"></a>OpusMPEGA_digi · Explorative

opusmpega.digital/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.digital" in line 106.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_digi-update"></a>OpusMPEGA_digi · Update

opusmpega.digital/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.digital" in line 106.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_digi-pretend"></a>OpusMPEGA_digi · Pretend

opusmpega.digital/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.digital" in line 106.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_ferr-novice"></a>OpusMPEGA_ferr · Novice

opusmpega.ferrari/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.ferrari" in line 131.".

### <a name="util-dopus-opusmpega_ferr-average"></a>OpusMPEGA_ferr · Average

opusmpega.ferrari/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.ferrari" in line 131.".

### <a name="util-dopus-opusmpega_ferr-expert"></a>OpusMPEGA_ferr · Expert

opusmpega.ferrari/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.ferrari" in line 131.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_ferr-explorative"></a>OpusMPEGA_ferr · Explorative

opusmpega.ferrari/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.ferrari" in line 131.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_ferr-update"></a>OpusMPEGA_ferr · Update

opusmpega.ferrari/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.ferrari" in line 131.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_ferr-pretend"></a>OpusMPEGA_ferr · Pretend

opusmpega.ferrari/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.ferrari" in line 131.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_sket-novice"></a>OpusMPEGA_sket · Novice

opusmpega.sketch/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.Sketch" in line 132.".

### <a name="util-dopus-opusmpega_sket-average"></a>OpusMPEGA_sket · Average

opusmpega.sketch/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.Sketch" in line 132.".

### <a name="util-dopus-opusmpega_sket-expert"></a>OpusMPEGA_sket · Expert

opusmpega.sketch/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.Sketch" in line 132.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_sket-explorative"></a>OpusMPEGA_sket · Explorative

opusmpega.sketch/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.Sketch" in line 132.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_sket-update"></a>OpusMPEGA_sket · Update

opusmpega.sketch/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.Sketch" in line 132.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_sket-pretend"></a>OpusMPEGA_sket · Pretend

opusmpega.sketch/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.Sketch" in line 132.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_spor-novice"></a>OpusMPEGA_spor · Novice

opusmpega.sports/Install, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.sports" in line 105.".

### <a name="util-dopus-opusmpega_spor-average"></a>OpusMPEGA_spor · Average

opusmpega.sports/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.sports" in line 105.".

### <a name="util-dopus-opusmpega_spor-expert"></a>OpusMPEGA_spor · Expert

opusmpega.sports/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.sports" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_spor-explorative"></a>OpusMPEGA_spor · Explorative

opusmpega.sports/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.sports" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_spor-update"></a>OpusMPEGA_spor · Update

opusmpega.sports/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.sports" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-opusmpega_spor-pretend"></a>OpusMPEGA_spor · Pretend

opusmpega.sports/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.sports" in line 105.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="disk-optim-ordermaker-update"></a>OrderMaker · Update

OrderMaker/Instalacja_HD, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="disk-optim-ordermaker-pretend"></a>OrderMaker · Pretend

OrderMaker/Instalacja_HD, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-dir-ordering_v1-18-average"></a>Ordering_v1.18 · Average

Ordering/Install_Ordering, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dir-ordering_v1-18-expert"></a>Ordering_v1.18 · Expert

Ordering/Install_Ordering, InstallerLG ceb2c29. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dir-ordering_v1-18-update"></a>Ordering_v1.18 · Update

Ordering/Install_Ordering, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-dir-ordering_v1-18-pretend"></a>Ordering_v1.18 · Pretend

Ordering/Install_Ordering, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="text-edit-origami_1_6_92-average"></a>Origami_1_6_92 · Average

Origami/install_origami, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/dirfold (22024 bytes ----rwed); only in B System:C/GetKeyCode (10620 bytes ----rwed); only in B System:C/keybind (104888 bytes ----rwed); only in B System:C/origami (134644 bytes ----rwed); only in B System:C/origami.info (1562 bytes ----rwed); only in B System:C/orisort (6508 bytes ----rwed); only in B System:C/viewrc (43452 bytes ----rwed); only in B System:S/.modeorirc (173576 bytes ----rwed); only in B System:S/.origamimsg (11726 bytes ----rwed); only in B System:S/.origamirc (96673 bytes ----rwed); and 3 more. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 72.". Cause: line 72 has (confirm average) in the (copyfiles) of bin to C:, where average is a variable the script never sets; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and installs. Counted as PASS: the unset-variable rule (2026-12-08/12/13) (issue #111).

### <a name="text-edit-origami_1_6_92-expert"></a>Origami_1_6_92 · Expert

Origami/install_origami, InstallerLG ceb2c29. Both finish (rc 0). The differences are the ones of the Average cell, the same files the same way, with Commodore's log ending "CONFIRM: Integer or string argument expected in line 72." there too, and that cell is PASS by the user's decision (see its note): only in B System:C/dirfold (22024 bytes ----rwed); only in B System:C/GetKeyCode (10620 bytes ----rwed); only in B System:C/keybind (104888 bytes ----rwed); only in B System:C/origami (134644 bytes ----rwed); only in B System:C/origami.info (1562 bytes ----rwed); only in B System:C/orisort (6508 bytes ----rwed); only in B System:C/viewrc (43452 bytes ----rwed); only in B System:S/.modeorirc (173576 bytes ----rwed); only in B System:S/.origamimsg (11726 bytes ----rwed); only in B System:S/.origamirc (96673 bytes ----rwed); and 3 more. Average's full list was not saved when that cell was written, so a rerun at Average on 7128ffa (2026-12-20) gave it: the same files the same way as here, and Commodore's log ends at the same line. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="text-edit-origami_1_6_92-explorative"></a>Origami_1_6_92 · Explorative

Origami/install_origami, InstallerLG 91b22c0. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 72.": line 72 has (confirm average), and average is a variable the script never sets. Commodore's Installer 44.10 stops there; InstallerLG takes it as empty and installs (only in B System:C/dirfold (22024 bytes ----rwed); only in B System:C/GetKeyCode (10620 bytes ----rwed); only in B System:C/keybind (104888 bytes ----rwed); only in B System:C/origami (134644 bytes ----rwed); only in B System:C/origami.info (1562 bytes ----rwed); only in B System:C/orisort (6508 bytes ----rwed); only in B System:C/viewrc (43452 bytes ----rwed); only in B System:S/.modeorirc (173576 bytes ----rwed); only in B System:S/.origamimsg (11726 bytes ----rwed); only in B System:S/.origamirc (96673 bytes ----rwed); and 2 more). PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="text-edit-origami_1_6_92-update"></a>Origami_1_6_92 · Update

Origami/install_origami, InstallerLG 4f89436. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 72.": line 72 has (confirm average), and average is a variable the script never sets. Commodore's Installer 44.10 stops there; InstallerLG takes it as empty and installs (only in B System:C/dirfold (22024 bytes ----rwed); only in B System:C/GetKeyCode (10620 bytes ----rwed); only in B System:C/keybind (104888 bytes ----rwed); only in B System:C/origami (134644 bytes ----rwed); only in B System:C/origami.info (1562 bytes ----rwed); only in B System:C/orisort (6508 bytes ----rwed); only in B System:C/viewrc (43452 bytes ----rwed); only in B System:Prefs/Env-Archive/ORIGAMIOPTS (2 bytes ----rwed); only in B System:Prefs/Env-Archive/SHELL (37 bytes ----rwed); only in B System:S/.modeorirc (173576 bytes ----rwed); and 4 more). PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="text-edit-origami_1_6_92-pretend"></a>Origami_1_6_92 · Pretend

Origami/install_origami, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 72.".

### <a name="game-data-obvious-update"></a>obvious · Update

install obvious, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-data-obvious-pretend"></a>obvious · Pretend

install obvious, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-misc-oc41pro-novice"></a>oc41pro · Novice

ONline_Check41/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc41pro-average"></a>oc41pro · Average

ONline_Check41/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc41pro-expert"></a>oc41pro · Expert

ONline_Check41/Install, InstallerLG ceb2c29. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc41pro-explorative"></a>oc41pro · Explorative

ONline_Check41/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc41pro-update"></a>oc41pro · Update

ONline_Check41/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="comm-misc-oc41pro-pretend"></a>oc41pro · Pretend

ONline_Check41/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="driver-print-okiml6300-update"></a>okiml6300 · Update

OkiML6300/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="driver-print-okiml6300-pretend"></a>okiml6300 · Pretend

OkiML6300/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-rexx-ole1v10a-update"></a>ole1v10a · Update

OLE_System/Install_OLE, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-rexx-ole1v10a-pretend"></a>ole1v10a · Pretend

OLE_System/Install_OLE, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-patch-onescaprtg-novice"></a>onEscapRTG · Novice

onEscapeeRTGpatch/Install_OnEscapee_Rtg, InstallerLG 43e727d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Start" in line 62.".

### <a name="game-patch-onescaprtg-average"></a>onEscapRTG · Average

onEscapeeRTGpatch/Install_OnEscapee_Rtg, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Start" in line 62.".

### <a name="game-patch-onescaprtg-expert"></a>onEscapRTG · Expert

onEscapeeRTGpatch/Install_OnEscapee_Rtg, InstallerLG 7128ffa. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Start" in line 62.". The rig cancelled the request for volume "Games_Collection" in both runs.

### <a name="game-patch-onescaprtg-update"></a>onEscapRTG · Update

onEscapeeRTGpatch/Install_OnEscapee_Rtg, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Start" in line 62.". The rig cancelled the request for volume "Games_Collection" in both runs.

### <a name="game-patch-onescaprtg-pretend"></a>onEscapRTG · Pretend

onEscapeeRTGpatch/Install_OnEscapee_Rtg, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="driver-net-openpci-rtl8029-novice"></a>openpci-rtl8029 · Novice

openpci-rtl8029/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="driver-net-openpci-rtl8029-average"></a>openpci-rtl8029 · Average

openpci-rtl8029/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="driver-net-openpci-rtl8029-expert"></a>openpci-rtl8029 · Expert

openpci-rtl8029/Install, InstallerLG 7128ffa. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="driver-net-openpci-rtl8029-explorative"></a>openpci-rtl8029 · Explorative

openpci-rtl8029/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="driver-net-openpci-rtl8029-update"></a>openpci-rtl8029 · Update

openpci-rtl8029/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="driver-net-openpci-rtl8029-pretend"></a>openpci-rtl8029 · Pretend

openpci-rtl8029/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="driver-other-openpci68k-expert"></a>openpci68k · Expert

Install, InstallerLG ceb2c29. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="driver-other-openpci68k-explorative"></a>openpci68k · Explorative

Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="driver-other-openpci68k-pretend"></a>openpci68k · Pretend

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-boot-ops-boot-update"></a>ops-boot · Update

boops!_v1.0/BOops!_Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-boot-ops-boot-pretend"></a>ops-boot · Pretend

boops!_v1.0/BOops!_Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-patch-opstealthhd-novice"></a>opstealthhd · Novice

OperationStealthHD/Install_Stealth, InstallerLG 7c4dce4. Both Installers stop at the same point: the request "Please insert Opération Stealth disk 1 in any drive", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-134751-pkg-commodore and 20261210-134934-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="game-patch-opstealthhd-average"></a>opstealthhd · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask for the Operation Stealth disk 1, which isn't there, with nothing written; 44.10 asks again after each Proceed, InstallerLG waits at its Retry/Skip/Abort request.

### <a name="game-patch-opstealthhd-explorative"></a>opstealthhd · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask for Opération Stealth disk 1, which the rig doesn't have, with the same files on disk.

### <a name="mus-play-orexx-update"></a>orexx · Update

O-REXX/RexxReqTools/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="mus-play-orexx-pretend"></a>orexx · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="biz-misc-org11-novice"></a>org11 · Novice

Org1.1Update/Install-Organizer1.1, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-misc-org11-average"></a>org11 · Average

Org1.1Update/Install-Organizer1.1, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-misc-org11-expert"></a>org11 · Expert

Org1.1Update/Install-Organizer1.1, InstallerLG 7128ffa. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-misc-org11-explorative"></a>org11 · Explorative

Org1.1Update/Install-Organizer1.1, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-misc-org11-update"></a>org11 · Update

Org1.1Update/Install-Organizer1.1, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-misc-org11-pretend"></a>org11 · Pretend

Org1.1Update/Install-Organizer1.1, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-misc-organize-novice"></a>organize · Novice

InstallerLG leaves System:Devs/Printers/Generic as it was; Commodore's Installer replaces it with the package's Generic driver (1096 bytes). The script runs `List ... LFORMAT %s >ENV:wwDriver`, reads it back with (getenv) and cuts the last character, the newline, with (substr Driver 0 (- (strlen Driver) 1)). InstallerLG's (getenv) calls GetVar() without GVF_BINARY_VAR, which stops at the linefeed, so the name is cut to "Generi" and the (copyfiles) pattern matches nothing. Two runs of Commodore's Installer give the same results, so this is not run-to-run noise.

### <a name="biz-misc-organize-update"></a>organize · Update

OrganiserInstall/Install Organiser, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="biz-misc-organize-pretend"></a>organize · Pretend

OrganiserInstall/Install Organiser, InstallerLG 4f89436. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "OrganiserInstall" in both runs. The script aborts: the rig pressed the one button of InstallerLG's abort requester.
