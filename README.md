# Die drei ??? - Hörspielquiz (technischer Pilot)

Statische, mobile Webseite für ein privates Hörspielquiz. Die Seite wird über GitHub Pages bereitgestellt. Es gibt keine Spotify-Automatisierung und keine verifizierten Spotify-Links.

## Folgendaten

Die Folgen stehen getrennt vom Programmcode in `episodes.json`. Jede Folge enthält:

- `episodeNumber` und `title`
- `originalReleaseYear` (Jahr oder `null`)
- `spotifyParts`: Liste von Teilen mit `partNumber` und `url`
- `actualPartCount` (Zahl oder `null`)
- `randomEligibleParts`: Liste der Teilnummern, die für Zufallsauswahl geeignet sind
- `verification`: Prüfstatus für jedes Datenfeld

Fehlende Angaben sind `null` oder leere Listen und haben den Status „Noch nicht geprüft“. Die Titel wurden aus dem vorherigen Prototyp übernommen, sind aber ebenfalls noch nicht extern geprüft. Spotify-Links werden nicht erfunden oder vorausgefüllt.

Um weitere Folgen aufzunehmen, wird in `episodes.json` ein weiteres Objekt mit einer eindeutigen Folgennummer ergänzt. Die Oberfläche erzeugt die Auswahlliste anhand dieser Daten; es gibt keine feste Grenze von zwölf Folgen. Drei Ziffern in den QR-Adressen unterstützen Folgenummern bis 999. Die bestehenden Adressen `?folge=001` bis `?folge=012` bleiben gültig.

## Bedienung und Grenzen

- Der Spielmodus wird lokal im Browser gespeichert.
- Der Testbereich speichert manuell eingegebene Spotify-Links weiterhin nur im aktuellen Browser (`localStorage`).
- Die Spielmodi verwenden vorläufig weiterhin das bisherige Testmodell: zufällig Teil 2–4, fest Teil 3, klassisch Teil 1. Diese Auswahl ist nicht aus den ungeprüften Folgendaten abgeleitet und muss angepasst werden, sobald tatsächliche Teilzahlen und geeignete Teile verifiziert sind.
- Ein Spotify-Link öffnet Spotify; die Seite steuert weder Wiedergabeposition noch Abspielende.
- Beim Öffnen in Spotify können Titel oder Album sichtbar sein. Ein verdeckter Modus benötigt weitere Prüfung.

Die Webseite benötigt `episodes.json` neben `index.html`. Wenn die Datendatei nicht erreichbar oder ungültig ist, wird eine Fehlermeldung angezeigt. Die Änderungen auf einem Vorschlagsbranch werden nicht auf GitHub Pages veröffentlicht; eine Veröffentlichung erfolgt erst nach dem Übernehmen in den konfigurierten Pages-Branch.
