Notwendige Konkordanzen:
https://github.com/ubtue/ub_tools/tree/master/cpp/data/bibleRef

Im Einzelnen:
1. [bible_aliases.map](https://github.com/ubtue/ub_tools/blob/master/cpp/data/bibleRef/bible_aliases.map)
2. [books_of_the_bible_to_canonical_form.map](https://github.com/ubtue/ub_tools/blob/master/cpp/data/bibleRef/books_of_the_bible_to_canonical_form.map)
3. [books_of_the_bible_to_code.map](https://github.com/ubtue/ub_tools/blob/master/cpp/data/bibleRef/books_of_the_bible_to_code.map)<br>
Jedes Buch wird einer eindeutigen, zweistelligen Zahl zugeordnet. Die Zahlen werden in der Datei books_of_the_bible_to_canonical_form.map auf die verschiedenen Abkürzungen der Bibelbücher referenziert.
4. [pericopes_to_codes.map](https://github.com/ubtue/ub_tools/blob/master/cpp/data/bibleRef/pericopes_to_codes.map)<br>
Manche Perikopen haben eine sprechende Bezeichnung (z.B. vaterunser). Diese werden auf die entsprechenden Bibelstellen Codes gemappt. Auf diese Weise kann man im Modus der Bibelstellensuche Perikopen, die bei den Synoptikern vorkommen, auf einmal suchen (salbung in bethanien).
5. [SolrDefault.php](https://github.com/ubtue/tuefind/blob/master/module/IxTheo/src/IxTheo/RecordDriver/SolrDefault.php#L191)<br>
Anzeige der Bibelstellen (immer auf Englisch) in der Kurztitelanzeige. Dadurch kann der Nutzer die Relevanz-Sortierung nachvollziehen und bewerten.