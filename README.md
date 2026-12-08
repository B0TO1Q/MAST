# MAST: Mesh Antenna Siting Tool

A LiDAR terrain planner for Meshtastic mesh networks and repeater site scouting. It's a single file (`index.html`) with nothing to build.

## What it does

- **Nodes**: drop your nodes and candidate sites on the map. Ground elevation comes from USGS 3DEP LiDAR.
- **Link**: get a terrain profile between two points with line of sight, 60% Fresnel clearance, earth curvature, tree canopy, knife-edge obstruction loss, and a link budget against your Meshtastic modem preset.
- **Coverage**: run a viewshed from any node or hilltop, shaded by how clearly the ground can see the antenna.
- **Scout**: finds prominent high ground in the current map view and ranks each spot by how much *new* area it would cover beyond your existing nodes.
- **POV**: stand at a site at antenna height and look around in 3D, with LiDAR terrain, satellite imagery, coverage shading, valley fog, a 360° panorama sky (`sky.jpg`, turned so its sun sits at today's real sunset direction), and other nodes shown with live line-of-sight status.
  - **Landmarks**: named peaks, towns, comm and fire towers, and lakes from OpenStreetMap. Only the ones you can actually see get a label. Tap a label to stand on it or add it as a node.
  - **Views**: Photo, LiDAR relief and Night vision.
  - **AR**: hold your phone up and turn, and the view follows its compass and tilt.
- **Horizon skyline**: every Coverage result includes a 360° chart of the terrain horizon around the site, with your nodes marked.
- **Crosshair elevation**: the map shows the ground elevation under the center crosshair as you pan.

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
- OpenStreetMap landmarks through the public Overpass API

None of these services need an API key.
- Leaflet and three.js, loaded from cdnjs

## Notes

LiDAR elevation is bare earth, so trees and buildings aren't in it. Set the tree canopy height in settings (about 15–20 m for CT hardwoods). Link and coverage results are terrain-based estimates and don't replace a field test.
