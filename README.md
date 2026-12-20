# THE SOURCE

> *Started as a 1-prompt cosmic prototype — evolved into a full NASA-data interactive WebGL2 universe & live FFT music visualizer.*

**Live demo:** [https://lovespark.love/the-source/](https://lovespark.love/the-source/)

An interactive, zero-dependency **WebGL2 + GLSL + Web Audio API** cosmic simulation & music visualizer representing the origin of all things — from a single primordial point of light erupting in the Big Bang into galaxies, nebulae, exoplanet systems, and procedural 3D worlds.

*Everything is one. Everything is connected.*

## Features
- **Primordial Singularity → Big Bang (`B`):** Begins as one condensed incandescent point of light in pure black void, charges ever brighter, and erupts in a supernova-style shockwave blasting 31,456 stars, galaxies, and nebulae outward.
- **Real NASA / ESA Catalog Data (`nasa_catalog.js`):**
  - **12 real cataloged galaxies** at true J2000 sky directions (`Milky Way / Sgr A*`, `Andromeda M31`, `Whirlpool M51`, `Cartwheel`, `Virgo A / M87` + relativistic jet, `Cigar M82`, `Sombrero M104`, `Centaurus A`, `Triangulum M33`, `Pinwheel M101`, `Magellanic Cloud`, `Stephan's Quintet`).
  - **5 Hubble / JWST nebulae** (`Crab M1`, `Pillars of Creation M16`, `Carina NGC 3372`, `Orion M42`, `Helix NGC 7293`).
  - **174 live NASA Exoplanet Archive host systems** (IPAC/Caltech `pscomppars`) + **22 brightest real stars** colored by Planckian blackbody temperature.
- **Ultra-Detailed 3D Procedural Worlds (`planets.js`):** Travel into **Orion's Spur** → **Our Solar System** (The Sun, Mercury, Venus, **Earth** + **The Moon**, Mars, **Jupiter** + 4 Galilean moons, **Saturn** + bidirectional Cassini ring shadows, Uranus, Neptune) plus **TRAPPIST-1** and **Proxima Centauri**, protected by a 2-pass camera sphere collision guard.
- **Dark Matter Scientific Mode (`D`):** Cycle between **Optical**, **DM Halo: On** (NFW gravitational scaffolding), and **No DM (Fly-Apart)** to watch outer spiral arms drop to Keplerian rotation.
- **Star-Centered Supernova (`S`):** 3D perspective-locked Rayleigh-Taylor shockwave radiating from **Betelgeuse**'s blazing central pulsar core.
- **Live 32-Band FFT Music Visualizer (`Play Music` / `+ Track`) & `</> Code` Syntax Overlay (`C`):** Play the embedded soundtrack or drop in any local audio track to drive the entire cosmos in real time.
- **Direct Matter Manipulation:** Switch between **Orbit** (`1`), **Attract** (`2`), **Swirl** (`3`), **Repel** (`4`), and **Ignite** (`5`), or toggle **Evolve** across 7 NASA/Planck cosmic eras.

## Files
- `index.html` — floating glass HUD, live 32-band FFT visualizer bar, world/galaxy warps, and `</> Code` syntax overlay
- `sim.js` — WebGL2 particle/filament/shockwave engine (`31,456` particles), Big Bang state machine, Dark Matter mode, and matter physics
- `planets.js` — `96×64` procedural GLSL planets, gas-giant Kelvin-Helmholtz turbulence, Saturn bidirectional ring shadows, volumetric atmospheres & camera collision guard
- `nasa_catalog.js` — NASA Exoplanet Archive (IPAC/Caltech) + JPL Planetary Fact Sheet + Messier/NGC/JWST catalog
- `audio.js` — Web Audio API `AnalyserNode` FFT music visualizer + procedural cosmic synth fallback
- `soundtrack.mp3` & `soundtrack-spectrum.json` — embedded anthem & 32-band log-spaced dB spectrum

## Run Locally
```bash
python3 -m http.server 8787
```
Then open `http://127.0.0.1:8787/`.

## License
MIT
