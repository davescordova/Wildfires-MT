# Wildfires-MT

Code, models, results and maps of a study on wildfire prediction in Mato Grosso, Brazil, for the next 1, 7, 14 and 30 days, with a convolutional neural network (DeepFireCNN).

## Interactive maps

- [1 February 2026 (wet season)](https://davescordova.github.io/Wildfires-MT/2026-02-01.html)
- [1 September 2026 (dry season)](https://davescordova.github.io/Wildfires-MT/2026-09-01.html). No observations were available in the input window, so this map is a scenario, not a forecast.

## Contents

| Folder | Contents |
|---|---|
| `notebooks/` | 01: data acquisition and training; 02: calibration and maps; 03: comparison with models from the literature; 04 and 05: tests of training settings |
| `models/` | Final network for each horizon (`.pth`), normalisation statistics, settings and calibration (`.json`) |
| `results/` | Tables of metrics (`.csv`) |
| `maps/` | Calibrated cumulative probability of active fire (GeoTIFF, EPSG:4326) |

## How to use

1. The satellite data are not included. Notebook 01 downloads them from Google Earth Engine.
2. Replace `your-gcp-project-id` in notebooks 01 and 02 with your own Google Cloud project.
3. Change the folder paths at the beginning of each notebook.

The tests in notebooks 04 and 05 used an earlier, per-year normalisation of the inputs. The final models use the global normalisation in `models/norm_stats.json`.
