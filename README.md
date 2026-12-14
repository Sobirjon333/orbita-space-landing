# ORBITA — space travel landing page

A cinematic single-page website for a fictional private spaceflight company.

Scroll pins the hero and flies a 3D camera from Earth's horizon past the Kármán line, into orbit and out to the Moon, with live telemetry (altitude, velocity, mission time).

## Features
- **3D scroll hero** — procedural Earth (continents, clouds, night-side city lights, atmosphere) and Moon written as GLSL shaders in Three.js, 7,000-star field, camera driven by scroll
- **Missions** — three packages with SVG orbit diagrams
- **Capsule cutaway** — interactive hotspots
- **Training timeline** — bars animate in on scroll
- **Live countdown** to the next launch
- **Booking form** — client-side validation (demo, nothing is sent)
- Smooth scrolling, magnetic buttons, `prefers-reduced-motion` fallback, responsive down to 360 px

## Stack
Plain HTML/CSS/JS in one file · [Three.js r128](https://threejs.org) · [GSAP 3 + ScrollTrigger](https://gsap.com) · [Lenis](https://lenis.darkroom.engineering) · Google Fonts (Unbounded, Inter, JetBrains Mono)

## Run
Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Note
ORBITA is a fictional concept; missions and prices are sample content.
