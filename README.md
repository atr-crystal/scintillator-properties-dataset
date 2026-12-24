# Scintillator Properties & Gamma-Ray Attenuation Reference Dataset

Open, machine-readable reference dataset (`CSV` and `JSON`) covering **18 common inorganic and plastic scintillation materials** plus exact **NIST XCOM narrow-beam gamma-ray attenuation tables** at four standard nuclear-medicine and spectroscopy energies (`140 keV`, `511 keV`, `661.7 keV`, and `1332.5 keV`).

Compiled and maintained by **ATR Crystal** (*Anterui (Hangzhou) Optoelectronic Technology Co., Ltd.*, a radiation scintillation crystal and plastic scintillator supplier — distinct from FTIR attenuated total reflectance optics).

- Interactive web reference table: https://atrscintillator.com/scintillator-properties-table/
- Companion open-source Python calculators (Zenodo DOI [`10.5281/zenodo.25586618`](https://doi.org/10.5281/zenodo.25586618)): https://github.com/atr-crystal/scintillator-calculators

---

## Files Included

| File | Description |
| --- | --- |
| `scintillator_properties.csv` | Physical and scintillation properties of 18 common scintillators (density, approximate $Z_{\text{eff}}$, typical light yield in photons/MeV and % of NaI(Tl), primary/secondary decay times, peak emission wavelength, refractive index, hygroscopicity, intrinsic background, and primary literature references). |
| `scintillator_properties.json` | Structured JSON version of the 18-material properties table and the 24-row NIST XCOM gamma-ray attenuation dataset, including metadata, units, and methodological notes. |
| `gamma_attenuation_nist_xcom.csv` | Exact NIST XCOM mass attenuation coefficients ($\mu/\rho$ in $\text{cm}^2/\text{g}$) and corresponding narrow-beam attenuation lengths ($1/\mu$ in $\text{mm}$) for 6 common scintillators (`BGO`, `LYSO(Ce)`, `GAGG(Ce)`, `CsI(Tl)`, `NaI(Tl)`, `Plastic (PVT)`) at `140`, `511`, `661.7`, and `1332.5 keV`, reporting **both** with coherent scattering and without coherent scattering. |
| `CITATION.cff` | Citation metadata (CFF 1.2.0). |
| `LICENSE` | Creative Commons Attribution 4.0 International (`CC-BY-4.0`). |

---

## Quick Usage (Python / pandas)

```python
import pandas as pd

props = pd.read_csv("scintillator_properties.csv")
atten = pd.read_csv("gamma_attenuation_nist_xcom.csv")

# Filter non-hygroscopic scintillators with high density (>6 g/cm^3)
dense_non_hygro = props[(props["hygroscopic"] == "No") & (props["density_g_cm3"] > 6.0)]
print(dense_non_hygro[["material", "density_g_cm3", "light_yield_photons_per_mev_typical", "primary_decay_ns"]])

# Compare 511 keV narrow-beam attenuation lengths (without coherent scattering)
print(atten[atten["energy_kev"] == 511.0][["material", "attenuation_length_without_coherent_mm"]])
```

---

## Data Methodology & Verification Notes

1. **Independent primary-literature compilation**: Every row in `scintillator_properties.csv` cites its primary scientific literature or standard reference (Knoll *Radiation Detection and Measurement*, Particle Data Group, Lecoq et al., original crystal discovery papers, and published commercial datasheets). Values represent **typical room-temperature reference properties**, not guaranteed acceptance limits for a specific crystal batch or dopant grade.
2. **Exact NIST XCOM gamma-ray attenuation**: All mass attenuation coefficients in `gamma_attenuation_nist_xcom.csv` were queried directly from the NIST XCOM Photon Cross Sections Database (`https://physics.nist.gov/PhysRefData/Xcom/html/xcom1.html`) using exact integer stoichiometries (`Bi4Ge3O12`, `Lu9YSi5O25` for `Lu1.8Y0.2SiO5`, `Gd3Al2Ga3O12`, `CsI`, `NaI`, and `C9H10` for PVT-class plastic).
3. **With vs. without coherent scattering**: Narrow-beam attenuation tables in the literature sometimes report total attenuation **with** coherent (Rayleigh) scattering, while detector interaction-efficiency calculations typically use total attenuation **without** coherent scattering (since coherent scattering deposits no energy in the crystal). Both columns are provided explicitly to prevent ambiguity.
4. **Crystallographic & product density consistency**:
   - `YAP(Ce)` uses its crystallographic density `5.37 g/cm^3`.
   - `LYSO(Ce)` uses `7.20 g/cm^3` (`Lu1.8Y0.2SiO5:Ce`), `GAGG(Ce)` uses `6.63 g/cm^3`, and `Plastic (PVT)` uses `1.023 g/cm^3` consistently across both tables. Note that polystyrene-based fast plastic scintillators (such as `HZ-200`) have a typical density of `1.05 g/cm^3`.
   - `BaF2` explicitly distinguishes its `220 nm` fast UV component ($n \approx 1.54$) from its `310 nm` slow component ($n \approx 1.50$).

---

## Related Interactive Calculators & Technical Guides

- [Scintillator Properties Table (Web)](https://atrscintillator.com/scintillator-properties-table/)
- [Scintillator Thickness Calculator](https://atrscintillator.com/scintillator-thickness-calculator/)
- [NaI(Tl) Detector Efficiency Calculator](https://atrscintillator.com/nai-detector-efficiency-calculator/)
- [Cosmic Muon Rate Calculator](https://atrscintillator.com/cosmic-muon-rate-calculator/)
- [Plastic Scintillator Cross-Reference Guide](https://atrscintillator.com/plastic-scintillator-cross-reference/)
- [Encapsulated NaI(Tl) Scintillation Crystals](https://atrscintillator.com/products/general-encapsulated-naitl-scintillator/)
- [GAGG(Ce) Scintillation Crystals](https://atrscintillator.com/products/gaggce/)
- [LYSO(Ce) Scintillation Crystals](https://atrscintillator.com/products/lysoce-crystal/)

## Citation & License

This dataset is released under the **Creative Commons Attribution 4.0 International (`CC-BY-4.0`)** license. If you use it in papers, lecture slides, or detector design studies, please cite using `CITATION.cff` or the Zenodo DOI once minted.
