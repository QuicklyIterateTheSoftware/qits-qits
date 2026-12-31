# Disaster Recovery & Restore Guide

This document describes how to restore a single component or the entire `qits` platform from scratch on an empty machine using restic backups (epic `qits-6000`).

---

## Backup Architecture Summary

- **Tool & credentials:** `restic` with a single repository password stored on the platform for scheduled backups, retention clean-up, and weekly restore tests, plus an **offline copy kept by the owner** for total-loss recovery.
- **Storage layout:** `/srv/qits/orchestrator/backup/<component>/<sensible-dirs>` on the backup target (starting with `ws-proof`).
- **Consistency:** Within every component, `qits-orchestrator` backs up databases first (uncompressed plain-SQL `pg_dump --no-owner --no-acl` streamed into restic for content-defined chunking deduplication) and then `/srv/<project>/<component>/<name>` directories, all linked by a shared `run:<runId>` tag.
- **What IS backed up:**
  - `qits-githost` bare repositories (`/srv/qits/qits-githost/data`) — **GitHub is NOT the backup of the platform.**
  - Every component's PostgreSQL databases (including eventstream outboxes), with `NotBackedUp` tables (such as `qits-release`'s single test results and step logs) retaining their **schema only** so restored services start cleanly.
  - Every component's private `/srv/<project>/<component>/<name>` directories (such as `qits-workspaces` transcripts under `/srv/qits/qits-workspaces/data`), unless explicitly marked `backup: false` in `.config/qits/backup.yml`.
- **What is NOT backed up:**
  - `qits-artifacts` (`backup: false`): neither its database nor its OCI/Maven/npm blobs are backed up. After a total loss, `qits-artifacts` starts empty and active images are rebuilt/republished from the restored `qits-githost` repositories.
  - `qits-database` (`backup: false`): raw `PGDATA` files are never snapshotted; databases are backed up logically via `pg_dump`.
  - `qits-workspaces` internal git mirror cache (`git-cache` volume) and node checkouts (`/srv/.../workspaces/ws-*`).

---

## Prerequisites for Total-Loss Restore (Empty Machine)

1. **Offline restic password** (stored in a `0600` file, e.g. `/root/restic.password`).
2. **Restic repository URL/path** (`RESTIC_REPOSITORY`, e.g. `sftp:<user>@ws-proof:/srv/qits/orchestrator/backup` or the configured `rest:` endpoint).
3. **Clean Linux host** with:
   - Docker Engine (`docker`, `docker compose`)
   - `restic`, `postgresql18-client` (`psql`), and `git` (or the `qits/build-images/backup-runner` container image)
   - `qits-bootstrap` binary (built from `qits-bootstrap-gocli`)
4. **Domain & DNS credentials** for bringing the platform back online (`QITS_DOMAIN`, `QITS_PUBLIC_IP`, `QITS_DNS_HETZNER_TOKEN`).

---

## Total-Loss Restore Procedure (Exact 3-Stage Order)

After a total loss, service container images do **not** exist because `qits-artifacts` is not backed up. Recovery follows the exact three-stage order below.

### 0. Inspect available backup runs (dry run)

Preview the newest consistent `run:<runId>` and verify what will be restored in each stage without modifying disk or databases:

```bash
export RESTIC_REPOSITORY="sftp:<user>@ws-proof:/srv/qits/orchestrator/backup"
export RESTIC_PASSWORD_FILE="/root/restic.password"

qits-bootstrap restore \
  --dry-run \
  --srv-root /srv
```

To pin an earlier backup run instead of the newest complete run, pass `--run-id <runId>` to all stages below.

---

### Stage 1 — Restore `qits-githost` bare repositories directly from restic (no GitHub)

Restore `qits-githost` first so the empty machine has the authoritative local git source for `qits` and every other project (`nodes`, `public`, ...) without relying on GitHub:

```bash
qits-bootstrap restore \
  --stage githost \
  --run-id <runId> \
  --srv-root /srv \
  --verify-git
```

This restores the `qits-githost` snapshot from `run:<runId>` directly into `/srv/qits/qits-githost/data` (using restic's `<snapshotId>:<sourcePath> --target <targetDir> --delete` subpath syntax so files are never double-nested and stale files are pruned) and verifies every bare repository with `git fsck --connectivity-only`.

Materialize a local wrapper checkout directly from the restored bare repository (still with zero GitHub dependency):

```bash
git clone /srv/qits/qits-githost/data/<qits-qits-storage-id>.git /opt/qits-restore/qits-qits
```

---

### Stage 2 — Prepopulate PostgreSQL databases and `/srv/<project>/<component>/<name>` directories

Start a fresh PostgreSQL 18 instance (using the platform's superuser password) and prepopulate every backed-up database and `/srv` directory from the **same** `run:<runId>`:

```bash
export QITS_RESTORE_POSTGRES_DSN="postgres://postgres:<superuser-password>@127.0.0.1:5432/postgres?sslmode=disable"

qits-bootstrap restore \
  --stage state \
  --run-id <runId> \
  --srv-root /srv
```

What Stage 2 does:
- Creates each backed-up PostgreSQL database (across `qits`, `nodes`, `public`, and any other projects) and streams `restic dump <snapshotId> <component>/databases/<database>.sql | psql -v ON_ERROR_STOP=1`.
- Preserves schema-only definitions for `NotBackedUp` tables (e.g. `qits-release` test results and step logs) while restoring all backed-up data (releases, versions, approvals, Android signing key, deployments, projects, IDP, events, etc.).
- Restores every backed-up `/srv/<project>/<component>/<name>` directory (such as `qits-workspaces` transcripts).
- Leaves `qits-artifacts` empty and skips raw `qits-database` `PGDATA` files.

---

### Stage 3 — Rebuild/republish active images for all projects and reconcile against restored state

Because `qits-artifacts` starts empty, every active image referenced by the restored `qits-deployments` and `qits-release` databases must be rebuilt and republished from the restored `qits-githost` repositories before services try to pull them (preventing `404 Not Found` errors).

1. **Bootstrap the core platform against the restored local git repos and prepopulated state:**

   ```bash
   qits-bootstrap bootstrap \
     --wrapper-dir /opt/qits-restore/qits-qits \
     --domain <domain> \
     --public-ip <public-ipv4> \
     --acme-mode production
   ```

   This builds and publishes the seed/core `qits` images into `qits-artifacts` from the restored local sources and brings up `qits-githost`, `qits-artifacts`, `qits-deployments`, `qits-release`, `qits-idp`, `qits-projects`, `qits-dns`, `nodes-control`, and the platform train.

2. **Reconcile active images across ALL projects (`qits`, `nodes`, `public`, ...):**

   Query the restored `qits_deployments` database (all `ACTIVE` deployments and their resolved OCI image coordinates) and check `qits-artifacts` for every active deployed image tag across every project. Authenticate with `--registry-token` (or `QITS_RESTORE_REGISTRY_TOKEN` / `QITS_TOKEN`), `--registry-username`/`--registry-password`, or an existing `docker login registry.qits.<domain>` entry in `~/.docker/config.json`:

   ```bash
   qits-bootstrap restore \
     --stage reconcile \
     --postgres-dsn "$QITS_RESTORE_POSTGRES_DSN" \
     --registry-url "https://registry.qits.<domain>" \
     --registry-token "$QITS_TOKEN"
   ```

   Every entry printed as `[REBUILD/REPUBLISH]` is an active deployment whose image tag is currently missing (`404`) in `qits-artifacts`.

3. **Rebuild and republish missing non-seed / other-project images (`nodes`, `public`, ...):**

   For each project and component listed as `[REBUILD/REPUBLISH]`, trigger its release rebuild from the restored `qits-githost` repository (in dependency order) so its active version/tag is published into `qits-artifacts` and matches the restored `qits-deployments` and `qits-release` records.

4. **Re-run reconciliation until zero images are missing:**

   ```bash
   qits-bootstrap restore \
     --stage reconcile \
     --postgres-dsn "$QITS_RESTORE_POSTGRES_DSN" \
     --registry-url "https://registry.qits.<domain>" \
     --registry-token "$QITS_TOKEN"
   ```

   Confirm the summary reports `missing_images=0`.

---

## Single-Component Restore (Database + Files Together)

To restore one component without touching the rest of the platform, inspect its backup status and snapshots first:

```bash
# List all components sorted largest-first (add -o json for machine output)
qits data-backups list

# Show one component's databases, excluded tables, directories, and recent snapshots
qits data-backups show --project <project-slug> --component <component>
```

Then restore the component's database(s) and `/srv/<project>/<component>/<name>` directory(ies) together from a consistent `run:<runId>` via `qits-orchestrator`'s single-component restore door (`POST /orchestrator/api/backups/projects/<project-slug>/components/<component>/restore`), which:
1. Scales the component's service to `0` via `qits-deployments`.
2. Restores all of the component's databases and private directories from the same `run:<runId>`.
3. Scales the component back up and verifies readiness.

*(Note: `qits repositories backup` manages GitHub mirror copies of repositories; platform data backups are always managed under `qits data-backups`.)*

---

## Post-Restore Verification Checklist

- [ ] `qits-bootstrap restore --stage reconcile --registry-url https://registry.qits.<domain>` reports `missing_images=0` across `qits`, `nodes`, `public`, and all other projects.
- [ ] All deployed services across all projects are running and healthy (`qits deployments list`).
- [ ] `qits-githost` serves all restored repositories and passes `git fsck --connectivity-only`.
- [ ] `qits-release` holds the restored release history and Android signing key, and `NotBackedUp` tables exist with clean schemas.
- [ ] `qits-workspaces` transcripts under `/srv/qits/qits-workspaces/data` are intact.
- [ ] `qits data-backups list` reports the configured restic repository and non-zero snapshot count.
- [ ] Trigger a dry-run or live `backup` and `restore-test` run in `qits-orchestrator` and confirm both succeed with no open backup alerts in `qits-observability`.
