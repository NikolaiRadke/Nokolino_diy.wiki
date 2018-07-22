# MP3s aufspielen

Nun werden die Sprachdateien auf das Modul geladen. Je nachdem, welche Modulversion vorhanden ist, gibt es folgende Verzeichnisse. Für die **1 MByte**-Variante (meistens grün) sind die MP3s im Verzeichnis [male/mp3_8MBit](https://github.com/NikolaiRadke/NOKOlino/tree/master/mp3/male/mp3_8MBit) vorgesehen, für die **2 MByte**-Variante das Verzeichnis [male/mp3_16Mbit](https://github.com/NikolaiRadke/NOKOlino/tree/master/mp3/male/mp3_16MBit) und für die neue **4 Mbyte**-Variante das Verzeichnis [male/mp3_32MBit](https://github.com/NikolaiRadke/NOKOlino/tree/master/mp3/male/mp3_32MBit). Es gibt auch für **4 MByte**-Module eine weibliches Sprachset im Verzeichnis [female/mp3_32MBit](https://github.com/NikolaiRadke/NOKOlino/tree/master/mp3/female/mp3_32MBit) und für die **2 MByte**-Module unter [female/mp3_16MBit](https://github.com/NikolaiRadke/NOKOlino/tree/master/mp3/female/mp3_16MBit).  
  
### Linux  
  
Für Linux gibt es im Verzeichnis [linux_uploader](https://github.com/NikolaiRadke/NOKOlino/tree/master/linux_uploader) ein praktisches **Kommandozeilen-Tool** von [Reinhard Max](https://chiselapp.com/user/rmax/repository/jq6500/home) und liegt bereits kompiliert (x86_64) vor. Das Tools ist OpenSource, aber es ist auch *Beerware* :-). Sein Programmierer ist durstig...  
  
1. Testen, ob ``` ./jq6500 ``` läuft.  
2. Wenn nicht, muss es selbst kompiliert werden. Dazu einfach ``` make ``` eingeben. 
3. Noch einmal testen.
4. Das JQ6500-Modul mit einem Micro-USB-Kabel am System verbinden.  
5. Mit dem Kommando ``` ./jq6500 -S ``` zeigt das Tool die Speichergröße an.  
6. Die MP3s mit einem der folgenden Kommandos aufspielen:  
  ``` ./jq6500 -W ../mp3/male/mp3_8MBit/* ``` (1 MByte-Module, männlich)  
  ``` ./jq6500 -W ../mp3/male/mp3_16MBit/* ``` (2 MByte-Module, männlich)  
  ``` ./jq6500 -W ../mp3/male/mp3_32MBit/* ``` (4 MByte-Module, männlich)   
  ``` ./jq6500 -W ../mp3/female/mp3_16MBit/* ``` (2 MByte-Module, weiblich)   
  ``` ./jq6500 -W ../mp3/female/mp3_32MBit/* ``` (4 MByte-Module, weiblich)   

### Windows  
  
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
  
Im Repository [JQ6500-rescue-tool](https://github.com/NikolaiRadke/JQ6500-rescue-tool) stelle ich ein kleines (ca. 20MB), bootfähiges **ISO-Image** bereit (BIOS und UEFI), um eine CDROM, DVD oder einen USB-Stick zu erstellen und mit nur einem Tastendruck die fehlende Software auf das Modul zu spielen.
  
### Mac
Das konnte ich mangels Hardware leider noch nicht testen, sollte aber wie unter **Linux** ablaufen

### Ich kann mich nicht entscheiden... ich möchte das Modul später beschreiben!  
Das ist kein Problem. Allerdings wird ein fertiger NOKOlino durch den USB-Port des MP3-Moduls mit Strom versorgt und kann so nicht beschrieben werden. Dazu muss vorher der **ATtiny** aus dem **Sockel** genommen werden.  

### Das Modul ist beschrieben. Und nun?

Nun wird ein Prototyp erstellt, um NOKOlino auszuprobieren! [Endlich!](https://github.com/NikolaiRadke/NOKOlino/wiki/Prototyp)  