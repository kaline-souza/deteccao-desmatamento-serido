# Seridó/RN — Vegetation and Heat with Landsat 8 and NDVI

Analysis of Caatinga vegetation in Seridó, Rio Grande do Norte, Brazil (study area around Caicó/RN) in 2013, 2018, and 2023, using Landsat 8 imagery in Google Earth Engine and the NDVI index.

![NDVI maps of Seridó in 2013, 2018, and 2023](serido-ndvi-2013-2018-2023.png)

## The problem

Seridó is one of the driest regions in Brazil and is on the desertification map. This project asks: **did vegetation in the Caicó study area decrease or increase between 2013 and 2023, and what happened to surface temperature?**

## Results

| Year | Mean NDVI | Vegetation (NDVI > 0.3) | Dense vegetation (NDVI > 0.5) | Surface temperature |
|------|-----------|-------------------------|-------------------------------|---------------------|
| 2013 | 0.350 | 68.14% | 7.87% | 42.4 °C |
| 2018 | 0.407 | 90.11% | 15.66% | 40.6 °C |
| 2023 | 0.455 | 94.19% | 33.88% | 41.2 °C |

The study area became greener over the period: mean NDVI rose from 0.350 to 0.455, dense vegetation increased from 7.87% to 33.88% of the area, and the surface was 1.2 °C cooler in 2023 than in 2013.

**Cautious reading:** this does not prove the absence of desertification. Caatinga vegetation loses leaves during drought and turns green again when rain returns (phenology), and 2013 was a dry year in Brazil's Northeast. Higher NDVI may reflect wetter years rather than permanent recovery. Next step: compare the same dry-season months and cross-check with rainfall data.

## Method

1. `LANDSAT/LC08/C02/T1_L2` collection in Google Earth Engine, filtered by year and by the Seridó polygon (lon −37.25 to −36.95; lat −6.65 to −6.35).
2. Cloud mask using the `QA_PIXEL` band.
3. Annual per-pixel median, which reduces clouds and shadows.
4. GeoTIFF export (30 m) to Google Drive.
5. GeoTIFF reading with `rasterio` and NDVI calculation using the Collection 2 scale (`* 0.0000275 − 0.2`); band 4 = red, band 5 = near-infrared.
6. Surface temperature from the `ST_B10` thermal band (scale 0.00341802, offset 149, Kelvin → Celsius).

## The mathematics in this project

- An image is a function of two variables (a pixel matrix).
- The median is a robust statistic: it resists extreme values such as clouds.
- NDVI is a normalized ratio, `(NIR − Red) / (NIR + Red)`, between −1 and 1 and invariant when both reflectances are multiplied by the same factor.
- Vegetation percentages are the mean of a boolean mask over valid pixels.
- Landsat scale and offset are affine conversions.

## Limitations

- Annual medians mix seasons; Caatinga phenology influences NDVI.
- A single study area around Caicó does not represent all of Seridó.
- Surface temperature is not air temperature.

## Technologies

Python, Google Earth Engine, Landsat 8, rasterio, NumPy, Matplotlib, Google Colab.

---

Project from the Computer Vision Specialization
(Sigmoidal, module 2), taught by Professor Carlos Melo, with my own study region and analysis.
Author: Kaline Souza dos Santos.

## Articles

- 🇧🇷 [Seridó visto do espaço: visão computacional com imagens de satélite](https://medium.com/@kaline-souza/serid%C3%B3-visto-do-espa%C3%A7o-vis%C3%A3o-computacional-com-imagens-de-sat%C3%A9lite-65042c44fe0f)
- 🌍 [Seridó from Space: Computer Vision with Satellite Images](https://medium.com/@kaline-souza/serid%C3%B3-from-space-computer-vision-with-satellite-images-3d45bd915e8b)
