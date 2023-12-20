Denne vejledning er til installation af kvitteringsprinter på SnedsoftPOS.
Guidet er lavet med Windows 7, men burde virke med alle version af Windows.


## Installation af printeren i Windows

1. Åben "Enheder og printere":
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/1.%20Enheder%20og%20printere.png)

2. Vælg "Tilføj en printer":
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/2.%20Tilf%C3%B8j%20printer.png)

3. Vælg "Tilføj en lokal printer":
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/3.%20Tilf%C3%B8j%20lokal%20printer.png)

4. Vælg porten printeren er forbundet til i feltet "Brug en eksisterende port"(Dette vil ofte være USB001 eller en COM-port), tryk herefter på "Næste":
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/4.%20V%C3%A6lg%20port.png)

5. Vælge derefter printerdriveren, her skal der vælges "Generic" i Producent og "Generic/Text Only" i Printere. Tryk derefter på "Næste":
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/5.%20V%C3%A6lg%20driver.png)

6. Indtast herefter printernavn, her skal altid vælges "PosPrinter" som navn på printeren. Tryk derefter på "Næste":
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/6.%20V%C3%A6lg%20navn.png)

7. I printerdeling skal printeren deles under navnet "PosPrinter". Tryk herefter på "Næste":
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/7.%20Deling.png)

8. Klik herefter på "Udskriv en testside" for at se opsætningen af printer virker. Tryk herefter på "Udfør":
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/8.%20Testside%20og%20afslut.png)

9. Start herefter CMD ved at trykke på start-knappen og skrive "cmd" i søgelinjen:
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/9.%20Start%20CMD.png)

10. I den fremkommende terminal skrives følgende, efterfulgt af tryk på Enter-knappen:
```
net use lpt5: \\localhost\PosPrinter persistent:yes
```

![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/10.%20Net%20use%20command%20ADD.png)

11. Herefter kan oprettelsen af forbindelsen mellem printeren og porten LPT5, ses ved at skrive følgende komando i terminalen:
```
net use
```
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/11.%20Net%20use.png)


12. Herefter skal printeren blot sættes op i POS-systemet med følgende opsætning:
> Printer 1: epson
> Mode: file
> Port: lpt5
Husk at gemme opsætning
![](https://github.com/kjo-snedsoft/SnedsoftPOS-Pub/blob/82d7acc8f26981fcb8cf57b2b4afc2463323b6d8/Images/Manual-PrintSetup/12.%20Add%20printer%20POS.png)