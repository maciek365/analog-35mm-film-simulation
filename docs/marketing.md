# Marketing copy

Ready-to-paste texts for the project. Update the numbers and film lists when styles are added. This file is internal notes and can be deleted before publishing.

## Positioning in one line

Free, open 35mm film simulation looks for photographers who shoot digital but love the analog feel.

What makes it different:

- **Free and open** (CC0), no subscription, no account.
- **Real grain and film-like colour**, not just a tint.
- **Built from standard modules**, so you can open a style and see how it works. No black boxes, no LUTs needed for darktable.
- **A wide range**: colour negative, black-and-white, pushed film and faded prints.

## Taglines (pick one)

1. Shoot digital. Get the colour, the grain and the mood of 35mm film.
2. Film looks for people who love film but shoot digital.
3. Grain you can feel. Colour that remembers film.
4. Your RAW files, developed like film.
5. One click from digital to analog.

## GitHub "About" (max about 350 characters)

> Free 35mm film simulation looks for darktable: Kodak Ektar, Gold, Portra, Fuji Superia, Tri-X (400 to 3200 push), T-Max, HP5, Fomapan, ORWO and faded 70s/80s prints. Real grain, film colour. Standard modules, no LUTs.

Shorter (about 160 characters):

> Free 35mm film simulation styles for darktable: colour and black-and-white film looks with real grain. Gold, Portra, Superia, Tri-X, HP5, ORWO and more.

**Topics:** `darktable`, `film-simulation`, `film-emulation`, `analog`, `35mm`, `retro`, `black-and-white`, `color-film`, `tri-x`, `portra`, `kodak`, `fujifilm`, `presets`, `photography`

## Elevator pitch (3 sentences)

Analog 35mm Film Simulation is a free collection of film looks for darktable. It turns clean digital RAW files into warm Kodak Gold, soft Portra, moody Superia or gritty pushed Tri-X, with real grain and believable contrast. Import the styles once and apply any look with a click, then tweak it with the standard darktable modules.

## Longer description (for a website or a release page)

Digital files are clean. Film is not, and that is the charm. Analog 35mm Film Simulation brings the things people love about film into darktable: colour that leans warm or cool the way real stocks do, blacks that are either deep or matte, and grain that grows with the speed of the film.

The collection covers colour negative (Kodak Ektar 100, Gold 200, Portra 400, Fuji Superia 400), classic black-and-white (Tri-X from 400 to a 3200 push, T-Max, HP5 Plus, Fomapan, ORWO) and faded 1970s and 1980s prints. Every style uses standard darktable modules, so you can see exactly what it does and adjust it for your own photos.

Free, public domain (CC0), no subscription. The looks are inspired by film and tuned by eye. They are starting points, not exact copies.

## Post templates

### pixls.us forum (darktable community)

Title: **Film simulation styles for darktable: Ektar, Gold 200, Portra 400, Superia 400, Tri-X push and more (free, CC0)**

> Hi all, I made a set of film simulation styles for darktable and released them under CC0.
>
> Colour: Kodak Ektar 100, Gold 200, Portra 400, Fuji Superia 400, plus faded 70s and 80s colour prints. Black and white: Tri-X 400/800/1600/3200 (pushed), T-Max, HP5 Plus, Fomapan, ORWO NP20/NP27/N74 plus, plus a faded B&W print.
>
> They use sigmoid, color balance rgb and grain (plus rgb primaries and monochrome for the B&W ones), no LUTs. The B&W conversion is based on the Fujifilm styles by jssfr.de.
>
> Tested on darktable 5.6.2 with Canon CR2 files only, so feedback from other cameras and versions would be very welcome. Repo: <link>

### Reddit (darktable and photography subs)

Check each subreddit's rules about self-promotion first, and do not post in subs that are strictly for real analog film.

Title: **I made free film simulation styles for darktable (Gold, Portra, Superia, Tri-X push, HP5...)**

> Free, CC0, standard darktable modules only. Before/after images in the repo. Feedback welcome, especially from people with other cameras. <link>

### Instagram or Mastodon caption

> Digital files, film feeling. 🎞️ Free film looks for darktable: Kodak Gold, Portra, Superia, Tri-X pushed to 3200 and more. Link in bio. #darktable #filmsimulation #analogvibes #35mm #kodak #trix #portra #filmlook

### Short post (X, Mastodon)

> New: free film simulation styles for darktable. Gold 200, Portra 400, Superia 400, Tri-X (400 to 3200 push), HP5, T-Max, Fomapan, ORWO. Real grain, CC0. <link>

## Release notes template

**vX.Y.Z - Title**

- Added: <new styles>
- Changed: <what changed in existing styles>
- Fixed: <fixes>
- Tested on: darktable <version>, <camera / RAW format>

First release (v0.1.0):

- 20 styles: 4 colour (Ektar 100, Gold 200, Portra 400, Superia 400), 13 black and white (Tri-X, T-Max, HP5, Fomapan, ORWO), 3 retro (Faded 70s Color, Faded 80s Color, Faded Print)
- Tested on darktable 5.6.2 with Canon CR2

## Wording rules

Do:

- Say "inspired by", "look of" and "film simulation". These are honest and match how the community talks.
- Say "free" and "CC0".
- Credit jssfr.de for the B&W conversion base.

Do not:

- Claim an exact match to a film, or say "official" or "profile". The looks are tuned by eye.
- Use brand logos or box art. Film names in text are fine, with the trademark notice in the README.
- Promise features that are not built yet. Put them under "Roadmap" and mark them "planned".

## Search keywords

film simulation, film emulation, film look, film recipes, analog, 35mm, retro, vintage film, darktable styles, darktable presets, Kodak Gold 200, Portra 400, Superia 400, Tri-X, HP5, T-Max, Fomapan, ORWO, grain.

## FAQ snippets

**Do I need darktable?** Yes, the styles are `.dtstyle` files for darktable. LUTs for other editors are on the roadmap.

**Does it work on JPEG?** The styles are tuned and tested on RAW files after exposure and white balance. JPEG is untested, and the look may be stronger and less predictable.

**Are these exact copies of the films?** No. They are inspired looks tuned by eye. Use them as starting points.

**Can I use them commercially?** Yes. They are CC0 (public domain).

**Why does my colour look different from the screenshots?** White balance sets the base. The styles add colour casts on top of it, so set a neutral white balance first.

## Roadmap wording (future-proof)

Use the same pattern each time:

> Planned: <feature>. Not built yet, ideas welcome.

When something ships, move it from "Roadmap" to "What you get" and add it to the release notes. Keep the counts ("17 styles") in the README, the About text and these notes in sync.
