Im Laufe der Zeit gibt es immer kleine Änderungen - naja, Fehlerkorrekturen, um Ehrlich zu sein, oder Verbesserungen, die ich natürlich im Wiki einpflege. Damit der geneigte NOKOlino-Fan weiß, ob sich ein neuer Blick lohnt, notiere ich nun die Änderungen hier auf dieser Seite.

Die Änderungen an der Software werden ja bereits dokumentiert: https://github.com/NikolaiRadke/NOKOlino/blob/master/NEWS.md

## 2018
* **11.01.2018** Fehlerkorrekturen:  
  * Es werden 2 **M2**-Schrauben verwendet, statt 2 **M3**-Schrauben.  
  * [Teil 1: Hauptplatine](1_NOKOlino_Platine): Die **Lautsprecherausgänge** des **MP3-Moduls** waren falsch markiert,sie liegen an **Pin 1 (+), Pin 2 (-)**, nicht an **Pin 1 (+), Pin 3 (-)**.  
  * [Der ATTiny](Attiny):  Hinweise, wie die **Busy**-Auswertung bei einem Breadboard einzustellen ist, wurde hinzugefügt. In diesem Fall sollte in Zeile **49** der Wert von 1 auf 50 oder höher gesetzt werden. Beim Einsetzen in die gelötete Platine muss der Wert wieder auf 1 zurück gesetzt werden.  
* **03.01.2018** NOKOlino ist fertig, das Wiki ist am Start!  
