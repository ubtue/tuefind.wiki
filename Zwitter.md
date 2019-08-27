# Zusammenführung von gedruckten und elektronischen Gesamtaufnahmen

Die Felder die für die Zusammenführung berrücksichtigt werden sind zur Zeit (22.08.19) 775, 776, 780 und 785.

Beim Zusammenführen der Felder werden vier Typen unterschieden:

0. Vor dem Zusammenführen werden eventuell vorhandene 260er-Felder in 264er-Felder umbenannt.

1. Kontrollfelder: Hier wird, bis auf Feld 005, einfach eines der Ursprungsfelder übernommen.  Bei 005 wird das alphanumerisch größere genommen.

2. Normale Wiederholfelder: Bei denen werden Felder aus allen zusammengeführten Datensätzen übernommen.  Duplikate werden eliminiert.

3. Normale Nichtwiederholfelder: Hier werden die Inhalte, falls verschieden, mittels einem Semikolon kombiniert und "(electronic)" oder "(print)" in Klammern, je nach Herkunft, hinzugefügt.  Hierbei wird auf der Basis von individuellen Unterfeldern vorgegangen.

4. Felder mit Sonderbehandlung:
    * 022er-Felder: Ein eventuell schon existierendes Unterfeld 2 wird gelöscht und dann wird im Unterfeld 2 "electronic" oder "print" eingetragen.  In den Unterfeldern 9 fügen wir den "Main Title" der jeweiligen urspünglichen Datensätze ein.
    * 264er-Felder: Diese werden gemergt falls die Unterfelder a und b identisch sind.

