# WP-2026-12-12-RES-Blog-Zufall-17

**Status:** complete (2026-12-12)
**Datum:** 2026-12-12
**TOPIC:** RES (Blog)

## session_goal

Neuen Blog-Artikel **„Zufall gibt es nicht: Warum jede KI die 17 wählt"** als vollständiges
Publikationspaket veröffentlichen:

- HTML-Artikel + Hero-Bild (`blog-images/zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.png`, lokal generiert)
- `data/blog-metadata.json` (erstes Element)
- `index.html` (Blog-Grid, erste Position)
- `blog/index.html` (Blog-Übersicht, erste Position)
- `README.md` („Blog: Neuester Artikel")
- AAMS-Ritual: Workpaper, DIARY, LTM

## context

- Quelltext: `WORKING/WORKPAPER/NEUER-ARTIKEL-TEXT.md` (691 Wörter, eine Fassung)
- Hero-Bild: keins vom User → OpenCode-Image-API **fehlgeschlagen** (API-Balance leer) →
  **lokal mit Python/PIL gerendert** (1200×630 PNG, Site-Design Void/Cyan/Orange);
  Skript: `/tmp/opencode/gen-hero-17.py`
- Whitepaper: `WORKING/WHITEPAPER/blog-artikel-erstellen.md` (Workflow, HTML-Template, URL-Regel)
- Struktur-Referenz: `blog/blog-irregular-labor-kontrolliert-tests.html` (CSS 1:1 übernommen)
- Lesezeit-Kalibrierung: 704 Wörter (Irregular) = 10 min → 691 Wörter = **10 min**
- User-Entscheidungen: Titel „Zufall gibt es nicht: Warum jede KI die 17 wählt" (Option 2 von 3),
  Hero generieren, **kein Commit** in dieser Session

## decisions

- **Titel:** „Zufall gibt es nicht: Warum jede KI die 17 wählt" (User-Auswahl)
- **Slug:** `zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt` (49 Zeichen, max. 60)
- **Datum:** 2026-12-12
- **Kategorie:** „KI-Architektur & Praxis" (passend: wie Sprachmodelle wirklich funktionieren —
  Sampling, Temperatur; Kategorie existiert, z. B. Hermes, Du-brauchst-kein-Framework)
- **Tags:** Zufall, Sprachmodelle, Token-Sampling, Temperatur, Vereinheitlichung
- **Lesezeit:** 10 min
- **Subtitle (172 Zeichen):** „Bittet man ein KI-Modell um eine Zufallszahl zwischen 1 und 30, wählen die meisten Modelle die 17. Und viele Menschen tun es auch. Das ist kein Zufall. Es ist ein Muster."
- **Excerpt/Meta (~140 Zeichen):** „Bittet man ein KI-Modell um eine Zufallszahl zwischen 1 und 30, wählen die meisten die 17. Und viele Menschen tun es auch. Warum das kein Zufall ist."
- **Hero-Bild:** lokal (PIL): glühendes „17" + Histogramm (30 Balken, Spitze bei 17,
  Nebenspitzen 7/23), orange Markierung über Balken 17, Achse 1/15/30, Punktraster, Vignette;
  1200×630 = `og:image:width/height` (echte Bilddimension)
- **Anreicherung:** Orange-Callout (Frage), Cyan-Callout-left (37/7/42), 2-Karten-Grid
  (Temperatur 0 / höhere Temperatur), Tabelle (Einsatz/Bewertung), roter Callout (Schluss-Punch).
  Sonst Text 1:1 aus `NEUER-ARTIKEL-TEXT.md`
- **Skool-Link** als Quelle im Artikel (Abschnitt „Warum Menschen die 17 wählen" + Intro)

## file_protocol

| Datei | Aktion | Status |
|---|---|---|
| `blog/blog-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.html` | neu: vollständiger Artikel (Meta/OG/Twitter, Hero, 6 H2-Sektionen, Callouts, Karten, Tabelle) | ✅ |
| `blog-images/zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.png` | neu: Hero 1200×630 (lokale PIL-Renderung) | ✅ |
| `data/blog-metadata.json` | neuer Eintrag als erstes Element (26 posts, JSON valid) | ✅ |
| `index.html` | Blog-Grid: neuer Eintrag an erster Position | ✅ |
| `blog/index.html` | Blog-Übersicht: neuer Eintrag an erster Position | ✅ |
| `README.md` | „Blog: Neuester Artikel"-Block ersetzen (Irregular-Block) | ✅ |
| `WORKING/WORKPAPER/WP-2026-12-12-RES-Blog-Zufall-17.md` | anlegen (diese Datei) | ✅ |
| `WORKING/DIARY/2026-12.md` | anlegen + Eintrag 2026-12-12 | ✅ |
| `WORKING/MEMORY/ltm-index.md` | Session History 2026-12-12 + Zählungen (25→26 Artikel, 27→28 Bilder) | ✅ |

## next_steps

- [x] Publikationspaket 5/5 (HTML, metadata, index.html, blog/index.html, README)
- [x] Hero-Bild (lokale PIL-Renderung nach API-Fehlschlag)
- [x] DIARY + LTM Ingest
- [x] Workpaper abschließen (Status complete, ## abschuss, ## social-media)
- [x] **Commit + Push (12.12.2026, auf User-Anweisung):** `04ffded` (Artikel-Paket, 10 Dateien)
      + `0b61ad7` (Social/Regeln, 7 Dateien) → `60eeaf8..0b61ad7 main → main`
- [x] Live-Verifikation: 4× HTTP 200 (Artikel, Hero-Bild, /blog/, Root). Beide Grids zeigen
      den Artikel an erster Position
- [ ] Social-Preview prüfen (opengraph.xyz / cards-dev.twitter.com). Alexander
- [ ] Social-Media-Posts aus `WORKING/SOCIAL/2026-12-12-….txt` posten (X, Telegram, LinkedIn, Skool Forum)

## deploy (2026-12-12)

- **Commits:** `04ffded` („Blog: Zufall gibt es nicht … Artikel, Publikationspaket,
  Workpaper, AAMS-Ritual (DIARY/LTM)", 10 Dateien) + `0b61ad7` („Prozess: Social-Texte
  als fester Ordner (WORKING/SOCIAL) + Schreibstil-Regel …", 7 Dateien)
- **Push:** `60eeaf8..0b61ad7 main → main`
  - SSH fehlgeschlagen (Permission denied, Pub-Key nicht bei GitHub)
  - **Einmaliger Push mit `.env`-Token** (frischer Classic PAT vom User, 12.12.2026,
    gemäß `security-token-regeln.md`, nicht persistiert)
  - API-Check vor Push: HTTP 200, push-Permission = true
- **Security-Nachzug (bindend):** `~/.git-credentials` enthielt nach dem Push 2 github.com-
  Einträge mit dem Token (credential.helper=store hatte sie geschrieben) → **entfernt**.
  2 huggingface.co-Einträge verbleiben (andere Service, User-Entscheidung).
- **Live-Verifikation (alle HTTP 200, 12.12.2026):**
  - https://ogerly.github.io/alexander-friedland/blog/blog-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.html
  - https://ogerly.github.io/alexander-friedland/blog-images/zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.png
  - https://ogerly.github.io/alexander-friedland/blog/ (neuer Artikel an erster Position)
  - https://ogerly.github.io/alexander-friedland/ (Grid zeigt den Artikel oben)
- **Nächste Schritte für Alexander:** Social-Preview (opengraph.xyz / cards-dev.twitter.com)
  + Posting aus der SOCIAL-Datei

## abschuss (2026-12-12)

Alle Punkte erledigt und verifiziert:

- Publikationspaket komplett (5/5): HTML + metadata (erstes Element, 26 posts, JSON valid)
  + index.html-Grid + blog/index.html + README. Neue Position jeweils erste
- HTML: Meta/OG/Twitter vollständig, canonical mit `/blog/`-Segment (URL-Regel), og:image als
  absolute URL (1200×630 = echte Bilddimension), Author „Alexander Friedland (@ogerly)",
  CSS 1:1 aus dem aktuellen Template (Irregular-Artikel); keine Irregular-Reste (grep 0 Treffer)
- Text 1:1 aus `NEUER-ARTIKEL-TEXT.md` (691 W); Anreicherung: Orange-Callout (Frage),
  Cyan-Callout (37/7/42), 2-Karten-Grid (Temperatur), Tabelle (Einsatz/Bewertung),
  roter Callout (Schluss-Punch)
- Hero-Bild: OpenCode-Image-API fehlgeschlagen (API-Balance leer) → **lokale PIL-Renderung**
  1200×630 (Site-Design; Histogramm-Spitze bei 17 + orange Markierung)
- AAMS-Ritual: Workpaper (diese Datei), DIARY `2026-12.md` (neu), LTM-Index
  (Session History + Zählungen 26 Artikel / 28 Bilder)
- **Kein Commit** (User-Entscheidung); **Nächste Schritte für Alexander:** Commit + Push,
  Social-Preview, Posting

## social-media (Posting-Texte)

> **Single Source of Truth (seit 12.12.2026):** `WORKING/SOCIAL/2026-12-12-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.txt`
> (KURZ X / MITTEL Telegram / LANG LinkedIn / SKOOL FORUM, reiner Text, frei kopierbar).
> Der Text unten bleibt als Session-Snapshot; bei Änderungen gilt die SOCIAL-Datei.

**Artikel-Link (kanalübergreifend, klickbar):**
`https://ogerly.github.io/alexander-friedland/blog/blog-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.html`

### X (≤ 280 Zeichen, 257 gezählt inkl. URL + Hashtags)

```
Bittet man ein KI-Modell um eine Zufallszahl zwischen 1 und 30, sagt es: 17. Die meisten Menschen auch.

Kein Zufall. Ein Muster.

https://ogerly.github.io/alexander-friedland/blog/blog-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.html

#KI #LLM #Zufall
```

### Telegram

```
Zufall gibt es nicht: Warum jede KI die 17 wählt.

Bittet man ein KI-Modell um eine Zufallszahl zwischen 1 und 30, nennen die meisten Modelle die 17. Und viele Menschen tun es auch. Das ist kein Zufall, sondern ein Muster.

Warum? Menschen schließen unbewusst Zahlen aus, die sich „nicht zufällig“ anfühlen: Ränder, runde Zahlen, die Mitte, Doppelziffern. Übrig bleibt das obere Mittelfeld. Und die 17 fühlt sich zufällig an, weil sie ungerade und eine Primzahl ist. Genau deshalb ist sie vorhersagbar.

Sprachmodelle würfeln nicht. Sie wählen das wahrscheinlichste Token. Und die menschliche Verzerrung steckt schon in den Trainingsdaten. Temperatur 0 heißt: immer 17. Höhere Temperatur: andere Zahlen, aber eine schief bleibende Verteilung. Der Sampler ist pseudozufällig, aber das, woraus er zieht, ist verzerrt.

Und dahinter steht ein größeres Risiko: Viele Modelle lernen aus ähnlichen Texten und werden ähnlich nachtrainiert. Viele Menschen bekommen bei vielen Fragen dieselben Antworten, Formulierungen, Blickwinkel. Die 17 ist ein harmloses, messbares Beispiel für diese Vereinheitlichung.

Der Artikel:
https://ogerly.github.io/alexander-friedland/blog/blog-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.html

#KI #Sprachmodelle #Zufall #LLM
```

### LinkedIn

```
Warum jede KI die 17 wählt. Und was das über „zufällige“ Antworten aussagt.

Bittet man ein Sprachmodell um eine Zufallszahl zwischen 1 und 30, ist die Antwort bei den meisten Modellen dieselbe: 17. Und viele Menschen wählen sie auch. Das ist kein Zufall. Es ist die Grundfunktion eines Sprachmodells: Es wählt, was am besten als Nächstes passt.

Drei Erkenntnisse aus dem Artikel:

1. Die menschliche Verzerrung sitzt in den Trainingsdaten. Modelle lernen aus Texten, in denen die 17 das klassische Beispiel für „eine beliebige Zahl“ ist.

2. Der Zufall steckt nicht im Modell, sondern im Sampler. Und der zieht aus einer verzerrten Verteilung. Temperatur flacht die Kurve ab, macht das Modell aber nicht zufälliger, nur ungenauer bei Fakten.

3. Das größere Risiko heißt Vereinheitlichung: Ähnliche Trainingsdaten und ähnliches Nachtraining führen zu ähnlichen Antworten, bei vielen Menschen, auf vielen Fragen.

Wenn es auf echten Zufall ankommt (Stichproben, Auslosungen, Sicherheit), gehört der Zufall von außen: Code, Tools, echte Zufallsquellen.

Gedanken zu Sprachmodellen, Sampling und Zufall:
https://ogerly.github.io/alexander-friedland/blog/blog-zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.html

#KI #Sprachmodelle #Zufall #LLM #Vereinheitlichung
```

**Hashtag-Basis-Set (alle Kanäle):** #KI #LLM
**Erweitert:** Telegram/LinkedIn + #Sprachmodelle #Zufall (LinkedIn zusätzlich #Vereinheitlichung)
**Vorschau-Bild:** `https://ogerly.github.io/alexander-friedland/blog-images/zufall-gibt-es-nicht-warum-jede-ki-die-17-waehlt.png` (wird über og:image automatisch geladen)
