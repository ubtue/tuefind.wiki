Notwendige Konkordanzen:
https://github.com/ubtue/ub_tools/tree/master/cpp/data/bibleRef

Im Einzelnen:
1. [bible_aliases.map](https://github.com/ubtue/ub_tools/blob/master/cpp/data/bibleRef/bible_aliases.map)<br>
Spezielle Mappings für die Handhabung der außerbiblischen Esra-Schriften: 4 Esra, 5 Esra und 6 Esra.<br>
Siehe: [Thomas Hieke, Esra-Schriften, außerbiblische (AT)](https://www.bibelwissenschaft.de/wibilex/das-bibellexikon/lexikon/sachwort/anzeigen/details/esra-schriften-ausserbiblische-at/ch/fbb21326b293eea326603d106053baf1/)
2. [books_of_the_bible_to_canonical_form.map](https://github.com/ubtue/ub_tools/blob/master/cpp/data/bibleRef/books_of_the_bible_to_canonical_form.map)<br>
Zuordnung der Abkürzungen und Bibelbuchnamen, mit denen in der Bibelstellensuche gesucht werden kann, auf die in der Datei books_of_the_bible_to_code.map definierten eindeutigen Bibelbuch-Bezeichnungen.
3. [books_of_the_bible_to_code.map](https://github.com/ubtue/ub_tools/blob/master/cpp/data/bibleRef/books_of_the_bible_to_code.map)<br>
Zuordnung einer eindeutigen Bibelbuch-Bezeichnung (string) zu einer eindeutigen, zweistelligen Zahl (number).
4. [pericopes_to_codes.map](https://github.com/ubtue/ub_tools/blob/master/cpp/data/bibleRef/pericopes_to_codes.map)<br>
Manche Perikopen haben eine sprechende Bezeichnung (z.B. vaterunser). Diese werden auf die entsprechenden Bibelstellen Codes gemappt. Auf diese Weise kann man im Modus der Bibelstellensuche auch mit den sprechenden Bezeichnungen suchen. Das ist vor allem vorteilhaft bei Perikopen, die bei den Synoptikern vorkommen; diese können so in einer Suche gefunden werden (salbung in bethanien).<br>
Beispiel: [Suche nach "Verklärung Christi"](https://www.ixtheo.de/Search/Results?lookfor=verkl%C3%A4rung+christi&type=BibleRangeSearch&botprotect=)

Innerhalb von VuFind:
1. [SolrDefault.php](https://github.com/ubtue/tuefind/blob/master/module/IxTheo/src/IxTheo/RecordDriver/SolrDefault.php#L191)<br>
Anzeige der Bibelstellen (immer auf Englisch) in der Kurztitelanzeige. Dadurch kann der Nutzer die Relevanz-Sortierung nachvollziehen und bewerten.<br>
Hinweis: Die Liste wird derzeit aus dem Code ausgelagert und in [INI-Dateien](https://github.com/ubtue/tuefind/tree/master/local/tuefind/languages/BibleChapters) verschoben, damit die angezeigten Bibelstellen potenziell übersetzt werden können.

