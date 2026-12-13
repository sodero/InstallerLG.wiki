Notes for the [O](O) table.

### <a name="comm-misc-oc413pro-novice"></a>OC413pro · Novice

ONline_Check413/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="misc-emu-os4emu-novice"></a>OS4Emu · Novice

OS4Emu/Install, InstallerLG de3896e. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): changed System:S/user-startup (content 1326 -> 1326 bytes). Cause: only the case of the name of the block the script adds to S:User-Startup differs: Commodore's Installer 43.3 writes ;BEGIN OS4EMU, InstallerLG ;BEGIN OS4Emu. The script's (startup) has no name; InstallerLG takes the application name, and 43.3 takes a value one of the statement's options leaves behind (here the (help) text; with other options it stops with an error instead). Commodore finds such a block again without regard to case. Counted as PASS (the user's decision, 2026-12-12).

### <a name="oberon-v3-2-syntax"></a>Oberon v3.2 · Syntax

Install-Oberon line 21: Symbol name expected, at the top level so always executed at 'cat'.

### <a name="oberon-v3-2-1994-a-l-disk-1-of-4-wb-syntax"></a>Oberon v3.2 1994 A L Disk 1 of 4 WB · Syntax

Install-Oberon line 21: Symbol name expected, at the top level so always executed at 'cat'.

### <a name="octamed-soundstudio-v1-00-novice"></a>OctaMED SoundStudio v1.00 · Novice

HD_Install, InstallerLG e467770. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed System:S/user-startup (content 1868 -> 896 bytes); only in A RAM:Disk.info (728 bytes ----rw-d); only in A assign Vim: Work:Vim/runtime; only in A assign KRAW: KCON PIPE RAM CON; only in A assign RAW: SER PAR PRT DH0; only in A assign DF0: CC0 DH1 DH2 DH3; only in A assign DH4: DH5; only in B assign PIPE: RAM CON RAW SER; only in B assign PAR: PRT DH0 DF0 CC0; only in B assign DH1: DH2 DH3 DH4 DH5. Commodore's log ends with "COPYFILES: Problem with source file/drawer "OctaMED_Soundstudio2:Rexx" in line 158.".

### <a name="text-misc-oneline-novice"></a>OneLine · Novice

OneLine/Install_OneLine, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "RAM:OneLine/Fonts/" in line 69.".

### <a name="util-dopus-opusftp-novice"></a>OpusFTP · Novice

opusftp/Install_OpusFTP, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="util-dopus-opusmpega_star-novice"></a>OpusMPEGA_Star · Novice

opusmpega.startrek/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.StarTrek" in line 105.".

### <a name="util-dopus-opusmpega_comm-novice"></a>OpusMPEGA_comm · Novice

opusmpega.commodore/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.commodore" in line 105.".

### <a name="util-dopus-opusmpega_digi-novice"></a>OpusMPEGA_digi · Novice

opusmpega.digital/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.digital" in line 106.".

### <a name="util-dopus-opusmpega_ferr-novice"></a>OpusMPEGA_ferr · Novice

opusmpega.ferrari/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.ferrari" in line 131.".

### <a name="util-dopus-opusmpega_sket-novice"></a>OpusMPEGA_sket · Novice

opusmpega.sketch/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_Image.Sketch" in line 132.".

### <a name="util-dopus-opusmpega_spor-novice"></a>OpusMPEGA_spor · Novice

opusmpega.sports/Install, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "OpusMPEGA_image.sports" in line 105.".

### <a name="comm-misc-oc41pro-novice"></a>oc41pro · Novice

ONline_Check41/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "Interpreter: Executing non-function in line 88.".

### <a name="driver-net-openpci-rtl8029-novice"></a>openpci-rtl8029 · Novice

openpci-rtl8029/Install, InstallerLG de3896e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="game-patch-opstealthhd-novice"></a>opstealthhd · Novice

OperationStealthHD/Install_Stealth, InstallerLG 7c4dce4. Both Installers stop at the same point: the request "Please insert Opération Stealth disk 1 in any drive", a floppy the test machine does not have. Both time out there (100 s), and the files on disk are the same in both runs (runs 20261210-134751-pkg-commodore and 20261210-134934-pkg-installerlg); nothing after that point was tested. Counted as PASS (the user's decision, 2026-12-10: both stop at the same point).

### <a name="biz-misc-org11-novice"></a>org11 · Novice

Org1.1Update/Install-Organizer1.1, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="biz-misc-organize-novice"></a>organize · Novice

InstallerLG leaves System:Devs/Printers/Generic as it was; Commodore's Installer replaces it with the package's Generic driver (1096 bytes). The script runs `List ... LFORMAT %s >ENV:wwDriver`, reads it back with (getenv) and cuts the last character, the newline, with (substr Driver 0 (- (strlen Driver) 1)). InstallerLG's (getenv) calls GetVar() without GVF_BINARY_VAR, which stops at the linefeed, so the name is cut to "Generi" and the (copyfiles) pattern matches nothing. Two runs of Commodore's Installer give the same results, so this is not run-to-run noise.
