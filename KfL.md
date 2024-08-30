Diese Seite dient der Dokumentation der Prozesse rund um das [Kompetenzzentrum für Lizensierung (KfL)](https://www.fid-lizenzen.de).

## Grundprinzip
Das KfL stellt Zugänge für freigeschaltete Lizenzen über einen Reverse Proxy zur Verfügung, siehe [HAN-Server](https://www.hh-han.com).

## Zugangsbeschränkung
Speziell für die Tübinger FIDs gilt, dass die Authentifizierung direkt über das TueFind-Benutzerkonto erfolgt. Hierfür wurden verschiedene Anpassungen durchgeführt. Ein separater Login auf der KfL-Seite ist dadurch nicht mehr notwendig. Bei Zugriffen übergibt TueFind eine anonymisierte Benutzer-ID an den HAN-Server, über den im Zweifelsfall (auf manuelle Anfrage des KfL mit Angabe der Guid) auf unserer Seite ein Benutzer zugeordnet und im Bedarfsfall für den Zugriff gesperrt werden kann (erfolgt direkt in der DB über user.tuefind_license_access_locked = 1). Dem Benutzer wird dann der Zugriff verweigert und es wird eine entsprechende Fehlermeldung angezeigt.

## Notwendige Informationen für TueFind
### Konfiguration
Eine Lizenz kann entweder für einen einzelnen Titel (z.B. einzelnes E-Book) oder auch für mehrere Titel (z.B. E-Book-Paket) gültig sein. Die Lizenz muss vorab durch das KfL manuell im HAN-Server freigeschaltet werden. Wir benötigen pro Lizenz 2 Informationen':
* Lizenz-ID, z.B. "rx-hdr"
* Entitlement (geheimer Lizenzschlüssel). Kann beliebig lang sein z.B. "123456789123456789"
* (Außerdem haben wir vom KfL bereits einen Encryption Key erhalten. Dieser gilt übergreifend für alle Lizenzen, muss also nicht pro Lizenz neu angefordert werden.)

Da Entitlement + Encryption Key geheim sind, sind diese nicht auf GitHub zu finden. Sie liegen direkt auf den entsprechenden Servern im local_overrides-Verzeichnis. Die entsprechende Datei wird je nach System in der entsprechenden config/vufind/tuefind.ini eingebunden.

### Metadaten
| PICA  | MARC21 | Beschreibung | Beispiel |
| ------------- | ------------- | ------------- | ------------- |
| ? | LOK 85640 | Link auf den HAN-Server inkl. Lizenz-ID. Notwendig für die Zuordnung, welche Lizenz für den Zugriff auf diesen Titel verwendet wird.  | http://proxy.fid-lizenzen.de/han/rx-hdr/ |
| ? |   | | |

## Besonderheiten der FID-Systeme
### IxTheo
Lizenz-Präfix: Noch nicht definiert 

Für IxTheo wurde der Prozess noch nicht aufgesetzt.

### RelBib
Lizenz-Präfix: "rx-"

Für RelBib ist die Lizenz bereits für das Handbuch der Religionen aktiv:
https://relbib.de/Record/1677766123

Es waren bereits weitere Lizenzen für E-Book-Pakete im Gespräch, wobei die Lizenzverhandlungen aktuell noch andauern.

### KrimDok
Lizenz-Präfix: "kx-"

Für KrimDok werden die Prozesse derzeit noch aufgesetzt. Kandidaten hierfür sind E-Book-Pakete von Nomos (Strafrecht und Kriminologie) sowie von Duncker & Humbloth. Die Vorgehensweise unterscheidet sich von RelBib, da bei KrimDok primär Backlist-Titel eine Rolle spielen. 