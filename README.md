# Die drei ??? - Hörspielquiz (technischer Pilot)

Statische, mobile Webseite für ein privates Hörspielquiz. Die Seite wird über GitHub Pages bereitgestellt. Es gibt keine Spotify-Automatisierung und keine verifizierten Spotify-Links.

## Folgendaten

Die Folgen stehen getrennt vom Programmcode in `episodes.json`. Jede Folge enthält:

- `episodeNumber` und `title`
- `originalReleaseYear` (Jahr oder `null`)
- `trackCount` (Zahl oder `null`)
- `tracks`: Liste mit `trackNumber` und `spotifyUrl` (Link oder `null`)
- `verification`: Prüfstatus für jedes Datenfeld

Fehlende Angaben sind `null` oder leere Listen und haben den Status „Noch nicht geprüft“. Die Titel wurden aus dem vorherigen Prototyp übernommen, sind aber ebenfalls noch nicht extern geprüft. Folge 1 hat laut Nutzerangabe 40 Tracks; bisher ist nur der bereitgestellte Link für Track 20 eingetragen. Es wurden keine weiteren Spotify-Links ergänzt oder erfunden.

Um weitere Folgen aufzunehmen, wird in `episodes.json` ein weiteres Objekt mit einer eindeutigen Folgennummer ergänzt. Die Oberfläche erzeugt die Auswahlliste anhand dieser Daten; es gibt keine feste Grenze von zwölf Folgen. Drei Ziffern in den QR-Adressen unterstützen Folgenummern bis 999. Die bestehenden Adressen `?folge=001` bis `?folge=012` bleiben gültig.

## Bedienung und Grenzen

- Der Spielmodus wird lokal im Browser gespeichert.
- Im Zufallsmodus kommen nur verlinkte Tracks mit einer Tracknummer größer als 1 und kleiner als `trackCount` infrage. Fehlt für die Folge ein geeigneter Link, erscheint eine verständliche Meldung.
- Der feste Modus wählt den mittleren Track (bei gerader Anzahl den unteren der beiden mittleren), der klassische Modus Track 1. Ist die Trackanzahl noch unbekannt, bleiben die bisherigen lokalen Test-Links für den festen und klassischen Modus nutzbar.
- Lokal gespeicherte Test-Links können im Zufallsmodus nur verwendet werden, wenn eine Trackanzahl bekannt ist und sie nachweislich zwischen Track 1 und dem letzten Track liegen.
- Folgentitel und Erscheinungsjahr werden vor dem Öffnen nicht angezeigt. Spotify kann den Track-Titel nach dem Öffnen selbst anzeigen.
- Die Seite öffnet den gewählten Spotify-Link, steuert aber weder Wiedergabeposition noch Abspielende.

Die Webseite benötigt `episodes.json` neben `index.html`. Wenn die Datendatei nicht erreichbar oder ungültig ist, wird eine Fehlermeldung angezeigt. Die Änderungen auf einem Vorschlagsbranch werden nicht auf GitHub Pages veröffentlicht; eine Veröffentlichung erfolgt erst nach dem Übernehmen in den konfigurierten Pages-Branch.
