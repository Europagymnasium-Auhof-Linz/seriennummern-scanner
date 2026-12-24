# seriennummern-scanner

Progressive Web App zum Erfassen von Seriennummern per Kamera (Barcode, QR-Code,
Lenovo- oder Medion-Kartonetikett) oder manueller Eingabe. Einträge werden
fortlaufend nummeriert, lokal im Browser gespeichert (localStorage) und können
als CSV exportiert werden.

## Automatische Erkennung

Es muss nichts eingestellt werden. Die App liest Code128-Barcodes und QR-Codes
und entscheidet selbst, was davon die Seriennummer ist:

| Code im Bild | Verhalten |
|---|---|
| Medion-Karton (Code128 mit der „S/N“, 8 Zeichen, z. B. `LADBN71E`) | wird sofort vorgeschlagen |
| Lenovo-Karton ((S)SN, SN.MO, MTM.SN, SN) | die 8-stellige Seriennummer wird herausgelöst und sofort vorgeschlagen; der ganze Barcode steht als Hinweis dabei |
| anderer Barcode oder QR-Code | wird erst nach 1,5 Sekunden ruhigem Halten vorgeschlagen, und nur wenn keine Seriennummer im Bild ist |
| MAC-Adresse (WMAC) | wird ignoriert |

Übernommen wird ein Code immer erst mit „Übernehmen“. Unter „Erweitert“ lässt
sich für andere Codes eine genaue Zeichenlänge verlangen. Dort stehen auch
Angaben zur verwendeten Kamera (Autofokus, Zoom), falls ein Handy nicht scharf
stellt.

Die Kamera zoomt 2-fach heran, wenn das Handy es unterstützt. Ein Abstand von
etwa 15–20 cm passt dann meist.

## Online nutzen

Die App ist über **GitHub Pages** veröffentlicht und unter dieser Adresse
erreichbar:

**https://europagymnasium-auhof-linz.github.io/seriennummern-scanner/**

Am Handy die Seite öffnen, die Kamera erlauben und die App über „Zum
Startbildschirm hinzufügen“ installieren. Nach dem ersten Aufruf funktioniert
sie auch offline. Die erfassten Seriennummern bleiben nur im Browser des
jeweiligen Geräts gespeichert und werden nicht an einen Server übertragen.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | gesamte App (Oberfläche + Logik) |
| `html5-qrcode.min.js` | Decoder für Browser ohne eingebaute Barcode-Erkennung (`BarcodeDetector`), z. B. iOS |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `manifest.webmanifest` | PWA-Manifest (installierbar am Startbildschirm) |
| `icon-192.png`, `icon-512.png` | App-Icons |
| `LICENSE` | Lizenz dieses Projekts (Apache 2.0) |
| `THIRD-PARTY-LICENSES.md`, `LICENSES/` | Lizenzhinweise für die mitgelieferte Fremdbibliothek |

## Lizenzen

Copyright 2026 Europagymnasium Auhof

Der Seriennummer-Scanner steht unter der **Apache License 2.0** (siehe
[`LICENSE`](LICENSE)). Man darf ihn frei nutzen, verändern und weitergeben,
auch an anderen Schulen. Dabei müssen der Lizenztext und die
Copyright-Hinweise erhalten bleiben. Die Software wird ohne Gewährleistung
bereitgestellt.

`html5-qrcode.min.js` stammt aus dem Projekt
[html5-qrcode](https://github.com/mebjas/html5-qrcode) und enthält
[ZXing-js](https://github.com/zxing-js/library). Beide stehen ebenfalls unter
der Apache License 2.0. Details stehen in
[`THIRD-PARTY-LICENSES.md`](THIRD-PARTY-LICENSES.md).

## Betrieb

GitHub Pages veröffentlicht den Branch `main` direkt. Jeder Push auf `main`
ist nach wenigen Minuten unter der Pages-Adresse online.

Nach Änderungen an den App-Dateien die Cache-Version in `sw.js`
(`const CACHE = "seriennr-scanner-vN"`) erhöhen, damit installierte Apps das
Update laden.

Für einen eigenen Server: Die Kamera und der Service Worker funktionieren nur
über **HTTPS** (oder `localhost`). Alle Dateien gemeinsam auf den Webserver
legen und `index.html` aufrufen.
