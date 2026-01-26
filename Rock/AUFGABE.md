# AUFGABE: Rock-Sammelband

## Dein Arbeitsverzeichnis

```
/Users/gr/tmp/Rock/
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
| Velvet_Underground_Komplett.tex | 1261 | ✅ VOLLSTÄNDIG |
| Ziggy_Stardust_Komplett.tex | 1156 | ⚠️ 1 Sektion fehlt |
| Nevermind_Komplett.tex | 1095 | ⚠️ 1 Sektion fehlt |

### Fehlende Sektionen

**Ziggy_Stardust_Komplett.tex:**
- [ ] "Quellen und Literatur" fehlt

**Nevermind_Komplett.tex:**
- [ ] "Quellen und Literatur" fehlt

---

## Deine Aufgaben (in dieser Reihenfolge)

### Schritt 1: Fehlende Sektionen ergänzen

#### Ziggy_Stardust_Komplett.tex

Füge hinzu:

```latex
\section{Quellen und Literatur}

\textbf{Bücher:}
\begin{itemize}[leftmargin=2em]
\item David Bowie \& Mick Rock: \textit{Moonage Daydream: The Life and Times
      of Ziggy Stardust}. Universe Publishing, 2005.
\item Dylan Jones: \textit{David Bowie: A Life}. Preface Publishing, 2017.
\item Simon Reynolds: \textit{Shock and Awe: Glam Rock and Its Legacy}.
      Dey Street Books, 2016.
\end{itemize}

\textbf{Dokumentarfilme:}
\begin{itemize}[leftmargin=2em]
\item \textit{Ziggy Stardust and the Spiders from Mars} (1973/1979,
      Regie: D.A. Pennebaker)
\item \textit{David Bowie: Five Years} (2013, BBC)
\end{itemize}
```

#### Nevermind_Komplett.tex

Füge hinzu:

```latex
\section{Quellen und Literatur}

\textbf{Bücher:}
\begin{itemize}[leftmargin=2em]
\item Michael Azerrad: \textit{Come As You Are: The Story of Nirvana}.
      Doubleday, 1993.
\item Charles R. Cross: \textit{Heavier Than Heaven: A Biography of Kurt Cobain}.
      Hyperion, 2001.
\item Gillian G. Gaar: \textit{Entertain Us: The Rise of Nirvana}.
      Jawbone Press, 2012.
\end{itemize}

\textbf{Dokumentarfilme:}
\begin{itemize}[leftmargin=2em]
\item \textit{Kurt Cobain: Montage of Heck} (2015, Regie: Brett Morgen)
\item \textit{Classic Albums: Nirvana – Nevermind} (2005, Eagle Rock)
\end{itemize}
```

### Schritt 2: Genre-Einführung schreiben

Erstelle `Rock_Einfuehrung.tex` (~1.000-1.500 Zeilen):

**Inhalt:**

1. **Was ist Rock?**
   - Die Rebellion, die Energie, die Haltung
   - Rock als Lebensgefühl
   - Von der Tanzmusik zur Kunstform

2. **Die Wurzeln**
   - Blues (Chuck Berry, Little Richard)
   - R&B und Rock'n'Roll (Elvis, Buddy Holly)
   - British Invasion (Beatles, Stones)

3. **Die drei Alben und warum diese**
   - The Velvet Underground & Nico (1967): Die Avantgarde
     - "Jeder, der das Album kaufte, gründete eine Band"
   - Ziggy Stardust (1972): Die Transformation
     - Glam, Persona, Theater
   - Nevermind (1991): Die Explosion
     - Punk trifft Mainstream, Grunge

4. **Der Bogen: 1967 → 1972 → 1991**
   - Von der Underground-Kunst zum Weltphänomen
   - Wie jedes Album das nächste ermöglichte

5. **Zeitleiste**
   - Wichtige Rock-Momente (1955-1995)

### Schritt 3: Content-Dateien erstellen

Extrahiere aus jedem Einzelbuch den Inhalt OHNE Preamble:

- `Velvet_Underground_Content.tex`
- `Ziggy_Stardust_Content.tex`
- `Nevermind_Content.tex`

### Schritt 4: Sammelband zusammenführen

Erstelle `Rock_Sammelband.tex`:

```latex
%!TEX program = xelatex
\documentclass[11pt,a4paper]{article}

% === PREAMBLE ===
% Farben: Schwarz, Rot, Gold oder ähnlich

\graphicspath{{../rock_images/}{../images/}}

\begin{document}

% === TITELSEITE ===
% "HÖREN LERNEN: ROCK"
% "Drei Alben, die Rock veränderten"

% === INHALTSVERZEICHNIS ===

% === EINFÜHRUNG ===
\input{Rock_Einfuehrung}

% === BUCH 1: VELVET UNDERGROUND ===
\input{Velvet_Underground_Content}

% === BUCH 2: ZIGGY STARDUST ===
\input{Ziggy_Stardust_Content}

% === BUCH 3: NEVERMIND ===
\input{Nevermind_Content}

% === ANHANG ===
% Glossar, Quellen, Bildnachweis, Widmung

\end{document}
```

### Schritt 5: Kompilieren und prüfen

```bash
cd /Users/gr/tmp/Rock
xelatex Rock_Sammelband.tex
xelatex Rock_Sammelband.tex
```

---

## Qualitätskriterien

- [ ] Ziggy_Stardust hat "Quellen und Literatur"
- [ ] Nevermind hat "Quellen und Literatur"
- [ ] Rock_Einfuehrung.tex existiert (~1.000+ Zeilen)
- [ ] Alle 3 Content-Dateien existieren
- [ ] Rock_Sammelband.tex kompiliert ohne Fehler
- [ ] Widmung am Ende

---

## Erwarteter Umfang

| Datei | Zeilen |
|-------|--------|
| Velvet_Underground_Content.tex | ~1.180 |
| Ziggy_Stardust_Content.tex | ~1.080 |
| Nevermind_Content.tex | ~1.020 |
| Rock_Einfuehrung.tex | ~1.200 |
| Rock_Sammelband.tex (Rahmen) | ~500 |
| **Gesamt** | **~5.000** |

---

## Bilder

Bilder liegen in: `../rock_images/`

```latex
\graphicspath{{../rock_images/}{../images/}}
```

---

*Viel Erfolg, Claude-Rock!*
