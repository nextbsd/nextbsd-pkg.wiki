# pkg comes only from the NextBSD repo — design

**Status: draft for review.** No tickets yet; once this is agreed, they are filed under
[E9 Base system, packaging & Darwin userland](https://github.com/nextbsd/nextbsd/issues/442).

Checked against pkg `2.8.4` (`freebsd/pkg`, `e1d90eb`), nextbsd-pkg `main`, and nextbsd `build.sh` `main`.

## Goal

- NextBSD ships its own build of **pkg(8)**, published only in the NextBSD repo.
- Whatever other repos a user adds, pkg never installs, upgrades or replaces itself from them.
- Users can still add a FreeBSD repo (or any other) and install and upgrade **other** packages from
  it as today.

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

- In `pkg_jobs_universe_get_remote()` (`libpkg/pkg_jobs_universe.c:112`), where remote candidates are
  collected per repo: **for `pkg` and `pkg-devel`, keep only candidates whose `reponame` is the trusted
  repo.** That covers the self-upgrade check, `pkg install`, `pkg upgrade` and dependency resolution
  alike, because all of them collect candidates here.
- `pkg install -r <other> pkg` (or `pkg-devel`) fails with a clear message instead of silently
  finding nothing: "pkg is provided only by the NextBSD repository".
- The trusted repo name defaults to `NextBSD`. A `pkg.conf` setting (e.g. `PKG_SELF_REPO`) can be
  read, but there is no way to allow "any repo".
- `pkg add ./pkg-x.y.pkg` from a local file: refuse unless forced (`-f`). This covers someone
  installing FreeBSD's package by hand.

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
- Decide whether the FreeBSD repo ships **enabled** (as today) or **as an example the user turns on**
  (`enabled: no`, or not shipped). Either works once the patch is in. The decision only changes what a
  fresh install sees.

## What keeps working

- **FreeBSD packages install and upgrade from a FreeBSD repo** as today. NextBSD's pkg reports the same
  ABI (`FreeBSD:15:<arch>`).
- **Ports that depend on `pkg`** resolve against the installed NextBSD pkg. The NextBSD repo must not
  fall too far behind upstream pkg, or a FreeBSD package needing a newer pkg won't install. The sync
  pattern keeps it current.

## Open questions

1. Does the FreeBSD repo ship enabled, or as something users turn on?
2. Should `pkg add` of a non-NextBSD pkg package be refused outright, or only without `-f`?
3. The trusted repo name: hard-coded `NextBSD`, or `NextBSD` plus a config override (but never "any")?
4. Signing: the NextBSD repo is unsigned today (`signature_type: none`). Trusting pkg only from it
   by name means anyone who can serve a repo called `NextBSD` could supply it. Signing the NextBSD
   repo would close that, and fits with this change.
5. Cross-building: whether the arm64 pkg is built natively or cross-compiled in the amd64 VM, which
   is how nextbsd-pkg handles arm64 today.

## Tickets (after review)

1. nextbsd-contrib: import `freebsd/pkg` `2.8.4` as frozen source with the NextBSD patch, build it for
   both arches in `build-contrib.sh`, and add a sync script and skill for deliberate upgrades.
2. nextbsd-pkg: package `pkg` from the nextbsd-contrib artifact, add it to `NextBSD-everything`, use it
   to create the repo, set repo priorities, and point the README at the source.
3. nextbsd: remove `pkg` from `pkglist.txt`, and apply the decision on the FreeBSD repo's default.
4. Optional: sign the NextBSD repo (question 4).
5. Optional, before any rename of nextbsd-pkg: a stable repo URL and/or a package-owned `NextBSD.conf`.
