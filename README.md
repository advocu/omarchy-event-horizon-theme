# Event Horizon — Omarchy Theme

A warm dark-black static theme for Omarchy 4.6+, built around real astronomical observations of black holes and supermassive black hole systems.

![Event Horizon preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/advocu/omarchy-event-horizon-theme
```

Once the theme is listed in the Omarchy theme marketplace, you can also install it by name with `omarchy theme install event-horizon-advocu` (the registry lists it as `event-horizon-advocu` because another theme already uses the name `event-horizon`). Installing from the GitHub URL above puts the theme in `event-horizon` (the repo name without the `omarchy-` prefix and `-theme` suffix); installing by marketplace name puts it in `event-horizon-advocu`. Switch to it later with `omarchy theme set event-horizon` or `omarchy theme set event-horizon-advocu`, whichever matches the folder it installed into, or Super + Ctrl + T. Cycle the five backgrounds with `omarchy theme bg next` or Super + Ctrl + W.

Event Horizon is a **static-only** theme: it ships `colors.toml` and five 4K static wallpapers in `backgrounds/`. Omarchy generates the shell, terminals, editors, btop, Chromium, Qt, and keyboard colours automatically from `colors.toml`.

## Palette

Pure `#000000` event-horizon void, subtle warm obsidian panel steps, parchment-silver foregrounds, and a restrained photon-ring amber accent.

| Role | Hex | Notes |
| --- | --- | --- |
| background | `#000000` | pure black void |
| dark_background | `#090807` | warm obsidian step |
| lighter_background | `#13110f` | warm charcoal panel |
| selection | `#2e2721` | warm smoked-umber highlight |
| foreground | `#e8e2d9` | parchment-white primary text |
| light_foreground | `#c4bcb1` | warm silver secondary text |
| muted | `#8f857b` | warm stone comments & hints |
| accent | `#d99b52` | event-horizon amber |
| red | `#d4847a` | muted ember rose |
| orange | `#d99b52` | photon-ring amber |
| yellow | `#dec082` | warm pale gold |
| green | `#9cb893` | muted warm sage |
| cyan | `#8eb5b0` | muted warm teal-slate |
| blue | `#91a6bd` | relativistic-jet steel blue |
| magenta | `#b89cb8` | muted dusty plum |
| brown | `#a68568` | warm umber |

## Wallpapers

All five wallpapers are 3840×2160 progressive JPEGs made from real telescope observations (zero artist impressions, zero CGI, zero simulations), each carrying a subtle 50%-opacity bottom-left label.

| Wallpaper | Observation | Credit |
| --- | --- | --- |
| `1-m87-star.jpg` (default) | First direct image of Messier 87* (Event Horizon Telescope, 2019) | EHT Collaboration |
| `2-sagittarius-a-star.jpg` | First direct image of Sagittarius A* (Event Horizon Telescope, 2022) | EHT Collaboration |
| `3-sagittarius-a-star-polarised.jpg` | Sagittarius A* magnetic fields in polarised light (EHT, 2024) | EHT Collaboration |
| `4-m87-jet.jpg` | Messier 87's 3,000-light-year relativistic jet (Hubble, 2024) | NASA, ESA, A. Lessing (Stanford University), E. Baltz (Stanford University), M. Shara (AMNH), J. DePasquale (STScI) |
| `5-centaurus-a-jets.jpg` | Centaurus A active black hole lobes & jets (ESO/APEX/Chandra) | ESO/WFI (Optical); MPIfR/ESO/APEX/A.Weiss et al. (Submillimetre); NASA/CXC/CfA/R.Kraft et al. (X-ray) |

Full archive URLs, master resolutions, and licences are recorded in [CREDITS.md](CREDITS.md).

## Licences

The theme files (`colors.toml`, documentation) are under the MIT License — see [LICENSE](LICENSE). The five astronomical wallpapers are **not** relicensed by the MIT License; they remain under **Creative Commons Attribution 4.0 International (CC BY 4.0)** with the official credits above.
