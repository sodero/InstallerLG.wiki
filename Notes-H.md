Notes for the [H](H) table.

### <a name="game-shoot-h2_big_data-novice"></a>H2_Big_Data · Novice

installer_data/Data_Installer, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-shoot-h2_big_data-average"></a>H2_Big_Data · Average

installer_data/Data_Installer, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-shoot-h2_big_data-expert"></a>H2_Big_Data · Expert

installer_data/Data_Installer, InstallerLG d130bf7. Both end alike with nothing installed.

### <a name="game-shoot-h2_big_data-explorative"></a>H2_Big_Data · Explorative

installer_data/Data_Installer, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Data/user/config.cfg" in line 23.".

### <a name="game-shoot-h2_big_data-update"></a>H2_Big_Data · Update

installer_data/Data_Installer, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="game-shoot-h2_big_data-pretend"></a>H2_Big_Data · Pretend

installer_data/Data_Installer, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="game-misc-harbiter1-12-update"></a>HArbiter1.12 · Update

HArbiter/Install_HArbiter, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="game-misc-harbiter1-12-pretend"></a>HArbiter1.12 · Pretend

HArbiter/Install_HArbiter, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-boot-hdenv14-novice"></a>HDEnv14 · Novice

HDEnv/Install-HDEnv, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:Env/mui/UNNAMED.1.prefs (90 bytes ----rw-d). Commodore's log ends with "Interpreter: Executing non-function in line 135.". Cause: both stop at line 135, where (newnam "Startup-sequence.bak") is a typo for (newname ...): Commodore's Installer 43.3 with "Executing non-function", InstallerLG with "Undefined function 'newnam'". The one difference is MUI's prefs file UNNAMED.1.prefs, which InstallerLG, a MUI program, writes to ENV:mui, where the test machine knows it and doesn't count it. Here the script has just moved ENV: to System:Env (lines 84-110, (makeassign "ENV" env)), so the file shows up there. Counted as PASS (the user's decision, 2026-12-09).

### <a name="util-boot-hdenv14-average"></a>HDEnv14 · Average

HDEnv/Install-HDEnv, InstallerLG c7cbab5. The one difference: only in B System:Env/mui/INSTALLERLG.1.prefs (90 bytes), InstallerLG's MUI settings file (named INSTALLERLG since PR #95), which shows up in System:Env because the script moves ENV: to the disk. As at Novice (2026-12-09, then UNNAMED.1.prefs). PASS set by the user 2026-12-18 (issue #103: "It's a PASS").

### <a name="util-boot-hdenv14-expert"></a>HDEnv14 · Expert

HDEnv/Install-HDEnv, InstallerLG d130bf7. Both finish (rc 0). The one difference: only in B System:Env/mui/INSTALLERLG.1.prefs (90 bytes), InstallerLG's MUI settings file, which shows up in System:Env because the script moves ENV: to the disk; Commodore's log ends with "Interpreter: Executing non-function in line 135." (the script's (newnam) typo). The same difference as at Average, which the user counted as PASS (issue #103). PASS under the rule that carries such a result to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-boot-hdenv14-update"></a>HDEnv14 · Update

HDEnv/Install-HDEnv, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="util-boot-hdenv14-pretend"></a>HDEnv14 · Pretend

HDEnv/Install-HDEnv, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 135.".

### <a name="mus-misc-hdfreq38_092-update"></a>HDFreQ38_092 · Update

HD_Freq/English, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="mus-misc-hdfreq38_092-pretend"></a>HDFreQ38_092 · Pretend

HD_Freq/English, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="mus-edit-hd-rec-novice"></a>HD-Rec · Novice

HD-Rec_Install/HD-Rec.Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the Software Failure of Tools/RecoverEBit (error 8000000B), a program the script runs, which crashes in both runs. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-175558-pkg-commodore and 20261210-175801-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="mus-edit-hd-rec-average"></a>HD-Rec · Average

Both time out at the same point: the recovery tool the script runs while it copies crashes (Software Failure) on both, with the same disk state. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="mus-edit-hd-rec-expert"></a>HD-Rec · Expert

Both time out at the same point: a program the package starts (Tools/RecoverEBit) fails with a Software Failure requester while the script copies HD-Rec.readme, and neither has changed the disks. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="mus-edit-hd-rec-explorative"></a>HD-Rec · Explorative

Both time out at the same point: while the first file is copied, a program the package ran crashes (Software Failure) on both sides, and the disks are the same. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="mus-edit-hd-rec-pretend"></a>HD-Rec · Pretend

HD-Rec_Install/HD-Rec.Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="game-2play-hf1-novice"></a>HF1 · Novice

Install-HF, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HF1:" in line 11.".

### <a name="game-2play-hf1-average"></a>HF1 · Average

Install-HF, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="game-2play-hf1-expert"></a>HF1 · Expert

Install-HF, InstallerLG d130bf7. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HF1:" in line 11.".

### <a name="game-2play-hf1-explorative"></a>HF1 · Explorative

Install-HF, InstallerLG 6dcc600. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HF1:" in line 11.". The rig cancelled the request for volume "HF1" in both runs.

### <a name="game-2play-hf1-update"></a>HF1 · Update

Install-HF, InstallerLG dfc324e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HF1:" in line 11.". The rig cancelled the request for volume "HF1" in both runs.

### <a name="game-2play-hf1-pretend"></a>HF1 · Pretend

Install-HF, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HF1:" in line 11.". The rig cancelled the request for volume "HF1" in both runs.

### <a name="disk-misc-hfm2_2-average"></a>HFM2_2 · Average

HFMounter2_2/Install_HFM, InstallerLG c7cbab5. Commodore's Installer 44.10 stops at line 391, "COPYFILES: Couldn't copy file HFM.guide": the destination (tackon "locale:help/deutsch/" "") ends in / and does not exist. InstallerLG makes the drawer, copies the guide and runs the lines after it, so only in B: System:Locale/Help/deutsch with HFM.guide and its icon, the user-startup lines and the FMS: assign. The rest are icons named .info only in A (System:C/.info, System:Storage/DOSDrivers/.info) against System:C.info in B (the .info decision of 2026-12-14). Missing-drawer decision of 2026-12-07. PASS set by the user 2026-12-18 (issue #103: "It's a PASS").

### <a name="disk-misc-hfm2_2-expert"></a>HFM2_2 · Expert

HFMounter2_2/Install_HFM, InstallerLG d130bf7. Commodore's Installer 44.10 stops at line 391, "COPYFILES: Couldn't copy file HFM.guide": the destination (tackon "locale:help/deutsch/" "") does not exist. InstallerLG makes the drawer, copies the guide and runs the lines after it, so only in B: System:Locale/Help/deutsch with HFM.guide and its icon, the user-startup lines and the FMS: assign; and icons named .info only in A (System:C/.info, System:Storage/DOSDrivers/.info) against System:C.info in B. The same differences as at Average, which the user counted as PASS (issue #103). PASS under the rule that carries such a result to the other levels (the user, 2026-12-18, issue #104).

### <a name="disk-misc-hfm2_2-explorative"></a>HFM2_2 · Explorative

HFMounter2_2/Install_HFM, InstallerLG 1ba562e. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Explore/.info; Work:.info; Work:Explore Dir/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in B System:Explore.info (2811 bytes ----rwed); only in A System:Explore/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed); only in B Work:Explore Dir.info (2811 bytes ----rwed); only in A Work:Explore Dir/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="disk-misc-hfm2_2-update"></a>HFM2_2 · Update

HFMounter2_2/Install_HFM, InstallerLG dfc324e. Commodore's Installer 44.10 stops at line 391, "COPYFILES: Couldn't copy file HFM.guide": the destination (tackon "locale:help/deutsch/" "") does not exist. InstallerLG makes the drawer, copies the guide and runs the lines after it, so only in B: System:Locale/Help/deutsch with HFM.guide and its icon, and the user-startup lines; and System:C.info in B, the drawer's own icon where Commodore's Installer names one System:C/.info (here already left by the base install, so in both). The same differences as at Average, which the user counted as PASS (issue #103). PASS under the rule that carries such a result to the other levels (the user, 2026-12-18, issue #104).

### <a name="game-wb-hit1_0-novice"></a>HIT1_0 · Novice

HangInThere!/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Games:HangInThere!" in line 19.".

### <a name="game-wb-hit1_0-average"></a>HIT1_0 · Average

HangInThere!/Install, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="game-wb-hit1_0-expert"></a>HIT1_0 · Expert

HangInThere!/Install, InstallerLG d130bf7. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Games:HangInThere!" in line 19.".

### <a name="game-wb-hit1_0-update"></a>HIT1_0 · Update

HangInThere!/Install, InstallerLG dfc324e. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Games:HangInThere!" in line 19.". The rig cancelled the request for volume "Games" in both runs.

### <a name="game-wb-hit1_0-pretend"></a>HIT1_0 · Pretend

HangInThere!/Install, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Games:HangInThere!/Fonts/" in line 40.". The rig cancelled the request for volume "Games" in both runs.

### <a name="util-misc-hjsplit_gui-update"></a>HJSplit_GUI · Update

HJSplit/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="util-misc-hjsplit_gui-pretend"></a>HJSplit_GUI · Pretend

HJSplit/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="comm-www-hlhandler110-novice"></a>HLHandler110 · Novice

Installer, InstallerLG e90b872. Both end alike with nothing installed.

### <a name="comm-www-hlhandler110-average"></a>HLHandler110 · Average

Installer, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="comm-www-hlhandler110-expert"></a>HLHandler110 · Expert

Installer, InstallerLG d130bf7. Both end alike with nothing installed.

### <a name="comm-www-hlhandler110-explorative"></a>HLHandler110 · Explorative

Installer, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-www-hlhandler110-update"></a>HLHandler110 · Update

Installer, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="comm-www-hlhandler110-pretend"></a>HLHandler110 · Pretend

Installer, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="comm-maxs-hmax200e-novice"></a>HMAX200e · Novice

HYDRA/Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:FileAreas" in line 77.".

### <a name="comm-maxs-hmax200e-average"></a>HMAX200e · Average

HYDRA/Install, InstallerLG c7cbab5. Both end alike and leave the same results.

### <a name="comm-maxs-hmax200e-expert"></a>HMAX200e · Expert

HYDRA/Install, InstallerLG d130bf7. Both end alike and leave the same results. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:FileAreas" in line 77.".

### <a name="comm-maxs-hmax200e-explorative"></a>HMAX200e · Explorative

HYDRA/Install, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:FileAreas" in line 77.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-maxs-hmax200e-update"></a>HMAX200e · Update

HYDRA/Install, InstallerLG dfc324e. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:FileAreas" in line 77.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-maxs-hmax200e-pretend"></a>HMAX200e · Pretend

HYDRA/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-hint-hp-cheat-novice"></a>HP-Cheat · Novice

HP-Cheat, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "SD" in line 54.".

### <a name="game-hint-hp-cheat-expert"></a>HP-Cheat · Expert

HP-Cheat, InstallerLG d130bf7. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "SD" in line 54.".

### <a name="game-hint-hp-cheat-update"></a>HP-Cheat · Update

HP-Cheat, InstallerLG dfc324e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "SD" in line 54.". The rig cancelled the request for volume "Holly_A" in both runs.

### <a name="game-hint-hp-cheat-pretend"></a>HP-Cheat · Pretend

HP-Cheat, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="text-print-hp_control_ita-update"></a>HP_Control_ita · Update

hp_control_italiano/INSTALLA, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="text-print-hp_control_ita-pretend"></a>HP_Control_ita · Pretend

hp_control_italiano/INSTALLA, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-edit-hqmm-update"></a>HQMM · Update

HQMM/Install_with_Installer, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="game-edit-hqmm-pretend"></a>HQMM · Pretend

HQMM/Install_with_Installer, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff959-hqmm-update"></a>HQMM-ff959 · Update

HQMM/Install_HQMM, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff959-hqmm-pretend"></a>HQMM-ff959 · Pretend

HQMM/Install_HQMM, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff999-hqmm-update"></a>HQMM-ff999 · Update

HQMM/Install_with_Installer, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff999-hqmm-pretend"></a>HQMM-ff999 · Pretend

HQMM/Install_with_Installer, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="util-libs-hsmathlibs_040-explorative"></a>HSMathLibs_040 · Explorative

HSMathLibs_040/HSML-Installer, InstallerLG ce697ad. Commodore's Installer 44.10 finishes (rc 0); InstallerLG ends with Amiga rc . Commodore's log ends with "GETSUM: Problem with file "S:HSMathLibs" in line 286.". Both stop at line 286, where (getsum "S:HSMathLibs") reads a file the seeded answers did not make (Commodore's Installer 44.10: "GETSUM: Problem with file "S:HSMathLibs" in line 286."; InstallerLG: "Could not read from file"), and neither changes the disk. The FAIL was the rig's: it stopped FS-UAE between the Amiga making Rig:rc and writing the code into it, and read InstallerLG's rc as empty; fixed in the rig the same day (it waits for a file that is not empty). Counted as PASS: both stop at the same point (the user, 2026-12-13).

### <a name="util-libs-hsmathlibs_040-update"></a>HSMathLibs_040 · Update

HSMathLibs_040/HSML-Installer, InstallerLG 884c3e9. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Libs/HSML-BAK/C (dir ----rwed); only in B System:Libs/HSML-BAK/C/mathffp-Patch (1656 bytes ----rwed); only in B System:Libs/HSML-BAK/C/mathieeesingbas-Patch (1092 bytes ----rwed); only in B System:Libs/HSML-BAK/ENVARC (dir ----rwed); only in B System:Libs/HSML-BAK/ENVARC/HSML-bakdir (5 bytes ----rwed); only in B System:Libs/HSML-BAK/ENVARC/HSML-mathffp (1 bytes ----rwed); only in B System:Libs/HSML-BAK/ENVARC/HSML-mathieeesingbas (1 bytes ----rwed); changed System:Libs/HSML-BAK/Libs/mathieeedoubbas.library (content 3612 -> 1660 bytes); changed System:Libs/HSML-BAK/Libs/mathieeedoubtrans.library (content 9088 -> 17132 bytes); changed System:Libs/HSML-BAK/Libs/mathieeesingtrans.library (content 6844 -> 16628 bytes); and 3 more. Cause: on the tree the base install left, whose math libraries need an FPU the test machine (a 68030) lacks, Commodore's Installer 44.10 cannot open its own libraries ("Can't open needed libraries.", runs' screens) and changes nothing; InstallerLG needs no math library (#215) and runs the script, which backs up the libraries it replaces into LIBS:HSML-BAK, now the installed HSML ones over the earlier backup of the originals. PASS under the rule of issue #223 (the user, 2026-12-22: "pass with a note").

### <a name="util-libs-hsmathlibs_060-update"></a>HSMathLibs_060 · Update

HSMathLibs_060/HSML-Installer, InstallerLG 884c3e9. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Libs/HSML-BAK/C (dir ----rwed); only in B System:Libs/HSML-BAK/C/mathffp-Patch (1656 bytes ----rwed); only in B System:Libs/HSML-BAK/C/mathieeesingbas-Patch (684 bytes ----rwed); only in B System:Libs/HSML-BAK/ENVARC (dir ----rwed); only in B System:Libs/HSML-BAK/ENVARC/HSML-bakdir (5 bytes ----rwed); only in B System:Libs/HSML-BAK/ENVARC/HSML-mathffp (1 bytes ----rwed); only in B System:Libs/HSML-BAK/ENVARC/HSML-mathieeesingbas (1 bytes ----rwed); changed System:Libs/HSML-BAK/Libs/mathieeedoubbas.library (content 3612 -> 1048 bytes); changed System:Libs/HSML-BAK/Libs/mathieeedoubtrans.library (content 9088 -> 16728 bytes); changed System:Libs/HSML-BAK/Libs/mathieeesingtrans.library (content 6844 -> 16160 bytes); and 3 more. Cause, as HSMathLibs_040: on the tree the base install left, whose math libraries need an FPU the test machine (a 68030) lacks, Commodore's Installer 44.10 cannot open its own libraries ("Can't open needed libraries.", its one OK click) and changes nothing; InstallerLG needs no math library (#215) and runs the script, which backs up the libraries it replaces into LIBS:HSML-BAK, now the installed HSML ones over the earlier backup of the originals. PASS under the rule of issue #223 (the user, 2026-12-22: "pass with a note").

### <a name="util-libs-hsmathlibs_881-update"></a>HSMathLibs_881 · Update

HSMathLibs_881/HSML-Installer, InstallerLG 884c3e9. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Libs/HSML-BAK/C (dir ----rwed); only in B System:Libs/HSML-BAK/C/mathffp-Patch (1660 bytes ----rwed); only in B System:Libs/HSML-BAK/C/mathieeesingbas-Patch (1092 bytes ----rwed); only in B System:Libs/HSML-BAK/ENVARC (dir ----rwed); only in B System:Libs/HSML-BAK/ENVARC/HSML-bakdir (5 bytes ----rwed); only in B System:Libs/HSML-BAK/ENVARC/HSML-mathffp (1 bytes ----rwed); only in B System:Libs/HSML-BAK/ENVARC/HSML-mathieeesingbas (1 bytes ----rwed); changed System:Libs/HSML-BAK/Libs/mathieeedoubbas.library (content 3612 -> 1648 bytes); changed System:Libs/HSML-BAK/Libs/mathieeedoubtrans.library (content 9088 -> 1240 bytes); changed System:Libs/HSML-BAK/Libs/mathieeesingtrans.library (content 6844 -> 980 bytes); and 3 more. Cause, as HSMathLibs_040: on the tree the base install left, whose math libraries need an FPU the test machine (a 68030) lacks, Commodore's Installer 44.10 cannot open its own libraries ("Can't open needed libraries.", its one OK click) and changes nothing; InstallerLG needs no math library (#215) and runs the script, which backs up the libraries it replaces into LIBS:HSML-BAK, now the installed HSML ones over the earlier backup of the originals. PASS under the rule of issue #223 (the user, 2026-12-22: "pass with a note").

### <a name="text-hyper-html-heaven-average"></a>HTML-Heaven · Average

HTML-Heaven/Install, InstallerLG c7cbab5. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:S/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:S/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-hyper-html-heaven-expert"></a>HTML-Heaven · Expert

HTML-Heaven/Install, InstallerLG d130bf7. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:S/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:S/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-hyper-html-heaven-explorative"></a>HTML-Heaven · Explorative

HTML-Heaven/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:S/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:S/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-hyper-html-heaven-update"></a>HTML-Heaven · Update

HTML-Heaven/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="text-hyper-html-heaven-pretend"></a>HTML-Heaven · Pretend

HTML-Heaven/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:HTML-Heaven/ARexx/HTML-AME.rexx" in line 153.".

### <a name="text-hyper-htmledit-update"></a>HTMLEdit · Update

HTMLEdit/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="text-hyper-htmlgrad1_0-update"></a>HTMLGrad1_0 · Update

HTMLGrad/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="text-hyper-htmlgrad1_0-pretend"></a>HTMLGrad1_0 · Pretend

HTMLGrad/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "ENVARC:HTMLGrad" in line 109.".

### <a name="comm-mail-htmlread-novice"></a>HTMLread · Novice

HTMLreadINSTALL/Install, InstallerLG de3896e. Commodore's Installer ran the script with line 7: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "UnInstall" in line 114.".

### <a name="comm-mail-htmlread-average"></a>HTMLread · Average

HTMLreadINSTALL/Install, InstallerLG c7cbab5. Commodore's Installer ran the script with line 7: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-mail-htmlread-expert"></a>HTMLread · Expert

HTMLreadINSTALL/Install, InstallerLG d130bf7. Commodore's Installer ran the script with line 7: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "UnInstall" in line 114.".

### <a name="comm-mail-htmlread-explorative"></a>HTMLread · Explorative

HTMLreadINSTALL/Install, InstallerLG ce697ad. Commodore's Installer ran the script with line 7: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "UnInstall" in line 114.". The rig cancelled the request for volume "YAM" in both runs.

### <a name="comm-mail-htmlread-update"></a>HTMLread · Update

HTMLreadINSTALL/Install, InstallerLG dfc324e. Commodore's Installer ran the script with line 7: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "UnInstall" in line 114.". The rig cancelled the request for volume "YAM" in both runs.

### <a name="comm-mail-htmlread-pretend"></a>HTMLread · Pretend

HTMLreadINSTALL/Install, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 7: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Line 6 of the script is (set @pretend 0). The rig picked "Pretend" on both options pages: Commodore's Installer 44.10 keeps the dry run, InstallerLG honours the set and installs for real (changed System:Libs/reqtools.library (content 46148 -> 43628 bytes); only in B System:Libs/rexxreqtools.library (11664 bytes ----rwed)). Commodore's log ends with "COPYFILES: Couldn't copy file "UnInstall" in line 114.". PASS under the rule for a script that sets @pretend, which InstallerLG honours (the user, 2026-12-09, quip7e: "No, we shall honour @pretend").

### <a name="comm-www-httpresume_pol-novice"></a>HTTPResume_Pol · Novice

httpresume1.9pl/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "HTTPResume.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/HTTPResume.catalog (4598 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-www-httpresume_pol-average"></a>HTTPResume_Pol · Average

httpresume1.9pl/Install, InstallerLG c7cbab5. The script copies into System:Locale/Catalogs/Polski, which the rig does not have. Commodore's Installer 44.10 neither creates nor copies into them, with no error, and ends; InstallerLG creates them and installs there. Those drawers and what is in them are all that differ (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/HTTPResume.catalog (4598 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's rule of 2026-12-07, which holds when Commodore's says nothing too: AF-ArTKanoidSkin, 2026-12-14).

### <a name="comm-www-httpresume_pol-expert"></a>HTTPResume_Pol · Expert

httpresume1.9pl/Install, InstallerLG d130bf7. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "HTTPResume.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/HTTPResume.catalog (4598 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-www-httpresume_pol-explorative"></a>HTTPResume_Pol · Explorative

httpresume1.9pl/Install, InstallerLG ce697ad. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "HTTPResume.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/HTTPResume.catalog (4598 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-www-httpresume_pol-update"></a>HTTPResume_Pol · Update

httpresume1.9pl/Install, InstallerLG dfc324e. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "HTTPResume.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/HTTPResume.catalog (4598 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-www-httpresume_pol-pretend"></a>HTTPResume_Pol · Pretend

httpresume1.9pl/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-www-httx-novice"></a>HTTX · Novice

httx/Install-AWebHTTXPlugin, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-httx-average"></a>HTTX · Average

httx/Install-AWebHTTXPlugin, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="comm-www-httx-expert"></a>HTTX · Expert

httx/Install-AWebHTTXPlugin, InstallerLG d130bf7. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-httx-explorative"></a>HTTX · Explorative

httx/Install-AWebHTTXPlugin, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-www-httx-update"></a>HTTX · Update

httx/Install-AWebHTTXPlugin, InstallerLG dfc324e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-www-httx-pretend"></a>HTTX · Pretend

httx/Install-AWebHTTXPlugin, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="dev-hwood-hwp_ahx-update"></a>HWP_AHX · Update

AHX_Plugin/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_ahx-pretend"></a>HWP_AHX · Pretend

AHX_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_aiff-update"></a>HWP_AIFF · Update

AIFF_Plugin/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_aiff-pretend"></a>HWP_AIFF · Pretend

AIFF_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_apng-update"></a>HWP_APNG · Update

APNG_Plugin/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_apng-pretend"></a>HWP_APNG · Pretend

APNG_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_avcodec-update"></a>HWP_AVCodec · Update

AVCodec/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_avcodec-pretend"></a>HWP_AVCodec · Pretend

AVCodec/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hwp_avcodec_1-5-update"></a>HWP_AVCodec_1.5 · Update

AVCodec_Plugin/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="hwp_avcodec_1-5-pretend"></a>HWP_AVCodec_1.5 · Pretend

AVCodec_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_digibooster-update"></a>HWP_DigiBooster · Update

DigiBooster_Plugin/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_digibooster-pretend"></a>HWP_DigiBooster · Pretend

DigiBooster_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_flic-update"></a>HWP_FLIC · Update

FLIC_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_flic-pretend"></a>HWP_FLIC · Pretend

FLIC_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_flicanim-update"></a>HWP_FLICAnim · Update

FLICAnim_Plugin/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_flicanim-pretend"></a>HWP_FLICAnim · Pretend

FLICAnim_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_glgalore-update"></a>HWP_GLGalore · Update

GLGalore/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_glgalore-pretend"></a>HWP_GLGalore · Pretend

GLGalore/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_httpstreamer-update"></a>HWP_HTTPStreamer · Update

HTTPStreamer/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_httpstreamer-pretend"></a>HWP_HTTPStreamer · Pretend

HTTPStreamer/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_iconic-update"></a>HWP_Iconic · Update

Iconic/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_iconic-pretend"></a>HWP_Iconic · Pretend

Iconic/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_jpeg2000-update"></a>HWP_JPEG2000 · Update

JPEG2000_Plugin/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_jpeg2000-pretend"></a>HWP_JPEG2000 · Pretend

JPEG2000_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_mp3enc-update"></a>HWP_MP3Enc · Update

MP3Enc/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_mp3enc-pretend"></a>HWP_MP3Enc · Pretend

MP3Enc/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_muiroyale-update"></a>HWP_MUIRoyale · Update

MUIRoyale/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_muiroyale-pretend"></a>HWP_MUIRoyale · Pretend

MUIRoyale/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_malibu-update"></a>HWP_Malibu · Update

Malibu/Install, InstallerLG dfc324e. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_malibu-pretend"></a>HWP_Malibu · Pretend

Malibu/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_moviesetter-update"></a>HWP_MovieSetter · Update

MovieSetter_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_moviesetter-pretend"></a>HWP_MovieSetter · Pretend

MovieSetter_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_oggtheora-update"></a>HWP_OggTheora · Update

OggTheora_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_oggtheora-pretend"></a>HWP_OggTheora · Pretend

OggTheora_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_oggvorbis-update"></a>HWP_OggVorbis · Update

OggVorbis_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_oggvorbis-pretend"></a>HWP_OggVorbis · Pretend

OggVorbis_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_pcx-update"></a>HWP_PCX · Update

PCX_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_pcx-pretend"></a>HWP_PCX · Pretend

PCX_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_pdf-update"></a>HWP_PDF · Update

PDF_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_pdf-pretend"></a>HWP_PDF · Pretend

PDF_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_pangomonium-update"></a>HWP_Pangomonium · Update

Pangomonium/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_pangomonium-pretend"></a>HWP_Pangomonium · Pretend

Pangomonium/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_plananarama-update"></a>HWP_Plananarama · Update

Plananarama/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_plananarama-pretend"></a>HWP_Plananarama · Pretend

Plananarama/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_polybios-update"></a>HWP_Polybios · Update

Polybios/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_polybios-pretend"></a>HWP_Polybios · Pretend

Polybios/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_rapagui-update"></a>HWP_RapaGUI · Update

RapaGUI/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_rapagui-pretend"></a>HWP_RapaGUI · Pretend

RapaGUI/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hwp_rapagui_2-1-update"></a>HWP_RapaGUI_2.1 · Update

RapaGUI/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="hwp_rapagui_2-1-pretend"></a>HWP_RapaGUI_2.1 · Pretend

RapaGUI/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hwp_rapagui_2-2-update"></a>HWP_RapaGUI_2.2 · Update

RapaGUI/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="hwp_rapagui_2-2-pretend"></a>HWP_RapaGUI_2.2 · Pretend

RapaGUI/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_rebelsdl-update"></a>HWP_RebelSDL · Update

RebelSDL/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_rebelsdl-pretend"></a>HWP_RebelSDL · Pretend

RebelSDL/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_sid-update"></a>HWP_SID · Update

SID/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_sid-pretend"></a>HWP_SID · Pretend

SID/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_sqlite3-update"></a>HWP_SQLite3 · Update

SQLite3_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_sqlite3-pretend"></a>HWP_SQLite3 · Pretend

SQLite3_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_svg-update"></a>HWP_SVG · Update

SVG_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_svg-pretend"></a>HWP_SVG · Pretend

SVG_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_svgimage-update"></a>HWP_SVGImage · Update

SVGImage_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_svgimage-pretend"></a>HWP_SVGImage · Pretend

SVGImage_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_soundfx-update"></a>HWP_SoundFX · Update

SoundFX_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_soundfx-pretend"></a>HWP_SoundFX · Pretend

SoundFX_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_tiff-update"></a>HWP_TIFF · Update

TIFF_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_tiff-pretend"></a>HWP_TIFF · Pretend

TIFF_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_vectorgfx-update"></a>HWP_VectorGfx · Update

VectorGfx_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_vectorgfx-pretend"></a>HWP_VectorGfx · Pretend

VectorGfx_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hwp_vectorgfx_12-update"></a>HWP_VectorGfx_12 · Update

Vectorgraphics_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="hwp_vectorgfx_12-pretend"></a>HWP_VectorGfx_12 · Pretend

Vectorgraphics_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_xad-update"></a>HWP_XAD · Update

XAD_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_xad-pretend"></a>HWP_XAD · Pretend

XAD_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_xlsx-update"></a>HWP_XLSX · Update

XLSX_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_xlsx-pretend"></a>HWP_XLSX · Pretend

XLSX_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_xml-update"></a>HWP_XML · Update

XML_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_xml-pretend"></a>HWP_XML · Pretend

XML_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_xmp-update"></a>HWP_XMP · Update

XMP_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_xmp-pretend"></a>HWP_XMP · Pretend

XMP_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hwp_xmp_10-update"></a>HWP_XMP_10 · Update

XMP_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="hwp_xmp_10-pretend"></a>HWP_XMP_10 · Pretend

XMP_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_yafa-update"></a>HWP_YAFA · Update

YAFA_Plugin/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_yafa-pretend"></a>HWP_YAFA · Pretend

YAFA_Plugin/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_zip-update"></a>HWP_ZIP · Update

ZIP/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_zip-pretend"></a>HWP_ZIP · Pretend

ZIP/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_htex-update"></a>HWP_hTeX · Update

hTeX/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_htex-pretend"></a>HWP_hTeX · Pretend

hTeX/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_hurl-update"></a>HWP_hURL · Update

hURL/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-hwood-hwp_hurl-pretend"></a>HWP_hURL · Pretend

hURL/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hwp_hurl_10-update"></a>HWP_hURL_10 · Update

hURL/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="hwp_hurl_10-pretend"></a>HWP_hURL_10 · Pretend

hURL/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hwp_hurl_11-update"></a>HWP_hURL_11 · Update

hURL/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="hwp_hurl_11-pretend"></a>HWP_hURL_11 · Pretend

hURL/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hwp_hurl_2-0-update"></a>HWP_hURL_2.0 · Update

hURL/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="hwp_hurl_2-0-pretend"></a>HWP_hURL_2.0 · Pretend

hURL/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-cdity-happydt-update"></a>HappyDT · Update

HappyDT/Install/HappyDT Install, InstallerLG 6482449. Both end alike with nothing installed. The rig cancelled the request for a volume in both runs.

### <a name="whdload-de-games-harlequin-novice"></a>Harlequin · Novice

Harlequin Install/Install, InstallerLG e25a985. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-harlequin-average"></a>Harlequin · Average

Harlequin Install/Install, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-harlequin-expert"></a>Harlequin · Expert

Harlequin Install/Install, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-harlequin-explorative"></a>Harlequin · Explorative

Harlequin Install/Install, InstallerLG b69c34a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-harlequin-update"></a>Harlequin · Update

Harlequin Install/Install, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-harlequin-pretend"></a>Harlequin · Pretend

Harlequin Install/Install, InstallerLG b69c34a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-patch-hd_lion_v_m-novice"></a>Hd_Lion_V_M · Novice

LionKingAGA/Lion King Install, InstallerLG e90b872. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "hf1:" in line 63.".

### <a name="game-patch-hd_lion_v_m-average"></a>Hd_Lion_V_M · Average

LionKingAGA/Lion King Install, InstallerLG c7cbab5. Both end alike and leave the same results.

### <a name="game-patch-hd_lion_v_m-expert"></a>Hd_Lion_V_M · Expert

LionKingAGA/Lion King Install, InstallerLG d130bf7. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "hf1:" in line 63.".

### <a name="game-patch-hd_lion_v_m-explorative"></a>Hd_Lion_V_M · Explorative

LionKingAGA/Lion King Install, InstallerLG f42facb. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "hf1:" in line 63.". The rig cancelled the request for volume "hf1" in both runs.

### <a name="game-patch-hd_lion_v_m-update"></a>Hd_Lion_V_M · Update

LionKingAGA/Lion King Install, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "hf1:" in line 63.". The rig cancelled the request for volume "hf1" in both runs.

### <a name="game-patch-hd_lion_v_m-pretend"></a>Hd_Lion_V_M · Pretend

LionKingAGA/Lion King Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "hf1:" in line 63.". The rig cancelled the request for volume "hf1" in both runs.

### <a name="game-misc-headquarters-explorative"></a>Headquarters · Explorative

Headquarters/Install, InstallerLG f42facb. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "AffilNames" in line 23.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Explore/gadutil.library (13420 bytes ----rwed); only in B System:Explore/powerpacker.library (5864 bytes ----rwed); only in B System:Explore/reqtools.library (45384 bytes ----rwed); only in B System:Explore/spobjects (dir ----rwed); only in B System:Explore/spobjects/8SVX.spobject (6432 bytes ----rwed); only in B System:Explore/spobjects/JAM.spobject (6840 bytes ----rwed); only in B System:Explore/spobjects/MED.spobject (3428 bytes ----rwed); only in B System:Explore/spobjects/SoundDT.spobject (4752 bytes ----rwed); only in B System:Explore/spobjects/SPO.spobject (5840 bytes ----rwed); only in B System:Explore/spobjects/ST.spobject (9568 bytes ----rwed); and 1152 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="game-misc-headquarters-pretend"></a>Headquarters · Pretend

Headquarters/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="text-hyper-heddley11-update"></a>Heddley11 · Update

Heddley/Install-Heddley, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="text-hyper-heddley11-pretend"></a>Heddley11 · Pretend

Heddley/Install-Heddley, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-irc-henry-update"></a>Henry · Update

Henry/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="comm-irc-henry-pretend"></a>Henry · Pretend

Henry/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-cdity-herald-novice"></a>Herald · Novice

Herald/Install, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed RAM:T/Notification.log (content 394 -> 394 bytes). Cause: the only difference is RAM:T/Notification.log, a file the script does not write (same size, other content), so not a difference between the installers. Counted as PASS (the user's decision, 2026-12-09).

### <a name="util-cdity-herald-average"></a>Herald · Average

Herald/Install, InstallerLG c7cbab5. The one difference: changed RAM:T/Notification.log (394 bytes both), a log Herald's own program writes; only the times differ. As at Novice (2026-12-09). PASS set by the user 2026-12-18 (issue #103: "It's a PASS").

### <a name="util-cdity-herald-expert"></a>Herald · Expert

Herald/Install, InstallerLG d130bf7. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed RAM:T/Notification.log (content 394 -> 394 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-cdity-herald-update"></a>Herald · Update

Herald/Install, InstallerLG eb6cb8d. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed RAM:T/Notification.log (content 394 -> 394 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-cdity-herald-pretend"></a>Herald · Pretend

Herald/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-misc-hexsee-novice"></a>HexSee · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed Work:HexSee/HexSee.guide.info (content 468 -> 464 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="util-misc-hexsee-update"></a>HexSee · Update

HexSee/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="util-misc-hexsee-pretend"></a>HexSee · Pretend

HexSee/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-misc-hexsee_os4-novice"></a>HexSee_OS4 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed Work:HexSee/HexSee.guide.info (content 1928 -> 1924 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="util-misc-hexsee_os4-update"></a>HexSee_OS4 · Update

HexSee/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="util-misc-hexsee_os4-pretend"></a>HexSee_OS4 · Pretend

HexSee/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="game-board-hexagonii-update"></a>HexagonII · Update

TRC/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-board-hexagonii-pretend"></a>HexagonII · Pretend

TRC/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hisoft-basic-v2-00-novice"></a>HiSoft BASIC v2.00 · Novice

Install_HiSoft_Basic_2, InstallerLG e467770. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 51.": the script sets variables of its own named with @ (@a@, @aa, @ac, @ad, @ae and 67 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Libs/hbasic2.library (53508 bytes ----r-ed); only in B System:Prefs/Env-Archive/HBasic (dir ----rwed); only in B System:Prefs/Env-Archive/HBasic.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bas.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bh.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_opts.info (598 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_prefs.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_project.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_tool.info (478 bytes ----rw-d); changed System:S/user-startup (content 896 -> 1035 bytes); and 431 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="hisoft-basic-v2-00-average"></a>HiSoft BASIC v2.00 · Average

Install_HiSoft_Basic_2, InstallerLG c7cbab5. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 51.": the script sets variables of its own named with @ (@a@, @aa, @ac, @ad, @ae and 67 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Libs/hbasic2.library (53508 bytes ----r-ed); only in B System:Prefs/Env-Archive/HBasic (dir ----rwed); only in B System:Prefs/Env-Archive/HBasic.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bas.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bh.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_opts.info (598 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_prefs.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_project.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_tool.info (478 bytes ----rw-d); changed System:S/user-startup (content 896 -> 1035 bytes); and 431 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="hisoft-basic-v2-00-expert"></a>HiSoft BASIC v2.00 · Expert

Install_HiSoft_Basic_2, InstallerLG d130bf7. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 51.": the script sets variables of its own named with @ (@a@, @aa, @ac, @ad, @ae and 67 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Libs/hbasic2.library (53508 bytes ----r-ed); only in B System:Prefs/Env-Archive/HBasic (dir ----rwed); only in B System:Prefs/Env-Archive/HBasic.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bas.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bh.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_opts.info (598 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_prefs.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_project.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_tool.info (478 bytes ----rw-d); changed System:S/user-startup (content 896 -> 1035 bytes); and 431 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="hisoft-basic-v2-00-explorative"></a>HiSoft BASIC v2.00 · Explorative

Install_HiSoft_Basic_2, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "SET: Can't change a reserved name in line 51.".

### <a name="hisoft-basic-v2-00-update"></a>HiSoft BASIC v2.00 · Update

Install_HiSoft_Basic_2, InstallerLG eb6cb8d. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 51.": the script sets variables of its own named with @ (@a@, @aa, @ac, @ad, @ae and 67 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Libs/hbasic2.library (53508 bytes ----r-ed); only in B System:Prefs/Env-Archive/HBasic (dir ----rwed); only in B System:Prefs/Env-Archive/HBasic.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bas.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bh.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_opts.info (598 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_prefs.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_project.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_tool.info (478 bytes ----rw-d); changed System:S/user-startup (content 896 -> 1035 bytes); and 431 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="hisoft-basic-v2-00-pretend"></a>HiSoft BASIC v2.00 · Pretend

Install_HiSoft_Basic_2, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "SET: Can't change a reserved name in line 51.".

### <a name="hisoft-basic-v2-00-1994-hisoft-novice"></a>HiSoft BASIC v2.00 1994 HiSoft · Novice

Install_HiSoft_Basic_2, InstallerLG 7373e1d. The script sets variables of its own whose names start with @. Commodore's Installer 44.10 (43.3 the same) stops at one of them with "SET: Can't change a reserved name" (line 51) and installs nothing; InstallerLG accepts such names and installs everything. Counted as PASS: InstallerLG is less strict here on purpose (the user's decision, 2026-12-13).

### <a name="hisoft-basic-v2-00-1994-hisoft-average"></a>HiSoft BASIC v2.00 1994 HiSoft · Average

Install_HiSoft_Basic_2, InstallerLG c7cbab5. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 51.": the script sets variables of its own named with @ (@a@, @aa, @ac, @ad, @ae and 67 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Libs/hbasic2.library (53508 bytes ----r-ed); only in B System:Prefs/Env-Archive/HBasic (dir ----rwed); only in B System:Prefs/Env-Archive/HBasic.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bas.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bh.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_opts.info (598 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_prefs.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_project.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_tool.info (478 bytes ----rw-d); changed System:S/user-startup (content 896 -> 1035 bytes); and 431 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="hisoft-basic-v2-00-1994-hisoft-expert"></a>HiSoft BASIC v2.00 1994 HiSoft · Expert

Install_HiSoft_Basic_2, InstallerLG d108431. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 51.": the script sets variables of its own named with @ (@a@, @aa, @ac, @ad, @ae and 67 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Libs/hbasic2.library (53508 bytes ----r-ed); only in B System:Prefs/Env-Archive/HBasic (dir ----rwed); only in B System:Prefs/Env-Archive/HBasic.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bas.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bh.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_opts.info (598 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_prefs.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_project.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_tool.info (478 bytes ----rw-d); changed System:S/user-startup (content 896 -> 1035 bytes); and 431 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="hisoft-basic-v2-00-1994-hisoft-explorative"></a>HiSoft BASIC v2.00 1994 HiSoft · Explorative

Install_HiSoft_Basic_2, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "SET: Can't change a reserved name in line 51.".

### <a name="hisoft-basic-v2-00-1994-hisoft-update"></a>HiSoft BASIC v2.00 1994 HiSoft · Update

Install_HiSoft_Basic_2, InstallerLG eb6cb8d. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 51.": the script sets variables of its own named with @ (@a@, @aa, @ac, @ad, @ae and 67 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Libs/hbasic2.library (53508 bytes ----r-ed); only in B System:Prefs/Env-Archive/HBasic (dir ----rwed); only in B System:Prefs/Env-Archive/HBasic.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bas.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_bh.info (574 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_opts.info (598 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_prefs.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_project.info (846 bytes ----rw-d); only in B System:Prefs/Env-Archive/HBasic/def_tool.info (478 bytes ----rw-d); changed System:S/user-startup (content 896 -> 1035 bytes); and 431 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="hisoft-basic-v2-00-1994-hisoft-pretend"></a>HiSoft BASIC v2.00 1994 HiSoft · Pretend

Install_HiSoft_Basic_2, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "SET: Can't change a reserved name in line 51.".

### <a name="hisoft-c-v4-0-novice"></a>HiSoft C++ v4.0 · Novice

Install-HCPPD, InstallerLG 43e727d. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:WBStartup/.info; RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:WBStartup/.info (2811 bytes ----rwed); only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="hisoft-c-v4-0-average"></a>HiSoft C++ v4.0 · Average

Install-HCPPD, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:WBStartup/.info; RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:WBStartup/.info (2811 bytes ----rwed); only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="hisoft-c-v4-0-expert"></a>HiSoft C++ v4.0 · Expert

Install-HCPPD, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:WBStartup/.info; RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:WBStartup/.info (2811 bytes ----rwed); only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="hisoft-c-v4-0-explorative"></a>HiSoft C++ v4.0 · Explorative

Install-HCPPD, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:WBStartup/.info; RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:WBStartup/.info (2811 bytes ----rwed); only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="hisoft-c-v4-0-update"></a>HiSoft C++ v4.0 · Update

Install-HCPPD, InstallerLG eb6cb8d. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="hisoft-c-v4-0-pretend"></a>HiSoft C++ v4.0 · Pretend

Install-HCPPD, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="high-speed-pascal-2-v1-20-novice"></a>High Speed Pascal 2 v1.20 · Novice

Install_HighSpeed_Pascal, InstallerLG 7373e1d. The script sets variables of its own whose names start with @. Commodore's Installer 44.10 (43.3 the same) stops at one of them with "SET: Can't change a reserved name" (line 27) and installs nothing; InstallerLG accepts such names and installs everything. Counted as PASS: InstallerLG is less strict here on purpose (the user's decision, 2026-12-13).

### <a name="high-speed-pascal-2-v1-20-average"></a>High Speed Pascal 2 v1.20 · Average

Install_HighSpeed_Pascal, InstallerLG c7cbab5. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 27.": the script sets variables of its own named with @ (@a@, @ab, @ae, @al, @aq and 35 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Prefs/Env-Archive/HSPascal (dir ----rwed); only in B System:Prefs/Env-Archive/HSPascal.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_cfg.info (839 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_pas.info (467 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_prefs.info (839 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_project.info (467 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_tool.info (822 bytes ----rw-d); changed System:S/user-startup (content 896 -> 994 bytes); only in B Work:HSPascal (dir ----rwed); only in B Work:HSPascal.info (2811 bytes ----rwed); and 150 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="high-speed-pascal-2-v1-20-expert"></a>High Speed Pascal 2 v1.20 · Expert

Install_HighSpeed_Pascal, InstallerLG d108431. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 27.": the script sets variables of its own named with @ (@a@, @ab, @ae, @al, @aq and 35 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Prefs/Env-Archive/HSPascal (dir ----rwed); only in B System:Prefs/Env-Archive/HSPascal.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_cfg.info (839 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_pas.info (467 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_prefs.info (839 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_project.info (467 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_tool.info (822 bytes ----rw-d); changed System:S/user-startup (content 896 -> 994 bytes); only in B Work:HSPascal (dir ----rwed); only in B Work:HSPascal.info (2811 bytes ----rwed); and 150 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="high-speed-pascal-2-v1-20-update"></a>High Speed Pascal 2 v1.20 · Update

Install_HighSpeed_Pascal, InstallerLG eb6cb8d. Commodore's Installer 44.10 stops with "SET: Can't change a reserved name in line 27.": the script sets variables of its own named with @ (@a@, @ab, @ae, @al, @aq and 35 more), which it counts as reserved names, and installs nothing. InstallerLG accepts the names and installs (only in B System:Prefs/Env-Archive/HSPascal (dir ----rwed); only in B System:Prefs/Env-Archive/HSPascal.info (628 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_cfg.info (839 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_pas.info (467 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_prefs.info (839 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_project.info (467 bytes ----rw-d); only in B System:Prefs/Env-Archive/HSPascal/def_tool.info (822 bytes ----rw-d); changed System:S/user-startup (content 896 -> 994 bytes); only in B Work:HSPascal (dir ----rwed); only in B Work:HSPascal.info (2811 bytes ----rwed); and 150 more). Counted as PASS: names starting with @ are allowed, InstallerLG is less strict here (the user's decision, 2026-12-13).

### <a name="high-speed-pascal-2-v1-20-pretend"></a>High Speed Pascal 2 v1.20 · Pretend

Install_HighSpeed_Pascal, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "SET: Can't change a reserved name in line 27.".

### <a name="hiper-slownik-angielsko-polski-average"></a>Hiper Slownik - Angielsko-Polski · Average

Instaluj_na_HD, InstallerLG c7cbab5. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info; System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed); only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="hiper-slownik-angielsko-polski-expert"></a>Hiper Slownik - Angielsko-Polski · Expert

Instaluj_na_HD, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info; System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed); only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="hiper-slownik-angielsko-polski-update"></a>Hiper Slownik - Angielsko-Polski · Update

Instaluj_na_HD, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="hiper-slownik-angielsko-polski-pretend"></a>Hiper Slownik - Angielsko-Polski · Pretend

Instaluj_na_HD, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hiper-slownik-polsko-angielski-average"></a>Hiper Slownik - Polsko-Angielski · Average

Instaluj_na_HD, InstallerLG c7cbab5. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info; System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed); only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="hiper-slownik-polsko-angielski-expert"></a>Hiper Slownik - Polsko-Angielski · Expert

Instaluj_na_HD, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info; System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed); only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="hiper-slownik-polsko-angielski-update"></a>Hiper Slownik - Polsko-Angielski · Update

Instaluj_na_HD, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="hiper-slownik-polsko-angielski-pretend"></a>Hiper Slownik - Polsko-Angielski · Pretend

Instaluj_na_HD, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hisoft-c-v4-0-1997-hisoft-disk-1-of-7-novice"></a>Hisoft C v4.0 1997 Hisoft Disk 1 of 7 · Novice

Install-HCPPD, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: the script asks with (askdisk) for its second disk, which the rig does not have (the package is the set's first disk); Commodore's asks again after every Proceed, InstallerLG's request waits, until the rig's timeout. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="game-think-hitpuzzlereg-update"></a>HitPuzzleReg · Update

HitPuzzle/HitPuzzle_Installer, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-think-hitpuzzlereg-pretend"></a>HitPuzzleReg · Pretend

HitPuzzle/HitPuzzle_Installer, InstallerLG 9bb0b8a. Both end alike with nothing installed. The rig cancelled the request for volume "assigns" in both runs.

### <a name="game-think-hitpuzzle-update"></a>HitPuzzle · Update

hitpuzzle/HitPuzzle_Installer, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-think-hitpuzzle-pretend"></a>HitPuzzle · Pretend

hitpuzzle/HitPuzzle_Installer, InstallerLG 9bb0b8a. Both end alike with nothing installed. The rig cancelled the request for volume "assigns" in both runs.

### <a name="game-think-hittiles2se-update"></a>HitTiles2SE · Update

hittiles2se/HitTiles2SE_Installer, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-think-hittiles2se-pretend"></a>HitTiles2SE · Pretend

hittiles2se/HitTiles2SE_Installer, InstallerLG 9bb0b8a. Both end alike with nothing installed. The rig cancelled the request for volume "assigns" in both runs.

### <a name="game-think-hittiles2sereg-update"></a>HitTiles2SEreg · Update

HitTiles2SE/HitTiles2SE_Installer, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-think-hittiles2sereg-pretend"></a>HitTiles2SEreg · Pretend

HitTiles2SE/HitTiles2SE_Installer, InstallerLG 9bb0b8a. Both end alike with nothing installed. The rig cancelled the request for volume "assigns" in both runs.

### <a name="game-think-hittiles2-update"></a>HitTiles2 · Update

HitTiles2/HitTiles2_Installer, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-think-hittiles2-pretend"></a>HitTiles2 · Pretend

HitTiles2/HitTiles2_Installer, InstallerLG 9bb0b8a. Both end alike with nothing installed. The rig cancelled the request for volume "assigns" in Commodore's run.

### <a name="dev-hwood-hollywoodplayer-novice"></a>HollywoodPlayer · Novice

Both stop at the same point and leave the same results (1 change, alike in both): at its end the script starts the Hollywood Player on its sample presentation, whose "Hollywood Startup" window (Run, Cancel) waits under both Installers, until the rig's timeout.

### <a name="dev-hwood-hollywoodplayer-average"></a>HollywoodPlayer · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both end with Hollywood Player's startup window open, which the script starts, with the same files on disk.

### <a name="dev-hwood-hollywoodplayer-expert"></a>HollywoodPlayer · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both copy the player and then show its startup window with the sample presentation, which the script opens; the same files on disk.

### <a name="dev-hwood-hollywoodplayer-explorative"></a>HollywoodPlayer · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both end with Hollywood Player's startup window open, which the script starts, with the same files on disk.

### <a name="dev-hwood-hollywoodplayer-pretend"></a>HollywoodPlayer · Pretend

HollywoodPlayer/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-misc-homebank_sk-novice"></a>Homebank_SK · Novice

HB_4.40/HB.install, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="comm-misc-homebank_sk-average"></a>Homebank_SK · Average

HB_4.40/HB.install, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="comm-misc-homebank_sk-expert"></a>Homebank_SK · Expert

HB_4.40/HB.install, InstallerLG d108431. Both end alike with nothing installed.

### <a name="comm-misc-homebank_sk-explorative"></a>Homebank_SK · Explorative

HB_4.40/HB.install, InstallerLG 15147af. Both end alike with nothing installed. The rig cancelled the request for volume "Multiterm" in Commodore's run.

### <a name="comm-misc-homebank_sk-update"></a>Homebank_SK · Update

HB_4.40/HB.install, InstallerLG eb6cb8d. Both end alike with nothing installed. The rig cancelled the request for volume "Multiterm" in Commodore's run.

### <a name="comm-misc-homebank_sk-pretend"></a>Homebank_SK · Pretend

HB_4.40/HB.install, InstallerLG 9bb0b8a. Both end alike with nothing installed. The rig cancelled the request for volume "Multiterm" in Commodore's run.

### <a name="util-wb-homer15-expert"></a>Homer15 · Expert

Homer/Install, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Homer/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:Homer/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-homer15-explorative"></a>Homer15 · Explorative

Homer/Install, InstallerLG 15147af. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Explore Dir/Homer/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:Explore Dir/Homer/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-homer15-update"></a>Homer15 · Update

Homer/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="util-wb-homer15-pretend"></a>Homer15 · Pretend

Homer/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-tcp-hostjunkey101-update"></a>HostJunkey101 · Update

HostJunkey/Install/English, InstallerLG bf9bb11. Both end alike with nothing installed. The rig cancelled the request for a volume in both runs.

### <a name="comm-tcp-hostjunkey101-pretend"></a>HostJunkey101 · Pretend

HostJunkey/Install/English, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="humanoid-v1-0-novice"></a>Humanoid v1.0 · Novice

Install-HUMANOID, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: the script asks with (askdisk) for its eighth disk, which the package does not include (the rig has the set's other disks); Commodore's asks again after every Proceed, InstallerLG's request waits, until the rig's timeout. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="util-dopus-hunopus-novice"></a>HunOpus · Novice

HunOpus/Install-HunOpus, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "HUNO-" in line 41.".

### <a name="util-dopus-hunopus-average"></a>HunOpus · Average

HunOpus/Install-HunOpus, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="util-dopus-hunopus-expert"></a>HunOpus · Expert

HunOpus/Install-HunOpus, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "HUNO-" in line 41.".

### <a name="util-dopus-hunopus-update"></a>HunOpus · Update

HunOpus/Install-HunOpus, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "HUNO-" in line 41.". The rig cancelled the request for volume "DOPUS5" in both runs.

### <a name="util-dopus-hunopus-pretend"></a>HunOpus · Pretend

HunOpus/Install-HunOpus, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-dir-huntngather-average"></a>HuntnGather · Average

HuntnGather/Install, InstallerLG c7cbab5. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info; System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed); only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dir-huntngather-expert"></a>HuntnGather · Expert

HuntnGather/Install, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info; System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed); only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dir-huntngather-explorative"></a>HuntnGather · Explorative

HuntnGather/Install, InstallerLG 1cb8f13. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info; System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed); only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dir-huntngather-update"></a>HuntnGather · Update

HuntnGather/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="util-dir-huntngather-pretend"></a>HuntnGather · Pretend

HuntnGather/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-mail-hurl-novice"></a>Hurl · Novice

Hurl!/Install, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "YAM:Rexx/" in line 53.".

### <a name="comm-mail-hurl-expert"></a>Hurl · Expert

Hurl!/Install, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "YAM:Rexx/" in line 53.".

### <a name="comm-mail-hurl-update"></a>Hurl · Update

Hurl!/Install, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "YAM:Rexx/" in line 53.". The rig cancelled the request for volume "YAM" in both runs.

### <a name="comm-mail-hurl-pretend"></a>Hurl · Pretend

Hurl!/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "YAM" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbs-novice"></a>HydraBBS · Novice

HBBS_Install/Installer_Script, InstallerLG 43e727d. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:HBBS/Screens/Bulletins/.info; System:HBBS/Screens/Special/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:HBBS/Screens/Bulletins/.info (2811 bytes ----rwed); only in A System:HBBS/Screens/Special/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-hydrabbs-average"></a>HydraBBS · Average

HBBS_Install/Installer_Script, InstallerLG d20775f. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:HBBS/Screens/Bulletins/.info; System:HBBS/Screens/Special/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:HBBS/Screens/Bulletins/.info (2811 bytes ----rwed); only in A System:HBBS/Screens/Special/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-hydrabbs-expert"></a>HydraBBS · Expert

HBBS_Install/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:HBBS/Screens/Bulletins/.info; System:HBBS/Screens/Special/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:HBBS/Screens/Bulletins/.info (2811 bytes ----rwed); only in A System:HBBS/Screens/Special/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-hydrabbs-explorative"></a>HydraBBS · Explorative

HBBS_Install/Installer_Script, InstallerLG 1cb8f13. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Explore Dir/HBBS/Screens/Bulletins/.info; Work:Explore Dir/HBBS/Screens/Special/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:Explore Dir/HBBS/Screens/Bulletins/.info (2811 bytes ----rwed); only in A Work:Explore Dir/HBBS/Screens/Special/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-hydrabbs-update"></a>HydraBBS · Update

HBBS_Install/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbs-pretend"></a>HydraBBS · Pretend

HBBS_Install/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu10-novice"></a>HydraBBSu10 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 41: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu10-average"></a>HydraBBSu10 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 41: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu10-expert"></a>HydraBBSu10 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 41: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-hydrabbsu10-explorative"></a>HydraBBSu10 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG 1cb8f13. Commodore's Installer ran the script with line 41: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu10-update"></a>HydraBBSu10 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 41: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu10-pretend"></a>HydraBBSu10 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 41: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu11-novice"></a>HydraBBSu11 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG 0092bb1. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu11-average"></a>HydraBBSu11 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu11-expert"></a>HydraBBSu11 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG c4cd559. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu11-explorative"></a>HydraBBSu11 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG 1cb8f13. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu11-update"></a>HydraBBSu11 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu11-pretend"></a>HydraBBSu11 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu12-novice"></a>HydraBBSu12 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG e90b872. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu12-average"></a>HydraBBSu12 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu12-expert"></a>HydraBBSu12 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-hydrabbsu12-explorative"></a>HydraBBSu12 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG bef8358. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu12-update"></a>HydraBBSu12 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu12-pretend"></a>HydraBBSu12 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu1-novice"></a>HydraBBSu1 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG 4f89436. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu1-average"></a>HydraBBSu1 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu1-expert"></a>HydraBBSu1 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-hydrabbsu1-explorative"></a>HydraBBSu1 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG f42facb. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu1-update"></a>HydraBBSu1 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu1-pretend"></a>HydraBBSu1 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 1: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu2-novice"></a>HydraBBSu2 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG 0092bb1. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu2-average"></a>HydraBBSu2 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu2-expert"></a>HydraBBSu2 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG c4cd559. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu2-explorative"></a>HydraBBSu2 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG f42facb. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu2-update"></a>HydraBBSu2 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu2-pretend"></a>HydraBBSu2 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu3-novice"></a>HydraBBSu3 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG e90b872. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu3-average"></a>HydraBBSu3 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu3-expert"></a>HydraBBSu3 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-hydrabbsu3-explorative"></a>HydraBBSu3 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG f42facb. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu3-update"></a>HydraBBSu3 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu3-pretend"></a>HydraBBSu3 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu4-novice"></a>HydraBBSu4 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG 0092bb1. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu4-average"></a>HydraBBSu4 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu4-expert"></a>HydraBBSu4 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-hydrabbsu4-explorative"></a>HydraBBSu4 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG f42facb. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu4-update"></a>HydraBBSu4 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu4-pretend"></a>HydraBBSu4 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu5-novice"></a>HydraBBSu5 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG 0092bb1. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu5-average"></a>HydraBBSu5 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu5-expert"></a>HydraBBSu5 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-hydrabbsu5-explorative"></a>HydraBBSu5 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG f42facb. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu5-update"></a>HydraBBSu5 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu5-pretend"></a>HydraBBSu5 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu6-novice"></a>HydraBBSu6 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG 0092bb1. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu6-average"></a>HydraBBSu6 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu6-expert"></a>HydraBBSu6 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-hydrabbsu6-explorative"></a>HydraBBSu6 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG f42facb. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu6-update"></a>HydraBBSu6 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu6-pretend"></a>HydraBBSu6 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu7-novice"></a>HydraBBSu7 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG 0092bb1. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu7-average"></a>HydraBBSu7 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu7-expert"></a>HydraBBSu7 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-hydrabbsu7-explorative"></a>HydraBBSu7 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG f42facb. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu7-update"></a>HydraBBSu7 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu7-pretend"></a>HydraBBSu7 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu8-novice"></a>HydraBBSu8 · Novice

HBBS_Upgrade/Installer_Script, InstallerLG e90b872. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu8-average"></a>HydraBBSu8 · Average

HBBS_Upgrade/Installer_Script, InstallerLG c7cbab5. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-hydrabbsu8-expert"></a>HydraBBSu8 · Expert

HBBS_Upgrade/Installer_Script, InstallerLG d108431. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-hydrabbsu8-explorative"></a>HydraBBSu8 · Explorative

HBBS_Upgrade/Installer_Script, InstallerLG f42facb. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu8-update"></a>HydraBBSu8 · Update

HBBS_Upgrade/Installer_Script, InstallerLG eb6cb8d. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hydrabbsu8-pretend"></a>HydraBBSu8 · Pretend

HBBS_Upgrade/Installer_Script, InstallerLG 9bb0b8a. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "HBBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-think-hydrocis19-update"></a>Hydrocis19 · Update

Install-Hydrocis-English, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-think-hydrocis19-pretend"></a>Hydrocis19 · Pretend

Install-Hydrocis-English, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="hypercache-v2-0-update"></a>HyperCache v2.0 · Update

Install_HyperCache, InstallerLG eb6cb8d. Both end alike with nothing installed. The rig cancelled the request for a volume in both runs.

### <a name="hypercache-v2-0-pretend"></a>HyperCache v2.0 · Pretend

Install_HyperCache, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:HyperCache2/HyperCache.68000" in line 64.".

### <a name="util-cdity-hyperhelp-update"></a>HyperHelp · Update

HyperHelp/HyperInstall, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "exe.lst" in line 117.".

### <a name="util-cdity-hyperhelp-pretend"></a>HyperHelp · Pretend

HyperHelp/HyperInstall, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "exe.lst" in line 117.".

### <a name="h2_extramaps-novice"></a>h2_extramaps · Novice

installer data/Maps Installer, InstallerLG 43e727d. Both end alike with nothing installed.

### <a name="h2_extramaps-average"></a>h2_extramaps · Average

installer data/Maps Installer, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="h2_extramaps-expert"></a>h2_extramaps · Expert

installer data/Maps Installer, InstallerLG d108431. Both end alike with nothing installed.

### <a name="h2_extramaps-explorative"></a>h2_extramaps · Explorative

installer data/Maps Installer, InstallerLG 06a16d5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Maps/user/config.cfg" in line 23.".

### <a name="h2_extramaps-update"></a>h2_extramaps · Update

installer data/Maps Installer, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="h2_extramaps-pretend"></a>h2_extramaps · Pretend

installer data/Maps Installer, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-maxs-h_max_222-novice"></a>h_max_222 · Novice

hydra/Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:FileAreas" in line 77.".

### <a name="comm-maxs-h_max_222-average"></a>h_max_222 · Average

hydra/Install, InstallerLG c7cbab5. Both end alike and leave the same results.

### <a name="comm-maxs-h_max_222-expert"></a>h_max_222 · Expert

hydra/Install, InstallerLG d108431. Both end alike and leave the same results. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:FileAreas" in line 77.".

### <a name="comm-maxs-h_max_222-explorative"></a>h_max_222 · Explorative

hydra/Install, InstallerLG 1cb8f13. Both end alike and leave the same results. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:FileAreas" in line 77.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-maxs-h_max_222-update"></a>h_max_222 · Update

hydra/Install, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:FileAreas" in line 77.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-maxs-h_max_222-pretend"></a>h_max_222 · Pretend

hydra/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="misc-emu-ha3upgs1-novice"></a>ha3upgs1 · Novice

ha3_update_gs01/INSTALL, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 247.".

### <a name="misc-emu-ha3upgs1-average"></a>ha3upgs1 · Average

ha3_update_gs01/INSTALL, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="misc-emu-ha3upgs1-expert"></a>ha3upgs1 · Expert

ha3_update_gs01/INSTALL, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 247.".

### <a name="misc-emu-ha3upgs1-explorative"></a>ha3upgs1 · Explorative

ha3_update_gs01/INSTALL, InstallerLG 1cb8f13. Both end alike with nothing installed.

### <a name="misc-emu-ha3upgs1-update"></a>ha3upgs1 · Update

ha3_update_gs01/INSTALL, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 247.". The rig cancelled the request for volume "HA3" in both runs.

### <a name="misc-emu-ha3upgs1-pretend"></a>ha3upgs1 · Pretend

ha3_update_gs01/INSTALL, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-bbs-hardchecker1_8-novice"></a>hardchecker1_8 · Novice

Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "checker" in line 107.".

### <a name="comm-bbs-hardchecker1_8-average"></a>hardchecker1_8 · Average

Install, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="comm-bbs-hardchecker1_8-expert"></a>hardchecker1_8 · Expert

Install, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "checker" in line 107.".

### <a name="comm-bbs-hardchecker1_8-explorative"></a>hardchecker1_8 · Explorative

Install, InstallerLG 1cb8f13. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/checkExe (3796 bytes ----rwed); only in B System:C/checkPic (79392 bytes ----rwed); only in B System:C/dmsdescript (16156 bytes ----rwed); only in B System:C/MP3info (15504 bytes ----rwed). Commodore's log ends with "Run Program: "InstallCommand BN=HardEditor A="Work:Explore Dir/harded $PO P" SC=5 Kommentar="Online Konfig-Editor fuer den HardChecker" SB B T=2 G=SYSOP"". The rig cancelled the request for volume "prometheus" in both runs. InstallerLG 1cb8f13. Only in B System:C/checkExe, checkPic, dmsdescript and MP3info: the seeded Expert default (511) selects all nine tools for C: in both runs, and each is a (copylib) into c:. MP3info, checkPic and checkExe have no version string and dmsdescript's ("$VER: DMSDescript v1.1 ...") gives no number where the Installer looks for one, so Commodore's Installer 44.10 skips the four without a log line; C: has none of them, and InstallerLG installs them, by the user's decision on issue #171 ("Copy versionless when destination is missing", PR #176). The other levels ran before #176. PASS under the rule of issue #83 (the user, 2026-12-16: "PASS with a note.") and the user's #171 decision, as Backbone_Full at Update (_lg_fix_'s review, 2026-12-20).

### <a name="comm-bbs-hardchecker1_8-update"></a>hardchecker1_8 · Update

Install, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "checker" in line 107.". The rig cancelled the request for volume "prometheus" in both runs.

### <a name="comm-bbs-hardchecker1_8-pretend"></a>hardchecker1_8 · Pretend

Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "Run Program: "InstallCommand BN=HardEditor A="prometheus:extern/harded $PO P" SC=5 Kommentar="Online Konfig-Editor fuer den HardChecker" SB B T=2 G=SYSOP"".

### <a name="comm-bbs-hardchecker-novice"></a>hardchecker · Novice

update, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "checker" in line 40.".

### <a name="comm-bbs-hardchecker-average"></a>hardchecker · Average

update, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="comm-bbs-hardchecker-expert"></a>hardchecker · Expert

update, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "checker" in line 40.".

### <a name="comm-bbs-hardchecker-update"></a>hardchecker · Update

update, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "checker" in line 40.". The rig cancelled the request for volume "prometheus" in both runs.

### <a name="comm-bbs-hardchecker-pretend"></a>hardchecker · Pretend

update, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-boot-hboot201-update"></a>hboot201 · Update

hboot/HBootv2_Public/Install_HBoot, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="util-boot-hboot201-pretend"></a>hboot201 · Pretend

hboot/HBootv2_Public/Install_HBoot, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="mus-misc-hdfrequency-novice"></a>hdfrequency · Novice

HD_Freq/Install_HDFrequency, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HD_Frequency:HDFrequency_68000" in line 141.".

### <a name="mus-misc-hdfrequency-expert"></a>hdfrequency · Expert

HD_Freq/Install_HDFrequency, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HD_Frequency:HDFrequency_68000" in line 141.".

### <a name="mus-misc-hdfrequency-explorative"></a>hdfrequency · Explorative

HD_Freq/Install_HDFrequency, InstallerLG 1cb8f13. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HD_Frequency:HDFrequency.info" in line 188.". The rig cancelled the request for volume "HD_Frequency" in both runs.

### <a name="mus-misc-hdfrequency-update"></a>hdfrequency · Update

HD_Freq/Install_HDFrequency, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HD_Frequency:HDFrequency_68000" in line 141.". The rig cancelled the request for volume "HD_Frequency" in both runs.

### <a name="mus-misc-hdfrequency-pretend"></a>hdfrequency · Pretend

HD_Freq/Install_HDFrequency, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "HD_Frequency:HDFrequency_68000" in line 141.". The rig cancelled the request for volume "HD_Frequency" in both runs.

### <a name="util-boot-hdpp20-syntax"></a>hdpp20 · Syntax

Install_HDPP line 92: (source="UnInstall-HDPP") reads as a call of a function named source=, since a name runs on over the '=', at the top level, so it is always executed. Commodore's Installer 44.10 reads it the same way and stops there too when run ("Executing non-function", a probe by the test machine; on the test machine it stops earlier, at line 24, which has no Workbench: volume). Neither installer can run the script; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-14). UnInstall_HDPP line 27: one ')' too many. The parser of Commodore's Installer 44.10 rejects the script too ("parameter outside of statement on line 25", the test machine). Neither installer can run the script; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-14).

### <a name="util-boot-hdpp20-novice"></a>hdpp20 · Novice

HDPP2.0/Install_HDPP, InstallerLG 9493985. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Workbench:Tools/HDPP/" in line 24.".

### <a name="util-boot-hdpp20-explorative"></a>hdpp20 · Explorative

HDPP2.0/Install_HDPP, InstallerLG 1cb8f13. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:HDPP/.info; Work:HDPP/Docs/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:HDPP/.info (2811 bytes ----rwed); only in A Work:HDPP/Docs/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-boot-hdpp20-update"></a>hdpp20 · Update

HDPP2.0/Install_HDPP, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Workbench:Tools/HDPP/" in line 24.". The rig cancelled the request for volume "Workbench" in both runs.

### <a name="util-boot-hdpp20-pretend"></a>hdpp20 · Pretend

HDPP2.0/Install_HDPP, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 92.".

### <a name="game-data-heretic2_ger-novice"></a>heretic2_ger · Novice

Heretic2_Deutsch_Install, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="game-data-heretic2_ger-average"></a>heretic2_ger · Average

Heretic2_Deutsch_Install, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="game-data-heretic2_ger-expert"></a>heretic2_ger · Expert

Heretic2_Deutsch_Install, InstallerLG d108431. Both end alike with nothing installed.

### <a name="game-data-heretic2_ger-explorative"></a>heretic2_ger · Explorative

Heretic2_Deutsch_Install, InstallerLG 1cb8f13. Both end alike with nothing installed.

### <a name="game-data-heretic2_ger-update"></a>heretic2_ger · Update

Heretic2_Deutsch_Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="game-data-heretic2_ger-pretend"></a>heretic2_ger · Pretend

Heretic2_Deutsch_Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. The rig cancelled the request for volume "h2dins" in Commodore's run.

### <a name="util-dtype-hguide_hdtc-novice"></a>hguide_hdtc · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Datatypes/Misc/Install/Options.info (content 1924 -> 1924 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Datatypes/Misc/Install/Options.info (content 1924 -> 1924 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="util-dtype-hguide_hdtc-update"></a>hguide_hdtc · Update

hguide_hdtc/DT-Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="util-dtype-hguide_hdtc-pretend"></a>hguide_hdtc · Pretend

hguide_hdtc/DT-Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "classes/datatypes/hyperguide.datatype.030" in line 2382.".

### <a name="hidtouchusbfd-novice"></a>hidtouchusbfd · Novice

HIDTouchUSBFd/Install, InstallerLG 43e727d. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "hidtouch.usbfd" in line 3.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch (dir ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fdclasses (dir ----rwed); only in B System:Devs/USB/fdclasses/hidtouch.fdclass (142 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="hidtouchusbfd-average"></a>hidtouchusbfd · Average

HIDTouchUSBFd/Install, InstallerLG d20775f. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "hidtouch.usbfd" in line 3.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch (dir ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fdclasses (dir ----rwed); only in B System:Devs/USB/fdclasses/hidtouch.fdclass (142 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="hidtouchusbfd-expert"></a>hidtouchusbfd · Expert

HIDTouchUSBFd/Install, InstallerLG d108431. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "hidtouch.usbfd" in line 3.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch (dir ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fdclasses (dir ----rwed); only in B System:Devs/USB/fdclasses/hidtouch.fdclass (142 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="hidtouchusbfd-explorative"></a>hidtouchusbfd · Explorative

HIDTouchUSBFd/Install, InstallerLG 1cb8f13. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "hidtouch.usbfd" in line 3.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch (dir ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fdclasses (dir ----rwed); only in B System:Devs/USB/fdclasses/hidtouch.fdclass (142 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="hidtouchusbfd-update"></a>hidtouchusbfd · Update

HIDTouchUSBFd/Install, InstallerLG eb6cb8d. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "hidtouch.usbfd" in line 3.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch (dir ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fdclasses (dir ----rwed); only in B System:Devs/USB/fdclasses/hidtouch.fdclass (142 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="high-speed-pascal-v1-20-1994-hisoft-disk-1-of-2-novice"></a>high speed pascal v1.20 1994 hisoft disk 1 of 2 · Novice

Install_HighSpeed_Pascal, InstallerLG c1dbe55. Commodore's Installer 44.10 stops at line 27, "SET: Can't change a reserved name": a (set) of MEDIA, the name of a procedure of the script; it runs the script's onerror and changes nothing. InstallerLG goes on and asks for installation disk 2, which this row doesn't have, so the run timed out there. Counted as PASS (the user's decision, 2026-12-16).

### <a name="mus-play-hivelyplay-novice"></a>hivelyplay · Novice

HivelyPlay/Install, InstallerLG 75ed5d2. The script copies into RAM:players, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "hvl.player" in line 57.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:C/hvlplayer (3096 bytes ----rwed); only in B System:C/hvlplayerppc (12388 bytes ----rwed); only in B RAM:players (dir ----rwed); only in B RAM:players/hvl.player (4004 bytes ----rwed); only in B RAM:players/hvl.player.elf (8232 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="mus-play-hivelyplay-expert"></a>hivelyplay · Expert

HivelyPlay/Install, InstallerLG d108431. The script copies into RAM:players, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "hvl.player" in line 57.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:C/hvlplayer (3096 bytes ----rwed); only in B System:C/hvlplayerppc (12388 bytes ----rwed); only in B RAM:players (dir ----rwed); only in B RAM:players/hvl.player (4004 bytes ----rwed); only in B RAM:players/hvl.player.elf (8232 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="mus-play-hivelyplay-explorative"></a>hivelyplay · Explorative

HivelyPlay/Install, InstallerLG 1cb8f13. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "hvl.player" in line 57.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:C/hvlplayer (3096 bytes ----rwed); only in B System:C/hvlplayerppc (12388 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/players (dir ----rwed); only in B Work:Explore New/Sub/players/hvl.player (4004 bytes ----rwed); only in B Work:Explore New/Sub/players/hvl.player.elf (8232 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="mus-play-hivelyplay-update"></a>hivelyplay · Update

HivelyPlay/Install, InstallerLG eb6cb8d. The script copies into RAM:players, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "hvl.player" in line 57.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:C/hvlplayer (3096 bytes ----rwed); only in B System:C/hvlplayerppc (12388 bytes ----rwed); only in B RAM:players (dir ----rwed); only in B RAM:players/hvl.player (4004 bytes ----rwed); only in B RAM:players/hvl.player.elf (8232 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="mus-play-hivelyplay-pretend"></a>hivelyplay · Pretend

HivelyPlay/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="mus-play-hivelyreplay-i386-aros-update"></a>hivelyreplay.i386-aros · Update

HivelyReplayer/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="mus-play-hivelyreplay-i386-aros-pretend"></a>hivelyreplay.i386-aros · Pretend

HivelyReplayer/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-cli-hlink2-average"></a>hlink2 · Average

HLink2/Install_HLink, InstallerLG c7cbab5. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-cli-hlink2-expert"></a>hlink2 · Expert

HLink2/Install_HLink, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-cli-hlink2-update"></a>hlink2 · Update

HLink2/Install_HLink, InstallerLG eb6cb8d. Both end alike and leave the same results. The rig cancelled the request for volume "Pub" and volume "Temp" in both runs.

### <a name="util-cli-hlink2-pretend"></a>hlink2 · Pretend

HLink2/Install_HLink, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-misc-hmrpatch-average"></a>hmrpatch · Average

Homer v1.5P/Install, InstallerLG c7cbab5. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Homer/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:Homer/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-misc-hmrpatch-expert"></a>hmrpatch · Expert

Homer v1.5P/Install, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Homer/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:Homer/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-misc-hmrpatch-explorative"></a>hmrpatch · Explorative

Homer v1.5P/Install, InstallerLG 15147af. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Explore Dir/Homer/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:Explore Dir/Homer/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-misc-hmrpatch-update"></a>hmrpatch · Update

Homer v1.5P/Install, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Samples" in line 106.".

### <a name="util-misc-hmrpatch-pretend"></a>hmrpatch · Pretend

Homer v1.5P/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-net-hnet-update"></a>hnet · Update

Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="comm-net-hnet-pretend"></a>hnet · Pretend

Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-dopus-hotlist_module-novice"></a>hotlist_module · Novice

hotlist_module/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-hotlist_module-average"></a>hotlist_module · Average

hotlist_module/Install, InstallerLG c7cbab5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-hotlist_module-expert"></a>hotlist_module · Expert

hotlist_module/Install, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-hotlist_module-explorative"></a>hotlist_module · Explorative

hotlist_module/Install, InstallerLG 06a16d5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-hotlist_module-update"></a>hotlist_module · Update

hotlist_module/Install, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-hotlist_module-pretend"></a>hotlist_module · Pretend

hotlist_module/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-print-hp_control-update"></a>hp_control · Update

HP_Control/Install/HP_Control.install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="text-print-hp_control-pretend"></a>hp_control · Pretend

HP_Control/Install/HP_Control.install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "SYS:Tools/HP_Control/HP_Control.info" in line 413.".

### <a name="text-print-hp_dj600-expert"></a>hp_dj600 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both install the printer driver and its guide, then wait in Printer prefs, which the script opens; the same files on disk.

### <a name="text-print-hp_dj600-explorative"></a>hp_dj600 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both stop in Printer Preferences, which the script opens, with the same files on disk. Commodore's run is 20261225-010911-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="misc-emu-hpasm3-10e-novice"></a>hpasm3.10e · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:HPAsm/examples/MagicDemo.cod.info (content 627 -> 623 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed System:HPAsm/HPAsm.info (content 1370 -> 1366 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed System:Prefs/Env-Archive/HPAsm/code.info (content 627 -> 623 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed ENV:HPAsm/code.info (content 627 -> 623 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:HPAsm/examples/MagicDemo.cod.info (content 627 -> 623 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed System:HPAsm/HPAsm.info (content 1370 -> 1366 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed System:Prefs/Env-Archive/HPAsm/code.info (content 627 -> 623 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed ENV:HPAsm/code.info (content 627 -> 623 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="misc-emu-hpasm3-10e-update"></a>hpasm3.10e · Update

HPAsm3.10e/InstallHPAsm, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="misc-emu-hpasm3-10e-pretend"></a>hpasm3.10e · Pretend

HPAsm3.10e/InstallHPAsm, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "ENVARC:HPAsm/source.info" in line 82.".

### <a name="text-hyper-hsc-source-novice"></a>hsc-source · Novice

hsc/hsc-Tschak, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="text-hyper-hsc-source-average"></a>hsc-source · Average

hsc/hsc-Tschak, InstallerLG c7cbab5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="text-hyper-hsc-source-expert"></a>hsc-source · Expert

hsc/hsc-Tschak, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="text-hyper-hsc-source-explorative"></a>hsc-source · Explorative

hsc/hsc-Tschak, InstallerLG 1cb8f13. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-hyper-hsc-source-update"></a>hsc-source · Update

hsc/hsc-Tschak, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-hyper-hsc-source-pretend"></a>hsc-source · Pretend

hsc/hsc-Tschak, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-hyper-hsc-novice"></a>hsc · Novice

hsc/hsc-Tschak, InstallerLG 75ed5d2. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed Work:hsc.project (content 188 -> 188 bytes); changed Work:Makefile (content 805 -> 805 bytes). Cause: both files are written by hsc's own tools, which the script runs after writing the Makefile: hscpitt creates hsc.project with an "# updated:" line holding the date and time, and hscdepp appends the dependencies to the Makefile with a "# dependencies updated:" line holding the weekday, date and time. The two runs were a minute apart: the same size, other digits. Files written by a program the script runs, not by the installer: PASS (the user's decision, 2026-12-12; set by the user 2026-12-14).

### <a name="text-hyper-hsc-average"></a>hsc · Average

hsc/hsc-Tschak, InstallerLG c7cbab5. Changed Work:hsc.project and Work:Makefile (same sizes): hsc's own tools, which the script runs, write the date and time into them (hscpitt's "# updated:" line, hscdepp's dependencies line). As at Novice (2026-12-12). PASS set by the user 2026-12-18 (issue #103: "It's a PASS").

### <a name="text-hyper-hsc-expert"></a>hsc · Expert

hsc/hsc-Tschak, InstallerLG d108431. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed Work:hsc.project (content 188 -> 188 bytes); changed Work:Makefile (content 807 -> 807 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="text-hyper-hsc-explorative"></a>hsc · Explorative

hsc/hsc-Tschak, InstallerLG 1cb8f13. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed Work:Explore Dir/hsc.project (content 188 -> 188 bytes); changed Work:Explore Dir/Makefile (content 805 -> 805 bytes). The Explorative seed's drawer Work:Explore Dir (Rig:explore.txt) stands for Work: there (issue #134). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="text-hyper-hsc-update"></a>hsc · Update

hsc/hsc-Tschak, InstallerLG eb6cb8d. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed Work:hsc.project (content 188 -> 188 bytes); changed Work:Makefile (content 805 -> 805 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="text-hyper-hsc-pretend"></a>hsc · Pretend

hsc/hsc-Tschak, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-hsdisk1-novice"></a>hsdisk1 · Novice

InstallerScript, InstallerLG 45635d4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RPGBBS Install:Fonts/" in line 35.".

### <a name="comm-bbs-hsdisk1-average"></a>hsdisk1 · Average

InstallerScript, InstallerLG c7cbab5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RPGBBS Install:Fonts/" in line 35.".

### <a name="comm-bbs-hsdisk1-expert"></a>hsdisk1 · Expert

InstallerScript, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RPGBBS Install:Fonts/" in line 35.".

### <a name="comm-bbs-hsdisk1-explorative"></a>hsdisk1 · Explorative

InstallerScript, InstallerLG 1cb8f13. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RPGBBS Install:Fonts/" in line 35.". The rig cancelled the request for volume "RPGBBS Install" in both runs.

### <a name="comm-bbs-hsdisk1-update"></a>hsdisk1 · Update

InstallerScript, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RPGBBS Install:Fonts/" in line 35.". The rig cancelled the request for volume "RPGBBS Install" in both runs.

### <a name="comm-bbs-hsdisk1-pretend"></a>hsdisk1 · Pretend

InstallerScript, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RPGBBS Install:Fonts/" in line 35.". The rig cancelled the request for volume "RPGBBS Install" in both runs.

### <a name="text-edit-html-php-novice"></a>html-php · Novice

html-php/Install, InstallerLG 0812e2e. Both end alike with nothing installed.

### <a name="text-edit-html-php-average"></a>html-php · Average

html-php/Install, InstallerLG c7cbab5. Both end alike with nothing installed.

### <a name="text-edit-html-php-expert"></a>html-php · Expert

html-php/Install, InstallerLG d108431. Both end alike with nothing installed.

### <a name="text-edit-html-php-explorative"></a>html-php · Explorative

html-php/Install, InstallerLG 1cb8f13. Both end alike with nothing installed.

### <a name="text-edit-html-php-update"></a>html-php · Update

html-php/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="text-edit-html-php-pretend"></a>html-php · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="text-misc-html-text-update"></a>html-text · Update

HTML-TEXT/Installv1.8, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="text-misc-html-text-pretend"></a>html-text · Pretend

HTML-TEXT/Installv1.8, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-gui-html_gadget-update"></a>html_gadget · Update

html_gadget/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-gui-html_gadget-pretend"></a>html_gadget · Pretend

html_gadget/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="util-dtype-html_hdtc-novice"></a>html_hdtc · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Datatypes/Misc/Install/Options.info (content 1924 -> 1924 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="util-dtype-html_hdtc-update"></a>html_hdtc · Update

html_hdtc/DT-Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="util-dtype-html_hdtc-pretend"></a>html_hdtc · Pretend

html_hdtc/DT-Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "classes/datatypes/html.datatype.030" in line 2153.".

### <a name="gfx-misc-htmlcat-average"></a>htmlcat · Average

Install, InstallerLG c7cbab5. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="gfx-misc-htmlcat-expert"></a>htmlcat · Expert

Install, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="gfx-misc-htmlcat-explorative"></a>htmlcat · Explorative

Install, InstallerLG 1cb8f13. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:S/.info; Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:S/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="gfx-misc-htmlcat-update"></a>htmlcat · Update

Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="gfx-misc-htmlcat-pretend"></a>htmlcat · Pretend

Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-www-httphandler-update"></a>httphandler · Update

http-handler/Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="comm-www-httphandler-pretend"></a>httphandler · Pretend

http-handler/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="comm-tcp-httpproxy-0_14-novice"></a>httpproxy-0_14 · Novice

httpproxy/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-tcp-httpproxy-0_14-average"></a>httpproxy-0_14 · Average

httpproxy/Install, InstallerLG c7cbab5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-tcp-httpproxy-0_14-expert"></a>httpproxy-0_14 · Expert

httpproxy/Install, InstallerLG d108431. Both end alike with nothing installed.

### <a name="comm-tcp-httpproxy-0_14-explorative"></a>httpproxy-0_14 · Explorative

httpproxy/Install, InstallerLG 1cb8f13. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:lynx.cfg (137 bytes ----rwed); only in A System:S/lynx.cfg (137 bytes ----rwed). InstallerLG 1cb8f13. Only in A System:S/lynx.cfg, only in B System:lynx.cfg (137 bytes each, the same text). Line 1221 asks for the Lynx configuration file with (askfile (default "s:/lynx.cfg")): Commodore's Installer 44.10 splits the default at its last "/" and answers "s:lynx.cfg"; InstallerLG answers the default as given, and "s:/" is the drawer above S:, so the file goes to System:. Issue #118's difference. PASS under the rule of issue #118 (the user, 2026-12-19: "PASS. This 44.10 quirk is so quirky i'd consider it a bug.").

### <a name="comm-tcp-httpproxy-0_14-update"></a>httpproxy-0_14 · Update

httpproxy/Install, InstallerLG eb6cb8d. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-tcp-httpproxy-0_14-pretend"></a>httpproxy-0_14 · Pretend

httpproxy/Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-libs-hubbub-update"></a>hubbub · Update

hubbub/Install-OS4, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="util-libs-hubbub-pretend"></a>hubbub · Pretend

hubbub/Install-OS4, InstallerLG 9bb0b8a. Both end alike with nothing installed.

### <a name="dev-cross-hypass10-novice"></a>hypass10 · Novice

Install, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="dev-cross-hypass10-expert"></a>hypass10 · Expert

Install, InstallerLG d108431. Both end alike with nothing installed.

### <a name="dev-cross-hypass10-explorative"></a>hypass10 · Explorative

Install, InstallerLG 1cb8f13. Both end alike with nothing installed.

### <a name="dev-cross-hypass10-update"></a>hypass10 · Update

Install, InstallerLG eb6cb8d. Both end alike with nothing installed.

### <a name="dev-cross-hypass10-pretend"></a>hypass10 · Pretend

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-dtype-hypertext_dtc-novice"></a>hypertext_dtc · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Datatypes/Misc/Install/Options.info (content 1909 -> 1909 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Datatypes/Misc/Install/Options.info (content 1909 -> 1909 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="util-dtype-hypertext_dtc-pretend"></a>hypertext_dtc · Pretend

hypertext_dtc/DT-Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "classes/datatypes/hypertext.datatype.030" in line 2273.".
