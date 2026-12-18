English | [Русский](README.ru.md)

# Lightroom Film Lab

Film-emulation presets for **Adobe Lightroom Classic**, calibrated from real scans of a
ColorChecker Digital SG chart: 21 Kodak and Fuji colour stocks, 15 B+W stocks in two
exposure variants, plus separate tone and grain layers. A second, independent branch
(`001` / `002` / `003`) builds 12 B+W and 8 colour stocks from the manufacturers' public
datasheets instead of scans. The package also keeps 14 earlier one-click looks made before
the calibration (`Film Lab` and `User Films`).

The calibrated presets are not made by eye: the colour of every stock was recovered from
the 140 patches of a chart scanned on Noritsu and Frontier lab scanners, and matched against
the nominal X-Rite values. The 14 legacy looks were made earlier and are kept as-is. This
repository distributes the ready-to-use preset package only; the calibration tables and
scans are not published.

## Quick start

1. Download [`dist/Film-Lab-Presets-v1.zip`](dist/Film-Lab-Presets-v1.zip) and unzip it.
2. Copy the folders `01 Base - *`, `02 Curve`, `03 Grain` (and, for the datasheet branch,
   `001 Base - *`, `002 Curve`, `003 Grain`; for the legacy looks, `Film Lab` and
   `User Films`) to `%APPDATA%\Adobe\CameraRaw\Settings`.
3. Restart Lightroom Classic. The presets appear in the **Presets** panel under their groups.

Apply one layer 01 preset per frame and, optionally, one preset from `02 Curve` and one
from `03 Grain`. The numbers in the names set the order of application and the order of the
groups in the panel. Do not mix the two branches on one frame: take either the `01`-`03`
stack or the `001`-`003` stack.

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

### Datasheet branch

Built from the public datasheets of Kodak, Fujifilm and Ilford: spectral sensitivity, H&D
curves, granularity and, for slide films, the dye spectra. No lab scans are involved.

| Layer | What it does | Count |
|---|---|---|
| `001 Base - Kodak`, `001 Base - Fuji` | colour mixer (HSL) only, computed from the datasheet. Portra 160/400/800, Ektar, Ultra Max 400, Ektachrome E100, Provia 100F, Velvia 50 | 8 |
| `001 Base - B+W` | grey mixer from the spectral sensitivity + tone from base fog and shoulder shape. Acros II, Delta 100/400/3200, FP4+, HP5+, Ortho, PANF, T-Max 100/400/P3200, Tri-X | 12 |
| `002 Curve` | average H&D shape by development level: `1 Underdeveloped`, `2 Normal`, `3 Extended`, `4 Pushed` | 4 |
| `003 Grain` | grain scaled from datasheet RMS granularity: `1 Fine`, `2 Medium`, `3 Coarse` | 3 |

### Legacy one-click looks

14 presets made before the scan calibration: 13 in `Film Lab` and 1 in `User Films`. Each
file is a complete one-click look with its own tone curve and grain, not a layer in the
`01`-`03` or `001`-`003` stacks; use one per frame instead of a layer stack. They are kept
as-is and are not calibrated against the scans.

## What is in the repository

- `dist/Film-Lab-Presets-v1.zip`: the ready-to-use set of 99 presets (85 calibrated and 14
  legacy one-click looks) with a README and a manifest.
- `dist/Film-Lab-Presets-v1/`: the same package unpacked: 99 XMP presets in twelve folders,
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
- Datasheet branch: for Pan F+ and Tri-X the datasheet mixer disagrees with the scan branch
  (negative correlation of the shape); both are kept as computed, not fitted to the scans.
  Ilford publishes no RMS granularity, so `003 Grain` is anchored on Tri-X (RMS 17) by
  assumption. The `002 Curve` variants are soft
  and differ only slightly (mid-grey 117-129).
- Datasheet colour is approximate. The datasheets give no dye spectra for negatives and no Status A
  band or grey-card density for slides, so the negative dye and print stage is assumed ideal and the
  slide model uses a grey card at density 1.0 and Gaussian Status A bands. Several sliders (mostly
  Purple and Magenta luminance, and Portra 160 Green and Magenta hue) sit at their limits. The shape of
  the datasheet colour does not follow the scan branch (band correlation is low or negative); the scans
  are not a criterion for it. Portra 160 is the least reliable of the eight.
- Legacy one-click looks (`Film Lab`, `User Films`): pre-calibration styling, no measured
  accuracy claims; not part of the layer stacks.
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
