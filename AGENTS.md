# Poster: notes for AI agents

One adjustable poster for Blender, with curling corners, ripples, folds and tape. `README.md` explains it to people. This file covers what you need to use or change it.

## Files

| File | What it is |
|---|---|
| `Poster.blend` | One adjustable object |
| `Poster - *.blend` | The ready-made ones, as plain meshes |
| `source/poster.py` | The node group. **This is the master** |
| `source/build.py` | The ready-made list, and rebuilds every `.blend` here |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Poster.blend", link=False) as (src, dst):
    dst.objects = ["Poster"]
poster = dst.objects[0]
bpy.context.scene.collection.objects.link(poster)

modifier = poster.modifiers["Poster"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Curl"]).value = 1.0
getattr(modifier.properties.inputs, ids["Fold lines"]).value = 0.8
poster.update_tag()
```

## What to rely on

- **Ready-made objects:** `Poster 610`, `Poster folded`, `Small print`.
- **Origin:** the middle, against the wall. The picture faces -Y.
- **The picture's map** runs from 0 to 1 across the sheet, so any image fits.
- **Material slots:** `Picture`, `Back`, `Tape strip`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1. `UVMap` runs from 0 to 1 on the sheet, not in metres.
- Units are metres.

## Known traps

- **Objects in the shared files sit in a row,** so set the location after appending.
- **On a rough wall,** move it out a millimetre or two.

## Change it

1. Edit `source/poster.py`, or `READY_MADE` in `source/build.py`. New settings go last.
2. Run `blender -b --factory-startup --python-exit-code 1 -P source/build.py`. It stops if any surface has gaps.
3. Render it from the side, to see the corners lift.
4. Keep object names, setting names and origins the same, because other models depend on them. If one has to change, make it a new major version.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
