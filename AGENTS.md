# BOUNCraft — rules for agents and contributors

BOUNCraft is a ScriptUI panel for [EffectCraft](https://github.com/storytold/effectcraft) that adds
Overshoot and Bounce Back expressions. Made by Hugo Mec ([@hugoeditor_](https://x.com/hugoeditor_))
for the EffectCraft community.

## What's here

| Path | What |
|---|---|
| `BOUNCraft.jsx` | The panel. One self-contained file: the logo PNG is embedded in it. |
| `tools/zip-README.txt` | The `README.txt` that goes in the release zip. |
| `images/` | README images. |

One version is current (2.3 today). Older ones live only in their releases.

## Rules

1. **Never name the commercial motion graphics app BOUNCr was made for, or its maker**, in issues, pull
   requests, release notes, the README or code comments. Say "the original BOUNCr script" or "the
   other app" instead.
2. **Never rename the controls.** The expressions find them by name, so renaming breaks layers already
   bounced:
   - Since 2.3 each bounced property has one effect, `<property> - Overshoot` or
     `<property> - Bounce Back`: a Slider Control holding every value (`Amplitude`, `Frequency`,
     `Decay`, `Floor`, or `Elasticity`, `Gravity`, `Max Bounces`). The app only makes it from an inline
     preset (`app.run("anim.applyPreset")`), which isn't an advertised feature, so `addGroup` checks the
     result and falls back to the separate controls below. Export to other formats keeps only the
     effect's first value: that's what **Separate sliders** is for.
   - 2.2, and **Separate sliders**, have one Slider / Checkbox Control per value, `<property> - <value>`:
     `Scale - Amplitude`, `Scale - Frequency`, `Scale - Decay`, `Scale - Floor` (only when it's on),
     or `Elasticity`, `Gravity` and `Max Bounces` for Bounce Back.
   - 2.0 and 2.1 had one set per layer (`Overshoot - On`, `Overshoot - Amplitude`, `Bounce - On`,
     `Bounce - Elasticity`...). The script must keep reading them.
   - The first line of every expression, `// BOUNCraft - Overshoot` or `// BOUNCraft - Bounce Back`,
     and the `// Change the values here:` line: Bake, Remove and From Layer rely on them.
   - Cleaning up removes only effects that the replaced expressions read (or a whole `<property> -
     Overshoot` / `- Bounce Back` effect) and that no expression on the layer reads any more: shapes,
     text and masks too. People have controls called `Wiggle - Frequency`: never delete by ending alone.
3. **No plug-in.** 2.0 shipped an optional effect plug-in (ids `com.hugomec.bouncraft.overshoot` /
   `com.hugomec.bouncraft.bounce`); it confused people and was dropped in 2.1. The script no longer
   adds those effects, but keep the code that reads them, so layers made with the plug-in still work
   with From Layer, Bake and Remove. Don't bring the plug-in back.
4. **Simple first.** The panel opens with Property, Type, Preset and Bounce It only; everything else sits
   behind **Advanced**. New options go in Advanced.
5. **English only**: the panel, the README, the release notes and the zip's `README.txt`.
6. **Keep the README short.** Simple words, few lines, something people actually read. The
   **INSTALL** section is text only, under a big heading, so it's easy to find while scrolling.
7. **Written from scratch.** BOUNCraft shares no code with BOUNCr. The bounce maths follow Dan
   Ebberts' public inertial bounce and bounce-back expressions (credited in the README). Don't copy
   code, images or text from BOUNCr.
8. **Test in EffectCraft before a release**, on a real comp: the simple panel and Advanced; Overshoot
   and Bounce Back on Position (also one axis), Scale, Rotation and Selected; presets (built-in,
   Save, Del); From Layer; Bake; Remove; the panel docked and floating. Say what you tested and what
   you couldn't.
9. **Images are PNG at full quality.** No JPEG, no re-encoded pastes. They must match the current
   version of the panel.
10. **Commits are Hugo's.** Author `Hugo Mec` with his GitHub noreply address, and no
    `Co-Authored-By` or other agent lines in commit messages or pull requests.
11. **Ask before publishing** a release, deleting a release or tag, or changing the repository's
    settings.

## How to

**Check the script.** No build is needed to run it. A quick syntax check:
`node -e "new Function(require('fs').readFileSync('BOUNCraft.jsx','utf8'))"`.
Then install it in EffectCraft (**File > Scripts > Install ScriptUI Panel...**) or run it as a
floating window (**File > Scripts > Run Script File...**). A docked panel only reloads the file when
EffectCraft restarts.

**EffectCraft quirks the script relies on.**
- `alert()` only prints to the console: messages go to the panel's status line.
- An image control needs an explicit `preferredSize`.
- A docked panel takes its dock's size, even when that's too small: the end is cut off, with no scroll
  bars, unless the script makes the panel bigger in `onResize` (see `relayout`).
- Static text never wraps: `wrap` breaks the status line.
- `prompt()` returns its default: name things with an edit text in the panel instead.
- Arrow characters render tiny in the UI font: the Advanced arrow is drawn in the button's `onDraw`.
- A hidden control (`visible = false`) takes no room after `layout.layout(true)`.

**Change the version.** Update `VERSION` and the header comment in `BOUNCraft.jsx`, `tools/zip-README.txt`,
and the logo embedded in the script (`LOGO_PNG`, a 360 x 59 PNG). The logo uses Eurostile MN Extended
Bold and Eurostile (commercial, so not in this repository) with the version in JetBrains Mono.

**Make a release.** Tag `vX.Y` on `main`. Attach one file, `BOUNCraft-X.Y.zip`, holding
`BOUNCraft.jsx` and `README.txt` (from `tools/zip-README.txt`, with the version updated) at the top
level of the zip. Script sites list BOUNCraft with the steps "download the ZIP, unzip it, install it
from the Scripts menu, open it", so the zip must stay that simple.

Release notes: what's new in a few lines, then always a **HOW TO INSTALL** section (the same steps as
the README's INSTALL).
