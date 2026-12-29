# Project agent container checkout: history and troubleshooting

Deep reference and historical notes moved out of `AGENTS.md` to keep the rule
file below Antigravity's 24,000-byte per-file limit. For the active rules and
commands, see [AGENTS.md](../AGENTS.md).

## Measured release and ref lags (2026-09-19)

Detached is not the same as behind: right after a release the tag *is* `main`'s
head (measured, `git rev-parse HEAD` equalling `git rev-parse origin/main` at
`2026.919.120127`), and the lag grows from zero as `main` moves on until the
next release collapses it again.

A submodule's remote-tracking refs are much fresher than the wrapper's own
`origin/main`: materialising the submodules fetches with
`--recurse-submodules-default on-demand`, so each submodule's `origin/*` is
refreshed roughly every time the follower moves, even on days the wrapper's own
`origin/main` never budges. Measured in this project's own container on
2026-09-19: the checkout sat at `2026.919.40352`, released that morning, while
`origin/main` still pointed at a commit from nine days earlier. The ref is
older than the checkout, which is the opposite of what a remote-tracking branch
normally means. Fetch before you believe it.

## Historical checkout-follower CLI cutovers

The checkout follower's precondition for moving `/workspace` is that its git
cleanliness check comes back empty. Which check it runs depends on the version
of the platform-access CLI — the same artifact as `qits` on `PATH`, so
`/etc/qits-cli-version` answers the question — with `2026.919.80759`,
`2026.1102.235059`, and `qits-290` as the cutovers:

```sh
# the release carrying qits-290 and newer: the root's rule at every depth,
# asked in the root and then in each initialised submodule, nested ones too
git -C <repo> status --porcelain --untracked-files=no --ignore-submodules=all
git -C <repo> diff --cached --name-only --ignore-submodules=none
git -C <submodule> for-each-ref --contains HEAD --count=1 refs/heads refs/remotes refs/tags   # empty refuses, unless HEAD is the gitlink

# 2026.1102.235059 up to qits-290: the root's tracked state, then each
# initialised submodule on its own, one level deep
git status --porcelain --untracked-files=no --ignore-submodules=all
git diff --cached --name-only --ignore-submodules=none
git -C <submodule> status --porcelain --untracked-files=no --ignore-submodules=none
git -C <submodule> for-each-ref --contains HEAD --count=1 refs/heads refs/remotes refs/tags   # empty refuses, unless HEAD is the gitlink

# 2026.919.80759 up to 2026.1102.235059
git status --porcelain --untracked-files=no --ignore-submodules=none

# older
git status --porcelain --ignore-submodules=none
```

From `2026.1102.235059` on (`qits-538`) the follower names every path it refuses
on, a submodule that holds only untracked files or sits clean at another commit
is moved rather than refused, and "already at" also requires every submodule to
be at its gitlink. That guard still stopped one level down: the follower moved
submodules without `--recursive`, so a service's nested `webui` stayed at the
commit the container was provisioned with, and `--ignore-submodules=none` inside
the service then reported it as ` M service/src/main/webui` — frozen from the
second wrapper release after any webui bump. From the release carrying
`qits-290` the move is recursive, and untracked content or a nested submodule
clean at another commit is not refused at any depth; the refusal names the
nested path from the root.

`/etc/qits-cli-version` reports the CLI baked into the image, which is not
necessarily the binary the running follower executes; where that distinction
matters, read `/proc/<pid>/exe` for the `qits checkout-daemon` process.

`--ignore-submodules=none` deliberately overrides this repository's `.gitmodules`
`ignore = all`, so a dirty submodule, or one sitting off its recorded gitlink,
counts as a local change like any other — as do an edited tracked file and a
staged one. Untracked files are excluded from the newer guard on purpose: the
move itself is a `git checkout --detach`, which never deletes one, so there is
nothing there to protect. The follower also re-materialises submodules, though,
and a directory already occupying a submodule path can block that — so a stray
untracked directory is not *dangerous* to your work, it is merely in the way,
which is why it is worth removing when it sits on a submodule path and harmless
otherwise. On an older follower it is worse than in the way: a `??` entry
counts, and a single stranded directory was enough to freeze a checkout for
good.

## Troubleshooting stranded retired-submodule directories

When the tree is dirty the follower declines to move the checkout and says so
only in the projects daemon's log, which you cannot see from inside the
container. The symptom available to you is therefore no symptom at all: a
checkout that stops following releases, for exactly as long as the dirt
remains.

If you have landed on a stuck checkout, confirm it by running the guard command
for your CLI version and reading what it names. If it names nothing, nothing is
wrong: on `2026.919.80759` or newer the guard can never name an untracked path,
so a stranded `??` directory sitting in the tree is freezing precisely nothing
and you are not stuck. Leave it alone, and do not perform a write to fix a
problem you do not have; `git describe` will confirm the follower is current.

Removing such a directory is the right move only on an older follower, where the
`??` entry does count, or when it occupies a submodule path the follower needs
to materialise. `grep <path> .gitmodules` settles which it is, and it is the
whole test: absent means the estate no longer declares that path, so nothing
will ever be materialised there and it blocks nothing; present means it is a
live submodule path and an occupying directory can stop the follower dead.

The one stranded directory on this estate,
`components/qits-artifacts/qits-artifacts-cli/`, is the absent case — a retired
submodule's leftovers, declared neither at the release nor on `main`. Weigh the
deletion rather than reaching for it: such a directory is not empty scaffolding
but a real checkout with its own object store and history under
`/workspace/.git/modules/<name>`, so removing it throws that away and is worth
doing only when it is genuinely in the way or you are on a follower that counts
it. In those cases it is the one deletion under `/workspace` that is correct —
remove it and the follower moves again on the next release — and not a breach
of the never-write rule, which exists to protect tracked work.

Tracked dirt is the opposite case: a modified or staged file is somebody's
unfinished work, so report it and let a person decide — never `git reset`,
`git checkout --` or `git stash` it away. The underlying cause, untracked paths
counting at all, is fixed from `2026.919.80759` on, so this is a condition that
ages out of the estate rather than one to live with.

## Git credential helper internals and legacy container fallback

`/etc/qits-gitconfig` names the shell credential helper
`/usr/local/bin/qits-git-credential`, which answers git with the container's
own `QITS_TOKEN` and answers for exactly one host — the one in
`QITS_GIT_AUTH_HOST`. That is why the value has to be a bare `host:port`, with
no scheme and no path: the helper compares it to what git asks about, and a
`https://` prefix or a trailing path makes every request go unanswered.

Fallback, for a container created before `QITS_GIT_AUTH_HOST` was injected: if
a fetch dies with
`fatal: could not read Username for 'http://githost.dev.internal:8080'` it is
simply absent on a container that old, and you can derive it from the
`QITS_PROJECTS_DAEMON_*` name the container still carries:

```sh
export GIT_CONFIG_GLOBAL=/etc/qits-gitconfig
export QITS_GIT_AUTH_HOST="$(echo "$QITS_PROJECTS_DAEMON_GIT_BASE" | sed -E 's#^[a-z]+://##; s#/.*$##')"
```

The `sed` strips `QITS_PROJECTS_DAEMON_GIT_BASE` down to the bare `host:port`
the helper insists on.

### Why worktrees and fetches work this way

- **Fetching repairs `origin/main`**: nothing else in a project agent container
  writes the wrapper's `origin/main`, so the first fetch after a long gap
  reports a jump of days rather than commits. Fetch in a submodule too — its
  refs are usually fresher, but you cannot tell by looking and the fetch costs
  a delta.
- **Worktrees over fresh clones**: every submodule is already a real clone
  under `/workspace/.git/modules/<name>`, so a worktree reuses that object
  store and fetches only the delta, whereas a fresh clone pulls the full
  history again.
- **Why `/tmp` and why `worktree remove`**: a worktree directory inside
  `/workspace` is untracked, which a follower older than `2026.919.80759`
  treats as a local change and stops on; a current follower ignores untracked
  files, but a directory occupying a live submodule path still blocks
  materialisation. The bookkeeping `git worktree add` leaves under
  `.git/worktrees/` is invisible to `git status`, so only the working directory
  has to live outside `/workspace`. Removing the worktree through the
  repository that created it keeps `.git/worktrees/` from accumulating on the
  persistent `qits_project_*` volume across container recreations.
