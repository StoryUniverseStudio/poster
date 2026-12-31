# Poster

One adjustable poster for Blender, with curling corners, ripples, folds and tape.

![Three posters held up with tape: a sunset, hills and rings](images/preview.jpg)

- **Paper, not a flat card:** corners lift, damp makes it ripple, and folds leave lines
- **Held up with tape,** or nothing
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Poster.blend`, or append the **Poster** object to your scene. Select it and change the settings in its **Poster** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Picture** goes with [Poster art](https://github.com/StoryUniverseStudio/poster-art) or your own image, **Back** with [Modern paper](https://github.com/StoryUniverseStudio/modern-paper), and **Tape strip** with [Sticky tape](https://github.com/StoryUniverseStudio/sticky-tape).

It hangs against a wall. The origin is in its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Width | Side to side |
| Height | The height |
| Curl | Corners that lift off the wall |
| Waves | Damp makes paper ripple |
| Fold lines | From being sold folded up |
| Tape | Two strips at the top |
| Tape length | Of each strip |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Picture, Back, Tape strip | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "poster-610:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Poster 610 | 610 mm × 11 mm × 936 mm | 24 × 36 in |
| Poster folded | 610 mm × 33 mm × 936 mm | With fold lines |
| Small print | 280 mm × 15 mm × 383 mm | About 11 × 14 in |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

The big one is 24 × 36 inches, a common poster size. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Poster art](https://github.com/StoryUniverseStudio/poster-art), [Modern paper](https://github.com/StoryUniverseStudio/modern-paper) and [Sticky tape](https://github.com/StoryUniverseStudio/sticky-tape).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** at Background, the picture is no longer paler than at Hero. Hero and Standard are the same as before
- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
