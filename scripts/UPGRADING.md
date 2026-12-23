# Upstream-Upgrades mit `sync-deploy.sh`

Erfahrungswerte aus bisherigen Upgrades dieses Forks auf ein neues
SimpleLogin-Release. Ergänzt `scripts/sync-deploy.sh` (nur im Branch `build`).

## Kurzfassung

```sh
scripts/upgrade-preflight.sh --test     # Probelauf: Merges, Checks, Migrationen, Tests
# ... gemeldete Probleme in den Feature-Branches lösen und pushen,
#     ggf. vorher lokal prüfen mit: scripts/upgrade-preflight.sh --local --test
scripts/sync-deploy.sh                  # echter Lauf: Merge, Checks, Push, Image
# Deployment (Stack wird mit Arcane verwaltet, Definition liegt im Dateisystem):
docker exec sl-db sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc -f /dumps/pre-vX.Y.Z-cb.dump'
cd /opt/arcane-projects/simplelogin
sed -i 's/^SL_VERSION=.*/SL_VERSION=vX.Y.Z-cb/' .env
docker compose -p simplelogin pull migration && docker compose -p simplelogin up -d
docker logs sl-migration     # "Running upgrade ..." ohne Fehler
```

Seit 2026-12-23 bekommen `postgres` (nur `POSTGRES_*`) und `postfix` (nur
`DOMAIN`, `SUBDOMAIN`, `POSTGRES_USER`, `POSTGRES_PASSWORD`,
`SPAMHAUS_DQS_KEY`, `MAIL_CONFIG`) in compose.yaml kein `env_file: .env`
mehr, damit ein `SL_VERSION`-Wechsel sl-db und postfix nicht mehr neu
erstellt. Braucht ein neues Postfix-Image weitere Variablen, dort ergänzen.
Das DB-Volume heißt seit 2026-12-23 `simplelogin_db` (vorher `pqdata`). app, email, job-runner und postfix haben `restart: true` an der
postgres-Abhängigkeit: Wird die DB doch neu erstellt, stoppt Compose sie vorher
und startet sie danach (sonst Crash-Loop des alten job-runner, Arcane meldet
„crashed“). Der **erste** Deploy nach dieser Änderung erstellt sl-db noch
einmal neu (kurzer Ausfall).

Hinweis: SQL per Heredoc an `psql` braucht `docker exec -i`, sonst wird es
still ignoriert.

## Werkzeuge

| Datei | Zweck |
|-------|-------|
| `scripts/sync-deploy.sh` | Synchronisiert `master`, baut `deploy/<tag>-cb` aus `DEPLOY_BRANCHES`, prüft, pusht, baut + pusht das Image. Einzige Quelle für die Branch-Liste. |
| `scripts/upgrade-preflight.sh` | Probelauf in einem Wegwerf-Worktree. Ändert keine Branches, pusht nichts. Meldet **alle** Probleme auf einmal: Konflikte je Branch (mit Upstream bzw. zwischen eigenen Branches), uv.lock, Enum-Kollisionen, Alembic-Heads, ruff, neue Migrationen/Abhängigkeiten; mit `--test` zusätzlich Alembic-Migration + pytest gegen Postgres 17.7 + Redis. `--local` nutzt die lokalen statt der `origin`-Branches, `--keep` behält den Worktree. |
| `scripts/upgrade_checks.py` | Gemeinsame Checks (nur stdlib): `dedupe-deps`, `alembic-heads`, `enum-dupes [REF]`. |

`sync-deploy.sh` erledigt automatisch:
- Konflikte, die **nur `uv.lock`** betreffen: eigene Seite nehmen + `uv lock`.
- Doppelte Einträge in `pyproject.toml` entfernen + neu locken (Sicherheitsnetz).
- **Vor dem Push** wird abgebrochen bei: inkonsistentem `uv.lock`, neuen
  doppelten Enum-Werten (gegenüber dem Upstream-Tag), mehr als einem
  Alembic-Head (außer `ALLOW_MULTIPLE_ALEMBIC_HEADS=1`).
- Bei echten Konflikten bricht es mit Hinweis ab. **Nie im Deploy-Branch
  lösen**: Er wird bei jedem Lauf per `git checkout -B` neu aufgebaut, die
  Lösung wäre beim nächsten Mal weg.

## Konflikte lösen

Das Release in den betroffenen Feature-Branch mergen
(`Merge upstream vX.Y.Z into <branch>`), dort lösen, testen, pushen.
Konflikte *zwischen* eigenen Branches (Preflight: „conflicts with an earlier
deploy branch“) so lösen, dass die Branches sich nicht mehr in denselben
Zeilen berühren (Beispiel: Imports, siehe unten).

## Strukturelle Regeln (damit Konflikte gar nicht erst entstehen)

### Enum-Werte des Forks ab 1000
Upstream nummeriert z. B. `AuditLogActionEnum` fortlaufend. Ein gleicher Wert
an *anderer* Stelle erzeugt **keinen** Git-Konflikt, sondern Python macht
still einen Alias daraus (falsche Audit-Logs). Deshalb:
- Eigene Enum-Werte immer im Bereich **1000+** vergeben.
- `upgrade_checks.py enum-dupes <tag>` prüft das (in beiden Skripten aktiv);
  Upstreams eigene, beabsichtigte Aliase werden ignoriert.

Historie: bis v4.83.1 war `upgrade_lifetime = 20`; v4.83.5 belegt 20 mit
`delete_mailbox`. Seit v4.83.5 ist `upgrade_lifetime = 1000`. Beim Deploy
von v4.83.5-cb wurden die 4 bestehenden Zeilen umgestellt (erledigt
2026-11-07):
```sql
UPDATE admin_audit_log SET action = 1000 WHERE action = 20;
```

### Abhängigkeiten nur in `fix/uv-lock-protobuf-conflict`
Nur dieser Branch ändert `pyproject.toml`/`uv.lock` (protobuf 5.x,
cachetools, google-api-client). Andere Feature-Branches fügen keine eigenen
Deklarationen hinzu, wenn das Paket schon transitiv vorhanden ist (so macht
es Upstream mit `cachetools` auch). Bei `uv.lock`-Konflikt in diesem Branch:
`git checkout --ours uv.lock && uv lock`, prüfen, dass protobuf 5.x bleibt.
Dieser Branch wäre ein guter Kandidat für einen Upstream-PR (Issue #2797);
nach Übernahme durch Upstream aus `DEPLOY_BRANCHES` entfernen.

### Imports in `app/admin/user.py`
`feature/admin-create-user` sortiert den `from app.models import (...)`-Block
um. Andere Branches ändern diesen Block nicht, sondern importieren in einer
**eigenen Zeile davor** (`from app.models import PartnerSubscription, PartnerUser`)
und loggen über `AdminAuditLog`-Classmethods (`upgrade_lifetime`,
`delete_user`), damit `AuditLogActionEnum` nicht doppelt importiert wird
(ruff F811).

### Alembic: mehrere Heads
`feature/user-blacklists` hat eigene Migrationen. Mit jedem Upstream-Release,
das neue Migrationen mitbringt, entsteht ein zweiter Head.

**Gelöst seit v4.83.5-cb:** `sl-migration` in
`/opt/arcane-projects/simplelogin/compose.yaml` führt `alembic upgrade heads`
(Plural) aus, und `sync-deploy.sh` hat `ALLOW_MULTIPLE_ALEMBIC_HEADS=1`.
Mehrere Heads sind damit ok, **es braucht keine Merge-Migrationen mehr**.
(Bei neuen Migrationen im Blacklist-Branch `alembic revision --head <head>`
angeben.) Merge-Migrationen dürften ohnehin nicht automatisch im
Deploy-Branch erzeugt werden: Ihre Revision landet in `alembic_version` und
muss im nächsten Deploy weiter existieren.

### Bereits upstream gemergte Branches
Wenn ein eigener Fix upstream übernommen wurde (z. B. `fix_oidc_scopes` in
v4.82.3), den Branch aus `DEPLOY_BRANCHES` entfernen.

### 2FA bei OIDC-Login (`feature/oidc-skip-mfa-amr`)
Upstream überspringt die SimpleLogin-2FA nur beim Proton-Login. Der Branch
ergänzt `OIDC_SKIP_MFA_AMR` (kommagetrennte `amr`-Werte nach RFC 8176): Steht
einer davon im **verifizierten** ID-Token (Signatur per JWKS bzw. bei HS* per
Client-Secret, dazu `iss`, `aud`, `exp`), entfällt TOTP/FIDO. Leer = Upstream-
Verhalten. Authentik setzt `pwd`, `mfa` (MFA-Gerät validiert), `user`
(passwortloses WebAuthn), `sc` (Zertifikat). Für uns: `OIDC_SKIP_MFA_AMR=mfa`
in `/opt/arcane-projects/simplelogin/.env`. Berührt nur `app/auth/views/oidc.py`,
`login_utils.py`, `app/config.py` – bei Konflikten dort zuerst hier schauen.

## Sonstiges

- Tests brauchen seit v4.83.x zusätzlich **Redis** auf `localhost:6379`
  (`scripts/run-test.sh` startet nur Postgres); der Preflight startet beides.
- Bekannte, bereits bestehende `ruff format`-Abweichungen aus dem
  Blacklist-Branch: `app/regex_utils.py`, `app/user_audit_log_utils.py`.
- `app/sender_blacklist.py` cacht Muster 5 min (`TTLCache`). Tests, die
  Muster anlegen, müssen danach `clear_sender_blacklist_cache()` aufrufen,
  sonst sehen sie einen von früheren Tests gefüllten leeren Cache.
- Seit v4.85 deklariert Upstream selbst `protobuf ~= 5.27`;
  `fix/uv-lock-protobuf-conflict` ändert nur noch google-api-python-client,
  google-auth-httplib2 und cachetools. Bei `uv.lock`-Konflikten dort besser
  von **Upstreams** Lock ausgehen (`git show <tag>:uv.lock > uv.lock && uv lock`)
  als von `--ours`: dann weichen nur die gewollten Pakete ab.
- Neue Upstream-Migrationen vor dem Deploy ansehen (Extensions wie
  `pg_trgm`, `CREATE INDEX CONCURRENTLY`, Datenmigrationen). Der Preflight
  listet sie gegenüber dem zuletzt deployten Release auf.
- Sender-Blacklist-Muster haben **Such-Semantik** (`re.search`), Anker mit
  `^`/`$`, z. B. `@domain\.tld$`. Zwischen `203f8dda` (03/2026) und
  v4.83.5-cb wurde versehentlich per `fullmatch` geprüft, dadurch waren 12
  von 14 Prod-Mustern wirkungslos; seit `fc6b1698` wieder `search`, durch
  Tests abgesichert.
- `ERROR ... Prometheus metrics are not enabled: METRICS_SERVER_PORT is not set`
  in sl-email/sl-job-runner seit v4.83.5 ist nur Info (Upstream loggt das als
  ERROR), solange keine Metriken gewünscht sind.

## Verlauf

| Release  | Besonderheiten |
|----------|----------------|
| v4.82.3  | `fix_oidc_scopes` upstream gemergt, aus Liste entfernt |
| v4.83.1  | Alembic-Merge (FIDO/Blacklist, Email-Canonical-Indizes); Import-Konflikt admin-create-user manuell im Deploy-Branch |
| v4.83.5  | Deployt 2026-11-07 via Arcane. Alembic-Merge (partner_user-Indizes), danach Umstellung auf `upgrade heads`; Enum-Kollision 20 → `upgrade_lifetime = 1000` + Daten-Update; Import-Konflikt dauerhaft im Bulk-Branch gelöst; Blacklist-Branch ohne eigene Dependency; `prometheus-client` neu; Tests brauchen Redis; Preflight-Skript + Checks in sync-deploy eingeführt; Blacklist-Matching zurück auf `search` (Image neu gebaut, gleicher Tag; erster Build war `sha256:5f5ec924…`) |
| v4.83.7  | Image gebaut 2026-11-25 (`sha256:3a239b6c…`, inkl. `feature/oidc-skip-mfa-amr`; erster Build ohne das Feature war `58d0dca4…`), deployt ca. 2026-12-17 (`OIDC_SKIP_MFA_AMR=mfa` steht in compose.yaml, `OAUTHLIB_RELAX_TOKEN_SCOPE` auskommentiert). Import-Konflikt `tests/test_email_handler.py` im Blacklist-Branch gelöst; keine neuen Migrationen; gunicorn 23, limits 4.1; neuer Docker-`ENTRYPOINT` (`scripts/docker-entrypoint.sh`, nur aktiv mit `SL_UID`; Services mit eigenem `entrypoint:` in compose.yaml umgehen ihn); optional `POSTFIX_BACKUP_PORT` |
| v4.85.4  | Deployt 2026-12-23 (`sha256:bfb4ff9e…`, Dump `/dumps/pre-v4.85.4-cb.dump`). Großer Dependency-Sprung (SQLAlchemy 2.1, Flask 3, Werkzeug 3, psycopg 3, flask_admin 2.2, alembic 1.20); `DB_URI=postgresql://…` bleibt, Upstreams `pg_dialect` setzt psycopg 3 ein. Keine neuen Migrationen. Blacklist-Test brauchte Cache-Reset (schnellere Upstream-Suite); eigene protobuf-Zeile entfernt (Upstream pinnt selbst). Neu optional: `READINESS_TOKEN` (`/health/ready`), `LOG_FORMAT=json`, `MONITOR_*`, `CONTACT_CREATION_LIMIT` (Default 100/6 h) |
