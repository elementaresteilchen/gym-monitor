# Gym-Monitor – Auslastung fit+ Markkleeberg

Misst zwischen 06:00 und 23:00 Uhr alle 5 Minuten, wie viele Personen im Studio eingecheckt sind, und zeigt daraus Stoßzeiten, beste Trainingszeiten, eine Heatmap und den Tagesverlauf.

**Dashboard:** https://elementaresteilchen.github.io/gym-monitor/

```
cron-job.org ──► GitHub Actions ──► collect.py ──► fit+ API
  (alle 5 Min)        │
                      ▼
              Branch „data“ (CSV) ◄── index.html (GitHub Pages)
```

| Datei | Zweck |
|---|---|
| `collect.py` | ruft die Auslastung ab und speichert sie |
| `.github/workflows/collect.yml` | führt `collect.py` aus und schreibt in Branch `data` |
| `index.html` | Dashboard |
| [`DOKU.md`](DOKU.md) | **ausführliche technische Doku und Fehlersuche** |

Wenn etwas nicht klappt: zuerst [DOKU.md → Fehlersuche](DOKU.md#9-fehlersuche).

Alles läuft kostenlos (GitHub Actions/Pages für öffentliche Repositories, cron-job.org). Zugangsdaten liegen nur als GitHub-Secrets vor, nie im Code.
