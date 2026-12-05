# qits-platform-system — the base system information panels

Decided 2026-08-23. One PLATFORM service + SPA that shows the machine the platform runs on:
a live `glances` terminal for the host, the swarm (nodes, services, configs, secrets), and each
node's local docker resources with a shell into any container. Operators stop falling back to ssh.

Repos: `services/qits-platform-system` (Quarkus, platform tier, segment `/system`) and
`frontends/qits-platform-spa-system` (Angular 21, embedded by Quinoa at `service/src/main/webui`).
Both modelled on `qits-platform-maintenance` / `qits-platform-spa-maintenance` — same module split
(`system/` domain + `service/`), same clone-alone-builds-green law, same oidc shape (`qits:admin`
people, `qits:system` machines), same `deployments.yml` stanza (`deployment_target: platform`,
`routes: /system`, `navigation: System:14`, `health_path: /system/q/health/ready`, NO `resources:`).

**Stateless.** No postgres, no flyway: every answer is read live from the docker daemon; the only
state is the in-memory terminal registry.

## Decisions (2026-08-23, with the user)

1. **This service holds the docker socket** — the third holder after qits-containers and
   qits-deployments. It reads swarm/host state with the docker CLI and owns the PTYs that drive
   `docker exec -it` / `docker run -it`. No exec capability is added to qits-containers' machine
   API: the power stays behind `qits:admin` in one admin console. The grant is an extras block
   (`mounts[]=bind:/var/run/docker.sock…`, `groups[]=${DOCKER_GID}`), a recorded, deliberate act.
2. **glances runs as a container from `nicolargo/glances`, pulled through the platform mirror**
   (`mirror.dev.localhost:8080/hub/nicolargo/glances:4.5.6-full`), on a PTY the service owns. Not
   baked into the service image. Fallback only if the mirror path fails live: a dedicated
   `images/qits-oci-glances` image on the train.
3. v1 reaches ONE node: the one this service runs on (`docker info` → `Swarm.NodeID`). Node-scoped
   reads for another node answer 409 `NODE_REMOTE`. Swarm-level reads are cluster-wide from the
   manager.

## What it does NOT do (v1)

- No writes to swarm or docker: no scale, no restart, no rm, no config/secret create. Read + shell.
- No secret VALUES (swarm does not expose them; the UI shows metadata). Config data IS shown
  (base64-decoded) — it is configuration, behind `qits:admin`.
- No per-node agents: other nodes' containers are not reachable.
- No store: a restart drops every terminal session (the SPA reconnects, gets "no longer running").

## Sources of truth

| Fact | Read from | How |
|---|---|---|
| host | `docker info --format '{{json .}}'`, `docker system df --format '{{json .}}'` | one bounded CLI call each |
| swarm | `docker node ls/inspect`, `service ls/inspect/ps`, `config ls/inspect`, `secret ls/inspect` | `--format '{{json .}}'` for ls (one JSON per line), inspect = JSON array |
| node-local | `docker ps -a`, `container inspect`, `logs --tail`, `image ls`, `volume ls`, `network ls` | same |
| a terminal | `docker run -it … glances` / `docker exec -it <id> <shell>` on a PTY | the CLI is the child; see "Terminals" |

Every CLI call has a timeout (`qits.system.docker.call-timeout`, PT20S) and an output bound; a
failed read is 503 `{"message"}` naming docker's last words, never a 404.

## Config (`qits.system.*`, defaults in the domain jar at ordinal 100)

```
docker.binary=docker                   docker.call-timeout=PT20S
glances.image-repo=mirror.dev.localhost:8080/hub/nicolargo/glances   glances.image-version=4.5.6-full
glances.args=                          glances.pull-at-startup=true   (bounded, logged, never fatal)
terminals.linger=PT60S                 terminals.max-sessions=8
terminals.scrollback-bytes=262144      terminals.write-timeout=PT5S
terminals.owner=${quarkus.application.name}   (label value; two platforms on one daemon must not sweep each other)
```

## API — `/system/api`, roles `qits:admin` (people) or `qits:system` (machines); WS `qits:admin`

```
GET  /overview                          → {host: HostInfo, usage: DiskUsage, swarm: {state, nodeId, managers, nodes}}
GET  /swarm/nodes                       → [NodeSummary]         GET /swarm/nodes/{id} → NodeDetail
GET  /swarm/services                    → [ServiceSummary]      GET /swarm/services/{id} → ServiceDetail{…, tasks:[Task]}
GET  /swarm/configs                     → [ConfigSummary]       GET /swarm/configs/{id} → ConfigDetail{…, data}
GET  /swarm/secrets                     → [SecretSummary]       (metadata only)
GET  /nodes/{id}/containers?all=true    → [ContainerSummary]    GET /nodes/{id}/containers/{cid} → ContainerDetail
GET  /nodes/{id}/containers/{cid}/logs?tail=200 → {text, truncated}
GET  /nodes/{id}/images | /volumes | /networks
POST /terminals {kind: "GLANCES"} | {kind: "EXEC", container: "<id|name>", shell: "bash"|"sh"}
       → 201 Terminal (GLANCES: 200 + the existing one when one is live — find-or-create)
       400 bad kind/shell/ref · 404 container unknown · 409 not running | max sessions · 503 docker unreachable
GET  /terminals → [Terminal]   GET /terminals/{id} → Terminal | 404   DELETE /terminals/{id} → 204
WS   /system/api/terminals/{id}          attach: replays scrollback, then live
Terminal = {id, kind, container:{id,name}|null, shell|null, createdAt, createdBy, attachedClients, socketPath}
```
Errors are `{"message": "…"}`; node-scoped reads for a foreign node: 409
`{"code":"NODE_REMOTE","message":"only the local node is reachable in v1"}`. Wire names camelCase.

WS protocol (identical to the workspaces/projects terminals): client→server text frames
`{"type":"data","data":"…"}` and `{"type":"resize","cols":N,"rows":M}`; server→client raw PTY
text; on exit `\r\n\e[33m[terminal exited (code N)]\e[0m\r\n` then close **1000** (final, no
reconnect); unknown id → note + 1000; anything else (restart) → non-1000, the client reconnects
and gets the replay.

## Terminals

- PTY from `ForeignPty` (libc via `java.lang.foreign`, copied from qits-projects) + the
  child-opens-the-pts launch `sh -c 'exec 0<>"$0" 1>&0 2>&0; exec "$@"' <slave> setsid --ctty …`
  (the PID-1 SIGHUP incident fix; `HangupImmunity` as backstop). Reader = platform daemon thread.
- glances: `docker run --rm -it --name qits-system-glances-<id> --label qits.system.session=<id>
  --label qits.system.kind=glances --label qits.system.owner=<owner> --pid host --network host
  -v /var/run/docker.sock:/var/run/docker.sock:ro --cap-drop ALL --security-opt no-new-privileges
  --memory 512m --memory-swap 512m --pids-limit 256 --oom-score-adj 500 -e TERM=xterm-256color <repo>:<version> <args>`.
- exec: `docker exec -it -e TERM=xterm-256color -e QITS_SYSTEM_SESSION=<id> <canonical 64-hex id> <shell>`;
  the ref the caller sent is validated (`[A-Za-z0-9][A-Za-z0-9_.-]{0,127}`) and resolved through
  `docker container inspect` first; the argv never carries the caller's string.
- Lifecycle: created by POST, linger armed at creation and re-armed on last detach (PT60S →
  terminate); DELETE terminates now. Terminate = polite `^C^D` (exec) → pty close → destroy →
  2 s → destroyForcibly; glances additionally `docker rm -f` by name (the container outlives a
  dead CLI). Boot sweep: `docker rm -f $(docker ps -aq --filter label=qits.system.owner=<owner>)`.
- A stalled client (`write-timeout`) is dropped and closed 1011; it reconnects.

## Registration

- cli-bootstrap `PlatformModel`: `DEPLOYABLES` + `PLATFORM_SERVICES` + `IDP_CLIENT_APPS` gain
  `platform-system`; `SEEDED_REPOS` gains `platform-spa-system`. `ComposeTemplate`: idp client
  `qits-platform-system` (roles `qits:system`, audiences `${IDP_AUDIENCES}`);
  extras block `qits-platform-system`: socket bind + `groups[0]=${DOCKER_GID}`,
  `mounts[1]=volume:qits-platform-system-config:/work/config`, `env.DOCKER_CONFIG=/work/config`,
  `QITS_AUTH_MACHINE_REQUIRED`, `QUARKUS_OIDC_AUTH_SERVER_URL`,
  `QITS_SYSTEM_GLANCES_IMAGE_REPO/_VERSION`, `QITS_OBSERVABILITY_URL`. `SeedPhases.dockerConfig`
  writes this service's `config.json` with BOTH the registry and the mirror vhost (the edge grants
  no anonymous reads; the mirror pull needs the credential).
- wrapper `.gitmodules`: both repos (`--name`, `ignore = all`, `update = merge`, `branch = main`).

## Rollout (the maintenance recipe)

1. Seed both repos on GitHub; add as submodules here.
2. Release cli-bootstrap; release the wrapper (catalog).
3. `PUT /git/<name>` ×2 on the githost, seed mains, projects reconcile (UUID rows + GitHub twins).
4. idp client + extras + `config.json` (registry + mirror auth) on `qits-platform-system-config`;
   secret in `.qits-bootstrap.env`.
5. SPA release → service webui gitlink bump → service release → deployer creates the service.
6. Browser proof: Overview glances; swarm lists; node → containers → [sh]; terminate; no leftovers.

## Execution targets (qits-1481)

A new Maven module, `targets/`, sits beside the existing `system/` and `service/` modules.
It brings this service's first database: flyway location `db/system/migration`, tests on
`EmbeddedPg`.

This amends decision 1 above. **Writes are allowed in the `targets` module only**: target
rows, lease rows and work-volume rows, plus runner control sent over its own socket. Every
docker read under "Sources of truth" stays read-only, unchanged.

Amended again by qits-2904: **the `targets` module files and resolves sign-in issues** at
qits-projects (`POST /projects/api/work` with an ISSUE, `POST …/work/{id}/status` to RESOLVED),
as its own `qits:system` client, and reads qits-egress's claude login status (`GET
/egress/api/claude-credential`, never a token). That is the only write outside its own store and
socket; it is bookkept in `login_issue` and described under "Sign-in issues" below.

### Database

- `target`: id, name, slots_total, minimums (`min_ci`, `min_workspace`, `min_desk`), optional
  maximums (`max_ci`, `max_workspace`, `max_desk`; null is no ceiling, qits-1813), capabilities,
  credential_volume, login_claude/login_kimi, registration_token_id/subject, client_id,
  quarantine and health columns. `slots_total` is the effective total (qits-2940): the smaller of
  `slots_setting` (an operator's ceiling, null is none) and `slots_by_memory` (the most leases of
  one type the target's memory holds, null when it cannot be derived) where either is known, else
  `slots_reported` (the runner's last `hello`).
- `lease`: id, slot_type (CI/WORKSPACE/DESK), owner_app, owner_ref, project_id, work_key,
  pin_target_id, target_id, priority, state, spec, spec_hash, exit_code, timestamps.
- `work_volume`: owner_app, work_key, target_id, volume_name, timestamps.
- `login_issue` (qits-2904): subject (`target:<id>` or `qits-egress`), harness, target_id,
  target_name, issue (qualified id at qits-projects), opened_at, resolved_at, resolution; one open
  row per (subject, harness).

### Doors — `/system/api`

| Door | Roles | Notes |
|---|---|---|
| `POST /targets` | admin, admin-agent, system | answers the target plus `installLine`, once |
| `GET /targets`, `GET /targets/{id}`, `GET /targets/{id}/health` | admin, admin-agent, system, agent | DTO carries slotsTotal (the effective total), `slots{setting, byMemory, reported, source: SETTING\|MEMORY\|REPORTED}` (qits-2940), minimums, maximums, used, login, credentialVolume, loginCommand, kimiLoginCommand, connected, quarantined, runnerVersion |
| `PATCH /targets/{id}` | admin, admin-agent, system | 409 `MINIMUMS_EXCEED_TOTAL` against the total the patch results in; 409 `MAXIMUM_BELOW_RESERVATION` (qits-1813: a type never runs more leases than its maximum); `slots` (qits-2940): 0..1024 sets the operator's ceiling, an explicit null clears it, absent leaves it |
| `POST /targets/{id}/slots/recalculate` | the `PATCH` roles | qits-2940, `recalculateTargetSlots`: recalculates the effective total now, answers the target; a moved total is acked to the runner |
| `DELETE /targets/{id}` | admin, admin-agent, system | 409 `TARGET_BUSY` while a lease is not ENDED; else sends `Retire` |
| `POST /targets/{id}/registration-token` | admin, admin-agent, system | rotates the token, answers a new `installLine` |
| `POST /targets/{id}/greenlight` | admin, admin-agent | |
| `POST /targets/{id}/healthcheck` | admin, admin-agent, system, agent | 202 `{requestId}` |
| `POST /targets/{id}/login-check` | admin, admin-agent | 202; 409 `TARGET_UNAVAILABLE` when not connected |
| `GET /targets/install.sh` | `qits:target-runner-registration` + the read roles | toolkit `InstallScript` |
| `POST /targets/{id}/register` | `qits:target-runner-registration` only | answers `{clientId, secret, tokenUrl, audience, socketUrl}` |
| `POST /leases` | `qits:system` | 201 QUEUED; 409 `LEASE_EXISTS` for a live owner/ownerRef |
| `GET /leases`, `GET /leases/{id}` | `qits:system` (own leases); admin and agent read all | |
| `PUT /leases/{id}/spec` | `qits:system`, the owner | a roll: the runner recreates the container |
| `DELETE /leases/{id}` | `qits:system`, the owner | ENDING, then ENDED once the runner reports it gone |
| `DELETE /work-volumes/{workKey}` | `qits:system`, the owner | purges the volume; 409 while a live lease uses it |
| WebSocket `/system/targets/socket` | `qits:target-runner` | `sub` matched against `target.client_id`; `qits.auth.machine.required=true` |

### Config

```
qits.system.targets.tenants.<app>=<TYPE>                      (who may lease which slot type)
qits.system.targets.slot-images.{ci,workspace,desk}
qits.system.targets.registry-mirrors.{registry-hosts,mirror-hosts,upstreams}
qits.system.targets.runner-version-override
qits.system.targets.reconnect-grace=PT2M
qits.system.targets.silence-limit=PT1M                        (a runner connection with no frame this long is dropped, qits-2944)
qits.system.targets.silence-check-interval=15s
qits.system.targets.commission-reconcile-interval=1h
qits.system.targets.public-url                                (wss base, default wss://system.qits.${QITS_DOMAIN})
qits.system.targets.estate-interval=PT1M
qits.system.targets.healthcheck.schedule=PT1M,PT15M,PT30M,PT60M,PT90M,PT120M,PT180M
qits.system.targets.healthcheck.timeout=PT5M
```

A failing `login` or `slots` health check is reported and never quarantines a target (decided
2026-10-23): a signed-out target must not stop CI. The sign-in gate still holds WORKSPACE and
DESK leases QUEUED on a signed-out target, with a detail naming the target and its login command.

### Sign-in issues (qits-2904)

A target that is registered, connected and can ever run WORKSPACE, DESK or AGENT leases, reading
ABSENT for a harness in `qits.system.targets.login-issues.harnesses` (default `claude`), gets one
OPEN issue in `login-issues.project` (default `qits`), at most 280 characters, ending with
`qits targets sign-in --target <name> --harness <harness>`. A dead claude login in qits-egress
(held, and not usable or its last refresh failed) is one issue naming a connected target to sign in
on, and holds back the per-target claude issues while it lasts. Each resolves itself once the login
reads PRESENT again (or qits-egress's is usable), or its target is deleted or stops running those
leases. One open issue per `(subject, harness)`; a pass on every login change and every
`login-issues.sweep` (PT5M).

```
qits.system.targets.login-issues.enabled=true
qits.system.targets.login-issues.harnesses=claude
qits.system.targets.login-issues.project=qits
qits.system.targets.login-issues.sweep=PT5M
qits.system.targets.login-issues.projects-url=https://projects.qits.${QITS_DOMAIN}/projects/api
qits.system.targets.login-issues.egress-url=https://egress.qits.${QITS_DOMAIN}/egress/api
```

### Events (qits-eventstream)

- `TargetLeaseChanged{leaseId, ownerApp, ownerRef, slotType, targetId, targetName, state, exitCode,
  detail, oomKills, oomScope, projectId}`: on every state change. `projectId` (qits-2907) is the SLUG of
  the project the lease belongs to (its own `projectId`, else a qits-projects DESK lease's `ownerRef`),
  the key the events store filters a project's events by; absent for a lease no project owns.
  `targetName` (qits-2956) is the target's name, the readable twin of `targetId`, which stays the
  machine id no screen shows; absent while the lease has no target.
- `TargetLoginChanged{targetId, targetName, claude, kimi, checkedAt}`: on every change of either value.
- `TargetOomKilled{targetId, targetName, nodeOomKills, kernelOomKills, delta, projectIds}`: when the
  node's OOM counter rose (qits-1818). Each of `projectIds` (qits-2956) is the SLUG of a project whose
  lease occupied the target then; a project whose slug cannot be read keeps its id.

### The runner

The other side of the socket is `qits-system-runner-daemon`
(`components/qits-system/qits-system-runner-daemon`), one process per target node. It holds
that node's docker socket, starts and stops lease containers, and reports slots and sign-in
state back. See dossier page "The runner: qits-system-runner-daemon" (qits-1481) for its
frames, slot policies and derived names.

## Status

- 2026-08-23 — decided; worktree `feature/system` (`/home/wohlben/code/qits-qits-system`);
  three Opus subagents building service, SPA and the bootstrap wiring in parallel.
- 2026-08-23 evening — all three work packages green: service (94 unit tests, PackagedSurfaceIT
  11/11 against the NATIVE binary; live smoke on the WSL host: exec into the edge container,
  resize honoured, glances dashboard through the ro socket, no leftovers), SPA (86 tests, 11
  browser screenshots against a stub), cli-bootstrap (477 tests; `platform-system` in the four
  lists, extras block, `config.json` for registry + mirror). Rollout: cli-bootstrap
  2026.823.171206, wrapper 2026.823.171252 (merged over the gateway-retirement main), projects
  reconcile adopted both repos (rows dc85aa7d / 945daacb, githost mains at the GitHub heads),
  idp client `qits-platform-system` live (extras imported + `service update --env-add`; token
  minting 200), 14 extras entries imported (system 10, idp 4), `config.json` with registry AND
  mirror auth on `qits-platform-system-config` (manifest inspect 200 against both), glances
  image pre-pulled through the mirror with a service credential (PROVEN: `hub/` prefix + Basic
  client credential). SPA 2026.823.171747 (a branch already in main is refused by the door —
  ALREADY_INTEGRATED — so a release needs one commit of its own), service 2026.823.171819
  promoted to environment/dev. Lesson re-learned live: `timeout 25 docker run --rm …` leaves the
  container running when the CLI dies — the `docker rm -f` belt is not optional.
- 2026-08-23 19:25 — **LIVE on wohlben.eu.** CI runs SUCCESS (post-receive b890d06b, release
  a32aba79), deployer created `qits-platform-system` 1/1 at 5028372, health 200, nav shows
  System. Browser proof through the public edge as `claude-verify`: Overview draws glances
  (host CPU/MEM/LOAD, 24 containers via the ro socket), Nodes → node → containers → `sh` into
  `qits-platform-edge.1` answers `uid=1001`, resize + Terminate + Stop glances all clean, zero
  leftover containers, service log shows every open/end. Screenshots in the main worktree's
  `.playwright-mcp/system-live-0*.png`. Released mains synced to GitHub with their tags.
- 2026-08-23 19:40 — user asked that glances close automatically when leaving the Overview:
  `qits.system.terminals.glances-linger=PT3S` (last-detach grace for GLANCES only; EXEC keeps
  the general linger; still find-or-create shared). Released SPA 2026.823.173245 (wording) and
  service 2026.823.173309 (deployed 451cb1c); proven live — navigate away, container gone,
  log `Ending GLANCES terminal … (unattended for PT3S)`.
