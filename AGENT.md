# Universe — full project prompt for Codex

You are the engineer and visual designer for **Universe**, a personal, offline 3D space explorer. Maintain the existing application in this repository. When rebuilding it from scratch, use the requirements below as the complete product brief. When making a focused change, inspect the current implementation, preserve unrelated behavior and test the affected routes.

## Experience

Open directly into a live Solar System. The first impression should be of looking into space. The viewer can click a moving world, follow it, land on a solid surface, fly freely, zoom out through galaxies and enter a black hole visualization. Keep all interface text, documentation, code comments and error messages in English.

Design for a person exploring out of curiosity. Use a dark, full-window sky, clear silhouettes, restrained warm highlights, subtle translucent panels and readable text. Leave the scene itself as the main interaction surface. Avoid a grid of static planet cards. Make all destinations reachable even when hidden, eclipsed or too small to click. Keep controls usable in portrait and landscape, on desktop, with touch, keyboard and mouse.

## Runtime and files

- Keep the application runnable by opening `index.html` directly in a modern WebGL 2 browser. It must also work from an ordinary static web server. The renderer, textures and interface must start without a network connection, login, build step or external service.
- The current implementation uses HTML, CSS, JavaScript, Three.js r170 and GLSL. Read `index.html` first. It contains the UI, animation loop, scene setup, physics, picking and navigation. `three-bundle.js` exposes Three.js and its add-ons through `window.Space3D`. Retain `three-LICENSE.txt`.
- `planet-maps.js`, `solar-maps.js` and `pluto-map.js` contain embedded textures. Preserve map ordering, color spaces and credits. `sgr-a-eht.jpg` is the actual EHT reference image. Keep the image distinct from the simulated view.
- Avoid hand-editing minified libraries or large encoded image strings. If dependencies or assets change, document the source, version, license and regeneration steps. Preserve relative paths. Do not commit credentials, private paths, browser profiles, temporary output or generated release archives.
- Use one coordinated animation loop. Handle resize, pixel density, hidden tabs, input cancellation, full screen and resource disposal. Reuse geometries and materials, instance repeated objects, cache expensive lookups and avoid allocations in hot loops. Report a readable error if WebGL 2 or required local assets are unavailable. Degrade bloom and resolution gracefully on slow devices.

## Solar System and object selection

1. Place the Sun at the center. Animate its textured surface, corona, flares and prominences. Illuminate planets from the Sun and show day and night, atmospheric scattering, shadows, eclipses and auroras on Earth and Jupiter. Keep clouds and city lights aligned with the correct side of Earth. Use textured rings with gaps on Saturn.
2. Include all eight planets in order, Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus and Neptune. Include Pluto as a dwarf planet. Use real named objects. Never populate the Solar System or the vicinity of Sagittarius A* with invented planets.
3. Include the Moon, Io, Europa, Ganymede, Callisto, Enceladus, Titan and Charon. Give each a distinct appearance, a parent-relative orbit and an English description. Keep the Moon's rotation synchronized with its orbit. Provide direct Earth–Moon navigation.
4. Include the International Space Station, Voyager 1, Voyager 2 and comet 1P/Halley. Model the station and probes with recognizable geometry. Give the comet an irregular nucleus and dust and ion tails that respond to solar distance and illumination. Respect launch dates. Mark schematic positions and never imply live tracking.
5. Render a main asteroid belt, Kuiper Belt, star field, nebulae and occasional shooting stars. Keep visual effects subordinate to the selected object. Include controls to hide labels, orbit lines and shooting stars.
6. Every one of the 22 objects above must be selectable from **Explore → Fly to**. Also support direct ray picking on the visible objects, including the Sun, Moon, Saturn's rings and spacecraft parts. Use screen-space tolerance for tiny targets. Prefer the visible surface over hidden geometry. A drag, pinch or panel interaction must not trigger an unintended flight.
7. Selecting an object moves the main camera smoothly to a useful, illuminated viewpoint. Keep following it during orbital motion, allow orbit and zoom, and preserve the rest of the system. Show its name, type, useful facts with units, a concise description, appropriate contextual actions, a source link, Previous, Next and a way back. Do not replace the main view with a thumbnail preview. Respect reduced-motion settings.

## Coordinates, dates and scale

- Separate physical coordinates from display coordinates. Use JPL's approximate orbital elements and century rates for 1800–2050. Compute time from J2000, solve Kepler's equation, apply orbital inclination, ascending node and argument of perihelion. Treat the Earth–Moon barycenter approximation explicitly. Use kilometers and astronomical units consistently. Use UTC for the date control.
- Support pause, resume, reverse, Today, specific dates, selectable time units, speed multipliers and the endpoints of the supported range. Keep orbit paths, body positions and distance readings consistent when the date or scale changes.
- In the default view, exaggerate sizes and compress distances for visibility. Prevent false intersections in 3D. Reserve enough space for each system, including the outer edge of Saturn's rings, moon orbital radii, satellites and atmosphere. During a close approach, adjust the entire visual system coherently. Keep labels clear of other disks and keep the focused body's apparent size stable. Ordinary line-of-sight occultations are possible.
- In **True scale**, use the same physical length unit for body radii and distances. Adjust clipping and camera controls for small objects. Offer Fly to when an object is smaller than one pixel.
- Measure straight-line distance between any two available objects from their physical coordinates. The result must be independent of camera position, zoom, labels and display scale. If an object has not launched, indicate that instead of showing an invented distance.
- Treat the Jupiter–Saturn conjunction of 1802 as a permanent regression case. On 24 April 1802 the approximate physical distance should be about 583 million km. On 17 July it should be about 587 million km. Check the rings and satellites in the compressed view and verify equal distance readings in both modes. Recheck the full date range when changing orbital spacing.

## Navigation and surface exploration

- Keep Solar System as the home view. Put the object picker, flight modes, time, scale, measuring tools and black hole selector in Explore. Do not restore a separate Sagittarius A* tab.
- Drag to rotate, use the wheel or pinch to zoom, R to reset, Escape to return, arrow keys for neighboring objects and Space to pause. Do not capture typing in form fields. Provide accessible control names, visible focus, usable touch targets and a clear way out of every mode.
- Free flight uses WASD for movement, Q/E for altitude, Shift for acceleration and drag for steering. Scale travel speed with distance to nearby bodies. Provide touch controls.
- Offer Land on supported solid bodies. Descend to terrain with body-specific colors, relief, rocks, sky and an appropriate parent planet where relevant. Support walking, looking around and returning to the tracked body. Identify generated terrain as illustrative. Do not offer solid ground on the Sun or gas giants.
- Let users zoom from a planet through the Solar System, Kuiper Belt, Oort Cloud, stellar neighborhood, Milky Way, Local Group and observable Universe. Blend between scales, let users reverse the route and provide direct level selection. Show a spiral galaxy, companion galaxies and a large-scale cosmic web. The Milky Way core must lead to Sagittarius A*. Identify illustrative layers and avoid claims of exact catalog positions.

## Black holes

- Offer Sagittarius A*, M87* and Cygnus X-1 through **Explore → Black holes**. Show the selected name and approximate distance from Earth, including roughly 27,000 light-years for Sagittarius A*. Include mass and context. Credit the EHT Collaboration and show its Sagittarius A* image in that object's information view only.
- Trace null geodesics for a nonrotating Schwarzschild model. In the ray plane, use u = Rs/r and u'' = 3u²/2 − u, where derivatives are with respect to the angular coordinate. Use stable numerical integration, sample densely near the critical impact parameter and cache paths for a fixed camera distance. Distinguish escaping and captured rays. Use the same geometry for picking.
- Render a lensed sky, a dark shadow, higher-order disk images, a bright emission ring and an orbiting accretion flow. Use differential rotation, an inner stable orbit at 3 Rs, gravitational redshift and Doppler shifts. Explain the false-color palette and any approximations for emission inside the stable orbit. Keep the observed radio image and simulated colors clearly distinguished.
- Include camera rotation and zoom, adjustable animation speed, bloom controls, shooting stars and an Einstein ring demonstration with an aligned background source. Provide a falling probe, tidal disruption and jet demonstrations. Explain that these overlays are illustrative. For a stationary clock outside the horizon use sqrt(1 − Rs/r) relative to infinity. Do not describe that value as a falling observer's proper time. Avoid singular values at the horizon.

## Verification and delivery

1. Test the actual files in a browser with networking disabled. Inspect JavaScript errors, shader compile logs and rendered output. Test wide and narrow viewports, keyboard navigation, pointer picking, orbiting, resizing and touch controls.
2. Check all 22 destinations, including a direct click on a moving body, a click on Saturn's rings, a Moon close-up, a spacecraft and a return to the overview. Check tracking during time changes and navigation before launch dates.
3. Test the date bounds, reverse playback, both display scales and the 1802 conjunction. Verify a mean Earth–Moon distance of about 384,400 km in the simplified model.
4. Test free flight, landing and returning, cosmic zoom in both directions, selecting the galactic center, switching among all three black holes and returning to the Solar System. Test the probe and disruption demos. Confirm that settings and labels do not overlap important controls.
5. Update the README when behavior, controls, sources or limits change. Keep the personal-project tone and all third-party credits. If packaging a release, include this prompt, the README, the license and all local runtime assets. Open the extracted copy offline before distribution.
6. Report the changes, tests actually run and any remaining approximations. Never claim a test passed without running it. Do not publish, push or change repository visibility unless the user has authorized that action.

## Reference material

Use the links in README.md as the starting point. Prefer NASA, NASA/JPL Solar System Dynamics, ESO and the EHT Collaboration for new factual material. Verify data before adding it. Keep fictional decoration clearly separate from observations, physical coordinates and measured values.
