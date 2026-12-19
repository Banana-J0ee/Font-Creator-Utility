# Console Combat Title Maker

A browser tool for making stylized, Kingdom Hearts–inspired game titles. Type your
text, pick a gothic/fantasy font and a metallic finish, tweak the glow and spacing,
and download a high-resolution PNG — transparent-ready for dropping onto mod menus
and promo art.

**Live site:** https://banana-j0ee.github.io/Font-Creator-Utility/

## Features

- **13 display fonts** ranging from sharp gothic to blackletter, medieval, and clean Roman.
- **4 metal finishes** — Silver Chrome, Royal Gold, Ice Blue, and Dark Mode — each with a
  layered gradient, dark outline, bevel highlight, and soft glow.
- **Crown mark** and **two-line stacking** toggles.
- **Size, glow, and letter-spacing** sliders for fine control.
- **Download backgrounds** — transparent, night sky, black, or white.
- Exports at **2560×1440** PNG.

## How it works

Everything runs in the browser. The title is drawn on an HTML `<canvas>`, so the
download is a real raster PNG — no server, no build step, no dependencies beyond the
fonts, which load from Google Fonts. Because of that, the page needs an internet
connection to display the fonts correctly.

## Running it

Just open `index.html` in any modern browser, or visit the live GitHub Pages link above.

## Deploying your own copy

1. Fork or clone this repo.
2. Keep the main file named `index.html` at the repo root.
3. In **Settings → Pages**, set the source to the `main` branch, `/ (root)` folder.
4. Wait a minute, then open `https://<your-username>.github.io/<repo-name>/`.

## Fonts & licensing

All fonts are free, open-license faces from [Google Fonts](https://fonts.google.com)
(Grenze Gotisch, Almendra Display, Metamorphous, Cinzel / Cinzel Decorative, Grenze,
New Rocker, Pirata One, UnifrakturMaguntia, Germania One, MedievalSharp, Eagle Lake,
Uncial Antiqua, Jost). They were chosen to *evoke* the look of fantasy game titles —
this is an original treatment, not the actual trademarked logo of any game.
