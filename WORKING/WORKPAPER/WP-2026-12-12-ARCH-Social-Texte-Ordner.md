# WP-2026-12-12-ARCH-Social-Texte-Ordner

**Status:** complete (2026-12-12)
**Datum:** 2026-12-12
**TOPIC:** ARCH (Prozess/Struktur, Blog)

## session_goal

Social-Texte für Blog-Artikel als festen Prozess verankern (User-Vorschlag 12.12.2026):

1. **Fester Ordner** `WORKING/SOCIAL/`: eine Textdatei pro Artikel, **reiner Text, kein Markdown**, zum freien Kopieren
2. **Längenstufen je Datei:** LANG (LinkedIn) / MITTEL (Telegram) / KURZ (X, max. 280) + **SKOOL FORUM** (Community-Post mit Fragen)
3. **Whitepaper** `blog-artikel-erstellen.md`: Social-Textdatei = **Pflichtteil** des Publikationspakets (5→6)
4. **READ-AGENT.md:** Vermerk im Blog-Bereich
5. **Erste Datei:** `WORKING/SOCIAL/2026-12-12-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.txt`
6. **Schreibstil-Regel (User, bindend, 12.12.2026):** Kein Bindestrich als Trenner in Texten. Überall verankern, alle aktuellen Texte nachziehen

## context

- **Bestandspraxis:** Social-Texte bisher nur in der `## social-media`-Sektion der
  Workpapers (X/Telegram/LinkedIn; seit Märchen-Artikel 23.09.2026; LTM: „Social-Media-Texte im WP")
- **Ältere Kanal-Regeln** (WP `BLOG-ARTIKEL-WENN-DIE-BESTEN-CODER-…`, 08–09/2026):
  X = 280 Zeichen (t.co zählt Links als 23), LinkedIn = Hook vor ~210 Zeichen („…mehr“-Abbruch)
  + 5 bis 8 Hashtags, Telegram/WhatsApp = kurz, persönlich, 3 bis 5 Hashtags optional
- **Whitepaper `blog-artikel-erstellen.md`:** bisher nur Checklistenpunkt
  „Social-Media-Preview geprüft". **Keine Regel** für die Texte selbst (Lücke)
- **Skool Forum:** bisher kein Kanal-Format (nur als Artikel-Quelle im 17-Artikel).
  User-Neuerung 12.12.2026
- **Suchergebnis (12.12.2026):** kein SOCIAL-Ordner, keine .txt-Konvention,
  keine LTM-/READ-AGENT-Einträge zu Social-Dateien. Alles neu angelegt
- **Schreibstil (User, dringend, 12.12.2026):** Bindestrich-Trenner („—") in Texten
  sind sofort als KI erkennbar, „so schreibt niemand". Bindende Regel für die Zukunft

## decisions

- **Ordner:** `WORKING/SOCIAL/` (neben WHITEPAPER/WORKPAPER/DIARY/MEMORY, konsistent)
- **Dateinamen:** `JJJJ-MM-TT-SLUG.txt` (Datum zuerst = chronologisch; Slug = Artikel-Slug)
- **Format:** reiner Text, keine Markdown-Syntax (`#`-Header, `**`, `>` verboten).
  Abschnitte mit `====`-Trennlinien. Kopieren-fertig.
- **Sektionen je Datei (Reihenfolge):**
  1. Kopf: Titel, Datum, Kategorie, Artikel-URL (absolut, mit `/blog/`), Hashtags, og:image-Hinweis
  2. KURZ: X (max. 280 Zeichen inkl. URL + Hashtags; t.co-Regel)
  3. MITTEL: Telegram (mobil in zwei Blicken lesbar; 3 bis 5 Hashtags optional)
  4. LANG: LinkedIn (Hook in den ersten ~210 Zeichen; 5 bis 8 Hashtags am Ende)
  5. SKOOL FORUM (Community-Post: Einstieg + Artikel + konkrete Fragen)
  6. Hinweise (Zählweise, Vorschau-Bild via og:image, Schreibstil-Regel)
- **Single Source of Truth:** die SOCIAL-Datei; Workpaper-`## social-media` = Verweis
  (keine zweite Volltext-Version, keine Divergenz)
- **Keine erfundenen Behauptungen** in den Texten (z. B. „Ich habe 100-mal getestet"),
  nur, was im Artikel steht
- **Whitepaper:** Sektion „Social-Texte (Pflicht)" + Checkliste + Pfade-Tabelle.
  Publikationspaket = 6 Teile (HTML, metadata, index.html, blog/index.html, README, SOCIAL)
- **Schreibstil (bindend):** kein Bindestrich als Trenner in Texten. Stattdessen
  Punkt, Komma, Doppelpunkt oder Umlaufung. Zahlen im Fließtext „1 bis 30".
  Verankert: Whitepaper (neue Sektion „Schreibstil"), READ-AGENT.md, LTM,
  Hinweise in der SOCIAL-Vorlage. Alt-Texte in alten Workpapers bleiben historische
  Aufzeichnungen; alle aktuellen Texte (17-Artikel, Social-Datei, README, Grids,
  Metadaten, neue WP-Abschnitte) nachgezogen
- **Alt-WPs** (Märchen, Hermes, Irregular): `## social-media` bleibt als Session-Snapshot
  (AAMS-Prinzip), keine Rückwärts-Migration

## file_protocol

| Datei | Aktion | Status |
|---|---|---|
| `WORKING/SOCIAL/` (Ordner) | neu: fester Social-Text-Ordner | ✅ |
| `WORKING/SOCIAL/2026-12-12-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.txt` | neu: erste Datei (KURZ/MITTEL/LANG/SKOOL, reiner Text, ohne Bindestrich-Trenner) | ✅ |
| `WORKING/WHITEPAPER/blog-artikel-erstellen.md` | Workflow-Liste (6. Teil), „Wichtig"-Absatz, neue Sektion „Social-Texte (Pflicht)", **neue Sektion „Schreibstil (bindend)"**, Checkliste, Pfade-Tabelle | ✅ |
| `READ-AGENT.md` | Blog-Sektion: Social-Texte-Pflicht + Ordner + Format-Regel + **Schreibstil-Regel** | ✅ |
| `blog/blog-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.html` | **Schreibstil nachgezogen:** alle Bindestrich-Trenner ersetzt (Punkt/Komma/Doppelpunkt), Subtitle + Meta/OG/Twitter + Body | ✅ |
| `README.md`, `index.html`, `blog/index.html`, `data/blog-metadata.json` | **Schreibstil nachgezogen:** Excerpts, Sektionstexte, „2024 bis heute" | ✅ |
| `WORKING/WORKPAPER/WP-2026-12-12-RES-Blog-Zufall-17.md` | `## social-media`: Verweis auf SOCIAL-Datei + X-Zählung (257) + Schreibstil nachgezogen | ✅ |
| `WORKING/WORKPAPER/WP-2026-12-12-ARCH-Social-Texte-Ordner.md` | anlegen (diese Datei) | ✅ |
| `WORKING/DIARY/2026-12.md` | Einträge: Social-Texte + Schreibstil-Regel | ✅ |
| `WORKING/MEMORY/ltm-index.md` | Session History 2026-12-12 (Social + STYL-Zeile), Key Artifacts, Blog-Architektur, Key-Artifacts-Schreibstil-Zeile | ✅ |

## next_steps

- [x] Ordner + erste SOCIAL-Datei (17-Artikel)
- [x] Whitepaper: Pflichtteil + Sektionen „Social-Texte" + „Schreibstil" + Checkliste + Pfade
- [x] READ-AGENT.md vermerkt (Social + Schreibstil)
- [x] Workpaper-Verweis (17-WP) + DIARY + LTM
- [x] Schreibstil-Nachzug: 17-Artikel (HTML/Meta), README, Grids, Metadaten, Social-Datei, WP-Sektionen
- [x] **Commit + Push (12.12.2026):** `0b61ad7` + `04ffded` → `60eeaf8..0b61ad7 main → main`
      (einmalige `.env`-Token-URL, User-Option B). Live 4× HTTP 200
- [ ] Posting: 17-Artikel aus SOCIAL-Datei (X, Telegram, LinkedIn, Skool Forum) = Alexander
- [ ] Bei Gelegenheit: SOCIAL-Dateien für ältere Artikel nachliefern (optional, auf Anfrage)

## abschuss (2026-12-12)

- Fester Ordner `WORKING/SOCIAL/` angelegt. Erste Datei `2026-12-12-…-17-waehlt.txt`
  mit KURZ (X, **257 Zeichen** inkl. URL + Hashtags = 172 mit t.co) / MITTEL (Telegram) /
  LANG (LinkedIn, Hook **202 Zeichen** vor „…mehr"-Abbruch) / SKOOL FORUM (mit Community-Fragen).
  Reiner Text, kein Markdown, keine Bindestrich-Trenner
- Whitepaper `blog-artikel-erstellen.md`: Social-Textdatei ist jetzt **6. Pflichtteil**
  des Publikationspakets. Neue Sektion „Social-Texte (Pflicht)" mit Format, Kanal-Regeln
  (übernommen aus dem „Besten-Coder"-WP) und Reihenfolge. **Neue Sektion „Schreibstil
  (bindend)"**: kein Bindestrich als Trenner in Texten. Checkliste + Pfade-Tabelle ergänzt
- READ-AGENT.md: Blog-Sektion mit Social-Texte-Pflicht, Ordner, Format-Regel,
  Single-Source-of-Truth-Prinzip + Schreibstil-Regel
- **Schreibstil-Nachzug (User-Regel, dringend):** alle Bindestrich-Trenner in
  17-Artikel (Subtitle, Meta/OG/Twitter, 15+ Body-Stellen), README, beiden Grids,
  blog-metadata.json, Social-Datei, Social-Sektion des 17-WPs durch Punkt/Komma/
  Doppelpunkt ersetzt. Gilt für alle zukünftigen Texte
- 17-WP: `## social-media` verweist jetzt auf die SOCIAL-Datei (Alt-Text bleibt als Snapshot)
- DIARY + LTM aktualisiert (Social + STYL-Zeile 2026-12-12, Key Artifacts, Blog-Architektur)
- **Deploy (12.12.2026):** Push `60eeaf8..0b61ad7 main → main` (einmalige `.env`-Token-URL,
  User-Option B). Live 4× HTTP 200, beide Grids zeigen den Artikel oben.
  Security-Nachzug: 2 github.com-Token-Einträge aus `~/.git-credentials` entfernt
- **Nächste Schritte für Alexander:** Posting aus der SOCIAL-Datei + Social-Preview
