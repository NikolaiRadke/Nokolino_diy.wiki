# Teil 1: Hauptplatine  
  
Auf die Hauptplatine bzw. die mittlere Platine werden der **Sockel** für den ATtiny, das **MP3-Modul**, die **Lautsprecheranschlüsse** und die **vier Taster** gelötet. Daher sollte es eine Streifenplatine sein. Vorher muss sie natürlich zurechtgestutzt werden, denn Nokolino soll ja klein und knuddelig werden.  

### Vorbereitungen  
  
Zunächst werden die Platinen vorbereitet. Dazu werden die drei Einzelplatinen ausgesägt:
* **1x** 6,2x5,9cm (=19x23 Löcher) Streifenplatine für die **Mitte** - siehe unten
* **2x** 6,2x5,9cm für **oben** und **unten**

Die Ecken sollten mit einer Feile schön abgerundet werden, um sich nicht beim Bauen blutig zu machen. Wenn alles fertig ist, werden die Platinen noch nachbearbeitet.  
  
Als nächstes werden die **Unterbrechungen** auf den Streifen gemacht sowie kommende **GND** und **VIN** markiert:  
  
![Nokolino Unterbrechungen](http://www.nikolairadke.de/Nokolino_diy/NOKOlino_mitte_roh_wiki.png)  

### Teile auflöten

Nun geht es um die Wurst! Die **Bauteile** werden auf die Platine gelötet, der **Lautsprecher** verbunden und die **Verbindungen** angelötet. Anschließend wird die Unterseite bzw. Lötseite mit **Schmirgelpapier** etwas geschliffen, damit keine Spitzen die später darunter liegenden Bauteile beschädigen können.  

![Nokolino Hauptplatine Schema](http://www.nikolairadke.de/Nokolino_diy/NOKOlino_mitte_wiki_3.png)  
  
**Optional:** Auf der Oberseite kann nun **doppelseitiges Klebeband** geklebt werden. Frei gelassen werden dabei der Lautsprecher und die vier Ecken der Tasten. Dort kann später eine **Schaumgummiplatte** mit entsprechenden **Aussparungen** zur haptischen Verbessuerung geklebt werden, außerdem dient das Klebeband der Klangverbesserung um einen akustischen Kurzschluss zu vermeiden.  
  
Jetzt wird der **ATtiny** auf den Sockel gesteckt, der **Lautsprecher** mit den beiden **M2-Schrauben** samt Muttern auf die obere Platine geschraubt und an **VIN** und **GND** Kabel zum Testen angebracht. Am Ende sollte das Ganze etwa so aussehen:  

![Nokolino Mittlere Platine](http://www.nikolairadke.de/Nokolino_diy/mittlere_platine.png)  
  
Es ist Zeit, die Schaltung zu testen. Einfach eine Spannung von **3,6-5V** an die **VIN**- und **GND**-Kabel anlegen, kurz warten und die Tasten drücken. 
  
### Und weiter
Funktioniert? Prima. Dann soll NOKOlino nun eine eigene Spannungsversorgung bekommen. Das passiert in [Teil 2: Stomversorgung](2_Nokolino_Stromversorgung).
