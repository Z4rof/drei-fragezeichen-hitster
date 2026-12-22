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

## QR-Karten mit der Webseite scannen

Auf „Karte scannen“ tippen, dann die Kameraberechtigung erteilen und den QR-Code vor die Rückkamera halten. Die Kamera wird erst durch diesen Button gestartet. Zulässig sind die bestehenden Seitenadressen mit `?folge=001` bis `?folge=150`. Nach einem gültigen Scan stoppt der Scanner, gibt die Kamera frei und wählt die Folge aus; ein ungültiger QR-Code wird gemeldet, während der Scanner weiterläuft. „Scanner schließen“, ein erfolgreicher Scan, das Verlassen der Seite oder das Wechseln in einen Hintergrund-Tab stoppt die Kamera.

Der Scanner verwendet die lokal mit GitHub Pages ausgelieferte Bibliothek [html5-qrcode 2.3.9](https://github.com/mebjas/html5-qrcode/tree/v2.3.9), lizenziert unter Apache-2.0. Es wird kein CDN und kein zusätzlicher Server benötigt. Die Bibliothek dokumentiert Safari auf iOS ab Version 15.1 sowie Android-Browserunterstützung. Kamera-Zugriff erfordert HTTPS (GitHub Pages erfüllt dies); Browser fragen beim ersten Start um Erlaubnis. Die normale Smartphone-Kamera bleibt unverändert nutzbar und kann die QR-Adresse direkt öffnen.

## Smartphone-Kompatibilität

Das Layout verwendet responsive Breiten, große Auswahlfelder und Schaltflächen sowie gut sichtbare Tastaturfokusse. Die Bibliothek dokumentiert Android-Browser und iOS Safari ab 15.1. Die Seitenlogik wurde in einem Desktop-Browser mit simulierten QR-Ergebnissen geprüft; ein echtes Android-/iPhone-Gerät mit Kamera wurde in diesem Änderungslauf nicht getestet. Vor dem Spielen sollte die Kamerafreigabe und App-Übergabe daher auf den Zielgeräten praktisch geprüft werden. Spotify entscheidet, ob die App oder der Web-Player geöffnet wird.
