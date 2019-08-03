# Optionale Features

**SEITE IST IN ARBEIT!**  

Das reicht nicht? Na gut. NOKOlino kann tatsächlich erweitert werden. Allerdings nicht nachträglich, daher sollte der geneigte Schöpfer sorgfältig wählen und **vor** dem Zusammenbau den entsprechenden Absatz genau lesen.    
  
## NOKOlino piept zum Start  

Ist er jetzt an oder nicht? Einige User wünschten sich ein kurzes Signal, wenn NOKOlino nach dem Einschalten bereit ist. Dazu die **Kommentarstriche** in **Zeile 67** entfernen. Fertig. Piep.  
  
## NOKOlino mit Fototransistor 
*Benötigt Firmware ab V2.0*

Idee: **Horst Friedrich**  
Ja, das ist ja sehr lustig, NOKOlino nachts unter das Bett gelegt zu bekommen, aber beim fünften mal wünscht sich auch der gutmütigste Monsterfreund seinen wohlverdienten Schlaf. Dazu braucht es nur zwei kleine, günstige Bauteile, die einfach in die mittlere Platine integriert werden können, und NOKOlino schweigt, sobald es dunkel ist.   
  
### Benötigtes Material  
  
* 1 Fototransistor **SFH300**  
* 1 Widerstand **220 kOhm**  
  
Der **Emitter** das Fototransistors **(langes Bein)**, auf dem Bild - **-** gekennzeichnet wird, mit der Spannung verbunden, der Kollektor mit dem ATtiny und dem **Widerstand** R1, der wiederum als Spannungsteiler mit GND verlötet wird.  
  
![Platine mit Fototransistor](http://www.nikolairadke.de/NOKOlino/mitte_fototransistor.png)
  
Wo der Transistor in NOKOlinos Hülle untergebracht wird, bleibt dem geneigten Schöpfer überlassen. Vielleicht als Nase?  
  
Die **Software** muss auch noch angepasst werden: Dazu werden die **Kommentarstriche** in **Zeile 65** entfernt.  
  
## NOKOlino reagiert im Schlaf  
*Benötigt Firmware ab V2.0*
  
Idee: **Thomas Stolt**  
Nur im Zusammenspiel mit dem **Fototransistor**: Wenn es dunkel ist, gibt NOKOlino einen Laut, wenn sein Knopf gedrückt wird. Dazu die Kommentarstriche in **Zeile 66** entfernen.   
  
**Hinweis:** Wer dieses Feature nachträglich einbauen will, muss auch ein aktuelles Sprachset auf dem Modul haben! Also besser neu bespielen.     
  
## NOKOlino kabellos  
  
Idee: [Daniel Bachfeld (Make:)](https://www.heise.de/mediadaten/make/Die-Macher-2453985.html)  
So ein USB-Port ist doch recht filigran. Einmal drauf getreten und NOKOlino muss in die Monster-OP. Abhilfe schaffen ein **QI-Lademodul** und ein in NOKOlinos Hand liegender **rastender Taster**. Beim QI-Lademodul kann der Stecker entfernt und die + und --Anschlüsse an die Stelle des USB-Steckers gelötet werden. Fertig.
  
## NOKOlino nachträglich bespielen  
*Benötigt Firmware ab V2.1*
  
Das war ja klar. NOKOlino sollte doch eine NOKOlina sein. Wer keine Lust hat, NOKOlino wieder mühsam zu narkotisieren und Nähte aufzutrennen, kann nun über den USB-Port mit Hilfe eines **Adapters** jederzeit NOKOlinos Gehirn neu bespielen. Irgendwie gruselig. Dazu braucht es nur ein paar Kabel und einen USB-Stecker. Leider ist der Attiny aufgrund schlechten Hardwaredesigns im Weg, muss also mit **Stiftleisten** leicht erhöht werden. **Achtung**, nun könnten die Kappen für die Buttons zu niedrig sein, ggf. größere Verwenden. 

In den **USB-Port** des MP3-Moduls kann nun ein offener **USB-Stecker** gesteckt werden, an dessen D+ und D--Anschluss zwei Kabel zum **externen USB-Port** geführt und in die dafür vorgesehen Löcher verlötet werden. 

Wird beim **Einschalten** gleichzeitig der **Button** gedrückt, so wird NOKOlino in den Upload-Modus versetzt (der eigentlich nichts anderes ist, als eine Endlosschleife mit gar nichts...) und das Modul wird vom Computer erkannt. Jetzt kann es neu bespielt werden. Anschließend wird NOKOlino aus- und wieder eingeschaltet und spricht eine neue Sprache. 

### Und weiter... immer noch?

Wer seine Erfahrungen beim Bau teilen möchte, kann das sehr gerne tun. Mehr dazu im folgenden Kapitel [Mitmachen](Mitmachen).  
