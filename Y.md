| Installer | Execution            | Syntax            | Downloads | Released   | Version | Comment |
| :-------  | :------------------- | :---------------- | --------: | :--------- | :------ | :------ |
| [YAG_Genesis](http://aminet.net/misc/emu/YAG_Genesis.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 3236 | 2001-05-28 | 1.0 | Execution: YAG_Genesis/Install, InstallerLG d4ad6bc. Both copy YAG Genesis into Work: and its guide into HELP: alike. Then (if (exists "locale:catalogs/français") (copyfiles (source "catalogs/YAG_Genesis.catalog") (dest "locale:catalogs/français"))): on the rig that drawer is only in LOCALE:'s second directory, System:System/MUI/Locale. Commodore's Installer 43.3 writes System:System/MUI/Locale/Catalogs/français/YAG_Genesis.catalog (2232 bytes) and finishes (rc 0); InstallerLG stops with "Line 50: Could not write to file 'locale:catalogs/français/YAG_Genesis.catalog'" (see man3801). Rerun with InstallerLG d4ad6bc (2026-12-08): the same differences (first found with 0812e2e). Commodore's Installer now ran the script with line 2: (set @user-level 1) -> (user 1) (the rig's uae-userlevel), which changes nothing here. |
| [YAM13_5](http://aminet.net/comm/yam/YAM13_5.lha) | Unknown | PASS (2026-12-06) | 7634 | 1999-01-10 | 1.3.5 | |
| [YAM20](http://aminet.net/comm/yam/YAM20.lha) | Unknown | PASS (2026-12-06) | 8117 | 1999-07-12 | 2.0 (Release 2) | |
| [YAM29p1-AROS-i386](http://aminet.net/comm/yam/YAM29p1-AROS-i386.lha) | Unknown | PASS (2026-12-06) | 6958 | 2014-04-19 | 2.9p1 | |
| [YAM29p1-AROS-ppc](http://aminet.net/comm/yam/YAM29p1-AROS-ppc.lha) | Unknown | PASS (2026-12-06) | 6780 | 2014-04-19 | 2.9p1 | |
| [YAM29p1-AROS-x86_64](http://aminet.net/comm/yam/YAM29p1-AROS-x86_64.lha) | Unknown | PASS (2026-12-06) | 6801 | 2014-04-19 | 2.9p1 | |
| [YAM29p1-AmigaOS3](http://aminet.net/comm/yam/YAM29p1-AmigaOS3.lha) | Unknown | PASS (2026-12-06) | 8437 | 2014-04-19 | 2.9p1 | |
| [YAM29p1-AmigaOS4](http://aminet.net/comm/yam/YAM29p1-AmigaOS4.lha) | Unknown | PASS (2026-12-06) | 7110 | 2014-04-19 | 2.9p1 | |
| [YAM29p1-MorphOS](http://aminet.net/comm/yam/YAM29p1-MorphOS.lha) | Unknown | PASS (2026-12-06) | 7043 | 2014-04-19 | 2.9p1 | |
| [YAMSync](http://aminet.net/comm/misc/YAMSync.lha) | Unknown | PASS (2026-12-06) | 2410 | 2001-04-18 | 1.0 | |
| [YGM2.7PL](http://aminet.net/comm/tcp/YGM2.7PL.lha) | Unknown | PASS (2026-12-06) | 2509 | 2002-07-13 | 1.0 | |
| [YGM](http://aminet.net/comm/tcp/YGM.lha) | Unknown | PASS (2026-12-06) | 2807 | 2002-05-11 | 2.7 | |
| [YUVNdt](http://aminet.net/util/dtype/YUVNdt.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2873 | 1999-03-19 | Unknown | |
| [Yak212](http://aminet.net/util/cdity/Yak212.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2978 | 1996-04-30 | Unknown | |
| [Yatzy2000](http://aminet.net/game/misc/Yatzy2000.lha) | PASS (2020-08-19) | PASS (2026-12-06) | 2407 | 2001-03-01 | 1.0 | |
| [YourFault](http://aminet.net/util/boot/YourFault.lha) | PASS (2020-08-19) | PASS (2026-12-06) | 2359 | 1995-06-17 | 1.4 | |
| [yaJFIFdt](http://aminet.net/util/dtype/yaJFIFdt.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 2805 | 1999-05-30 | Unknown | |
| [yahzee](http://aminet.net/game/think/yahzee.lha) | FAIL (2026-12-08) | PASS (2026-12-06) | 2364 | 1998-07-25 | 2.4 | Execution: yahzee/install, InstallerLG d4ad6bc. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in A Work:catalogs/dansk/yahzee.catalog (1154 bytes ----rwed); only in A Work:catalogs/nederlands/yahzee.catalog (1176 bytes ----rwed); only in A Work:catalogs/suomi/yahzee.catalog (1234 bytes ----rwed). |
| [yahzee_mos](http://aminet.net/game/think/yahzee_mos.lha) | PASS (2020-07-04) | PASS (2026-12-06) | 2535 | 2016-08-18 | 2.4 | |
| [yamexpansion](http://aminet.net/comm/yam/yamexpansion.lha) | PASS (2026-12-08) | PASS (2026-12-06) | 7037 | 1999-12-14 | Unknown | Execution: YamExpansion/InstallEng, InstallerLG d4ad6bc. Both end alike and leave the same results. Commodore's log ends with "MAKEDIR: Couldn't create directory "yam:rexx/" in line 101.". |
| [yp](http://aminet.net/gfx/show/yp.lha) | PASS (2020-10-04) | PASS (2026-12-06) | 2993 | 1998-08-27 | Unknown | |
| [yuadmin](http://aminet.net/comm/mail/yuadmin.lha) | Unknown | PASS (2026-12-06) | 2211 | 1996-09-11 | v1.0 | |
