Notes for the [W](W) table.

### <a name="game-wb-wbperplexity16-novice"></a>WBPerplexity16 · Novice

WBPInstall/Install, InstallerLG 7c4dce4. Both Installers stop at the same point: WBPerplexity and its guide, which the script starts. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-160906-pkg-commodore and 20261210-161109-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="util-boot-wbstartupplus-novice"></a>WBStartupPlus · Novice

WBStartup+V2.8/Install, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "WBStartup+.guide" in line 135.".

### <a name="misc-emu-whdlopener-syntax"></a>WHDLOpener · Syntax

Install line 767: the (copyfiles) on line 677 is never closed; the parser of the Commodore Installer 43.3 stops at the end of the file too ("Unexpected end of file"). Neither installer can run the script; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-12).

### <a name="misc-emu-whdlopener-novice"></a>WHDLOpener · Novice

It doesn't work with the original installer either but it doesn't complain and continues as if everything is SUCCESS. Fix sent to the developer. It will be fixed it in a later release. WHDLOpener/Install, InstallerLG de3896e. Commodore's Installer 43.3 finishes (rc 0); InstallerLG ends with Amiga rc 10. Both refuse the script: the parser of Commodore's Installer 43.3 rejects it too (see the Syntax note), so neither installs anything; only the return codes differ. Counted as PASS (the user's decision, 2026-12-12).

### <a name="comm-www-wwwworkbenchaw-novice"></a>WWWworkbenchAW · Novice

WWWworkbenchAW_2.1/Install-WWWWorkbench, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-wb-wangipad-novice"></a>WangiPad · Novice

WangiPad/Install_WangiPad, InstallerLG 7f58a2b. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:WBStartup/WangiPad.info (content 1065 -> 1065 bytes). Earlier finding (InstallerLG d4ad6bc): Cause: (settooltype "DONOTWAIT" "") on an icon that already has a bare DONOTWAIT: Commodore's Installer 43.3 appends a second DONOTWAIT (14 bytes), InstallerLG finds the one there and leaves it. A probe on the rig with a copy of the icon gives the same; a tool type the icon does not have yet, and NAME=value ones, come out alike.

### <a name="util-cdity-warden-novice"></a>Warden · Novice

RAM:T/Warden.log differs in content (same size): Warden, started by the script, writes it as it runs, and two runs of Commodore's Installer differ the same way. Apart from that, same results apart from known differences, not counted (the user, 2026-12-08): two Warden.guide.info icons that differ only by an empty tool-type list.

### <a name="demo-mag-warriorsinn12-dms-novice"></a>WarriorsInn12.dms · Novice

HD_Install, InstallerLG de3896e. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:C/LookV3.5 (28192 bytes ----rwed); only in B System:WI_12 (dir ----rwed); only in B System:WI_12.info (624 bytes ----rw-d); only in B System:WI_12/Battle (dir ----rwed); only in B System:WI_12/Click_me_first! (65 bytes ----rwed); only in B System:WI_12/Click_me_first!.info (847 bytes ----rw-d); only in B System:WI_12/ComStar (dir ----rwed); only in B System:WI_12/ComStar/DK (1148 bytes ----rwed); only in B System:WI_12/ComStar/Solo (504 bytes ----rwed); only in B System:WI_12/ComStar/SSS (636 bytes ----rwed); only in B System:WI_12/ComStar/Surfer (704 bytes ----rwed); only in B System:WI_12/ComStar/Twist (6140 bytes ----rwed); only in B System:WI_12/Gotcha! (362 bytes ----rwed); only in B System:WI_12/Gotcha!.info (4691 bytes ----rw-d); only in B System:WI_12/INNtro! (22924 bytes ----rwed); only in B System:WI_12/INNtro!.info (3097 bytes ----rw-d); only in B System:WI_12/Pix (dir ----rwed); only in B System:WI_12/Pix/BajRanks.GIF (3068 bytes ----rw-d); only in B System:WI_12/Pix/FedRanks.GIF (2457 bytes ----rw-d); only in B System:WI_12/Pix/Klingons.GIF (1809 bytes ----rw-d); only in B System:WI_12/Pix/Nymph.LBM (19814 bytes ----rw-d); only in B System:WI_12/Pix/theCircl.GIF (7014 bytes ----rw-d); only in B System:WI_12/Pix/VORLON.GIF (78464 bytes ----rwed); only in B System:WI_12/Progs (dir ----rwed); only in B System:WI_12/Progs/data.run (104709 bytes ----rwed); only in B System:WI_12/Progs/Farbe (2324 bytes ----rwed); only in B System:WI_12/Progs/MatrixGen (dir ----rwed); only in B System:WI_12/Progs/MatrixGen.info (2273 bytes ----rwed); only in B System:WI_12/Progs/MatrixGen.LHA (41798 bytes ----rwed); only in B System:WI_12/Progs/MatrixGen/MatrixGen (33440 bytes ----rwed); only in B System:WI_12/Progs/MatrixGen/MatrixGen-brush.info (4942 bytes ----rwed); only in B System:WI_12/Progs/MatrixGen/MatrixGen.doc (6337 bytes ----rwed); only in B System:WI_12/Progs/MatrixGen/MatrixGen.dok (10076 bytes ----rwed); only in B System:WI_12/Progs/MatrixGen/MatrixGen.info (835 bytes ----rwed); only in B System:WI_12/Progs/MatrixGen/MatrixGen.pre (249 bytes ----rwed); only in B System:WI_12/Progs/mod.hypnoflight (74668 bytes ----rwed); only in B System:WI_12/Progs/NP (19772 bytes ----rwed); only in B System:WI_12/Progs/PublicKeys (dir ----rwed); only in B System:WI_12/Progs/PublicKeys/pubring.bak (121 bytes ----rwed); only in B System:WI_12/Progs/PublicKeys/pubring.pgp (246 bytes ----rwed); only in B System:WI_12/Progs/ZGif (3184 bytes ----rwed); only in B System:WI_12/s (dir ----rwed); only in B System:WI_12/s/Look.Config (174 bytes ----rwed); only in B System:WI_12/s/menu.Battle (399 bytes ----rwed); only in B System:WI_12/s/menu.ComStar (536 bytes ----rwed); only in B System:WI_12/s/menu.Look (362 bytes ----rwed); only in B System:WI_12/s/menu.Mixer (3223 bytes ----rwed); only in B System:WI_12/s/menu.Pix (825 bytes ----rwed); only in B System:WI_12/s/menu.Stories (491 bytes ----rwed); only in B System:WI_12/s/startup-sequence (133 bytes -s--rwed); only in B System:WI_12/Stories (dir ----rwed); only in B System:WI_12/Stories/FOM.b (6456 bytes ----rw-d); only in B System:WI_12/Stories/FOM2.3 (2728 bytes ----rwed); only in B System:WI_12/Stories/Raktajino (4476 bytes ----rwed); only in B System:WI_12/Stories/Raktajino.b (4192 bytes ----rw-d); only in B System:WI_12/Stories/WeeIeh.3 (5060 bytes ----rwed); only in B System:WI_12/Stories/WeeIeh.3.b (5244 bytes ----rw-d); only in B System:WI_12/Text (dir ----rwed); only in B System:WI_12/Text/Adressen (1172 bytes ----rwed); only in B System:WI_12/Text/Battletorial (3100 bytes ----rwed); only in B System:WI_12/Text/Cons (240 bytes ----rwed); only in B System:WI_12/Text/Flohmarkt (2352 bytes ----rwed); only in B System:WI_12/Text/FOM121-180 (4360 bytes ----rwed); only in B System:WI_12/Text/FOM121-180.b (928 bytes ----rw-d); only in B System:WI_12/Text/Impressum (3076 bytes ----rwed); only in B System:WI_12/Text/ItsComing.lbm (40576 bytes ----rw-d); only in B System:WI_12/Text/Jedi.1 (19736 bytes ----rwed); only in B System:WI_12/Text/Jedi.2 (2996 bytes ----rwed); only in B System:WI_12/Text/JediCon.b (5784 bytes ----rw-d); only in B System:WI_12/Text/JediCon2.b (12500 bytes ----rwed); only in B System:WI_12/Text/Normen (2224 bytes ----rwed); only in B System:WI_12/Text/NSH_1 (876 bytes ----rwed); only in B System:WI_12/Text/NSH_2 (1936 bytes ----rwed); only in B System:WI_12/Text/NSH_3 (2216 bytes ----rwed); only in B System:WI_12/Text/NSH_4 (1932 bytes ----rwed); only in B System:WI_12/Text/NSH_5 (5416 bytes ----rwed); only in B System:WI_12/Text/Rewind`it (3348 bytes ----rwed); only in B System:WI_12/Text/SEX_GUID (115384 bytes ----rwed); only in B System:WI_12/Text/TXT.35RPG (3392 bytes ----rwed); only in B System:WI_12/Text/TXT.40DM (5188 bytes ----rwed); only in B System:WI_12/Text/WISGI (6280 bytes ----rwed); only in B System:WI_12/Werbung (dir ----rwed); only in B System:WI_12/Werbung/Info.ESWFC (708 bytes ----rwed); only in B System:WI_12/Werbung/Info.FACES_OF_MARS (1040 bytes ----rwed); only in B System:WI_12/Werbung/Info.INFOXMAG_NET (1804 bytes ----rwed); only in B System:WI_12/Werbung/Info.THE_EDGE (1796 bytes ----rwed); only in B System:WI_12/Werbung/Info.TWILIGHT_ZONE (500 bytes ----rwed); only in B System:WI_12/Werbung/Info.WARRIOR`S_INN (2588 bytes ----rwed).

### <a name="comm-tcp-webftp_demo-novice"></a>WebFTP_DEMO · Novice

Install, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "INet:WebFTP_DEMO" in line 51.".

### <a name="comm-tcp-webvision22a-novice"></a>WebVision22a · Novice

Both write System:Prefs/Env-Archive/OpenURL.prefs and ENV:OpenURL.prefs, and the two differ in 3 bytes. Two runs of Commodore's Installer differ the same way, so the bytes come from the OpenURL prefs program the script runs, not from the Installer.

### <a name="comm-bbs-werbemakerv2-novice"></a>WerbemakerV2 · Novice

werbe-maker_Installer, InstallerLG de3896e. Both end alike and leave the same results.

### <a name="comm-www-whatsrelated-novice"></a>WhatsRelated · Novice

Install-WhatsRelated, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-patch-whizz2hd-novice"></a>Whizz2HD · Novice

WhizzHD-Install, InstallerLG 994aa38. Both end alike with nothing installed.

### <a name="game-patch-whizzhd-novice"></a>WhizzHD · Novice

WhizzHD-Install/WhizzHD-Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the message "Please insert the disk labeled 'Whizz 1' in your drive DF0:", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-161851-pkg-commodore and 20261210-162033-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="game-patch-wol_hd-novice"></a>WoL_HD · Novice

WorldsOfLegend/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="wordworth-v3-1se-syntax"></a>Wordworth v3.1SE · Syntax

Install-Ww3.1SE line 1706: unexpected SYM, expecting ')' at '#LocaleName'.

### <a name="game-patch-wormsshell-novice"></a>WormsShell · Novice

Install_WormsShell, InstallerLG 7c4dce4. Both Installers stop at the same point: the request "Insert Worms disk 1", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-162459-pkg-commodore and 20261210-162702-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="game-misc-wtw_1-novice"></a>Wtw_1 · Novice

Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the request "Please insert WTW "Disk 1"", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-162852-pkg-commodore and 20261210-163034-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="comm-bbs-warwall1_2-novice"></a>warwall1_2 · Novice

Install.script, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "warwall" in line 45.".

### <a name="util-dtype-wbmp_dt-novice"></a>wbmp_dt · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Devs/DataTypes/WBMP.info (content 4555 -> 4551 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="comm-www-webplugsi-novice"></a>webPlugSi · Novice

webPlug_1.45/install/Install_webPlug.si, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-webplugv145-novice"></a>webPlugv145 · Novice

webplug_1.45/install/Install_webPlug, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dtype-webp_dt-novice"></a>webp_dt · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Devs/DataTypes/WebP.info (content 8331 -> 8327 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="util-dtype-webpdt-mos-novice"></a>webpdt-MOS · Novice

webpdt/Install.script, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="util-dtype-webpdt-os4-novice"></a>webpdt-OS4 · Novice

webpdt/Install.script, InstallerLG de3896e. Both end alike with nothing installed.

### <a name="comm-www-webworld-novice"></a>webworld · Novice

Webworld/Install, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="util-wb-wet_update-novice"></a>wet_update · Novice

Wet_update/Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="gfx-3d-wfmhcybergfx-novice"></a>wfmhcybergfx · Novice

wfmhcybergfx_r3d/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "wfmhcybergfx_r3d.library" in line 184.".

### <a name="dev-cross-wildsmeg-novice"></a>wildsmeg · Novice

WildSMEG12/First_Time_Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 66.".

### <a name="game-patch-wildstreetswhd-novice"></a>wildstreetswhd · Novice

WildStreets/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-misc-winarng068b-novice"></a>winarng068b · Novice

winarrange0.68beta/Install_English, InstallerLG de3896e. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "WinArrange_E.dvi" in line 140.".

### <a name="comm-cnet-wof_cnet_641-novice"></a>wof_cnet_641 · Novice

wof/WOF_Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "PFiles:WOFTemp" in line 455.".

### <a name="text-edit-write_4-144-novice"></a>write_4.144 · Novice

WRITE/WRITE.install, InstallerLG 7c4dce4. Commodore's Installer ran the script with line 6: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="mus-play-wsr_tnplug-novice"></a>wsr_tnplug · Novice

Install, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="comm-tcp-wu-ftpd-37-21-novice"></a>wu-ftpd-37.21 · Novice

wu-ftpd/Install_FTPD, InstallerLG 7c4dce4. Both end alike with nothing installed.
