# Deployment auf Fly.io

Dieses Dokument beschreibt das Setup von Pawsitters auf [Fly.io](https://fly.io) — als Alternative oder Ersatz für die Railway-Deployment.

> Die App ist plattform-portabel: Dockerfile + Spring-Boot-Standard-Env-Vars (`PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`, `PORT`). Die `application.yaml` wurde **nicht** angepasst — das gleiche Image läuft auf Railway, Fly, Koyeb, Render, …

## Voraussetzungen

- Fly.io-Konto ([Sign-up](https://fly.io/app/sign-up))
- `flyctl`-CLI installiert: `brew install flyctl` (oder per `curl -L https://fly.io/install.sh | sh`)
- Eingeloggt: `flyctl auth login`

## Schritt 1 — App anlegen

Der Branch enthält bereits eine `fly.toml`. Wenn der Name `pawsitters-vincent` bereits vergeben ist, vorher in `fly.toml` einen freien Namen eintragen.

```bash
flyctl apps create pawsitters-vincent --org personal
```

## Schritt 2 — Managed PostgreSQL anlegen

```bash
flyctl postgres create \
  --name pawsitters-db \
  --region fra \
  --initial-cluster-size 1 \
  --vm-size shared-cpu-1x \
  --volume-size 1
```

Beim Anlegen zeigt `flyctl` einmalig die Connection-Details — die brauchen wir gleich.

## Schritt 3 — DB an die App attachen

```bash
flyctl postgres attach pawsitters-db --app pawsitters-vincent
```

Das setzt automatisch das Secret `DATABASE_URL` auf die App. Wir brauchen aber zusätzlich die fünf einzelnen `PG*`-Variablen, weil `application.yaml` (im Prod-Profil) diese explizit erwartet.

```bash
# Connection-Details auslesen
flyctl postgres connect --app pawsitters-db
# Im psql-Prompt: \conninfo  → liefert host/port/db
# oder: flyctl secrets list --app pawsitters-vincent | grep DATABASE_URL

# Anschließend manuell die fünf PG-Variablen setzen.
# Die Werte stehen in der DATABASE_URL: postgres://USER:PASSWORD@HOST:PORT/DATABASE
flyctl secrets set \
  PGHOST="<host aus DATABASE_URL>" \
  PGPORT="5432" \
  PGDATABASE="<db aus DATABASE_URL>" \
  PGUSER="<user aus DATABASE_URL>" \
  PGPASSWORD="<passwort aus DATABASE_URL>" \
  --app pawsitters-vincent
```

> **Alternative**: Wer das nicht manuell aufdröseln möchte, kann `application.yaml` Prod-Profil temporär auf `${SPRING_DATASOURCE_URL}` umstellen und die DATABASE_URL direkt verwenden — würde aber den Application-Code für das Fork divergieren lassen. Bewusst nicht gemacht, um Original und Fork synchron zu halten.

## Schritt 4 — Ersten Deploy durchführen

```bash
flyctl deploy --remote-only
```

Der Build läuft remote auf Fly's Builder, das fertige Image wird in die Fly Registry gepusht, und die Maschine startet mit dem neuen Image. Flyway-Migrationen laufen automatisch beim Container-Start.

Das Log sollte etwa enthalten:

```
INFO  o.f.c.i.s.JdbcTableSchemaHistory : ...
INFO  o.f.c.i.l.LicenseProcessor       : Flyway Community Edition ... by Redgate
INFO  o.f.c.i.scanner.Scanner          : Scanning for filesystem resources at ...
INFO  o.f.core.internal.command.DbMigrate : Successfully applied 2 migrations
INFO  d.h.p.PawsittersApplication      : Started PawsittersApplication
```

Die Live-URL ist dann erreichbar unter:

```
https://pawsitters-vincent.fly.dev
```

## Schritt 5 — Auto-Deploy aus GitHub Actions aktivieren (optional)

Der Fork enthält bereits einen Workflow `.github/workflows/fly-deploy.yml`, der bei jedem `main`-Push automatisch deployed — analog zum Railway-Verhalten. Setup:

```bash
# Fly-API-Token erzeugen
flyctl tokens create deploy -x 999999h
```

Den ausgegebenen Token in der Fork-Repo-Konfiguration setzen:

1. GitHub → Settings → Secrets and variables → Actions
2. New repository secret
3. Name: `FLY_API_TOKEN`, Wert: der Token-String

Ab dann pusht jeder `main`-Merge automatisch auf Fly.

## Schritt 6 — Healthcheck verifizieren

```bash
curl -i https://pawsitters-vincent.fly.dev/actuator/health
```

Erwartet: `HTTP/2 200` mit Body `{"status":"UP"}`.

## Operative Befehle

```bash
# Logs live mitlesen
flyctl logs --app pawsitters-vincent

# Status & VM-Health
flyctl status --app pawsitters-vincent

# In den laufenden Container einsteigen
flyctl ssh console --app pawsitters-vincent

# Memory bei OOM hochziehen
flyctl scale memory 1024 --app pawsitters-vincent

# DB-Backup ziehen
flyctl postgres backup list --app pawsitters-db
```

## Kosten

Stand 05/2026, Single-Region Frankfurt, dauerhaft online:

| Ressource | Konfiguration | Kosten |
|---|---|---|
| App-Maschine | shared-cpu-1x, 512 MB | ~$3.20 / Monat |
| Postgres-Cluster | shared-cpu-1x, 256 MB, 1 GB Volume | ~$1.94 / Monat |
| **Summe** | | **~$5 / Monat** |

Mit GitHub Student Pack oder Fly's $5-Trial-Guthaben ist der erste Monat effektiv kostenlos.

## Rollback bei kaputtem Deploy

```bash
flyctl releases --app pawsitters-vincent           # alle Releases auflisten
flyctl releases rollback <version> --app pawsitters-vincent
```

## Worauf zu achten ist

- **Erste Cold-Start dauert länger** (~30 – 45 s) wegen Flyway-Migrations. Healthcheck-`grace_period` in `fly.toml` ist auf 60 s gesetzt — sollte reichen.
- **DB ist nicht im selben Volume wie die App** — Daten bleiben auch bei App-Crashes erhalten. Volume-Backups laufen täglich.
- **`force_https = true`** in `fly.toml` — Fly terminiert TLS automatisch mit Let's-Encrypt-Zertifikat für `*.fly.dev`. Für eine Custom-Domain `flyctl certs create example.com`.

## Bezug zum Hauptprojekt

Diese Fly.io-Konfiguration ist nur im **Fork** `vincents269/pawsitters-dhbw` aktiv. Das ursprüngliche Repo `SinanOtc/pawsitters-dhbw` bleibt unverändert und nutzt weiterhin Railway. Wenn Railway dauerhaft verfügbar bleibt, kann der Fork als Backup-Deployment dienen oder gelöscht werden.
