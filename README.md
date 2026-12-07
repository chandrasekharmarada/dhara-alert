# Dhara Alert

**A physics-informed early warning and risk monitoring system for landslides in North and North-East India.**

Dhara Alert is a low-cost, GIS-based web system that estimates landslide hazard for monitored hill slopes using only open data. It combines slope stability, rainfall, soil wetness, earthquake loading and citizen evidence into one transparent **Landslide Hazard Index (LHI, 0–100)**, and gives a **72-hour forecast with a countdown**, plain-language advice and road status.

Currently monitors **52 sites** across North and North-East India (67 sites supported).

---

## Why this project

Landslides cut roads and cost lives every monsoon in the Himalayan belt and North-East India. Existing options are either costly instrument networks or rain-only thresholds that ignore the slope and the soil. Warnings are usually district-wide, in English or Hindi only, and citizens have no easy way to report cracks.

Dhara Alert fills this gap with a free, deployable system that offers a slope-aware score, a forecast countdown, multilingual guidance, offline reporting and official verification.

## Features

- **Slope-aware hazard index (0–100)** with five levels, from Low to Critical
- **72-hour forecast**, updated every 3 hours, with a countdown to the expected hazard level
- **Interactive web map** with sites coloured by hazard level
- **Priority ranking** of sites and **road status**
- **Plain-language advice** for each hazard level
- **Five languages** supported
- **Offline-capable** web GIS application
- **Citizen reporting** with GPS location
- **Official verification** of citizen reports and manual override of road status
- **Alerts** by email, SMS and Telegram
- **Explainable**: every factor behind a score can be inspected
- Runs on **open data and free hosting**

## Data sources

| Data | Source |
|---|---|
| Rainfall, soil moisture, 72 h rainfall forecast | [Open-Meteo](https://open-meteo.com/) |
| Earthquakes | [USGS](https://earthquake.usgs.gov/) |
| Terrain / slope | 90 m digital elevation model |
| Ground evidence | Citizen reports with GPS |

## How it works

### Risk signals

| Signal | Method |
|---|---|
| Slope stability | Factor of safety from the infinite-slope Mohr–Coulomb model (includes pore pressure) |
| Rainfall | Rainfall ratio against an intensity–duration threshold, `I = 14.82 D^-0.39` |
| Seismic loading | Seismic coefficient from earthquake data (attenuation relation of Fukushima and Tanaka, 1990) |
| Wetness | Antecedent rain and soil moisture |
| Citizen evidence | Verified field reports |

### Fusion

```
LHI = 100 × σ(b + Σ wᵢ fᵢ)
```

Each signal `fᵢ` is combined with expert-prior weights `wᵢ` through a logistic function to give a 0–100 index, classified into five levels (Low → Critical). The forecast is recomputed every 3 hours for 72 hours ahead.

## Results (synthetic testing)

- In a synthetic design storm (about 180 mm, 36° slope): **Warning at hour 195, Danger at hour 198, Critical at hour 210**, peak LHI 82.4.
- Wetter soil lowers the rain needed to reach Danger from about 92 mm to 77 mm.
- A 20° slope never passes *Watch*; 25–35° slopes reach LHI 63–82.
- A forecast that is 30% too low can turn Danger into Warning.
- Snapshot build for all 52 sites takes **6.6 ms**; **15 automated tests pass**.

## Limitations

- **Not yet validated on real landslide events.** The model behaves consistently with physics, but its accuracy is not yet measured.
- Weights are an expert prior, not trained.
- Typical soil values, 90 m terrain and 10 km rainfall resolution are used.
- Covers shallow, rain-triggered slides only (no debris-flow modelling yet).

> Dhara Alert is a decision-support tool for officials and communities. It is **not** a replacement for official warnings.

## Roadmap

- Build a real landslide event set; train and test the weights
- Add rain gauge data
- Add soil maps
- Add debris-flow modelling

## Getting started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/dhara-alert.git
cd dhara-alert

# 2. Install dependencies and run
# (replace with your project's actual commands)
```

## Tech stack

<!-- Fill in the languages/frameworks/libraries you used, e.g. Python, JavaScript, Leaflet, etc. -->

## References

1. N. Caine, "The rainfall intensity-duration control of shallow landslides and debris flows," *Geografiska Annaler A*, vol. 62, 1980.
2. F. Guzzetti et al., "The rainfall intensity-duration control of shallow landslides and debris flows: an update," *Landslides*, vol. 5, 2008.
3. E. Intrieri et al., "Landslide early warning system: toolbox and general concepts," *Nat. Hazards Earth Syst. Sci.*, vol. 13, 2013.
4. G. Pecoraro et al., "Monitoring strategies for local landslide early warning systems," *Landslides*, vol. 16, 2019.
5. T. Stanley and D. B. Kirschbaum, "A heuristic approach to global landslide susceptibility mapping," *Natural Hazards*, vol. 87, 2017.
6. C. S. Juang et al., "Using citizen science to expand the global map of landslides (COOLR)," *PLOS ONE*, vol. 14, 2019.
7. Y. Fukushima and T. Tanaka, "A new attenuation relation for peak horizontal acceleration," *Bull. Seismol. Soc. Am.*, vol. 80, 1990.

## License

<!-- Add your license, e.g. MIT -->
