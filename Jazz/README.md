# Jazz

Die Jazz-Trilogie: Von der Stille zur Explosion.

## Alben

1. **Miles Davis** - Kind of Blue (1959)
2. **John Coltrane** - A Love Supreme (1965)
3. **Miles Davis** - Bitches Brew (1970)

## Dateien

| Datei | Beschreibung |
|-------|--------------|
| `*_Content.tex` | Der eigentliche Inhalt. Wird von Komplett und Sammelband eingebunden. |
| `*_Komplett.tex` | Einzelbuch für ein Album (standalone, kompilierbar). |
| `Jazz_Sammelband.tex` | Alle 3 Alben in einem Buch. |
| `Jazz_Einfuehrung.tex` | Einführung ins Genre Jazz. |

## Kompilieren

```bash
xelatex Jazz_Sammelband.tex       # Alle 3 Alben
xelatex Kind_of_Blue_Komplett.tex # Nur Kind of Blue
```

## Hinweis

Die `*_Content.tex` Dateien sind **nicht** direkt kompilierbar - sie werden von den Komplett- und Sammelband-Dateien eingebunden.
