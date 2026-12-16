English: README.txt | Русский: README.ru.txt

Film Lab - presets for Lightroom Classic
Version 1.0, 2026-12-14
Tested on Lightroom Classic 15.2.1 (Camera Raw, Process Version 15.4)

CONTENTS: 58 presets in three layers.

HOW TO IMPORT
1. Lightroom Classic -> File -> Import Develop Profiles and Presets, pick this zip.
2. The presets appear in the "Presets" panel in these groups:
   "01 Base - Kodak", "01 Base - Fuji", "01 Base - B+W", "02 Curve", "03 Grain".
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
