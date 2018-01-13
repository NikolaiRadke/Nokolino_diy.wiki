# Der ATtiny

NOKOlinos Hirn, ein **ATtiny85** oder der (unwesentlich) preisgünstigere **ATtiny45**, muss natürlich vorher mit der Software beschrieben werden.  

Wer sich nicht auskennt und keinen entsprechenden Programmer zur Hand hat, dem sei hier geholfen: Der ATtiny lässt sich über seine **ICSP**-Schnittstelle (In-Circuit Serial Programming) mit Hilfe eines **Arduinos**, **Arduino-IDE** und eines **10µF-Elkos** leicht programmieren.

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
  
![ATTINY-ARDUINO](http://www.nikolairadke.de/NOKOlino/attiny_steckplatine3.png)  

### Bootloader flashen  
  
Der ATtiny benötigt einen Bootloader, um starten zu können. Dabei wird auch die Frequenz festgelegt. NOKOlinos ATtiny läuft mit 8 Mhz und dem internen Taktgeber.  

1. Den Arduino wieder mit dem PC verbinden. Unter ``` Werkzeuge > Port ``` ggf. wieder den verbundenen Port anpassen.
2. Unter ``` Werkzeuge > Programmer > Arduino as ISP ``` einstellen.  
3. Unter ``` Werkzeuge > Board > ATtiny ``` einstellen.
4. Unter ``` Werkzeuge > Prozessor ``` nun ``` ATtiny85 ``` bzw. ``` ARtiny45 ``` auswählen.  
5. Unter ``` Werkzeuge > Clock > 8 MHz (internal) ``` auswählen.  
4. Unter ``` Werkzeuge > Bootloader brennen ``` starten.  
  
Nach einigen Sekunden ist der Bootloader gebrannt und der ATtiny kann mit eigenen Sketchen bespielt werden.  
  
### NOKOlino-Firmware flashen

Jetzt fehlt noch der entsprechende Sketch. Es liegen zwei Programme vor **NOKOlino.ino** und **NOKOlino_easy.ino**. NOKOlino_easy.ino dient zu Lernzwecken, um NOKOlinos Programmablauf besser nachvollziehen zu können. Die eigentliche und umfangreichere Software ist jedoch NOKOlino.ino und soll jetzt installiert werden. Dazu wird zunächst **NOKOlino.ino** in der IDE geöffnet.
  
Die Software ist mit meines Erachtens monstertypischen Voreinstellungen ausgerüstet. Wichtig wäre nur ein Schritt:
  
1. ATtiny-Modell in Zeile **32** und **33** auswählen (ATtiny85 ist voreingestellt).  
2. Voice-Set in Zeile **36** und **37** bzw. für ein eigenes Set **38** auswählen.  
3. (Optional) Soll NOKOlino erst als Steckbrett ausgetestet werden, so sollte in Zeile **63** der Wert *maxInput* von 1 auf etwa 50 heraufgesetzt werden, da auf so einem Brett schnell Störungen eingefangen werden können.  
3. (Optional) Sprachintervall in Zeile **30** einstellen (10 = 10 Minuten ist voreingestellt).
4. (Optional) Batteriewarnung deaktivieren in Zeile **54**.  
5. Sketch hochladen.  
  
Das Hochladen funktioniert natürlich auch mit jedem anderen Sketch. Wer mag kann sich jetzt an den ATMEL-Winzlingen austoben und z.B. einen mächtigen Blink-Sketch (mit entsprechender Hardware) ausprobieren. Ansonsten kann die Verbindung nun getrennt und der ATtiny entfernt werden. Den Aufbau sollte jeder ruhig noch eine Weile so belassen, um ggf. Anpassungen am Sketch vornehmen zu können.  
  
Als nächstes wird das MP3-Modul bespielt. Wie das geht, wird im [nächsten Kapitel](MP3s-aufspielen) beschrieben.

