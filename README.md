# TradingCockpit Data Repository

Dieses Repository enthält ausschließlich die strukturierten TradingCockpit-Daten und HTML-Snapshots.
Es enthält **keinen** Plugin-, App- oder Credential-Code.

## Verbindliche Struktur

```text
├── README.md                      # Dokumentation der Repo-Struktur & Append-Only-Regeln
├── template/
│   └── briefing.template.html     # Unveränderliches HTML-Template (nur #cockpitData wird befüllt)
├── briefings/
│   ├── index.json                 # Manifest aller Briefings ("latest" + Liste "items")
│   └── archive/                   # Unveränderliche HTML-Snapshots (Append-Only: YYYY-MM-DD_HH-MM.html)
└── data/
    └── watchlist/
        ├── active.json            # Aktiver Portfolio- & Watchlist-Stand (Budget, Puffer, Tranchen, Einstiege)
        └── history/               # Unveränderliches Archiv (Append-Only: YYYY-MM-DD_HH-MM_<action>.json)
```

## Regeln
1. **Append-Only:** Dateien unter `briefings/archive/` und `data/watchlist/history/` werden niemals überschrieben oder gelöscht.
2. **Template-Schutz:** `template/briefing.template.html` bleibt strukturell unverändert.
3. **Keine Secrets:** Tokens, Passwörter oder lokale Pfade gehören niemals in dieses Repository.
