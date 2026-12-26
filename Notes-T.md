Notes for the [T](T) table.

### <a name="comm-misc-t-net-update"></a>T-Net · Update

T-Net/Install, InstallerLG e9b6b94. Both end alike with nothing installed.

### <a name="comm-misc-t-net-pretend"></a>T-Net · Pretend

T-Net/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-libs-t1engine2-0pl-novice"></a>T1Engine2.0PL · Novice

t1engine2.0pl/Install, InstallerLG 7c4dce4. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "T1Manager.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/T1Manager.catalog (11198 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-libs-t1engine2-0pl-average"></a>T1Engine2.0PL · Average

t1engine2.0pl/Install, InstallerLG d20775f. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "T1Manager.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/T1Manager.catalog (11198 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-libs-t1engine2-0pl-expert"></a>T1Engine2.0PL · Expert

t1engine2.0pl/Install, InstallerLG ce697ad. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "T1Manager.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/T1Manager.catalog (11198 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-libs-t1engine2-0pl-explorative"></a>T1Engine2.0PL · Explorative

t1engine2.0pl/Install, InstallerLG 94b9733. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "T1Manager.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/T1Manager.catalog (11198 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-libs-t1engine2-0pl-update"></a>T1Engine2.0PL · Update

t1engine2.0pl/Install, InstallerLG e9b6b94. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "T1Manager.catalog" in line 19.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/T1Manager.catalog (11198 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-libs-t1engine2-0pl-pretend"></a>T1Engine2.0PL · Pretend

t1engine2.0pl/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-bbs-ta1_26-explorative"></a>TA1_26 · Explorative

TA1.26/TA-Install, InstallerLG 1dc037b. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in A System:Fonts/.info and System:Libs/.info (2811 bytes each; a .info is never a valid icon); changed Work:Explore Dir/Mail/Private/LastRead.BBS (content 2 -> 0 bytes): the script writes (append "\0\0") to it, two NUL bytes on 44.10 and nothing on InstallerLG, whose strings end at their first NUL. PASS: a known difference, by the user's decision (#355, 2026-12-26): (textfile) is for text, and TA1_26 is the only one of 5194 scripts that writes a NUL to a file. Commodore's run is 20261226-045431-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="comm-bbs-tafiletagger-novice"></a>TAFileTagger · Novice

Install_TAFileTagger, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TAFileTagger" in line 101.".

### <a name="comm-bbs-tafiletagger-average"></a>TAFileTagger · Average

Install_TAFileTagger, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TAFileTagger" in line 101.".

### <a name="comm-bbs-tafiletagger-expert"></a>TAFileTagger · Expert

Install_TAFileTagger, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TAFileTagger" in line 101.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-bbs-tafiletagger-explorative"></a>TAFileTagger · Explorative

Install_TAFileTagger, InstallerLG 94b9733. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TAFileTagger" in line 101.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/bin (dir ----rwed); only in B Work:Explore New/Sub/bin/FileCfg2Txt (8456 bytes ----rwed); only in B Work:Explore New/Sub/bin/TAAreaExclude (28300 bytes ----rwed); only in B Work:Explore New/Sub/bin/TAFileTagger (194676 bytes ----rwed); only in B Work:Explore New/Sub/bin/TaggerCfgWrite.info (382 bytes ----rwed); only in B Work:Explore New/Sub/bin/UpdateExcl (11080 bytes ----rwed); only in B Work:Explore New/Sub/Bulletins (dir ----rwed); only in B Work:Explore New/Sub/Bulletins/Tagger.hlp (5181 bytes ----rwed); and 32 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-bbs-tafiletagger-update"></a>TAFileTagger · Update

Install_TAFileTagger, InstallerLG e9b6b94. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TAFileTagger" in line 101.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-bbs-tafiletagger-pretend"></a>TAFileTagger · Pretend

Install_TAFileTagger, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for volume "BBS" in Commodore's run.

### <a name="mus-misc-tb-303-pretend"></a>TB-303 · Pretend

303emu2/Install_303emu2, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="biz-dbase-tb4-0-expert"></a>TB4.0 · Expert

TB4.0/Install-TB, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="biz-dbase-tb4-0-update"></a>TB4.0 · Update

TB4.0/Install-TB, InstallerLG a4205c5. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="biz-dbase-tb4-0-pretend"></a>TB4.0 · Pretend

TB4.0/Install-TB, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="whdload-de-demos-tbl_captureddreams-novice"></a>TBL_CapturedDreams · Novice

CapturedDreamsHD/Install-CapturedDreams, InstallerLG e25a985. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-demos-tbl_captureddreams-average"></a>TBL_CapturedDreams · Average

CapturedDreamsHD/Install-CapturedDreams, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-demos-tbl_captureddreams-expert"></a>TBL_CapturedDreams · Expert

CapturedDreamsHD/Install-CapturedDreams, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-demos-tbl_captureddreams-explorative"></a>TBL_CapturedDreams · Explorative

CapturedDreamsHD/Install-CapturedDreams, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-demos-tbl_captureddreams-update"></a>TBL_CapturedDreams · Update

CapturedDreamsHD/Install-CapturedDreams, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-demos-tbl_captureddreams-pretend"></a>TBL_CapturedDreams · Pretend

CapturedDreamsHD/Install-CapturedDreams, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="dev-asm-tbsource-novice"></a>TBSource · Novice

VoiceShell/Final/Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "VoiceShell.guide" in line 70.".

### <a name="comm-cnet-tboards20-novice"></a>TBoards20 · Novice

Boards/Install, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Boards.doc" in line 59.".

### <a name="comm-cnet-tboards20-expert"></a>TBoards20 · Expert

Boards/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Boards.doc" in line 59.". The rig cancelled the request for volume "PFiles" in both runs.

### <a name="comm-cnet-tboards20-update"></a>TBoards20 · Update

Boards/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Boards.doc" in line 59.". The rig cancelled the request for volume "PFiles" in both runs.

### <a name="comm-cnet-tboards20-pretend"></a>TBoards20 · Pretend

Boards/Install, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for volume "PFiles" in Commodore's run.

### <a name="comm-cnet-tboards20f-novice"></a>TBoards20f · Novice

Boards/Install, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Boards.doc" in line 59.".

### <a name="comm-cnet-tboards20f-expert"></a>TBoards20f · Expert

Boards/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Boards.doc" in line 59.". The rig cancelled the request for volume "PFiles" in both runs.

### <a name="comm-cnet-tboards20f-explorative"></a>TBoards20f · Explorative

Boards/Install, InstallerLG 94b9733. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "Boards.doc" in line 59.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Libs/identify.library (19320 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/Boards (dir ----rwed); only in B Work:Explore New/Sub/Boards/Boards.doc (4991 bytes ----rwed); only in B Work:Explore New/Sub/Boards/Boards.doc.info (1852 bytes ----rwed); only in B Work:Explore New/Sub/Boards/boards.exe (58896 bytes ----rwed); only in B Work:Explore New/Sub/Boards/TBoards.guide (6150 bytes ----rwed); only in B Work:Explore New/Sub/Boards/TBoards.guide.info (1857 bytes ----rwed); only in B Work:Explore New/Sub/Boards/TBoards.rexx (2700 bytes ----rwed); and 3 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-cnet-tboards20f-update"></a>TBoards20f · Update

Boards/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Boards.doc" in line 59.". The rig cancelled the request for volume "PFiles" in both runs.

### <a name="comm-cnet-tboards20f-pretend"></a>TBoards20f · Pretend

Boards/Install, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for volume "PFiles" in Commodore's run.

### <a name="comm-tcp-tcphelp120nolb-novice"></a>TCPHelp120NoLb · Novice

amitcphelperv1.20/Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the script's message "I cannot find the HOME: assign...", shown again after each Proceed (the test machine has no AmiTCP). Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-153058-pkg-commodore and 20261210-153241-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="comm-tcp-tcphelp120nolb-average"></a>TCPHelp120NoLb · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait on the script's page saying it cannot find the HOME: assign (AmiTCP not started); nothing changed on disk.

### <a name="comm-tcp-tcphelp120nolb-expert"></a>TCPHelp120NoLb · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop on the message that the HOME: assign of a running AmiTCP is missing, which the test machine doesn't have; no change on disk. Commodore's run is 20261226-090739-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="comm-tcp-tcphelp120nolb-explorative"></a>TCPHelp120NoLb · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the script's message that the HOME: assign of AmiTCP is missing, again after each Proceed, with the same files on disk.

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait on the script's page saying it cannot find the HOME: assign (AmiTCP not started); nothing changed on disk.

### <a name="comm-tcp-tcphelp120nolb-pretend"></a>TCPHelp120NoLb · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round through the script's questions (38 and 39 clicks in 200 s), with the same files on disk.

### <a name="comm-tcp-tcphelp120-novice"></a>TCPHelp120 · Novice

amitcphelperv1.20/Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the script's message "I cannot find the HOME: assign...", shown again after each Proceed (the test machine has no AmiTCP). Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-053150-pkg-commodore and 20261210-053333-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="comm-tcp-tcphelp120-expert"></a>TCPHelp120 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop on the message that the HOME: assign of a running AmiTCP is missing, which the test machine doesn't have; no change on disk. Commodore's run is 20261226-091441-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="comm-tcp-tcphelp120-explorative"></a>TCPHelp120 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the script's message that the HOME: assign of AmiTCP is missing, again after each Proceed, with the same files on disk.

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait on the script's page saying it cannot find the HOME: assign (AmiTCP not started); nothing changed on disk.

### <a name="comm-tcp-tcphelp120-pretend"></a>TCPHelp120 · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round through the script's questions (37 and 37 clicks in 200 s), with the same files on disk.

### <a name="comm-tcp-tcpip-master15-novice"></a>TCPIP-Master15 · Novice

TCP-IP-Master/Install_Master, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:TCP-IP-Master" in line 30.".

### <a name="comm-tcp-tcpip-master15-average"></a>TCPIP-Master15 · Average

TCP-IP-Master/Install_Master, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:TCP-IP-Master" in line 30.".

### <a name="comm-tcp-tcpip-master15-expert"></a>TCPIP-Master15 · Expert

TCP-IP-Master/Install_Master, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:TCP-IP-Master" in line 30.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-tcp-tcpip-master15-update"></a>TCPIP-Master15 · Update

TCP-IP-Master/Install_Master, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:TCP-IP-Master" in line 30.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-tcp-tcpip-master15-pretend"></a>TCPIP-Master15 · Pretend

TCP-IP-Master/Install_Master, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="misc-math-tcalcstats2c-average"></a>TCalcStats2c · Average

TCalcStats2c/Install_Tcalcstats2c, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="misc-math-tcalcstats2c-expert"></a>TCalcStats2c · Expert

TCalcStats2c/Install_Tcalcstats2c, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="misc-math-tcalcstats2c-update"></a>TCalcStats2c · Update

TCalcStats2c/Install_Tcalcstats2c, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="misc-math-tcalcstats2c-pretend"></a>TCalcStats2c · Pretend

TCalcStats2c/Install_Tcalcstats2c, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="dev-misc-tds_212-update"></a>TDS_212 · Update

TDS/Install-TDS, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="dev-misc-tds_212-pretend"></a>TDS_212 · Pretend

TDS/Install-TDS, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-tgm-average"></a>TGM · Average

tgm-demo/Install-TGM_DEMO, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-tgm-expert"></a>TGM · Expert

tgm-demo/Install-TGM_DEMO, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-tgm-update"></a>TGM · Update

tgm-demo/Install-TGM_DEMO, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-tgm-pretend"></a>TGM · Pretend

tgm-demo/Install-TGM_DEMO, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="biz-misc-tgest2free-update"></a>TGest2free · Update

TGest2free/Installa TGest2free, InstallerLG e9b6b94. Both end alike with nothing installed.

### <a name="biz-misc-tgest2free-pretend"></a>TGest2free · Pretend

TGest2free/Installa TGest2free, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-tcp-tguestbook-novice"></a>TGuestbook · Novice

TGuestbook/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "guestbook" in line 70.".

### <a name="comm-tcp-tguestbook-average"></a>TGuestbook · Average

TGuestbook/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "guestbook" in line 70.".

### <a name="comm-tcp-tguestbook-expert"></a>TGuestbook · Expert

TGuestbook/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "guestbook" in line 70.". The rig cancelled the request for volume "Apache" in both runs.

### <a name="comm-tcp-tguestbook-explorative"></a>TGuestbook · Explorative

TGuestbook/Install, InstallerLG 94b9733. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "guestbook" in line 70.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Explore Dir/background.gif (9216 bytes ----rwed); only in B Work:Explore Dir/guestbook.html (1034 bytes ----rwed); only in B Work:Explore Dir/ruler.gif (748 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/guestbook (5389 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-tguestbook-update"></a>TGuestbook · Update

TGuestbook/Install, InstallerLG e9b6b94. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "guestbook" in line 70.". The rig cancelled the request for volume "Apache" in both runs.

### <a name="comm-tcp-tguestbook-pretend"></a>TGuestbook · Pretend

TGuestbook/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-the2-update"></a>THE2 · Update

T.H.E%2e/Install, InstallerLG e9b6b94. Both end alike with nothing installed.

### <a name="util-wb-the2-pretend"></a>THE2 · Pretend

T.H.E%2e/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-the-novice"></a>THE · Novice

T.H.E%2e/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-wb-the-explorative"></a>THE · Explorative

T.H.E%2e/Install, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-the-update"></a>THE · Update

T.H.E%2e/Install, InstallerLG e9b6b94. Both end alike with nothing installed.

### <a name="util-wb-the-pretend"></a>THE · Pretend

T.H.E%2e/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-dtype-tiffdt-average"></a>TIFFDT · Average

TIFF43.2/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dtype-tiffdt-expert"></a>TIFFDT · Expert

TIFF43.2/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dtype-tiffdt-explorative"></a>TIFFDT · Explorative

TIFF43.2/Install, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info; Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="gfx-show-tiffview116-average"></a>TIFFView116 · Average

TIFF40.1/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/english/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/english/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="gfx-show-tiffview116-expert"></a>TIFFView116 · Expert

TIFF40.1/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/english/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/english/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-fido-tlprefs12-novice"></a>TLPrefs12 · Novice

TrapListPrefs/Install_TrapListPrefs, InstallerLG 75ed5d2. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-fido-tlprefs12-expert"></a>TLPrefs12 · Expert

TrapListPrefs/Install_TrapListPrefs, InstallerLG ce697ad. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-fido-tlprefs12-explorative"></a>TLPrefs12 · Explorative

TrapListPrefs/Install_TrapListPrefs, InstallerLG 94b9733. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-fido-tlprefs12-update"></a>TLPrefs12 · Update

TrapListPrefs/Install_TrapListPrefs, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-fido-tlprefs12-pretend"></a>TLPrefs12 · Pretend

TrapListPrefs/Install_TrapListPrefs, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-fido-tlprefs12a_pch-update"></a>TLPrefs12a_pch · Update

TrapListPrefs_pch/Install_DutchCat, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-fido-tlprefs12a_pch-pretend"></a>TLPrefs12a_pch · Pretend

TrapListPrefs_pch/Install_DutchCat, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tnet-avon-average"></a>TNet-Avon · Average

TNet-Avon/Install-Lib/Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="comm-misc-tnet-avon-update"></a>TNet-Avon · Update

TNet-Avon/Install-Lib/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tnet-avon-pretend"></a>TNet-Avon · Pretend

TNet-Avon/Install-Lib/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="text-tex-tpp500-novice"></a>TPP500 · Novice

TPP/Install/Install_TPP, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't create directory "TeX:macros/latex" in line 453.".

### <a name="text-tex-tpp500-average"></a>TPP500 · Average

TPP/Install/Install_TPP, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't create directory "TeX:macros/latex" in line 453.".

### <a name="text-tex-tpp500-expert"></a>TPP500 · Expert

TPP/Install/Install_TPP, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't create directory "TeX:macros/latex" in line 453.". The rig cancelled the request for volume "TeX" in both runs.

### <a name="text-tex-tpp500-update"></a>TPP500 · Update

TPP/Install/Install_TPP, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "TeX:macros/latex" in line 453.". The rig cancelled the request for volume "TeX" in both runs.

### <a name="text-tex-tpp500-pretend"></a>TPP500 · Pretend

TPP/Install/Install_TPP, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-bbs-trsi-dc110p-novice"></a>TRSI-DC110p · Novice

DComment1.10p/DComment.Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-dc110p-average"></a>TRSI-DC110p · Average

DComment1.10p/DComment.Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-trsi-dc110p-expert"></a>TRSI-DC110p · Expert

DComment1.10p/DComment.Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-dc110p-explorative"></a>TRSI-DC110p · Explorative

DComment1.10p/DComment.Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-dc110p-update"></a>TRSI-DC110p · Update

DComment1.10p/DComment.Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-dc110p-pretend"></a>TRSI-DC110p · Pretend

DComment1.10p/DComment.Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-mdl-novice"></a>TRSI-MDL · Novice

mEGA-DLC/INSTALL, InstallerLG d4ad6bc. Commodore's Installer ran the script with line 19: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-trsi-mdl-average"></a>TRSI-MDL · Average

mEGA-DLC/INSTALL, InstallerLG d20775f. Commodore's Installer ran the script with line 19: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-trsi-mdl-expert"></a>TRSI-MDL · Expert

mEGA-DLC/INSTALL, InstallerLG ce697ad. Commodore's Installer ran the script with line 19: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-mdl-explorative"></a>TRSI-MDL · Explorative

mEGA-DLC/INSTALL, InstallerLG 94b9733. Commodore's Installer ran the script with line 19: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-mdl-update"></a>TRSI-MDL · Update

mEGA-DLC/INSTALL, InstallerLG a4205c5. Commodore's Installer ran the script with line 19: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-mdl-pretend"></a>TRSI-MDL · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="util-rexx-trx-tools-expert"></a>TRX-Tools · Expert

TritonRexx-Tools/Install, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/FlushTRX (2124 bytes ----rwed); only in B System:C/HandleCX (864 bytes ----rwed); only in B System:S/Break.rexx (3856 bytes ----rwed); only in B System:S/ChangeSTARTPRI.rexx (11083 bytes ----rwed); only in B System:S/Exchange.rexx (17192 bytes ----rwed); only in B System:S/PGP2GUI.rexx (24860 bytes ----rwed). Cause: line 111 is a (copyfiles) with (confirm) and an empty (prompt) but no (help); at Expert Commodore's Installer 44.10 stops there with "COPYFILES: No help text specified". InstallerLG asks, installs the ARexx scripts and goes on to copy HandleCX and FlushTRX to C:. Counted as PASS (the user's decision on issue #170, 2026-12-20, as #128).

### <a name="util-rexx-trx-tools-explorative"></a>TRX-Tools · Explorative

TritonRexx-Tools/Install, InstallerLG 94b9733. The differences are the ones of the Expert cell, the same files the same way, and that cell is PASS by the user's decision (see its note): only in B System:C/FlushTRX (2124 bytes ----rwed); only in B System:C/HandleCX (864 bytes ----rwed); only in B Work:Explore Dir/Break.rexx (3856 bytes ----rwed); only in B Work:Explore Dir/ChangeSTARTPRI.rexx (11083 bytes ----rwed); only in B Work:Explore Dir/Exchange.rexx (17192 bytes ----rwed); only in B Work:Explore Dir/PGP2GUI.rexx (24860 bytes ----rwed). The Explorative seed's drawer Work:Explore Dir (Rig:explore.txt) stands for System:S there (issue #134). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-rexx-trx-tools-update"></a>TRX-Tools · Update

TritonRexx-Tools/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-rexx-trx-tools-pretend"></a>TRX-Tools · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="disk-misc-tsguiitacat-update"></a>TSGuiItaCat · Update

TSGuiItaCat/Install_TSGuiItaCat, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="disk-misc-tsguiitacat-pretend"></a>TSGuiItaCat · Pretend

TSGuiItaCat/Install_TSGuiItaCat, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="gfx-edit-tsmorph32-explorative"></a>TSMorph32 · Explorative

Install, InstallerLG 94b9733. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed Work:TSMorph/View_HTML (content 56 -> 62 bytes). Cause: issue #118. With the .html files chosen (line 300), the script asks where Mosaic is with (askfile) and the default "work:Mosaic", then writes the answer into View_HTML (line 336). No such file exists: Commodore's Installer 44.10 returns "work:", InstallerLG the default as given, so the file is 6 bytes longer. PASS under the rule of issue #118: 44.10's (askfile) splitting a default (the user, 2026-12-19: "PASS. This 44.10 quirk is so quirky i'd consider it a bug.").

### <a name="gfx-edit-tsmorph32-update"></a>TSMorph32 · Update

Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="gfx-edit-tsmorph32-pretend"></a>TSMorph32 · Pretend

Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="gfx-edit-tsmorph32s-update"></a>TSMorph32s · Update

Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TSMorph" in line 155.".

### <a name="gfx-edit-tsmorph32s-pretend"></a>TSMorph32s · Pretend

Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="disk-optim-tso-ii-v2-2-update"></a>TSO-II-V2.2 · Update

TSO/Install-TSO, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="disk-optim-tso-ii-v2-2-pretend"></a>TSO-II-V2.2 · Pretend

TSO/Install-TSO, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-libs-ttengineitacat-update"></a>TTEngineItaCat · Update

TTEngineItaCat/Install_TTEngineItaCat, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-libs-ttengineitacat-pretend"></a>TTEngineItaCat · Pretend

TTEngineItaCat/Install_TTEngineItaCat, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-ttimedeluxe-update"></a>TTimeDeluxe · Update

TTimeDeluxe319-Install/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-ttimedeluxe-pretend"></a>TTimeDeluxe · Pretend

TTimeDeluxe319-Install/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="turboprint-professional-v4-0-novice"></a>TURBOPrint Professional v4.0 · Novice

InstallerLG 3705439 and before. As in all seven TURBOPrint Professional rows: the run comes to the question for a printer file, which the rig can't answer (in the runs of v4.10 and v7.0 both installers made the same changes up to there). The script then takes the printer name's length minus 4 in a (substr): with no printer file picked the name is empty and the length -4, and Commodore's Installer 44.10 resets the Amiga on that line (shown with marker files on v4.0, 2026-12-16). InstallerLG asks for the printer file again until the rig's timeout. Counted as PASS: a bug in Commodore's Installer (the user, 2026-12-16, issue #82).

### <a name="turboprint-professional-v4-10-novice"></a>TURBOPrint Professional v4.10 · Novice

InstallerLG 3705439 and before. As in all seven TURBOPrint Professional rows: the run comes to the question for a printer file, which the rig can't answer (in the runs of v4.10 and v7.0 both installers made the same changes up to there). The script then takes the printer name's length minus 4 in a (substr): with no printer file picked the name is empty and the length -4, and Commodore's Installer 44.10 resets the Amiga on that line (shown with marker files on v4.0, 2026-12-16). InstallerLG asks for the printer file again until the rig's timeout. Counted as PASS: a bug in Commodore's Installer (the user, 2026-12-16, issue #82).

### <a name="turboprint-professional-v4-10-average"></a>TURBOPrint Professional v4.10 · Average

InstallerLG 5f6137c. Commodore's Installer 44.10 resets the Amiga at line 569: after the question for a printer file (line 559), which the rig cannot answer, the script takes the empty name's length minus 4 in a (substr), the crash of issue #82. InstallerLG goes on from that line along the script's path to the end; the 73 changes Commodore's had made by then are all among InstallerLG's 143. PASS under the rule for Commodore's Installer resetting where InstallerLG goes on (the user, 2026-12-16, issue #82), as at Novice.

### <a name="turboprint-professional-v5-0-novice"></a>TURBOPrint Professional v5.0 · Novice

InstallerLG 3705439 and before. As in all seven TURBOPrint Professional rows: the run comes to the question for a printer file, which the rig can't answer (in the runs of v4.10 and v7.0 both installers made the same changes up to there). The script then takes the printer name's length minus 4 in a (substr): with no printer file picked the name is empty and the length -4, and Commodore's Installer 44.10 resets the Amiga on that line (shown with marker files on v4.0, 2026-12-16). InstallerLG asks for the printer file again until the rig's timeout. Counted as PASS: a bug in Commodore's Installer (the user, 2026-12-16, issue #82).

### <a name="turboprint-professional-v5-1-novice"></a>TURBOPrint Professional v5.1 · Novice

InstallerLG 3705439 and before. As in all seven TURBOPrint Professional rows: the run comes to the question for a printer file, which the rig can't answer (in the runs of v4.10 and v7.0 both installers made the same changes up to there). The script then takes the printer name's length minus 4 in a (substr): with no printer file picked the name is empty and the length -4, and Commodore's Installer 44.10 resets the Amiga on that line (shown with marker files on v4.0, 2026-12-16). InstallerLG asks for the printer file again until the rig's timeout. Counted as PASS: a bug in Commodore's Installer (the user, 2026-12-16, issue #82).

### <a name="turboprint-professional-v6-0-novice"></a>TURBOPrint Professional v6.0 · Novice

InstallerLG 3705439 and before. As in all seven TURBOPrint Professional rows: the run comes to the question for a printer file, which the rig can't answer (in the runs of v4.10 and v7.0 both installers made the same changes up to there). The script then takes the printer name's length minus 4 in a (substr): with no printer file picked the name is empty and the length -4, and Commodore's Installer 44.10 resets the Amiga on that line (shown with marker files on v4.0, 2026-12-16). InstallerLG asks for the printer file again until the rig's timeout. Counted as PASS: a bug in Commodore's Installer (the user, 2026-12-16, issue #82).

### <a name="turboprint-professional-v7-0-novice"></a>TURBOPrint Professional v7.0 · Novice

InstallerLG 3705439 and before. As in all seven TURBOPrint Professional rows: the run comes to the question for a printer file, which the rig can't answer (in the runs of v4.10 and v7.0 both installers made the same changes up to there). The script then takes the printer name's length minus 4 in a (substr): with no printer file picked the name is empty and the length -4, and Commodore's Installer 44.10 resets the Amiga on that line (shown with marker files on v4.0, 2026-12-16). InstallerLG asks for the printer file again until the rig's timeout. Counted as PASS: a bug in Commodore's Installer (the user, 2026-12-16, issue #82).

### <a name="turboprint-professional-v7-0-average"></a>TURBOPrint Professional v7.0 · Average

InstallerLG d130bf7. Commodore's Installer 44.10 resets the Amiga at line 596: after the question for a printer file (line 586), which the rig cannot answer, the script takes the empty name's length minus 4 in a (substr), the crash of issue #82. InstallerLG goes on from that line along the script's path to the end. Only Commodore's leaves the icon drawer Work:TurboPrint/mwbicons from the unpacked archive, which the script deletes at lines 782-792, past the reset. PASS under the rule for Commodore's Installer resetting where InstallerLG goes on (the user, 2026-12-16, issue #82), as at Novice.

### <a name="turboprint-professional-v7-05-novice"></a>TURBOPrint Professional v7.05 · Novice

InstallerLG 3705439 and before. As in all seven TURBOPrint Professional rows: the run comes to the question for a printer file, which the rig can't answer (in the runs of v4.10 and v7.0 both installers made the same changes up to there). The script then takes the printer name's length minus 4 in a (substr): with no printer file picked the name is empty and the length -4, and Commodore's Installer 44.10 resets the Amiga on that line (shown with marker files on v4.0, 2026-12-16). InstallerLG asks for the printer file again until the rig's timeout. Counted as PASS: a bug in Commodore's Installer (the user, 2026-12-16, issue #82).

### <a name="turboprint-professional-v7-05-average"></a>TURBOPrint Professional v7.05 · Average

InstallerLG d130bf7. Commodore's Installer 44.10 resets the Amiga at line 564: after the question for a printer file (line 554), which the rig cannot answer, the script takes the empty name's length minus 4 in a (substr), the crash of issue #82. InstallerLG goes on from that line along the script's path to the end. Only Commodore's leaves the icon drawer Work:TurboPrint/mwbicons from the unpacked archive, which the script deletes at lines 750-760, past the reset. PASS under the rule for Commodore's Installer resetting where InstallerLG goes on (the user, 2026-12-16, issue #82), as at Novice.

### <a name="gfx-misc-tv-logo-novice"></a>TV-Logo · Novice

TV-Logo/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "DF0:" in line 148.". The rig cancelled the request for a volume in both runs.

### <a name="gfx-misc-tv-logo-expert"></a>TV-Logo · Expert

TV-Logo/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "DF0:" in line 148.". The rig cancelled the request for a volume in both runs.

### <a name="gfx-misc-tv-logo-explorative"></a>TV-Logo · Explorative

TV-Logo/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "DF0:" in line 148.". The rig cancelled the request for a volume in both runs.

### <a name="gfx-misc-tv-logo-update"></a>TV-Logo · Update

TV-Logo/Install, InstallerLG e9b6b94. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "DF0:" in line 148.". The rig cancelled the request for a volume in both runs.

### <a name="gfx-misc-tv-logo-pretend"></a>TV-Logo · Pretend

TV-Logo/Install, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="comm-tcp-tview1-3-10pl-novice"></a>TView1.3.10PL · Novice

tview1.3.10pl/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "TView.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TView.catalog (2406 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-tview1-3-10pl-average"></a>TView1.3.10PL · Average

tview1.3.10pl/Install, InstallerLG d20775f. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TView.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TView.catalog (2406 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-tview1-3-10pl-expert"></a>TView1.3.10PL · Expert

tview1.3.10pl/Install, InstallerLG ce697ad. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TView.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TView.catalog (2406 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-tview1-3-10pl-explorative"></a>TView1.3.10PL · Explorative

tview1.3.10pl/Install, InstallerLG 94b9733. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TView.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TView.catalog (2406 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-tview1-3-10pl-update"></a>TView1.3.10PL · Update

tview1.3.10pl/Install, InstallerLG e9b6b94. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TView.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TView.catalog (2406 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-tview1-3-10pl-pretend"></a>TView1.3.10PL · Pretend

tview1.3.10pl/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="dev-c-tabulator-explorative"></a>Tabulator · Explorative

Tabulator/Install, InstallerLG 94b9733. The script copies into System:Locale/Catalogs/magyar, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "tabulator.catalog" in line 387.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Libs/gtlayout.library (105964 bytes ----rwed); only in B System:Libs/screennotify.library (2608 bytes ----rwed); only in B System:Locale/Catalogs/magyar (dir ----rwed); only in B System:Locale/Catalogs/magyar/tabulator.catalog (3994 bytes ----rwed); only in B Work:Tabulator_Blank.cd (11124 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="dev-c-tabulator-update"></a>Tabulator · Update

Tabulator/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="dev-c-tabulator-pretend"></a>Tabulator · Pretend

Tabulator/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-www-tachyon-update"></a>Tachyon · Update

Tachyon/Instalar, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-www-tachyon-pretend"></a>Tachyon · Pretend

Tachyon/Instalar, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-bbs-tag11-novice"></a>Tag11 · Novice

the guide's askdir default is AmigaGuide:, which the rig does not have; the "Please insert volume AmigaGuide" requester is answered with Cancel. Both install C:Tag and stop with an error on the guide's copyfiles in line 42 (Commodore's Installer 43.3: "Couldn't copy file Tag.guide"; InstallerLG: "Could not create directory 'AmigaGuide:'"); same results.

### <a name="comm-bbs-tag11-average"></a>Tag11 · Average

Tag/Tag-Install, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "Tag.guide" in line 42.".

### <a name="comm-bbs-tag11-expert"></a>Tag11 · Expert

Tag/Tag-Install, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "Tag.guide" in line 42.". The rig cancelled the request for volume "AmigaGuide" in both runs.

### <a name="comm-bbs-tag11-explorative"></a>Tag11 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait for the AmigaGuide window the script opens, after copying the same two files.

### <a name="comm-bbs-tag11-update"></a>Tag11 · Update

Tag/Tag-Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Tag.guide" in line 42.". The rig cancelled the request for volume "AmigaGuide" in both runs.

### <a name="comm-bbs-tag11-pretend"></a>Tag11 · Pretend

Tag/Tag-Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tagomiga-novice"></a>TagoMiga · Novice

Tag-o-Miga/Install, InstallerLG 65fa058. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "MAIL:Tag-o-Miga" in line 36.".

### <a name="comm-misc-tagomiga-expert"></a>TagoMiga · Expert

Tag-o-Miga/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "MAIL:Tag-o-Miga" in line 36.". The rig cancelled the request for volume "MAIL" in both runs.

### <a name="comm-misc-tagomiga-update"></a>TagoMiga · Update

Tag-o-Miga/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "MAIL:Tag-o-Miga" in line 36.". The rig cancelled the request for volume "MAIL" in both runs.

### <a name="comm-misc-tagomiga-pretend"></a>TagoMiga · Pretend

Tag-o-Miga/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Tag-o-Miga.guide" in line 124.".

### <a name="take-2-v-1-7b-average"></a>Take-2 V.1.7b · Average

Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="take-2-v-1-7b-expert"></a>Take-2 V.1.7b · Expert

Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="take-2-v-1-7b-explorative"></a>Take-2 V.1.7b · Explorative

Install, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="take-2-v-1-7b-update"></a>Take-2 V.1.7b · Update

Install, InstallerLG a4205c5. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Libs/translator.library (10592 bytes ----rwed). Cause: the script's (copylib) of libs/translator.library, which has no "$VER:" (its version, 33.2, is only in an ID string); Commodore's Installer 44.10 skips it without a log line or a question, in its base install and again here, though none is installed; InstallerLG copies it. PASS under the rule of issue #83 (the user, 2026-12-16: "PASS with a note.") and the user's decision on issue #171 ("Copy versionless when destination is missing").

### <a name="take-2-v-1-7b-pretend"></a>Take-2 V.1.7b · Pretend

Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="mus-misc-talkboard-adf-novice"></a>TalkBoard.adf · Novice

Install-TalkBoard, InstallerLG 43e727d. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-misc-talkboard-adf-average"></a>TalkBoard.adf · Average

Install-TalkBoard, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-misc-talkboard-adf-expert"></a>TalkBoard.adf · Expert

Install-TalkBoard, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-misc-talkboard-adf-explorative"></a>TalkBoard.adf · Explorative

Install-TalkBoard, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-misc-talkboard-adf-update"></a>TalkBoard.adf · Update

Install-TalkBoard, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="mus-misc-talkboard-adf-pretend"></a>TalkBoard.adf · Pretend

Install-TalkBoard, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-tcp-tango-novice"></a>Tango · Novice

tango/Install_Tango, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Samba:Tango" in line 8.".

### <a name="comm-tcp-tango-average"></a>Tango · Average

tango/Install_Tango, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Samba:Tango" in line 8.".

### <a name="comm-tcp-tango-expert"></a>Tango · Expert

tango/Install_Tango, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Samba:Tango" in line 8.". The rig cancelled the request for volume "samba" and volume "Samba" in Commodore's run; for volume "Samba" in InstallerLG's run.

### <a name="comm-tcp-tango-explorative"></a>Tango · Explorative

tango/Install_Tango, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Samba:Tango" in line 8.". The rig cancelled the request for volume "samba" and volume "Samba" in Commodore's run; for volume "Samba" in InstallerLG's run.

### <a name="comm-tcp-tango-update"></a>Tango · Update

tango/Install_Tango, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Samba:Tango" in line 8.". The rig cancelled the request for volume "samba" and volume "Samba" in Commodore's run; for volume "Samba" in InstallerLG's run.

### <a name="comm-tcp-tango-pretend"></a>Tango · Pretend

tango/Install_Tango, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for volume "samba" and volume "Samba" in Commodore's run.

### <a name="driver-input-tankmouse-update"></a>TankMouse · Update

TankMouse/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="driver-input-tankmouse-pretend"></a>TankMouse · Pretend

TankMouse/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tapeworm-fs-v1-0-novice"></a>TapeWorm-FS v1.0 · Novice

Install, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Source string argument expected in line 27.".

### <a name="tapeworm-fs-v1-0-average"></a>TapeWorm-FS v1.0 · Average

Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Source string argument expected in line 27.".

### <a name="tapeworm-fs-v1-0-expert"></a>TapeWorm-FS v1.0 · Expert

Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Source string argument expected in line 27.".

### <a name="tapeworm-fs-v1-0-explorative"></a>TapeWorm-FS v1.0 · Explorative

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Source string argument expected in line 27.".

### <a name="tapeworm-fs-v1-0-update"></a>TapeWorm-FS v1.0 · Update

Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Source string argument expected in line 27.".

### <a name="tapeworm-fs-v1-0-pretend"></a>TapeWorm-FS v1.0 · Pretend

Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Source string argument expected in line 27.".

### <a name="game-think-taskforce-update"></a>TaskForce · Update

TaskForce/Install_TaskForce, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="game-think-taskforce-pretend"></a>TaskForce · Pretend

TaskForce/Install_TaskForce, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-tcp-taskisms-pretend"></a>TaskiSMS · Pretend

TaskiSMS_Install/Install_TaskiSMS, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="biz-dbase-telexpress2xs-novice"></a>TelExpress2xs · Novice

Install_TelExpress, InstallerLG de3896e. Commodore's Installer ran the script with line 29: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="biz-dbase-telexpress2xs-average"></a>TelExpress2xs · Average

Install_TelExpress, InstallerLG ddd9643. Commodore's Installer ran the script with line 29: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="biz-dbase-telexpress2xs-expert"></a>TelExpress2xs · Expert

Install_TelExpress, InstallerLG ce697ad. Commodore's Installer ran the script with line 29: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="biz-dbase-telexpress2xs-explorative"></a>TelExpress2xs · Explorative

Install_TelExpress, InstallerLG 94b9733. Commodore's Installer ran the script with line 29: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="biz-dbase-telexpress2xs-update"></a>TelExpress2xs · Update

Install_TelExpress, InstallerLG a4205c5. Commodore's Installer ran the script with line 29: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="biz-dbase-telexpress2xs-pretend"></a>TelExpress2xs · Pretend

Install_TelExpress, InstallerLG a4205c5. Commodore's Installer ran the script with line 29: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-cdity-telebase2-6-novice"></a>TeleBase2.6 · Novice

TBASE/TeleBASE.install, InstallerLG 65fa058. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Prefs/.info; System:WBStartup/.info; Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Prefs/.info (2811 bytes ----rwed); only in A System:WBStartup/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-cdity-telebase2-6-expert"></a>TeleBase2.6 · Expert

TBASE/TeleBASE.install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Prefs/.info; System:WBStartup/.info; Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Prefs/.info (2811 bytes ----rwed); only in A System:WBStartup/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-cdity-telebase2-6-explorative"></a>TeleBase2.6 · Explorative

TBASE/TeleBASE.install, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-cdity-telebase2-6-update"></a>TeleBase2.6 · Update

TBASE/TeleBASE.install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-cdity-telebase2-6-pretend"></a>TeleBase2.6 · Pretend

TBASE/TeleBASE.install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="telegazeta-v1-39-novice"></a>TeleGazeta v1.39 · Novice

Install, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="telegazeta-v1-39-average"></a>TeleGazeta v1.39 · Average

Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="telegazeta-v1-39-expert"></a>TeleGazeta v1.39 · Expert

Install, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="telegazeta-v1-39-explorative"></a>TeleGazeta v1.39 · Explorative

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="telegazeta-v1-39-update"></a>TeleGazeta v1.39 · Update

Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="telegazeta-v1-39-pretend"></a>TeleGazeta v1.39 · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="telegazeta-v1-57-novice"></a>TeleGazeta v1.57 · Novice

Install, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="telegazeta-v1-57-average"></a>TeleGazeta v1.57 · Average

Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="telegazeta-v1-57-expert"></a>TeleGazeta v1.57 · Expert

Install, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="telegazeta-v1-57-explorative"></a>TeleGazeta v1.57 · Explorative

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="telegazeta-v1-57-update"></a>TeleGazeta v1.57 · Update

Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="telegazeta-v1-57-pretend"></a>TeleGazeta v1.57 · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="telegazeta-v1-59-beta-novice"></a>TeleGazeta v1.59 beta · Novice

InstalacjaHD, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="telegazeta-v1-59-beta-average"></a>TeleGazeta v1.59 beta · Average

InstalacjaHD, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="telegazeta-v1-59-beta-expert"></a>TeleGazeta v1.59 beta · Expert

InstalacjaHD, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="telegazeta-v1-59-beta-explorative"></a>TeleGazeta v1.59 beta · Explorative

InstalacjaHD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="telegazeta-v1-59-beta-update"></a>TeleGazeta v1.59 beta · Update

InstalacjaHD, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="telegazeta-v1-59-beta-pretend"></a>TeleGazeta v1.59 beta · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="telegazeta-v2-04-test-novice"></a>TeleGazeta v2.04 test · Novice

InstalacjaHD, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="telegazeta-v2-04-test-average"></a>TeleGazeta v2.04 test · Average

InstalacjaHD, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="telegazeta-v2-04-test-expert"></a>TeleGazeta v2.04 test · Expert

InstalacjaHD, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="telegazeta-v2-04-test-explorative"></a>TeleGazeta v2.04 test · Explorative

InstalacjaHD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="telegazeta-v2-04-test-update"></a>TeleGazeta v2.04 test · Update

InstalacjaHD, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="telegazeta-v2-04-test-pretend"></a>TeleGazeta v2.04 test · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="termite-novice"></a>Termite · Novice

Install-Termite, InstallerLG d20775f. Both Installers stop at the same point and leave the disk as it was: the script's first step runs the program's registration tool, which waits for its user in both runs (InstallerLG's welcome page stays drawn behind it and does not answer Proceed). PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="termite-average"></a>Termite · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): as at Expert, after the settings page both wait while the script runs the program's registration tool, whose window ends up behind the Installer's, with nothing written.

### <a name="termite-expert"></a>Termite · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): after the settings page both wait while the script runs a program whose window opens behind the Installer's, which the rig can't bring forward, with nothing written.

### <a name="termite-explorative"></a>Termite · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): the script first starts the program, whose window stays open, and both wait behind it (44.10 at its working page, InstallerLG at its first page); no change on disk.

### <a name="termite-pretend"></a>Termite · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round between the script's drawer request and its confirmation page, whose default answer goes back to the drawer request (60 and 57 clicks in 200 s), with nothing written.

### <a name="disk-misc-testhd1-5iso-novice"></a>TestHD1.5ISO · Novice

testhd1.5iso/Install, InstallerLG d4ad6bc. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5iso-average"></a>TestHD1.5ISO · Average

testhd1.5iso/Install, InstallerLG d20775f. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5iso-expert"></a>TestHD1.5ISO · Expert

testhd1.5iso/Install, InstallerLG ce697ad. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5iso-explorative"></a>TestHD1.5ISO · Explorative

testhd1.5iso/Install, InstallerLG 94b9733. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5iso-update"></a>TestHD1.5ISO · Update

testhd1.5iso/Install, InstallerLG a4205c5. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5iso-pretend"></a>TestHD1.5ISO · Pretend

testhd1.5iso/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="disk-misc-testhd1-5pl-novice"></a>TestHD1.5PL · Novice

testhd1.5pl/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5pl-average"></a>TestHD1.5PL · Average

testhd1.5pl/Install, InstallerLG d20775f. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5pl-expert"></a>TestHD1.5PL · Expert

testhd1.5pl/Install, InstallerLG ce697ad. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5pl-explorative"></a>TestHD1.5PL · Explorative

testhd1.5pl/Install, InstallerLG 94b9733. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5pl-update"></a>TestHD1.5PL · Update

testhd1.5pl/Install, InstallerLG a4205c5. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TestHD.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/TestHD.catalog (2176 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="disk-misc-testhd1-5pl-pretend"></a>TestHD1.5PL · Pretend

testhd1.5pl/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-textloaderng-pretend"></a>TextloaderNG · Pretend

TextLoaderNG/Install_TLNG, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "ram:TextLoaderNG/Fonts" in line 450.".

### <a name="text-edit-textloader-novice"></a>Textloader · Novice

Textloader83/Install_TextloaderHD, InstallerLG 65fa058. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-edit-textloader-expert"></a>Textloader · Expert

Textloader83/Install_TextloaderHD, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-edit-textloader-explorative"></a>Textloader · Explorative

Textloader83/Install_TextloaderHD, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-edit-textloader-update"></a>Textloader · Update

Textloader83/Install_TextloaderHD, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "SchabloneInfo" in line 130.".

### <a name="text-edit-textloader-pretend"></a>Textloader · Pretend

Textloader83/Install_TextloaderHD, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "SchabloneInfo" in line 130.".

### <a name="text-edit-textra120-average"></a>Textra120 · Average

Textra120/Textra Installer, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-edit-textra120-expert"></a>Textra120 · Expert

Textra120/Textra Installer, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-edit-textra120-explorative"></a>Textra120 · Explorative

Textra120/Textra Installer, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-edit-textra120-update"></a>Textra120 · Update

Textra120/Textra Installer, InstallerLG a4205c5. Both end alike with nothing installed. Not counted, known differences (the user, 2026-12-08): System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order).

### <a name="text-edit-textra120-pretend"></a>Textra120 · Pretend

Textra120/Textra Installer, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="text-edit-textra16-average"></a>Textra16 · Average

Textra116/Textra Installer, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-edit-textra16-expert"></a>Textra16 · Expert

Textra116/Textra Installer, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="text-edit-textra16-explorative"></a>Textra16 · Explorative

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order).

### <a name="text-edit-textra16-update"></a>Textra16 · Update

Textra116/Textra Installer, InstallerLG a4205c5. Both end alike with nothing installed. Not counted, known differences (the user, 2026-12-08): System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order).

### <a name="text-edit-textra16-pretend"></a>Textra16 · Pretend

Textra116/Textra Installer, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="gfx-3d-texturestudio-update"></a>TextureStudio · Update

Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="gfx-3d-texturestudio-pretend"></a>TextureStudio · Pretend

Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-thebossv2_10b-update"></a>TheBossV2_10b · Update

TheBoss/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-thebossv2_10b-pretend"></a>TheBossV2_10b · Pretend

TheBoss/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-theboss-update"></a>TheBoss · Update

TheBoss/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-theboss-pretend"></a>TheBoss · Pretend

TheBoss/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-thor-thorger2_4-novice"></a>ThorGer2_4 · Novice

THORdeutsch/InstallLocales, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-thor-thorger2_4-average"></a>ThorGer2_4 · Average

THORdeutsch/InstallLocales, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-thor-thorger2_4-expert"></a>ThorGer2_4 · Expert

THORdeutsch/InstallLocales, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-thor-thorger2_4-explorative"></a>ThorGer2_4 · Explorative

THORdeutsch/InstallLocales, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-thor-thorger2_4-update"></a>ThorGer2_4 · Update

THORdeutsch/InstallLocales, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-thor-thorger2_4-pretend"></a>ThorGer2_4 · Pretend

THORdeutsch/InstallLocales, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-fido-thumbmail-explorative"></a>ThumbMail · Explorative

ThumbMail/Install/InstallThumbMail, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-fido-thumbmail-update"></a>ThumbMail · Update

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait at the same system request for the volume ThumbMail:, over the program's preferences window, which the script starts; nothing changed on disk. Commodore's run is 20261226-172825-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="comm-fido-thumbmail-pretend"></a>ThumbMail · Pretend

ThumbMail/Install/InstallThumbMail, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tickle85-explorative"></a>Tickle85 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop over the setup questions, because the Explorative answer to 'Are the choices correct?' is No; at the timeout 44.10 is at the path question and InstallerLG at the confirmation of the same loop.

### <a name="comm-misc-tickle85-update"></a>Tickle85 · Update

Tickle85/Install Tickle85, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tickle85-pretend"></a>Tickle85 · Pretend

Tickle85/Install Tickle85, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tickle92-explorative"></a>Tickle92 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop asking where to install Tickle92, with the seeded drawer System:Explore; no change on disk.

### <a name="comm-misc-tickle92-update"></a>Tickle92 · Update

Tickle92/Install Tickle92, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tickle92-pretend"></a>Tickle92 · Pretend

Tickle92/Install Tickle92, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-timeconnect-novice"></a>TimeConnect · Novice

TC/Install/Install_TC, InstallerLG 65fa058. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:TC" in line 297.".

### <a name="comm-misc-timeconnect-expert"></a>TimeConnect · Expert

TC/Install/Install_TC, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:TC" in line 297.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-misc-timeconnect-explorative"></a>TimeConnect · Explorative

TC/Install/Install_TC, InstallerLG 94b9733. Both end alike and leave the same results. The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-misc-timeconnect-update"></a>TimeConnect · Update

TC/Install/Install_TC, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:TC" in line 297.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-misc-timeconnect-pretend"></a>TimeConnect · Pretend

TC/Install/Install_TC, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="util-time-timee1_1-novice"></a>TimeE1_1 · Novice

TimeEvent_1.1/Install/Installer.script, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="util-time-timee1_1-average"></a>TimeE1_1 · Average

TimeEvent_1.1/Install/Installer.script, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="util-time-timee1_1-expert"></a>TimeE1_1 · Expert

TimeEvent_1.1/Install/Installer.script, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for volume "Workbench" in both runs.

### <a name="util-time-timee1_1-update"></a>TimeE1_1 · Update

TimeEvent_1.1/Install/Installer.script, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for volume "Workbench" in both runs.

### <a name="util-time-timeguardian-novice"></a>TimeGuardian · Novice

The script checks the MUI version with (if (< MuiVersion Muimas) (abort AbbruchAltesMui)), where MuiVersion is (getversion "LIBS:muimaster.library"), 1245219 (19.35), and Muimas is the string "459725" (7.973). Commodore's Installer 43.3 compares a number with a string as strings, so "1245219" < "459725" is true and it aborts the script ("Aborting script.") with nothing installed. InstallerLG compares them as numbers, passes the check, installs TimeGuardian (16 changes: Tools/TimeGuardian, TGCron, the guide, Env-Archive config) and starts it; the run then times out (100 s) behind TimeGuardian's own "unregistered version" requester. FAIL by the user's decision (2026-12-12).

TimeGuardian_1,2a/TGinstall, InstallerLG 5f12afb. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-time-timeguardian-average"></a>TimeGuardian · Average

TimeGuardian_1,2a/TGinstall, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-time-timeguardian-expert"></a>TimeGuardian · Expert

TimeGuardian_1,2a/TGinstall, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-time-timeguardian-explorative"></a>TimeGuardian · Explorative

TimeGuardian_1,2a/TGinstall, InstallerLG 94b9733. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-time-timeguardian-update"></a>TimeGuardian · Update

TimeGuardian_1,2a/TGinstall, InstallerLG a4205c5. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-time-timeguardian-pretend"></a>TimeGuardian · Pretend

TimeGuardian_1,2a/TGinstall, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="dev-misc-tinydev-update"></a>TinyDev · Update

TinyDev/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="dev-misc-tinydev-pretend"></a>TinyDev · Pretend

TinyDev/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-tinymeter_v431-expert"></a>Tinymeter_V431 · Expert

TinyMeter/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Prefs/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Prefs/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-tinymeter_v431-explorative"></a>Tinymeter_V431 · Explorative

TinyMeter/Install, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-tinymeter_v431-update"></a>Tinymeter_V431 · Update

TinyMeter/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-tinymeter_v431-pretend"></a>Tinymeter_V431 · Pretend

TinyMeter/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="game-demo-tot_amiga_v0-57-update"></a>ToT_Amiga_V0.57 · Update

talesoftamar_amiga/ToT-Install, InstallerLG 3c5f91b. Both end alike with nothing installed.

### <a name="game-demo-tot_amiga_v0-57-pretend"></a>ToT_Amiga_V0.57 · Pretend

talesoftamar_amiga/ToT-Install, InstallerLG 3c5f91b. Both end alike with nothing installed.

### <a name="toaster-toolkit-4000-novice"></a>Toaster Toolkit 4000 · Novice

Install-Toolkit, InstallerLG 75ed5d2. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed pkg:ToasterToolkit.info (content 632 -> 628 bytes); only in B assign TTKTPE2: TTK1:ToasterToolkit/ToasterProjectEditor; only in B assign TTKTPE1: TTK1:ToasterToolkit/ToasterProjectEditor. Commodore's log ends with "COPYFILES: Couldn't copy file "Config.info" in line 30.". Cause (from the script and the comparison): the script copies drawers of its own disk to a destination taken from an environment variable, which here is that disk, so at line 30 source and destination are the same file under the same name. Commodore's Installer opens the destination as a new file while the source is open, which fails, and stops. InstallerLG skips a copy whose source and destination are the same path (on purpose) and goes on: it sets the icon's tool types and makes the two assigns, then stops at a later copy of the same drawer under two assign names. Counted as PASS (the user's decision, 2026-12-14: keep the skip).

### <a name="toaster-toolkit-4000-average"></a>Toaster Toolkit 4000 · Average

Install-Toolkit, InstallerLG d20775f. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "Config.info" in line 30." there too, and that cell is PASS by the user's decision (see its note): changed pkg:ToasterToolkit.info (content 632 -> 628 bytes); only in B assign TTKTPE2: TTK1:ToasterToolkit/ToasterProjectEditor; only in B assign TTKTPE1: TTK1:ToasterToolkit/ToasterProjectEditor. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="toaster-toolkit-4000-expert"></a>Toaster Toolkit 4000 · Expert

Install-Toolkit, InstallerLG ce697ad. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "Config.info" in line 30." there too, and that cell is PASS by the user's decision (see its note): changed pkg:ToasterToolkit.info (content 632 -> 628 bytes); only in B assign TTKTPE2: TTK1:ToasterToolkit/ToasterProjectEditor; only in B assign TTKTPE1: TTK1:ToasterToolkit/ToasterProjectEditor. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="toaster-toolkit-4000-explorative"></a>Toaster Toolkit 4000 · Explorative

Install-Toolkit, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Explore/ToasterToolkit/ToasterSequenceEditor/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Explore/ToasterToolkit/ToasterSequenceEditor/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="toaster-toolkit-4000-update"></a>Toaster Toolkit 4000 · Update

Install-Toolkit, InstallerLG a4205c5. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "Config.info" in line 30." there too, and that cell is PASS by the user's decision (see its note): changed pkg:ToasterToolkit.info (content 632 -> 628 bytes); only in B assign TTKTPE2: TTK1:ToasterToolkit/ToasterProjectEditor; only in B assign TTKTPE1: TTK1:ToasterToolkit/ToasterProjectEditor. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="toaster-toolkit-4000-pretend"></a>Toaster Toolkit 4000 · Pretend

Install-Toolkit, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TTKTPE1:" in line 51.". The rig cancelled the request for volume "TTKTPE1" in both runs.

### <a name="util-wb-toolmanagerbin-novice"></a>ToolManagerBin · Novice

ToolManager/Install/Install_ToolManager, InstallerLG 75ed5d2. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-wb-toolmanagerbin-expert"></a>ToolManagerBin · Expert

ToolManager/Install/Install_ToolManager, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-wb-toolmanagerbin-explorative"></a>ToolManagerBin · Explorative

ToolManager/Install/Install_ToolManager, InstallerLG 94b9733. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-wb-toolmanagerbin-update"></a>ToolManagerBin · Update

ToolManager/Install/Install_ToolManager, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-wb-toolmanagerbin-pretend"></a>ToolManagerBin · Pretend

ToolManager/Install/Install_ToolManager, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-ambos-toolpaket_01-novice"></a>ToolPaket_01 · Novice

ToolPaket01/MaReg_V1.1/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "MagicRequest.mdRexx" in line 69.".

### <a name="comm-ambos-toolpaket_01-average"></a>ToolPaket_01 · Average

ToolPaket01/MaReg_V1.1/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "MagicRequest.mdRexx" in line 69.".

### <a name="comm-ambos-toolpaket_01-expert"></a>ToolPaket_01 · Expert

ToolPaket01/MaReg_V1.1/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "MagicRequest.mdRexx" in line 69.". The rig cancelled the request for volume "MD" in both runs.

### <a name="comm-ambos-toolpaket_01-explorative"></a>ToolPaket_01 · Explorative

ToolPaket01/MaReg_V1.1/Install, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-ambos-toolpaket_01-update"></a>ToolPaket_01 · Update

ToolPaket01/MaReg_V1.1/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "MagicRequest.mdRexx" in line 69.". The rig cancelled the request for volume "MD" in both runs.

### <a name="comm-ambos-toolpaket_01-pretend"></a>ToolPaket_01 · Pretend

ToolPaket01/MaReg_V1.1/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff934-tooltype-novice"></a>ToolType-ff934 · Novice

ToolType/Install_ToolType, InstallerLG 43e727d. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff934-tooltype-average"></a>ToolType-ff934 · Average

ToolType/Install_ToolType, InstallerLG d20775f. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff934-tooltype-expert"></a>ToolType-ff934 · Expert

ToolType/Install_ToolType, InstallerLG ce697ad. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff934-tooltype-explorative"></a>ToolType-ff934 · Explorative

ToolType/Install_ToolType, InstallerLG 94b9733. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff934-tooltype-update"></a>ToolType-ff934 · Update

ToolType/Install_ToolType, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff934-tooltype-pretend"></a>ToolType-ff934 · Pretend

ToolType/Install_ToolType, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff994-tooltype-novice"></a>ToolType-ff994 · Novice

ToolType/Install_ToolType, InstallerLG 43e727d. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff994-tooltype-average"></a>ToolType-ff994 · Average

ToolType/Install_ToolType, InstallerLG d20775f. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff994-tooltype-expert"></a>ToolType-ff994 · Expert

ToolType/Install_ToolType, InstallerLG ce697ad. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff994-tooltype-explorative"></a>ToolType-ff994 · Explorative

ToolType/Install_ToolType, InstallerLG 94b9733. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff994-tooltype-update"></a>ToolType-ff994 · Update

ToolType/Install_ToolType, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff994-tooltype-pretend"></a>ToolType-ff994 · Pretend

ToolType/Install_ToolType, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-sys-tooltypeeditor-explorative"></a>ToolTypeEditor · Explorative

ToolTypeEditor/Install, InstallerLG 94b9733. The script copies into System:Locale/Catalogs/magyar, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "tooltypeeditor.catalog" in line 387.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Libs/gtlayout.library (105964 bytes ----rwed); only in B System:Libs/screennotify.library (2608 bytes ----rwed); only in B System:Locale/Catalogs/magyar (dir ----rwed); only in B System:Locale/Catalogs/magyar/tooltypeeditor.catalog (5360 bytes ----rwed); only in B Work:ToolTypeEditor_Blank.cd (13996 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-sys-tooltypeeditor-update"></a>ToolTypeEditor · Update

ToolTypeEditor/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-sys-tooltypeeditor-pretend"></a>ToolTypeEditor · Pretend

ToolTypeEditor/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-cdity-toolsmenu_fr-update"></a>ToolsMenu_FR · Update

ToolsMenu_FR/Install_Catalog, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-cdity-toolsmenu_fr-pretend"></a>ToolsMenu_FR · Pretend

ToolsMenu_FR/Install_Catalog, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-ambos-topgun-novice"></a>TopGun · Novice

TopGun_Install/Install_TopGun, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:Externe/TopGun" in line 39.".

### <a name="comm-ambos-topgun-expert"></a>TopGun · Expert

TopGun_Install/Install_TopGun, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:Externe/TopGun" in line 39.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-ambos-topgun-explorative"></a>TopGun · Explorative

TopGun_Install/Install_TopGun, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-ambos-topgun-update"></a>TopGun · Update

TopGun_Install/Install_TopGun, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:Externe/TopGun" in line 39.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-ambos-topgun-pretend"></a>TopGun · Pretend

TopGun_Install/Install_TopGun, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "BBS:Externe/TopGun" in line 39.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="util-wb-topazpatch-average"></a>TopazPatch · Average

topazpatch/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-topazpatch-expert"></a>TopazPatch · Expert

topazpatch/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-topazpatch-explorative"></a>TopazPatch · Explorative

topazpatch/Install, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-topazpatch-pretend"></a>TopazPatch · Pretend

topazpatch/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="game-think-tossword-pretend"></a>TossWord · Pretend

Distribution/Install_Tossword, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="misc-misc-tottogolppc-novice"></a>TottogolPPC · Novice

Tottogol/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "ConvertPrintSettings.rexx" in line 91.".

### <a name="misc-misc-tottogolppc-average"></a>TottogolPPC · Average

Tottogol/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "ConvertPrintSettings.rexx" in line 91.".

### <a name="misc-misc-tottogolppc-expert"></a>TottogolPPC · Expert

Tottogol/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "ConvertPrintSettings.rexx" in line 91.".

### <a name="misc-misc-tottogolppc-explorative"></a>TottogolPPC · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop between the question for the Tottogol drawer to update and its 'not a valid Tottogol directory' message, as the test machine has none; no change on disk.

### <a name="misc-misc-tottogolppc-update"></a>TottogolPPC · Update

Tottogol/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "ConvertPrintSettings.rexx" in line 91.".

### <a name="misc-misc-tottogolppc-pretend"></a>TottogolPPC · Pretend

Tottogol/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="misc-misc-tottogol-novice"></a>Tottogol · Novice

Tottogol/Install, InstallerLG 65fa058. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "ConvertPrintSettings.rexx" in line 91.".

### <a name="misc-misc-tottogol-expert"></a>Tottogol · Expert

Tottogol/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "ConvertPrintSettings.rexx" in line 91.".

### <a name="misc-misc-tottogol-explorative"></a>Tottogol · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop between the question for the Tottogol drawer to update and its 'not a valid Tottogol directory' message, as the test machine has none; no change on disk.

### <a name="misc-misc-tottogol-update"></a>Tottogol · Update

Tottogol/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "ConvertPrintSettings.rexx" in line 91.".

### <a name="misc-misc-tottogol-pretend"></a>Tottogol · Pretend

Tottogol/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-cdity-tradweb-pretend"></a>TradWeb · Pretend

install-TradWeb, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-boot-tragicwb-1-2-novice"></a>TragicWB-1.2 · Novice

Install_TragicWB, InstallerLG 994aa38. Commodore's Installer ran the script with line 93: (set @user-level 0) -> (user 0), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-boot-tragicwb-1-2-average"></a>TragicWB-1.2 · Average

Install_TragicWB, InstallerLG d20775f. Commodore's Installer ran the script with line 93: (set @user-level 0) -> (user 0), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-boot-tragicwb-1-2-expert"></a>TragicWB-1.2 · Expert

Install_TragicWB, InstallerLG ce697ad. Commodore's Installer ran the script with line 93: (set @user-level 0) -> (user 0), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-boot-tragicwb-1-2-explorative"></a>TragicWB-1.2 · Explorative

Install_TragicWB, InstallerLG 94b9733. Commodore's Installer ran the script with line 93: (set @user-level 0) -> (user 0), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="util-boot-tragicwb-1-2-update"></a>TragicWB-1.2 · Update

Install_TragicWB, InstallerLG a4205c5. Commodore's Installer ran the script with line 93: (set @user-level 0) -> (user 0), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-boot-tragicwb-1-2-pretend"></a>TragicWB-1.2 · Pretend

Install_TragicWB, InstallerLG a4205c5. Commodore's Installer ran the script with line 93: (set @user-level 0) -> (user 0), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-boot-tragicwb-1-3-novice"></a>TragicWB-1.3 · Novice

Install_TragicWB, InstallerLG 9493985. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 10.".

### <a name="util-boot-tragicwb-1-3-update"></a>TragicWB-1.3 · Update

Install_TragicWB, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 10.".

### <a name="util-boot-tragicwb-1-3-pretend"></a>TragicWB-1.3 · Pretend

Install_TragicWB, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="game-misc-traindriver3-novice"></a>TrainDriver3 · Novice

td3/Install-HD, InstallerLG 75ed5d2. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TD2:Routes" in line 95.".

### <a name="game-misc-traindriver3-average"></a>TrainDriver3 · Average

td3/Install-HD, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TD2:Routes" in line 95.".

### <a name="game-misc-traindriver3-expert"></a>TrainDriver3 · Expert

td3/Install-HD, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TD2:Routes" in line 95.". The rig cancelled the request for volume "TD2" in both runs.

### <a name="game-misc-traindriver3-update"></a>TrainDriver3 · Update

td3/Install-HD, InstallerLG a4205c5. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TD2:Routes" in line 95.". The rig cancelled the request for volume "TD2" in both runs.

### <a name="game-misc-traindriver3-pretend"></a>TrainDriver3 · Pretend

td3/Install-HD, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TD2:Routes" in line 95.". The rig cancelled the request for volume "TD2" in both runs.

### <a name="game-hint-trainermaker-update"></a>TrainerMaker · Update

TrainerMaker/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="game-hint-trainermaker-pretend"></a>TrainerMaker · Pretend

TrainerMaker/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-sys-translatorprefsitacat-update"></a>TranslatorPrefsItaCat · Update

TranslatorPrefsItaCat/Install_TranslatorPrefsItaCat, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-sys-translatorprefsitacat-pretend"></a>TranslatorPrefsItaCat · Pretend

TranslatorPrefsItaCat/Install_TranslatorPrefsItaCat, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="trapfax-v1-1-update"></a>TrapFAX v1.1 · Update

Install_TrapFax, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-fido-traplistprefs-novice"></a>TrapListPrefs · Novice

TrapListPrefs/Install_TrapListPrefs, InstallerLG 65fa058. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-fido-traplistprefs-expert"></a>TrapListPrefs · Expert

TrapListPrefs/Install_TrapListPrefs, InstallerLG ce697ad. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-fido-traplistprefs-explorative"></a>TrapListPrefs · Explorative

TrapListPrefs/Install_TrapListPrefs, InstallerLG 94b9733. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-fido-traplistprefs-update"></a>TrapListPrefs · Update

TrapListPrefs/Install_TrapListPrefs, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-fido-traplistprefs-pretend"></a>TrapListPrefs · Pretend

TrapListPrefs/Install_TrapListPrefs, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-fido-trapprefs1_4d-novice"></a>TrapPrefs1_4d · Novice

TrapPrefs/Install_TrapPrefs, InstallerLG 65fa058. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-fido-trapprefs1_4d-expert"></a>TrapPrefs1_4d · Expert

TrapPrefs/Install_TrapPrefs, InstallerLG ce697ad. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-fido-trapprefs1_4d-explorative"></a>TrapPrefs1_4d · Explorative

TrapPrefs/Install_TrapPrefs, InstallerLG 94b9733. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="comm-fido-trapprefs1_4d-update"></a>TrapPrefs1_4d · Update

TrapPrefs/Install_TrapPrefs, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-fido-trapprefs1_4d-pretend"></a>TrapPrefs1_4d · Pretend

TrapPrefs/Install_TrapPrefs, InstallerLG a4205c5. Commodore's Installer ran the script with line 3: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-moni-trasfondo-novice"></a>Trasfondo · Novice

Trasfondo/Instalar, InstallerLG 75ed5d2. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed ENV:Trasfondo.registro (content 45 -> 45 bytes). Cause: the script doesn't write that file. It ends by starting the pieces it installed (a (run) of its prefs program with ARRANCAR), and the Trasfondo program writes ENV:Trasfondo.registro with the date and time: the same size, other digits. A file written by a program the script runs, not by the installer: PASS (the user's decision, 2026-12-12; set by the user 2026-12-14).

### <a name="util-moni-trasfondo-average"></a>Trasfondo · Average

Trasfondo/Instalar, InstallerLG d20775f. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed ENV:Trasfondo.registro (content 45 -> 45 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-moni-trasfondo-expert"></a>Trasfondo · Expert

Trasfondo/Instalar, InstallerLG ce697ad. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed ENV:Trasfondo.registro (content 45 -> 45 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-moni-trasfondo-update"></a>Trasfondo · Update

Trasfondo/Instalar, InstallerLG a4205c5. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed ENV:Trasfondo.registro (content 273 -> 273 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-moni-trasfondo-pretend"></a>Trasfondo · Pretend

Trasfondo/Instalar, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "SYS:Utilities/Trasfondo/Arranque/Trasfondo.info" in line 176.".

### <a name="trasfondo-os3-2-9-13-update"></a>Trasfondo.OS3.2.9.13 · Update

Trasfondo/Instalar, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Trasfondo.info" in line 68.".

### <a name="trasfondo-os3-2-9-13-pretend"></a>Trasfondo.OS3.2.9.13 · Pretend

Trasfondo/Instalar, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "SYS:Utilities/Trasfondo/Arranque/Trasfondo.info" in line 176.".

### <a name="trasfondo-os3-2-9-5-update"></a>Trasfondo.OS3.2.9.5 · Update

Trasfondo/Instalar, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="trasfondo-os3-2-9-5-pretend"></a>Trasfondo.OS3.2.9.5 · Pretend

Trasfondo/Instalar, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "SYS:Utilities/Trasfondo/Arranque/Trasfondo.info" in line 176.".

### <a name="util-app-trashit-update"></a>TrashIt · Update

TrashIt103/Install TrashIt, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-app-trashit-pretend"></a>TrashIt · Pretend

TrashIt103/Install TrashIt, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-app-trashmngr095-update"></a>TrashMngr095 · Update

TrashManager0.95/Install/TrashManager-Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-app-trashmngr095-pretend"></a>TrashMngr095 · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="util-wb-trashman-novice"></a>Trashman · Novice

Trashman/Install-Trashman, InstallerLG d6bb9f9. PASS by design. Lines 53-55 are (if (= @language "italiano") ( )), an empty block. Commodore's Installer 43.3 refuses the script before it runs ("Unable to compile script. ERROR: empty clause not allowed on line 54") and installs nothing; InstallerLG accepts the empty block and runs the script to the end: Trashman with its icon, guides and catalog sources into SYS:Utilities, and the catalogs into LOCALE: (norsk into System:Locale; italiano and polski into System:System/MUI/Locale, the only directory of the multi-assign that has those drawers). InstallerLG lets an empty block pass when @strict is off, on purpose (decision 2026-12-06).

### <a name="biz-dbase-trekkie-novice"></a>Trekkie · Novice

Strange TRUE as a run option. This is not a documented feature and it doesn't do anything. The original installer doesn't complain and continues as if everything is OK.

### <a name="biz-dbase-trekkie-average"></a>Trekkie · Average

trekkieinstall/InstallTrekkie, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="biz-dbase-trekkie-expert"></a>Trekkie · Expert

trekkieinstall/InstallTrekkie, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="biz-dbase-trekkie-pretend"></a>Trekkie · Pretend

trekkieinstall/InstallTrekkie, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-rexx-tritonrexx376-update"></a>TritonRexx376 · Update

TritonRexx/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-rexx-tritonrexx376-pretend"></a>TritonRexx376 · Pretend

TritonRexx/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="trueprint-v1-0-2-update"></a>Trueprint v1.0.2 · Update

Install-TruePrint24, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="trueprint-v1-0-2-pretend"></a>Trueprint v1.0.2 · Pretend

Install-TruePrint24, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-tunefinder-update"></a>TuneFinder · Update

TuneFinder/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tunefinder-pretend"></a>TuneFinder · Pretend

TuneFinder/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tunefindermui-update"></a>TuneFinderMUI · Update

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-misc-tunefindermui-pretend"></a>TuneFinderMUI · Pretend

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tunefindermui_0-1beta-update"></a>TuneFinderMUI_0.1beta · Update

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tunefindermui_0-1beta-pretend"></a>TuneFinderMUI_0.1beta · Pretend

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tunefindermui_0-2beta-update"></a>TuneFinderMUI_0.2beta · Update

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tunefindermui_0-2beta-pretend"></a>TuneFinderMUI_0.2beta · Pretend

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tunefindermui_0-6beta-update"></a>TuneFinderMUI_0.6beta · Update

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tunefindermui_0-6beta-pretend"></a>TuneFinderMUI_0.6beta · Pretend

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tunefindermui_0-7beta-update"></a>TuneFinderMUI_0.7beta · Update

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tunefindermui_0-7beta-pretend"></a>TuneFinderMUI_0.7beta · Pretend

TuneFinderMUI/Install_TuneFinder, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="text-bfont-tupelo_fonts-novice"></a>Tupelo_Fonts · Novice

DWFfont_Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":Fonts" in line 6.".

### <a name="text-bfont-tupelo_fonts-average"></a>Tupelo_Fonts · Average

DWFfont_Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":Fonts" in line 6.".

### <a name="text-bfont-tupelo_fonts-expert"></a>Tupelo_Fonts · Expert

DWFfont_Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":Fonts" in line 6.".

### <a name="text-bfont-tupelo_fonts-explorative"></a>Tupelo_Fonts · Explorative

DWFfont_Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":Fonts" in line 6.".

### <a name="text-bfont-tupelo_fonts-update"></a>Tupelo_Fonts · Update

DWFfont_Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":Fonts" in line 6.".

### <a name="text-bfont-tupelo_fonts-pretend"></a>Tupelo_Fonts · Pretend

DWFfont_Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":Fonts" in line 6.".

### <a name="turbocalc-v3-5-1995-scatztruhe-update"></a>TurboCalc v3.5 (1995)(Scatztruhe) · Update

TurboCalc installieren, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="turbocalc-v3-5-1995-scatztruhe-pretend"></a>TurboCalc v3.5 (1995)(Scatztruhe) · Pretend

TurboCalc installieren, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="turbocalc-v3-5-1995-schatztruhe-de-update"></a>TurboCalc v3.5 (1995)(Schatztruhe)(DE) · Update

TurboCalc installieren, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="turbocalc-v3-5-1995-schatztruhe-de-pretend"></a>TurboCalc v3.5 (1995)(Schatztruhe)(DE) · Pretend

TurboCalc installieren, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="biz-spread-turbocalc401-novice"></a>TurboCalc401 · Novice

Both stop at the same point with nothing installed. The update needs the original TurboCalc CD (TurboCalcCD:) or disk 1 (TurboCalc4_Disk1:), which the rig does not have: the script's (while) loop shows "The program that updates the files (TurboCalcCD:Tools/Update) is not available" again after every Proceed, in both Installers alike, until the run times out (100 s).

### <a name="biz-spread-turbocalc401-expert"></a>TurboCalc401 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc401-explorative"></a>TurboCalc401 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the script's message that the TurboCalc update program is not there (it wants the original CD or disk 1), again after each Proceed, with the same files on disk.

### <a name="biz-spread-turbocalc401-pretend"></a>TurboCalc401 · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc402-novice"></a>TurboCalc402 · Novice

Both stop at the same point with nothing installed. The update needs the original TurboCalc CD (TurboCalcCD:) or disk 1 (TurboCalc4_Disk1:), which the rig does not have: the script's (while) loop shows "The program that updates the files (TurboCalcCD:Tools/Update) is not available" again after every Proceed, in both Installers alike, until the run times out (100 s).

### <a name="biz-spread-turbocalc402-expert"></a>TurboCalc402 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc402-explorative"></a>TurboCalc402 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the script's message that the TurboCalc update program is not there (it wants the original CD or disk 1), again after each Proceed, with the same files on disk.

### <a name="biz-spread-turbocalc402-pretend"></a>TurboCalc402 · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc404-novice"></a>TurboCalc404 · Novice

Both stop at the same point with nothing installed. The update needs the original TurboCalc CD (TurboCalcCD:) or disk 1 (TurboCalc4_Disk1:), which the rig does not have: the script's (while) loop shows "The program that updates the files (TurboCalcCD:Tools/Update) is not available" again after every Proceed, in both Installers alike, until the run times out (100 s).

### <a name="biz-spread-turbocalc404-expert"></a>TurboCalc404 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc404-explorative"></a>TurboCalc404 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the script's message that the TurboCalc update program is not there (it wants the original CD or disk 1), again after each Proceed, with the same files on disk.

### <a name="biz-spread-turbocalc404-pretend"></a>TurboCalc404 · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc405-novice"></a>TurboCalc405 · Novice

Both stop at the same point with nothing installed. The update needs the original TurboCalc CD (TurboCalcCD:) or disk 1 (TurboCalc4_Disk1:), which the rig does not have: the script's (while) loop shows "The program that updates the files (TurboCalcCD:Tools/Update) is not available" again after every Proceed, in both Installers alike, until the run times out (100 s).

### <a name="biz-spread-turbocalc405-expert"></a>TurboCalc405 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc405-explorative"></a>TurboCalc405 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the script's message that the TurboCalc update program is not there (it wants the original CD or disk 1), again after each Proceed, with the same files on disk.

### <a name="biz-spread-turbocalc405-pretend"></a>TurboCalc405 · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc501-novice"></a>TurboCalc501 · Novice

Both stop at the same point with nothing installed. The update needs the original TurboCalc CD (TurboCalcCD:) or disk 1 (TurboCalc5_Disk1:), which the rig does not have: the script's (while) loop shows "The program that updates the files (TurboCalcCD:Tools/Update) is not available" again after every Proceed, in both Installers alike, until the run times out (100 s).

### <a name="biz-spread-turbocalc501-explorative"></a>TurboCalc501 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the script's message that the TurboCalc update program is not there (it wants the original CD or disk 1), again after each Proceed, with the same files on disk.

### <a name="biz-spread-turbocalc501-pretend"></a>TurboCalc501 · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc502-novice"></a>TurboCalc502 · Novice

Both stop at the same point with nothing installed. The update needs the original TurboCalc CD (TurboCalcCD:) or disk 1 (TurboCalc5_Disk1:), which the rig does not have: the script's (while) loop shows "The program that updates the files (TurboCalcCD:Tools/Update) is not available" again after every Proceed, in both Installers alike, until the run times out (100 s).

### <a name="biz-spread-turbocalc502-expert"></a>TurboCalc502 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="biz-spread-turbocalc502-explorative"></a>TurboCalc502 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the script's message that the TurboCalc update program is not there (it wants the original CD or disk 1), again after each Proceed, with the same files on disk.

### <a name="biz-spread-turbocalc502-pretend"></a>TurboCalc502 · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's message that the update program on the original TurboCalc CD or disk 1 isn't available and to try again (Proceed), with nothing written.

### <a name="turbotext-v2-0-average"></a>TurboText v2.0 · Average

Install TurboText 2.0, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "TurboText:Support" in line 1235.".

### <a name="turbotext-v2-0-expert"></a>TurboText v2.0 · Expert

Install TurboText 2.0, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "TurboText:Support" in line 1235.". The rig cancelled the request for volume "TurboText" in both runs.

### <a name="turbotext-v2-0-update"></a>TurboText v2.0 · Update

Install TurboText 2.0, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="turbotext-v2-0-pretend"></a>TurboText v2.0 · Pretend

Install TurboText 2.0, InstallerLG ad8c211. Both end alike with nothing installed. The rig cancelled the request for volume "TurboText" in Commodore's run.

### <a name="text-edit-turbotext20-expert"></a>TurboText20 · Expert

Disk/Install TurboText 2.0, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "TurboText:Support" in line 2469.". The rig cancelled the request for volume "TurboText" in both runs.

### <a name="text-edit-turbotext20-update"></a>TurboText20 · Update

Disk/Install TurboText 2.0, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:TurboText/TTX" in line 2383.".

### <a name="text-edit-turbotext20-pretend"></a>TurboText20 · Pretend

Disk/Install TurboText 2.0, InstallerLG ad8c211. Both end alike with nothing installed. The rig cancelled the request for volume "TurboText" in Commodore's run.

### <a name="game-demo-turbotomatodemo-adf-pretend"></a>TurboTomatoDemo.adf · Pretend

Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="comm-bbs-turbotop11-novice"></a>TurboTop11 · Novice

TurboTop/TurboTop_Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TurboTop" in line 57.".

### <a name="comm-bbs-turbotop11-average"></a>TurboTop11 · Average

TurboTop/TurboTop_Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TurboTop" in line 57.".

### <a name="comm-bbs-turbotop11-expert"></a>TurboTop11 · Expert

TurboTop/TurboTop_Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TurboTop" in line 57.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-bbs-turbotop11-explorative"></a>TurboTop11 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait in the program's own help viewer, which the script opens, with nothing written. Commodore's run is 20261225-221345-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="comm-bbs-turbotop11-update"></a>TurboTop11 · Update

TurboTop/TurboTop_Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TurboTop" in line 57.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-bbs-turbotop11-pretend"></a>TurboTop11 · Pretend

TurboTop/TurboTop_Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="disk-cache-turboval-update"></a>TurboVal · Update

TurboVal/InstallTurboVal, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="disk-cache-turboval-pretend"></a>TurboVal · Pretend

TurboVal/InstallTurboVal, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="misc-misc-turkcewb15-average"></a>TurkceWB15 · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the package's picture screen, which the script opens, and wait there; no change on disk.

### <a name="misc-misc-turkcewb15-expert"></a>TurkceWB15 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the package's own title picture on its own screen and wait there, before any Installer page, with nothing written.

### <a name="misc-misc-turkcewb15-explorative"></a>TurkceWB15 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both show the same full-screen picture the script opens until the timeout, with the same files on disk.

### <a name="misc-misc-turkcewb15-update"></a>TurkceWB15 · Update

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both reach the script's closing message (installation complete) and wait there, with the same files on disk.

### <a name="misc-misc-turkcewb15-pretend"></a>TurkceWB15 · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="twist-v1-10-novice"></a>Twist v1.10 · Novice

INSTALL-MaxonTWIST-HD, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "MuchMore" in line 167.".

### <a name="twist-v1-10-average"></a>Twist v1.10 · Average

INSTALL-MaxonTWIST-HD, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "MuchMore" in line 167.".

### <a name="twist-v1-10-expert"></a>Twist v1.10 · Expert

INSTALL-MaxonTWIST-HD, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "MuchMore" in line 167.".

### <a name="twist-v1-10-explorative"></a>Twist v1.10 · Explorative

INSTALL-MaxonTWIST-HD, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "MuchMore" in line 167.".

### <a name="twist-v1-10-update"></a>Twist v1.10 · Update

INSTALL-MaxonTWIST-HD, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "MuchMore" in line 167.".

### <a name="twist-v1-10-pretend"></a>Twist v1.10 · Pretend

INSTALL-MaxonTWIST-HD, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="twist2-v2-08-average"></a>Twist2 v2.08 · Average

INSTALL-MaxonTWIST-HD, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="twist2-v2-08-expert"></a>Twist2 v2.08 · Expert

INSTALL-MaxonTWIST-HD, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="twist2-v2-08-explorative"></a>Twist2 v2.08 · Explorative

INSTALL-MaxonTWIST-HD, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="twist2-v2-08-update"></a>Twist2 v2.08 · Update

INSTALL-MaxonTWIST-HD, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="twist2-v2-11-novice"></a>Twist2 v2.11 · Novice

Install-Twist, InstallerLG c1dbe55. Commodore's Installer 44.10 stops at line 20, "SET: Can't change a reserved name": a (set) of MEDIA, the name of a procedure of the script; it runs the script's onerror and changes nothing. InstallerLG goes on; at Novice the serial number question gives an empty answer, which the script's check rejects, so it asks again until the run timed out. Counted as PASS (the user's decision, 2026-12-16).

### <a name="twist2-v2-11-explorative"></a>Twist2 v2.11 · Explorative

Install-Twist, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "SET: Can't change a reserved name in line 20.". The rig cancelled the request for a volume in InstallerLG's run.

### <a name="twist3-v3-00-novice"></a>Twist3 v3.00 · Novice

Install MaxonTWIST, InstallerLG 75ed5d2. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "TWIST3" in line 170.".

### <a name="twist3-v3-00-average"></a>Twist3 v3.00 · Average

Install MaxonTWIST, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "TWIST3" in line 170.".

### <a name="twist3-v3-00-expert"></a>Twist3 v3.00 · Expert

Install MaxonTWIST, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "TWIST3" in line 170.". The rig cancelled the request for volume "TWIST" in both runs.

### <a name="twist3-v3-00-update"></a>Twist3 v3.00 · Update

Install MaxonTWIST, InstallerLG a4205c5. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "TWIST3" in line 170.". The rig cancelled the request for volume "TWIST" in both runs.

### <a name="twist3-v3-00-pretend"></a>Twist3 v3.00 · Pretend

Install MaxonTWIST, InstallerLG a4205c5. Both end alike and leave the same results. Commodore's log ends with "MAKEDIR: Couldn't create directory "TWIST:Icons" in line 271.". The rig cancelled the request for volume "TWIST" in both runs.

### <a name="biz-dbase-twst203221-novice"></a>Twst203221 · Novice

UpdateTwist2, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="biz-dbase-twst203221-average"></a>Twst203221 · Average

UpdateTwist2, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="biz-dbase-twst203221-expert"></a>Twst203221 · Expert

UpdateTwist2, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst203221-explorative"></a>Twst203221 · Explorative

UpdateTwist2, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst203221-update"></a>Twst203221 · Update

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst203221-pretend"></a>Twst203221 · Pretend

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst204221-novice"></a>Twst204221 · Novice

UpdateTwist2, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="biz-dbase-twst204221-average"></a>Twst204221 · Average

UpdateTwist2, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="biz-dbase-twst204221-expert"></a>Twst204221 · Expert

UpdateTwist2, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst204221-explorative"></a>Twst204221 · Explorative

UpdateTwist2, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst204221-update"></a>Twst204221 · Update

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst204221-pretend"></a>Twst204221 · Pretend

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst205221-novice"></a>Twst205221 · Novice

UpdateTwist2, InstallerLG 9bb0b8a. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst205221-average"></a>Twst205221 · Average

UpdateTwist2, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="biz-dbase-twst205221-expert"></a>Twst205221 · Expert

UpdateTwist2, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst205221-explorative"></a>Twst205221 · Explorative

UpdateTwist2, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst205221-update"></a>Twst205221 · Update

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst205221-pretend"></a>Twst205221 · Pretend

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst207221-novice"></a>Twst207221 · Novice

UpdateTwist2, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="biz-dbase-twst207221-average"></a>Twst207221 · Average

UpdateTwist2, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="biz-dbase-twst207221-expert"></a>Twst207221 · Expert

UpdateTwist2, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst207221-explorative"></a>Twst207221 · Explorative

UpdateTwist2, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst207221-update"></a>Twst207221 · Update

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst207221-pretend"></a>Twst207221 · Pretend

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst208221-novice"></a>Twst208221 · Novice

UpdateTwist2, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="biz-dbase-twst208221-average"></a>Twst208221 · Average

UpdateTwist2, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="biz-dbase-twst208221-expert"></a>Twst208221 · Expert

UpdateTwist2, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst208221-explorative"></a>Twst208221 · Explorative

UpdateTwist2, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst208221-update"></a>Twst208221 · Update

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst208221-pretend"></a>Twst208221 · Pretend

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst211221-novice"></a>Twst211221 · Novice

UpdateTwist2, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="biz-dbase-twst211221-average"></a>Twst211221 · Average

UpdateTwist2, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="biz-dbase-twst211221-expert"></a>Twst211221 · Expert

UpdateTwist2, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst211221-explorative"></a>Twst211221 · Explorative

UpdateTwist2, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst211221-update"></a>Twst211221 · Update

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst211221-pretend"></a>Twst211221 · Pretend

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst212221-novice"></a>Twst212221 · Novice

UpdateTwist2, InstallerLG 9bb0b8a. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst212221-average"></a>Twst212221 · Average

UpdateTwist2, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="biz-dbase-twst212221-expert"></a>Twst212221 · Expert

UpdateTwist2, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst212221-explorative"></a>Twst212221 · Explorative

UpdateTwist2, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst212221-update"></a>Twst212221 · Update

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="biz-dbase-twst212221-pretend"></a>Twst212221 · Pretend

UpdateTwist2, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="util-conv-txttohtml-pretend"></a>TxtToHTML · Pretend

TxtToHTMLv1.8/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-libs-type1engine-update"></a>Type1Engine · Update

Type1Engine/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-libs-type1engine-pretend"></a>Type1Engine · Pretend

Type1Engine/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "RAM:type1.library" in line 141.".

### <a name="typesmith-v1-0-update"></a>TypeSmith v1.0 · Update

Install-TypeSmith, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="typesmith-v1-0-pretend"></a>TypeSmith v1.0 · Pretend

Install-TypeSmith, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="typesmith-v2-5-novice"></a>TypeSmith v2.5 · Novice

Install-TypeSmith, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: after making its drawer, the script asks with (askdisk) for its disk under another name than the one the rig's copy of the disk carries, so neither Installer finds it; Commodore's asks again after every Proceed, InstallerLG's request waits. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="typesmith-v2-5b-novice"></a>TypeSmith v2.5b · Novice

Install-TypeSmith, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: after creating its destination drawer, the script asks with (askdisk) for its program disk, which the rig does not have; Commodore's asks again after every Proceed, InstallerLG's request waits. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="typesmith-v2-5b-1995-10-relog-hd-novice"></a>TypeSmith v2.5b 1995-10 Relog HD · Novice

Install-TypeSmith, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: after creating its destination drawer, the script asks with (askdisk) for its program disk, which the rig does not have; Commodore's asks again after every Proceed, InstallerLG's request waits. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="comm-bbs-tyxx-novice"></a>TyxX · Novice

TyxX1_1/Installation, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Prometheus:TyxX" in line 26.".

### <a name="comm-bbs-tyxx-average"></a>TyxX · Average

TyxX1_1/Installation, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Prometheus:TyxX" in line 26.".

### <a name="comm-bbs-tyxx-expert"></a>TyxX · Expert

TyxX1_1/Installation, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Prometheus:TyxX" in line 26.". The rig cancelled the request for volume "Prometheus" in both runs.

### <a name="comm-bbs-tyxx-update"></a>TyxX · Update

TyxX1_1/Installation, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Prometheus:TyxX" in line 26.". The rig cancelled the request for volume "Prometheus" in both runs.

### <a name="comm-bbs-tyxx-pretend"></a>TyxX · Pretend

TyxX1_1/Installation, InstallerLG ad8c211. Both end alike with nothing installed. The rig cancelled the request for volume "Prometheus" in Commodore's run.

### <a name="driver-input-tabbycontrol-novice"></a>tabbycontrol · Novice

TabbyControl/Install-TABBY, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TabbyControl:" in line 31.".

### <a name="driver-input-tabbycontrol-average"></a>tabbycontrol · Average

TabbyControl/Install-TABBY, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TabbyControl:" in line 31.".

### <a name="driver-input-tabbycontrol-expert"></a>tabbycontrol · Expert

TabbyControl/Install-TABBY, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TabbyControl:" in line 31.". The rig cancelled the request for volume "TabbyControl" in both runs.

### <a name="driver-input-tabbycontrol-explorative"></a>tabbycontrol · Explorative

TabbyControl/Install-TABBY, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TabbyControl:" in line 31.". The rig cancelled the request for volume "TabbyControl" in both runs.

### <a name="driver-input-tabbycontrol-update"></a>tabbycontrol · Update

TabbyControl/Install-TABBY, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TabbyControl:" in line 31.". The rig cancelled the request for volume "TabbyControl" in both runs.

### <a name="driver-input-tabbycontrol-pretend"></a>tabbycontrol · Pretend

TabbyControl/Install-TABBY, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TabbyControl:" in line 31.". The rig cancelled the request for volume "TabbyControl" in both runs.

### <a name="game-patch-tangramhd-novice"></a>tangramhd · Novice

Tangram/Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TANGRAM:" in line 76.".

### <a name="game-patch-tangramhd-average"></a>tangramhd · Average

Tangram/Install, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TANGRAM:" in line 76.".

### <a name="game-patch-tangramhd-expert"></a>tangramhd · Expert

Tangram/Install, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TANGRAM:" in line 76.". The rig cancelled the request for volume "TANGRAM" in both runs.

### <a name="game-patch-tangramhd-explorative"></a>tangramhd · Explorative

Tangram/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-patch-tangramhd-update"></a>tangramhd · Update

Tangram/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TANGRAM:" in line 76.". The rig cancelled the request for volume "TANGRAM" in both runs.

### <a name="game-patch-tangramhd-pretend"></a>tangramhd · Pretend

Tangram/Install, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "TANGRAM:" in line 76.". The rig cancelled the request for volume "TANGRAM" in both runs.

### <a name="util-wb-taskba62-average"></a>taskba62 · Average

TaskBar/install_TaskBar6, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Prefs/.info; System:WBStartup/.info; Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Prefs/.info (2811 bytes ----rwed); only in A System:WBStartup/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-taskba62-expert"></a>taskba62 · Expert

TaskBar/install_TaskBar6, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Prefs/.info; System:WBStartup/.info; Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Prefs/.info (2811 bytes ----rwed); only in A System:WBStartup/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-taskba62-explorative"></a>taskba62 · Explorative

TaskBar/install_TaskBar6, InstallerLG 94b9733. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TaskBar" in line 49.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:C/WBRun (1012 bytes ----rwed); only in B System:Explore.info (2811 bytes ----rwed); only in B System:Explore/TaskBar.guide (28096 bytes ----rwed); only in B System:Explore/TaskBar.guide.info (469 bytes ----rwed); only in B System:Explore/Tellscreens (5012 bytes ----rwed); only in B System:Explore/Tellscreens.info (860 bytes ----rwed); only in B System:Libs/parm.library (24592 bytes ----rwed); only in B System:Prefs/Env-Archive/TaskBar4.prefs (1922 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); and 4 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-wb-taskba62-update"></a>taskba62 · Update

TaskBar/install_TaskBar6, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-taskba62-pretend"></a>taskba62 · Pretend

TaskBar/install_TaskBar6, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="util-time-taxsched12-update"></a>taxSched12 · Update

taxScheduler/Install taxScheduler, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for a volume in both runs.

### <a name="gfx-show-tdmplayergui-update"></a>tdmplayergui · Update

TDmplayerGUI/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="gfx-show-tdmplayergui-pretend"></a>tdmplayergui · Pretend

TDmplayerGUI/Install, InstallerLG bba7484. Both end alike with nothing installed.

### <a name="comm-bbs-teamail12pr-novice"></a>teamail12pr · Novice

TeaMail/tea_install, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="comm-bbs-teamail12pr-average"></a>teamail12pr · Average

TeaMail/tea_install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="comm-bbs-teamail12pr-expert"></a>teamail12pr · Expert

TeaMail/tea_install, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-bbs-teamail12pr-explorative"></a>teamail12pr · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both copy the same files and then show the package's guide in MultiView, which the script opens; the same files on disk.

### <a name="comm-bbs-teamail12pr-update"></a>teamail12pr · Update

TeaMail/tea_install, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-bbs-teamail12pr-pretend"></a>teamail12pr · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="comm-term-teleterm11-update"></a>teleterm11 · Update

TeleTerm/Install-TeleTerm, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-term-teleterm11-pretend"></a>teleterm11 · Pretend

TeleTerm/Install-TeleTerm, InstallerLG 033fa42. Both end alike with nothing installed.

### <a name="comm-term-teleterm11xtra-explorative"></a>teleterm11xtra · Explorative

TeleTermExtras/Install xemrip, InstallerLG 94b9733. The Explorative seed answered a drawer that does not exist, Work:Explore New/Sub (Rig:explore.txt). Commodore's Installer 44.10 cannot make it or copy into it and stops (line 24: "COPYFILES: Couldn't create directory "Work:Explore New/Sub" in line 24."). InstallerLG makes it, installs into it and goes on with the script: changed System:S/user-startup (content 896 -> 973 bytes); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/CleanIBM (dir ----rwed); only in B Work:Explore New/Sub/CleanIBM.font (264 bytes ----rwed); only in B Work:Explore New/Sub/CleanIBM/8 (3236 bytes ----rwed); only in B Work:Explore New/Sub/Fonts (dir ----rwed); only in B Work:Explore New/Sub/Fonts/BOLD.CHR (14670 bytes ----rwed); only in B Work:Explore New/Sub/Fonts/EURO.CHR (8439 bytes ----rwed); only in B Work:Explore New/Sub/Fonts/GOTH.CHR (18063 bytes ----rwed); and 27 more. PASS under the rule for a destination drawer that Commodore's Installer cannot make or copy into and InstallerLG makes (the user, 2026-12-07 and 2026-12-13).

### <a name="comm-term-teleterm11xtra-update"></a>teleterm11xtra · Update

TeleTermExtras/Install xemrip, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-term-teleterm11xtra-pretend"></a>teleterm11xtra · Pretend

TeleTermExtras/Install xemrip, InstallerLG 033fa42. Both end alike with nothing installed.

### <a name="comm-term-teleterm22-explorative"></a>teleterm22 · Explorative

TeleTerm/Install-TeleTerm, InstallerLG 94b9733. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TeleTerm" in line 16.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Libs/xemamiga.library (3836 bytes ----rwed); only in B System:Libs/xprzmodem.library (26108 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/TeleTerm (269008 bytes ----rwed); only in B Work:Explore New/Sub/TeleTerm.info (2326 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-term-teleterm22-update"></a>teleterm22 · Update

TeleTerm/Install-TeleTerm, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-term-teleterm22-pretend"></a>teleterm22 · Pretend

TeleTerm/Install-TeleTerm, InstallerLG 033fa42. Both end alike with nothing installed.

### <a name="comm-tcp-telnet-update"></a>telnet · Update

Telnet/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-tcp-telnet-pretend"></a>telnet · Pretend

Telnet/Install, InstallerLG 033fa42. Both end alike with nothing installed.

### <a name="comm-tcp-telser140-novice"></a>telser140 · Novice

telser/telser_install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:bin" in line 151.".

### <a name="comm-tcp-telser140-average"></a>telser140 · Average

telser/telser_install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:bin" in line 151.".

### <a name="comm-tcp-telser140-expert"></a>telser140 · Expert

telser/telser_install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:bin" in line 151.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-tcp-telser140-explorative"></a>telser140 · Explorative

telser/telser_install, InstallerLG 94b9733. Both end alike and leave the same results. The rig cancelled the request for volume "Inet" in both runs.

### <a name="comm-tcp-telser140-update"></a>telser140 · Update

telser/telser_install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "AmiTCP:bin" in line 151.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-tcp-telser140-pretend"></a>telser140 · Pretend

telser/telser_install, InstallerLG 033fa42. Both end alike with nothing installed. The rig cancelled the request for volume "AmiTCP" in Commodore's run.

### <a name="comm-term-term_47a_pch-syntax"></a>term_47a_pch · Syntax

Update-term4.7 line 67: one ')' too many. The parser of the Commodore Installer 43.3 rejects the script too, so neither installer can run it; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-12).

### <a name="comm-term-term_47b_pch-novice"></a>term_47b_pch · Novice

Update-term4.7, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-term-term_47b_pch-average"></a>term_47b_pch · Average

Update-term4.7, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-term-term_47b_pch-expert"></a>term_47b_pch · Expert

Update-term4.7, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "TERM" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-term-term_47b_pch-explorative"></a>term_47b_pch · Explorative

Update-term4.7, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "TERM" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-term-term_47b_pch-update"></a>term_47b_pch · Update

Update-term4.7, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-term-term_47b_pch-pretend"></a>term_47b_pch · Pretend

Update-term4.7, InstallerLG 033fa42. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "TERM" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-term-term_47c_pch-novice"></a>term_47c_pch · Novice

Update-term4.7, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-term-term_47c_pch-average"></a>term_47c_pch · Average

Update-term4.7, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-term-term_47c_pch-expert"></a>term_47c_pch · Expert

Update-term4.7, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "TERM" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-term-term_47c_pch-explorative"></a>term_47c_pch · Explorative

Update-term4.7, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "TERM" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-term-term_47c_pch-update"></a>term_47c_pch · Update

Update-term4.7, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-term-term_47c_pch-pretend"></a>term_47c_pch · Pretend

Update-term4.7, InstallerLG 033fa42. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "TERM" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-termcomp13-update"></a>termcomp13 · Update

termcomp/Install-TermComp, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-arc-testdms-i386-aros-update"></a>testdms.i386-aros · Update

TestDMS/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-arc-testdms-i386-aros-pretend"></a>testdms.i386-aros · Pretend

TestDMS/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="texlive2025-novice"></a>texlive2025 · Novice

TeX/Install-Packages, InstallerLG 43e727d. Both end alike with nothing installed.

### <a name="texlive2025-average"></a>texlive2025 · Average

TeX/Install-Packages, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="texlive2025-expert"></a>texlive2025 · Expert

TeX/Install-Packages, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="texlive2025-explorative"></a>texlive2025 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both run the package's TeX format build, which takes longer than the timeout; the same disk state.

### <a name="texlive2025-update"></a>texlive2025 · Update

TeX/Install-Packages, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="texlive2025-pretend"></a>texlive2025 · Pretend

TeX/Install-Packages, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "TeX" and volume "TeXBin" in both runs. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="thefryingpan-novice"></a>thefryingpan · Novice

Install, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="thefryingpan-update"></a>thefryingpan · Update

Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="thefryingpan-pretend"></a>thefryingpan · Pretend

Install, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "ENVARC:FryingPan/Optical.prefs" in line 539.".

### <a name="comm-thor-thor26_main-novice"></a>thor26_main · Novice

The script asks for the separate BBS archive with (askfile (default "Rig:pkg/THOR_2.6/thor26_bbs.lha")), with no (newpath), and the rig has no such file. Commodore's Installer keeps the name in the requester and returns the path that does not exist; the script then asks "File doesn't exist. Do you want to try again?", the rig answers Yes, and the two repeat until the timeout (also at 400 s). InstallerLG allows a default that does not exist only with (newpath), as the Installer guide has it: it offers the drawer, returns Rig:pkg/THOR_2.6, the script's (exists) is true for the drawer, and the install goes on to the end (ClassAct classes, Work:Thor). Commodore's Installer is stuck in the loop, so InstallerLG is judged alone (the user, 2026-12-10); its result is plausible.

### <a name="comm-thor-thor26_main-average"></a>thor26_main · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask again and again for the BBS archive, which this package doesn't include, with the same 109 changes on disk.

### <a name="comm-thor-thor26_main-expert"></a>thor26_main · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round between the script's request for the BBS archive and its question whether to try again when the file isn't there (54 and 50 clicks in 200 s), with the same files on disk.

### <a name="comm-thor-thor26_main-explorative"></a>thor26_main · Explorative

THOR_2.6/InstallThor, InstallerLG 94b9733. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed pkg:THOR_2.6/Thor/Data/Globals.data (content 964 -> 964 bytes); changed pkg:THOR_2.6/Thor/Data/Globals.data.bak (content 804 -> 804 bytes); changed pkg:THOR_2.6/Thor/Data/Globals.data.dup (content 964 -> 964 bytes). Commodore's log ends with "COPYFILES: Problem with source file/drawer "Thor_Install:rexx" in line 1417.". Both stop at the (copyfiles) of "Thor_Install:rexx" (line 1417), a drawer this archive does not hold; InstallerLG's error names line 1421. The Globals.data files are written by the THOR programs the script runs (initarc, InitCharsets) and differ between two runs of Commodore's Installer 44.10 as well (rerun 2026-12-21, slot 20). Counted as PASS: files written by a program the script runs (the user's decision, 2026-12-09), and both stop at the same point (the user, 2026-12-13) (issue #119).

### <a name="comm-thor-thor26_main-pretend"></a>thor26_main · Pretend

THOR_2.6/InstallThor, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-thor-thor2mbox-update"></a>thor2mbox · Update

Thor2mbox/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-thor-thor2mbox-pretend"></a>thor2mbox · Pretend

Thor2mbox/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="util-time-timeit-i386-aros-update"></a>timeit.i386-aros · Update

TimeIt/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-time-timeit-i386-aros-pretend"></a>timeit.i386-aros · Pretend

TimeIt/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="util-wb-timepiece-average"></a>timepiece · Average

timepiece/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info; System:WBStartup/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed); only in A System:WBStartup/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-timepiece-expert"></a>timepiece · Expert

timepiece/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info; System:WBStartup/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed); only in A System:WBStartup/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-timepiece-update"></a>timepiece · Update

timepiece/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-wb-timepiece-pretend"></a>timepiece · Pretend

timepiece/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="dev-gui-titlebar_ic-average"></a>titlebar_ic · Average

titlebar_ic/Install, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed System:Classes/Images/titlebar.image (content 7272 -> 8004 bytes). Cause: 44.10's (copylib) skips titlebar.image 40.18, which has no $VER and its RomTag at 7864 of 8004 bytes, after the code (Commodore's log has no line for it); InstallerLG installs it over the rig's 40.11. Counted as PASS (issue #83: "PASS with a note."; issue #120).

### <a name="dev-gui-titlebar_ic-update"></a>titlebar_ic · Update

titlebar_ic/Install, InstallerLG a4205c5. The differences are the ones of the Average cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed System:Classes/Images/titlebar.image (content 7272 -> 8004 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="dev-gui-titlebar_ic-pretend"></a>titlebar_ic · Pretend

titlebar_ic/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="util-boot-titleshadow-update"></a>titleshadow · Update

TitleShadow/InstallData/TitleShadow.Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="util-boot-titleshadow-pretend"></a>titleshadow · Pretend

TitleShadow/InstallData/TitleShadow.Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="misc-edu-tmaker-update"></a>tmaker · Update

tmaker/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="misc-edu-tmaker-pretend"></a>tmaker · Pretend

tmaker/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="dev-c-tooltypeseditorppc-update"></a>tooltypeseditorppc · Update

ToolTypesEditor.install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="dev-c-tooltypeseditorppc-pretend"></a>tooltypeseditorppc · Pretend

ToolTypesEditor.install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="topapp-novice"></a>topapp · Novice

TopApp/Install TopApp, InstallerLG 43e727d. Both end alike with nothing installed.

### <a name="topapp-average"></a>topapp · Average

TopApp/Install TopApp, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="topapp-expert"></a>topapp · Expert

TopApp/Install TopApp, InstallerLG ce697ad. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="topapp-explorative"></a>topapp · Explorative

TopApp/Install TopApp, InstallerLG 94b9733. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="topapp-update"></a>topapp · Update

TopApp/Install TopApp, InstallerLG a4205c5. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="topapp-pretend"></a>topapp · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="touchdevice-novice"></a>touchdevice · Novice

TouchDevice/Install, InstallerLG 43e727d. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "egalaxtouch.usbfd" in line 16.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch/egalax.touch (17436 bytes ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/Touch/itm.touch (17164 bytes ----rwed); only in B System:Devs/Touch/waveshare.touch (17080 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/egalaxtouch.usbfd (27112 bytes ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fd/itmtouch.usbfd (27020 bytes ----rwed); only in B System:Devs/USB/fd/wavesharetouch.usbfd (27052 bytes ----rwed); and 13 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="touchdevice-average"></a>touchdevice · Average

TouchDevice/Install, InstallerLG d20775f. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "egalaxtouch.usbfd" in line 16.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch/egalax.touch (17436 bytes ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/Touch/itm.touch (17164 bytes ----rwed); only in B System:Devs/Touch/waveshare.touch (17080 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/egalaxtouch.usbfd (27112 bytes ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fd/itmtouch.usbfd (27020 bytes ----rwed); only in B System:Devs/USB/fd/wavesharetouch.usbfd (27052 bytes ----rwed); and 13 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="touchdevice-expert"></a>touchdevice · Expert

TouchDevice/Install, InstallerLG ce697ad. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "egalaxtouch.usbfd" in line 16.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch/egalax.touch (17436 bytes ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/Touch/itm.touch (17164 bytes ----rwed); only in B System:Devs/Touch/waveshare.touch (17080 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/egalaxtouch.usbfd (27112 bytes ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fd/itmtouch.usbfd (27020 bytes ----rwed); only in B System:Devs/USB/fd/wavesharetouch.usbfd (27052 bytes ----rwed); and 13 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="touchdevice-explorative"></a>touchdevice · Explorative

TouchDevice/Install, InstallerLG 94b9733. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "egalaxtouch.usbfd" in line 16.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch/egalax.touch (17436 bytes ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/Touch/itm.touch (17164 bytes ----rwed); only in B System:Devs/Touch/waveshare.touch (17080 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/egalaxtouch.usbfd (27112 bytes ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fd/itmtouch.usbfd (27020 bytes ----rwed); only in B System:Devs/USB/fd/wavesharetouch.usbfd (27052 bytes ----rwed); and 5 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="touchdevice-update"></a>touchdevice · Update

TouchDevice/Install, InstallerLG a4205c5. The script copies into System:Devs/USB, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "egalaxtouch.usbfd" in line 16.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/Touch/egalax.touch (17436 bytes ----rwed); only in B System:Devs/Touch/hid.touch (17616 bytes ----rwed); only in B System:Devs/Touch/itm.touch (17164 bytes ----rwed); only in B System:Devs/Touch/waveshare.touch (17080 bytes ----rwed); only in B System:Devs/USB (dir ----rwed); only in B System:Devs/USB/fd (dir ----rwed); only in B System:Devs/USB/fd/egalaxtouch.usbfd (27112 bytes ----rwed); only in B System:Devs/USB/fd/hidtouch.usbfd (61820 bytes ----rwed); only in B System:Devs/USB/fd/itmtouch.usbfd (27020 bytes ----rwed); only in B System:Devs/USB/fd/wavesharetouch.usbfd (27052 bytes ----rwed); and 13 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="touchdevice-pretend"></a>touchdevice · Pretend

TouchDevice/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="demo-tp95-tp5-emb1-dms-novice"></a>tp5-emb1.dms · Novice

demoinstall, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="demo-tp95-tp5-emb1-dms-average"></a>tp5-emb1.dms · Average

demoinstall, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="demo-tp95-tp5-emb1-dms-expert"></a>tp5-emb1.dms · Expert

demoinstall, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for volume "HD0", volume "DISK2" and volume "DISK3" in both runs.

### <a name="demo-tp95-tp5-emb1-dms-explorative"></a>tp5-emb1.dms · Explorative

demoinstall, InstallerLG 94b9733. Both end alike and leave the same results. The rig cancelled the request for volume "DISK2" and volume "DISK3" in both runs.

### <a name="demo-tp95-tp5-emb1-dms-update"></a>tp5-emb1.dms · Update

demoinstall, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for volume "HD0", volume "DISK2" and volume "DISK3" in both runs.

### <a name="demo-tp95-tp5-emb1-dms-pretend"></a>tp5-emb1.dms · Pretend

demoinstall, InstallerLG ad8c211. Both end alike with nothing installed. The rig cancelled the request for volume "DISK2" and volume "DISK3" in both runs.

### <a name="gfx-edit-tpaint-update"></a>tpaint · Update

TPaint/Install/TPaint.Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="gfx-edit-tpaint-pretend"></a>tpaint · Pretend

TPaint/Install/TPaint.Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="game-edit-transacheat-update"></a>transacheat · Update

transacheat/Install TransACheat, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="game-edit-transacheat-pretend"></a>transacheat · Pretend

transacheat/Install TransACheat, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="util-libs-translator42-update"></a>translator42 · Update

Translator/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-bbs-trsi-dd1-novice"></a>trsi-dd1 · Novice

DD/INSTALL, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-trsi-dd1-average"></a>trsi-dd1 · Average

DD/INSTALL, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-trsi-dd1-expert"></a>trsi-dd1 · Expert

DD/INSTALL, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-dd1-explorative"></a>trsi-dd1 · Explorative

DD/INSTALL, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-dd1-update"></a>trsi-dd1 · Update

DD/INSTALL, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-dd1-pretend"></a>trsi-dd1 · Pretend

DD/INSTALL, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-trsi-dn3-novice"></a>trsi-dn3 · Novice

dRE!NEW_PUB/Install/Weektop.install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!NEW" in line 84.".

### <a name="comm-bbs-trsi-dn3-average"></a>trsi-dn3 · Average

dRE!NEW_PUB/Install/Weektop.install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!NEW" in line 84.".

### <a name="comm-bbs-trsi-dn3-expert"></a>trsi-dn3 · Expert

dRE!NEW_PUB/Install/Weektop.install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!NEW" in line 84.". The rig cancelled the request for volume "DOORS" in both runs.

### <a name="comm-bbs-trsi-dn3-explorative"></a>trsi-dn3 · Explorative

dRE!NEW_PUB/Install/Weektop.install, InstallerLG 94b9733. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Libs/DRE.library (5624 bytes ----rwed); only in B System:Libs/FAME.library (8096 bytes ----rwed); only in B Work:Explore Dir/dRE!NEW/dRE!NEW (10008 bytes ----rwed); only in B Work:Explore Dir/dRE!NEW/dRE!NEW.header (1084 bytes ----rwed); only in B Work:Explore Dir/dRE!NEW/dRE!NEW.info (1649 bytes ----rwed); only in B Work:Explore Dir/dRE!NEW/Guides/dRE!NEW.guide (13569 bytes ----rwed); only in B Work:Explore Dir/dRE!NEW/Guides/dRE!NEW.guide.info (1189 bytes ----rwed). Commodore's log ends with "COPYFILES: No help text specified in line 87.". Cause: line 87's (copyfiles ... (confirm)) has no (help); Commodore's Installer 44.10 stops with "No help text specified", InstallerLG asks, copies and goes on. The same script as d_new310 (dRE!NEW v3.1), which the user passed on issue #170; PASS by the user on issue #206 (IRC 2026-12-21: "206: pass").

### <a name="comm-bbs-trsi-dn3-update"></a>trsi-dn3 · Update

dRE!NEW_PUB/Install/Weektop.install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!NEW" in line 84.". The rig cancelled the request for volume "DOORS" in both runs.

### <a name="comm-bbs-trsi-dn3-pretend"></a>trsi-dn3 · Pretend

dRE!NEW_PUB/Install/Weektop.install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="comm-bbs-trsi-dw2-novice"></a>trsi-dw2 · Novice

dRE!WEEk_PUB/Install/Weektop.install, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="comm-bbs-trsi-dw2-average"></a>trsi-dw2 · Average

dRE!WEEk_PUB/Install/Weektop.install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="comm-bbs-trsi-dw2-expert"></a>trsi-dw2 · Expert

dRE!WEEk_PUB/Install/Weektop.install, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for volume "DOORS" in both runs.

### <a name="comm-bbs-trsi-dw2-explorative"></a>trsi-dw2 · Explorative

dRE!WEEk_PUB/Install/Weektop.install, InstallerLG 94b9733. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Fonts/warez (dir ----rwed); only in B System:Fonts/warez.font (264 bytes ----rwed); only in B System:Fonts/warez/8 (2616 bytes ----rwed); only in B System:Libs/DRE.library (5572 bytes ----rwed); only in B System:Libs/FAME.library (8096 bytes ----rwed); only in B Work:dRE!WEEk-CFG (31140 bytes ----rwed); only in B Work:dRE!WEEk-CFG.info (1657 bytes ----rwed); only in B Work:Explore Dir/dRE!WEEk/dRE!WEEk (17724 bytes ----rwed); only in B Work:Explore Dir/dRE!WEEk/dRE!WEEk.header (718 bytes ----rwed); only in B Work:Explore Dir/dRE!WEEk/dRE!WEEk1.header (831 bytes ----rwed); and 7 more. The rig cancelled the request for volume "FAME" in InstallerLG's run. Cause: line 103's (copyfiles ... (confirm)) has no (help); Commodore's Installer 44.10 stops with "No help text specified", InstallerLG asks, copies and goes on. The same kind as d_new310, d_top10 and d_who120 (the same author), which the user passed on issue #170; PASS by the user on issue #206 (IRC 2026-12-21: "206: pass").

### <a name="comm-bbs-trsi-dw2-update"></a>trsi-dw2 · Update

dRE!WEEk_PUB/Install/Weektop.install, InstallerLG a4205c5. Both end alike with nothing installed. The rig cancelled the request for volume "DOORS" in both runs.

### <a name="comm-misc-trsi-m34-novice"></a>trsi-m34 · Novice

mEGA-vIEW/INSTALL, InstallerLG 0092bb1. Commodore's Installer ran the script with line 23: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-misc-trsi-m34-average"></a>trsi-m34 · Average

mEGA-vIEW/INSTALL, InstallerLG d20775f. Commodore's Installer ran the script with line 23: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-misc-trsi-m34-expert"></a>trsi-m34 · Expert

mEGA-vIEW/INSTALL, InstallerLG ce697ad. Commodore's Installer ran the script with line 23: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-trsi-m34-explorative"></a>trsi-m34 · Explorative

mEGA-vIEW/INSTALL, InstallerLG 94b9733. Commodore's Installer ran the script with line 23: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-trsi-m34-update"></a>trsi-m34 · Update

mEGA-vIEW/INSTALL, InstallerLG a4205c5. Commodore's Installer ran the script with line 23: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-trsi-m34-pretend"></a>trsi-m34 · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="comm-bbs-trsi-mcheck16-average"></a>trsi-mcheck16 · Average

MCHECK/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-trsi-mcheck16-expert"></a>trsi-mcheck16 · Expert

MCHECK/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-trsi-mcheck16-explorative"></a>trsi-mcheck16 · Explorative

MCHECK/Install, InstallerLG 94b9733. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "mULTI-cHECK" in line 50.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub.info (2811 bytes ----rwed); only in B Work:Explore New/Sub/mULTI-cHECK (11348 bytes ----rwed); only in B Work:Explore New/Sub/mULTI-cHECK.guide (28505 bytes ----rwed); only in B Work:Explore New/Sub/mULTI-cHECK.guide.info (1392 bytes ----rwed); only in B Work:Explore New/Sub/mULTI-cHECK.history (4783 bytes ----rwed); only in B Work:Explore New/Sub/mULTI-cHECK.history.info (1392 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-bbs-trsi-mcheck16-update"></a>trsi-mcheck16 · Update

MCHECK/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="comm-bbs-trsi-mcheck16-pretend"></a>trsi-mcheck16 · Pretend

MCHECK/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="mus-misc-trsi-sam-novice"></a>trsi-sam · Novice

trsi-sam/disk1/HD-Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the request "Please insert Disk #1 of 'S.A.M.' in any drive.", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-154003-pkg-commodore and 20261210-154408-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="mus-misc-trsi-sam-average"></a>trsi-sam · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait for disk 1 of S.A.M.; nothing changed on disk.

### <a name="mus-misc-trsi-sam-expert"></a>trsi-sam · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask for disk 1 of S.A.M., which isn't there, with nothing written; 44.10 asks again after each Proceed, InstallerLG waits at its Retry/Skip/Abort request.

### <a name="mus-misc-trsi-sam-explorative"></a>trsi-sam · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask for disk 1 of S.A.M., which the rig doesn't have, with the same files on disk.

### <a name="mus-misc-trsi-sam-pretend"></a>trsi-sam · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, ask for disk 1 of S.A.M., which isn't there, with nothing written; 44.10 asks again after each Proceed, InstallerLG waits at its Retry/Skip/Abort request.

### <a name="util-virus-trsivw69-update"></a>trsivw69 · Update

VirusWorkshop/Install VirusWorkshop, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "/VirusWorkShop/Prefs/VirusWorkshop.info" in line 240.".

### <a name="util-virus-trsivw69-pretend"></a>trsivw69 · Pretend

VirusWorkshop/Install VirusWorkshop, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "/VirusWorkShop/Prefs/VirusWorkshop.info" in line 240.".

### <a name="misc-emu-trx2x-i386-aros-update"></a>trx2x.i386-aros · Update

TRX2X/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="misc-emu-trx2x-i386-aros-pretend"></a>trx2x.i386-aros · Pretend

TRX2X/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="text-font-ts25a-novice"></a>ts25a · Novice

2.5aUpdate/Install-TypeSmith2.5a, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="text-font-ts25a-average"></a>ts25a · Average

2.5aUpdate/Install-TypeSmith2.5a, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-font-ts25a-expert"></a>ts25a · Expert

2.5aUpdate/Install-TypeSmith2.5a, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-font-ts25a-explorative"></a>ts25a · Explorative

2.5aUpdate/Install-TypeSmith2.5a, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-font-ts25a-update"></a>ts25a · Update

2.5aUpdate/Install-TypeSmith2.5a, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-font-ts25a-pretend"></a>ts25a · Pretend

2.5aUpdate/Install-TypeSmith2.5a, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-font-ts25b-novice"></a>ts25b · Novice

2.5bUpdate/Install-TypeSmith2.5b, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="text-font-ts25b-average"></a>ts25b · Average

2.5bUpdate/Install-TypeSmith2.5b, InstallerLG ddd9643. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-font-ts25b-expert"></a>ts25b · Expert

2.5bUpdate/Install-TypeSmith2.5b, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-font-ts25b-explorative"></a>ts25b · Explorative

2.5bUpdate/Install-TypeSmith2.5b, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-font-ts25b-update"></a>ts25b · Update

2.5bUpdate/Install-TypeSmith2.5b, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="text-font-ts25b-pretend"></a>ts25b · Pretend

2.5bUpdate/Install-TypeSmith2.5b, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-libs-ttflib-explorative"></a>ttflib · Explorative

ttflib/Install-ttflib, InstallerLG 94b9733. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "ttfmanager" in line 47.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub.info (2811 bytes ----rwed); only in B Work:Explore New/Sub/bitline (10244 bytes ----rwed); only in B Work:Explore New/Sub/ftview (75208 bytes ----rwed); only in B Work:Explore New/Sub/ttfcp (10564 bytes ----rwed); only in B Work:Explore New/Sub/ttfinstall (70244 bytes ----rwed); only in B Work:Explore New/Sub/ttflib.guide (46383 bytes ----rwed); only in B Work:Explore New/Sub/ttflib.guide.info (503 bytes ----rwed); only in B Work:Explore New/Sub/ttflist (69536 bytes ----rwed); and 2 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-libs-ttflib-update"></a>ttflib · Update

ttflib/Install-ttflib, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Copy file "bitline" to "Work:ttftools".".

### <a name="util-libs-ttflib-pretend"></a>ttflib · Pretend

ttflib/Install-ttflib, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "Copy file "bitline" to "Work:ttftools".".

### <a name="gfx-show-ttscanner-novice"></a>ttscanner · Novice

t&tscanner/VLabScan.install, InstallerLG 4f89436. Commodore's Installer ran the script with line 19: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="gfx-show-ttscanner-average"></a>ttscanner · Average

t&tscanner/VLabScan.install, InstallerLG d20775f. Commodore's Installer ran the script with line 19: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="gfx-show-ttscanner-expert"></a>ttscanner · Expert

t&tscanner/VLabScan.install, InstallerLG ce697ad. Commodore's Installer ran the script with line 19: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="gfx-show-ttscanner-explorative"></a>ttscanner · Explorative

t&tscanner/VLabScan.install, InstallerLG 94b9733. Commodore's Installer ran the script with line 19: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "SET: Can't change type of an '@' symbol in line 196.".

### <a name="gfx-show-ttscanner-update"></a>ttscanner · Update

t&tscanner/VLabScan.install, InstallerLG a4205c5. Commodore's Installer ran the script with line 19: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="gfx-show-ttscanner-pretend"></a>ttscanner · Pretend

t&tscanner/VLabScan.install, InstallerLG ad8c211. Commodore's Installer ran the script with line 19: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="gfx-show-ttviewer-novice"></a>ttviewer · Novice

ttviewer/Viewer.install, InstallerLG 75ed5d2. Commodore's Installer ran the script with line 45: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="gfx-show-ttviewer-average"></a>ttviewer · Average

ttviewer/Viewer.install, InstallerLG d20775f. Commodore's Installer ran the script with line 45: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="gfx-show-ttviewer-expert"></a>ttviewer · Expert

ttviewer/Viewer.install, InstallerLG ce697ad. Commodore's Installer ran the script with line 45: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="gfx-show-ttviewer-explorative"></a>ttviewer · Explorative

ttviewer/Viewer.install, InstallerLG 94b9733. Commodore's Installer ran the script with line 45: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="gfx-show-ttviewer-update"></a>ttviewer · Update

ttviewer/Viewer.install, InstallerLG a4205c5. Commodore's Installer ran the script with line 45: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="gfx-show-ttviewer-pretend"></a>ttviewer · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="text-edit-ttxdemo-average"></a>ttxdemo · Average

Install TurboText 2.0, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "TurboText:Support" in line 1020.".

### <a name="text-edit-ttxdemo-expert"></a>ttxdemo · Expert

Install TurboText 2.0, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "TurboText:Support" in line 1020.". The rig cancelled the request for volume "TurboText" in both runs.

### <a name="text-edit-ttxdemo-update"></a>ttxdemo · Update

Install TurboText 2.0, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="text-edit-ttxdemo-pretend"></a>ttxdemo · Pretend

Install TurboText 2.0, InstallerLG ad8c211. Both end alike with nothing installed. The rig cancelled the request for volume "TurboText" in Commodore's run.

### <a name="dev-misc-tucanstudio-amiga-update"></a>tucanstudio-amiga · Update

tucanstudio/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="dev-misc-tucanstudio-amiga-pretend"></a>tucanstudio-amiga · Pretend

tucanstudio/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="tucanstudio-amiga-os3-0-11-0-update"></a>tucanstudio-amiga.OS3.0.11.0 · Update

tucanstudio/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tucanstudio-amiga-os3-0-11-0-pretend"></a>tucanstudio-amiga.OS3.0.11.0 · Pretend

tucanstudio/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="tucanstudio-amiga-os3-0-11-1-update"></a>tucanstudio-amiga.OS3.0.11.1 · Update

tucanstudio/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tucanstudio-amiga-os3-0-11-1-pretend"></a>tucanstudio-amiga.OS3.0.11.1 · Pretend

tucanstudio/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="tucanstudio-amiga-os3-0-11-2-update"></a>tucanstudio-amiga.OS3.0.11.2 · Update

tucanstudio/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="tucanstudio-amiga-os3-0-11-2-pretend"></a>tucanstudio-amiga.OS3.0.11.2 · Pretend

tucanstudio/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="dev-misc-tucanstudio-aros-x86_64-update"></a>tucanstudio-aros-x86_64 · Update

tucanstudio/Install.script, InstallerLG 63f3e10. Both end alike with nothing installed.

### <a name="dev-misc-tucanstudio-aros-x86_64-pretend"></a>tucanstudio-aros-x86_64 · Pretend

tucanstudio/Install.script, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="dev-misc-tucanstudio-morphos-update"></a>tucanstudio-morphos · Update

tucanstudio/Install, InstallerLG a4205c5. Both end alike with nothing installed.

### <a name="dev-misc-tucanstudio-morphos-pretend"></a>tucanstudio-morphos · Pretend

tucanstudio/Install, InstallerLG ad8c211. Both end alike with nothing installed.

### <a name="archives-arosworld-org-share-development-edit-tucanstudio-x86_64-aros-v11-update"></a>tucanstudio.x86_64-aros-v11 · Update

tucanstudio/Install.script, InstallerLG 63f3e10. Both end alike with nothing installed.

### <a name="archives-arosworld-org-share-development-edit-tucanstudio-x86_64-aros-v11-pretend"></a>tucanstudio.x86_64-aros-v11 · Pretend

tucanstudio/Install.script, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="mus-play-tunenet_xmp-novice"></a>tunenet_xmp · Novice

xmp-tnplug/Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="mus-play-tunenet_xmp-average"></a>tunenet_xmp · Average

xmp-tnplug/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="mus-play-tunenet_xmp-expert"></a>tunenet_xmp · Expert

xmp-tnplug/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="mus-play-tunenet_xmp-explorative"></a>tunenet_xmp · Explorative

xmp-tnplug/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="mus-play-tunenet_xmp-update"></a>tunenet_xmp · Update

xmp-tnplug/Install, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="mus-play-tunenet_xmp-pretend"></a>tunenet_xmp · Pretend

xmp-tnplug/Install, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-tv-prog-explorative"></a>tv-prog · Explorative

TVprogram/Install_TV, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TV" in line 710.". The rig cancelled the request for volume "Tvprog" in both runs.

### <a name="comm-misc-tv-prog-update"></a>tv-prog · Update

TVprogram/Install_TV, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "Copy file "import/html-wp-online.ust" to "tvprog:import/".".

### <a name="comm-misc-tv-prog-pretend"></a>tv-prog · Pretend

TVprogram/Install_TV, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "Copy file "import/html-wp-online.ust" to "tvprog:import/".".

### <a name="util-wb-tv-prog-explorative"></a>tv-prog · Explorative

tvprogram/Install_TV, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "TV" in line 502.". The rig cancelled the request for volume "Tvprog" in both runs.

### <a name="util-wb-tv-prog-update"></a>tv-prog · Update

tvprogram/Install_TV, InstallerLG a4205c5. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "import/html-tm-online.tv" in line 363.".

### <a name="util-wb-tv-prog-pretend"></a>tv-prog · Pretend

tvprogram/Install_TV, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "import/html-tm-online.tv" in line 363.".

### <a name="dev-misc-txadreader-average"></a>txadreader · Average

txadocreader/install, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:ADocReader (126492 bytes ----rwed); only in B System:ADocReader.info (1563 bytes ----rwed); only in B System:history.guide (6043 bytes ----rwed); only in B System:history.guide.info (1611 bytes ----rwed); only in B System:Libs/expname.library (728 bytes ----rwed); only in B System:Libs/identify.library (20936 bytes ----rwed); only in B System:Locale/Catalogs/english/Identify.catalog (6676 bytes ----rwed); only in B System:Structure.Offsets (115558 bytes ----rwed); only in B System:TXADRAPP.info (1515 bytes ----rwed). Commodore's log ends with "CONFIRM: Integer or string argument expected in line 14.". Cause: line 14 has (confirm expert) in a (copylib), where expert is a variable the script never sets; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and installs the package. Counted as PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16) (issue #120).

### <a name="dev-misc-txadreader-expert"></a>txadreader · Expert

txadocreader/install, InstallerLG ce697ad. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 14.": line 14 has (confirm expert), and expert is a variable the script never sets. Commodore's Installer 44.10 stops there; InstallerLG takes it as empty and installs (only in B System:ADocReader (126492 bytes ----rwed); only in B System:ADocReader.info (1563 bytes ----rwed); only in B System:history.guide (6043 bytes ----rwed); only in B System:history.guide.info (1611 bytes ----rwed); only in B System:Libs/expname.library (728 bytes ----rwed); only in B System:Libs/identify.library (20936 bytes ----rwed); only in B System:Locale/Catalogs/english/Identify.catalog (6676 bytes ----rwed); only in B System:Structure.Offsets (115558 bytes ----rwed); only in B System:TXADRAPP.info (1515 bytes ----rwed)). PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="dev-misc-txadreader-explorative"></a>txadreader · Explorative

PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16) (issue #120): as at the other levels, line 14 has (confirm expert) in a (copylib), where expert is a variable the script never sets; 44.10 stops there with 'CONFIRM: Integer or string argument expected', InstallerLG takes it as empty, installs the package into the seeded drawer and then waits at the registration window of the program the script starts.

### <a name="dev-misc-txadreader-update"></a>txadreader · Update

txadocreader/install, InstallerLG a4205c5. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 14.": line 14 has (confirm expert), and expert is a variable the script never sets. Commodore's Installer 44.10 stops there; InstallerLG takes it as empty and installs (only in B System:ADocReader (126492 bytes ----rwed); only in B System:ADocReader.info (1563 bytes ----rwed); only in B System:history.guide (6043 bytes ----rwed); only in B System:history.guide.info (1611 bytes ----rwed); only in B System:Libs/expname.library (728 bytes ----rwed); only in B System:Libs/identify.library (20936 bytes ----rwed); only in B System:Locale/Catalogs/english/Identify.catalog (6676 bytes ----rwed); only in B System:Structure.Offsets (115558 bytes ----rwed); only in B System:TXADRAPP.info (1515 bytes ----rwed)). PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="dev-misc-txadreader-pretend"></a>txadreader · Pretend

txadocreader/install, InstallerLG ad8c211. Both end alike with nothing installed. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 14.".
