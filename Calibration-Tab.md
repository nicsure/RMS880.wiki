## Calibration Tab Overview

The **Calibration** tab contains radio-specific settings used to fine-tune behaviour that can vary slightly between individual devices due to manufacturing tolerances.

These settings are intended for **advanced users** and should be adjusted with care.

---

## Battery and Oscillator Options

Battery calibration and oscillator calibration options mirror those available on the radio itself and are documented in the Radio Mode manual.

See:  
- [Main Menu → Calibration](https://github.com/nicsure/RMS880/wiki/Calibration-Menu)

---

## Band (Hz Offset)

Band offset calibration is **only configurable through the RMS**.

These settings apply a fine-grained **frequency correction in Hertz** on a per-band basis. Each band spans a **50 MHz range**, starting at **0 MHz** and extending up to **1300 MHz**.

The defined offset is applied to **all frequencies** that fall within the selected band.

### Example

Setting a value of `-300` in the band labelled **`<150 MHz`** applies a **−300 Hz frequency correction** to any tuned frequency between 145 MHz and 150 MHz.

This feature allows precise correction for band-specific frequency drift that cannot be accurately resolved using a single global oscillator adjustment.
