| Installer | Execution            | Syntax            | Downloads | Released   | Version | Comment |
| :-------  | :------------------- | :---------------- | --------: | :--------- | :------ | :------ |
| [H2_Big_Data](http://aminet.net/game/shoot/H2_Big_Data.lha) | Unknown | PASS (2026-12-06) | 6394 | 2024-04-29 | 1.2.0 | |
| [HArbiter1.12](http://aminet.net/game/misc/HArbiter1.12.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2106 | 1998-11-23 | 1.12 | |
| [HDEnv14](http://aminet.net/util/boot/HDEnv14.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2322 | 1996-04-11 | Unknown | Execution: HDEnv/Install-HDEnv, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:Env/mui/UNNAMED.1.prefs (90 bytes ----rw-d); changed System:S/Startup-Sequence (content 1274 -> 1225 bytes); only in A RAM:T/Startup-sequence (1225 bytes ----rwed). Commodore's log ends with "Interpreter: Executing non-function in line 135.". Cause: line 135 has (newnam "Startup-sequence.bak"), a typo for (newname ...), in the copyfiles that backs up S:Startup-sequence. Commodore's Installer 43.3 stops there ("Executing non-function"), its new startup left in RAM:T/Startup-sequence; InstallerLG goes on without a word, makes no backup and replaces S:Startup-Sequence. |
| [HDFreQ38_092](http://aminet.net/mus/misc/HDFreQ38_092.lha) | Unknown | PASS (2026-12-06) | 2132 | 1995-06-25 | Unknown | |
| [HD-Rec](http://aminet.net/mus/edit/HD-Rec.lha) | Unknown | PASS (2026-12-06) | 3208 | 2020-09-07 | 0.10 beta | |
| [HF1](http://aminet.net/game/2play/HF1.lha) | Unknown | PASS (2026-12-06) | 2200 | 1995-09-03 | Unknown | |
| [HFM2_2](http://aminet.net/disk/misc/HFM2_2.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2782 | 1996-10-04 | Unknown | Execution: HFMounter2_2/Install_HFM, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:Devs/fmsdisk.device (2388 bytes ----rwed); only in A System:Devs/hf-mountlist (3007 bytes ----rwed); only in A System:Locale/Help/deutsch/.info (564 bytes ----rw-d); only in A System:Locale/Help/deutsch/HFM.guide (16654 bytes ----rwed); only in A System:Locale/Help/deutsch/HFM.guide.info (1658 bytes ----rwed); changed System:S/user-startup (content 1325 -> 1276 bytes); only in A System:Storage/DOSDrivers/.info (564 bytes ----rw-d); only in A System:Storage/DOSDrivers/HF0 (397 bytes ----rwed); only in A System:Storage/DOSDrivers/HF0.info (481 bytes ----rwed); only in A System:System/MUI/Locale/Catalogs/deutsch/HFM.catalog (1102 bytes ----rwed); only in A assign FMS: System:. Cause: InstallerLG stops with "Line 342: Could not write to file 'locale:catalogs/deutsch/HFM.catalog'" (on its screen). On the rig the drawer deutsch exists only in the second directory of the LOCALE: multi-assign, System:System/MUI/Locale; Commodore's Installer 43.3 writes the catalog there and goes on, so the device, mountlist, DOSDriver, help, FMS: assign and S:user-startup lines that follow are only in A too. As in tpaint. |
| [HIT1_0](http://aminet.net/game/wb/HIT1_0.lha) | Unknown | PASS (2026-12-06) | 2350 | 1997-09-23 | Unknown | |
| [HJSplit_GUI](http://aminet.net/util/misc/HJSplit_GUI.lha) | PASS (2020-10-01) | PASS (2026-12-06) | 2200 | 2000-06-15 | 1.0 | |
| [HLHandler110](http://aminet.net/comm/www/HLHandler110.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2547 | 1997-03-31 | HotListHandler 1.10 (30-Mar-97) | Execution: Installer, InstallerLG 0812e2e. Without AWeb on the rig every askdir default is the package's own drawer, so both copy HotListHandler, its guide and icons into it, set its tooltypes and run the hotlist clean-up, to the end (rc 0), with the same result there and nothing else changed. |
| [HMAX200e](http://aminet.net/comm/maxs/HMAX200e.lha) | Unknown | PASS (2026-12-06) | 1755 | 1996-08-03 | 2.00 | |
| [HP-Cheat](http://aminet.net/game/hint/HP-Cheat.lha) | PASS (2020-10-01) | PASS (2026-12-06) | 2053 | 1996-08-02 | Unknown | |
| [HP_Control_ita](http://aminet.net/text/print/HP_Control_ita.lha) | FAIL (2026-12-07) | PASS (2026-12-06) | 1747 | 1996-06-24 | Unknown | Execution: hp_control_italiano/INSTALLA, InstallerLG 2e47acd. The script copies one file: (copyfiles (source "catalogs/italiano/HP_control.catalog") (dest "locale:catalogs/italiano/")). On the rig the italiano drawer is only in LOCALE:'s second directory, System:System/MUI/Locale. Commodore's Installer 43.3 writes System:System/MUI/Locale/Catalogs/italiano/HP_control.catalog (5838 bytes) and finishes (rc 0); InstallerLG stops with "Could not write to file" and installs nothing (see man3801). |
| [HQMM](http://aminet.net/game/edit/HQMM.lha) | PASS (2020-10-24) | PASS (2026-12-06) | 2413 | 1994-06-02 | 1.14 | |
| [HSMathLibs_040](http://aminet.net/util/libs/HSMathLibs_040.lha) | Unknown | PASS (2026-12-06) | 4068 | 2012-02-17 | 46.00 demo (24.09.11) | |
| [HSMathLibs_060](http://aminet.net/util/libs/HSMathLibs_060.lha) | Unknown | PASS (2026-12-06) | 3865 | 2012-02-17 | 46.00 demo (24.09.11) | |
| [HSMathLibs_881](http://aminet.net/util/libs/HSMathLibs_881.lha) | Unknown | PASS (2026-12-06) | 3680 | 2012-02-17 | 46.00 demo (24.09.11) | |
| [HTML-Heaven](http://aminet.net/text/hyper/HTML-Heaven.lha) | Unknown | PASS (2026-12-06) | 1903 | 1996-01-16 | Unknown | |
| [HTMLEdit](http://aminet.net/text/hyper/HTMLEdit.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2164 | 1998-08-01 | Unknown | |
| [HTMLGrad1_0](http://aminet.net/text/hyper/HTMLGrad1_0.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 1834 | 1997-08-09 | Unknown | |
| [HTMLread](http://aminet.net/comm/mail/HTMLread.lha) | Unknown | PASS (2026-12-06) | 2358 | 2001-03-13 | 1.1 | |
| [HTTPResume_Pol](http://aminet.net/comm/www/HTTPResume_Pol.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2491 | 2001-05-10 | 1.0 | Execution: httpresume1.9pl/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "HTTPResume.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/HTTPResume.catalog (4598 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07). |
| [HTTX](http://aminet.net/comm/www/HTTX.lha) | Unknown | PASS (2026-12-06) | 2682 | 2016-05-02 | 2.0b | |
| [HWP_AHX](http://aminet.net/dev/hwood/HWP_AHX.lha) | PASS (2018-10-13) | PASS (2026-12-06) | 11141 | 2026-05-11 | 1.4 | |
| [HWP_AIFF](http://aminet.net/dev/hwood/HWP_AIFF.lha) | PASS (2018-10-13) | PASS (2026-12-06) | 10306 | 2018-02-20 | 1.2 | |
| [HWP_APNG](http://aminet.net/dev/hwood/HWP_APNG.lha) | PASS (2018-10-13) | PASS (2026-12-06) | 10894 | 2026-05-25 | 1.4 | |
| [HWP_AVCodec](http://aminet.net/dev/hwood/HWP_AVCodec.lha) | PASS (2018-10-13) | PASS (2026-12-06) | 12124 | 2026-10-19 | 1.7 | |
| [HWP_DigiBooster](http://aminet.net/dev/hwood/HWP_DigiBooster.lha) | PASS (2018-10-18) | PASS (2026-12-06) | 9918 | 2026-05-11 | 1.2 | |
| [HWP_FLIC](http://aminet.net/dev/hwood/HWP_FLIC.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 3634 | 2023-05-22 | 1.2 | |
| [HWP_FLICAnim](http://aminet.net/dev/hwood/HWP_FLICAnim.lha) | PASS (2018-10-18) | PASS (2026-12-06) | 9712 | 2015-07-31 | 1.1 | |
| [HWP_GLGalore](http://aminet.net/dev/hwood/HWP_GLGalore.lha) | PASS (2018-10-18) | PASS (2026-12-06) | 10496 | 2017-05-23 | 1.1 | |
| [HWP_HTTPStreamer](http://aminet.net/dev/hwood/HWP_HTTPStreamer.lha) | PASS (2018-10-18) | PASS (2026-12-06) | 9844 | 2026-07-13 | 2.1 | |
| [HWP_Iconic](http://aminet.net/dev/hwood/HWP_Iconic.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 4754 | 2026-05-25 | 1.1 | |
| [HWP_JPEG2000](http://aminet.net/dev/hwood/HWP_JPEG2000.lha) | PASS (2018-10-21) | PASS (2026-12-06) | 9432 | 2023-05-22 | 1.2 | |
| [HWP_MP3Enc](http://aminet.net/dev/hwood/HWP_MP3Enc.lha) | Unknown | PASS (2026-12-06) | 1344 | 2026-03-10 | 1.0 | |
| [HWP_MUIRoyale](http://aminet.net/dev/hwood/HWP_MUIRoyale.lha) | PASS (2020-05-22) | PASS (2026-12-06) | 11777 | 2017-10-02 | 1.7 | |
| [HWP_Malibu](http://aminet.net/dev/hwood/HWP_Malibu.lha) | PASS (2018-10-19) | PASS (2026-12-06) | 8877 | 2024-10-09 | 1.5 | |
| [HWP_MovieSetter](http://aminet.net/dev/hwood/HWP_MovieSetter.lha) | PASS (2018-10-18) | PASS (2026-12-06) | 9264 | 2015-07-31 | 1.2 | |
| [HWP_OggTheora](http://aminet.net/dev/hwood/HWP_OggTheora.lha) | PASS (2018-10-19) | PASS (2026-12-06) | 9006 | 2026-05-25 | 1.2 | |
| [HWP_OggVorbis](http://aminet.net/dev/hwood/HWP_OggVorbis.lha) | PASS (2018-10-19) | PASS (2026-12-06) | 9485 | 2026-05-03 | 2.0 | |
| [HWP_PCX](http://aminet.net/dev/hwood/HWP_PCX.lha) | PASS (2018-10-19) | PASS (2026-12-06) | 8580 | 2023-05-22 | 1.2 | |
| [HWP_PDF](http://aminet.net/dev/hwood/HWP_PDF.lha) | Unknown | PASS (2026-12-06) | 1739 | 2026-03-22 | 2.0 | |
| [HWP_Pangomonium](http://aminet.net/dev/hwood/HWP_Pangomonium.lha) | Unknown | PASS (2026-12-06) | 4016 | 2024-10-01 | 2.1 | |
| [HWP_Plananarama](http://aminet.net/dev/hwood/HWP_Plananarama.lha) | Unknown | PASS (2026-12-06) | 8497 | 2023-12-11 | 2.2 | |
| [HWP_Planarama](http://aminet.net/dev/hwood/HWP_Planarama.lha) | PASS (2018-10-21) | Unknown | | | Unknown | |
| [HWP_Polybios](http://aminet.net/dev/hwood/HWP_Polybios.lha) | PASS (2018-10-20) | PASS (2026-12-06) | 8706 | 2020-12-08 | 1.3 | |
| [HWP_RapaGUI](http://aminet.net/dev/hwood/HWP_RapaGUI.lha) | PASS (2018-10-20) | PASS (2026-12-06) | 10815 | 2024-09-11 | 2.2a | |
| [HWP_RebelSDL](http://aminet.net/dev/hwood/HWP_RebelSDL.lha) | PASS (2020-06-23) | PASS (2026-12-06) | 8447 | 2020-09-28 | 1.1 | |
| [HWP_SID](http://aminet.net/dev/hwood/HWP_SID.lha) | PASS (2018-10-18) | PASS (2026-12-06) | 7919 | 2024-09-21 | 2.0 | |
| [HWP_SQLite3](http://aminet.net/dev/hwood/HWP_SQLite3.lha) | PASS (2018-10-21) | PASS (2026-12-06) | 8997 | 2017-04-02 | 1.2 | |
| [HWP_SVG](http://aminet.net/dev/hwood/HWP_SVG.lha) | Unknown | PASS (2026-12-06) | 988 | 2026-05-25 | 1.4 | |
| [HWP_SVGImage](http://aminet.net/dev/hwood/HWP_SVGImage.lha) | PASS (2018-10-19) | PASS (2026-12-06) | 8594 | 2018-02-20 | 1.3 | |
| [HWP_SoundFX](http://aminet.net/dev/hwood/HWP_SoundFX.lha) | Unknown | PASS (2026-12-06) | 982 | 2026-06-30 | 1.0 | |
| [HWP_TIFF](http://aminet.net/dev/hwood/HWP_TIFF.lha) | PASS (2018-10-19) | PASS (2026-12-06) | 7834 | 2026-05-25 | 1.3 | |
| [HWP_VectorGfx](http://aminet.net/dev/hwood/HWP_VectorGfx.lha) | PASS (2018-10-18) | PASS (2026-12-06) | 8470 | 2026-05-25 | 1.3 | |
| [HWP_XAD](http://aminet.net/dev/hwood/HWP_XAD.lha) | PASS (2018-10-18) | PASS (2026-12-06) | 7298 | 2026-05-31 | 1.1 | |
| [HWP_XLSX](http://aminet.net/dev/hwood/HWP_XLSX.lha) | Unknown | PASS (2026-12-06) | 3256 | 2026-09-15 | 1.1 | |
| [HWP_XML](http://aminet.net/dev/hwood/HWP_XML.lha) | Unknown | PASS (2026-12-06) | 3457 | 2026-06-08 | 2.1 | |
| [HWP_XMLParser](http://aminet.net/dev/hwood/HWP_XMLParser.lha) | PASS (2018-10-17) | Unknown | | | Unknown | |
| [HWP_XMP](http://aminet.net/dev/hwood/HWP_XMP.lha) | PASS (2020-04-10) | PASS (2026-12-06) | 6064 | 2026-05-11 | 1.1 | |
| [HWP_YAFA](http://aminet.net/dev/hwood/HWP_YAFA.lha) | PASS (2018-10-17) | PASS (2026-12-06) | 7069 | 2023-05-22 | 1.2 | |
| [HWP_ZIP](http://aminet.net/dev/hwood/HWP_ZIP.lha) | PASS (2018-10-13) | PASS (2026-12-06) | 7678 | 2026-03-02 | 2.1 | |
| [HWP_hTeX](http://aminet.net/dev/hwood/HWP_hTeX.lha) | Unknown | PASS (2026-12-06) | 3753 | 2024-06-03 | 1.0 | |
| [HWP_hURL](http://aminet.net/dev/hwood/HWP_hURL.lha) | PASS (2019-04-07) | PASS (2026-12-06) | 9354 | 2026-09-21 | 2.2 | |
| [HandBook104](http://aminet.net/util/cdity/HandBook104.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2275 | 1997-12-18 | 1.04 | |
| [HappyDT](http://aminet.net/util/cdity/HappyDT.lha) | Unknown | PASS (2026-12-06) | 2487 | 1999-02-02 | 3.2 | |
| [HardwareAssist](http://aminet.net/driver/other/HardwareAssist.lha) | PASS (2020-08-18) | PASS (2026-12-06) | 3504 | 2004-01-13 | 0.33 | |
| [Hd_Lion_V_M](http://aminet.net/game/patch/Hd_Lion_V_M.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 1938 | 2001-03-24 | Unknown | Execution: LionKingAGA/Lion King Install, InstallerLG d4ad6bc. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "hf1:" in line 63.". |
| [Headquarters](http://aminet.net/game/misc/Headquarters.lha) | Unknown | PASS (2026-12-06) | 2399 | 1997-05-04 | 2.057 | |
| [Heddley11](http://aminet.net/text/hyper/Heddley11.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2125 | 1994-09-27 | Unknown | |
| [Henry](http://aminet.net/comm/irc/Henry.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2196 | 1998-12-04 | Unknown | |
| [Herald](http://aminet.net/util/cdity/Herald.lha) | Unknown | PASS (2026-12-06) | 682 | 2026-11-22 | 1.6 | |
| [HexSee](http://aminet.net/util/misc/HexSee.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2569 | 2022-12-05 | 1.0.2 | Same results apart from known differences, not counted (the user, 2026-12-08): changed Work:HexSee/HexSee.guide.info (content 468 -> 464 bytes; known: the same icon but for an empty tool-type list or the order of its tool types). |
| [HexSee_OS4](http://aminet.net/util/misc/HexSee_OS4.lha) | Unknown | PASS (2026-12-06) | 2320 | 2024-02-21 | 1.1 | |
| [HexagonII](http://aminet.net/game/board/HexagonII.lha) | PASS (2020-10-01) | PASS (2026-12-06) | 2529 | 1997-06-15 | V1R0 | |
| [HitPuzzleReg](http://aminet.net/game/think/HitPuzzleReg.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2244 | 2000-04-20 | 1.6r | |
| [HitPuzzle](http://aminet.net/game/think/HitPuzzle.lha) | PASS (2020-08-09) | PASS (2026-12-06) | 2364 | 1998-05-18 | 1.6 | |
| [HitTiles2SE](http://aminet.net/game/think/HitTiles2SE.lha) | Unknown | PASS (2026-12-06) | 2193 | 1998-05-18 | 1.0 | |
| [HitTiles2SEreg](http://aminet.net/game/think/HitTiles2SEreg.lha) | Unknown | PASS (2026-12-06) | 2323 | 2000-04-20 | 1.1r | |
| [HitTiles2](http://aminet.net/game/think/HitTiles2.lha) | Unknown | PASS (2026-12-06) | 2185 | 1996-12-23 | Unknown | |
| [HitUtility](http://aminet.net/util/misc/HitUtility.lha) | Unknown | PASS (2026-12-06) | 2142 | 2000-04-20 | 1.0 | |
| [HollywoodPlayer](http://aminet.net/dev/hwood/HollywoodPlayer.lha) | Unknown | PASS (2026-12-06) | 8201 | 2026-01-26 | 11.0 | |
| [HomeBank](http://aminet.net/biz/misc/HomeBank.lha) | PASS (2020-03-18) | PASS (2026-12-06) | 3968 | 2005-04-26 | 3.1 | |
| [Homebank_SK](http://aminet.net/comm/misc/Homebank_SK.lha) | Unknown | PASS (2026-12-06) | 2386 | 2002-01-05 | 4.4 (release 0) | |
| [Homer15](http://aminet.net/util/wb/Homer15.lha) | PASS (2020-10-01) | PASS (2026-12-06) | 2334 | 1996-05-15 | 1.5 | |
| [HostJunkey101](http://aminet.net/comm/tcp/HostJunkey101.lha) | Unknown | PASS (2026-12-06) | 2195 | 1998-11-24 | Unknown | |
| [HunOpus](http://aminet.net/util/dopus/HunOpus.lha) | Unknown | PASS (2026-12-06) | 2036 | 2000-08-25 | 0.1b | |
| [HuntnGather](http://aminet.net/util/dir/HuntnGather.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 3356 | 2021-12-10 | 1.7.7 | |
| [Hurl](http://aminet.net/comm/mail/Hurl.lha) | PASS (2020-10-01) | PASS (2026-12-06) | 2161 | 1999-06-01 | 2.15 | |
| [HydraBBS](http://aminet.net/comm/bbs/HydraBBS.lha) | Unknown | PASS (2026-12-06) | 2833 | 1999-08-18 | 1.10 | |
| [HydraBBSu10](http://aminet.net/comm/bbs/HydraBBSu10.lha) | Unknown | PASS (2026-12-06) | 1909 | 1999-08-18 | 1.10 | |
| [HydraBBSu11](http://aminet.net/comm/bbs/HydraBBSu11.lha) | Unknown | PASS (2026-12-06) | 1861 | 1999-09-01 | 1.11 | |
| [HydraBBSu12](http://aminet.net/comm/bbs/HydraBBSu12.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2041 | 1999-09-23 | 1.12 | Execution: HBBS_Upgrade/Installer_Script, InstallerLG d4ad6bc. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. |
| [HydraBBSu1](http://aminet.net/comm/bbs/HydraBBSu1.lha) | Unknown | PASS (2026-12-06) | 2116 | 1999-07-05 | 1.01 | |
| [HydraBBSu2](http://aminet.net/comm/bbs/HydraBBSu2.lha) | Unknown | PASS (2026-12-06) | 2093 | 1999-07-05 | 1.02 | |
| [HydraBBSu3](http://aminet.net/comm/bbs/HydraBBSu3.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2116 | 1999-07-05 | 1.03 | Execution: HBBS_Upgrade/Installer_Script, InstallerLG d4ad6bc. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. |
| [HydraBBSu4](http://aminet.net/comm/bbs/HydraBBSu4.lha) | Unknown | PASS (2026-12-06) | 1867 | 1999-07-12 | 1.04 | |
| [HydraBBSu5](http://aminet.net/comm/bbs/HydraBBSu5.lha) | Unknown | PASS (2026-12-06) | 1877 | 1999-07-17 | 1.05 | |
| [HydraBBSu6](http://aminet.net/comm/bbs/HydraBBSu6.lha) | Unknown | PASS (2026-12-06) | 1863 | 1999-07-31 | 1.06 | |
| [HydraBBSu7](http://aminet.net/comm/bbs/HydraBBSu7.lha) | Unknown | PASS (2026-12-06) | 1843 | 1999-08-06 | 1.07 | |
| [HydraBBSu8](http://aminet.net/comm/bbs/HydraBBSu8.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 1843 | 1999-08-09 | 1.08 | Execution: HBBS_Upgrade/Installer_Script, InstallerLG d4ad6bc. Commodore's Installer ran the script with line 39: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. |
| [Hydrocis19](http://aminet.net/game/think/Hydrocis19.lha) | Unknown | PASS (2026-12-06) | 2472 | 1996-01-18 | Unknown | |
| [HyperHelp](http://aminet.net/util/cdity/HyperHelp.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2502 | 1994-05-19 | Unknown | |
| [h_max_222](http://aminet.net/comm/maxs/h_max_222.lha) | Unknown | PASS (2026-12-06) | 1715 | 1997-05-25 | 2.22 | |
| [ha3upgs1](http://aminet.net/misc/emu/ha3upgs1.lha) | Unknown | PASS (2026-12-06) | 2725 | 1997-02-19 | Unknown | |
| [hardchecker1_8](http://aminet.net/comm/bbs/hardchecker1_8.lha) | Unknown | PASS (2026-12-06) | 1844 | 1999-10-28 | Unknown | |
| [hardchecker](http://aminet.net/comm/bbs/hardchecker.lha) | Unknown | PASS (2026-12-06) | 1841 | 1999-11-18 | Unknown | |
| [hboot201](http://aminet.net/util/boot/hboot201.lha) | Unknown | PASS (2026-12-06) | 1986 | 1996-06-08 | 2.01 | |
| [hdfrequency](http://aminet.net/mus/misc/hdfrequency.lha) | PASS (2020-10-24) | PASS (2026-12-06) | 2143 | 1994-05-06 | Unknown | |
| [hdpp20](http://aminet.net/util/boot/hdpp20.lha) | Unknown | FAIL (2026-12-06) | 2136 | 2000-08-29 | 2.0 (03-02-1999) | Syntax: UnInstall_HDPP line 27: (delete "FONTS:HDPP.font") is closed before its options, leaving a ')' too many. |
| [heretic2_ger](http://aminet.net/game/data/heretic2_ger.lha) | Unknown | PASS (2026-12-06) | 2394 | 2003-03-23 | Unknown | |
| [hguide_hdtc](http://aminet.net/util/dtype/hguide_hdtc.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2533 | 1998-06-02 | 40.20 | Execution: hguide_hdtc/DT-Install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:Datatypes.info (564 bytes ----rw-d); only in A System:Datatypes/Docs.info (564 bytes ----rw-d). Not counted, known differences (the user, 2026-12-08): System:Datatypes/Misc/Install/Options.info (content 1924 -> 1924 bytes; known: the same icon but for an empty tool-type list or the order of its tool types). Cause: (makedir "Sys:Datatypes/Docs/HyperText" (infos)) (procedure P_MkDirInfo, line 2014) with neither Sys:Datatypes nor Docs there yet. Commodore's Installer 43.3 creates the three drawers and gives each an icon (Datatypes.info, Docs.info, HyperText.info); InstallerLG creates them and gives only the last one, HyperText, an icon (h_makedir, src/file.c). The same script and difference as html_hdtc. |
| [hivelyplay](http://aminet.net/mus/play/hivelyplay.lha) | PASS (2020-07-08) | PASS (2026-12-06) | 4840 | 2007-12-01 | 1.3 | |
| [hivelyreplay.i386-aros](http://aminet.net/mus/play/hivelyreplay.i386-aros.lha) | Unknown | PASS (2026-12-06) | 2169 | 2021-01-27 | 0.2 | |
| [hlink2](http://aminet.net/util/cli/hlink2.lha) | Unknown | PASS (2026-12-06) | 2266 | 1996-01-25 | Unknown | |
| [hmrpatch](http://aminet.net/util/misc/hmrpatch.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2182 | 1997-02-20 | Homer v1.5P (Patched) | |
| [hnet](http://aminet.net/comm/net/hnet.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2717 | 1996-04-09 | Unknown | |
| [hotlist_module](http://aminet.net/util/dopus/hotlist_module.lha) | Unknown | PASS (2026-12-06) | 1972 | 1996-10-18 | Unknown | |
| [hp_control](http://aminet.net/text/print/hp_control.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 1831 | 1996-04-16 | Unknown | Execution: HP_Control/Install/HP_Control.install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:Tools/HP_Control/Catalogs/deutsch (dir ----rwed); only in A System:Tools/HP_Control/Catalogs/deutsch/HP_Control.catalog (5802 bytes ----rwed); only in A System:Tools/HP_Control/Catalogs/english (dir ----rwed); only in A System:Tools/HP_Control/Catalogs/english/HP_Control.catalog (5418 bytes ----rwed); only in A System:Tools/HP_Control/Docs.info (900 bytes ----rwed); only in A System:Tools/HP_Control/Docs/Deutsch/HP_Control.Dok (35806 bytes ----rwed); only in A System:Tools/HP_Control/Docs/Deutsch/HP_Control.Guide (32678 bytes ----rwed); only in A System:Tools/HP_Control/HP_Control.info (663 bytes ----rw-d); only in A System:Tools/HP_Control/HPControl (19708 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_BEST (2172 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP4 (1712 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP4L (1850 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP4M (1766 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP4ML (1872 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP4SI (1784 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP4SIMX (1756 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP540 (1088 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP5L (1872 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP5MP (1920 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP5P (1872 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP600 (1088 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP660c (1088 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HP850c (1022 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HPIII (1004 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HPIIID (1036 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HPIIIP (1008 bytes ----rwed); only in A System:Tools/HP_Control/Printer/PrinterData_HPIIISI (1162 bytes ----rwed); only in A System:WBStartup/HP_Control.info (663 bytes ----rw-d). |
| [hp_dj600](http://aminet.net/text/print/hp_dj600.lha) | Unknown | PASS (2026-12-06) | 1728 | 1996-10-14 | Unknown | |
| [hpasm3.10e](http://aminet.net/misc/emu/hpasm3.10e.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2438 | 1994-10-13 | Unknown | Same results apart from known differences, not counted (the user, 2026-12-08): changed System:HPAsm/examples/MagicDemo.cod.info (content 627 -> 623 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed System:HPAsm/HPAsm.info (content 1370 -> 1366 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed System:Prefs/Env-Archive/HPAsm/code.info (content 627 -> 623 bytes; known: the same icon but for an empty tool-type list or the order of its tool types); changed ENV:HPAsm/code.info (content 627 -> 623 bytes; known: the same icon but for an empty tool-type list or the order of its tool types). |
| [hsc-ps](http://aminet.net/text/hyper/hsc-ps.lha) | Unknown | Unknown (2026-12-06) | 1848 | 1998-11-19 | Unknown | |
| [hsc-source](http://aminet.net/text/hyper/hsc-source.lha) | Unknown | PASS (2026-12-06) | 1852 | 1998-09-24 | Unknown | |
| [hsc](http://aminet.net/text/hyper/hsc.lha) | Unknown | PASS (2026-12-06) | 2116 | 1998-09-24 | 0.917 | |
| [hsdisk1](http://aminet.net/comm/bbs/hsdisk1.lha) | Unknown | PASS (2026-12-06) | 2174 | 1995-04-16 | Unknown | |
| [hserv](http://aminet.net/comm/www/hserv.lha) | Unknown | PASS (2026-12-06) | 2853 | 2006-02-03 | 35.0 | |
| [html-php](http://aminet.net/text/edit/html-php.lha) | Unknown | PASS (2026-12-06) | 2385 | 2002-04-15 | 3.6 | |
| [html-text](http://aminet.net/text/misc/html-text.lha) | Unknown | PASS (2026-12-06) | 1984 | 1996-10-31 | Unknown | |
| [html_gadget](http://aminet.net/dev/gui/html_gadget.lha) | Unknown | PASS (2026-12-06) | 585 | 2026-10-18 | 1.2 | |
| [html_hdtc](http://aminet.net/util/dtype/html_hdtc.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2475 | 1997-12-10 | 40.8 | Execution: html_hdtc/DT-Install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A System:Datatypes.info (564 bytes ----rw-d); only in A System:Datatypes/Docs.info (564 bytes ----rw-d). Not counted, known differences (the user, 2026-12-08): System:Datatypes/Misc/Install/Options.info (content 1924 -> 1924 bytes; known: the same icon but for an empty tool-type list or the order of its tool types). Cause: (makedir "Sys:Datatypes/Docs/HyperText" (infos)) (procedure P_MkDirInfo, line 1788) with neither Sys:Datatypes nor Docs there yet. Commodore's Installer 43.3 creates the three drawers and gives each an icon (Datatypes.info, Docs.info, HyperText.info); InstallerLG creates them and gives only the last one, HyperText, an icon (h_makedir, src/file.c). |
| [htmlcat](http://aminet.net/gfx/misc/htmlcat.lha) | Unknown | PASS (2026-12-06) | 1914 | 1997-09-05 | 2.10 | |
| [httphandler](http://aminet.net/comm/www/httphandler.lha) | PASS (2020-07-04) | PASS (2026-12-06) | 3906 | 2022-06-03 | 1.11 | |
| [httpproxy-0_14](http://aminet.net/comm/tcp/httpproxy-0_14.lha) | Unknown | PASS (2026-12-06) | 2338 | 1996-08-22 | 0.14 public beta | |
| [hubbub](http://aminet.net/util/libs/hubbub.lha) | PASS (2020-07-15) | PASS (2026-12-06) | 2930 | 2012-04-08 | 1.3 (0.1.2) | |
| [hypass10](http://aminet.net/dev/cross/hypass10.lha) | PASS (2020-07-30) | PASS (2026-12-06) | 2715 | 1998-07-08 | Unknown | |
| [hypertext_dtc](http://aminet.net/util/dtype/hypertext_dtc.lha) | Unknown | PASS (2026-12-06) | 2585 | 1998-06-02 | 40.27 | |
