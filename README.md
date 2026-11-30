# claude-runner

Claude Code Self-hosted Runner für Artifacture — deployed auf Railway von Artifacture oder selbst betrieben (Self Managed).
Ausführungsumgebung für autonomes Arbeiten eines AI-Teammates (ADR-017, ADR-044).
Git-Policy: zuerst die Anweisung des Workflow-Status; wo sie nichts vorgibt, ADR-014 — Commit und Push auf `main`, wenn nötig auf einen Feature-Branch.

## Wie Sessions starten

Der Runner wartet auf Sessions aus dem Claude Environment des Teammates. Eine Session beginnt,
wenn jemand sie startet: **von Hand** in claude.ai (Web, Desktop, App) mit diesem Environment,
oder über einen **Scheduled Task** in claude.ai, der auf dieses Environment zeigt (Zeitplan oder
API-Auslöser). Das Board wird nicht gepollt. In der Session holt Claude die Items in Spalten
seines Akteur-Typs über MCP (ADR-049) (`list_actionable_items` → `claim_task` → `get_current_task`); was zu tun ist,
steht im SystemPrompt des Workflow-Status.

> **Dieses Repo ist öffentlich und enthält nie ein Secret** (ADR-044). Alles Projekt- und
> Personenspezifische kommt zur Laufzeit über die Railway-Variablen unten.

## Base Image

Der Runner baut auf `ghcr.io/dinexis/artifacture-runner-base:<Tag>` auf (`base/Dockerfile`). Ein Image
für alle Rollen — ob ein Teammate codet oder testet, entscheiden SystemPrompt und Credentials.

| Inhalt | Version (ARG in `base/Dockerfile`) |
|---|---|
| Basis: offizielles Playwright-Image, Ubuntu 24.04 (glibc, Node), Browser unter `/ms-playwright` | `PLAYWRIGHT_VERSION` |
| .NET SDK | `DOTNET_SDK_TAG` |
| Claude Code (`claude`) | `CLAUDE_CODE_VERSION` |
| GitHub CLI (`gh`) | `GH_VERSION` |
| Railway CLI (`railway`, `@railway/cli`) | `RAILWAY_CLI_VERSION` |
| Neon CLI (`neonctl`) | `NEONCTL_VERSION` |
| Playwright CLI (`npx playwright`) | `PLAYWRIGHT_VERSION` |
| git, curl, jq, openssh-client, unzip, python3, flock | aus Ubuntu, mit jedem Build aktualisiert |

- **Öffentlich auf GHCR**, ohne Secret — Railway und selbst betriebene Runner ziehen es ohne
  Registry-Zugangsdaten.
- **Alle Versionen fest gepinnt**, nie `latest`. Version ändern = PR auf `base/Dockerfile`.
- **Gebaut von `.github/workflows/base-image.yml`**: bei Änderungen an `base/` auf `main`, von Hand
  (`workflow_dispatch`) und **wöchentlich** (montags, OS-Sicherheitsupdates per `apt-get upgrade`).
  Veröffentlicht wird nur, wenn `base/verify.sh` im Image grün ist (alle CLIs als Nicht-root aufrufbar,
  Playwright-Smoke-Test mit headless Chromium). Tags: unveränderlich `<YYYYMMDD>.<run_number>`, dazu
  `edge` (nur zur Orientierung).
- **Der Runner pinnt einen festen Tag** (`ARG BASE_IMAGE` in `Dockerfile`). Nach jedem Build öffnet der
  Workflow einen PR, der ihn anhebt; übernommen wird die neue Basis erst mit dem Merge, nach `prod` erst
  nach einem Staging-Test.
- Einmalig (Org-Admin): Package nach dem ersten Push auf **Public** stellen; in den Actions-Einstellungen
  „Allow GitHub Actions to create and approve pull requests“ erlauben (für den Bump-PR).

### Nicht-root

Container und Sessions laufen als **`runner` (UID/GID 10001)** — **ohne sudo, ohne apt**. Fehlt ein
System-Tool, gehört es per PR ins Base Image, nicht in die Session. `npm i -g` installiert nach
`~/.npm-global`. Eigene Volumes auf `/workspace` (Self Managed) müssen `runner` gehören:
`chown -R 10001:10001 <volume>`.

### Testing im Container

- Ein Testlauf startet **immer** mit `npx playwright install chromium` im Projektverzeichnis — weicht die
  Playwright-Version des Projekts vom Image ab, lädt das die passenden Browser (bei gleicher Version in
  Sekunden durch). Systemabhängigkeiten (`--with-deps`) lassen sich ohne root nicht nachinstallieren;
  bei einem großen Versionssprung das Base Image anheben.
- Playwright im Container mit `workers: 1–2` (Speicher, Prozesslimit unten).
- Die CLIs kosten keinen RAM, nur Chromium während eines Testlaufs: Tester-Service mit ausreichend
  Speicher (Startwert ~2 GB), bei Capacity > 1 entsprechend mehr.

## Bereitstellung über Artifacture

Im Normalfall legt **Artifacture** den Service an (ADR-044): Ein AI-Teammate bekommt beim Anlegen
seinen eigenen Container im Railway-Projekt, das der Arbeitsbereich unter *Runner-Hosting*
hinterlegt hat. Der Worker baut den Service aus diesem Repo (`ARTIFACTURE_RUNNER_REPO`, Branch
`ARTIFACTURE_RUNNER_BRANCH`, Default `prod`), setzt die Variablen und die Restart Policy und wartet
den Deploy ab. Entfernen des Teammates löscht den Service wieder. Pausieren löscht den Service;
Fortsetzen legt ihn neu an (der Claude-Environment-Key bleibt dabei hinterlegt, Token und
`RailwayServiceId` sind danach neu, von Hand gesetzte Service-Einstellungen weg). Die Abschnitte unten beschreiben,
was dieser Job setzt — und gelten genauso, falls ein Service doch einmal von Hand angelegt wird.

## Selbst betreiben (Self Managed)

Ein AI-Teammate mit der Betriebsart **„Selbst betrieben: eigener Runner“** (Hosting Self Managed,
Environment Claude Self-hosted, ADR-044) bekommt bei Artifacture keinen Container. Beim Anlegen
zeigt Artifacture den projektgebundenen `art_`-Token des Teammates **einmal** an, dazu diesen
Startbefehl (Repo und Branch aus der Plattform-Umgebung, URL der Artifacture-Instanz):

```bash
git clone --branch 'prod' 'https://github.com/Dinexis/Artifacture_Claude_Runner.git' artifacture-runner
docker build -t artifacture-runner ./artifacture-runner
docker run -d --name artifacture-runner-<teammate> --restart always \
  -e CLAUDE_ENVIRONMENT_SECRET='<Environment-Key aus claude.ai>' \
  -e ARTIFACTURE_PROJECT_TOKEN='art_…' \
  -e ARTIFACTURE_API_URL='https://artifacture.ai' \
  artifacture-runner
```

- **Pflicht:** `CLAUDE_ENVIRONMENT_SECRET` (eigenes Self-hosted Environment pro Teammate — Artifacture
  sieht den Key nie) und `ARTIFACTURE_PROJECT_TOKEN` (der angezeigte Token). Verloren? In Artifacture
  unter *Nutzer* „Token neu erzeugen“ — der alte wird sofort ungültig.
- **Optional:** alle übrigen Variablen aus der Tabelle unten, `CLAUDE_CODE_VERSION` als `--build-arg`
  (ohne: die Version aus dem Base Image). `docker build` zieht die öffentliche Basis ohne Registry-Login.
- `--restart always` ist Pflicht (der Runner beendet sich nach jeder Session mit Exit 0), eine Replica,
  kein Volume — wie unter *Railway-Einstellungen*.
- **Git regelt ihr selbst.** Artifacture stellt selbst betriebenen Teammates keinen Git-Zugang aus und
  setzt keine Commit-Identität des App-Bots. Der eingebaute Helper `git-credential-artifacture` bekommt
  `403 git_access_self_managed`, endet ohne Zugangsdaten mit Exit ≠ 0, und Git fragt den nächsten
  konfigurierten Helper (geprüft mit Git 2.43). Einen eigenen Helper oder eigene Zugangsdaten im
  Container hinterlegen, z. B. `git config --global --add credential.helper …` (der des Images steht in
  der System-Config und kommt zuerst). Ohne eigenen Git-Zugang scheitert schon das Klonen des Umbrellas
  in `runner.sh`. Die Commit-Identität setzt ihr ebenfalls selbst (`user.name`/`user.email`).
- **Abschalten:** Entfernt ihr das Teammate in Artifacture, wird der Token sofort ungültig (`401`). Den
  Container stoppt ihr selbst (`docker rm -f artifacture-runner-<teammate>`).

Die Betriebsart **„Selbst betrieben: nur Token“** braucht diesen Runner nicht: Artifacture zeigt den
Token mit einer `.mcp.json`-Vorlage, eingesetzt wird er, wo der Nutzer will.

## Railway-Variablen

| Variable | Pflicht | Inhalt |
|---|---|---|
| `CLAUDE_ENVIRONMENT_SECRET` | ja | Environment-Key aus claude.ai → Cloud environments |
| `ARTIFACTURE_PROJECT_TOKEN` | ja | Projekt-Token (`art_…`) des virtuellen Members; legt das Projekt fest und autorisiert. Ein AI-Teammate belegt keinen Sitz (ADR-040). |
| `ARTIFACTURE_API_URL` | nein | Setzt der Bereitstellungs-Job (aus `ARTIFACTURE_RUNNER_API_URL` der Plattform); Default `https://artifacture.ai` |
| `ARTIFACTURE_MCP_URL` | nein | Default `$ARTIFACTURE_API_URL/mcp` |
| `ARTIFACTURE_WORKSPACE_PATH` | nein | Default `/workspace/project` |
| `RUNNER_CAPACITY` | nein | Parallele Sessions (`--capacity`), ganze Zahl ab 1. Setzt der Bereitstellungs-Job aus der Capacity des AI-Teammates; Default 1. Selbst betrieben optional per `docker run -e RUNNER_CAPACITY=…` |
| `ARTIFACTURE_WORKTREE_ROOT` | nein | Wo die Worktrees der Sessions liegen; Default `/workspace/worktrees` |
| `RUNNER_BASE_DIR` | nein | Arbeitsverzeichnis des Runners für Sessions, Default `/workspace/sessions` |
| `RUNNER_PERMISSION_MODE` | nein | Permission-Mode jeder Session (`--permission-mode`, hängt `bin/claude-session` hinter die Argumente des Control-Planes und überschreibt so dessen Wert). Ungesetzt: `auto` — Schedule-Sessions haben niemanden am Terminal, ein offener Permission-Prompt hält Turn und Slot. Leer (`RUNNER_PERMISSION_MODE=`): kein Override, es gilt der Mode des Control-Planes. Erlaubt: `auto`, `acceptEdits`, `dontAsk`, `manual`, `plan`, `bypassPermissions`; ein anderer Wert wird ignoriert (Warnung im Log). **Achtung:** Der Container hat kein Default-Deny-Egress — mit `auto` laufen Netzwerkzugriffe aus Bash ohne Menschen im Loop. |

**Credentials aus Artifacture (ADR-039 §13).** Zusätzlich setzt Artifacture jedes Projekt-Secret, das im
Projekt unter *Credentials* diesem Teammate zugeordnet ist, als Variable unter genau seinem Namen — beim
Bereitstellen und bei jedem Neustart. Nicht mehr zugeordnete werden dabei entfernt; Variablen mit den
gesperrten Präfixen `ARTIFACTURE_`, `RUNNER_`, `CLAUDE_`, `RAILWAY_` und `SELF_HOSTED_RUNNER_` fasst der
Abgleich nie an, und Credentials können diese Namen nicht tragen. Der Runner filtert seine Umgebung nicht:
**jede Session des Teammates liest diese Werte** (das ist der Zweck). Eine Änderung in Artifacture kommt
erst mit dem nächsten Neustart im Container an. Selbst betriebene Runner bekommen keine Credentials.

**CLIs authentifizieren.** `neonctl` liest `NEON_API_KEY`, `gh` liest `GH_TOKEN` — beide Namen sind als
Credential möglich. Die Railway CLI liest `RAILWAY_TOKEN` bzw. `RAILWAY_API_TOKEN`; das Präfix `RAILWAY_`
ist gesperrt, und Railway setzt eigene `RAILWAY_*`-Variablen des **Runner**-Services. Deshalb das
Credential anders benennen (z. B. `TARGET_RAILWAY_TOKEN`) und pro Aufruf übergeben:
`RAILWAY_TOKEN="$TARGET_RAILWAY_TOKEN" railway …`. `gh` nutzt den Git-Credential-Helper nicht; ein Token
für die Repos des Projekts liefert er bei Bedarf:
`GH_TOKEN="$(printf 'protocol=https\nhost=github.com\n\n' | git credential fill | sed -n 's/^password=//p')" gh …`.

Ein Runner arbeitet damit für genau ein Artifacture-Projekt. Einen GitHub-Account oder -Token braucht er nicht:
den Git-Zugang holt der Credential-Helper bei jeder Git-Operation frisch bei Artifacture
(`GET /api/runner/git-credential`) — ein Installation-Token der Artifacture-App für die Installation, mit der
der Tenant seinen Arbeitsbereich verbunden hat (Einstellungen → Git-Zugang → „GitHub verbinden“), begrenzt auf
die Repos des Projekts, eine Stunde gültig, nirgends abgelegt (ADR-039 §12). Voraussetzung: die Repos sind in der
Installation der App freigegeben, und für Pushes auf geschützte Branches steht die App in der Bypass-Liste.
Bei einem Fehler gibt der Helper die Meldung von Artifacture auf stderr aus (`artifacture: …`), Git zeigt sie an.
Fehlerbilder: Arbeitsbereich nicht verbunden → 403 `git_access_not_configured`; App in der Organisation
deinstalliert oder gesperrt → 403 `github_installation_gone` (neu verbinden); Artifacture-App auf der Plattform
nicht hinterlegt → 503 `github_app_unavailable`; Repo außerhalb des Kontos der Installation → 422
`repo_outside_organization`; keine GitHub-Repos im Projekt → 422 `no_repositories`; selbst betriebenes
Teammate → 403 `git_access_self_managed` (gewollt, Git regelt der Betreiber, siehe oben).

Runner-Optionen liest `claude self-hosted-runner` direkt aus der Env (Werte in ms), z. B.:

| Variable | Flag | Empfehlung |
|---|---|---|
| `SELF_HOSTED_RUNNER_SESSION_IDLE_MS` | `--release-idle-session-min` | Default im Entrypoint `300000` (5 min) – gibt den Slot einer untätigen Session frei; sie wird geparkt und bei der nächsten Nachricht fortgesetzt |
| `SELF_HOSTED_RUNNER_STARTUP_TIMEOUT_MS` | `--startup-timeout-min` | Default 15 min – gibt Sessions frei, die beim Start hängen |

## Railway-Einstellungen

- Restart Policy **Always** — setzt der Bereitstellungs-Job; bei einem Service von Hand unter
  Service → Settings → Deploy. Pflicht: der Runner
  beendet sich nach jeder Session mit Exit 0, mit dem Railway-Default (On Failure) bliebe er danach
  aus. Eine `railway.json` hilft nicht — neue Services lesen Config as Code nicht mehr.
  „Always“ gibt es nur auf bezahlten Plänen.
- **Kein Volume.** Das Setup klont beim Deploy neu und zieht bei jedem Neustart per ff-pull nach.
- **Genau eine Replica** — ein Teammate, ein Environment, ein Container (ADR-044). Durchsatz kommt
  über die **Capacity** (`RUNNER_CAPACITY`, ADR-049): so viele Sessions laufen parallel im Container.
  Jede Session arbeitet in einer eigenen Worktree unter `/workspace/worktrees` und zieht den Stand beim
  Start selbst nach; sie kommen sich im Git-Stand nicht in die Quere. Mehr Capacity braucht mehr
  Speicher im Railway-Projekt.
  **Prozesslimit beachten:** Der Container erlaubt 1000 Prozesse/Threads. Parallele Sessions, die
  .NET bauen, müssen mit `-m:1 -nodeReuse:false -p:UseSharedCompilation=false` bauen — ein
  Standard-Build startet bis zu einen MSBuild-Knoten pro Kern, die danach weiterlaufen. Vier parallele
  Standard-Builds haben am 30.10. das Limit gesprengt und den Container neu gestartet.
- **Kein Cron Schedule.** Railway-Cron ist für Jobs, die sich beenden; der Runner läuft dauerhaft und wartet bei claude.ai auf Sessions. Zeitgesteuerte Arbeit gehört in einen Scheduled Task in claude.ai.
- Kein Public Networking, Serverless aus

## Ablauf

1. `entrypoint.sh` holt `GET /api/bootstrap/runner.sh` mit dem Projekt-Token und führt es aus:
   Commit-Identität (Name des AI-Teammates, Noreply-Adresse des App-Bots),
   Umbrella + Sub-Repos nach `$ARTIFACTURE_WORKSPACE_PATH` (clone-or-ff-pull),
   Runner-Toolset (Skills, Hooks, settings.json mit freiem Bash/git) nach `<umbrella>/.claude/`,
   Marker `.artifacture-cwd`.
2. `/etc/claude-code/managed-mcp.json` kommt statisch aus dem Image (root-eigen) — nur der
   Artifacture-MCP, keine claude.ai-Connectoren. URL (`ARTIFACTURE_MCP_URL`, exportiert der Entrypoint)
   und Token werden erst beim Verbinden aus der Env eingesetzt.
3. Vor dem Runner-Start räumt `entrypoint.sh` die Worktrees früherer Sessions auf — nur ohne
   `--force`: eine Worktree mit uncommitteter oder ungepushter Arbeit bleibt stehen (Warnung im Log).
4. `claude self-hosted-runner --capacity "$RUNNER_CAPACITY"` startet jede Session über
   `bin/claude-session`. Der Wrapper legt pro Session eine eigene Worktree an: für jedes Repo aus
   `.artifacture-repos` (schreibt `runner.sh`, Umbrella zuerst) `git fetch` und `git worktree add -b
   wt/s-<key> … origin/<default>` — die Sub-Repo-Worktrees liegen in der des Umbrellas, gleichzeitige
   Starts serialisiert `flock` pro Repo. `<key>` kommt aus `CLAUDE_CONFIG_DIR`, damit eine geparkte und
   fortgesetzte Session ihre Worktree wiederfindet (dann kein Fetch, kein Reset). Dazu kopiert er das
   Toolset (`.claude/`) hinein, markiert die Worktree als vertrauenswürdig (sonst ignoriert Claude Code
   die Permissions aus `.claude/settings.json`) und wechselt hinein. In der Worktree gilt
   `push.default upstream` (`git config --worktree`): `git push` landet auf `origin/<default>`
   (ADR-014). Im Image gelten `push.default simple` und `branch.autoSetupMerge simple` — ein Branch
   mit fremdem Upstream (z. B. von `origin/Prod` abgezweigt) pusht nie in diesen Upstream. Fehlt `.artifacture-repos` (ältere App),
   arbeitet die Session wie früher im gemeinsamen Umbrella.

## Aufbau

- `Dockerfile` – Runner-Image auf dem Base Image (fester Tag in `ARG BASE_IMAGE`)
- `base/` – Base Image: `Dockerfile`, `verify.sh` (Prüfung im Image), `smoke/` (Playwright-Smoke-Test)
- `.github/workflows/base-image.yml` – baut, prüft und veröffentlicht das Base Image, öffnet den Bump-PR
- `managed-mcp.json` – einzige MCP-Verbindung der Sessions (nach `/etc/claude-code/`)
- `entrypoint.sh` – Secret-Datei, Runner-Setup, Worktree-Aufräumen, Runner-Start
- `bin/claude-session` – `--exec-path`-Wrapper: Worktree pro Session, Toolset kopieren, Trust setzen, `cd`, `exec` Claude Code mit `--permission-mode` aus `RUNNER_PERMISSION_MODE` (Default `auto`)
- `bin/git-credential-artifacture` – Git-Auth: holt pro Git-Operation ein kurzlebiges Token beim Backend
- `claude/` – Session-Baseline in `~/.claude` (Stop-Hook, der einmal pro Repo an ungepushte Arbeit erinnert; ADR-014, Ziel: aktueller Branch)
