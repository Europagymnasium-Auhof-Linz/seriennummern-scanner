# seriennummern-scanner

Progressive Web App zum Erfassen von Seriennummern per Kamera (Barcode, QR-Code,
Lenovo- oder Medion-Kartonetikett) oder manueller Eingabe. Einträge werden
fortlaufend nummeriert, lokal im Browser gespeichert (localStorage) und können
als CSV exportiert werden.

## Scan-Modi

| Modus | Liest | Ergebnis |
|---|---|---|
| Barcode | Code128 | der Inhalt des Barcodes, optional mit Längen-Filter |
| QR-Code | QR | der Inhalt des QR-Codes, optional mit Längen-Filter |
| Lenovo-SN | alle Barcodes des Lenovo-Kartonetiketts ((S)SN, SN.MO, MTM.SN, SN) | die 8-stellige Seriennummer; WMAC u. a. werden ignoriert |
| Medion-SN | den Code128 unter „S/N“ auf dem Medion-Karton (z. B. Modell E126_IDN126) | die 8-stellige Seriennummer, z. B. `LADBN71E`; andere Codes werden ignoriert |

Im Medion-Modus zoomt die Kamera 2-fach heran, wenn das Handy es unterstützt
(Android/Chrome; bei iPhones meist nicht). Der Barcode ist nur rund 2,5 cm
breit. Mit Zoom reicht ein Abstand von 15–20 cm, in dem die Kamera noch scharf
stellt.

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
| `html5-qrcode.min.js` | Scan-Bibliothek (Fallback, wenn der Browser keinen `BarcodeDetector` hat, z. B. iOS) |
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
