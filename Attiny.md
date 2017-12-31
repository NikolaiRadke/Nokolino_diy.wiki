# Der ATTiny

NOKOlinos Hirn, ein **ATtiny85** oder der (unwesentlich) preisgünstigere **ATtiny45**, muss natürlich vorher mit der Software beschrieben werden.  

Wer sich nicht auskennt und keinen entsprechenden Programmer zur Hand hat, dem sei hier geholfen: Der ATtiny lässt sich über seine **ICSP**-Schnittstelle (In-Circuit Serial Programming) mit Hilfe eines **Arduinos**, **Arduino-IDE** und eines **10nF-Elkos** leicht programmieren.

### Arduino-IDE  
  
Zunächst muss die ATtiny-Unterstützung installiert werden.  
  
1. Unter ``` Datei > Voreinstellungen ``` im Feld ``` Zusätzliche Bordverwalter-URLs ``` folgende URL eingetragen werden:
  
``` https://raw.githubusercontent.com/damellis/attiny/ide-1.6.x-boards-manager/package_damellis_attiny_index.json ```  
  
2. Mit *OK* bestätigen.  
3. IDE neu starten.  
4. Im Menü ``` Werkzeuge > Board > Boardverwalter... ``` den Boardverwalter starten.  
5. ``` attiny by David A. Mellis ``` auswählen und auf ``` Installieren ``` klicken.  

Nun ist die ATtiny-Unterstützung installiert. Jetzt muss der zweite Arduino vorbereitet werden.  
 
![ATTINY-ARDUINO](http://www.nikolairadke.de/NOKOlino/attiny_steckplatine2.png)  

1. Den UNO mit dem PC verbinden und die IDE starten.
2. Unter ``` Datei > Beispiele > ArduinoISP > ArduinoISP ``` öffnen und mit ``` Sketch > Hochladen ``` auf den UNO laden.
3. Verbindung trennen und den UNO wie folgt mit dem Nano verbinden, dabei den **Elko** nicht vergessen: ![UNO-NANO](http://www.nikolairadke.de/NOKO/bootloader.png)
4. Den UNO wieder mit dem PC verbinden. Unter ``` Werkzeuge > Port ``` ggf. wieder den verbundenen Port anpassen.
5. Unter ``` Werkzeuge > Board > Arduino/Genuino UNO ``` einstellen.
6. Unter ``` Werkzeuge > Programmer > Arduino as ISP ``` einstellen.
7. Unter ``` Werkzeuge > Bootloader brennen ``` starten.