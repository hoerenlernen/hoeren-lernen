# Rock

Die Rock-Trilogie: Drei Alben, die Rock veränderten.

## Alben

1. **The Velvet Underground & Nico** (1967)
2. **David Bowie** - The Rise and Fall of Ziggy Stardust (1972)
3. **Nirvana** - Nevermind (1991)

## Dateien

| Datei | Beschreibung |
|-------|--------------|
| `*_Content.tex` | Der eigentliche Inhalt. Wird von Komplett und Sammelband eingebunden. |
| `*_Komplett.tex` | Einzelbuch für ein Album (standalone, kompilierbar). |
| `Rock_Sammelband.tex` | Alle 3 Alben in einem Buch. |
| `Rock_Einfuehrung.tex` | Einführung ins Genre Rock. |

## Kompilieren

```bash
xelatex Rock_Sammelband.tex           # Alle 3 Alben
xelatex Velvet_Underground_Komplett.tex   # Nur Velvet Underground
```

## Hinweis

Die `*_Content.tex` Dateien sind **nicht** direkt kompilierbar - sie werden von den Komplett- und Sammelband-Dateien eingebunden.
