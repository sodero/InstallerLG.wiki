Notes for the [A](A) table.

### <a name="a-max-ii-v2-53-novice"></a>A-Max II v2.53 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:.info (content 568 -> 564 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="a-max-ii-v2-56-novice"></a>A-Max II v2.56 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:.info (content 568 -> 564 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="a-max-iv-v4-0-novice"></a>A-Max IV v4.0 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:.info (content 568 -> 564 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="a-max-iv-v4-0-1993-readysoft-wb-emulator-novice"></a>A-Max IV v4.0 1993 ReadySoft WB emulator · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:.info (content 568 -> 564 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="a4091-scsi-controller-install-disk-novice"></a>A4091 SCSI Controller Install Disk · Novice

A4091Setup/A4091Setup, InstallerLG e0927c1. Both end alike with nothing installed.

### <a name="a4091-scsi-controller-install-disk-commodore-1993-novice"></a>A4091 SCSI Controller Install Disk Commodore 1993 · Novice

A4091Setup/A4091Setup, InstallerLG e0927c1. Both end alike with nothing installed.

### <a name="game-patch-ab3dtrainer-novice"></a>AB3DTrainer · Novice

AB3DTrainer/AB3DTrainer/Install_AB3DTrainer, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-net-acs_hlplugin-novice"></a>ACS_HLPlugin · Novice

ACS_HLPlugin/Install, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="comm-mail-admail-novice"></a>ADMail · Novice

Install_ADMail, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "ADMail.config" in line 353.".

### <a name="gfx-misc-adprorunner1_8-novice"></a>ADProRunner1_8 · Novice

ADProRunner/Install ADProRunner, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "ADProRunner" in line 31.".

### <a name="ae-powerpc-effects-for-arteffect-v2-x-novice"></a>AE PowerPC-Effects for ArtEffect v2.x · Novice

Install2-Script, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "CaricaturePPC.pss" in line 9.".

### <a name="gfx-arteff-ae2_patch3-novice"></a>AE2_Patch3 · Novice

AE2_Patch3/AE251_AddOns/ArtEffect Install-Script, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="dev-basic-aep-syntax"></a>AEP · Syntax

InstallAEP line 197: unterminated string in (tackon). The parser of the Commodore Installer 43.3 rejects the script too, so neither installer can run it; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-12).

### <a name="dev-basic-aep-novice"></a>AEP · Novice

AEP/InstallAEP, InstallerLG de3896e. Commodore's Installer 43.3 finishes (rc 0); InstallerLG ends with Amiga rc 10. Both refuse the script: the parser of Commodore's Installer 43.3 rejects it too (see the Syntax note), so neither installs anything; only the return codes differ. N/A: no installer script of the package can run (the user's decision, 2026-12-12).

### <a name="comm-net-aexplorer_update-novice"></a>AExplorer_Update · Novice

Install, InstallerLG 570290d. Both end alike with nothing installed.

### <a name="game-wb-af-artkanoidskin-novice"></a>AF-ArTKanoidSkin · Novice

AmigaFighterSkin/Installer, InstallerLG d4ad6bc. The script copies into Work:gfx/AmigaFighter, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't create directory "Work:gfx/AmigaFighter" in line 32.", installing nothing there; InstallerLG creates the drawer and installs (only in B Work:gfx (dir ----rwed); only in B Work:gfx/AmigaFighter (dir ----rwed); only in B Work:gfx/AmigaFighter/_highscore (8 bytes ----rwed); only in B Work:gfx/AmigaFighter/_message (8 bytes ----rwed); only in B Work:gfx/AmigaFighter/_status (8 bytes ----rwed); only in B Work:gfx/AmigaFighter/background (58222 bytes ----rwed); only in B Work:gfx/AmigaFighter/ball (996 bytes ----rwed); only in B Work:gfx/AmigaFighter/base (1400 bytes ----rwed); only in B Work:gfx/AmigaFighter/base_big (1604 bytes ----rwed); only in B Work:gfx/AmigaFighter/base_gun (1312 bytes ----rwed); only in B Work:gfx/AmigaFighter/hardbrick (1304 bytes ----rwed); only in B Work:gfx/AmigaFighter/shot (1076 bytes ----rwed); only in B Work:gfx/AmigaFighter/skin (70118 bytes ----rwed); only in B Work:gfx/AmigaFighter/softbrick1 (1330 bytes ----rwed); only in B Work:gfx/AmigaFighter/softbrick2 (1282 bytes ----rwed); only in B Work:gfx/AmigaFighter/softbrick3 (1258 bytes ----rwed); only in B Work:gfx/AmigaFighter/softbrick4 (1236 bytes ----rwed); only in B Work:gfx/AmigaFighter/softbrick5 (1252 bytes ----rwed); only in B Work:gfx/AmigaFighter/softbrick6 (1258 bytes ----rwed); only in B Work:gfx/AmigaFighter/softbrick7 (1304 bytes ----rwed); only in B Work:gfx/AmigaFighter/softbrick8 (1190 bytes ----rwed); only in B Work:sfx (dir ----rwed); only in B Work:sfx/AmigaFighter (dir ----rwed); only in B Work:sfx/AmigaFighter/border (4120 bytes ----rwed); only in B Work:sfx/AmigaFighter/brick (3525 bytes ----rwed); only in B Work:sfx/AmigaFighter/getitem (3909 bytes ----rwed); only in B Work:sfx/AmigaFighter/hardbrick (3412 bytes ----rwed); only in B Work:sfx/AmigaFighter/lost (2735 bytes ----rwed); only in B Work:sfx/AmigaFighter/shot (4565 bytes ----rwed); only in B Work:sfx/AmigaFighter/slowdown (1818 bytes ----rwed); only in B Work:sfx/AmigaFighter/split (13697 bytes ----rwed); only in B Work:sfx/AmigaFighter/station (858 bytes ----rwed); only in B Work:sfx/AmigaFighter/transform (13673 bytes ----rwed); only in B Work:sfx/AmigaFighter/xtra (82362 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="afs-ami-filesafe-pro-v2-1-rev-14-03-novice"></a>AFS - Ami-FileSafe Pro v2.1 Rev 14.03 · Novice

Tools/MFS/MFS-install, InstallerLG de3896e. Both end alike and leave the same results.

### <a name="afs-ami-filesafe-pro-v2-2-rev-15-7-1995-08-16-fourth-level-developments-novice"></a>AFS - Ami-FileSafe Pro v2.2 Rev 15.7 (1995-08-16)(Fourth Level Developments) · Novice

Tools/MFS/MFS-install, InstallerLG de3896e. Both end alike and leave the same results.

### <a name="afs-ami-filesafe-pro-v2-2-rev-15-7-1995-08-18-fourth-level-developments-de-novice"></a>AFS - Ami-FileSafe Pro v2.2 Rev 15.7 (1995-08-18)(Fourth Level Developments)(DE) · Novice

Tools/MFS/MFS-install, InstallerLG de3896e. Both end alike and leave the same results.

### <a name="afs-ami-filesafe-pro-v2-2-rev-15-9-novice"></a>AFS - Ami-FileSafe Pro v2.2 Rev 15.9 · Novice

Tools/MFS/MFS-install, InstallerLG de3896e. Both end alike and leave the same results.

### <a name="afs-ami-filesafe-user-v2-2-rev-15-7-novice"></a>AFS - Ami-FileSafe User v2.2 Rev 15.7 · Novice

Tools/MFS/MFS-install, InstallerLG de3896e. Both end alike and leave the same results.

### <a name="afs-ami-filesafe-user-v2-2-rev-15-9-novice"></a>AFS - Ami-FileSafe User v2.2 Rev 15.9 · Novice

Tools/MFS/MFS-install, InstallerLG de3896e. Both end alike and leave the same results.

### <a name="comm-misc-ahp_2-2-novice"></a>AHP_2.2 · Novice

ahp_2.2/ahp/Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYLIB: Can't open file "AHP_v2.1:Libs/reqtools.library" in line 92.".

### <a name="util-cdity-ahelp_polski-novice"></a>AHelp_Polski · Novice

Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "WBStartup/AHelp" in line 120.".

### <a name="misc-amag-am9211_2-novice"></a>AM9211_2 · Novice

MakeCat/Install/install.script, InstallerLG 7c4dce4. Both Installers stop at the same point: the script's disk request ("Please insert correct disk to continue!"), a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-025451-pkg-commodore and 20261210-025633-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="misc-amag-am9402_1-novice"></a>AM9402_1 · Novice

rsys/rsys13.install, InstallerLG 7c4dce4. Commodore's Installer ran the script with line 11: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "T:@@@/RSys.info" in line 206.".

### <a name="misc-amag-am9403_4-novice"></a>AM9403_4 · Novice

Both stop at the same point with nothing installed. The script asks with (askdisk) for the disk "ARTIKELFinder", which the rig does not have. Commodore's Installer 43.3 asks again after every Proceed ("Please insert correct disk to continue!"); InstallerLG's request offers Retry, Skip and Abort, which the rig does not press. Both wait there until the run times out (100 s).

This package has several install scripts and none is the main one: each of its 2 scripts runs on its own (the user, 2026-12-12): artikelfinder/install-afinder, installer/installer1.24/install-test. The cell is PASS only when every one is PASS.

Part 1 of 2, artikelfinder/install-afinder: Unknown. Not judged: Commodore's Installer: TIMEOUT pkg-commodore after 100s: Rig:run did not finish.

Part 2 of 2, installer/installer1.24/install-test: FAIL. installer/installer1.24/install-test, InstallerLG 45635d4. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed RAM:T/fred/data (content 486 -> 486 bytes). Commodore's log ends with "Script aborted in line 0.". Not counted, known differences (the user, 2026-12-08): RAM:T/fred.info (content 568 -> 564 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="misc-amag-am9503_2-novice"></a>AM9503_2 · Novice

CyberGraphics/Cybershare/CyberGfx_Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "drivers/adpro/CyBERgraphics" in line 777.".

### <a name="misc-amag-am9505_3-novice"></a>AM9505_3 · Novice

Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Amiga-Magazin-PD:Liesmich" in line 32.".

### <a name="misc-amag-am9506_4a-novice"></a>AM9506_4a · Novice

HD-Installation, InstallerLG 570290d. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "AUTO1:s/Oldtimer.info" in line 27.".

### <a name="misc-amag-am9506_4b-novice"></a>AM9506_4b · Novice

HD-Installation, InstallerLG 570290d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Oldtimer1:Oldtimer.inf" in line 21.".

### <a name="misc-amag-am9509_6a-novice"></a>AM9509_6a · Novice

HotHelp 3, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HotHelpInstall2_1:Tools/LhA" in line 315.".

### <a name="misc-amag-am9512_4b-novice"></a>AM9512_4b · Novice

This package has several install scripts and none is the main one: each of its 2 scripts runs on its own (the user, 2026-12-12): LJ4Boost/LJ4Boost-Install, V42Printer/V42PrinterInstall. The cell is PASS only when every one is PASS.

Part 1 of 2, LJ4Boost/LJ4Boost-Install: PASS. Both end alike and leave the same results.

Part 2 of 2, V42Printer/V42PrinterInstall: PASS. Both end alike and leave the same results.

### <a name="amospro-aga-extension-v1-00-build-312-novice"></a>AMOSPro AGA Extension v1.00 build 312 · Novice

Install_AGA, InstallerLG e0927c1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="anim-workshop-v1-00-novice"></a>ANIM Workshop v1.00 · Novice

InstallAW, InstallerLG de3896e. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:Libs/.info (564 bytes ----rw-d); only in A System:Libs/req.library (17996 bytes ----rwed); only in A Work:AWorks (dir ----rwed); only in A Work:AWorks.info (564 bytes ----rw-d); only in A Work:AWorks/AWorks (261624 bytes ----rwed); only in A Work:AWorks/AWorks.Data (2024 bytes ----rwed); only in A Work:AWorks/AWorks.info (1082 bytes ----rw-d); only in A Work:AWorks/AWorks.Options (983 bytes ----rwed); only in A Work:AWorks/Data (dir ----rwed); only in A Work:AWorks/Data.info (564 bytes ----rw-d); only in A Work:AWorks/Data/blues (1850 bytes ----rwed); only in A Work:AWorks/Data/greens (1850 bytes ----rwed); only in A Work:AWorks/Data/greys (1850 bytes ----rwed); only in A Work:AWorks/Data/reds (1850 bytes ----rwed); only in A Work:AWorks/REXX (dir ----rwed); only in A Work:AWorks/REXX.info (564 bytes ----rw-d); only in A Work:AWorks/REXX/320x400.HAM (867 bytes ----rwed); only in A Work:AWorks/REXX/anim (179 bytes ----rwed); only in A Work:AWorks/REXX/convert (257 bytes ----rwed); only in A Work:AWorks/REXX/readme (730 bytes ----rwed); only in A Work:AWorks/REXX/scale (1071 bytes ----rwed); only in A Work:AWorks/REXX/unlockpal (76 bytes ----rwed); only in A assign AWTemp: Ram Disk:.

### <a name="anim-workshop-v1-03-novice"></a>ANIM Workshop v1.03 · Novice

InstallAW, InstallerLG de3896e. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:Libs/.info (564 bytes ----rw-d); only in A System:Libs/req.library (17996 bytes ----rwed); only in A Work:AWorks (dir ----rwed); only in A Work:AWorks.info (564 bytes ----rw-d); only in A Work:AWorks/AWorks (263936 bytes ----rwed); only in A Work:AWorks/AWorks.Data (2024 bytes ----rwed); only in A Work:AWorks/AWorks.info (1082 bytes ----rw-d); only in A Work:AWorks/AWorks.Options (2264 bytes ----rwed); only in A Work:AWorks/Data (dir ----rwed); only in A Work:AWorks/Data.info (564 bytes ----rw-d); only in A Work:AWorks/Data/blues (1850 bytes ----rwed); only in A Work:AWorks/Data/greens (1850 bytes ----rwed); only in A Work:AWorks/Data/greys (1850 bytes ----rwed); only in A Work:AWorks/Data/reds (1850 bytes ----rwed); only in A Work:AWorks/REXX (dir ----rwed); only in A Work:AWorks/REXX.info (564 bytes ----rw-d); only in A Work:AWorks/REXX/320x400.HAM (867 bytes ----rwed); only in A Work:AWorks/REXX/anim (179 bytes ----rwed); only in A Work:AWorks/REXX/convert (257 bytes ----rwed); only in A Work:AWorks/REXX/readme (730 bytes ----rwed); only in A Work:AWorks/REXX/scale (1071 bytes ----rwed); only in A Work:AWorks/REXX/unlockpal (76 bytes ----rwed); only in A assign AWTemp: Ram Disk:.

### <a name="text-edit-ansi-draw_v097-novice"></a>ANSI-Draw_v097 · Novice

ANSI-Draw/HD-Install, InstallerLG 570290d. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="aplayer-accessibleplayer-v2-10-novice"></a>APlayer - AccessiblePlayer v2.10 · Novice

APlayer/HDInstall, InstallerLG e0927c1. Both end alike with nothing installed.

### <a name="util-arc-archandler2_0c-novice"></a>ARCHandler2_0c · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Tools/ARCHandler.info (content 1360 -> 1360 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="text-show-aread-novice"></a>ARead · Novice

aread/Install, InstallerLG e90b872. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "ARead.guide" in line 31.".

### <a name="game-data-as3images-novice"></a>AS3Images · Novice

Images/Install, InstallerLG d4ad6bc. The script copies into Work:Images, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "eastman.xpm" in line 20.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Images (dir ----rwed); only in B Work:Images/JSoko16 (dir ----rwed); only in B Work:Images/JSoko16/eastman.xpm (534 bytes ----rwed); only in B Work:Images/JSoko16/floor.xpm (462 bytes ----rwed); only in B Work:Images/JSoko16/goal.xpm (567 bytes ----rwed); only in B Work:Images/JSoko16/man.xpm (534 bytes ----rwed); only in B Work:Images/JSoko16/northman.xpm (533 bytes ----rwed); only in B Work:Images/JSoko16/object.xpm (553 bytes ----rwed); only in B Work:Images/JSoko16/southman.xpm (534 bytes ----rwed); only in B Work:Images/JSoko16/treasure.xpm (629 bytes ----rwed); only in B Work:Images/JSoko16/wall.xpm (537 bytes ----rwed); only in B Work:Images/JSoko16/westman.xpm (534 bytes ----rwed); only in B Work:Images/JSoko2 (dir ----rwed); only in B Work:Images/JSoko2/eastman.xpm (489 bytes ----rwed); only in B Work:Images/JSoko2/floor.xpm (462 bytes ----rwed); only in B Work:Images/JSoko2/goal.xpm (477 bytes ----rwed); only in B Work:Images/JSoko2/man.xpm (489 bytes ----rwed); only in B Work:Images/JSoko2/northman.xpm (488 bytes ----rwed); only in B Work:Images/JSoko2/object.xpm (477 bytes ----rwed); only in B Work:Images/JSoko2/southman.xpm (489 bytes ----rwed); only in B Work:Images/JSoko2/treasure.xpm (477 bytes ----rwed); only in B Work:Images/JSoko2/wall.xpm (477 bytes ----rwed); only in B Work:Images/JSoko2/westman.xpm (489 bytes ----rwed); only in B Work:Images/XLarge (dir ----rwed); only in B Work:Images/XLarge/centerwall.xpm (3776 bytes ----rwed); only in B Work:Images/XLarge/east_twall.xpm (3775 bytes ----rwed); only in B Work:Images/XLarge/eastwall.xpm (3664 bytes ----rwed); only in B Work:Images/XLarge/floor.xpm (3503 bytes ----rwed); only in B Work:Images/XLarge/goal.xpm (3807 bytes ----rwed); only in B Work:Images/XLarge/horizwall.xpm (3598 bytes ----rwed); only in B Work:Images/XLarge/llcornerwall.xpm (3745 bytes ----rwed); only in B Work:Images/XLarge/lrcornerwall.xpm (3728 bytes ----rwed); only in B Work:Images/XLarge/man.xpm (4173 bytes ----rwed); only in B Work:Images/XLarge/north_twall.xpm (3696 bytes ----rwed); only in B Work:Images/XLarge/northwall.xpm (3871 bytes ----rwed); only in B Work:Images/XLarge/object.xpm (4176 bytes ----rwed); only in B Work:Images/XLarge/south_twall.xpm (3775 bytes ----rwed); only in B Work:Images/XLarge/southwall.xpm (3760 bytes ----rwed); only in B Work:Images/XLarge/treasure.xpm (4639 bytes ----rwed); only in B Work:Images/XLarge/ulcornerwall.xpm (3760 bytes ----rwed); only in B Work:Images/XLarge/urcornerwall.xpm (3711 bytes ----rwed); only in B Work:Images/XLarge/vertiwall.xpm (4270 bytes ----rwed); only in B Work:Images/XLarge/wall.xpm (3808 bytes ----rwed); only in B Work:Images/XLarge/west_twall.xpm (3744 bytes ----rwed); only in B Work:Images/XLarge/westwall.xpm (3872 bytes ----rwed); only in B Work:Images/XMedium (dir ----rwed); only in B Work:Images/XMedium/centerwall.xpm (3383 bytes ----rwed); only in B Work:Images/XMedium/east_twall.xpm (3271 bytes ----rwed); only in B Work:Images/XMedium/eastwall.xpm (3255 bytes ----rwed); only in B Work:Images/XMedium/floor.xpm (2870 bytes ----rwed); only in B Work:Images/XMedium/goal.xpm (3255 bytes ----rwed); only in B Work:Images/XMedium/horizwall.xpm (3015 bytes ----rwed); only in B Work:Images/XMedium/llcornerwall.xpm (3399 bytes ----rwed); only in B Work:Images/XMedium/lrcornerwall.xpm (3191 bytes ----rwed); only in B Work:Images/XMedium/man.xpm (3444 bytes ----rwed); only in B Work:Images/XMedium/north_twall.xpm (3335 bytes ----rwed); only in B Work:Images/XMedium/northwall.xpm (3367 bytes ----rwed); only in B Work:Images/XMedium/object.xpm (3623 bytes ----rwed); only in B Work:Images/XMedium/south_twall.xpm (3335 bytes ----rwed); only in B Work:Images/XMedium/southwall.xpm (3287 bytes ----rwed); only in B Work:Images/XMedium/treasure.xpm (4103 bytes ----rwed); only in B Work:Images/XMedium/ulcornerwall.xpm (3319 bytes ----rwed); only in B Work:Images/XMedium/urcornerwall.xpm (3383 bytes ----rwed); only in B Work:Images/XMedium/vertiwall.xpm (3047 bytes ----rwed); only in B Work:Images/XMedium/wall.xpm (3511 bytes ----rwed); only in B Work:Images/XMedium/west_twall.xpm (3303 bytes ----rwed); only in B Work:Images/XMedium/westwall.xpm (3367 bytes ----rwed); only in B Work:Images/XMono (dir ----rwed); only in B Work:Images/XMono/centerwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/east_twall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/eastwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/floor.xpm (1161 bytes ----rwed); only in B Work:Images/XMono/goal.xpm (1177 bytes ----rwed); only in B Work:Images/XMono/horizwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/llcornerwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/lrcornerwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/man.xpm (1188 bytes ----rwed); only in B Work:Images/XMono/north_twall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/northwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/object.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/south_twall.xpm (1175 bytes ----rwed); only in B Work:Images/XMono/southwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/treasure.xpm (1175 bytes ----rwed); only in B Work:Images/XMono/ulcornerwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/urcornerwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/vertiwall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/wall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/west_twall.xpm (1176 bytes ----rwed); only in B Work:Images/XMono/westwall.xpm (1176 bytes ----rwed); only in B Work:Images/XSmall (dir ----rwed); only in B Work:Images/XSmall/centerwall.xpm (1200 bytes ----rwed); only in B Work:Images/XSmall/east_twall.xpm (1151 bytes ----rwed); only in B Work:Images/XSmall/eastwall.xpm (1135 bytes ----rwed); only in B Work:Images/XSmall/floor.xpm (1023 bytes ----rwed); only in B Work:Images/XSmall/goal.xpm (1248 bytes ----rwed); only in B Work:Images/XSmall/horizwall.xpm (1087 bytes ----rwed); only in B Work:Images/XSmall/llcornerwall.xpm (1168 bytes ----rwed); only in B Work:Images/XSmall/lrcornerwall.xpm (1119 bytes ----rwed); only in B Work:Images/XSmall/man.xpm (1533 bytes ----rwed); only in B Work:Images/XSmall/north_twall.xpm (1119 bytes ----rwed); only in B Work:Images/XSmall/northwall.xpm (1248 bytes ----rwed); only in B Work:Images/XSmall/object.xpm (1648 bytes ----rwed); only in B Work:Images/XSmall/south_twall.xpm (1168 bytes ----rwed); only in B Work:Images/XSmall/southwall.xpm (1151 bytes ----rwed); only in B Work:Images/XSmall/treasure.xpm (1952 bytes ----rwed); only in B Work:Images/XSmall/ulcornerwall.xpm (1168 bytes ----rwed); only in B Work:Images/XSmall/urcornerwall.xpm (1119 bytes ----rwed); only in B Work:Images/XSmall/vertiwall.xpm (1263 bytes ----rwed); only in B Work:Images/XSmall/wall.xpm (1232 bytes ----rwed); only in B Work:Images/XSmall/west_twall.xpm (1168 bytes ----rwed); only in B Work:Images/XSmall/westwall.xpm (1232 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="game-data-as3levels-novice"></a>AS3Levels · Novice

Levels/Install, InstallerLG 0812e2e. The script copies into Work:Levels, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "screen.1" in line 20.", installing nothing there; InstallerLG creates the drawer and installs (only in B Work:Levels (dir ----rwed); only in B Work:Levels/KidsLevels (dir ----rwed); only in B Work:Levels/KidsLevels/screen.1 (66 bytes ----rwed); only in B Work:Levels/KidsLevels/screen.10 (108 bytes ----rwed); only in B Work:Levels/KidsLevels/screen.2 (134 bytes ----rwed); only in B Work:Levels/KidsLevels/screen.3 (134 bytes ----rwed); only in B Work:Levels/KidsLevels/screen.4 (193 bytes ----rwed); only in B Work:Levels/KidsLevels/screen.5 (226 bytes ----rwed); only in B Work:Levels/KidsLevels/screen.6 (147 bytes ----rwed); only in B Work:Levels/KidsLevels/screen.7 (104 bytes ----rwed); only in B Work:Levels/KidsLevels/screen.8 (69 bytes ----rwed); only in B Work:Levels/KidsLevels/screen.9 (98 bytes ----rwed); only in B Work:Levels/MoreLevels (dir ----rwed); only in B Work:Levels/MoreLevels/screen.1 (142 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.10 (175 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.11 (173 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.12 (173 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.13 (305 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.14 (285 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.15 (189 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.16 (198 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.17 (192 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.18 (187 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.19 (159 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.2 (272 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.20 (245 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.21 (209 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.22 (240 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.23 (256 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.24 (224 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.25 (270 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.26 (371 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.27 (237 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.28 (205 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.29 (236 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.3 (256 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.30 (321 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.31 (182 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.4 (207 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.5 (211 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.6 (208 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.7 (204 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.8 (175 bytes ----rwed); only in B Work:Levels/MoreLevels/screen.9 (149 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="asm-one-v1-15-1993-03-11-the-flame-arrows-novice"></a>ASM-One v1.15 (1993-03-11)(The Flame Arrows) · Novice

Install ASM-One V1.15, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="asm-one-v1-15-1993-03-13-the-flame-arrows-novice"></a>ASM-One v1.15 (1993-03-13)(The Flame Arrows) · Novice

Install ASM-One V1.15, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="asm-one-v1-20-novice"></a>ASM-One v1.20 · Novice

Install ASM-One V1.20, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="asm-one-v1-25-novice"></a>ASM-One v1.25 · Novice

Install ASM-One V1.25, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="asm-one-v1-29-novice"></a>ASM-One v1.29 · Novice

Install ASM-One V1.29, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="text-misc-aspellgui-novice"></a>ASpellGUI · Novice

ASpellGUI/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "Data:Docs/" in line 16.".

### <a name="text-misc-aspell-syntax"></a>ASpell · Syntax

Register line 30: the German texts break off in the middle of a string, (set country-text "Welche, so the quotes pair up wrongly from there on and the file ends two ')' short; the Commodore Installer stops at the end of the file too ("Unexpected end of file"). Line 7, two strings after the name in (set intro-text ...), is only an error when executed. Neither installer can run the script; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-12).

### <a name="text-misc-aspell-novice"></a>ASpell · Novice

(set a "a" "b" "c")

### <a name="misc-misc-asuperlottoppc-novice"></a>ASuperLottoPPC · Novice

AmiSuperLotto/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "AmiSuperLotto" in line 91.".

### <a name="comm-tcp-atc_install-novice"></a>ATC_Install · Novice

Install, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="comm-www-aweb_apl34_full_020-novice"></a>AWeb_APL34_full_020 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/courier.font (content 1824 -> 1824 bytes; known: the same font sizes in another order); changed System:Fonts/times.font (content 1824 -> 1824 bytes; known: the same font sizes in another order).

### <a name="comm-www-aweb_apl34_full_040-novice"></a>AWeb_APL34_full_040 · Novice

AWeb_APL_040/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-aweb_apl34_full_060-novice"></a>AWeb_APL34_full_060 · Novice

AWeb_APL_060/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="accessx-v2-0-novice"></a>AccessX v2.0 · Novice

AccessX-Installation, InstallerLG de3896e. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:C/OTI (2860 bytes ----rwed); only in B System:Devs/DOSDrivers/CD1 (144 bytes ----rwed); only in B System:Devs/DOSDrivers/CD1.info (481 bytes ----rwed); only in B System:L/cdrom-Handler (21600 bytes ----rwed); changed System:S/startup-sequence (name case System:S/Startup-Sequence -> System:S/startup-sequence; content 1274 -> 417 bytes); only in B System:S/Startup-Sequence.AccessX (1274 bytes -s--rw-d). Commodore's log ends with "CHOICES: Incompatible type in line 136.".

### <a name="alpha-accounts-v1-1-novice"></a>Alpha Accounts v1.1 · Novice

Install Accounts, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B pkg:Alpha Accounts (dir ----rwed); only in B pkg:Alpha Accounts.info (564 bytes ----rw-d); only in B pkg:Alpha Accounts/Accounts (41508 bytes ----rwed); only in B pkg:Alpha Accounts/Accounts.info (450 bytes ----rw-d); only in B pkg:Alpha Accounts/Budget_Data (dir ----rwed); only in B pkg:Alpha Accounts/Budget_Data/Demo-Budget (9479 bytes ----rwed). Commodore's log ends with "SET: Can't change type of an '@' symbol in line 28.".

### <a name="alpha-sound-v1-1-novice"></a>Alpha Sound v1.1 · Novice

Install AlphaSound, InstallerLG e0927c1. Both end alike with nothing installed. Commodore's log ends with "SET: Can't change type of an '@' symbol in line 29.".

### <a name="ami-back-tools-v1-05-novice"></a>Ami-Back Tools v1.05 · Novice

Install ABTools, InstallerLG de3896e. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:C/Assign (content 6272 -> 6272 bytes); changed System:C/Copy (content 8632 -> 8632 bytes); only in B RAM:Clipboards (dir ----rwed); only in B RAM:Disk.info (728 bytes ----rw-d); only in B RAM:T (dir ----rwed).

### <a name="ami-back-v2-0f-1-novice"></a>Ami-Back v2.0f.1 · Novice

Install Ami-Back, InstallerLG de3896e. Commodore's Installer ran the script with line 107: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="amiatlas-pro-germany-special-novice"></a>AmiAtlas Pro - Germany Special · Novice

HDInstall, InstallerLG de3896e. Commodore's Installer ran the script with line 14: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="amiatlas-pro-switzerland-novice"></a>AmiAtlas Pro - Switzerland · Novice

HDInstall, InstallerLG de3896e. Commodore's Installer ran the script with line 14: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="amiatlas-pro-v2-2-novice"></a>AmiAtlas Pro v2.2 · Novice

HDInstall, InstallerLG de3896e. Commodore's Installer ran the script with line 14: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="amiatlas-v1-0-novice"></a>AmiAtlas v1.0 · Novice

HDInstall, InstallerLG de3896e. Commodore's Installer ran the script with line 14: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="driver-print-amicanprint-novice"></a>AmiCanPrint · Novice

AmiCanPrint/Install-AmiCanPrint, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="gfx-misc-amicanscan-novice"></a>AmiCanScan · Novice

AmiCanScan/Install-AmiCanScan, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="amihass-os3-0-2-novice"></a>AmiHASS.OS3.0,2 · Novice

AmiHASS/Install, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed RAM:T/AmiHASS-Service.log (content 84 -> 84 bytes).

### <a name="amihass-os3-0-3-novice"></a>AmiHASS.OS3.0.3 · Novice

AmiHASS/Install, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed RAM:T/AmiHASS-Service.log (content 84 -> 84 bytes).

### <a name="comm-net-amimatters-novice"></a>AmiMatters · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed Work:AmiMatters/Rexx.info (content 880 -> 876 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="comm-net-aminetxduo-1-0-0-beta8-novice"></a>AmiNetXDuo-1.0.0-beta8 · Novice

AmiNetXDuo/Install-AmiNetXDuo, InstallerLG 45635d4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-net-aminetxduo-1-0-0-rc1-novice"></a>AmiNetXDuo-1.0.0-rc1 · Novice

AmiNetXDuo/Install-AmiNetXDuo, InstallerLG 45635d4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-net-aminetxduo-1-0-0-rc3-novice"></a>AmiNetXDuo-1.0.0-rc3 · Novice

AmiNetXDuo/Install-AmiNetXDuo, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-net-aminetxduo-1-0-0-rc7-novice"></a>AmiNetXDuo-1.0.0-rc7 · Novice

AmiNetXDuo/Install-AmiNetXDuo, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-net-amirocket-novice"></a>AmiRocket · Novice

AmiRocket/Install, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="util-cdity-amisnip-novice"></a>AmiSnip · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Prefs/AmiSnipPrefs.info (content 366 -> 362 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="amisnip-os3-1-2-novice"></a>AmiSnip.OS3.1.2 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Prefs/AmiSnipPrefs.info (content 366 -> 362 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="amitcp-ip-pro-v4-3-novice"></a>AmiTCP-IP Pro v4.3 · Novice

Install_AmiTCP, InstallerLG e0927c1. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="amitcp-ip-v4-2-novice"></a>AmiTCP-IP v4.2 · Novice

Install_AmiTCP, InstallerLG e0927c1. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="amiga-client-software-for-novell-netware-v1-4-novice"></a>Amiga Client Software for Novell NetWare v1.4 · Novice

Install_ACS, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:Fonts/helvetica.font (content 1564 -> 1564 bytes); only in A System:Fonts/narrow.font (264 bytes ----rwed).

### <a name="amiga-envoy-3-novice"></a>Amiga Envoy 3 · Novice

INSTALL, InstallerLG e0927c1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="dev-e-amigae_cubicide_addon-novice"></a>AmigaE_CubicIDE_Addon · Novice

AmigaE_CubicIDE_Addon/Install-English, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-misc-amigagpt-novice"></a>AmigaGPT · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG 7c4dce4. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-10-0-novice"></a>AmigaGPT_2.10.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-11-0-novice"></a>AmigaGPT_2.11.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-11-1-novice"></a>AmigaGPT_2.11.1 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-11-12-novice"></a>AmigaGPT_2.11.12 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-11-2-novice"></a>AmigaGPT_2.11.2 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-12-0-novice"></a>AmigaGPT_2.12.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-13-2-novice"></a>AmigaGPT_2.13.2 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-16-0-novice"></a>AmigaGPT_2.16.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-3-0-novice"></a>AmigaGPT_2.3.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-3-1-novice"></a>AmigaGPT_2.3.1 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-4-0-novice"></a>AmigaGPT_2.4.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-5-0-novice"></a>AmigaGPT_2.5.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-6-0-novice"></a>AmigaGPT_2.6.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-7-0-novice"></a>AmigaGPT_2.7.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-8-0-novice"></a>AmigaGPT_2.8.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-8-1-novice"></a>AmigaGPT_2.8.1 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigagpt_2-9-0-novice"></a>AmigaGPT_2.9.0 · Novice

AmigaGPT/Install-AmigaGPT, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:AmigaGPT.info (content 564 -> 7586 bytes; protection ----rw-d -> ----rwed).

### <a name="amigakonto-2-2-novice"></a>AmigaKonto 2.2 · Novice

HDInstall, InstallerLG e0927c1. Commodore's Installer ran the script with line 15: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="ancos-v1-0-novice"></a>AnCoS v1.0 · Novice

Installation/AnCoS_Install, InstallerLG e0927c1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="anim-workshop-v2-01-novice"></a>Anim Workshop v2.01 · Novice

InstallAW, InstallerLG e0927c1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:S/user-startup (content 1368 -> 1276 bytes); only in A Work:AWorks2 (dir ----rwed); only in A Work:AWorks2.info (564 bytes ----rw-d); only in A Work:AWorks2/aworks.data (23390 bytes ----rwed); only in A Work:AWorks2/AWorks2 (387732 bytes ----rwed); only in A Work:AWorks2/AWorks2.info (1082 bytes ----rw-d); only in A Work:AWorks2/Data (dir ----rwed); only in A Work:AWorks2/Data.info (564 bytes ----rw-d); only in A Work:AWorks2/Data/Blues (1850 bytes ----rwed); only in A Work:AWorks2/Data/Greens (1850 bytes ----rwed); only in A Work:AWorks2/Data/Greys (1850 bytes ----rwed); only in A Work:AWorks2/Data/Reds (1850 bytes ----rwed); only in A Work:AWorks2/FixANIM (11904 bytes ----rwed); only in A Work:AWorks2/FixANIM.info (1092 bytes ----rw-d); only in A Work:AWorks2/ReadMe (4530 bytes ----rwed); only in A Work:AWorks2/ReadMe.info (533 bytes ----rw-d); only in A Work:AWorks2/Rexx (dir ----rwed); only in A Work:AWorks2/Rexx.info (564 bytes ----rw-d); only in A Work:AWorks2/Rexx/ADPro (dir ----rwed); only in A Work:AWorks2/Rexx/ADPro.info (564 bytes ----rw-d); only in A Work:AWorks2/Rexx/ADPro/Antique (1110 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/BlueDecrease (1153 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/BlueIncrease (1150 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/BlurAll (1243 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/BlurIn (1272 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/BlurOut (1267 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/BrightDecrease (1161 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/BrightIncrease (1158 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/CollapseIn (1557 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/CollapseOut (1564 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/Colorize (1459 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ColorToGray (1275 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ContrastDecrease (1161 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ContrastIncrease (1158 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ConvolveAll (1300 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ConvolveIn (1321 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ConvolveOut (1328 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/Crop (1424 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/DisplaceIn (1433 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/DisplaceOut (1430 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/EnlargeBigToReg (1594 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/EnlargeRegToBig (1586 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/FlipHorizontal (1217 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/FlipVertical (1213 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/GammaDecrease (1155 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/GammaIncrease (1152 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/GreenDecrease (1155 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/GreenIncrease (1152 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/LineArt (1398 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/MedianFilter (1246 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/Negative (1112 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/PolarMosaic (1552 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RedDecrease (1151 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RedIncrease (1148 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RemoveIsolatedPixels (1226 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RollDown (1373 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RollDownNoWrap (1384 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RollLeft (1373 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RollLeftNoWrap (1384 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RollRight (1375 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RollRightNoWrap (1386 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RollUp (1369 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RollUpNoWrap (1379 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RotateClockwise (1560 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RotateCounterClockwise (1564 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RotateInClockwise (1593 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RotateInCounterClockwise (1598 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RotateOutClockwise (1590 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/RotateOutCounterClockwise (1595 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/SaturationHLSDecrease (1173 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/SaturationHLSIncrease (1172 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/SaturationHSVDecrease (1173 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/SaturationHSVIncrease (1172 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/SaturationYUVDecrease (1173 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/SaturationYUVIncrease (1172 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ScaleDouble (1211 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ScaleHalve (1208 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ShrinkRegToSmall (2175 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/ShrinkSmallToReg (2183 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/Tile (1428 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/TwirlClockwise (1557 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/TwirlCounterClockwise (1562 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/TwirlInClockwise (1591 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/TwirlInCounterClockwise (1596 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/TwirlOutClockwise (1588 bytes ----rwed); only in A Work:AWorks2/Rexx/ADPro/TwirlOutCounterClockwise (1593 bytes ----rwed); only in A Work:AWorks2/Rexx/Examples (dir ----rwed); only in A Work:AWorks2/Rexx/Examples.info (564 bytes ----rw-d); only in A Work:AWorks2/Rexx/Examples/320x400.HAM (867 bytes ----rwed); only in A Work:AWorks2/Rexx/Examples/Anim (179 bytes ----rwed); only in A Work:AWorks2/Rexx/Examples/Convert (257 bytes ----rwed); only in A Work:AWorks2/Rexx/Examples/ReadMe (730 bytes ----rwed); only in A Work:AWorks2/Rexx/Examples/Scale (1071 bytes ----rwed); only in A Work:AWorks2/Rexx/Examples/UnLockPal (76 bytes ----rwed); only in A Work:AWorks2/Show (73704 bytes ----rwed); only in A Work:AWorks2/Show.info (1092 bytes ----rw-d); only in A assign AWTemp: Ram Disk:; only in A assign AWorks: Work:AWorks2.

### <a name="art-expression-v1-0-novice"></a>Art Expression v1.0 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed Work:ArtExpression.info (content 568 -> 564 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed Work:ArtExpression/BME.info (content 568 -> 564 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="art-expression-v1-04-novice"></a>Art Expression v1.04 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed Work:ArtExpression.info (content 568 -> 564 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed Work:ArtExpression/BME.info (content 568 -> 564 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="arteffect-v2-0-effect-addon-novice"></a>ArtEffect v2.0 Effect Addon · Novice

Install2-Script, InstallerLG e0927c1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "CaricaturePPC.pss" in line 9.".

### <a name="artiodactyl-block-editor-v3-057d-novice"></a>ArtioDactyl Block Editor v3.057D · Novice

BootX/Install BootX, InstallerLG e0927c1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Source string argument expected in line 20.".

### <a name="driver-input-azerty-nf-novice"></a>Azerty-NF · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Devs/Keymaps/f-nf.info (content 2330 -> 2326 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="ace_ftp-novice"></a>ace_ftp · Novice

This package has several install scripts and none is the main one: each of its 2 scripts runs on its own (the user, 2026-12-12): ACE_FTP/prgs/astro/satpos/Install-SATPOS, ACE_FTP/prgs/misc/Cypher/Install-Cypher. The cell is PASS only when every one is PASS.

Part 1 of 2, ACE_FTP/prgs/astro/satpos/Install-SATPOS: PASS. Both end alike and leave the same results.

Part 2 of 2, ACE_FTP/prgs/misc/Cypher/Install-Cypher: PASS. Both end alike and leave the same results.

### <a name="dev-misc-ahidev_4-16-novice"></a>ahidev_4.16 · Novice

AHI/Install AHI, InstallerLG 7c4dce4. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B Work:AHI/Copyright (364 bytes ----rwed); only in B Work:AHI/Copyright.info (468 bytes ----rwed); only in B Work:AHI/drivers (dir ----rwed); only in B Work:AHI/drivers/filesave (dir ----rwed); only in B Work:AHI/drivers/filesave/asmfuncs.a (1373 bytes ----rwed); only in B Work:AHI/drivers/filesave/filesave.c (22993 bytes ----rwed); only in B Work:AHI/drivers/filesave/filesave.h (2432 bytes ----rwed); only in B Work:AHI/drivers/filesave/filesave.i (594 bytes ----rwed); only in B Work:AHI/drivers/filesave/prefsfile.a (2074 bytes ----rwed); only in B Work:AHI/drivers/filesave/smakefile (1525 bytes ----rwed); only in B Work:AHI/drivers/macros.i (920 bytes ----rwed); only in B Work:AHI/drivers/Makefile (408 bytes ----rwed); only in B Work:AHI/drivers/paula (dir ----rwed); only in B Work:AHI/drivers/paula/debug.a (362 bytes ----rwed); only in B Work:AHI/drivers/paula/paula_audio.a (84028 bytes ----rwed); only in B Work:AHI/drivers/paula/prefsfile.a (7519 bytes ----rwed); only in B Work:AHI/drivers/paula/smakefile (998 bytes ----rwed); only in B Work:AHI/drivers/toccata (dir ----rwed); only in B Work:AHI/drivers/toccata/asmfuncs.a (7029 bytes ----rwed); only in B Work:AHI/drivers/toccata/prefsfile.a (3038 bytes ----rwed); only in B Work:AHI/drivers/toccata/smakefile (1452 bytes ----rwed); only in B Work:AHI/drivers/toccata/toccata.c (19507 bytes ----rwed); only in B Work:AHI/drivers/toccata/toccata.h (1046 bytes ----rwed); only in B Work:AHI/drivers/toccata/toccata.i (649 bytes ----rwed); only in B Work:AHI/drivers/wavetools (dir ----rwed); only in B Work:AHI/drivers/wavetools/dad_audio.i (5794 bytes ----rwed); only in B Work:AHI/drivers/wavetools/log.ascii (1098 bytes ----rwed); only in B Work:AHI/drivers/wavetools/makeit (98 bytes ----rwed); only in B Work:AHI/drivers/wavetools/prefsfile.a (2130 bytes ----rwed); only in B Work:AHI/drivers/wavetools/smakefile (487 bytes ----rwed); only in B Work:AHI/drivers/wavetools/wavetools.audio.readme (693 bytes ----rwed); only in B Work:AHI/drivers/wavetools/wavetools_audio.a (26557 bytes ----rwed); only in B Work:AHI/examples (dir ----rwed); only in B Work:AHI/examples/Device (dir ----rwed); only in B Work:AHI/examples/Device/AHI-Handler (dir ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/AHI-Handler.DICE (987 bytes ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/main.c (30792 bytes ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/main.h (3960 bytes ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/RCS (dir ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/RCS/main.c,v (60110 bytes ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/smakefile (199 bytes ----rwed); only in B Work:AHI/examples/Device/Makefile (407 bytes ----rwed); only in B Work:AHI/examples/Device/PlayTest (dir ----rwed); only in B Work:AHI/examples/Device/PlayTest/PlayTest (2916 bytes ----rwed); only in B Work:AHI/examples/Device/PlayTest/PlayTest.c (3579 bytes ----rwed); only in B Work:AHI/examples/Device/PlayTest/SCOPTIONS (138 bytes ----rwed); only in B Work:AHI/examples/Device/PlayTest/smakefile (306 bytes ----rwed); only in B Work:AHI/examples/Device/RecordTest (dir ----rwed); only in B Work:AHI/examples/Device/RecordTest/RecordTest (2736 bytes ----rwed); only in B Work:AHI/examples/Device/RecordTest/RecordTest.c (2724 bytes ----rwed); only in B Work:AHI/examples/Device/RecordTest/SCOPTIONS (138 bytes ----rwed); only in B Work:AHI/examples/Device/RecordTest/smakefile (308 bytes ----rwed); only in B Work:AHI/examples/Extras (dir ----rwed); only in B Work:AHI/examples/Extras/CheckAHIPrefs (dir ----rwed); only in B Work:AHI/examples/Extras/CheckAHIPrefs/CheckAHIPrefs (2340 bytes ----rwed); only in B Work:AHI/examples/Extras/CheckAHIPrefs/CheckAHIPrefs.c (1965 bytes ----rwed); only in B Work:AHI/examples/Extras/CheckAHIPrefs/smakefile (362 bytes ----rwed); only in B Work:AHI/examples/Extras/Makefile (389 bytes ----rwed); only in B Work:AHI/examples/Low-level (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID.info (2382 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Catalogs (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Catalogs/empty.ct (840 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Catalogs/suomi (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Catalogs/suomi/GetAudioID.catalog (376 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/GetAudioID (2276 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/GetAudioID.guide (8438 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/GetAudioID.guide.info (1831 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/GetAudioID.info (1903 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Source (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Source/GAI.cd (841 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Source/GAI.S (11973 bytes ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID (dir ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID/BestAudioID (2960 bytes ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID/BestAudioID.c (2655 bytes ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID/SCOPTIONS (150 bytes ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID/smakefile (309 bytes ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer (dir ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer/DoubleBuffer (3540 bytes ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer/DoubleBuffer.c (7604 bytes ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer/SCOPTIONS (153 bytes ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer/smakefile (310 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord (dir ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/Catalogs (dir ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/Catalogs/deutsch (dir ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/Catalogs/deutsch/HardDiskRecord.catalog (830 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/Catalogs/deutsch/HardDiskRecord.ct (3397 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/GUI.c (13035 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/GUI.des (16250 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/GUI.extras.h (292 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/GUI.h (2546 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord (12676 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.c (19955 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.cd (2612 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.ct (2896 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.h (1657 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.readme (374 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/recordfunc.a (3307 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/smakefile (1081 bytes ----rwed); only in B Work:AHI/examples/Low-level/lib (dir ----rwed); only in B Work:AHI/examples/Low-level/lib/ahi.lib (620 bytes ----rwed); only in B Work:AHI/examples/Low-level/lib/AHI_lib.c (1226 bytes ----rwed); only in B Work:AHI/examples/Low-level/lib/smakefile (219 bytes ----rwed); only in B Work:AHI/examples/Low-level/Makefile (473 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay (dir ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay.h (2318 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay.i (1901 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay.o (4508 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay.s (29995 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay_old.s (29117 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/smakefile (113 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/Class.c (7070 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/Data.h (3038 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/DT_code.a (485 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/DT_ident (299 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/LibCode.c (7179 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker.datatype_rev.h (263 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker.datatype_rev.i (312 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker.datatype_rev.rev (15 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker_rev.i (281 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker_rev.rev (14 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT.info (628 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Classes (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Classes/Datatypes (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Classes/Datatypes/protracker.datatype (7008 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Devs (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Devs/DataTypes (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Devs/DataTypes/Protracker (248 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Devs/DataTypes/Protracker.info (473 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ENV (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ENV/DataTypes (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ENV/DataTypes/Protracker (3 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Install (643 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Install.info (726 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ProtrackerDT.readme (1189 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ProtrackerDT.readme.info (468 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/RomTag.a (1338 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/SMakefile (1246 bytes ----rwed); only in B Work:AHI/examples/Low-level/RecordTestQnD (dir ----rwed); only in B Work:AHI/examples/Low-level/RecordTestQnD/RecordTestQnD.s (2635 bytes ----rwed); only in B Work:AHI/examples/Low-level/Req-test (dir ----rwed); only in B Work:AHI/examples/Low-level/Req-test/Req-test (2280 bytes ----rwed); only in B Work:AHI/examples/Low-level/Req-test/req-test.c (1915 bytes ----rwed); only in B Work:AHI/examples/Low-level/Req-test/SCOPTIONS (150 bytes ----rwed); only in B Work:AHI/examples/Low-level/Req-test/smakefile (306 bytes ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay (dir ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay/SCOPTIONS (153 bytes ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay/SimplePlay (3760 bytes ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay/SimplePlay.c (10853 bytes ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay/smakefile (308 bytes ----rwed); only in B Work:AHI/examples/Makefile (371 bytes ----rwed); only in B Work:AHI/History (20821 bytes ----rwed); only in B Work:AHI/History.info (468 bytes ----rwed); only in B Work:AHI/include (dir ----rwed); only in B Work:AHI/include/clib (dir ----rwed); only in B Work:AHI/include/clib/ahi_protos.h (2011 bytes ----rwed); only in B Work:AHI/include/clib/ahi_sub_protos.h (1424 bytes ----rwed); only in B Work:AHI/include/devices (dir ----rwed); only in B Work:AHI/include/devices/ahi.h (14198 bytes ----rwed); only in B Work:AHI/include/devices/ahi.i (14170 bytes ----rwed); only in B Work:AHI/include/fd (dir ----rwed); only in B Work:AHI/include/fd/ahi_lib.fd (991 bytes ----rwed); only in B Work:AHI/include/fd/ahi_sub_lib.fd (796 bytes ----rwed); only in B Work:AHI/include/libraries (dir ----rwed); only in B Work:AHI/include/libraries/ahi_sub.h (3495 bytes ----rwed); only in B Work:AHI/include/libraries/ahi_sub.i (2661 bytes ----rwed); only in B Work:AHI/include/lvo (dir ----rwed); only in B Work:AHI/include/lvo/ahi_lib.i (850 bytes ----rwed); only in B Work:AHI/include/lvo/ahi_sub_lib.i (628 bytes ----rwed); only in B Work:AHI/support (dir ----rwed); only in B Work:AHI/support/ReadMe.txt (50 bytes ----rwed); only in B Work:AHI/support/ScanAudioModes (4696 bytes ----rwed); only in B Work:AHI/support/sift (8456 bytes ----rwed); only in B Work:AHI/support/Source (dir ----rwed); only in B Work:AHI/support/Source/ScanAudioModes (dir ----rwed); only in B Work:AHI/support/Source/ScanAudioModes/ScanAudioModes.c (5765 bytes ----rwed); only in B Work:AHI/support/Source/ScanAudioModes/SCOPTIONS (85 bytes ----rwed); only in B Work:AHI/support/Source/ScanAudioModes/smakefile (265 bytes ----rwed); only in B Work:AHI/support/Source/sift (dir ----rwed); only in B Work:AHI/support/Source/sift/sift.c (5612 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't create directory "Work:AHI/include/fd/" in line 2449.".

### <a name="dev-misc-ahidev_4-18-novice"></a>ahidev_4.18 · Novice

AHI/Install AHI, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B Work:AHI/Copyright (364 bytes ----rwed); only in B Work:AHI/Copyright.info (468 bytes ----rwed); only in B Work:AHI/drivers (dir ----rwed); only in B Work:AHI/drivers/filesave (dir ----rwed); only in B Work:AHI/drivers/filesave/asmfuncs.a (1373 bytes ----rwed); only in B Work:AHI/drivers/filesave/filesave.c (22993 bytes ----rwed); only in B Work:AHI/drivers/filesave/filesave.h (2432 bytes ----rwed); only in B Work:AHI/drivers/filesave/filesave.i (594 bytes ----rwed); only in B Work:AHI/drivers/filesave/prefsfile.a (2074 bytes ----rwed); only in B Work:AHI/drivers/filesave/smakefile (1525 bytes ----rwed); only in B Work:AHI/drivers/macros.i (920 bytes ----rwed); only in B Work:AHI/drivers/Makefile (408 bytes ----rwed); only in B Work:AHI/drivers/paula (dir ----rwed); only in B Work:AHI/drivers/paula/debug.a (362 bytes ----rwed); only in B Work:AHI/drivers/paula/paula_audio.a (84028 bytes ----rwed); only in B Work:AHI/drivers/paula/prefsfile.a (7519 bytes ----rwed); only in B Work:AHI/drivers/paula/smakefile (998 bytes ----rwed); only in B Work:AHI/drivers/toccata (dir ----rwed); only in B Work:AHI/drivers/toccata/asmfuncs.a (7029 bytes ----rwed); only in B Work:AHI/drivers/toccata/prefsfile.a (3038 bytes ----rwed); only in B Work:AHI/drivers/toccata/smakefile (1452 bytes ----rwed); only in B Work:AHI/drivers/toccata/toccata.c (19507 bytes ----rwed); only in B Work:AHI/drivers/toccata/toccata.h (1046 bytes ----rwed); only in B Work:AHI/drivers/toccata/toccata.i (649 bytes ----rwed); only in B Work:AHI/drivers/wavetools (dir ----rwed); only in B Work:AHI/drivers/wavetools/dad_audio.i (5794 bytes ----rwed); only in B Work:AHI/drivers/wavetools/log.ascii (1098 bytes ----rwed); only in B Work:AHI/drivers/wavetools/makeit (98 bytes ----rwed); only in B Work:AHI/drivers/wavetools/prefsfile.a (2130 bytes ----rwed); only in B Work:AHI/drivers/wavetools/smakefile (487 bytes ----rwed); only in B Work:AHI/drivers/wavetools/wavetools.audio.readme (693 bytes ----rwed); only in B Work:AHI/drivers/wavetools/wavetools_audio.a (26557 bytes ----rwed); only in B Work:AHI/examples (dir ----rwed); only in B Work:AHI/examples/Device (dir ----rwed); only in B Work:AHI/examples/Device/AHI-Handler (dir ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/AHI-Handler.DICE (987 bytes ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/main.c (30792 bytes ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/main.h (3960 bytes ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/RCS (dir ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/RCS/main.c,v (60110 bytes ----rwed); only in B Work:AHI/examples/Device/AHI-Handler/smakefile (199 bytes ----rwed); only in B Work:AHI/examples/Device/Makefile (407 bytes ----rwed); only in B Work:AHI/examples/Device/PlayTest (dir ----rwed); only in B Work:AHI/examples/Device/PlayTest/PlayTest (2916 bytes ----rwed); only in B Work:AHI/examples/Device/PlayTest/PlayTest.c (3579 bytes ----rwed); only in B Work:AHI/examples/Device/PlayTest/SCOPTIONS (138 bytes ----rwed); only in B Work:AHI/examples/Device/PlayTest/smakefile (306 bytes ----rwed); only in B Work:AHI/examples/Device/RecordTest (dir ----rwed); only in B Work:AHI/examples/Device/RecordTest/RecordTest (2736 bytes ----rwed); only in B Work:AHI/examples/Device/RecordTest/RecordTest.c (2724 bytes ----rwed); only in B Work:AHI/examples/Device/RecordTest/SCOPTIONS (138 bytes ----rwed); only in B Work:AHI/examples/Device/RecordTest/smakefile (308 bytes ----rwed); only in B Work:AHI/examples/Extras (dir ----rwed); only in B Work:AHI/examples/Extras/CheckAHIPrefs (dir ----rwed); only in B Work:AHI/examples/Extras/CheckAHIPrefs/CheckAHIPrefs (2340 bytes ----rwed); only in B Work:AHI/examples/Extras/CheckAHIPrefs/CheckAHIPrefs.c (1965 bytes ----rwed); only in B Work:AHI/examples/Extras/CheckAHIPrefs/smakefile (362 bytes ----rwed); only in B Work:AHI/examples/Extras/Makefile (389 bytes ----rwed); only in B Work:AHI/examples/Low-level (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID.info (2382 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Catalogs (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Catalogs/empty.ct (840 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Catalogs/suomi (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Catalogs/suomi/GetAudioID.catalog (376 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/GetAudioID (2276 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/GetAudioID.guide (8438 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/GetAudioID.guide.info (1831 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/GetAudioID.info (1903 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Source (dir ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Source/GAI.cd (841 bytes ----rwed); only in B Work:AHI/examples/Low-level/3rd party/GetAudioID/Source/GAI.S (11973 bytes ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID (dir ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID/BestAudioID (2960 bytes ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID/BestAudioID.c (2655 bytes ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID/SCOPTIONS (150 bytes ----rwed); only in B Work:AHI/examples/Low-level/BestAudioID/smakefile (309 bytes ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer (dir ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer/DoubleBuffer (3540 bytes ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer/DoubleBuffer.c (7604 bytes ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer/SCOPTIONS (153 bytes ----rwed); only in B Work:AHI/examples/Low-level/DoubleBuffer/smakefile (310 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord (dir ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/Catalogs (dir ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/Catalogs/deutsch (dir ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/Catalogs/deutsch/HardDiskRecord.catalog (830 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/Catalogs/deutsch/HardDiskRecord.ct (3397 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/GUI.c (13035 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/GUI.des (16250 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/GUI.extras.h (292 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/GUI.h (2546 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord (12676 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.c (19955 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.cd (2612 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.ct (2896 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.h (1657 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/HardDiskRecord.readme (374 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/recordfunc.a (3307 bytes ----rwed); only in B Work:AHI/examples/Low-level/HardDiskRecord/smakefile (1081 bytes ----rwed); only in B Work:AHI/examples/Low-level/lib (dir ----rwed); only in B Work:AHI/examples/Low-level/lib/ahi.lib (620 bytes ----rwed); only in B Work:AHI/examples/Low-level/lib/AHI_lib.c (1226 bytes ----rwed); only in B Work:AHI/examples/Low-level/lib/smakefile (219 bytes ----rwed); only in B Work:AHI/examples/Low-level/Makefile (473 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay (dir ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay.h (2318 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay.i (1901 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay.o (4508 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay.s (29995 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/PT-AHIPlay_old.s (29117 bytes ----rwed); only in B Work:AHI/examples/Low-level/PT-AHIPlay/smakefile (113 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/Class.c (7070 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/Data.h (3038 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/DT_code.a (485 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/DT_ident (299 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/LibCode.c (7179 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker.datatype_rev.h (263 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker.datatype_rev.i (312 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker.datatype_rev.rev (15 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker_rev.i (281 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/protracker_rev.rev (14 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT.info (628 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Classes (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Classes/Datatypes (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Classes/Datatypes/protracker.datatype (7008 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Devs (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Devs/DataTypes (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Devs/DataTypes/Protracker (248 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Devs/DataTypes/Protracker.info (473 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ENV (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ENV/DataTypes (dir ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ENV/DataTypes/Protracker (3 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Install (643 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/Install.info (726 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ProtrackerDT.readme (1189 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/ProtrackerDT/ProtrackerDT.readme.info (468 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/RomTag.a (1338 bytes ----rwed); only in B Work:AHI/examples/Low-level/PTdatatype/SMakefile (1246 bytes ----rwed); only in B Work:AHI/examples/Low-level/RecordTestQnD (dir ----rwed); only in B Work:AHI/examples/Low-level/RecordTestQnD/RecordTestQnD.s (2635 bytes ----rwed); only in B Work:AHI/examples/Low-level/Req-test (dir ----rwed); only in B Work:AHI/examples/Low-level/Req-test/Req-test (2280 bytes ----rwed); only in B Work:AHI/examples/Low-level/Req-test/req-test.c (1915 bytes ----rwed); only in B Work:AHI/examples/Low-level/Req-test/SCOPTIONS (150 bytes ----rwed); only in B Work:AHI/examples/Low-level/Req-test/smakefile (306 bytes ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay (dir ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay/SCOPTIONS (153 bytes ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay/SimplePlay (3760 bytes ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay/SimplePlay.c (10853 bytes ----rwed); only in B Work:AHI/examples/Low-level/SimplePlay/smakefile (308 bytes ----rwed); only in B Work:AHI/examples/Makefile (371 bytes ----rwed); only in B Work:AHI/History (20821 bytes ----rwed); only in B Work:AHI/History.info (468 bytes ----rwed); only in B Work:AHI/include (dir ----rwed); only in B Work:AHI/include/clib (dir ----rwed); only in B Work:AHI/include/clib/ahi_protos.h (2011 bytes ----rwed); only in B Work:AHI/include/clib/ahi_sub_protos.h (1424 bytes ----rwed); only in B Work:AHI/include/devices (dir ----rwed); only in B Work:AHI/include/devices/ahi.h (14198 bytes ----rwed); only in B Work:AHI/include/devices/ahi.i (14170 bytes ----rwed); only in B Work:AHI/include/fd (dir ----rwed); only in B Work:AHI/include/fd/ahi_lib.fd (991 bytes ----rwed); only in B Work:AHI/include/fd/ahi_sub_lib.fd (796 bytes ----rwed); only in B Work:AHI/include/libraries (dir ----rwed); only in B Work:AHI/include/libraries/ahi_sub.h (3495 bytes ----rwed); only in B Work:AHI/include/libraries/ahi_sub.i (2661 bytes ----rwed); only in B Work:AHI/include/lvo (dir ----rwed); only in B Work:AHI/include/lvo/ahi_lib.i (850 bytes ----rwed); only in B Work:AHI/include/lvo/ahi_sub_lib.i (628 bytes ----rwed); only in B Work:AHI/support (dir ----rwed); only in B Work:AHI/support/ReadMe.txt (50 bytes ----rwed); only in B Work:AHI/support/ScanAudioModes (4696 bytes ----rwed); only in B Work:AHI/support/sift (8456 bytes ----rwed); only in B Work:AHI/support/Source (dir ----rwed); only in B Work:AHI/support/Source/ScanAudioModes (dir ----rwed); only in B Work:AHI/support/Source/ScanAudioModes/ScanAudioModes.c (5765 bytes ----rwed); only in B Work:AHI/support/Source/ScanAudioModes/SCOPTIONS (85 bytes ----rwed); only in B Work:AHI/support/Source/ScanAudioModes/smakefile (265 bytes ----rwed); only in B Work:AHI/support/Source/sift (dir ----rwed); only in B Work:AHI/support/Source/sift/sift.c (5612 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't create directory "Work:AHI/include/fd/" in line 2449.". Cause: at line 2449 the script copies the FD files with (copyfiles (all)) into #fdpath, Work:AHI/include/fd/ at Novice, and Work:AHI/include does not exist either. Commodore's Installer 43.3 creates a missing dest drawer only when its parent exists, so it fails there and stops; InstallerLG creates the missing drawers and installs, going on with the rest of the script (everything only in B is from line 2449 on). Counted as PASS: InstallerLG does the right thing here, as for XiPaint4-ITA and mexch127 (the user's decision, 2026-12-09).

### <a name="misc-x11-amicygnix-base-novice"></a>amicygnix-base · Novice

AmiCygnix-Base/Install, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="misc-x11-amicygnix-tools-novice"></a>amicygnix-tools · Novice

AmiCygnix-Tools/Install, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="dev-lang-amilisp-novice"></a>amilisp · Novice

amilisp-0.12.0/lib/quicklisp-install.lisp, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="util-dir-arbor-novice"></a>arbor · Novice

arbor/Install, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="text-dtp-aw-filter11-novice"></a>AW-Filter11 · Novice

AmigaWriter-Filter/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="text-dtp-aw2-20-patch-novice"></a>AW2.20-Patch · Novice

AmigaWriterPatch2.20/AW-Patch Install-Script, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="comm-tcp-awebmailtoyam-novice"></a>AWEBmailtoYAM · Novice

AWEBmailtoYAM/Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-awebmailtoyam-novice"></a>AWEBmailtoYAM · Novice

AWEBmailtoYAM/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-aweb2miami-novice"></a>AWeb2Miami · Novice

Install-Aweb2Miami, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-aweb31pch-novice"></a>AWeb31pch · Novice

AWeb31/Install-AWeb31, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="comm-www-awebpng-novice"></a>AWebPNG · Novice

awebpng/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-aweb-novice"></a>AWeb · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/courier.font (content 1824 -> 1824 bytes; known: the same font sizes in another order); changed System:Fonts/times.font (content 1824 -> 1824 bytes; known: the same font sizes in another order).

### <a name="util-shell-axsh1_32-novice"></a>AXsh1_32 · Novice

Install-AXsh, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="dev-basic-aceimage-novice"></a>AceImage · Novice

ACEimage/InstallACEimage, InstallerLG 2e47acd. Both end alike with nothing installed.

### <a name="util-misc-action-novice"></a>Action · Novice

Action/Install Action, InstallerLG d4ad6bc. PASS by design. At NOVICE line 57 copies Action.guide into (askdir ... (default "")), which is the script's own drawer, so onto itself. Commodore's Installer 43.3 stops there with "COPYFILES: Couldn't copy file "Action.guide""; InstallerLG leaves the file as it is and goes on, so only it installs the next steps, Libs:Gui.Library and Libs:FileID.library. InstallerLG does not stop on a copy of a file onto itself, on purpose (decision 2026-12-08).

### <a name="util-cdity-activity-novice"></a>Activity · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed Work:activity.info (content 883 -> 883 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="mus-misc-algomusic2_4u-novice"></a>AlgoMusic2_4u · Novice

AlgoMusic/Install, InstallerLG 7c4dce4. Commodore's Installer ran the script with line 20: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="disk-bakup-amiback20ptchi-novice"></a>AmiBack20PtchI · Novice

ab_install, InstallerLG d4ad6bc. Commodore's Installer ran the script with line 105: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "Ami-Back:Libs2.0/AmigaGuide.library" in line 62.".

### <a name="game-board-amiboard_v1_0-novice"></a>AmiBoard_V1_0 · Novice

AmiBoard_V1.0/Install, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="gfx-edit-amicad_2-27-novice"></a>AmiCAD_2.27 · Novice

AmiCAD/Install English, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="gfx-edit-amicad_2-novice"></a>AmiCAD_2 · Novice

AmiCAD/Install English, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="comm-net-amicomsys-novice"></a>AmiComSys · Novice

AmiComSys/Install, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="util-dir-amidisk_2-02-novice"></a>AmiDisk_2.02 · Novice

Source dir is the same as choice file.

AmiDisk/Install, InstallerLG e0927c1. Both end alike with nothing installed.

### <a name="comm-tcp-amiftp-novice"></a>AmiFTP · Novice

AmiFTP/Install_AmiFTP, InstallerLG 5f12afb. Both end alike and leave the same results.

### <a name="comm-net-amiphone1-92-novice"></a>AmiPhone1.92 · Novice

AmiPhone/Install_AmiPhone, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-tcp-amislate1-4-novice"></a>AmiSlate1.4 · Novice

AmiSlate/Install_AmiSlate, InstallerLG 7c4dce4. Commodore's Installer 43.3 does not finish: at NOVICE the script makes the drawer AmiSlate in its own drawer ((askdir) defaults to DefDir "", (tackon SlateDir "AmiSlate")), then copies that drawer's contents into it ((copyfiles (source "") ... (dest NewDir))). Commodore's copies the new drawer into itself again and again (pkg:AmiSlate/AmiSlate/AmiSlate/..., over 2000 characters deep) until the machine stops answering (run 20261210-062513-pkg-commodore). InstallerLG copies once: Doc, ExampleRexx, SlateRexx, SlateScripts, README, EditTextFile.rexx and AmiSlate_AmiTCP with their icons into AmiSlate/AmiSlate, leaving out Install* and AmiSlate_AS225 as the pattern asks, plus one empty AmiSlate drawer (the new drawer as it was when the copy began); it adds the SlateRexx: and SlateScripts: assigns to S:User-Startup (run 20261210-062715-pkg-installerlg). Counted as PASS: the result is plausible (the user's decision, 2026-12-10: when Commodore's Installer hangs, judge InstallerLG's run on its own).

### <a name="comm-tcp-amislatemiami-novice"></a>AmiSlateMiami · Novice

Install_AmiSlate, InstallerLG 7c4dce4. Commodore's Installer 43.3 does not finish: at NOVICE the script makes the drawer AmiSlate in its own drawer ((askdir) defaults to DefDir ""), then copies that drawer's contents into it ((copyfiles (source "") ... (dest NewDir))). Commodore's copies the new drawer into itself again and again (pkg:AmiSlate/AmiSlate/..., hundreds deep) until it crashes (Software Failure, error 80000006; run 20261210-062929-pkg-commodore). This archive is an add-on with only the readme and the script: InstallerLG copies AmiSlateMiami.readme into AmiSlate, plus one empty AmiSlate drawer (the new drawer as it was when the copy began), and adds the SlateRexx: and SlateScripts: assigns to S:User-Startup (run 20261210-063111-pkg-installerlg). Counted as PASS: the result is plausible (the user's decision, 2026-12-10: when Commodore's Installer hangs, judge InstallerLG's run on its own).

### <a name="dev-misc-amislatesource-novice"></a>AmiSlateSource · Novice

AmiSlate-Source/Install/Install_AmiSlate, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:AmiSlate" in line 31.".

### <a name="comm-tcp-amitalk155-novice"></a>AmiTALK155 · Novice

AmiTALK/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "talk" in line 29.".

### <a name="comm-tcp-amitcp-bin-22-novice"></a>AmiTCP-bin-22 · Novice

AmiTCP-2.2/Install_AmiTCP, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-net-amitcp-bin-30b2-novice"></a>AmiTCP-bin-30b2 · Novice

AmiTCP-3.0b2/Install_AmiTCP, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-tcp-amitcp-demo-40-novice"></a>AmiTCP-demo-40 · Novice

AmiTCP-4.0/Install_AmiTCP, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="misc-x11-amiwin222dupd-novice"></a>AmiWin222dUpd · Novice

Install_AmiWinUpd, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="misc-x11-amiwin222rupd-novice"></a>AmiWin222rUpd · Novice

Install_AmiWinUpd, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="misc-x11-amiwinsasc216-novice"></a>AmiWinSASC216 · Novice

Install_AmiWinSASC, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-mail-amigasmail3-29-novice"></a>AmigaSmail3-29 · Novice

SMail/install-smail, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "smail" in line 394.".

### <a name="comm-mail-aminetrct-novice"></a>AminetRct · Novice

AminetRctInstall, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "AminetRct.yam" in line 60.".

### <a name="misc-emu-amithlonupdate-novice"></a>AmithlonUpdate · Novice

AmithlonUpdate/AmithlonUpdate.install, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="comm-net-amitory10-novice"></a>Amitory10 · Novice

This package has several install scripts and none is the main one: each of its 5 scripts runs on its own (the user, 2026-12-12): Files_for_install/MUIRexx3.0/MUIRexx_Install, Files_for_install/ReqTools/RexxReqTools/Install, Files_for_install/RexxTricks/install_rexxtricks, Files_for_install/rmh/install, Files_for_install/rxsocket/install. The cell is PASS only when every one is PASS.

Part 1 of 5, Files_for_install/MUIRexx3.0/MUIRexx_Install: PASS. Both end alike and leave the same results.

Part 2 of 5, Files_for_install/ReqTools/RexxReqTools/Install: PASS. Files_for_install/ReqTools/RexxReqTools/Install, InstallerLG 45635d4. Both end alike with nothing installed.

Part 3 of 5, Files_for_install/RexxTricks/install_rexxtricks: PASS. Files_for_install/RexxTricks/install_rexxtricks, InstallerLG 45635d4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "Assign" in line 299.".

Part 4 of 5, Files_for_install/rmh/install: PASS. Both end alike and leave the same results.

Part 5 of 5, Files_for_install/rxsocket/install: PASS. Both end alike and leave the same results.

### <a name="dev-amos-amosmultienv11-novice"></a>AmosMultiEnv11 · Novice

AmosMultiEnv/Install_AMOSMultiEnv, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="mus-play-amplifier2-21p-novice"></a>Amplifier2.21P · Novice

amplifier2.21pl/Install, InstallerLG d4ad6bc. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "Amplifier.catalog" in line 20.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Amplifier.catalog (1834 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="mus-play-amplifier2-33p-novice"></a>Amplifier2.33P · Novice

amplifier2.33pl/Install, InstallerLG d4ad6bc. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "Amplifier.catalog" in line 20.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Amplifier.catalog (2028 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-net-amygate1-1pl-novice"></a>Amygate1.1PL · Novice

amygate1.1pl/Install, InstallerLG d4ad6bc. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "amygate.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/amygate.catalog (6644 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="gfx-ppaint-animgif_update-novice"></a>AnimGIF_Update · Novice

AnimGIF_Update/Install, InstallerLG 570290d. Both end alike with nothing installed.

### <a name="comm-www-apache_1-3-33_os4-novice"></a>Apache_1.3.33_OS4 · Novice

Apache-1.3.33_php5/Install_Apache, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="comm-tcp-apache_1-3-34_os4-novice"></a>Apache_1.3.34_OS4 · Novice

Apache-1.3.34_php5/Install_Apache, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="misc-sci-aquasim1_0-novice"></a>AquaSim1_0 · Novice

InstallAquaSim/AquaSimInstaller, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed RAM:AQUA/Aquaria/SamplAquarium.aqm (content 454 -> 454 bytes); changed RAM:T/TempAquarium (content 454 -> 454 bytes). Cause: the only differences are the aquarium file and RAM:T/TempAquarium, which the package's TouchAquarium writes: the script runs it on RAM:AQUASIM/Aquaria/SamplAquarium.aqm (line 83) before copying the drawer. Not a difference between the installers. Counted as PASS (the user's decision, 2026-12-09).

### <a name="util-dopus-arcdir-novice"></a>ArcDir · Novice

ArcDir/Install ArcDir, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="gfx-arteff-artconvert1-6p-novice"></a>ArtConvert1.6P · Novice

artconvert1.6pl/Install, InstallerLG d6bb9f9. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "ArtConvert.catalog" in line 20.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/ArtConvert.catalog (922 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="gfx-misc-artproup32-novice"></a>ArtProUp32 · Novice

ArtStudioProDisk/Install_ArtStudio, InstallerLG 0092bb1. Both end alike and leave the same results.

### <a name="gfx-misc-artstudiodemo1-novice"></a>ArtStudioDemo1 · Novice

ArtStudioDemo/Install_ArtStudio, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="gfx-misc-artstudiodemo-novice"></a>ArtStudioDemo · Novice

ArtStudioDemo/Install_ArtStudio, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="gfx-misc-artstudioproup-novice"></a>ArtStudioProUp · Novice

ArtStudioProDisk/Install_ArtStudio, InstallerLG de3896e. Both end alike and leave the same results.

### <a name="util-wb-assignlist-novice"></a>AssignList · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:WBStartup/AssignList.info (content 1759 -> 1759 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="util-blank-auror15a-novice"></a>Auror15a · Novice

Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Aurora_Install:Libs" in line 75.".

### <a name="util-arc-abfdik40-novice"></a>abfdik40 · Novice

abfdikv4.0/required_pd_progs/dms2.04/Install DMS, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "Device Masher International:Libs/reqtools.library" in line 36.".

### <a name="disk-bakup-abtoolspch102-novice"></a>abtoolspch102 · Novice

abt_install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "Ami-Back Tools:Libs2.0/amigaguide.library" in line 23.".

### <a name="disk-bakup-abtoolspch104-novice"></a>abtoolspch104 · Novice

abt_install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "Ami-Back Tools:Libs2.0/amigaguide.library" in line 23.".

### <a name="disk-cdrom-acdb_pch-novice"></a>acdb_pch · Novice

Programming/Projects/acdb_patch/install, InstallerLG 0812e2e. Both end alike with nothing installed.

### <a name="mus-play-acm_tnplug-novice"></a>acm_tnplug · Novice

Install, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="text-hyper-adoc-novice"></a>adoc · Novice

ADoc/InstallADoc, InstallerLG d6bb9f9. Both end alike and leave the same results.

### <a name="mus-play-adplug_tnplug-novice"></a>adplug_tnplug · Novice

Install, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="dev-misc-advlite20beta5-novice"></a>advlite20BETA5 · Novice

AutodocViewerLite/Install, InstallerLG 0092bb1. Line 3 is (effect "upper_right" "radial" $FFFFFF $0000FF): (effect) is a function of Installer 44 that Commodore's Installer 43.3 does not have, so it stops there with "Interpreter: Executing non-function in line 3." (on the screen: its log has no line yet) and installs nothing. InstallerLG runs it and the rest of the script and installs (only in B System:AutodocViewer (dir ----rwed); only in B System:AutodocViewer.info (564 bytes ----rw-d); only in B System:AutodocViewer/AutodocViewer (91452 bytes ----rwed); only in B System:AutodocViewer/AutodocViewer.info (1629 bytes ----rwed); only in B System:AutodocViewer/Images (dir ----rwed); only in B System:AutodocViewer/Images/AutodocDown.render (518 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocDown.select (514 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocOptions.render (518 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocOptions.select (522 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocUp.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocUp.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/autodocviewerlogo.iff (22462 bytes ----rwed); only in B System:AutodocViewer/Images/CloneGroup.render (510 bytes ----rwed); only in B System:AutodocViewer/Images/CloneGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteAutodoc.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteAutodoc.select (522 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteGroup.render (508 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/FunctionScanAll.render (510 bytes ----rwed); only in B System:AutodocViewer/Images/FunctionScanAll.Select (516 bytes ----rwed); only in B System:AutodocViewer/Images/GroupDown.render (506 bytes ----rwed); only in B System:AutodocViewer/Images/GroupDown.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/GroupOptions.render (512 bytes ----rwed); only in B System:AutodocViewer/Images/GroupOptions.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/GroupUp.render (506 bytes ----rwed); only in B System:AutodocViewer/Images/GroupUp.select (518 bytes ----rwed); only in B System:AutodocViewer/Images/NewAutodoc.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/NewAutodoc.select (518 bytes ----rwed); only in B System:AutodocViewer/Images/NewGroup.render (514 bytes ----rwed); only in B System:AutodocViewer/Images/NewGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/RenameGroup.render (510 bytes ----rwed); only in B System:AutodocViewer/Images/RenameGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/SortAutodoc.render (514 bytes ----rwed); only in B System:AutodocViewer/Images/SortAutodoc.select (522 bytes ----rwed); only in B System:AutodocViewer/Images/SortGroup.render (512 bytes ----rwed); only in B System:AutodocViewer/Images/SortGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/SymbolDelete.render (506 bytes ----rwed); only in B System:AutodocViewer/Images/SymbolDelete.select (508 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFind.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFind.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerOptions.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerOptions.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerRescan.render (514 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerRescan.select (520 bytes ----rwed); only in B System:Libs/autodoc.library (9732 bytes ----rwed); only in B System:Locale/Catalogs/english/AutodocViewerLite.catalog (6856 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07 for (effect), 2026-12-08 for the other Installer 44 functions).

### <a name="dev-misc-advlite20b7-novice"></a>advlite20b7 · Novice

advlite20beta7/Install, InstallerLG 0092bb1. Line 3 is (effect "upper_right" "radial" $FFFFFF $0000FF): (effect) is a function of Installer 44 that Commodore's Installer 43.3 does not have, so it stops there with "Interpreter: Executing non-function in line 3." (on the screen: its log has no line yet) and installs nothing. InstallerLG runs it and the rest of the script and installs (only in B System:AutodocViewer (dir ----rwed); only in B System:AutodocViewer.info (564 bytes ----rw-d); only in B System:AutodocViewer/AutodocViewer (99712 bytes ----rwed); only in B System:AutodocViewer/AutodocViewer.info (1629 bytes ----rwed); only in B System:AutodocViewer/Images (dir ----rwed); only in B System:AutodocViewer/Images/AutodocDown.render (518 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocDown.select (514 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocOptions.render (518 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocOptions.select (522 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocUp.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocUp.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/autodocviewerlogo.iff (22462 bytes ----rwed); only in B System:AutodocViewer/Images/CloneGroup.render (510 bytes ----rwed); only in B System:AutodocViewer/Images/CloneGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteAutodoc.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteAutodoc.select (522 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteGroup.render (508 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/FunctionScanAll.render (510 bytes ----rwed); only in B System:AutodocViewer/Images/FunctionScanAll.Select (516 bytes ----rwed); only in B System:AutodocViewer/Images/GroupDown.render (506 bytes ----rwed); only in B System:AutodocViewer/Images/GroupDown.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/GroupOptions.render (512 bytes ----rwed); only in B System:AutodocViewer/Images/GroupOptions.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/GroupUp.render (506 bytes ----rwed); only in B System:AutodocViewer/Images/GroupUp.select (518 bytes ----rwed); only in B System:AutodocViewer/Images/NewAutodoc.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/NewAutodoc.select (518 bytes ----rwed); only in B System:AutodocViewer/Images/NewGroup.render (514 bytes ----rwed); only in B System:AutodocViewer/Images/NewGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/RenameGroup.render (510 bytes ----rwed); only in B System:AutodocViewer/Images/RenameGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/SortAutodoc.render (514 bytes ----rwed); only in B System:AutodocViewer/Images/SortAutodoc.select (522 bytes ----rwed); only in B System:AutodocViewer/Images/SortGroup.render (512 bytes ----rwed); only in B System:AutodocViewer/Images/SortGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/SymbolDelete.render (506 bytes ----rwed); only in B System:AutodocViewer/Images/SymbolDelete.select (508 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFind.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFind.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFindNext.render (1260 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFindNext.select (1262 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerOptions.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerOptions.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerRescan.render (514 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerRescan.select (520 bytes ----rwed); only in B System:HTML (dir ----rwed); only in B System:HTML/autodocs (dir ----rwed); only in B System:HTML/autodocs/powerpcdoc.lha (34792 bytes ----rwed); only in B System:HTML/autodocs/rtgmasterdoc.lha (20063 bytes ----rwed); only in B System:HTML/autodoctypeos.html (6647 bytes ----rwed); only in B System:HTML/autodocwindow.html (4374 bytes ----rwed); only in B System:HTML/buttons (dir ----rwed); only in B System:HTML/buttons/acknowledgement.gif (1042 bytes ----rwed); only in B System:HTML/buttons/autodocdown.gif (231 bytes ----rwed); only in B System:HTML/buttons/autodocoptions.gif (227 bytes ----rwed); only in B System:HTML/buttons/autodoctypeos.gif (1069 bytes ----rwed); only in B System:HTML/buttons/autodocup.gif (232 bytes ----rwed); only in B System:HTML/buttons/autodocwindow.gif (1031 bytes ----rwed); only in B System:HTML/buttons/chroniclewindow.gif (1035 bytes ----rwed); only in B System:HTML/buttons/clonegroup.gif (202 bytes ----rwed); only in B System:HTML/buttons/copyright.gif (968 bytes ----rwed); only in B System:HTML/buttons/deleteautodoc.gif (221 bytes ----rwed); only in B System:HTML/buttons/deletegroup.gif (206 bytes ----rwed); only in B System:HTML/buttons/disclamier.gif (968 bytes ----rwed); only in B System:HTML/buttons/editincludewindow.gif (1063 bytes ----rwed); only in B System:HTML/buttons/functionscanall.gif (221 bytes ----rwed); only in B System:HTML/buttons/functionwindow.gif (1033 bytes ----rwed); only in B System:HTML/buttons/general.gif (954 bytes ----rwed); only in B System:HTML/buttons/groupdown.gif (205 bytes ----rwed); only in B System:HTML/buttons/groupoptions.gif (201 bytes ----rwed); only in B System:HTML/buttons/groupup.gif (201 bytes ----rwed); only in B System:HTML/buttons/groupwindow.gif (1005 bytes ----rwed); only in B System:HTML/buttons/history.gif (938 bytes ----rwed); only in B System:HTML/buttons/howdoesitwork.gif (1039 bytes ----rwed); only in B System:HTML/buttons/includewindow.gif (1009 bytes ----rwed); only in B System:HTML/buttons/introduction.gif (990 bytes ----rwed); only in B System:HTML/buttons/menutable.gif (978 bytes ----rwed); only in B System:HTML/buttons/newautodoc.gif (233 bytes ----rwed); only in B System:HTML/buttons/newgroup.gif (225 bytes ----rwed); only in B System:HTML/buttons/renamegroup.gif (201 bytes ----rwed); only in B System:HTML/buttons/requirements.gif (1001 bytes ----rwed); only in B System:HTML/buttons/settingswindow.gif (1027 bytes ----rwed); only in B System:HTML/buttons/sortautodoc.gif (203 bytes ----rwed); only in B System:HTML/buttons/sortgroup.gif (194 bytes ----rwed); only in B System:HTML/buttons/symboldelete.gif (994 bytes ----rwed); only in B System:HTML/buttons/symbolwindow.gif (1015 bytes ----rwed); only in B System:HTML/buttons/thefuture.gif (969 bytes ----rwed); only in B System:HTML/buttons/themenus.gif (992 bytes ----rwed); only in B System:HTML/buttons/thewindows.gif (1016 bytes ----rwed); only in B System:HTML/buttons/usersinterest.gif (1025 bytes ----rwed); only in B System:HTML/buttons/viewerfind.gif (970 bytes ----rwed); only in B System:HTML/buttons/viewernext.gif (980 bytes ----rwed); only in B System:HTML/buttons/vieweroptions.gif (960 bytes ----rwed); only in B System:HTML/buttons/viewerrescan.gif (974 bytes ----rwed); only in B System:HTML/buttons/viewerwindow.gif (1001 bytes ----rwed); only in B System:HTML/buttons/whatsnew.gif (986 bytes ----rwed); only in B System:HTML/chroniclewindow.html (904 bytes ----rwed); only in B System:HTML/copyright.html (636 bytes ----rwed); only in B System:HTML/disclaimer.html (719 bytes ----rwed); only in B System:HTML/editincludes.html (689 bytes ----rwed); only in B System:HTML/functionwindow.html (1898 bytes ----rwed); only in B System:HTML/future.html (695 bytes ----rwed); only in B System:HTML/groupwindow.html (6684 bytes ----rwed); only in B System:HTML/history.html (291 bytes ----rwed); only in B System:HTML/howdoesitwork.html (892 bytes ----rwed); only in B System:HTML/includewindow.html (664 bytes ----rwed); only in B System:HTML/index.html (480 bytes ----rwed); only in B System:HTML/introduction.html (1594 bytes ----rwed); only in B System:HTML/logos (dir ----rwed); only in B System:HTML/logos/logo_adv.gif (2017 bytes ----rwed); only in B System:HTML/main.html (672 bytes ----rwed); only in B System:HTML/requirements.html (1014 bytes ----rwed); only in B System:HTML/settingswindow.html (2016 bytes ----rwed); only in B System:HTML/sidebar.html (2581 bytes ----rwed); only in B System:HTML/snaps (dir ----rwed); only in B System:HTML/snaps/addingautodoc.gif (2625 bytes ----rwed); only in B System:HTML/snaps/autodocwindow.gif (3086 bytes ----rwed); only in B System:HTML/snaps/chroniclewindow.gif (3851 bytes ----rwed); only in B System:HTML/snaps/editincludes.gif (3156 bytes ----rwed); only in B System:HTML/snaps/functionwindow.gif (4330 bytes ----rwed); only in B System:HTML/snaps/groupoptions.gif (2447 bytes ----rwed); only in B System:HTML/snaps/groupwindow.gif (3539 bytes ----rwed); only in B System:HTML/snaps/includewindow.gif (5786 bytes ----rwed); only in B System:HTML/snaps/settingswindow.gif (4834 bytes ----rwed); only in B System:HTML/snaps/startupwindow.gif (7249 bytes ----rwed); only in B System:HTML/snaps/symbolwindow.gif (5846 bytes ----rwed); only in B System:HTML/snaps/vieweroptions.gif (13667 bytes ----rwed); only in B System:HTML/snaps/viewerwindow.gif (11530 bytes ----rwed); only in B System:HTML/symbolwindow.html (1617 bytes ----rwed); only in B System:HTML/thanks.html (2295 bytes ----rwed); only in B System:HTML/viewerwindow.html (4004 bytes ----rwed); only in B System:HTML/whatsnew.html (1758 bytes ----rwed); only in B System:Libs/autodoc.library (9780 bytes ----rwed); only in B System:Locale/Catalogs/english/AutodocViewerLite.catalog (7038 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07 for (effect), 2026-12-08 for the other Installer 44 functions).

### <a name="dev-misc-advlite20b8-novice"></a>advlite20b8 · Novice

advlite20beta8/Install, InstallerLG 0092bb1. Line 3 is (effect "upper_right" "radial" $FFFFFF $0000FF): (effect) is a function of Installer 44 that Commodore's Installer 43.3 does not have, so it stops there with "Interpreter: Executing non-function in line 3." (on the screen: its log has no line yet) and installs nothing. InstallerLG runs it and the rest of the script and installs (only in B System:AutodocViewer (dir ----rwed); only in B System:AutodocViewer.info (564 bytes ----rw-d); only in B System:autodocviewer.keywords (dir ----rwed); only in B System:autodocviewer.keywords.info (564 bytes ----rw-d); only in B System:autodocviewer.keywords/autodocviewer.keywords (201 bytes ----rwed); only in B System:AutodocViewer/AutodocViewer (111700 bytes ----rwed); only in B System:AutodocViewer/AutodocViewer.info (1629 bytes ----rwed); only in B System:AutodocViewer/Images (dir ----rwed); only in B System:AutodocViewer/Images/AutodocDown.render (518 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocDown.select (514 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocOptions.render (518 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocOptions.select (522 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocUp.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/AutodocUp.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/autodocviewerlogo.iff (22462 bytes ----rwed); only in B System:AutodocViewer/Images/CloneGroup.render (510 bytes ----rwed); only in B System:AutodocViewer/Images/CloneGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteAutodoc.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteAutodoc.select (522 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteGroup.render (508 bytes ----rwed); only in B System:AutodocViewer/Images/DeleteGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/FunctionScanAll.render (510 bytes ----rwed); only in B System:AutodocViewer/Images/FunctionScanAll.Select (516 bytes ----rwed); only in B System:AutodocViewer/Images/GroupDown.render (506 bytes ----rwed); only in B System:AutodocViewer/Images/GroupDown.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/GroupOptions.render (512 bytes ----rwed); only in B System:AutodocViewer/Images/GroupOptions.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/GroupUp.render (506 bytes ----rwed); only in B System:AutodocViewer/Images/GroupUp.select (518 bytes ----rwed); only in B System:AutodocViewer/Images/NewAutodoc.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/NewAutodoc.select (518 bytes ----rwed); only in B System:AutodocViewer/Images/NewGroup.render (514 bytes ----rwed); only in B System:AutodocViewer/Images/NewGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/RenameGroup.render (510 bytes ----rwed); only in B System:AutodocViewer/Images/RenameGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/SortAutodoc.render (514 bytes ----rwed); only in B System:AutodocViewer/Images/SortAutodoc.select (522 bytes ----rwed); only in B System:AutodocViewer/Images/SortGroup.render (512 bytes ----rwed); only in B System:AutodocViewer/Images/SortGroup.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/SymbolDelete.render (506 bytes ----rwed); only in B System:AutodocViewer/Images/SymbolDelete.select (508 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFind.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFind.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFindNext.render (1260 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerFindNext.select (1262 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerOptions.render (516 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerOptions.select (520 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerRescan.render (514 bytes ----rwed); only in B System:AutodocViewer/Images/ViewerRescan.select (520 bytes ----rwed); only in B System:HTML (dir ----rwed); only in B System:HTML/autodocs (dir ----rwed); only in B System:HTML/autodocs/powerpcdoc.lha (34792 bytes ----rwed); only in B System:HTML/autodocs/rtgmasterdoc.lha (20063 bytes ----rwed); only in B System:HTML/autodoctypeos.html (6647 bytes ----rwed); only in B System:HTML/autodocwindow.html (4374 bytes ----rwed); only in B System:HTML/buttons (dir ----rwed); only in B System:HTML/buttons/acknowledgement.gif (1042 bytes ----rwed); only in B System:HTML/buttons/autodocdown.gif (231 bytes ----rwed); only in B System:HTML/buttons/autodocoptions.gif (227 bytes ----rwed); only in B System:HTML/buttons/autodoctypeos.gif (1069 bytes ----rwed); only in B System:HTML/buttons/autodocup.gif (232 bytes ----rwed); only in B System:HTML/buttons/autodocwindow.gif (1031 bytes ----rwed); only in B System:HTML/buttons/chroniclewindow.gif (1035 bytes ----rwed); only in B System:HTML/buttons/clonegroup.gif (202 bytes ----rwed); only in B System:HTML/buttons/copyright.gif (968 bytes ----rwed); only in B System:HTML/buttons/deleteautodoc.gif (221 bytes ----rwed); only in B System:HTML/buttons/deletegroup.gif (206 bytes ----rwed); only in B System:HTML/buttons/disclamier.gif (968 bytes ----rwed); only in B System:HTML/buttons/editincludewindow.gif (1063 bytes ----rwed); only in B System:HTML/buttons/functionscanall.gif (221 bytes ----rwed); only in B System:HTML/buttons/functionwindow.gif (1033 bytes ----rwed); only in B System:HTML/buttons/general.gif (954 bytes ----rwed); only in B System:HTML/buttons/groupdown.gif (205 bytes ----rwed); only in B System:HTML/buttons/groupoptions.gif (201 bytes ----rwed); only in B System:HTML/buttons/groupup.gif (201 bytes ----rwed); only in B System:HTML/buttons/groupwindow.gif (1005 bytes ----rwed); only in B System:HTML/buttons/history.gif (938 bytes ----rwed); only in B System:HTML/buttons/howdoesitwork.gif (1039 bytes ----rwed); only in B System:HTML/buttons/includewindow.gif (1009 bytes ----rwed); only in B System:HTML/buttons/introduction.gif (990 bytes ----rwed); only in B System:HTML/buttons/menutable.gif (978 bytes ----rwed); only in B System:HTML/buttons/newautodoc.gif (233 bytes ----rwed); only in B System:HTML/buttons/newgroup.gif (225 bytes ----rwed); only in B System:HTML/buttons/renamegroup.gif (201 bytes ----rwed); only in B System:HTML/buttons/requirements.gif (1001 bytes ----rwed); only in B System:HTML/buttons/settingswindow.gif (1027 bytes ----rwed); only in B System:HTML/buttons/sortautodoc.gif (203 bytes ----rwed); only in B System:HTML/buttons/sortgroup.gif (194 bytes ----rwed); only in B System:HTML/buttons/symboldelete.gif (994 bytes ----rwed); only in B System:HTML/buttons/symbolwindow.gif (1015 bytes ----rwed); only in B System:HTML/buttons/thefuture.gif (969 bytes ----rwed); only in B System:HTML/buttons/themenus.gif (992 bytes ----rwed); only in B System:HTML/buttons/thewindows.gif (1016 bytes ----rwed); only in B System:HTML/buttons/usersinterest.gif (1025 bytes ----rwed); only in B System:HTML/buttons/viewerfind.gif (970 bytes ----rwed); only in B System:HTML/buttons/viewernext.gif (980 bytes ----rwed); only in B System:HTML/buttons/vieweroptions.gif (960 bytes ----rwed); only in B System:HTML/buttons/viewerrescan.gif (974 bytes ----rwed); only in B System:HTML/buttons/viewerwindow.gif (1001 bytes ----rwed); only in B System:HTML/buttons/whatsnew.gif (986 bytes ----rwed); only in B System:HTML/chroniclewindow.html (904 bytes ----rwed); only in B System:HTML/copyright.html (636 bytes ----rwed); only in B System:HTML/disclaimer.html (719 bytes ----rwed); only in B System:HTML/editincludes.html (689 bytes ----rwed); only in B System:HTML/functionwindow.html (1898 bytes ----rwed); only in B System:HTML/future.html (695 bytes ----rwed); only in B System:HTML/groupwindow.html (6684 bytes ----rwed); only in B System:HTML/history.html (291 bytes ----rwed); only in B System:HTML/howdoesitwork.html (892 bytes ----rwed); only in B System:HTML/includewindow.html (664 bytes ----rwed); only in B System:HTML/index.html (480 bytes ----rwed); only in B System:HTML/introduction.html (1594 bytes ----rwed); only in B System:HTML/logos (dir ----rwed); only in B System:HTML/logos/logo_adv.gif (2017 bytes ----rwed); only in B System:HTML/main.html (672 bytes ----rwed); only in B System:HTML/requirements.html (1014 bytes ----rwed); only in B System:HTML/settingswindow.html (2016 bytes ----rwed); only in B System:HTML/sidebar.html (2581 bytes ----rwed); only in B System:HTML/snaps (dir ----rwed); only in B System:HTML/snaps/addingautodoc.gif (2625 bytes ----rwed); only in B System:HTML/snaps/autodocwindow.gif (3086 bytes ----rwed); only in B System:HTML/snaps/chroniclewindow.gif (3851 bytes ----rwed); only in B System:HTML/snaps/editincludes.gif (3156 bytes ----rwed); only in B System:HTML/snaps/functionwindow.gif (4330 bytes ----rwed); only in B System:HTML/snaps/groupoptions.gif (2447 bytes ----rwed); only in B System:HTML/snaps/groupwindow.gif (3539 bytes ----rwed); only in B System:HTML/snaps/includewindow.gif (5786 bytes ----rwed); only in B System:HTML/snaps/settingswindow.gif (4834 bytes ----rwed); only in B System:HTML/snaps/startupwindow.gif (7249 bytes ----rwed); only in B System:HTML/snaps/symbolwindow.gif (5846 bytes ----rwed); only in B System:HTML/snaps/vieweroptions.gif (13667 bytes ----rwed); only in B System:HTML/snaps/viewerwindow.gif (11530 bytes ----rwed); only in B System:HTML/symbolwindow.html (1617 bytes ----rwed); only in B System:HTML/thanks.html (2295 bytes ----rwed); only in B System:HTML/viewerwindow.html (4004 bytes ----rwed); only in B System:HTML/whatsnew.html (1758 bytes ----rwed); only in B System:Libs/autodoc.library (10092 bytes ----rwed); only in B System:Locale/Catalogs/english/AutodocViewerLite.catalog (7870 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07 for (effect), 2026-12-08 for the other Installer 44 functions).

### <a name="util-misc-afind-novice"></a>afind · Novice

AFind/Install/AFind.install, InstallerLG 40c3fbf. PASS by design. The script wants Installer 44.10: line 466, (if (< @installer-version ...)), stops with its own message, "You have an old version of the program 'Installer'". Commodore's Installer 43.3 stops there and installs nothing; InstallerLG gives @installer-version 44.10 and passes the check, so only it installs System:Tools/AFind (AFind, AddIndex and Prefs, with a drawer icon). With d4ad6bc it then stopped at line 847 with "No such file or directory '//AFind.info'": the archive has no AFind.info for P_CopyArchiveIcon's (source (tackon "/" "/") ...). A script's own check for Installer 44 counts like the Installer 44 functions InstallerLG has (decision 2026-12-08).

### <a name="util-dtype-akfaxx-dt-novice"></a>akFAXX-dt · Novice

akFAXX-Datatype/akDT_Install, InstallerLG e0927c1. Commodore's Installer ran the script with line 32: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-dtype-akgif-dt-novice"></a>akGIF-dt · Novice

akGIF-Datatype/akDT_Install, InstallerLG e0927c1. Commodore's Installer ran the script with line 32: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-dtype-akjfif-dt-novice"></a>akJFIF-dt · Novice

akJFIF-Datatype/akDT_Install, InstallerLG e0927c1. Commodore's Installer ran the script with line 32: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-dtype-akljpg-dt-novice"></a>akLJPG-dt · Novice

akLJPG-Datatype/akDT_Install, InstallerLG 33c19ec. Commodore's Installer ran the script with line 32: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-dtype-aknail-dt-novice"></a>akNAIL-dt · Novice

akNAIL-Datatype/akDT_Install, InstallerLG e0927c1. Commodore's Installer ran the script with line 32: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-dtype-akpng-dt-novice"></a>akPNG-dt · Novice

akPNG-Datatype/akDT_Install, InstallerLG 33c19ec. Commodore's Installer ran the script with line 32: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-dtype-aksgx-dt-novice"></a>akSGX-dt · Novice

akSGX-Datatype/akDT_Install, InstallerLG e0927c1. Commodore's Installer ran the script with line 32: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-dtype-aksvg-dt-novice"></a>akSVG-dt · Novice

akSVG-Datatype/akDT_Install, InstallerLG e0927c1. Commodore's Installer ran the script with line 32: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-dtype-aktiff-dt-novice"></a>akTIFF-dt · Novice

akTIFF-Datatype/akDT_Install, InstallerLG e0927c1. Commodore's Installer ran the script with line 32: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-tcp-amiconnect-novice"></a>amiconnect · Novice

Amiconnect/Install_Amiconnect2, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="gfx-misc-amimdc800-novice"></a>amimdc800 · Novice

Install, InstallerLG 0092bb1. Line 3 is (effect "lower_right" "radial" $00FFFF $0000FF): (effect) is a function of Installer 44 that Commodore's Installer 43.3 does not have, so it stops there with "Interpreter: Executing non-function in line 3." (on the screen: its log has no line yet) and installs nothing. InstallerLG runs it and the rest of the script and installs (only in B System:System/MUI/Libs/mui/ImageButton.mcc (6892 bytes ----rwed); only in B System:System/MUI/Libs/mui/InfoText.mcc (5380 bytes ----rwed); only in B System:System/MUI/Libs/mui/Lamp.mcc (8804 bytes ----rwed); only in B System:System/MUI/Libs/mui/Lamp.mcp (8204 bytes ----rwed); only in B System:System/MUI/Libs/mui/Toolbar.mcp (8936 bytes ----rwed); only in B Work:AmiMDC800 (66148 bytes ----rwed); only in B Work:AmiMDC800.guide (11726 bytes ----rwed); only in B Work:AmiMDC800.guide.info (2176 bytes ----rwed); only in B Work:AmiMDC800.info (2245 bytes ----rw-d); only in B Work:images (dir ----rwed); only in B Work:images/800_bsun.image (262 bytes ----rwed); only in B Work:images/800_buttonsg.image (5202 bytes ----rwed); only in B Work:images/800_buttonsn.image (4522 bytes ----rwed); only in B Work:images/800_cent.image (276 bytes ----rwed); only in B Work:images/800_econ.image (278 bytes ----rwed); only in B Work:images/800_high.image (276 bytes ----rwed); only in B Work:images/800_logo.image (29978 bytes ----rwed); only in B Work:images/800_matr.image (278 bytes ----rwed); only in B Work:images/800_moon.image (278 bytes ----rwed); only in B Work:images/800_wbau.image (392 bytes ----rwed); only in B Work:images/800_wbou.image (274 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07 for (effect), 2026-12-08 for the other Installer 44 functions).

### <a name="util-misc-amindex-novice"></a>amindex · Novice

AmIndex/Install, InstallerLG 7c4dce4. The script copies into System:Locale/Catalogs/ÃeÓtina, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "AmIndex.catalog" in line 75.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Libs/medplayer.library (19928 bytes ----rwed); only in B System:Locale/Catalogs/ÃeÓtina (dir ----rwed); only in B System:Locale/Catalogs/ÃeÓtina/AmIndex.catalog (1342 bytes ----rwed); only in B Work:AmIndex/AmIndex_cz.guide (8683 bytes ----rwed); only in B Work:AmIndex/AmIndex_cz.guide.info (1576 bytes ----rwed); only in B Work:AmIndex/AmIndex_e2.guide (8683 bytes ----rwed); only in B Work:AmIndex/AmIndex_e2.guide.info (1576 bytes ----rwed); only in B Work:AmIndex/AmIndex_eng.guide (7814 bytes ----rwed); only in B Work:AmIndex/AmIndex_eng.guide.info (1576 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-irc-amirc-novice"></a>amirc · Novice

AmIRC_35/Install_AmIRC, InstallerLG 5f12afb. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Bad parameters for copying from drawer in line 346.".

### <a name="comm-irc-amirsay-novice"></a>amirsay · Novice

AmIRSay/Install_AmIRSay, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="dev-c-amis_c-novice"></a>amis_c · Novice

AMIS_C/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-misc-ampop140-novice"></a>ampop140 · Novice

AMIPopUp/INSTALL, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "PrepMail" in line 256.".

### <a name="comm-tcp-amtalk-novice"></a>amtalk · Novice

AmTalk-23/Install_AmTalk-2, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:AmTalk-2" in line 249.".

### <a name="mus-play-aplay222-novice"></a>aplay222 · Novice

APlayer/HDInstall, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="game-wb-arcanoid26-27-novice"></a>arcanoid26-27 · Novice

MAPatch26-%3e27/Patch.install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-wb-arcanoid27-28-novice"></a>arcanoid27-28 · Novice

MAPatch27-%3e28/Patch.install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-wb-arcanoid28-29-novice"></a>arcanoid28-29 · Novice

MAPatch28-%3e29/Patch.install, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dtype-ascii_hdtc-novice"></a>ascii_hdtc · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Datatypes/Misc/Install/Options.info (content 1924 -> 1924 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Datatypes/Misc/Install/Options.info (content 1924 -> 1924 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="comm-tcp-aswpop12a-novice"></a>aswpop12a · Novice

Installer, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AMITCP:aswpop" in line 32.".

### <a name="game-patch-atlantishd-novice"></a>atlantishd · Novice

AtlantisFix/Install_Atlantis, InstallerLG 7c4dce4. Both Installers stop at the same point: the request "Please insert Fate Of Atlantis disk 1 in any drive", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-073404-pkg-commodore and 20261210-073547-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="comm-www-aweb-3-5-08-plugins-novice"></a>aweb-3.5.08-plugins · Novice

aweb-3.5.08-plugins-src-bin/plugins/gif/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-aweb3-5-09_68k_20070721-novice"></a>aweb3.5.09_68k_20070721 · Novice

AWeb_APL/Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "iso-8859-1.charset" in line 276.".

### <a name="comm-www-aweb_os4-novice"></a>aweb_os4 · Novice

AWebPPC/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-awebjfif68030-novice"></a>awebjfif68030 · Novice

awebjfif68030/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-awebjfif68040-novice"></a>awebjfif68040 · Novice

awebjfif68040/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-awebjfif68060-novice"></a>awebjfif68060 · Novice

awebjfif68060/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-aweblastpages-novice"></a>aweblastpages · Novice

AWebLastPages/Install-ALP, InstallerLG 0092bb1. Both end alike with nothing installed.
