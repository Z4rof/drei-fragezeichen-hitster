# Die drei ??? - Hörspielquiz

Eine statische, mobiloptimierte Spielseite für ein privates Hörspielquiz. Sie läuft auf GitHub Pages und benötigt keine Spotify Web API, OAuth-Anmeldung, Developer-Zugangsdaten, Audio-Downloads oder Spotify-Wiedergabesteuerung.

## Folgendaten

Die Daten liegen getrennt vom JavaScript in `episodes.json`. Pro Folge werden Folgennummer, Titel, ursprüngliches Erscheinungsjahr, Spotify-Albumlink und Trackanzahl geführt. Nicht geprüfte Werte stehen als `null`; ihr Prüfstatus ist unter `verification` ausdrücklich angegeben. Spotify-Albumlinks werden nicht erfunden.

Folge 1 hat laut Nutzerangabe 40 Tracks. Ein zuvor bereitgestellter Link für Track 20 bleibt als ältere Zusatzinformation in der Datei erhalten, wird von der neuen Album-Auswahl aber nicht verwendet. Ein Spotify-Albumlink ist noch nicht geprüft. Für die übrigen Folgen sind Titel aus dem bisherigen Prototyp übernommen, aber noch nicht extern geprüft; Trackanzahl, Albumlink und Erscheinungsjahr sind ebenfalls noch offen.

## Spielablauf

- Kartenadressen `?folge=001` bis `?folge=200` werden unterstützt; bestehende Adressen bleiben unverändert.
- Beim Öffnen einer gültigen Folgenadresse lädt die Seite `episodes.json` und leitet direkt zum zugeordneten Spotify-Album weiter.
- Die Seite zeigt dabei keine Zwischenansicht mit Folgentitel oder Erscheinungsjahr. Falls der Browser die automatische Weiterleitung nicht abschließt, erscheint nach kurzer Zeit ein Button „Album in Spotify öffnen“ als manueller Rückfall.
- Der integrierte QR-Scanner bleibt verfügbar. Nach einem gültigen Scan wird die Kamera gestoppt und das zugehörige Album geöffnet.
- Fehlt ein Albumlink, ist er ungültig oder ist die Folge noch nicht in der Datendatei enthalten, erscheint eine verständliche Fehlermeldung statt einer Weiterleitung.
- Der Zufalls-Track-Workflow und die Spielmodi wurden aus dem normalen Ablauf entfernt. Es gibt keine Tracknummern-Auswahl und keine automatische Wiedergabesteuerung.

Die Seitenauswahl für die manuelle Nutzung enthält alle in `episodes.json` vorhandenen Folgen; für zusätzliche QR-Karten können weitere Folgenobjekte ergänzt werden.

## Lokal testen

Da die Seite `episodes.json` mit `fetch` lädt, sollte sie über einen Webserver und nicht direkt als `file://` geöffnet werden. Beispielsweise:

```sh
python3 -m http.server 8000
```

Danach `http://localhost:8000/?folge=001` im Browser aufrufen.

## QR-Karten mit der Webseite scannen

Auf „Karte scannen“ tippen, dann die Kameraberechtigung erteilen und den QR-Code vor die Rückkamera halten. Die Kamera wird erst durch diesen Button gestartet. Zulässig sind die Seitenadressen mit `?folge=001` bis `?folge=200`. Nach einem gültigen Scan stoppt der Scanner, gibt die Kamera frei und leitet zum Album weiter; ein ungültiger QR-Code wird gemeldet, während der Scanner weiterläuft. „Scanner schließen“, ein erfolgreicher Scan, das Verlassen der Seite oder das Wechseln in einen Hintergrund-Tab stoppt die Kamera.

Der Scanner verwendet die lokal mit GitHub Pages ausgelieferte Bibliothek [html5-qrcode 2.3.9](https://github.com/mebjas/html5-qrcode/tree/v2.3.9), lizenziert unter Apache-2.0. Es wird kein CDN und kein zusätzlicher Server benötigt. Die Bibliothek dokumentiert Safari auf iOS ab Version 15.1 sowie Android-Browserunterstützung. Kamera-Zugriff erfordert HTTPS (GitHub Pages erfüllt dies); Browser fragen beim ersten Start um Erlaubnis. Die normale Smartphone-Kamera bleibt unverändert nutzbar und kann die QR-Adresse direkt öffnen.

## Smartphone-Kompatibilität

Das Layout verwendet responsive Breiten, große Schaltflächen und gut sichtbare Tastaturfokusse. Der Scanner nutzt `html5-qrcode`, das Android-Browser und iOS Safari ab 15.1 dokumentiert. Das Öffnen des Spotify-Albums verwendet normale HTTPS-Navigation; Spotify beziehungsweise das Betriebssystem entscheidet, ob die Spotify-App oder der Web-Player geöffnet wird. Die Weiterleitungs- und Scannerlogik wurde im Desktop-Browser mit simulierten QR-Ergebnissen geprüft. Echte Android-/iPhone-Geräte und Kameras konnten in diesem Änderungslauf nicht getestet werden; vor dem Spielbetrieb sollte App-Übergabe und Kamerafreigabe auf den Zielgeräten geprüft werden.
