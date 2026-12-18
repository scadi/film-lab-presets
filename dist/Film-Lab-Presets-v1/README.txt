English: README.txt | Русский: README.ru.txt

Film Lab - presets for Lightroom Classic
Version 1.0, 2026-12-14
Tested on Lightroom Classic 15.2.1 (Camera Raw, Process Version 15.4)

CONTENTS: 99 presets: 85 calibrated (two branches) and 14 legacy one-click looks.

HOW TO IMPORT
1. Lightroom Classic -> File -> Import Develop Profiles and Presets, pick this zip.
2. The presets appear in the "Presets" panel in these groups:
   "01 Base - Kodak", "01 Base - Fuji", "01 Base - B+W", "02 Curve", "03 Grain"
   (scan branch), "001 Base - Kodak", "001 Base - Fuji", "001 Base - B+W", "002 Curve", "003 Grain"
   (datasheet branch), and "Film Lab" / "User Films" (legacy one-click looks).
Alternative without importing: unzip the archive into
   C:\Users\<name>\AppData\Roaming\Adobe\CameraRaw\Settings
and restart Lightroom. The folder name inside does not matter, groups are read from the
files themselves.

HOW TO APPLY (order matters)
  1) 01 Base      - film colour, one stock per frame;
  2) 02 Curve     - tone curve for the light, one variant per frame;
  3) 03 Grain     - grain and finish, one variant per frame.
Standard stack: 01 -> 02 -> 03.

LAYERS
  01 Base - Kodak (11) and 01 Base - Fuji (10):
    colour mixer (HSL) + calibration only. No white balance, exposure, contrast,
    sharpening or grain. No tone curve - layer 02 does that.
  01 Base - B+W (30): 15 stocks at normal exposure and push +1.
    B+W conversion, a grey mixer built from the stock's spectral response and a mild
    own tone (density/gamma). It does not add contrast.
  02 Curve (4): 1 Standard Film, 2 Harsh Sun, 3 Overcast/Flat, 4 Faded/Underexposed.
  03 Grain (3): 1 120 Medium, 2 35mm Classic, 3 Push High ISO.
    All three switch off luminance and colour noise reduction, otherwise it eats the grain.

IMPORTANT DETAILS
  - The presets are tuned for RAW. For JPEG start with 01 Base + 03 Grain; layer 02 may be
    redundant.
  - 02 Curve replaces the point curve entirely. Clicking another 02 variant just swaps the curve.
  - For B+W: 01 Base - B+W already carries the stock's tone. If you apply 02 Curve after it,
    the stock's tone is replaced by the light-based curve - choose which matters more for the frame.
  - 01 and 03 do not overwrite each other; change them independently.

DATASHEET BRANCH (001 / 002 / 003)
  Built from the manufacturers' public datasheets (Kodak, Fujifilm, Ilford): spectral
  sensitivity, H&D curves and granularity. No lab scans are used. Use it the same way as the
  scan branch, 001 -> 002 -> 003, one preset per layer per frame.
  001 Base - Kodak (6) and 001 Base - Fuji (2): Portra 160/400/800, Ektar, Ultra Max 400,
    Ektachrome E100, Provia 100F, Velvia 50. Colour mixer (HSL) only, like 01 Base. Colour is computed
    from the datasheet: spectral sensitivity of the three layers and the H&D curves. Slides also use the
    dye spectra. For negatives the dyes and the print are assumed ideal. The grey-card state and the
    Status A band of the slides are assumptions (the datasheets do not publish them), so the colour is
    approximate. Some sliders of Portra 160, Ektachrome and Velvia sit at their limit.
  001 Base - B+W (12): Acros II, Delta 100/400/3200, FP4+, HP5+, Ortho,
    PANF, T-Max 100/400/P3200, Tri-X. Grey mixer = datasheet spectral sensitivity integrated
    over the bands; tone = black lift from the base fog plus the shoulder shape.
  002 Curve (4): 1 Underdeveloped, 2 Normal, 3 Extended, 4 Pushed. Average H&D shape
    at four development levels (gamma 0.50 / 0.62 / 0.74 / 0.86). The curves are soft and differ
    only slightly: at mid-grey (128) the output is between 117 and 129.
  003 Grain (3): 1 Fine, 2 Medium, 3 Coarse, scaled from datasheet RMS granularity
    (Kodak, Fuji). Ilford publishes no RMS figures; the anchor 35mm Classic = Tri-X (RMS 17) is
    an assumption. Luminance and colour noise reduction are off.
  Known limits: for Pan F+ and Tri-X the datasheet mixer disagrees with the scan branch
  (correlation of the shape is negative); both are kept as computed and not fitted to the scans.
  The datasheet colour mostly does not follow the scan branch in shape (band correlation is low or
  negative); the scans were not used and are not a criterion.

LEGACY ONE-CLICK LOOKS (14)
  The author's earlier looks made before the scan calibration. Unlike the layered
  presets, each file is a complete one-click look with its own tone curve and grain:
  Film Lab (13): CineStill 800T, Ektar 100, Fuji Acros 100 (B&W), Fuji Classic Chrome,
    Fuji Pro 400H, Fuji Provia 100F, Fuji Superia 400, Fuji Velvia 50,
    Kodak Ektachrome E100, LomoChrome Metropolis, LomoChrome Purple, Polaroid 600, Portra 400.
  User Films (1): Codak Chrom.
  They are not calibrated against the scans and do not belong to the 01-03 or 001-003
  stacks; use one per frame instead of a layer stack.

NOT IN THE PACKAGE
  - Kodak Ektachrome Cross Processed: cross-processing needs a separate mode
    (ordinary white balance normalisation erases the cast itself).
  - Fuji Natura 1600 and NHG II 800: the chart detector did not converge, the calibration
    is unreliable.

HOW IT WAS MADE
  Calibrated from ColorChecker Digital SG, Noritsu and Frontier scans. 140 patches were
  measured for each stock, colour was decomposed into 8 bands (hue/saturation/luminance),
  tone into a neutral ladder relative to the frozen mean scanner curve.
  The file list with groups and attributes is in MANIFEST.csv.

LICENSE
  The presets and documentation are licensed under the MIT License: free to use, share and
  modify, including commercially. Full text: LICENSE.txt.
  All film names, trademarks, and registered trademarks (including Kodak, Fujifilm, Ilford,
  ColorChecker, Noritsu, Frontier, and Adobe Lightroom) are the property of their respective
  owners. This project is not affiliated with or endorsed by them.
