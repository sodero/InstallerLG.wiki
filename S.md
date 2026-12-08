| Installer | Execution            | Syntax            | Downloads | Released   | Version | Comment |
| :-------  | :------------------- | :---------------- | --------: | :--------- | :------ | :------ |
| [SAGADriver](http://aminet.net/driver/other/SAGADriver.lha) | Unknown | PASS (2026-12-06) | 1116 | 2026-03-12 | 3.4 | |
| [SANA2Meter](http://aminet.net/comm/net/SANA2Meter.lha) | Unknown | PASS (2026-12-06) | 2635 | 1996-06-05 | 37.11 | |
| [SCANdalItaCat](http://aminet.net/driver/other/SCANdalItaCat.lha) | Unknown | PASS (2026-12-06) | 2107 | 2025-05-17 | 1.0 | |
| [SCSIBenchItaCat](http://aminet.net/util/moni/SCSIBenchItaCat.lha) | PASS (2020-03-31) | PASS (2026-12-06) | 3032 | 2026-11-11 | 1.1 | |
| [SCSIBench](http://aminet.net/util/moni/SCSIBench.lha) | PASS (2020-08-11) | PASS (2026-12-06) | 2863 | 1996-10-17 | Unknown | |
| [SCSISwitch](http://aminet.net/disk/misc/SCSISwitch.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2316 | 1997-12-24 | 0.1 | |
| [SD3V13](http://aminet.net/disk/misc/SD3V13.lha) | Unknown | Unknown (2026-12-06) | 3981 | 1995-01-18 | Unknown | |
| [SFSGui](http://aminet.net/disk/misc/SFSGui.lha) | PASS (2020-05-09) | PASS (2026-12-06) | 3135 | 1999-12-13 | 2.2 (27/11/99) | |
| [SGrab1.14PL](http://aminet.net/util/wb/SGrab1.14PL.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 1985 | 2001-05-24 | 1.0 | Execution: sgrab1.14pl/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "sgrab.catalog" in line 20.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/sgrab.catalog (1494 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [SGrab1.18ISO](http://aminet.net/util/wb/SGrab1.18ISO.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2004 | 2001-10-11 | 1.0 | Execution: sgrab1.18iso/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "sgrab.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/sgrab.catalog (1358 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [SGrab1.18PL](http://aminet.net/util/wb/SGrab1.18PL.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2056 | 2001-10-11 | 1.0 | Execution: sgrab1.18pl/Install, InstallerLG d4ad6bc. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "sgrab.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/sgrab.catalog (1358 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [SHE950425](http://aminet.net/comm/fido/SHE950425.lha) | Unknown | Unknown (2026-12-06) | 1867 | 1995-04-28 | Unknown | |
| [SHELTER275](http://aminet.net/comm/fido/SHELTER275.lha) | Unknown | PASS (2026-12-06) | 1864 | 1995-04-28 | Unknown | |
| [SIM4004](http://aminet.net/misc/emu/SIM4004.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2750 | 2003-11-16 | 1.0.1 | |
| [SMB-ConnectItaCat](http://aminet.net/comm/tcp/SMB-ConnectItaCat.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2669 | 2021-01-06 | 1.0 | Execution: SMB-ConnectItaCat/Install_SMB-ConnectItaCat, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:System/MUI/Locale/Catalogs/italiano/SMB-Handler.catalog (1576 bytes ----rw-d); only in A System:System/MUI/Locale/Catalogs/italiano/SMB-Net.catalog (1152 bytes ----rw-d). Cause: (makedir "Locale:Catalogs/Italiano/") (line 14), then (copylib (source "SMB-Handler.catalog") (dest "Locale:Catalogs/italiano/")) (lines 21-27) and the same for SMB-Net.catalog (lines 30-36). On the rig italiano exists only in the second directory of the LOCALE: multi-assign, System:System/MUI/Locale, so neither Installer makes a drawer. Commodore's Installer 43.3 writes SMB-Handler.catalog and SMB-Net.catalog there; InstallerLG stops at the first with "Line 27: Could not write to file 'Locale:Catalogs/italiano/SMB-Handler.catalog'" (on its screen). The same script as RoadShowItaCat; as in mumo40 and nvcontrol. (Run with the script passed by its name; before, Commodore's window title reset the Amiga.) |
| [SMBMounter](http://aminet.net/comm/net/SMBMounter.lha) | PASS (2020-07-04) | PASS (2026-12-06) | 9765 | 2017-05-18 | 1.5 | |
| [SMSEngineerMUI](http://aminet.net/comm/tcp/SMSEngineerMUI.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2486 | 2000-11-17 | 1.0.8pre | |
| [SMSMasterMUI](http://aminet.net/comm/tcp/SMSMasterMUI.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2394 | 2000-08-18 | 1.0pre | Execution: Install_SMSMasterMUI, InstallerLG d4ad6bc. Commodore's Installer ran the script with line 11: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Line 3 is (effect "lower_right" "radial" $FFFFF0 $222222), a function of Installer 44 that Commodore's Installer 43.3 does not have: it stops there with "Interpreter: Executing non-function in line 3." (on the screen: its log has no line yet) and installs nothing. InstallerLG runs the effect and the rest of the script and installs (changed System:Fonts/topaz.font (comment "" -> "BlitzEngineers"); changed System:Fonts/topaz/11 (comment "" -> "BlitzEngineers"); only in B Work:SMSMasterMUI (dir ----rwed); only in B Work:SMSMasterMUI/Catalogs (dir ----rwed); only in B Work:SMSMasterMUI/Catalogs/deutsch (dir ----rwed); only in B Work:SMSMasterMUI/Catalogs/deutsch/smsmaster.catalog (1410 bytes ----rwed); only in B Work:SMSMasterMUI/Catalogs/smsmaster-deutsch.cd (1771 bytes ----rwed); only in B Work:SMSMasterMUI/Catalogs/smsmaster-english.cd (1631 bytes ----rwed); only in B Work:SMSMasterMUI/Catalogs/smsmaster-svenska.cd (1668 bytes ----rwed); only in B Work:SMSMasterMUI/gateway.dat (2502 bytes ----rwed); only in B Work:SMSMasterMUI/GsmNetworks.dat (3768 bytes ----rwed); only in B Work:SMSMasterMUI/SMSAnim (43870 bytes ----rwed); only in B Work:SMSMasterMUI/SMSmasterMUI (167844 bytes ----rwed); only in B Work:SMSMasterMUI/SMSmasterMUI.info (3149 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [SMSrc](http://aminet.net/util/boot/SMSrc.lha) | Unknown | PASS (2026-12-06) | 2028 | 1996-04-03 | 1.45 | |
| [SM_Bounce_68k](http://aminet.net/util/libs/SM_Bounce_68k.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2402 | 1998-06-12 | 1.0 | |
| [SM_Bounce_PPC](http://aminet.net/util/libs/SM_Bounce_PPC.lha) | Unknown | PASS (2026-12-06) | 2929 | 1998-06-12 | 1.0 | |
| [SM_Morph3D_68k](http://aminet.net/util/libs/SM_Morph3D_68k.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2533 | 1998-06-12 | 1.0 | |
| [SM_Morph3D_PPC](http://aminet.net/util/libs/SM_Morph3D_PPC.lha) | Unknown | PASS (2026-12-06) | 2812 | 1998-06-12 | 1.0 | |
| [SM_Olympic_68k](http://aminet.net/util/libs/SM_Olympic_68k.lha) | Unknown | PASS (2026-12-06) | 2385 | 1998-06-12 | 1.0 | |
| [SM_Olympic_PPC](http://aminet.net/util/libs/SM_Olympic_PPC.lha) | Unknown | PASS (2026-12-06) | 2739 | 1998-06-12 | 1.0 | |
| [SM_Wave_68k](http://aminet.net/util/libs/SM_Wave_68k.lha) | Unknown | PASS (2026-12-06) | 2395 | 1998-06-12 | 1.0 | |
| [SM_Wave_PPC](http://aminet.net/util/libs/SM_Wave_PPC.lha) | Unknown | PASS (2026-12-06) | 2780 | 1998-06-12 | 1.0 | |
| [SMenu11](http://aminet.net/util/cdity/SMenu11.lha) | PASS (2020-08-18) | PASS (2026-12-06) | 2065 | 1995-06-07 | Unknown | |
| [SN_Bul21](http://aminet.net/comm/cnet/SN_Bul21.lha) | PASS (2020-03-03) | PASS (2026-12-06) | 1851 | 1996-01-10 | Unknown | |
| [SN_CSt11](http://aminet.net/comm/cnet/SN_CSt11.lha) | PASS (2020-03-03) | PASS (2026-12-06) | 1894 | 1996-01-10 | Unknown | |
| [SN_DMn10](http://aminet.net/comm/cnet/SN_DMn10.lha) | PASS (2020-05-23) | PASS (2026-12-06) | 1865 | 1995-10-24 | Unknown | |
| [SN_LFg33](http://aminet.net/comm/cnet/SN_LFg33.lha) | PASS (2020-05-23) | PASS (2026-12-06) | 1898 | 1995-10-24 | Unknown | |
| [SN_MMa11](http://aminet.net/comm/cnet/SN_MMa11.lha) | PASS (2020-05-23) | PASS (2026-12-06) | 1827 | 1995-10-24 | Unknown | |
| [SN_MRc11](http://aminet.net/comm/cnet/SN_MRc11.lha) | PASS (2020-03-03) | PASS (2026-12-06) | 1854 | 1996-01-10 | Unknown | |
| [SN_RFI10](http://aminet.net/comm/cnet/SN_RFI10.lha) | PASS (2020-05-23) | PASS (2026-12-06) | 1832 | 1995-12-20 | Unknown | |
| [SN_Run31](http://aminet.net/comm/cnet/SN_Run31.lha) | PASS (2020-05-23) | PASS (2026-12-06) | 1897 | 1995-12-20 | Unknown | |
| [SN_UoM13](http://aminet.net/comm/cnet/SN_UoM13.lha) | PASS (2020-05-23) | PASS (2026-12-06) | 1844 | 1995-10-24 | Unknown | |
| [SOpt](http://aminet.net/dev/basic/SOpt.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2478 | 1997-09-17 | 2.28 | |
| [SP-ProjectMan](http://aminet.net/dev/misc/SP-ProjectMan.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2378 | 1998-02-21 | 1.01 | |
| [SPLibUsr](http://aminet.net/mus/play/SPLibUsr.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2410 | 1997-08-16 | Unknown | |
| [SPlayLib31](http://aminet.net/mus/play/SPlayLib31.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2357 | 1994-12-02 | Unknown | Execution: superplay-lib/Install_Libs.script, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file ":superplay-Library/libs/superplay.library" in line 5.". |
| [SPlayer_v1.9e](http://aminet.net/mus/play/SPlayer_v1.9e.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2344 | 2000-03-02 | Unknown | |
| [SQLMan](http://aminet.net/biz/dbase/SQLMan.lha) | PASS (2019-07-28) | PASS (2026-12-06) | 5580 | 2025-02-16 | 0.6 | |
| [SSClock](http://aminet.net/util/boot/SSClock.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2045 | 1998-04-14 | Unknown | |
| [SSProDisk1a](http://aminet.net/gfx/3d/SSProDisk1a.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2215 | 1999-03-03 | 6.1c | |
| [ST210](http://aminet.net/driver/print/ST210.lha) | Unknown | PASS (2026-12-06) | 6380 | 1996-01-15 | 2.10b | |
| [ST25th-Patch](http://aminet.net/game/patch/ST25th-Patch.lha) | Unknown | PASS (2026-12-06) | 312 | 2026-10-03 | 1.2 | |
| [STFax3032bUpd](http://aminet.net/comm/misc/STFax3032bUpd.lha) | Unknown | PASS (2026-12-06) | 2429 | 1998-05-02 | 3.2b | |
| [STFax3033bUpd](http://aminet.net/comm/misc/STFax3033bUpd.lha) | Unknown | PASS (2026-12-06) | 2581 | 1998-07-08 | 3.3b | |
| [STFax3034Upd](http://aminet.net/comm/misc/STFax3034Upd.lha) | Unknown | PASS (2026-12-06) | 2411 | 1998-08-19 | 3.4 | |
| [STFax3035Upd](http://aminet.net/comm/misc/STFax3035Upd.lha) | Unknown | PASS (2026-12-06) | 2248 | 1998-10-13 | 3.5 | |
| [STFax3036Upd](http://aminet.net/comm/misc/STFax3036Upd.lha) | Unknown | PASS (2026-12-06) | 2291 | 1998-12-07 | 3.6 | |
| [STFax3036bUpd](http://aminet.net/comm/misc/STFax3036bUpd.lha) | Unknown | PASS (2026-12-06) | 2327 | 1998-12-12 | 3.6b | |
| [STFax3037Upd](http://aminet.net/comm/misc/STFax3037Upd.lha) | Unknown | PASS (2026-12-06) | 2320 | 1998-12-23 | 3.7 | |
| [STFax3038Upd](http://aminet.net/comm/misc/STFax3038Upd.lha) | Unknown | PASS (2026-12-06) | 2556 | 1999-03-27 | 3.8 | |
| [STFax31Upd](http://aminet.net/comm/misc/STFax31Upd.lha) | Unknown | PASS (2026-12-06) | 2312 | 1998-01-22 | 3.1 | |
| [STFax32bUpd](http://aminet.net/comm/misc/STFax32bUpd.lha) | Unknown | PASS (2026-12-06) | 2606 | 1998-05-02 | 3.2b | |
| [STFax33bUpd](http://aminet.net/comm/misc/STFax33bUpd.lha) | Unknown | PASS (2026-12-06) | 2288 | 1998-07-08 | 3.3b | |
| [STFax34Upd](http://aminet.net/comm/misc/STFax34Upd.lha) | Unknown | PASS (2026-12-06) | 2356 | 1998-08-19 | 3.4 | |
| [STFax35Upd](http://aminet.net/comm/misc/STFax35Upd.lha) | Unknown | PASS (2026-12-06) | 2285 | 1998-10-13 | 3.5 | |
| [STFax36Upd](http://aminet.net/comm/misc/STFax36Upd.lha) | Unknown | PASS (2026-12-06) | 2365 | 1998-12-08 | 3.6 | |
| [STFax36bUpd](http://aminet.net/comm/misc/STFax36bUpd.lha) | Unknown | PASS (2026-12-06) | 2264 | 1998-12-12 | 3.6b | |
| [STFax37Upd](http://aminet.net/comm/misc/STFax37Upd.lha) | Unknown | PASS (2026-12-06) | 2342 | 1998-12-23 | 3.7 | |
| [STFax38Upd](http://aminet.net/comm/misc/STFax38Upd.lha) | Unknown | PASS (2026-12-06) | 2276 | 1999-03-27 | 3.8 | |
| [STFax41Upd](http://aminet.net/comm/misc/STFax41Upd.lha) | Unknown | PASS (2026-12-06) | 2611 | 2000-02-29 | 4.1 | |
| [STFax45Upd](http://aminet.net/comm/misc/STFax45Upd.lha) | Unknown | PASS (2026-12-06) | 2620 | 2012-03-31 | 4.5 | |
| [STFax4Demo](http://aminet.net/comm/misc/STFax4Demo.lha) | Unknown | PASS (2026-12-06) | 2471 | 1999-10-26 | 4.0 | |
| [STFax4](http://aminet.net/comm/misc/STFax4.lha) | Unknown | PASS (2026-12-06) | 4007 | 2003-10-25 | 4.0 | |
| [STIMP_geom](http://aminet.net/gfx/pbm/STIMP_geom.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 5957 | 1999-01-10 | V1.01 | Execution: STIMP_geom/Install, InstallerLG d4ad6bc. Commodore's Installer ran the script with line 10: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "GFX:STIMP" in line 61.". |
| [STIMP_noise](http://aminet.net/gfx/pbm/STIMP_noise.lha) | Unknown | PASS (2026-12-06) | 6010 | 1999-01-10 | 1.04 | |
| [SVConvert15](http://aminet.net/util/dopus/SVConvert15.lha) | Unknown | PASS (2026-12-06) | 1951 | 2000-01-27 | Unknown | |
| [SView5-68k](http://aminet.net/gfx/misc/SView5-68k.lha) | Unknown | PASS (2026-12-06) | 5690 | 2009-04-08 | 2.70 (7.4.2009) | |
| [SWOSEd](http://aminet.net/game/edit/SWOSEd.lha) | PASS (2020-07-20) | PASS (2026-12-06) | 2896 | 1999-04-23 | Unknown | |
| [SWSyncTool_FR](http://aminet.net/disk/bakup/SWSyncTool_FR.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2394 | 2020-12-11 | 1.8 | |
| [SWitch_new](http://aminet.net/util/cdity/SWitch_new.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2424 | 2020-11-16 | 1.3 | |
| [Safe14_5](http://aminet.net/util/virus/Safe14_5.lha) | PASS (2020-08-11) | PASS (2026-12-06) | 6698 | 2001-01-07 | 14.5 (01.01.2001) | |
| [Safe](http://aminet.net/util/virus/Safe.lha) | Unknown | PASS (2026-12-06) | 7305 | 2002-06-23 | 18.0 (20.06.2002) | |
| [SamClock_2.0](http://aminet.net/util/time/SamClock_2.0.lha) | PASS (2020-10-03) | PASS (2026-12-06) | 2026 | 1997-01-16 | Unknown | |
| [SamX26](http://aminet.net/mus/midi/SamX26.lha) | Unknown | PASS (2026-12-06) | 2488 | 2001-12-06 | 2.6 | |
| [SampleE](http://aminet.net/mus/edit/SampleE.lha) | PASS (2020-08-11) | PASS (2026-12-06) | 3357 | 2000-04-19 | V4.08 | |
| [SaugInfo](http://aminet.net/comm/ambos/SaugInfo.lha) | PASS (2020-05-04) | PASS (2026-12-06) | 1944 | 1995-12-19 | 1.0 | |
| [SavePage](http://aminet.net/comm/www/SavePage.lha) | Unknown | PASS (2026-12-06) | 2728 | 1999-02-15 | 1.0 | |
| [Savvy](http://aminet.net/comm/net/Savvy.lha) | PASS (2020-10-25) | PASS (2026-12-06) | 2862 | 2005-02-14 | 1.0 | |
| [Scalos-OPM](http://aminet.net/util/wb/Scalos-OPM.lha) | Unknown | PASS (2026-12-06) | 2147 | 2003-02-23 | 3.1 | |
| [Scalos](http://aminet.net/util/wb/Scalos.lha) | PASS (2020-08-18) | PASS (2026-12-06) | 5302 | 2000-04-19 | 1.2b | |
| [Scalos_Informa](http://aminet.net/util/wb/Scalos_Informa.lha) | Unknown | PASS (2026-12-06) | 2166 | 2001-10-07 | 3.0b (12.09.2001) | |
| [Scalos_PL](http://aminet.net/util/wb/Scalos_PL.lha) | Unknown | PASS (2026-12-06) | 2115 | 2003-04-26 | Unknown | |
| [Scalos_Rename](http://aminet.net/util/wb/Scalos_Rename.lha) | Unknown | PASS (2026-12-06) | 2077 | 2001-10-07 | 40.7 (27.09.2001) | |
| [ScanCenter](http://aminet.net/gfx/misc/ScanCenter.lha) | PASS (2020-10-03) | PASS (2026-12-06) | 1901 | 1997-04-09 | 1.3 | |
| [ScanQuix5ItaCat](http://aminet.net/driver/other/ScanQuix5ItaCat.lha) | PASS (2020-06-27) | PASS (2026-12-06) | 3244 | 2026-11-23 | 1.2b | |
| [ScanTek4_6](http://aminet.net/driver/other/ScanTek4_6.lha) | PASS (2020-08-11) | PASS (2026-12-06) | 2633 | 2002-02-08 | 4.6 | |
| [ScanTrax](http://aminet.net/driver/other/ScanTrax.lha) | Unknown | PASS (2026-12-06) | 2627 | 1999-04-01 | 2.2 | |
| [ScanWWW](http://aminet.net/comm/www/ScanWWW.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2443 | 1997-03-03 | V1.4 | |
| [Scatterbrain11](http://aminet.net/biz/dbase/Scatterbrain11.lha) | PASS (2020-03-16) | PASS (2026-12-06) | 2317 | 1994-08-27 | Unknown | |
| [Scene-Handler](http://aminet.net/gfx/conv/Scene-Handler.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2225 | 2000-02-24 | 1.0.0 | |
| [Sched120](http://aminet.net/biz/misc/Sched120.lha) | PASS (2020-03-18) | PASS (2026-12-06) | 2179 | 1994-04-27 | Unknown | |
| [Schlachtfeld](http://aminet.net/game/strat/Schlachtfeld.lha) | Unknown | PASS (2026-12-06) | 2364 | 1999-02-01 | 2 | |
| [Scion508](http://aminet.net/biz/dbase/Scion508.lha) | Unknown | PASS (2026-12-06) | 2750 | 1999-02-22 | 5.08 | |
| [ScionDT](http://aminet.net/util/dtype/ScionDT.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2083 | 1998-02-14 | 39.2 | |
| [ScionsPreview2](http://aminet.net/game/demo/ScionsPreview2.lha) | Unknown | PASS (2026-12-06) | 2550 | 1997-02-14 | Unknown | |
| [ScoutItaCat](http://aminet.net/util/moni/ScoutItaCat.lha) | PASS (2020-03-31) | PASS (2026-12-06) | 3519 | 2026-03-20 | 1.2 | |
| [ScreenFool30](http://aminet.net/util/misc/ScreenFool30.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2157 | 1994-10-25 | Unknown | Execution: ScreenFool/Install-ScreenFool, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:WBStartup/ScreenFool-AP.info (content 869 -> 855 bytes). Commodore's log ends with "COPYFILES: Problem with source file/drawer "Catalogs" in line 186.". Cause: (settooltype "DONOTWAIT" "") on ScreenFool-AP's icon, which already has a bare DONOTWAIT: Commodore's Installer 43.3 appends a second DONOTWAIT (14 bytes), InstallerLG finds the one there and leaves it. A probe on the rig with a copy of the icon gives the same; a tool type the icon does not have yet, and NAME=value ones, come out alike. Both set CX_POPUP=YES to NO (one byte less), so B is a byte smaller than the archive's icon and A 13 bytes larger. |
| [ScreenMaster](http://aminet.net/util/wb/ScreenMaster.lha) | PASS (2020-10-03) | PASS (2026-12-06) | 2051 | 1995-12-13 | 1.0 | |
| [ScreenMugShot](http://aminet.net/gfx/misc/ScreenMugShot.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2217 | 1997-06-06 | 1.1 | |
| [ScreenSelect](http://aminet.net/util/cdity/ScreenSelect.lha) | PASS (2020-10-03) | PASS (2026-12-06) | 2100 | 1994-02-03 | Unknown | |
| [ScreenSurfV24](http://aminet.net/util/cdity/ScreenSurfV24.lha) | Unknown | PASS (2026-12-06) | 2045 | 1998-11-19 | Unknown | |
| [ScreenTab](http://aminet.net/util/cdity/ScreenTab.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2118 | 1998-03-29 | Unknown | |
| [ScreenTab_3_2](http://aminet.net/util/cdity/ScreenTab_3_2.lha) | Unknown | PASS (2026-12-06) | 2981 | 1997-04-11 | 3.2 | |
| [ScriptFTP](http://aminet.net/comm/misc/ScriptFTP.lha) | PASS (2020-10-03) | PASS (2026-12-06) | 2345 | 1997-01-06 | 1.2 | |
| [ScriptFile301](http://aminet.net/disk/cdrom/ScriptFile301.lha) | Unknown | PASS (2026-12-06) | 2001 | 1997-12-24 | Unknown | |
| [ScriptMaker20](http://aminet.net/util/misc/ScriptMaker20.lha) | PASS (2020-10-25) | PASS (2026-12-06) | 2207 | 1995-06-28 | 2.0 | |
| [Script_dt](http://aminet.net/util/dtype/Script_dt.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2442 | 1997-03-28 | Unknown | |
| [Scsi_ListV1.5](http://aminet.net/disk/misc/Scsi_ListV1.5.lha) | Unknown | PASS (2026-12-06) | 2508 | 1996-11-18 | 1.5 | |
| [ScummVM_ECS_030](http://aminet.net/game/misc/ScummVM_ECS_030.lha) | PASS (2020-07-07) | Unknown (2026-12-06) | 7696 | 2026-09-04 | 1.6.0.06 | |
| [SDL 2](https://www.morphos-storage.net/?id=1715242) | PASS (2023-01-28) | Unknown | | | Unknown | Fixed failure (getversion). |
| [Search1.2PL](http://aminet.net/util/cli/Search1.2PL.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 1383 | 2001-10-21 | 1.0 | Execution: search1.2pl/Install, InstallerLG d4ad6bc. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "Search.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Search.catalog (648 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [SearchGuide](http://aminet.net/text/hyper/SearchGuide.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 1353 | 1997-01-06 | 0.8.2.3 | Execution: SearchGuide/Install/Install_SearchGuide, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:System/MUI/Locale/Catalogs/deutsch/SearchGuide.catalog (404 bytes ----rwed); only in A System:System/MUI/Locale/Catalogs/français/SearchGuide.catalog (380 bytes ----rwed); only in A System:System/MUI/Locale/Catalogs/italiano/SearchGuide.catalog (426 bytes ----rwed); only in A System:System/MUI/Locale/Catalogs/nederlands/SearchGuide.catalog (412 bytes ----rwed); only in A System:System/MUI/Locale/Catalogs/polski/SearchGuide.catalog (394 bytes ----rwed). Cause: the catalogs are copied with (optional "nofail"). Where the language drawer exists only in the second directory of the LOCALE: multi-assign, System:System/MUI/Locale (deutsch, français, italiano, nederlands, polski), InstallerLG skips the copy without a word; Commodore's Installer 43.3 writes the catalog there. Drawers in System:Locale/Catalogs or new ones (norsk, svenska) get theirs with both (as in tpaint; see man3801). |
| [SecondSpin_Ins](http://aminet.net/mus/misc/SecondSpin_Ins.lha) | Unknown | PASS (2026-12-06) | 2336 | 2000-02-26 | 2.00 | |
| [Sensei](http://aminet.net/driver/other/Sensei.lha) | Unknown | PASS (2026-12-06) | 3751 | 2022-12-15 | 1.6 | |
| [SeqGen](http://aminet.net/misc/sci/SeqGen.lha) | PASS (2020-10-22) | PASS (2026-12-06) | 1880 | 1997-01-24 | V1.1 | |
| [SerPrefs](http://aminet.net/util/sys/SerPrefs.lha) | Unknown | PASS (2026-12-06) | 2253 | 1999-01-03 | 42.2 | |
| [SerialMouseD](http://aminet.net/driver/input/SerialMouseD.lha) | PASS (2020-05-17) | PASS (2026-12-06) | 4350 | 1999-02-07 | Unknown | |
| [SerialPrefs292](http://aminet.net/util/sys/SerialPrefs292.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2436 | 1998-02-16 | Unknown | Execution: serialprefs_2.9.2/Install_Eng, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:Prefs/SerialPrefs.info (content 534 -> 534 bytes; protection ----rwed -> ----rw-d). Cause: (copyfiles (source "icons/NN") (newname "SerialPrefs.info") (noposition)) copies an icon on its own. Commodore's Installer 43.3 leaves such an icon as it is, byte for byte and ----rwed as in the archive; InstallerLG resets its position and writes it again with PutDiskObject, which leaves it ----rw-d. A probe on the rig: Commodore's ignores (noposition) for an icon copied as a file of its own (named .info, or given a .info newname) and for the icon of a file whose name contains ".info"; the icon of a plain file copied with (infos) comes out alike in both. |
| [SetBuf128](http://aminet.net/util/wb/SetBuf128.lha) | PASS (2020-08-11) | PASS (2026-12-06) | 2055 | 1995-07-20 | Unknown | |
| [SetDST](http://aminet.net/util/time/SetDST.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 7609 | 2001-03-24 | 1.9 | |
| [SetupLJ](http://aminet.net/text/print/SetupLJ.lha) | Unknown | PASS (2026-12-06) | 2023 | 2005-05-28 | 1.0 | |
| [ShadowofTimeD](http://aminet.net/game/demo/ShadowofTimeD.lha) | Unknown | PASS (2026-12-06) | 2055 | 1998-07-09 | 1.1 | |
| [ShadowofTime_D](http://aminet.net/game/demo/ShadowofTime_D.lha) | Unknown | PASS (2026-12-06) | 1997 | 1998-07-09 | 1.1 | |
| [Shania](http://aminet.net/util/wb/Shania.lha) | PASS (2020-10-03) | PASS (2026-12-06) | 2175 | 1999-05-02 | Unknown | |
| [ShazzaN](http://aminet.net/gfx/show/ShazzaN.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2053 | 2021-04-11 | 1.0 | |
| [ShellBench](http://aminet.net/util/wb/ShellBench.lha) | PASS (2020-10-03) | PASS (2026-12-06) | 2004 | 1996-04-09 | 1.3 | |
| [ShellScr](http://aminet.net/util/shell/ShellScr.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2599 | 2000-02-08 | Unknown | |
| [Sherman_blanke](http://aminet.net/util/blank/Sherman_blanke.lha) | Unknown | PASS (2026-12-06) | 2273 | 2002-02-08 | Unknown | |
| [Sherman_update](http://aminet.net/util/blank/Sherman_update.lha) | Unknown | PASS (2026-12-06) | 1753 | 2002-02-25 | 1.1 | |
| [Shooter](http://aminet.net/game/demo/Shooter.lha) | PASS (2020-08-11) | PASS (2026-12-06) | 1978 | 1996-08-17 | Unknown | |
| [ShortQtG](http://aminet.net/util/arc/ShortQtG.lha) | Unknown | PASS (2026-12-06) | 2330 | 1997-11-10 | Unknown | |
| [ShortQtv14](http://aminet.net/util/arc/ShortQtv14.lha) | Unknown | PASS (2026-12-06) | 2434 | 1996-06-26 | 1.4 | |
| [Show1.0](http://aminet.net/util/misc/Show1.0.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2508 | 1994-12-09 | Unknown | |
| [Show2.11.6ISO](http://aminet.net/gfx/show/Show2.11.6ISO.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2113 | 2001-09-09 | 1.0 | Execution: show2.11.6iso/Install, InstallerLG d4ad6bc. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "Show.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Show.catalog (12680 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [ShowAmiga96](http://aminet.net/util/boot/ShowAmiga96.lha) | Unknown | PASS (2026-12-06) | 2992 | 2000-02-26 | 2.3c (25.02.2000) | |
| [ShowAmiga96_Up](http://aminet.net/util/boot/ShowAmiga96_Up.lha) | Unknown | PASS (2026-12-06) | 2230 | 2000-02-27 | 2.3c (25.02.2000) | |
| [ShowConfigEnh](http://aminet.net/util/sys/ShowConfigEnh.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2317 | 1996-04-17 | 2.0 | Execution: ShowConfigEnh-Install/ShowConfigEnh-Install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:Libs/expname.library (8292 bytes ----rwed); only in A System:Tools/ShowConfigEnh (6084 bytes ----rwed); only in A System:Tools/ShowConfigEnh.info (826 bytes ----rw-d). Cause: The script sets (user 2), so (askfile (prompt "Please locate your workbench-tool ShowConfig.") (default "SYS:Tools/ShowConfig")) (line 52) is shown, and the rig presses Proceed. Commodore's Installer 43.3 returns SYS:Tools/ShowConfig, whose (getsum) the script knows, and installs ShowConfigEnh and expname.library; InstallerLG shows and returns only SYS:Tools (on its screen) and stops at (getsum #file) with "Line 60: Could not read from file 'SYS:Tools'". IGAskFile (src/gui.c) takes IGDirPart of the default, which cuts an existing file down to its drawer, and without (newpath) uses that as the default: right for askdir, but askfile loses the file (new with the askdir-default merge, d4ad6bc). (Run with the script passed by its name; before, Commodore's window title reset the Amiga.) |
| [ShowDVI1](http://aminet.net/text/tex/ShowDVI1.lha) | Unknown | PASS (2026-12-06) | 1843 | 1996-08-31 | Unknown | |
| [ShutAll_1.01](http://aminet.net/util/cdity/ShutAll_1.01.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2134 | 1996-11-04 | 1.01 | |
| [Sid4Amiga](http://aminet.net/mus/play/Sid4Amiga.lha) | PASS (2020-07-12) | PASS (2026-12-06) | 3924 | 2001-01-08 | 3.32 | |
| [SigArc11](http://aminet.net/util/arc/SigArc11.lha) | Unknown | PASS (2026-12-06) | 2387 | 1995-03-03 | Unknown | |
| [SimpleFTP27_PL](http://aminet.net/comm/tcp/SimpleFTP27_PL.lha) | Unknown | PASS (2026-12-06) | 2381 | 2002-01-19 | 1.0 | |
| [SimpleFTP](http://aminet.net/comm/tcp/SimpleFTP.lha) | Unknown | PASS (2026-12-06) | 3834 | 2000-07-26 | 2.70 | |
| [SimpleFind3PL](http://aminet.net/util/dir/SimpleFind3PL.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2004 | 2001-11-30 | 1.0 | Execution: simplefind3pl/Install, InstallerLG d4ad6bc. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "simplefind3.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/simplefind3.catalog (9682 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [SkandalfoCDP](http://aminet.net/disk/cdrom/SkandalfoCDP.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2083 | 1997-12-24 | 1.7 | Execution: SCDPlayer/Install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:C/Delay (2140 bytes ----rwed); only in B Work:SCDPlayer/Catalogs (dir ----rwed); only in B Work:SCDPlayer/Catalogs.info (1743 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/dansk (dir ----rwed); only in B Work:SCDPlayer/Catalogs/dansk.info (1590 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/dansk/scdp.catalog (2936 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/dansk/scdp.catalog.info (1230 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/deutsch (dir ----rwed); only in B Work:SCDPlayer/Catalogs/deutsch.info (1587 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/deutsch/scdp.catalog (3166 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/deutsch/scdp.catalog.info (1230 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/español (dir ----rwed); only in B Work:SCDPlayer/Catalogs/español.info (1590 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/español/scdp.catalog (3346 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/español/scdp.catalog.info (1230 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/français (dir ----rwed); only in B Work:SCDPlayer/Catalogs/français.info (1587 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/français/scdp.catalog (3262 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/français/scdp.catalog.info (1230 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/norsk (dir ----rwed); only in B Work:SCDPlayer/Catalogs/norsk.info (1590 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/norsk/scdp.catalog (3436 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/norsk/scdp.catalog.info (1230 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/polski (dir ----rwed); only in B Work:SCDPlayer/Catalogs/polski.info (1590 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/polski/scdp.catalog (3148 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/polski/scdp.catalog.info (1230 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/suomi (dir ----rwed); only in B Work:SCDPlayer/Catalogs/suomi.info (1587 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/suomi/scdp.catalog (3152 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/suomi/scdp.catalog.info (1230 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/svenska (dir ----rwed); only in B Work:SCDPlayer/Catalogs/svenska.info (1593 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/svenska/scdp.catalog (2884 bytes ----rwed); only in B Work:SCDPlayer/Catalogs/svenska/scdp.catalog.info (1230 bytes ----rwed); only in B Work:SCDPlayer/Disks (dir ----rwed); only in B Work:SCDPlayer/Images (dir ----rwed); only in B Work:SCDPlayer/Images.info (1724 bytes ----rwed); only in B Work:SCDPlayer/Images/A->B (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Eject (250 bytes ----rwed); only in B Work:SCDPlayer/Images/FastForward (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Next (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Pause (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Play (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Previous (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Program (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Record (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Repeat (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Repeat1 (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Rewind (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Shuffle (250 bytes ----rwed); only in B Work:SCDPlayer/Images/Stop (250 bytes ----rwed); only in B Work:SCDPlayer/Images/VolumeHigh (250 bytes ----rwed); only in B Work:SCDPlayer/Images/VolumeLow (250 bytes ----rwed); only in B Work:SCDPlayer/Rexx (dir ----rwed); only in B Work:SCDPlayer/Rexx.info (1814 bytes ----rwed); only in B Work:SCDPlayer/Rexx/A->B.scdp (932 bytes ----rwed); only in B Work:SCDPlayer/Rexx/CommentIDFiles.scdp (883 bytes ----rwed); only in B Work:SCDPlayer/Rexx/DelayedAutoPlay.scdp (440 bytes ----rwed); only in B Work:SCDPlayer/Rexx/First20Sec.scdp (277 bytes ----rwed); only in B Work:SCDPlayer/Rexx/PrintCDCover.scdp (1373 bytes ----rwed); only in B Work:SCDPlayer/Rexx/QuitLyrics.scdp (204 bytes ----rwed); only in B Work:SCDPlayer/Rexx/Record.scdp (304 bytes ----rwed); only in B Work:SCDPlayer/Rexx/Repeat1.scdp (410 bytes ----rwed); only in B Work:SCDPlayer/Rexx/Sample.scdp (1355 bytes ----rwed); only in B Work:SCDPlayer/Rexx/StartLyrics.scdp (132 bytes ----rwed); only in B Work:SCDPlayer/SCDP_Deutsch.guide (33190 bytes ----rwed); only in B Work:SCDPlayer/SCDP_Deutsch.guide.info (1810 bytes ----rwed); only in B Work:SCDPlayer/SCDP_English.guide (32753 bytes ----rwed); only in B Work:SCDPlayer/SCDP_English.guide.info (1810 bytes ----rwed). Commodore's log ends with "DEST: String argument expected in line 284.". Cause: (copyfiles (source "SCDPLyrics.rexx") (dest #toal_dir) (prompt #copying_lyrics)) (line 284): #toal_dir is a typo for #total_dir and never set. Commodore's Installer 43.3 stops there with "DEST: String argument expected in line 284." and "Error not Trapped!!!"; InstallerLG takes the unset variable without an error and goes on to install Delay to C:, the guides, the ARexx scripts and the catalogs. Netface does the same with a number in (default). |
| [Skimmer](http://aminet.net/util/misc/Skimmer.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2536 | 1998-10-21 | Unknown | |
| [SkinPatch](http://aminet.net/util/wb/SkinPatch.lha) | Unknown | PASS (2026-12-06) | 265 | 2026-11-23 | 1.3 | |
| [SkinsArTKanoid](http://aminet.net/game/wb/SkinsArTKanoid.lha) | Unknown | PASS (2026-12-06) | 2863 | 2006-12-22 | 2.2 | |
| [SkoEd116](http://aminet.net/text/edit/SkoEd116.lha) | Unknown | PASS (2026-12-06) | 2070 | 1995-05-02 | 1.16 | |
| [SkyChat](http://aminet.net/comm/bbs/SkyChat.lha) | Unknown | PASS (2026-12-06) | 2052 | 1997-02-24 | 3.1 | |
| [SkyLastCaller](http://aminet.net/comm/bbs/SkyLastCaller.lha) | Unknown | PASS (2026-12-06) | 2037 | 1997-02-24 | 1.3 | |
| [SkyLister](http://aminet.net/comm/bbs/SkyLister.lha) | Unknown | PASS (2026-12-06) | 1975 | 1997-02-24 | 1.3 | |
| [SkyLogOffKom](http://aminet.net/comm/bbs/SkyLogOffKom.lha) | Unknown | PASS (2026-12-06) | 2023 | 1997-04-08 | 1.2 | |
| [SkyMLGate](http://aminet.net/comm/bbs/SkyMLGate.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 1980 | 1996-07-14 | 1.2 | Execution: MLGate/Installation, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "prometheus:SkyTools" in line 19.". |
| [SkyMoveBin](http://aminet.net/comm/bbs/SkyMoveBin.lha) | Unknown | PASS (2026-12-06) | 2085 | 1997-05-12 | 1.5 | |
| [SkyPollKosten](http://aminet.net/comm/bbs/SkyPollKosten.lha) | Unknown | PASS (2026-12-06) | 2054 | 1997-02-24 | 1.0 | |
| [SkySetData](http://aminet.net/comm/bbs/SkySetData.lha) | Unknown | PASS (2026-12-06) | 2014 | 1996-07-14 | 1.0 | |
| [SkySetDupeChk](http://aminet.net/comm/bbs/SkySetDupeChk.lha) | Unknown | PASS (2026-12-06) | 1990 | 1996-12-29 | Unknown | |
| [SkyWall](http://aminet.net/comm/bbs/SkyWall.lha) | Unknown | PASS (2026-12-06) | 2050 | 1996-12-29 | Unknown | |
| [SlotMachine](http://aminet.net/comm/bbs/SlotMachine.lha) | Unknown | PASS (2026-12-06) | 2005 | 1997-09-05 | 1.5 | |
| [SlowBoot](http://aminet.net/util/boot/SlowBoot.lha) | PASS (2020-10-25) | PASS (2026-12-06) | 2107 | 1996-02-07 | 1.23 | |
| [SmartFractl13a](http://aminet.net/gfx/fract/SmartFractl13a.lha) | Unknown | PASS (2026-12-06) | 2265 | 1995-05-11 | Unknown | |
| [SmartInfoItaCat](http://aminet.net/disk/misc/SmartInfoItaCat.lha) | PASS (2020-06-23) | PASS (2026-12-06) | 2961 | 2020-03-20 | 1.1 | |
| [SmartInfo](http://aminet.net/disk/misc/SmartInfo.lha) | PASS (2020-07-20) | PASS (2026-12-06) | 2890 | 2000-01-03 | 1.04 | Sound isn't supported. |
| [Smartass_bin](http://aminet.net/util/misc/Smartass_bin.lha) | Unknown | PASS (2026-12-06) | 2423 | 1996-12-05 | 2.0.2 (01.12.96) | |
| [Smartindent](http://aminet.net/text/edit/Smartindent.lha) | Unknown | PASS (2026-12-06) | 2058 | 1997-12-16 | 37.6 beta | |
| [Smarty22](http://aminet.net/util/dir/Smarty22.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2020 | 1996-05-12 | 2.2 | |
| [SmileFonts](http://aminet.net/text/bfont/SmileFonts.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2535 | 2002-01-05 | Unknown | |
| [Snapper](http://aminet.net/util/misc/Snapper.lha) | PASS (2020-10-25) | PASS (2026-12-06) | 2891 | 2000-12-17 | V1.0 | |
| [SnapshotF1GP](http://aminet.net/game/race/SnapshotF1GP.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 4278 | 2000-04-19 | 1.1 | |
| [SoftCinema](http://aminet.net/gfx/show/SoftCinema.lha) | Unknown | PASS (2026-12-06) | 3720 | 2001-11-01 | Unknown | |
| [SoftIEEE](http://aminet.net/util/libs/SoftIEEE.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 4449 | 2025-04-21 | 40.7.1 | Execution: SoftIEEE/Install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B assign ..FPU..: Rig:pkg/SoftIEEE. Cause: The script's (onerror) and its end remove its assign with (makeassign "..FPU..") (line 20). Commodore's Installer 43.3 removes it; InstallerLG removes an assign only if h_exists(name) (src/file.c, n_makeassign), and with the name as given, without a colon, that looks for a file of that name in the current drawer, finds none and leaves the assign in place. As in NewHomer, EV30F, CDG001 and isomount. |
| [SolitonSpanish](http://aminet.net/game/think/SolitonSpanish.lha) | Unknown | Unknown | | | Unknown | |
| [Solohalma](http://aminet.net/game/wb/Solohalma.lha) | PASS (2020-10-25) | PASS (2026-12-06) | 2536 | 2000-01-22 | 1.1 | |
| [Sound2Motion](http://aminet.net/gfx/show/Sound2Motion.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2140 | 1997-04-26 | Unknown | |
| [SoundBoxItaCat](http://aminet.net/mus/misc/SoundBoxItaCat.lha) | PASS (2020-03-19) | PASS (2026-12-06) | 2796 | 2020-03-18 | 1.2 | |
| [SoundBox](http://aminet.net/mus/misc/SoundBox.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 3758 | 1997-07-09 | Unknown | |
| [SoundBox_FR](http://aminet.net/mus/misc/SoundBox_FR.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2171 | 2020-12-11 | 0.12 | |
| [SoundConvertItaCat](http://aminet.net/mus/edit/SoundConvertItaCat.lha) | PASS (2020-03-31) | PASS (2026-12-06) | 2628 | 2020-03-25 | 1.0 | |
| [SoundConvert](http://aminet.net/mus/edit/SoundConvert.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2750 | 1997-05-12 | Unknown | |
| [SoundPalette](http://aminet.net/mus/midi/SoundPalette.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2063 | 1996-08-10 | 1.1 | |
| [SoundPlayer](http://aminet.net/mus/play/SoundPlayer.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2415 | 1997-06-06 | 1.2 | |
| [SouthTyrolAnim](http://aminet.net/comm/www/SouthTyrolAnim.lha) | Unknown | PASS (2026-12-06) | 2428 | 1997-12-21 | Unknown | |
| [SpamFryerPatch](http://aminet.net/comm/mail/SpamFryerPatch.lha) | Unknown | PASS (2026-12-06) | 2481 | 2013-09-09 | 6.21 | |
| [SpamFryerSMRX](http://aminet.net/comm/mail/SpamFryerSMRX.lha) | Unknown | PASS (2026-12-06) | 2530 | 2013-09-09 | 6.21 | |
| [SpamFryerTHOR](http://aminet.net/comm/mail/SpamFryerTHOR.lha) | Unknown | PASS (2026-12-06) | 2446 | 2013-09-09 | 6.21 | |
| [SpamFryerYAM](http://aminet.net/comm/mail/SpamFryerYAM.lha) | Unknown | PASS (2026-12-06) | 2614 | 2013-09-09 | 6.21 | |
| [SpanishAccent](http://aminet.net/util/libs/SpanishAccent.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2551 | 1995-11-03 | Unknown | |
| [Spanish](http://aminet.net/text/misc/Spanish.lha) | Unknown | PASS (2026-12-06) | 1975 | 1996-05-03 | 1.1 | |
| [SpeedBreak](http://aminet.net/game/2play/SpeedBreak.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2077 | 1997-01-06 | Unknown | |
| [Spitfire](http://aminet.net/driver/other/Spitfire.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2516 | 2000-02-03 | 0.33 | |
| [Spot1_3b](http://aminet.net/comm/fido/Spot1_3b.lha) | Unknown | PASS (2026-12-06) | 2730 | 1998-09-06 | Unknown | |
| [SrpskiWBUpd11](http://aminet.net/misc/misc/SrpskiWBUpd11.lha) | Unknown | PASS (2026-12-06) | 1905 | 1998-04-29 | 1.1 | |
| [SrpskiWB](http://aminet.net/misc/misc/SrpskiWB.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 1968 | 1998-04-29 | 1.1 | |
| [StackAttack](http://aminet.net/util/boot/StackAttack.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2762 | 2001-09-09 | 1.3 | |
| [StandardMagicWB](http://aminet.net/pix/mwb/StandardMagicWB.lha) | Unknown | Unknown (2026-12-06) | 3462 | 2021-11-08 | 1.7.5 | |
| [StarAm_Plan881](http://aminet.net/biz/spread/StarAm_Plan881.lha) | Unknown | PASS (2026-12-06) | 7923 | 2006-12-13 | 2.31 | |
| [StarAm_Plan](http://aminet.net/biz/spread/StarAm_Plan.lha) | Unknown | PASS (2026-12-06) | 6176 | 2006-12-13 | 2.31 | |
| [StarBase_CLI](http://aminet.net/biz/dbase/StarBase_CLI.lha) | PASS (2020-03-16) | PASS (2026-12-06) | 2405 | 2000-12-09 | Unknown | |
| [StarBase_SCR](http://aminet.net/biz/dbase/StarBase_SCR.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2967 | 2007-04-01 | Unknown | |
| [Starfield Blanker](http://ultragelb.com/releases/Starfield.lha) | PASS (2022-08-20) | PASS (2026-12-06) | | | Unknown | |
| [StarGate2_2](http://aminet.net/comm/mail/StarGate2_2.lha) | Unknown | PASS (2026-12-06) | 2263 | 1999-10-20 | Unknown | |
| [StartMenu2](http://aminet.net/util/wb/StartMenu2.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 3079 | 1996-06-13 | Unknown | |
| [StartMenu](http://aminet.net/util/wb/StartMenu.lha) | Unknown | PASS (2026-12-06) | 2812 | 2002-05-05 | 1.20 | |
| [StartPanel](http://aminet.net/util/wb/StartPanel.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2220 | 1999-03-08 | 1.8 | |
| [Startup-Menu](http://aminet.net/util/boot/Startup-Menu.lha) | PASS (2020-10-25) | PASS (2026-12-06) | 2120 | 1996-03-29 | 1.45 | |
| [StartupCtrl233](http://aminet.net/util/boot/StartupCtrl233.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2216 | 1998-09-19 | V2.33 | Execution: StartupControl_V2.33/Install english, InstallerLG d4ad6bc. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "StartupControl_eng.guide" in line 59.". |
| [StartupMngr12](http://aminet.net/util/wb/StartupMngr12.lha) | Unknown | PASS (2026-12-06) | 2190 | 1995-02-07 | Unknown | |
| [StartupSelectr](http://aminet.net/util/boot/StartupSelectr.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2205 | 1997-10-23 | 2.1a (minor update) | |
| [Startup](http://aminet.net/util/sys/Startup.lha) | Unknown | PASS (2026-12-06) | 2488 | 1997-11-18 | 40.1 | |
| [StdIOHandler12](http://aminet.net/util/cli/StdIOHandler12.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2161 | 1995-04-11 | Unknown | |
| [Stellwerk](http://aminet.net/game/misc/Stellwerk.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2291 | 1999-08-16 | 0.4 | |
| [StopMenuUpd](http://aminet.net/util/wb/StopMenuUpd.lha) | Unknown | PASS (2026-12-06) | 2145 | 2000-07-01 | 1.03 | |
| [StopMenu](http://aminet.net/util/wb/StopMenu.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2351 | 2000-07-01 | 1.03 | |
| [StopMenu_free](http://aminet.net/util/wb/StopMenu_free.lha) | Unknown | PASS (2026-12-06) | 3397 | 2007-03-27 | 1.03 | |
| [Stopper1_0](http://aminet.net/util/misc/Stopper1_0.lha) | Unknown | PASS (2026-12-06) | 2489 | 1997-04-27 | Unknown | |
| [StormC2_0](http://aminet.net/dev/c/StormC2_0.lha) | Unknown | PASS (2026-12-06) | 2713 | 1997-03-20 | 2.0 | |
| [StormC_Demo1_1](http://aminet.net/dev/c/StormC_Demo1_1.lha) | Unknown | PASS (2026-12-06) | 2933 | 1996-08-17 | 1.1 | |
| [StormC_FastLib](http://aminet.net/dev/c/StormC_FastLib.lha) | Unknown | PASS (2026-12-06) | 2763 | 1997-04-06 | 42.10 beta (20.03.1997) | |
| [StormC_TWiMUIL](http://aminet.net/dev/c/StormC_TWiMUIL.lha) | Unknown | PASS (2026-12-06) | 2568 | 1997-03-19 | 2.1 | |
| [StormMesa_Demos168K](http://aminet.net/util/libs/StormMesa_Demos168K.lha) | Unknown | PASS (2026-12-06) | 3003 | 2006-01-23 | Unknown | |
| [StormMesa_Demos1PPC](http://aminet.net/util/libs/StormMesa_Demos1PPC.lha) | Unknown | PASS (2026-12-06) | 2778 | 2006-01-23 | Unknown | |
| [StormMesa_Demos268K](http://aminet.net/util/libs/StormMesa_Demos268K.lha) | Unknown | PASS (2026-12-06) | 2888 | 2006-01-23 | Unknown | |
| [StormMesa_Demos2PPC](http://aminet.net/util/libs/StormMesa_Demos2PPC.lha) | Unknown | PASS (2026-12-06) | 2735 | 2006-01-23 | Unknown | |
| [StormMesa_Demos368K](http://aminet.net/util/libs/StormMesa_Demos368K.lha) | Unknown | PASS (2026-12-06) | 2977 | 2006-01-23 | Unknown | |
| [StormMesa_Demos3PPC](http://aminet.net/util/libs/StormMesa_Demos3PPC.lha) | Unknown | PASS (2026-12-06) | 2714 | 2006-01-23 | Unknown | |
| [StormMesa_Demos468K](http://aminet.net/util/libs/StormMesa_Demos468K.lha) | Unknown | PASS (2026-12-06) | 2914 | 2006-01-23 | Unknown | |
| [StormMesa_Demos4PPC](http://aminet.net/util/libs/StormMesa_Demos4PPC.lha) | Unknown | PASS (2026-12-06) | 2669 | 2006-01-23 | Unknown | |
| [StormMesa_Demos568K](http://aminet.net/util/libs/StormMesa_Demos568K.lha) | Unknown | PASS (2026-12-06) | 2880 | 2006-01-23 | Unknown | |
| [StormMesa_Demos5PPC](http://aminet.net/util/libs/StormMesa_Demos5PPC.lha) | Unknown | PASS (2026-12-06) | 2742 | 2006-01-23 | Unknown | |
| [StormMesa_Demos668K](http://aminet.net/util/libs/StormMesa_Demos668K.lha) | Unknown | PASS (2026-12-06) | 2873 | 2006-01-23 | Unknown | |
| [StormMesa_Demos6PPC](http://aminet.net/util/libs/StormMesa_Demos6PPC.lha) | Unknown | PASS (2026-12-06) | 2813 | 2006-01-23 | Unknown | |
| [StormMesa_Libs68K](http://aminet.net/util/libs/StormMesa_Libs68K.lha) | Unknown | PASS (2026-12-06) | 5018 | 2015-06-03 | 3.1 | |
| [StormMesa_LibsPPC](http://aminet.net/util/libs/StormMesa_LibsPPC.lha) | Unknown | PASS (2026-12-06) | 3901 | 2015-06-03 | 3.1 | |
| [StrategoPrefs](http://aminet.net/game/board/StrategoPrefs.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2303 | 1998-03-21 | 1.9 | Execution: strategoprefs/Install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed Work:Stratego/Graphics.info (content 1233 -> 1233 bytes; protection ----rwed -> ----rw-d); changed Work:Stratego/Graphics/def_Stratego.info (protection ----rwed -> ----rw-d); changed Work:Stratego/PrefsDocs.info (content 1233 -> 1233 bytes; protection ----rwed -> ----rw-d); only in B Work:Stratego/PrefsDocs/DocData (dir ----rwed); only in B Work:Stratego/PrefsDocs/DocData.info (564 bytes ----rw-d). Commodore's log ends with "COPYFILES: Problem with source file/drawer "Stratego_Setup.iff" in line 173.". Not counted, known differences (the user, 2026-12-08): Work:Stratego/PrefsDocs/StrategoPrefs.guide.info (content 1816 -> 1812 bytes; known: the same icon but for an empty tool-type list or the order of its tool types). Cause: Two. (copyfiles (source "PrefsDocs/DocData/") (choices "Stratego_Setup.iff" "TCP_Setup.iff") (dest #doc-dest) (infos) (noposition)) (lines 173-183): the archive has Stratego_Setup.png and TCP_Setup.png there, no .iff files. Commodore's Installer 43.3 stops with "COPYFILES: Problem with source file/drawer "Stratego_Setup.iff" in line 173." and "Error not Trapped!!!"; InstallerLG makes the destination Work:Stratego/PrefsDocs/DocData with a default drawer icon (h_makedir_dest, src/file.c), copies nothing and ends without an error. Before that, the icons copied alone with (noposition) (Graphics.info, Graphics/def_Stratego.info, PrefsDocs.info; lines 118-131 and 152-157) differ: both Installers rewrite them, but InstallerLG's get ----rw-d where Commodore's keep the archive's ----rwed, and the two drawer icons, which have a position in the archive, also differ in content (the same size); def_Stratego.info, which has none, does not. |
| [Streamer2ItaCat](http://aminet.net/comm/www/Streamer2ItaCat.lha) | Unknown | PASS (2026-12-06) | 2537 | 2020-12-27 | 2.0 | |
| [StreamlineOS2](http://aminet.net/util/boot/StreamlineOS2.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 1998 | 1997-11-17 | 2.2 | |
| [StripFighterPatch](http://aminet.net/game/patch/StripFighterPatch.lha) | Unknown | PASS (2026-12-06) | 3363 | 2006-03-08 | 1.2 | |
| [Stroke](http://aminet.net/util/cdity/Stroke.lha) | Unknown | PASS (2026-12-06) | 2160 | 1998-08-01 | 1.2 | |
| [StudioAppDriv4](http://aminet.net/text/print/StudioAppDriv4.lha) | Unknown | PASS (2026-12-06) | 1863 | 1997-06-01 | Unknown | |
| [StudioUp213-II](http://aminet.net/driver/print/StudioUp213-II.lha) | Unknown | PASS (2026-12-06) | 5987 | 1997-05-30 | Unknown | |
| [StudioUp213-I](http://aminet.net/driver/print/StudioUp213-I.lha) | Unknown | PASS (2026-12-06) | 6135 | 1997-05-30 | Unknown | |
| [StudioUp213III](http://aminet.net/driver/print/StudioUp213III.lha) | Unknown | PASS (2026-12-06) | 5921 | 1997-05-30 | Unknown | |
| [StudioUp214c](http://aminet.net/driver/print/StudioUp214c.lha) | Unknown | PASS (2026-12-06) | 5879 | 1997-05-30 | Unknown | |
| [StudioUpV215c](http://aminet.net/driver/print/StudioUpV215c.lha) | Unknown | PASS (2026-12-06) | 6485 | 1998-12-10 | Unknown | |
| [StudioUpV216c](http://aminet.net/driver/print/StudioUpV216c.lha) | Unknown | PASS (2026-12-06) | 6132 | 1998-12-12 | Unknown | |
| [StudioUpV221](http://aminet.net/driver/print/StudioUpV221.lha) | Unknown | PASS (2026-12-06) | 5859 | 1998-12-08 | Unknown | |
| [Stumpf19](http://aminet.net/game/think/Stumpf19.lha) | Unknown | PASS (2026-12-06) | 2159 | 1996-12-29 | Unknown | |
| [SubTitler](http://aminet.net/gfx/show/SubTitler.lha) | PASS (2020-10-25) | PASS (2026-12-06) | 2153 | 1997-12-03 | Unknown | |
| [SullotRNG](http://aminet.net/util/misc/SullotRNG.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2539 | 1998-10-25 | 2.0 | |
| [SunAUdt](http://aminet.net/util/dtype/SunAUdt.lha) | PASS (2020-10-25) | PASS (2026-12-06) | 2854 | 2002-06-16 | Unknown | |
| [SuperDuper-3.0](http://aminet.net/disk/misc/SuperDuper-3.0.lha) | Unknown | Unknown (2026-12-06) | 3585 | 1993-08-03 | 3.0 | |
| [SuperPass21](http://aminet.net/util/boot/SuperPass21.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2016 | 1995-07-14 | Unknown | |
| [SuperPlayLib31](http://aminet.net/mus/play/SuperPlayLib31.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2438 | 1994-08-17 | Unknown | Execution: superplay-lib/Install_Libs.script, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file ":superplay-Library/libs/superplay.library" in line 5.". |
| [SuperToto_New](http://aminet.net/misc/misc/SuperToto_New.lha) | Unknown | PASS (2026-12-06) | 1904 | 1999-06-27 | SuperToto_New Demo Version 1.8 | |
| [SuperToto_New](http://aminet.net/util/misc/SuperToto_New.lha) | Unknown | PASS (2026-12-06) | 2544 | 2001-01-31 | SuperToto_New Demo Version 1.9.3 | |
| [SvII-1](http://aminet.net/gfx/misc/SvII-1.lha) | Unknown | PASS (2026-12-06) | 1764 | 1999-07-02 | Unknown | |
| [SvII-6](http://aminet.net/gfx/misc/SvII-6.lha) | Unknown | PASS (2026-12-06) | 1696 | 1999-07-02 | Unknown | |
| [SvII-UX](http://aminet.net/gfx/misc/SvII-UX.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 1671 | 1998-08-24 | Unknown | |
| [SvIV-1](http://aminet.net/gfx/misc/SvIV-1.lha) | Unknown | PASS (2026-12-06) | 2075 | 2002-07-25 | Unknown | |
| [SvIV-6](http://aminet.net/gfx/misc/SvIV-6.lha) | Unknown | PASS (2026-12-06) | 1915 | 2002-07-25 | Unknown | |
| [SvIV-PPC](http://aminet.net/gfx/misc/SvIV-PPC.lha) | Unknown | PASS (2026-12-06) | 2147 | 2007-12-17 | Unknown | |
| [Swapper](http://aminet.net/game/think/Swapper.lha) | PASS (2020-07-18) | PASS (2026-12-06) | 2447 | 2002-03-11 | 1.0 | |
| [SwazBlanker240](http://aminet.net/util/blank/SwazBlanker240.lha) | Unknown | PASS (2026-12-06) | 2006 | 1996-01-02 | Unknown | |
| [SwazInfo18b](http://aminet.net/util/wb/SwazInfo18b.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 4152 | 1995-06-18 | Unknown | Execution: SwazInfo/Install, InstallerLG d4ad6bc. The script copies into ENV:matrix, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "SwazInfoApp.info" in line 197.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Prefs/Env-Archive/matrix (dir ----rwed); only in B System:Prefs/Env-Archive/matrix/swazinfo (dir ----rwed); only in B System:Prefs/Env-Archive/matrix/swazinfo/SwazInfoApp.info (3613 bytes ----rwed); only in B System:Prefs/Env-Archive/matrix/swazinfo/SwazInfoX.info (3613 bytes ----rwed); only in B System:Prefs/Env-Archive/matrix/swazinfo/SwazInfoY.info (3613 bytes ----rwed); only in B ENV:matrix (dir ----rwed); only in B ENV:matrix/swazinfo (dir ----rwed); only in B ENV:matrix/swazinfo/SwazInfoApp.info (3613 bytes ----rwed); only in B ENV:matrix/swazinfo/SwazInfoX.info (3613 bytes ----rwed); only in B ENV:matrix/swazinfo/SwazInfoY.info (3613 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [Swedish](http://aminet.net/text/misc/Swedish.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 1955 | 1996-05-03 | 1.1 | |
| [SweepSys](http://aminet.net/util/wb/SweepSys.lha) | PASS (2020-08-15) | PASS (2026-12-06) | 2207 | 1999-02-08 | 1.02 | |
| [SwosEditor_151](http://aminet.net/game/edit/SwosEditor_151.lha) | Unknown | PASS (2026-12-06) | 2281 | 1999-05-22 | Unknown | |
| [SwosEditorv152](http://aminet.net/game/edit/SwosEditorv152.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2900 | 1999-05-26 | Unknown | |
| [SymBase](http://aminet.net/dev/amos/SymBase.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 2627 | 2005-12-14 | 0.94 | |
| [SysInspector14](http://aminet.net/util/moni/SysInspector14.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 3890 | 1998-02-14 | Unknown | |
| [SysLog](http://aminet.net/util/moni/SysLog.lha) | PASS (2020-10-25) | PASS (2026-12-06) | 2532 | 1996-10-29 | 1.20 | |
| [SysPic400](http://aminet.net/util/boot/SysPic400.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2288 | 1996-10-05 | Unknown | |
| [SysPic400free](http://aminet.net/util/boot/SysPic400free.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 3113 | 2001-05-05 | Unknown | |
| [SysSpeedItaCat](http://aminet.net/util/moni/SysSpeedItaCat.lha) | PASS (2020-06-27) | PASS (2026-12-06) | 2549 | 2019-02-22 | 1.1 | |
| [SysSpeed_FR](http://aminet.net/util/moni/SysSpeed_FR.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2653 | 2020-12-20 | 1.5.2 | |
| [SystemDisk-431](http://aminet.net/driver/other/SystemDisk-431.lha) | PASS (2020-07-14) | PASS (2026-12-06) | 3064 | 2015-03-27 | 4.31 | |
| [SystemPatch299](http://aminet.net/util/boot/SystemPatch299.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 4516 | 2008-07-13 | 2.99 | |
| [SystemPrefs](http://aminet.net/util/wb/SystemPrefs.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 3891 | 1996-11-15 | Unknown | Execution: SystemPrefs/Install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:Libs/identify.library (21128 bytes ----rwed); only in A System:Libs/provision.library (29648 bytes ----rwed); only in A System:Locale/Catalogs/Deutsch (dir ----rwed); only in A System:Locale/Catalogs/Deutsch/SystemPrefs.catalog (2590 bytes ----rwed); only in A System:Locale/Catalogs/Français (dir ----rwed); only in A System:Locale/Catalogs/Français/SystemPrefs.catalog (2682 bytes ----rwed); only in A System:Locale/Catalogs/Italiano (dir ----rwed); only in A System:Locale/Catalogs/Italiano/SystemPrefs.catalog (2246 bytes ----rwed); only in A System:Locale/Catalogs/svenska/SystemPrefs.catalog (2506 bytes ----rwed). Cause: (copyfiles (source LangSource) (dest "LOCALE:catalogs") (choices "Deutsch" "Français" "Italiano" "Svenska") (confirm)) (line 56). On the rig Deutsch, Français and Italiano exist only in the second directory of the LOCALE: multi-assign, System:System/MUI/Locale. Commodore's Installer 43.3 creates them in the first directory, System:Locale/Catalogs, writes the catalogs there and goes on to identify.library and provision.library; InstallerLG stops with "Line 63: Could not write to file 'LOCALE:catalogs/Deutsch/SystemPrefs.catalog'" (on its screen). As in vscan31 and convertor. |
| [SystemReset](http://aminet.net/util/wb/SystemReset.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 2409 | 2001-03-13 | Unknown | |
| [SystemSettings](http://aminet.net/util/wb/SystemSettings.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 2375 | 2001-12-30 | 2.21 | |
| [SzenarionV2_05](http://aminet.net/game/role/SzenarionV2_05.lha) | Unknown | PASS (2026-12-06) | 2277 | 1996-09-04 | Unknown | |
| [s2m1_21](http://aminet.net/gfx/show/s2m1_21.lha) | Unknown | PASS (2026-12-06) | 2132 | 1997-04-27 | Unknown | |
| [s3host](http://aminet.net/comm/misc/s3host.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2432 | 1994-03-11 | Unknown | |
| [sFilter](http://aminet.net/gfx/edit/sFilter.lha) | Unknown | PASS (2026-12-06) | 2034 | 1997-08-26 | Unknown | |
| [sacds_cd35](http://aminet.net/util/misc/sacds_cd35.lha) | Unknown | Unknown (2026-12-06) | 2274 | 2001-12-18 | Unknown | |
| [sacds_cd40](http://aminet.net/util/misc/sacds_cd40.lha) | Unknown | Unknown (2026-12-06) | 2239 | 2001-12-18 | Unknown | |
| [savvyppc](http://aminet.net/comm/net/savvyppc.lha) | Unknown | PASS (2026-12-06) | 2881 | 2005-09-25 | 1.7 | |
| [sc655pch](http://aminet.net/dev/c/sc655pch.lha) | Unknown | PASS (2026-12-06) | 3323 | 1995-03-06 | Unknown | |
| [sc6_3](http://aminet.net/dev/c/sc6_3.lha) | Unknown | PASS (2026-12-06) | 2804 | 1993-06-17 | Unknown | |
| [scatter](http://aminet.net/misc/sci/scatter.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 1952 | 1999-07-10 | Unknown | |
| [scheduler_1.3](http://aminet.net/util/misc/scheduler_1.3.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2255 | 1993-11-22 | Unknown | |
| [scr2gif.i386-aros](http://aminet.net/gfx/conv/scr2gif.i386-aros.lha) | Unknown | PASS (2026-12-06) | 2161 | 2020-11-04 | 1.1 | |
| [scr_dt](http://aminet.net/util/dtype/scr_dt.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 3455 | 2008-07-03 | 1.5 | |
| [screensurf](http://aminet.net/util/cdity/screensurf.lha) | PASS (2020-10-22) | PASS (2026-12-06) | 2146 | 1998-12-16 | Unknown | |
| [scrwiz11](http://aminet.net/util/cdity/scrwiz11.lha) | PASS (2020-10-03) | PASS (2026-12-06) | 2233 | 1995-04-05 | Unknown | |
| [sdate10](http://aminet.net/util/boot/sdate10.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2123 | 1999-03-21 | 1.0 | |
| [secondspin_218](http://aminet.net/mus/misc/secondspin_218.lha) | Unknown | PASS (2026-12-06) | 2622 | 2002-05-24 | 2.18 beta | |
| [select18](http://aminet.net/util/cli/select18.lha) | Unknown | PASS (2026-12-06) | 2186 | 1997-07-29 | 1.8 | |
| [select_gc](http://aminet.net/dev/gui/select_gc.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2325 | 2001-01-24 | 40.18 | |
| [setcmd](http://aminet.net/util/shell/setcmd.lha) | PASS (2020-06-23) | PASS (2026-12-06) | 2559 | 2020-04-08 | 1.1.0 | |
| [seventhsense](http://aminet.net/comm/www/seventhsense.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 3778 | 2007-08-23 | 0.14c | |
| [sf_TRANS](http://aminet.net/text/misc/sf_TRANS.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2063 | 1998-01-22 | 1.0 | |
| [sfmv](http://aminet.net/gfx/misc/sfmv.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 1880 | 1996-11-24 | Unknown | Execution: Install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B Work:SFMV.info (564 bytes ----rw-d). Commodore's log ends with "COPYFILES: Problem with source file/drawer "SFMV:" in line 51.". Cause: (copyfiles (source "SFMV:") (dest INSTDIR) (choices "Convertor" ...) (confirm) (infos)) (lines 51-64), with INSTDIR Work:SFMV, made by makedir without (infos); the rig has no SFMV: assign, which the script takes as given. Both stop there: Commodore's Installer 43.3 with "COPYFILES: Problem with source file/drawer "SFMV:" in line 51."; InstallerLG with "Line 64: No such file or directory 'SFMV:Convertor'" (on its screen), after asking for the volume SFMV (the rig answers Cancel). Before that InstallerLG writes a default drawer icon Work:SFMV.info for the destination (n_copyfiles makes the destination and, with (infos), its icon before any file, h_makedir_dest in src/file.c); Commodore's writes none. |
| [sfsmui](http://aminet.net/disk/misc/sfsmui.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2868 | 2000-02-26 | 2.2 (24/02/00) | |
| [sgmls](http://aminet.net/dev/lang/sgmls.lha) | PASS (2020-07-30) | PASS (2026-12-06) | 2479 | 1995-06-28 | Unknown | |
| [sguard](http://aminet.net/util/time/sguard.lha) | Unknown | PASS (2026-12-06) | 2262 | 1999-03-19 | 1.04 | |
| [shellid100](http://aminet.net/comm/mebbs/shellid100.lha) | Unknown | PASS (2026-12-06) | 1756 | 1995-06-20 | Unknown | |
| [shh-wdma](http://aminet.net/text/misc/shh-wdma.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 1960 | 1996-10-15 | Unknown | |
| [show_opus5](http://aminet.net/util/dopus/show_opus5.lha) | Unknown | PASS (2026-12-06) | 1969 | 1996-08-16 | Unknown | |
| [showgeo](http://aminet.net/gfx/3d/showgeo.lha) | PASS (2020-07-14) | PASS (2026-12-06) | 3460 | 2013-01-04 | 1.0 | |
| [showurl](http://aminet.net/comm/www/showurl.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2879 | 2001-03-24 | Unknown | |
| [siWB](http://aminet.net/util/wb/siWB.lha) | Unknown | PASS (2026-12-06) | 2082 | 1997-04-02 | 1.3 | |
| [side12](http://aminet.net/game/think/side12.lha) | Unknown | PASS (2026-12-06) | 2315 | 1996-10-10 | Unknown | |
| [siedlerboot](http://aminet.net/game/patch/siedlerboot.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 1922 | 1998-04-04 | Unknown | |
| [silver_1](http://aminet.net/game/role/silver_1.lha) | Unknown | PASS (2026-12-06) | 2422 | 1997-10-29 | 0.29 (23.10.97) | |
| [simplefind3](http://aminet.net/util/dir/simplefind3.lha) | PASS (2020-07-30) | PASS (2026-12-06) | 4460 | 2000-02-23 | 1.2 | |
| [size10](http://aminet.net/util/sys/size10.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2249 | 1994-11-18 | Unknown | |
| [slipcall4](http://aminet.net/comm/tcp/slipcall4.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2410 | 1996-01-23 | 37.51 | |
| [smail2](http://aminet.net/comm/mail/smail2.lha) | Unknown | PASS (2026-12-06) | 1981 | 1993-12-02 | Unknown | |
| [smailsr2](http://aminet.net/comm/mail/smailsr2.lha) | Unknown | PASS (2026-12-06) | 1979 | 1993-12-02 | Unknown | |
| [smb2fs.i386-aros](http://aminet.net/disk/misc/smb2fs.i386-aros.lha) | Unknown | PASS (2026-12-06) | 2492 | 2025-06-27 | 53.10 | |
| [smb2fs.m68k-amigaos](http://aminet.net/disk/misc/smb2fs.m68k-amigaos.lha) | Unknown | PASS (2026-12-06) | 9456 | 2025-06-27 | 53.10 | |
| [smb2fs.x86_64-aros](http://aminet.net/disk/misc/smb2fs.x86_64-aros.lha) | Unknown | PASS (2026-12-06) | 729 | 2026-02-18 | 53.10 | |
| [smbcn105](http://aminet.net/comm/tcp/smbcn105.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 3225 | 2006-05-20 | 1.05 | Execution: SMB-Connect/install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:WBStartup/SMB-Net.info (protection ----rwed -> ----rw-d). Cause: (copyfiles (source "bin") (pattern "SMB-N#?") (dest "sys:WBStartup") (noposition)) matches SMB-Net and SMB-Net.info, so the icon is copied as a file of its own. Commodore's Installer 43.3 copies it byte for byte (----rwed); InstallerLG, for (noposition), writes it again through icon.library, and PutDiskObject leaves it ----rw-d (the content is the same: the icon has no position). As in SerialPrefs292 and infoDT39.1. |
| [smbconnect](http://aminet.net/comm/net/smbconnect.lha) | Unknown | PASS (2026-12-06) | 99 | 2026-12-01 | 0.1 | |
| [sn_aul11](http://aminet.net/comm/cnet/sn_aul11.lha) | PASS (2020-02-29) | PASS (2026-12-06) | 1855 | 1995-10-24 | Unknown | |
| [sn_nut23](http://aminet.net/comm/cnet/sn_nut23.lha) | PASS (2023-01-28) | PASS (2026-12-06) | 1822 | 1995-10-24 | Unknown | |
| [sn_qwk10](http://aminet.net/comm/cnet/sn_qwk10.lha) | PASS (2023-01-28) | PASS (2026-12-06) | 1862 | 1995-10-24 | Unknown | |
| [sn_xft12](http://aminet.net/comm/cnet/sn_xft12.lha) | Unknown | PASS (2026-12-06) | 1846 | 1995-10-24 | Unknown | |
| [socklink100](http://aminet.net/comm/tcp/socklink100.lha) | Unknown | PASS (2026-12-06) | 2413 | 1995-09-02 | Unknown | |
| [socksproxy](http://aminet.net/comm/tcp/socksproxy.lha) | Unknown | PASS (2026-12-06) | 2469 | 1998-10-20 | 2.0 | |
| [sofa](http://aminet.net/dev/lang/sofa.lha) | Unknown | PASS (2026-12-06) | 3895 | 2000-11-17 | 1.2 | |
| [sokomond](http://aminet.net/game/think/sokomond.lha) | Unknown | PASS (2026-12-06) | 2334 | 1995-01-05 | Unknown | |
| [soliton200](http://aminet.net/game/think/soliton200.lha) | Unknown | Unknown | | | Unknown | |
| [sort1_80](http://aminet.net/util/sys/sort1_80.lha) | Unknown | PASS (2026-12-06) | 2020 | 1998-12-04 | Unknown | |
| [sortmail](http://aminet.net/comm/thor/sortmail.lha) | Unknown | PASS (2026-12-06) | 2126 | 1997-03-16 | 3.35 | |
| [soundDT41](http://aminet.net/util/dtype/soundDT41.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2524 | 1999-01-11 | Unknown | |
| [soundmonplay](http://aminet.net/mus/play/soundmonplay.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 3156 | 2005-05-22 | 3.0 | |
| [spatch.i386-aros](http://aminet.net/dev/misc/spatch.i386-aros.lha) | Unknown | PASS (2026-12-06) | 2322 | 2021-02-09 | 6.51 rel 4 | |
| [sphere32](http://aminet.net/game/think/sphere32.lha) | Unknown | PASS (2026-12-06) | 2181 | 1996-09-14 | 3.2 DEMO | |
| [splayer_v1.9sebeta](http://aminet.net/mus/play/splayer_v1.9sebeta.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2676 | 2005-07-20 | 1.9se | |
| [sprite_dt](http://aminet.net/util/dtype/sprite_dt.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 3259 | 2011-10-17 | 2.4 | |
| [spyvsspyinstal](http://aminet.net/game/patch/spyvsspyinstal.lha) | Unknown | PASS (2026-12-06) | 1869 | 1997-01-16 | Unknown | |
| [sq101105](http://aminet.net/driver/media/sq101105.lha) | Unknown | PASS (2026-12-06) | 2804 | 1995-02-10 | Unknown | |
| [sq102105](http://aminet.net/driver/media/sq102105.lha) | Unknown | PASS (2026-12-06) | 2745 | 1995-02-10 | Unknown | |
| [sq105107](http://aminet.net/driver/media/sq105107.lha) | Unknown | PASS (2026-12-06) | 3128 | 1995-03-28 | Unknown | |
| [srec](http://aminet.net/gfx/misc/srec.lha) | PASS (2020-07-09) | PASS (2026-12-06) | 3862 | 2016-11-17 | 2.6 | |
| [ssh2fs.i386-aros](http://aminet.net/disk/misc/ssh2fs.i386-aros.lha) | Unknown | PASS (2026-12-06) | 1977 | 2023-06-30 | 53.1 | |
| [ssh2fs.m68k-amigaos](http://aminet.net/disk/misc/ssh2fs.m68k-amigaos.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2267 | 2023-06-30 | 53.1 | |
| [sspeed26](http://aminet.net/util/moni/sspeed26.lha) | Unknown | PASS (2026-12-06) | 16838 | 1998-04-06 | Unknown | |
| [ssutils](http://aminet.net/util/misc/ssutils.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2809 | 2002-04-15 | Unknown | Execution: Spidersoft_Utilities/Install_Utils, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B Work:SSoftUtils (dir ----rwed). Commodore's log ends with "COPYFILES: Problem with source file/drawer "Spidersoft_Utilities:" in line 39.". Cause: The script copies from Spidersoft_Utilities:, the name of the archive's own disk, which the rig does not have. Both stop at the first copyfiles (line 39, (choices "DND" "HowDoI?") into Work:SSoftUtils): Commodore's Installer 43.3 with "Problem with source file/drawer", before it writes anything; InstallerLG asks for the volume Spidersoft_Utilities (the rig answers Cancel) and stops, after it has made the destination drawer (n_copyfiles makes the destination before it reaches the (choices) entries). |
| [st2iff.i386-aros](http://aminet.net/gfx/conv/st2iff.i386-aros.lha) | Unknown | PASS (2026-12-06) | 2133 | 2020-11-03 | 1.1 | |
| [stardriv](http://aminet.net/text/print/stardriv.lha) | Unknown | PASS (2026-12-06) | 2074 | 1996-10-10 | Unknown | |
| [starter](http://aminet.net/util/boot/starter.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2546 | 1996-12-18 | Unknown | |
| [startmem](http://aminet.net/util/boot/startmem.lha) | PASS (2020-10-13) | PASS (2026-12-06) | 2353 | 1996-08-24 | Unknown | |
| [statemachineppc](http://aminet.net/dev/c/statemachineppc.lha) | Unknown | PASS (2026-12-06) | 2394 | 2005-02-18 | 3.0 | |
| [stonefree2](http://aminet.net/mus/edit/stonefree2.lha) | Unknown | PASS (2026-12-06) | 2982 | 2001-02-19 | 1.26-full | |
| [stp96pch](http://aminet.net/biz/misc/stp96pch.lha) | Unknown | PASS (2026-12-06) | 2039 | 1997-02-25 | 6.00 Patch V1 (intern 6.1 18.02. | |
| [strange68K](http://aminet.net/comm/www/strange68K.lha) | Unknown | PASS (2026-12-06) | 3475 | 2026-07-01 | 0.23 (8.3.2008) | |
| [strangeMOS](http://aminet.net/comm/www/strangeMOS.lha) | PASS (2020-07-08) | PASS (2026-12-06) | 3401 | 2024-02-03 | 0.23 (8.3.2008) | |
| [streamer](http://aminet.net/comm/www/streamer.lha) | Unknown | PASS (2026-12-06) | 5622 | 2020-12-21 | 2.13 | |
| [streplay_lib](http://aminet.net/util/libs/streplay_lib.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2572 | 2009-08-11 | 52.2 | |
| [sundtype](http://aminet.net/util/dtype/sundtype.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2770 | 1997-03-02 | Unknown | |
| [supermanppc](http://aminet.net/text/misc/supermanppc.lha) | Unknown | PASS (2026-12-06) | 2122 | 2005-02-18 | 2.0 | |
| [sv128e](http://aminet.net/dev/debug/sv128e.lha) | Unknown | PASS (2026-12-06) | 2409 | 1997-05-17 | Unknown | |
| [svg_dt](http://aminet.net/util/dtype/svg_dt.lha) | Unknown | PASS (2026-12-06) | 2500 | 2008-11-24 | 52.1 | |
| [svoUXFormats](http://aminet.net/gfx/show/svoUXFormats.lha) | Unknown | PASS (2026-12-06) | 2192 | 1997-10-07 | Unknown | |
| [swted31eval](http://aminet.net/game/edit/swted31eval.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2250 | 1998-02-23 | Unknown | |
| [swted32eval](http://aminet.net/game/edit/swted32eval.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2292 | 1998-07-09 | Unknown | |
| [sylpheed](http://aminet.net/comm/mail/sylpheed.lha) | Unknown | PASS (2026-12-06) | 2309 | 2023-08-13 | 3.7.0 | |
| [systeminfo1_2](http://aminet.net/comm/bbs/systeminfo1_2.lha) | Unknown | PASS (2026-12-06) | 2011 | 1999-10-28 | Unknown | |