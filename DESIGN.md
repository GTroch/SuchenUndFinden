# DESIGN.md – Schulungswebseite

Ziel: Lernende finden sich sofort zurecht, wissen jederzeit, **was sie lernen**, **wo sie stehen** und **was als Nächstes kommt**. Das Design ist ruhig, damit der Inhalt im Mittelpunkt steht, und setzt Farbe gezielt dort ein, wo sie motiviert: bei Fortschritt, Erfolgen und Handlungsaufforderungen.

Gestaltungsprinzipien:

1. **Eine Hauptaufgabe pro Bildschirm.** Jede Seite hat genau einen primären Button („Weiter zu Lektion 3“).
2. **Orientierung vor Inhalt.** Lernziele, Dauer und Fortschritt stehen oben, bevor der Stoff beginnt.
3. **Kleine Schritte, sichtbare Erfolge.** Kurze Abschnitte, Selbsttests mit aufklappbarer Lösung, Häkchen für erledigte Lektionen.
4. **Ruhe statt Effekte.** Keine Verläufe, keine Animationen ohne Zweck, viel Weißraum.
5. **Barrierearm.** Kontrast mindestens 4,5 : 1, Bedienung per Tastatur, sichtbarer Fokus.

---

## 1. Farben

Alle Farben werden über CSS-Variablen aus `assets/design.css` verwendet – nie als Rohwert im HTML.

| Token | Hell | Dunkel | Rolle |
|---|---|---|---|
| `--c-bg` | `#F8FAFC` | `#0F172A` | Seitenhintergrund |
| `--c-surface` | `#FFFFFF` | `#1E293B` | Karten, Inhaltsflächen |
| `--c-border` | `#E2E8F0` | `#334155` | Linien, Rahmen |
| `--c-text` | `#0F172A` | `#E2E8F0` | Fließtext, Überschriften |
| `--c-text-muted` | `#475569` | `#94A3B8` | Metadaten, Hinweise |
| `--c-primary` | `#0F766E` | `#2DD4BF` | Buttons, Links, aktive Navigation |
| `--c-primary-soft` | `#CCFBF1` | `#134E4A` | Hintergrund aktiver Elemente, Lernziel-Box |
| `--c-accent` | `#B45309` | `#FBBF24` | **Nur** Erfolge: Abzeichen, „Geschafft!“, Fortschritts-Meilensteine |
| `--c-accent-soft` | `#FEF3C7` | `#451A03` | Hintergrund „Merke“-Box |
| `--c-success` | `#15803D` | `#4ADE80` | Richtige Antwort, erledigte Lektion |
| `--c-warning` | `#A16207` | `#FACC15` | Typische Fehler, Achtung-Hinweise |
| `--c-error` | `#B91C1C` | `#F87171` | Falsche Antwort, Formularfehler |

Begründung: Petrol (Teal) wirkt ruhig und konzentriert, ohne kühl zu sein. Das warme Bernstein ist für Erfolge reserviert – weil es selten vorkommt, fällt es auf und belohnt.

## 2. Typografie

- **Schrift:** System-Schriften (`system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`). Lädt sofort, sieht auf jedem Gerät vertraut aus und braucht keine externen Server (DSGVO-unkritisch, kein Google-Fonts-Einbinden).
- **Code:** `ui-monospace, "Cascadia Code", Consolas, monospace`.
- **Zeilenlänge:** maximal 70 Zeichen (`--content-width: 42rem`).

| Token | Größe | Zeilenhöhe | Gewicht | Verwendung |
|---|---|---|---|---|
| `--fs-xs` | 0,8125 rem (13 px) | 1,4 | 500 | Labels, Badges |
| `--fs-sm` | 0,875 rem (14 px) | 1,5 | 400 | Metadaten, Fußzeile |
| `--fs-base` | 1,0625 rem (17 px) | 1,7 | 400 | Fließtext |
| `--fs-lg` | 1,25 rem (20 px) | 1,5 | 600 | H3, Kartentitel |
| `--fs-xl` | 1,5 rem (24 px) | 1,35 | 700 | H2 (Abschnitte) |
| `--fs-2xl` | 2 rem (32 px) | 1,25 | 700 | H1 (Lektionstitel) |
| `--fs-3xl` | 2,5 rem (40 px) | 1,15 | 800 | Startseiten-Überschrift |

Gewichte: 400, 500, 600, 700, 800 (nur Startseite).

## 3. Abstände und Layout

- **8-px-Raster:** `--sp-1` 4 px · `--sp-2` 8 px · `--sp-3` 12 px · `--sp-4` 16 px · `--sp-6` 24 px · `--sp-8` 32 px · `--sp-12` 48 px · `--sp-16` 64 px
- **Abstand zwischen Abschnitten:** `--sp-12` (48 px), auf der Startseite `--sp-16`.
- **Inhaltsbreite:** 42 rem für Text; 64 rem für Kursübersichten (Kartenraster).
- **Lektionslayout ab 960 px:** links eine schmale Kapitelnavigation (16 rem), rechts der Inhalt. Darunter einspaltig, Navigation klappt ein.

## 4. Form und Tiefe

- **Radien:** `--r-sm` 6 px (Buttons, Eingaben, Badges) · `--r-md` 10 px (Karten, Boxen) · `--r-full` (Fortschrittsbalken, Pillen)
- **Schatten:** nur einer, `--shadow`: `0 1px 3px rgb(15 23 42 / .08)`. Karten heben sich vor allem über Rahmen ab, nicht über Schatten.

## 5. Komponenten

### Buttons
| Variante | Aussehen | Wann |
|---|---|---|
| Primär | Fläche `--c-primary`, weiße Schrift | Genau einer pro Seite: nächster Lernschritt |
| Sekundär | Rahmen `--c-primary`, transparente Fläche | „Zurück“, „Übersicht“ |
| Still | Nur Text in `--c-primary` | Nebenaktionen |

Zustände: Hover dunkler (`filter: brightness(.92)`), Fokus 3-px-Ring in `--c-primary` mit 2 px Abstand, deaktiviert 50 % Deckkraft und `cursor: not-allowed`. Mindesthöhe 44 px (Touch).

### Lernelemente (das Herzstück)
- **Lektionskopf:** Kursname (klein, gedämpft) → H1 → Zeile mit Dauer („15 Min.“, mit SVG-Uhr-Icon) und Schwierigkeit → Fortschrittsbalken („Lektion 2 von 6“).
- **Lernziel-Box:** Hintergrund `--c-primary-soft`, Titel „Das kannst du danach“, 2–4 Punkte, Formulierung als Kann-Satz.
- **Merke-Box:** Hintergrund `--c-accent-soft`, linker Rand 4 px `--c-accent`. Maximal eine pro Abschnitt.
- **Achtung-Box:** linker Rand `--c-warning` für typische Fehler.
- **Selbsttest:** Frage in einer Karte, Lösung in `<details>`/`<summary>` („Lösung anzeigen“) – erst selbst denken, dann prüfen.
- **Fortschrittsbalken:** Höhe 8 px, Hintergrund `--c-border`, Füllung `--c-primary`; bei 100 % wechselt die Füllung zu `--c-accent` und es erscheint „Geschafft!“.
- **Lektionsliste:** erledigte Lektionen mit Häkchen in `--c-success`, aktuelle Lektion fett mit `--c-primary-soft`-Hintergrund.
- **Lektionsende:** kurze Zusammenfassung (3 Sätze), dann der primäre Button zur nächsten Lektion.

### Karten (Kursübersicht)
Fläche `--c-surface`, Rahmen 1 px `--c-border`, Radius `--r-md`, Innenabstand `--sp-6`. Inhalt: Titel, ein Satz Beschreibung, Dauer, Fortschritt. Karten unterscheiden sich durch echten Inhalt – nicht drei gleich aussehende Platzhalter-Kacheln.

### Navigation und Fußzeile
- Kopfzeile: Kursname links, Links „Kurse“, „Über“ rechts; aktiver Link unterstrichen in `--c-primary`.
- Brotkrumen über dem Lektionstitel: Startseite › Kurs › Lektion.
- Fußzeile: schlicht, `--fs-sm`, gedämpfte Farbe; Impressum/Datenschutz.

### Links
Farbe `--c-primary`, unterstrichen (Unterstrich 1 px, Abstand 3 px). Hover: Unterstrich 2 px.

## 6. Bilder und Icons

- **Icons:** ein Set – [Lucide](https://lucide.dev) (SVG, Strichstärke 2, 20 px). Keine Emojis als Icons.
- **Abbildungen:** Screenshots und Diagramme mit Rahmen `--c-border` und Radius `--r-md`, immer mit Bildunterschrift und Alt-Text.
- **Keine Stockfotos** zur Dekoration. Jedes Bild muss etwas erklären.

## 7. Was vermieden wird

Farbverläufe, Glas-Effekte, Text in Verlaufsfarbe, alles zentriert, blinkende Animationen, mehrere gleichrangige Buttons nebeneinander, Textwände ohne Zwischenüberschrift.

## 8. Umsetzung auf GitHub Pages

```
/
├── DESIGN.md
├── index.html            ← Kursübersicht
├── lektion-1.html
└── assets/
    └── design.css        ← alle Tokens und Komponenten
```

In jede Seite: `<link rel="stylesheet" href="assets/design.css">`. Dunkelmodus folgt automatisch der Systemeinstellung (`prefers-color-scheme`).
