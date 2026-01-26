# AUFGABE: Jazz-Sammelband

## Dein Arbeitsverzeichnis

```
/Users/gr/tmp/Jazz/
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
| Kind_of_Blue_Komplett.tex | 1492 | ✅ VOLLSTÄNDIG |
| A_Love_Supreme_Komplett.tex | 1230 | ✅ VOLLSTÄNDIG |
| Bitches_Brew_Komplett.tex | 1194 | ⚠️ 1 Sektion fehlt |

### Fehlende Sektionen

**Bitches_Brew_Komplett.tex:**
- [ ] "Die unsichtbaren Helden" fehlt
  - Teo Macero (Produzent — hier besonders wichtig!)
  - Toningenieur
  - Studio, Label

---

## Deine Aufgaben (in dieser Reihenfolge)

### Schritt 1: Fehlende Sektion ergänzen

Füge in `Bitches_Brew_Komplett.tex` die Sektion "Die unsichtbaren Helden" hinzu.

**Wichtig für Bitches Brew:**
- Teo Macero war hier CO-SCHÖPFER, nicht nur Produzent
- Er schnitt 40+ Stunden Material auf 2 LPs zusammen
- Er fügte Stücke zusammen, die nie zusammen gespielt wurden
- Ohne Macero kein Bitches Brew!

Beispiel aus Kind_of_Blue:
```latex
\section{Die unsichtbaren Helden}

Musik entsteht nicht nur durch Musiker. Hinter [Album] standen Menschen,
die du nie auf dem Cover siehst.

\musiker{Teo Macero}{Produzent}{%
[Beschreibung seiner Rolle...]
}
```

### Schritt 2: Genre-Einführung schreiben

Erstelle `Jazz_Einfuehrung.tex` (~1.000-1.500 Zeilen):

**Inhalt:**
1. **Was ist Jazz?**
   - Keine akademische Definition
   - Persönlich: "Jazz ist..."
   - Die Freiheit, die Improvisation, das Gespräch

2. **Die Wurzeln**
   - Blues (die Emotion)
   - Ragtime (die Technik)
   - New Orleans (der Schmelztiegel)
   - Kurze Geschichte: Swing → Bebop → Cool → Modal → Free

3. **Die drei Alben und warum diese**
   - Kind of Blue (1959): Die Geburt des Modal Jazz
   - A Love Supreme (1965): Die spirituelle Suche
   - Bitches Brew (1970): Die Explosion — Fusion
   - Warum diese Reihenfolge? Ein Bogen über 11 Jahre

4. **Zeitleiste**
   - Tabelle mit wichtigen Daten (1920-1975)

5. **Wie man diese Bücher benutzt**
   - Das fünfmalige Hören
   - Die Reihenfolge

### Schritt 3: Content-Dateien erstellen

Extrahiere aus jedem Einzelbuch den Inhalt OHNE Preamble:

```latex
% Kind_of_Blue_Content.tex
% Ohne \documentclass, \usepackage, \begin{document}
% Nur der Inhalt von der Titelseite bis zum Ende
```

Erstelle:
- `Kind_of_Blue_Content.tex`
- `A_Love_Supreme_Content.tex`
- `Bitches_Brew_Content.tex`

### Schritt 4: Sammelband zusammenführen

Erstelle `Jazz_Sammelband.tex`:

```latex
%!TEX program = xelatex
\documentclass[11pt,a4paper]{article}

% === GEMEINSAME PREAMBLE ===
% [Kopiere die Preamble aus Kind_of_Blue_Komplett.tex]
% Passe an: Titel, Farben (deepblue, etc.)

\graphicspath{{../images/}}

\begin{document}

% === TITELSEITE SAMMELBAND ===
% "HÖREN LERNEN: JAZZ"
% "Drei Alben, die Jazz veränderten"

% === INHALTSVERZEICHNIS ===
\tableofcontents

% === EINFÜHRUNG ===
\input{Jazz_Einfuehrung}

% === BUCH 1: KIND OF BLUE ===
\input{Kind_of_Blue_Content}

% === BUCH 2: A LOVE SUPREME ===
\input{A_Love_Supreme_Content}

% === BUCH 3: BITCHES BREW ===
\input{Bitches_Brew_Content}

% === ANHANG (GEMEINSAM) ===
\appendix
% Glossar (zusammengeführt)
% Quellen und Literatur (zusammengeführt)
% Bildnachweis (zusammengeführt)

% === WIDMUNG ===
\vfill
\begin{center}
Für meine Kinder mit {\color{gold}\heartsuit}
...
\end{center}

\end{document}
```

### Schritt 5: Kompilieren und prüfen

```bash
cd /Users/gr/tmp/Jazz
xelatex Jazz_Sammelband.tex
xelatex Jazz_Sammelband.tex  # Zweimal für Inhaltsverzeichnis
```

---

## Qualitätskriterien

- [ ] Bitches_Brew hat jetzt "Die unsichtbaren Helden"
- [ ] Jazz_Einfuehrung.tex existiert (~1.000+ Zeilen)
- [ ] Alle 3 Content-Dateien existieren
- [ ] Jazz_Sammelband.tex kompiliert ohne Fehler
- [ ] PDF enthält alle 3 Bücher vollständig
- [ ] Widmung am Ende

---

## Erwarteter Umfang

| Datei | Zeilen |
|-------|--------|
| Kind_of_Blue_Content.tex | ~1.400 |
| A_Love_Supreme_Content.tex | ~1.150 |
| Bitches_Brew_Content.tex | ~1.150 |
| Jazz_Einfuehrung.tex | ~1.200 |
| Jazz_Sammelband.tex (Rahmen) | ~500 |
| **Gesamt** | **~5.400** |

---

## Bilder

Bilder liegen in: `../images/`

Der graphicspath ist bereits korrekt:
```latex
\graphicspath{{../images/}}
```

---

*Viel Erfolg, Claude-Jazz!*
