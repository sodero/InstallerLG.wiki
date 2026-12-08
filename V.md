| Installer | Execution            | Syntax            | Downloads | Released   | Version | Comment |
| :-------  | :------------------- | :---------------- | --------: | :--------- | :------ | :------ |
| [VA_V30](http://aminet.net/biz/dbase/VA_V30.lha) | PASS (2020-03-19) | PASS (2026-12-06) | 2311 | 1997-12-01 | Unknown | |
| [VBRControler](http://aminet.net/util/wb/VBRControler.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2517 | 2001-03-13 | Unknown | Execution: programy/VBRControler/InstallEng, InstallerLG d4ad6bc. Both install VBRControler alike up to its catalogs: (copyfiles (source "Catalogs") (dest catalogsdir) (all) (confirm)) with catalogsdir "Locale:Catalogs" (askdir default). The polski drawer exists on the rig only in LOCALE:'s second directory, System:System/MUI/Locale. Commodore's Installer 43.3 makes a new System:Locale/Catalogs/polski with vbrcontroler.catalog and vbrcontroler.ct, copies vbrcontroler.cd to System:Locale/Catalogs and finishes (rc 0). InstallerLG stops with "Line 111: Could not write to file 'Locale:Catalogs/polski/vbrcontroler.catalog'", so neither the polski files nor vbrcontroler.cd are installed (see man3801). Rerun with InstallerLG d4ad6bc (2026-12-08): the same differences (first found with 2e47acd). |
| [VCArchive340](http://aminet.net/text/print/VCArchive340.lha) | Unknown | PASS (2026-12-06) | 1774 | 1998-04-03 | Unknown | |
| [VDTerminal](http://aminet.net/comm/tcp/VDTerminal.lha) | Unknown | PASS (2026-12-06) | 94 | 2026-12-01 | 0.4 | |
| [VFloppy_v14](http://aminet.net/util/wb/VFloppy_v14.lha) | Unknown | PASS (2026-12-06) | 2974 | 1997-07-01 | Unknown | |
| [VKart](http://aminet.net/text/dtp/VKart.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 2009 | 1997-05-21 | 1.3 | |
| [VMB1_11](http://aminet.net/comm/misc/VMB1_11.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2280 | 1995-09-09 | Unknown | |
| [VMCISDN](http://aminet.net/driver/net/VMCISDN.lha) | Unknown | PASS (2026-12-06) | 7459 | 2016-04-29 | V3 B100 | |
| [VMM_V3_3a](http://aminet.net/util/misc/VMM_V3_3a.lha) | Unknown | PASS (2026-12-06) | 3905 | 1996-07-26 | Unknown | |
| [VS122](http://aminet.net/util/misc/VS122.lha) | PASS (2020-08-21) | PASS (2026-12-06) | 2645 | 1994-12-16 | Unknown | |
| [VTrainer_v42](http://aminet.net/misc/edu/VTrainer_v42.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2035 | 1995-11-03 | Unknown | Execution: VTrainer_v4.2/HD-Install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A Work:C (dir ----rwed); only in A Work:C/AmigaGuide (6656 bytes ----rwed); only in A Work:Libs (dir ----rwed); only in A Work:Libs/amigaguide.library (63840 bytes ----rwed). Cause: (set device (getdevice progpath)) (line 59), with progpath Work:VTrainer_v4.2, which does not exist yet; AmigaGuide and amigaguide.library then go to device:C and device:Libs. Commodore's Installer 43.3 gives Work:'s device, so they go to Work:C and Work:Libs. InstallerLG's n_getdevice (src/probe.c) falls back to the current directory when Lock() fails, so it gives the device of Rig:, the script's volume, and writes Rig:C/AmigaGuide and Rig:Libs/amigaguide.library (seen in the run's Rig drawer; the rig compares only Rig:pkg there). |
| [VWorlds30](http://aminet.net/misc/sci/VWorlds30.lha) | Unknown | PASS (2026-12-06) | 2505 | 1997-11-10 | 3.0 | |
| [ValCalc](http://aminet.net/misc/math/ValCalc.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 2036 | 1996-02-10 | Unknown | |
| [VarIOUsr](http://aminet.net/driver/other/VarIOUsr.lha) | Unknown | PASS (2026-12-06) | 2801 | 2002-12-15 | 37.20 | |
| [Vark15](http://aminet.net/util/wb/Vark15.lha) | Unknown | PASS (2026-12-06) | 2514 | 1996-08-30 | Unknown | |
| [Verbes1_4](http://aminet.net/misc/edu/Verbes1_4.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 1937 | 1995-05-12 | Unknown | |
| [VerbesRegPch13](http://aminet.net/misc/edu/VerbesRegPch13.lha) | Unknown | PASS (2026-12-06) | 2014 | 1996-03-27 | Unknown | |
| [Verbes](http://aminet.net/misc/edu/Verbes.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 2374 | 1996-03-09 | 1.7 | |
| [Vermone2](http://aminet.net/game/actio/Vermone2.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 2426 | 1997-10-13 | 1.1 | |
| [VersCheckGUI](http://aminet.net/util/cli/VersCheckGUI.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2162 | 2000-01-12 | 1.7a | |
| [VersCheckV2](http://aminet.net/util/cli/VersCheckV2.lha) | PASS (2020-07-07) | PASS (2026-12-06) | 2316 | 2000-03-27 | 2.20.2a | |
| [VersCheck](http://aminet.net/util/cli/VersCheck.lha) | Unknown | FAIL (2026-12-06) | 2243 | 1999-12-16 | 2.19 | Syntax: VersCheckInstallScript line 36: missing ')' at the end of line 31, (set #txt_release ...). |
| [VersCv2Fix1](http://aminet.net/util/cli/VersCv2Fix1.lha) | Unknown | PASS (2026-12-06) | 2124 | 1999-12-19 | 2.19 | |
| [VersionHandler](http://aminet.net/dev/misc/VersionHandler.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 2612 | 1997-06-06 | 1.1 | |
| [Vertex2.0_Demo](http://aminet.net/gfx/3d/Vertex2.0_Demo.lha) | PASS (2020-07-20) | PASS (2026-12-06) | 2153 | 1993-07-10 | Unknown | |
| [ViNCEd](http://aminet.net/util/shell/ViNCEd.lha) | PASS (2020-05-23) | PASS (2026-12-06) | 14619 | 2026-11-08 | 3.110 | |
| [ViNCUpdate](http://aminet.net/util/shell/ViNCUpdate.lha) | Unknown | PASS (2026-12-06) | 2475 | 1999-07-06 | 3.69.1 | |
| [Viaduct_FR](http://aminet.net/misc/emu/Viaduct_FR.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 871 | 2026-03-30 | 1.5 | |
| [VideoArchiv_20](http://aminet.net/biz/dbase/VideoArchiv_20.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2351 | 1996-05-09 | 2.0 | |
| [VideoMaxe446](http://aminet.net/biz/dbase/VideoMaxe446.lha) | PASS (2020-05-09) | PASS (2026-12-06) | 2430 | 1995-05-29 | Unknown | |
| [VideoText](http://aminet.net/driver/other/VideoText.lha) | Unknown | PASS (2026-12-06) | 2956 | 1998-06-01 | 5.41+ | |
| [VieIII](http://aminet.net/game/misc/VieIII.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2865 | 2020-12-12 | 0.19 | |
| [ViewCSV](http://aminet.net/biz/dbase/ViewCSV.lha) | Unknown | PASS (2026-12-06) | 3445 | 2014-03-09 | 1.3 | |
| [ViewDiz-extras](http://aminet.net/util/arc/ViewDiz-extras.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2337 | 1998-10-25 | 1.0 | |
| [ViewDiz](http://aminet.net/disk/misc/ViewDiz.lha) | PASS (2020-05-03) | PASS (2026-12-06) | 2349 | 2000-02-03 | 1.00 | |
| [ViewTool](http://aminet.net/gfx/show/ViewTool.lha) | Unknown | PASS (2026-12-06) | 2333 | 1998-04-06 | 0.97 | |
| [ViewerPrefs](http://aminet.net/util/wb/ViewerPrefs.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2348 | 1998-03-17 | 1.3a | |
| [Vim_8.0-i386-aros](http://aminet.net/text/edit/Vim_8.0-i386-aros.lha) | PASS (2020-05-23) | Unknown | | | Unknown | |
| [Vim_8.0-mos](http://aminet.net/text/edit/Vim_8.0-mos.lha) | PASS (2020-05-23) | Unknown | | | Unknown | |
| [Vim_8.1-i386-aros](http://aminet.net/text/edit/Vim_8.1-i386-aros.lha) | PASS (2018-09-19) | Unknown | | | Unknown | |
| [Vim_8.1-ppc-morphos](http://aminet.net/text/edit/Vim_8.1-ppc-morphos.lha) | PASS (2018-09-19) | Unknown | | | Unknown | |
| [Vim_8.2-i386-aros](http://aminet.net/text/edit/Vim_8.2-i386-aros.lha) | PASS (2020-05-23) | Unknown | | | Unknown | |
| [Vim_8.2-ppc-amigaos](http://aminet.net/text/edit/Vim_8.2-ppc-amigaos.lha) | PASS (2020-05-23) | Unknown | | | Unknown | |
| [Vim_8.2-ppc-morphos](http://aminet.net/text/edit/Vim_8.2-ppc-morphos.lha) | PASS (2020-05-23) | Unknown | | | Unknown | |
| [Vinci26](http://aminet.net/text/show/Vinci26.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2204 | 1997-05-05 | Unknown | |
| [ViperDaemon](http://aminet.net/comm/misc/ViperDaemon.lha) | Unknown | PASS (2026-12-06) | 2398 | 1999-09-23 | 1.0 | |
| [ViperTools](http://aminet.net/comm/misc/ViperTools.lha) | PASS (2020-08-18) | PASS (2026-12-06) | 2278 | 1999-12-13 | 1.1 | |
| [VirTerm](http://aminet.net/comm/misc/VirTerm.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2745 | 1997-08-20 | 1.1 | |
| [VirTerm](http://aminet.net/comm/tcp/VirTerm.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2507 | 1997-08-20 | 1.1 | |
| [VirtualFloppy](http://aminet.net/disk/misc/VirtualFloppy.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 5895 | 1997-12-24 | Unknown | |
| [VirtualWorlds](http://aminet.net/dev/misc/VirtualWorlds.lha) | Unknown | PASS (2026-12-06) | 2573 | 1995-02-14 | Unknown | |
| [VirusContrl50](http://aminet.net/util/virus/VirusContrl50.lha) | Unknown | PASS (2026-12-06) | 2373 | 1995-03-05 | Unknown | |
| [VirusExecutor](http://aminet.net/util/virus/VirusExecutor.lha) | PASS (2020-08-18) | PASS (2026-12-06) | 3254 | 2003-11-24 | 2.31 | |
| [VirusZ](http://aminet.net/util/virus/VirusZ.lha) | PASS (2020-07-15) | PASS (2026-12-06) | 11673 | 2021-09-20 | 1.04ß | |
| [Virus_CheckerP](http://aminet.net/util/virus/Virus_CheckerP.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 1815 | 2001-03-24 | 1.1 | Execution: virus_checkeriipl/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "VCPrefs.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/VCPrefs.catalog (3828 bytes ----rwed); only in B System:Locale/Catalogs/Polski/Virus_CheckerII.catalog (10708 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [Virus_ChkII_PL](http://aminet.net/util/virus/Virus_ChkII_PL.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 1793 | 2001-03-10 | 1.0 | Execution: virus_checkeriipl/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "Virus_CheckerII.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Virus_CheckerII.catalog (10708 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [Visage](http://aminet.net/gfx/show/Visage.lha) | PASS (2020-08-18) | PASS (2026-12-06) | 8220 | 1998-11-03 | 39.22 | |
| [VisageItaCat](http://aminet.net/gfx/show/VisageItaCat.lha) | FAIL (2026-12-07) | PASS (2026-12-06) | 458 | 2026-10-13 | 39.20 | Execution: VisageItaCat/Install_VisageItaCat, InstallerLG 2e47acd. The script copies Visage.catalog to (dest "Locale:Catalogs/Italiano/"); on the rig the italiano drawer is only in LOCALE:'s second directory, System:System/MUI/Locale. Commodore's Installer 43.3 writes System:System/MUI/Locale/Catalogs/italiano/Visage.catalog (3698 bytes) and finishes (rc 0); InstallerLG stops with "Line 27: Could not write to file 'Locale:Catalogs/Italiano/Visage.catalog'" and installs nothing (see man3801). |
| [VisionFX](http://aminet.net/gfx/ifx/VisionFX.lha) | Unknown | PASS (2026-12-06) | 2116 | 1999-08-23 | Unknown | |
| [VisualPrefs](http://aminet.net/util/wb/VisualPrefs.lha) | Unknown | PASS (2026-12-06) | 13245 | 2001-10-21 | 1.5k | |
| [VisualPrefs_HU](http://aminet.net/util/wb/VisualPrefs_HU.lha) | Unknown | PASS (2026-12-06) | 2283 | 2000-12-26 | Unknown | |
| [VitalConnect](http://aminet.net/comm/misc/VitalConnect.lha) | Unknown | PASS (2026-12-06) | 2286 | 1998-11-18 | 2.4 | |
| [VoiceShell](http://aminet.net/util/misc/VoiceShell.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 2715 | 1996-05-03 | 1.33 | |
| [Voimariini](http://aminet.net/text/hyper/Voimariini.lha) | Unknown | PASS (2026-12-06) | 1936 | 1999-07-04 | 1.08 | |
| [Voyager](http://aminet.net/comm/www/Voyager.lha) | PASS (2020-05-08) | PASS (2026-12-06) | 4916 | 1997-05-02 | 2.70 | |
| [v2eth](http://aminet.net/driver/net/v2eth.lha) | Unknown | PASS (2026-12-06) | 373 | 2026-10-01 | 1.0 | |
| [vahunz](http://aminet.net/dev/misc/vahunz.lha) | Unknown | PASS (2026-12-06) | 2531 | 2001-04-26 | Unknown | |
| [vbcc_bin_amigaos68k](http://aminet.net/dev/c/vbcc_bin_amigaos68k.lha) | PASS (2020-06-22) | PASS (2026-12-06) | 6171 | 2025-09-28 | 0.9h patch2 | |
| [vbcc_bin_amigaosppc](http://aminet.net/dev/c/vbcc_bin_amigaosppc.lha) | Unknown | PASS (2026-12-06) | 4205 | 2025-09-28 | 0.9h patch2 | |
| [vbcc_bin_morphos](http://aminet.net/dev/c/vbcc_bin_morphos.lha) | PASS (2020-03-12) | PASS (2026-12-06) | 4465 | 2025-09-28 | 0.9h patch2 | |
| [vbcc_bin_powerup](http://aminet.net/dev/c/vbcc_bin_powerup.lha) | Unknown | PASS (2026-12-06) | 3716 | 2022-04-17 | 0.9h patch 2 | |
| [vbcc_bin_warpos](http://aminet.net/dev/c/vbcc_bin_warpos.lha) | Unknown | PASS (2026-12-06) | 3741 | 2022-04-17 | 0.9h patch 2 | |
| [vbcc_target_m68k-amiga](http://aminet.net/dev/c/vbcc_target_m68k-amiga.lha) | PASS (2020-03-14) | PASS (2026-12-06) | 12475 | 2022-06-19 | 0.9h patch3 | |
| [vbcc_target_m68k-kick13](http://aminet.net/dev/c/vbcc_target_m68k-kick13.lha) | Unknown | PASS (2026-12-06) | 8920 | 2022-06-19 | 0.9h patch3 | |
| [vbcc_target_ppc-amigaos](http://aminet.net/dev/c/vbcc_target_ppc-amigaos.lha) | Unknown | PASS (2026-12-06) | 3760 | 2020-12-02 | 0.9g | |
| [vbcc_target_ppc-morphos](http://aminet.net/dev/c/vbcc_target_ppc-morphos.lha) | PASS (2020-03-14) | PASS (2026-12-06) | 4258 | 2022-06-19 | 0.9h patch3 | |
| [vbcc_target_ppc-powerup](http://aminet.net/dev/c/vbcc_target_ppc-powerup.lha) | Unknown | PASS (2026-12-06) | 3739 | 2020-12-02 | 0.9g | |
| [vbcc_target_ppc-warpos](http://aminet.net/dev/c/vbcc_target_ppc-warpos.lha) | Unknown | PASS (2026-12-06) | 3771 | 2020-12-02 | 0.9g | |
| [vc-2_2](http://aminet.net/driver/other/vc-2_2.lha) | Unknown | PASS (2026-12-06) | 2940 | 1994-11-04 | Unknown | |
| [version](http://aminet.net/util/dopus/version.lha) | PASS (2020-07-30) | PASS (2026-12-06) | 2291 | 2002-11-05 | Unknown | |
| [vgmstream_tnplug](http://aminet.net/mus/play/vgmstream_tnplug.lha) | Unknown | PASS (2026-12-06) | 2541 | 2012-10-03 | 1.1 | |
| [videotitler21](http://aminet.net/gfx/misc/videotitler21.lha) | Unknown | PASS (2026-12-06) | 2137 | 1996-02-29 | Unknown | |
| [viewfont](http://aminet.net/text/font/viewfont.lha) | PASS (2020-07-30) | PASS (2026-12-06) | 2141 | 1998-12-01 | Unknown | |
| [vim-bin](http://aminet.net/text/edit/vim-bin.lha) | Unknown | PASS (2026-12-06) | 3237 | 2006-05-22 | 7.0 | |
| [visual1.00](http://aminet.net/gfx/misc/visual1.00.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 1984 | 1995-03-07 | Unknown | |
| [visual113](http://aminet.net/gfx/misc/visual113.lha) | Unknown | PASS (2026-12-06) | 2105 | 1996-05-31 | Unknown | |
| [visual](http://aminet.net/gfx/misc/visual.lha) | Unknown | Unknown (2026-12-06) | 2226 | 1994-03-15 | Unknown | |
| [visualed](http://aminet.net/dev/e/visualed.lha) | Unknown | PASS (2026-12-06) | 2455 | 1996-03-27 | Unknown | |
| [visualsort115](http://aminet.net/dev/e/visualsort115.lha) | Unknown | Unknown (2026-12-06) | 2423 | 1994-05-10 | Unknown | |
| [vlabtv016](http://aminet.net/gfx/misc/vlabtv016.lha) | Unknown | PASS (2026-12-06) | 2011 | 1997-03-06 | Unknown | |
| [vokabeltr2.3b](http://aminet.net/misc/edu/vokabeltr2.3b.lha) | PASS (2020-07-30) | PASS (2026-12-06) | 1851 | 2000-02-02 | 2.3b | |
| [vokabi2](http://aminet.net/misc/edu/vokabi2.lha) | Unknown | PASS (2026-12-06) | 1766 | 1997-06-08 | 1.0 | |
| [voktd](http://aminet.net/misc/edu/voktd.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 1813 | 1998-11-05 | Unknown | |
| [volchange](http://aminet.net/util/cdity/volchange.lha) | PASS (2020-07-20) | PASS (2026-12-06) | 2135 | 1999-08-27 | 1.10 | |
| [vscan31](http://aminet.net/util/virus/vscan31.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2339 | 1995-11-05 | Unknown | Execution: VS/InstallVS, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:C/FuckChecker (3108 bytes ----rwed); only in A System:L/Bootblock.brainfile (4346 bytes ----rwed); only in A System:Libs/Bootblock.library (3324 bytes ----rwed); only in A System:Libs/unpack.library (43888 bytes ----rwed); only in A System:Locale/Catalogs/dansk (dir ----rwed); only in A System:Locale/Catalogs/dansk/reqtools.catalog (1034 bytes ----rwed); only in A System:Locale/Catalogs/dansk/VirusScanner.catalog (6786 bytes ----rwed); only in A System:Locale/Catalogs/deutsch (dir ----rwed); only in A System:Locale/Catalogs/deutsch/reqtools.catalog (1078 bytes ----rwed); only in A System:Locale/Catalogs/deutsch/VirusScanner.catalog (7904 bytes ----rwed); only in A System:Locale/Catalogs/italiano (dir ----rwed); only in A System:Locale/Catalogs/italiano/reqtools.catalog (1130 bytes ----rwed); only in A System:Locale/Catalogs/italiano/VirusScanner.catalog (7662 bytes ----rwed); only in A System:Locale/Catalogs/svenska/reqtools.catalog (950 bytes ----rwed); changed System:S/user-startup (content 1297 -> 1276 bytes); only in A System:WBStartup/Empty.ct (8485 bytes ----rwed); only in A System:WBStartup/Translations.doc (557 bytes ----rwed); only in A System:WBStartup/VirusScanner.cd (8909 bytes ----rwed). Cause: (copyfiles (all) (source "catalogs/") (dest "locale:catalogs/")) (line 71) copies the drawers dansk, deutsch, italiano and svenska. On the rig dansk and deutsch exist only in the second directory of the LOCALE: multi-assign, System:System/MUI/Locale. Commodore's Installer 43.3 creates them in the first directory, System:Locale/Catalogs, writes the catalogs there and goes on; InstallerLG stops with "Line 81: Could not write to file 'locale:catalogs/dansk/VirusScanner.catalog'" (on its screen), so the rest of the install is only in A. As in convertor, tpaint and man3801. |
| [vtx_dt](http://aminet.net/util/dtype/vtx_dt.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 3696 | 2020-06-29 | 1.6 | Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Devs/DataTypes/CPT-ASCII.info (content 471 -> 467 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed System:Devs/DataTypes/CPT.info (content 471 -> 467 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed System:Devs/DataTypes/Teletext.info (content 4555 -> 4551 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed System:Devs/DataTypes/Videotex.info (content 4555 -> 4551 bytes; known: the same icon but for an empty tool-type list or the order of its tool types). |
