# AIFS on a laptop

Work towards a rain forecast system for Zambia and Southern Africa that runs on an ordinary laptop with no graphics card, starting from ECMWF's AIFS weather model.

**Status: early research.** The laptop version is not built yet. The notebooks here are the Google Colab experiments that led to it.

## Plan

1. Use AIFS forecasts that have already been computed, instead of running the full model on the laptop.
2. Train a small U-Net on Colab that turns AIFS output into better local rain forecasts.
3. Run the trained U-Net on a laptop processor.
4. Keep it only if it beats the original AIFS rain on dates it has not seen.

## Notebooks

| Notebook | What it does | Colab runtime |
|---|---|---|
| `aifs_anemoi_check` | Checks that AIFS and Anemoi load | GPU |
| `aifs_step2_inspect` | Looks inside the model | CPU |
| `aifs_step3_gpu_test` | Tests the model on a 1° grid | A100 |
| `aifs_step4_finetune` | Fine-tunes AIFS for Southern Africa on ERA5 | A100 |
| `aifs_step5a_rain_data` | Prepares RoA and CHIRPS rain for 2023 | CPU |
| `aifs_step5b_test_rain` | Tests original and fine-tuned rain | A100 |
| `aifs_step6a_train_rain` | Prepares RoA rain for 2018-2022 | CPU |
| `aifs_step6b_train_forecasts` | Makes the forecasts for the rain correction | A100 |
| `aifs_step6c_correct_rain` | First rain correction (LightGBM) | CPU |
| `aifs_step7a_rain_data` | Prepares CHIRPS, and rain for the 2017 test | CPU |
| `aifs_step7b_test_forecasts` | Makes the 2017 forecasts | A100 |
| `aifs_step7c_correct_rain_v2` | Second rain correction. Its gauge section is replaced by step 7d | CPU |
| `aifs_step7d_gauge_test` | Tests the second correction against rain gauges | CPU |
| `download_data` | Downloads training data for a separate weeks 3-4 model | CPU |
| `bbpop_step1_zambia` | Tries Brightband's BB-POP model over Zambia (not yet confirmed to run) | A100 or L4 |

They read and write a `Mvula-S2S` folder in Google Drive, and the steps depend on each other's files. Run them in order.

## What we found so far

- Fine-tuning AIFS on ERA5 made 5-day rain 7-8% **worse** against RoA and CHIRPS (2023).
- A small correction on top of the original AIFS made 5-day rain 9-18% better against the same satellite products (2017). That does not show it is better against rain gauges, which are the stricter test.

## Not included

- **Model weights.** The AIFS-based checkpoint is gated on Hugging Face and needs its owners' permission.
- **Rain gauge data.** You need your own file.
- **Passwords or tokens.** The notebooks ask for them when needed. Never commit them.

## Sources

- [AIFS](https://www.ecmwf.int/en/forecasts/dataset/aifs-machine-learning-data) and [Anemoi](https://github.com/ecmwf/anemoi-core), ECMWF
- Rain over Africa (RoA), Chalmers University of Technology (CC BY 4.0)
- [CHIRPS](https://www.chc.ucsb.edu/data/chirps), Climate Hazards Center, UC Santa Barbara
- [BB-POP](https://github.com/brightbandtech/bb-pop), Brightband (weights are non-commercial)
- Related project: [LapAI-Forecast](https://github.com/msovara/lapai-forecast-africa), which aims to compress AIFS into a small network for laptops
