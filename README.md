# Analog 35mm Film Simulation

**Shoot digital. Get the blacks, the grain and the mood of 35mm film.**

Free, open film simulation looks for photographers who love the analog feel: gritty Tri-X pushed to 3200, clean T-Max, soft Fomapan, East German ORWO and faded 1970s prints. One click, real grain, no subscription.

<!-- TODO: add before / after images here (landscape or street, no portraits without consent) -->

## What you get

Black-and-white film stocks, ready to use, plus retro prints:

| Film | Looks |
|---|---|
| **Kodak Tri-X** | 400, 800, 1600 and 3200 (a one, two and three stop push) |
| **Kodak T-Max** | 100, 400 and 3200 |
| **Ilford HP5 Plus** | 400 |
| **Foma Fomapan** | 100 and 400 |
| **ORWO** | NP20, NP27 and N74 plus |
| **Retro print** | Faded Print (lifted matte blacks, soft 70s paper look) |

Every look is built to feel like film, not like a filter: deep or matte blacks, believable contrast and grain that grows with the push. Pushed Tri-X is hard and gritty. T-Max is smooth and clean. Fomapan is soft and a bit flat, the way it should be.

## Pick your tool

| Tool | Status | Where |
|---|---|---|
| **darktable** | ready, 14 styles | [`darktable/`](darktable/) |
| LUTs (`.cube`) | idea, not built yet | - |

More tools can land as their own folders next to `darktable/`.

## Quick start (darktable)

1. Download the `.dtstyle` files from [`darktable/styles/`](darktable/styles/).
2. In darktable open **lighttable**, expand **styles**, click **import...**, select the files and open them.
3. Open a RAW in **darkroom**, set exposure and white balance, then pick a style from the three-circles icon in the bottom bar.

Full guide, tips and the list of modules used: [darktable/README.md](darktable/README.md).

## Roadmap

Planned, not built yet. Ideas welcome:

- Colour film: Kodak Gold 200, Portra 400, Fuji Superia 400, faded 70s and 80s colour
- CineStill-style halation, Polaroid and disposable-camera looks
- Matching `.cube` LUTs for other editors

## Honest notes

- These are **inspired looks**, tuned by eye. They are not measured profiles or exact copies of any film.
- Developed and tested on darktable 5.6.2 with Canon CR2 files on Windows. Other versions and cameras are untested. If something looks off on your camera, open an issue and mention your version.

## Contributing

Found a bug, have a film stock you want to see, or want to port the looks to another editor? Open an issue or a pull request.

## License

[CC0 1.0](LICENSE) - public domain. Use, change and share freely, no attribution needed.

## Trademarks

Kodak, Tri-X, T-Max, Ilford, HP5, Foma, Fomapan, ORWO and other film names are trademarks of their respective owners. This project is not affiliated with, endorsed by or sponsored by them. The names are used only to describe the look that the styles aim for.
