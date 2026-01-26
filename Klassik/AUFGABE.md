# AUFGABE: Klassik-Sammelband

## Dein Arbeitsverzeichnis

```
/Users/gr/tmp/Klassik/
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
| Bach_Goldberg_Variationen_Komplett.tex | 1307 | ⚠️ 1 Sektion fehlt |
| Mozart_Haydn_Wiener_Klassik_Komplett.tex | 1301 | ⚠️ 2 Sektionen fehlen |
| Beethoven_Neunte_Komplett.tex | 1641 | ⚠️ 2 Sektionen fehlen |
| Hoeren_Lernen_Klassik_Sammelband.tex | 1107 | 📝 Existierender Sammelband |

### Fehlende Sektionen

**Bach_Goldberg_Variationen_Komplett.tex:**
- [ ] "Quellen und Literatur" fehlt

**Mozart_Haydn_Wiener_Klassik_Komplett.tex:**
- [ ] "Empfohlene Versionen" fehlt
- [ ] "Quellen und Literatur" fehlt

**Beethoven_Neunte_Komplett.tex:**
- [ ] "Empfohlene Versionen" fehlt
- [ ] "Quellen und Literatur" fehlt

---

## Deine Aufgaben (in dieser Reihenfolge)

### Schritt 1: Fehlende Sektionen ergänzen

#### Bach_Goldberg_Variationen_Komplett.tex

Füge hinzu:

```latex
\section{Quellen und Literatur}

\textbf{Bücher:}
\begin{itemize}[leftmargin=2em]
\item Peter Williams: \textit{Bach: The Goldberg Variations}.
      Cambridge University Press, 2001.
\item Christoph Wolff: \textit{Johann Sebastian Bach: The Learned Musician}.
      W.W. Norton, 2000.
\end{itemize}

\textbf{Dokumentarfilme:}
\begin{itemize}[leftmargin=2em]
\item \textit{Glenn Gould: Off the Record / On the Record} (1959/1960,
      National Film Board of Canada)
\item \textit{Glenn Gould: Hereafter} (2006, Regie: Bruno Monsaingeon)
\end{itemize}
```

#### Mozart_Haydn_Wiener_Klassik_Komplett.tex

Füge hinzu:

```latex
\section{Empfohlene Versionen}

\textbf{Haydns "Kaiser-Quartett":}
\begin{itemize}[leftmargin=2em]
\item Alban Berg Quartett (EMI/Warner) — Referenz-Aufnahme
\item Emerson String Quartet (DG) — Moderner, brillanter
\end{itemize}

\textbf{Mozarts "Große g-Moll-Sinfonie":}
\begin{itemize}[leftmargin=2em]
\item Nikolaus Harnoncourt / Concentus Musicus (historisch informiert)
\item Bruno Walter / Columbia Symphony (klassische Interpretation)
\item John Eliot Gardiner / English Baroque Soloists (auf Originalinstrumenten)
\end{itemize}

\textbf{Streaming-Hinweis:}\\
Bei Klassik ist die Aufnahme entscheidend. Prüfe immer, welcher Dirigent
und welches Orchester es ist — nicht nur "Mozart: Symphony No. 40".
```

```latex
\section{Quellen und Literatur}

\textbf{Bücher:}
\begin{itemize}[leftmargin=2em]
\item H.C. Robbins Landon: \textit{Haydn: Chronicle and Works}.
      5 Bände, Thames and Hudson, 1976-1980.
\item Maynard Solomon: \textit{Mozart: A Life}. Harper Perennial, 1995.
\end{itemize}

\textbf{Dokumentarfilme:}
\begin{itemize}[leftmargin=2em]
\item \textit{In Search of Haydn} (2012, Regie: Phil Grabsky)
\item \textit{Mozart: Das wahre Leben} (2019, Arte)
\end{itemize}
```

#### Beethoven_Neunte_Komplett.tex

Füge hinzu:

```latex
\section{Empfohlene Versionen}

\textbf{Die Referenz-Aufnahmen:}
\begin{itemize}[leftmargin=2em]
\item Wilhelm Furtwängler / Bayreuth 1951 (EMI) — Die legendäre Live-Aufnahme
\item Carlos Kleiber / Wiener Philharmoniker (DG) — Brillant, energetisch
\item John Eliot Gardiner / Orchestre Révolutionnaire et Romantique (Archiv)
      — Auf Originalinstrumenten, wie Beethoven es hörte
\end{itemize}

\textbf{Für Einsteiger:}
\begin{itemize}[leftmargin=2em]
\item Herbert von Karajan / Berliner Philharmoniker (DG, 1962) —
      Der Klassiker, opulent
\item Leonard Bernstein / Wiener Philharmoniker (DG, 1989) —
      Berlin-Konzert nach dem Mauerfall, "Ode an die Freiheit"
\end{itemize}

\textbf{Vorsicht:}\\
Es gibt hunderte Aufnahmen der Neunten. Qualität variiert stark.
Vermeide Budget-Labels ohne genannte Interpreten.
```

```latex
\section{Quellen und Literatur}

\textbf{Bücher:}
\begin{itemize}[leftmargin=2em]
\item Jan Swafford: \textit{Beethoven: Anguish and Triumph}.
      Houghton Mifflin Harcourt, 2014.
\item Maynard Solomon: \textit{Beethoven}. Schirmer Books, 1977.
\item Esteban Buch: \textit{Beethovens Neunte: Eine Biographie}.
      Propyläen, 2000.
\end{itemize}

\textbf{Dokumentarfilme:}
\begin{itemize}[leftmargin=2em]
\item \textit{Beethoven's Ninth: Symphony for the World} (2003, Regie: Kerry Candaele)
\item \textit{Following the Ninth} (2013, Regie: Kerry Candaele)
\end{itemize}
```

### Schritt 2: Prüfe den existierenden Sammelband

`Hoeren_Lernen_Klassik_Sammelband.tex` existiert bereits.

**Prüfe:**
1. Enthält er alle drei Bücher?
2. Hat er eine Einführung?
3. Kompiliert er?

**Falls unvollständig:** Überarbeite oder erstelle neu.

### Schritt 3: Genre-Einführung schreiben (falls fehlend)

Falls keine Einführung existiert, erstelle `Klassik_Einfuehrung.tex` (~1.000-1.500 Zeilen):

**Inhalt:**

1. **Was ist klassische Musik?**
   - Keine elitäre Definition
   - Musik, die Jahrhunderte überlebt
   - Warum diese Musik immer noch berührt

2. **Die Epochen**
   - Barock (1600-1750): Bach, Händel, Vivaldi
   - Wiener Klassik (1750-1820): Haydn, Mozart, Beethoven
   - Romantik (1820-1900): Schubert, Brahms, Wagner
   - (Kurzer Überblick, kein Lehrbuch)

3. **Die drei Werke und warum diese**
   - Goldberg-Variationen: Bach, das Klavier, die Struktur
   - Wiener Klassik: Haydn und Mozart, die Perfektion
   - Die Neunte: Beethoven, das Übermenschliche

4. **Der Bogen: 1741 → 1791 → 1824**
   - Vom Barock zur Klassik zur Romantik
   - Eine Reise durch 80 Jahre Musikgeschichte

5. **Zeitleiste**
   - Wichtige Werke und Daten (1685-1827)

### Schritt 4: Content-Dateien erstellen (falls nötig)

Falls der Sammelband überarbeitet wird:

- `Bach_Goldberg_Content.tex`
- `Mozart_Haydn_Content.tex`
- `Beethoven_Neunte_Content.tex`

### Schritt 5: Sammelband fertigstellen

Entweder den existierenden `Hoeren_Lernen_Klassik_Sammelband.tex` vervollständigen
oder neu erstellen:

```latex
%!TEX program = xelatex
\documentclass[11pt,a4paper]{article}

% === PREAMBLE ===
% Farben: Klassisch, Gold, Bordeaux

\graphicspath{{../images/}}

\begin{document}

% === TITELSEITE ===
% "HÖREN LERNEN: KLASSIK"

% === INHALTSVERZEICHNIS ===

% === EINFÜHRUNG ===
\input{Klassik_Einfuehrung}

% === BUCH 1: BACH ===
\input{Bach_Goldberg_Content}

% === BUCH 2: HAYDN/MOZART ===
\input{Mozart_Haydn_Content}

% === BUCH 3: BEETHOVEN ===
\input{Beethoven_Neunte_Content}

% === ANHANG ===
% Glossar, Quellen, Bildnachweis, Widmung

\end{document}
```

### Schritt 6: Kompilieren und prüfen

```bash
cd /Users/gr/tmp/Klassik
xelatex Klassik_Sammelband.tex
xelatex Klassik_Sammelband.tex
```

---

## Qualitätskriterien

- [ ] Bach_Goldberg hat "Quellen und Literatur"
- [ ] Mozart_Haydn hat "Empfohlene Versionen" und "Quellen"
- [ ] Beethoven_Neunte hat "Empfohlene Versionen" und "Quellen"
- [ ] Klassik_Einfuehrung.tex existiert (~1.000+ Zeilen)
- [ ] Sammelband kompiliert ohne Fehler
- [ ] Widmung am Ende

---

## Erwarteter Umfang

| Datei | Zeilen |
|-------|--------|
| Bach_Goldberg_Content.tex | ~1.230 |
| Mozart_Haydn_Content.tex | ~1.230 |
| Beethoven_Neunte_Content.tex | ~1.560 |
| Klassik_Einfuehrung.tex | ~1.200 |
| Sammelband (Rahmen) | ~500 |
| **Gesamt** | **~5.700** |

---

## Bilder

Bilder liegen in: `../images/`

```latex
\graphicspath{{../images/}}
```

---

## Besonderheiten Klassik

**Glenn Gould:** Die Goldberg-Variationen sind untrennbar mit Gould verbunden.
Seine zwei Aufnahmen (1955 und 1981) sind beide legendär. Erkläre den Unterschied.

**Haydn und Mozart:** Das Mozart/Haydn-Buch ist ungewöhnlich — zwei Komponisten,
ein Buch. Die Freundschaft zwischen ihnen ist der Schlüssel.

**Die Neunte:** Beethovens Taubheit ist zentral. Er hörte seine größte
Symphonie nie. Diese Tragödie gehört in die Geschichte.

---

*Viel Erfolg, Claude-Klassik!*
