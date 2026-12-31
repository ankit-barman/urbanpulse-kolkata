# UrbanPulse Kolkata

Predicting which parts of Greater Kolkata are most likely to be built on by 2029, from free satellite data.

**[Open the live map](https://ankit-barman.github.io/urbanpulse-kolkata/)**

![New Town from 2018 to 2026, with built-up land tinted orange on the right](docs/new_town.gif)

## The result

The map is divided into 500 m squares, and each model ranks them by expected growth. The score is the share of real 2023–2026 growth that fell inside the 10% of squares ranked highest.

| Ranked by | New places (never used in training) | Whole area |
|---|---|---|
| Random | 10% | 10% |
| LightGBM | 34% | 41% |
| Rule: "grew recently" | 35% | 31% |
| **U-Net** | **49%** (likely range 34–61%) | **61%** (48–71%) |

"New places" is the number to trust. "Whole area" includes places the model had studied in earlier years.

For exact 10 m spots in new places:

| Model | Precision | Recall | F1 |
|---|---|---|---|
| Near existing buildings | 1.1% | 26% | 0.02 |
| LightGBM | 4.8% | 18% | 0.08 |
| **U-Net** | **25%** | **17%** | **0.20** |

## How it works

1. **Data.** March–April Sentinel-2 composites and Dynamic World land cover for 2018 to 2026, plus main roads from OpenStreetMap as they were mapped in each start year.
2. **Labels.** A spot is new growth only if it looked open for two springs, built-up in two later springs, and the photos also changed. Unclear spots are ignored.
3. **Baselines.** No growth, distance to buildings, recent growth, and LightGBM.
4. **U-Net.** ResNet-18 encoder, 19 input layers, average of three training runs.
5. **Forecast.** The U-Net is applied to 2025–2026 data to rank squares for 2029.

| Use | Start year | Answer year |
|---|---|---|
| Training | 2019, 2020 | 2022, 2023 |
| Testing | 2023 | 2026 |
| Forecast | 2026 | 2029 |

The area is also cut into 5 km blocks: 3 in 5 for training, 1 in 5 for tuning and 1 in 5 (20 blocks) for testing. Model inputs come only from the start year and the year before.

### A problem worth knowing about

The first version used winter images, and the land-cover map said New Town's built-up area *fell* from 19.9% to 8.9% between 2018 and 2026. Salt Lake, which was fully built long before 2017, should have stayed flat but didn't, so the drop was an error in the map. Switching to March–April images and the most common land type fixed most of it: Salt Lake held at 88–91% while New Town rose from 52% to 65%.

## Limits

- **Small test.** There are only 20 test blocks. The U-Net beat the "grew recently" rule in 92% of redraws on new places, which is strong but not certain.
- **Imperfect labels.** I checked 60 spots by eye. Of 32 growth labels, 16 were right, 3 were wrong and 13 could not be judged. Labels for 2023–2026 looked noisier than for earlier years.
- **Partly early detection.** Some skill probably comes from spotting land already cleared for building.
- **The main score changed.** I moved from 10 m spots to 500 m squares after seeing the baselines' test results, and before training the U-Net.
- **The model picks its best training round on a noisy tuning score.** Results vary between runs, which is why three are averaged.
- **No planning data.** The model knows nothing about ownership, permits or law. The East Kolkata Wetlands are protected. No reliable boundary was found, so the map labels them without drawing one.
- **Not investment advice.** This is a research demo.

## Run it yourself

You need a Google account, a free [Earth Engine](https://earthengine.google.com/) project registered for non-commercial use, and Google Colab.

1. Open `notebooks/1_data_labels_baselines.ipynb` in Colab, set `PROJECT_ID` to your own project and run it from the top. It saves about 1.6 GB to your Google Drive.
2. Open `notebooks/2_unet_forecast.ipynb` with a T4 GPU and run it. Training takes about 45 minutes.
3. The map files are written to `web_data` in the same Drive folder. Copy them to `docs/data` and rename `squares.geojson` to `squares.json`.

```
docs/        the live map (plain HTML, Leaflet and image files)
notebooks/   the full method, with outputs
```

## Credits

Contains modified Copernicus Sentinel data 2018–2026. [Dynamic World](https://dynamicworld.app/) by Google and World Resources Institute, CC BY 4.0. Roads © OpenStreetMap contributors, ODbL. Map drawn with [Leaflet](https://leafletjs.com/). The project idea came from an UrbanPulse post by @byaasthaaa on Instagram.
