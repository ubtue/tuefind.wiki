# Zusammenführung von gedruckten und elektronischen Gesamtaufnahmen

**Achtung: das Projekt Editing Zwitter wurde zurückgestellt, da es ernsthafte Auswirkungen auf die Darstellung und Verständlichkeit der Katalogisate gab. Momentan sind keine Titel zusammengeführt**

Die Felder, die für die Zusammenführung berücksichtigt werden, sind zur Zeit (22.08.19) 775, 776, 780 und 785.

<table>
<tr>
<th>Marc</th>
<th>Pica</th>
<th>Erklärung</th>
</tr>
<tr>
<td>776</td>
<td>4243</td>
<td>Parallelausgabe: Elektronisch <br>oder <br>Parallelausgabe: Druck</td>
</tr>
<tr>
<td>780</td>
<td>4244 |f|</td>
<td>Vorgänger Titel</td>
</tr>
<tr>
<td>785</td>
<td>4244 |s|</td>
<td>Fortsetzung Titel</td>
</tr>
</table>

Beim Zusammenführen der Felder werden vier Typen unterschieden:

0. Vor dem Zusammenführen werden eventuell vorhandene 260er-Felder in 264er-Felder umbenannt.

1. Kontrollfelder: Hier wird, bis auf die Felder 005 und 008, einfach eines der Ursprungsfelder übernommen.  Bei 005 wird das alphanumerisch größere genommen.  Bei 008 wird das Feld mit dem größeren "Date 2" genommen.

2. Normale Wiederholfelder: Bei denen werden Felder aus allen zusammengeführten Datensätzen übernommen.  Duplikate werden eliminiert.

3. Normale Nichtwiederholfelder: Hier werden die Inhalte, falls verschieden, mittels einem Semikolon kombiniert und "(electronic)" oder "(print)" in Klammern, je nach Herkunft, hinzugefügt.  Hierbei wird auf der Basis von individuellen Unterfeldern vorgegangen.

4. Felder mit Sonderbehandlung:
    * 022er-Felder: Ein eventuell schon existierendes Unterfeld 2 wird gelöscht und dann wird im Unterfeld 2 "electronic" oder "print" eingetragen.  In den Unterfeldern 9 fügen wir den "Main Title" der jeweiligen urspünglichen Datensätze ein.
    * 264er-Felder: Diese werden gemergt falls die Unterfelder a und b identisch sind.

5. Lokaldaten: Diese befinden sich in LOK-Feldern.  Wir übernehmen alle LOK-Felder von den ursprünglichen Datensätzen.

Weitere Hinweise:
* Bei nicht-wiederholbaren Feldern werden auch die Indikatoren berücksichtigt um zu ermitteln, ob ein Feld bereits existiert.

TODO:
* Prüfen ob alphabetische Felder außer LOK (BIB, CAN, ...) korrekt behandelt werden
* Prüfen ob wiederholbare Felder auch dann korrekt zusammengeführt werden wenn deren Inhalt nicht gleich ist (vermuteter Bug)
* Beim Zusammenführen nicht-wiederholbarer Felder muss darauf geachtet werden, dass weitere Inhalte in verwandte wiederholbare Felder gespeichert werden, Beispiele:
  * 100 => 700
  * 110 => 710
  * 111 => 711
* Warum wird 260 in 264 geändert? Dokumentieren!
* Beispiele: Suche nach "Church history and religious culture" und ZNW

