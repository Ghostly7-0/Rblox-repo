# Launch Yourself for Eggs: Roblox asset IDs

Models are authored in Blender at **1 Blender unit = 1 stud**, exported as GLB, uploaded with Open Cloud, then inserted and fixed in Studio.

| Model | Roblox asset ID | Files in `meshes/` | Tris | Size (studs) |
|---|---|---|---|---|
| Cannon | 130716464914792 | cannon.glb, cannon.blend | 176 | 12.1 x 15.9 x 17.6 (authored at 1 m = 3.57 studs, so the placed copy was scaled up) |
| Sit-up bench | 113815291110574 | sit_up_bench.glb, sit_up_bench.blend | 176 | 4.7 x 4.75 x 11.3 |
| Paraglider shop | 97427678751870 | paraglider_shop.glb, paraglider_shop.blend | 264 | 9.6 x 10.37 x 7.79 |

## Import notes
- The importer drops flat material colors: set each MeshPart.Color by part name after inserting.
- The importer leaves parts unanchored: anchor everything.
- Orientation is not consistent between imports. Measure before rotating (front should end up at -Z).
- Authoring at stud scale means no scale fix is needed.
