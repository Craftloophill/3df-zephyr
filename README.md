<h1 align="center">3df Zephyr - 3D Model to Printable Mesh Converter for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6366f1?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>3df Zephyr - 3D printing prep, mesh repair, model hollowing, STL export</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="3df Zephyr on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://craftloophill.github.io/3df-zephyr/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About 3df Zephyr

3df Zephyr is a Windows desktop application from 3Dflow that converts and prepares 3D model files for printing, with automated mesh repair, hollowing, and export to printable formats. It handles photogrammetry reconstructions and imported meshes in one workspace.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.5 GHz | 8-core 3.5 GHz or higher |
| RAM | 8 GB | 32 GB |
| GPU | OpenGL 4.3, 2 GB VRAM | OpenGL 4.3, 8 GB VRAM |
| Storage | 5 GB free | 20 GB SSD |
| Mesh input | Single mesh under 2M triangles | Multi-part scenes with textures |

## Recipes

### Recipe 1: Repair a broken mesh before printing

Fix holes and non-manifold edges on an imported model.

1. Open the model with File > Import Mesh.
2. Go to Tools > Mesh > Repair Mesh.
3. Enable Fill Holes and Remove Non-Manifold Edges, then click Apply.
4. Review the highlighted defects in the viewport and confirm.

**Gotcha:** Aggressive hole filling can bridge intentional gaps like eye sockets or thin lattice walls, so preview before committing.

### Recipe 2: Hollow a solid model to save material

Reduce resin or filament usage by carving an interior cavity.

1. Select the mesh in the Workspace panel.
2. Open Tools > Mesh > Hollowing.
3. Set the wall thickness (2 mm is a safe start) and click Compute.
4. Add drain holes using Tools > Mesh > Drill Holes on the lower face.

**Gotcha:** Thickness below 1.5 mm can create print failures on FDM, while very thick walls can trap uncured resin in SLA.

### Recipe 3: Export a model as STL for a slicer

Produce a print-ready STL from a finished scene.

1. Confirm the mesh is selected in the Workspace.
2. Choose File > Export > Export Mesh.
3. Pick STL as the format and enable Binary to reduce file size.
4. Set units to millimeters and click Export.

**Gotcha:** Zephyr scenes often carry scale in meters; an unadjusted STL may import into your slicer 1000 times too small.
​
### Recipe 4: Decimate a high-poly scan for printing

Bring a dense photogrammetry mesh down to a printable triangle count.

1. Select the dense mesh and open Tools > Mesh > Decimation.
2. Target a triangle count your slicer handles, for example 500k.
3. Enable Preserve Boundaries so edges stay clean.
4. Apply, then inspect silhouette detail in the viewport.
​
**Gotcha:** Decimating before repairing defects spreads existing holes and artifacts, so repair first.

### Recipe 5: Scale and orient a model to the print bed

Match the mesh to your printer volume and lay it flat.

1. Use Tools > Mesh > Transform to enter exact millimeter dimensions.
2. Click Align to Plane and pick the face that should sit on the bed.
3. Rotate on Z so the largest flat area faces down.
4. Export and check the bounding box against your bed size.
​
**Gotcha:** Non-uniform scaling distorts wall thickness set during hollowing, so re-check or redo hollowing after scaling.

### Recipe 6: Batch convert a folder of meshes

Convert multiple files to STL without opening each one.

1. Go to File > Batch Processing.
2. Add all source files and select STL as the output format.
3. Choose an output folder and enable the repair step.
4. Start the batch and review the log for failed files.

**Gotcha:** Batch repair uses default parameters, so models with fine gaps may need individual attention afterward.

## FAQ

### Does 3df Zephyr open OBJ, PLY, and FBX files, or only its own project format?

It imports common mesh formats including OBJ, PLY, STL, FBX, and 3DS, and saves native ZEP project files. Export targets are chosen in the Export Mesh dialog.

### Can I hollow a model without losing the original surface detail?

Yes. Hollowing works on a copy of the surface, and the outer shell keeps the original geometry. Set wall thickness carefully to preserve thin features.

### What does the repair tool do with non-manifold edges that it cannot fix automatically?

Unresolved edges stay highlighted in the viewport. You can delete the affected faces manually and fill the resulting hole with the hole-filling tool.

### Why does my exported STL look faceted compared to the viewport preview?

The viewport uses smooth shading while STL stores flat triangles. Increase mesh density via subdivision before export if the faceting matters for your print.

## Notes

3df Zephyr is a product of 3Dflow SRL. Windows is a trademark of Microsoft Corporation. File format names such as STL, OBJ, and PLY are referenced for compatibility only and belong to their respective owners.

<!-- m:13b1dcbaae -->
