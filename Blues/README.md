# Blues

Die Blues-Trilogie: Von der Kreuzung zur Krönung.

## Alben

1. **Robert Johnson** - King of the Delta Blues Singers (1936-37)
2. **Muddy Waters** - At Newport 1960
3. **B.B. King** - Live at the Regal (1964)

## Dateien

| Datei | Beschreibung |
|-------|--------------|
| `*_Content.tex` | Der eigentliche Inhalt. Wird von Komplett und Sammelband eingebunden. |
| `*_Komplett.tex` | Einzelbuch für ein Album (standalone, kompilierbar). |
| `Blues_Sammelband.tex` | Alle 3 Alben in einem Buch. |
| `Blues_Einfuehrung.tex` | Einführung ins Genre Blues. |

## Kompilieren

```bash
xelatex Blues_Sammelband.tex      # Alle 3 Alben
xelatex Robert_Johnson_Komplett.tex   # Nur Robert Johnson
```

## Hinweis

Die `*_Content.tex` Dateien sind **nicht** direkt kompilierbar - sie werden von den Komplett- und Sammelband-Dateien eingebunden.
