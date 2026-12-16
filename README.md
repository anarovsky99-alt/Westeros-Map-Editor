# Westeros Map Editor

A browser-based editor for marking up a map of Westeros.

## Features
- Select territories and change their names and fill colors.
- Add castle, city, and village markers; rename or delete markers.
- Draw additional territory polygons directly on the map.
- Export/import the editor data as JSON.
- Automatically save changes in the current browser using local storage.
- Load an SVG containing separate `path` or `polygon` shapes as territory outlines.

## Run locally
Open [index.html](./index.html) in a modern browser. No build step or dependencies are required.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to finish. The site will be published at:
   https://anarovsky99-alt.github.io/Westeros-Map-Editor/

## Important map note
The included starting map is a simple editable schematic to demonstrate the tools. It is **not** a geographically accurate or canonically surveyed map of Westeros, and its territory shapes are illustrative. For accurate feudal boundaries, load an SVG map whose individual territories are separate vector shapes. The editor's own newly drawn polygons can also be used to build a more precise map.

## Data and privacy
Edits are stored in local storage in the browser on the device where you use the editor. Use **Export JSON** regularly to keep a portable backup or move your work to another device. Imported and exported JSON contains territory geometry, colors, names, and markers.
