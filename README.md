<p align="center"><img src="images/hero.png" alt="BOUNCraft 2.3: overshoot, bounce back and presets for EffectCraft, in one click"></p>

# BOUNCraft

**Overshoot and bounce for [EffectCraft](https://github.com/storytold/effectcraft), in one click.**

Animate with two keyframes, select the layer, press **Bounce It**. BOUNCraft keeps the motion going
after the last keyframe, so it lands with life instead of just stopping.

<p align="center"><img src="images/demo.gif" alt="The same move with two keyframes only, with Overshoot and with Bounce Back" width="720"></p>

## What it does

- **Overshoot** swings past the keyframe and settles, like a pendulum.
- **Bounce Back** hits the keyframe and bounces, like a ball on the floor.
- Works on **Position**, **Scale**, **Rotation** or any property you select: effects, shapes, text, masks.
- **Presets** to start from: Subtle, Snappy, Rubbery, Heavy and more.

<p align="center"><img src="images/panel-simple.png" alt="The BOUNCraft panel" width="338"></p>

Open **Advanced** for a live preview of the curve, every value, your own presets, a single axis (X, Y
or Z), **Bake** into keyframes and **Remove**.

<p align="center"><img src="images/panel-advanced.png" alt="The BOUNCraft panel with Advanced open" width="340"></p>

# INSTALL

1. Download the zip from the [latest release](https://github.com/mechugo/BOUNCraft/releases/latest) and unzip it.
2. In EffectCraft, click **File > Scripts > Install ScriptUI Panel...** and pick `BOUNCraft.jsx`.
3. Restart EffectCraft and open **Window > BOUNCraft.jsx**.

**Manually:** copy `BOUNCraft.jsx` to `%APPDATA%\EffectCraft\Scripts\ScriptUI Panels\` (Windows) and restart.

## How to use

1. Animate a property with two keyframes.
2. Select the layer and choose the property, the type and a preset.
3. Press **Bounce It**.

To adjust it later, change the values in Effect Controls. Each property has its own effect, so Position
and Scale on the same layer can bounce differently.

<p align="center"><img src="images/controls.png" alt="Effect Controls with one effect for Position and one for Scale" width="340"></p>

**Values** in Advanced picks where they go: **One effect** per property, **Separate sliders**, or **In the
expression**, with nothing added to the layer. Exporting the project to another format? Pick one of the
last two first, or **Bake**.

## Credits

Made by Hugo Mec ([@hugoeditor_](https://x.com/hugoeditor_)). The bounce maths follow
[Dan Ebberts](https://www.motionscript.com)' expressions. Inspired by BOUNCr by pixelbot; written from
scratch, with no shared code.

Found a bug or have an idea? [Open an issue](https://github.com/mechugo/BOUNCraft/issues).

[MIT License](LICENSE)
