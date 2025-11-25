<!-- LTeX: language=nl -->

# Configurable System On Chip

In dit repository zijn de cursushandleiding, de opdrachten en de PowerPoint presentaties opgenomen die bij de cursus CSC10 (Configurable System On Chip) van de minor Embedded Systems van de Hogeschool Rotterdam gebruikt worden.

<!-- TODO aanpassen voor nieuw cursusjaar-->
De lessen van deze cursus worden online gegeven in [MS Teams](https://teams.microsoft.com/l/team/19%3ATBEEWlM59mL_0-4FWjjafyNRR5iv5noo9Qxn7PLBb9s1%40thread.tacv2/conversations?groupId=ffa516b2-9c6b-4b03-994a-3e73f0fdda7d&tenantId=ca6fbace-7cba-4d53-8681-a06284f7ff46).

<!-- TODO aanpassen voor nieuw cursusjaar-->
Je voortgang wordt bijgehouden in [BrightSpace](https://brightspace.hr.nl/d2l/home/196152). Daar vind je ook de eindopdracht en het bijbehorende beoordelingsmodel.

De informatie in dit repository is zoals alle mensenwerk niet foutloos, verbeteringen en suggesties zijn altijd welkom! Maak als je ons feedback wilt geven een [issue](https://bitbucket.org/HR_ELEKTRO/csc10/issues) aan.

## Cursushandleiding

- [Cursushandleiding_CSC10.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Cursushandleiding/Cursushandleiding_CSC10.pdf) om dubbelzijdig af te drukken.
- [Cursushandleiding_CSC10_ebook.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Cursushandleiding/Cursushandleiding_CSC10_ebook.pdf) om online te bekijken.

## Voor je begint: pas je browserinstellingen aan!

In de pdf-bestanden die je op deze wiki vindt, wordt veel gebruik gemaakt van links naar specifieke locaties in andere pdf-bestanden. Om dit te laten werken is het nodig om je browserinstellingen aan te passen.

- Microsoft Edge: Installeer deze extensie: [https://microsoftedge.microsoft.com/addons/detail/pdf-reader/nhppiemcomgngbgdeffdgkhnkjlgpcdi](https://microsoftedge.microsoft.com/addons/detail/pdf-reader/nhppiemcomgngbgdeffdgkhnkjlgpcdi).

- Google Chrome: Installeer deze extensie: [https://chrome.google.com/webstore/detail/pdf-reader/ieepebpjnkhaiioojkepfniodjmjjihl](https://chrome.google.com/webstore/detail/pdf-reader/ieepebpjnkhaiioojkepfniodjmjjihl).

- Firefox: Type `about:config` in de adresbalk, zoek naar `browser.download.open_pdf_attachments_inline` en zet deze optie op `true`.

## Weekplanning

| Week    | PowerPoint                                               | Pdf                                                    | Opdrachten                                                                                                                                                                                                                             | Opmerkingen en verwijzingen                               |
| ------- | -------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 1       | [Week1.pptx](Presentaties/Presentatie_CSC10_week_1.pptx) | [Week1.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Presentaties/Presentatie_CSC10_week_1.pdf) | [Opdrachten Week 1.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Opdrachten/Opdrachten_Week_1.pdf)                                                                                                                                                                              |                                                           |
| 2       | [Week2.pptx](Presentaties/Presentatie_CSC10_week_2.pptx) | [Week2.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Presentaties/Presentatie_CSC10_week_2.pdf) | [Opdrachten Week 2.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Opdrachten/Opdrachten_Week_2.pdf)                                                                                                                                                                              |                                                           |
| 3       | [Week3.pptx](Presentaties/Presentatie_CSC10_week_3.pptx) | [Week3.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Presentaties/Presentatie_CSC10_week_3.pdf) | [Opdrachten Week 3.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Opdrachten/Opdrachten_Week_3.pdf)                                                                                                                                                                              |                                                           |
| 4       | [Week4.pptx](Presentaties/Presentatie_CSC10_week_4.pptx) | [Week4.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Presentaties/Presentatie_CSC10_week_4.pdf) | [Opdrachten Week 4.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Opdrachten/Opdrachten_Week_4.pdf)                                                                                                                                                                              |                                                           |
| 5       | [Week5.pptx](Presentaties/Presentatie_CSC10_week_5.pptx) | [Week5.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Presentaties/Presentatie_CSC10_week_5.pdf) | <!-- TODO aanpassen voor nieuw cursusjaar-->[Opdrachten Week 5 in Brightspace](https://brightspace.hr.nl/d2l/le/lessons/196152/units/955988)                                                                                            |                                                           |
| 6 t/m 8 |                                                          |                                                        | Eindopdracht (ook te vinden in <!-- TODO aanpassen voor nieuw cursusjaar-->[BrightSpace](https://brightspace.hr.nl/d2l/home/196152)): [Eindopdracht.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Opdrachten/Eindopdracht.pdf) met [Nakijkmodel.pdf](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Opdrachten/Nakijkmodel.pdf) | In week 6 t/m 8 wordt geen nieuwe theorie meer behandeld. |

## Benodigde software

We maken bij CSC10 gebruik van verschillende softwaretools. Je hebt twee mogelijkheden:

- Je installeert de software op je eigen computer. Dit is de meest flexibele optie, maar vergt wel wat meer werk. Als het klopt, heb je Quartus en Modelsim 18.1 al geïnstalleerd voor HWP01. 
- Je maakt gebruik van een WSL (Windows Subsystem for Linux). Dit bevat Quartus, Modelsim en alle overige applicaties benodigd voor CSC10. Het gebruiken van USB-apparaten vergt een extra stapje om deze door te koppelen aan WSL.

### Zelf installeren

<!-- TODO aanpassen voor nieuw cursusjaar-->
De onderstaande installatiebestanden kun je vinden in het CSC10 Team in het mapje "Lesmateriaal", ook bereikbaar via [Sharepoint](https://hrnl.sharepoint.com/sites/EAS-EAS-ELE_CSC10_2025-2026/Lesmateriaal/Forms/AllItems.aspx).

- [Quartus Prime Lite Edition versie 18.1](https://fpgasoftware.intel.com/18.1/?edition=lite&platform=windows). Let op! Dit is niet de laatste versie, maar we gebruiken deze versie omdat deze versie Nios II EDS ondersteund zonder dat Windows Subsystem for Linux nodig is en zonder dat Eclipse handmatig apart geïnstalleerd moet worden.
- ModelSim-Intel FPGA Edition, wordt automatisch geïnstalleerd als je Quartus Prime Lite Edition installeert.
- [Cyclone V device support.](https://fpgasoftware.intel.com/18.1/?edition=lite&platform=windows)
- [Intel FPGA Academic Program](https://bitbucket.org/HR_ELEKTRO/csc10/downloads/intel_fpga_upds_setup.exe). Dit programma moet in het directory worden geïnstalleerd waar Quartus is geïnstalleerd. Bij het installeren moet bij “Computer Systems” alleen de DE1-SoC aangevinkt worden.

### WSL

Zie, als je in plaats van met de zelfgeïnstalleerd software liever met WSL werkt, de [installatiehandleiding voor WSL](WSL.md).

## Linux Image Week 3

In de opdrachten van week 3 wordt gebruik gemaakt van een Linux omgeving. Deze omgeving wordt opgestart vanaf een Micro-SD kaartje van tenminste 4 GB. De image hiervoor kun je [hier](https://hrnl-my.sharepoint.com/:f:/g/personal/versd_hr_nl/ErkjfqG5_XhAuy2Mq60DIEQB25Y-PV8Vx7jyZEuq560JVg?e=1kZBgp) downloaden. Je kunt het onder Windows flashen met https://win32diskimager.org/ , en onder Linux of MacOS met 

``` dd if=CSC10_arch.img of=/dev/jouwsdkaart bs=1M status=progress oflag=direct conv=sync```

## Benodigde hardware

We maken bij CSC10 gebruik van de [DE1-SoC van Terasic](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836). Deze krijg je te leen gedurende de hele minor.

[DE1-SoC Board resources](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=167&No=836&PartNo=4)

- [DE1-SoC User Manual revisie C](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Docs/DE1-SoC_User_manual_revc.pdf) borden 1 t/m 15.
- [DE1-SoC Schematics revisie C](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Docs/DE1-SoC_schematics_revc.pdf) borden 1 t/m 15.
- [DE1-SoC User Manual revisie G](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Docs/DE1-SoC_User_manual_revf.pdf) borden 16 t/m 50.
- [DE1-SoC Schematics revisie G](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Docs/DE1-SoC_Schematics_revf.pdf) borden 16 t/m 50.
- [DE1-SoC User Manual revisie H](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Docs/DE1-SoC_User_manual_revh.pdf) borden 51 t/m 75.
- [DE1-SoC Schematics revisie H](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Docs/DE1-SoC_Schematics_revh.pdf) borden 51 t/m 75.

## Literatuur

- Aanbevolen wordt (zoals bij [HWP01](https://bitbucket.org/HR_ELEKTRO/hwp01/wiki/Home)): Volnei A. Pedroni. *[Circuit Design and Simulation with VHDL](https://mitpress.mit.edu/9780262042642/circuit-design-with-vhdl/)*. 3de ed. The MIT Pres, 2020. ISBN: 978-0-262-04264-2. (Tweede editie is ook bruikbaar.)
- Bryan Mealy en Fabrizio Tappero. [*Free Range VHDL*](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Boeken/free_range_vhdl.pdf). Release 1.21. freerangefactory.org, 2018. Een **gratis** beschikbaar boek over VHDL.
- Jean J. Labrosse. *[μC/OS II The Real-Time Kernel - User's Manual](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Boeken/100-uC-OS-II-003.pdf)*. Micriμm Press, 2015. Een **gratis** beschikbaar boek over het RTOS μC/OS-II.

## Extra informatie

- [Intel® FPGA technology tutorials](https://software.intel.com/content/www/us/en/develop/topics/fpga-academic/learn/tutorials.html).
- [Overzicht van de IP cores uit het Intel University Program die bruikbaar zijn voor de DE1-SoC](academic-materials-ip-cores.md).
- [Kernel module in Linux schrijven voor de DE1-SoC](hello-kernel-module.md).
- [Led driver als character device in Linux voor de DE1-SoC](led-module.md).
- ...