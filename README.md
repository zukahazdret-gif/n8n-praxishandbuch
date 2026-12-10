# Begleit-Ablage zu „n8n: Das Praxishandbuch“

Diese Ablage gehört zum Buch „n8n: Das Praxishandbuch“ von Hazdret Zuka. Sie enthält die Workflows, die das Buch zeigt, die Compose-Dateien in der Fassung des Buches und frei erfundene Beispieldaten, mit denen du die Beispiele nachbauen kannst.

Das Buch erscheint als Taschenbuch und als Kindle-Ausgabe bei Amazon. Die Links folgen hier, sobald beide Ausgaben erschienen sind.

## Stand

Grundlage ist **n8n 3.5.5**, die am 9. Dezember 2026 aktuelle Ausgabe. Alle Workflows liefen im Dezember 2026 auf n8n 3.5.5 mit externem Task Runner, die KI-Beispiele mit Ollama 0.40.21.

**Bei Abweichungen zwischen Buch und Ablage gilt die Ablage als aktueller.** Was sich seit dem Druck geändert hat, steht im [CHANGELOG.md](CHANGELOG.md).

## Aufbau

```text
README.md           Einstieg und Wegweiser (diese Datei)
CHANGELOG.md        Änderungen seit dem Druck
LICENSE             MIT-Lizenz für Workflows und Dateien
workflows/          124 Workflows, ein Ordner je Kapitel
docker/             Compose-Dateien aus Kapitel 2, 20, 22 und 23
beispieldaten/      erfundene Testdaten zu Kapitel 10, 16, 23,
                    24, 25 und 27
```

Die Ordner heißen wie die Kapitel, zum Beispiel `workflows/kapitel-04-erster-workflow/`. Die Dateinamen sind dieselben, die im Buch stehen, etwa `kap04-anfrageformular.json`.

## Einen Workflow importieren

So wie in Kapitel 3 und 4 beschrieben:

1. Lade die JSON-Datei aus dem Ordner des Kapitels herunter.
2. Lege in n8n einen neuen, leeren Workflow an.
3. Öffne das Menü mit den drei Punkten und wähle `Import JSON`. Wähle die Datei aus.

Statt einer Datei kannst du auch ihren Inhalt kopieren und mit `Strg+V` auf dem Canvas einfügen (Kapitel 3).

Ein importierter Workflow ist nicht veröffentlicht. Zeitpläne, Webhooks und Formulare laufen erst nach `Publish` (Kapitel 4).

### Viele Workflows auf einmal

Mit der Kommandozeile von n8n holst du ganze Ordner in deine Instanz, so wie Kapitel 21 es für die Wiederherstellung zeigt. Laut Doku legst du auf einer frischen Instanz vorher das Besitzerkonto an. Die beiden Befehle gelten für den Aufbau aus Kapitel 2 und laufen in PowerShell wie in einer Linux-Shell. Du gibst sie im Ordner mit deiner `compose.yaml` ein, die Ablage liegt hier daneben im Ordner `n8n-praxishandbuch`:

```text
docker compose cp ../n8n-praxishandbuch/workflows n8n:/home/node/.n8n/import
docker compose exec n8n sh -c 'for d in /home/node/.n8n/import/*/; do n8n import:workflow --separate --input=$d; done'
```

Der erste Befehl kopiert alle Kapitelordner in den Container, der zweite importiert sie Ordner für Ordner. Für einen einzelnen Ordner genügt `docker compose exec n8n n8n import:workflow --separate --input=/home/node/.n8n/import/kapitel-13-struktur/`. `import:workflow` nimmt jeden Workflow vom Netz (Kapitel 22).

## Nach dem Import

### Zugangsdaten neu zuordnen

Die Dateien enthalten keine Zugangsdaten. Ein Node verweist nur mit dem Namen auf das Credential, das er im Test benutzt hat, die ID der Testinstanz ist entfernt. In deiner Instanz gibt es dieses Credential nicht. Der Node zeigt deshalb einen Fehler, bis du ein eigenes Credential ausgewählt hast (Kapitel 9). Lege es so an, wie das Kapitel es beschreibt, und wähle es im Node aus. Den Namen darfst du frei wählen.

| Kapitel | Typ | Name in den Dateien |
|---|---|---|
| 6 | Header Auth | Kap06 Webhook X-Token |
| 6 | Basic Auth | Kap06 Webhook Basic |
| 8 | Header Auth | Kap08 X-API-Key |
| 9 | Header Auth | Kap09 Buch-Schlüssel, Kap09 nur api.example.com |
| 14 bis 19, 23 bis 27 | Ollama | Ollama lokal |
| 18 | Bearer Auth | Kap18 MCP Bearer |
| 19 | SMTP | Kap19 SMTP lokal (Test) |
| 23 | IMAP, SMTP | Kap23 IMAP Posteingang (Test), Kap23 SMTP info (Test) |
| 24, 25 | SMTP | Kap24/25 SMTP lokal (Test) |
| 26 | SMTP | Kap26 SMTP Redaktion (Test) |
| 27 | SMTP, Basic Auth | Kap27 SMTP lokal (Test), Kap27 Chat-Zugang (Test) |

Die SMTP- und IMAP-Credentials zeigen im Buch auf das Testpostfach aus Kapitel 23, siehe `docker/kapitel-23-projekt-posteingang/`.

### Data Tables

Data Tables stecken nicht in den Workflow-Dateien. Die Nodes finden ihre Tabelle über den Namen (`By Name`, Kapitel 4).

| Tabelle | Kapitel | Woher |
|---|---|---|
| `Anfragen` | 4 | vorher selbst anlegen, wie in Kapitel 4 |
| `Kap13 Merker` | 13 | legt der Workflow selbst an |
| `Kap19 Testfragen` | 19 | legt `kap19-04a-testfragen-tabelle` an |
| `Kap24 Rechnungen` | 24 | vorher anlegen, Abschnitt „Die Tabelle anlegen“ |
| `Kap25 Leads` | 25 | vorher anlegen, Abschnitt „Die Tabelle anlegen“ |
| `Kap27 Chatprotokoll` | 27 | legt `kap27-01-wissen-und-tabelle` an |

Der `Evaluation Trigger` in `kap19-04b-evaluation` kennt keine Auswahl über den Namen. Wähle im Node `Testfragen lesen` die Tabelle `Kap19 Testfragen` aus der Liste.

### Workflows, die andere aufrufen

Einige Workflows rufen einen anderen über dessen ID auf. Die IDs aus dem Test sind deshalb erhalten:

| Kapitel | Aufrufer | Aufgerufener Workflow |
|---|---|---|
| 12 | `kap12-04b-bestellung-webhook` (Error Workflow in den `Settings`) | `kap12-04a-fehler-melden` |
| 13 | `kap13-01b`, `kap13-01c`, `kap13-01d` | `kap13-01a-sub-rechnung` |
| 15 | `kap15-03b-agent-workflow-tool` | `kap15-03a-versand-sub` |
| 23 | `kap23-01-posteingang` | `kap23-02-freigabe-antwort` |

Über die Kommandozeile importiert, behalten die Workflows ihre ID, und die Aufrufe passen ohne weiteres. Mit `Import JSON` in einen neuen Workflow übernimmt n8n die ID aus der Datei nicht. Importiere dann zuerst den aufgerufenen Workflow und wähle ihn im aufrufenden Node neu aus der Liste, bei Kapitel 12 in den `Settings` als Error Workflow.

### Weitere Hinweise

- **Kapitel 8:** `kap08-00a-echo`, `kap08-00b-seiten` und `kap08-00d-geschuetzt` sind kleine Test-Schnittstellen. Importiere und veröffentliche sie zuerst. Die anderen Workflows des Kapitels rufen sie unter `http://localhost:5678/webhook/...` auf.
- **Kapitel 10:** Die Datei-Nodes lesen aus `/files`. Lege den Ordner `dateien` an und hänge ihn ein, wie Kapitel 10 zeigt. Die Dateien dafür liegen in `beispieldaten/kapitel-10-dateien/`.
- **Kapitel 11:** Python-Beispiele mit `import` laufen erst nach der Freigabe der Module im Task Runner, Abschnitt „Python-Module freigeben“.
- **KI-Kapitel:** Die Workflows nutzen Ollama mit `qwen3.5:4b`, Kapitel 16 und 27 dazu `bge-m3` für Embeddings, Kapitel 19 auch `qwen3.5:0.8b`. Das Modell `gibt-es-nicht:1b` in `kap19-05-fallback` fehlt absichtlich, an ihm zeigt Kapitel 19 den Fallback. Die Adresse von Ollama im Credential hängt von deiner Installation ab (Kapitel 17).
- **Kapitel 27:** `beispieldaten/kapitel-27-projekt-chatbot/web/index.html` ist die Testseite mit dem eingebetteten Chat. Sie erwartet n8n unter `http://127.0.0.1:5678` und den Chat aus `kap27-02-support-chat`. Öffne sie über `http://127.0.0.1:8127`, passend zu `Allowed Origins` im Workflow, zum Beispiel mit `python -m http.server 8127 --bind 127.0.0.1` im Ordner `web`.

## Wegweiser

| Kapitel | Workflows | Ordner unter `workflows/` | Beispieldaten |
|---|---|---|---|
| 2 Installation | | | `docker/kapitel-02-installation/` |
| 3 Oberfläche | 1 | `kapitel-03-oberflaeche` | |
| 4 Erster Workflow | 2 | `kapitel-04-erster-workflow` | |
| 5 Daten und Expressions | 7 | `kapitel-05-daten-expressions` | |
| 6 Trigger | 10 | `kapitel-06-trigger` | |
| 7 Kern-Nodes | 13 | `kapitel-07-kern-nodes` | |
| 8 HTTP Request | 10 | `kapitel-08-http-request` | |
| 9 Credentials und Apps | 3 | `kapitel-09-credentials-apps` | |
| 10 Dateien | 7 | `kapitel-10-dateien` | CSV, Excel, zwei PDF |
| 11 Code-Node | 7 | `kapitel-11-code-node` | |
| 12 Fehler | 8 | `kapitel-12-fehler` | |
| 13 Struktur | 9 | `kapitel-13-struktur` | |
| 14 KI-Grundlagen | 7 | `kapitel-14-ki-grundlagen` | |
| 15 AI Agent | 8 | `kapitel-15-ai-agent` | |
| 16 RAG | 3 | `kapitel-16-rag` | vier Wissensdokumente |
| 17 Ollama | 1 | `kapitel-17-ollama` | |
| 18 MCP | 3 | `kapitel-18-mcp` | |
| 19 KI-Kontrolle | 10 | `kapitel-19-ki-kontrolle` | |
| 20 Self-Hosting | 1 | `kapitel-20-self-hosting` | `docker/kapitel-20-self-hosting/` |
| 21 Sicher betreiben | | | |
| 22 Skalieren | 1 | `kapitel-22-skalieren` | `docker/kapitel-22-skalieren/` |
| 23 Projekt Posteingang | 2 | `kapitel-23-projekt-posteingang` | 19 Testmails, `docker/kapitel-23-projekt-posteingang/` |
| 24 Projekt Rechnungen | 4 | `kapitel-24-projekt-rechnungen` | 16 Belege |
| 25 Projekt Leads | 3 | `kapitel-25-projekt-leads` | 17 Testanfragen |
| 26 Projekt Content | 1 | `kapitel-26-projekt-content` | |
| 27 Projekt Chatbot | 3 | `kapitel-27-projekt-chatbot` | Wissensdokumente, Fragenlisten, Testseite |

Die Beispieldaten liegen unter `beispieldaten/` in Ordnern mit denselben Namen. Alle Firmen, Personen, Adressen, Rechnungen und Mails darin sind erfunden. Mailadressen enden auf `example.com`, `example.ch` oder `.example`, auch die IBAN in den Belegen sind erfunden.

## Compose-Dateien

Der Ordner `docker/` enthält die vollständigen `compose.yaml` aus dem Buch:

- `kapitel-02-installation/`: n8n mit Task Runner auf dem eigenen Rechner.
- `kapitel-20-self-hosting/`: Server mit Caddy, HTTPS und Postgres, dazu die `Caddyfile`.
- `kapitel-22-skalieren/`: die Datei aus Kapitel 20, erweitert um Queue-Modus, Redis und zwei Worker mit je einem Runner, so wie Kapitel 22 es beschreibt.
- `kapitel-23-projekt-posteingang/`: das Testpostfach mit GreenMail.

Kapitel 2, 20 und 23 stehen zeichengleich wie im Buch. Neben jeder Datei liegt eine `.env.example`. Kopiere sie nach `.env` und ersetze die Platzhalter durch eigene Zufallswerte, wie das jeweilige Kapitel es zeigt. Eine echte `.env` gehört nie in eine Ablage wie diese. Die kurzen Ergänzungen aus Kapitel 10, 11, 21 und 22 (Dateiordner, Python-Freigabe, Sicherheit, Concurrency und Aufräumen) stehen nur im Buch.

## Fehler melden

Hast du einen Fehler gefunden oder läuft ein Workflow in einer neueren Version von n8n nicht mehr? Öffne bitte ein Issue unter https://github.com/zukahazdret-gif/n8n-praxishandbuch/issues und nenne:

- **Wo:** Kapitel und Abschnitt oder den Pfad der Datei.
- **Was:** was du erwartet hast und was passiert ist, mit der Fehlermeldung.
- **Womit:** deine Version von n8n und, bei KI-Beispielen, das Modell.

## Eine Bitte

Wenn dir das Buch geholfen hat, schreib ein paar Sätze als Bewertung bei Amazon. Das Buch erscheint im Selbstverlag, ob andere es finden, hängt vor allem an diesen Bewertungen.

Die Links zur Bewertung folgen hier, sobald das Buch erschienen ist.

Fehler im Buch meldest du am besten als Issue, siehe oben. Dort werden sie korrigiert und im Changelog vermerkt.

## Lizenz

Workflows, Compose-Dateien und Beispieldaten in dieser Ablage stehen unter der [MIT-Lizenz](LICENSE). Die Texte des Buches sind davon nicht erfasst und bleiben urheberrechtlich geschützt. Für n8n selbst gelten dessen eigene Lizenzbedingungen.
