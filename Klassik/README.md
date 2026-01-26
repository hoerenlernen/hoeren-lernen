# Klassik

Die Klassik-Trilogie: Von Struktur zu Emotion zu Transzendenz.

## Werke

1. **J.S. Bach** - Goldberg-Variationen (1741)
2. **Mozart & Haydn** - Wiener Klassik (Streichquartette)
3. **Beethoven** - 9. Sinfonie (1824)

## Dateien

| Datei | Beschreibung |
|-------|--------------|
| `*_Content.tex` | Der eigentliche Inhalt. Wird von Komplett und Sammelband eingebunden. |
| `*_Komplett.tex` | Einzelbuch für ein Werk (standalone, kompilierbar). |
| `Hoeren_Lernen_Klassik_Sammelband.tex` | Alle 3 Werke in einem Buch. |
| `Klassik_Einfuehrung.tex` | Einführung ins Genre Klassik. |

## Kompilieren

```bash
xelatex Hoeren_Lernen_Klassik_Sammelband.tex  # Alle 3 Werke
xelatex Bach_Goldberg_Variationen_Komplett.tex    # Nur Bach
```

## Hinweis

Die `*_Content.tex` Dateien sind **nicht** direkt kompilierbar - sie werden von den Komplett- und Sammelband-Dateien eingebunden.
