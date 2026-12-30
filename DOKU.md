# Technische Doku & Fehlersuche

Diese Datei beschreibt, wie der Gym-Monitor aufgebaut ist, warum er so gebaut ist und was zu tun ist, wenn etwas nicht klappt. Sie ist so geschrieben, dass man sie auch ohne Vorwissen (oder einem KI-Assistenten als Kontext) geben kann.

Stand: 30.12.2026

---

## 1. Überblick

```
cron-job.org (alle 5 Min, 06:00–22:55 Uhr)
   │  POST …/actions/workflows/collect.yml/dispatches   (mit GitHub-Schlüssel)
   ▼
GitHub Actions: Workflow „Auslastung erfassen“ (.github/workflows/collect.yml)
   │  1. Code holen  2. Branch „data“ holen  3. collect.py  4. Speichern (git push)
   ▼
collect.py  ──GET──►  fit+ API (dnmq-rest.iconiq-solutions.com)
   │                  liefert checkins_number / maximum_checkins_number
   ▼
Branch „data“: data/JJJJ-MM.csv  +  data/index.json
   ▲
   │  liest per raw.githubusercontent.com (im Browser)
index.html auf GitHub Pages  ──►  https://elementaresteilchen.github.io/gym-monitor/
```

Kein eigener Server, keine Datenbank, alles kostenlos:

| Teil | Wo | Kosten |
|---|---|---|
| Auslöser alle 5 Minuten | cron-job.org (Konto des Besitzers) | kostenlos |
| Abruf + Speichern | GitHub Actions in diesem Repository | kostenlos (öffentliches Repository) |
| Messdaten | Branch `data` in diesem Repository | kostenlos |
| Dashboard | GitHub Pages aus Branch `main`, Ordner `/ (root)` | kostenlos |

## 2. Dateien im Repository

| Datei | Zweck |
|---|---|
| `collect.py` | Sammler: ruft die fit+ API ab, rechnet um, hängt eine Zeile an die Monats-CSV. Nur Python-Standardbibliothek. |
| `.github/workflows/collect.yml` | GitHub-Actions-Workflow, der `collect.py` ausführt und das Ergebnis in den Branch `data` schreibt. |
| `index.html` | Dashboard. Eine einzige Datei, rechnet alles im Browser. Nutzt Chart.js 4.4.1 von cdnjs. |
| `README.md` | Kurzer Einstieg. |
| `DOKU.md` | Diese Datei. |
| Branch `data` | Nur Messdaten (`data/*.csv`, `data/index.json`). Wird ausschließlich vom Workflow beschrieben. |

## 3. Die fit+ Schnittstelle

Die fit+ App (Bundle `de.fitapp24.fitplus2`) nutzt das Backend der Firma **iconiq** (`dnmq-rest.iconiq-solutions.com`). Die Adresse wurde am 15.10.2026 per Proxyman-Mitschnitt auf dem iPhone ermittelt.

**Abfrage des Studios (fit+ Markkleeberg):**

```http
GET https://dnmq-rest.iconiq-solutions.com/api/poi/poi::e1107d9c-ea47-4cad-87fb-91de4859ba43?detach=1&include=checkins_number%2Cservices%2Cmanager_profile%2Csub_project%2Csub_sub_project%2CuserRating%2Creferences.sub_sub_project%2Cintroduction.at_first_checkin%2Cintroduction.at_every_checkin%2Cintroduction.at_first_login&includeFlags=1
x-access-token: <Token, beginnt mit eyJ…>
x-lang: de
User-Agent: fit/16.84 (iPhone; iOS 27.0.1; Scale/3.00)
```

- `poi::e1107d9c-…` ist die interne ID des Studios.
- Antwort: JSON mit ca. 100 KB. Gebraucht werden nur zwei Felder:
  - `checkins_number` – aktuell eingecheckte Personen
  - `maximum_checkins_number` – vom Studio eingestelltes Maximum (40)
- Weitere Felder, die nützlich sein können: `hours_schedule` (Öffnungszeiten), `auto_checkout_time` (= 2), `prf_count` (vermutlich App-Nutzer des Studios), `act_rte_detailed` (Bewertungen).
- Eine andere Anfrage (`/api/projects/prj::a239afc4-…`) liefert in `application_settings.selected_locations` die IDs aller 393 fit+ Studios. Damit ließen sich andere Studios mit derselben Abfrage beobachten (nicht getestet).

**Token:** Ein JWT ohne Ablaufdatum (enthält nur `user` und `iat`). Es bleibt gültig, bis man sich in der App ab- und wieder anmeldet. Es steht als Secret `STATIC_TOKEN` im Repository.

**Login (Reserve, derzeit nicht eingerichtet):** `POST https://dnmq-rest.iconiq-solutions.com/auth/login?project=prj::…&appProject=prj::…` mit JSON-Body `{"username": …, "password": …, "projectId": …}`. Die Antwort enthält `token`. Wenn die Secrets `LOGIN_URL`, `LOGIN_BODY`, `LOGIN_TOKEN_PATH=token` gesetzt sind, meldet sich `collect.py` bei 401/403 selbst neu an.

### Wichtige Eigenheit: 2-Stunden-Check-in

In fit+ kann man sich **nicht auschecken**. Jede Person bleibt nach dem Check-in **systembedingt 2 Stunden** eingecheckt (`auto_checkout_time: 2`). Belegt durch die Daten (z. B. 16.10.: ab 06:25 konstant 4 Personen, um 08:13 schlagartig 0).

Folgen:
- `checkins_number` = Anzahl Check-ins der **letzten 2 Stunden**, nicht „wer gerade da ist“.
- Die echte Anwesenheit ist meist niedriger (grob × 0,6–0,7).
- Die Kurve hinkt etwa 20–30 Minuten hinterher.
- Nach 23 Uhr (Ladenschluss) steht noch bis ca. 01:00 Uhr eine Zahl > 0. Deshalb wird nur 06:00–23:00 gemessen.

Außerdem: Die **fit+ App selbst zeigt teils veraltete Werte** (am 19.10. zeigte sie 3, die API lieferte 7, vor Ort waren 7). Für Vergleiche immer in der App aktualisieren oder das Dashboard nehmen.

## 4. Der Sammler `collect.py`

Ablauf bei jedem Lauf:

1. **Öffnungszeit prüfen** (`is_open`): Außerhalb von `OPEN_HOURS` (Standard `06:00-23:00`, Zeitzone `Europe/Berlin`, Sommer-/Winterzeit wird beachtet) wird nichts abgerufen. Log: `Studio geschlossen – kein Abruf.`
2. **Token wählen**: `STATIC_TOKEN`, oder per Login, falls kein statisches Token gesetzt ist.
3. **Anfrage senden** (`http`): `{token}` in URL/Headern wird ersetzt. Timeout 30 s.
4. **Wiederholen bei kurzen Störungen**: Bei HTTP 429, 500, 502, 503, 504 und Verbindungsfehlern bis zu 3 Versuche (Pausen 5 s und 15 s, Konstante `RETRY_WAIT`).
5. **Werte lesen** (`get_path`): `VALUE_PATH=checkins_number`, `MAX_PATH=maximum_checkins_number`. Prozent = Personen ÷ Maximum × 100.
6. **Anhängen** (`append`): Zeile in `data/JJJJ-MM.csv`, `data/index.json` aktualisieren.

Fehlerverhalten:

| Situation | Verhalten | Lauf |
|---|---|---|
| fit+ antwortet nach 3 Versuchen immer noch 5xx/429 oder ist nicht erreichbar | `::warning::` im Log, Messung wird ausgelassen | grün |
| 401/403 (Token ungültig) | Fehlermeldung, ggf. automatischer Login (falls `LOGIN_*` gesetzt) | rot |
| Antwort ohne erwartete Felder | Fehlermeldung mit Auszug der Antwort | rot |

Alle Einstellungen kommen aus Umgebungsvariablen (im Workflow aus den Secrets):

| Secret | Wert für fit+ | Pflicht |
|---|---|---|
| `REQUEST_URL` | die URL aus Abschnitt 3 | ja |
| `REQUEST_HEADERS` | `{"x-access-token": "{token}", "x-lang": "de", "User-Agent": "fit/16.84 (iPhone; iOS 27.0.1; Scale/3.00)"}` | ja |
| `VALUE_PATH` | `checkins_number` | ja |
| `MAX_PATH` | `maximum_checkins_number` | ja |
| `STATIC_TOKEN` | das Token (`eyJ…`) | ja |
| `REQUEST_METHOD`, `REQUEST_BODY` | leer (GET) | nein |
| `LOGIN_URL`, `LOGIN_HEADERS`, `LOGIN_BODY`, `LOGIN_TOKEN_PATH` | nur für automatischen Neu-Login | nein |

Nicht als Secret, aber per Umgebungsvariable änderbar: `OPEN_HOURS` (z. B. `05:00-24:00` oder `immer`), `TIMEZONE`, `DATA_DIR`.

**Lokal testen** (braucht nur Python 3):

```bash
# macOS / Linux
export REQUEST_URL='https://dnmq-rest.iconiq-solutions.com/api/poi/poi::e1107d9c-ea47-4cad-87fb-91de4859ba43?detach=1&include=checkins_number&includeFlags=1'
export REQUEST_HEADERS='{"x-access-token": "{token}", "x-lang": "de"}'
export STATIC_TOKEN='eyJ…'
export VALUE_PATH=checkins_number MAX_PATH=maximum_checkins_number OPEN_HOURS=immer DATA_DIR=./testdaten
python3 collect.py
```

```bat
:: Windows (cmd) – nur doppelte Anführungszeichen, alles in eine Zeile
curl "https://dnmq-rest.iconiq-solutions.com/api/poi/poi::e1107d9c-ea47-4cad-87fb-91de4859ba43?detach=1&include=checkins_number&includeFlags=1" -H "x-access-token: DEIN_TOKEN" -H "x-lang: de" -o antwort.json
```

(In PowerShell `curl.exe` statt `curl` schreiben.)

## 5. Der Workflow `.github/workflows/collect.yml`

Auslöser:
- `workflow_dispatch` – von cron-job.org alle 5 Minuten (Hauptweg) und manuell über „Run workflow“.
- `schedule: */5 * * * *` – GitHubs eigener Zeitplan, nur noch Reserve. GitHub startet ihn sehr unzuverlässig (siehe Abschnitt 9).

Schritte:
1. **Code holen** – `actions/checkout@v5`.
2. **Daten-Branch holen** – `git ls-remote --exit-code` auf Branch `data`: Exit 0 → klonen, Exit 2 → Branch existiert nicht, neu anlegen (nur beim allerersten Lauf), alles andere → Netzproblem, bis zu 5 Versuche mit wachsender Pause.
3. **Auslastung abrufen** – `python3 collect.py` mit `DATA_DIR=store/data`.
4. **Speichern** – Commit „Messwert <Zeit>“ und Push nach `data`. Bei Konflikt `pull --rebase` und bis zu 5 Versuche. Ohne neue Daten (z. B. nachts) wird nichts committet.

`concurrency: collect` sorgt dafür, dass nie zwei Läufe gleichzeitig schreiben.

## 6. cron-job.org

Auftrag „gym-monitor“ im Konto des Besitzers:

| Einstellung | Wert |
|---|---|
| URL | `https://api.github.com/repos/elementaresteilchen/gym-monitor/actions/workflows/collect.yml/dispatches` |
| Zeitplan | Stunden 6–22, Minuten 0, 5, …, 55, alle Tage, Zeitzone Europe/Berlin |
| Methode | `POST` |
| Header `Authorization` | `Bearer github_pat_…` (fine-grained Token, nur Repository `gym-monitor`, Berechtigung **Actions: Read and write**) |
| Header `Accept` | `application/vnd.github+json` |
| Header `X-GitHub-Api-Version` | `2022-11-28` |
| Header `Content-Type` | `application/json` |
| Body | `{"ref":"main"}` |
| Benachrichtigung | bei Fehlschlag per Mail |

Erfolgreiche Antwort: **`204 No Content`**.

Zwei Dinge laufen irgendwann ab:
- **Der GitHub-Schlüssel (`github_pat_…`)** hat ein Ablaufdatum, das beim Erstellen am 18.11.2026 gewählt wurde. Danach antwortet GitHub mit 401. Neuen Schlüssel unter https://github.com/settings/personal-access-tokens erstellen (gleiche Einstellungen) und im Header `Authorization` ersetzen.
- **Die API-Version `2022-11-28`** wird laut GitHub am **10.03.2028** abgeschaltet (Header `Sunset` in der Antwort). Vorher im Header `X-GitHub-Api-Version` auf eine neuere Version umstellen (https://docs.github.com/en/rest/about-the-rest-api/api-versions).

## 7. Datenformat

Branch `data`, Ordner `data/`:

```
data/index.json      {"months": ["2026-10", "2026-11", …], "updated": "<UTC-Zeit>"}
data/2026-12.csv     timestamp_utc,percent,count,max
                     2026-12-30T14:40:43Z,12.5,5,40
```

- `timestamp_utc` – Zeitpunkt der Messung in **UTC** (Dashboard rechnet in Berliner Zeit um).
- `percent` – Personen ÷ Maximum × 100 (wird im Dashboard nicht mehr verwendet).
- `count` – eingecheckte Personen (die eigentliche Messgröße).
- `max` – Maximum laut Studio (40).
- Messungen vor dem 26.10.2026 enthalten auch Nachtwerte; das Dashboard blendet alles außerhalb 06:00–23:00 aus.
- Rohdaten herunterladen: https://github.com/elementaresteilchen/gym-monitor/tree/data/data (lassen sich in Excel öffnen).

**Speicherbedarf** (gemessen 18.11.2026): ca. 32 Byte pro CSV-Zeile, ca. 0,6 KB pro Messung in der Git-Historie. Bei ~210 Messungen pro Tag ≈ 46 MB pro Jahr. GitHubs Empfehlung „ideally less than 1 GB“ wäre nach rund 20 Jahren erreicht. Einzelne Dateien bleiben bei ~0,2 MB pro Monat (Grenze 100 MiB).

## 8. Das Dashboard `index.html`

Adresse: https://elementaresteilchen.github.io/gym-monitor/ (GitHub Pages aus `main`, `/ (root)`).

**Datenquelle:** Erkennt aus der eigenen Adresse (`<owner>.github.io/<repo>`) automatisch `https://raw.githubusercontent.com/<owner>/<repo>/data/data/`. Mit `?repo=owner/name` oder `?data=<url>` überschreibbar. Lädt die **letzten 6 Monatsdateien** und lädt sich alle 5 Minuten neu.

**Einstellungen** (oben im `<script>`):

| Konstante | Wert | Bedeutung |
|---|---|---|
| `TZ` | `Europe/Berlin` | Zeitzone für Anzeige und Auswertung |
| `OPEN`, `CLOSE` | `6`, `23` | Öffnungszeit; alles außerhalb wird ignoriert |
| `SMOOTH_MIN` | `45` | Glättung des Tagesverlaufs in Minuten (größer = weicher) |
| `MIN_SAMPLES` | `3` | Mindestanzahl Werte pro Stunde für die Ranglisten |
| `MIN_FOR_LEVELS` | `30` | ab so vielen Werten gibt es „wenig/normal/viel“ |
| `FALLBACK_MAX` | `40` | nur für sehr alte Zeilen ohne Personenzahl |

**Berechnungen:**
- **Glätten unregelmäßiger Messungen** (`dedupe15`): pro Tag auf 15-Minuten-Fenster gemittelt, damit Phasen mit vielen Messungen nicht stärker zählen.
- **Wenig / Normal / Viel los** (`computeLevels`, `level`): Drittel-Grenzen aus **allen** bisherigen Messungen während der Öffnungszeit. Unteres Drittel = wenig, oberes Drittel = viel. Stand Ende Okt.: bis 3 Personen wenig, 4–6 normal, ab 7 viel. Die Grenzen wandern automatisch mit und stehen in der Fußzeile. Eingestuft wird die gerundete Zahl.
- **Normal um diese Zeit** (`makeTypical`): Durchschnitt für Wochentag + halbe Stunde. Bei weniger als 2 Werten Rückfall auf Werktage bzw. Wochenende, dann auf alle Tage.
- **Nächste ruhige Phase**: erste halbe Stunde ab jetzt, deren typischer Wert ≤ untere Grenze ist. Ist gerade wenig los → „Jetzt“. Nichts mehr heute oder geschlossen → erste ruhige Phase morgen.
- **Tagesverlauf**: Gauß-gewichteter Mittelwert über benachbarte Viertelstunden (Breite `SMOOTH_MIN`), gewichtet nach Anzahl Messungen, Kurve mit `monotone`-Interpolation (kein Überschwingen).
- **Alle Durchschnittswerte** werden als ganze Zahlen angezeigt.
- „Jetzt“ zeigt `–`, wenn die letzte Messung älter als 90 Minuten ist, und „Geschlossen“ außerhalb der Öffnungszeit.

## 9. Fehlersuche

Erste Anlaufstellen:
- **Läufe:** https://github.com/elementaresteilchen/gym-monitor/actions → Lauf antippen → `collect` → Schritt „Auslastung abrufen“
- **cron-job.org:** Auftrag „gym-monitor“ → History (Status-Code)
- **Rohdaten:** https://github.com/elementaresteilchen/gym-monitor/commits/data (jede Messung ein Commit)

| Symptom | Wahrscheinliche Ursache | Lösung |
|---|---|---|
| Dashboard „Jetzt: –“ / keine neuen Messungen, unter Actions **keine** neuen Läufe | cron-job.org-Auftrag läuft nicht oder schlägt fehl | History bei cron-job.org prüfen (siehe nächste Zeilen) |
| cron-job.org zeigt **401** | GitHub-Schlüssel abgelaufen oder falsch | neuen fine-grained Token erstellen, Header `Authorization: Bearer …` ersetzen |
| cron-job.org zeigt **403** | Schlüssel ohne Berechtigung | beim Token „Actions: Read and write“ setzen |
| cron-job.org zeigt **404** | URL vertippt oder Token hat keinen Zugriff auf `gym-monitor` | URL prüfen; beim Token „Only select repositories → gym-monitor“ |
| cron-job.org zeigt **422** | Body falsch oder Branch `main` umbenannt | Body exakt `{"ref":"main"}` |
| cron-job.org zeigt einen Fehler mit Hinweis auf die API-Version | API-Version `2022-11-28` abgeschaltet (ab 10.03.2028) | `X-GitHub-Api-Version` auf aktuelle Version setzen |
| Läufe **rot**, Log „HTTP-Fehler 401/403 … Token abgelaufen?“ | fit+-Token ungültig (z. B. nach Ab-/Anmelden in der App) | neues Token per Proxyman holen (Abschnitt 10) und Secret `STATIC_TOKEN` aktualisieren |
| Läufe **grün mit gelber Warnung** „fit+-Server … nicht erreichbar“ | fit+ kurz gestört (502/503) | nichts tun; einzelne Messungen fehlen. Dauert es Stunden/Tage: im Browser/curl testen, ob die API noch antwortet |
| Läufe rot, „Kein Prozentwert gefunden“ oder `KeyError` | fit+ hat die Antwort geändert (App-Update) | neuen Mitschnitt machen, Feldnamen prüfen, `VALUE_PATH`/`MAX_PATH` anpassen |
| Läufe rot im Schritt „Daten-Branch holen“ nach 5 Versuchen | GitHub länger gestört | GitHub-Status prüfen (https://www.githubstatus.com); läuft danach von selbst weiter |
| Läufe rot im Schritt „Speichern“ | jemand hat Branch `data` per Hand geändert/geschützt | Branch `data` nicht von Hand bearbeiten; ggf. Schutzregel entfernen |
| Unter Actions nur wenige Läufe mit „Scheduled“ | normal: GitHubs Zeitplan ist gedrosselt | egal, solange cron-job.org läuft |
| Mail „scheduled workflows disabled“ | GitHub deaktiviert den Zeitplan nach 60 Tagen ohne Repository-Aktivität | in Actions „Enable workflow“; betrifft nur den Reserve-Zeitplan, nicht cron-job.org |
| Workflow lässt sich gar nicht mehr starten | Workflow in Actions deaktiviert | Actions → „Auslastung erfassen“ → „Enable workflow“ |
| Dashboard zeigt alte Version nach Änderung | GitHub Pages braucht 1–2 Min. bzw. Browser-Cache | warten, Seite neu laden |
| Dashboard „Noch keine Daten gefunden“ | Branch `data` fehlt/umbenannt oder Repository umbenannt | Branch prüfen; bei anderem Namen `?repo=owner/name` an die Adresse hängen |
| Dashboard leer, Konsole: Chart nicht definiert | cdnjs nicht erreichbar | später erneut laden |
| Werte wirken zu hoch | 2-Stunden-Check-in (Abschnitt 3) | kein Fehler; Faustregel × 0,6–0,7 |

## 10. Neues fit+-Token holen (Proxyman, iPhone)

1. Proxyman (iOS) öffnen, VPN/Zertifikat aktiv, Mitschnitt starten.
2. fit+ App komplett schließen und neu öffnen, das Studio anzeigen.
3. In Proxyman `dnmq-rest.iconiq-solutions.com` öffnen (SSL-Proxying für diese Domain muss aktiv sein).
4. Eine Anfrage `/api/poi/poi::…` öffnen → Request → Header `x-access-token` → Wert kopieren.
5. GitHub → Repository → Settings → Secrets and variables → Actions → `STATIC_TOKEN` → Update.
6. Actions → „Auslastung erfassen“ → Run workflow → Log prüfen.
7. VPN in Proxyman wieder ausschalten.

Achtung: Ein Proxyman-Export (`.proxymanlogv2`) enthält Token und ggf. das Passwort im Klartext. Nicht ins Repository legen, nicht weitergeben.

Ein `.proxymanlogv2` ist ein ZIP mit einer JSON-Datei pro Anfrage, Bodies Base64-kodiert. Zum Lesen am PC: Proxyman Desktop („File → Import“) oder das Skript `proxyman_lesen.py` aus dem ursprünglichen Chat (erzeugt `.txt` und `.har`, kürzt Token und Passwörter).

## 11. Verlauf / Entscheidungen

| Datum | Änderung | Grund |
|---|---|---|
| 15.10.2026 | Projekt gestartet: GitHub Actions + Pages, Schnittstelle per Proxyman ermittelt | kostenlos, ohne Server |
| 16.10.2026 | 2-Stunden-Check-in erkannt | Messwerte bleiben genau 2 Std. konstant |
| 26.10.2026 | Nur noch 06:00–23:00 messen; Personen statt Prozent; wenig/normal/viel aus Drittel-Grenzen; Datenbasis in Fußzeile; ruhige Phase repariert | Wünsche des Besitzers; 40er-Maximum ist kein sinnvoller Maßstab |
| 26.10.2026 | Ganze Zahlen, Verlauf-Diagramm entfernt, Hinweis zum Auschecken | Wünsche des Besitzers |
| 29.10.2026 | Tagesverlauf geglättet (`SMOOTH_MIN = 45`) | Kurve war zu zackig |
| 13.–18.11.2026 | GitHub startete den Zeitplan nur noch 1–2× pro Tag (alle Läufe grün) | GitHub drosselt `schedule` ohne Garantie |
| 18.11.2026 | cron-job.org löst den Workflow alle 5 Min. per API aus | zuverlässig ~205 Messungen pro Tag |
| 18.12.2026 | Wiederholversuche bei 502/Netzfehlern, `actions/checkout@v5` (PR #1) | 4× fit+ 502 am 17.12., 1× GitHub nicht erreichbar am 18.12. |

## 12. Ideen für später

- Ankünfte pro Viertelstunde und echte Anwesenheit aus den 5-Minuten-Daten zurückrechnen (2-Stunden-Fenster entfalten; jeden Morgen startet es bei 0).
- Prognose für die nächsten 2 Stunden.
- Wetter (Open-Meteo, ohne Schlüssel) mitschreiben.
- Nahe fit+ Studios mitmessen (IDs aus `selected_locations`).
- Feiertage/Schulferien Sachsen kennzeichnen.
