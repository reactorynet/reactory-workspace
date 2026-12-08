# reactory-workspace

Configuration-driven tooling for running a multi-repository platform as a
**multi-org** codebase: the platform lives in its upstream GitHub organisation
(`github.com/reactorynet`) and is mirrored into one or more enterprise
organisations. Changes can be committed to and pulled from any org, and
brought across in both directions by merge.

This repository is **enterprise-neutral**: nothing in it names a mirror
organisation. Each enterprise keeps its configuration in a repository of its
own, cloned into the gitignored `enterprises/<name>/` folder, the way the
Reactory server keeps modules under `src/modules/`.

| Document | Content |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How the configuration drives the tool, repo composition, remotes, sync flow, bootstrap, adding another enterprise (Mermaid diagrams) |
| [docs/SECURITY.md](docs/SECURITY.md) | Trust boundaries, risk register, hardening the public upstream (audit findings, control chain), what the tool enforces vs. process controls |
| [docs/BUILD_AND_DEPLOYMENT.md](docs/BUILD_AND_DEPLOYMENT.md) | How the server and client app images are built from a checkout, published and deployed: build profile, server and client pipelines, plugins on the CDN, release flow, what changes upstream (Mermaid diagrams) |
| `enterprises/<name>/docs/` | Each enterprise's own decision records live in its configuration repo, not here |
| [AGENTS.md](AGENTS.md) | The short version for agents and new contributors: prerequisites, the rules (no pushes to default branches, merge methods, reviews, managed files), common tasks |

## Layout

| Path | Purpose |
|---|---|
| `repos.json` | **Platform inventory**: every git repository in a checkout (path, kind root / submodule / nested, parent, groups) and the upstream org. Enterprise-neutral. |
| `enterprises/<name>/` | **Enterprise configuration repos**, gitignored, one git repo each: `profile.json` (mirror org(s), protection, org-owned paths, mirrored groups and single repos, enterprise-native repos, provisioning), `lock.json`, provisioning templates, rendered fragments, docs. `enterprise add <git-url>` clones one; `enterprise init <name>` creates one from `templates/enterprise/`. |
| `policies/<name>.json` | **GitHub security policy** for an org: org settings, repo settings, branch protection, Actions permissions, baseline files. `public-upstream.json` is applied to reactorynet by `audit` / `harden` / `seed`. |
| `templates/enterprise/` | Skeleton of an enterprise configuration repo: commented `profile.json`, example `build-profile.json` (what goes into the enterprise's images), example provisioning template, README. |
| `templates/upstream/` | Baseline files `seed` adds to upstream repos: `SECURITY.md`, `CODEOWNERS`, `dependabot.yml`, CodeQL, dependency review, Scorecard (SHA-pinned). The three workflows honour two repository variables, for a mirror or fork that runs CI on its own runners: `CI_RUNNER` picks the runner of CodeQL and dependency review (default `ubuntu-latest`; Scorecard must stay on a GitHub-hosted runner), and `UPSTREAM_SECURITY_WORKFLOWS=off` skips all three. |
| `templates/github/sync-upstream.yaml` | Optional scheduled Action for the enterprise side that opens upstream-sync PRs. |
| `locks/upstream.lock.json` | SHA pin per repo when no enterprise is selected (with one, the lock is `enterprises/<name>/lock.json`). |
| `bin/reactory-repos` | The CLI. Python 3.9+, standard library only. |

The workspace root is `$REACTORY_HOME` (fallback: the parent of this folder),
the layout the Reactory installer produces:

```
$REACTORY_HOME/
  reactory-workspace/                 <- this repo
  reactory-express-server/            <- root; config/reactory is a submodule, src/modules/* are nested clones
  reactory-pwa-client/                <- root; src/components/plugins/reactory-core is a submodule
  reactory-core/  reactory-data/  reactory-workflow-es/ ...
```

## Selecting an enterprise

```bash
bin/reactory-repos enterprise add git@github.com:<org>/reactory-workspace-<name>.git   # clone into enterprises/<name>/
bin/reactory-repos enterprise list
bin/reactory-repos list                         # the only enterprise present is selected automatically
bin/reactory-repos --profile <name> list
REACTORY_PROFILE=<name> bin/reactory-repos status
bin/reactory-repos --profile none list          # upstream only
```

The examples below use `acme` for the enterprise org key; substitute yours.

## Remotes

Every repo gets one remote per org named by the org key (`reactorynet`,
`acme`, …) plus `origin`, which duplicates the **primary** org
(`primary_org` in the profile, `REACTORY_PRIMARY_ORG` to override). `origin`
keeps plain git, the platform's `bin/*.sh` scripts and relative submodule URLs
working; the named remotes are what every cross-org command uses.

## Everyday commands

```bash
bin/reactory-repos check                      # remotes, relative .gitmodules, gh auth, org membership, lock
bin/reactory-repos remotes                    # (re)create remotes in every present repo
bin/reactory-repos fetch                      # all orgs, all repos, in parallel
bin/reactory-repos status --fetch             # branch, dirty?, upstream<>mirror divergence, local vs origin
bin/reactory-repos pull -n                    # what a fast-forward of every checked-out branch would do
bin/reactory-repos pull                       # ... and do it, stashing uncommitted changes around the update
bin/reactory-repos exec -- git log --oneline -3
```

Limit any command with `--group platform|tenants|optional|native` or
`--repo <name>` (repeatable).

### Bringing local checkouts up to date

`pull` fetches the remote each checked-out branch follows (including
`origin`, which `status --fetch` leaves alone) and fast-forwards the branch.
It never merges or rebases:

- **Uncommitted changes** to tracked files are stashed, the branch is
  fast-forwarded, and the stash is popped again, with staged changes kept
  staged. If a file changed both locally and upstream, the dry run says so.
  If restoring the stash conflicts, the conflict is left in the working tree
  and the stash is kept (`reactory-repos pull <time>` in `git stash list`).
  `--no-stash` skips dirty repos instead.
- **Untracked files** are left where they are. Git refuses a fast-forward
  that would overwrite one; the dry run lists them and nothing is changed.
  Stashing untracked files in a parent repo would also sweep up the nested
  module checkouts.
- **Diverged branches** (local commits not upstream) are reported and
  skipped.
- **Detached submodules** are skipped: the parent decides their commit.
- **A submodule on a branch, sitting at the commit its parent pins,** is not
  moved past the pin, because the parent would then show a modified
  submodule. Bump the pin in the parent with a PR, or pass `--move-pinned`.
- **`--from <org>`** fast-forwards default branches to that org's default
  branch instead of each branch's upstream. Feature branches are skipped.

### The build profile

`enterprises/<name>/build-profile.json` says what goes into the enterprise's
server and client images: module, client config, plugin and data commits, and
each client app's public build values. The format and how CI reads it are in
[docs/BUILD_AND_DEPLOYMENT.md §2](docs/BUILD_AND_DEPLOYMENT.md#2-the-build-profile).

```bash
bin/reactory-repos build-profile check            # valid, every pinned commit exists in the build org, mirrors hold upstream's head
bin/reactory-repos build-profile pin -n           # which pins are behind their default branch
bin/reactory-repos build-profile pin              # ... move them, then check, commit and open a PR
bin/reactory-repos build-profile pin --only reactory-reactor   # one pin
```

`check --offline` validates the file without calling GitHub. Both read the
repositories in the org the profile names, the way CI resolves them: the
public catalogue, the profile's own catalogue entries on top, and upstream
URLs moved to that org.

For every pin that was moved from upstream, `check` also asks the mirror
whether it contains upstream's default-branch head commit, and warns
`mirror lacks upstream <branch> head <sha>` when it does not. A pin can be the
head of the mirror's `main` while that branch holds none of the module's code
(a repository created empty and never imported); `sync --to <org> --pr`, or
`bootstrap` for a repository never imported, brings the mirror level, then
`pin`. Repositories native to the enterprise are not compared.

### Fresh machine

```bash
export REACTORY_HOME=~/Projects/reactory
git clone git@github.com:reactorynet/reactory-workspace.git $REACTORY_HOME/reactory-workspace
cd $REACTORY_HOME/reactory-workspace
bin/reactory-repos clone --group platform             # from the primary org, then wire all remotes
bin/reactory-repos clone --group platform --locked    # same, pinned to enterprises/<name>/lock.json
REACTORY_PRIMARY_ORG=acme bin/reactory-repos clone --group platform --group native   # from the mirror
```

The Reactory installer still works; `REACTORY_GITHUB_ORG=<mirror org>
bin/install.sh` clones from the mirror. Run `remotes` afterwards.

### Working on a change

```bash
bin/reactory-repos push --to acme --repo reactory-express-server -u        # feature branch -> mirror
bin/reactory-repos push --to acme --repo reactory-express-server -u --pr   # ... and open the PR, auto-merge (squash) armed
bin/reactory-repos push --to reactorynet --repo reactory-express-server --pr
```

`push` refuses a protected default branch in **either** org (reactorynet
`master` is protected by policy too); use a branch and a PR. With `--pr` the
tool opens the PR and arms GitHub **auto-merge**: the PR lands as a squash
commit (title and body from the PR) as soon as the required review and
checks pass, and the branch is deleted on merge. `--no-auto-merge` leaves
the merge to a human.

### Bringing the orgs level

```bash
bin/reactory-repos sync --to acme -n                   # dry run
bin/reactory-repos sync --to acme --pr                 # upstream -> sync/ branch -> PR on the mirror
bin/reactory-repos sync --to reactorynet --pr          # mirror -> sync/ branch -> PR on upstream, enterprise paths dropped
bin/reactory-repos sync --to all -n
```

`sync` merges in a temporary worktree, applies the org-specific-path rule
(target-owned paths: target's version wins, absent means removed;
source-owned paths never cross), commits, pushes. Merge commits are signed
with your key (both orgs require signatures; `check` verifies the setup).
Conflicts abort unless `--keep-worktree`. Sync PRs are armed with auto-merge
using a **merge commit**, never squash or rebase: the two histories must keep
a common ancestor. Squash is allowed on the repos for ordinary feature PRs, so
the sync PR body says which method to use if someone merges it by hand.

An org whose Dockerfile policy only admits its own registry lists
`base_images` in its profile (public image → its copy). `sync` and the
grafted import rewrite matching `FROM` images and `ARG` defaults in every
Dockerfile to the target's copy, and back to the public image toward
upstream, so the upstream Dockerfile stays the single source. A Dockerfile
conflict that exists only because the two orgs name the images differently
is merged again from the translated versions; images with no entry are
listed in the sync PR. The org's CI then has to be able to pull the copies.

### First import into a newly created org repo

```bash
bin/reactory-repos provision --to acme --out auto          # repo definitions -> enterprises/<name>/rbac/
bin/reactory-repos bootstrap --to acme --group platform --pr
```

With `auto_init: false` the org repo is empty and `bootstrap` pushes the
history straight in as the default branch. If the repo system initialised the
default branch anyway (a root commit, possibly with distributed workflow
files on top), GitHub refuses a PR from the bare upstream history because the
two have no common ancestor. `bootstrap` then grafts the import branch: the
org's default branch plus a merge of the upstream history
(`--allow-unrelated-histories`), the org's `org_specific_paths` kept as they
are, every other file both sides created taken from upstream. The import PR
must land as a **merge commit**; that merge is the common ancestor every
later `sync` relies on.

### Hardening an org's GitHub settings

```bash
bin/reactory-repos audit --to reactorynet                 # read-only drift report against policies/public-upstream.json
bin/reactory-repos audit --to reactorynet -v --json out.json
bin/reactory-repos harden --to reactorynet -n             # what would change (repo level)
bin/reactory-repos harden --to reactorynet                # apply: scanning, Dependabot, Actions policy, branch protection
bin/reactory-repos harden --to reactorynet --org-level    # + org settings (needs: gh auth refresh -s admin:org)
bin/reactory-repos seed --to reactorynet -n               # which baseline files each repo lacks
bin/reactory-repos seed --to reactorynet --pr             # push security/baseline-<stamp> branches and open PRs
```

Read [docs/SECURITY.md §3](docs/SECURITY.md#3-hardening-the-public-upstream)
first: the policy removes administrator self-merge and direct pushes.

### Merge hygiene and branch cleanup

Both orgs' repo definitions (the policy for reactorynet, the enterprise's
provisioning template for its mirrors) set `allow_auto_merge`, `delete_branch_on_merge`, squash
merges with the PR title/body as the commit, merge commits kept for sync, and
rebase off. From then on every merge removes its own branch. `cleanup` deals
with what landed before that was on:

```bash
bin/reactory-repos cleanup --to reactorynet -n            # which remote branches would go, and why
bin/reactory-repos cleanup --to all                       # delete: heads of merged PRs + merged sync/ security/ import/ branches
bin/reactory-repos cleanup --to all --all-merged --local  # any branch already in the default branch; matching local branches too
```

Never deleted: the default branch, any branch with an open PR, and a branch
that received commits after its PR was merged. Dry-run on 2026-11-09 listed
over a hundred merged-PR branches still present across the reactorynet repos.

### Pinning

```bash
bin/reactory-repos lock                 # write enterprises/<name>/lock.json from current HEADs
bin/reactory-repos checkout-lock        # detach every repo at its locked SHA
```

### Folders that are not repositories yet

`bin/reactory-repos init --repo <name>` turns a plain folder listed in the
profile into a repo with an initial commit; `bootstrap --to acme` pushes it
once the org repo exists. Scan for secrets first (see SECURITY.md R4).

## Adding another enterprise

`bin/reactory-repos enterprise init <name>` creates `enterprises/<name>/`
from `templates/enterprise/` as a new git repo. Fill in the org, org-specific
paths, included groups, native repos and provisioning template, push it to
the enterprise's organisation, then `bin/reactory-repos --profile <name>
list`. Steps and template variables are
in [docs/ARCHITECTURE.md §6](docs/ARCHITECTURE.md#6-adding-another-enterprise).
