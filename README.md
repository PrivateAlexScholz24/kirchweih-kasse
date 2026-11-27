# Kirchweih-Kasse – Anleitung

Web-App (PWA) zum Zusammenrechnen von Bestellungen. Läuft auf iPhone und Android, ohne App Store, nach dem ersten Öffnen auch **komplett offline**. Es werden keine Daten verschickt – alles wird nur auf dem jeweiligen Handy gerechnet.

## Inhalt des Ordners

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App inkl. Speisekarte und Preise |
| `manifest.webmanifest` | Name, Icon und Farben für den Home-Bildschirm |
| `sw.js` | Offline-Speicher (Service Worker) |
| `icons/` | App-Icons |

---

## Teil 1 – Einmalig: App online stellen (am PC, ca. 10 Minuten)

Damit die App auf iPhones installierbar und offline nutzbar ist, muss sie einmal über eine **HTTPS-Adresse** erreichbar sein. Kostenlos geht das mit GitHub Pages.

1. Auf **github.com** ein kostenloses Konto anlegen (falls noch keins vorhanden).
2. Oben rechts **+ → New repository**.
   - Name z. B. `kirchweih-kasse`
   - **Public** auswählen (GitHub Pages ist für private Repos kostenpflichtig; die Seite enthält nur die öffentliche Speisekarte).
   - **Create repository**.
3. Auf der leeren Repo-Seite auf **„uploading an existing file“** klicken.
4. Den **Inhalt** des Ordners `kasse` (also `index.html`, `manifest.webmanifest`, `sw.js` und den Ordner `icons`) ins Browserfenster ziehen → **Commit changes**.
   - Wichtig: `index.html` muss direkt im Hauptverzeichnis liegen, nicht in einem Unterordner.
5. Im Repo: **Settings → Pages**.
   - *Source*: **Deploy from a branch**
   - *Branch*: **main**, Ordner **/ (root)** → **Save**
6. 1–2 Minuten warten, Seite neu laden. Oben erscheint die Adresse, z. B.
   `https://DEINNAME.github.io/kirchweih-kasse/`

Diese Adresse ist der Link für alle Bedienungen.

> **Alternative ohne GitHub:** app.netlify.com/drop öffnen und den Ordner `kasse` per Drag & Drop hineinziehen. Man bekommt sofort eine HTTPS-Adresse. Für dauerhaften Betrieb ein kostenloses Netlify-Konto anlegen, sonst läuft die Seite nach einiger Zeit ab.

### QR-Code für die Bedienungen erstellen

1. Die App-Adresse am PC in **Google Chrome** öffnen.
2. Rechtsklick auf die Seite → **„QR-Code für diese Seite erstellen“** (oder in der Adresszeile auf das Teilen-Symbol).
3. **Herunterladen**, ausdrucken und an der Schänke / im Bedienungsraum aufhängen oder in die WhatsApp-Gruppe schicken.

---

## Teil 2 – Auf jedem Handy installieren (ca. 30 Sekunden)

Vorher: Das Handy braucht **einmalig** Internet (WLAN oder mobile Daten). Danach nicht mehr.

### iPhone / iPad

1. QR-Code mit der **Kamera** scannen oder Link antippen → öffnet in **Safari**.
2. Unten auf das **Teilen-Symbol** (Quadrat mit Pfeil nach oben) tippen.
3. Runterscrollen → **„Zum Home-Bildschirm“** → **Hinzufügen**.
4. Die App ab jetzt **immer über das neue Icon** „Kirchweih“ starten, nicht über Safari.

Hinweis: Auf älteren iOS-Versionen (vor 16.4) funktioniert „Zum Home-Bildschirm“ nur in Safari, nicht in Chrome o. ä.

### Android

1. QR-Code scannen oder Link antippen → öffnet in **Chrome**.
2. Oft erscheint direkt unten **„App installieren“** – antippen.
   Sonst: Menü **⋮** oben rechts → **„App installieren“** bzw. **„Zum Startbildschirm hinzufügen“**.
3. Bestätigen. Das Icon „Kirchweih“ liegt danach auf dem Startbildschirm.

### Offline-Test (bei jedem Handy einmal empfohlen)

1. App über das Icon öffnen, kurz warten.
2. **Flugmodus an**.
3. App komplett schließen und neu öffnen → muss normal starten.
4. Flugmodus wieder aus.

Wenn das klappt, läuft die App am Fest auch ohne Empfang.

---

## Teil 3 – Bedienung der App

| Aktion | So geht's |
|---|---|
| Menge erhöhen / verringern | **+** / **−** neben der Position |
| Gesamtbetrag | Steht immer unten in der grünen Leiste |
| Bereich ein-/ausklappen | Auf die Überschrift (Speisen, Alkoholische / Alkoholfreie Getränke) tippen. Zwischensumme des Bereichs steht rechts daneben, auch eingeklappt. Der Zustand bleibt gespeichert. |
| Bezahlen | **Kassieren** → Übersicht aller Positionen. Gegebenen Betrag antippen (z. B. 20 €) oder eintippen → Rückgeld wird angezeigt. **Bezahlt · Neue Bestellung** setzt alles auf 0. |
| Alles löschen ohne Kassieren | **Neu** antippen, dann innerhalb von 3 Sekunden **Sicher?** antippen |

Gut zu wissen:
- Positionen mit Menge > 0 sind grün markiert und zeigen die Zwischensumme (z. B. `3 × 3,50 € = 10,50 €`).
- Die laufende Bestellung bleibt erhalten, auch wenn die App aus Versehen geschlossen wird oder ein Anruf kommt.
- Der Bildschirm bleibt an, solange die App offen ist.
- Die App läuft hoch- und querformatig, auf Tablets zweispaltig.

---

## Teil 4 – Preise oder Positionen ändern

1. `index.html` mit einem Texteditor öffnen (z. B. VS Code, Notepad++).
2. Ganz oben im `<script>`-Bereich steht die Liste `KARTE`. Jede Zeile ist eine Position:
   ```js
   { id: 'weizen', name: 'Weizen', info: 'Hefe, leicht, alkoholfrei, Cola-Weizen', preis: 350 },
   ```
   - `preis` ist in **Cent**: `350` = 3,50 €, `1200` = 12,00 €
   - `info` ist optional (kleine graue Zeile unter dem Namen)
   - `id` muss eindeutig sein; bei neuen Positionen einfach einen neuen Namen vergeben
3. Datei speichern und bei GitHub hochladen: Repo öffnen → `index.html` anklicken → Stift-Symbol (Edit) → Inhalt ersetzen → **Commit changes**. Oder wie in Teil 1 per Upload überschreiben.
4. Nach ein paar Minuten ist die neue Version online.

**Auf den Handys:** Die App lädt Updates automatisch im Hintergrund, sobald sie mit Internet geöffnet wird. Die neuen Preise sind dann **beim nächsten Öffnen** da – also App einmal öffnen, schließen, nochmal öffnen. Vor dem Fest am besten auf jedem Handy kurz prüfen, ob ein geänderter Preis angekommen ist.

---

## Testen am PC (optional)

Im Ordner `kasse` eine Konsole öffnen und starten:
```
python -m http.server 8000
```
Dann im Browser `http://localhost:8000` öffnen. In den Chrome-Entwicklertools (F12 → Gerätesymbol) lässt sich die Handy-Ansicht simulieren.

Direkt vom PC übers WLAN aufs Handy (`http://192.168.x.x:8000`) funktioniert zwar zum Anschauen, aber **nicht** für Installation und Offline-Betrieb – dafür braucht es HTTPS, also den Weg über GitHub Pages.

---

## Fehlerbehebung

| Problem | Lösung |
|---|---|
| iPhone zeigt kein „Zum Home-Bildschirm“ | Link in **Safari** öffnen, nicht in WhatsApp-/Instagram-Vorschau. Im WhatsApp-Browser oben auf „In Safari öffnen“. |
| Android zeigt kein „App installieren“ | Link in **Chrome** öffnen. Bei Samsung Internet: Menü → „Seite hinzufügen zu → Startbildschirm“. |
| App startet offline nicht | Einmal mit Internet über das Icon öffnen und ca. 5 Sekunden warten, dann erneut testen. |
| Alte Preise werden angezeigt | App mit Internet öffnen, schließen, nochmal öffnen. Hilft das nicht: Icon löschen und neu installieren. |
| GitHub-Seite zeigt 404 | Prüfen, ob `index.html` im Hauptverzeichnis liegt und Pages auf Branch `main` / `root` steht. Bis zu 5 Minuten warten. |
