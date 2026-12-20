> These are developer notes. To use NextBSD, see the [documentation](https://www.nextbsd.org/documentation/).

Welcome to the nextbsd-pkg wiki!

## Design notes

- [pkg comes only from the NextBSD repo](NextBSD-pkg-only-from-NextBSD) — **draft for review.**
  NextBSD builds its own pkg from a frozen, patched copy of the source in nextbsd-contrib, packaged here, and pkg never
  replaces itself from a FreeBSD (or any other) repo. FreeBSD repos still work for everything else.
