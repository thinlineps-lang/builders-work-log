# Python Parametric 3D CAD and Bambu Lab Print Pipeline

I design 3D-printed products and prototypes as code. Instead of drawing a part by hand in a CAD window, the part is written as a Python script with named dimensions at the top. Change a dimension, re-run the script, and the part, the checks, and the print plates all rebuild.

## Tools

* **Python** with **manifold3d** for solid modeling, **trimesh** for mesh handling and checks, and **numpy** for geometry math
* **OpenSCAD** for earlier parametric product designs
* **Blender** available for rendering and mesh work
* **Bambu Studio** command line slicing to produce 3MF project files
* Printers: **Bambu Lab A1 Mini** and **Bambu Lab P2S**

## The pipeline

1. **Build.** A Python script builds each part from parameters (sizes in mm, wall thickness, clearances, hole sizes).
2. **Verify.** The script checks that every exported STL is watertight, is a single solid, and that mating parts have no boolean interference at the joints.
3. **Orient.** Parts are exported in their print orientation, with parts that need it flipped so they sit flat on the bed.
4. **Slice.** A slicing script lays the parts out on plates for the A1 Mini or the P2S and runs Bambu Studio with saved machine, process, and filament profiles, writing a 3MF file per plate.
5. **Review.** Renders of the assembled product and of each plate are generated so the layout can be checked before printing.

## Example projects built this way

* **Dual-head floor grinder dust shroud prototype.** A split left and right shroud with clamp collars sized to the grinder gearcase, a vacuum manifold, and a shop vac adapter. Built as a PETG fitment and airflow test prototype.
* **Golf+ VR controller mounts.** 90 degree mounts for Quest 3 and 3S controllers that attach to a golf club shaft, including a snap-lock gate version with a printed spring latch instead of straps.
* **Modular moss pole and living wall system.** Stacking moss pole segments, a slow drip water cap, a pot anchor stake, hex wall trellis tiles, brackets, and snap-on vine clips.
* **Corm propagation tower.** A stackable propagation system with root-safe cradles and plant tags.
* **Coffee table modular golf course.** Interlocking course tiles, bumper rails, a bridge, and a putter, built as a tabletop game set.

## Why it matters for building

Parametric code makes iteration cheap. A fit that is off by half a millimeter is a one-line change and a rebuild, not a redraw. The same approach of scripted, checkable steps carries over to how I build AI and cloud workflows.

[Back to the work log](../README.md)
