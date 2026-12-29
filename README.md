# Tim Schweizer – Portfolio

Persönliches, responsives Portfolio für meine Projekte, Fähigkeiten und technischen Interessen. Die Website ist auf Deutsch und Englisch verfügbar und bietet einen Hell-/Dunkelmodus.

## Funktionen

- Responsive Navigation und Darstellung für Mobilgeräte und Desktop
- Sprachumschalter Deutsch/Englisch mit gespeicherter Auswahl
- Hell-/Dunkelmodus und Animationen beim Scrollen
- Projekt- und Fähigkeitenübersicht sowie Einblicke in Beispielcode
- Aktuelle öffentliche GitHub-Repositories und Reddit-Beiträge
- Kontaktformular mit E-Mail-Versand über Infomaniak SMTP

## Technologie

- Angular und TypeScript
- Node.js API für GitHub-, Reddit- und Kontaktformular-Anfragen
- RxJS

## Lokal starten

Voraussetzungen: Node.js und npm.

```powershell
cd local-app
npm install
Copy-Item .env.example .env
npm run dev
```

Öffne danach <http://localhost:4200/>.

Die Website und der lokale API-Server werden gemeinsam gestartet. GitHub-Repositories können ohne Token geladen werden. Für Reddit-Beiträge und den E-Mail-Versand müssen die entsprechenden Variablen in `local-app/.env` gesetzt werden:

- `REDDIT_CLIENT_ID` und `REDDIT_CLIENT_SECRET`: Zugangsdaten einer Reddit-App
- `SMTP_USER` und `SMTP_APP_PASSWORD`: Infomaniak-Mailkonto und zugehöriges Mailbox-Passwort
- `REDDIT_USERNAME`, `REDDIT_USER_AGENT` und `GITHUB_USERNAME` sind konfigurierbare Kontodaten; Standardwerte stehen in `.env.example`.

Die Datei `.env` enthält private Zugangsdaten: niemals committen oder veröffentlichen. Nach Änderungen an der Datei den Server neu starten.

## Build und Tests

```powershell
Set-Location local-app
npm run build:static
npm test
```

Für statisches Hosting (z. B. GitHub Pages oder Netlify) den Inhalt von `local-app/dist/local-app/browser` deployen. Der Build enthält eine HTML-Datei sowie die dazugehörigen JavaScript-, CSS- und Asset-Dateien.


Eine gebaute Version liegt bereits im Repository unter `local-app/dist/local-app/browser` und kann direkt per FTP hochgeladen werden. Nach Änderungen an der Website den Ordner mit `npm run build:static` aktualisieren.

Die statische Seite benötigt kein Angular- oder Node.js-Setup beim Hoster. Reddit-Beiträge, GitHub-Repositories und der E-Mail-Versand verwenden jedoch den API-Server und funktionieren erst, wenn dieser separat online bereitgestellt und unter derselben Domain unter `/api` erreichbar ist.

Für den vollständigen Betrieb kann die gesamte Anwendung auf einem Node.js-Hosting betrieben werden. Der Server liefert dann sowohl die statische Angular-Seite als auch die API aus. Voraussetzungen: Node.js 22.12 oder neuer, Build-Befehl `npm ci && npm run build:static` und Start-Befehl `npm start`. Das Infomaniak Starter Hosting führt den Node.js-Server nicht aus; dafür ist ein Node.js-fähiges Hosting erforderlich. SMTP- und Reddit-Zugangsdaten als Umgebungsvariablen im Hosting konfigurieren, nicht im öffentlichen Web-Verzeichnis ablegen.

## Projektstruktur

```text
.
├── local-app/       Ausführbare Angular-Anwendung und API-Server
└── webpage-CV.ts    Separate Portfolio-Quellvorlage
```
