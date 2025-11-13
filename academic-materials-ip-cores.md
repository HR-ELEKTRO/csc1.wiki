# IP cores in het Intel® FPGA Academic Program

In het Intel® FPGA Academic Program zijn verschillende IP cores beschikbaar die je kunt gebruiken in je ontwerpen. Deze IP cores zijn speciaal ontwikkeld voor educatieve doeleinden en kunnen worden geïntegreerd in je ontwerpen via de Platform Designer tool.
In het verleden was een overzicht van deze IP cores te vinden op een specifieke webpagina van Intel, maar deze pagina is helaas verdwenen.

Vandaar dat we hier een kort overzicht geven van de beschikbare IP cores binnen het Intel® FPGA Academic Program.

In Platform Designer kun je alle beschikbare IP cores vinden in de IP Catalog (links bovenin).

![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/platform_designer_ip_catalog.png)

In de onderstaande figuur zijn alle IP cores uit het Intel® FPGA University Program zichtbaar:

![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/platform_designer_ip_university_program.png)

De source code (Verilog) en de **documentatie** van deze componenten kun je vinden in C:\intelFPGA_lite\18.1\ip\altera\university_program\..

Enkele IP cores die mogelijk bruikbaar zijn op een DE1-SoC bord zijn:

- **Audio** ([Documentatie](https://ftp.intel.com/public/pub/fpgaup/pub/Intel_Material/18.1/University_Program_IP_Cores/Audio_Video/Audio.pdf)): De Audio core communiceert met de audio CODEC (enCOder/DECoder) op het DE1-SoC bord en biedt een interface voor de audio-ingang en -uitgang. Deze OP core ga je in [week 4](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Opdrachten/Opdrachten_Week_4.pdf) gebruiken.
- **Audio and Video Config** ([documentatie](https://ftp.intel.com/public/pub/fpgaup/pub/Intel_Material/18.1/University_Program_IP_Cores/Audio_Video/Audio_and_Video_Config.pdf)): Deze core biedt een interface voor het configureren van de audio en video peripherals via I2C. Ook deze IP core ga je in [week 4](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Opdrachten/Opdrachten_Week_4.pdf) gebruiken.
- **Video** ([documentatie](https://ftp.intel.com/public/pub/fpgaup/pub/Intel_Material/18.1/University_Program_IP_Cores/Audio_Video/Video.pdf)): Er zijn een aantal video IP cores beschikbaar. Deze kunnen worden gebruikt voor het genereren van VGA video-uitvoer op het DE1-SoC bord.
- **Clock** ([documentatie](https://ftp.intel.com/public/pub/fpgaup/pub/Intel_Material/18.1/University_Program_IP_Cores/Clocks/Altera_UP_Clocks.pdf)): Deze core genereert de kloksignalen die nodig zijn voor de werking van bepaalde peripherals op het DE1-SoC bord. Ook deze IP core ga je in [week 4](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Opdrachten/Opdrachten_Week_4.pdf) gebruiken om het kloksignaal voor de audio CODEC te genereren.
- **RS232 UART** ([documentatie](https://ftp.intel.com/public/pub/fpgaup/pub/Intel_Material/18.1/University_Program_IP_Cores/Communication/RS232.pdf)): Deze core biedt een UART (Universal Asynchronous Receiver Transmitter) interface voor seriële communicatie via de RS232 poort op het DE1-SoC bord.
- **ADC** ([documentatie](https://ftp.intel.com/Public/Pub/fpgaup/pub/Intel_Material/18.1/University_Program_IP_Cores/Input_Output/ADC_Controller_for_DE_Series_Boards.pdf)): Deze core biedt een interface voor de analoog-naar-digitaal converter (ADC) op het DE1-SoC bord.
- **PS2** ([documentatie](https://ftp.intel.com/public/pub/fpgaup/pub/Intel_Material/18.1/University_Program_IP_Cores/Input_Output/PS2_Controller.pdf)): Deze core biedt een interface om een (verouderd) PS/2 toetsenbord en/of muis op het DE1-SoC bord aan te sluiten.

