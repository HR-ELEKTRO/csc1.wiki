# Configurable System On Chip

In dit repository zijn de cursushandleiding, de opdrachten en de PowerPoint presentaties opgenomen die bij de module CSC10 (Configurable System On Chip) van de minor Embedded Systems van de Hogeschool Rotterdam gebruikt worden.

**Let op! Deze wiki is nog niet volledig voor studiejaar 2021-2022.**

De informatie in dit repository is zoals alle mensenwerk niet foutloos, verbeteringen en suggesties zijn altijd welkom! Maak als je ons feedback wilt geven een [issue](https://bitbucket.org/HR_ELEKTRO/csc10/issues) aan.

## Cursushandleiding

- [Cursushandleiding_CSC10.pdf](Cursushandleiding/Cursushandleiding_CSC10.pdf) om dubbelzijdig af te drukken.
- [Cursushandleiding_CSC10_ebook.pdf](Cursushandleiding/Cursushandleiding_CSC10_ebook.pdf) om online te bekijken.

## Weekplanning

| Week    | PowerPoint                                               | Pdf                                                    | Opdrachten                                                                                                                                | Opmerkingen en verwijzingen                               |
| ------- | -------------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 1       | [Week1.pptx](Presentaties/Presentatie_CSC10_week_1.pptx) | [Week1.pdf](Presentaties/Presentatie_CSC10_week_1.pdf) | [Opdrachten Week 1.pdf](Opdrachten/Opdrachten_Week_1.pdf)                                                                                 |                                                           |
| 2       | [Week2.pptx](Presentaties/Presentatie_CSC10_week_2.pptx) | [Week2.pdf](Presentaties/Presentatie_CSC10_week_2.pdf) | [Opdrachten Week 2.pdf](Opdrachten/Opdrachten_Week_2.pdf)                                                                                 |                                                           |
| 3       | [Week3.pptx](Presentaties/Presentatie_CSC10_week_3.pptx) | [Week3.pdf](Presentaties/Presentatie_CSC10_week_3.pdf) | [Opdrachten Week 3.pdf](Opdrachten/Opdrachten_Week_3.pdf)                                                                                 |                                                           |
| 4       | [Week4.pptx](Presentaties/Presentatie_CSC10_week_4.pptx) | [Week4.pdf](Presentaties/Presentatie_CSC10_week_4.pdf) | [Opdrachten Week 4.pdf](Opdrachten/Opdrachten_Week_4.pdf)                                                                                 |                                                           |
| 5       | [Week5.pptx](Presentaties/Presentatie_CSC10_week_5.pptx) | [Week5.pdf](Presentaties/Presentatie_CSC10_week_5.pdf) | [Opdrachten Week 5.pdf](Opdrachten/Opdrachten_Week_5.pdf)                                                                                 |                                                           |
| 6 t/m 8 |                                                          |                                                        | [Eindopdracht_2021.pdf](Opdrachten/Eindopdracht_2021.pdf)met bijbehorende rubric: [Nakijkmodel_2021.pdf](Opdrachten/Nakijkmodel_2021.pdf) | In week 6 t/m 8 wordt geen nieuwe theorie meer behandeld. |

## Benodigde software

We maken bij CSC10 gebruik van:

- [Quartus Prime Lite Edition versie 18.1](https://fpgasoftware.intel.com/18.1/?edition=lite&platform=windows). Let op! Dit is niet de laatste versie, maar we gebruiken deze versie omdat deze versie Nios II EDS ondersteund zonder dat Windows Subsystem for Linux nodig is en zonder dat Eclipse handmatig apart geïnstalleerd moet worden.
- ModelSim-Intel FPGA Edition, wordt automatisch geïnstalleerd als je Quartus Prime Lite Edition installeert.
- [Cyclone V device support.](https://fpgasoftware.intel.com/18.1/?edition=lite&platform=windows)
- [Intel FPGA Academic Program](https://ftp.intel.com/Public/Pub/fpgaup/pub/Intel_Material/18.1/intel_fpga_upds_setup.exe). Dit programma moet in het directory worden geïnstalleerd waar Quartus is geïnstalleerd. Bij het installeren moet bij “Computer Systems” alleen de DE1-SoC aangevinkt worden.

De bovenstaande installatiebestanden kun je vinden in het [CSC10 Team](https://teams.microsoft.com/_#/school/files/Algemeen?threadId=19%3ACnjTgkhcJmldpkXBR1Ot9AgV-WEY1CoRjoH6SKCfUI41%40thread.tacv2&ctx=channel&context=Lesmateriaal&rootfolder=%252Fsites%252FEAS-ELE_CSC10_2021-2022%252FLesmateriaal).

## Benodigde hardware

We maken bij CSC10 gebruik van de [DE1-SoC van Terasic](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836). 

## Literatuur

- Aanbevolen wordt (zoals bij [HWP01](https://bitbucket.org/HR_ELEKTRO/hwp01/wiki/Home)): Volnei A. Pedroni. *[Circuit Design and Simulation with VHDL](https://mitpress.mit.edu/books/circuit-design-and-simulation-vhdl-second-edition)*. 3de ed. The MIT Pres, 2020. ISBN: 978-0-262-04264-2. (Tweede editie is ook bruikbaar.)
- Bryan Mealy en Fabrizio Tappero. [*Free Range VHDL*](http://freerangefactory.org/pdf/df344hdh4h8kjfh3500ft2/free_range_vhdl.pdf). Release 1.21. freerangefactory.org, 2018. Een **gratis** beschikbaar boek over VHDL.
- Jean J. Labrosse. *[MicroC/OS II The Real-Time Kernel](https://www.micrium.com/download/%C2%B5cos-ii-the-real-time-kernel-2nd-edition/)*. 2de ed. CMP Books, 2002.
  ISBN: 978-1-57820-103-7. Een gratis beschikbaar boek over het RTOS MicroC/OS-II.

## Extra informatie

- [Intel® FPGA technology tutorials](https://software.intel.com/content/www/us/en/develop/topics/fpga-academic/learn/tutorials.html).
- [DE1-SoC Board resources](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=167&No=836&PartNo=4).
- Voor wie meer wil weten over quantum computing: [https://www.quantum-quest.nl/quantumquest-2020.pdf](https://www.quantum-quest.nl/quantumquest-2020.pdf).
- ...