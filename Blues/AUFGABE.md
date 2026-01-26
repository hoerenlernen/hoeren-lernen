# AUFGABE: Blues-Sammelband

## Dein Arbeitsverzeichnis

```
/Users/gr/tmp/Blues/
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
| Robert_Johnson_Komplett.tex | 1186 | ⚠️ 2 Sektionen fehlen |
| Muddy_Waters_Newport_Komplett.tex | 1127 | ⚠️ 2 Sektionen fehlen |
| BB_King_Live_Regal_Komplett.tex | 1240 | ⚠️ 1 Sektion fehlt |
| Blues_Komplett.tex | 1466 | 📝 Überarbeiten als Einführung |

### Fehlende Sektionen

**Robert_Johnson_Komplett.tex:**
- [ ] "Empfohlene Versionen" fehlt
  - Welche Remaster/Box-Sets empfehlen?
  - Vorsicht bei alten Pressungen?
- [ ] "Quellen und Literatur" fehlt

**Muddy_Waters_Newport_Komplett.tex:**
- [ ] "Wie man 1960 Musik hörte" fehlt
  - Vinyl, Radio, Jukebox
  - Folk-Revival, Newport Festival
- [ ] "Quellen und Literatur" fehlt

**BB_King_Live_Regal_Komplett.tex:**
- [ ] "Quellen und Literatur" fehlt

---

## Deine Aufgaben (in dieser Reihenfolge)

### Schritt 1: Fehlende Sektionen ergänzen

#### Robert_Johnson_Komplett.tex

Füge hinzu:

```latex
\section{Empfohlene Versionen}

\textbf{Die beste Version:}\\
"The Complete Recordings" (Columbia/Legacy, 1990) — Alle 29 Songs,
41 Takes, remastered von Steve Lasker.

\textbf{Alternativen:}
\begin{itemize}[leftmargin=2em]
\item "The Centennial Collection" (2011) — Neu remastered, besserer Klang
\item Streaming: Alle Plattformen haben die Complete Recordings
\end{itemize}

\textbf{Vorsicht:}\\
Budget-Compilations haben oft schlechte Überspielungen von
alten Schellack-Platten.
```

```latex
\section{Quellen und Literatur}

\textbf{Bücher:}
\begin{itemize}[leftmargin=2em]
\item Peter Guralnick: \textit{Searching for Robert Johnson}. Dutton, 1989.
\item Elijah Wald: \textit{Escaping the Delta}. Amistad, 2004.
\end{itemize}

\textbf{Dokumentarfilme:}
\begin{itemize}[leftmargin=2em]
\item \textit{The Search for Robert Johnson} (1992, Regie: Chris Hunt)
\end{itemize}
```

#### Muddy_Waters_Newport_Komplett.tex

Füge hinzu:

```latex
\section{Wie man 1960 Musik hörte}

1960 war das Jahr des Folk-Revivals. Newport war das Zentrum.

\subsection{Das Folk-Revival}

Junge, weiße College-Studenten entdeckten alte Musik neu.
Sie suchten nach "authentischer" Musik — Blues, Folk, Spirituals.

\textbf{Was das bedeutete:}
\begin{itemize}[leftmargin=2em]
\item Plattenlabels brachten alte Blues-Aufnahmen neu heraus
\item Festivals wie Newport wurden populär
\item Musiker wie Muddy Waters fanden ein neues Publikum
\end{itemize}

\subsection{Das Newport Folk Festival}

[Beschreibe das Festival, die Atmosphäre, das Publikum...]
```

#### BB_King_Live_Regal_Komplett.tex

Füge hinzu:

```latex
\section{Quellen und Literatur}

\textbf{Bücher:}
\begin{itemize}[leftmargin=2em]
\item B.B. King \& David Ritz: \textit{Blues All Around Me: The Autobiography
      of B.B. King}. Avon Books, 1996.
\item Charles Sawyer: \textit{The Arrival of B.B. King}. Da Capo, 1980.
\end{itemize}

\textbf{Dokumentarfilme:}
\begin{itemize}[leftmargin=2em]
\item \textit{B.B. King: The Life of Riley} (2012, Regie: Jon Brewer)
\end{itemize}
```

### Schritt 2: Blues_Komplett.tex überarbeiten

Die bestehende `Blues_Komplett.tex` enthält bereits eine Einführung.
Prüfe und überarbeite sie:

1. **Prüfe den Inhalt** — Was ist bereits vorhanden?
2. **Ergänze fehlende Sektionen:**
   - Was ist Blues? (Wurzeln, Geschichte)
   - Warum diese drei Alben?
   - Zeitleiste (1930-1970)
3. **Passe an** — Mache sie zur Genre-Einführung

Wenn nötig, erstelle `Blues_Einfuehrung.tex` separat.

### Schritt 3: Content-Dateien erstellen

Extrahiere aus jedem Einzelbuch den Inhalt OHNE Preamble:

- `Robert_Johnson_Content.tex`
- `Muddy_Waters_Content.tex`
- `BB_King_Content.tex`

### Schritt 4: Sammelband zusammenführen

Erstelle `Blues_Sammelband.tex`:

```latex
%!TEX program = xelatex
\documentclass[11pt,a4paper]{article}

% === PREAMBLE ===
% Farben: Erdtöne, Braun, Gold

\graphicspath{{../blues_images/}{../images/}}

\begin{document}

% === TITELSEITE ===
% "HÖREN LERNEN: BLUES"

% === INHALTSVERZEICHNIS ===

% === EINFÜHRUNG ===
\input{Blues_Einfuehrung}

% === BUCH 1: ROBERT JOHNSON ===
\input{Robert_Johnson_Content}

% === BUCH 2: MUDDY WATERS ===
\input{Muddy_Waters_Content}

% === BUCH 3: B.B. KING ===
\input{BB_King_Content}

% === ANHANG ===
% Glossar, Quellen, Bildnachweis, Widmung

\end{document}
```

### Schritt 5: Kompilieren und prüfen

```bash
cd /Users/gr/tmp/Blues
xelatex Blues_Sammelband.tex
xelatex Blues_Sammelband.tex
```

---

## Qualitätskriterien

- [ ] Robert_Johnson hat "Empfohlene Versionen" und "Quellen"
- [ ] Muddy_Waters hat "Wie man 1960 Musik hörte" und "Quellen"
- [ ] BB_King hat "Quellen und Literatur"
- [ ] Blues_Einfuehrung.tex existiert (~1.000+ Zeilen)
- [ ] Alle 3 Content-Dateien existieren
- [ ] Blues_Sammelband.tex kompiliert ohne Fehler
- [ ] Widmung am Ende

---

## Erwarteter Umfang

| Datei | Zeilen |
|-------|--------|
| Robert_Johnson_Content.tex | ~1.100 |
| Muddy_Waters_Content.tex | ~1.050 |
| BB_King_Content.tex | ~1.150 |
| Blues_Einfuehrung.tex | ~1.200 |
| Blues_Sammelband.tex (Rahmen) | ~500 |
| **Gesamt** | **~5.000** |

---

## Bilder

Bilder liegen in: `../blues_images/`

```latex
\graphicspath{{../blues_images/}{../images/}}
```

---

*Viel Erfolg, Claude-Blues!*
