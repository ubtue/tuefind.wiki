# Bibelstellensuche

## Eingabe des Queries

Wenn ein User eine Anfrage startet, wird diese von VuFind verarbeitet. Dabei wird mit Hilfe eines `QueryBuilder`s ein `Query` generiert, die diese Anfrage für Solr beschreibt. Wegen der speziellen Behandlung der Bibelstellen wird bei ixTheo ein eigener `IxTheoQueryBuilder` genutzt, der die Anfrage als Bibelstelle zu interpretieren versucht und gegebenenfalls eine Bibelstellensuche anwirft:

>       $VUFIND_HOME/module/ixTheo/src/ixTheo/Search/Backend/Solr/IxTheoQueryBuilder.php

## Verarbeitung in Solr

Die Anpassungen finden in Java statt. Hier die Klassen von `de.uni_tuebingen.ub.ixTheo` und ihre Verwendungszweck beschrieben:

### BibleRangeParserPlugin

Dies ist der Einstiegspunkt von Solr. Dieses Plugin erstellt den `BibleRangeParser` und hat sonst keine weitere Funktion.

### BibleRangeParser

Der Parser nimmt eine Anfrage des Users entgegen und generiert einen neuen Query. Diese Query besteht aus einer Lucene-`Query`, die in einer `BibleRangeQuery` geschachtelt wird, damit diese den Lucene-`Query` scoren kann. Die `BibleRangeQuery` wird dann mit einem `FilterQuery` anhand eines `BibleRangeFilters` gefiltert.

### BibleRangeQuery

Diese Klasse erstellt den `BibleRangeScoreProvider` und hat sonst keine weitere Funktion.

### BibleRangeScoreProvider

Um Ergebnisse einer Suche zu ordnen wird jedem Ergebniss ein Zahlenwert zugewiesen. Dies passiert in dieser Klasse. Dabei wird die Summe der minimalen Abstände der Eingabe-Ranges zu den Ranges eines Ergebnisses genutzt.

### BibleRangeFilter

Mit diesem Filter werden alle Ergebnisse verworfen, welche zu keine Bibelstelle oder zu einer Bibelstelle, die nicht angefragt wurde, gehören. 

### Range

Die `Range`-Klasse beschreibt einen Bereich.

- `int getDistance(Range)` errechnet einen Zahlenwert, der den 'Abstand' beschreibt, wenn die beiden Bereiche überlappen. Sonst wird `Range.OUT_OF_RANGE` zurückgegeben.
- `int getMinimumDistance(Range[])` errechnet den 'Abstand' zu den gegebenen Bereichen und gibt den kleinesten 'Abstand' zurück.
- `boolean intersects(Range)` gibt an, ob sich die Bereiche überlappen.
- `static int getDistance(Range[], Range[])` berechnet die Summe der kleinsten Distanzen.
- `static boolean doAllSourceRangesIntersectsSomeTargetRanges(Range[], Range[])` prüft ob sich jeder Bereich des ersten Arguments mindestens mit einem Bereich des zweiten Arguments schneidet.

### BibleRange

Ist auch eine `Range`, die Zusatzfunktionen für die Bibelstellensuche bereit hält, da diese nur `String`s als Eingaben hat.

- `Range(String)` erzeugt einen Bereich durch das Interpretieren des `String`s. Der String muss aus 15 Zeichen bestehen, wobei die ersten sieben Zeichen die untere Schranke und die letzten sieben Zeichen die obere Schranke darstellen. Das Zeichen in der Mitte wird zur Lesebarkeit als Trennzeichen beliebig gefüllt.
- `Range[] getRanges(String[])` erzeugt aus jedem `String` ein `Range`. Dabei muss der `String` das beim Konstruktur beschriebene Format haben.
- `Range[] getRanges(String, String)` Das erste Argument ist ein Text, in dem Bereiche kodiert und mit einem Trennzeichen getrennt sind. Dieses Trennzeichen wird im zweiten Argument angegeben.



## Statistik
### Anzahl von Sucherergebnissen für jedes Bibelbuch

    cd /var/lib/tuelib/bibleRef

    tmpFile=$(mktemp)
    codeFile=$(mktemp)
    nameFile=$(mktemp)

    # Get all book names
    cat books_of_the_bible_to_code.map | awk -F"=" '{printf $ 1"\n"}' > $nameFile

    # For each book name: generate the bible ranges
    for i in $(cat $nameFile); do 
        printf '{\!bibleRangeParser}' | sed 's/\\!/!/g'; 
        bib_ref_to_codes_tool $i books_of_the_bible_to_code.map books_of_the_bible_to_canonical_form. map pericopes_to_codes.map ; 
    done > $codeFile

    # For each bible range: perform a search and get the number of results 
    for i in $(cat $codeFile); do 
        wget -q -O- "ptah.ub.uni-tuebingen.de:8080/solr/biblio/select?q=$i&wt=xml&indent=true" | grep numFound | awk -F'"' '{printf $4 "\n"}'; 
    done > $tmpFile

    # Concatenate the book names and the number of results, ordered by book name
    paste -d"\t" $nameFile $tmpFile | sort | awk '{ print $2 " " $1}' | sed 's/ /\t/g' > results
    rm $tmpFile $nameFile $codeFile
    cat results