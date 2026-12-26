Notes for the [N](N) table.

### <a name="util-wb-niremapfix-update"></a>NIRemapFix · Update

NI_RemapFix/install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-wb-niremapfix-pretend"></a>NIRemapFix · Pretend

NI_RemapFix/install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-nntpspool-novice"></a>NNTPSpool · Novice

NNTPSpool1.0/Install NNTPSpool, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "NNTPSpool" in line 33.".

### <a name="comm-news-nntpspool-average"></a>NNTPSpool · Average

NNTPSpool1.0/Install NNTPSpool, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "NNTPSpool" in line 33.".

### <a name="comm-news-nntpspool-expert"></a>NNTPSpool · Expert

NNTPSpool1.0/Install NNTPSpool, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "NNTPSpool" in line 33.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-news-nntpspool-explorative"></a>NNTPSpool · Explorative

NNTPSpool1.0/Install NNTPSpool, InstallerLG 4655a72. The script copies into Work:Explore New, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "NNTPSpoold" in line 44.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Explore.info (2811 bytes ----rwed); only in B System:Explore/NNTPSpool.guide (4640 bytes ----rwed); only in B System:Explore/NNTPSpool.guide.info (428 bytes ----rwed); only in B System:Explore/NNTPSpool.readme (900 bytes ----rwed); only in B System:Explore/NNTPSpool.readme.info (423 bytes ----rwed); only in B System:S/NNTPSpool (0 bytes ----rwed); only in B Work:Explore New (dir ----rwed); only in B Work:Explore New/Sub (dir ----rwed); only in B Work:Explore New/Sub.info (2811 bytes ----rwed); only in B Work:Explore New/Sub/NNTPSpoold (20064 bytes ----rwed); and 1 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-news-nntpspool-update"></a>NNTPSpool · Update

NNTPSpool1.0/Install NNTPSpool, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "NNTPSpool" in line 33.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="nog2-no-guru-2-1-average"></a>NOG2 - No Guru 2.1 · Average

Install_NOG2/install_NOG2, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="nog2-no-guru-2-1-expert"></a>NOG2 - No Guru 2.1 · Expert

Install_NOG2/install_NOG2, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="nog2-no-guru-2-1-explorative"></a>NOG2 - No Guru 2.1 · Explorative

Install_NOG2/install_NOG2, InstallerLG 4655a72. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Explore Dir/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in B Work:Explore Dir.info (2811 bytes ----rwed); only in A Work:Explore Dir/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="nog2-no-guru-2-1-update"></a>NOG2 - No Guru 2.1 · Update

Install_NOG2/install_NOG2, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="nog2-no-guru-2-1-pretend"></a>NOG2 - No Guru 2.1 · Pretend

Install_NOG2/install_NOG2, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-www-ns4navbar4ib-novice"></a>NS4NavBar4IB · Novice

NS4 Nav Bar 4 IB/Install, InstallerLG 7c4dce4. Commodore's Installer 43.3 does not get past its first page: the script's welcome text runs over the user level choices and the Proceed button, so the rig cannot find the button, and the machine stops answering (run 20261210-070038-pkg-commodore). InstallerLG goes on and ends at the script's own (abort) "You did not locate the IBrowse directory and program correctly!", since the test machine has no IBrowse, with nothing installed (run 20261210-070241-pkg-installerlg). Counted as PASS: the result is plausible (the user's decision, 2026-12-10: when Commodore's Installer hangs, judge InstallerLG's run on its own).

### <a name="comm-www-ns4navbar4ib-average"></a>NS4NavBar4IB · Average

NS4 Nav Bar 4 IB/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-www-ns4navbar4ib-expert"></a>NS4NavBar4IB · Expert

NS4 Nav Bar 4 IB/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-www-ns4navbar4ib-explorative"></a>NS4NavBar4IB · Explorative

NS4 Nav Bar 4 IB/Install, InstallerLG 4655a72. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-www-ns4navbar4ib-update"></a>NS4NavBar4IB · Update

NS4 Nav Bar 4 IB/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-www-ns4navbar4ib-pretend"></a>NS4NavBar4IB · Pretend

NS4 Nav Bar 4 IB/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="disk-misc-nsdpatch43_20-explorative"></a>NSDPatch43_20 · Explorative

NSDPatch/Install, InstallerLG 4655a72. Both end alike with nothing installed.

### <a name="disk-misc-nsdpatch43_20-update"></a>NSDPatch43_20 · Update

NSDPatch/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="disk-misc-nsdpatch43_20-pretend"></a>NSDPatch43_20 · Pretend

NSDPatch/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-misc-nsx_190u-pretend"></a>NSX_190U · Pretend

NSX-install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-nameday-update"></a>NameDay · Update

NameDay/NameDay.install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-nameday-pretend"></a>NameDay · Pretend

NameDay/NameDay.install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-patch-napalmpl-novice"></a>NapalmPL · Novice

napalmpl/Install, InstallerLG 7c4dce4. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "Napalm.catalog" in line 18.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Napalm.catalog (2310 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="game-patch-napalmpl-average"></a>NapalmPL · Average

napalmpl/Install, InstallerLG d20775f. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "Napalm.catalog" in line 18.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Napalm.catalog (2310 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="game-patch-napalmpl-expert"></a>NapalmPL · Expert

napalmpl/Install, InstallerLG ddd9643. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "Napalm.catalog" in line 18.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Napalm.catalog (2310 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="game-patch-napalmpl-explorative"></a>NapalmPL · Explorative

napalmpl/Install, InstallerLG 4655a72. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "Napalm.catalog" in line 18.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Napalm.catalog (2310 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="game-patch-napalmpl-update"></a>NapalmPL · Update

napalmpl/Install, InstallerLG 4f89436. The script copies into System:Locale/Catalogs/Polski, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "Napalm.catalog" in line 18.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Locale/Catalogs/Polski (dir ----rwed); only in B System:Locale/Catalogs/Polski/Napalm.catalog (2310 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="game-patch-napalmpl-pretend"></a>NapalmPL · Pretend

napalmpl/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-dtype-neochromedt-update"></a>NeochromeDT · Update

NeochromeDT/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-dtype-neochromedt-pretend"></a>NeochromeDT · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="util-misc-nerveex1_0-update"></a>NerveEX1_0 · Update

NerveEX/InstallNerveEX, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-nerveex1_0-pretend"></a>NerveEX1_0 · Pretend

NerveEX/InstallNerveEX, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-fido-netcall20c-novice"></a>NetCall20c · Novice

NetCall20c/Install_NetCall, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 104.".

### <a name="comm-fido-netcall20c-expert"></a>NetCall20c · Expert

NetCall20c/Install_NetCall, InstallerLG fcdba66. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 104.". The rig cancelled the request for volume "Mail" in both runs.

### <a name="comm-fido-netcall20c-explorative"></a>NetCall20c · Explorative

NetCall20c/Install_NetCall, InstallerLG 4655a72. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-fido-netcall20c-update"></a>NetCall20c · Update

NetCall20c/Install_NetCall, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "MAKEASSIGN: Can't make assign in line 104.". The rig cancelled the request for volume "Mail" in both runs.

### <a name="comm-fido-netcall20c-pretend"></a>NetCall20c · Pretend

NetCall20c/Install_NetCall, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "Mail" in Commodore's run.

### <a name="comm-net-netfs-revised-explorative"></a>NetFS · Explorative

NetFS/Install, InstallerLG 4655a72. The script copies into System:Explore/Prefs/Presets, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "def_Disk.info" in line 1058.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Explore/Prefs/Presets (dir ----rwed); only in B System:Explore/Prefs/Presets/NetFS (dir ----rwed); only in B System:Explore/Prefs/Presets/NetFS/banner.dtpic (12720 bytes ----rw-d); only in B System:Explore/Prefs/Presets/NetFS/def_Disk.info (1569 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-net-netfs-revised-update"></a>NetFS · Update

NetFS/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-net-netfs-revised-pretend"></a>NetFS · Pretend

PASS under the rule for a run where Commodore's Installer hangs or crashes and InstallerLG's result is judged alone (the user, 2026-12-10). Commodore's Installer 44.10 shows the closing text at 98% ("Press 'Esc' to Abort") and then a black screen, until the time limit; InstallerLG runs the same commands, ends with rc 0, and like 44.10 leaves the disks as they were, as a pretend run should. Commodore's run is 20261224-021101-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="comm-net-netgat13-novice"></a>NetGat13 · Novice

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "NetGate" in line 182.".

### <a name="comm-net-netgat13-average"></a>NetGat13 · Average

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "NetGate" in line 182.".

### <a name="comm-net-netgat13-expert"></a>NetGat13 · Expert

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG 236e30a. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "NetGate" in line 182.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-net-netgat13-update"></a>NetGat13 · Update

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "NetGate" in line 182.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-net-netgat13-pretend"></a>NetGat13 · Pretend

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-net-netgt13a-novice"></a>NetGt13a · Novice

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG 7c4dce4. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "NetGate" in line 182.".

### <a name="comm-net-netgt13a-average"></a>NetGt13a · Average

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "NetGate" in line 182.".

### <a name="comm-net-netgt13a-expert"></a>NetGt13a · Expert

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG 236e30a. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "NetGate" in line 182.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-net-netgt13a-update"></a>NetGt13a · Update

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "NetGate" in line 182.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-net-netgt13a-pretend"></a>NetGt13a · Pretend

NetGate/Install/Workbench2.1+/Install.installer, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-netinfoitacat-update"></a>NetInfoItaCat · Update

NetInfoItaCat/Install_NetInfoItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-netinfoitacat-pretend"></a>NetInfoItaCat · Pretend

NetInfoItaCat/Install_NetInfoItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-mail-netmail-13-update"></a>NetMail-13 · Update

NetMail/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-mail-netmail-13-pretend"></a>NetMail-13 · Pretend

NetMail/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-netprinteritacat-update"></a>NetPrinterItaCat · Update

NetPrinterItaCat/Install_NetPrinterItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-netprinteritacat-pretend"></a>NetPrinterItaCat · Pretend

NetPrinterItaCat/Install_NetPrinterItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-netprinter_fr-update"></a>NetPrinter_FR · Update

NetPrinter_FR/Install_Catalog, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-netprinter_fr-pretend"></a>NetPrinter_FR · Pretend

NetPrinter_FR/Install_Catalog, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-misc-netface-novice"></a>Netface · Novice

Install-Netface2-5, InstallerLG d4ad6bc. PASS by design. Line 143 is an (askstring) with (default @news-name1), which the script sets with (if @node-name (cat ...)) and no else, so to 0 when there is no node name. Commodore's Installer 43.3 stops there with "DEFAULT: String argument expected in line 143."; InstallerLG takes the number and goes on, so only it installs the rest: C:RX, C:WaitForPort, the drawers in pkg:NetFace and its lines in S:user-startup. InstallerLG takes a number or an unset variable where Commodore's wants a string, on purpose (decision 2026-12-08).

### <a name="comm-misc-netface-average"></a>Netface · Average

Install-Netface2-5, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:C/RX (968 bytes ----rwed); only in B System:C/WaitForPort (208 bytes ----rwed); changed System:S/user-startup (content 896 -> 962 bytes); only in B pkg:NetFace/AmTelnet (dir ----rwed); only in B pkg:NetFace/AmTelnet.info (2811 bytes ----rwed); only in B pkg:NetFace/bin (dir ----rwed); only in B pkg:NetFace/bin/Make-Assigns (1087 bytes -s--rwed); only in B pkg:NetFace/bin/NNTPTransfer (957 bytes -s--rwed); only in B pkg:NetFace/bin/PrepNews (824 bytes -s--rwed); only in B pkg:NetFace/DaFTP (dir ----rwed); and 24 more. Commodore's log ends with "DEFAULT: String argument expected in line 143.". Cause, as at Novice: line 143, an (askstring) with (default @news-name1), which the script sets to a string only when there is a node name, so it is 0; Commodore's Installer 44.10 stops there, InstallerLG takes the number and installs the rest. Counted as PASS: unset variable / number (2026-12-08) (issue #111).

### <a name="comm-misc-netface-expert"></a>Netface · Expert

Install-Netface2-5, InstallerLG 236e30a. Both finish (rc 0). The differences are the ones of the Average cell, the same files the same way, with Commodore's log ending "DEFAULT: String argument expected in line 143." there too, and that cell is PASS by the user's decision (see its note): only in B System:C/RX (968 bytes ----rwed); only in B System:C/WaitForPort (208 bytes ----rwed); changed System:S/user-startup (content 896 -> 962 bytes); only in B pkg:NetFace/AmTelnet (dir ----rwed); only in B pkg:NetFace/AmTelnet.info (2811 bytes ----rwed); only in B pkg:NetFace/bin (dir ----rwed); only in B pkg:NetFace/bin/Make-Assigns (1087 bytes -s--rwed); only in B pkg:NetFace/bin/NNTPTransfer (957 bytes -s--rwed); only in B pkg:NetFace/bin/PrepNews (824 bytes -s--rwed); only in B pkg:NetFace/DaFTP (dir ----rwed); and 24 more. Average's full list was not saved when that cell was written, so a rerun at Average on 7128ffa (2026-12-20) gave it: the same files the same way as here, and Commodore's log ends at the same line. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-misc-netface-update"></a>Netface · Update

Install-Netface2-5, InstallerLG 4f89436. The differences are the ones of the Average cell, the same files the same way, with Commodore's log ending "DEFAULT: String argument expected in line 143." there too, and that cell is PASS by the user's decision (see its note): only in B System:C/RX (968 bytes ----rwed); only in B System:C/WaitForPort (208 bytes ----rwed); changed System:S/user-startup (content 896 -> 962 bytes); only in B pkg:NetFace/AmTelnet (dir ----rwed); only in B pkg:NetFace/AmTelnet.info (2811 bytes ----rwed); only in B pkg:NetFace/bin (dir ----rwed); only in B pkg:NetFace/bin/Make-Assigns (1087 bytes -s--rwed); only in B pkg:NetFace/bin/NNTPTransfer (957 bytes -s--rwed); only in B pkg:NetFace/bin/PrepNews (824 bytes -s--rwed); only in B pkg:NetFace/DaFTP (dir ----rwed); and 24 more. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-misc-netface-pretend"></a>Netface · Pretend

Install-Netface2-5, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "DEFAULT: String argument expected in line 143.".

### <a name="networkpc-v3-8-novice"></a>NetworkPC v3.8 · Novice

NetworkPC/Install, InstallerLG e467770. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="networkpc-v3-8-average"></a>NetworkPC v3.8 · Average

NetworkPC/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:NetworkPC/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:NetworkPC/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="networkpc-v3-8-expert"></a>NetworkPC v3.8 · Expert

NetworkPC/Install, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:NetworkPC/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:NetworkPC/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="networkpc-v3-8-explorative"></a>NetworkPC v3.8 · Explorative

NetworkPC/Install, InstallerLG 4655a72. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:NetworkPC/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:NetworkPC/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="networkpc-v3-8-update"></a>NetworkPC v3.8 · Update

NetworkPC/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="networkpc-v3-8-pretend"></a>NetworkPC v3.8 · Pretend

NetworkPC/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-networksnooperitacat-update"></a>NetworkSnooperItaCat · Update

NetworkSnooperItaCat/Install_NetworkSnoopItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-tcp-networksnooperitacat-pretend"></a>NetworkSnooperItaCat · Pretend

NetworkSnooperItaCat/Install_NetworkSnoopItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-think-nevermind-pretend"></a>NeverMind · Pretend

NeverMind/NeverMind.Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-newchange13-update"></a>NewChange13 · Update

NewChange/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-newchange13-pretend"></a>NewChange13 · Pretend

NewChange/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="dev-blitz-newcommandset-novice"></a>NewCommandSet · Novice

NewCommandSet_V1.90/Install, InstallerLG 0092bb1. Both finish (rc 0) but leave different results (A: Commodore's Installer 43.3, B: InstallerLG; dates left out): only in B pkg:NewCommandSet_V1.90/NExamples/App.bb2 (1467 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/App.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Asl.bb2 (2733 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Asl.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Chunky.bb2 (1407 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Chunky.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Clipboard.bb2 (294 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Clipboard.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Commodity.bb2 (6123 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Commodity.bb2.xtra (1218 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/DoubleBuffering.bb2 (959 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/DoubleBuffering.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Drawing.bb2 (1034 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Drawing.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Font.bb2 (699 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Font.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/GadTools 1.bb2 (4886 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/GadTools 1.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/GadTools 2.bb2 (1439 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/GadTools 2.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/GT ImageGadget.bb2 (3775 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/GT ImageGadget.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Locale.bb2 (741 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Locale.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Menu.bb2 (2029 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Menu.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Palette.bb2 (942 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Palette.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Picture.bb2 (1404 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Picture.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Program 1.bb2 (3705 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Program 1.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Screen 1.bb2 (850 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Screen 1.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Screen 2.bb2 (747 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Screen 2.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/ScreenModePref.bb2 (9302 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/ScreenModePref.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Sort.bb2 (623 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Sort.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/ToolTypes1.bb2 (1559 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/ToolTypes1.bb2.xtra (1218 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/ToolTypes2.bb2 (3240 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/ToolTypes2.bb2.xtra (1218 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Window 1.bb2 (1563 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Window 1.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Window 2.bb2 (1462 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Window 2.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/XPK.bb2 (2076 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/XPK.bb2.xtra (1214 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't copy file "App.obj" in line 64.". Cause: the askdir default BlitzLibs: (line 16) does not exist on the test machine, so the destination becomes the package's own drawer, and line 64 copies NLibs/#?.obj onto itself. Commodore's Installer 43.3 fails there and stops; InstallerLG skips the copy of a file onto itself and goes on. Counted as PASS (the user's decision, 2026-12-09).

### <a name="dev-blitz-newcommandset-average"></a>NewCommandSet · Average

NewCommandSet_V1.90/Install, InstallerLG d20775f. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "App.obj" in line 64." there too, and that cell is PASS by the user's decision (see its note): only in B pkg:NewCommandSet_V1.90/NExamples/App.bb2 (1467 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/App.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Asl.bb2 (2733 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Asl.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Chunky.bb2 (1407 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Chunky.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Clipboard.bb2 (294 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Clipboard.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Commodity.bb2 (6123 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Commodity.bb2.xtra (1218 bytes ----rwed); and 40 more. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="dev-blitz-newcommandset-expert"></a>NewCommandSet · Expert

NewCommandSet_V1.90/Install, InstallerLG 236e30a. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "App.obj" in line 64." there too, and that cell is PASS by the user's decision (see its note): only in B pkg:NewCommandSet_V1.90/NExamples/App.bb2 (1467 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/App.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Asl.bb2 (2733 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Asl.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Chunky.bb2 (1407 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Chunky.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Clipboard.bb2 (294 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Clipboard.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Commodity.bb2 (6123 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Commodity.bb2.xtra (1218 bytes ----rwed); and 40 more. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="dev-blitz-newcommandset-update"></a>NewCommandSet · Update

NewCommandSet_V1.90/Install, InstallerLG 4f89436. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "App.obj" in line 64." there too, and that cell is PASS by the user's decision (see its note): only in B pkg:NewCommandSet_V1.90/NExamples/App.bb2 (1467 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/App.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Asl.bb2 (2733 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Asl.bb2.xtra (1214 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Chunky.bb2 (1407 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Chunky.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Clipboard.bb2 (294 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Clipboard.bb2.xtra (1206 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Commodity.bb2 (6123 bytes ----rwed); only in B pkg:NewCommandSet_V1.90/NExamples/Commodity.bb2.xtra (1218 bytes ----rwed); and 40 more. PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="dev-blitz-newcommandset-pretend"></a>NewCommandSet · Pretend

NewCommandSet_V1.90/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: File or drawer "" doesn't exist in line 73.". The rig cancelled the request for volume "BlitzLibs" and volume "Blitz2" in both runs.

### <a name="util-batch-newext-update"></a>NewEXT · Update

NewEXT/Install_NewExt, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-batch-newext-pretend"></a>NewEXT · Pretend

NewEXT/Install_NewExt, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-newedit116-explorative"></a>NewEdit116 · Explorative

Install, InstallerLG 4655a72. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed Work:Explore Dir/NewEdit.info (content 1022 -> 1024 bytes). Cause: the seeded (asknumber) gives 127, and the script writes the tool type CLIPUNIT with ("%s" unit), a number through %s; Commodore's Installer 44.10 writes CLIPUNIT= followed by one byte (0x5E), InstallerLG writes CLIPUNIT=127: the two bytes of the difference (a probe on a RAM copy of the icon, 2026-12-21). Counted as PASS: InstallerLG does the right thing (the user's decision on issue #148, format strings with a number for %s).

### <a name="util-cdity-newedit116-update"></a>NewEdit116 · Update

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-newedit116-pretend"></a>NewEdit116 · Pretend

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-newhomer-update"></a>NewHomer · Update

NewHomer/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-newhomer-pretend"></a>NewHomer · Pretend

NewHomer/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "T:Homer" in line 378.".

### <a name="util-wb-newicons46-novice"></a>NewIcons46 · Novice

NewIconsV4/Install/Install_NewIcons, InstallerLG 75ed5d2. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed System:Devs.info (content 2758 -> 2376 bytes); changed System:Devs/DataTypes.info (content 3219 -> 2592 bytes); changed System:Devs/DataTypes/8SVX.info (content 4201 -> 2209 bytes); changed System:Devs/DataTypes/AIFF.info (content 4203 -> 2211 bytes); changed System:Devs/DataTypes/AmigaGuide.info (content 4203 -> 2211 bytes); changed System:Devs/DataTypes/ANIM.info (content 4203 -> 2211 bytes); changed System:Devs/DataTypes/CDXL.info (content 4203 -> 2211 bytes); changed System:Devs/DataTypes/FTXT.info (content 4203 -> 2211 bytes); changed System:Devs/DataTypes/GIF.info (content 4201 -> 2209 bytes); changed System:Devs/DataTypes/ILBM.info (content 4201 -> 2209 bytes); and 219 more. Cause: 44.10's (copylib) put the package's older newicon.library (the high-end 40.2, 4,752 bytes) over the rig's own (45.0, 3,588 bytes; its version in the RomTag's ID string, no "$VER:"), with a plain "Copy file" in its log; 44.10's own (getversion) reads 45.0 from the rig's file, as InstallerLG does, which keeps the rig's file. The changed icons follow from it: the script rewrites them with the package's tool, which uses that library. Counted as PASS: a version bug of Commodore's Installer 44.10, which reads a version it can't find as 0; InstallerLG reads it and keeps the newer file, which is what (copylib) is for (set by the user 2026-12-14).

### <a name="util-wb-newicons46-expert"></a>NewIcons46 · Expert

NewIconsV4/Install/Install_NewIcons, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info; System:Prefs/Env-Archive/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed); only in A System:Prefs/Env-Archive/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-newicons46-update"></a>NewIcons46 · Update

NewIconsV4/Install/Install_NewIcons, InstallerLG 4f89436. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): changed System:Libs/newicon.library (content 4752 -> 3588 bytes). Cause, as at the other levels: 44.10's (copylib) put the package's older newicon.library (the high-end 40.2, 4,752 bytes) over the rig's own (45.0, 3,588 bytes; its version in the RomTag's ID string, no "$VER:"), with a plain "Copy file" in its log; InstallerLG reads 45.0 and keeps the rig's file, which is what (copylib) is for. (44.10's base install before it had left the rig's file in place.) PASS under the rule for this package (the user, 2026-12-14: a version bug of Commodore's Installer 44.10).

### <a name="util-wb-newicons46-pretend"></a>NewIcons46 · Pretend

NewIconsV4/Install/Install_NewIcons, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-wb-newinstaller17-novice"></a>NewInstaller17 · Novice

NewInstaller1_7/Install, InstallerLG 75ed5d2. Both stop at the same point and leave the same results (the same 95 files and drawers, alike in both): at 80% of the copies, with Commodore's Installer showing Libs/render.library being copied to System:Libs and InstallerLG showing the next file, neither goes on until the rig's timeout (200 s). The rig stalled once on InstallerLG's run and ran it again; only the second run counts. Counted as PASS: both stop at the same point (the user, 2026-12-10).

### <a name="util-wb-newinstaller17-average"></a>NewInstaller17 · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round the script's search for the LZX compressor, between its question and its drawer request (65 and 58 clicks in 200 s). The one difference is only in A, System:C/.info (2811 bytes), the icon 44.10 names as the destination is written: PASS under the rule that a .info is never a valid icon (the user, 2026-12-14). Commodore's run is 20261225-033725-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="util-wb-newinstaller17-expert"></a>NewInstaller17 · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop between asking for the drawer of the LZX compressor and the message that it isn't there, and are at different pages of that loop at the timeout; 44.10 also leaves System:C/.info: a .info is never a valid icon (the user, 2026-12-14).

### <a name="util-wb-newinstaller17-explorative"></a>NewInstaller17 · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop between asking for the drawer of the original Commodore Installer and the message that it isn't there, and are at different pages of that loop at the timeout; 44.10 also leaves System:C/.info: a .info is never a valid icon (the user, 2026-12-14).

### <a name="util-wb-newinstaller17-pretend"></a>NewInstaller17 · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's question (in Czech) whether to pick another drawer, as no packer was found in the one chosen (58 clicks each in 200 s), with nothing written.

### <a name="dev-blitz-newlibraryset-novice"></a>NewLibrarySet · Novice

NewLibrarySet_V1.10/Install, InstallerLG d4ad6bc. PASS by design. BlitzLibs: and Blitz2: do not exist, so (expandpath) gives "" and both destinations are the script's own drawer: line 47 copies NLibs/#?.obj onto themselves. Commodore's Installer 43.3 stops there with "COPYFILES: Couldn't copy file "Chunky.obj""; InstallerLG leaves the files intact and goes on, so only it copies the next step, the four examples (.bb2 and .bb2.xtra), into the script's drawer. InstallerLG does not stop on a copy of a file onto itself, on purpose (decision 2026-12-08). As in Action.

### <a name="dev-blitz-newlibraryset-average"></a>NewLibrarySet · Average

NewLibrarySet_V1.10/Install, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B pkg:NewLibrarySet_V1.10/Chunky_Example.bb2 (1081 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Chunky_Example.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_1.bb2 (1077 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_1.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_2.bb2 (514 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_2.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Window_Example.bb2 (1059 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Window_Example.bb2.xtra (1210 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't copy file "Chunky.obj" in line 47.". Cause, as at Novice: BlitzLibs: and Blitz2: don't exist, so both destinations are the script's own drawer and line 47 copies NLibs/#?.obj onto themselves; Commodore's Installer 44.10 stops there, InstallerLG leaves them and copies the examples. Counted as PASS: a copy onto itself (2026-12-08) (issue #111).

### <a name="dev-blitz-newlibraryset-expert"></a>NewLibrarySet · Expert

NewLibrarySet_V1.10/Install, InstallerLG 236e30a. The differences are the ones of the Average cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "Chunky.obj" in line 47." there too, and that cell is PASS by the user's decision (see its note): only in B pkg:NewLibrarySet_V1.10/Chunky_Example.bb2 (1081 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Chunky_Example.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_1.bb2 (1077 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_1.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_2.bb2 (514 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_2.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Window_Example.bb2 (1059 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Window_Example.bb2.xtra (1210 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="dev-blitz-newlibraryset-update"></a>NewLibrarySet · Update

NewLibrarySet_V1.10/Install, InstallerLG 4f89436. The differences are the ones of the Average cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "Chunky.obj" in line 47." there too, and that cell is PASS by the user's decision (see its note): only in B pkg:NewLibrarySet_V1.10/Chunky_Example.bb2 (1081 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Chunky_Example.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_1.bb2 (1077 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_1.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_2.bb2 (514 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Screen_Example_2.bb2.xtra (1210 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Window_Example.bb2 (1059 bytes ----rwed); only in B pkg:NewLibrarySet_V1.10/Window_Example.bb2.xtra (1210 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="dev-blitz-newlibraryset-pretend"></a>NewLibrarySet · Pretend

NewLibrarySet_V1.10/Install, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "BlitzLibs" and volume "Blitz2" in both runs.

### <a name="ftp-funet-fi-pub-amiga-fish-801-900-ff888-newlist-novice"></a>NewList-ff888 · Novice

Commodore's Installer 44.10 refuses the script (line 17) and installs nothing. InstallerLG runs it and installs nl in C: with its settings in ENVARC:. Counted as PASS: Commodore's Installer refuses the script and InstallerLG installs (the user's decision, 2026-12-17).

### <a name="game-wb-newmastermind_fr-update"></a>NewMasterMind_FR · Update

NewMasterMind_FR/Install_Catalog, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-wb-newmastermind_fr-pretend"></a>NewMasterMind_FR · Pretend

NewMasterMind_FR/Install_Catalog, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-newmode_v39-update"></a>NewMode_V39 · Update

newmode/NewMode-Install2, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-newmode_v39-pretend"></a>NewMode_V39 · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="util-wb-newpointers-explorative"></a>NewPointers · Explorative

Pointers/Installer, InstallerLG 145bf72. Both end alike and leave the same results. The rig cancelled the request for a volume in both runs.

### <a name="util-wb-newpointers-update"></a>NewPointers · Update

Pointers/Installer, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-wb-newpointers-pretend"></a>NewPointers · Pretend

Pointers/Installer, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff947-newtool-update"></a>NewTool-ff947 · Update

NewTool/Install NewTool, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff947-newtool-pretend"></a>NewTool-ff947 · Pretend

NewTool/Install NewTool, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff985-newtool-novice"></a>NewTool-ff985 · Novice

NewTool/Install NewTool, InstallerLG 43e727d. Both end alike and leave the same results.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff985-newtool-update"></a>NewTool-ff985 · Update

NewTool/Install NewTool, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="ftp-funet-fi-pub-amiga-fish-901-1000-ff985-newtool-pretend"></a>NewTool-ff985 · Pretend

NewTool/Install NewTool, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-wb-newtool26-update"></a>NewTool26 · Update

NewTool/Install NewTool, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-wb-newtool26-pretend"></a>NewTool26 · Pretend

NewTool/Install NewTool, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-newscoaster_fr-update"></a>NewsCoaster_FR · Update

NewsCoaster_FR/Install_Catalog, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-newscoaster_fr-pretend"></a>NewsCoaster_FR · Pretend

NewsCoaster_FR/Install_Catalog, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-newscoaster_mos-update"></a>NewsCoaster_MOS · Update

NewsCoaster/install_newscoaster, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "NewsCoaster.info" in line 132.".

### <a name="comm-news-newscoaster_mos-pretend"></a>NewsCoaster_MOS · Pretend

NewsCoaster/install_newscoaster, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "NewsCoaster.info" in line 132.".

### <a name="comm-news-newsrogdemo-explorative"></a>NewsRogDemo · Explorative

NewsRog/Install/Install-NewsRog, InstallerLG 4655a72. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-news-newsrogdemo-update"></a>NewsRogDemo · Update

NewsRog/Install/Install-NewsRog, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-newsrogdemo-pretend"></a>NewsRogDemo · Pretend

NewsRog/Install/Install-NewsRog, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-hint-nintendo64-update"></a>Nintendo64 · Update

Nintendo64/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-hint-nintendo64-pretend"></a>Nintendo64 · Pretend

Nintendo64/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="mus-misc-noiseconverteritacat-update"></a>NoiseConverterItaCat · Update

NoiseConverterItaCat/Install_NoiseConverterItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="mus-misc-noiseconverteritacat-pretend"></a>NoiseConverterItaCat · Pretend

NoiseConverterItaCat/Install_NoiseConverterItaCat, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="text-misc-norwegian-novice"></a>Norwegian · Novice

Install, InstallerLG 2e47acd. Both end alike with nothing installed.

### <a name="text-misc-norwegian-average"></a>Norwegian · Average

Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="text-misc-norwegian-expert"></a>Norwegian · Expert

Install, InstallerLG 236e30a. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="text-misc-norwegian-explorative"></a>Norwegian · Explorative

Install, InstallerLG 4655a72. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="text-misc-norwegian-update"></a>Norwegian · Update

Install, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="text-misc-norwegian-pretend"></a>Norwegian · Pretend

Install, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "AlphaSpell" in Commodore's run.

### <a name="misc-emu-nostalgia-update"></a>Nostalgia · Update

Nostalgia/Install_English, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="misc-emu-nostalgia-pretend"></a>Nostalgia · Pretend

Nostalgia/Install_English, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-think-noughts-update"></a>Noughts · Update

NoughtsAndCrossesDeluxe/NoughtsAndCrosses.install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-think-noughts-pretend"></a>Noughts · Pretend

NoughtsAndCrossesDeluxe/NoughtsAndCrosses.install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="nucleus-menu-designer-v1-0a-update"></a>Nucleus Menu Designer v1.0a · Update

Install_Nucleus, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="nucleus-menu-designer-v1-0a-pretend"></a>Nucleus Menu Designer v1.0a · Pretend

Install_Nucleus, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="nucleus-menu-designer-v1-1a-update"></a>Nucleus Menu Designer v1.1a · Update

Install_Nucleus, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="nucleus-menu-designer-v1-1a-pretend"></a>Nucleus Menu Designer v1.1a · Pretend

Install_Nucleus, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-misc-nvmdiz-update"></a>nVmDIZ · Update

nVmDIZ/nVmDIZ_Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Ask Choice: User selected "#1: 10 lines".".

### <a name="comm-misc-nvmdiz-pretend"></a>nVmDIZ · Pretend

nVmDIZ/nVmDIZ_Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Ask Choice: User selected "#1: 10 lines".".

### <a name="comm-tcp-nc21-novice"></a>nc21 · Novice

2.1/Install, InstallerLG 7c4dce4. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 38.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (113364 bytes ----rwed); only in B System:System/MUI/Libs/mui/NFloattext.mcc (4584 bytes ----rwed); only in B System:System/MUI/Libs/mui/NList.mcc (122988 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListview.mcc (7308 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListviews.mcp (19272 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinput.mcc (31648 bytes ----rwed); only in B System:System/MUI/Libs/mui/textinput.mcp (11600 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinputscroll.mcc (2192 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc21-average"></a>nc21 · Average

2.1/Install, InstallerLG d20775f. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 38.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (113364 bytes ----rwed); only in B System:System/MUI/Libs/mui/NFloattext.mcc (4584 bytes ----rwed); only in B System:System/MUI/Libs/mui/NList.mcc (122988 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListview.mcc (7308 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListviews.mcp (19272 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinput.mcc (31648 bytes ----rwed); only in B System:System/MUI/Libs/mui/textinput.mcp (11600 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinputscroll.mcc (2192 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc21-expert"></a>nc21 · Expert

2.1/Install, InstallerLG 236e30a. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 38.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (113364 bytes ----rwed); only in B System:System/MUI/Libs/mui/NFloattext.mcc (4584 bytes ----rwed); only in B System:System/MUI/Libs/mui/NList.mcc (122988 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListview.mcc (7308 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListviews.mcp (19272 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinput.mcc (31648 bytes ----rwed); only in B System:System/MUI/Libs/mui/textinput.mcp (11600 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinputscroll.mcc (2192 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc21-explorative"></a>nc21 · Explorative

2.1/Install, InstallerLG 4655a72. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 38.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (113364 bytes ----rwed); only in B System:Explore/CManager (107884 bytes ----rwed); only in B System:Explore/GENESiS (64532 bytes ----rwed); only in B System:Explore/GENESiSPrefs (121560 bytes ----rwed); only in B System:Explore/GENESiSReport (30776 bytes ----rwed); only in B System:Explore/GENESiSWizard (176768 bytes ----rwed); only in B System:Explore/Libs (dir ----rwed); only in B System:Explore/Libs/genesis.library (11708 bytes ----rwed); only in B System:Explore/Libs/genesislogger.library (2436 bytes ----rwed); and 41 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc21-update"></a>nc21 · Update

2.1/Install, InstallerLG 4f89436. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 38.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (113364 bytes ----rwed); only in B System:System/MUI/Libs/mui/NFloattext.mcc (4584 bytes ----rwed); only in B System:System/MUI/Libs/mui/NList.mcc (122988 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListview.mcc (7308 bytes ----rwed); only in B System:System/MUI/Libs/mui/NListviews.mcp (19272 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinput.mcc (31648 bytes ----rwed); only in B System:System/MUI/Libs/mui/textinput.mcp (11600 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinputscroll.mcc (2192 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc21-pretend"></a>nc21 · Pretend

2.1/Install, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "netconnect2" in Commodore's run.

### <a name="comm-tcp-nc22-novice"></a>nc22 · Novice

Install, InstallerLG 0092bb1. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 43.3 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 47.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (124364 bytes ----rwed); only in B System:System/MUI/Libs/mui/NList.mcc (133224 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinput.mcc (31620 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc22-average"></a>nc22 · Average

Install, InstallerLG d20775f. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 47.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (124364 bytes ----rwed); only in B System:System/MUI/Libs/mui/NList.mcc (133224 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinput.mcc (31620 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc22-expert"></a>nc22 · Expert

Install, InstallerLG 236e30a. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 47.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (124364 bytes ----rwed); only in B System:System/MUI/Libs/mui/NList.mcc (133224 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinput.mcc (31620 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc22-explorative"></a>nc22 · Explorative

Install, InstallerLG 4655a72. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 47.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (124364 bytes ----rwed); only in B System:Explore/bin (dir ----rwed); only in B System:Explore/bin/socks5 (85296 bytes ----rwed); only in B System:Explore/db (dir ----rwed); only in B System:Explore/db/modems (4347 bytes ----rwed); only in B System:Explore/Genesis (68048 bytes ----rwed); only in B System:Explore/genesis_converter (5164 bytes ----rwed); only in B System:Explore/GenesisPrefs (133868 bytes ----rwed); only in B System:Explore/GenesisReport (39496 bytes ----rwed); and 31 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc22-update"></a>nc22 · Update

Install, InstallerLG 4f89436. The script copies into System:Devs/networks, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "appp.device" in line 47.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B System:Devs/networks (dir ----rwed); only in B System:Devs/networks/appp.device (124364 bytes ----rwed); only in B System:System/MUI/Libs/mui/NList.mcc (133224 bytes ----rwed); only in B System:System/MUI/Libs/mui/Textinput.mcc (31620 bytes ----rwed)). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="comm-tcp-nc22-pretend"></a>nc22 · Pretend

Install, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "AmiTCP" and volume "netconnect2" in Commodore's run.

### <a name="comm-tcp-nc23-novice"></a>nc23 · Novice

2.3/Install, InstallerLG 0092bb1. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't create directory "AmiTCP:" in line 40.".

### <a name="comm-tcp-nc23-average"></a>nc23 · Average

2.3/Install, InstallerLG d20775f. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't create directory "AmiTCP:" in line 40.".

### <a name="comm-tcp-nc23-expert"></a>nc23 · Expert

2.3/Install, InstallerLG 236e30a. Both end alike and leave the same results. Commodore's log ends with "COPYFILES: Couldn't copy file "Genesis" in line 40.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-tcp-nc23-explorative"></a>nc23 · Explorative

2.3/Install, InstallerLG 145bf72. Both end alike and leave the same results. The rig cancelled the request for volume "AmiTCP" and volume "netconnect2" in Commodore's run.

### <a name="comm-tcp-nc23-update"></a>nc23 · Update

2.3/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't create directory "AmiTCP:" in line 40.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-tcp-nc23-pretend"></a>nc23 · Pretend

2.3/Install, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "AmiTCP" and volume "netconnect2" in Commodore's run.

### <a name="dev-lib-neon-novice"></a>neon · Novice

neon-0.29.6/Install-OS4, InstallerLG 75ed5d2. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "SObjs:so-installer" in line 14.".

### <a name="dev-lib-neon-expert"></a>neon · Expert

neon-0.29.6/Install-OS4, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "SObjs:so-installer" in line 14.". The rig cancelled the request for volume "SObjs" in both runs.

### <a name="dev-lib-neon-explorative"></a>neon · Explorative

neon-0.29.6/Install-OS4, InstallerLG 145bf72. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "SObjs:so-installer" in line 14.". The rig cancelled the request for volume "SObjs" in both runs.

### <a name="dev-lib-neon-update"></a>neon · Update

neon-0.29.6/Install-OS4, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "MAKEDIR: Couldn't create directory "SObjs:so-installer" in line 14.". The rig cancelled the request for volume "SObjs" in both runs.

### <a name="dev-lib-neon-pretend"></a>neon · Pretend

neon-0.29.6/Install-OS4, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "SObjs" in Commodore's run.

### <a name="comm-tcp-netinfo-novice"></a>netinfo · Novice

NetInfo_211/Install_NetInfo, InstallerLG 75ed5d2. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B pkg:NetInfo-II.info (1233 bytes ----rwed); only in B pkg:NetInfo_211/NetInfo (dir ----rwed); only in B pkg:NetInfo_211/NetInfo.info (2811 bytes ----rwed); only in B pkg:NetInfo_211/NetInfo/NetInfo.2.11 (78712 bytes ----rwed); only in B pkg:NetInfo_211/NetInfo/NetInfo.2.11.info (4542 bytes ----rwed). Commodore's log ends with "COPYFILES: File or drawer "" doesn't exist in line 227.". Cause: the askdir default for the program's drawer is the AmiTCP: or Inet: assign, which the rig does not have, so the destination is "", the package's own drawer. The script then takes its own NetInfo for an installed old version: it copies it to NetInfo.2.11 and deletes it (lines 217 and 223, alike in both), and at line 227 copies that back into a drawer named NetInfo, which Commodore's Installer 44.10 does not create ("File or drawer "" doesn't exist"); InstallerLG creates it and goes on. Everything only in B comes from line 227 on. An artifact of the test machine's setup. Counted as PASS: InstallerLG creates a drawer that Commodore's Installer won't (the user's decision of 2026-12-07; set by the user 2026-12-14).

### <a name="comm-tcp-netinfo-expert"></a>netinfo · Expert

NetInfo_211/Install_NetInfo, InstallerLG 236e30a. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "COPYFILES: File or drawer "" doesn't exist in line 227." there too, and that cell is PASS by the user's decision (see its note): only in B pkg:NetInfo-II.info (1233 bytes ----rwed); only in B pkg:NetInfo_211/NetInfo (dir ----rwed); only in B pkg:NetInfo_211/NetInfo.info (2811 bytes ----rwed); only in B pkg:NetInfo_211/NetInfo/NetInfo.2.11 (78712 bytes ----rwed); only in B pkg:NetInfo_211/NetInfo/NetInfo.2.11.info (4542 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-tcp-netinfo-update"></a>netinfo · Update

NetInfo_211/Install_NetInfo, InstallerLG 4f89436. The differences are the ones of the Novice cell, the same files the same way, with Commodore's log ending "COPYFILES: File or drawer "" doesn't exist in line 227." there too, and that cell is PASS by the user's decision (see its note): only in B pkg:NetInfo-II.info (1233 bytes ----rwed); only in B pkg:NetInfo_211/NetInfo (dir ----rwed); only in B pkg:NetInfo_211/NetInfo.info (2811 bytes ----rwed); only in B pkg:NetInfo_211/NetInfo/NetInfo.2.11 (78712 bytes ----rwed); only in B pkg:NetInfo_211/NetInfo/NetInfo.2.11.info (4542 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-tcp-netinfo-pretend"></a>netinfo · Pretend

NetInfo_211/Install_NetInfo, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "NetInfo.2.11" in line 227.".

### <a name="comm-tcp-netinput37-3-novice"></a>netinput37.3 · Novice

NetInput/Install, InstallerLG d4ad6bc. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "netinputd" in line 109.".

### <a name="comm-tcp-netinput37-3-average"></a>netinput37.3 · Average

NetInput/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "netinputd" in line 109.".

### <a name="comm-tcp-netinput37-3-expert"></a>netinput37.3 · Expert

NetInput/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "netinputd" in line 109.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-tcp-netinput37-3-update"></a>netinput37.3 · Update

NetInput/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "netinputd" in line 109.". The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-tcp-netinput37-3-pretend"></a>netinput37.3 · Pretend

NetInput/Install, InstallerLG 4f89436. Both end alike with nothing installed. The rig cancelled the request for volume "AmiTCP" in both runs.

### <a name="comm-www-netsurf-novice"></a>netsurf · Novice

NetSurf/Install, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="comm-www-netsurf-average"></a>netsurf · Average

NetSurf/Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="comm-www-netsurf-expert"></a>netsurf · Expert

NetSurf/Install, InstallerLG 236e30a. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-www-netsurf-explorative"></a>netsurf · Explorative

NetSurf/Install, InstallerLG 91b22c0. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-www-netsurf-update"></a>netsurf · Update

NetSurf/Install, InstallerLG 4f89436. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-www-netsurf-pretend"></a>netsurf · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="netsurf_039-novice"></a>netsurf_039 · Novice

NetSurf/Install, InstallerLG e467770. Both end alike with nothing installed.

### <a name="netsurf_039-average"></a>netsurf_039 · Average

NetSurf/Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="netsurf_039-expert"></a>netsurf_039 · Expert

NetSurf/Install, InstallerLG 236e30a. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="netsurf_039-explorative"></a>netsurf_039 · Explorative

NetSurf/Install, InstallerLG 91b22c0. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="netsurf_039-update"></a>netsurf_039 · Update

NetSurf/Install, InstallerLG 4f89436. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="netsurf_039-pretend"></a>netsurf_039 · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="netsurf_38-novice"></a>netsurf_38 · Novice

NetSurf/Install, InstallerLG e467770. Both end alike with nothing installed.

### <a name="netsurf_38-average"></a>netsurf_38 · Average

NetSurf/Install, InstallerLG d20775f. Both end alike with nothing installed.

### <a name="netsurf_38-expert"></a>netsurf_38 · Expert

NetSurf/Install, InstallerLG 236e30a. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="netsurf_38-explorative"></a>netsurf_38 · Explorative

NetSurf/Install, InstallerLG 91b22c0. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="netsurf_38-update"></a>netsurf_38 · Update

NetSurf/Install, InstallerLG 4f89436. Both end alike with nothing installed. The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="netsurf_38-pretend"></a>netsurf_38 · Pretend

Commodore's Installer 44.10 offered no Pretend choice (its welcome screens never came), so it installed for real and there is no dry run to compare: N/A by the user's decision on issue #209 (2026-12-21).

### <a name="comm-www-netsurf_os3-novice"></a>netsurf_os3 · Novice

NetSurf/Install, InstallerLG 7c4dce4. Both end alike with nothing installed.

### <a name="comm-www-netsurf_os3-average"></a>netsurf_os3 · Average

NetSurf/Install, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Prefs/Env-Archive/Sys/def_css.info (5082 bytes ----rwed); only in B pkg:NetSurf/NetSurf.info (14818 bytes ----rwed); only in A pkg:NetSurf/Resources/SearchEngines (2365 bytes ----rwed); only in B pkg:NetSurf/Resources/SearchEngines.backup (2365 bytes ----rwed); changed pkg:NetSurf/Rexx/CloseTabs.nsrx (comment "" -> "Close other tabs"); changed pkg:NetSurf/Rexx/viewsource.nsrx (comment "" -> "View source"); only in B pkg:NetSurf/Users (dir ----rwed); only in B pkg:NetSurf/Users/Default (dir ----rwed); only in B pkg:NetSurf/Users/Default/Choices (64 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't copy file "NetSurf" in line 193.". Not counted, known differences (the user, 2026-12-08): System:Fonts/courier.font (content 1304 -> 1304 bytes; known: the same font sizes in another order); System:Fonts/diamond.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/emerald.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/garnet.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/helvetica.font (content 1564 -> 1564 bytes; known: the same font sizes in another order); System:Fonts/opal.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/ruby.font (content 784 -> 784 bytes; known: the same font sizes in another order); System:Fonts/sapphire.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/times.font (content 1304 -> 1304 bytes; known: the same font sizes in another order). Cause: at Average the destination stays "", the script's own drawer, and line 193 copies NetSurf onto itself; Commodore's Installer 44.10 stops there ("Couldn't copy file", object in use), InstallerLG goes on. Counted as PASS: a copy onto itself (2026-12-08) (issue #111).

### <a name="comm-www-netsurf_os3-expert"></a>netsurf_os3 · Expert

NetSurf/Install, InstallerLG 236e30a. The differences are the ones of the Average cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "NetSurf" in line 193." there too, and that cell is PASS by the user's decision (see its note): only in B System:Prefs/Env-Archive/Sys/def_css.info (5082 bytes ----rwed); only in B pkg:NetSurf/NetSurf.info (14818 bytes ----rwed); only in A pkg:NetSurf/Resources/SearchEngines (2365 bytes ----rwed); only in B pkg:NetSurf/Resources/SearchEngines.backup (2365 bytes ----rwed); changed pkg:NetSurf/Rexx/CloseTabs.nsrx (comment "" -> "Close other tabs"); changed pkg:NetSurf/Rexx/viewsource.nsrx (comment "" -> "View source"); only in B pkg:NetSurf/Users (dir ----rwed); only in B pkg:NetSurf/Users/Default (dir ----rwed); only in B pkg:NetSurf/Users/Default/Choices (64 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="netsurf_os3_039beta-average"></a>netsurf_os3_039beta · Average

NetSurf/Install, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Prefs/Env-Archive/Sys/def_css.info (5082 bytes --p-rwed); only in B pkg:NetSurf/NetSurf.info (14818 bytes --p-rwed); only in A pkg:NetSurf/Resources/SearchEngines (2519 bytes --p-rwed); only in B pkg:NetSurf/Resources/SearchEngines.backup (2519 bytes --p-rwed); changed pkg:NetSurf/Rexx/CloseTabs.nsrx (comment "" -> "Close other tabs"); changed pkg:NetSurf/Rexx/viewsource.nsrx (comment "" -> "View source"); only in B pkg:NetSurf/Users (dir ----rwed); only in B pkg:NetSurf/Users/Default (dir ----rwed); only in B pkg:NetSurf/Users/Default/Choices (64 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't copy file "NetSurf" in line 193.". Not counted, known differences (the user, 2026-12-08): System:Fonts/courier.font (content 1304 -> 1304 bytes; known: the same font sizes in another order); System:Fonts/diamond.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/emerald.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/garnet.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/helvetica.font (content 1564 -> 1564 bytes; known: the same font sizes in another order); System:Fonts/opal.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/ruby.font (content 784 -> 784 bytes; known: the same font sizes in another order); System:Fonts/sapphire.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/times.font (content 1304 -> 1304 bytes; known: the same font sizes in another order). Cause: at Average the destination stays "", the script's own drawer, and line 193 copies NetSurf onto itself; Commodore's Installer 44.10 stops there ("Couldn't copy file", object in use), InstallerLG goes on. Counted as PASS: a copy onto itself (2026-12-08) (issue #111).

### <a name="netsurf_os3_039beta-expert"></a>netsurf_os3_039beta · Expert

NetSurf/Install, InstallerLG 236e30a. The differences are the ones of the Average cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "NetSurf" in line 193." there too, and that cell is PASS by the user's decision (see its note): only in B System:Prefs/Env-Archive/Sys/def_css.info (5082 bytes --p-rwed); only in B pkg:NetSurf/NetSurf.info (14818 bytes --p-rwed); only in A pkg:NetSurf/Resources/SearchEngines (2519 bytes --p-rwed); only in B pkg:NetSurf/Resources/SearchEngines.backup (2519 bytes --p-rwed); changed pkg:NetSurf/Rexx/CloseTabs.nsrx (comment "" -> "Close other tabs"); changed pkg:NetSurf/Rexx/viewsource.nsrx (comment "" -> "View source"); only in B pkg:NetSurf/Users (dir ----rwed); only in B pkg:NetSurf/Users/Default (dir ----rwed); only in B pkg:NetSurf/Users/Default/Choices (64 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="netsurf_os3_310beta-average"></a>netsurf_os3_310beta · Average

NetSurf/Install, InstallerLG d20775f. Both finish (rc 0) but leave different results (A: Commodore's Installer 44.10, B: InstallerLG; dates left out): only in B System:Prefs/Env-Archive/Sys/def_css.info (5082 bytes --p-rwed); only in B pkg:NetSurf/NetSurf.info (14818 bytes --p-rwed); only in A pkg:NetSurf/Resources/SearchEngines (2519 bytes --p-rwed); only in B pkg:NetSurf/Resources/SearchEngines.backup (2519 bytes --p-rwed); changed pkg:NetSurf/Rexx/CloseTabs.nsrx (comment "" -> "Close other tabs"); changed pkg:NetSurf/Rexx/viewsource.nsrx (comment "" -> "View source"); only in B pkg:NetSurf/Users (dir ----rwed); only in B pkg:NetSurf/Users/Default (dir ----rwed); only in B pkg:NetSurf/Users/Default/Choices (64 bytes ----rwed). Commodore's log ends with "COPYFILES: Couldn't copy file "NetSurf" in line 193.". Not counted, known differences (the user, 2026-12-08): System:Fonts/courier.font (content 1304 -> 1304 bytes; known: the same font sizes in another order); System:Fonts/diamond.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/emerald.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/garnet.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/helvetica.font (content 1564 -> 1564 bytes; known: the same font sizes in another order); System:Fonts/opal.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/ruby.font (content 784 -> 784 bytes; known: the same font sizes in another order); System:Fonts/sapphire.font (content 524 -> 524 bytes; known: the same font sizes in another order); System:Fonts/times.font (content 1304 -> 1304 bytes; known: the same font sizes in another order). Cause: at Average the destination stays "", the script's own drawer, and line 193 copies NetSurf onto itself; Commodore's Installer 44.10 stops there ("Couldn't copy file", object in use), InstallerLG goes on. Counted as PASS: a copy onto itself (2026-12-08) (issue #111).

### <a name="netsurf_os3_310beta-expert"></a>netsurf_os3_310beta · Expert

NetSurf/Install, InstallerLG 236e30a. The differences are the ones of the Average cell, the same files the same way, with Commodore's log ending "COPYFILES: Couldn't copy file "NetSurf" in line 193." there too, and that cell is PASS by the user's decision (see its note): only in B System:Prefs/Env-Archive/Sys/def_css.info (5082 bytes --p-rwed); only in B pkg:NetSurf/NetSurf.info (14818 bytes --p-rwed); only in A pkg:NetSurf/Resources/SearchEngines (2519 bytes --p-rwed); only in B pkg:NetSurf/Resources/SearchEngines.backup (2519 bytes --p-rwed); changed pkg:NetSurf/Rexx/CloseTabs.nsrx (comment "" -> "Close other tabs"); changed pkg:NetSurf/Rexx/viewsource.nsrx (comment "" -> "View source"); only in B pkg:NetSurf/Users (dir ----rwed); only in B pkg:NetSurf/Users/Default (dir ----rwed); only in B pkg:NetSurf/Users/Default/Choices (64 bytes ----rwed). PASS under the rule that carries such a decision to the other levels (the user, 2026-12-18, issue #104).

### <a name="comm-mail-newnet-novice"></a>newNET · Novice

newnet/install-newNET, InstallerLG 994aa38. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-mail-newnet-average"></a>newNET · Average

newnet/install-newNET, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-mail-newnet-expert"></a>newNET · Expert

newnet/install-newNET, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-mail-newnet-explorative"></a>newNET · Explorative

newnet/install-newNET, InstallerLG 4655a72. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-mail-newnet-update"></a>newNET · Update

newnet/install-newNET, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-mail-newnet-pretend"></a>newNET · Pretend

newnet/install-newNET, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-think-newmastermind-update"></a>newmastermind · Update

newmastermind/install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-think-newmastermind-pretend"></a>newmastermind · Pretend

newmastermind/install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-newscoaster-update"></a>newscoaster · Update

NewsCoaster/install_newscoaster, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-newscoaster-pretend"></a>newscoaster · Pretend

NewsCoaster/install_newscoaster, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-net-nfs-handler_rs-novice"></a>nfs-handler_rs · Novice

nfs-handler/Install, InstallerLG 7c4dce4. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-net-nfs-handler_rs-average"></a>nfs-handler_rs · Average

nfs-handler/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="comm-net-nfs-handler_rs-expert"></a>nfs-handler_rs · Expert

nfs-handler/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-net-nfs-handler_rs-explorative"></a>nfs-handler_rs · Explorative

nfs-handler/Install, InstallerLG 4655a72. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-net-nfs-handler_rs-update"></a>nfs-handler_rs · Update

nfs-handler/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="comm-net-nfs-handler_rs-pretend"></a>nfs-handler_rs · Pretend

nfs-handler/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="game-data-ngl-muiminedz-rmx-novice"></a>ngl-MUIMineDZ-RMX · Novice

Broken script and archive. It doesn't work with the CBM installer (44.10) either.

ngl-MUIMineDZ-RMX/Faces/Install.script, InstallerLG 40c3fbf. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Images/#?" in line 45.".

### <a name="game-data-ngl-muiminedz-rmx-average"></a>ngl-MUIMineDZ-RMX · Average

ngl-MUIMineDZ-RMX/Faces/Install.script, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Images/#?" in line 45.".

### <a name="game-data-ngl-muiminedz-rmx-expert"></a>ngl-MUIMineDZ-RMX · Expert

ngl-MUIMineDZ-RMX/Faces/Install.script, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Images/#?" in line 45.".

### <a name="game-data-ngl-muiminedz-rmx-explorative"></a>ngl-MUIMineDZ-RMX · Explorative

ngl-MUIMineDZ-RMX/Faces/Install.script, InstallerLG 4655a72. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Images/#?" in line 45.".

### <a name="game-data-ngl-muiminedz-rmx-update"></a>ngl-MUIMineDZ-RMX · Update

ngl-MUIMineDZ-RMX/Faces/Install.script, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Images/#?" in line 45.".

### <a name="game-data-ngl-muiminedz-rmx-pretend"></a>ngl-MUIMineDZ-RMX · Pretend

ngl-MUIMineDZ-RMX/Faces/Install.script, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "Images/#?" in line 45.".

### <a name="comm-net-ngnfs-aarch64-aros-novice"></a>ngnfs.aarch64-aros · Novice

NG-nfs-handler/Source/dist/Install-NG-nfs-handler, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: the script run is the copy in Source/dist, which does not find the archive's Docs/COPYING beside it, so it loops asking with (askdir) for the archive's NG-nfs-handler drawer; the default SYS: is not it, and both ask again after every Proceed. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="comm-net-ngnfs-aarch64-aros-average"></a>ngnfs.aarch64-aros · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round the script's question for the handler drawer of the archive, SYS: chosen each time (35 to 39 clicks in 200 s), with nothing written.

### <a name="comm-net-ngnfs-aarch64-aros-expert"></a>ngnfs.aarch64-aros · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop asking for the drawer of the archive with the handler's OS3/OS4/MOS builds; no change on disk.

### <a name="comm-net-ngnfs-aarch64-aros-explorative"></a>ngnfs.aarch64-aros · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask again and again for the NG-nfs-handler drawer of the archive, after the rig's Explorative answer (a drawer that isn't there), with the same files on disk.

### <a name="comm-net-ngnfs-aarch64-aros-pretend"></a>ngnfs.aarch64-aros · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's question for the handler drawer of the archive, SYS: chosen each time (38 clicks each in 200 s), with nothing written.

### <a name="comm-net-ngnfs-i386-aros-novice"></a>ngnfs.i386-aros · Novice

NG-nfs-handler/Source/dist/Install-NG-nfs-handler, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: the script run is the copy in Source/dist, which does not find the archive's Docs/COPYING beside it, so it loops asking with (askdir) for the archive's NG-nfs-handler drawer; the default SYS: is not it, and both ask again after every Proceed. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="comm-net-ngnfs-i386-aros-average"></a>ngnfs.i386-aros · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round the script's question for the handler drawer of the archive, SYS: chosen each time (35 to 39 clicks in 200 s), with nothing written.

### <a name="comm-net-ngnfs-i386-aros-expert"></a>ngnfs.i386-aros · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop asking for the drawer of the archive with the handler's OS3/OS4/MOS builds; no change on disk.

### <a name="comm-net-ngnfs-i386-aros-explorative"></a>ngnfs.i386-aros · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask again and again for the NG-nfs-handler drawer of the archive, after the rig's Explorative answer (a drawer that isn't there), with the same files on disk.

### <a name="comm-net-ngnfs-i386-aros-pretend"></a>ngnfs.i386-aros · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's request to pick the NG-nfs-handler drawer (40 and 39 clicks in 200 s), with the same files on disk.

### <a name="comm-net-ngnfs-x86_64-aros-novice"></a>ngnfs.x86_64-aros · Novice

NG-nfs-handler/Source/dist/Install-NG-nfs-handler, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: the script run is the copy in Source/dist, which does not find the archive's Docs/COPYING beside it, so it loops asking with (askdir) for the archive's NG-nfs-handler drawer; the default SYS: is not it, and both ask again after every Proceed. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="comm-net-ngnfs-x86_64-aros-average"></a>ngnfs.x86_64-aros · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both go round the script's question for the handler drawer of the archive, SYS: chosen each time (35 to 39 clicks in 200 s), with nothing written.

### <a name="comm-net-ngnfs-x86_64-aros-expert"></a>ngnfs.x86_64-aros · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both loop asking for the drawer of the archive with the handler's OS3/OS4/MOS builds; no change on disk.

### <a name="comm-net-ngnfs-x86_64-aros-explorative"></a>ngnfs.x86_64-aros · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask again and again for the NG-nfs-handler drawer of the archive, after the rig's Explorative answer (a drawer that isn't there), with the same files on disk.

### <a name="comm-net-ngnfs-x86_64-aros-pretend"></a>ngnfs.x86_64-aros · Pretend

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both, in Pretend mode, go round the script's request to pick the NG-nfs-handler drawer (36 and 37 clicks in 200 s), with the same files on disk.

### <a name="comm-fido-nlv103-expert"></a>nlv103 · Expert

nodelistviewer/install/Install_2.1+, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="comm-fido-nlv103-update"></a>nlv103 · Update

nodelistviewer/install/Install_2.1+, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-fido-nlv103-pretend"></a>nlv103 · Pretend

nodelistviewer/install/Install_2.1+, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="dev-amos-nlw_source-novice"></a>nlw_source · Novice

nlw_source/NL_Merge, InstallerLG d20775f. Both Installers stop at the same point and leave the same disk: the script asks with (askdisk) for the NL_Winner disks in DF0: and DF1:, which the rig does not have; Commodore's asks again after every Proceed, InstallerLG's request waits. PASS under the rule for both Installers stopping at the same point (the user, 2026-12-10).

### <a name="dev-amos-nlw_source-average"></a>nlw_source · Average

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask for the shareware and registered disks in DF0: and DF1:, which isn't there, with nothing written; 44.10 asks again after each Proceed, InstallerLG waits at its Retry/Skip/Abort request.

### <a name="dev-amos-nlw_source-expert"></a>nlw_source · Expert

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both wait for the shareware and registered ML_Winner disks, which the test machine doesn't have; no change on disk.

### <a name="dev-amos-nlw_source-explorative"></a>nlw_source · Explorative

PASS: both stop at the same point (the user, 2026-12-10, 2026-12-13): both ask for the NL_Winner disks, which the rig doesn't have, with the same files on disk.

### <a name="util-misc-nlwinner-novice"></a>nlwinner · Novice

NL_Winner/NL_Extras/NL_Install, InstallerLG 9bb0b8a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "NL_Winner:" in line 22.". The rig cancelled the request for volume "NL_Winner" in both runs.

### <a name="util-misc-nlwinner-average"></a>nlwinner · Average

NL_Winner/NL_Extras/NL_Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "NL_Winner:" in line 22.".

### <a name="util-misc-nlwinner-expert"></a>nlwinner · Expert

NL_Winner/NL_Extras/NL_Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "NL_Winner:" in line 22.". The rig cancelled the request for volume "NL_Winner" in both runs.

### <a name="util-misc-nlwinner-explorative"></a>nlwinner · Explorative

NL_Winner/NL_Extras/NL_Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "NL_Winner:" in line 22.". The rig cancelled the request for volume "NL_Winner" in both runs.

### <a name="util-misc-nlwinner-update"></a>nlwinner · Update

NL_Winner/NL_Extras/NL_Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "NL_Winner:" in line 22.". The rig cancelled the request for volume "NL_Winner" in both runs.

### <a name="util-misc-nlwinner-pretend"></a>nlwinner · Pretend

NL_Winner/NL_Extras/NL_Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "NL_Winner:" in line 22.". The rig cancelled the request for volume "NL_Winner" in both runs.

### <a name="util-arc-nomarch-1-4-i386-aros-update"></a>nomarch-1.4.i386-aros · Update

nomarch/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-arc-nomarch-1-4-i386-aros-pretend"></a>nomarch-1.4.i386-aros · Pretend

nomarch/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-wb-novadock-average"></a>novadock · Average

NovaDock/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-novadock-expert"></a>novadock · Expert

NovaDock/Install, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-novadock-explorative"></a>novadock · Explorative

NovaDock/Install, InstallerLG 91b22c0. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info; Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-wb-novadock-pretend"></a>novadock · Pretend

NovaDock/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="novadock-os3-0-1-novice"></a>novadock.OS3.0.1 · Novice

NovaDock/Install-NovaDock, InstallerLG e467770. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="novadock-os3-0-1-average"></a>novadock.OS3.0.1 · Average

NovaDock/Install-NovaDock, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.".

### <a name="novadock-os3-0-1-expert"></a>novadock.OS3.0.1 · Expert

NovaDock/Install-NovaDock, InstallerLG ce697ad. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester. Commodore's run is 20261219-233056-pkg-commodore, from an earlier round with the same package, settings and rig.

### <a name="novadock-os3-0-1-explorative"></a>novadock.OS3.0.1 · Explorative

NovaDock/Install-NovaDock, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="novadock-os3-0-1-update"></a>novadock.OS3.0.1 · Update

NovaDock/Install-NovaDock, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="novadock-os3-0-1-pretend"></a>novadock.OS3.0.1 · Pretend

NovaDock/Install-NovaDock, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="novadock-os3-0-2-average"></a>novadock.OS3.0.2 · Average

NovaDock/Install-NovaDock, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-2-expert"></a>novadock.OS3.0.2 · Expert

NovaDock/Install-NovaDock, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-2-explorative"></a>novadock.OS3.0.2 · Explorative

NovaDock/Install-NovaDock, InstallerLG 91b22c0. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info; Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-2-pretend"></a>novadock.OS3.0.2 · Pretend

NovaDock/Install-NovaDock, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="novadock-os3-0-3-novice"></a>novadock.OS3.0.3 · Novice

NovaDock/Install-NovaDock, InstallerLG 9bb0b8a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-3-average"></a>novadock.OS3.0.3 · Average

NovaDock/Install-NovaDock, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-3-expert"></a>novadock.OS3.0.3 · Expert

NovaDock/Install-NovaDock, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-3-explorative"></a>novadock.OS3.0.3 · Explorative

NovaDock/Install-NovaDock, InstallerLG 91b22c0. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info; Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed); only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-3-pretend"></a>novadock.OS3.0.3 · Pretend

NovaDock/Install-NovaDock, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="novadock-os3-0-4-average"></a>novadock.OS3.0.4 · Average

NovaDock/Install-NovaDock, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-4-expert"></a>novadock.OS3.0.4 · Expert

NovaDock/Install-NovaDock, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-4-explorative"></a>novadock.OS3.0.4 · Explorative

NovaDock/Install-NovaDock, InstallerLG 91b22c0. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-4-pretend"></a>novadock.OS3.0.4 · Pretend

NovaDock/Install-NovaDock, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="novadock-os3-0-5-average"></a>novadock.OS3.0.5 · Average

NovaDock/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-5-expert"></a>novadock.OS3.0.5 · Expert

NovaDock/Install, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-5-explorative"></a>novadock.OS3.0.5 · Explorative

NovaDock/Install, InstallerLG 91b22c0. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-5-pretend"></a>novadock.OS3.0.5 · Pretend

NovaDock/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="novadock-os3-0-6-average"></a>novadock.OS3.0.6 · Average

NovaDock/Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-6-expert"></a>novadock.OS3.0.6 · Expert

NovaDock/Install, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (System:Locale/Help/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A System:Locale/Help/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="novadock-os3-0-6-explorative"></a>novadock.OS3.0.6 · Explorative

NovaDock/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="novadock-os3-0-6-pretend"></a>novadock.OS3.0.6 · Pretend

NovaDock/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "Script aborted in line 0.". The script aborts: the rig pressed the one button of InstallerLG's abort requester.

### <a name="util-dtype-nsbmp_dt-novice"></a>nsbmp_dt · Novice

nsbmp_dt/Install, InstallerLG 0812e2e. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DEVS:DataTypes/BMP" in line 3.".

### <a name="util-dtype-nsbmp_dt-average"></a>nsbmp_dt · Average

nsbmp_dt/Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DEVS:DataTypes/BMP" in line 3.".

### <a name="util-dtype-nsbmp_dt-expert"></a>nsbmp_dt · Expert

nsbmp_dt/Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DEVS:DataTypes/BMP" in line 3.".

### <a name="util-dtype-nsbmp_dt-explorative"></a>nsbmp_dt · Explorative

nsbmp_dt/Install, InstallerLG 91b22c0. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DEVS:DataTypes/BMP" in line 3.".

### <a name="util-dtype-nsbmp_dt-update"></a>nsbmp_dt · Update

nsbmp_dt/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DEVS:DataTypes/BMP" in line 3.".

### <a name="util-dtype-nsbmp_dt-pretend"></a>nsbmp_dt · Pretend

nsbmp_dt/Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Problem with source file/drawer "DEVS:DataTypes/BMP" in line 3.".

### <a name="util-arc-nspark-update"></a>nspark · Update

nspark-1.7.7/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-arc-nspark-pretend"></a>nspark · Pretend

nspark-1.7.7/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-arc-nspark-i386-aros-update"></a>nspark.i386-aros · Update

NSpark/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-arc-nspark-i386-aros-pretend"></a>nspark.i386-aros · Pretend

NSpark/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="demo-sound-nst0002-adf-average"></a>nst0002.adf · Average

Install, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:nst0002/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:nst0002/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="demo-sound-nst0002-adf-expert"></a>nst0002.adf · Expert

Install, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:nst0002/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:nst0002/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="demo-sound-nst0002-adf-explorative"></a>nst0002.adf · Explorative

Install, InstallerLG 91b22c0. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:Explore New/Sub/nst0002/.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:Explore New/Sub/nst0002/.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="demo-sound-nst0002-adf-update"></a>nst0002.adf · Update

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="game-misc-nsx_189u-pretend"></a>nsx_189u · Pretend

NSX-install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="disk-misc-ntfs3g-i386-aros-update"></a>ntfs3g.i386-aros · Update

ntfs3g/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="disk-misc-ntfs3g-i386-aros-pretend"></a>ntfs3g.i386-aros · Pretend

ntfs3g/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="disk-misc-ntfs3g-m68k-amigaos-novice"></a>ntfs3g.m68k-amigaos · Novice

ntfs3g/Install, InstallerLG 7c4dce4. Both end alike and leave the same results.

### <a name="disk-misc-ntfs3g-m68k-amigaos-update"></a>ntfs3g.m68k-amigaos · Update

ntfs3g/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="disk-misc-ntfs3g-m68k-amigaos-pretend"></a>ntfs3g.m68k-amigaos · Pretend

ntfs3g/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="disk-misc-ntfs3g-x86_64-aros-update"></a>ntfs3g.x86_64-aros · Update

ntfs3g/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="disk-misc-ntfs3g-x86_64-aros-pretend"></a>ntfs3g.x86_64-aros · Pretend

ntfs3g/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-ntrash21-explorative"></a>ntrash21 · Explorative

newtrashcan/install/install_2.1+/english, InstallerLG 145bf72. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-cdity-ntrash21-update"></a>ntrash21 · Update

newtrashcan/install/install_2.1+/english, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-cdity-ntrash21-pretend"></a>ntrash21 · Pretend

newtrashcan/install/install_2.1+/english, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-nucleus-update"></a>nucleus · Update

Install_Nucleus, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-nucleus-pretend"></a>nucleus · Pretend

Install_Nucleus, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="dev-c-nuqneh-novice"></a>nuqneh · Novice

Install, InstallerLG 2e47acd. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "nuqneH" in line 21.".

### <a name="dev-c-nuqneh-average"></a>nuqneh · Average

Install, InstallerLG d20775f. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "nuqneH" in line 21.".

### <a name="dev-c-nuqneh-expert"></a>nuqneh · Expert

Install, InstallerLG 236e30a. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "nuqneH" in line 21.". The rig cancelled the request for volume "SDK" in both runs.

### <a name="dev-c-nuqneh-explorative"></a>nuqneh · Explorative

Install, InstallerLG 91b22c0. The script copies into Work:Local, a drawer the rig does not have. Commodore's Installer 44.10 does not create it and stops with "COPYFILES: Couldn't copy file "nuqneH" in line 21.", installing nothing there; InstallerLG creates the drawer and installs, going on with the rest of the script where it has more (only in B Work:Local (dir ----rwed); only in B Work:Local.info (2811 bytes ----rwed); only in B Work:Local/C (dir ----rwed); only in B Work:Local/C/nuqneH (46064 bytes ----rwed); only in B Work:Local/common (dir ----rwed); only in B Work:Local/common/include (dir ----rwed); only in B Work:Local/common/include/nuqneH.h (8348 bytes ----rwed); only in B Work:Local/Documentation (dir ----rwed); only in B Work:Local/Documentation.info (2811 bytes ----rwed); only in B Work:Local/Documentation/nuqneH.pdf (114021 bytes ----rwed); and 7 more). Counted as PASS: InstallerLG does the right thing here (the user's decision, 2026-12-07).

### <a name="dev-c-nuqneh-update"></a>nuqneh · Update

Install, InstallerLG 4f89436. Both end alike with nothing installed. Commodore's log ends with "COPYFILES: Couldn't copy file "nuqneH" in line 21.". The rig cancelled the request for volume "SDK" in both runs.

### <a name="dev-c-nuqneh-pretend"></a>nuqneh · Pretend

Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-nvcontrol-average"></a>nvcontrol · Average

Programy/NVControl/InstallEng, InstallerLG d20775f. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-misc-nvcontrol-expert"></a>nvcontrol · Expert

Programy/NVControl/InstallEng, InstallerLG 236e30a. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-misc-nvcontrol-explorative"></a>nvcontrol · Explorative

Programy/NVControl/InstallEng, InstallerLG 91b22c0. The only differences are icons for a (copyfiles) destination: Commodore's Installer names the icon as the destination is written, a file named .info (Work:.info); InstallerLG gives the drawer itself its icon instead, or none for a volume or an assign (only in A Work:.info (2811 bytes ----rwed)). Counted as PASS: a .info is never a valid icon (the user's decision, 2026-12-14).

### <a name="util-misc-nvcontrol-update"></a>nvcontrol · Update

Programy/NVControl/InstallEng, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="util-misc-nvcontrol-pretend"></a>nvcontrol · Pretend

Programy/NVControl/InstallEng, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-nzbget-amigaos-update"></a>nzbGet-amigaos · Update

amigaos3/nzbGet/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-nzbget-amigaos-pretend"></a>nzbGet-amigaos · Pretend

amigaos3/nzbGet/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-nzbget-morphos-update"></a>nzbGet-morphos · Update

morphos/nzbGet/Install, InstallerLG 4f89436. Both end alike with nothing installed.

### <a name="comm-news-nzbget-morphos-pretend"></a>nzbGet-morphos · Pretend

morphos/nzbGet/Install, InstallerLG 4f89436. Both end alike with nothing installed.
