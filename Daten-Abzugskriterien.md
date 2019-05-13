Die Daten von IxTheo, RelBib und KrimDok werden im SWB Verbund gehostet. Von dort werden sie abgezogen, um in die SOLR Indices eingespielt zu werden. Dabei werden unterschiedliche Abzugskriterien verwendet.

## Abzugskriterien IxTheo
* 5056 enthält 0 und/oder 1 und/oder 6,22 <br>
und Abrufzeichen mtex in Feld 0575 ist *nicht* vorhanden
* 0575 ist mit mteo belegt <br>
und Abrufzeichen mtex in Feld 0575 ist *nicht* vorhanden

Nach der Migration der Daten aus Innsbruck zusätzlich<br>
* 0575 ist mit BIIN, KALD oder GIRA belegt <br>
und Abrufzeichen mtex in Feld 0575 ist *nicht* vorhanden

Erklärung mtex: um (schon positiv selektierte) Titel dauerhaft vom IxTheo auszuschließen, wird in 0575 mtex gesetzt

### Abzugskriterien Bibelwissenschaften
Die Daten für die Bibelwissenschaften beruhen auf dem selben Datenabzug wie IxTheo. Dieser Datenabzug wird folgendermaßen selektiert, um möglichst nur bibelwissenschaftliche Titel anbieten zu können.
1. Abrufzeichen: BIIN
2. IxTheo-Klassen: H*
3. DDC Klassen: 22*
4. RVK Klassen: BC*
5. Basisklassifikation: 11.3* und/oder 11.4*
6. Titel, die mit einem Normsatz verknüpft sind, der die GND Systematik 3.2* enthält
7. SSG-Kennzeichen für den Alten Orient: 6.22

### Abzugskriterien Kirchenrecht
Die Daten für das Kirchenrecht beruhen auf dem selben Datenabzug wie IxTheo. Dieser Datenabzug wird folgendermaßen selektiert, um möglichst nur auf das Kirchenrecht bezogene wissenschaftliche Titel anbieten zu können.
1. Abrufzeichen: KALD
2. IxTheo-Klassen: S*
3. DDC Klassen: 262.91-262.94
4. DDC Klassen für Kirchenrecht anderer Konfessionen: 262.98*
5. RVK Klassen: BR*
6. Basisklassifikation: 86.97
7. Titel, die mit einem Normsatz verknüpft sind, der die GND Systematik 7.13 enthält


## Abzugskriterien RelBib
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


## Abzugskriterien KrimDok
* 5056 2,1                      == Titel mit SSG-Nummer 2,1 in Kategorie 5056 im Titelsatz
* 0575 mkri                     == Titel mit Abrufzeichen „mkri“ in Kategorie 0575 im Titelsatz 

ILN 1, ELN TUUB, Sigel 21       == Universitätsbibliothek Tübingen
* 8002 krim                     == Titel mit Abrufzeichen „krim“ in Kategorie 8002 im Lokalsatz 
 
ILN 2, ELN TUUBRC, Sigel 21/24  == Universität Tübingen, Juristisches Seminar
* 8002 krij                     == Titel mit Abrufzeichen „krij“ in Kategorie 8002 im Lokalsatz 
 
ILN 2, ELN TUUBRE, Sigel 21/110 == Universität Tübingen, Institut für Kriminologie
* Gesamtbestand des Instituts