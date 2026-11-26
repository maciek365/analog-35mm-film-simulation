# Film Reportage styles for darktable

Black-and-white **reportage film looks** for darktable: Kodak Tri-X from box speed up to a hard 3200 push, T-Max, Ilford HP5 Plus, Fomapan, ORWO and a faded 1970s print.

Reportage film is about deep blacks, punchy midtones and grain you can feel. Pushed film is a different animal - more contrast, crushed shadows, coarser grain. These styles give you that range as one-click starting points. Standard darktable modules only, no LUTs, no external files.

## Styles

All styles are **inspired looks**, not measured profiles or exact reproductions. They were tuned by eye, so treat them as starting points and adjust to taste.

**B&W Film**

| Style | Look |
|---|---|
| Kodak Tri-X 400 | box speed, moderate contrast, fine grain |
| Kodak Tri-X 800 | pushed one stop, firmer contrast |
| Kodak Tri-X 1600 | pushed two stops, strong contrast |
| Kodak Tri-X 3200 | pushed three stops, hard contrast, deep blacks, coarse grain |
| Kodak T-Max 100 | very fine grain, clean sharp tonality |
| Kodak T-Max 400 | fine grain for its speed, crisp tonality |
| Kodak T-Max 3200 | strong contrast, smoother grain than pushed Tri-X, slightly open shadows |
| Ilford HP5 Plus 400 | classic wide-latitude reportage tonality, softer than Tri-X, open shadows |
| Foma Fomapan 100 | soft, slightly flat classic tonality, gentle blacks, light grain |
| Foma Fomapan 400 | soft classic tonality, medium-coarse grain |
| ORWO NP20 | crisp, contrasty, fine grain |
| ORWO NP27 | gritty East German press look, firm contrast, coarse grain |
| ORWO N74 plus | modern, softer contrast, tighter grain |

**Retro**

| Style | Look |
|---|---|
| Faded Print | 1970s print look: lifted matte blacks, soft contrast, paper-white highlights, light grain |

## Install

1. Download the `.dtstyle` files from `styles/` (the folders `bw-film` and `retro`).
2. In darktable open **lighttable** and expand the **styles** panel on the right.
3. Click **import...**, select the files and open them. Repeat for each folder.
4. The styles appear in the folders **B&W Film** and **Retro**.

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

Each style uses standard darktable modules: **rgb primaries** and **monochrome** for the black-and-white conversion, **color contrast**, **sigmoid** for the tone curve and **grain** for the texture. The styles differ in sigmoid contrast, black and white points and grain size and strength.

The black-and-white conversion is based on the Monochrome style from the Fujifilm styles by jssfr.de (CC0), with the tone curve and grain changed.

## Compatibility

Developed and tested on **darktable 5.6.2** with Canon CR2 RAW files on Windows. Other versions and cameras are untested. The styles need modules that exist in current darktable (sigmoid, rgb primaries, grain). On older versions you may see module version warnings.

If something looks wrong on your camera, please open an issue and mention your darktable version.

## License

[CC0 1.0](LICENSE) - public domain. Use, change and share freely, no attribution needed.

## Trademarks

Kodak, Tri-X, T-Max, Ilford, HP5, Foma, Fomapan, ORWO and other film names are trademarks of their respective owners. This project is not affiliated with, endorsed by or sponsored by them. The names are used only to describe the look that the styles aim for.
