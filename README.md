# Die drei ??? - Hörspielquiz (technischer Pilot)

Statische, mobile Webseite für einen privaten Fan-Spielprototyp mit 12 Folgen. **Keine fertige Spotify-Automatisierung** und **keine verifizierten Spotify-Links** enthalten.

## Veröffentlichung über GitHub Pages
1. Auf GitHub unter dem Konto `Z4rof` ein öffentliches Repository `drei-fragezeichen-hitster` anlegen.
2. `index.html` in das Hauptverzeichnis des Repositories hochladen und committen.
3. Unter Settings > Pages die Quelle `Deploy from a branch`, Branch `main`, Ordner `/ (root)` wählen und speichern.
4. Nach Veröffentlichung: `https://z4rof.github.io/drei-fragezeichen-hitster/` öffnen.
5. Kartenlinks später als `https://z4rof.github.io/drei-fragezeichen-hitster/?folge=001` bis `?folge=012` kodieren. **Erst nach Live-Test drucken.**

## Bedienung
- Auf dem Smartphone Spielmodus auswählen. Die Einstellung wird lokal im Browser gespeichert.
- Im Testbereich eigene Spotify-Links zu den Teilen 1–5 einer Folge eintragen. Die Links bleiben nur auf diesem Gerät/Browser (localStorage).
- „Hörprobe auswählen“ wählt je nach Modus Teil 2, 3 oder 4 zufällig, Teil 3 fest oder Teil 1 klassisch. Nur bei hinterlegtem Link erscheint „In Spotify öffnen“.
- Die tatsächliche Teilanzahl variiert ggf. je Folge. Die Zuordnung ist ein **technisches Testmodell** und muss mit echten Spotify-Einträgen abgeglichen werden.

## Einschränkungen
- Spotify-Links werden noch nicht zentral verwaltet; lokale Eingaben sind auf anderen Geräten nicht verfügbar.
- Kein automatischer Zufalls-Zeitpunkt innerhalb eines Teils; keine automatische 30-Sekunden-Wiedergabe.
- Bei Öffnen in Spotify können Titel/Album sichtbar sein. Ein verdeckter Modus benötigt weitere Prüfung.
- Die Spotify Web API erfordert bei Wiedergabesteuerung Premium, Autorisierung und unterliegt Zugriffs-/Nutzungsbeschränkungen.
- Für die endgültigen Karten müssen stabile Live-URL und Spotify-Zuordnung getestet sein.
