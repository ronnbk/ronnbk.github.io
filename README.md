# Paperless – Startseite und Datenschutzerklärung

Statische Website für https://ronnbk.github.io/

Statische Website (reines HTML und CSS, kein Build-Schritt, kein JavaScript)
für eine privat betriebene Paperless-Installation. Hauptzweck ist die
Datenschutzerklärung, deren URL im Google-Zustimmungsbildschirm (OAuth) für
die Anbindung an Google Drive eingetragen wird.

## Dateien

- `index.html` – Startseite
- `datenschutz.html` – Datenschutzerklärung
- `style.css` – gemeinsames Stylesheet

## Veröffentlichung über GitHub Pages

1. Repository auf GitHub pushen.
2. Unter **Settings → Pages** als Quelle „Deploy from a branch“ wählen,
   den Branch und den Ordner `/ (root)` auswählen und speichern.
3. Nach kurzer Zeit ist die Seite unter
   `https://ronnbk.github.io/` erreichbar.
4. Die Adresse `…/datenschutz.html` im Google-OAuth-Zustimmungsbildschirm
   als Link zur Datenschutzerklärung eintragen.

Vor der Veröffentlichung alle mit `[TODO: …]` markierten Platzhalter in
`index.html` und `datenschutz.html` ausfüllen.
