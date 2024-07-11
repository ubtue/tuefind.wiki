Die Daten von IxTheo (einschließlich sämtlicher Subsysteme), RelBib und KrimDok werden im SWB Verbund gehostet. Von dort werden sie abgezogen, um in die SOLR Indices eingespielt zu werden. Dabei werden unterschiedliche Abzugs- und Selektionskriterien verwendet.

## BSZ-Kriterien für IxTheo/RelBib-Abzug
* 5056 enthält 0 und/oder 1 und/oder 6,22 <br>
und Abrufzeichen mtex in Feld 0575 ist *nicht* vorhanden
* 0575 ist mit mteo belegt <br>
und Abrufzeichen mtex in Feld 0575 ist *nicht* vorhanden

Titel ohne Kennzeichnung mit 5056 oder 0575 werden abgezogen, wenn in 
folgenden Feldern Querverweise enthalten sind:<br>
4120-4129 = MARC 776;<br>
4160, 4180-4189, 4241 = MARC 773

Zusätzlich die Daten der Kooperationspartner aus Innsbruck, Lausanne, Münster und Würzburg:<br>
* 0575 ist mit BIIN, KALD, GIRA, BiBIL, DAKR oder AUGU belegt <br>
und Abrufzeichen mtex in Feld 0575 ist *nicht* vorhanden

Erklärung mtex: um (schon positiv selektierte) Titel dauerhaft vom IxTheo auszuschließen, wird in 0575 mtex gesetzt

### Selektionskriterium für das Subsystem Bibelwissenschaften (Index Biblicus)
<p><a href="https://bible.ixtheo.de/">https://bible.ixtheo.de/</a></p>
Die Daten für die Bibelwissenschaften beruhen auf dem selben Datenabzug wie IxTheo. Dieser Datenabzug wird folgendermaßen selektiert, um möglichst nur bibelwissenschaftliche Titel anbieten zu können.
<table>
<tr>
<th>Nr.</th>
<th>Selektionskriterium</th>
<th>Wert</th>
<th>Pica</th>
<th>Marc</th>
<th>Info</th>
</tr>
<tr>
<td>1</td>
<td>Abrufzeichen</td>
<td>BIIN</td>
<td>0575</td>
<td>935 $a[Wert]</td>
<td>(Migrations-)daten aus der BIDLI Datenbank (Innsbruck)</td>
</tr>
<tr>
<td>2</td>
<td>Abrufzeichen</td>
<td>BiBIL</td>
<td>0575</td>
<td>935 $a[Wert]</td>
<td>(Migrations-)daten aus der BiBIL Datenbank (Lausanne)</td>
</tr>
<tr>
<td>3</td>
<td>IxTheo-Klassen</td>
<td>H*</td>
<td>6700</td>
<td>LOK 936ln[Wert]</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>DDC Klassen</td>
<td>22*</td>
<td>5010</td>
<td>082 0 $a[Wert]</td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>RVK Klassen</td>
<td>BC*</td>
<td>5090</td>
<td>084 $a[Wert] $2rvk</td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>Basisklassifikation (BK)</td>
<td>11.3* und/oder<br> 11.4*</td>
<td>5301-5309</td>
<td>936 bk $a[Wert]</td>
<td></td>
</tr>
<tr>
<td>7</td>
<td>Titel, die mit einem Normsatz verknüpft sind,<br>der die GND Systematik enthält</td>
<td>3.2*</td>
<td>065</td>
<td>065 $a[Wert] $2sswd</td>
<td></td>
</tr>
<tr>
<td>8</td>
<td>SSG-Kennzeichen für den Alten Orient</td>
<td>6,22</td>
<td>5056</td>
<td>084 $a[Wert] $2ssgn</td>
<td></td>
</tr>
</table>

### Selektionskriterium für das Subsystem Kirchenrecht
<p><a href="https://canonlaw.ixtheo.de/">https://canonlaw.ixtheo.de/</a></p>

Die Daten für das Kirchenrecht beruhen auf dem selben Datenabzug wie IxTheo. Dieser Datenabzug wird folgendermaßen selektiert, um möglichst nur auf das Kirchenrecht bezogene wissenschaftliche Titel anbieten zu können.

<table>
<tr>
<th>Nr.</th>
<th>Selektionskriterium</th>
<th>Wert</th>
<th>Pica</th>
<th>Marc</th>
<th>Info</th>
</tr>
<tr>
<td>1</td>
<td>Abrufzeichen</td>
<td>KALD</td>
<td>0575</td>
<td>935 $a[Wert]</td>
<td>Migrationsdaten und aktuelle Datenerfassungen aus der KALDI Datenbank (Innsbruck)</td>
</tr>
<td>2</td>
<td>Abrufzeichen</td>
<td>DAKR</td>
<td>0575</td>
<td>935 $a[Wert]</td>
<td>Migrationsdaten und aktuelle Datenerfassungen aus der DaKaR Datenbank (Münster)</td>
</tr>
<tr>
<td>3</td>
<td>IxTheo-Klassen</td>
<td><a href="https://www.ixtheo.de/IxTheoClassification">S*</a></td>
<td>6700</td>
<td>LOK 936ln[Wert]</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>DDC Klassen</td>
<td><a href="https://deweysearchde.pansoft.de/webdeweysearch/executeSearch.html?lastScheduleRecord=262.98&lastTableRecord=&query=262.9&_showShortNotations=on&catalogs=DNB&_catalogs=on&catalogs=GBV&_catalogs=on&catalogs=HeBIS&_catalogs=on&catalogs=SUB&_catalogs=on&catalogs=SWB&_catalogs=on&catalogs=FUB&_catalogs=on">262.91-262.94 und/oder<br> 262.98*</a></td>
<td>5010</td>
<td>082 0 $a[Wert]</td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>RVK Klassen</td>
<td><a target= "_blank" href="https://rvk.uni-regensburg.de/regensburger-verbundklassifikation-online#notation/BR">BR*</a></td>
<td>5090</td>
<td>084 $a[Wert] $2rvk</td>
<td></td>
</tr>
<tr>
<td>6</td>
<td>Basisklassifikation (BK)</td>
<td><a href="https://www.gbv.de/bibliotheken/verbundbibliotheken/02Verbund/01Erschliessung/02Richtlinien/05Basisklassifikation#86">86.97</a></td>
<td>5301-5309</td>
<td>936 bk $a[Wert]</td>
<td></td>
</tr>
<tr>
<td>7</td>
<td>Titel, die mit einem Normsatz verknüpft sind,<br>der die GND Systematik enthält</td>
<td><a href="https://wiki.dnb.de/download/attachments/51283696/swdSyst.pdf?version=1&modificationDate=1366991723000">7.13</a></td>
<td>065</td>
<td>065 $a[Wert] $2sswd</td>
<td></td>
</tr>
</table>

### Selektionskriterien für RelBib
<p><a href="https://relbib.de/">https://relbib.de/</a></p>

Die Daten für RelBib beruhen auf dem selben Datenabzug wie IxTheo. Dieser Datenabzug wird folgendermaßen selektiert, um möglichst nur religionswissenschaftliche Titel in RelBib anbieten zu können.

Die Felder sind in Marc angegeben:
1. 84 0                            == Titel mit SSG-Nummer 0
2. 82a                             == Titel, die eine DDC Notation haben und *nicht* folgenden Ausschlusskriterien entsprechen:
   * DDC Notation ist aus dem Bereich 220-289
   * DDC hat nicht ausschließlich eine Notation aus dem  Bereich 400-499 oder 800-899
3. 652a A,B,T,V,X, oder Z          == Titel, die eine IxTheo-Notation haben und mit einem dieser Buchstaben anfangen

Weiterhin existiert eine einmalig definierte, statische [Liste von PPNs](https://github.com/ubtue/ub_tools/blob/master/cpp/data/relbib_auto_list.txt), die mit aufgenommen wurden, sowie statische [Liste von PPNs übergeordneter Werke](https://github.com/ubtue/ub_tools/blob/master/cpp/data/relbib_superior_temporary.txt), für die sich untergeordnete Werke im ursprünglichen Datenbestand befunden haben.

Titel, die mit 935a "rwex" markiert sind, werden ausgeschlossen.

Für die Anzeige in den Facetten wird folgende Untermenge der IxTheo-Notation ausgewählt:
^A.\*|^B.\*|^HD.\*|^HH.\*|^KB.\*|KCA|KCG|KDG|KDH|NBC|NBD|NBE|NBH|NBK|NBQ|NCB|NCC|NCD|NCE|NCF|NCG|NCH|NCJ|^T.\*|^V.\*|^X.\*|^Z.\*|^.\*Unassigned.\*

Dabei bedeutet "^", dass die IxTheo-Notation damit anfängt und ".\*", dass danach etwas Beliebiges kommen darf. 


## BSZ-Kriterien für den KrimDok-Abzug
<p><a href="https://krimdok.uni-tuebingen.de/">https://krimdok.uni-tuebingen.de/</a></p>

<table>
<tr>
<th>Nr.</th>
<th>Pica</th>
<th>Marc</th>
<th>Wert</th>
<th>Selektionskriterium</th>
<th>Auslieferung...</th>
<th>Kommentar</th>
</tr>
<tr>
<td colspan="7">Bestandsunabhängige Abzugskriterien</td>
</tr>
<tr>
<td>1</td>
<td>5056</td>
<td>084 $a[Wert] $2ssgn</td>
<td>2,1</td>
<td>SSG-Nummer</td>
<td>ohne Lokalsatz</td>
<td>Selektionskriterium im Titelsatz</td>
</tr>
<tr>
<td>2</td>
<td>0575</td>
<td>935 $a[Wert]</td>
<td>mkri</td>
<td>Abrufzeichen</td>
<td>ohne Lokalsatz</td>
<td>Selektionskriterium im Titelsatz</td>
</tr>
<tr>
<td>3</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>ILN 2075, ELN TUKRIM, Sigel 2619 <br>(== FID Kriminologie)</td>
<td>mit Lokalsatz</td>
<td>Gesamtbestand der ELN TUKRIM</td>
</tr>
<tr>
<td>4</td>
<td>0575</td>
<td>935 $a[Wert]</td>
<td>rexa</td>
<td>Abrufzeichen<br>Virtuelle Sammlung Rechtsextremismusforschung/Antisemitismus</td>
<td>mit Lokalsatz</td>
<td>Selektionskriterium im Titelsatz</td>
</tr>
<tr>
<td colspan="7">Bestandsabhängige Abzugskriterien</td>
</tr>
</tr>
<tr>
<td>4</td>
<td>8012</td>
<td>LOK $0935 $a[Wert]</td>
<td>krim</td>
<td>Abrufzeichen<br>ILN 2001, ELN TUUB, Sigel 21 <br>(== UB Tübingen)</td>
<td>mit Lokalsatz</td>
<td>Selektionskriterium im Lokalsatz</td>
</tr>
<tr>
<td>5</td>
<td>8012</td>
<td>LOK $0935 $a[Wert]</td>
<td>krij</td>
<td>Abrufzeichen<br>ILN 2002, ELN TUUBRC, Sigel 21/24  <br>(== Bibliothek des Juristischen Seminars, Tübingen)</td>
<td>mit Lokalsatz</td>
<td>Selektionskriterium im Lokalsatz</td>
</tr>
<tr>
<td>6</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>ILN 2002, ELN TUUBRE, Sigel 21/110  <br>(== Bibliothek des Institutes für Kriminologie, Tübingen)</td>
<td>mit Lokalsatz</td>
<td>Gesamtbestand des Instituts</td>
</tr>
<tr>
<td>7</td>
<td>0575</td>
<td>935 $a[Wert]</td>
<td>mkri</td>
<td>Abrufzeichen<br>ILN 2041, ELN FR085, Sigel Frei 85  <br>(== Bibliothek des Max-Planck-Institutes zur Erforschung von <br>Kriminalität, Sicherheit und Recht, Freiburg)</td>
<td>mit Lokalsatz</td>
<td>Selektionskriterium im Titelsatz</td>
</tr>
</table>

Bemerkung: auf die Abfrage des FID-Kennzeichens in Titeln der UB oder des Instituts für Kriminologie "FID-KRIM-DE-21" kann verzichtet werden, da immer auch ein lokales Abrufzeichen vorhanden ist oder es sich um Bestand von TUUBRE handelt.

Titel, die mit 935a "krex" markiert sind, werden ausgeschlossen.
