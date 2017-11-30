Die Daten von IxTheo, RelBib und KrimDok werden im SWB Verbund gehostet. Von dort werden sie abgezogen, um in die SOLR Indices eingespielt zu werden. Dabei werden unterschiedliche Abzugskriterien verwendet.

### Abzugskriterien IxTheo
* 0575 mteo                     == Titel mit Abrufzeichen „mteo“ in Kategorie 0575 im Titelsatz 
* 5056 0; 1                     == Titel mit SSG-Nummer 0 und 1 in Kategorie 5056 im Titelsatz

Um (selektierte) Titel dauerhaft vom IxTheo auszuschließen, wird in 0575 mtex gesetzt

### Abzugskriterien RelBib


### Abzugskriterien KrimDok
* 5056 2,1                      == Titel mit SSG-Nummer 2,1 in Kategorie 5056 im Titelsatz
* 0575 mkri                     == Titel mit Abrufzeichen „mkri“ in Kategorie 0575 im Titelsatz 

ILN 1, ELN TUUB, Sigel 21       == Universitätsbibliothek Tübingen
* 8002 krim                     == Titel mit Abrufzeichen „krim“ in Kategorie 8002 im Lokalsatz 
 
ILN 2, ELN TUUBRC, Sigel 21/24  == Universität Tübingen, Juristisches Seminar
* 8002 krij                     == Titel mit Abrufzeichen „krij“ in Kategorie 8002 im Lokalsatz 
 
ILN 2, ELN TUUBRE, Sigel 21/110 == Universität Tübingen, Institut für Kriminologie
* Gesamtbestand des Instituts