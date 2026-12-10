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

One service-worker fix is applied in `sw/routes/main.js` (rev 2): its
catch-all workbox route now matches only same-origin requests. Upstream
returned `false` from the handler for cross-origin requests, which made the
whole fetch fail, so cross-origin x86 images (and fonts) could not load.
The image URLs are on `raw.githubusercontent.com`; `anura-sw.js` and
`lib/Boot.js` carry a `?v=2` marker so browsers pick up the new worker.

Two networking fixes are applied in the static build:

- `lib/api/net/WispBus.js` maps incoming packet stream IDs back to the ID
  the virtual client originally sent. The bus rewrites CONNECT IDs before
  forwarding them upstream, but replies were delivered with the bus-global
  ID. v86 keys its TCP connections by its own IDs, so its streams stalled
  as soon as libcurl had consumed bus IDs (DNS worked, TCP timed out).
- `lib/api/net/Networking.js` invokes the fallback `window.fetch` with a
  `window` receiver and libcurl's `fetch` with the libcurl object. Calling
  the bare method raised `Illegal invocation` during boot, before libcurl
  finished loading.

The app is served from a user GitHub Pages site because AnuraOS loads its
runtime from absolute paths (`/lib`, `/libs`, `/apps`, ...), which a project
page under a subpath cannot provide.
