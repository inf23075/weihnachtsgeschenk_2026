# Private Seite

Diese Seiten sind verschlüsselt (StatiCrypt, AES). Ohne Link oder Passwort ist der Inhalt nicht lesbar.

---

## Anleitung (für mich)

Im Repo liegen nur die verschlüsselten Seiten (`docs/index.html`, `docs/<pfad>/index.html`), `.gitignore` und diese README.
Quellcode, Fotos, Tickets, Passwort und Plan bleiben lokal.

### 1. Einmalig: Node.js installieren
Node.js LTS von <https://nodejs.org> installieren. Prüfen mit:

```powershell
node -v
```

### 2. Inhalte ablegen

| Was | Wohin | Format |
| --- | --- | --- |
| Vorlagen („So sieht’s aus“) | `src/img/` | WebP, 3:2 quer, 1080 × 720 px, je ≲ 150 KB |
| Montagen („So werdet ihr aussehen“) | `src/img/` | gleicher Name mit `-gag`, z. B. `02-entspannen-gag.webp` |
| Tickets | `src/tickets/` | die vier Gutschein-PDFs (`…-1.pdf` bis `…-4.pdf`) |

Erwartete Fotonamen: `01-anreise`, `02-entspannen` (+ `-gag`), `03-hotel`,
`04-fruehstueck`, `05-therme-tag2` (+ `-gag`), `06-heimfahrt`.
`python bilder.py` erzeugt sie automatisch aus `bilder/pics_ready/` und `bilder/vorlagen/`
(Zuordnung oben in `bilder.py`). Fehlt ein Foto, erscheint ein Platzhalter.

`python tickets.py` fügt sie zu `tickets-samstag.pdf` (Karte 1 + 2) und `tickets-sonntag.pdf`
(Karte 3 + 4) zusammen. Die Seite bietet je einen Button pro Tag an.

### 3. Texte ausfüllen
In `src/index.html` alle Stellen mit `class="todo"` ersetzen (in der Vorschau gelb gestrichelt).

### 4. Vorschau ansehen

```powershell
python -m http.server 8765 --directory src
```

Dann <http://localhost:8765> öffnen (am besten in der Handy-Ansicht des Browsers).

### 5. Passwort und Adresse festlegen
Zwei Dateien im Projektordner anlegen (bleiben lokal):

- `.passwort`: ein langes Passwort, z. B. vier zufällige Wörter
- `.pages-url`: die spätere Adresse, z. B. `https://BENUTZERNAME.github.io/REPONAME/`

### 6. Bauen

```powershell
node build.mjs
```

Ergebnis:
- `docs/index.html`: die verschlüsselte Seite
- `build/share-link.txt`: Link mit Passwort im Fragment (öffnet die Seite ohne Eingabe)
- `build/qr-code.png` und `build/qr-code.svg`: QR-Code für diesen Link

Das Skript meldet fehlende Fotos, offene Platzhalter und eine zu große Datei.
Nur einbetten, ohne Verschlüsselung (zum Prüfen): `node build.mjs --plain` → `build/plain.html`.

**Wichtig:** Die Datei `.staticrypt.json` (entsteht beim ersten Bauen) nicht löschen.
Solange sie und das Passwort gleich bleiben, bleibt auch der Link im QR-Code gültig,
auch wenn die Seite später neu gebaut wird.

**Größe:** Die Verschlüsselung macht die Datei etwa 2,5-mal so groß.
Für ≲ 4 MB sollten alle Fotos zusammen höchstens ca. 1,5 MB haben.

### 7. Auf GitHub veröffentlichen
1. Auf GitHub ein **öffentliches** Repo mit schwer zu erratendem Namen anlegen (z. B. zufällige Zeichen).
2. Im Projektordner:
   ```powershell
   git init -b main
   git add .
   git status
   ```
   `git status` darf nur `.gitignore`, `README.md` und `docs/index.html` zeigen.
   ```powershell
   git commit -m "Seite"
   git remote add origin https://github.com/BENUTZERNAME/REPONAME.git
   git push -u origin main
   ```
3. Auf GitHub: **Settings → Pages → Branch: `main`, Ordner: `/docs` → Save**.
   Nach ein bis zwei Minuten ist die Seite unter der Adresse aus `.pages-url` erreichbar.

### 8. Testen
Den QR-Code mit dem Handy scannen und in **Samsung Internet** und **Chrome** prüfen:
Umschlag öffnen, Foto-Umschalter, Navigation, Ticket-Download (Datei unter Eigene Dateien → Downloads).

### Später etwas ändern
Dateien anpassen, `node build.mjs`, dann `git add docs`, `git commit`, `git push`.


Weitere Geschenkseiten: Anleitung in `geschenke/LIESMICH.md` (nur lokal).
