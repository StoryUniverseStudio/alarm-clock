# Alarm clock: notes for AI agents

An adjustable plug-in clock radio with glowing digits for Blender. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Alarm clock.blend", link=False) as (src, dst):
    dst.objects = ["Alarm clock"]
piece = dst.objects[0]
bpy.context.scene.collection.objects.link(piece)

modifier = piece.modifiers["Alarm clock"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Hour"]).value = 22
getattr(modifier.properties.inputs, ids["Minute"]).value = 8
getattr(modifier.properties.inputs, ids["Radio"]).value = False
piece.update_tag()
```

## What to rely on

- **Origin:** the middle of the base, on the floor. The display faces -Y.
- **The cord leaves** at X = -0.3 x Width, Y = Depth / 2, Z = 0.15 x Height + 0.010, towards +Y.
- **Material slots:** `Case`, `Buttons`, `Trim`, `Window`, `Digits`, `Unlit`, `Print`, `Button print`, `Window print`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- **Faces:** about 40,000 at Hero, 17,000 at Standard and 4,300 at Background.
- **Background** has no printing or speaker slots, but still shows the right time.
- Units are metres.

## Known traps

- **The volume wheel sticks out** 4 mm past Width on the right, and the snooze bar 3 mm above Height.
- **The digits are linked, not copied.** `Alarm clock.blend` links to [Digit display](https://github.com/StoryUniverseStudio/digit-display), so keep that folder beside this one. A file that appends the clock gets the same link.
- **The front leans by moving points back,** at the end of the node group. Pieces made with `box` in front of the middle would be shaded wrongly, so use `plate` there.
- **The digits, lights and printing are flat,** so each preset has `"open": true`. Everything else is closed. Check that yourself after a change, because the build no longer does.
- **With 24 hour on, the PM light stays off.**

## Change it

The script is `alarm-clock/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Check 12:00, 0:00 and a one-digit hour, with and without the radio, and the smallest and largest sizes.
