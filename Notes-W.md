Notes for the [W](W) table.

### <a name="game-wb-wbperplexity16-novice"></a>WBPerplexity16 · Novice

WBPInstall/Install, InstallerLG 7c4dce4. Both Installers stop at the same point: WBPerplexity and its guide, which the script starts. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-160906-pkg-commodore and 20261210-161109-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="util-boot-wbstartupplus-novice"></a>WBStartupPlus · Novice

WBStartup+V2.8/Install, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "WBStartup+.guide" in line 135.".

### <a name="misc-emu-whdlopener-syntax"></a>WHDLOpener · Syntax

Install line 767: the (copyfiles) on line 677 is never closed; the parser of the Commodore Installer 43.3 stops at the end of the file too ("Unexpected end of file").

### <a name="misc-emu-whdlopener-novice"></a>WHDLOpener · Novice

It doesn't work with the original installer either but it doesn't complain and continues as if everything is SUCCESS. Fix sent to the developer. It will be fixed it in a later release.

### <a name="comm-www-wwwworkbenchaw-novice"></a>WWWworkbenchAW · Novice

WWWworkbenchAW_2.1/Install-WWWWorkbench, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-wb-wangipad-novice"></a>WangiPad · Novice

WangiPad/Install_WangiPad, InstallerLG 7f58a2b. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:WBStartup/WangiPad.info (content 1065 -> 1065 bytes). Earlier finding (InstallerLG d4ad6bc): Cause: (settooltype "DONOTWAIT" "") on an icon that already has a bare DONOTWAIT: Commodore's Installer 43.3 appends a second DONOTWAIT (14 bytes), InstallerLG finds the one there and leaves it. A probe on the rig with a copy of the icon gives the same; a tool type the icon does not have yet, and NAME=value ones, come out alike.

### <a name="util-cdity-warden-novice"></a>Warden · Novice

Warden/Install, InstallerLG 7c4dce4. Both Installers stop at the same point: Warden's requester "Ram Disk: running out of space", from Warden, which the script starts. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-161259-pkg-commodore and 20261210-161644-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="comm-tcp-webftp_demo-novice"></a>WebFTP_DEMO · Novice

Install, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "INet:WebFTP_DEMO" in line 51.".

### <a name="comm-tcp-webvision22a-novice"></a>WebVision22a · Novice

WebVision/Install WebVision, InstallerLG 7c4dce4. Both Installers stop at the same point: the OpenURL Library Preferences editor the script starts, waiting for Save, Use or Cancel. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-003623-pkg-commodore and 20261210-004008-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="comm-bbs-werbemakerv2-novice"></a>WerbemakerV2 · Novice

werbe-maker_Installer, InstallerLG d6bb9f9. Both end alike and leave the same results.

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

### <a name="text-edit-write_4-144-novice"></a>write_4.144 · Novice

WRITE/WRITE.install, InstallerLG 7c4dce4. Commodore's Installer ran the script with line 6: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="mus-play-wsr_tnplug-novice"></a>wsr_tnplug · Novice

Install, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="comm-tcp-wu-ftpd-37-21-novice"></a>wu-ftpd-37.21 · Novice

wu-ftpd/Install_FTPD, InstallerLG 7c4dce4. Both end alike with nothing installed.
