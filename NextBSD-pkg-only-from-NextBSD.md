# pkg comes only from the NextBSD repo — design

**Status: agreed; tickets filed** under
[E9 Base system, packaging & Darwin userland](https://github.com/nextbsd/nextbsd/issues/442):
[nextbsd-contrib#7 19 545 20 21](https://github.com/nextbsd/nextbsd-contrib/issues/7 19 545 20 21) (import, patch and build pkg) →
[nextbsd-pkg#](https://github.com/nextbsd/nextbsd-pkg/issues/) (package it) →
[nextbsd#](https://github.com/nextbsd/nextbsd/issues/) (image), plus the optional
[nextbsd-pkg#](https://github.com/nextbsd/nextbsd-pkg/issues/) (repo signing) and
[nextbsd-pkg#](https://github.com/nextbsd/nextbsd-pkg/issues/) (stable repo URL).

Checked against pkg `2.8.4` (`freebsd/pkg`, `e1d90eb`), nextbsd-pkg `main`, and nextbsd `build.sh` `main`.

## Goal

**One rule: no repo other than NextBSD can install or upgrade pkg.** Everything else in pkg behaves
as upstream.

- NextBSD ships its own build of **pkg(8)**, published only in the NextBSD repo.
- NextBSD **never ships `FreeBSD.conf`** or any other repo config besides `NextBSD.conf`.
- Users may add a FreeBSD repo (or any other) themselves. They install and upgrade **other** packages
  from it as usual, but pkg itself is never upgraded or replaced from it.

## Today

- The image gets pkg **from the FreeBSD repo.** `pkg` is the only entry in nextbsd `pkglist.txt`, which
  `build.sh` installs from `pkg.FreeBSD.org` after `NextBSD-everything`. A fresh install shows
  `pkg-2.8.4`.
- The image ships **two repos enabled**: `NextBSD` (the nextbsd-pkg flat repo, unsigned) and
  `FreeBSD` (`pkg.FreeBSD.org/.../latest`).
- nextbsd-pkg uses the build VM's own (FreeBSD) pkg to create packages and the repo.

## Why a setting isn't enough

Before most operations, pkg checks for a newer version of itself and installs that first
(`New version of pkg detected`):

- `new_pkg_version()` (`libpkg/pkg_jobs.c:732`) looks up the installed `pkg` (or `pkg-devel`), then
  takes upgrade candidates **from every enabled repo**. Its own comment notes the candidate "comes
  from another repo".
- When one is newer, `jobs_solve_install_upgrade()` (`pkg_jobs.c:1657`) sets `conservative = false`
  and `pinning = false` and installs it first.

So with a FreeBSD repo enabled, a newer FreeBSD `pkg` replaces NextBSD's on the next `pkg install` or
`pkg upgrade`, whatever the repo priorities and `CONSERVATIVE_UPGRADE` say. Renaming NextBSD's package
doesn't help: the check looks for a package literally named `pkg`, so it would install FreeBSD's next
to ours and the files would conflict.

## Design

### 1. A small patch in NextBSD's pkg (the guarantee)

One change, in `pkg_jobs_universe_get_remote()` (`libpkg/pkg_jobs_universe.c:112`), where remote
candidates are collected per repo: **for `pkg` and `pkg-devel`, drop any candidate whose `reponame` is
not `NextBSD`.**

- All of the following collect candidates there, so one filter covers them all: the self-upgrade check
  (`new_pkg_version()`), `pkg upgrade`, `pkg install`, `pkg install -r <other> pkg`, and dependency
  resolution. Another repo's pkg never shows up as a candidate.
- Nothing else in pkg changes. Local files (`pkg add`) are not a repo and are out of scope.

### 2. Settings as backup

- `NextBSD.conf` gets a higher `priority` than `FreeBSD.conf`.
- `CONSERVATIVE_UPGRADE` stays on (pkg's default): each package upgrades from the repo it came from.

Neither is a guarantee: as shown above, the self-upgrade path turns conservative mode off. They make
the normal case predictable.

### 3. Where it lives: source in nextbsd-contrib, packaging here (decided)

nextbsd-pkg stays a pure pipeline. It turns the component repos' artifacts into packages and the
repo, and compiles nothing itself. pkg's source lives with the other code NextBSD takes from other
projects and ships in base.

- **Source in nextbsd-contrib:** `freebsd/pkg` is imported once at `2.8.4`, e.g. under `src/pkg/`, with
  the NextBSD patch on top. This **frozen copy** is updated **only** by a deliberate sync to a newer
  upstream release (a vendor import, never an automatic follow). That is the first trial of the sync
  script and skill pattern from
  [E22](https://github.com/nextbsd/nextbsd-userland/wiki/E22-Source-Split-Direction).
- **nextbsd-contrib builds it** for amd64 and arm64 with its other programs (`build-contrib.sh`) and
  publishes it in its `continuous` artifacts.
- **nextbsd-pkg packages it** as `pkg`, publishes it in the NextBSD repo, and pulls it into
  `NextBSD-everything`.
- **nextbsd-pkg can then run this pkg** for `pkg create` and `pkg repo`, so producing the NextBSD repo
  no longer depends on FreeBSD's pkg either.
- **The nextbsd-pkg README points to the source** ("pkg's source is in nextbsd-contrib, `src/pkg`"), so
  anyone looking for pkg's code here finds it.
- **Policy** (this page, the repo conf files and their priorities) lives in nextbsd-pkg.

**If nextbsd-pkg is ever renamed** (e.g. to `nextbsd-pkg-repo`): every installed system's
`NextBSD.conf` contains `https://github.com/nextbsd/nextbsd-pkg/releases/download/continuous-<arch>`.
`build.sh` writes that file, and no package owns it, so `pkg upgrade` never changes it. GitHub
redirects a renamed repo's old name, but only until a repo with that name is created again. Before
any rename:
- serve the repo from a stable address NextBSD controls (e.g. `pkg.nextbsd.org/<arch>`, redirecting to
  the current release location); and/or
- have a package own `NextBSD.conf` (e.g. the `pkg` package), so URL changes reach installed systems
  through `pkg upgrade`.

Never create a new repo named `nextbsd-pkg` after renaming this one.

### 4. Image changes (nextbsd `build.sh`)

- **Strip FreeBSD's pkg out:** remove `pkg` from `pkglist.txt`, so no image ever installs pkg from
  `pkg.FreeBSD.org`. It comes from the NextBSD repo with everything else.
- **Never ship `FreeBSD.conf`.** Today `build.sh` writes `usr/local/etc/pkg/repos/FreeBSD.conf` into the
  image (enabled) and also uses that same file as the repo list for the `pkglist.txt` install. Stop
  writing it into the image. If `pkglist.txt` still needs a FreeBSD repo at build time, keep its conf in
  a build-only directory outside the image (as the `NextBSD-everything` install already does with
  `$NBREPO`). Images ship only `NextBSD.conf`.
- **User documentation:** the nextbsd wiki's
  [Installing Packages](https://github.com/nextbsd/nextbsd/wiki/Installing-Packages) page explains how a
  user adds a FreeBSD repo themselves, and that pkg itself always comes from the NextBSD repo.

## What keeps working

- **FreeBSD packages install and upgrade from a FreeBSD repo** as today. NextBSD's pkg reports the same
  ABI (`FreeBSD:15:<arch>`).
- **Ports that depend on `pkg`** resolve against the installed NextBSD pkg. The NextBSD repo must not
  fall too far behind upstream pkg, or a FreeBSD package needing a newer pkg won't install. The sync
  pattern keeps it current.

## Decided

- **`FreeBSD.conf` is never shipped.** Users add other repos themselves.
- **Only repos are restricted.** No `pkg add` handling, and the trusted repo name is fixed as `NextBSD`.

## Open questions

1. Signing: the NextBSD repo is unsigned today (`signature_type: none`). Trusting pkg only from it
   by name means anyone who can serve a repo called `NextBSD` could supply it. Signing the NextBSD
   repo would close that, and fits with this change.
2. Cross-building: whether the arm64 pkg is built natively or cross-compiled in the amd64 VM, which
   is how nextbsd-pkg handles arm64 today.

## Tickets (after review)

1. nextbsd-contrib: import `freebsd/pkg` `2.8.4` as frozen source with the NextBSD patch, build it for
   both arches in `build-contrib.sh`, and add a sync script and skill for deliberate upgrades.
2. nextbsd-pkg: package `pkg` from the nextbsd-contrib artifact, add it to `NextBSD-everything`, use it
   to create the repo, set repo priorities, and point the README at the source.
3. nextbsd: remove `pkg` from `pkglist.txt`, stop shipping `FreeBSD.conf`, and update Installing Packages.
4. Optional: sign the NextBSD repo (open question 1).
5. Optional, before any rename of nextbsd-pkg: a stable repo URL and/or a package-owned `NextBSD.conf`.
