# MP3s aufspielen

Nun werden die 70 Sprachdateien auf das Modul geladen. Je nachdem, welche Modulversion vorhanden ist, gibt es folgende Verzeichnisse. Für die **1 MByte**-Variante (meistens grün) sind die MP3s im Verzeichnis [mp3_8MBit](https://github.com/NikolaiRadke/NOKOlino/tree/master/mp3/mp3_8MBit) vorgesehen, für die **2 MByte**-Variante das Verzeichnis [mp3_16Mbit](https://github.com/NikolaiRadke/NOKOlino/tree/master/mp3/mp3_16MBit) und für die neue **4 Mbyte**-Variante das Verzeichnis [mp3_32Mbit](https://github.com/NikolaiRadke/NOKOlino/tree/master/mp3/mp3_32MBit).
  
### Linux  
  
Für Linux gibt es im Verzeichnis [linux_uploader](https://github.com/NikolaiRadke/NOKOlino/tree/master/linux_uploader) ein praktisches **Kommandozeilen-Tool** von [Reinhard Max](https://chiselapp.com/user/rmax/repository/jq6500/home) und liegt bereits kompiliert (64 Bit) vor. Das Tools ist OpenSource, aber es ist auch *Beerware* :-). Sein Programmierer ist durstig...  
  
1. Testen, ob ``` ./jq6500 ``` läuft und das Modul gefunden wird.  
2. Wenn nicht, muss es selbst kompiliert werden. Dazu einfach ``` make ``` eingeben. 
3. Noch einmal testen.
4. Das JQ6500-Modul mit einem Micro-USB-Kabel am System verbinden.  
5. Die MP3s mit einem der folgenden Kommandos aufspielen:  
  ``` ./jq6500 -f ../mp3/mp3_8MBit/* ``` (1 MByte-Module)  
  ``` ./jq6500 -f ../mp3/mp3_16MBit/* ``` (2 MByte-Module)  
  ``` ./jq6500 ../mp3/mp3_32MBit/* ``` (4 MByte-Module)   

### Windows (8MBit und 16MBit-Varianten)  
  
Hier ergibt sich eine Besonderheit: Sobald NOKO eingesteckt wird, öffnet das MP3-Modul eine **Benutzeroberfläche**, mit der einfach Dateien kopiert werden können. Sehr praktisch. Aber leider auf Chinesisch...   
1. Zweiten Tabulator anwählen.  
2. Den Knopf rechts drücken.  
3. Im Auswahlmenü das Quellverzeichnis und anschließend die MP3s zum Aufspielen wählen.  
4. Ersten Tabulator anwählen.  
5. Den Knopf drücken.  
  
[James Sleeman](https://github.com/sleemanj) hat ein [kurzes Video](http://sparks.gogo.co.nz/jq6500/index.html) erstellt, um den chinesischen Kopiervorgang zu veranschaulichen.  
  
Nun werden die Dateien hochgeladen, was anhand eines Fortschrittsbalkens extrem eindrucksvoll dargestellt wird.
Anschließend kann das Fenster geschlossen werden. Fertig. 

**Hinweis**: Es kann sein, dass auf manchen Modulen diese Oberfläche nicht enthalten ist. Damit ist das Modul unter Windows leider nutzlos. Doch auch hier gibt es eine Lösung, siehe im nächsten Abschnitt.

### Windows (32 MBit-Variante)

Als heitere Idee fehlt auf den allermeisten Modulen die Oberfläche. Sie manuell im Internet zu suchen und zu starten wird nicht funktionieren, sie muss auf dem Modul liegen. Wer Linux zur Verfügung hat, sollte wie im oberen Abschnitt verfahren. Wem ein modernes Betriebsystem (hihihi) nicht vergönnt ist, für den habe ich ein Mini-Linux erstellt.  
  
Im Verzeichnis [linux_uploader](https://github.com/NikolaiRadke/NOKOlino/tree/master/linux_uploader) befindet sich das **ISO-Image** *jq6500.iso*, mit dem ein bootfähiger USB-Stick erstellt werden kann.  
  
MEHR FOLGT IN KÜRZE

### Mac
Das konnte ich mangels Hardware leider noch nicht testen, sollte aber wie unter **Linux** ablaufen

### Das Modul ist beschrieben. Und nun?

Nun wird ein Prototyp erstellt, um NOKOlino auszuprobieren! [Endlich!](https://github.com/NikolaiRadke/NOKOlino/wiki/Prototyp)  