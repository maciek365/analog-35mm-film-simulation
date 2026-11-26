# darktable styles

21 film simulation styles for darktable. Standard modules only, no LUTs, no external files.

## Install

1. Download the `.dtstyle` files from `styles/color-film/`, `styles/bw-film/` and `styles/retro/`.
2. In darktable open **lighttable** and expand the **styles** panel on the right.
3. Click **import...**, select the files and open them. Repeat for each folder.
4. All styles appear in one folder, **Analog 35mm**, with the subfolders **Color Film**, **B&W Film** and **Retro**.

Updating from an earlier version? The styles used to sit in the top-level folders **Color Film**, **B&W Film** and **Retro**. Importing the new files adds them under **Analog 35mm**, so delete the old ones in the styles panel first (select them and click **delete**), otherwise you will see every style twice.

## Use

1. Open a RAW file in **darkroom** and do the basics first: exposure, white balance and your usual tone mapper.
2. Click the three-circles icon in the bottom bar and pick a style (hover for a live preview), or select images in lighttable and double-click a style.
3. Fine-tune afterwards. The knobs that matter most:
   - **sigmoid → contrast** for the overall punch,
   - **color balance rgb** for colour casts and saturation (colour styles),
   - **grain → strength** and **coarseness** for the film texture.

Tips:

- A style appends to the history instead of replacing everything. When you switch between styles, click the history entry just before the first style, then apply the new one. Compress the history stack when you are happy.
- The styles switch the tone mapper to **sigmoid** and turn off filmic rgb, AgX and base curve.
- Colour styles switch off the black-and-white conversion, so you can go from a B&W style to a colour one and back.
- Set white balance first. Colour casts in these styles sit on top of your white balance, so a wrong white balance shifts the whole look.

## Styles

**Color Film**

| Style | Look |
|---|---|
| Kodak Ektar 100 | very saturated, vivid colour, strong contrast, ultra-fine grain |
| Kodak Gold 200 | warm golden tones, rich yellows and reds, punchy contrast, visible grain |
| Kodak Portra 400 | soft natural tones, gentle contrast, muted greens, warm skin, fine grain |
| Fuji Superia 400 | cool green-cyan shadows, punchy colour, crisp contrast, visible grain |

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
| Ilford HP5 Plus 400 | classic wide-latitude tonality, softer than Tri-X, open shadows |
| Ilford HP5 Plus 3200 | pushed three stops, strong but forgiving contrast, open shadows, pronounced grain |
| Foma Fomapan 100 | soft, slightly flat classic tonality, gentle blacks, light grain |
| Foma Fomapan 400 | soft classic tonality, medium-coarse grain |
| ORWO NP20 | crisp, contrasty, fine grain |
| ORWO NP27 | gritty East German press look, firm contrast, coarse grain |
| ORWO N74 plus | modern, softer contrast, tighter grain |

**Retro**

| Style | Look |
|---|---|
| Faded 70s Color | 1970s colour print: warm yellow-orange cast, lifted matte blacks, soft contrast, muted colour, visible grain |
| Faded 80s Color | 1980s colour print: magenta-warm highlights, teal shadows, lifted blacks, softer saturation, visible grain |
| Faded Print | black and white 1970s print: lifted matte blacks, soft contrast, paper-white highlights, light grain |

## What is inside

- **Black and white styles:** **rgb primaries** and **monochrome** for the conversion, **color contrast**, **sigmoid** for the tone curve and **grain** for the texture. They differ in sigmoid contrast, black and white points and grain size and strength.
- **Colour styles:** **sigmoid** for the tone curve, **color balance rgb** for warm or cool casts in shadows, midtones and highlights plus saturation, and **grain**.

The black-and-white conversion is based on the Monochrome style from the Fujifilm styles by jssfr.de (CC0), with the tone curve and grain changed. The colour styles use the same style skeleton, with the colour grading rebuilt.

## Compatibility

Developed and tested on **darktable 5.6.2** with Canon CR2 RAW files on Windows. Other versions and cameras are untested. The styles need modules that exist in current darktable (sigmoid, color balance rgb, grain). On older versions you may see module version warnings.
