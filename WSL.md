[TOC]

# Software benodigd voor CSC10

CSC10 maakt gebruik van de HPW01 software, en nog een aantal kleine programmatjes. Er is een WSL-image opgezet om alle software via WSL te draaien. De Quartusomgeving lijkt sneller te werken onder Linux dan Windows.

De stappen gaan ervan uit dat jouw Windows systeem [up-to-date is met de laatste windows-update versies](https://support.microsoft.com/en-us/windows/get-the-latest-windows-update-7d20e88c-0568-483a-37bc-c3885390d212) en [virtualisatie aan heeft staan](https://thegeekpage.com/how-to-check-if-virtualization-is-enabled-in-windows-10/).

# WSL installeren
Mocht je al eens WSL hebben gebruikt, of recentlijk docker, dan kun je meteen de CSC distributie installeren. Als je WSL voor het eerst gebruikt voer de volgende twee stappen dan uit:

## Open een CMD venster met administratierechten:

![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/cmd_admin.png)

## Voer het volgende commando uit:
`wsl --install --no-distribution`

![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/wsl_install_cmd.png)

Als er om administratie rechten wordt gevraagd kun je deze accepteren.
`Start de computer nu opnieuw op.`

## CSC distributie installeren
De docent heeft een image gemaakt op basis van Arch Linux waar de benodigde software op is geïnstalleerd. Download de bestanden uit [deze folder](https://hrnl-my.sharepoint.com/:f:/g/personal/versd_hr_nl/ElmzAaxu9TZOlyN6tIEok9MBMcmd557n3UN4lOJhUXhkTA?e=zRY36a) en zet deze in bijvoorbeeld `c:\csc10_wsl\` of `%HOMEPATH%`. De hele WSL machine zal zich in deze map bevinden. Pak ook het CSC10.zip bestandje uit in die map. Voer het `csc_registreren` script uit door erop te dubbelklikken, of voer de volgende commando's handmatig uit:

``` PS
wsl.exe --import CSC10 . csc10_image.tar.gz
wsl.exe --manage CSC10 --set-default-user csc
```

om de csc10 image te installeren. Eventueel kun je het ook als standaard instellen:

``` PS
wsl.exe --set-default CSC10
```
<!-- 
![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/csc_map.png) -->

Je kunt controleren of het is gelukt door via het start menu "WSL" uit te voeren. Het wachtwoord van de gebruiker is "csc". 

![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/wsl_csc.png)

In de gebruikersmap staat een bestandje LEESMIJ met de commando's die je nodig hebt voor CSC10. Dit kun je openen met

```$ less LEESMIJ```

In de Windows CSC map kun je het csc10_image.tar.gz bestand verwijderen om meteen wat schijfruimte vrij te geven.

# USB
## USB drivers
Mocht je de DE1-SoC nog niet gebruikt hebben op de betreffende PC, dan zul je even de drivers moeten installeren. Pak usb-blast-ii.zip uit naar een folder. Rechterklik op usbblasterii.inf en kies voor "installeren"

![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/install_driver.png)

## USB koppeling met WSL

Download en installeer de laatste versie van [WSL USB GUI](https://gitlab.com/alelec/wsl-usb-gui/-/releases) (.msi bestand).

Aangezien WSL2 eigenlijk een virtuele machine is, moeten USB apparaten expliciet gekoppeld worden. 
De Altera USB Blaster 2 heeft twee identifiers. In eerste instantie 09fb:6810 en na software-configuratie 09fb:6010. 

1. Zet de DE1-SoC aan om het device te kunnen zien in de GUI. 
2. Selecter het Altera USB-Blaster II (unconfigured) device en druk op auto-attach. Kies voor "Device". Dit zorgt ervoor dat zolang de GUI draait, het usb apparaat altijd wordt doorgekoppeld aan de default WSL-distributie.
3. Voer onder linux het volgende commando uit (zonder de $):

```
$ quartus_pgm -l
```

4. De USB identifier zal nu veranderen en als het klopt zie je in WSL USB GUI nu een ander Altera USB device veschijnen. Als dit niet gebeurt kan het helpen het Altera bordje even uit en aan te zetten. Selecteer nu de nieuwe Blaster in de WSL USB GUI en voeg ook deze toe met auto-attach. Zie onderstaand figuur.

![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/wsl_usb.png)

5. Voer nogmaals het commando van stap 3 uit. Je zou onderstaand resultaat moeten zien. Nu beide apparaten in de "Auto Attach Profiles" staan hoef je voortaan alleen de WSL USB GUI te starten en de rest gebeurd automatisch.

![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/wsl_usb_quartus.png)

Onderstaande video toont wat er nu zou moeten gebeuren wanneer je het bordje uit en aan zet:

![](https://bytebucket.org/HR_ELEKTRO/csc10/wiki/Figs/wsl_usb_video.gif)

Mocht je Altera met ID 6010 niet tegenkomen onder linux dan kun je het beste even VersD taggen om te kijken wat er mis gaat.

# High DPI Scaling

Op schermen met een hoge resolutie kunnen de applicaties klein uitvallen, dit is een gevolg van hoe WSL grafische applicaties laat zien via het remote desktop protocol. Er zijn dan twee alternatieve opties:
1. Verander de font-size in quartus van 10 naar bijvoorbeeld 14, dan is in ieder geval alle tekst goed leesbaar.
2. Zet scaling voor het hele systeem aan. Nadeel is dat de tekst in applicaties dan vaak wazig wordt, maar alles wordt groter.
   Om de scaling aan te zetten kun je onder je windows user directory (`%HOMEPATH%`) een bestandje aanmaken met de naam `.wslgconfig`
   In dit bestand zet je het volgende:
   ```wslgconfig
   [system-distro-env]
   WESTON_RDP_FRACTIONAL_HI_DPI_SCALING=true   
   ``` 
   Vervolgens sluit je wsl af door in de linux shell `wsl.exe --shutdown` te typen en vervolgens WSL weer op te starten.
   Mocht je het weer uit willen zetten dan kun je het bestandje verwijderen of de waarde op false zetten.