# Die drei ??? - Hörspielquiz

Eine statische, mobiloptimierte Spielseite für ein privates Hörspielquiz. Sie läuft auf GitHub Pages und benötigt keine Spotify Web API, OAuth-Anmeldung, Developer-Zugangsdaten, Audio-Downloads oder automatische Wiedergabesteuerung.

## Folgendaten

Die Daten liegen getrennt vom JavaScript in `episodes.json`. Pro Folge werden Folgennummer, Titel, ursprüngliches Erscheinungsjahr, Spotify-Albumlink und Trackanzahl geführt. Nicht geprüfte Werte stehen als `null`; ihr Prüfstatus ist unter `verification` ausdrücklich angegeben. Spotify-Albumlinks werden nicht erfunden.

Folge 1 hat laut Nutzerangabe 40 Tracks. Ein zuvor bereitgestellter Link für Track 20 bleibt als ältere Zusatzinformation in der Datei erhalten, wird von der neuen Album-Auswahl aber nicht verwendet. Ein Spotify-Albumlink ist noch nicht geprüft. Für die übrigen Folgen sind Titel aus dem bisherigen Prototyp übernommen, aber noch nicht extern geprüft; Trackanzahl, Albumlink und Erscheinungsjahr sind ebenfalls noch offen.

## Spielablauf und Modi

- Die Karten-URL `?folge=001` wählt Folge 1. Die bisherigen QR-Code-Adressen bleiben unverändert.
- Zufallsmodus: wählt eine Tracknummer von 2 bis `N−1`; Track 1 und Track N sind ausgeschlossen. Bei weniger als drei Tracks ist keine Auswahl möglich.
- Fester Modus: wählt bei gerader Trackzahl den unteren mittleren Track (`ceil(N / 2)`).
- Klassischer Modus: wählt Track 1.
- Modusänderungen werden lokal im Browser gespeichert.
- Die Seite zeigt Folge und ausgewählte Tracknummer, aber weder Folgentitel noch Erscheinungsjahr. Ein Button öffnet das zugeordnete Album in Spotify. Spotify startet dabei nicht automatisch bei der ausgewählten Tracknummer.
- Fehlt die Trackanzahl oder der Albumlink, beziehungsweise ist der Albumlink ungültig, erscheint eine verständliche Meldung. Die Tracknummer wird nicht mit einer erfundenen Albumadresse kombiniert.

Die Anzahl der Tracks ist pro Folge unterschiedlich und wird durch `trackCount` festgelegt. Die Webseite enthält keine feste Obergrenze von zwölf Folgen; für weitere QR-Karten können neue Folgenobjekte ergänzt werden.

## Lokal testen

Da die Seite `episodes.json` mit `fetch` lädt, sollte sie über einen Webserver und nicht direkt als `file://` geöffnet werden. Beispielsweise:

```sh
python3 -m http.server 8000
```

Danach `http://localhost:8000/?folge=001` im Browser aufrufen.

## Smartphone-Kompatibilität

Das Layout verwendet responsive Breiten, große Auswahlfelder und Schaltflächen sowie gut sichtbare Tastaturfokusse. Es ist für Android-Browser und spätere Tests auf iPhone/Safari ausgelegt. Das Öffnen eines Albumlinks über HTTPS nutzt den normalen Browser-/Spotify-App-Linkmechanismus; App-Übergabe und tatsächliche Bedienung sollten auf den jeweiligen Geräten praktisch getestet werden. Spotify entscheidet, ob die App oder der Web-Player geöffnet wird.
