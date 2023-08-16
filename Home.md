<!-- LTeX: language=nl -->

# Configurable System On Chip

In dit repository zijn de cursushandleiding, de opdrachten en de PowerPoint presentaties opgenomen die bij de cursus CSC10 (Configurable System On Chip) van de minor Embedded Systems van de Hogeschool Rotterdam gebruikt worden.

De lessen van deze cursus worden online gegeven in [MS Teams](https://teams.microsoft.com/l/team/19%3a10bRJrP4lwKfrXil2MYPO74FDQUfNDgNksHtmutID581%40thread.tacv2/conversations?groupId=39e58b7d-8b17-449c-a635-fdf04d964c06&tenantId=ca6fbace-7cba-4d53-8681-a06284f7ff46).

Je voortgang wordt bijgehouden in [BrightSpace](https://brightspace.hr.nl/d2l/home/7517). Daar vind je ook de eindopdracht en het bijbehorende beoordelingsmodel.

**Let op! Deze wiki is nog niet volledig voor studiejaar 2022-2023.**

De informatie in dit repository is zoals alle mensenwerk niet foutloos, verbeteringen en suggesties zijn altijd welkom! Maak als je ons feedback wilt geven een [issue](https://bitbucket.org/HR_ELEKTRO/csc10/issues) aan.

## Cursushandleiding

- [Cursushandleiding_CSC10.pdf](Cursushandleiding/Cursushandleiding_CSC10.pdf) om dubbelzijdig af te drukken.
- [Cursushandleiding_CSC10_ebook.pdf](Cursushandleiding/Cursushandleiding_CSC10_ebook.pdf) om online te bekijken.

## Voor je begint: pas je browserinstellingen aan!

In de pdf-bestanden die je op deze wiki vindt, wordt veel gebruik gemaakt van links naar specifieke locaties in andere pdf-bestanden. Om dit te laten werken is het nodig om je browserinstellingen aan te passen.

- Microsoft Edge: Installeer deze extensie: [https://microsoftedge.microsoft.com/addons/detail/pdf-reader/nhppiemcomgngbgdeffdgkhnkjlgpcdi](https://microsoftedge.microsoft.com/addons/detail/pdf-reader/nhppiemcomgngbgdeffdgkhnkjlgpcdi).

- Google Chrome: Installeer deze extensie: [https://chrome.google.com/webstore/detail/pdf-reader/ieepebpjnkhaiioojkepfniodjmjjihl](https://chrome.google.com/webstore/detail/pdf-reader/ieepebpjnkhaiioojkepfniodjmjjihl).

- Firefox: Type `about:config` in de adresbalk, zoek naar `browser.download.open_pdf_attachments_inline` en  zet deze optie op `true`.

## Weekplanning

| Week    | PowerPoint                                               | Pdf                                                    | Opdrachten                                                                                                                                | Opmerkingen en verwijzingen                               |
| ------- | -------------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 1       | [Week1.pptx](Presentaties/Presentatie_CSC10_week_1.pptx) | [Week1.pdf](Presentaties/Presentatie_CSC10_week_1.pdf) | [Opdrachten Week 1.pdf](Opdrachten/Opdrachten_Week_1.pdf)                                                                                 |                                                           |
| 2       | [Week2.pptx](Presentaties/Presentatie_CSC10_week_2.pptx) | [Week2.pdf](Presentaties/Presentatie_CSC10_week_2.pdf) | [Opdrachten Week 2.pdf](Opdrachten/Opdrachten_Week_2.pdf)                                                                                 |                                                           |
| 3       | [Week3.pptx](Presentaties/Presentatie_CSC10_week_3.pptx) | [Week3.pdf](Presentaties/Presentatie_CSC10_week_3.pdf) | [Opdrachten Week 3.pdf](Opdrachten/Opdrachten_Week_3.pdf)                                                                                 |                                                           |
| 4       | [Week4.pptx](Presentaties/Presentatie_CSC10_week_4.pptx) | [Week4.pdf](Presentaties/Presentatie_CSC10_week_4.pdf) | [Opdrachten Week 4.pdf](Opdrachten/Opdrachten_Week_4.pdf)                                                                                 |                                                           |
| 5       | [Week5.pptx](Presentaties/Presentatie_CSC10_week_5.pptx) | [Week5.pdf](Presentaties/Presentatie_CSC10_week_5.pdf) | [Opdrachten Week 5 in Brightspace](https://brightspace.hr.nl/d2l/le/lessons/7517/units/19789)                                                                                 |                                                           |
 6 t/m 8 |                                                          |                                                        | Eindopdracht (ook te vinden in [BrightSpace](https://brightspace.hr.nl/d2l/home/7517)): [Eindopdracht 2022.pdf](Opdrachten/Eindopdracht_2022.pdf) met [Nakijkmodel 2022.pdf](Opdrachten/Nakijkmodel_2022.pdf) | In week 6 t/m 8 wordt geen nieuwe theorie meer behandeld. |

## Benodigde software

We maken bij CSC10 gebruik van verschillende softwaretools. Je hebt twee mogelijkheden:
- Je installeert de software op je eigen computer. Dit is de meest flexibele optie, maar vergt wel wat meer werk.
- Je maakt gebruik van een virtuele machine. Dit is de makkelijkste optie.

### Virtuele machine

- Installeer de [VMware Workstation Player](https://www.vmware.com/nl/products/workstation-player/workstation-player-evaluation.html).
- Gebruik de virtuele machine: [CSC10_vmware_VM.7z](https://hrnl.sharepoint.com/:u:/r/sites/EAS-ELE_CSC10_2022-2023/Lesmateriaal/CSC10_vmware_VM.7z?csf=1&web=1&e=JksmG5) In deze image is alle benodigde software al geïnstalleerd. Er is een account `student` met het wachtwoord `temppwd` en een account `root` met als password `rootstudent`.
Ingepakt is het 10.6 GB, uitgepakt ongeveer 26 GB (met dank aan Quartus e.d.). Als je de image opent zul je wel eerst je eigen instellingen moeten maken (meer/minder ram, meer/minder CPUs enzovoorts). De partitie en bestandssysteem zijn geminimaliseerd. Als je meer dan 600 MB ruimte wilt hebben kun je de stappen uit opdr 3.10 uitvoeren, maar dan voor `/dev/sda` en `/dev/sda2` in plaats van `/dev/mmcblck0` en `/dev/mmcblck0p2`. Mocht je Windows Subsystem voor Linux aan hebben staan, dan zul je WSL2 tijdelijk uit moeten schakelen als je een ander virtualisatie platform wilt gebruiken (zoals VMWare, Virtualbox etc.). Dit kun je doen met een admin shell en dan:

```powershell
# opties zijn off | auto
> bcdedit /set hyperviserlaunchtype off
```



### Zelf installeren

De onderstaande installatiebestanden kun je vinden in het CSC10 Team in het mapje "Lesmateriaal", ook bereikbaar via [Sharepoint](https://hrnl.sharepoint.com/sites/EAS-ELE_CSC10_2022-2023/Lesmateriaal/Forms/AllItems.aspx).

- [Quartus Prime Lite Edition versie 18.1](https://fpgasoftware.intel.com/18.1/?edition=lite&platform=windows). Let op! Dit is niet de laatste versie, maar we gebruiken deze versie omdat deze versie Nios II EDS ondersteund zonder dat Windows Subsystem for Linux nodig is en zonder dat Eclipse handmatig apart geïnstalleerd moet worden.
- ModelSim-Intel FPGA Edition, wordt automatisch geïnstalleerd als je Quartus Prime Lite Edition installeert.
- [Cyclone V device support.](https://fpgasoftware.intel.com/18.1/?edition=lite&platform=windows)
- [Intel FPGA Academic Program](https://ftp.intel.com/Public/Pub/fpgaup/pub/Intel_Material/18.1/intel_fpga_upds_setup.exe). Dit programma moet in het directory worden geïnstalleerd waar Quartus is geïnstalleerd. Bij het installeren moet bij “Computer Systems” alleen de DE1-SoC aangevinkt worden.


## Benodigde hardware

We maken bij CSC10 gebruik van de [DE1-SoC van Terasic](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836). Deze krijg je te leen gedurende de hele minor.

[DE1-SoC Board resources](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=167&No=836&PartNo=4)
- [DE1-SoC User Manual revisie C](Docs/DE1-SoC_User_manual_revd.pdf) borden 1 t/m 15.
- [DE1-SoC User Manual revisie G](Docs/DE1-SoC_User_manual_revf.pdf) borden 16 t/m 50.

## Literatuur

- Aanbevolen wordt (zoals bij [HWP01](https://bitbucket.org/HR_ELEKTRO/hwp01/wiki/Home)): Volnei A. Pedroni. *[Circuit Design and Simulation with VHDL](https://mitpress.mit.edu/9780262042642/circuit-design-with-vhdl/)*. 3de ed. The MIT Pres, 2020. ISBN: 978-0-262-04264-2. (Tweede editie is ook bruikbaar.)
- Bryan Mealy en Fabrizio Tappero. [*Free Range VHDL*](Boeken/free_range_vhdl.pdf). Release 1.21. freerangefactory.org, 2018. Een **gratis** beschikbaar boek over VHDL.
- Jean J. Labrosse. *[μC/OS II The Real-Time Kernel - User's Manual](Boeken/100-uC-OS-II-003.pdf)*. Micriμm Press, 2015. Een gratis beschikbaar boek over het RTOS μC/OS-II.

## Extra informatie

- [Intel® FPGA technology tutorials](https://software.intel.com/content/www/us/en/develop/topics/fpga-academic/learn/tutorials.html).
- ...