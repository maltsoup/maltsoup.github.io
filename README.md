# AnuraOS at malt

Static build of [AnuraOS](https://github.com/MercuryWorkshop/anuraOS)
(commit cc18239e5bf78e580265f09180cd079f9bc92f20, continuous build of
2026-11-04), configured for this site.

- Networking: `wss://wisp.freewisp.org/`
- The Alpine kernel, initrd and rootfs chunks are mirrored in
  [maltsoup/anura-rootfs](https://github.com/maltsoup/anura-rootfs), which is
  byte-identical to the images served by anura.pro.
- AnuraOS is licensed under AGPL-3.0; the source is the upstream repository
  above. The configuration changes are in `config.json`.

The app is served from a user GitHub Pages site because AnuraOS loads its
runtime from absolute paths (`/lib`, `/libs`, `/apps`, ...), which a project
page under a subpath cannot provide.
