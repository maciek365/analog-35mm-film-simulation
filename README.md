# Analog 35mm Film Simulation

**Shoot digital. Get the colour, the grain and the mood of 35mm film.**

**No darktable? Try the looks on your phone, free: [analog35mm.com](https://analog35mm.com/)**

Free, open film simulation looks for photographers who love the analog feel. Warm Kodak Gold, soft Portra, green-cyan Superia, gritty Tri-X pushed to 3200, East German ORWO and faded 1970s prints. One click, real grain, no subscription.

![Kodak Tri-X 3200 on a street, original on the left](examples/tri-x-3200-street.jpg)

![Faded 70s Color on mountains, original on the left](examples/faded-70s-mountains.jpg)

More in [examples](examples/).

## Now also in your pocket: the free app

The film looks from this project power **[analog35mm.com](https://analog35mm.com/)**, a free web app that turns your phone into a film camera. Pick a film, take a photo (or choose one you already have) and a moment later you get a print with real grain and a white border, plus the strip of negatives. No account, no store, no subscription. Add it to your home screen and it works like any other app.

Start with **Kodak Tri-X pushed to 3200**, **Kodachrome 64** and **Fujifilm Superia 400**. More films are coming from this project.

| Gritty Tri-X 3200 | Warm Kodachrome 64 | Everyday Superia 400 |
|---|---|---|
| ![Tri-X 3200 in the app: a stormy mountain print and the strip of negatives](examples/app/app-3-tri-x.png) | ![Kodachrome 64 in the app: a sunny street print and the strip of negatives](examples/app/app-2-kodachrome.png) | ![Superia 400 in the app: a colourful old-town square print and the strip of negatives](examples/app/app-1-superia.png) |

**[Open the app](https://analog35mm.com/app/)** · **[Install it on your phone](https://analog35mm.com/app/#install)** · [Polski](https://analog35mm.com/pl/)

On a computer you can upload your own photos, or scan the QR code on [analog35mm.com](https://analog35mm.com/) to install the app on your phone.

## What you get

21 film looks, ready to use.

**Colour film**

| Film | Look |
|---|---|
| **Kodak Ektar 100** | very saturated, vivid colour, strong contrast, ultra-fine grain |
| **Kodak Gold 200** | warm golden tones, rich yellows and reds, punchy contrast |
| **Kodak Portra 400** | soft natural tones, gentle contrast, muted greens, warm skin |
| **Fuji Superia 400** | cool green-cyan shadows, punchy colour, crisp contrast |

**Black and white film**

| Film | Looks |
|---|---|
| **Kodak Tri-X** | 400, 800, 1600 and 3200 (a one, two and three stop push) |
| **Kodak T-Max** | 100, 400 and 3200 |
| **Ilford HP5 Plus** | 400 and 3200 (a three stop push) |
| **Foma Fomapan** | 100 and 400 |
| **ORWO** | NP20, NP27 and N74 plus |

**Retro prints**

| Look | Description |
|---|---|
| **Faded 70s Color** | warm yellow-orange cast, lifted matte blacks, muted colour |
| **Faded 80s Color** | magenta-warm highlights, teal shadows, softer saturation |
| **Faded Print** | black and white, lifted matte blacks, soft paper look |

Every look is built to feel like film, not like a filter: believable contrast, colour casts the way film does them, and grain that grows with the speed. Pushed Tri-X is hard and gritty. T-Max is smooth and clean. Portra is calm. Superia is a bit wild.

## Pick your tool

| Tool | Status | Where |
|---|---|---|
| **darktable** | ready, 21 styles | [`darktable/`](darktable/) |
| LUTs (`.cube`) | idea, not built yet | - |

More tools can land as their own folders next to `darktable/`.

## Quick start (darktable)

1. Download the `.dtstyle` files from [`darktable/styles/`](darktable/styles/).
2. In darktable open **lighttable**, expand **styles**, click **import...**, select the files and open them.
3. Open a RAW in **darkroom**, set exposure and white balance, then pick a style from the three-circles icon in the bottom bar.

Full guide, tips and the list of modules used: [darktable/README.md](darktable/README.md).

## Roadmap

Planned, not built yet. Ideas welcome:

- More colour stocks: Kodachrome-style slide, more Fuji colour negatives, cross-process
- CineStill-style halation, Polaroid and disposable-camera looks
- Matching `.cube` LUTs for other editors

## Honest notes

- These are **inspired looks**, tuned by eye. They are not measured profiles or exact copies of any film.
- Developed and tested on darktable 5.6.2 with Canon CR2 files on Windows. Other versions and cameras are untested. If something looks off on your camera, open an issue and mention your version.

## Contributing

Found a bug, have a film stock you want to see, or want to port the looks to another editor? Open an issue or a pull request.

## License

The styles and the documentation: [CC0 1.0](LICENSE) - public domain. Use, change and share freely, no attribution needed.

The photos in [`examples/`](examples) are **not** under CC0. They are by Maciek, all rights reserved (see [`examples/LICENSE.md`](examples/LICENSE.md)).

## Trademarks

Kodak, Kodachrome, Portra, Gold, Tri-X, T-Max, Fuji, Superia, Ilford, HP5, Foma, Fomapan, ORWO and other film names are trademarks of their respective owners. This project is not affiliated with, endorsed by or sponsored by them. The names are used only to describe the look that the styles aim for.
