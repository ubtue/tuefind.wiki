Autor: Martin Faßnacht

## Zeitaspekte in Schlagwörtern
### Zeitschlagwörter
Für die verbale Sacherschließung von Zeitaspekten werden Zeitschlagwörter verwendet, die durch Jahreszahlen erweitert werden können.
Zeitschlagwörter sind nicht normiert, sondern werden unverknüpft als Text abgelegt.

Folgende Zeitschlagwörter gibt es: <br>
Geschichte <br>
Geistesgeschichte <br>
Ideengeschichte <br>
Kirchengeschichte <br>
Sozialgeschichte <br>
Vor- und Frühgeschichte <br>
Weltgeschichte <br>
Prognose <br>

**Beispiele** <br>
PPN  [720285062](https://www.ixtheo.de/Record/720285062) <br>
689 01$Az$2gnd$aKirchengeschichte 300-638 <br>
_Achtung: <br>_
_Im internformat des IxTheo sieht Marc so aus:<br>_
_689 	0 	1 	|q z  |2 gnd  |a Kirchengeschichte 300-638 <br>_
_Bitte prüfen, in welchem Unterfeld z ausgeliefert wird!_

PPN [644602368](https://www.ixtheo.de/Record/644602368) <br>
689 02$Az$2gnd$aGeschichte 586 v. Chr.-70 n. Chr <br>

PPN  [861431332](https://www.ixtheo.de/Record/861431332) <br>
689 12$Az$2gnd$aGeschichte 538 v. Chr.-135 <br>
gemeint ist 538 v.Chr - 135 n.Chr <br>
Regel: wenn die zweite Zahl keine Kennzeichnung hat, dann ist n.Chr gemeint

PPN [1602864101](https://www.ixtheo.de/Record/1602864101) <br>
689 01$Az$2gnd$aGeschichte 3000 v. Chr.-332 v. Chr. <br>

PPN [1618240684](https://ixtheo.de/Record/1618240684) <br>
689 00$Ds$0(DE-588)4030720-7$0(DE-576)208988815$2gnd$aKirchengeschichte <br>
689 01$Az$2gnd$aAnfänge-1600 <br>
_Achtung <br>_
_Vermutlich ist es ein Erfassungsfehler, wenn die Zeitangabe in zwei 689 Felder aufgeteilt ist. Bitte aber auswerten, wenn in 689 $a (unter der Bedingung $Az und $2gnd) eine Zeitangabe ohne Zeitschlagwort steht_

PPN [1433990733](https://ixtheo.de/Record/1433990733) <br>
689 01$Az$2gnd$aKirchengeschichte Anfänge-1600 <br>

Problemanzeige: <br>
Zeitaspekte, die den Beginn mit "Anfänge" angeben, wobei oftmals der konkrete Anfang zeitlich nicht benannt werden kann.

Beim Zeitschlagwort Kirchengeschichte soll "Anfänge" mit 30 ersetzt werden <br>
Anfänge-1600 == 30-1600

Umsetzungsregel:
1. Zeitangaben der Zeitschlagwörter in 689 $a unter der Bedingung $Az und $2gnd


## Zeitaspekte in Normdaten (GND)
## Sachschlagwörter

1. Sachschlagwörter mit Zeitangabe in Verweisungsform 450 <br>

Beispiel: <br>
PPN des Normdatensatzes: 209142537 <br>
PPN [1640843515](https://www.ixtheo.de/Record/1640843515) <br>
150 $aUrchristentum <br>
450 $aKirchengeschichte 30-100 <br>

2. Epochenbezeichnungen <br>

Beispiele: <br>
PPN des Normdatensatzes: 209607793 <br>
PPN [1576115968](https://www.ixtheo.de/Record/1576115968) <br>
150 $aMittelalter <br>
548 $a500-1500$94:datb$wr$iZeitraum <br>

PPN des Normdatensatzes: 208856447 <br>
PPN [103124378X](https://www.ixtheo.de/Record/103124378X) <br>
150 $aBarock <br>
450 $aBarockzeit <br>
450 $aBarockzeitalter <br>
548 $a1570-1750$94:datb$wr$iZeitraum <br>

PPN des Normdatensatzes: 20970036X <br>
150 $aPaläolithikum <br>
450 $aÄltere Steinzeit <br>
450 $aAltsteinzeit <br>
548 $av3000000-v10000$94:datb$wr$iZeitraum <br>
gemeint ist 3000000 v.Chr - 10000 v.Chr

3. Historische Einzelereignisse <br>

Beispiele <br>
PPN des Normdatensatzes: 209564482 <br>
PPN [1612216919](https://www.ixtheo.de/Record/1612216919) <br>
150 $aPunischer Krieg$9g:218 v. Chr.-201 v. Chr. <br>
450 $aZweiter Punischer Krieg <br>
451 $aKarthago$xRömisches Reich$xKrieg$9g:218 v. Chr.-201 v. Chr. <br>
548 $a218 v. Chr.-201 v. Chr.$94:datb$wr$iZeitraum <br>

### Weitere Schlagwörter
Laut RSWK § 418,3 (https://d-nb.info/1126513032/34) können Geografika (z.B. Byzantinisches Reich <395-1453>), Körperschaften (z.B. Hanse <1150-1669>), Ältere Sprachstufen (z. B. Mittelhochdeutsch <1050–1350>), Werke (der Film "Gone with the wind" <1939>), Bauwerke (Eiffelturm <1887-1889>) einen Zeitaspekt enthalten. <br>

### Personenschlagwörter
Laut RSWK § 418,3 (https://d-nb.info/1126513032/34) werden bei Personenschlagwörtern folgende Zeitaspekte erfasst:<br>
Lebensdaten<br>
Wirkungsdaten<br>
Regierungszeit (bei Herrschern) <br>
Die Zeitangaben bei Personenschlagwörtern werden momentan nicht für das Zeitretrieval genutzt

Interne Selektionsregeln:
1. Zeitangaben der Zeitschlagwörter in 450
2. Zeitangaben 548 $a <br>
Achtung; verschiedene Auszeichnungen der Zeitintervalle vor und nach Christus!

***

## Umsetzung

Übersetzung der Zeitangaben in eine numerische, positive Zahlenfolge

Es darf im Algorithmus keine negativen Zeitangaben geben. <br>
Off-Set: 10.000.000 (in Worten: 10 Millionen)

**Syntax**
Jahr | Monat | Tag

**Stellen-Code** (insgesamt 12-stellig): <br>
Jahr: achtstellig (8) [Jahrescodes vor der Zeitenwende haben eine führende 0] <br>
Monat: zweistellig (2) <br>
Tag: zweistellig (2) <br>


**Berechnung**
<table>
<tr>
<th>Zeitraum</td>
<th>Zeitangabe</td>
<th>Berechnung</td>
<th>Jahrescode</td>
</tr>
<tr>
<td>Zeitangabe vor der Zeitenwende</td>
<td>218 v. Chr</td>
<td>-218 + 10.000.000 = 9.999.782</td>
<td>09999782</td>
</tr>
<td>Zeitangabe nach der Zeitenwende</td>
<td>2018 n. Chr</td>
<td>2018 + 10.000.000 = 10.002.018</td>
<td>10002018</td>
<tr>
</tr>
</table>  

Beispiele <br>
218 v.Chr - 201 v.Chr > 09999782|00|00-09999799|00|00 <br>
538 v.Chr - 135 n.Chr > 09999462|00|00-10000135|00|00 <br>
300 n.Chr - 638 n.Chr > 10000300|00|00-10000638|00|00 <br>
5000 v.Chr > 09995000|00|00-09995000|00|00 <br>
1964 n.Chr > 10001964|00|00-10001964|00|00 <br>
01.01.1950 > 10001950|01|01-10001950|01|01 <br>
25./26.12.2018 > 10002018|12|25-10002018|12|26 <br>

Achtung: | wird nur hier verwendet, damit die Zahl lesbar bleibt. Im Programm gibt es keine Trenner in den Zahlen <br>

## Times-Suche
1. Auswählen des Suchaspektes "Zeitbereiche" im [IxTheo](https://www.ixtheo.de/)
2. Suche nach Zeiten vor der Zeitenwende: Eingabe des Kürzels v vor dem Datum (z.B. v70) 
3. Suche nach Zeiten nach der Zeitenwende: Eingabe des Datums (z.B. 1970)
4. Suche über die Zeitenwende hinweg: Kombination von 2. und 3. (z.B. v566-100)
