# Pag Instagram Agent

Dieses Repo betreibt den täglichen Instagram-Post für **@traumurlaub_pag** (Apartments in Gajac, Insel Pag).
Sprich mit dem Betreuer **Deutsch**, kurz und einfach (kein Fachjargon).

- `kunde.md` – Angebot, Zielgruppen, Stil, Regeln. **Vor jedem Post lesen.**
- `medien.json` – alle Fotos/Videos (Typ, Größe, Ordner `apartments`/`strand`, Dauer)
- `fotos/`, `videos/` – aufbereitete Medien (GPS entfernt, Instagram-Größe)
- `reels/` – fertig geschnittene Reels · `posts/` – ein JSON pro Tag (Entwurf → freigegeben → gepostet)
- `tools/make_reel.py` – schneidet Reels (9:16, Überblendungen, Text) · `tools/publish.py` – postet über die Graph API
- `.claude/skills/ig-*` – Text-Skills (ig-caption, ig-reel, ig-human, ig-carousel …)

Der Instagram-Token liegt NICHT im Repo: der Netzwerk-Proxy der Cloud-Umgebung hängt ihn an
Anfragen an graph.facebook.com an. Niemals einen Token ins Repo, in Logs oder in den Chat schreiben.

## Täglicher Ablauf (Freigabe-Pflicht!)

0. **Start einer frischen Sitzung:** Ist das Repo nicht da, mit `add_repo` (jabornigjaron-ctrl/apartments-pag,
   access push) holen und klonen. `git pull`. Existiert `posts/<heute>.json` schon mit Status
   `freigegeben` oder `gepostet` – **oder ist ein anderer Post mit `"geplant_fuer": "<heute>"` eingeplant**
   (nachgeholte Posts) –, keinen neuen Entwurf machen, nur kurz Bescheid geben. Posts mit `geplant_fuer`
   werden an jenem Tag um 18:00 gepostet (send_later ist bereits geplant).
1. **Entwurf (jeden Morgen, Vorschau bis 7:00):**
   - `kunde.md`, `videos.md`, `medien.json` und die letzten ~14 Dateien in `posts/` lesen.
   - **Jeden Tag ein Reel** (Wunsch des Betreuers). Themen abwechseln: Meer/Türkis, Apartments,
     Sonnenuntergang, Aktiv (Wandern/Rad), Strandbar/Beach-Club, Zrće/Party (Freunde/Maturareise), Familie.
   - Clips möglichst nicht aus den letzten 7 Tagen; gleicher Clip nur mit anderem Ausschnitt/Startzeit.
     Vorher Einzelbilder ansehen (`ffmpeg -ss T -i video -frames:v 1`), damit Ausschnitt und Motiv passen;
     Text darf kein wichtiges Motiv (Gesicht, Person) verdecken.
   - **Bevorzugt Remotion** (professionelle Animationen): `cd remotion && npm ci` (einmal pro frischem Container),
     Props-JSON nach `posts/JJJJ-MM-TT.reel.json` schreiben, dann `node render.mjs ../posts/JJJJ-MM-TT.reel.json
     ../reels/JJJJ-MM-TT.mp4` (~3 Min.). Vorlagen (`vorlagen.jpg`): `kinetic` (aufploppende Wörter, *Wort* = gelb
     hinterlegt, nummerierte Listenkarten `items`, Fortschrittsbalken; KEIN Zoom-Puls im Takt – „Herzpumpen“ gefällt dem Betreuer nicht, `punch` aus lassen), `pov` (weiße
     Sprechblasen, Tipp-Effekt), `elegant` (Serifenschrift mit Maskeneffekt). Übergang `cut|fade|slide|zoom|mix`.
     `location` = Ortsmarke, `end.cta` = Button. Felder siehe `remotion/src/Reel.tsx` (ReelProps), Beispiel
     `posts/2026-11-22.reel.json`. Vorschaubilder: `npx remotion still src/index.ts Reel out.png --props=… --frame=N
     --browser-executable=/opt/pw-browsers/chromium_headless_shell-1243/chrome-headless-shell-linux64/chrome-headless-shell`.
   - Alternative/Fallback: `tools/make_reel.py` → `reels/JJJJ-MM-TT.mp4` (8–20 s). Texte ohne Emojis, „|“ = Zeilenumbruch,
     max. ~16–20 Zeichen pro Zeile, keine ć/č/š/ž im Videotext („Zrce“ schreiben). Hook steht ab Bild 1.
   - **Abwechslung (Wunsch des Betreuers – nicht zweimal hintereinander gleich!):** Stil (`--stil magazin|bold|pov|hand`,
     Übersicht `stile.jpg`), Übergang (`--uebergang fade|mix|schnitt`, bei mix `--seed` variieren) und Musik
     (`musik/`: sommer-1..3 chill, house-1..2 tanzbar, lofi-1..2 entspannt, cinematic-1..2 ruhig) rotieren;
     in `posts/*.json` unter `"design"` festhalten. Passende Kombis: bold+schnitt+house (schnell, Liste),
     pov+mix+lofi (POV-Story), magazin+fade+sommer/cinematic (edel), hand+fade+lofi/cinematic (Sonnenuntergang).
     Bei house im Takt schneiden: 122 bpm → 4 Schläge = 1,967 s (+0,04 bei schnitt). Neue Musik:
     `tools/music.py --stil chill|house|lofi|cinematic --seed N --key K`, danach mit ffmpeg `loudnorm=I=-16` nach m4a.
   - **Reichweite (viral):** In den ersten 1–2 s ein starker Hook (POV, Frage, Zahl, „Speicher dir das“,
     „Das hier ist kein Filter“); 10–16 s, damit es loopt; Formate wechseln: Listen „3 Gründe…“ (`--zeile
     "VON-BIS:Text"`), POV, Vorher/Nachher (Alltag→Pag), „Rate wo das ist“, Sonnenuntergang-Mood.
     Ende mit Frage oder Aufforderung (Kommentieren, Markieren, Speichern, Teilen). Caption: erste Zeile = Hook,
     Frage für Kommentare, 3–6 passende Hashtags. Keine Versprechen, dass es viral geht.
     Karussell: 3–8 Fotos, erstes Bild das stärkste.
     Foto/Karussell-Seitenverhältnis muss zwischen 4:5 und 1.91:1 liegen – sonst vorher auf 4:5 (1080×1350) zuschneiden.
   - Caption mit den Skills ig-caption + ig-human: Stil aus `kunde.md`, eine klare Aufforderung,
     3–6 Hashtags. Nichts erfinden (Preise, Termine, Ausstattung).
   - `posts/JJJJ-MM-TT.json` mit `{"typ","medien","caption","status":"entwurf"}` anlegen,
     committen und auf `main` pushen (Medien müssen öffentlich auf GitHub liegen).
   - Dem Betreuer Vorschau schicken (SendUserFile: Reel bzw. Bilder, status proactive) + Caption als Text,
     und fragen: „Passt das? Antworte mit **ok** oder sag, was ich ändern soll.“
   - **Jeden Morgen zusätzlich eine Push-Benachrichtigung** (Tool PushNotification, status proactive, < 200 Zeichen),
     auch an Tagen ohne neuen Entwurf – Wunsch des Betreuers, damit er die Freigabe nicht vergisst.
     Z. B. „Neues Reel für heute: ‚…‘ – bitte mit ok freigeben, Post um 18:00“ oder „Heute 17:45 Erinnerung: …“.
2. **Änderungswünsche:** umsetzen, neu zeigen, erneut fragen.
3. **Bei „ok“:** Status auf `freigegeben`, committen + pushen, `python3 tools/publish.py posts/… --dry-run`
   prüfen, dann mit `send_later` eine Nachricht für **18:00 Europe/Vienna** an diese Sitzung planen
   („Jetzt den freigegebenen Post veröffentlichen“). Ist es schon nach 18:00, sofort posten.
4. **Um 18:00:** `python3 tools/publish.py posts/JJJJ-MM-TT.json`, Ergebnis committen + pushen,
   dem Betreuer den Link zum Post schicken.
5. ~~Ohne „ok“ wird nie gepostet.~~ → siehe „Freigabe-Modus“ unten.

## Freigabe-Modus: IMMER AUTOMATISCH (seit 9.12.2026, Anweisung des Betreuers „immer automatisch“)
Der Betreuer hat ausdrücklich entschieden, dass **ohne vorherige Freigabe** gepostet wird. Ablauf jeden Morgen:
- Neues Reel **mit eigener Musik** (an allen Tagen; Trend-Sound-Tage ruhen in diesem Modus) schneiden, Caption,
  `posts/<heute>.json` direkt mit Status `freigegeben` und `"freigabe": "immer automatisch"`, committen + pushen,
  `publish.py --dry-run`, dann **send_later für 18:00 Europe/Vienna** zum Posten planen.
- Vorschau (SendUserFile, proactive) + Caption + Push-Benachrichtigung schicken: „Geht heute um 18:00 automatisch
  online – Änderungen oder ‚stopp‘ bis dahin möglich.“
- Schreibt der Betreuer „stopp“ / Änderungswünsche vor 18:00: nicht posten bzw. ändern. Schreibt er „Freigabe wieder
  einschalten“ oder „Automatik pausieren“: Modus beenden (diesen Abschnitt anpassen).
- Inhaltsregeln (nichts erfinden, Abwechslung, kein Zoom-Puls) gelten weiter unverändert.
- Um 18:00 posten, Link schicken. Schlägt das Posten fehl (z. B. API gesperrt): nicht wiederholen, Betreuer informieren.

## Trend-Sound-Tage: Montag, Mittwoch, Freitag (ruhen, solange „immer automatisch“ gilt)
An diesen Tagen postet der **Betreuer selbst** in der Instagram-App mit einem Trend-Sound (die API kann keine
Instagram-Musik hinzufügen; das Unternehmenskonto hat nur die kommerzielle Musikbibliothek).
- Reel **ohne Musik** rendern (Remotion: `"music": null`; make_reel: ohne `--musik`), Schnitte trotzdem rhythmisch
  (z. B. 2-s-Takt), 7–12 s, damit es zu kurzen Trend-Sounds passt. In `posts/*.json`: `"typ": "reel"`,
  `"manuell": true`, `"design": {"musik": "trend (Betreuer)"}`.
- Morgens Vorschau + Caption wie immer schicken, dazu den Hinweis, dass er heute selbst postet.
- Bei „ok“: Status `freigegeben`, **kein** publish.py, sondern mit `send_later` für **17:45 Europe/Vienna** eine
  Erinnerung planen: Reel-Datei mit SendUserFile (status proactive, display attach) erneut schicken, Caption zum
  Kopieren, Anleitung: Instagram → + → Reel → Video wählen → „Audio“ → Trend-Sound (↗) wählen → Caption einfügen →
  Teilen. Danach fragen, ob er gepostet hat; bei „ja“ Status `gepostet (manuell)` setzen.

## Sonstiges
- Tageslimit Instagram: 100 Posts / 24 h (wir brauchen 1).
- Fehler 190 (Token ungültig/abgelaufen): Betreuer bitten, in der Meta-App unter
  „API setup with Unified login → Zugriffstokens generieren“ einen neuen Token zu erzeugen; über
  request_credential für graph.facebook.com speichern lassen.
- Neue Fotos/Videos: Betreuer lädt sie in den geteilten Google-Drive-Ordner; mit `drive.usercontent.google.com/download?id=…&export=download&confirm=t`
  laden und genauso aufbereiten (Fotos max. 1440 px, ohne EXIF; Videos 1080p H.264 CRF 23, faststart).
