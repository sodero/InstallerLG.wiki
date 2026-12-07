| Installer | Execution            | Syntax            | Downloads | Released   | Version | Comment |
| :-------  | :------------------- | :---------------- | --------: | :--------- | :------ | :------ |
| [X-Arc](http://aminet.net/util/arc/X-Arc.lha) | PASS (2020-08-16) | PASS (2026-12-06) | 4318 | 1999-02-04 | Unknown | |
| [XADOpus1.2ISO](http://aminet.net/util/dopus/XADOpus1.2ISO.lha) | Unknown | PASS (2026-12-06) | 2278 | 2001-09-14 | 1.0 | |
| [XADOpus1.2PL](http://aminet.net/util/dopus/XADOpus1.2PL.lha) | Unknown | PASS (2026-12-06) | 2206 | 2001-09-14 | 1.0 | |
| [XBaze-7.3](http://aminet.net/biz/dbase/XBaze-7.3.lha) | Unknown | PASS (2026-12-06) | 3180 | 2005-04-29 | 7.3.1 (27.04.2005) | |
| [XES](http://aminet.net/text/edit/XES.lha) | Unknown | PASS (2026-12-06) | 2478 | 1995-08-26 | Unknown | |
| [XIT](http://aminet.net/util/pack/XIT.lha) | PASS (2020-08-19) | PASS (2026-12-06) | 2159 | 1997-02-05 | 1.0 | |
| [XLabProcess](http://aminet.net/gfx/misc/XLabProcess.lha) | Unknown | PASS (2026-12-06) | 2117 | 1997-12-01 | V1.24a | |
| [XModule34](http://aminet.net/mus/edit/XModule34.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2928 | 1995-06-21 | Unknown | |
| [XMouseD](http://aminet.net/driver/input/XMouseD.lha) | Unknown | PASS (2026-12-06) | 695 | 2026-07-21 | 1.0 | |
| [XOpa1_95](http://aminet.net/util/moni/XOpa1_95.lha) | FAIL (2026-12-07) | PASS (2026-12-06) | 2457 | 1998-10-20 | Unknown | Execution: xopa/XOpa-Installation, InstallerLG 0812e2e. The script does (set @user-level 1) at the start. Commodore's Installer 43.3 stays at NOVICE (the rig starts it with DEFUSER NOVICE) and takes every default; InstallerLG honours the set and asks its questions (the rig pressed Proceed each time). The destination is (askdir (default @default-dest)) with @default-dest "Work:Tools", a drawer the rig does not have. Commodore's takes it, creates Work:Tools (with a default drawer icon Work:Tools.info, 564 bytes, ----rw-d) and installs XOpa, XOpa-Registration and XOpa.guide with their icons into it. InstallerLG's askdir shows "Work:" instead of the missing default (seen on the screen), so the same files land in Work: itself (Work:XOpa, Work:XOpa.info, Work:XOpa-Registration(.info), Work:XOpa.guide(.info)), and copyfiles (infos) into that volume root leaves a default drawer icon as .info in the script's drawer (xopa/.info in the package; h_suffix("Work:", "info") is "", see ARTM2_04). Both end with rc 0. |
| [XOpa1_96](http://aminet.net/util/moni/XOpa1_96.lha) | Unknown | PASS (2026-12-06) | 3312 | 2000-01-28 | Unknown | |
| [XPKDT-1.0B](http://aminet.net/util/dtype/XPKDT-1.0B.lha) | Unknown | PASS (2026-12-06) | 2468 | 1995-11-25 | Unknown | |
| [XPKGuide](http://aminet.net/text/hyper/XPKGuide.lha) | PASS (2020-08-19) | PASS (2026-12-06) | 2409 | 1995-05-19 | Unknown | |
| [XPKatana](http://aminet.net/util/pack/XPKatana.lha) | Unknown | PASS (2026-12-06) | 3592 | 2000-04-13 | 1.8 | |
| [XenoDemo2](http://aminet.net/comm/xeno/XenoDemo2.lha) | Unknown | PASS (2026-12-06) | 1871 | 1996-03-25 | Unknown | |
| [XenomorphHD](http://aminet.net/game/patch/XenomorphHD.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2125 | 1998-03-25 | 1.0 | |
| [XiPaint4-ITA](http://aminet.net/gfx/misc/XiPaint4-ITA.lha) | FAIL (2026-12-07) | PASS (2026-12-06) | 2026 | 1996-05-14 | Unknown | Execution: XiPaint-Italiano/Installa traduzione, InstallerLG 0812e2e. XiPaint is not installed on the rig, so the askdir default Work:XiPaint40 does not exist. The call is (copyfiles (source "languages") (dest (tackon xidir "languages")) (all) (optional nofail)). Commodore's Installer 43.3 does not create the missing parent: it stops with "COPYFILES: Couldn't create directory Work:XiPaint40/languages in line 14" and installs nothing. InstallerLG creates the whole path (src/file.c h_makedir_path makes every missing level) and installs Work:XiPaint40/languages/Aiuto and Italiano; both end with rc 0. |
| [Xtruder37](http://aminet.net/util/virus/Xtruder37.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2103 | 1997-08-31 | 3.7 | |
| [xFX](http://aminet.net/util/arc/xFX.lha) | PASS (2020-07-30) | PASS (2026-12-06) | 3635 | 1998-04-30 | 1.2 | |
| [xSysInfo](http://aminet.net/util/moni/xSysInfo.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2334 | 2026-10-07 | 0.12.0 | |
| [xad_7z](http://aminet.net/util/arc/xad_7z.lha) | PASS (2020-07-01) | PASS (2026-12-06) | 14431 | 2017-10-29 | 2.8 | |
| [xad_PackDir](http://aminet.net/dev/src/xad_PackDir.lha) | FAIL (2026-12-07) | PASS (2026-12-06) | 1858 | 2025-09-12 | 1.0 | Execution: Install, InstallerLG 0812e2e. Both finish (rc 0) and install LIBS:xad/PackDir, but different builds: Commodore's Installer 43.3 the 68020 one (PackDir.020, 6164 bytes), InstallerLG the 68000 one (PackDir.000, 6468 bytes). The script picks it with (patmatch "(68020\|68030)" (database "cpu")): on the rig's 68030 (database "cpu") is "68030" with Commodore's and "M68030" with InstallerLG (src/probe.c h_cpu_name), which the pattern does not match (see acuseeme2_02). |
| [xad_fs](http://aminet.net/disk/misc/xad_fs.lha) | PASS (2020-05-09) | PASS (2026-12-06) | 3496 | 2014-04-07 | 53.1 | |
| [xad_lha](http://aminet.net/util/arc/xad_lha.lha) | Unknown | PASS (2026-12-06) | 10420 | 2011-02-08 | 1.16 | |
| [xad_libarchive](http://aminet.net/util/arc/xad_libarchive.lha) | PASS (2019-06-12) | PASS (2026-12-06) | 3218 | 2019-06-21 | 3.3 | |
| [xad_rar](http://aminet.net/util/arc/xad_rar.lha) | Unknown | PASS (2026-12-06) | 20560 | 2012-02-12 | 2.5 | |
| [xad_xfd](http://aminet.net/util/arc/xad_xfd.lha) | Unknown | PASS (2026-12-06) | 4033 | 2014-08-26 | 1.2 | |
| [xad_xz](http://aminet.net/util/arc/xad_xz.lha) | Unknown | PASS (2026-12-06) | 3941 | 2012-01-27 | 1.2 | |
| [xadmaster000](http://aminet.net/util/arc/xadmaster000.lha) | Unknown | PASS (2026-12-06) | 9374 | 2003-10-18 | 12.1 | |
| [xadmaster020](http://aminet.net/util/arc/xadmaster020.lha) | Unknown | PASS (2026-12-06) | 19714 | 2003-12-07 | 12.1a | |
| [xadmaster060](http://aminet.net/util/arc/xadmaster060.lha) | PASS (2020-02-07) | PASS (2026-12-06) | 9944 | 2003-12-07 | 12.1a | |
| [xaf](http://aminet.net/comm/xeno/xaf.lha) | Unknown | PASS (2026-12-06) | 6410 | 1995-07-06 | Unknown | |
| [xareafix](http://aminet.net/comm/xeno/xareafix.lha) | Unknown | PASS (2026-12-06) | 1789 | 1995-02-25 | Unknown | |
| [XDM20](http://aminet.net/util/arc/XDM20.lha) | PASS (2021-09-15) | PASS (2026-12-06) | 4748 | 2001-05-15 | Unknown | |
| [xemrip12](http://aminet.net/comm/misc/xemrip12.lha) | Unknown | PASS (2026-12-06) | 2619 | 1994-11-30 | Unknown | |
| [xfd_lzma](http://aminet.net/util/pack/xfd_lzma.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 4007 | 2014-08-26 | 1.2a | |
| [xfdmaster](http://aminet.net/util/pack/xfdmaster.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 20921 | 2003-10-18 | 1.38 / 39.15 | |
| [xfdmaster_os4](http://aminet.net/util/libs/xfdmaster_os4.lha) | PASS (2020-07-14) | PASS (2026-12-06) | 3062 | 2014-09-12 | 53.7 | |
| [xfile](http://aminet.net/comm/xeno/xfile.lha) | FAIL (2026-12-07) | PASS (2026-12-06) | 1987 | 1995-04-17 | Unknown | Execution: xfile/Install-XFile, InstallerLG 0812e2e. Both finish (rc 0) and install the same files. The difference: (copyfiles (source "Libs/reqtools.library") (dest "LIBS:") (infos) (confirm)), into an assign root. Commodore's Installer 43.3 writes a default drawer icon System:Libs/.info (564 bytes); InstallerLG writes it into the script's drawer instead, pkg:xfile/.info (see ARTM2_04). |
| [XLToolKitGui] (http://aminet.net/gfx/misc/XLToolKitGUI.lha) | PASS (2021-09-15) | PASS (2026-12-06) | 2366 | 1997-04-25 | 1.1 | |
| [xircomce2](http://aminet.net/driver/net/xircomce2.lha) | Unknown | PASS (2026-12-06) | 3589 | 2024-12-23 | 1.1 | |
| [xmp](http://aminet.net/mus/play/xmp.lha) | PASS (2020-07-04) | PASS (2026-12-06) | 4019 | 2013-03-13 | 4.1 (XMP 3.9.0) | |
| [xpkBZP2](http://aminet.net/util/pack/xpkBZP2.lha) | FAIL (2026-12-07) | PASS (2026-12-06) | 3558 | 2005-03-06 | 1.7 | Execution: xpkBZP2/Install_xpkBZP2, InstallerLG 0812e2e. The script maps (database "cpu") with (if (= #cpustr "68030") (set #cpu 1)) and so on, and aborts when nothing matches. Commodore's Installer 43.3 gets "68030", builds the 68030 library in RAM:T (xpkBZP2.library.030, 34876 bytes) and installs it as LIBS:Compressors/xpkBZP2.library, making the Compressors drawer (rc 0). InstallerLG gets "M68030", matches nothing, and aborts with the script's "You must have at least a 68020 processor to use this compression library." on the rig's 68030, installing nothing (see acuseeme2_02). |
| [xpkDisk37_8c](http://aminet.net/util/pack/xpkDisk37_8c.lha) | PASS (2026-12-07) | PASS (2026-12-06) | 2054 | 1995-04-12 | Unknown | |
| [xpkL2XZ](http://aminet.net/util/pack/xpkL2XZ.lha) | Unknown | PASS (2026-12-06) | 2212 | 2014-09-29 | 1.1 | |
| [xpkLZ40](http://aminet.net/util/pack/xpkLZ40.lha) | PASS (2020-07-04) | PASS (2026-12-06) | 2167 | 2014-10-14 | 1.1 | |
| [xpkSQSH_OS4](http://aminet.net/util/pack/xpkSQSH_OS4.lha) | Unknown | PASS (2026-12-06) | 11240 | 2014-09-14 | 2.1 | |
| [xpk_User](http://aminet.net/util/pack/xpk_User.lha) | Unknown | PASS (2026-12-06) | 18167 | 2000-12-11 | 5.2a | |
| [xpm-dt](http://aminet.net/util/dtype/xpm-dt.lha) | Unknown | PASS (2026-12-06) | 2950 | 2000-03-28 | 43.2 | |
| [xref_v1.1](http://aminet.net/dev/misc/xref_v1.1.lha) | Unknown | PASS (2026-12-06) | 2766 | 1995-02-04 | Unknown | |
| [xtr-adf](http://aminet.net/game/data/xtr-adf.lha) | Unknown | PASS (2026-12-06) | 2666 | 1997-03-27 | Unknown | |
| [xtru](http://aminet.net/game/patch/xtru.lha) | Unknown | PASS (2026-12-06) | 2041 | 1999-05-18 | 2.1 | |
| [xuucp](http://aminet.net/comm/xeno/xuucp.lha) | Unknown | PASS (2026-12-06) | 2014 | 1995-02-27 | Unknown | |
| [xvslibrary](http://aminet.net/util/virus/xvslibrary.lha) | PASS (2021-09-15) | PASS (2026-12-06) | 14145 | 2025-04-11 | 33.49 | nice background |
