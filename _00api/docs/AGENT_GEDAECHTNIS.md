# Agent-Gedächtnis rv1393

Stand: 23. Dezember 2026, 11:14 Uhr (Europe/Amsterdam)

Diese Datei ist das Gedächtnis für neue Cursor-Läufe auf dem Server. Chat-Verläufe aus der Cursor-Desktop-Liste sind hier nicht verfügbar. Wahrheit liegt in Dateien.

## Maschine

- Host: `rv1393`, IP `178.254.21.251`
- Arbeitsbaum: `/var/smsonline`
- Worker: systemd `cursor-worker-rv1393.service`, Name `rv1393`
- Slack-Start auf diesem Server: `worker=rv1393 repo=axel0711/smsonline-ki-content-generator`
- Ein Lauf arbeitet nur auf dieser Maschine. MacBook-Dateien sieht dieser Lauf nicht.

## Was ein neuer Lauf sieht

- Dateien unter `/var/smsonline` und `/var/www`
- Laufende Dienste auf diesem Server
- GitHub nur für Repos, die das Cursor-Konto freigibt
- Google Drive, Google Sheets, Google Kalender, Gmail und Slack, wenn in der Sitzung verbunden
- Dropbox, Konto `as@smsonline.de`
- OpenArt, Konto `0711axel@gmail.com`
- Fal ist verbunden, das Konto hat aber keine Credits
- Mail über `python3 /var/smsonline/_00api/cursor-mail/mail.py` (Standardkonto `as01`)

## Was ein neuer Lauf nicht sieht

- Die Cursor-Chat-Liste (Desktop/Web), auch nicht zum Fortsetzen
- Dateien auf dem MacBook, außer ein eigener Lauf startet dort mit `worker=`
- Canva, Google Docs und Mailchimp, solange die Anmeldung fehlt
- Der alte Server-Token `/root/.dropbox_rochade_token` ist ungültig (Rochade-Backup)
- GitHub `MyLittleStory/pdf-repair` (lokal vorhanden, GitHub-App sieht das Repo nicht)
- Schreibrechte auf `MyLittleStory/mylittlestory`, `admin-frontend`, `book-generator` (nur lesen)

## Harte Regeln

Die Rules unter `/var/smsonline/.cursor/rules/` gelten weiter. Besonders:

- Kundentexte: **Hörprobe**, nicht Probe
- Stembuch-Produktion nicht anfassen, Arbeit nur unter `_00api/audiobooks/dev/` plus Backup
- Fertige Stembuch3-Einwürfe nicht bulk ändern
- Shopify MyLittleStory: Live-Theme und Live-Produkte nur nach Freigabe
- Shopify My Little Music: Gesamtkarte `_00api/docs/GESAMTPROZESS.md`, Betrieb `_00api/shopify/BETRIEB.md`
- Märchen-Hörspiele: `_00api/klassiker-hoerspiele/`, Serie 01–20 fertig
- Nach substanzeller Arbeit Ergebnis-Mail an `as@as01.de`
- Keine Secrets aus `.env`, `shopify_zugang.txt`, `daten.txt`, `mail-accounts.json` kopieren

Bei Widerspruch zwischen älteren Dokus und laufendem Code gilt der Code plus die aktuellen Rules.

## Zwei Shops

- Hörspiele: My Little Music, `mylittlemusic.de` / `meinmusical.myshopify.com`. Bridge `shopify-stembuch-bridge`, Engine `stembuch3`.
- Kinderbücher: MyLittleStory, `mylittlestory.de` live, `testshop.mylittlestory.de` Dev. Code und Zugang unter `_00api/shopify-mls/`.

## Laufende Dienste (Stand dieser Notiz)

`cursor-worker-rv1393`, `stembuch3`, `shopify-stembuch-bridge`, `smsonline-song`, `mls-studio`, `canva`, `chessview`, `hochzeitsmusical`, `hochzeit-shop`, `holzpuppen`, `klickbuch-voice`, `nginx`

## Projektkarte

| Thema | Ort |
|---|---|
| Hörspiel-Shop und Bridge | `_00api/shopify/` |
| Stembuch3 Studio | `_00api/audiobooks/stembuch3/` |
| Stembuch Dev | `_00api/audiobooks/dev/` |
| Klassiker-Hörspiele Thea | `_00api/klassiker-hoerspiele/` |
| MLS-Bücher | `_00api/mls_bücher/`, `_00api/mls-studio/` |
| Shopify MLS | `_00api/shopify-mls/` |
| Song-Service | `/var/smsonline/00song/` (`smsonline-song.service`) |
| Canva | `_00api/canva/` |
| ChessView | `_00api/chessview/` (`chessview.mylittlemusic.de`) |
| Festweg Miete | `_00api/Festweg/`, Site `/var/www/festweg.de` |
| Mil Flores | `/var/smsonline/milflores-admin/` |
| Holzpuppen | `_00api/holzpuppen/` |
| Video / Ads | `_00api/Video/` (u. a. `ads-eben`, `ads-klingel`) |
| Werbung | `_00api/werbung/` |
| Mureka | `_00api/mureka/` |
| Fish-Tests | `_00api/fish-tests/` |
| PDF-Repair lokal | `/var/smsonline/github/pdf-repair/` |
| Websites | `/var/www/` (`mylittlemusic.de`, `sowitzig.de`, `festweg.de`, …) |
| Mail | `_00api/cursor-mail/` |
| Dropbox | verbunden, Konto `as@smsonline.de` |
| Rochade-Backup | `/var/www/rochade-steele-kray.de/backup.sh` |
| Gesamtprozess | `_00api/docs/GESAMTPROZESS.md` |

## GitHub, soweit dieser Lauf es sieht

Schreibbar: `axel0711/smsonline-ki-content-generator`, `Axel0711/ecwid-song-service`, `Axel0711/audio_mixer`, `Axel0711/kimu2`, `Axel0711/bilderbuch-generator`, `Axel0711/kindermusical`

Nur lesen: `MyLittleStory/mylittlestory`, `MyLittleStory/admin-frontend`, `MyLittleStory/book-generator`

Lokal, GitHub unsichtbar: `MyLittleStory/pdf-repair`

## Pflege

Nach größeren Projektwechseln diese Datei und das Datum oben aktualisieren. Keine Passwörter, Tokens oder Kundendaten eintragen.
