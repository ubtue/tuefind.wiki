## Allgemein
* Neuzugänge
* Vorhandensein aller Facetten
* Funktionieren aller Facetten

## Suche
* Trefferzahlen konsistent? nachvollziehbar?
* Sortierung der Treffer korrekt? (Vergleich "Suche" und "Browsen")
* Funktionieren die Spezialsuchen? (Zeitsuche, Bibelstellensuche, Canon-Suche)
* Volltextsuche: Werden treffer gefunden? Werden auch Snippets angezeigt?

## Filter
* Medientyp
* Medienart
* Sprache
* Klassifikation
* DDC Klassifikation
* Thema (SW)
* Genre (SW)
* Zeit (SW)
* Region (SW)
* Verfasser
* Verlag

## Browsing
* Thema browsen
* Katalog browsen
* Alphabetisch browsen

## Volltitelanzeige
* Klappt Navigation zwischen einzelnen Elementen?
### Monographien
* Funktioniert die Verfügbarkeitsprüfung?
### Zeitschriften - Gesamtaufnahme
### Zeitschriften-Artikel
* Funktioniert die Verfügbarkeitsprüfung?

## Nutzungsmöglichkeit
* Volltextzugriff bei ‚open access‘ – ok?
* Volltextzugriff bei lizenzierten Angeboten:
  * Funktioniert die Bestellung über SUBITO?
  * Funktioniert die Bestellung über TAD?
  * Auslösen einer Bestellung, wenn Buch über Fernleihe nicht erhältlich (PDA Funktion)
  * KfL-bezogene Lizenzzugriffe (sollten auch auf Testsystem funktionieren! DACH-Einschränkung speziell für KrimDok testen)


## Personenseiten
* Grundlegende Funktionalitäten ähnlich wie bei Titeln (Kurzanzeige, Vollanzeige, Facetten usw.)
* Bildanzeige (Wikidata)
* Neueste Titel von/über
* Verbundene Autoren
* Charts (Häufige Schlagwörter, Veröffentlichungen)
* Externe Ressourcen (via Findbuch-API)

## Feedback + Formulare
* Funktioniert die Feedback-Funktion?
* Funktioniert der Anschaffungsvorschlag?
* Kommen gemeldete Titel richtig in Meistertask an? (pica_template_generator)

## Personalisierte Services
* Anlegen eines Konto mit Passwort
* Passwort zurücksetzen
* Abonnieren von Zss und Reihen (Alerting)
* Zitieren
* per Email versenden
* Favoriten
* Exportmöglichkeiten
* Zugriff auf Autor*innen-ID beantragen
* Zweitveröffentlichungsservice (Upload, Übersichten, Statistiken, etc.)
* Melden nichtverzeichneter Publikationen

## Ihr Konto
* Favoritenliste
* Abo-Liste (Meine Alerts)
* RSS-Liste (Meine Feeds)
* Gespeicherte Suchen
* Meine Publikationen

## Piwik/Matomo
* Snippet richtig eingebunden?
* Verweis auf korrekte Site-ID?

## Sonstiges
* Quicklinks
* Barrierefreiheit / BITV
* Responsiveness (Anzeige auf mobilen Endgeräten bzw bei geringer Auflösung)
* Security
  * Speziell Clickjacking, X-Frame-Options header
* Zitierstile, Exporte

## Versionsspezifisch
Hinweis: Diese Liste ist nur ein Auszug. Für Vollständigkeit, siehe [VuFind® Change Log](https://vufind.org/wiki/changelog). 
* 6.1
  * wird die DOI mit exportiert? (Add DOI to RIS export)
* 7.0
  * Sehr viele Code-Änderungen (Laminas-Framework) => bitte gründlich testen!
  * Image Captcha noch vorhanden an selben Stellen wie vorher? (+ pro instanz richtig übersetzt, Image richtig dargestellt?)
  * Funktionieren die Feedbackformulare? (auch Anschaffungsvorschlag => Korrekter Mailversand etc.)
  * Volltitelanzeige: Werden ISBN, ISSN, DOI richtig angezeigt? (geänderter Mechanismus)
  * Werden modale Dialoge richtig angezeigt?
  * Werden breadcrumbs richtig angezeigt?
  * Sind die Footer noch korrekt?
  * Wird die Sidebar richtig angezeigt? (Facetten etc, auch bei geringerer Auflösung für z.B. mobile Endgeräte)
  * Alte Shortlinks noch gültig? Werden neue nach wie vor als base62 ausgeliefert?
  * Alte themes für krimdok+relbib wurden aus der Versionierung entfernt. Gibt es irgendwo fehlende Texte die per symlink eingebunden waren?
* 7.1
  * Record Versions (FRBR)
* 8.0
  * Allgemein:
    * Komplette Überarbeitung der Anzeige von MARC-Daten
    * Solr 8, Search-Service Überarbeitung
        * Sortierung, insb. Bereichssuchen wie z.B. Bibelstellen/Kanones
    * Einbindung von JavaScript-Dateien und -Übersetzungen
    * Template-Verwaltung/Pfade
    * (DDC 23)
    * (css Builder => npm bzw. grunt)
  * Piwik 3 => Matomo 4
  * Sitemaps (alternative Sprachen)
  * Feedbackformulare
* 8.1
  * E-Mail Verifikation (beim Anlegen von neuen + einloggen mit bestehendem Benutzerkonto)
* 9.0
  * Cookie Consent Popup
* 9.1
  * (Hauptsächlich technische Änderungen, insb. neue Solr/SolrMarc-Version)
* 10.0
  * Facetten: In einigen Facetten steht unter "mehr" jetzt auch ein "Filter" zur Verfügung (Abhängig vom Typ der Facette)
  * Explain: Im Suchergebnis wird für jeden Treffer ein Score angezeigt => es kann eine Erläuterung bezüglich der Solr-Felder angezeigt werden (wird vorauss. nur auf dem Testserver für interne Diagnosezwecke aktiviert, und auch nicht in allen Instanzen, also definitiv nicht auf dem Liveserver)
  * Mehrere Softwareteile wurden technisch überarbeitet, sieht ggf gleich aus aber bitte intensiv testen
    * Suchergebnisse werden dynamisch mittels AJAX nachgeladen (z.B. beim Wechsel der Ergebnisseite)
    * Spellchecker + Autocomplete
    * Sämtliche Datenbankzugriffe (insb. im Bezug auf das Benutzerkonto, Favoritenlisten, gespeicherte Suchen, und so weiter)
    * Darstellung des Menüs im Benutzerkonto
    * Virtuelles Keyboard
    * FRBR-Funktionalität (Ermittlung / Anzeige unterschiedlicher Versionen des gleichen Datensatzes)
    * Neuzugänge
    * u.v.m.
* 10.2
  * Neue Solr-Version: 9.8.1 (sämtliche Suchen etc. sind betroffen)
  * Allgemeine flächendeckende Änderungen an Templates (Vorbereitung der Bootstrap5-Migration in 11.0)
* 11.0
  * Bootstrap5 Oberfläche komplett (Layout, am Besten mit verschiedenen Browsern testen + Responsive)
  * Collapse & Expand
  * CMS
  * Formular Persistente Links (nur IxTheo)
  * (weitere)
* [11.1](https://vufind.org/wiki/changelog#release_1110_-_20_jul_2026)
  * Cookie Consent Feature has been significantly rewritten
  * Email Login / Verification (all Email related functionality in general: e.g. use Code instead of Hyperlink when generating new user account)
  * Navigation Helper Plugins have been rewritten (menu when logged in)
  * Autocomplete-related changes
  * (All JavaScript Tooling)