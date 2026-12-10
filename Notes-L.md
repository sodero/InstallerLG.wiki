Notes for the [L](L) table.

### <a name="comm-misc-lcr-i-novice"></a>LCR-I · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/XEN.font (content 1044 -> 1044 bytes; known: the same font sizes in another order).

### <a name="comm-misc-lcr-p-novice"></a>LCR-P · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/XEN.font (content 1044 -> 1044 bytes; known: the same font sizes in another order).

### <a name="comm-misc-lcr-t-novice"></a>LCR-T · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/XEN.font (content 1044 -> 1044 bytes; known: the same font sizes in another order).

### <a name="misc-emu-ldba1-30-novice"></a>LDBA1.30 · Novice

LDBA Install Script, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 26.".

### <a name="text-print-lj4boost121-novice"></a>LJ4Boost121 · Novice

LJ4Boost/LJ4Boost-Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the question "Copy the printer driver to DEVS:Printers?", whose button Copy the rig has no template for. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-115801-pkg-commodore and 20261210-115944-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="gfx-3d-lw4up060-novice"></a>LW4UP060 · Novice

LW4UP060 Install/Install-LW4UP060, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="gfx-3d-lw4up-novice"></a>LW4UP · Novice

LW4UP Install/Install-LW4UP, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-patch-lalesavascilari-novice"></a>LaleSavascilari · Novice

LaleSavascilari Install/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="misc-math-laplacefix-novice"></a>LaplaceFix · Novice

Install_Laplace/Install, InstallerLG 7c4dce4. Commodore's Installer ran the script with line 1403: (set @user-level #defuser-level) -> (user #defuser-level), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="text-misc-latin-novice"></a>Latin · Novice

Install, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="game-role-legendelvesupd-novice"></a>LegendElvesUpd · Novice

EricUpdate1.5/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="dev-misc-lib-install-novice"></a>Lib-Install · Novice

Lib-Install/Lib-Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-misc-ling-novice"></a>Ling · Novice

Ling/Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "NList.mcc" in line 194.".

### <a name="misc-misc-lottopl-novice"></a>LottoPL · Novice

Lotto-Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the question "Instalacja polskich liter...", whose buttons (Tak, Nie) the rig has no template for. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-120427-pkg-commodore and 20261210-120812-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="mus-play-lumiamp-novice"></a>LumiAMP · Novice

LumiAMP/Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-tcp-lumiftp-novice"></a>LumiFTP · Novice

LumiFTP/Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-arc-lumizip-novice"></a>LumiZip · Novice

LumiZip/Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-cdity-lupa-novice"></a>Lupa · Novice

Lupa-1.1.12/Install, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:WBStartup/Lupa.vol/Lupa-7CD67D76.idx (content 252 -> 252 bytes); changed System:WBStartup/Lupa.vol/Rig-D8B614A7.idx (content 1092 -> 1196 bytes); changed System:WBStartup/Lupa.vol/Rig-D8B614A7.sdx (content 26068 -> 26580 bytes); only in B System:WBStartup/Lupa.vol/Share-DCEBBB18.stm (180224 bytes ----rwed); changed System:WBStartup/Lupa.vol/System-0031986A.idx (content 21040 -> 21040 bytes). Cause: the only differences are Lupa's own index files in SYS:WBStartup/Lupa.vol, which Lupa writes while it runs (the script installs it into SYS:WBStartup, and its help says the indexes are kept there), not files the script installs, so not a difference between the installers. Counted as PASS (the user's decision, 2026-12-09).

### <a name="text-misc-lexicon-multi-novice"></a>lexicon-multi · Novice

LeXiCoN/Install-Lexicon, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "Vent.AMIRX" in line 109.".

### <a name="util-sys-lfsb20-novice"></a>lfsb20 · Novice

LFSystemBinder2.0/Install_LFSystemBinder20, InstallerLG 7c4dce4. Both Installers stop at the same point: the question "Which icon you want to be installed for LFSystemBinder ?", whose buttons (4 Colors icon, 8 Colors icons) the rig has no template for. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-121535-pkg-commodore and 20261210-121738-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="util-wb-lfsystem-novice"></a>lfsystem · Novice

LFSystemBinder2.1/Install_LFSystemBinder21, InstallerLG 7c4dce4. Both Installers stop at the same point: the question "Which icon you want to be installed for LFSystemBinder ?", whose buttons (4 Colors icon, 8 Colors icons) the rig has no template for. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-122131-pkg-commodore and 20261210-122334-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="dev-lib-libiconv_so-novice"></a>libiconv_so · Novice

libiconv-1.13.1/Install-OS4, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "SObjs:so-installer" in line 16.".

### <a name="dev-lib-libjpeg8-novice"></a>libjpeg8 · Novice

libjpeg-8b/Install-OS4, InstallerLG 7c4dce4. The script's procedure p_schedulesobj runs (makedir "SObjs:so-installer") (line 16), and the rig has no SObjs: (an AmigaOS 4 assign). Both Installers put up "Please insert volume SObjs", which the rig answers with Cancel. Commodore's Installer 43.3 takes the Cancel as a failed copy and stops with the error above (rc 20): "MAKEDIR: Couldn't create directory 'SObjs:so-installer' in line 16". InstallerLG goes on while showing "Copying libjpeg.so.8..." and puts the requester up again after each Cancel (6 times); after the sixth Cancel the Amiga stops answering the rig (RigCtl, no screen after that), and the run times out (100 s).

### <a name="dev-lib-libsps-novice"></a>libsps · Novice

sps/Install, InstallerLG 7f58a2b. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed pkg:sps.info (content 564 -> 35249 bytes; protection ----rw-d -> ----rwed). Commodore's log ends with "COPYFILES: Couldn't copy file "sps_exception.cpp" in line 106.". Earlier finding (InstallerLG 0092bb1): Under investigation: the askdir defaults on sdk: do not exist on the test machine, so the script installs into its own drawer (the dest "/sps", line 97, is pkg:sps itself). Commodore's Installer 43.3 stops copying sps_exception.cpp onto itself (line 106); InstallerLG goes on. The only difference is pkg:sps.info: in A the default drawer icon of (makedir (infos)) at line 102, in B a 35249-byte icon like the archive's include/sps.info (35233 bytes), which line 74 copies into pkg:sps. Where InstallerLG takes it from is not found yet.

### <a name="dev-lib-libtre-novice"></a>libtre · Novice

libtre/Install-OS4, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "SObjs:so-installer" in line 14.".

### <a name="dev-lib-libxmi-novice"></a>libxmi · Novice

libxmi-1.2/Install-OS4, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "SObjs:so-installer" in line 14.".

### <a name="comm-mebbs-lineid100-novice"></a>lineid100 · Novice

LineID/Install_LineID, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:LineID" in line 106.".

### <a name="misc-misc-loto-francais-novice"></a>loto-francais · Novice

Install.LOTO, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed Work:LOTO-DEMO/grillejeu/as1 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as10 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as11 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as12 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as13 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as14 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as15 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as16 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as17 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as18 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as2 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as3 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as4 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as5 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as6 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as7 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as8 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/as9 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/az1 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/az2 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/az3 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/az4 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/az5 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/az6 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e1 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e10 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e11 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e2 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e3 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e4 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e5 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e6 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e7 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e8 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/e9 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric1 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric10 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric11 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric2 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric3 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric4 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric5 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric6 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric7 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric8 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/eric9 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m10 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m11 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m2 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m3 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m4 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m5 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m6 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m7 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m8 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/m9 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/ma1 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/ma10 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/ma2 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/ma3 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/ma4 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/ma7 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/ma8 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/ma9 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/mary1 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/mary2 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/mary3 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/mary4 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/mary5 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/mary6 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/mary7 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/mary8 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/matu1 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/matu2 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/matu3 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/matu5 (protection ----rwed -> ---arwed); changed Work:LOTO-DEMO/grillejeu/matu6 (protection ----rwed -> ---arwed). Cause: the script unpacks its archives into RAM:LOTO with LHEX and copies them with (copyfiles (all)); InstallerLG's copyfiles keeps the source's archive bit, which Commodore's clears on the copy (see keno-francais). Counted as PASS (the user's decision, 2026-12-09).
