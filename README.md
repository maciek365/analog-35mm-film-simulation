# Tri-X Reportage for darktable

Four darktable styles for the black-and-white reportage look of **Kodak Tri-X 400**, from box speed up to the hard, gritty push at **3200**.

Tri-X is the classic photojournalist film: deep blacks, punchy midtones and grain you can feel. Pushed film is a different animal - more contrast, crushed shadows, coarser grain. These styles give you that range as one-click starting points.

| Style | Look | Sigmoid contrast | Grain (ISO / strength) |
|---|---|---|---|
| **Tri-X 400** | box speed, moderate contrast, fine grain | 1.45 | 400 / 25 |
| **Tri-X 800** | pushed one stop, firmer contrast | 1.58 | 800 / 30 |
| **Tri-X 1600** | pushed two stops, strong contrast | 1.70 | 1600 / 35 |
| **Tri-X 3200** | pushed three stops, hard contrast, deep blacks, coarse grain | 2.00 | 3200 / 50 |

These are inspired by the look of the film, not measured profiles or exact reproductions. The 3200 style was tuned by eye against pushed Tri-X scans (400 rated at 3200, HC-110).

## Install

1. Download the four `.dtstyle` files from `styles/`.
2. In darktable open **lighttable** and expand the **styles** panel on the right.
3. Click **import...**, select all four files and open them.
4. The styles appear in a folder called **Tri-X Reportage**.

## Use

1. Open a RAW file in **darkroom** and do the basics first: exposure, white balance and your usual tone mapper.
2. Click the three-circles icon in the bottom bar and pick a style (hover for a live preview), or select images in lighttable and double-click a style.
3. Fine-tune afterwards. The two knobs that matter most:
   - **sigmoid → contrast** for the overall punch,
   - **grain → strength** and **coarseness** for the film texture.

Tips:

- A style appends to the history instead of replacing everything. When you switch between styles, click the history entry just before the first style, then apply the new one. Compress the history stack when you are happy.
- The styles switch the tone mapper to **sigmoid** and turn off filmic rgb, AgX and base curve.
- The **grain** module is not part of other style packs. If you switch to a colour style afterwards, turn grain off by hand.

## What is inside

Each style uses only standard darktable modules, no LUTs and no external files: **rgb primaries** and **monochrome** for the black-and-white conversion, **color contrast**, **sigmoid** for the tone curve and **grain** for the texture.

The black-and-white conversion is based on the Monochrome style from the Fujifilm styles by jssfr.de (CC0), with the tone curve and grain changed.

## Compatibility

Developed and tested on **darktable 5.6.2** with Canon CR2 RAW files on Windows. Other versions and cameras are untested. The styles need modules that exist in current darktable (sigmoid, rgb primaries, grain). On older versions you may see module version warnings.

If something looks wrong on your camera, please open an issue and mention your darktable version.

## License

[CC0 1.0](LICENSE) - public domain. Use, change and share freely, no attribution needed.

## Trademarks

Kodak and Tri-X are trademarks of their respective owners. This project is not affiliated with, endorsed by or sponsored by them. The names are used only to describe the look that the styles aim for.
