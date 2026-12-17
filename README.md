# office-3d-showcase

Turn a real room — an office, showroom or shop — into a **rotatable web 3D showcase with a guided tour**, modeled procedurally from a video, multi-angle photos and a hand-drawn floor plan. The deliverable is a **single self-contained HTML file** (zero external dependencies) that can be forwarded in WeChat, opened offline, and viewed on a phone in portrait or landscape.

## What it does

- Procedural Three.js modeling (boxes/cylinders/planes + canvas-generated textures) — no external model files or images.
- Orbit controls: drag to rotate, scroll/pinch to zoom, pan, auto-rotate toggle, reset view.
- 5–6 station guided tour: camera flies to each area with a Chinese intro card, numbered markers, prev/next/exit.
- WeChat-proof single-file packaging: classic Three.js r128 inlined (WebGL1 fallback), no CDN, no modules/import maps, viewport + aspect-ratio-aware camera framing, explicit failure card with "open in system browser" guidance instead of a silent blank page.
- Pre-delivery verification: no external references, isolated single-file open test, phone portrait (390×844) and landscape screenshots, offline/`file://` check.

## How to use

This repo is an agent skill. Give `SKILL.md` to your AI agent together with:

1. A hand-drawn floor plan (defines relative positions — highest priority),
2. Multi-angle photos (define furniture styles, colors, details),
3. Optionally a walkthrough video (extract frames for the overall layout; rotate sideways video first).

The agent writes a layout spec, builds the scene, verifies it as the recipient will open it, and delivers one HTML file plus a forwarding cover and copy-ready forwarding text.

## Honest limits

This is procedural approximation, not scan-based modeling. Structured spaces (rooms, furniture, equipment) work well; organic forms and photorealistic figure sculpting do not. Complex spaces need one or two layout-check iterations with the owner.

## License

MIT
