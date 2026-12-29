# qits-qits

Home repository aggregating the application's submodules.

For how to develop on the platform, run `qits help guide`: it prints the platform's current guide for where you are, a workstation or an agent, desk or refinement room inside the platform.

## Layout

Submodules are grouped by the component they belong to, not by the role they
play:

    components/<component>/<repository>

One directory per technical component, and every submodule lives in one. A
component is any cohesive unit of the product — it does not need a deployable
(`components/qits-ci/` holds service, frontend and daemon together;
`components/qits-integrations/` holds two libraries and no service). This
replaces the old role directories (`services/`, `daemons/`, `libs/`,
`frontends/`, `cli/`, `images/`). The component directory name says what the
thing is, never how it is built (`qits-database`, not `qits-postgresql`).

Repository names follow `<component>[-<modifier>]-[<language>]<role>`:
`qits-ci-service`, `qits-ci-frontend`, `qits-ci-daemon`, `qits-idp-service`,
`qits-eventstream-javalib`, `qits-integrations-golib`. Roles are `service`,
`frontend`, `app`, `daemon`, `oci`, `cli`, `lib` and `monorepo` (`app`: a
deployable application of its own, such as `qits-landing-app`; `monorepo`: one
repository releasing several kinds, such as `qits-platform-access-monorepo`,
which releases the `qits` CLI, its commands library and the MCP service image).
The language prefix attaches to the role with no hyphen (`goservice`, `golib`,
`javalib`, `jslib`; owner ruling 2026-12-04). A library always carries it; any
other role carries it only when it differs from the platform default (Java for
`service`, `daemon` and `cli`; TypeScript for `frontend` and `app`), so
`qits-ci-service` is Java and `qits-githost-goservice` is Go. The role is
descriptive only: what a repository builds and publishes is declared in its own
`.config/qits/`, never derived from its name (owner ruling 2026-11-03; removing
remaining name derivation is qits-1834). `.gitmodules` maps each repository to
its component.

**`platform` is not a modifier, and the tier it named is gone.** The old
ENVIRONMENT vs PLATFORM service split is deleted; every service is an ordinary
service in the one environment, and the seventeen repositories that carried
`-platform-<role>` were renamed to drop it (`qits-idp-platform-service` became
`qits-idp-service`).

**One name keeps it and is not an exception**: `qits-platform-access-monorepo`
(called `qits-platform-access-cli` until qits-631), whose `platform` is the
COMPONENT (`components/qits-platform-access/`) rather than a modifier before
the role. Match the `-platform-<role>` SUFFIX, never the bare `-platform-`
substring.

The repository name is not the application name. A service keeps its deployed
identity (`qits-ci` is built from `qits-ci-service`), as do Maven artifactIds,
npm packages, image coordinates, wire names and databases.

## Submodules

This section applies to a clone you made yourself (a workstation or workspace
container) where every submodule sits on `main` and syncing is automated. A
project agent container is the opposite: its `/workspace` is detached at a
released version, nothing is on a branch, and none of the commands below belong
there — see "The checkout in a project agent container".

The gitlinks committed here make `git submodule update --init` work on a fresh
clone and name the released estate. `qits-maintenance` moves gitlinks: when a
sibling releases, the bump resolves `refs/tags/<version>` into a `160000` entry
on a `maintenance/*` branch, which is folded into a release request, gated by
CI (every `.gitmodules` entry has a pin that resolves in the sibling), and
approved by a person. Never chase a gitlink by hand or move one to follow a
release you just made: a hand-written pin asserts an ungated, unapproved estate
and the next bump overwrites it. Each entry in `.gitmodules` carries:

    url = ../<name>.git   # relative, never an absolute URL
    ignore = all          # keep expected drift out of `git status` / `git diff`
    branch = main         # what `--remote` follows
    update = merge        # merge the branch instead of detaching at a commit

The relative URL resolves siblings on both GitHub and the platform git host.

### Fresh clone

Only in a clone you made yourself — never in a project agent container (where
`git switch` dirties `/workspace` and freezes the checkout follower):

    git submodule update --init
    git submodule foreach -q 'git switch -q main'

`update --init` checks out a detached HEAD at the recorded commit; `switch`
gives each submodule a local `main` tracking `origin/main`. Direct sync:

    git submodule update --remote

Avoid `git pull --recurse-submodules` and `submodule.recurse = true`: they drag
submodules back off `main` to the recorded commit.

`ignore = all` hides submodule drift from `git status`, `git diff`, `git show`
and `git diff --stat`, but **not** from `git add -A`, which silently stages
moved gitlinks. Always commit explicit paths here. Confirm a gitlink with
`git ls-tree HEAD <path>` (expect `160000 commit`) or `git submodule status`.

### Adding a submodule

Only in a clone you made yourself — never in a project agent container:

    git submodule add --name <name> ../<name>.git components/<component>/<name>
    git config -f .gitmodules submodule.<name>.ignore all
    git config -f .gitmodules submodule.<name>.update merge
    git submodule set-branch --branch main components/<component>/<name>
    git add .gitmodules components/<component>/<name> && git commit

`--name` is mandatory: modern git defaults the submodule name to the full path
(`components/<component>/<name>`), whereas every entry here (and the platform
catalog) uses the bare repository name. Without `--name`, `git config` writes
an orphan `[submodule "<name>"]` section and the module lands in
`.git/modules/<path>` instead of `.git/modules/<name>`.

To back out an addition: restore any unstaged `.gitmodules` edits first (or
`git rm` refuses), then run `git submodule deinit -f <path>`, `git rm -f <path>`,
and `rm -rf .git/modules/<name>` (or `.git/modules/<path>` if `--name` was
omitted). Do not gitignore or `git rm --cached` the gitlink — that breaks
`update --init`. `git submodule add` fails on an empty remote and leaves a
stale `.git/modules/<name>`; seed the remote with an initial commit first and
remove `.git/modules/<name>` before retrying.

## The checkout in a project agent container

A project gets one container with the wrapper cloned directly at `/workspace`
on a persistent volume (`qits_project_<projectId>`). Confirm which container
you are in before acting:

    git -C /workspace status -sb   # `## HEAD (no branch)` → project agent container
    pgrep -a -x qits               # `qits checkout-daemon --path /workspace` → same

Match the process name exactly (`pgrep -af 'qits checkout-daemon'` matches your
own shell). A workspace container answers with a branch name and no follower;
the `## Submodules` section applies there.

In a project agent container, HEAD is detached at the wrapper's newest released
tag (`YYYY.MMDD.HHMMSS`), and every submodule is detached at that release's
gitlink. `qits checkout-daemon --path /workspace` (supervised by the projects
daemon) subscribes to `SCMRelease` on `qits-events`, fetches new wrapper tags,
detaches HEAD to them, and re-materialises submodules.

Three lags stack quietly: the wrapper lags `main` by merged-but-unreleased
commits; submodules lag further by anything released after the last wrapper
release (or not yet released); and the wrapper's `origin/main` is stale because
the follower fetches `refs/tags/<version>` rather than `main`. Fetch before
trusting `origin/main`. Note also that this `AGENTS.md` in a project agent
container is the released snapshot — fetch `main` to read unreleased updates.

**The never-write rule:** never edit, move, or delete anything under
`/workspace`; put scratch work in `/tmp`. The follower refuses to advance when
its cleanliness guard reports anything, logging the refusal only to the
projects daemon (invisible inside the container). The current recursive guard
(`qits-290`+, checked at the root and every initialised submodule at any depth)
is:

    git -C <repo> status --porcelain --untracked-files=no --ignore-submodules=all
    git -C <repo> diff --cached --name-only --ignore-submodules=none
    git -C <submodule> for-each-ref --contains HEAD --count=1 refs/heads refs/remotes refs/tags   # empty refuses, unless HEAD is the gitlink

If tracked dirt (modified or staged files) is present, report it and let a
person decide — never `git reset`, `git checkout --`, or `git stash` it away.

For historical checkout-follower CLI cutovers (`2026.919.80759`,
`2026.1102.235059`, `qits-290`, older), `2026-09-19` lag measurements, and
troubleshooting stranded retired-submodule directories (`qits-artifacts-cli`),
see [docs/project-agent-checkout.md](docs/project-agent-checkout.md).

## Seeing what is landing

`GIT_CONFIG_GLOBAL=/etc/qits-gitconfig` and the `QITS_GIT_AUTH_*` credential
variables are injected at container creation, so `git fetch` and `git worktree`
work out of the box:

    git -C /workspace fetch origin main
    git -C /workspace worktree add /tmp/upcoming origin/main

    # wrapper at a ticket branch — fetch into a named ref rather than FETCH_HEAD
    git -C /workspace fetch origin ticket/<qualified id>:refs/upcoming/<qualified id>
    git -C /workspace worktree add /tmp/upcoming-wrapper refs/upcoming/<qualified id>

    # a submodule is a clone of its own: fetch and open the worktree in it
    git -C /workspace/components/<component>/<repo> fetch origin main
    git -C /workspace/components/<component>/<repo> worktree add /tmp/upcoming-<repo> origin/main

    # a submodule at a ticket branch
    git -C /workspace/components/<component>/<repo> fetch origin ticket/<qualified id>:refs/upcoming/<qualified id>
    git -C /workspace/components/<component>/<repo> worktree add /tmp/upcoming-<repo> refs/upcoming/<qualified id>

    # remove each worktree through the repository that created it
    git -C /workspace worktree remove /tmp/upcoming
    git -C /workspace/components/<component>/<repo> worktree remove /tmp/upcoming-<repo>

Rules for reading upcoming changes:

- **Use a named ref, not `FETCH_HEAD`**: `FETCH_HEAD` is a single slot
  overwritten by the next fetch (such as `git fetch --tags`). Use it only
  immediately after the fetch that wrote it.
- **Open submodule worktrees inside the submodule**: a wrapper worktree leaves
  `components/` as empty directories. Never run `git submodule update --init`
  inside a wrapper worktree; create the worktree in the submodule's own clone
  so it reuses `/workspace/.git/modules/<name>` and fetches only the delta.
- **Always put worktrees in `/tmp`**, never under `/workspace`, and remove them
  through the repository that created them so `.git/worktrees/` metadata does
  not accumulate on the persistent `qits_project_*` volume. Asking the wrapper
  to remove a submodule worktree fails (`exit 128`). Never replace
  `worktree remove` with `rm -rf`; if you already have, run
  `git -C <the right repo> worktree prune`.

For credential-helper internals (`/usr/local/bin/qits-git-credential`) and the
legacy container `QITS_GIT_AUTH_HOST` fallback (`QITS_PROJECTS_DAEMON_GIT_BASE`),
see [docs/project-agent-checkout.md](docs/project-agent-checkout.md).

## Reaching the platform with the `qits` CLI

`qits` is on `PATH` in every agent container and needs no sign-in. The container's
`QITS_TOKEN` makes it the token home: the CLI reads that bearer once per process,
holds it in memory for the process's whole life and never writes it to disk.
There is no `qits login` to run in here, and the browser flows are refused
outright. It dials each service at its own host itself —
`https://<app>.qits.<QITS_DOMAIN>`, where the service checks the token — so
none of the addressing needs composing by hand. (In-platform mode, which dials
the wire aliases, is chosen only by `QITS_PLATFORM=true`: the central MCP service
sets it, with the caller's own credential.)

The commands an agent reaches for:

    qits projects list
    qits repositories list --project qits
    qits work list | details | create | update | transition | status | comment
    qits release-request list | create | join | withdraw
    qits release-request steps | step | rerun-step | cancel-step
    qits events                     # open stream, never returns — bound it
    qits observe --filter ...       # the --filter is required

The credential is `qits:agent`. Every read door answers. Some writes are open to
it on purpose: for example qits-maintenance's bump, adoption and artifact doors,
pushes to its own refs on the git host, and campaigns in qits-projects. Each door
says so with `qits:agent` in its `@RolesAllowed`. Any other write answers `403`.
That is the credential doing its job, not a misconfiguration to escalate or work
around: a change that matters goes through a release request, or through a
person.

`qits events` is how you watch the platform, and it is the same stream the
checkout follower rides, so what you see there is what will move `/workspace` a
few minutes later — see "The checkout in a project agent container". It is an
open stream with no replay: it prints what arrives from the moment you start it
and never returns, so run it non-interactively and you hang until something
kills you. Bound it whenever the question is merely whether something arrived —
`timeout 30 qits events`, or put it in the background and read its output.

Believe the door, not the help. The help is hand-written prose that the surface
moved out from under, roles and subcommands alike, so the 403 you get or do not
get, and the command you actually run, are the truth. `qits observe`, for one,
works here, though not bare: it exits 2 with `Missing
required option: '--filter=<conditions>'` until you give it one.

`/etc/qits-cli-version` holds a single line, `qits=<version>`, and is the cheap
way to answer which CLI this image actually carries. Every command advertises
`-V, --version  Print version information and exit`, but the CLI ships no version
provider, so `-V` prints nothing and exits 0 — do not spend a command on it.

`qits help skill` prints the whole surface as a SKILL.md, and is worth reading
once. Do not install it: in a project agent container `HOME=/claude-home` and
`CLAUDE_CONFIG_DIR=/claude-home/.claude`, which is a mounted volume
(`QITS_PROJECTS_DAEMON_CLAUDE_MOUNT`) that every container on the estate shares,
so writing under `~/.claude/skills/` installs it into every other project's
agent as well as your own.

One caveat on git. Do not configure git through the CLI: `qits git-credential`
does answer from `QITS_TOKEN` in the token home, but `/etc/qits-gitconfig` names
the separate shell helper `/usr/local/bin/qits-git-credential`, and that is what
git actually runs.
