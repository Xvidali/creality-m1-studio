# Creality M1 & R1 Master Studio Pro

🌍 English · [Español](README.es.md)

A free web app, built with the help of Claude (AI), for planning filament spools with the **Creality M1** extruder and the **Creality R1** shredder. It works out how much virgin material, regrind and colourant to put in the hopper to get the colour and weight you want, and gives you the settings to print with that filament.

**Open the app:** https://xvidali.github.io/creality-m1-studio/

It runs in the browser on your computer or phone, can be installed as an app and keeps working offline.

**Available in 5 languages:** English, Español, Català, Français and Deutsch. Switch from the menu in the top-right corner.

![Blending and colour tab](docs/en/1-mix-and-colour.png)

## What it does

### Blending and colour
- Choose the polymer (PLA, PLA-CF, PETG, ABS or TPU), the spool weight, the purge amount and the percentage of R1 regrind.
- Get the exact grams of **virgin pellets**, **R1 regrind** and **masterbatch** (colourant).
- The colourant is split into cyan, magenta, yellow, black and white to reach your target colour, taking into account the colour already in the recycled scrap.
- A bar shows how much of each material goes into the hopper, and the app takes on the colour of the spool you are making.
- Warns you when the scrap colour is too strong to reach the target colour.

### Tolerance simulator
- Estimates the filament diameter range based on the percentage of regrind.
- Suggests a **flow ratio** for Bambu Studio, OrcaSlicer or PrusaSlicer, plus nozzle and bed temperatures and the nozzle type.
- Copy the values, or a full filament profile, with one click.

![Tolerance simulator](docs/en/2-simulator.png)

### Exotic compounds
- Calculates how much additive to add: coffee, flowers, wood, carbon fibre, glow-in-the-dark powder, glitter or foaming agent.
- Shows the nozzle you need and how much wear it causes on the M1 screw.

![Exotic compounds](docs/en/3-exotics.png)

### Production and costs
- Estimates extrusion time and finish time.
- Includes a countdown timer with a sound alarm.
- Calculates the cost of each spool and how much you save compared with buying it.

![Production and costs](docs/en/4-production.png)

### Recipes and labels
- Save your blends as recipes, load them again, and export or import them as JSON.
- Create a **printable spool label** with a **QR code** your phone can scan. It holds the material, temperature, flow ratio and batch.

![Spool label with QR code](docs/en/5-label-qr.png)

## Other features
- Light and dark mode.
- Installable as an app (PWA) and works offline.
- No sign-up: recipes and settings are stored only in your browser.

## Files

| File | What it is for |
|---|---|
| `index.html` | The whole app: design, calculations and texts |
| `sw.js` | Lets the app work offline |
| `manifest.json` | Details needed to install it as an app |
| `fonts/` | Barlow typeface (SIL Open Font License) |
| `icon-192.png`, `icon-512.png` | App icons |
| `docs/` | Screenshots for this page |

QR codes are generated with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT licence), bundled inside `index.html`.

## Feedback

Suggestions for changes or new features are very welcome. If you find a bug or a result that doesn't add up, please [open an issue](https://github.com/Xvidali/creality-m1-studio/issues) and I'll fix it.

## Disclaimer

Results are estimates and have not yet been checked against real extrusions. Always run a small test before extruding a full spool, especially with additives or a high share of recycled material.

## Author

Xavier Vidal Iruela. I came up with the idea, decided what it should calculate and tested it; most of the code was written with Claude (AI). I'm not a professional developer, but I'll keep maintaining and improving it.
