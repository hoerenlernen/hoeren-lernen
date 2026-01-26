# AUFGABE: Soul-Sammelband

## Dein Arbeitsverzeichnis

```
/Users/gr/tmp/Soul/
```

**ARBEITE NUR HIER. Keine anderen Verzeichnisse.**

---

## Lies zuerst diese Dateien

1. `../VISION.md` — Die Kernidee, Widmung, Prinzipien
2. `../STIL_LEITFADEN.md` — Ton, Sprache, Formatierung
3. `../REFERENZ_AUSZUEGE.md` — Konkrete Beispiele aus Kind_of_Blue

---

## Status der Einzelbücher

| Buch | Zeilen | Status |
|------|--------|--------|
| Whats_Going_On_Komplett.tex | 1139 | ✅ VOLLSTÄNDIG |
| Innervisions_Komplett.tex | 1138 | ✅ VOLLSTÄNDIG |
| Sign_o_the_Times_Komplett.tex | 1380 | ✅ VOLLSTÄNDIG |

**Alle Einzelbücher sind vollständig!**

Du musst nur die Genre-Einführung schreiben und den Sammelband erstellen.

---

## Deine Aufgaben (in dieser Reihenfolge)

### Schritt 1: Genre-Einführung schreiben

Erstelle `Soul_Einfuehrung.tex` (~1.000-1.500 Zeilen):

**Inhalt:**

1. **Was ist Soul?**
   - Die Stimme, die Emotion, die Wahrheit
   - Soul als Brücke zwischen Gospel und Weltlichem
   - "Soul" = die Seele zeigen

2. **Die Wurzeln**
   - Gospel (die Kirche, die Stimmen, die Ekstase)
   - R&B (der Rhythmus, der Beat)
   - Blues (die Traurigkeit, die Wahrheit)
   - Motown, Stax, Philadelphia Sound

3. **Die drei Alben und warum diese**
   - What's Going On (1971): Der Protest
     - Marvin Gaye gegen Motown
     - Vietnam, Ökologie, Spiritualität
   - Innervisions (1973): Die Vision
     - Stevie Wonder als Genie
     - Synthesizer und Botschaft
   - Sign o' the Times (1987): Die Vollendung
     - Prince als kompletter Künstler
     - Alles auf einmal: Funk, Rock, Pop, Soul

4. **Der Bogen: 1971 → 1973 → 1987**
   - Vom Protest zur Vision zur Synthese
   - Drei Genies, drei Momente, ein Gefühl

5. **Zeitleiste**
   - Soul-Geschichte (1955-1990)
   - Motown, Stax, Philly, Minneapolis

### Schritt 2: Content-Dateien erstellen

Extrahiere aus jedem Einzelbuch den Inhalt OHNE Preamble:

- `Whats_Going_On_Content.tex`
- `Innervisions_Content.tex`
- `Sign_o_the_Times_Content.tex`

### Schritt 3: Sammelband zusammenführen

Erstelle `Soul_Sammelband.tex`:

```latex
%!TEX program = xelatex
\documentclass[11pt,a4paper]{article}

% === PREAMBLE ===
% Farben: Warme Töne, Gold, Violett

\graphicspath{{../soul_images/}{../images/}}

\begin{document}

% === TITELSEITE ===
% "HÖREN LERNEN: SOUL"
% "Drei Alben, die Soul veränderten"

% === INHALTSVERZEICHNIS ===

% === EINFÜHRUNG ===
\input{Soul_Einfuehrung}

% === BUCH 1: WHAT'S GOING ON ===
\input{Whats_Going_On_Content}

% === BUCH 2: INNERVISIONS ===
\input{Innervisions_Content}

% === BUCH 3: SIGN O' THE TIMES ===
\input{Sign_o_the_Times_Content}

% === ANHANG ===
% Glossar, Quellen, Bildnachweis, Widmung

\end{document}
```

### Schritt 4: Kompilieren und prüfen

```bash
cd /Users/gr/tmp/Soul
xelatex Soul_Sammelband.tex
xelatex Soul_Sammelband.tex
```

---

## Qualitätskriterien

- [ ] Soul_Einfuehrung.tex existiert (~1.000+ Zeilen)
- [ ] Alle 3 Content-Dateien existieren
- [ ] Soul_Sammelband.tex kompiliert ohne Fehler
- [ ] Widmung am Ende

---

## Erwarteter Umfang

| Datei | Zeilen |
|-------|--------|
| Whats_Going_On_Content.tex | ~1.060 |
| Innervisions_Content.tex | ~1.060 |
| Sign_o_the_Times_Content.tex | ~1.300 |
| Soul_Einfuehrung.tex | ~1.200 |
| Soul_Sammelband.tex (Rahmen) | ~500 |
| **Gesamt** | **~5.100** |

---

## Bilder

Bilder liegen in: `../soul_images/`

```latex
\graphicspath{{../soul_images/}{../images/}}
```

**Hinweis:** Der Ordner `soul_images` existiert, ist aber möglicherweise leer.
Prüfe, welche Bilder vorhanden sind:
```bash
ls ../soul_images/
```

Falls Bilder fehlen, nutze `../images/` oder verzichte auf Bilder für Soul
(mit Platzhaltern oder Fokus auf Text).

---

## Besonderheiten Soul

**Marvin Gaye:** What's Going On war ein Kampf gegen Motown. Berry Gordy
wollte das Album nicht veröffentlichen. Marvin drohte, nie wieder
aufzunehmen. Diese Geschichte ist essentiell.

**Stevie Wonder:** Mit 21 handelte er einen Vertrag aus, der ihm
volle kreative Kontrolle gab. Er spielte fast alle Instrumente selbst.
Das war 1971 unerhört.

**Prince:** Sign o' the Times war ursprünglich ein Dreifach-Album.
Die Plattenfirma zwang ihn zu kürzen. Die Vielfalt des Albums
(16 Tracks, 16 Stile) ist das Thema.

---

*Viel Erfolg, Claude-Soul!*
