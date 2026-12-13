# MAST: Mesh Antenna Siting Tool

A LiDAR terrain planner for Meshtastic mesh networks and repeater site scouting. It's a single file (`index.html`) with nothing to build.

## What it does

MAST is built around a first-person 3D view (POV). You stand somewhere, look around, and the tools work from where you're standing.

**Choosing where to stand.** When MAST opens, it asks where you want to stand: your GPS location, a spot you pick on the map (move the map under the crosshair), or a place you search for (peak, town or address).

**The 3D view.**
- LiDAR terrain draped with satellite imagery, under a 360° panorama sky turned so its sun sits at today's real sunset direction, with fog settling in the valleys.
- Ground shaded by how clearly it can see your antenna.
- Labels for the peaks, towns, towers and lakes you can actually see. Tap any label, or any patch of ground, to stand there or save it as a node.
- **Satellites** (SATS button): live positions of real satellites drawn in the sky: the ISS and other space stations, the brightest naked-eye satellites, ham radio satellites, GPS, weather and Starlink. Satellites behind terrain are hidden. Bright dots are sunlit, and "visible to the eye" means sunlit while your sky is dark. Tap one for its altitude, speed and distance, or **Follow it**. In AR, point your phone up to find them overhead. Orbits come from CelesTrak (free, no key). A GitHub Action (`.github/workflows/tle.yml`) copies them into `tle/` twice a day, so the page loads them from its own site. It falls back to CelesTrak directly, and each phone caches them for 6 hours.
- **Rangefinder**: the crosshair always shows the distance to the ground you're aiming at, plus its bearing, elevation, view angle, whether your antenna can see it, and the name of any landmark under it. Tap the big **LASE** button in the middle of the bottom bar to drop a range mark. Each new mark also shows its distance and elevation change from the previous one.
- **Moving around**: drag to look, pinch to zoom, and **double-tap any ground to glide there**. Tap once for distance plus Go here / Add node.
- Drag the antenna slider on the right edge to change height. Tap the number for presets.
- Tap the title card for this spot's elevation, how much ground it covers, and a 360° horizon chart.

**Two modes** (switch above the bottom bar):

- **View**: look around, range things, scout spots and build networks automatically.
- **Build**: place nodes yourself, one hop at a time.
  - A ghost antenna follows your crosshair. Tap the ground (or a landmark) to pin it to an exact spot, use **Here** for where you're standing, or **Coords** to type or paste coordinates.
  - **Type** picks what you're placing (handheld, rooftop node, repeater mast, tall mast, tower). The right-edge slider sets its exact height.
  - While you aim, links to your nearby nodes preview live in green, yellow and red.
  - **PLACE** saves it, then asks: **Move to next location** (glide over and stand on the node you just placed, ready for the next one) or **Stop for now** (back to View). **Undo** removes the last one you placed.

**The View dock along the bottom.**
- **Move**: go somewhere else (map, search or GPS).
- **Network**: starting from one spot, MAST picks the best nearby sites that can link back into the network and add the most new coverage. It then draws every link, both in 3D and on the map: **green** for clear line of sight, **yellow** for partial (Fresnel zone clipped), **red** for blocked. You can save every site as a node.
- **Scout**: ranks the high ground within 1, 2 or 5 miles by how much it can see. If you have nodes, it ranks by the new ground each spot adds.
- **Nodes**: your saved nodes. Swipe left to delete (with Undo) or right to lock. Tap a node to ask "Can I reach it?" and get a LiDAR path profile, link margin and verdict, or to look at it, stand on it, or build a network from it.
- **Photo / Fresh / Relief / Night**: switch the 3D view between imagery, the newest satellite pass, LiDAR shading and night vision.
  - **Photo** is Esri World Imagery: sharp, but often a few years old.
  - **Fresh** finds the newest low-cloud Sentinel-2 pass over your view (10 m detail, usually 1–5 days old) and shows when it was captured. It never uses anything older than 14 days. If no clear pass exists in that window it says so, and any part of the view the pass missed shows LiDAR relief instead of older photos.
- On the map, the layers button cycles **Satellite → Fresh satellite → Topo**. Fresh shows its capture date at the top of the map.
- **AR**: hold your phone up and turn; the view follows its compass and tilt.

## Run it

Turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root). Then open `https://b0to1q.github.io/MAST/`.

## Using it

- **Swipe a node** in the list: left to delete (with Undo), right to lock. Locked nodes can't be moved, edited or deleted, and "Clear all" keeps them.
- If elevation data fails to load, MAST shows a warning and won't display results built on missing terrain.
- Heavy calculations (coverage, scout, POV shading) run in a background worker so the screen stays responsive.

## Data sources

- USGS 3DEP elevation service: LiDAR hillshade and link-profile elevation (1 m where it has been flown)
- AWS Terrain Tiles (Terrarium): viewshed and 3D terrain
- Esri World Imagery and OpenTopoMap basemaps
- Sentinel-2 L2A (ESA Copernicus) through Microsoft Planetary Computer: the Fresh satellite layer
- OpenStreetMap landmarks and building footprints through the public Overpass API

- CelesTrak orbital elements and satellite.js (SGP4) for satellites
- Live aircraft (ADS-B) from adsb.lol (ODbL 1.0), with airplanes.live as a fallback
- Leaflet and three.js, loaded from cdnjs

None of these services need an API key.

## Credits

The Heat and Iron views adapt the FLIR ironbow colour ramp from [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view) by Bilawal Sidhu (MIT License). They are a simulated look built from imagery and terrain shading, not real infrared.

## Notes

**Buildings**: MAST loads OpenStreetMap building footprints within 1.5 mi of where you stand. It uses real heights where they're mapped (height or floor count) and estimates the rest by building type. Buildings are drawn in 3D, block line of sight in every calculation (links, coverage, scout, network, build previews), and the rangefinder hits their walls. You can turn them off in Settings.

**Trees** still use one canopy height you set in Settings (about 15–20 m for CT hardwoods). Real per-tree heights are planned next. Link and coverage results are terrain-based estimates and don't replace a field test.
