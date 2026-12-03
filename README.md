# Path2Zero IWV viewer

Interactive viewer for the PATH2ZERO 110 m inland vessel layouts (Rotterdam–Basel).

![All 32 rendered layouts at full load: four energy configurations, dry bulk and container, standard and resized aft body, and each tank-room placement](media/layouts.gif)

*All 32 layouts at full load, rendered by the viewer: MeOH-Battery, Diesel-Mechanical, FuelCell-Battery and Battery-Electric; dry bulk and container; standard and resized aft body; every tank-room placement. "Pipeline choice" marks the placement the pipeline selected.*

- **Layouts** — 2-D and 3-D compartment layouts, loading sweep and stability per configuration
- **Rendered model** — real-time render of the selected layout afloat, with cutaway, water and environment toggles, and *Export for Rhino* (.3dm + OBJ)

Live site: https://ranku01.github.io/p2z-viewer/ — add `#render` to open the rendered model directly.

Static files only: `index.html` (layouts), `render.html` (rendered model), `vessel.json` (data), `rhino3dm.*` (Rhino file writer). Serve the folder over HTTP to run it locally, e.g. `python -m http.server`.
