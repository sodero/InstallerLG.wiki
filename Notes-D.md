Notes for the [D](D) table.

### <a name="d-access-v2-0-novice"></a>D-Access v2.0 · Novice

INSTALL, InstallerLG e0927c1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="d-access-v2-0-average"></a>D-Access v2.0 · Average

INSTALL, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="d-access-v2-0-expert"></a>D-Access v2.0 · Expert

INSTALL, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="d-access-v2-0-explorative"></a>D-Access v2.0 · Explorative

INSTALL, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="d-access-v2-0-update"></a>D-Access v2.0 · Update

INSTALL, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "BBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="d-access-v2-0-pretend"></a>D-Access v2.0 · Pretend

INSTALL, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "BBS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="misc-sci-da3demo-update"></a>DA3Demo · Update

DA3Demo/Installation/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-sci-da3demo-pretend"></a>DA3Demo · Pretend

DA3Demo/Installation/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-damap-dt-expert"></a>DAMAP-DT · Expert

DAMAP-DT/Install, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Classes/DataTypes/damap.datatype (4192 bytes ----rwed). Cause: 44.10's (copylib) skips damap.datatype 43.1, its RomTag at 3956 and $VER at 4000 of 4192 bytes, after the code; InstallerLG installs it. Counted as PASS (issue #83: "PASS with a note."; issue #121).

### <a name="util-dtype-damap-dt-update"></a>DAMAP-DT · Update

DAMAP-DT/Install, InstallerLG 94b9733. The differences are the ones of the Expert cell, the same files the same way, and that cell is PASS by the user's decision (see its note): only in B System:Classes/DataTypes/damap.datatype (4192 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-dtype-damap-dt-pretend"></a>DAMAP-DT · Pretend

DAMAP-DT/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-misc-daplayeritacat-update"></a>DAPlayerItaCat · Update

DAPlayerItaCat/Install_DAPlayerItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-misc-daplayeritacat-pretend"></a>DAPlayerItaCat · Pretend

DAPlayerItaCat/Install_DAPlayerItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-sci-dalmanac_exe-explorative"></a>DAlmanac_Exe · Explorative

Install_DigitalAlmanac/Installation/Install, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B pkg:Install_DigitalAlmanac/Installation/Hale-Bopp-Fix (1832 bytes ----rwed); only in B pkg:Install_DigitalAlmanac/Installation/Hale-Bopp-Fix.info (3678 bytes ----rwed); only in B pkg:Install_DigitalAlmanac/Installation/Hale-Bopp-Flight (1832 bytes ----rwed); only in B pkg:Install_DigitalAlmanac/Installation/Hale-Bopp-Flight.info (3678 bytes ----rwed); only in B pkg:Install_DigitalAlmanac/Installation/LunarEclipse1997 (1824 bytes ----rwed); only in B pkg:Install_DigitalAlmanac/Installation/LunarEclipse1997.info (3678 bytes ----rwed); only in B pkg:Install_DigitalAlmanac/Installation/ngcnames.data (965 bytes ----rwed); only in B pkg:Install_DigitalAlmanac/Installation/orbit.data (519 bytes ----rwed); only in B pkg:Install_DigitalAlmanac/Installation/place.data (6631 bytes ----rwed); only in B pkg:Install_DigitalAlmanac/Installation/SolarEclipse1999 (1824 bytes ----rwed); and 3 more. Commodore's log ends with "DEST: String argument expected in line 360.". Cause: the Explorative seed's options skip the part that sets the destination drawers (they are set only with the program itself), so the next copies have an unset (dest). Commodore's Installer 44.10 stops at the first (line 360); InstallerLG takes it as empty and copies the projects and the rest into the current drawer, the package's own Installation drawer (the "pkg:" files above). Counted as PASS: InstallerLG goes on past the unset value, as the unset-variable rule has it, here into the current drawer (the user's decision on issue #168, 2026-12-20).

### <a name="misc-sci-dalmanac_exe-update"></a>DAlmanac_Exe · Update

Install_DigitalAlmanac/Installation/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-sci-dalmanac_exe-pretend"></a>DAlmanac_Exe · Pretend

Install_DigitalAlmanac/Installation/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-cdrom-darc16-update"></a>DArc16 · Update

DArc_v16/Installer-Skript, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="driver-input-dcekeyfix-average"></a>DCEKeyFix · Average

README isn't shown. Only images are supported by (showmedia)

### <a name="driver-input-dcekeyfix-update"></a>DCEKeyFix · Update

DCE-Keyfix-Install/DCEKeyFix-Install, InstallerLG 6945ed4. Both end alike with nothing installed.

### <a name="driver-input-dcekeyfix-pretend"></a>DCEKeyFix · Pretend

DCE-Keyfix-Install/DCEKeyFix-Install, InstallerLG 6945ed4. Both end alike with nothing installed.

### <a name="comm-bbs-dcn_ms10-novice"></a>DCN_MS10 · Novice

dcn!msgscan/INSTALL, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-dcn_ms10-average"></a>DCN_MS10 · Average

dcn!msgscan/INSTALL, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-bbs-dcn_ms10-expert"></a>DCN_MS10 · Expert

dcn!msgscan/INSTALL, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-dcn_ms10-explorative"></a>DCN_MS10 · Explorative

dcn!msgscan/INSTALL, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "FAME" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-dcn_ms10-update"></a>DCN_MS10 · Update

dcn!msgscan/INSTALL, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "FAME" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-dcn_ms10-pretend"></a>DCN_MS10 · Pretend

dcn!msgscan/INSTALL, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "FAME" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-dcsxc100-novice"></a>DCSXC100 · Novice

Both stop at the same point with the same files (apart from the case of some icon names, which the rig does not count: Dev.Guide.info and Dev.GUIDE.info). During the copy a program the script runs asks "Enter your alias/handle" in a string requester, which the rig does not answer, in both Installers alike, until the run times out (100 s).

### <a name="comm-bbs-dcsxc100-average"></a>DCSXC100 · Average

Both time out at the same point: the program the script runs asks for the SysOp's alias while the script copies its files. The only differences are icons for (copyfiles) destinations (Commodore's Installer writes System:Devs/.info and System:Libs/.info) and icon name case. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="comm-bbs-dcsxc100-expert"></a>DCSXC100 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13). Both Installers wait while a program the script runs asks for the alias; the other differences are a nameless .info in System:Devs and System:Libs that only Commodore's Installer leaves, and two icon names that differ only in case (a known difference, the user, 2026-12-08). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14). Commodore's run is 20261224-073610-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="comm-bbs-dcsxc100-explorative"></a>DCSXC100 · Explorative

Both time out at the same point: the program the script runs asks for the SysOp's alias. Commodore's window shows the script's last message with its buttons ghosted, InstallerLG's still the copy page. The only differences are icons for (copyfiles) destinations (Commodore's Installer writes System:Devs/.info and System:Libs/.info) and icon name case. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="comm-bbs-dcsxc100-pretend"></a>DCSXC100 · Pretend

SX/SX_Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dctv-v1-1b-novice"></a>DCTV v1.1b · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed Work:DCTV/DCTV.info (content 1158 -> 1154 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="dctv-v1-1b-update"></a>DCTV v1.1b · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dctv-v1-1b-pretend"></a>DCTV v1.1b · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dctv-v1-1c-novice"></a>DCTV v1.1c · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed Work:DCTV/DCTV.info (content 1158 -> 1154 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="dctv-v1-1c-update"></a>DCTV v1.1c · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dctv-v1-1c-pretend"></a>DCTV v1.1c · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-tcp-dctelnet-explorative"></a>DCTelnet · Explorative

DCTelnet/Install_DCTelnet, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DCTelnet" in line 69.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/ibmcon.device (11040 bytes ----rwed); only in B System:Fonts/ANSEY (dir ----rwed); only in B System:Fonts/ANSEY.font (264 bytes ----rwed); only in B System:Fonts/ANSEY/8 (2744 bytes ----rwed); only in B System:Fonts/HyperANSI (dir ----rwed); only in B System:Fonts/HyperANSI.font (264 bytes ----rwed); only in B System:Fonts/HyperANSI/8 (3240 bytes ----rwed); only in B System:Fonts/IBM (dir ----rwed); only in B System:Fonts/IBM.font (524 bytes ----rwed); only in B System:Fonts/IBM/11 (4000 bytes ----rwed); and 49 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-dctelnet-pretend"></a>DCTelnet · Pretend

DCTelnet/Install_DCTelnet, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-dcupdate1-2-novice"></a>DCUpdate1.2 · Novice

DC-Update/Update-DC, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="game-misc-dcupdate1-2-average"></a>DCUpdate1.2 · Average

DC-Update/Update-DC, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-misc-dcupdate1-2-expert"></a>DCUpdate1.2 · Expert

DC-Update/Update-DC, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-misc-dcupdate1-2-explorative"></a>DCUpdate1.2 · Explorative

DC-Update/Update-DC, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="game-misc-dcupdate1-2-update"></a>DCUpdate1.2 · Update

DC-Update/Update-DC, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-dcupdate1-2-pretend"></a>DCUpdate1.2 · Pretend

DC-Update/Update-DC, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-bbs-dd100b3-update"></a>DD100B3 · Update

InstallDD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-bbs-dd100b3-pretend"></a>DD100B3 · Pretend

InstallDD, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "DayDream" in both runs.

### <a name="comm-misc-ddaemonkey-novice"></a>DDaemonKey · Novice

DDaemon_Reg241/Install_Keyfile, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-misc-ddaemonkey-average"></a>DDaemonKey · Average

DDaemon_Reg241/Install_Keyfile, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-misc-ddaemonkey-expert"></a>DDaemonKey · Expert

DDaemon_Reg241/Install_Keyfile, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-misc-ddaemonkey-explorative"></a>DDaemonKey · Explorative

DDaemon_Reg241/Install_Keyfile, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-ddaemonkey-update"></a>DDaemonKey · Update

DDaemon_Reg241/Install_Keyfile, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-ddaemonkey-pretend"></a>DDaemonKey · Pretend

DDaemon_Reg241/Install_Keyfile, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-shoot-df2_install-novice"></a>DF2_Install · Novice

df2_install/Install, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Gamedata/Resource" in line 139.".

### <a name="game-shoot-df2_install-update"></a>DF2_Install · Update

df2_install/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Gamedata/Resource" in line 139.".

### <a name="game-shoot-df2_install-pretend"></a>DF2_Install · Pretend

df2_install/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Gamedata/Resource" in line 139.".

### <a name="ftp-funet-fi-pub-amiga-fish-801-900-ff874-dfa-novice"></a>DFA-ff874 · Novice

DFA/Install-DFA, InstallerLG 43e727d. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:S/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:S/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="ftp-funet-fi-pub-amiga-fish-801-900-ff874-dfa-average"></a>DFA-ff874 · Average

DFA/Install-DFA, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:S/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:S/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="ftp-funet-fi-pub-amiga-fish-801-900-ff874-dfa-expert"></a>DFA-ff874 · Expert

DFA/Install-DFA, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:S/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:S/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="ftp-funet-fi-pub-amiga-fish-801-900-ff874-dfa-update"></a>DFA-ff874 · Update

DFA/Install-DFA, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-801-900-ff874-dfa-pretend"></a>DFA-ff874 · Pretend

DFA/Install-DFA, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dfaddress-v2-104-update"></a>DFAddress v2.104 · Update

Install-DFA, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "RAM:DFA" in line 421.".

### <a name="dfaddress-v2-104-pretend"></a>DFAddress v2.104 · Pretend

Install-DFA, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "RAM:DFA" in line 421.".

### <a name="dms-intuition-interface-v1-0-novice"></a>DMS Intuition Interface v1.0 · Novice

Install, InstallerLG e0927c1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DMSII/DMSII" in line 85.".

### <a name="dms-intuition-interface-v1-0-average"></a>DMS Intuition Interface v1.0 · Average

Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="dms-intuition-interface-v1-0-expert"></a>DMS Intuition Interface v1.0 · Expert

Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DMSII/DMSII" in line 85.".

### <a name="dms-intuition-interface-v1-0-explorative"></a>DMS Intuition Interface v1.0 · Explorative

Install, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="dms-intuition-interface-v1-0-update"></a>DMS Intuition Interface v1.0 · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DMSII/DMSII" in line 85.".

### <a name="dms-intuition-interface-v1-0-pretend"></a>DMS Intuition Interface v1.0 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DMSII/DMSII" in line 85.".

### <a name="dosbox_aga_074010-average"></a>DOSBox_AGA_074010 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074010-expert"></a>DOSBox_AGA_074010 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074010-explorative"></a>DOSBox_AGA_074010 · Explorative

DOSBox/AHI/Install AHI, InstallerLG ce697ad. The script copies into Work:Catalogs, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't create directory "Work:Catalogs/Svenska" in line 1433.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Catalogs (dir ----rwed); only in B Work:Catalogs/Svenska (dir ----rwed); only in B Work:Catalogs/Svenska/ahi.catalog (732 bytes ----rwed); only in B Work:Catalogs/Svenska/ahiprefs.catalog (1490 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="dosbox_aga_074010-update"></a>DOSBox_AGA_074010 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_aga_074010-pretend"></a>DOSBox_AGA_074010 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_aga_074011-average"></a>DOSBox_AGA_074011 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074011-expert"></a>DOSBox_AGA_074011 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074011-explorative"></a>DOSBox_AGA_074011 · Explorative

DOSBox/AHI/Install AHI, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Explore/Catalogs (dir ----rwed); only in B System:Explore/Catalogs/Svenska (dir ----rwed); only in B System:Explore/Catalogs/Svenska/ahi.catalog (732 bytes ----rwed); only in B System:Explore/Catalogs/Svenska/ahiprefs.catalog (1490 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't create directory "System:Explore/Catalogs/Svenska" in line 1433.". Cause, two of the user's rules. The Explorative seed answered the catalogs' drawer with System:Explore, so the Swedish catalogs go to System:Explore/Catalogs/Svenska, two levels that do not exist. Commodore's Installer 44.10 cannot create them and stops (line 1433); InstallerLG makes them and installs the two catalogs: PASS under the rule for a destination drawer that Commodore's Installer cannot make or copy into and InstallerLG makes (the user, 2026-12-07 and 2026-12-13). Work:.info only in A is the icon Commodore's Installer writes for a (copyfiles) destination on a volume, a file named .info; InstallerLG gives a volume none: counted as PASS, a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074011-update"></a>DOSBox_AGA_074011 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_aga_074011-pretend"></a>DOSBox_AGA_074011 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_aga_074012-average"></a>DOSBox_AGA_074012 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074012-expert"></a>DOSBox_AGA_074012 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074012-update"></a>DOSBox_AGA_074012 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_aga_074012-pretend"></a>DOSBox_AGA_074012 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_aga_074013-average"></a>DOSBox_AGA_074013 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074013-expert"></a>DOSBox_AGA_074013 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074013-explorative"></a>DOSBox_AGA_074013 · Explorative

DOSBox/AHI/Install AHI, InstallerLG ce697ad. The script copies into System:Explore/Catalogs, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't create directory "System:Explore/Catalogs/Svenska" in line 1433.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Explore/Catalogs (dir ----rwed); only in B System:Explore/Catalogs/Svenska (dir ----rwed); only in B System:Explore/Catalogs/Svenska/ahi.catalog (732 bytes ----rwed); only in B System:Explore/Catalogs/Svenska/ahiprefs.catalog (1490 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="dosbox_aga_074013-update"></a>DOSBox_AGA_074013 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_aga_074013-pretend"></a>DOSBox_AGA_074013 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_aga_074014-average"></a>DOSBox_AGA_074014 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074014-expert"></a>DOSBox_AGA_074014 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_aga_074014-explorative"></a>DOSBox_AGA_074014 · Explorative

DOSBox/AHI/Install AHI, InstallerLG ce697ad. The script copies into System:Explore/Catalogs, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't create directory "System:Explore/Catalogs/Svenska" in line 1433.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Explore/Catalogs (dir ----rwed); only in B System:Explore/Catalogs/Svenska (dir ----rwed); only in B System:Explore/Catalogs/Svenska/ahi.catalog (732 bytes ----rwed); only in B System:Explore/Catalogs/Svenska/ahiprefs.catalog (1490 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="dosbox_aga_074014-update"></a>DOSBox_AGA_074014 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_aga_074014-pretend"></a>DOSBox_AGA_074014 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074009-average"></a>DOSBox_RTG_074009 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074009-expert"></a>DOSBox_RTG_074009 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074009-explorative"></a>DOSBox_RTG_074009 · Explorative

DOSBox/AHI/Install AHI, InstallerLG ce697ad. The script copies into System:Explore/Catalogs, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't create directory "System:Explore/Catalogs/Svenska" in line 1433.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Explore/Catalogs (dir ----rwed); only in B System:Explore/Catalogs/Svenska (dir ----rwed); only in B System:Explore/Catalogs/Svenska/ahi.catalog (732 bytes ----rwed); only in B System:Explore/Catalogs/Svenska/ahiprefs.catalog (1490 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="dosbox_rtg_074009-update"></a>DOSBox_RTG_074009 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074009-pretend"></a>DOSBox_RTG_074009 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074010-average"></a>DOSBox_RTG_074010 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074010-expert"></a>DOSBox_RTG_074010 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074010-explorative"></a>DOSBox_RTG_074010 · Explorative

DOSBox/AHI/Install AHI, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in A Work:.info (2811 bytes ----rwed); only in B Work:Catalogs (dir ----rwed); only in B Work:Catalogs/Svenska (dir ----rwed); only in B Work:Catalogs/Svenska/ahi.catalog (732 bytes ----rwed); only in B Work:Catalogs/Svenska/ahiprefs.catalog (1490 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't create directory "Work:Catalogs/Svenska" in line 1433.". Cause, two of the user's rules, as DOSBox_AGA_074011 at this level (the same AHI installer). The Swedish catalogs go to Work:Catalogs/Svenska, two levels that do not exist. Commodore's Installer 44.10 cannot create them and stops; InstallerLG makes them and installs the two catalogs: PASS under the rule for a destination drawer that Commodore's Installer cannot make or copy into and InstallerLG makes (the user, 2026-12-07 and 2026-12-13). Work:.info only in A is the icon Commodore's Installer writes for a (copyfiles) destination on a volume, a file named .info; InstallerLG gives a volume none: counted as PASS, a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074010-update"></a>DOSBox_RTG_074010 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074010-pretend"></a>DOSBox_RTG_074010 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074011-average"></a>DOSBox_RTG_074011 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074011-expert"></a>DOSBox_RTG_074011 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074011-explorative"></a>DOSBox_RTG_074011 · Explorative

DOSBox/AHI/Install AHI, InstallerLG ce697ad. The script copies into System:Explore/Catalogs, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't create directory "System:Explore/Catalogs/Svenska" in line 1433.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Explore/Catalogs (dir ----rwed); only in B System:Explore/Catalogs/Svenska (dir ----rwed); only in B System:Explore/Catalogs/Svenska/ahi.catalog (732 bytes ----rwed); only in B System:Explore/Catalogs/Svenska/ahiprefs.catalog (1490 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="dosbox_rtg_074011-update"></a>DOSBox_RTG_074011 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074011-pretend"></a>DOSBox_RTG_074011 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074012-average"></a>DOSBox_RTG_074012 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074012-expert"></a>DOSBox_RTG_074012 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074012-update"></a>DOSBox_RTG_074012 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074012-pretend"></a>DOSBox_RTG_074012 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074013-average"></a>DOSBox_RTG_074013 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074013-expert"></a>DOSBox_RTG_074013 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074013-update"></a>DOSBox_RTG_074013 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074013-pretend"></a>DOSBox_RTG_074013 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074014-average"></a>DOSBox_RTG_074014 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074014-expert"></a>DOSBox_RTG_074014 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074014-explorative"></a>DOSBox_RTG_074014 · Explorative

DOSBox/AHI/Install AHI, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in A Work:.info (2811 bytes ----rwed); only in B Work:Catalogs (dir ----rwed); only in B Work:Catalogs/Svenska (dir ----rwed); only in B Work:Catalogs/Svenska/ahi.catalog (732 bytes ----rwed); only in B Work:Catalogs/Svenska/ahiprefs.catalog (1490 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't create directory "Work:Catalogs/Svenska" in line 1433.". Cause, two of the user's rules, as DOSBox_RTG_074010 at this level (the same AHI installer). The seed gave the catalogs' drawer as Work:Explore New/Sub, which does not exist, so both Installers used Work:, and the Swedish catalogs go to Work:Catalogs/Svenska, two levels that do not exist. Commodore's Installer 44.10 cannot create them and stops (line 1433); InstallerLG makes them and installs the two catalogs: PASS under the rule for a destination drawer that Commodore's Installer cannot make or copy into and InstallerLG makes (the user, 2026-12-07 and 2026-12-13). Work:.info only in A is the icon Commodore's Installer writes for a (copyfiles) destination on a volume, a file named .info; InstallerLG gives a volume none: counted as PASS, a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074014-update"></a>DOSBox_RTG_074014 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074014-pretend"></a>DOSBox_RTG_074014 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074016-average"></a>DOSBox_RTG_074016 · Average

DOSBox/AHI/Install AHI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074016-expert"></a>DOSBox_RTG_074016 · Expert

DOSBox/AHI/Install AHI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dosbox_rtg_074016-explorative"></a>DOSBox_RTG_074016 · Explorative

DOSBox/AHI/Install AHI, InstallerLG ce697ad. The script copies into Work:Catalogs, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't create directory "Work:Catalogs/Svenska" in line 1433.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Catalogs (dir ----rwed); only in B Work:Catalogs/Svenska (dir ----rwed); only in B Work:Catalogs/Svenska/ahi.catalog (732 bytes ----rwed); only in B Work:Catalogs/Svenska/ahiprefs.catalog (1490 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="dosbox_rtg_074016-update"></a>DOSBox_RTG_074016 · Update

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dosbox_rtg_074016-pretend"></a>DOSBox_RTG_074016 · Pretend

DOSBox/AHI/Install AHI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus420_src-explorative"></a>DOpus420_src · Explorative

DOpus420_src/src/Install, InstallerLG ce697ad. The Explorative seed answered a drawer that does not exist, Work:Explore New/Sub (Rig:explore.txt). Commodore's Installer 44.10 cannot make it or copy into it and stops (line 965: "COPYFILES: Couldn't copy file "README.txt" in line 965."). InstallerLG makes it, installs into it and goes on with the script: changed System:S/user-startup (content 896 -> 967 bytes); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New.info (2811 bytes ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub.info (2811 bytes ----rwed); only in B Work:Explore New/Sub/DirOpus4 (dir ----rwed); only in B Work:Explore New/Sub/DirOpus4.info (2811 bytes ----rwed); only in B Work:Explore New/Sub/DirOpus4/Docs (dir ----rwed); only in B Work:Explore New/Sub/DirOpus4/Docs.info (2811 bytes ----rwed); only in B Work:Explore New/Sub/DirOpus4/Docs/DirectoryOpus.guide (405633 bytes ----rwed); and 12 more. PASS under the rule for a destination drawer that Commodore's Installer cannot make or copy into and InstallerLG makes (the user, 2026-12-07 and 2026-12-13).

### <a name="util-dopus-dopus420_src-update"></a>DOpus420_src · Update

DOpus420_src/src/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus420_src-pretend"></a>DOpus420_src · Pretend

DOpus420_src/src/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus4ng_src-update"></a>DOpus4NG_src · Update

DOpus4NG_src/src/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus4ng_src-pretend"></a>DOpus4NG_src · Pretend

DOpus4NG_src/src/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus4vamp-update"></a>DOpus4Vamp · Update

DOpus4Vamp/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus4vamp-pretend"></a>DOpus4Vamp · Pretend

DOpus4Vamp/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "SYS:DOpus4Vamp/C" in line 150.".

### <a name="util-dopus-dopus4vamp-src-update"></a>DOpus4Vamp-src · Update

DOpus4Vamp-src/tools/pkg/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Program" in line 40.".

### <a name="util-dopus-dopus4vamp-src-pretend"></a>DOpus4Vamp-src · Pretend

DOpus4Vamp-src/tools/pkg/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Program" in line 40.".

### <a name="util-dopus-dopus5_i386-aros-explorative"></a>DOpus5_i386-aros · Explorative

Install DOpus5, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DOpus5.info" in line 284.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Prefs/Env-Archive/DOpus5Assign (2 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Icons (8 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Preload (2 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Startup (6 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/DOpus5 (dir ----rwed); only in B Work:Explore New/Sub/DOpus5.info (17916 bytes ----rwed); only in B Work:Explore New/Sub/DOpus5/ARexx (dir ----rwed); only in B Work:Explore New/Sub/DOpus5/ARexx/ADPro_BatchConvert.dopus5 (10373 bytes ----rwed); and 375 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-dopus-dopus5_i386-aros-pretend"></a>DOpus5_i386-aros · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dopus5_i386-aros-5-105-pretend"></a>DOpus5_i386-aros.5.105 · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus5_mos-pretend"></a>DOpus5_mos · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dopus5_mos-5-105-pretend"></a>DOpus5_mos.5.105 · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus5_os3-pretend"></a>DOpus5_os3 · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus5_os3-68000-explorative"></a>DOpus5_os3-68000 · Explorative

Install DOpus5, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DOpus5.info" in line 284.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Prefs/Env-Archive/DOpus5Assign (2 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Icons (8 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Preload (2 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Startup (6 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/DOpus5 (dir ----rwed); only in B Work:Explore New/Sub/DOpus5.info (17916 bytes ----rwed); only in B Work:Explore New/Sub/DOpus5/ARexx (dir ----rwed); only in B Work:Explore New/Sub/DOpus5/ARexx/ADPro_BatchConvert.dopus5 (10373 bytes ----rwed); and 375 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-dopus-dopus5_os3-68000-pretend"></a>DOpus5_os3-68000 · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dopus5_os3-68000-5-105-pretend"></a>DOpus5_os3-68000.5.105 · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dopus5_os3-5-105-explorative"></a>DOpus5_os3.5.105 · Explorative

Install DOpus5, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DOpus5.info" in line 284.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Prefs/Env-Archive/DOpus5Assign (2 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Icons (8 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Preload (2 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Startup (6 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/DOpus5 (dir ----rwed); only in B Work:Explore New/Sub/DOpus5.info (17916 bytes ----rwed); only in B Work:Explore New/Sub/DOpus5/ARexx (dir ----rwed); only in B Work:Explore New/Sub/DOpus5/ARexx/ADPro_BatchConvert.dopus5 (10373 bytes ----rwed); and 375 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="dopus5_os3-5-105-pretend"></a>DOpus5_os3.5.105 · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus5_os4-explorative"></a>DOpus5_os4 · Explorative

Install DOpus5, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DOpus5.info" in line 284.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Prefs/Env-Archive/DOpus5Assign (2 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Icons (8 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Preload (2 bytes ----rwed); only in B System:Prefs/Env-Archive/DOpus5Startup (6 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/DOpus5 (dir ----rwed); only in B Work:Explore New/Sub/DOpus5.info (17916 bytes ----rwed); only in B Work:Explore New/Sub/DOpus5/ARexx (dir ----rwed); only in B Work:Explore New/Sub/DOpus5/ARexx/ADPro_BatchConvert.dopus5 (10373 bytes ----rwed); and 377 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-dopus-dopus5_os4-pretend"></a>DOpus5_os4 · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dopus5_os4-5-105-pretend"></a>DOpus5_os4.5.105 · Pretend

Install DOpus5, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="draw-2000-v2-62-average"></a>DRAW 2000 v2.62 · Average

HDInstall, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="draw-2000-v2-62-expert"></a>DRAW 2000 v2.62 · Expert

HDInstall, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="draw-2000-v2-62-pretend"></a>DRAW 2000 v2.62 · Pretend

HDInstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dv-lab-digital-video-laboratory-v0-79-novice"></a>DV Lab - Digital Video Laboratory v0.79 · Novice

Both stop at the same point and leave the same results: as in ASDG's CygnusEd script, it loops (while (<> continueOn 1)) around its drawer question and an (askbool) asking whether the drawer it shows is the right one with no default. At Novice the askbool is not shown and gives 0, so neither Installer leaves the loop: Commodore's Installer 43.3 shows "Working on installation...", InstallerLG still its welcome page, until the rig's timeout. Both behave as the script says.

### <a name="datastore-v1-0r2-update"></a>Datastore v1.0r2 · Update

Install_DS_Script, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="datastore-v1-1-update"></a>Datastore v1.1 · Update

Install Datastore, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="datastore-v2-0-update"></a>Datastore v2.0 · Update

Install Datastore, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="datastore-v2-0-pretend"></a>Datastore v2.0 · Pretend

Install Datastore, InstallerLG 94b9733. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="depack-v38-411-pretend"></a>DePack! v38.411 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="depack-v38-893-pretend"></a>DePack! v38.893 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dear-diary-3-update"></a>Dear Diary 3 · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dear-diary-3-pretend"></a>Dear Diary 3 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-www-defbrowser-update"></a>DefBrowser · Update

DefBrowser/Install-DefBrowser, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-www-defbrowser-pretend"></a>DefBrowser · Pretend

DefBrowser/Install-DefBrowser, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="defbrowser-os3-1-3-update"></a>DefBrowser.OS3.1.3 · Update

DefBrowser/Install-DefBrowser, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="defbrowser-os3-1-3-pretend"></a>DefBrowser.OS3.1.3 · Pretend

DefBrowser/Install-DefBrowser, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="delitracker-v2-0-update"></a>Delitracker v2.0 · Update

Install-DT_II, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="delitracker-v2-0-pretend"></a>Delitracker v2.0 · Pretend

Install-DT_II, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "FOREACH: Can't examine file or drawer "Work:DeliTracker_II/DeliPlayers" in line 466.".

### <a name="deluxe-music-ii-v2-0-average"></a>Deluxe Music II v2.0 · Average

Install-DeluxeMusic, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="deluxe-music-ii-v2-0-1993-eletronics-arts-disk-1-of-2-program-average"></a>Deluxe Music II v2.0 1993 Eletronics Arts Disk 1 of 2 Program · Average

Install-DeluxeMusic, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="deluxe-paint-iv-v4-61-update-syntax"></a>Deluxe Paint IV v4.61 Update · Syntax

Install-Patch.dt line 228: a backslash stands alone outside a string, which the parser of the Commodore Installer 43.3 rejects too ("unexpected character"), so neither installer can run that script. Install-Patch.fr line 139: a quote inside the text of a (prompt) is not escaped, so the string ends early and a keyword name that follows is read as a value. The parser of the Commodore Installer 43.3 rejects the script too ("Can't use statement/parameter/function as data"), so neither installer can run it; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-12).

### <a name="deluxe-paint-iv-v4-61-update-novice"></a>Deluxe Paint IV v4.61 Update · Novice

Both stop at the same point and leave the same results (nothing installed): the script asks with (askdisk) for the original program's first install disk, which this row's disks do not include. Commodore's Installer 43.3 asks again after every Proceed ("Please insert correct disk to continue!"); InstallerLG waits in its own requester (Retry, Skip, Abort), which the rig leaves alone, until the rig's timeout.

### <a name="deluxe-paint-iv-v4-61-update-explorative"></a>Deluxe Paint IV v4.61 Update · Explorative

Install-Patch.eng, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="deluxe-paint-iv-v4-61-update-pretend"></a>Deluxe Paint IV v4.61 Update · Pretend

Install-Patch.eng, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for a volume in both runs. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="deluxe-paint-v-v5-0-novice"></a>Deluxe Paint V v5.0 · Novice

Install-DeluxePaintV, InstallerLG 7373e1d. Both end alike and leave the same results.

### <a name="deluxe-paint-v-v5-0-average"></a>Deluxe Paint V v5.0 · Average

Install-DeluxePaintV, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="deluxe-paint-v-v5-0-expert"></a>Deluxe Paint V v5.0 · Expert

Install-DeluxePaintV, InstallerLG d20775f. Both end alike and leave the same results.

### <a name="deluxe-paint-v-v5-0-update"></a>Deluxe Paint V v5.0 · Update

Install-DeluxePaintV, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "DPaintV_Extras" in both runs.

### <a name="deluxe-paint-v-v5-0-pretend"></a>Deluxe Paint V v5.0 · Pretend

Install-DeluxePaintV, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "DPaintV_Extras" in both runs.

### <a name="deluxe-paint-v-v5-2-update"></a>Deluxe Paint V v5.2 · Update

Install-DeluxePaintV, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="deluxe-paint-v-v5-2-pretend"></a>Deluxe Paint V v5.2 · Pretend

Install-DeluxePaintV, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="demo-mania-v1-80-1994-black-legend-de-update"></a>Demo Mania v1.80 (1994)(Black Legend)(DE) · Update

HDinstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="demo-mania-v1-80-1994-black-legend-de-pretend"></a>Demo Mania v1.80 (1994)(Black Legend)(DE) · Pretend

HDinstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="demo-mania-v1-80-1995-silicon-motion-sw-update"></a>Demo Mania v1.80 (1995)(Silicon Motion)(SW) · Update

HDinstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="demo-mania-v1-80-1995-silicon-motion-sw-pretend"></a>Demo Mania v1.80 (1995)(Silicon Motion)(SW) · Pretend

HDinstall, InstallerLG 63f3e10. Both end alike with nothing installed.

### <a name="demo-mania-v1-80-1994-black-legend-disk-1-of-2-program-novice"></a>Demo Mania v1.80 1994 Black Legend Disk 1 of 2 Program · Novice

HDinstall, InstallerLG 9bb0b8a. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Dm_data:" in line 49.". The rig cancelled the request for volume "Dm_data" in both runs.

### <a name="demo-mania-v1-80-1994-black-legend-disk-1-of-2-program-average"></a>Demo Mania v1.80 1994 Black Legend Disk 1 of 2 Program · Average

HDinstall, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="demo-mania-v1-80-1994-black-legend-disk-1-of-2-program-expert"></a>Demo Mania v1.80 1994 Black Legend Disk 1 of 2 Program · Expert

HDinstall, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Dm_data:" in line 49.".

### <a name="demo-mania-v1-80-1994-black-legend-disk-1-of-2-program-explorative"></a>Demo Mania v1.80 1994 Black Legend Disk 1 of 2 Program · Explorative

HDinstall, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Dm_data:" in line 49.". The rig cancelled the request for volume "Dm_data" in both runs.

### <a name="demo-mania-v1-80-1994-black-legend-disk-1-of-2-program-update"></a>Demo Mania v1.80 1994 Black Legend Disk 1 of 2 Program · Update

HDinstall, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Dm_data:" in line 49.". The rig cancelled the request for volume "Dm_data" in both runs.

### <a name="demo-mania-v1-80-1994-black-legend-disk-1-of-2-program-pretend"></a>Demo Mania v1.80 1994 Black Legend Disk 1 of 2 Program · Pretend

HDinstall, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Dm_data:" in line 49.". The rig cancelled the request for volume "Dm_data" in both runs.

### <a name="desktopmagic-v2-0-average"></a>DesktopMAGIC v2.0 · Average

Install-DM-HD, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="desktopmagic-v2-0-expert"></a>DesktopMAGIC v2.0 · Expert

Install-DM-HD, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="desktopmagic-v2-0-pretend"></a>DesktopMAGIC v2.0 · Pretend

Install-DM-HD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="desktopmagic-v3-0-average"></a>DesktopMAGIC v3.0 · Average

Install-DM-HD, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="desktopmagic-v3-0-expert"></a>DesktopMAGIC v3.0 · Expert

Install-DM-HD, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="desktopmagic-v3-0-explorative"></a>DesktopMAGIC v3.0 · Explorative

Install-DM-HD, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="desktopmagic-v3-0-pretend"></a>DesktopMAGIC v3.0 · Pretend

Install-DM-HD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-misc-devinfosngitacat-update"></a>DevInfosNGItaCat · Update

DevInfosNGItaCat/Install_DevInfosNGItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-misc-devinfosngitacat-pretend"></a>DevInfosNGItaCat · Pretend

DevInfosNGItaCat/Install_DevInfosNGItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="device-masher-system-dms-v2-03-update"></a>Device-Masher System - DMS v2.03 · Update

Install DMS, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="device-masher-system-dms-v2-03-pretend"></a>Device-Masher System - DMS v2.03 · Pretend

Install DMS, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="device-masher-system-dms-v2-04-novice"></a>Device-Masher System - DMS v2.04 · Novice

Both stop at the same point and leave the same results (the same 16 files and drawers, alike in both): the script runs DMS TRANSLATE, which waits in its window for Return, until the rig's timeout.

### <a name="device-masher-system-dms-v2-04-pretend"></a>Device-Masher System - DMS v2.04 · Pretend

Install DMS, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-pro-v3-0-novice"></a>Diavolo Backup Pro v3.0 · Novice

Both stop at the same point and leave the same results (the same 86 files and drawers; four icons differ only in the order of their tool types, which is not counted): the script asks with an (askbool) asking for a disk to format in the first floppy drive (Format, Back, default Back) and, on Back, asks again. Novice gives the default, so both go round this question until the rig's timeout.

Both stop at the same point and leave the same results (the same 86 files and drawers; four icons differ only in the order of their tool types, which is not counted): the script asks with an (askbool) asking for a disk to format in the first floppy drive (Format, Back, default Back) and asks again after Back. The rig answers with the default, so both go round this question until the rig's timeout.

### <a name="diavolo-backup-pro-v3-0-pretend"></a>Diavolo Backup Pro v3.0 · Pretend

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="diavolo-backup-pro-v3-2-novice"></a>Diavolo Backup Pro v3.2 · Novice

Both stop at the same point and leave the same results (the same 86 files and drawers; four icons differ only in the order of their tool types, which is not counted): the script asks with an (askbool) asking for a disk to format in the first floppy drive (Format, Back, default Back) and, on Back, asks again. Novice gives the default, so both go round this question until the rig's timeout.

Both stop at the same point and leave the same results (the same 86 files and drawers; four icons differ only in the order of their tool types, which is not counted): the script asks with an (askbool) asking for a disk to format in the first floppy drive (Format, Back, default Back) and asks again after Back. The rig answers with the default, so both go round this question until the rig's timeout.

### <a name="diavolo-backup-pro-v3-2-pretend"></a>Diavolo Backup Pro v3.2 · Pretend

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="diavolo-backup-pro-v3-4-update"></a>Diavolo Backup Pro v3.4 · Update

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Diavolo/catalogs" in line 608.".

### <a name="diavolo-backup-pro-v3-4-pretend"></a>Diavolo Backup Pro v3.4 · Pretend

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in Commodore's run.

### <a name="diavolo-backup-v1-10-update"></a>Diavolo Backup v1.10 · Update

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-v1-10-pretend"></a>Diavolo Backup v1.10 · Pretend

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-v1-12-update"></a>Diavolo Backup v1.12 · Update

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-v1-12-pretend"></a>Diavolo Backup v1.12 · Pretend

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-v1-22-update"></a>Diavolo Backup v1.22 · Update

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-v1-22-pretend"></a>Diavolo Backup v1.22 · Pretend

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-v1-7-update"></a>Diavolo Backup v1.7 · Update

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-v1-7-pretend"></a>Diavolo Backup v1.7 · Pretend

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-v1-9-update"></a>Diavolo Backup v1.9 · Update

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diavolo-backup-v1-9-pretend"></a>Diavolo Backup v1.9 · Pretend

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dice-c-v3-amiga-shopper-cutdown-update"></a>Dice C v3 - Amiga Shopper Cutdown · Update

Install-DICE-HD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dir-diffmaster-update"></a>DiffMaster · Update

DiffMaster/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dir-diffmaster-pretend"></a>DiffMaster · Pretend

DiffMaster/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diffmaster-os3-1-0-update"></a>DiffMaster.OS3.1.0 · Update

DiffMaster/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diffmaster-os3-1-0-pretend"></a>DiffMaster.OS3.1.0 · Pretend

DiffMaster/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diffmaster-os3-1-1-update"></a>DiffMaster.OS3.1.1 · Update

DiffMaster/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diffmaster-os3-1-1-pretend"></a>DiffMaster.OS3.1.1 · Pretend

DiffMaster/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diffmaster-os3-1-2-explorative"></a>DiffMaster.OS3.1.2 · Explorative

DiffMaster/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="diffmaster-os3-1-2-update"></a>DiffMaster.OS3.1.2 · Update

DiffMaster/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diffmaster-os3-1-2-pretend"></a>DiffMaster.OS3.1.2 · Pretend

DiffMaster/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-edu-digiochmann09-novice"></a>DIGIOchmann09 · Novice

OchmannInstall/Install DIGIOchmann, InstallerLG 45635d4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="misc-edu-digiochmann09-average"></a>DIGIOchmann09 · Average

OchmannInstall/Install DIGIOchmann, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="misc-edu-digiochmann09-expert"></a>DIGIOchmann09 · Expert

OchmannInstall/Install DIGIOchmann, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="misc-edu-digiochmann09-explorative"></a>DIGIOchmann09 · Explorative

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order); changed System:Fonts/Espy_sans.font (content 524 -> 524 bytes; known: the same font sizes in another order).

### <a name="misc-edu-digiochmann09-update"></a>DIGIOchmann09 · Update

OchmannInstall/Install DIGIOchmann, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="misc-edu-digiochmann09-pretend"></a>DIGIOchmann09 · Pretend

OchmannInstall/Install DIGIOchmann, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-edu-dito41-novice"></a>DITO41 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order).

### <a name="misc-edu-dito41-average"></a>DITO41 · Average

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order).

### <a name="misc-edu-dito41-expert"></a>DITO41 · Expert

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order).

### <a name="misc-edu-dito41-update"></a>DITO41 · Update

DITO/Install, InstallerLG 94b9733. Both end alike with nothing installed. Not counted, known differences (the user, 2026-12-08): System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order).

### <a name="misc-edu-dito41-pretend"></a>DITO41 · Pretend

DITO/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-edu-dito-average"></a>DITO · Average

DITO/Install, InstallerLG 3705439. Both finish (rc 0); only InstallerLG installed System:Libs/dito.library (22976 bytes), the (copylib) at line 52. The library has no $VER and its RomTag is at offset 19424; the test machine's probes show Commodore's Installer 44.10's (copylib) skipping such a file at random without a word (one run copied it, the next didn't), where InstallerLG copies it every time. Counted as PASS: a quirk of Commodore's Installer (the user, 2026-12-16, issue #83). Not counted, known differences (the user, 2026-12-08): System:Fonts/DinaB.font (the same font sizes in another order).

### <a name="misc-edu-dito-expert"></a>DITO · Expert

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order).

### <a name="misc-edu-dito-update"></a>DITO · Update

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/DinaB.font (content 784 -> 784 bytes; known: the same font sizes in another order).

### <a name="misc-edu-dito-pretend"></a>DITO · Pretend

DITO/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-edu-ditodev-novice"></a>DITOdev · Novice

DITOdev/Install_Includes, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "Include:" in line 26.".

### <a name="misc-edu-ditodev-average"></a>DITOdev · Average

DITOdev/Install_Includes, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="misc-edu-ditodev-expert"></a>DITOdev · Expert

DITOdev/Install_Includes, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "Include:" in line 26.".

### <a name="misc-edu-ditodev-update"></a>DITOdev · Update

DITOdev/Install_Includes, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "Include:" in line 26.". The rig cancelled the request for volume "Include" in both runs.

### <a name="misc-edu-ditodev-pretend"></a>DITOdev · Pretend

DITOdev/Install_Includes, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-dlg-dlg1_27-novice"></a>DLG1_27 · Novice

DLG_1_27/Install_DLG, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="comm-dlg-dlg1_27-average"></a>DLG1_27 · Average

DLG_1_27/Install_DLG, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-dlg-dlg1_27-expert"></a>DLG1_27 · Expert

DLG_1_27/Install_DLG, InstallerLG 1477f4b. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-dlg-dlg1_27-explorative"></a>DLG1_27 · Explorative

DLG_1_27/Install_DLG, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-dlg-dlg1_27-update"></a>DLG1_27 · Update

DLG_1_27/Install_DLG, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-dlg-dlg1_27-pretend"></a>DLG1_27 · Pretend

DLG_1_27/Install_DLG, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-dlg-dlg_disk1-novice"></a>DLG_Disk1 · Novice

Disk1/Install_DLG, InstallerLG 7c4dce4. Both end alike and leave the same results.

### <a name="comm-dlg-dlg_disk1-average"></a>DLG_Disk1 · Average

Disk1/Install_DLG, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="comm-dlg-dlg_disk1-expert"></a>DLG_Disk1 · Expert

Disk1/Install_DLG, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Disk2:DLG" in line 430.".

### <a name="comm-dlg-dlg_disk1-explorative"></a>DLG_Disk1 · Explorative

Disk1/Install_DLG, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Disk2:DLG" in line 430.". The rig cancelled the request for volume "Disk2" in both runs.

### <a name="comm-dlg-dlg_disk1-update"></a>DLG_Disk1 · Update

Disk1/Install_DLG, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Disk2:DLG" in line 430.". The rig cancelled the request for volume "Disk2" in both runs.

### <a name="comm-dlg-dlg_disk1-pretend"></a>DLG_Disk1 · Pretend

Disk1/Install_DLG, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Disk2:DLG" in line 430.". The rig cancelled the request for volume "Disk2" in both runs.

### <a name="mus-play-dmodp35b-novice"></a>DMODP35b · Novice

DASModPlayer/Installation/Install-DASMP, InstallerLG 43e727d. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-play-dmodp35b-average"></a>DMODP35b · Average

DASModPlayer/Installation/Install-DASMP, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-play-dmodp35b-expert"></a>DMODP35b · Expert

DASModPlayer/Installation/Install-DASMP, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-play-dmodp35b-explorative"></a>DMODP35b · Explorative

DASModPlayer/Installation/Install-DASMP, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-play-dmodp35b-update"></a>DMODP35b · Update

DASModPlayer/Installation/Install-DASMP, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="mus-play-dmodp35b-pretend"></a>DMODP35b · Pretend

DASModPlayer/Installation/Install-DASMP, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-arc-dms2hditacat-update"></a>DMS2HDItaCat · Update

DMS2HDItaCat/Install_DMS2HDItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-arc-dms2hditacat-pretend"></a>DMS2HDItaCat · Pretend

DMS2HDItaCat/Install_DMS2HDItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-arc-dms2hd_pl-novice"></a>DMS2HD_PL · Novice

DMS2HD_PL/Instalacja, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-arc-dms2hd_pl-average"></a>DMS2HD_PL · Average

DMS2HD_PL/Instalacja, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-arc-dms2hd_pl-expert"></a>DMS2HD_PL · Expert

DMS2HD_PL/Instalacja, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-arc-dms2hd_pl-update"></a>DMS2HD_PL · Update

DMS2HD_PL/Instalacja, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-arc-dms2hd_pl-pretend"></a>DMS2HD_PL · Pretend

DMS2HD_PL/Instalacja, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-arc-dmsii_v1-0-novice"></a>DMSII_V1.0 · Novice

Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DMSII/DMSII" in line 81.".

### <a name="util-arc-dmsii_v1-0-average"></a>DMSII_V1.0 · Average

Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-arc-dmsii_v1-0-expert"></a>DMSII_V1.0 · Expert

Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DMSII/DMSII" in line 81.".

### <a name="util-arc-dmsii_v1-0-explorative"></a>DMSII_V1.0 · Explorative

Install, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="util-arc-dmsii_v1-0-update"></a>DMSII_V1.0 · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DMSII/DMSII" in line 81.".

### <a name="util-arc-dmsii_v1-0-pretend"></a>DMSII_V1.0 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DMSII/DMSII" in line 81.".

### <a name="util-arc-dms_mui-average"></a>DMS_MUI · Average

dms_mui/installation, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:DMS_MUI/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:DMS_MUI/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-dms_mui-expert"></a>DMS_MUI · Expert

dms_mui/installation, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:DMS_MUI/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:DMS_MUI/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-dms_mui-explorative"></a>DMS_MUI · Explorative

dms_mui/installation, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Explore Dir/DMS_MUI/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:Explore Dir/DMS_MUI/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-dms_mui-update"></a>DMS_MUI · Update

dms_mui/installation, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-arc-dms_mui-pretend"></a>DMS_MUI · Pretend

dms_mui/installation, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_amirc-update"></a>DM_AmIRC · Update

DM_AmIRC/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_amirc-pretend"></a>DM_AmIRC · Pretend

DM_AmIRC/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_dopus4-explorative"></a>DM_DOpus4 · Explorative

DM_DOpus4/Install, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't create directory "Work:Explore New/Sub/Docs" in line 74.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/Docs (dir ----rwed); only in B Work:Explore New/Sub/Docs.info (2811 bytes ----rwed); only in B Work:Explore New/Sub/Docs/english (dir ----rwed); only in B Work:Explore New/Sub/Docs/english/ATO.readme (420 bytes ----rwed); only in B Work:Explore New/Sub/Docs/english/ATO.readme.info (1478 bytes ----rwed); only in B Work:Explore New/Sub/Docs/english/DOpus4.module.readme (1237 bytes ----rwed); only in B Work:Explore New/Sub/Docs/english/DOpus4.module.readme.info (2548 bytes ----rwed); only in B Work:Explore New/Sub/Docs/polski (dir ----rwed); and 5 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-cdity-dm_dopus4-update"></a>DM_DOpus4 · Update

DM_DOpus4/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_dopus4-pretend"></a>DM_DOpus4 · Pretend

DM_DOpus4/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_dopus5-update"></a>DM_DOpus5 · Update

DM_DOpus5/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_dopus5-pretend"></a>DM_DOpus5 · Pretend

DM_DOpus5/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_minmax-novice"></a>DM_MinMax · Novice

DM_MinMax/Install, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="util-cdity-dm_minmax-average"></a>DM_MinMax · Average

DM_MinMax/Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-cdity-dm_minmax-expert"></a>DM_MinMax · Expert

DM_MinMax/Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="util-cdity-dm_minmax-explorative"></a>DM_MinMax · Explorative

DM_MinMax/Install, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="util-cdity-dm_minmax-update"></a>DM_MinMax · Update

DM_MinMax/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_minmax-pretend"></a>DM_MinMax · Pretend

DM_MinMax/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_screentype-update"></a>DM_ScreenType · Update

DM_ScreenType/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_screentype-pretend"></a>DM_ScreenType · Pretend

DM_ScreenType/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_workbench-explorative"></a>DM_Workbench · Explorative

DM_Workbench/Install, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't create directory "Work:Explore New/Sub/Catalogs" in line 60.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/Catalogs (dir ----rwed); only in B Work:Explore New/Sub/Catalogs.info (2811 bytes ----rwed); only in B Work:Explore New/Sub/Catalogs/español (dir ----rwed); only in B Work:Explore New/Sub/Catalogs/español/Workbench.module.catalog (206 bytes ----rwed); only in B Work:Explore New/Sub/Catalogs/italiano (dir ----rwed); only in B Work:Explore New/Sub/Catalogs/italiano/Workbench.module.catalog (208 bytes ----rwed); only in B Work:Explore New/Sub/Catalogs/magyar (dir ----rwed); only in B Work:Explore New/Sub/Catalogs/magyar/Workbench.module.catalog (170 bytes ----rwed); and 18 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-cdity-dm_workbench-update"></a>DM_Workbench · Update

DM_Workbench/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_workbench-pretend"></a>DM_Workbench · Pretend

DM_Workbench/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_dynamite-update"></a>DM_dynAMIte · Update

DM_dynAMIte/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-dm_dynamite-pretend"></a>DM_dynAMIte · Pretend

DM_dynAMIte/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-patch-dna2hd-novice"></a>DNA2HD · Novice

DNA_Installer/DNA.Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the request "Please insert DNA disk 1", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-093444-pkg-commodore and 20261210-093647-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="game-patch-dna2hd-average"></a>DNA2HD · Average

Both time out at the (askdisk) for the game's first disk, with nothing written. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="game-patch-dna2hd-expert"></a>DNA2HD · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13). Both Installers wait at the same page for the game's disk 1, with nothing changed on disk. Commodore's run is 20261224-082737-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="game-patch-dna2hd-explorative"></a>DNA2HD · Explorative

Both time out at the same point: the script asks for the game's first disk, and neither has changed the disks. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="game-patch-dna2hd-pretend"></a>DNA2HD · Pretend

Both time out at the same point: the script asks for the game's first disk, and neither has changed the disks. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13). Commodore's run is 20261223-064334-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="util-misc-dosprefs31-update"></a>DOSPrefs31 · Update

Install-DOSPrefs, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DOSPrefs" in line 73.".

### <a name="util-misc-dosprefs31-pretend"></a>DOSPrefs31 · Pretend

Install-DOSPrefs, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus416jrbin-update"></a>DOpus416JRbin · Update

DOpus/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus416jrbin-pretend"></a>DOpus416JRbin · Pretend

DOpus/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopus511ita-novice"></a>DOpus511Ita · Novice

DOpus511ita/Installer, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511ita-average"></a>DOpus511Ita · Average

DOpus511ita/Installer, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus511ita-expert"></a>DOpus511Ita · Expert

DOpus511ita/Installer, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511ita-explorative"></a>DOpus511Ita · Explorative

DOpus511ita/Installer, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511ita-update"></a>DOpus511Ita · Update

DOpus511ita/Installer, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511ita-pretend"></a>DOpus511Ita · Pretend

DOpus511ita/Installer, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511nl-novice"></a>DOpus511NL · Novice

DOpus511NL/Installeer, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511nl-average"></a>DOpus511NL · Average

DOpus511NL/Installeer, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus511nl-expert"></a>DOpus511NL · Expert

DOpus511NL/Installeer, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511nl-explorative"></a>DOpus511NL · Explorative

DOpus511NL/Installeer, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511nl-update"></a>DOpus511NL · Update

DOpus511NL/Installeer, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511nl-pretend"></a>DOpus511NL · Pretend

DOpus511NL/Installeer, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511norsk-novice"></a>DOpus511Norsk · Novice

dopus511norsk/Installer, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511norsk-average"></a>DOpus511Norsk · Average

dopus511norsk/Installer, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus511norsk-expert"></a>DOpus511Norsk · Expert

dopus511norsk/Installer, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511norsk-explorative"></a>DOpus511Norsk · Explorative

dopus511norsk/Installer, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511norsk-update"></a>DOpus511Norsk · Update

dopus511norsk/Installer, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511norsk-pretend"></a>DOpus511Norsk · Pretend

dopus511norsk/Installer, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus55it-novice"></a>DOpus55IT · Novice

opus55it/Installa, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus55it-average"></a>DOpus55IT · Average

opus55it/Installa, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus55it-expert"></a>DOpus55IT · Expert

opus55it/Installa, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus55it-explorative"></a>DOpus55IT · Explorative

opus55it/Installa, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus55it-update"></a>DOpus55IT · Update

opus55it/Installa, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus55it-pretend"></a>DOpus55IT · Pretend

opus55it/Installa, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus55sv-novice"></a>DOpus55SV · Novice

Opus55SV/Installera, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus55sv-average"></a>DOpus55SV · Average

Opus55SV/Installera, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus55sv-expert"></a>DOpus55SV · Expert

Opus55SV/Installera, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus55sv-explorative"></a>DOpus55SV · Explorative

Opus55SV/Installera, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus55sv-update"></a>DOpus55SV · Update

Opus55SV/Installera, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus55sv-pretend"></a>DOpus55SV · Pretend

Opus55SV/Installera, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus565spa-novice"></a>DOpus565SPA · Novice

Dopus565SPA/Instalar, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus565spa-average"></a>DOpus565SPA · Average

Dopus565SPA/Instalar, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus565spa-expert"></a>DOpus565SPA · Expert

Dopus565SPA/Instalar, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus565spa-explorative"></a>DOpus565SPA · Explorative

Dopus565SPA/Instalar, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus565spa-update"></a>DOpus565SPA · Update

Dopus565SPA/Instalar, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus565spa-pretend"></a>DOpus565SPA · Pretend

Dopus565SPA/Instalar, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56magyar-novice"></a>DOpus56Magyar · Novice

DOpus565_magyar/Install_Magellan_magyar, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56magyar-average"></a>DOpus56Magyar · Average

DOpus565_magyar/Install_Magellan_magyar, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus56magyar-expert"></a>DOpus56Magyar · Expert

DOpus565_magyar/Install_Magellan_magyar, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56magyar-explorative"></a>DOpus56Magyar · Explorative

DOpus565_magyar/Install_Magellan_magyar, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56magyar-update"></a>DOpus56Magyar · Update

DOpus565_magyar/Install_Magellan_magyar, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56magyar-pretend"></a>DOpus56Magyar · Pretend

DOpus565_magyar/Install_Magellan_magyar, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56nl-novice"></a>DOpus56NL · Novice

opus56nl/Installeer, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56nl-average"></a>DOpus56NL · Average

opus56nl/Installeer, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus56nl-expert"></a>DOpus56NL · Expert

opus56nl/Installeer, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56nl-explorative"></a>DOpus56NL · Explorative

opus56nl/Installeer, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56nl-update"></a>DOpus56NL · Update

opus56nl/Installeer, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56nl-pretend"></a>DOpus56NL · Pretend

opus56nl/Installeer, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56norsk-novice"></a>DOpus56Norsk · Novice

opus56norsk/Install Norsk, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56norsk-average"></a>DOpus56Norsk · Average

opus56norsk/Install Norsk, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus56norsk-expert"></a>DOpus56Norsk · Expert

opus56norsk/Install Norsk, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56norsk-explorative"></a>DOpus56Norsk · Explorative

opus56norsk/Install Norsk, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56norsk-update"></a>DOpus56Norsk · Update

opus56norsk/Install Norsk, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56norsk-pretend"></a>DOpus56Norsk · Pretend

opus56norsk/Install Norsk, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56pl-novice"></a>DOpus56PL · Novice

opus56pl/Zainstaluj, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56pl-average"></a>DOpus56PL · Average

opus56pl/Zainstaluj, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus56pl-expert"></a>DOpus56PL · Expert

opus56pl/Zainstaluj, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56pl-explorative"></a>DOpus56PL · Explorative

opus56pl/Zainstaluj, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56pl-update"></a>DOpus56PL · Update

opus56pl/Zainstaluj, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56pl-pretend"></a>DOpus56PL · Pretend

opus56pl/Zainstaluj, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56spa-novice"></a>DOpus56SPA · Novice

Instalar, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56spa-average"></a>DOpus56SPA · Average

Instalar, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus56spa-expert"></a>DOpus56SPA · Expert

Instalar, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56spa-explorative"></a>DOpus56SPA · Explorative

Instalar, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56spa-update"></a>DOpus56SPA · Update

Instalar, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56spa-pretend"></a>DOpus56SPA · Pretend

Instalar, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56sv-novice"></a>DOpus56SV · Novice

opus56sv/Installera, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56sv-average"></a>DOpus56SV · Average

opus56sv/Installera, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus56sv-expert"></a>DOpus56SV · Expert

opus56sv/Installera, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus56sv-explorative"></a>DOpus56SV · Explorative

opus56sv/Installera, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56sv-update"></a>DOpus56SV · Update

opus56sv/Installera, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus56sv-pretend"></a>DOpus56SV · Pretend

opus56sv/Installera, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopuspatch6265-novice"></a>DOpusPatch6265 · Novice

pch565/Opus_Patch562-565, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 136.".

### <a name="util-dopus-dopuspatch6265-average"></a>DOpusPatch6265 · Average

pch565/Opus_Patch562-565, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopuspatch6265-expert"></a>DOpusPatch6265 · Expert

pch565/Opus_Patch562-565, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 136.".

### <a name="util-dopus-dopuspatch6265-explorative"></a>DOpusPatch6265 · Explorative

pch565/Opus_Patch562-565, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 136.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch6265-update"></a>DOpusPatch6265 · Update

pch565/Opus_Patch562-565, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 136.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch6265-pretend"></a>DOpusPatch6265 · Pretend

pch565/Opus_Patch562-565, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopuspatch6566-novice"></a>DOpusPatch6566 · Novice

PCH566/Opus_Patch565-566, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 145.".

### <a name="util-dopus-dopuspatch6566-average"></a>DOpusPatch6566 · Average

PCH566/Opus_Patch565-566, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopuspatch6566-expert"></a>DOpusPatch6566 · Expert

PCH566/Opus_Patch565-566, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 145.".

### <a name="util-dopus-dopuspatch6566-explorative"></a>DOpusPatch6566 · Explorative

PCH566/Opus_Patch565-566, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 145.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch6566-update"></a>DOpusPatch6566 · Update

PCH566/Opus_Patch565-566, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 145.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch6566-pretend"></a>DOpusPatch6566 · Pretend

PCH566/Opus_Patch565-566, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopuspatch6x62-novice"></a>DOpusPatch6x62 · Novice

PCH56x/Opus_Patch56x-562, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 178.".

### <a name="util-dopus-dopuspatch6x62-average"></a>DOpusPatch6x62 · Average

PCH56x/Opus_Patch56x-562, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopuspatch6x62-expert"></a>DOpusPatch6x62 · Expert

PCH56x/Opus_Patch56x-562, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 178.".

### <a name="util-dopus-dopuspatch6x62-explorative"></a>DOpusPatch6x62 · Explorative

PCH56x/Opus_Patch56x-562, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 178.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch6x62-update"></a>DOpusPatch6x62 · Update

PCH56x/Opus_Patch56x-562, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 178.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch6x62-pretend"></a>DOpusPatch6x62 · Pretend

PCH56x/Opus_Patch56x-562, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopuspatch8081c-novice"></a>DOpusPatch8081C · Novice

PCH581/Opus_Patch580-581, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 127.".

### <a name="util-dopus-dopuspatch8081c-average"></a>DOpusPatch8081C · Average

PCH581/Opus_Patch580-581, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopuspatch8081c-expert"></a>DOpusPatch8081C · Expert

PCH581/Opus_Patch580-581, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 127.".

### <a name="util-dopus-dopuspatch8081c-explorative"></a>DOpusPatch8081C · Explorative

PCH581/Opus_Patch580-581, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 127.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch8081c-update"></a>DOpusPatch8081C · Update

PCH581/Opus_Patch580-581, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 127.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch8081c-pretend"></a>DOpusPatch8081C · Pretend

PCH581/Opus_Patch580-581, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopuspatch8182c-novice"></a>DOpusPatch8182C · Novice

PCH582/Opus_Patch581-582, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 131.".

### <a name="util-dopus-dopuspatch8182c-average"></a>DOpusPatch8182C · Average

PCH582/Opus_Patch581-582, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopuspatch8182c-expert"></a>DOpusPatch8182C · Expert

PCH582/Opus_Patch581-582, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 131.".

### <a name="util-dopus-dopuspatch8182c-explorative"></a>DOpusPatch8182C · Explorative

PCH582/Opus_Patch581-582, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 131.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch8182c-update"></a>DOpusPatch8182C · Update

PCH582/Opus_Patch581-582, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 131.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-dopuspatch8182c-pretend"></a>DOpusPatch8182C · Pretend

PCH582/Opus_Patch581-582, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-dopusxfd-novice"></a>DOpusXFD · Novice

DOpusXFD/Install_DOpusXFD, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DOpusXFD" in line 11.".

### <a name="util-dopus-dopusxfd-average"></a>DOpusXFD · Average

DOpusXFD/Install_DOpusXFD, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopusxfd-expert"></a>DOpusXFD · Expert

DOpusXFD/Install_DOpusXFD, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DOpusXFD" in line 11.".

### <a name="util-dopus-dopusxfd-explorative"></a>DOpusXFD · Explorative

DOpusXFD/Install_DOpusXFD, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DOpusXFD" in line 11.". The rig cancelled the request for volume "Dopus5" in both runs.

### <a name="util-dopus-dopusxfd-update"></a>DOpusXFD · Update

DOpusXFD/Install_DOpusXFD, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DOpusXFD" in line 11.". The rig cancelled the request for volume "Dopus5" in both runs.

### <a name="util-dopus-dopusxfd-pretend"></a>DOpusXFD · Pretend

DOpusXFD/Install_DOpusXFD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-math-drafu-update"></a>DRAFU · Update

DRAFUplus/Install_DRAFU, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-math-drafu-pretend"></a>DRAFU · Pretend

DRAFUplus/Install_DRAFU, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-time-dremind-expert"></a>DRemind · Expert

DRemind/DRemind-Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Prefs/.info; System:WBStartup/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Prefs/.info (2811 bytes ----rwed); only in A System:WBStartup/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-time-dremind-explorative"></a>DRemind · Explorative

DRemind/DRemind-Install, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="util-time-dremind-update"></a>DRemind · Update

DRemind/DRemind-Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-time-dremind-pretend"></a>DRemind · Pretend

DRemind/DRemind-Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-dtprefitacat-update"></a>DTPrefItaCat · Update

DTPrefItaCat/Install_DTPrefItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-dtprefitacat-pretend"></a>DTPrefItaCat · Pretend

DTPrefItaCat/Install_DTPrefItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-dtpref40-average"></a>DTpref40 · Average

DTpref40/Install, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dtype-dtpref40-expert"></a>DTpref40 · Expert

DTpref40/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dtype-dtpref40-update"></a>DTpref40 · Update

DTpref40/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-dtpref40-pretend"></a>DTpref40 · Pretend

DTpref40/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-dvd-ram-update"></a>DVD-RAM · Update

DVD-RAM/MakeDrivers/MakeDrivers, InstallerLG 63f3e10. Both end alike with nothing installed.

### <a name="disk-misc-dvd-ram-pretend"></a>DVD-RAM · Pretend

DVD-RAM/MakeDrivers/MakeDrivers, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dir-dw2releaseupd1-novice"></a>DW2ReleaseUpd1 · Novice

Install-DirWork, InstallerLG e90b872. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.".

### <a name="util-dir-dw2releaseupd1-average"></a>DW2ReleaseUpd1 · Average

Install-DirWork, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="util-dir-dw2releaseupd1-expert"></a>DW2ReleaseUpd1 · Expert

Install-DirWork, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.".

### <a name="util-dir-dw2releaseupd1-explorative"></a>DW2ReleaseUpd1 · Explorative

Install-DirWork, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.". The rig cancelled the request for volume "DirWork_2" in both runs.

### <a name="util-dir-dw2releaseupd1-update"></a>DW2ReleaseUpd1 · Update

Install-DirWork, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.". The rig cancelled the request for volume "DirWork_2" in both runs.

### <a name="util-dir-dw2releaseupd1-pretend"></a>DW2ReleaseUpd1 · Pretend

Install-DirWork, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.". The rig cancelled the request for volume "DirWork_2" in both runs.

### <a name="util-arc-dauudir111-average"></a>DaUUDir111 · Average

Install, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-dauudir111-expert"></a>DaUUDir111 · Expert

Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-dauudir111-update"></a>DaUUDir111 · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-arc-dauudir111-pretend"></a>DaUUDir111 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-irc-dalhelper-pretend"></a>DalHelper · Pretend

DalHelper/Install_DalHelper, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-patch-damocleshd-novice"></a>DamoclesHD · Novice

Both time out at the same point: after the first page the rig's screen capture gets no reply on either side (the machine stops answering), and neither has changed the disks. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="game-patch-damocleshd-average"></a>DamoclesHD · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait at the script's message to insert the Damocles disk into DF0:, with nothing written.

### <a name="game-patch-damocleshd-expert"></a>DamoclesHD · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait at the script's message to insert the Damocles disk into DF0:, with nothing written.

### <a name="game-patch-damocleshd-explorative"></a>DamoclesHD · Explorative

PASS under the rule for a destination drawer Commodore's Installer fails on and InstallerLG creates (the user, 2026-12-07: "this should be a PASS with a note explaining the situation"): the explorative answer is Work:Explore New/Sub, which doesn't exist. 44.10 stops with "COPYFILES: Couldn't copy file DamoclesHD.readme" (unable to locate a file or drawer) and installs nothing; InstallerLG creates the drawers, copies the files and then waits for the Damocles disk in DF0:, which isn't there. Commodore's run is 20261224-232049-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="game-patch-damocleshd-pretend"></a>DamoclesHD · Pretend

damocles-install/Install, InstallerLG 6945ed4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="text-misc-danish-novice"></a>Danish · Novice

Install, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="text-misc-danish-average"></a>Danish · Average

Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="text-misc-danish-expert"></a>Danish · Expert

Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="text-misc-danish-explorative"></a>Danish · Explorative

Install, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="text-misc-danish-update"></a>Danish · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="text-misc-danish-pretend"></a>Danish · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="biz-spread-datam_ii-novice"></a>DataM_II · Novice

DataM_II/Install/DataM_II.install, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed Work:DataM_II/ARexx.info (content 564 -> 6761 bytes; protection ----rw-d -> ----rwed); only in B Work:DataM_II/ARexx/Bereiche.rexx (359 bytes ----rwed); only in B Work:DataM_II/ARexx/Blocktest.rexx (1950 bytes ----rwed); only in B Work:DataM_II/ARexx/Fakultät.rexx (1118 bytes ----rwed); only in B Work:DataM_II/ARexx/Function_Pattern.rexx (1213 bytes ----rwed); only in B Work:DataM_II/ARexx/Language.rexx (831 bytes ----rwed); only in B Work:DataM_II/ARexx/Streifen.rexx (2617 bytes ----rwed); only in B Work:DataM_II/ARexx/TCGrabber.rexx (1469 bytes ----rwed); only in B Work:DataM_II/ARexx/Testsuche.rexx (1902 bytes ----rwed); only in B Work:DataM_II/Beta.readme.info (2750 bytes ----rwed); only in B Work:DataM_II/Catalogs/english (dir ----rwed); only in B Work:DataM_II/Catalogs/english/DataM_II.catalog (11610 bytes ----rwed); only in B Work:DataM_II/DataM_II (837632 bytes ----rwed); only in B Work:DataM_II/DataM_II.info (6413 bytes ----rwed); changed Work:DataM_II/Docs.info (content 564 -> 6531 bytes; protection ----rw-d -> ----rwed); only in B Work:DataM_II/Docs/english (dir ----rwed); only in B Work:DataM_II/Docs/english.info (6851 bytes ----rwed); only in B Work:DataM_II/Docs/english/index.html (769 bytes ----rwed); only in B Work:DataM_II/Docs/Registration (1474 bytes ----rwed); only in B Work:DataM_II/Docs/Registration.info (6133 bytes ----rwed); only in B Work:DataM_II/Examples.info (6637 bytes ----rwed); only in B Work:DataM_II/Examples/DiagrammTest.dmt (5228 bytes ----rwed); only in B Work:DataM_II/Examples/DiagrammTest.dmt.info (438 bytes ----rwed); only in B Work:DataM_II/Examples/DiagrammTest5.dmt (31401 bytes ----rwed); only in B Work:DataM_II/Examples/DiagrammTest5.dmt.info (438 bytes ----rwed); only in B Work:DataM_II/Examples/ExcelFilter.dmt (36294 bytes ----rwed); only in B Work:DataM_II/Examples/ExcelFilter.dmt.info (438 bytes ----rwed); only in B Work:DataM_II/Examples/ExternDemo.dmt (1594 bytes ----rwed); only in B Work:DataM_II/Examples/ExternDemo.dmt.info (438 bytes ----rwed); only in B Work:DataM_II/Examples/formeltest.dmt (21452 bytes ----rwed); only in B Work:DataM_II/Examples/formeltest.dmt.info (438 bytes ----rwed); only in B Work:DataM_II/Examples/Rechnung.dmt (11143 bytes ----rwed); only in B Work:DataM_II/Examples/Rechnung.dmt.info (438 bytes ----rwed); only in B Work:DataM_II/Examples/test_4.dmt (5621 bytes ----rwed); only in B Work:DataM_II/Examples/test_4.dmt.info (438 bytes ----rwed); only in B Work:DataM_II/Examples/Tilgungsplan.dmt (10898 bytes ----rwed); only in B Work:DataM_II/Examples/Tilgungsplan.dmt.info (438 bytes ----rwed); changed Work:DataM_II/Icons.info (content 564 -> 6505 bytes; protection ----rw-d -> ----rwed); only in B Work:DataM_II/Icons/def_dma.info (6518 bytes ----rwed); only in B Work:DataM_II/Icons/def_dmf.info (6512 bytes ----rwed); only in B Work:DataM_II/Icons/def_dmm.info (6514 bytes ----rwed); only in B Work:DataM_II/Icons/def_dmp.info (6514 bytes ----rwed); only in B Work:DataM_II/Icons/def_dmr.info (6514 bytes ----rwed); only in B Work:DataM_II/Icons/def_dmt.info (6506 bytes ----rwed); only in B Work:DataM_II/Icons/def_dmx.info (6518 bytes ----rwed); only in B Work:DataM_II/Icons/def_undef.info (6466 bytes ----rwed); only in B Work:DataM_II/Install.info (6523 bytes ----rwed); only in B Work:DataM_II/Schalter/cancel (320 bytes ----rwed); only in B Work:DataM_II/Schalter/cancel.klein (328 bytes ----rwed); only in B Work:DataM_II/Schalter/copy (352 bytes ----rwed); only in B Work:DataM_II/Schalter/cut (312 bytes ----rwed); only in B Work:DataM_II/Schalter/delete (350 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_2d_torten (982 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_2d_torten_p (982 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_3d_flaechen (1168 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_3d_linien (1162 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_3d_saeulen (1196 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_3d_torten (956 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_3d_torten_p (972 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_flaechen (1080 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_flaesu (1080 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_flaesu_3d (1138 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_flaesu_3d_p (1154 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_flaesu_p (1090 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_linien (1086 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_punkt (1076 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_saeulen (1084 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_saeulen_3d (1230 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_saeusu (1070 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_saeusu_3d (1194 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_saeusu_3d_p (1188 bytes ----rwed); only in B Work:DataM_II/Schalter/dia_saeusu_p (1086 bytes ----rwed); only in B Work:DataM_II/Schalter/diagramm (334 bytes ----rwed); only in B Work:DataM_II/Schalter/eigenschaften_diagramm (380 bytes ----rwed); only in B Work:DataM_II/Schalter/eigenschaften_zelle (350 bytes ----rwed); only in B Work:DataM_II/Schalter/ellipse (288 bytes ----rwed); only in B Work:DataM_II/Schalter/ellipse_gefuellt (312 bytes ----rwed); only in B Work:DataM_II/Schalter/fett (282 bytes ----rwed); only in B Work:DataM_II/Schalter/formel (282 bytes ----rwed); only in B Work:DataM_II/Schalter/formel.klein (290 bytes ----rwed); only in B Work:DataM_II/Schalter/grafik (356 bytes ----rwed); only in B Work:DataM_II/Schalter/help (326 bytes ----rwed); only in B Work:DataM_II/Schalter/kursiv (282 bytes ----rwed); only in B Work:DataM_II/Schalter/linie (276 bytes ----rwed); only in B Work:DataM_II/Schalter/linie_doppelt (224 bytes ----rwed); only in B Work:DataM_II/Schalter/linie_eng_gestrichelt (220 bytes ----rwed); only in B Work:DataM_II/Schalter/linie_gepunktet (220 bytes ----rwed); only in B Work:DataM_II/Schalter/linie_gestrichelt (220 bytes ----rwed); only in B Work:DataM_II/Schalter/linie_normal (220 bytes ----rwed); only in B Work:DataM_II/Schalter/linie_strichpunkt (220 bytes ----rwed); only in B Work:DataM_II/Schalter/linie_strichpunkt2 (220 bytes ----rwed); only in B Work:DataM_II/Schalter/links (310 bytes ----rwed); only in B Work:DataM_II/Schalter/Logo (3516 bytes ----rwed); only in B Work:DataM_II/Schalter/minus (268 bytes ----rwed); only in B Work:DataM_II/Schalter/minus.klein (268 bytes ----rwed); only in B Work:DataM_II/Schalter/mitte (312 bytes ----rwed); only in B Work:DataM_II/Schalter/mitte_v (304 bytes ----rwed); only in B Work:DataM_II/Schalter/nach_hinten (324 bytes ----rwed); only in B Work:DataM_II/Schalter/nach_vorne (330 bytes ----rwed); only in B Work:DataM_II/Schalter/neu (330 bytes ----rwed); only in B Work:DataM_II/Schalter/new (330 bytes ----rwed); only in B Work:DataM_II/Schalter/new_sheet (350 bytes ----rwed); only in B Work:DataM_II/Schalter/oben (304 bytes ----rwed); only in B Work:DataM_II/Schalter/ok (344 bytes ----rwed); only in B Work:DataM_II/Schalter/ok.klein (348 bytes ----rwed); only in B Work:DataM_II/Schalter/open (350 bytes ----rwed); only in B Work:DataM_II/Schalter/paste (362 bytes ----rwed); only in B Work:DataM_II/Schalter/plus (358 bytes ----rwed); only in B Work:DataM_II/Schalter/plus.klein (358 bytes ----rwed); only in B Work:DataM_II/Schalter/print (354 bytes ----rwed); only in B Work:DataM_II/Schalter/print.old (428 bytes ----rwed); only in B Work:DataM_II/Schalter/Raender (2526 bytes ----rwed); only in B Work:DataM_II/Schalter/rechteck (288 bytes ----rwed); only in B Work:DataM_II/Schalter/rechteck_gefuellt (312 bytes ----rwed); only in B Work:DataM_II/Schalter/rechts (312 bytes ----rwed); only in B Work:DataM_II/Schalter/redo (320 bytes ----rwed); only in B Work:DataM_II/Schalter/reihenfolge_a (600 bytes ----rwed); only in B Work:DataM_II/Schalter/reihenfolge_b (600 bytes ----rwed); only in B Work:DataM_II/Schalter/save (350 bytes ----rwed); only in B Work:DataM_II/Schalter/undo (322 bytes ----rwed); only in B Work:DataM_II/Schalter/unten (304 bytes ----rwed); only in B Work:DataM_II/Schalter/unterstrichen (286 bytes ----rwed); only in B Work:DataM_II/Schalter/zoom_minus (296 bytes ----rwed); only in B Work:DataM_II/Schalter/zoom_plus (334 bytes ----rwed); only in B Work:DataM_II/Schalter_MI (dir ----rwed); only in B Work:DataM_II/Schalter_MI/.config (11 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/cancel (658 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/cancel.klein (658 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/copy (726 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/cut (740 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/delete (696 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_2d_torten (1078 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_2d_torten_p (1102 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_3d_flaechen (1268 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_3d_linien (1250 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_3d_saeulen (1288 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_3d_torten (1008 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_3d_torten_p (1034 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_flaechen (1210 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_flaesu (1210 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_flaesu_3d (1238 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_flaesu_3d_p (1242 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_flaesu_p (1208 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_linien (1190 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_punkt (1166 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_saeulen (1230 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_saeulen_3d (1262 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_saeusu (1230 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_saeusu_3d (1262 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_saeusu_3d_p (1268 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/dia_saeusu_p (1230 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/diagramm (678 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/eigenschaften_diagramm (722 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/eigenschaften_zelle (770 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/ellipse (664 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/ellipse_gefuellt (664 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/fett (590 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/formel (614 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/formel.klein (614 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/grafik (740 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/help (650 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/kursiv (590 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/linie (662 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/linie_doppelt (224 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/linie_eng_gestrichelt (220 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/linie_gepunktet (220 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/linie_gestrichelt (220 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/linie_normal (220 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/linie_strichpunkt (220 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/linie_strichpunkt2 (220 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/links (590 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/Logo (8006 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/minus (500 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/minus.klein (500 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/mitte (590 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/mitte_v (674 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/nach_hinten (710 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/nach_vorne (722 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/neu (732 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/new (732 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/new_sheet (684 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/oben (674 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/ok (662 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/ok.klein (662 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/open (688 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/paste (738 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/plus (620 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/plus.klein (620 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/print (756 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/print.old (756 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/Raender (6216 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/rechteck (666 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/rechteck_gefuellt (666 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/rechts (590 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/redo (710 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/reihenfolge_a (1046 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/reihenfolge_b (1044 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/save (710 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/undo (708 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/unten (674 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/unterstrichen (618 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/zoom_minus (734 bytes ----rwed); only in B Work:DataM_II/Schalter_MI/zoom_plus (734 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke (dir ----rwed); only in B Work:DataM_II/Schalter_OTacke/.config (11 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/cancel (918 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/cancel.klein (918 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/copy (884 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/cut (910 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/delete (934 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_2d_torten (982 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_2d_torten_p (982 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_3d_flaechen (1168 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_3d_linien (1162 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_3d_saeulen (1196 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_3d_torten (956 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_3d_torten_p (972 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_flaechen (1080 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_flaesu (1080 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_flaesu_3d (1138 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_flaesu_3d_p (1154 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_flaesu_p (1090 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_linien (1086 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_punkt (1076 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_saeulen (1084 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_saeulen_3d (1230 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_saeusu (1070 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_saeusu_3d (1194 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_saeusu_3d_p (1188 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/dia_saeusu_p (1086 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/diagramm (910 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/eigenschaften_diagramm (918 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/eigenschaften_zelle (932 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/ellipse (862 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/ellipse_gefuellt (890 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/fett (898 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/formel (840 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/formel.klein (840 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/grafik (940 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/help (920 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/help2 (882 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/help3 (918 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/kursiv (898 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/linie (864 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/linie_doppelt (224 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/linie_eng_gestrichelt (220 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/linie_gepunktet (220 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/linie_gestrichelt (220 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/linie_normal (220 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/linie_strichpunkt (220 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/linie_strichpunkt2 (220 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/links (866 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/Logo (3516 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/minus (858 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/minus.klein (268 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/mitte (876 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/mitte_v (846 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/nach_hinten (906 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/nach_vorne (904 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/neu (870 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/new (870 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/new_sheet (878 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/oben (842 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/ok (920 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/ok.klein (920 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/open (910 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/paste (940 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/plus (910 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/plus.klein (358 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/print (924 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/print.old (924 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/Raender (3356 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/rechteck (864 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/rechteck_gefuellt (900 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/rechts (876 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/redo (920 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/reihenfolge_a (1244 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/reihenfolge_b (1250 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/save (934 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/undo (926 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/unten (848 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/unterstrichen (906 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/zoom_minus (944 bytes ----rwed); only in B Work:DataM_II/Schalter_OTacke/zoom_plus (944 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim (dir ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/.config (11 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/cancel (904 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/cancel.klein (842 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/copy (850 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/cut (906 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/delete (860 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_2d_torten (982 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_2d_torten_p (982 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_3d_flaechen (1168 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_3d_linien (1162 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_3d_saeulen (1196 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_3d_torten (956 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_3d_torten_p (972 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_flaechen (1080 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_flaesu (1080 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_flaesu_3d (1138 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_flaesu_3d_p (1154 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_flaesu_p (1090 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_linien (1086 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_punkt (1076 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_saeulen (1084 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_saeulen_3d (1230 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_saeusu (1070 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_saeusu_3d (1194 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_saeusu_3d_p (1188 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/dia_saeusu_p (1086 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/diagramm (858 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/eigenschaften_diagramm (892 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/eigenschaften_zelle (882 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/ellipse (828 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/ellipse_gefuellt (828 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/fett (836 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/formel (856 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/formel.klein (856 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/grafik (906 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/help (856 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/kursiv (842 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/linie (818 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/linie_doppelt (224 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/linie_eng_gestrichelt (220 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/linie_gepunktet (220 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/linie_gestrichelt (220 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/linie_normal (220 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/linie_strichpunkt (220 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/linie_strichpunkt2 (220 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/links (818 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/Logo (3516 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/minus (776 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/minus.klein (268 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/mitte (818 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/mitte_v (872 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/nach_hinten (900 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/nach_vorne (900 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/neu (874 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/new (874 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/new_sheet (902 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/oben (876 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/ok (900 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/ok.klein (832 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/open (918 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/paste (948 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/plus (824 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/plus.klein (358 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/print (914 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/print.old (848 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/Raender (2526 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/rechteck (818 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/rechteck_gefuellt (818 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/rechts (818 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/redo (882 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/reihenfolge_a (600 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/reihenfolge_b (600 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/save (884 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/undo (878 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/unten (872 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/unterstrichen (838 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/zoom_minus (910 bytes ----rwed); only in B Work:DataM_II/Schalter_TPeterseim/zoom_plus (910 bytes ----rwed); only in B Work:DataM_II/std.dmp (1277 bytes ----rwed); changed Work:DataM_II/Tabellen.info (content 564 -> 6521 bytes; protection ----rw-d -> ----rwed). Commodore's log ends with "COPYFILES: Couldn't copy file "DataM_II.catalog" in line 803.". Cause: the script makes Work:DataM_II/catalogs/englisch (line 802) but copies the catalog into catalogs/english/ (line 803), a drawer that does not exist. Commodore's Installer 43.3 does not create it and stops there; InstallerLG creates the drawer and installs, going on with the rest of the script, where all the other differences come from: the four changed drawer icons are the default icons made by (makedir (infos)) at lines 738-744 in A, and in B the archive's icons copied over them from line 866 on. Counted as PASS: InstallerLG does the right thing here, as for XiPaint4-ITA and mexch127 (the user's decision, 2026-12-09).

### <a name="biz-spread-datam_ii-average"></a>DataM_II · Average

DataM_II/Install/DataM_II.install, InstallerLG 3705439. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed Work:DataM_II/ARexx.info (content 2811 -> 6761 bytes); only in B Work:DataM_II/ARexx/Bereiche.rexx (359 bytes ----rwed); only in B Work:DataM_II/ARexx/Blocktest.rexx (1950 bytes ----rwed); only in B Work:DataM_II/ARexx/Fakultät.rexx (1118 bytes ----rwed); only in B Work:DataM_II/ARexx/Function_Pattern.rexx (1213 bytes ----rwed); only in B Work:DataM_II/ARexx/Language.rexx (831 bytes ----rwed); only in B Work:DataM_II/ARexx/Streifen.rexx (2617 bytes ----rwed); only in B Work:DataM_II/ARexx/TCGrabber.rexx (1469 bytes ----rwed); only in B Work:DataM_II/ARexx/Testsuche.rexx (1902 bytes ----rwed); only in B Work:DataM_II/Beta.readme.info (2750 bytes ----rwed); and 355 more. Cause, as at Novice: the script copies into a drawer the rig does not have; Commodore's Installer 44.10 does not create it, InstallerLG creates it and installs. Counted as PASS: InstallerLG creating a destination drawer Commodore's Installer fails on (the rule of 2026-12-07; the user, 2026-12-16).

### <a name="biz-spread-datam_ii-expert"></a>DataM_II · Expert

DataM_II/Install/DataM_II.install, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed Work:DataM_II/ARexx.info (content 2811 -> 6761 bytes); only in B Work:DataM_II/ARexx/Bereiche.rexx (359 bytes ----rwed); only in B Work:DataM_II/ARexx/Blocktest.rexx (1950 bytes ----rwed); only in B Work:DataM_II/ARexx/Fakultät.rexx (1118 bytes ----rwed); only in B Work:DataM_II/ARexx/Function_Pattern.rexx (1213 bytes ----rwed); only in B Work:DataM_II/ARexx/Language.rexx (831 bytes ----rwed); only in B Work:DataM_II/ARexx/Streifen.rexx (2617 bytes ----rwed); only in B Work:DataM_II/ARexx/TCGrabber.rexx (1469 bytes ----rwed); only in B Work:DataM_II/ARexx/Testsuche.rexx (1902 bytes ----rwed); only in B Work:DataM_II/Beta.readme.info (2750 bytes ----rwed); and 535 more. Commodore's log ends with "COPYFILES: Couldn't copy file "DataM_II.catalog" in line 803.". Cause, as at Average: line 802 makes catalogs/englisch and line 803 copies to catalogs/english/, a drawer the script never makes; Commodore's Installer 44.10 does not create it and stops, InstallerLG creates it and installs. Counted as PASS: the destination-drawer rule (2026-12-07; the user, 2026-12-16), carried to Expert by the rule of issue #104 (issue #127).

### <a name="biz-spread-datam_ii-explorative"></a>DataM_II · Explorative

DataM_II/Install/DataM_II.install, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed System:Explore/DataM_II/ARexx.info (content 2811 -> 6761 bytes); only in B System:Explore/DataM_II/ARexx/Bereiche.rexx (359 bytes ----rwed); only in B System:Explore/DataM_II/ARexx/Blocktest.rexx (1950 bytes ----rwed); only in B System:Explore/DataM_II/ARexx/Fakultät.rexx (1118 bytes ----rwed); only in B System:Explore/DataM_II/ARexx/Function_Pattern.rexx (1213 bytes ----rwed); only in B System:Explore/DataM_II/ARexx/Language.rexx (831 bytes ----rwed); only in B System:Explore/DataM_II/ARexx/Streifen.rexx (2617 bytes ----rwed); only in B System:Explore/DataM_II/ARexx/TCGrabber.rexx (1469 bytes ----rwed); only in B System:Explore/DataM_II/ARexx/Testsuche.rexx (1902 bytes ----rwed); only in B System:Explore/DataM_II/Beta.readme.info (2750 bytes ----rwed); and 535 more. Commodore's log ends with "COPYFILES: Couldn't copy file "DataM_II.catalog" in line 803.". Cause: the script makes the drawer catalogs/englisch (German spelling, line 802) and then copies the English catalog into catalogs/english/, which does not exist. Commodore's Installer 44.10 cannot copy into it and stops (line 803); InstallerLG makes it, copies the catalog and goes on with the script: the program, the documentation and the ARexx scripts (its log, lines 852 to 904), whose own drawer icons replace the plain ones both made for ARexx and Docs before the stop (the two changed .info files). PASS under the rule for a destination drawer that Commodore's Installer cannot make or copy into and InstallerLG makes (the user, 2026-12-07 and 2026-12-13).

### <a name="biz-spread-datam_ii-update"></a>DataM_II · Update

DataM_II/Install/DataM_II.install, InstallerLG 94b9733. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "DataM_II.catalog" in line 803." there too, and that cell is PASS by the user's decision (see its note): changed Work:DataM_II/ARexx.info (content 2811 -> 6761 bytes); only in B Work:DataM_II/ARexx/Bereiche.rexx (359 bytes ----rwed); only in B Work:DataM_II/ARexx/Blocktest.rexx (1950 bytes ----rwed); only in B Work:DataM_II/ARexx/Fakultät.rexx (1118 bytes ----rwed); only in B Work:DataM_II/ARexx/Function_Pattern.rexx (1213 bytes ----rwed); only in B Work:DataM_II/ARexx/Language.rexx (831 bytes ----rwed); only in B Work:DataM_II/ARexx/Streifen.rexx (2617 bytes ----rwed); only in B Work:DataM_II/ARexx/TCGrabber.rexx (1469 bytes ----rwed); only in B Work:DataM_II/ARexx/Testsuche.rexx (1902 bytes ----rwed); only in B Work:DataM_II/Beta.readme.info (2750 bytes ----rwed); and 355 more. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="biz-spread-datam_ii-pretend"></a>DataM_II · Pretend

DataM_II/Install/DataM_II.install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="biz-dbase-datasat-e-novice"></a>DataSAT-E · Novice

Install, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 36.".

### <a name="biz-dbase-datasat-e-average"></a>DataSAT-E · Average

Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="biz-dbase-datasat-e-expert"></a>DataSAT-E · Expert

Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 36.".

### <a name="biz-dbase-datasat-e-explorative"></a>DataSAT-E · Explorative

Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 36.". The rig cancelled the request for a volume in both runs.

### <a name="biz-dbase-datasat-e-update"></a>DataSAT-E · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 36.". The rig cancelled the request for a volume in Commodore's run; for a volume and volume "utils" in InstallerLG's run.

### <a name="biz-dbase-datasat-e-pretend"></a>DataSAT-E · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 36.". The rig cancelled the request for a volume in both runs.

### <a name="biz-dbase-datasatpro-r-novice"></a>DataSATPro-r · Novice

DataSAT-Pro-1.1/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.".

### <a name="biz-dbase-datasatpro-r-average"></a>DataSATPro-r · Average

DataSAT-Pro-1.1/Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="biz-dbase-datasatpro-r-expert"></a>DataSATPro-r · Expert

DataSAT-Pro-1.1/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.".

### <a name="biz-dbase-datasatpro-r-explorative"></a>DataSATPro-r · Explorative

DataSAT-Pro-1.1/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.". The rig cancelled the request for a volume in both runs.

### <a name="biz-dbase-datasatpro-r-update"></a>DataSATPro-r · Update

DataSAT-Pro-1.1/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.". The rig cancelled the request for a volume in Commodore's run; for a volume and volume "utils" in InstallerLG's run.

### <a name="biz-dbase-datasatpro-r-pretend"></a>DataSATPro-r · Pretend

DataSAT-Pro-1.1/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.". The rig cancelled the request for a volume in both runs.

### <a name="biz-dbase-datasatpro13-novice"></a>DataSATPro13 · Novice

Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.".

### <a name="biz-dbase-datasatpro13-average"></a>DataSATPro13 · Average

Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="biz-dbase-datasatpro13-expert"></a>DataSATPro13 · Expert

Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.".

### <a name="biz-dbase-datasatpro13-explorative"></a>DataSATPro13 · Explorative

Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.". The rig cancelled the request for a volume in both runs.

### <a name="biz-dbase-datasatpro13-update"></a>DataSATPro13 · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.". The rig cancelled the request for a volume in Commodore's run; for a volume and volume "utils" in InstallerLG's run.

### <a name="biz-dbase-datasatpro13-pretend"></a>DataSATPro13 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.". The rig cancelled the request for a volume in both runs.

### <a name="biz-dbase-datasatpro-novice"></a>DataSATPro · Novice

Install, InstallerLG 43e727d. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.".

### <a name="biz-dbase-datasatpro-average"></a>DataSATPro · Average

Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.".

### <a name="biz-dbase-datasatpro-expert"></a>DataSATPro · Expert

Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.".

### <a name="biz-dbase-datasatpro-explorative"></a>DataSATPro · Explorative

Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.". The rig cancelled the request for a volume in both runs.

### <a name="biz-dbase-datasatpro-update"></a>DataSATPro · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.". The rig cancelled the request for a volume in Commodore's run; for a volume and volume "utils" in InstallerLG's run.

### <a name="biz-dbase-datasatpro-pretend"></a>DataSATPro · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "df0:" in line 38.". The rig cancelled the request for a volume in both runs.

### <a name="util-time-datebkiv-update"></a>DateBKIV · Update

DateBookIV/InstallDateBook, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-time-datebkiv-pretend"></a>DateBKIV · Pretend

DateBookIV/InstallDateBook, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-libs-datelib-expert"></a>DateLib · Expert

DateLib/Lib-Install, InstallerLG d20775f. Both end alike and leave the same results.

### <a name="util-libs-datelib-explorative"></a>DateLib · Explorative

DateLib/Lib-Install, InstallerLG ce697ad. Both end alike and leave the same results. The rig cancelled the request for volume "Include", volume "AINC", volume "EMODULES", volume "M2" and volume "Oberon" in both runs.

### <a name="util-libs-datelib-update"></a>DateLib · Update

DateLib/Lib-Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-libs-datelib-pretend"></a>DateLib · Pretend

DateLib/Lib-Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-misc-date_time-novice"></a>Date_Time · Novice

Date&Time Install/Installation/Installconduit.script, InstallerLG 43e727d. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "conduits/date&time.conduit" in line 145.".

### <a name="comm-misc-date_time-average"></a>Date_Time · Average

Date&Time Install/Installation/Installconduit.script, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "conduits/date&time.conduit" in line 145.".

### <a name="comm-misc-date_time-expert"></a>Date_Time · Expert

Date&Time Install/Installation/Installconduit.script, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "conduits/date&time.conduit" in line 145.".

### <a name="comm-misc-date_time-explorative"></a>Date_Time · Explorative

Date&Time Install/Installation/Installconduit.script, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "conduits/date&time.conduit" in line 145.". The rig cancelled the request for volume "Spitfire" in Commodore's run.

### <a name="comm-misc-date_time-update"></a>Date_Time · Update

Date&Time Install/Installation/Installconduit.script, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "conduits/date&time.conduit" in line 145.". The rig cancelled the request for volume "Spitfire" in Commodore's run.

### <a name="comm-misc-date_time-pretend"></a>Date_Time · Pretend

Date&Time Install/Installation/Installconduit.script, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "conduits/date&time.conduit" in line 145.". The rig cancelled the request for volume "Spitfire" in Commodore's run.

### <a name="comm-bbs-daydreambbs-novice"></a>DayDreamBBS · Novice

DayDream/InstallDD, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed pkg:DayDream/Data/UserBase.DAT (content 300 -> 300 bytes). Cause: the only difference is pkg:DayDream/Data/UserBase.DAT, which the BBS itself writes: the script starts it at line 145 ("DayDream:DayDream n1 lc"). Not a difference between the installers. Counted as PASS (the user's decision, 2026-12-09).

### <a name="comm-bbs-daydreambbs-average"></a>DayDreamBBS · Average

DayDream/InstallDD, InstallerLG 3705439. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed pkg:DayDream/Data/UserBase.DAT (content 300 -> 300 bytes). Cause, as at Novice: the differing files are written by the package's own program, which the script starts, not by the installer. Counted as PASS: files written by programs (the rule of 2026-12-09; the user, 2026-12-16).

### <a name="comm-bbs-daydreambbs-expert"></a>DayDreamBBS · Expert

DayDream/InstallDD, InstallerLG d20775f. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed pkg:DayDream/Data/UserBase.DAT (content 300 -> 300 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-bbs-daydreambbs-update"></a>DayDreamBBS · Update

DayDream/InstallDD, InstallerLG 94b9733. The differences are the ones of the Novice cell, the same files the same way, and that cell is PASS by the user's decision (see its note): changed pkg:DayDream/Data/UserBase.DAT (content 300 -> 300 bytes). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-bbs-daydreambbs-pretend"></a>DayDreamBBS · Pretend

DayDream/InstallDD, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "DayDream:l/fifo-handler" in line 41.". The rig cancelled the request for volume "DayDream" in both runs.

### <a name="comm-ambos-ddiz-novice"></a>Ddiz · Novice

InstallDdiz, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Ddiz" in line 26.".

### <a name="comm-ambos-ddiz-expert"></a>Ddiz · Expert

InstallDdiz, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Ddiz" in line 26.".

### <a name="comm-ambos-ddiz-explorative"></a>Ddiz · Explorative

InstallDdiz, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-ambos-ddiz-update"></a>Ddiz · Update

InstallDdiz, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Ddiz" in line 26.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-ambos-ddiz-pretend"></a>Ddiz · Pretend

InstallDdiz, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "T:Ddiz.scr" in line 84.". The rig cancelled the request for volume "BBS" in Commodore's run.

### <a name="util-arc-de-archiveur13-update"></a>De-Archiveur13 · Update

de-archiveur13/Install.script, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-arc-de-archiveur13-pretend"></a>De-Archiveur13 · Pretend

de-archiveur13/Install.script, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-arc-de-archiveur-update"></a>De-Archiveur · Update

de-archiveur14/Install.script, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-arc-de-archiveur-pretend"></a>De-Archiveur · Pretend

de-archiveur14/Install.script, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-pack-dearchiveur1_0-update"></a>DeArchiveur1_0 · Update

De-Archiveur1.0/Install.script, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-pack-dearchiveur1_0-pretend"></a>DeArchiveur1_0 · Pretend

De-Archiveur1.0/Install.script, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-debox_dt40-2-update"></a>DeBox_DT40.2 · Update

DeBox_DT/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-debox_dt40-2-pretend"></a>DeBox_DT40.2 · Pretend

DeBox_DT/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dev-debug-debuglib-1-0-novice"></a>DebugLib-1.0 · Novice

Install DebugLib, InstallerLG d4ad6bc. Both end alike and leave the same results.

### <a name="dev-debug-debuglib-1-0-average"></a>DebugLib-1.0 · Average

Install DebugLib, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="dev-debug-debuglib-1-0-expert"></a>DebugLib-1.0 · Expert

Install DebugLib, InstallerLG d20775f. Both end alike and leave the same results.

### <a name="dev-debug-debuglib-1-0-update"></a>DebugLib-1.0 · Update

Install DebugLib, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "INCLUDE" and volume "LIB" in Commodore's run; for volume "INCLUDE" in InstallerLG's run.

### <a name="dev-debug-debuglib-1-0-pretend"></a>DebugLib-1.0 · Pretend

Install DebugLib, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "INCLUDE" and volume "LIB" in both runs.

### <a name="comm-ums-decode_intui-novice"></a>Decode_intui · Novice

Decode_Intui/InstallerScript, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Decode.intui" in line 74.".

### <a name="comm-ums-decode_intui-average"></a>Decode_intui · Average

Decode_Intui/InstallerScript, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-ums-decode_intui-expert"></a>Decode_intui · Expert

Decode_Intui/InstallerScript, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Decode.intui" in line 74.".

### <a name="comm-ums-decode_intui-update"></a>Decode_intui · Update

Decode_Intui/InstallerScript, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Decode.intui" in line 74.". The rig cancelled the request for volume "UMS" in both runs.

### <a name="comm-ums-decode_intui-pretend"></a>Decode_intui · Pretend

Decode_Intui/InstallerScript, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "UMS" in Commodore's run.

### <a name="util-dtype-deep43-1-update"></a>Deep43.1 · Update

Deep/Install-Deep, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-deep43-1-pretend"></a>Deep43.1 · Pretend

Deep/Install-Deep, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-pack-deepx13-update"></a>DeepX13 · Update

DeepXInstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-pack-deepx13-pretend"></a>DeepX13 · Pretend

DeepXInstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-deficons44-novice"></a>DefIcons44 · Novice

DefIcons44/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-wb-deficons44-update"></a>DefIcons44 · Update

DefIcons44/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-deficons44-pretend"></a>DefIcons44 · Pretend

DefIcons44/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-defaulttool-ch-update"></a>DefaultTool-Ch · Update

DefaultTool-Changer/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-defaulttool-ch-pretend"></a>DefaultTool-Ch · Pretend

DefaultTool-Changer/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-patch-defender-train-novice"></a>Defender-Train · Novice

Defender-Trainer/Install, InstallerLG 7c4dce4. Both Installers stop at the same point: the request "Please insert disk Defender1:", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-094710-pkg-commodore and 20261210-094912-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="game-patch-defender-train-average"></a>Defender-Train · Average

Both time out at the (askdisk) for the game's first disk, with nothing written. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="game-patch-defender-train-expert"></a>Defender-Train · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13). Both Installers wait at the same page for the game's disk, with the same 5 changes on disk. Commodore's run is 20261224-085927-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="game-patch-defender-train-explorative"></a>Defender-Train · Explorative

PASS under the rule for a destination drawer that InstallerLG makes where Commodore's Installer fails (the user, 2026-12-07; for 44.10, 2026-12-13; for Explorative rows, 2026-12-19, issue #134). The seeded (askdir) answer is Work:Explore New/Sub, which does not exist: Commodore's Installer 44.10 can't copy the drawer icon there and ends through (onerror); InstallerLG makes the drawers and goes on to the game disk's (askdisk), where it waits, as both Installers do at Average.

### <a name="game-patch-defender-train-pretend"></a>Defender-Train · Pretend

Both time out at the same point: the script asks for the game's disk, and neither has changed the disks. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13). Commodore's run is 20261223-071532-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="util-wb-deft_ii_v16-update"></a>Deft_II_v16 · Update

Deft II/Install/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-deft_ii_v16-pretend"></a>Deft_II_v16 · Pretend

Deft II/Install/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-degasdt-update"></a>DegasDT · Update

DegasDT/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-misc-delfinit-novice"></a>DelfInit · Novice

DelfInit/Install, InstallerLG 570290d. The script copies into System:C/Delfina, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "DelfInit" in line 212.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:C/Delfina (dir ----rwed); only in B System:C/Delfina/bin (dir ----rwed); only in B System:C/Delfina/bin/DelfInit (14260 bytes ----rwed); only in B System:C/Delfina/Docs (dir ----rwed); only in B System:C/Delfina/Docs/DelfInit.guide (17128 bytes ----rwed); only in B System:C/Delfina/Docs/DelfInit.guide.info (2933 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-misc-delfinit-average"></a>DelfInit · Average

DelfInit/Install, InstallerLG 3705439. The script copies into System:C/Delfina, which the rig does not have. Commodore's Installer 44.10 neither creates nor copies into them, with no error, and ends; InstallerLG creates them and installs there. Those drawers and what is in them are all that differ (only in B System:C/Delfina (dir ----rwed); only in B System:C/Delfina/bin (dir ----rwed); only in B System:C/Delfina/bin/DelfInit (14260 bytes ----rwed); only in B System:C/Delfina/Docs (dir ----rwed); only in B System:C/Delfina/Docs/DelfInit.guide (17128 bytes ----rwed); only in B System:C/Delfina/Docs/DelfInit.guide.info (2933 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's rule of 2026-12-07, which holds when Commodore's says nothing too: AF-ArTKanoidSkin, 2026-12-14).

### <a name="util-misc-delfinit-expert"></a>DelfInit · Expert

DelfInit/Install, InstallerLG d20775f. The script copies into System:C/Delfina, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DelfInit" in line 212.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:C/Delfina (dir ----rwed); only in B System:C/Delfina/bin (dir ----rwed); only in B System:C/Delfina/bin/DelfInit (14260 bytes ----rwed); only in B System:C/Delfina/Docs (dir ----rwed); only in B System:C/Delfina/Docs/DelfInit.guide (17128 bytes ----rwed); only in B System:C/Delfina/Docs/DelfInit.guide.info (2933 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-misc-delfinit-update"></a>DelfInit · Update

DelfInit/Install, InstallerLG 94b9733. The script copies into System:C/Delfina, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DelfInit" in line 212.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:C/Delfina (dir ----rwed); only in B System:C/Delfina/bin (dir ----rwed); only in B System:C/Delfina/bin/DelfInit (14260 bytes ----rwed); only in B System:C/Delfina/Docs (dir ----rwed); only in B System:C/Delfina/Docs/DelfInit.guide (17128 bytes ----rwed); only in B System:C/Delfina/Docs/DelfInit.guide.info (2933 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-misc-delfinit-pretend"></a>DelfInit · Pretend

DelfInit/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="driver-audio-delftweak-update"></a>DelfTweak · Update

DelfTweak/Install, InstallerLG 6945ed4. Both end alike with nothing installed. The rig cancelled the request for a volume in both runs.

### <a name="driver-audio-delftweak-pretend"></a>DelfTweak · Pretend

DelfTweak/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dopus-deliplay1-1-novice"></a>DeliPlay1.1 · Novice

deliplaymodule/Module-Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "DOpus5:" in line 30.".

### <a name="util-dopus-deliplay1-1-average"></a>DeliPlay1.1 · Average

deliplaymodule/Module-Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-deliplay1-1-expert"></a>DeliPlay1.1 · Expert

deliplaymodule/Module-Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "DOpus5:" in line 30.".

### <a name="util-dopus-deliplay1-1-explorative"></a>DeliPlay1.1 · Explorative

deliplaymodule/Module-Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "DOpus5:" in line 30.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-deliplay1-1-update"></a>DeliPlay1.1 · Update

deliplaymodule/Module-Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "DOpus5:" in line 30.". The rig cancelled the request for volume "DOpus5" in both runs.

### <a name="util-dopus-deliplay1-1-pretend"></a>DeliPlay1.1 · Pretend

deliplaymodule/Module-Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "SETTOOLTYPE: Tooltype string argument expected in line 50.".

### <a name="mus-play-delisid4amiga-explorative"></a>DeliSid4Amiga · Explorative

Install-DeliSid4Amiga, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DeliSid4Amiga" in line 32.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/DeliSid4Amiga (10856 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="mus-play-delisid4amiga-update"></a>DeliSid4Amiga · Update

Install-DeliSid4Amiga, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="mus-play-delisid4amiga-pretend"></a>DeliSid4Amiga · Pretend

Install-DeliSid4Amiga, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="mus-play-delitracker232-average"></a>DeliTracker232 · Average

DeliTracker_II/Install-DT_II, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="mus-play-delitracker232-expert"></a>DeliTracker232 · Expert

DeliTracker_II/Install-DT_II, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="mus-play-delitracker232-explorative"></a>DeliTracker232 · Explorative

DeliTracker_II/Install-DT_II, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="mus-play-delitracker232-update"></a>DeliTracker232 · Update

DeliTracker_II/Install-DT_II, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="mus-play-delitracker232-pretend"></a>DeliTracker232 · Pretend

DeliTracker_II/Install-DT_II, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="deluxe-music-2-average"></a>Deluxe Music 2 · Average

Full version. The Aminet archive lacks an installer

### <a name="util-cdity-depthmenu-update"></a>DepthMenu · Update

DepthMenu/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cdity-depthmenu-pretend"></a>DepthMenu · Pretend

DepthMenu/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dev-gui-designerv1_55-average"></a>DesignerV1_55 · Average

Install, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dev-gui-designerv1_55-expert"></a>DesignerV1_55 · Expert

Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dev-gui-designerv1_55-update"></a>DesignerV1_55 · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dev-gui-designerv1_55-pretend"></a>DesignerV1_55 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-wb-detris-update"></a>Detris · Update

Detris3/Detris-Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-wb-detris-pretend"></a>Detris · Pretend

Detris3/Detris-Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-misc-devinfositacat-update"></a>DevInfosItaCat · Update

DevInfosItaCat/Install_DevInfosItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-misc-devinfositacat-pretend"></a>DevInfosItaCat · Pretend

DevInfosItaCat/Install_DevInfosItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="mus-misc-deverb10-novice"></a>Deverb10 · Novice

Deverb1.0/InstallDeverb, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "Deverb10.doc" in line 33.".

### <a name="mus-misc-deverb10-average"></a>Deverb10 · Average

Deverb1.0/InstallDeverb, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-misc-deverb10-expert"></a>Deverb10 · Expert

Deverb1.0/InstallDeverb, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-misc-deverb10-explorative"></a>Deverb10 · Explorative

Deverb1.0/InstallDeverb, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="mus-misc-deverb10-update"></a>Deverb10 · Update

Deverb1.0/InstallDeverb, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "Deverb10.doc" in line 33.". The rig cancelled the request for volume "Docs" in both runs.

### <a name="mus-misc-deverb10-pretend"></a>Deverb10 · Pretend

Deverb1.0/InstallDeverb, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondcave2_9-update"></a>DiamondCave2_9 · Update

Game2.9/InstallGame, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondcave2_9-pretend"></a>DiamondCave2_9 · Pretend

Game2.9/InstallGame, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondcavesii-novice"></a>DiamondCavesII · Novice

Update, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="game-misc-diamondcavesii-average"></a>DiamondCavesII · Average

Update, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-misc-diamondcavesii-expert"></a>DiamondCavesII · Expert

Update, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-misc-diamondcavesii-explorative"></a>DiamondCavesII · Explorative

Update, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="game-misc-diamondcavesii-update"></a>DiamondCavesII · Update

Update, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondcavesii-pretend"></a>DiamondCavesII · Pretend

Update, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondedit1_6-novice"></a>DiamondEdit1_6 · Novice

Editor1.6/InstallEditor, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="game-misc-diamondedit1_6-average"></a>DiamondEdit1_6 · Average

Editor1.6/InstallEditor, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-misc-diamondedit1_6-expert"></a>DiamondEdit1_6 · Expert

Editor1.6/InstallEditor, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-misc-diamondedit1_6-explorative"></a>DiamondEdit1_6 · Explorative

Editor1.6/InstallEditor, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="game-misc-diamondedit1_6-update"></a>DiamondEdit1_6 · Update

Editor1.6/InstallEditor, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondedit1_6-pretend"></a>DiamondEdit1_6 · Pretend

Editor1.6/InstallEditor, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondgfx1_1-novice"></a>DiamondGfx1_1 · Novice

Gfx1.1/InstallGfx, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="game-misc-diamondgfx1_1-average"></a>DiamondGfx1_1 · Average

Gfx1.1/InstallGfx, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-misc-diamondgfx1_1-expert"></a>DiamondGfx1_1 · Expert

Gfx1.1/InstallGfx, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-misc-diamondgfx1_1-explorative"></a>DiamondGfx1_1 · Explorative

Gfx1.1/InstallGfx, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="game-misc-diamondgfx1_1-update"></a>DiamondGfx1_1 · Update

Gfx1.1/InstallGfx, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondgfx1_1-pretend"></a>DiamondGfx1_1 · Pretend

Gfx1.1/InstallGfx, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondpref1-3-novice"></a>DiamondPref1.3 · Novice

Prefs1.3/InstallPrefs, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="game-misc-diamondpref1-3-average"></a>DiamondPref1.3 · Average

Prefs1.3/InstallPrefs, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-misc-diamondpref1-3-expert"></a>DiamondPref1.3 · Expert

Prefs1.3/InstallPrefs, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-misc-diamondpref1-3-explorative"></a>DiamondPref1.3 · Explorative

Prefs1.3/InstallPrefs, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="game-misc-diamondpref1-3-update"></a>DiamondPref1.3 · Update

Prefs1.3/InstallPrefs, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondpref1-3-pretend"></a>DiamondPref1.3 · Pretend

Prefs1.3/InstallPrefs, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondsfx1_2-novice"></a>DiamondSfx1_2 · Novice

Sfx1.2/InstallSfx, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="game-misc-diamondsfx1_2-average"></a>DiamondSfx1_2 · Average

Sfx1.2/InstallSfx, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-misc-diamondsfx1_2-expert"></a>DiamondSfx1_2 · Expert

Sfx1.2/InstallSfx, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-misc-diamondsfx1_2-explorative"></a>DiamondSfx1_2 · Explorative

Sfx1.2/InstallSfx, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="game-misc-diamondsfx1_2-update"></a>DiamondSfx1_2 · Update

Sfx1.2/InstallSfx, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondsfx1_2-pretend"></a>DiamondSfx1_2 · Pretend

Sfx1.2/InstallSfx, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondtools17-novice"></a>DiamondTools17 · Novice

This package has several install scripts and none is the main one: each of its 4 scripts runs on its own (the user, 2026-12-12): Editor1.1/InstallEditor, Gfx1.0/InstallGfx, Prefs1.1/InstallPrefs, Sfx1.0/InstallSfx. The cell is PASS only when every one is PASS.

Part 1 of 4, Editor1.1/InstallEditor: PASS. Editor1.1/InstallEditor, InstallerLG 75ed5d2. Both end alike with nothing installed.

Part 2 of 4, Gfx1.0/InstallGfx: PASS. Gfx1.0/InstallGfx, InstallerLG 75ed5d2. Both end alike with nothing installed.

Part 3 of 4, Prefs1.1/InstallPrefs: PASS. Prefs1.1/InstallPrefs, InstallerLG 75ed5d2. Both end alike with nothing installed.

Part 4 of 4, Sfx1.0/InstallSfx: PASS. Sfx1.0/InstallSfx, InstallerLG 75ed5d2. Both end alike with nothing installed.

### <a name="game-misc-diamondtools17-average"></a>DiamondTools17 · Average

This package has several install scripts and none is the main one: each of its 4 scripts runs on its own (the user, 2026-12-12): Editor1.1/InstallEditor, Gfx1.0/InstallGfx, Prefs1.1/InstallPrefs, Sfx1.0/InstallSfx. The cell is PASS only when every one is PASS.

Part 1 of 4, Editor1.1/InstallEditor: PASS. Editor1.1/InstallEditor, InstallerLG 3705439. Both end alike with nothing installed.

Part 2 of 4, Gfx1.0/InstallGfx: PASS. Gfx1.0/InstallGfx, InstallerLG 3705439. Both end alike with nothing installed.

Part 3 of 4, Prefs1.1/InstallPrefs: PASS. Prefs1.1/InstallPrefs, InstallerLG 3705439. Both end alike with nothing installed.

Part 4 of 4, Sfx1.0/InstallSfx: PASS. Sfx1.0/InstallSfx, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-misc-diamondtools17-expert"></a>DiamondTools17 · Expert

This package has several install scripts and none is the main one: each of its 4 scripts runs on its own (the user, 2026-12-12): Editor1.1/InstallEditor, Gfx1.0/InstallGfx, Prefs1.1/InstallPrefs, Sfx1.0/InstallSfx. The cell is PASS only when every one is PASS.

Part 1 of 4, Editor1.1/InstallEditor: PASS. Editor1.1/InstallEditor, InstallerLG d20775f. Both end alike with nothing installed.

Part 2 of 4, Gfx1.0/InstallGfx: PASS. Gfx1.0/InstallGfx, InstallerLG d20775f. Both end alike with nothing installed.

Part 3 of 4, Prefs1.1/InstallPrefs: PASS. Prefs1.1/InstallPrefs, InstallerLG d20775f. Both end alike with nothing installed.

Part 4 of 4, Sfx1.0/InstallSfx: PASS. Sfx1.0/InstallSfx, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-misc-diamondtools17-explorative"></a>DiamondTools17 · Explorative

This package has several install scripts and none is the main one: each of its 4 scripts runs on its own (the user, 2026-12-12): Editor1.1/InstallEditor, Gfx1.0/InstallGfx, Prefs1.1/InstallPrefs, Sfx1.0/InstallSfx. The cell is PASS only when every one is PASS.

Part 1 of 4, Editor1.1/InstallEditor: PASS. Editor1.1/InstallEditor, InstallerLG ce697ad. Both end alike with nothing installed.

Part 2 of 4, Gfx1.0/InstallGfx: PASS. Gfx1.0/InstallGfx, InstallerLG ce697ad. Both end alike with nothing installed.

Part 3 of 4, Prefs1.1/InstallPrefs: PASS. Prefs1.1/InstallPrefs, InstallerLG ce697ad. Both end alike with nothing installed.

Part 4 of 4, Sfx1.0/InstallSfx: PASS. Sfx1.0/InstallSfx, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="game-misc-diamondtools17-update"></a>DiamondTools17 · Update

This package has several install scripts and none is the main one: each of its 4 scripts runs on its own (the user, 2026-12-12): Editor1.1/InstallEditor, Gfx1.0/InstallGfx, Prefs1.1/InstallPrefs, Sfx1.0/InstallSfx. The cell is PASS only when every one is PASS.

Part 1 of 4, Editor1.1/InstallEditor: PASS. Editor1.1/InstallEditor, InstallerLG 94b9733. Both end alike with nothing installed.

Part 2 of 4, Gfx1.0/InstallGfx: PASS. Gfx1.0/InstallGfx, InstallerLG 94b9733. Both end alike with nothing installed.

Part 3 of 4, Prefs1.1/InstallPrefs: PASS. Prefs1.1/InstallPrefs, InstallerLG 94b9733. Both end alike with nothing installed.

Part 4 of 4, Sfx1.0/InstallSfx: PASS. Sfx1.0/InstallSfx, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-misc-diamondtools17-pretend"></a>DiamondTools17 · Pretend

This package has several install scripts and none is the main one: each of its 4 scripts runs on its own (the user, 2026-12-12): Editor1.1/InstallEditor, Gfx1.0/InstallGfx, Prefs1.1/InstallPrefs, Sfx1.0/InstallSfx. The cell is PASS only when every one is PASS.

Part 1 of 4, Editor1.1/InstallEditor: PASS. Editor1.1/InstallEditor, InstallerLG 94b9733. Both end alike with nothing installed.

Part 2 of 4, Gfx1.0/InstallGfx: PASS. Gfx1.0/InstallGfx, InstallerLG 94b9733. Both end alike with nothing installed.

Part 3 of 4, Prefs1.1/InstallPrefs: PASS. Prefs1.1/InstallPrefs, InstallerLG 94b9733. Both end alike with nothing installed.

Part 4 of 4, Sfx1.0/InstallSfx: PASS. Sfx1.0/InstallSfx, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-sci-dig_universe-update"></a>Dig_Universe · Update

DigitalUniverseDemo/DUDemo-Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="misc-sci-dig_universe-pretend"></a>Dig_Universe · Pretend

DigitalUniverseDemo/DUDemo-Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "DU:libs/iff.library" in line 84.". The rig cancelled the request for volume "DU" in both runs.

### <a name="digilab-v2-0-update"></a>DigiLab v2.0 · Update

HDinstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digilab-v2-0-pretend"></a>DigiLab v2.0 · Pretend

HDinstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digilab-v3-0-explorative"></a>DigiLab v3.0 · Explorative

HDinstall, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DigiLab3" in line 27.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Fonts/DigiLab (dir ----rwed); only in B System:Fonts/DigiLab.font (524 bytes ----rw-d); only in B System:Fonts/DigiLab/5 (640 bytes h-p-rwed); only in B System:Fonts/DigiLab/8 (1432 bytes ----rwed); only in B System:Fonts/DigiPL (dir ----rwed); only in B System:Fonts/DigiPL.font (264 bytes ----rwed); only in B System:Fonts/DigiPL/8 (2616 bytes ----rwed); only in B System:Libs/rep.library (18324 bytes ----rwed); only in B System:Libs/req.library (18324 bytes ----rwed); only in B Work:Explore New (dir ----rwed); and 5 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="digilab-v3-0-update"></a>DigiLab v3.0 · Update

HDinstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digilab-v3-0-pretend"></a>DigiLab v3.0 · Pretend

HDinstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digita-organiser-update"></a>Digita Organiser · Update

Install Organiser, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digita-organiser-pretend"></a>Digita Organiser · Pretend

Install Organiser, InstallerLG 94b9733. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="digita-organiser-96-plus-pack-pretend"></a>Digita Organiser 96 Plus Pack · Pretend

Install 96 Plus Pack, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="digita-organiser-v1-1-update"></a>Digita Organiser v1.1 · Update

Install Organiser, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digita-organiser-v1-1-pretend"></a>Digita Organiser v1.1 · Pretend

Install Organiser, InstallerLG 94b9733. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="digita-organiser-v2-0-update"></a>Digita Organiser v2.0 · Update

Install Organiser, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digita-organiser-v2-0-pretend"></a>Digita Organiser v2.0 · Pretend

Install Organiser, InstallerLG 94b9733. Both end alike and leave the same results. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="digita-print-manager-v2-aga-pretend"></a>Digita Print Manager v2 AGA · Pretend

Install-Driver, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Temp:Digita-PinPref.info" in line 1176.". The rig cancelled the request for volume "Temp" in both runs.

### <a name="digital-image-average"></a>Digital Image · Average

Installation, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="digital-image-expert"></a>Digital Image · Expert

Installation, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="digital-image-update"></a>Digital Image · Update

Installation, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digital-image-pretend"></a>Digital Image · Pretend

Installation, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digital-sound-studio-v2-03-update"></a>Digital Sound Studio v2.03 · Update

Install_DSS8+, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="digital-sound-studio-v2-03-pretend"></a>Digital Sound Studio v2.03 · Pretend

Install_DSS8+, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="gfx-edit-digitalimaged-novice"></a>DigitalImageD · Novice

Installation, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DigitalImage_Demo:bin" in line 68.".

### <a name="gfx-edit-digitalimaged-average"></a>DigitalImageD · Average

Installation, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="gfx-edit-digitalimaged-expert"></a>DigitalImageD · Expert

Installation, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DigitalImage_Demo:bin" in line 68.".

### <a name="gfx-edit-digitalimaged-explorative"></a>DigitalImageD · Explorative

Installation, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DigitalImage_Demo:bin" in line 68.". The rig cancelled the request for volume "DigitalImage_Demo" in both runs.

### <a name="gfx-edit-digitalimaged-update"></a>DigitalImageD · Update

Installation, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DigitalImage_Demo:bin" in line 68.". The rig cancelled the request for volume "DigitalImage_Demo" in both runs.

### <a name="gfx-edit-digitalimaged-pretend"></a>DigitalImageD · Pretend

Installation, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DigitalImage_Demo:bin" in line 68.". The rig cancelled the request for volume "DigitalImage_Demo" in both runs.

### <a name="util-dir-dir2html1-1pl-novice"></a>Dir2HTML1.1PL · Novice

dir2html1.1pl/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "dir2html.catalog" in line 20.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/dir2html.catalog (2422 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-dir-dir2html1-1pl-average"></a>Dir2HTML1.1PL · Average

dir2html1.1pl/Install, InstallerLG 3705439. The script copies into System:Locale/Catalogs/Polski, which the rig does not have. Commodore's Installer 44.10 neither creates nor copies into them, with no error, and ends; InstallerLG creates them and installs there. Those drawers and what is in them are all that differ (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/dir2html.catalog (2422 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's rule of 2026-12-07, which holds when Commodore's says nothing too: AF-ArTKanoidSkin, 2026-12-14).

### <a name="util-dir-dir2html1-1pl-expert"></a>Dir2HTML1.1PL · Expert

dir2html1.1pl/Install, InstallerLG d20775f. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "dir2html.catalog" in line 20.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/dir2html.catalog (2422 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-dir-dir2html1-1pl-explorative"></a>Dir2HTML1.1PL · Explorative

dir2html1.1pl/Install, InstallerLG ce697ad. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "dir2html.catalog" in line 20.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/dir2html.catalog (2422 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-dir-dir2html1-1pl-update"></a>Dir2HTML1.1PL · Update

dir2html1.1pl/Install, InstallerLG 94b9733. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "dir2html.catalog" in line 20.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/dir2html.catalog (2422 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-dir-dir2html1-1pl-pretend"></a>Dir2HTML1.1PL · Pretend

dir2html1.1pl/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="text-misc-dirsscompareitacat-update"></a>DirSSCompareItaCat · Update

DirSSCompareItaCat/Install_DirSCompareItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="text-misc-dirsscompareitacat-pretend"></a>DirSSCompareItaCat · Pretend

DirSSCompareItaCat/Install_DirSCompareItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-dirscanner29pl-novice"></a>DirScanner29PL · Novice

dirscanner2.9pl/Install, InstallerLG b1d5aa3. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "DirScanner.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/DirScanner.catalog (3064 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-wb-dirscanner29pl-average"></a>DirScanner29PL · Average

dirscanner2.9pl/Install, InstallerLG 3705439. The script copies into System:Locale/Catalogs/Polski, which the rig does not have. Commodore's Installer 44.10 neither creates nor copies into them, with no error, and ends; InstallerLG creates them and installs there. Those drawers and what is in them are all that differ (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/DirScanner.catalog (3064 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's rule of 2026-12-07, which holds when Commodore's says nothing too: AF-ArTKanoidSkin, 2026-12-14).

### <a name="util-wb-dirscanner29pl-expert"></a>DirScanner29PL · Expert

dirscanner2.9pl/Install, InstallerLG d20775f. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DirScanner.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/DirScanner.catalog (3064 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-wb-dirscanner29pl-explorative"></a>DirScanner29PL · Explorative

dirscanner2.9pl/Install, InstallerLG ce697ad. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DirScanner.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/DirScanner.catalog (3064 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-wb-dirscanner29pl-update"></a>DirScanner29PL · Update

dirscanner2.9pl/Install, InstallerLG 94b9733. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DirScanner.catalog" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/DirScanner.catalog (3064 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-wb-dirscanner29pl-pretend"></a>DirScanner29PL · Pretend

dirscanner2.9pl/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cli-dirsize-update"></a>DirSize · Update

DirSize/Install_DirSize, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cli-dirsize-pretend"></a>DirSize · Pretend

DirSize/Install_DirSize, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dirwork-v2-1-update"></a>DirWork v2.1 · Update

Install-DirWork, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "DirWork_2:classes/datatypes/bmp.datatype" in line 318.".

### <a name="dirwork-v2-1-pretend"></a>DirWork v2.1 · Pretend

Install-DirWork, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "DirWork_2:classes/datatypes/bmp.datatype" in line 318.".

### <a name="direct-templates-update"></a>Direct Templates · Update

Install-Templates, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="direct-templates-pretend"></a>Direct Templates · Pretend

Install-Templates, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 136.".

### <a name="directory-opus-v4-0-average"></a>Directory Opus v4.0 · Average

InstallOpus, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="directory-opus-v4-0-expert"></a>Directory Opus v4.0 · Expert

InstallOpus, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="directory-opus-v4-0-explorative"></a>Directory Opus v4.0 · Explorative

InstallOpus, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="directory-opus-v4-0-update"></a>Directory Opus v4.0 · Update

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v4-0-pretend"></a>Directory Opus v4.0 · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v4-10-novice"></a>Directory Opus v4.10 · Novice

InstallOpus, InstallerLG 45635d4. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:.info (564 bytes ----rw-d); only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136180 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (271156 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); only in B System:Libs/PowerPacker.Library (6036 bytes ----rwed); only in B System:S/ConfigOpus.HLP (40508 bytes ----rwed); only in B System:S/DirectoryOpus.HLP (29553 bytes ----rwed). Commodore's log ends with "TACKON: String argument expected in line 492.". Cause: the script's boot-floppy branch uses the variable of the install drawer, which only its hard-drive branch sets. Commodore's Installer 43.3 stops there before anything is copied; InstallerLG goes on and installs the floppy version to Sys:. PASS by design: InstallerLG takes an unset variable as an empty string where Commodore's Installer stops (the user, 2026-12-08). Counted as PASS (the user's decision, 2026-12-12).

### <a name="directory-opus-v4-10-average"></a>Directory Opus v4.10 · Average

InstallOpus, InstallerLG 3705439. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136180 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (271156 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Cause, as at Novice: the script uses a variable it never sets; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and goes on. Counted as PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16).

### <a name="directory-opus-v4-10-expert"></a>Directory Opus v4.10 · Expert

InstallOpus, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136180 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (271156 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Commodore's log ends with "TACKON: String argument expected in line 492.". Cause, as at Average: the line tackons onto a variable the script sets only on another path; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and goes on. Counted as PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16), carried to Expert by the rule of issue #104 (issue #127).

### <a name="directory-opus-v4-10-explorative"></a>Directory Opus v4.10 · Explorative

InstallOpus, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136180 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); only in B System:Libs/PowerPacker.Library (6036 bytes ----rwed); only in B System:S/ConfigOpus.HLP (40508 bytes ----rwed); and 1 more. Commodore's log ends with "TACKON: String argument expected in line 492.". Cause, as at Novice, Average and Expert: line 492 tackons onto DOpus_Dir, a variable the script sets only on other paths, and the seeded answers (No at line 125) take a path that leaves it unset. Commodore's Installer 44.10 stops there ("TACKON: String argument expected in line 492."); InstallerLG takes it as empty and installs the libraries, commands, help files and ConfigOpus, the same files as at Average. PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="directory-opus-v4-10-update"></a>Directory Opus v4.10 · Update

InstallOpus, InstallerLG 94b9733. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136180 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (271156 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Commodore's log ends with "TACKON: String argument expected in line 492.". Cause: on the update run the script stores the value of a (copyfiles) (a number) in its install-drawer variable and later passes that to (tackon); Commodore's Installer 44.10 stops there, InstallerLG takes the number and installs the rest. InstallerLG takes a number or an unset variable where Commodore's wants a string, on purpose: counted as PASS: unset variable / number (2026-12-08) (issue #111).

### <a name="directory-opus-v4-10-pretend"></a>Directory Opus v4.10 · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "TACKON: String argument expected in line 492.".

### <a name="directory-opus-v4-11-novice"></a>Directory Opus v4.11 · Novice

InstallOpus, InstallerLG 45635d4. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:.info (564 bytes ----rw-d); only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136444 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (271984 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); only in B System:Libs/PowerPacker.Library (6036 bytes ----rwed); only in B System:S/ConfigOpus.HLP (40508 bytes ----rwed); only in B System:S/DirectoryOpus.HLP (29553 bytes ----rwed). Commodore's log ends with "TACKON: String argument expected in line 504.". Cause: the script's boot-floppy branch uses the variable of the install drawer, which only its hard-drive branch sets. Commodore's Installer 43.3 stops there before anything is copied; InstallerLG goes on and installs the floppy version to Sys:. PASS by design: InstallerLG takes an unset variable as an empty string where Commodore's Installer stops (the user, 2026-12-08). Counted as PASS (the user's decision, 2026-12-12).

### <a name="directory-opus-v4-11-average"></a>Directory Opus v4.11 · Average

InstallOpus, InstallerLG 3705439. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136444 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (271984 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Cause, as at Novice: the script uses a variable it never sets; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and goes on. Counted as PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16).

### <a name="directory-opus-v4-11-expert"></a>Directory Opus v4.11 · Expert

InstallOpus, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136444 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (271984 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Commodore's log ends with "TACKON: String argument expected in line 504.". Cause, as at Average: the line tackons onto a variable the script sets only on another path; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and goes on. Counted as PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16), carried to Expert by the rule of issue #104 (issue #127).

### <a name="directory-opus-v4-11-explorative"></a>Directory Opus v4.11 · Explorative

InstallOpus, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136444 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); only in B System:Libs/PowerPacker.Library (6036 bytes ----rwed); only in B System:S/ConfigOpus.HLP (40508 bytes ----rwed); and 1 more. Commodore's log ends with "TACKON: String argument expected in line 504.". Cause, as at Novice, Average and Expert, and as Directory Opus v4.10 at this level: line 504 tackons onto DOpus_Dir, a variable the script sets only on other paths, and the seeded answers (No at line 125) take a path that leaves it unset. Commodore's Installer 44.10 stops there ("TACKON: String argument expected in line 504."); InstallerLG takes it as empty and installs the libraries, commands, help files and ConfigOpus. PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="directory-opus-v4-11-update"></a>Directory Opus v4.11 · Update

InstallOpus, InstallerLG 94b9733. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (12560 bytes ----rwed); only in B System:C/DOpus_Print (21908 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (136444 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (271984 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63448 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Commodore's log ends with "TACKON: String argument expected in line 504.". Cause, as for v4.10: on the update run the script stores the value of a (copyfiles) (a number) in its install-drawer variable and later passes that to (tackon); Commodore's Installer 44.10 stops there, InstallerLG takes the number and installs the rest. InstallerLG takes a number or an unset variable where Commodore's wants a string, on purpose: counted as PASS: unset variable / number (2026-12-08) (issue #111).

### <a name="directory-opus-v4-11-pretend"></a>Directory Opus v4.11 · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "TACKON: String argument expected in line 504.".

### <a name="directory-opus-v4-12-novice"></a>Directory Opus v4.12 · Novice

InstallOpus, InstallerLG 45635d4. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:.info (564 bytes ----rw-d); only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (273256 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); only in B System:Libs/PowerPacker.Library (6036 bytes ----rwed); only in B System:S/ConfigOpus.HLP (40508 bytes ----rwed); only in B System:S/DirectoryOpus.HLP (29553 bytes ----rwed). Commodore's log ends with "TACKON: String argument expected in line 504.". Cause: the script's boot-floppy branch uses the variable of the install drawer, which only its hard-drive branch sets. Commodore's Installer 43.3 stops there before anything is copied; InstallerLG goes on and installs the floppy version to Sys:. PASS by design: InstallerLG takes an unset variable as an empty string where Commodore's Installer stops (the user, 2026-12-08). Counted as PASS (the user's decision, 2026-12-12).

### <a name="directory-opus-v4-12-average"></a>Directory Opus v4.12 · Average

InstallOpus, InstallerLG 3705439. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (273256 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Cause, as at Novice: the script uses a variable it never sets; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and goes on. Counted as PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16).

### <a name="directory-opus-v4-12-expert"></a>Directory Opus v4.12 · Expert

InstallOpus, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (273256 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Commodore's log ends with "TACKON: String argument expected in line 504.". Cause, as at Average: the line tackons onto a variable the script sets only on another path; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and goes on. Counted as PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16), carried to Expert by the rule of issue #104 (issue #127).

### <a name="directory-opus-v4-12-explorative"></a>Directory Opus v4.12 · Explorative

InstallOpus, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); only in B System:Libs/PowerPacker.Library (6036 bytes ----rwed); only in B System:S/ConfigOpus.HLP (40508 bytes ----rwed); and 1 more. Commodore's log ends with "TACKON: String argument expected in line 504.". Cause, as at Novice, Average and Expert, and as Directory Opus v4.10 and v4.11 at this level: line 504 tackons onto DOpus_Dir, a variable the script sets only on other paths, and the seeded answers (No at line 125) take a path that leaves it unset. Commodore's Installer 44.10 stops there ("TACKON: String argument expected in line 504."); InstallerLG takes it as empty and installs the libraries, commands, help files and ConfigOpus. PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="directory-opus-v4-12-update"></a>Directory Opus v4.12 · Update

InstallOpus, InstallerLG 94b9733. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (273256 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Commodore's log ends with "TACKON: String argument expected in line 504.". Cause, as for v4.10 and v4.11: on the update run the script stores the value of a (copyfiles) (a number) in its install-drawer variable and later passes that to (tackon); Commodore's Installer 44.10 stops there, InstallerLG takes the number and installs the rest. InstallerLG takes a number or an unset variable where Commodore's wants a string, on purpose: counted as PASS: unset variable / number (2026-12-08) (issue #111).

### <a name="directory-opus-v4-12-pretend"></a>Directory Opus v4.12 · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "TACKON: String argument expected in line 504.".

### <a name="directory-opus-v4-12a-update"></a>Directory Opus v4.12A · Update

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v4-12a-pretend"></a>Directory Opus v4.12A · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Dopus_Install:" in line 122.". The rig cancelled the request for volume "Dopus_Install" in both runs.

### <a name="directory-opus-v5-0-update"></a>Directory Opus v5.0 · Update

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v5-0-pretend"></a>Directory Opus v5.0 · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Opus5/wbstartup/Opus5_Startup" in line 157.".

### <a name="directory-opus-v5-11-update"></a>Directory Opus v5.11 · Update

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v5-11-pretend"></a>Directory Opus v5.11 · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Opus5/wbstartup/Opus5_Startup" in line 157.".

### <a name="directory-opus-v5-5-1996-gp-software-novice"></a>Directory Opus v5.5 (1996)(GP Software) · Novice

InstallOpus, InstallerLG e0927c1. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-1996-gp-software-average"></a>Directory Opus v5.5 (1996)(GP Software) · Average

InstallOpus, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-1996-gp-software-expert"></a>Directory Opus v5.5 (1996)(GP Software) · Expert

InstallOpus, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-1996-gp-software-update"></a>Directory Opus v5.5 (1996)(GP Software) · Update

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-1996-gp-software-pretend"></a>Directory Opus v5.5 (1996)(GP Software) · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-1996-08-20-gp-software-novice"></a>Directory Opus v5.5 (1996-08-20)(GP Software) · Novice

InstallOpus, InstallerLG e0927c1. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-1996-08-20-gp-software-average"></a>Directory Opus v5.5 (1996-08-20)(GP Software) · Average

InstallOpus, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-1996-08-20-gp-software-expert"></a>Directory Opus v5.5 (1996-08-20)(GP Software) · Expert

InstallOpus, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-1996-08-20-gp-software-update"></a>Directory Opus v5.5 (1996-08-20)(GP Software) · Update

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-1996-08-20-gp-software-pretend"></a>Directory Opus v5.5 (1996-08-20)(GP Software) · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-magellan-update-novice"></a>Directory Opus v5.5 Magellan Update · Novice

Install_Opus_Magellan, InstallerLG e0927c1. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-magellan-update-average"></a>Directory Opus v5.5 Magellan Update · Average

Install_Opus_Magellan, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-magellan-update-expert"></a>Directory Opus v5.5 Magellan Update · Expert

Install_Opus_Magellan, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-magellan-update-explorative"></a>Directory Opus v5.5 Magellan Update · Explorative

Install_Opus_Magellan, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-magellan-update-update"></a>Directory Opus v5.5 Magellan Update · Update

Install_Opus_Magellan, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v5-5-magellan-update-pretend"></a>Directory Opus v5.5 Magellan Update · Pretend

Install_Opus_Magellan, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v5-61-magellan-update-novice"></a>Directory Opus v5.61 Magellan Update · Novice

Install_Opus_Magellan, InstallerLG e0927c1. Both end alike with nothing installed.

### <a name="directory-opus-v5-61-magellan-update-average"></a>Directory Opus v5.61 Magellan Update · Average

Install_Opus_Magellan, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="directory-opus-v5-61-magellan-update-expert"></a>Directory Opus v5.61 Magellan Update · Expert

Install_Opus_Magellan, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="directory-opus-v5-61-magellan-update-explorative"></a>Directory Opus v5.61 Magellan Update · Explorative

Install_Opus_Magellan, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="directory-opus-v5-61-magellan-update-update"></a>Directory Opus v5.61 Magellan Update · Update

Install_Opus_Magellan, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="directory-opus-v5-61-magellan-update-pretend"></a>Directory Opus v5.61 Magellan Update · Pretend

Install_Opus_Magellan, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dev-debug-disectv20b-average"></a>Disectv20b · Average

Disect.Install, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Disect/.info; System:Disect/Document/.info; System:Disect/Prefs/.info; System:Disect/SysSymbol/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Disect/.info (2811 bytes ----rwed); only in A System:Disect/Document/.info (2811 bytes ----rwed); only in A System:Disect/Prefs/.info (2811 bytes ----rwed); only in A System:Disect/SysSymbol/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dev-debug-disectv20b-expert"></a>Disectv20b · Expert

Disect.Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Disect/.info; System:Disect/Document/.info; System:Disect/Prefs/.info; System:Disect/SysSymbol/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Disect/.info (2811 bytes ----rwed); only in A System:Disect/Document/.info (2811 bytes ----rwed); only in A System:Disect/Prefs/.info (2811 bytes ----rwed); only in A System:Disect/SysSymbol/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dev-debug-disectv20b-explorative"></a>Disectv20b · Explorative

Disect.Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Disect/.info; Work:Disect/Document/.info; Work:Disect/Prefs/.info; Work:Disect/SysSymbol/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:Disect/.info (2811 bytes ----rwed); only in A Work:Disect/Document/.info (2811 bytes ----rwed); only in A Work:Disect/Prefs/.info (2811 bytes ----rwed); only in A Work:Disect/SysSymbol/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="dev-debug-disectv20b-update"></a>Disectv20b · Update

Disect.Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Tutorial/" in line 51.".

### <a name="dev-debug-disectv20b-pretend"></a>Disectv20b · Pretend

Disect.Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Tutorial/" in line 51.".

### <a name="diskexpander-v2-1-update"></a>DiskExpander v2.1 · Update

InstallHD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diskexpander-v2-1-pretend"></a>DiskExpander v2.1 · Pretend

InstallHD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-diskfull_v15-expert"></a>DiskFull_v15 · Expert

DiskFull/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info; System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed); only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="disk-misc-diskfull_v15-explorative"></a>DiskFull_v15 · Explorative

DiskFull/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="disk-misc-diskfull_v15-update"></a>DiskFull_v15 · Update

DiskFull/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-diskfull_v15-pretend"></a>DiskFull_v15 · Pretend

DiskFull/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="text-print-disklabelv1-8-update"></a>DiskLabelV1.8 · Update

DiskLabel/Installieren, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DiskLabel/DiskLabel" in line 44.".

### <a name="text-print-disklabelv1-8-pretend"></a>DiskLabelV1.8 · Pretend

DiskLabel/Installieren, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":DiskLabel/DiskLabel" in line 44.".

### <a name="text-print-disklabelv1-9-update"></a>DiskLabelV1.9 · Update

DiskLabel/Installieren, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="text-print-disklabelv1-9-pretend"></a>DiskLabelV1.9 · Pretend

DiskLabel/Installieren, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-disklibrarian-update"></a>DiskLibrarian · Update

DiskLibrarian.install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-disklibrarian-pretend"></a>DiskLibrarian · Pretend

DiskLibrarian.install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diskmagic-v1-0-update"></a>DiskMAGIC v1.0 · Update

Install-DiskMAGICHD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diskmagic-v1-0-pretend"></a>DiskMAGIC v1.0 · Pretend

Install-DiskMAGICHD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diskmagic-v2-96-update"></a>DiskMAGIC v2.96 · Update

INSTALL-DiskMAGIC2_HD, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="diskmagic-v2-96-pretend"></a>DiskMAGIC v2.96 · Pretend

INSTALL-DiskMAGIC2_HD, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dir-diskmaster27itacat-update"></a>DiskMaster27ItaCat · Update

DiskMaster27ItaCat/Install_DiskMaster2ItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dir-diskmaster27itacat-pretend"></a>DiskMaster27ItaCat · Pretend

DiskMaster27ItaCat/Install_DiskMaster2ItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-diskmimic-pretend"></a>DiskMimic · Pretend

DiskMimic/Install-DiskMimic, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-crypt-diskprot12-novice"></a>DiskProt12 · Novice

DiskProtection/Install, InstallerLG 4f89436. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-crypt-diskprot12-average"></a>DiskProt12 · Average

DiskProtection/Install, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-crypt-diskprot12-expert"></a>DiskProt12 · Expert

DiskProtection/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-crypt-diskprot12-explorative"></a>DiskProt12 · Explorative

DiskProtection/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="disksalv-3-v12-10-update"></a>DiskSalv 3 v12.10 · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disksalv-3-v12-10-pretend"></a>DiskSalv 3 v12.10 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disksalv-3-v12-11-update"></a>DiskSalv 3 v12.11 · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disksalv-3-v12-11-pretend"></a>DiskSalv 3 v12.11 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disksalv-four-v13-6f-update"></a>DiskSalv Four v13.6f · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disksalv-four-v13-6f-pretend"></a>DiskSalv Four v13.6f · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disksalv-v2-rev11-31-update"></a>DiskSalv v2 rev11.31 · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disksalv-v2-rev11-31-pretend"></a>DiskSalv v2 rev11.31 · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-801-900-ff891-disksalv2-update"></a>DiskSalv2-ff891 · Update

DiskSalv2/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-801-900-ff891-disksalv2-pretend"></a>DiskSalv2-ff891 · Pretend

DiskSalv2/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "T:DiskSalv/locale/catalogs" in line 158.".

### <a name="disk-salv-disksalvitacat-update"></a>DiskSalvItaCat · Update

DiskSalvItaCat/Install_DiskSalvItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-salv-disksalvitacat-pretend"></a>DiskSalvItaCat · Pretend

DiskSalvItaCat/Install_DiskSalvItaCat, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-salv-disksalv-update"></a>DiskSalv · Update

DiskSalv4/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-salv-disksalv-pretend"></a>DiskSalv · Pretend

DiskSalv4/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-arc-disksqueeze-expert"></a>DiskSqueeze · Expert

DiskSqueeze/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info; System:Devs/.info; RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed); only in A System:Devs/.info (2811 bytes ----rwed); only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-disksqueeze-explorative"></a>DiskSqueeze · Explorative

DiskSqueeze/Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:C/.info; System:Devs/.info; Work:.info; RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:C/.info (2811 bytes ----rwed); only in A System:Devs/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed); only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-arc-disksqueeze-update"></a>DiskSqueeze · Update

DiskSqueeze/Install, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="disk-misc-diskspr3-average"></a>Diskspr3 · Average

diskspare3.3/crunchdisk/Install, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="disk-misc-diskspr3-expert"></a>Diskspr3 · Expert

diskspare3.3/crunchdisk/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="disk-misc-diskspr3-update"></a>Diskspr3 · Update

diskspare3.3/crunchdisk/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-diskspr3-pretend"></a>Diskspr3 · Pretend

diskspare3.3/crunchdisk/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cli-displaybeeeep-expert"></a>DisplayBeeeep · Expert

DisplayBeep/Install/Install_DisplayBeep, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-cli-displaybeeeep-explorative"></a>DisplayBeeeep · Explorative

DisplayBeep/Install/Install_DisplayBeep, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "DisplayBeep" in line 75.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Explore.info (2811 bytes ----rwed); only in B System:Explore/DisplayBeep.guide (13925 bytes ----rwed); only in B System:Explore/DisplayBeep.guide.info (875 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub/DisplayBeep (160 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="util-cli-displaybeeeep-update"></a>DisplayBeeeep · Update

DisplayBeep/Install/Install_DisplayBeep, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cli-displaybeeeep-pretend"></a>DisplayBeeeep · Pretend

DisplayBeep/Install/Install_DisplayBeep, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="distant-suns-v4-2-novice"></a>Distant Suns v4.2 · Novice

Install, InstallerLG 7373e1d. Both stop at the same point, in a loop the script never leaves at Novice: it sets @default-dest to "" and repeats (askdir (default @default-dest)) while the answer is "", so every Proceed gives "" and the question comes back (seven times on each side). Both time out there with the same files on disk (none). Commodore's Installer 44.10 on AmigaOS 3.9. Counted as PASS: both stop at the same point with the same disk state (the user's decision, 2026-12-10).

### <a name="distant-suns-v4-2-explorative"></a>Distant Suns v4.2 · Explorative

Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="distant-suns-v5-0-average"></a>Distant Suns v5.0 · Average

Install DS 5.0, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="distant-suns-v5-0-expert"></a>Distant Suns v5.0 · Expert

Install DS 5.0, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="distant-suns-v5-0-explorative"></a>Distant Suns v5.0 · Explorative

Install DS 5.0, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Fonts/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Fonts/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="distant-suns-v5-0-pretend"></a>Distant Suns v5.0 · Pretend

Install DS 5.0, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dodizv3_0-update"></a>DoDIZv3_0 · Update

Install_DoDIZ, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-misc-dodizv3_0-pretend"></a>DoDIZv3_0 · Pretend

Install_DoDIZ, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-misc-dodizv3_0a_pch-novice"></a>DoDIZv3_0a_pch · Novice

Update_DoDIZv3, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-misc-dodizv3_0a_pch-average"></a>DoDIZv3_0a_pch · Average

Update_DoDIZv3, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-misc-dodizv3_0a_pch-expert"></a>DoDIZv3_0a_pch · Expert

Update_DoDIZv3, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-misc-dodizv3_0a_pch-explorative"></a>DoDIZv3_0a_pch · Explorative

Update_DoDIZv3, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dodizv3_0a_pch-update"></a>DoDIZv3_0a_pch · Update

Update_DoDIZv3, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dodizv3_0a_pch-pretend"></a>DoDIZv3_0a_pch · Pretend

Update_DoDIZv3, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dodizv3_0b_pch-novice"></a>DoDIZv3_0b_pch · Novice

Update_DoDIZv3, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-misc-dodizv3_0b_pch-average"></a>DoDIZv3_0b_pch · Average

Update_DoDIZv3, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-misc-dodizv3_0b_pch-expert"></a>DoDIZv3_0b_pch · Expert

Update_DoDIZv3, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-misc-dodizv3_0b_pch-explorative"></a>DoDIZv3_0b_pch · Explorative

Update_DoDIZv3, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dodizv3_0b_pch-update"></a>DoDIZv3_0b_pch · Update

Update_DoDIZv3, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dodizv3_0b_pch-pretend"></a>DoDIZv3_0b_pch · Pretend

Update_DoDIZv3, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-cli-doicon17-update"></a>DoIcon17 · Update

DoIcon17/Install-DoIcon, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cli-doicon17-pretend"></a>DoIcon17 · Pretend

DoIcon17/Install-DoIcon, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="gfx-misc-docma_1-6-average"></a>DocMa_1.6 · Average

DocMa/Install-DocMa, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Libs/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Libs/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="gfx-misc-docma_1-6-expert"></a>DocMa_1.6 · Expert

DocMa/Install-DocMa, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Libs/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Libs/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="gfx-misc-docma_1-6-explorative"></a>DocMa_1.6 · Explorative

DocMa/Install-DocMa, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Libs/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Libs/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="gfx-misc-docma_1-6-pretend"></a>DocMa_1.6 · Pretend

DocMa/Install-DocMa, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="gfx-misc-docma_1-6fix-update"></a>DocMa_1.6fix · Update

DocMa_1.6fix/Install-DocMa, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="gfx-misc-docma_1-6fix-pretend"></a>DocMa_1.6fix · Pretend

DocMa_1.6fix/Install-DocMa, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-dockbot-update"></a>DockBot · Update

DockBot/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-dockbot-pretend"></a>DockBot · Pretend

DockBot/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="whdload-de-games-dogsofwar-novice"></a>DogsOfWar · Novice

DogsOfWarHD/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-dogsofwar-average"></a>DogsOfWar · Average

DogsOfWarHD/Install, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-dogsofwar-expert"></a>DogsOfWar · Expert

DogsOfWarHD/Install, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-dogsofwar-explorative"></a>DogsOfWar · Explorative

DogsOfWarHD/Install, InstallerLG e25a985. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-dogsofwar-update"></a>DogsOfWar · Update

DogsOfWarHD/Install, InstallerLG b69c34a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="whdload-de-games-dogsofwar-pretend"></a>DogsOfWar · Pretend

DogsOfWarHD/Install, InstallerLG b69c34a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-shoot-doom64-novice"></a>Doom64 · Novice

Doom64/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-shoot-doom64-average"></a>Doom64 · Average

Doom64/Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-shoot-doom64-expert"></a>Doom64 · Expert

Doom64/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-shoot-doom64-explorative"></a>Doom64 · Explorative

Doom64/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-shoot-doom64-update"></a>Doom64 · Update

Doom64/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-shoot-doom64-pretend"></a>Doom64 · Pretend

Doom64/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-misc-doomgate08r3-novice"></a>DoomGATE08r3 · Novice

Doom/Install_DoomGATE, InstallerLG 7c4dce4. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3-average"></a>DoomGATE08r3 · Average

Doom/Install_DoomGATE, InstallerLG 3705439. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3-expert"></a>DoomGATE08r3 · Expert

Doom/Install_DoomGATE, InstallerLG d20775f. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3-explorative"></a>DoomGATE08r3 · Explorative

Doom/Install_DoomGATE, InstallerLG ce697ad. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3-update"></a>DoomGATE08r3 · Update

Doom/Install_DoomGATE, InstallerLG 94b9733. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3-pretend"></a>DoomGATE08r3 · Pretend

Doom/Install_DoomGATE, InstallerLG 94b9733. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3a-novice"></a>DoomGATE08r3a · Novice

Install_DoomGATE, InstallerLG 7c4dce4. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3a-average"></a>DoomGATE08r3a · Average

Install_DoomGATE, InstallerLG 3705439. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3a-expert"></a>DoomGATE08r3a · Expert

Install_DoomGATE, InstallerLG d20775f. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3a-explorative"></a>DoomGATE08r3a · Explorative

Install_DoomGATE, InstallerLG ce697ad. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3a-update"></a>DoomGATE08r3a · Update

Install_DoomGATE, InstallerLG 94b9733. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="util-misc-doomgate08r3a-pretend"></a>DoomGATE08r3a · Pretend

Install_DoomGATE, InstallerLG 94b9733. Commodore's Installer ran the script with line 48: (set @user-level 0) -> (user 0); line 69: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="game-edit-doopsidemo-novice"></a>DoopsiDemo · Novice

DoopsiInstall, InstallerLG 75ed5d2. Commodore's Installer ran the script with line 16: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="game-edit-doopsidemo-expert"></a>DoopsiDemo · Expert

DoopsiInstall, InstallerLG d20775f. Commodore's Installer ran the script with line 16: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="game-edit-doopsidemo-explorative"></a>DoopsiDemo · Explorative

DoopsiInstall, InstallerLG ce697ad. Commodore's Installer ran the script with line 16: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="game-edit-doopsidemo-update"></a>DoopsiDemo · Update

DoopsiInstall, InstallerLG 94b9733. Commodore's Installer ran the script with line 16: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="game-edit-doopsidemo-pretend"></a>DoopsiDemo · Pretend

DoopsiInstall, InstallerLG 94b9733. Commodore's Installer ran the script with line 16: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "/libs/locator.library" in line 182.".

### <a name="util-dopus-dopus511d-novice"></a>Dopus511D · Novice

Update_Dopus511, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511d-average"></a>Dopus511D · Average

Update_Dopus511, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus511d-expert"></a>Dopus511D · Expert

Update_Dopus511, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511d-explorative"></a>Dopus511D · Explorative

Update_Dopus511, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511d-update"></a>Dopus511D · Update

Update_Dopus511, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511d-pretend"></a>Dopus511D · Pretend

Update_Dopus511, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "OLDOPUS" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511-novice"></a>Dopus511 · Novice

LhADir/Install LhADir, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511-average"></a>Dopus511 · Average

LhADir/Install LhADir, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="util-dopus-dopus511-expert"></a>Dopus511 · Expert

LhADir/Install LhADir, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-dopus511-explorative"></a>Dopus511 · Explorative

LhADir/Install LhADir, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511-update"></a>Dopus511 · Update

LhADir/Install LhADir, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dopus-dopus511-pretend"></a>Dopus511 · Pretend

LhADir/Install LhADir, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="dev-c-dorkalize-average"></a>Dorkalize · Average

Dorkalize/Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="dev-c-dorkalize-explorative"></a>Dorkalize · Explorative

Dorkalize/Install, InstallerLG ce697ad. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "dorkafilter.dflt" in line 47.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:System/MUI/Libs/mui/BetterString.mcc (21068 bytes ----rwed); only in B System:System/MUI/Libs/mui/BetterString.mcp (6972 bytes ----rwed); only in B System:System/MUI/Libs/mui/NFloattext.mcc (4584 bytes ----rwed); only in B System:System/MUI/Libs/mui/NList.mcc (137292 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListview.mcc (7488 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListviews.mcp (32220 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New.info (2811 bytes ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub.info (2811 bytes ----rwed); and 13 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="doscontrol-v4-0-syntax"></a>DosControl v4.0 · Syntax

Install_DosControl is not a text file: after a four-letter header it is binary data, packed or encrypted, so it can't be parsed as it is stored. The parser of the Commodore Installer 43.3 rejects the script too ("unexpected character" on line 2), so neither installer can run it; counted as PASS, since InstallerLG agrees (the user's decision, 2026-12-12).

### <a name="doscontrol-v5-0f-average"></a>DosControl v5.0f · Average

Install_DosControl, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="doscontrol-v5-0f-expert"></a>DosControl v5.0f · Expert

Install_DosControl, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="doscontrol-v5-0f-update"></a>DosControl v5.0f · Update

Install_DosControl, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":s/DC_5.0" in line 53.".

### <a name="doscontrol-v5-0f-pretend"></a>DosControl v5.0f · Pretend

Install_DosControl, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer ":s/DC_5.0" in line 53.".

### <a name="doscontrol-v5-1c-average"></a>DosControl v5.1c · Average

Install_DosControl, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info; System:C/.info; System:Devs/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed); only in A System:C/.info (2811 bytes ----rwed); only in A System:Devs/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="doscontrol-v5-1c-expert"></a>DosControl v5.1c · Expert

Install_DosControl, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in A System:.info (2811 bytes ----rwed); only in B System:C/chdir (1888 bytes ----rwed); only in B System:Devs/dms.device (8012 bytes ----rwed); only in B System:Devs/dms.mountlist (367 bytes ----rwed). Commodore's log ends with "COPYFILES: No help text specified in line 163.". Cause: at line 163 the script has a (copyfiles) with a (prompt) and (confirm) but no (help); at Expert Commodore's Installer 44.10 shows the confirm, then stops with "COPYFILES: No help text specified in line 163.". InstallerLG goes on and copies chdir, dms.device and dms.mountlist; A's System:.info is the .info rule's case (2026-12-14). Counted as PASS (the user's decision on issue #128, 2026-12-19).

### <a name="doscontrol-v5-1c-explorative"></a>DosControl v5.1c · Explorative

Install_DosControl, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DF0:c" in line 46.". The rig cancelled the request for a volume in both runs.

### <a name="doscontrol-v5-1c-update"></a>DosControl v5.1c · Update

Install_DosControl, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DC_5.1.AppIcon.info" in line 105.".

### <a name="doscontrol-v5-1c-pretend"></a>DosControl v5.1c · Pretend

Install_DosControl, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="doscontrol-v5-2-average"></a>DosControl v5.2 · Average

Install_DosControl, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:.info; System:C/.info; System:Devs/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:.info (2811 bytes ----rwed); only in A System:C/.info (2811 bytes ----rwed); only in A System:Devs/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="doscontrol-v5-2-expert"></a>DosControl v5.2 · Expert

Install_DosControl, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in A System:.info (2811 bytes ----rwed); only in B System:C/chdir (1888 bytes ----rwed); only in B System:Devs/dms.device (8012 bytes ----rwed); only in B System:Devs/dms.mountlist (367 bytes ----rwed). Commodore's log ends with "COPYFILES: No help text specified in line 163.". Cause: at line 163 the script has a (copyfiles) with a (prompt) and (confirm) but no (help); at Expert Commodore's Installer 44.10 shows the confirm, then stops with "COPYFILES: No help text specified in line 163.". InstallerLG goes on and copies chdir, dms.device and dms.mountlist; A's System:.info is the .info rule's case (2026-12-14). Counted as PASS (the user's decision on issue #128, 2026-12-19).

### <a name="doscontrol-v5-2-explorative"></a>DosControl v5.2 · Explorative

Install_DosControl, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DF0:c" in line 46.". The rig cancelled the request for a volume in both runs.

### <a name="doscontrol-v5-2-update"></a>DosControl v5.2 · Update

Install_DosControl, InstallerLG 94b9733. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Libs/KD_Freq.library (48332 bytes ----rwed). Cause: the script copies KD_Freq.library with (copylib) (line 151); the library has no version string, and both Installers read its version as 0 (checked on slot 20, 2026-12-21). Commodore's first install left none in LIBS:, and for a versionless file and no file at the destination Commodore's Installer 44.10 copies nothing, InstallerLG copies it. PASS under the rule of issue #83 (the user, 2026-12-16: "PASS with a note.") and the user's decision on issue #171 ("Copy versionless when destination is missing").

### <a name="doscontrol-v5-2-pretend"></a>DosControl v5.2 · Pretend

Install_DosControl, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="doscontrol-v6-0m-novice"></a>DosControl v6.0m · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:DosControl.info (content 661 -> 661 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="doscontrol-v6-0m-explorative"></a>DosControl v6.0m · Explorative

Install_DosControl, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="doscontrol-v6-0m-update"></a>DosControl v6.0m · Update

Install_DosControl, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="doscontrol-v6-0m-pretend"></a>DosControl v6.0m · Pretend

Install_DosControl, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "t:DC_DIR_6.0" in line 4.".

### <a name="util-dir-doscontrol60-novice"></a>DosControl60 · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:DosControl.info (content 661 -> 661 bytes; known: the same icon but for an empty tool-type list or the order of its tool types).

### <a name="util-dir-doscontrol60-explorative"></a>DosControl60 · Explorative

Install_DosControl, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Bad parameters for copying from drawer in line 4.".

### <a name="util-dir-doscontrol60-update"></a>DosControl60 · Update

Install_DosControl, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dir-doscontrol60-pretend"></a>DosControl60 · Pretend

Install_DosControl, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "t:DC_DIR_6.0" in line 4.".

### <a name="util-boot-doswedge213-update"></a>DosWedge213 · Update

DosWedge/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-boot-doswedge213-pretend"></a>DosWedge213 · Pretend

DosWedge/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-www-downloadzeit-novice"></a>DownLoadZeit · Novice

Same results apart from known differences, not counted (the user, 2026-12-08): changed System:Fonts/XEN.font (content 1044 -> 1044 bytes; known: the same font sizes in another order).

### <a name="comm-www-downloadzeit-average"></a>DownLoadZeit · Average

Install, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-www-downloadzeit-expert"></a>DownLoadZeit · Expert

Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-www-downloadzeit-explorative"></a>DownLoadZeit · Explorative

Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-www-downloadzeit-update"></a>DownLoadZeit · Update

Install, InstallerLG 94b9733. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (RAM:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A RAM:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-www-downloadzeit-pretend"></a>DownLoadZeit · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-misc-dragondaemon-novice"></a>DragonDaemon · Novice

DragonDaemon107-Install/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-misc-dragondaemon-average"></a>DragonDaemon · Average

DragonDaemon107-Install/Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-misc-dragondaemon-expert"></a>DragonDaemon · Expert

DragonDaemon107-Install/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-misc-dragondaemon-explorative"></a>DragonDaemon · Explorative

DragonDaemon107-Install/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dragondaemon-update"></a>DragonDaemon · Update

DragonDaemon107-Install/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dragondaemon-pretend"></a>DragonDaemon · Pretend

DragonDaemon107-Install/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dragontools-update"></a>DragonTools · Update

DragonTools-Install/Install-DragonTools, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="drawstudio-v1-0-2-explorative"></a>DrawStudio v1.0.2 · Explorative

Cause: the MUI part unpacks a file whose name is one space, and its icon, into a temporary drawer and copies each file there with (copylib) (line 307); neither has a version string, and the destination drawer (the Explorative answer to the (askdir)) is new. For a versionless file and no file at the destination, Commodore's Installer 44.10 copies nothing, InstallerLG copies it (probe spname on slot 20, 2026-12-23: the same with a plain name). At Expert the drawer already holds both, and the disks are the same. PASS under the rule of issue #83 (the user, 2026-12-16: "PASS with a note.") and the user's decision on issue #171 ("Copy versionless when destination is missing").

### <a name="drawstudio-v1-0-2-update"></a>DrawStudio v1.0.2 · Update

Install-MUI, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="drawstudio-v1-0-2-pretend"></a>DrawStudio v1.0.2 · Pretend

Install-MUI, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "t:mui.inst/MUI" in line 299.".

### <a name="util-wb-drawergenie-pretend"></a>DrawerGenie · Pretend

DrawerGenie/InstallDrawerGenie, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-net-dropbox-handler-update"></a>DropBox-Handler · Update

DropBox-Handler/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-net-dropbox-handler-pretend"></a>DropBox-Handler · Pretend

DropBox-Handler/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-dropit-novice"></a>DropIt · Novice

DropIt!/Install.installer, InstallerLG 7c4dce4. Both end alike and leave the same results.

### <a name="util-wb-dropit-expert"></a>DropIt · Expert

DropIt!/Install.installer, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-dropit-update"></a>DropIt · Update

DropIt!/Install.installer, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-wb-dropit-pretend"></a>DropIt · Pretend

DropIt!/Install.installer, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-2play-duenix-update"></a>Duenix · Update

Install_Duenix, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-2play-duenix-pretend"></a>Duenix · Pretend

Install_Duenix, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-patch-dune_greek-novice"></a>Dune_Greek · Novice

Dune_Greek/Install_Translation, InstallerLG d4ad6bc. Both end alike with nothing installed.

### <a name="game-patch-dune_greek-average"></a>Dune_Greek · Average

Dune_Greek/Install_Translation, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-patch-dune_greek-expert"></a>Dune_Greek · Expert

Dune_Greek/Install_Translation, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="game-patch-dune_greek-explorative"></a>Dune_Greek · Explorative

Dune_Greek/Install_Translation, InstallerLG ce697ad. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-patch-dune_greek-update"></a>Dune_Greek · Update

Dune_Greek/Install_Translation, InstallerLG 94b9733. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-patch-dune_greek-pretend"></a>Dune_Greek · Pretend

Dune_Greek/Install_Translation, InstallerLG 94b9733. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-strat-dungeonkeeper-novice"></a>Dungeonkeeper · Novice

Dungeonkeeper_Install/Install, InstallerLG d20775f (uae_test_rig runs 20261219-033149 and 20261219-033518). At Novice the script's three (askdir)s give their default, Work:, and line 386 copies the data drawer (#fxdata, then Work:) to Work:Dungeonkeeper with (all). Commodore's Installer 44.10 copies Work: into its own copy, about 287 drawers deep, until the run times out; InstallerLG copies Work: into Work:Dungeonkeeper once and finishes. The script's defaults are wrong for this install; InstallerLG ends where 44.10 cannot. Counted as PASS (the user's decision on issue #129, 2026-12-19).

### <a name="game-strat-dungeonkeeper-average"></a>Dungeonkeeper · Average

PASS under the rule for a run where Commodore's Installer hangs or crashes and InstallerLG's result is judged alone (the user, 2026-12-10). With the default answers the script's (askdir) for a DungeonkeeperFX installation returns Work:, and (copyfiles (source #fxdata) (all)) copies all of Work: into Work:Dungeonkeeper. Commodore's Installer 44.10 fails with error #80000003 while copying, its title bar garbled; InstallerLG copies Work:'s drawers (not its own destination) and the game's files and ends with rc 0.

### <a name="game-strat-dungeonkeeper-expert"></a>Dungeonkeeper · Expert

PASS under the rule for a run where Commodore's Installer hangs or crashes and InstallerLG's result is judged alone (the user, 2026-12-10). As at Average: with the default answers the script's (askdir) for a DungeonkeeperFX installation returns Work:, and (copyfiles (source #fxdata) (all)) copies all of Work: into Work:Dungeonkeeper. Commodore's Installer 44.10 copies its own destination into itself, drawer within drawer, and fails with error #80000003; InstallerLG copies Work:'s drawers (not its own destination) and the game's files and shows the readme, which is where its 200 seconds ran out.

### <a name="game-strat-dungeonkeeper-pretend"></a>Dungeonkeeper · Pretend

Dungeonkeeper_Install/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="text-misc-dutch-novice"></a>Dutch · Novice

Install, InstallerLG 0092bb1. Both end alike with nothing installed.

### <a name="text-misc-dutch-average"></a>Dutch · Average

Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="text-misc-dutch-expert"></a>Dutch · Expert

Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="text-misc-dutch-explorative"></a>Dutch · Explorative

Install, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="text-misc-dutch-update"></a>Dutch · Update

Install, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="text-misc-dutch-pretend"></a>Dutch · Pretend

Install, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="comm-irc-dwarfxnw-novice"></a>DwarfxNW · Novice

DWaRFx-TNG/InstallDFX, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DWaRFx.Guide" in line 127.".

### <a name="comm-irc-dwarfxnw-average"></a>DwarfxNW · Average

DWaRFx-TNG/InstallDFX, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DWaRFx.Guide" in line 127.".

### <a name="comm-irc-dwarfxnw-expert"></a>DwarfxNW · Expert

DWaRFx-TNG/InstallDFX, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DWaRFx.Guide" in line 127.".

### <a name="comm-irc-dwarfxnw-explorative"></a>DwarfxNW · Explorative

DWaRFx-TNG/InstallDFX, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "AmIRC:" in line 315.". The rig cancelled the request for volume "AmIRC" in both runs.

### <a name="comm-irc-dwarfxnw-update"></a>DwarfxNW · Update

DWaRFx-TNG/InstallDFX, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DWaRFx.Guide" in line 127.". The rig cancelled the request for volume "AmIRC" in both runs.

### <a name="comm-irc-dwarfxnw-pretend"></a>DwarfxNW · Pretend

DWaRFx-TNG/InstallDFX, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "AmIRC:" in line 315.". The rig cancelled the request for volume "AmIRC" in both runs.

### <a name="comm-tcp-dwarfx-novice"></a>Dwarfx · Novice

DWaRFx-TNG/InstallDFX, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DWaRFx.Guide" in line 126.".

### <a name="comm-tcp-dwarfx-average"></a>Dwarfx · Average

DWaRFx-TNG/InstallDFX, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DWaRFx.Guide" in line 126.".

### <a name="comm-tcp-dwarfx-expert"></a>Dwarfx · Expert

DWaRFx-TNG/InstallDFX, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DWaRFx.Guide" in line 126.".

### <a name="comm-tcp-dwarfx-explorative"></a>Dwarfx · Explorative

DWaRFx-TNG/InstallDFX, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "AmIRC:" in line 325.". The rig cancelled the request for volume "amirc" and volume "AmIRC" in both runs.

### <a name="comm-tcp-dwarfx-update"></a>Dwarfx · Update

DWaRFx-TNG/InstallDFX, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "DWaRFx.Guide" in line 126.". The rig cancelled the request for volume "amirc" and volume "AmIRC" in both runs.

### <a name="comm-tcp-dwarfx-pretend"></a>Dwarfx · Pretend

DWaRFx-TNG/InstallDFX, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "AmIRC:" in line 325.". The rig cancelled the request for volume "amirc" and volume "AmIRC" in both runs.

### <a name="util-dir-dzdir-novice"></a>DzDir · Novice

DzDir/Install_DzDir, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 17.".

### <a name="util-dir-dzdir-expert"></a>DzDir · Expert

DzDir/Install_DzDir, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Prefs/Env-Archive/mui/.info; System:S/.info; Work:.info; ENV:mui/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in B System:Prefs/Env-Archive/Mui.info (2811 bytes ----rwed); only in A System:Prefs/Env-Archive/mui/.info (2811 bytes ----rwed); only in A System:S/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed); only in B ENV:Mui.info (2811 bytes ----rwed); only in A ENV:mui/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dir-dzdir-explorative"></a>DzDir · Explorative

DzDir/Install_DzDir, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Explore/.info; System:Prefs/Env-Archive/mui/.info; ENV:mui/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Explore/.info (2811 bytes ----rwed); only in B System:Prefs/Env-Archive/Mui.info (2811 bytes ----rwed); only in A System:Prefs/Env-Archive/mui/.info (2811 bytes ----rwed); only in B ENV:Mui.info (2811 bytes ----rwed); only in A ENV:mui/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-dir-dzdir-update"></a>DzDir · Update

DzDir/Install_DzDir, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 17.".

### <a name="util-dir-dzdir-pretend"></a>DzDir · Pretend

DzDir/Install_DzDir, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Copy file "viewtextline.rx" to "Rexx:".".

### <a name="util-conv-d64-i386-aros-novice"></a>d64.i386-aros · Novice

D64/Install, InstallerLG de3896e. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:C/d64 (10872 bytes ----rwed). Commodore's log ends with "TACKON: String argument expected in line 29.". Cause: line 29 copies with (dest (tackon #source @destination)), and #source is never set. Commodore's Installer 43.3 stops there ("TACKON: String argument expected") and installs nothing more; InstallerLG takes the unset variable as "" and installs into C:, as the script means. InstallerLG takes a number or an unset variable where Commodore's wants a string, on purpose (decision 2026-12-08). Counted as PASS (the user's decision, 2026-12-12).

### <a name="util-conv-d64-i386-aros-average"></a>d64.i386-aros · Average

D64/Install, InstallerLG d20775f. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "TACKON: String argument expected in line 29." there too, and that cell is PASS by the user's decision (see its note): only in B System:C/d64 (10872 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-conv-d64-i386-aros-expert"></a>d64.i386-aros · Expert

D64/Install, InstallerLG d20775f. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "TACKON: String argument expected in line 29." there too, and that cell is PASS by the user's decision (see its note): only in B System:C/d64 (10872 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-conv-d64-i386-aros-explorative"></a>d64.i386-aros · Explorative

D64/Install, InstallerLG ce697ad. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "TACKON: String argument expected in line 29." there too, and that cell is PASS by the user's decision (see its note): only in B Work:Explore Dir/d64 (10872 bytes ----rwed). The Explorative seed's drawer Work:Explore Dir (Rig:explore.txt) stands for System:C there (issue #134). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-conv-d64-i386-aros-update"></a>d64.i386-aros · Update

D64/Install, InstallerLG 94b9733. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "TACKON: String argument expected in line 29." there too, and that cell is PASS by the user's decision (see its note): only in B System:C/d64 (10872 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="util-conv-d64-i386-aros-pretend"></a>d64.i386-aros · Pretend

D64/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "TACKON: String argument expected in line 29.".

### <a name="comm-bbs-dcn_lv10-novice"></a>dCN_LV10 · Novice

Install dCN!ViewLog v1.o, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-dcn_lv10-average"></a>dCN_LV10 · Average

Install dCN!ViewLog v1.o, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-dcn_lv10-expert"></a>dCN_LV10 · Expert

Install dCN!ViewLog v1.o, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-dcn_lv10-explorative"></a>dCN_LV10 · Explorative

Install dCN!ViewLog v1.o, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "FAME" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-dcn_lv10-update"></a>dCN_LV10 · Update

Install dCN!ViewLog v1.o, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "FAME" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-dcn_lv10-pretend"></a>dCN_LV10 · Pretend

Install dCN!ViewLog v1.o, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "FAME" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-dcn_mt20-novice"></a>dCN_MT20 · Novice

(copyfiles (source #sourcedir) (dest #destdir) ...) (line 122) copies to FAME:Doors, and the rig has no FAME: (the FAME BBS). Both Installers put up "Please insert volume FAME", which the rig answers with Cancel. Commodore's Installer 43.3 takes the Cancel as a failed copy and stops with an error (rc 20): "COPYFILES: Couldn't create directory 'FAME:Doors' in line 122". InstallerLG puts the requester up again after the Cancel; after the second Cancel the Amiga stops answering the rig (RigCtl, no screen after that), and the run times out (100 s). The same on 7c4dce4 and de3896e.

dCN!mULTiTOP/Install dCN!mULTiTOP, InstallerLG 9493985. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "FAME:Doors" in line 122.".

### <a name="comm-bbs-dcn_mt20-average"></a>dCN_MT20 · Average

dCN!mULTiTOP/Install dCN!mULTiTOP, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-bbs-dcn_mt20-expert"></a>dCN_MT20 · Expert

dCN!mULTiTOP/Install dCN!mULTiTOP, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "FAME:Doors" in line 122.".

### <a name="comm-bbs-dcn_mt20-explorative"></a>dCN_MT20 · Explorative

dCN!mULTiTOP/Install dCN!mULTiTOP, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "FAME:Doors" in line 122.". The rig cancelled the request for volume "FAME" in both runs.

### <a name="comm-bbs-dcn_mt20-update"></a>dCN_MT20 · Update

dCN!mULTiTOP/Install dCN!mULTiTOP, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "FAME:Doors" in line 122.". The rig cancelled the request for volume "FAME" in both runs.

### <a name="comm-bbs-dcn_mt20-pretend"></a>dCN_MT20 · Pretend

dCN!mULTiTOP/Install dCN!mULTiTOP, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "FAME" in Commodore's run.

### <a name="comm-bbs-dcn_z20-novice"></a>dCN_Z20 · Novice

dCN!ZiPPY/Install dCN!ZiPPY, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "FAME:Doors" in line 102.".

### <a name="comm-bbs-dcn_z20-average"></a>dCN_Z20 · Average

dCN!ZiPPY/Install dCN!ZiPPY, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-bbs-dcn_z20-expert"></a>dCN_Z20 · Expert

dCN!ZiPPY/Install dCN!ZiPPY, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "FAME:Doors" in line 102.".

### <a name="comm-bbs-dcn_z20-explorative"></a>dCN_Z20 · Explorative

dCN!ZiPPY/Install dCN!ZiPPY, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "FAME:Doors" in line 102.". The rig cancelled the request for volume "FAME" in both runs.

### <a name="comm-bbs-dcn_z20-update"></a>dCN_Z20 · Update

dCN!ZiPPY/Install dCN!ZiPPY, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "FAME:Doors" in line 102.". The rig cancelled the request for volume "FAME" in both runs.

### <a name="comm-bbs-dcn_z20-pretend"></a>dCN_Z20 · Pretend

dCN!ZiPPY/Install dCN!ZiPPY, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "FAME" in Commodore's run.

### <a name="comm-bbs-d_new310-novice"></a>d_new310 · Novice

dRE!NEW_PUB/Install/Weektop.install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!NEW" in line 84.".

### <a name="comm-bbs-d_new310-average"></a>d_new310 · Average

dRE!NEW_PUB/Install/Weektop.install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-bbs-d_new310-expert"></a>d_new310 · Expert

dRE!NEW_PUB/Install/Weektop.install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!NEW" in line 84.".

### <a name="comm-bbs-d_new310-explorative"></a>d_new310 · Explorative

dRE!NEW_PUB/Install/Weektop.install, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Explore/dRE!NEW/dRE!NEW (9956 bytes ----rwed); only in B System:Explore/dRE!NEW/dRE!NEW.header (1084 bytes ----rwed); only in B System:Explore/dRE!NEW/dRE!NEW.info (1647 bytes ----rwed); only in B System:Explore/dRE!NEW/Guides/dRE!NEW.guide (14857 bytes ----rwed); only in B System:Explore/dRE!NEW/Guides/dRE!NEW.guide.info (1189 bytes ----rwed); only in B System:Libs/DRE.library (5624 bytes ----rwed); only in B System:Libs/FAME.library (8096 bytes ----rwed). Commodore's log ends with "COPYFILES: No help text specified in line 87.". The rig cancelled the request for volume "FAME" in InstallerLG's run. Cause: issue #170 (as #128). The seed gave the doors drawer as System:Explore, so the script gets past line 84, where both stop at the other levels, to a (copyfiles ... (confirm)) without (help) at line 87. Commodore's Installer 44.10 stops on the missing help text; InstallerLG asks and installs. Counted as PASS (the user's decision on issue #170, 2026-12-20, as #128).

### <a name="comm-bbs-d_new310-update"></a>d_new310 · Update

dRE!NEW_PUB/Install/Weektop.install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!NEW" in line 84.". The rig cancelled the request for volume "DOORS" in both runs.

### <a name="comm-bbs-d_new310-pretend"></a>d_new310 · Pretend

dRE!NEW_PUB/Install/Weektop.install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-bbs-d_top10-novice"></a>d_top10 · Novice

dRE!tOP_PUB/Install/INSTALL_DRETOP, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "FAME:MODULES/UTILS" in line 116.".

### <a name="comm-bbs-d_top10-average"></a>d_top10 · Average

dRE!tOP_PUB/Install/INSTALL_DRETOP, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-bbs-d_top10-expert"></a>d_top10 · Expert

dRE!tOP_PUB/Install/INSTALL_DRETOP, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "FAME:MODULES/UTILS" in line 116.".

### <a name="comm-bbs-d_top10-explorative"></a>d_top10 · Explorative

dRE!tOP_PUB/Install/INSTALL_DRETOP, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Explore.info (2811 bytes ----rwed); only in B System:Explore/dRE!tOP.guide (20672 bytes ----rwed); only in B System:Explore/dRE!tOP.guide.info (1908 bytes ----rwed); only in B System:Explore/Pictures (dir ----rwed); only in B System:Explore/Pictures/Bull1.iff (21428 bytes ----rwed); only in B System:Explore/Pictures/Bull2.iff (21098 bytes ----rwed); only in B System:Explore/Pictures/Bull3.iff (18134 bytes ----rwed); only in B System:Explore/Pictures/Bull4.iff (18712 bytes ----rwed); only in B System:Explore/Pictures/Bull5.iff (16026 bytes ----rwed); only in B System:Explore/Pictures/Bull6.iff (15638 bytes ----rwed); and 5 more. Commodore's log ends with "COPYFILES: No help text specified in line 120.". Cause: issue #170 (as #128), as d_new310 at this level (the same author). The seed gave the drawer as an existing one, so the script gets past line 116, where both stop at the other levels (FAME: does not exist), to a (copyfiles ... (confirm)) without (help) at line 120. Commodore's Installer 44.10 stops on the missing help text; InstallerLG asks and installs. Counted as PASS (the user's decision on issue #170, 2026-12-20, as #128).

### <a name="comm-bbs-d_top10-update"></a>d_top10 · Update

dRE!tOP_PUB/Install/INSTALL_DRETOP, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "FAME:MODULES/UTILS" in line 116.". The rig cancelled the request for volume "FAME" in both runs.

### <a name="comm-bbs-d_top10-pretend"></a>d_top10 · Pretend

dRE!tOP_PUB/Install/INSTALL_DRETOP, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-bbs-d_who120-novice"></a>d_who120 · Novice

dRE!NEW_PUB/Install/who.install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!WhO" in line 105.".

### <a name="comm-bbs-d_who120-average"></a>d_who120 · Average

dRE!NEW_PUB/Install/who.install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-bbs-d_who120-expert"></a>d_who120 · Expert

dRE!NEW_PUB/Install/who.install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!WhO" in line 105.".

### <a name="comm-bbs-d_who120-explorative"></a>d_who120 · Explorative

dRE!NEW_PUB/Install/who.install, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Libs/DRE.library (5624 bytes ----rwed); only in B System:Libs/FAME.library (8096 bytes ----rwed); only in B Work:Explore Dir/dRE!WhO/dRE!WhO (12572 bytes ----rwed); only in B Work:Explore Dir/dRE!WhO/dRE!WHO-CONfiG (10264 bytes ----rwed); only in B Work:Explore Dir/dRE!WhO/Guides/dRE!WhO_Eng.guide (14702 bytes ----rwed); only in B Work:Explore Dir/dRE!WhO/Guides/dRE!WhO_Eng.guide.info (1908 bytes ----rwed). Commodore's log ends with "COPYFILES: No help text specified in line 109.". The rig cancelled the request for volume "FAME" in InstallerLG's run. Cause: issue #170 (as #128), as d_new310 and d_top10 at this level (the same author). The seed gave the doors drawer as an existing one, so the script gets past line 105, where both stop at the other levels (DOORS: does not exist), to a (copyfiles ... (confirm)) without (help) at line 109. Commodore's Installer 44.10 stops on the missing help text; InstallerLG asks and installs. Counted as PASS (the user's decision on issue #170, 2026-12-20, as #128).

### <a name="comm-bbs-d_who120-update"></a>d_who120 · Update

dRE!NEW_PUB/Install/who.install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "DOORS:dRE!WhO" in line 105.". The rig cancelled the request for volume "DOORS" in both runs.

### <a name="util-app-dad_pub-update"></a>dad_pub · Update

DAD_pub/Install/Skript, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-app-dad_pub-pretend"></a>dad_pub · Pretend

DAD_pub/Install/Skript, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-board-dada-pretend"></a>dada · Pretend

dada/install-dada, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-patch-darkseedhd-novice"></a>darkseedhd · Novice

DarkSeedHD/Install_DarkSeed, InstallerLG 7c4dce4. Both Installers stop at the same point: the request "Please insert DarkSeed disk 1 in any drive", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-051507-pkg-commodore and 20261210-051649-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="game-patch-darkseedhd-average"></a>darkseedhd · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask for DarkSeed disk 1, which isn't there, with the same files on disk; 44.10 asks again after each Proceed, InstallerLG waits at its Retry/Skip/Abort request. Commodore's run is 20261224-231858-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="game-patch-darkseedhd-expert"></a>darkseedhd · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13). Both Installers wait at the same page for the game's disk 1, with the same 5 changes on disk.

### <a name="game-patch-darkseedhd-explorative"></a>darkseedhd · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="game-patch-darkseedhd-pretend"></a>darkseedhd · Pretend

Both time out at the same point: the script asks for the game's first disk, and neither has changed the disks. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="biz-dbase-datagi21pd-expert"></a>datagi21pd · Expert

DatAGI_PD/Installazione/DagiInstall, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Classes/Gadgets/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in B System:Classes/Gadgets.info (2811 bytes ----rwed); only in A System:Classes/Gadgets/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="biz-dbase-datagi21pd-explorative"></a>datagi21pd · Explorative

DatAGI_PD/Installazione/DagiInstall, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Classes/Gadgets/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in B System:Classes/Gadgets.info (2811 bytes ----rwed); only in A System:Classes/Gadgets/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="biz-dbase-datagi21pd-update"></a>datagi21pd · Update

DatAGI_PD/Installazione/DagiInstall, InstallerLG 94b9733. The only differences are drawer icons InstallerLG gives (only in B System:Classes/Gadgets.info (2811 bytes ----rwed)). The Update base install, Commodore's first run, named each as its (copyfiles) destination was written, a file named .info (System:Classes/Gadgets/.info), which both runs keep alike; InstallerLG gives the drawer itself its icon as well. Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="biz-dbase-datagi21pd-pretend"></a>datagi21pd · Pretend

DatAGI_PD/Installazione/DagiInstall, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="mus-play-dc-mp3r2-novice"></a>dc-mp3r2 · Novice

dc^mp3gui/Install, InstallerLG d4ad6bc. Commodore's Installer ran the script with line 7: (set @user-level 0) -> (user 0); line 17: (set @user-level 2) -> (user 2), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="mus-play-dc-mp3r2-average"></a>dc-mp3r2 · Average

dc^mp3gui/Install, InstallerLG 3705439. Commodore's Installer ran the script with line 7: (set @user-level 0) -> (user 0); line 17: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="mus-play-dc-mp3r2-expert"></a>dc-mp3r2 · Expert

dc^mp3gui/Install, InstallerLG d20775f. Commodore's Installer ran the script with line 7: (set @user-level 0) -> (user 0); line 17: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="mus-play-dc-mp3r2-explorative"></a>dc-mp3r2 · Explorative

dc^mp3gui/Install, InstallerLG ce697ad. Commodore's Installer ran the script with line 7: (set @user-level 0) -> (user 0); line 17: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="mus-play-dc-mp3r2-update"></a>dc-mp3r2 · Update

dc^mp3gui/Install, InstallerLG 94b9733. Commodore's Installer ran the script with line 7: (set @user-level 0) -> (user 0); line 17: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="mus-play-dc-mp3r2-pretend"></a>dc-mp3r2 · Pretend

dc^mp3gui/Install, InstallerLG 94b9733. Commodore's Installer ran the script with line 7: (set @user-level 0) -> (user 0); line 17: (set @user-level 2) -> (user 2), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="comm-bbs-dcall105-novice"></a>dcall105 · Novice

Dreamcall/dcall_install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "BBS:Rexx" in line 34.".

### <a name="comm-bbs-dcall105-average"></a>dcall105 · Average

Dreamcall/dcall_install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-bbs-dcall105-expert"></a>dcall105 · Expert

Dreamcall/dcall_install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "BBS:Rexx" in line 34.".

### <a name="comm-bbs-dcall105-explorative"></a>dcall105 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13). Commodore's run is 20261223-225106-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="comm-bbs-dcall105-update"></a>dcall105 · Update

Dreamcall/dcall_install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "BBS:Rexx" in line 34.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-bbs-dcall105-pretend"></a>dcall105 · Pretend

Dreamcall/dcall_install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-bbs-dcn_nu15-novice"></a>dcn_nu15 · Novice

dcn!nuke/Install, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-dcn_nu15-average"></a>dcn_nu15 · Average

dcn!nuke/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-dcn_nu15-expert"></a>dcn_nu15 · Expert

dcn!nuke/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-bbs-dcn_nu15-explorative"></a>dcn_nu15 · Explorative

dcn!nuke/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "FAME" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-dcn_nu15-update"></a>dcn_nu15 · Update

dcn!nuke/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "FAME" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-dcn_nu15-pretend"></a>dcn_nu15 · Pretend

dcn!nuke/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The rig cancelled the request for volume "FAME" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-bbs-dcsxm100-novice"></a>dcsxm100 · Novice

Both stop at the same point with the same files (apart from the case of some icon names, which the rig does not count: Dev.Guide.info and Dev.GUIDE.info). During the copy a program the script runs asks "Enter your alias/handle" in a string requester, which the rig does not answer, in both Installers alike, until the run times out (100 s).

### <a name="comm-bbs-dcsxm100-average"></a>dcsxm100 · Average

SX/SX_Install, InstallerLG a4205c5. Both stop at the same point: while copying /c/move a program the script runs asks "Enter your alias/handle" in a string requester, which the rig does not answer, in both Installers alike, until the time limit. The files left differ only in icons: Commodore's Installer writes a file named .info for two (copyfiles) destinations (System:Devs/.info, System:Libs/.info), and two icon names differ in case only (Dev.Guide.info / Dev.GUIDE.info, SX.Guide.info / sx.guide.info). PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13); a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-dcsxm100-expert"></a>dcsxm100 · Expert

SX/SX_Install, InstallerLG a4205c5. Both stop at the same point: during the copy a program the script runs asks "Enter your alias/handle" in a string requester, which the rig does not answer, in both Installers alike, until the time limit. The files left differ only in icons: Commodore's Installer writes a file named .info for two (copyfiles) destinations (System:Devs/.info, System:Libs/.info), and two icon names differ in case only (Dev.Guide.info / Dev.GUIDE.info, SX.Guide.info / sx.guide.info). PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13); a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-dcsxm100-explorative"></a>dcsxm100 · Explorative

SX/SX_Install, InstallerLG ce697ad. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Devs/.info; System:Libs/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Devs/.info (2811 bytes ----rwed); only in A System:Libs/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-bbs-dcsxm100-pretend"></a>dcsxm100 · Pretend

SX/SX_Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-bbs-ddbbs130b4-novice"></a>ddbbs130b4 · Novice

The script ends by starting the BBS: (run "DayDream:DayDream n1 lc") (line 136) opens the node's own screen and waits for a caller ("Display Mode [1]-4 or H)elp:"), and the Amiga then stops answering the rig. Both Installers stop at that point with the same changes (L/fifo-handler, Libs/DreamDoor.library, Libs/fifo.library, S/user-startup); only DayDream/Logfiles/DayDream1.Log, written by the BBS, differs. Both stop at the same point: PASS (the user, 2026-12-10).

### <a name="comm-bbs-ddbbs130b4-average"></a>ddbbs130b4 · Average

PASS under the rule for a run where Commodore's Installer hangs or crashes and InstallerLG's result is judged alone (the user, 2026-12-10): 44.10 stops on its working page after the user-level page, before the script's first message, and installs nothing. InstallerLG runs the script as written: it assigns DayDream: to the drawer the askdir gives (its default, the package drawer), makes the BBS drawers, installs fifo-handler, fifo.library and DreamDoor.library, adds the BBS's lines to S:User-Startup, starts the BBS server and waits in the BBS's own window for a caller, which is plausible. Commodore's run is 20261224-233348-pkg-commodore+, from an earlier round with the same package, settings and rig.

### <a name="comm-bbs-ddbbs130b4-expert"></a>ddbbs130b4 · Expert

DayDream/InstallDD, InstallerLG a4205c5. Both stop at the same point: after installing, the script starts the DayDream BBS node, which waits on its own screen for a display mode ("Display Mode [1]-4 or H)elp") until the time limit; both screens are the same, and both leave the same 5 changes apart from DayDream1.Log, the BBS program's own log with its start time (109 bytes on both sides). PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13); log files need not match (the user, 2026-12-12, 2026-12-14).

### <a name="comm-bbs-ddbbs130b4-pretend"></a>ddbbs130b4 · Pretend

DayDream/InstallDD, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "DayDream:l/fifo-handler" in line 41.". The rig cancelled the request for volume "DayDream" in both runs.

### <a name="util-dtype-deepdt-update"></a>deepdt · Update

deepdt/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-deepdt-pretend"></a>deepdt · Pretend

deepdt/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-shoot-deu-novice"></a>deu · Novice

DEU/Install_DEU, InstallerLG 0092bb1. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-shoot-deu-average"></a>deu · Average

DEU/Install_DEU, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-shoot-deu-expert"></a>deu · Expert

DEU/Install_DEU, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-shoot-deu-explorative"></a>deu · Explorative

DEU/Install_DEU, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-shoot-deu-update"></a>deu · Update

DEU/Install_DEU, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-shoot-deu-pretend"></a>deu · Pretend

DEU/Install_DEU, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="disk-misc-dev-hdl37-2-explorative"></a>dev-hdl37.2 · Explorative

device-handler/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "l/device-handler.040" in line 179.".

### <a name="disk-misc-dev-hdl37-2-update"></a>dev-hdl37.2 · Update

device-handler/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-dev-hdl37-2-pretend"></a>dev-hdl37.2 · Pretend

device-handler/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-dev_hdl-update"></a>dev_hdl · Update

device-handler/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-dev_hdl-pretend"></a>dev_hdl · Pretend

device-handler/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="gfx-show-devedie-novice"></a>devedie · Novice

devedie/devedie.install, InstallerLG 4f89436. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't create directory "mossys:prefs/muigfx/" in line 93.". The rig cancelled the request for volume "mossys" in both runs.

### <a name="gfx-show-devedie-average"></a>devedie · Average

devedie/devedie.install, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="gfx-show-devedie-expert"></a>devedie · Expert

devedie/devedie.install, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't create directory "mossys:prefs/muigfx/" in line 93.".

### <a name="gfx-show-devedie-update"></a>devedie · Update

devedie/devedie.install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "mossys:prefs/muigfx/" in line 93.". The rig cancelled the request for volume "mossys" in both runs.

### <a name="gfx-show-devedie-pretend"></a>devedie · Pretend

devedie/devedie.install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-dfadt-391-novice"></a>dfadt-391 · Novice

dfadt/Install-DFADT, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "all_includes.h" in line 82.".

### <a name="util-dtype-dfadt-391-average"></a>dfadt-391 · Average

dfadt/Install-DFADT, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="util-dtype-dfadt-391-expert"></a>dfadt-391 · Expert

dfadt/Install-DFADT, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "all_includes.h" in line 82.".

### <a name="util-dtype-dfadt-391-explorative"></a>dfadt-391 · Explorative

dfadt/Install-DFADT, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "all_includes.h" in line 82.". The rig cancelled the request for volume "sc" in both runs.

### <a name="util-dtype-dfadt-391-update"></a>dfadt-391 · Update

dfadt/Install-DFADT, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "all_includes.h" in line 82.". The rig cancelled the request for volume "sc" in both runs.

### <a name="util-dtype-dfadt-391-pretend"></a>dfadt-391 · Pretend

dfadt/Install-DFADT, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-maxs-dfbv13-novice"></a>dfbv13 · Novice

dfb/install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 131.".

### <a name="comm-maxs-dfbv13-average"></a>dfbv13 · Average

dfb/install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="comm-maxs-dfbv13-expert"></a>dfbv13 · Expert

dfb/install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 131.".

### <a name="comm-maxs-dfbv13-explorative"></a>dfbv13 · Explorative

dfb/install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 131.".

### <a name="comm-maxs-dfbv13-update"></a>dfbv13 · Update

dfb/install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 131.". The rig cancelled the request for volume "BBS" in both runs.

### <a name="comm-maxs-dfbv13-pretend"></a>dfbv13 · Pretend

dfb/install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-bakup-diavolo-novice"></a>diavolo · Novice

Install Diavolo, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: the script runs Format on DF0: to make an emergency floppy, which the rig does not have, and tries again in its (until) loop; both show "Formatting disk..." each time round. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="disk-bakup-diavolo-expert"></a>diavolo · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both copy the compressor libraries and then ask for a disk in DF0: to format; the same files on disk. Commodore's run is 20261226-033832-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="disk-bakup-diavolo-pretend"></a>diavolo · Pretend

Install Diavolo, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for a volume in both runs.

### <a name="util-dtype-dibdt-novice"></a>dibdt · Novice

DibDT/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dtype-dibdt-average"></a>dibdt · Average

DibDT/Install, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dtype-dibdt-expert"></a>dibdt · Expert

DibDT/Install, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dtype-dibdt-explorative"></a>dibdt · Explorative

DibDT/Install, InstallerLG e25a985. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dtype-dibdt-update"></a>dibdt · Update

DibDT/Install, InstallerLG b69c34a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dtype-dibdt-pretend"></a>dibdt · Pretend

DibDT/Install, InstallerLG b69c34a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="dev-c-dice-3-15-novice"></a>dice-3.15 · Novice

dice-rel-3.15/installer/Install-DICE, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: the script asks with (askdisk) for the disk labeled Disk1_V3.0, which the rig does not have; Commodore's asks again after every Proceed, InstallerLG's request waits. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="dev-c-dice-3-15-average"></a>dice-3.15 · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask for the disk labelled Disk1_V3.0, which isn't there, with the same files on disk; 44.10 asks again after each Proceed, InstallerLG waits at its Retry/Skip/Abort request. Commodore's run is 20261224-234923-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="dev-c-dice-3-15-expert"></a>dice-3.15 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both make the Dice drawers and then wait for the package's first disk, which the test machine doesn't have; the same drawers on disk. Commodore's run is 20261226-034542-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="dev-c-dice-3-15-explorative"></a>dice-3.15 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="dev-c-dice-3-15-pretend"></a>dice-3.15 · Pretend

Both time out at the same point: the script asks for the package's first disk, and neither has changed the disks. PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13).

### <a name="util-misc-dilusr-update"></a>dilusr · Update

morphos/DIL/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-misc-dilusr-pretend"></a>dilusr · Pretend

morphos/DIL/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cli-dirtree-i386-aros-update"></a>dirtree.i386-aros · Update

DirTree/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cli-dirtree-i386-aros-pretend"></a>dirtree.i386-aros · Pretend

DirTree/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dev-cross-dis8080-i386-aros-update"></a>dis8080.i386-aros · Update

dis8080/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dev-cross-dis8080-i386-aros-pretend"></a>dis8080.i386-aros · Pretend

dis8080/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dev-cross-dis8080_os4-update"></a>dis8080_OS4 · Update

dis8080/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dev-cross-dis8080_os4-pretend"></a>dis8080_OS4 · Pretend

dis8080/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-cdrom-discus-update"></a>discus · Update

Discus/Install_Discus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-cdrom-discus-pretend"></a>discus · Pretend

Discus/Install_Discus, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-cdrom-diskdatabaseppc-update"></a>diskdatabaseppc · Update

DiskDataBase.install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-cdrom-diskdatabaseppc-pretend"></a>diskdatabaseppc · Pretend

DiskDataBase.install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-diskimage_device-update"></a>diskimage_device · Update

diskimage_device/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-diskimage_device-pretend"></a>diskimage_device · Pretend

diskimage_device/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-diskimage_fdi-update"></a>diskimage_fdi · Update

fdi_plugin/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-diskimage_fdi-pretend"></a>diskimage_fdi · Pretend

fdi_plugin/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cli-diskusage-i386-aros-update"></a>diskusage.i386-aros · Update

DiskUsage/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-cli-diskusage-i386-aros-pretend"></a>diskusage.i386-aros · Pretend

DiskUsage/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="gfx-conv-djpeggui-average"></a>djpegGUI · Average

djpegGUI/Install-djpegGUI, InstallerLG 3705439. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="gfx-conv-djpeggui-expert"></a>djpegGUI · Expert

djpegGUI/Install-djpegGUI, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="game-role-dma043-novice"></a>dma043 · Novice

DMA/Install, InstallerLG 570290d. Commodore's Installer ran the script with line 9: (set @user-level 1) -> (user 1), which 43.3 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="game-role-dma043-average"></a>dma043 · Average

DMA/Install, InstallerLG 3705439. Commodore's Installer ran the script with line 9: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="game-role-dma043-expert"></a>dma043 · Expert

DMA/Install, InstallerLG d20775f. Commodore's Installer ran the script with line 9: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="game-role-dma043-explorative"></a>dma043 · Explorative

DMA/Install, InstallerLG ce697ad. Commodore's Installer ran the script with line 9: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike and leave the same results.

### <a name="game-role-dma043-update"></a>dma043 · Update

DMA/Install, InstallerLG 94b9733. Commodore's Installer ran the script with line 9: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed.

### <a name="game-role-dma043-pretend"></a>dma043 · Pretend

DMA/Install, InstallerLG 94b9733. Commodore's Installer ran the script with line 9: (set @user-level 1) -> (user 1), which 44.10 honours where it ignores a set of @user-level (the rig's uae-userlevel; InstallerLG ran the original). Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-patch-dmhd-novice"></a>dmhd · Novice

DungeonMasterHD/Install_Game, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-patch-dmhd-average"></a>dmhd · Average

DungeonMasterHD/Install_Game, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="game-patch-dmhd-expert"></a>dmhd · Expert

DungeonMasterHD/Install_Game, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-patch-dmhd-explorative"></a>dmhd · Explorative

DungeonMasterHD/Install_Game, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-patch-dmhd-update"></a>dmhd · Update

DungeonMasterHD/Install_Game, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-patch-dmhd-pretend"></a>dmhd · Pretend

DungeonMasterHD/Install_Game, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dtype-docdatatypes-update"></a>docdatatypes · Update

DocDatatypes/Install_DT, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dtype-docdatatypes-pretend"></a>docdatatypes · Pretend

DocDatatypes/Install_DT, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-role-dodrp-update"></a>dodrp · Update

DoDRP/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-role-dodrp-pretend"></a>dodrp · Pretend

DoDRP/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-dopus-1541-expert"></a>dopus-1541 · Expert

DOpus-1541/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:S/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:S/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="disk-misc-dopus-1541-update"></a>dopus-1541 · Update

DOpus-1541/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="disk-misc-dopus-1541-pretend"></a>dopus-1541 · Pretend

DOpus-1541/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="dopus422-novice"></a>dopus422 · Novice

InstallOpus, InstallerLG 45635d4. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B System:.info (564 bytes ----rw-d); only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (273256 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); only in B System:Libs/PowerPacker.Library (6036 bytes ----rwed); only in B System:S/ConfigOpus.HLP (40508 bytes ----rwed); only in B System:S/DirectoryOpus.HLP (29553 bytes ----rwed). Commodore's log ends with "TACKON: String argument expected in line 504.". Cause: the script's boot-floppy branch uses the variable of the install drawer, which only its hard-drive branch sets. Commodore's Installer 43.3 stops there before anything is copied; InstallerLG goes on and installs the floppy version to Sys:. PASS by design: InstallerLG takes an unset variable as an empty string where Commodore's Installer stops (the user, 2026-12-08). Counted as PASS (the user's decision, 2026-12-12).

### <a name="dopus422-average"></a>dopus422 · Average

InstallOpus, InstallerLG 3705439. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (273256 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Cause, as at Novice: the script uses a variable it never sets; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and goes on. Counted as PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16).

### <a name="dopus422-expert"></a>dopus422 · Expert

InstallOpus, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (273256 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Commodore's log ends with "TACKON: String argument expected in line 504.". Cause, as at Average: the line tackons onto a variable the script sets only on another path; Commodore's Installer 44.10 stops there, InstallerLG takes it as empty and goes on. Counted as PASS: the unset-variable rule (2026-12-12; the user, 2026-12-16), carried to Expert by the rule of issue #104 (issue #127).

### <a name="dopus422-explorative"></a>dopus422 · Explorative

InstallOpus, InstallerLG ce697ad. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); only in B System:Libs/PowerPacker.Library (6036 bytes ----rwed); only in B System:S/ConfigOpus.HLP (40508 bytes ----rwed); and 1 more. Commodore's log ends with "TACKON: String argument expected in line 504.". Cause, as at Novice, Average and Expert, and as Directory Opus v4.10 to v4.12 at this level: line 504 tackons onto DOpus_Dir, a variable the script sets only on other paths, and the seeded answers (No at line 125) take a path that leaves it unset. Commodore's Installer 44.10 stops there ("TACKON: String argument expected in line 504."); InstallerLG takes it as empty and installs the libraries, commands, help files and ConfigOpus. PASS under the unset-variable rule (the user, 2026-12-08, 12 and 13; issue #111).

### <a name="dopus422-update"></a>dopus422 · Update

InstallOpus, InstallerLG 94b9733. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/DOpus_Disk (27620 bytes ----rwed); only in B System:C/DOpus_Icon (11592 bytes --p-rwed); only in B System:C/DOpus_Print (21956 bytes ----rwed); only in B System:C/DOpusRT (5080 bytes ----rwed); only in B System:ConfigOpus (135968 bytes ----rwed); only in B System:ConfigOpus.info (1718 bytes ----rw-d); only in B System:DirectoryOpus (273256 bytes ----rwed); only in B System:DirectoryOpus.info (1722 bytes ----rw-d); only in B System:Libs/DOpus.Library (63476 bytes ----rwed); only in B System:Libs/InovaMusic.Library (34208 bytes ----rwed); and 3 more. Commodore's log ends with "TACKON: String argument expected in line 504.". Cause, as for Directory Opus v4.10 to v4.12: on the update run the script stores the value of a (copyfiles) (a number) in its install-drawer variable and later passes that to (tackon); Commodore's Installer 44.10 stops there, InstallerLG takes the number and installs the rest. InstallerLG takes a number or an unset variable where Commodore's wants a string, on purpose: counted as PASS: unset variable / number (2026-12-08) (issue #111).

### <a name="dopus422-pretend"></a>dopus422 · Pretend

InstallOpus, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "TACKON: String argument expected in line 504.".

### <a name="util-dir-dosxs-update"></a>dosxs · Update

DosXS24/Install_DosXS, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-dir-dosxs-pretend"></a>dosxs · Pretend

DosXS24/Install_DosXS, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="game-patch-dragonwarshd-novice"></a>dragonwarshd · Novice

DragonWars/Install, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "dragon.wars.1:" in line 98.".

### <a name="game-patch-dragonwarshd-average"></a>dragonwarshd · Average

DragonWars/Install, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="game-patch-dragonwarshd-expert"></a>dragonwarshd · Expert

DragonWars/Install, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "dragon.wars.1:" in line 98.".

### <a name="game-patch-dragonwarshd-explorative"></a>dragonwarshd · Explorative

DragonWars/Install, InstallerLG ce697ad. Both end alike with nothing installed.

### <a name="game-patch-dragonwarshd-update"></a>dragonwarshd · Update

DragonWars/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "dragon.wars.1:" in line 98.". The rig cancelled the request for volume "dragon.wars.1" in both runs.

### <a name="game-patch-dragonwarshd-pretend"></a>dragonwarshd · Pretend

DragonWars/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "dragon.wars.1:" in line 98.". The rig cancelled the request for volume "dragon.wars.1" in both runs.

### <a name="util-dtype-drawing_dt-update"></a>drawing_dt · Update

DrawingDT53_10/Install, InstallerLG 63f3e10. Both end alike with nothing installed.

### <a name="util-dtype-drawing_dt-pretend"></a>drawing_dt · Pretend

DrawingDT53_10/Install, InstallerLG b69c34a. Both end alike with nothing installed.

### <a name="util-dtype-drawing_svg_dt-explorative"></a>drawing_svg_dt · Explorative

SVG53_8/Install, InstallerLG e25a985. Both end alike with nothing installed.

### <a name="util-dtype-drawing_svg_dt-update"></a>drawing_svg_dt · Update

SVG53_8/Install, InstallerLG 63f3e10. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "data/os3/svg.datatype" in line 13.".

### <a name="util-dtype-drawing_svg_dt-pretend"></a>drawing_svg_dt · Pretend

SVG53_8/Install, InstallerLG b69c34a. Both end alike with nothing installed. Commodore's log ends with "COPYLIB: Can't open file "data/os3/svg.datatype" in line 13.".

### <a name="util-dtype-drawingdt-novice"></a>drawingdt · Novice

DrawingDT/Install, InstallerLG 43e727d. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dtype-drawingdt-average"></a>drawingdt · Average

DrawingDT/Install, InstallerLG d108431. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dtype-drawingdt-expert"></a>drawingdt · Expert

DrawingDT/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dtype-drawingdt-explorative"></a>drawingdt · Explorative

DrawingDT/Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dtype-drawingdt-update"></a>drawingdt · Update

DrawingDT/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dtype-drawingdt-pretend"></a>drawingdt · Pretend

DrawingDT/Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-term-dreamterm150-update"></a>dreamterm150 · Update

DreamTerm/Install.Me, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-term-dreamterm150-pretend"></a>dreamterm150 · Pretend

DreamTerm/Install.Me, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-misc-dring-novice"></a>dring · Novice

Install_DRing, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "dring" in line 48.".

### <a name="comm-misc-dring-expert"></a>dring · Expert

Install_DRing, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "dring" in line 48.".

### <a name="comm-misc-dring-explorative"></a>dring · Explorative

Install_DRing, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "codes.db" in line 68.". The rig cancelled the request for volume "mail" in both runs.

### <a name="comm-misc-dring-update"></a>dring · Update

Install_DRing, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "dring" in line 48.". The rig cancelled the request for volume "Mail" in both runs.

### <a name="comm-misc-dring-pretend"></a>dring · Pretend

Install_DRing, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="gfx-edit-ds101110-novice"></a>ds101110 · Novice

ds101110pch/Patch, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds101110-average"></a>ds101110 · Average

ds101110pch/Patch, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="gfx-edit-ds101110-expert"></a>ds101110 · Expert

ds101110pch/Patch, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds101110-explorative"></a>ds101110 · Explorative

ds101110pch/Patch, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Explore Dir/DrawStudio" in line 74.".

### <a name="gfx-edit-ds101110-update"></a>ds101110 · Update

ds101110pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds101110-pretend"></a>ds101110 · Pretend

ds101110pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds101111-novice"></a>ds101111 · Novice

ds101111pch/Patch, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds101111-average"></a>ds101111 · Average

ds101111pch/Patch, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="gfx-edit-ds101111-expert"></a>ds101111 · Expert

ds101111pch/Patch, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds101111-explorative"></a>ds101111 · Explorative

ds101111pch/Patch, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Explore Dir/DrawStudio" in line 74.".

### <a name="gfx-edit-ds101111-update"></a>ds101111 · Update

ds101111pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds101111-pretend"></a>ds101111 · Pretend

ds101111pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds102110-novice"></a>ds102110 · Novice

ds102110pch/Patch, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds102110-average"></a>ds102110 · Average

ds102110pch/Patch, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="gfx-edit-ds102110-expert"></a>ds102110 · Expert

ds102110pch/Patch, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds102110-explorative"></a>ds102110 · Explorative

ds102110pch/Patch, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Explore New/Sub/DrawStudio" in line 74.".

### <a name="gfx-edit-ds102110-update"></a>ds102110 · Update

ds102110pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds102110-pretend"></a>ds102110 · Pretend

ds102110pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds102111-novice"></a>ds102111 · Novice

ds102111pch/Patch, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds102111-average"></a>ds102111 · Average

ds102111pch/Patch, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="gfx-edit-ds102111-expert"></a>ds102111 · Expert

ds102111pch/Patch, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds102111-explorative"></a>ds102111 · Explorative

ds102111pch/Patch, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Explore Dir/DrawStudio" in line 74.".

### <a name="gfx-edit-ds102111-update"></a>ds102111 · Update

ds102111pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds102111-pretend"></a>ds102111 · Pretend

ds102111pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 74.".

### <a name="gfx-edit-ds110111-novice"></a>ds110111 · Novice

ds110111pch/Patch, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 103.".

### <a name="gfx-edit-ds110111-average"></a>ds110111 · Average

ds110111pch/Patch, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 103.".

### <a name="gfx-edit-ds110111-expert"></a>ds110111 · Expert

ds110111pch/Patch, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 103.".

### <a name="gfx-edit-ds110111-explorative"></a>ds110111 · Explorative

ds110111pch/Patch, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:Explore Dir/DrawStudio" in line 103.".

### <a name="gfx-edit-ds110111-update"></a>ds110111 · Update

ds110111pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 103.".

### <a name="gfx-edit-ds110111-pretend"></a>ds110111 · Pretend

ds110111pch/Patch, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Work:DrawStudio" in line 103.".

### <a name="biz-dbase-ds11-novice"></a>ds11 · Novice

DS1.1Update/Install-Datastore1.1, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-dbase-ds11-average"></a>ds11 · Average

DS1.1Update/Install-Datastore1.1, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-dbase-ds11-expert"></a>ds11 · Expert

DS1.1Update/Install-Datastore1.1, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-dbase-ds11-explorative"></a>ds11 · Explorative

DS1.1Update/Install-Datastore1.1, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-dbase-ds11-update"></a>ds11 · Update

DS1.1Update/Install-Datastore1.1, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-dbase-ds11-pretend"></a>ds11 · Pretend

DS1.1Update/Install-Datastore1.1, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-dbase-ds1r2-novice"></a>ds1r2 · Novice

1.0r2Update/Install-Datastore1.0r2, InstallerLG b1d5aa3. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-dbase-ds1r2-average"></a>ds1r2 · Average

1.0r2Update/Install-Datastore1.0r2, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-dbase-ds1r2-expert"></a>ds1r2 · Expert

1.0r2Update/Install-Datastore1.0r2, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-dbase-ds1r2-explorative"></a>ds1r2 · Explorative

1.0r2Update/Install-Datastore1.0r2, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-dbase-ds1r2-update"></a>ds1r2 · Update

1.0r2Update/Install-Datastore1.0r2, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-dbase-ds1r2-pretend"></a>ds1r2 · Pretend

1.0r2Update/Install-Datastore1.0r2, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-dbase-ds1r3-novice"></a>ds1r3 · Novice

1.0r3Update/Install-Datastore1.0r3, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-dbase-ds1r3-average"></a>ds1r3 · Average

1.0r3Update/Install-Datastore1.0r3, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-dbase-ds1r3-expert"></a>ds1r3 · Expert

1.0r3Update/Install-Datastore1.0r3, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-dbase-ds1r3-explorative"></a>ds1r3 · Explorative

1.0r3Update/Install-Datastore1.0r3, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-dbase-ds1r3-update"></a>ds1r3 · Update

1.0r3Update/Install-Datastore1.0r3, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="biz-dbase-ds1r3-pretend"></a>ds1r3 · Pretend

1.0r3Update/Install-Datastore1.0r3, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-libs-dslibrary-update"></a>dslibrary · Update

ds.library/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="util-libs-dslibrary-pretend"></a>dslibrary · Pretend

ds.library/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="driver-other-dsp3210-update"></a>dsp3210 · Update

DSP3210/Install-DSP3210, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="driver-other-dsp3210-pretend"></a>dsp3210 · Pretend

DSP3210/Install-DSP3210, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="gfx-conv-dt2iff-update"></a>dt2iff · Update

DT2IFF1.0/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="gfx-conv-dt2iff-pretend"></a>dt2iff · Pretend

DT2IFF1.0/Install, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="comm-bbs-dtr-d05-novice"></a>dtr-d05 · Novice

Dtr!Drop/Install_Dtr!Drop, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Doors:Desaster/Dtr!Drop" in line 44.".

### <a name="comm-bbs-dtr-d05-average"></a>dtr-d05 · Average

Dtr!Drop/Install_Dtr!Drop, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Doors:Desaster/Dtr!Drop" in line 44.".

### <a name="comm-bbs-dtr-d05-expert"></a>dtr-d05 · Expert

Dtr!Drop/Install_Dtr!Drop, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Doors:Desaster/Dtr!Drop" in line 44.".

### <a name="comm-bbs-dtr-d05-update"></a>dtr-d05 · Update

Dtr!Drop/Install_Dtr!Drop, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "Doors:Desaster/Dtr!Drop" in line 44.". The rig cancelled the request for volume "Doors" in both runs.

### <a name="comm-bbs-dtr-d05-pretend"></a>dtr-d05 · Pretend

Dtr!Drop/Install_Dtr!Drop, InstallerLG 94b9733. Both end alike with nothing installed.

### <a name="du_xl_maps-novice"></a>du_xl_maps · Novice

Extra_Large_Maps/Install_XL_Planet_Maps, InstallerLG 43e727d. Both end alike with nothing installed.

### <a name="du_xl_maps-average"></a>du_xl_maps · Average

Extra_Large_Maps/Install_XL_Planet_Maps, InstallerLG d108431. Both end alike with nothing installed.

### <a name="du_xl_maps-expert"></a>du_xl_maps · Expert

Extra_Large_Maps/Install_XL_Planet_Maps, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="du_xl_maps-explorative"></a>du_xl_maps · Explorative

Extra_Large_Maps/Install_XL_Planet_Maps, InstallerLG ce697ad. Both end alike with nothing installed. The rig cancelled the request for volume "DUOS4" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="du_xl_maps-update"></a>du_xl_maps · Update

Extra_Large_Maps/Install_XL_Planet_Maps, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "DUOS4" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="du_xl_maps-pretend"></a>du_xl_maps · Pretend

Extra_Large_Maps/Install_XL_Planet_Maps, InstallerLG 94b9733. Both end alike with nothing installed. The rig cancelled the request for volume "DUOS4" in Commodore's run. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="misc-sci-dudemo-novice"></a>dudemo · Novice

DUDemo_Install/DUDemo-Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "ram:DUDemo.info" in line 55.".

### <a name="misc-sci-dudemo-average"></a>dudemo · Average

DUDemo_Install/DUDemo-Install, InstallerLG 3705439. Both end alike with nothing installed.

### <a name="misc-sci-dudemo-expert"></a>dudemo · Expert

DUDemo_Install/DUDemo-Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "ram:DUDemo.info" in line 55.".

### <a name="misc-sci-dudemo-explorative"></a>dudemo · Explorative

DUDemo_Install/DUDemo-Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "ram:DUDemo.info" in line 55.".

### <a name="misc-sci-dudemo-update"></a>dudemo · Update

DUDemo_Install/DUDemo-Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "ram:DUDemo.info" in line 55.".

### <a name="misc-sci-dudemo-pretend"></a>dudemo · Pretend

DUDemo_Install/DUDemo-Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "ram:DUDemo.info" in line 55.".

### <a name="gfx-show-dvplayer-demo-novice"></a>dvplayer-demo · Novice

DvPlayer/DvPlayer_Install, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="gfx-show-dvplayer-demo-expert"></a>dvplayer-demo · Expert

DvPlayer/DvPlayer_Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="gfx-show-dvplayer-demo-explorative"></a>dvplayer-demo · Explorative

DvPlayer/DvPlayer_Install, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="gfx-show-dvplayer-demo-update"></a>dvplayer-demo · Update

DvPlayer/DvPlayer_Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="gfx-show-dvplayer-demo-pretend"></a>dvplayer-demo · Pretend

DvPlayer/DvPlayer_Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dir-dw21pch-novice"></a>dw21pch · Novice

DW_Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.".

### <a name="util-dir-dw21pch-average"></a>dw21pch · Average

DW_Install, InstallerLG 3705439. Both end alike and leave the same results.

### <a name="util-dir-dw21pch-expert"></a>dw21pch · Expert

DW_Install, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.".

### <a name="util-dir-dw21pch-explorative"></a>dw21pch · Explorative

DW_Install, InstallerLG ce697ad. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.". The rig cancelled the request for volume "DirWork_2" in both runs.

### <a name="util-dir-dw21pch-update"></a>dw21pch · Update

DW_Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.". The rig cancelled the request for volume "DirWork_2" in both runs.

### <a name="util-dir-dw21pch-pretend"></a>dw21pch · Pretend

DW_Install, InstallerLG 94b9733. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DirWork_2:" in line 134.". The rig cancelled the request for volume "DirWork_2" in both runs.
