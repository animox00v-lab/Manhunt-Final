# Manhunt

Fangspiel mit GPS für Freunde: Manhunt und Eisfangen. Läuft im Browser und lässt sich installieren.

## So spielt ihr
1. Einer tippt auf **Spiel hosten**, dreht die Spielzeit an der Eieruhr, legt das Spielfeld fest, stellt die Regeln ein und öffnet die Lobby.
2. Die anderen scannen den QR-Code mit der Handykamera oder geben den 6-stelligen Code ein.
3. Der Host startet. Mindestens 2 Personen (mit Schiri 3).

**Wichtig**
- Das Handy des Hosts ist der Server. Es bleibt an und die App offen. Lädt der Host neu oder schließt die App, ist die Runde weg.
- Alle brauchen Internet und Standort. GPS läuft nur bei eingeschaltetem Bildschirm, die App hält ihn wach.
- Die Handys verbinden sich direkt (WebRTC). Vermittelt wird über den kostenlosen Dienst von PeerJS, ohne Garantie. Klappt das Beitreten nicht, hilft oft ein Netzwechsel (Mobilfunk statt WLAN oder umgekehrt).
- Positionen gehen an das Host-Handy. Jeder bekommt nur, was er im Spiel sehen darf. Name und Foto sehen die Mitspieler.

## Testmodus (allein mit Bots)
Startbildschirm → Zahnrad oben rechts → **Testmodus**.

## Auf GitHub Pages stellen
1. Repository anlegen. Mit GitHub Free muss es **öffentlich** sein. Jeder mit dem Link kann die Seite öffnen.
2. Diese 6 Dateien in die oberste Ebene hochladen (vorhandene überschreiben): `index.html`, `config.js`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`. Der Rest ist Quellcode.
3. Settings → Pages → „Deploy from a branch“ → `main`, `/ (root)` → Save.
4. Den Link in Chrome öffnen, Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

War die alte Version schon installiert: App vom Startbildschirm entfernen und neu installieren, damit Name und Icon stimmen.

## Google Maps
Der Schlüssel steht in `config.js` und ist damit öffentlich. Andere können ihn kopieren. Ein „Maps Demo Key“ erlaubt 100 Aufrufe pro Tag und ist nur zum Testen gedacht. Hängt ein Rechnungskonto am Schlüssel, beschränke ihn in der Google-Konsole auf deine `github.io`-Adresse. Ohne gültigen Schlüssel erscheint eine Platzhalter-Karte.

## Entwickeln (am Computer)
    npm install
    npm test          # Regeln, Lasttest mit 100 Bots
    npm run check     # Typprüfung
    npm run build     # baut index.html neu
    npm i -D playwright && npx playwright install chromium && npm run e2e

`src/` Spielregeln, `web/` Oberfläche und Verbindung, `test/` Tests.

Enthält jsQR (Apache-2.0), qrcode-generator (MIT) und PeerJS (MIT).
