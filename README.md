# maltsoup.github.io

This GitHub Pages site is retired. <https://maltsoup.github.io/> now redirects to
the personal site at <https://malt.pepr.org/>.

The live AnuraOS installation is at <https://malt.pepr.org/anura/> and requires
logging in to the site.

## Retired standalone AnuraOS build

This repository used to serve a standalone AnuraOS build from a user GitHub
Pages site because AnuraOS loads its runtime from absolute paths (`/lib`,
`/libs`, `/apps`, ...), which a project page under a subpath cannot provide.

- Built from [MercuryWorkshop/anuraOS](https://github.com/MercuryWorkshop/anuraOS)
  (commit `cc18239e5bf78e580265f09180cd079f9bc92f20`, continuous build of
  2026-11-04), configured for this site.
- Networking: `wss://wisp.freewisp.org/`
- The Alpine kernel, initrd and rootfs chunks are mirrored in
  [maltsoup/anura-rootfs](https://github.com/maltsoup/anura-rootfs), byte-identical
  to the images served by anura.pro.
- AnuraOS is licensed under AGPL-3.0. The static build is kept here for
  reference; the root no longer launches it.
