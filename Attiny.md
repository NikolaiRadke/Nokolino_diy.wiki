# Der ATTiny

NOKOlinos Hirn, ein **ATtiny85** oder der (unwesentlich) preisgünstigere **ATtiny45**, muss natürlich vorher mit der Software beschrieben werden.  

Wer sich nicht auskennt und keinen entsprechenden Programmer zur Hand hat, dem sei hier geholfen: Der ATtiny lässt sich über seine **ICSP**-Schnittstelle (In-Circuit Serial Programming) mit Hilfe eines **Arduinos**, **Arduino-IDE** und eines **10nF-Elkos** leicht programmieren.

### Arduino-IDE vorbereiten  
  
Zunächst muss die ATtiny-Unterstützung installiert werden.  
  
1. Unter ``` Datei > Voreinstellungen ``` im Feld ``` Zusätzliche Bordverwalter-URLs ``` folgende URL eingetragen werden:
  
``` https://raw.githubusercontent.com/damellis/attiny/ide-1.6.x-boards-manager/package_damellis_attiny_index.json ```  
  
2. Mit *OK* bestätigen.  
3. IDE neu starten.  
4. Im Menü ``` Werkzeuge > Board > Boardverwalter... ``` den Boardverwalter starten.  
5. ``` attiny by David A. Mellis ``` auswählen und auf ``` Installieren ``` klicken.  

Nun ist die ATtiny-Unterstützung installiert. Jetzt muss der Arduino vorbereitet werden.  

### Arduino vorbereiten  
 
1. Den Arduino (UNO, Nano,...) mit dem PC verbinden.
2. Unter ``` Datei > Beispiele > ArduinoISP > ArduinoISP ``` öffnen und mit ``` Sketch > Hochladen ``` auf den Arduino laden.
  
### ATtiny und Arduino verbinden

Verbindung trennen und den Arduino wie folgt mit dem ATtiny verbinden, dabei den **Elko** nicht vergessen: 
  
![ATTINY-ARDUINO](http://www.nikolairadke.de/NOKOlino/attiny_steckplatine2.png)  

### Bootloader flashen  
  
Der ATtiny benötigt einen Bootloader, um starten zu können. Dabei wird auch die Frequenz festgelegt. NOKOlinos ATtiny läuft mit 8Mhz und dem internen Taktgeber.  

1. Den Arduino wieder mit dem PC verbinden. Unter ``` Werkzeuge > Port ``` ggf. wieder den verbundenen Port anpassen.
2. Unter ``` Werkzeuge > Board > Arduino/Genuino UNO ``` einstellen.
3. Unter ``` Werkzeuge > Programmer > Arduino as ISP ``` einstellen.
4. Unter ``` Werkzeuge > Bootloader brennen ``` starten.