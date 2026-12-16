English | [Русский](README.ru.md)

# Lightroom Film Lab

Film-emulation presets for **Adobe Lightroom Classic**, calibrated from real scans of a
ColorChecker Digital SG chart: 21 Kodak and Fuji colour stocks, 15 B+W stocks in two
exposure variants, plus separate tone and grain layers.

The presets are not made by eye: the colour of every stock was recovered from the 140
patches of a chart scanned on Noritsu and Frontier lab scanners, and matched against the
nominal X-Rite values. This repository distributes the ready-to-use preset package only;
the calibration tables and scans are not published.

## Quick start

1. Download [`dist/Film-Lab-Presets-v1.zip`](dist/Film-Lab-Presets-v1.zip) and unzip it.
2. Copy the folders `01 Base - *`, `02 Curve`, `03 Grain` to
   `%APPDATA%\Adobe\CameraRaw\Settings`.
3. Restart Lightroom Classic. The presets appear in the **Presets** panel under their groups.

Apply one layer 01 preset per frame and, optionally, one preset from `02 Curve` and one
from `03 Grain`. The numbers in the names set the order of application and the order of the
groups in the panel.

## Layer scheme

| Layer | What it does | Count |
|---|---|---|
| `01 Base - Kodak` / `01 Base - Fuji` | colour only: HSL / colour mixer tuned to the stock | 11 + 10 |
| `01 Base - B+W` | B&W conversion + grey mixer + the stock's own mild tone | 30 |
| `02 Curve` | tone by shooting conditions: `1 Standard Film`, `2 Harsh Sun`, `3 Overcast/Flat`, `4 Faded/Underexposed` | 4 |
| `03 Grain` | grain and noise reduction | 3 |

The split into layers is deliberate. Colour layer 01 does not touch exposure, white
balance, contrast or the curve: attempts to bake the measured tone curve into it lifted the
highlights on real files, so tone lives in layer 02, which you can skip or replace. Layer 02
replaces the whole tone curve, so only one of its variants is applied per frame.

## What is in the repository

- `dist/Film-Lab-Presets-v1.zip`: the ready-to-use set of 58 presets with a README and a
  manifest.
- `dist/Film-Lab-Presets-v1/`: the same package unpacked: 58 XMP presets in five folders,
  `README.txt` / `README.ru.txt`, `MANIFEST.csv` and `LICENSE.txt`.
- `README.md` / `README.ru.md` and `LICENSE`.

Nothing else is published: the calibration tables (measured patches, white balance gains,
fitted models, tone references), the scripts, the decision log, chart crops and the lab PDF
scans stay out of this repository.

## Accuracy and limits

- dE00 on colour patches after the fit: **5.1-8.5**. Lightroom's HSL model saturates at
  about 7, so a target of <= 5 is out of reach in this format.
- The camera side is taken as the nominal X-Rite values, not from a real R8 frame: there
  are no Digital SG shots on the R8 in the library.
- Not modelled: Kodak Ektachrome Cross Processed (the cross-process cast is erased by white
  balance normalisation), Fuji Natura 1600 and NHG II 800 (the chart detector failed).
- Slider scales (hue 100 ~ 30 deg, saturation 100 ~ 100 % chroma, B&W mixer 100 ~ 50 L\*)
  are accepted conventions and have not been verified empirically.
- B&W tone is modelled as linear (slope <= 1, black lift <= 24, white restored only in the
  last 6 %), so a preset can never add contrast.

## License

Everything in this repository - the presets, the documentation and the built package - is
licensed under the [MIT License](LICENSE): free to use, share and modify, including
commercially, as long as the copyright and permission notice are kept.

Not covered: the calibration tables and the laboratory scans used as input (not published
here).

All film names, trademarks, and registered trademarks (including Kodak, Fujifilm, Ilford,
ColorChecker, Noritsu, Frontier, and Adobe Lightroom) are the property of their respective
owners. This project is not affiliated with or endorsed by them.
