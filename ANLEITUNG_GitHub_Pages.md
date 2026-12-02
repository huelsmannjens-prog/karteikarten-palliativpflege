# Karteikarten Palliativpflege (Fragenkataloge) als Web-App veröffentlichen (GitHub Pages)

Die Dateien in diesem Ordner bilden eine Web-App, die man auf Android und iPhone auf den Startbildschirm legen kann. Nach dem ersten Öffnen funktioniert sie ohne Internet.

## Einmalig veröffentlichen (ca. 5 Minuten, nur im Browser)

1. Auf github.com anmelden, oben rechts auf **+** und dann **New repository** klicken.
2. Als Namen `karteikarten-palliativpflege` eingeben, **Public** auswählen und auf **Create repository** klicken.
3. Auf der neuen Seite auf den Link **uploading an existing file** klicken.
4. Die sieben Dateien aus diesem Ordner hineinziehen: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` und `apple-touch-icon.png`. Diese Anleitung muss nicht mit hochgeladen werden. Danach auf **Commit changes** klicken.
5. Oben auf **Settings** gehen, links **Pages** wählen und unter „Build and deployment“ als Source **Deploy from a branch** einstellen. Bei Branch **main** und **/(root)** wählen und auf **Save** klicken.
6. Nach ein bis zwei Minuten ist die App unter folgender Adresse erreichbar:
   **https://huelsmannjens-prog.github.io/karteikarten-palliativpflege/**

Diese Adresse kann an die Klasse weitergegeben werden, zum Beispiel als QR-Code. Das Repository ist öffentlich. Es enthält nur Lernkarten und keine personenbezogenen Daten.

## Auf dem Handy installieren

- **iPhone (Safari):** Adresse öffnen, auf das Teilen-Symbol tippen, **Zum Home-Bildschirm** wählen und auf **Hinzufügen** tippen.
- **Android (Chrome):** Adresse öffnen, im Menü ⋮ **App installieren** oder **Zum Startbildschirm hinzufügen** wählen.

Danach startet die App wie eine normale App vom Startbildschirm, auch ohne Internet. Der Lernstand („gewusst“ / „nicht gewusst“) wird auf dem jeweiligen Handy gespeichert.

## Karten später ändern

`index.html` im Repository durch die neue Fassung ersetzen und in `sw.js` die Zeile `const VERSION = 'fk-palliativ-v1';` hochzählen, zum Beispiel auf `v2`. Die Handys laden die neue Fassung beim nächsten Öffnen mit Internet.
