Notes for the [K](K) table.

### <a name="game-role-kc1-0-novice"></a>KC1.0 · Novice

KC1.0/Instaluj KC, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="game-role-kc1-0-average"></a>KC1.0 · Average

KC1.0/Instaluj KC, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-role-kc1-0-expert"></a>KC1.0 · Expert

KC1.0/Instaluj KC, InstallerLG d108431. Both end alike with nothing installed.

### <a name="game-role-kc1-0-update"></a>KC1.0 · Update

KC1.0/Instaluj KC, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-role-kc1-0-pretend"></a>KC1.0 · Pretend

KC1.0/Instaluj KC, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: File or drawer "" doesn't exist in line 19.".

### <a name="game-role-kc-novice"></a>KC · Novice

KC/Instaluj KC, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "KC/KC" in line 16.".

### <a name="game-role-kc-expert"></a>KC · Expert

KC/Instaluj KC, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "KC/KC" in line 16.".

### <a name="game-role-kc-update"></a>KC · Update

KC/Instaluj KC, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "KC/KC" in line 16.".

### <a name="game-role-kc-pretend"></a>KC · Pretend

KC/Instaluj KC, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: File or drawer "" doesn't exist in line 19.".

### <a name="ftp-funet-fi-pub-amiga-fish-801-900-ff885-kcommodity-explorative"></a>KCommodity-ff885 · Explorative

KCommodity/Install, InstallerLG 1cb8f13. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-kfcdprov25-novice"></a>KFCDProV25 · Novice

KFCDProV2.5/KFCDPro_Installer, InstallerLG de3896e. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:Dokumente (dir ----rwed); only in B System:Dokumente/KFCDPro.GUIDE (37485 bytes ----rwed); only in B System:Dokumente/KFCDPro.GUIDE.info (1419 bytes ----rwed). Cause: line 234 copies the guide with (dest "Sys:Dokumente/"), a drawer that does not exist, and (optional "nofail" "askuser"). Commodore's Installer 43.3 does not create it and skips the copy; InstallerLG creates the drawer and copies the guide. Counted as PASS: InstallerLG does the right thing here, as for Gallery and DataM_II (the user's decision, 2026-12-12).

### <a name="comm-bbs-kfcdprov25-average"></a>KFCDProV25 · Average

KFCDProV2.5/KFCDPro_Installer, InstallerLG d20775f. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): only in B System:Dokumente (dir ----rwed); only in B System:Dokumente/KFCDPro.GUIDE (37485 bytes ----rwed); only in B System:Dokumente/KFCDPro.GUIDE.info (1419 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-bbs-kfcdprov25-expert"></a>KFCDProV25 · Expert

KFCDProV2.5/KFCDPro_Installer, InstallerLG d108431. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): only in B System:Dokumente (dir ----rwed); only in B System:Dokumente/KFCDPro.GUIDE (37485 bytes ----rwed); only in B System:Dokumente/KFCDPro.GUIDE.info (1419 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-bbs-kfcdprov25-explorative"></a>KFCDProV25 · Explorative

KFCDProV2.5/KFCDPro_Installer, InstallerLG 1cb8f13. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): only in B System:Dokumente (dir ----rwed); only in B System:Dokumente/KFCDPro.GUIDE (37485 bytes ----rwed); only in B System:Dokumente/KFCDPro.GUIDE.info (1419 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-bbs-kfcdprov25-update"></a>KFCDProV25 · Update

KFCDProV2.5/KFCDPro_Installer, InstallerLG 4f89436. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): only in B System:Dokumente (dir ----rwed); only in B System:Dokumente/KFCDPro.GUIDE (37485 bytes ----rwed); only in B System:Dokumente/KFCDPro.GUIDE.info (1419 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-bbs-kfcdprov25-pretend"></a>KFCDProV25 · Pretend

KFCDProV2.5/KFCDPro_Installer, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="gfx-fract-kfrac50-syntax"></a>KFrac50 · Syntax

Install_KFracPlus.script line 19: (dirs) stands at the top level, outside the (copyfiles) it belongs to, which is closed before it, so it is a call of an unknown function, always executed. Commodore's Installer 44.10 stops there too when run ("Executing non-function in line 19", the test machine). Neither installer can run the script; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-14).

### <a name="gfx-fract-kfrac50-novice"></a>KFrac50 · Novice

KFracPlus/Install_KFracPlus.script, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 19.".

### <a name="gfx-fract-kfrac50-explorative"></a>KFrac50 · Explorative

KFracPlus/Install_KFracPlus.script, InstallerLG 1cb8f13. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 19.".

### <a name="gfx-fract-kfrac50-update"></a>KFrac50 · Update

KFracPlus/Install_KFracPlus.script, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 19.".

### <a name="gfx-fract-kfrac50-pretend"></a>KFrac50 · Pretend

KFracPlus/Install_KFracPlus.script, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 19.".

### <a name="game-wb-krsnake-novice"></a>KRSNAke · Novice

KRSNAke/Install KRSNAke, InstallerLG 75ed5d2. Both end alike and leave the same results.

### <a name="game-wb-krsnake-expert"></a>KRSNAke · Expert

KRSNAke/Install KRSNAke, InstallerLG d108431. Both end alike and leave the same results.

### <a name="game-wb-krsnake-explorative"></a>KRSNAke · Explorative

KRSNAke/Install KRSNAke, InstallerLG 1cb8f13. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Languages/kewl.language" in line 130.". The rig cancelled the request for volume "DOpus5" in Commodore's run.

### <a name="game-wb-krsnake-update"></a>KRSNAke · Update

KRSNAke/Install KRSNAke, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "DOpus5" in Commodore's run.

### <a name="game-wb-krsnake-pretend"></a>KRSNAke · Pretend

KRSNAke/Install KRSNAke, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "DOpus5" in Commodore's run.

### <a name="misc-emu-kvicer1-update"></a>KVICEr1 · Update

KVICE/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-kvicer1-pretend"></a>KVICEr1 · Pretend

KVICE/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-kvicer2-update"></a>KVICEr2 · Update

KVICE/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-kvicer2-pretend"></a>KVICEr2 · Pretend

KVICE/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-kvicer4-update"></a>KVICEr4 · Update

KVICE/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-kvicer4-pretend"></a>KVICEr4 · Pretend

KVICE/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-kviceitacat-update"></a>KViceItaCat · Update

KViceItaCat/Install_KViceItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-kviceitacat-pretend"></a>KViceItaCat · Pretend

KViceItaCat/Install_KViceItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-keepalive-pretend"></a>KeepAlive · Pretend

KeepAlive/Install_KeepAlive, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-shoot-kens-labyrinth-novice"></a>Kens-Labyrinth · Novice

Kens-Labyrinth/Install, InstallerLG 570290d. Both end alike and leave the same results.

### <a name="game-shoot-kens-labyrinth-update"></a>Kens-Labyrinth · Update

Kens-Labyrinth/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-shoot-kens-labyrinth-pretend"></a>Kens-Labyrinth · Pretend

Kens-Labyrinth/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-boot-keyreq-pretend"></a>KeyReq · Pretend

KeyReq/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-kgserver-update"></a>KgServer · Update

Install_Istar, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-kgserver-pretend"></a>KgServer · Pretend

Install_Istar, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="text-edit-kickdown-explorative"></a>Kickdown · Explorative

Kickdown/Install, InstallerLG 1cb8f13. Both end alike with nothing installed.

### <a name="text-edit-kickdown-update"></a>Kickdown · Update

Kickdown/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="text-edit-kickdown-pretend"></a>Kickdown · Pretend

Kickdown/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-www-kidhtml1_26-update"></a>KidHTML1_26 · Update

KidHTML/Install_KidHTML, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-www-kidhtml1_26-pretend"></a>KidHTML1_26 · Pretend

KidHTML/Install_KidHTML, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="biz-dbase-kingfisher226-novice"></a>KingFisher226 · Novice

KingFisher-Distribution/Install-KingFisher, InstallerLG 570290d. Both end alike and leave the same results.

### <a name="biz-dbase-kingfisher226-average"></a>KingFisher226 · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait at the script's question whether to convert the guide (WrapGuide, Skip it, Abort), with no default the rig presses, and the same files on disk.

### <a name="biz-dbase-kingfisher226-expert"></a>KingFisher226 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait at the script's question whether to run WrapGuide on the guide, with nothing written.

### <a name="biz-dbase-kingfisher226-explorative"></a>KingFisher226 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait at the page offering to run WrapGuide on the documentation or skip it, whose buttons the rig doesn't press; no change on disk.

### <a name="biz-dbase-kingfisher226-update"></a>KingFisher226 · Update

KingFisher-Distribution/Install-KingFisher, InstallerLG 4f89436. Both end alike and leave the same results. The rig cancelled the request for volume "KF2-Inst-1" in both runs.

### <a name="biz-dbase-kingfisher226-pretend"></a>KingFisher226 · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait at the script's question whether to rewrap the guide (WrapGuide or SKIP IT), whose buttons the rig has no picture of, with nothing written.

### <a name="biz-dbase-kingfisher2db-novice"></a>KingFisher2db · Novice

KingFisher-Distribution/Install-KingFisher, InstallerLG 570290d. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.".

### <a name="biz-dbase-kingfisher2db-average"></a>KingFisher2db · Average

KingFisher-Distribution/Install-KingFisher, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.".

### <a name="biz-dbase-kingfisher2db-expert"></a>KingFisher2db · Expert

KingFisher-Distribution/Install-KingFisher, InstallerLG d108431. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.".

### <a name="biz-dbase-kingfisher2db-explorative"></a>KingFisher2db · Explorative

KingFisher-Distribution/Install-KingFisher, InstallerLG 1cb8f13. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.". The rig cancelled the request for volume "KF2-Inst-1" in both runs.

### <a name="biz-dbase-kingfisher2db-update"></a>KingFisher2db · Update

KingFisher-Distribution/Install-KingFisher, InstallerLG 4f89436. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.". The rig cancelled the request for volume "KF2-Inst-1" in both runs.

### <a name="biz-dbase-kingfisher2db-pretend"></a>KingFisher2db · Pretend

KingFisher-Distribution/Install-KingFisher, InstallerLG 4f89436. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.". The rig cancelled the request for volume "KF2-Inst-1" in both runs.

### <a name="biz-dbase-kingfisher2ex-novice"></a>KingFisher2ex · Novice

KingFisher-Distribution/Install-KingFisher, InstallerLG 570290d. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.".

### <a name="biz-dbase-kingfisher2ex-average"></a>KingFisher2ex · Average

KingFisher-Distribution/Install-KingFisher, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.".

### <a name="biz-dbase-kingfisher2ex-expert"></a>KingFisher2ex · Expert

KingFisher-Distribution/Install-KingFisher, InstallerLG d108431. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.".

### <a name="biz-dbase-kingfisher2ex-explorative"></a>KingFisher2ex · Explorative

KingFisher-Distribution/Install-KingFisher, InstallerLG 1cb8f13. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.". The rig cancelled the request for volume "KF2-Inst-1" in both runs.

### <a name="biz-dbase-kingfisher2ex-update"></a>KingFisher2ex · Update

KingFisher-Distribution/Install-KingFisher, InstallerLG 4f89436. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.". The rig cancelled the request for volume "KF2-Inst-1" in both runs.

### <a name="biz-dbase-kingfisher2ex-pretend"></a>KingFisher2ex · Pretend

KingFisher-Distribution/Install-KingFisher, InstallerLG 4f89436. Both end alike and leave the same results. Commodore's log ends with "FOREACH: Can't examine file or drawer "KF2-Inst-1:" in line 316.". The rig cancelled the request for volume "KF2-Inst-1" in both runs.

### <a name="util-libs-klingon-accent-update"></a>Klingon-Accent · Update

klingon-accent/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-think-klondikeiii_1-novice"></a>KlondikeIII_1 · Novice

Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "REKO01:" in line 47.".

### <a name="game-think-klondikeiii_1-average"></a>KlondikeIII_1 · Average

Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "REKO01:" in line 47.".

### <a name="game-think-klondikeiii_1-expert"></a>KlondikeIII_1 · Expert

Install, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "REKO01:" in line 47.".

### <a name="game-think-klondikeiii_1-explorative"></a>KlondikeIII_1 · Explorative

Install, InstallerLG 1cb8f13. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "REKO01:" in line 47.". The rig cancelled the request for volume "REKO01" in both runs.

### <a name="game-think-klondikeiii_1-update"></a>KlondikeIII_1 · Update

Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "REKO01:" in line 47.". The rig cancelled the request for volume "REKO01" in both runs.

### <a name="game-think-klondikeiii_1-pretend"></a>KlondikeIII_1 · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="game-wb-klotz-expert"></a>Klotz · Expert

Klotz/Install, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="game-wb-klotz-update"></a>Klotz · Update

Klotz/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-wb-klotz-pretend"></a>Klotz · Pretend

Klotz/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-kls13762-average"></a>Kls13762 · Average

Install KLS, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-misc-kls13762-expert"></a>Kls13762 · Expert

Install KLS, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-misc-kls13762-update"></a>Kls13762 · Update

Install KLS, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-kls13762-pretend"></a>Kls13762 · Pretend

Install KLS, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-knowledgesvr-average"></a>KnowledgeSvr · Average

Istar/Install_Istar from comm/tcp's archive, InstallerLG ddd9643. Commodore's Installer 44.10 stops at line 52, "CONFIRM: Integer or string argument expected": the first (copyfiles) ends with (confirm expert), and the script never sets a variable named expert (it means the user level). InstallerLG goes on, so only in B are Libs:iff.library, the assigns in S:user-startup and the rest of Work:Istar: 84 lines, the list the user counted as PASS on issue #107, which was written on the dev/misc row because the rig had unpacked this archive for both links (fixed 2026-12-19, rig 0d30909). PASS under the rule for an unset variable where Commodore's Installer wants a value (the user, 2026-12-08 and 2026-12-12; issue #107).

### <a name="comm-tcp-knowledgesvr-expert"></a>KnowledgeSvr · Expert

Istar/Install_Istar from comm/tcp's archive, InstallerLG ddd9643. Commodore's Installer 44.10 stops at line 52, "CONFIRM: Integer or string argument expected": the first (copyfiles) ends with (confirm expert), and the script never sets a variable named expert (it means the user level). InstallerLG goes on, so only in B are Libs:iff.library, the assigns in S:user-startup and the rest of Work:Istar: 84 lines, the list the user counted as PASS on issue #107, which was written on the dev/misc row because the rig had unpacked this archive for both links (fixed 2026-12-19, rig 0d30909). PASS under the rule that carries such a result to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-tcp-knowledgesvr-explorative"></a>KnowledgeSvr · Explorative

Istar/Install_Istar, InstallerLG 1cb8f13. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 52.": line 52 has (confirm expert), and expert is a variable the script never sets. Commodore's Installer 44.10 stops there; InstallerLG takes it as empty and installs (only in B System:Explore/Istar/_svl.html (194 bytes ----rwed); only in B System:Explore/Istar/Docs (dir ----rwed); only in B System:Explore/Istar/Docs.info (2811 bytes ----rwed); only in B System:Explore/Istar/Docs/bugs.html (26617 bytes ----rwed); only in B System:Explore/Istar/Docs/driving.html (31054 bytes ----rwed); only in B System:Explore/Istar/Docs/dyndocs.html (7182 bytes ----rwed); only in B System:Explore/Istar/Docs/history.html (46145 bytes ----rwed); only in B System:Explore/Istar/Docs/index.html (5521 bytes ----rwed); only in B System:Explore/Istar/Docs/inference.html (32444 bytes ----rwed); only in B System:Explore/Istar/Docs/kbs.html (8667 bytes ----rwed); and 74 more). PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="comm-tcp-knowledgesvr-update"></a>KnowledgeSvr · Update

Istar/Install_Istar, InstallerLG 4f89436. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 52.": line 52 has (confirm expert), and expert is a variable the script never sets. Commodore's Installer 44.10 stops there; InstallerLG takes it as empty and installs (only in B System:Libs/iff.library (3160 bytes ----rwed); changed System:S/user-startup (content 896 -> 975 bytes); only in B Work:Istar/_svl.html (194 bytes ----rwed); only in B Work:Istar/Docs (dir ----rwed); only in B Work:Istar/Docs.info (2811 bytes ----rwed); only in B Work:Istar/Docs/bugs.html (26617 bytes ----rwed); only in B Work:Istar/Docs/driving.html (31054 bytes ----rwed); only in B Work:Istar/Docs/dyndocs.html (7182 bytes ----rwed); only in B Work:Istar/Docs/history.html (46145 bytes ----rwed); only in B Work:Istar/Docs/index.html (5521 bytes ----rwed); and 74 more). PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="comm-tcp-knowledgesvr-pretend"></a>KnowledgeSvr · Pretend

Istar/Install_Istar, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 52.".

### <a name="dev-misc-knowledgesvr-average"></a>KnowledgeSvr · Average

Istar/Install_Istar from dev/misc's archive, InstallerLG ddd9643 (uae_test_rig runs 20261219-184858 and 20261219-184926), the same file byte for byte as Istar.lha. Commodore's Installer 44.10 stops at line 52, "CONFIRM: Integer or string argument expected": the first (copyfiles) ends with (confirm expert), and the script never sets a variable named expert (it means the user level). InstallerLG goes on, so only in B are Libs:iff.library, the assigns in S:user-startup and the rest of Work:Istar: the same list, sizes included, as Istar's. Until 2026-12-19 this cell held the run of comm/tcp's archive and the user's decision on it (issue #107), now on the comm/tcp row (rig 0d30909). PASS under the rule for an unset variable where Commodore's Installer wants a value (the user, 2026-12-08 and 2026-12-12; this note by the user's word on issue #135: "2: Yes").

### <a name="dev-misc-knowledgesvr-expert"></a>KnowledgeSvr · Expert

Istar/Install_Istar from dev/misc's archive, InstallerLG ddd9643, the same file byte for byte as Istar.lha. Commodore's Installer 44.10 stops at line 52, "CONFIRM: Integer or string argument expected": the first (copyfiles) ends with (confirm expert), and the script never sets a variable named expert (it means the user level). InstallerLG goes on, so only in B are Libs:iff.library, the assigns in S:user-startup and the rest of Work:Istar: 86 lines, the same list, sizes included, as Istar's. Until 2026-12-19 this row held comm/tcp's archive's results (rig 0d30909). PASS under the rule for an unset variable where Commodore's Installer wants a value (the user, 2026-12-08 and 2026-12-12), as Istar's rows.

### <a name="dev-misc-knowledgesvr-explorative"></a>KnowledgeSvr · Explorative

Istar/Install_Istar, InstallerLG 1cb8f13. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 52.": line 52 has (confirm expert), and expert is a variable the script never sets. Commodore's Installer 44.10 stops there; InstallerLG takes it as empty and installs (only in B System:Explore/Istar/_svl.html (194 bytes ----rwed); only in B System:Explore/Istar/Docs (dir ----rwed); only in B System:Explore/Istar/Docs.info (2811 bytes ----rwed); only in B System:Explore/Istar/Docs/bugs.html (27571 bytes ----rwed); only in B System:Explore/Istar/Docs/driving.html (31052 bytes ----rwed); only in B System:Explore/Istar/Docs/dyndocs.html (7180 bytes ----rwed); only in B System:Explore/Istar/Docs/history.html (48927 bytes ----rwed); only in B System:Explore/Istar/Docs/index.html (5519 bytes ----rwed); only in B System:Explore/Istar/Docs/inference.html (32442 bytes ----rwed); only in B System:Explore/Istar/Docs/kbs.html (8665 bytes ----rwed); and 76 more). PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="dev-misc-knowledgesvr-update"></a>KnowledgeSvr · Update

Istar/Install_Istar, InstallerLG 4f89436. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 52.": line 52 has (confirm expert), and expert is a variable the script never sets. Commodore's Installer 44.10 stops there; InstallerLG takes it as empty and installs (only in B System:Libs/iff.library (3160 bytes ----rwed); changed System:S/user-startup (content 896 -> 975 bytes); only in B Work:Istar/_svl.html (194 bytes ----rwed); only in B Work:Istar/Docs (dir ----rwed); only in B Work:Istar/Docs.info (2811 bytes ----rwed); only in B Work:Istar/Docs/bugs.html (27571 bytes ----rwed); only in B Work:Istar/Docs/driving.html (31052 bytes ----rwed); only in B Work:Istar/Docs/dyndocs.html (7180 bytes ----rwed); only in B Work:Istar/Docs/history.html (48927 bytes ----rwed); only in B Work:Istar/Docs/index.html (5519 bytes ----rwed); and 76 more). PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="dev-misc-knowledgesvr-pretend"></a>KnowledgeSvr · Pretend

Istar/Install_Istar, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "CONFIRM: Integer or string argument expected in line 52.".

### <a name="biz-misc-konto-novice"></a>Konto · Novice

konto/Install, InstallerLG 75ed5d2. Commodore's Installer ran the script with line 6: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="biz-misc-konto-expert"></a>Konto · Expert

konto/Install, InstallerLG d108431. Commodore's Installer ran the script with line 6: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="biz-misc-konto-explorative"></a>Konto · Explorative

konto/Install, InstallerLG 1cb8f13. Commodore's Installer ran the script with line 6: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="biz-misc-konto-update"></a>Konto · Update

konto/Install, InstallerLG 4f89436. Commodore's Installer ran the script with line 6: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="biz-misc-konto-pretend"></a>Konto · Pretend

konto/Install, InstallerLG 4f89436. Commodore's Installer ran the script with line 6: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Line 5 of the script is (set @pretend 0). The rig picked "Pretend" on both options pages: Commodore's Installer 44.10 keeps the dry run, InstallerLG honours the set and installs for real (only in B System:S/KontoStartup (20 bytes ----rwed); only in B Work:konto (dir ----rwed); only in B Work:Konto.info (2802 bytes ----rwed); only in B Work:konto/Install (2522 bytes ----rwed); only in B Work:konto/Install.info (1856 bytes ----rwed); only in B Work:konto/Konto (88672 bytes ----rwed); only in B Work:konto/Konto.Guide (9444 bytes ----rwed); only in B Work:konto/Konto.Guide.info (4232 bytes ----rwed); only in B Work:konto/Konto.info (3252 bytes ----rwed); only in B Work:konto/konto_dat (dir ----rwed); and 1 more). Commodore's log ends with "COPYFILES: Problem with source file/drawer "KontoStartup" in line 101.". PASS under the rule for a script that sets @pretend, which InstallerLG honours (the user, 2026-12-09, quip7e: "No, we shall honour @pretend").

### <a name="comm-irc-kuangeleven3gm-novice"></a>KuangEleven3Gm · Novice

Kuang Eleven 3/Install Kuang Eleven, InstallerLG 45635d4. Both end alike with nothing installed.

### <a name="comm-irc-kuangeleven3gm-average"></a>KuangEleven3Gm · Average

Kuang Eleven 3/Install Kuang Eleven, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="comm-irc-kuangeleven3gm-expert"></a>KuangEleven3Gm · Expert

Kuang Eleven 3/Install Kuang Eleven, InstallerLG d108431. Both end alike with nothing installed.

### <a name="comm-irc-kuangeleven3gm-explorative"></a>KuangEleven3Gm · Explorative

Kuang Eleven 3/Install Kuang Eleven, InstallerLG 1cb8f13. Both end alike with nothing installed.

### <a name="comm-irc-kuangeleven3gm-update"></a>KuangEleven3Gm · Update

Kuang Eleven 3/Install Kuang Eleven, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-irc-kuangeleven3gm-pretend"></a>KuangEleven3Gm · Pretend

Kuang Eleven 3/Install Kuang Eleven, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-kcx25a_ok-novice"></a>kcx25a_ok · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Utilities/KCXPrinter.info (content 986 -> 982 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="util-cdity-kcx25a_ok-explorative"></a>kcx25a_ok · Explorative

KCommodity/Install-KCommodity, InstallerLG 1cb8f13. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="game-jump-keen4-novice"></a>keen4 · Novice

keen4-amiga/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-jump-keen4-average"></a>keen4 · Average

keen4-amiga/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-jump-keen4-expert"></a>keen4 · Expert

keen4-amiga/Install, InstallerLG c4cd559. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-jump-keen4-explorative"></a>keen4 · Explorative

keen4-amiga/Install, InstallerLG 1cb8f13. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-jump-keen4-update"></a>keen4 · Update

keen4-amiga/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-jump-keen4-pretend"></a>keen4 · Pretend

keen4-amiga/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="misc-misc-keno-belge-novice"></a>keno-belge · Novice

Install.KENO, InstallerLG 9493985. Both end alike and leave the same results.

### <a name="misc-misc-keno-belge-average"></a>keno-belge · Average

Install.KENO, InstallerLG d20775f. Both end alike and leave the same results.

### <a name="misc-misc-keno-belge-expert"></a>keno-belge · Expert

Install.KENO, InstallerLG d108431. Both end alike and leave the same results.

### <a name="misc-misc-keno-belge-explorative"></a>keno-belge · Explorative

Install.KENO, InstallerLG 1cb8f13. Both end alike and leave the same results. The rig cancelled the request for volume "KENO-DEMO-BELGE" in both runs.

### <a name="misc-misc-keno-belge-update"></a>keno-belge · Update

Install.KENO, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "KENO-DEMO-BELGE" in both runs.

### <a name="misc-misc-keno-francais-novice"></a>keno-francais · Novice

Install.KENO, InstallerLG 9493985. Both end alike and leave the same results.

### <a name="misc-misc-keno-francais-average"></a>keno-francais · Average

Install.KENO, InstallerLG d20775f. Both end alike and leave the same results.

### <a name="misc-misc-keno-francais-expert"></a>keno-francais · Expert

Install.KENO, InstallerLG d108431. Both end alike and leave the same results.

### <a name="misc-misc-keno-francais-explorative"></a>keno-francais · Explorative

Install.KENO, InstallerLG 1cb8f13. Both end alike and leave the same results. The rig cancelled the request for volume "KENO-DEMO-FRANCAIS" in both runs.

### <a name="misc-misc-keno-francais-update"></a>keno-francais · Update

Install.KENO, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "KENO-DEMO-FRANCAIS" in both runs.

### <a name="util-boot-kesc-pretend"></a>kesc · Pretend

kesc1_273/install/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="disk-cdrom-kl3up-novice"></a>kl3up · Novice

klondike_update/Klondike_Update_Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 18.".

### <a name="disk-cdrom-kl3up-average"></a>kl3up · Average

klondike_update/Klondike_Update_Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 18.".

### <a name="disk-cdrom-kl3up-expert"></a>kl3up · Expert

klondike_update/Klondike_Update_Install, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 18.".

### <a name="disk-cdrom-kl3up-explorative"></a>kl3up · Explorative

klondike_update/Klondike_Update_Install, InstallerLG 1cb8f13. Both end alike with nothing installed.

### <a name="disk-cdrom-kl3up-update"></a>kl3up · Update

klondike_update/Klondike_Update_Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 18.". The rig cancelled the request for volume "Klondike" in both runs.

### <a name="disk-cdrom-kl3up-pretend"></a>kl3up · Pretend

klondike_update/Klondike_Update_Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-think-klondikeadpt25-novice"></a>klondikeadpt25 · Novice

Klondike_ADPTools_v2.5/Install/Install_Klondike_ADPTools, InstallerLG 43e727d. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-think-klondikeadpt25-average"></a>klondikeadpt25 · Average

Klondike_ADPTools_v2.5/Install/Install_Klondike_ADPTools, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-think-klondikeadpt25-expert"></a>klondikeadpt25 · Expert

Klondike_ADPTools_v2.5/Install/Install_Klondike_ADPTools, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-think-klondikeadpt25-explorative"></a>klondikeadpt25 · Explorative

Klondike_ADPTools_v2.5/Install/Install_Klondike_ADPTools, InstallerLG 1cb8f13. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-think-klondikeadpt25-update"></a>klondikeadpt25 · Update

Klondike_ADPTools_v2.5/Install/Install_Klondike_ADPTools, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-think-klondikeadpt25-pretend"></a>klondikeadpt25 · Pretend

Klondike_ADPTools_v2.5/Install/Install_Klondike_ADPTools, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-think-klondikeprefs-novice"></a>klondikeprefs · Novice

KlondikePrefs_v1.0/Install/Install_KlondikePrefs, InstallerLG 43e727d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "KlondikePrefs" in line 97.".

### <a name="game-think-klondikeprefs-average"></a>klondikeprefs · Average

KlondikePrefs_v1.0/Install/Install_KlondikePrefs, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "KlondikePrefs" in line 97.".

### <a name="game-think-klondikeprefs-expert"></a>klondikeprefs · Expert

KlondikePrefs_v1.0/Install/Install_KlondikePrefs, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "KlondikePrefs" in line 97.".

### <a name="game-think-klondikeprefs-explorative"></a>klondikeprefs · Explorative

KlondikePrefs_v1.0/Install/Install_KlondikePrefs, InstallerLG 1cb8f13. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "KlondikePrefs" in line 97.".

### <a name="game-think-klondikeprefs-update"></a>klondikeprefs · Update

KlondikePrefs_v1.0/Install/Install_KlondikePrefs, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "KlondikePrefs" in line 97.".

### <a name="game-think-klondikeprefs-pretend"></a>klondikeprefs · Pretend

KlondikePrefs_v1.0/Install/Install_KlondikePrefs, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "//EnvArc/MUI" in line 117.".

### <a name="mus-play-klystrack_tnplug-novice"></a>klystrack_tnplug · Novice

TuneNet is not installed, so the askdir default is the relative "Plugins": both Installers create Plugins in the package's drawer and copy TN_Klystrack.tnplug there; same results (the rig compares the package drawer too).

### <a name="mus-play-klystrack_tnplug-average"></a>klystrack_tnplug · Average

Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="mus-play-klystrack_tnplug-expert"></a>klystrack_tnplug · Expert

Install, InstallerLG d108431. Both end alike with nothing installed.

### <a name="mus-play-klystrack_tnplug-explorative"></a>klystrack_tnplug · Explorative

Install, InstallerLG 1cb8f13. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "TN_Klystrack.tnplug" in line 12.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/TN_Klystrack.tnplug (71604 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="mus-play-klystrack_tnplug-update"></a>klystrack_tnplug · Update

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="mus-play-klystrack_tnplug-pretend"></a>klystrack_tnplug · Pretend

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-ums-kms20-novice"></a>kms20 · Novice

KMS/KMS-Install, InstallerLG 43e727d. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info; System:KMS/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed); only in A System:KMS/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-ums-kms20-expert"></a>kms20 · Expert

KMS/KMS-Install, InstallerLG d108431. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info; System:KMS/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed); only in A System:KMS/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-ums-kms20-explorative"></a>kms20 · Explorative

KMS/KMS-Install, InstallerLG 1cb8f13. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Explore/.info; System:Explore/KMS/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Explore/.info (2811 bytes ----rwed); only in A System:Explore/KMS/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-ums-kms20-update"></a>kms20 · Update

KMS/KMS-Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-ums-kms20-pretend"></a>kms20 · Pretend

KMS/KMS-Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-irc-ksmed-novice"></a>ksmED · Novice

ksmED/Install_ksmED, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-irc-ksmed-average"></a>ksmED · Average

ksmED/Install_ksmED, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-irc-ksmed-expert"></a>ksmED · Expert

ksmED/Install_ksmED, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-irc-ksmed-explorative"></a>ksmED · Explorative

ksmED/Install_ksmED, InstallerLG 1cb8f13. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "Miami" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-irc-ksmed-update"></a>ksmED · Update

ksmED/Install_ksmED, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "Miami" and volume "AmIRC" in Commodore's run; for volume "AmIRC" in InstallerLG's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-irc-ksmed-pretend"></a>ksmED · Pretend

ksmED/Install_ksmED, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "Miami" and volume "AmIRC" in Commodore's run; for volume "AmIRC" in InstallerLG's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-patch-kulthd-novice"></a>kulthd · Novice

Kult/Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-patch-kulthd-average"></a>kulthd · Average

Kult/Install, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-patch-kulthd-expert"></a>kulthd · Expert

Kult/Install, InstallerLG d108431. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-patch-kulthd-explorative"></a>kulthd · Explorative

Kult/Install, InstallerLG 1cb8f13. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-patch-kulthd-update"></a>kulthd · Update

Kult/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-patch-kulthd-pretend"></a>kulthd · Pretend

Kult/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.
