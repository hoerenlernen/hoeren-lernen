# Soul

Die Soul-Trilogie: Vom Protest zur Vision zur Vollendung.

## Alben

1. **Marvin Gaye** - What's Going On (1971)
2. **Stevie Wonder** - Innervisions (1973)
3. **Prince** - Sign o' the Times (1987)

## Dateien

| Datei | Beschreibung |
|-------|--------------|
| `*_Content.tex` | Der eigentliche Inhalt. Wird von Komplett und Sammelband eingebunden. |
| `*_Komplett.tex` | Einzelbuch für ein Album (standalone, kompilierbar). |
| `Soul_Sammelband.tex` | Alle 3 Alben in einem Buch. |
| `Soul_Einfuehrung.tex` | Einführung ins Genre Soul. |

## Kompilieren

```bash
xelatex Soul_Sammelband.tex           # Alle 3 Alben
xelatex Whats_Going_On_Komplett.tex   # Nur What's Going On
```

## Hinweis

Die `*_Content.tex` Dateien sind **nicht** direkt kompilierbar - sie werden von den Komplett- und Sammelband-Dateien eingebunden.
