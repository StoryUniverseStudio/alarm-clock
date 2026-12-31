# Alarm clock

An adjustable plug-in clock radio with glowing digits for Blender, of the kind sold from the 1980s to the 2000s.

![A black clock radio with red digits, a silver one with blue digits and a small white alarm clock with green digits](images/preview.jpg)

- **Shows any time you set,** in 12 or 24 hours, with PM and alarm lights
- **With or without a radio:** tuning knob, volume wheel and speaker slots
- **Any size,** with digits that always fit the window
- **Real parts:** a two-piece case, cut speaker slots, separate buttons and ribbed knobs
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

The digits come from [Digit display](https://github.com/StoryUniverseStudio/digit-display), which the adjustable file links to. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/alarm-clock
python3 asset-format/asset_tool.py fetch alarm-clock
```

1. **For an adjustable one,** open `Alarm clock.blend`, or append the **Alarm clock** object to your scene. Select it and change the settings in its **Alarm clock** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials. **Digits**, **Unlit** and **Window** go with [LED display](https://github.com/StoryUniverseStudio/led-display), and the rest with [Plastic](https://github.com/StoryUniverseStudio/plastic).

The base sits on the floor, and the display faces the front.

![The display and tuning knob](images/close-up.jpg)

Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Hour, Minute | The time, with the hour from 0 to 23. 13 shows 1 with the PM light on |
| 24 hour | Shows 13:00 instead |
| Alarm light, Display on | The lights. Animate Display on to make it flash |
| Width, Depth, Height | The size of the case |
| Digit height | Made smaller if the window is too small for it |
| Lean | How far the front tilts back |
| Radio | The tuning knob, volume wheel and speaker slots |
| Dial | Where the tuning knob is turned to |
| Labels | The printed words and numbers |
| Seed, Edge wear | Which rubbed edges it has, and how much |
| Case, Buttons, Trim, Window | Materials for the solid parts |
| Digits, Unlit | Materials for the lights, on and off |
| Print, Button print, Window print | Materials for the printing on the case, the buttons and the window |
| Detail | Hero, Standard or Background |

**There's no cord,** so that you can choose where it goes. [Power cord](https://github.com/StoryUniverseStudio/power-cord) can make one: use the Floor route, with Drop at 20.5 mm and Thickness at about 4.5 mm.

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "clock-radio:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Clock radio | 200 × 130 × 70 mm | 23 mm digits and a radio |
| Large clock radio | 230 × 130 × 70 mm | 30 mm digits and a radio |
| Small alarm clock | 150 × 90 × 60 mm | No radio |

## Where the design comes from

23 mm (0.9 in) red digits are common on clock radios. The rest of the shape and layout is an estimate from how they usually look, and it isn't a copy of any maker's clock.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files. The words use the font that comes with Blender.

The pictures use [LED display](https://github.com/StoryUniverseStudio/led-display), [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Power cord](https://github.com/StoryUniverseStudio/power-cord).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** at Background, flat faces now look flat, instead of catching the light as if they were curved. Hero and Standard are the same as before
- **1.1.0:** the digits now come from [Digit display](https://github.com/StoryUniverseStudio/digit-display), so that folder has to sit beside this one. The shape and settings are the same
- **1.0.1:** the common sizes can now be built as finished shapes. The build stopped before, because the digits and printing are flat. The Blender file is the same
- **1.0.0:** first version
