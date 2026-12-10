Notes for the [K](K) table.

### <a name="gfx-fract-kfrac50-syntax"></a>KFrac50 · Syntax

Install_KFracPlus.script line 19: Undefined function, at the top level so always executed at 'dirs'.

### <a name="misc-emu-kvicer1-novice"></a>KVICEr1 · Novice

KVICE/Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the KVICE Resource Installer the script starts, waiting for Check, Download missing or Quit. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-113956-pkg-commodore and 20261210-114138-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="misc-emu-kvicer2-novice"></a>KVICEr2 · Novice

KVICE/Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the KVICE Resource Installer the script starts, waiting for Check, Download missing or Quit. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-114551-pkg-commodore and 20261210-114956-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="misc-emu-kvicer4-novice"></a>KVICEr4 · Novice

KVICE/Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the KVICE Resource Installer the script starts, waiting for Check, Download missing or Quit. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-115411-pkg-commodore and 20261210-115613-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="game-shoot-kens-labyrinth-novice"></a>Kens-Labyrinth · Novice

Kens-Labyrinth/Install, InstallerLG 570290d. Both end alike and leave the same results.

### <a name="biz-dbase-kingfisher226-novice"></a>KingFisher226 · Novice

KingFisher-Distribution/Install-KingFisher, InstallerLG 570290d. Both end alike and leave the same results.

### <a name="biz-dbase-kingfisher2db-novice"></a>KingFisher2db · Novice

KingFisher-Distribution/Install-KingFisher, InstallerLG 570290d. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.".

### <a name="biz-dbase-kingfisher2ex-novice"></a>KingFisher2ex · Novice

KingFisher-Distribution/Install-KingFisher, InstallerLG 570290d. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.".

### <a name="game-think-klondikeiii_1-novice"></a>KlondikeIII_1 · Novice

Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "REKO01:" in line 47.".

### <a name="comm-irc-kuangeleven3gm-novice"></a>KuangEleven3Gm · Novice

Kuang Eleven 3/Install Kuang Eleven, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="util-cdity-kcx25a_ok-novice"></a>kcx25a_ok · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Utilities/KCXPrinter.info (content 986 -> 982 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="game-jump-keen4-novice"></a>keen4 · Novice

keen4-amiga/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="misc-misc-keno-belge-novice"></a>keno-belge · Novice

Install.KENO, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed Work:KENO-DEMO-BELGE/bulletin/bul1 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/bul3 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/bul5 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/me28 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/mp1 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/mp2 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/mp20 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/mp3 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/mp4 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/mp5 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/ta12 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/tc4 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/te3 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/bulletin/xp1 (protection ----rwed -> ---arwed); changed Work:KENO-DEMO-BELGE/config/config.keno (protection ----rwed -> ---arwed). Cause: the script unpacks its archives into RAM:KENO with LHEX and copies them with (copyfiles (all)); InstallerLG's copyfiles keeps the source's archive bit, which Commodore's clears on the copy (see keno-francais). Counted as PASS (the user's decision, 2026-12-09).

### <a name="misc-misc-keno-francais-novice"></a>keno-francais · Novice

Install.KENO, InstallerLG d4ad6bc (rerun after a rig stall). Both install the same 42 entries in Work:KENO-DEMO-FRANCAIS; 7 differ in one protection bit. The script unpacks PROGA.lha into RAM:KENO with (run "LHEX -fwram:KENO x PROGA.lha") and copies that with (copyfiles (source "ram:KENO") (dest destination) (all)). In PROGA.lha, fond-bull and bulletin/mp1, mp2, mp3, mp4, mp5 and mp20 have the archive bit set (protection byte 0x10, FIBF_ARCHIVE). Commodore's Installer 43.3 writes those copies as ----rwed; InstallerLG writes ---arwed. Cause: InstallerLG's copyfiles keeps the source's archive bit, which Commodore's clears on the copy. Counted as PASS (the user's decision, 2026-12-08).

### <a name="disk-cdrom-kl3up-novice"></a>kl3up · Novice

klondike_update/Klondike_Update_Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 18.".

### <a name="mus-play-klystrack_tnplug-novice"></a>klystrack_tnplug · Novice

TuneNet is not installed, so the askdir default is the relative "Plugins": both Installers create Plugins in the package's drawer and copy TN_Klystrack.tnplug there; same results (the rig compares the package drawer too).

### <a name="comm-irc-ksmed-novice"></a>ksmED · Novice

ksmED/Install_ksmED, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-patch-kulthd-novice"></a>kulthd · Novice

Kult/Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".
