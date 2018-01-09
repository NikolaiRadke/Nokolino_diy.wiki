# Teil 2: Stromversorgung  
  
NOKOlino stillt seinen Hunger mit einem **1000mAh-Akku**, der über ein **Lademodul** aufgeladen wird. Akku und Modul sollten ensprechende Überlade- und Überlastungsschutzschaltungen haben! Ein Step-Up, wie bei NOKO braucht NOKOlino nicht. Der Akku liefert über ca. 60 Stunden eine Spannung von 4,2 bis 2,5V, bevor die Schaltung ihn abriegelt. Der ATtiny läuft bereits ab 1,8V und das MP3-Modul verweigert erst ab 3,3V seinen Dienst. Von dort bis 2,5V sind es nur einige Minuten, daher warnt NOKOlino etwa eine Stunde vorher, bei 3,5V, mit einem *Piep*.  

### Lademodul

Akku und Lademodul werden auf der **unteren Platine** angebracht, von dort werden Kabel zum USB-Port und Schalter gelegt. Zunächst werden die Kabel an das **Lademodul** angelötet.

![Verkabelung Lademodul](http://www.nikolairadke.de/NOKOlino/nokolino_lademodul.png)  

Die Kabel zum **Akku** werden stark gekürzt und an **B+** und **B-** gelötet. Sollten sich am Akku zwei Anschlüsse befinden, so werden nur die Kabel des **roten** Steckers verwendet. Der andere Anschluss kann gekappt und mit Klebstoff oder Schrumpfschlauch verschlossen werden.  

Nun werden noch vier weitere Kabel an **IN+**, **IN-** für den Ladestrom und **OUT+** und **OUT-** für NOKOlinos Betriebsstrom angebracht, ruhig etwas länger (10 cm), die Kabel werden gleich gekürzt.  

Wie auf dem Bild werden **IN+, IN-, OUT+** und ein **weiteres Kabel** (auch 10 cm) durch die **Klebeschelle** geführt und mit zwei **Kabelbindern** als Zugentlastung abgebunden. **OUT-** bleibt zunächst außen vor.  

### USB-Port und Schalter  

Diese Kombination wird NOKOlinos Schnittstelle zur Außenwelt. Zuerst soll der Schalter auf die Rückseite der USB-Platine mit dem **Klebstoff** geklebt werden. Aufpassen, dass kein Klebstoff in den Port und in den Schalter kommt! Dazu ist es hilfreich, einfach ein Micro-USB-Kabel einzustecken.  
  
![NOKOlino USB Port und Schalter](http://www.nikolairadke.de/NOKOlino/nokolino_usb_port.png)  
  
Wie auf dem Foto werden die Kabel zur Zugentlastung von oben und von unten durch die Montagelöcher geführt und an den entsprechenden Stellen angelötet: **IN+** und **IN-** an **VIN** und **GND** an der USB-Platine, **OUT+** und das vorher durch die Kabelschelle geführte **vierte Kabel** an den **mittleren** und einen der **äußeren** Pole des Schalters. Die Anordung ist egal. Nun werden alle vier Kabel leicht ineinander verdreht. Der Abstand zwischen Port und Kabel sollte etwa *5-6cm* betragen, die Kabel müssen also vorher entsprechend gekürzt werden.  

### Untere Platine  

Der **Akku** und das **Lademodul** werden mit **Montageband** auf die Platine geklebt, ebenso die (wie praktisch) selbstklebende **Klebeschelle**:

![NOKOlino Untere Platine](http://www.nikolairadke.de/NOKOlino/nokolino_untere_platine.png)  
 
**OUT-** und jenes **vierte Kabel** können nun an **GND** und **VIN** der **mittleren Platine gelötet werden.**

### Und weiter

Jetzt sollte die Stromversorgung stehen. Wird ein Kabel am Port angeschlossen, sollte am Lademodul eine Lampe angehen: rot für geladen oder blau für aufgeladen. Zeit, NOKOlino zu erwecken und den Schalter umzulegen. Ein paar Sekunden warten (niemand ist sofort wach!) und eine Taste gedrückt - Du bist fast fertig, NOKOlino! 
  
Es geht zu [Teil 3: Abschließende Arbeiten](https://github.com/NikolaiRadke/NOKOlino/wiki/3_Abschliessende_Arbeiten)  
  
  

  

 

 