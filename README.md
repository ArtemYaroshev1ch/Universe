# Universe

I built Universe for myself. I wanted to click on a moving planet, follow it around the Sun, then keep zooming out until I could see the Milky Way. This is my personal playground for learning about space, orbital motion and real-time graphics.

## Run locally

Clone the repository or extract the release ZIP, keep the files together and open [index.html](index.html) in a WebGL 2 browser. All rendering code and textures are local. Only the optional reference links need a connection.

The complete English project prompt for Codex is in [AGENT.md](AGENT.md).

## Start exploring

- Select a body in the scene or open Explore → Fly to. Use the arrow keys to visit adjacent objects and Escape to return. Drag to orbit and scroll or pinch to zoom. R resets the view.
- Explore → Free flight enables WASD, Q/E for altitude, Shift for extra speed and drag to steer. Choose Land on a rocky body to descend onto a generated landscape. Use Return to leave.
- In the overview, Space pauses time. The speed button multiplies the time scale selected in Explore. The date uses UTC. Select two bodies for an estimated straight-line distance.
- Zoom out or choose Explore → Cosmic zoom. Use Closer and Farther to travel through the Kuiper Belt, Oort Cloud, stellar neighborhood, Milky Way, Local Group and cosmic web. Click the galactic center in the Milky Way view to enter Sagittarius A*.
- Explore → Black holes selects Sagittarius A*, M87* or Cygnus X-1. Select the central shadow for details. Drop probe, Tidal disruption and Jets show short educational visualizations.

## What the simulation models

The overview compresses sizes and distances independently. It scales nearby planetary systems, including rings and moon orbits, to keep them separate in 3D. A foreground planet can still obscure another from certain viewing angles. The distance tool uses physical coordinates in both modes. True scale uses AU for both orbital distances and body sizes. Several objects then subtend less than one pixel. Use Fly to for close-ups. The app uses JPL's approximate orbital elements for 1800–2050 and treats the Earth–Moon barycenter as Earth's heliocentric position. Dates are approximate and the model is unsuitable for navigation or eclipse prediction.

Satellite periods and distances are rounded. Initial phases, spacecraft trajectories, Halley's orbit, light scattering, shadows, flares, auroras and comet tails are illustrative. No live telemetry is used. The solid surfaces available for landing are procedural landscapes. Added satellite textures are artistic reconstructions. The sky, nebulae and large-scale zoom levels show scale transitions between illustrative scenes, not a catalog of measured positions.

The black hole renderer traces null geodesics in Schwarzschild geometry. The three objects share a nonrotating model. Mass and distance are reference values, with illustrative camera angles and false-color emission. The infall, disruption and jets are animated overlays. The clock readout is the Schwarzschild rate for a stationary clock at the displayed radius relative to infinity, not the proper time of a falling probe. Rs is the Schwarzschild radius.

## Data and credits

- [JPL planetary elements](https://ssd.jpl.nasa.gov/planets/approx_pos.html) and [satellite elements](https://ssd.jpl.nasa.gov/sats/elem/).
- [NASA planets](https://science.nasa.gov/solar-system/planet-sizes-and-locations-in-our-solar-system/), [Halley](https://science.nasa.gov/solar-system/comets/1p-halley/) and [Voyager](https://science.nasa.gov/mission/voyager/).
- [Solar System Scope maps](https://www.solarsystemscope.com/textures/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), embedded as data URLs and shaded in the scene.
- [Pluto mosaic PIA11707](https://science.nasa.gov/photojournal/pluto-color-map/), NASA/JHUAPL/SwRI.
- [Sagittarius A* radio image](https://www.eso.org/public/images/eso2208-eht-mwa/), EHT Collaboration. [M87*](https://science.nasa.gov/svs/m87-telescopes-unite-in-unprecedented-observations-of-famous-black-hole/) and [stellar black holes](https://svs.gsfc.nasa.gov/14149/), NASA.
- [Black hole ray tracing background](https://ebruneton.github.io/black_hole_shader/paper.pdf), Éric Bruneton.
- Three.js 0.170.0 and associated add-ons, distributed under the MIT license. See [three-LICENSE.txt](three-LICENSE.txt).
