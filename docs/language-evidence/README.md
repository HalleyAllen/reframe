# Language switching validation recordings

Evidence for reframe-oss/reframe#1867. These recordings use the public repository's `docs/assets/demo.mp4`, not private user media.

- [Desktop: upload, keyboard language switch, retained edits, real export and download](language-switcher-demo.webm)
- [Phone width: language selection and privacy-page translation](language-switcher-mobile.webm)

The desktop recording was captured with Microsoft Edge on Windows. The same two end-to-end tests also passed with Firefox 157.0. Dark mode, reload persistence, a 160 x 90 one-second MP4 export, and retention of a custom download filename were checked.

The exact official @ffmpeg/core@0.12.10 npm package was cached locally after the CDN stalled. The unmodified application's SRI verification and real FFmpeg encoding remained enabled; only delivery of the engine assets used this cache.

These recordings are review evidence. This branch is not proposed for merging into the upstream application's main branch.
