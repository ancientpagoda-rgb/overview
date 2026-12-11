# OVERVIEW

**A living view of Earth from orbit.**

Overview is an interactive, browser-based 3D experience inspired by the view from the International Space Station. It is designed to make Earth's curvature, atmosphere, clouds, day/night boundary, and planetary scale feel immediate.

## Run locally

This is a static site. Open `index.html` through a local web server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Technology

- Three.js for real-time 3D rendering
- Public Three.js example textures for the initial Earth surface
- Cloudflare Pages for static hosting
- GitHub as the source repository

## Roadmap

- [x] First interactive orbital Earth prototype
- [ ] Improve Earth texture and cloud detail
- [ ] Add realistic ISS orbital path and camera presets
- [ ] Add accurate sunlight and local time controls
- [ ] Add live weather and cloud data
- [ ] Add optional ISS interior / cupola framing

## Scientific note

The initial prototype is an educational visualization, not a live ISS camera feed or a precision spacecraft flight simulator. Orbital height and camera behavior are approximate.