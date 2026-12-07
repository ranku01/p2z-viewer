# Path2Zero IWV viewer

Interactive viewer for the PATH2ZERO 110 m inland vessel layouts (Rotterdam–Basel).

![The 20 rendered layouts at full load, without water or surroundings: MeOH-Battery, Diesel-Mechanical and FuelCell-Battery, dry bulk and container, standard and resized aft body, each tank-room placement](media/layouts.gif)

*Rendered layouts at full load, shown without water and surroundings (the yellow line marks the waterline), for the MeOH-Battery, Diesel-Mechanical and FuelCell-Battery configurations: dry bulk and container, standard and resized aft body, every tank-room placement (20 layouts). "Pipeline choice" marks the placement the pipeline selected.*

- **Layouts** — 2-D and 3-D compartment layouts, loading sweep and stability per configuration
- **Rendered model** — real-time render of the selected layout afloat, with cutaway, water and environment toggles, and *Export for Rhino* (.3dm + OBJ)
- **Shallow water** — a tab in the rendered model with a water-depth slider from over 10 m down to 1.5 m. At each depth it shows the draughts, displacement and the most cargo the vessel can carry while keeping a minimum under-keel clearance of 0.30 m at the deepest keel point (trim and list included), a cargo-by-depth chart, and an under-keel camera

Live site: https://ranku01.github.io/p2z-viewer/ — add `#render` to open the rendered model directly.

Static files only: `index.html` (layouts), `render.html` (rendered model), `vessel.json` (data), `rhino3dm.*` (Rhino file writer). Serve the folder over HTTP to run it locally, e.g. `python -m http.server`.
