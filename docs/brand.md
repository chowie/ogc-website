# Logo and colours

The church's logo is **P3** ("A1 with plum on the diagonal", concept round
5): a wide bell split by a white cross into four blocks, with the clapper
below. Top left is slate, top right and lower left are plum, and lower right
is terracotta. Chris chose it on 2026-12-07, and leadership approved
terracotta as the site's accent colour in place of coral (`#ff6a48`).

## Files

Everything is in `public/brand/`, so each file is also served from the site
(for example `/brand/ogc-logo.svg`).

| File | Use |
|---|---|
| `ogc-logo.svg` / `.png` | Full logo (bell + ONEIDA / GOSPEL CHURCH) on white or light backgrounds |
| `ogc-logo-on-dark.svg` / `.png` | Full logo on slate or other dark backgrounds (the site header and footer) |
| `ogc-logo-slate.svg` / `.png` | One colour, slate: single-colour printing on light material |
| `ogc-logo-white.svg` / `.png` | One colour, white: single-colour printing on dark material |
| `ogc-mark*.svg` / `.png` | The bell alone, in the same four versions. `ogc-mark.png` is the logo in the search-engine data |

Favicons are at the top of `public/`: `favicon.svg` (a slate tile with the
bell), `favicon.ico` (16, 32 and 48 px) and `apple-touch-icon.png` (180 px, square with no rounding, since
iOS rounds the corners itself).

How the files are built:
- All lettering is outlined, so no fonts are needed.
- Every cut-out is a real hole, so the one-colour files can go straight to a
  printer.
- The SVGs contain no live text, images or scripts.
- The PNGs have transparent backgrounds and are for screens and mockups
  only: 2400 px wide for the logo and 1024 px square for the mark.
- For print, use the SVGs.

The generator scripts and every concept round are not in this repo. They're
kept on Chris's machine in `~/Documents/projects/voneida/ogc-logo-source/`
(P3 is `round5/p3/`, built by `round5/source/gen5.py`, which recolours
round 3's A1 in `round3/a1/`).

## Colours

| Token | Hex | Use |
|---|---|---|
| `--slate` | `#3f4359` | The bell, header, dark sections |
| `--terracotta` | `#de7356` | Accent fills on light backgrounds; text on it is `--ink` (5.27:1) |
| `--terracotta-on-dark` | `#f0957a` | Accent fills on slate, as in the logo (4.30:1 on slate). Applied automatically to the header, footer, home hero, inner-page header band (`.page-head`) and `.section--slate` |
| `--terracotta-ink` | `#a94b32` | Accent text and links on light backgrounds (5.62:1 on white) |
| `--terracotta-light` | `#f2a088` | Accent text and links on dark backgrounds (4.71:1 on slate) |
| `--plum` | `#6a4e77` | Secondary brand colour; the logo's plum blocks on light backgrounds |
| (logo only) | `#c9b6d3` | Light plum: the logo's plum blocks on dark backgrounds |

The colours are tokens in `src/styles/global.css`. Use the tokens, not the
hex values.

## Rules

- Leave clear space around the logo of at least the clapper's width.
- Don't recolour, stretch or rearrange the blocks. Use the one-colour files
  when only one colour is available.
- On photos, use the on-dark or white version over a dark, even area.
