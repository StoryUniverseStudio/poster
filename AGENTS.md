# Poster: notes for AI agents

One adjustable poster for Blender, with curling corners, ripples, folds and tape. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Poster.blend` | One adjustable object |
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

- **Origin:** the middle, against the wall. The picture faces -Y.
- **The picture's map** runs from 0 to 1 across the sheet, so any image fits.
- **Material slots:** `Picture`, `Back`, `Tape strip`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1. `UVMap` runs from 0 to 1 on the sheet, not in metres.
- Units are metres.

## Known traps

- **On a rough wall,** move it out a millimetre or two.

## Change it

The script is `poster/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it from the side, to see the corners lift, at all three detail levels.
