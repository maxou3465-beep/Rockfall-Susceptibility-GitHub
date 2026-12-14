# Rockfall Source Susceptibility Mapping across Alpine Environments

**Spatial Data Science (SDS320) – University of Zurich**  
**Author:** Maxime Adatte  
**Semester:** Autumn 2026

## Project overview

This project investigates rockfall source susceptibility
using environmental predictors and Random Forest models
across three Swiss Alpine regions.

### Research question

To what extent can environmental predictors and recorded
rockfall events be used to map rockfall source susceptibility
across different Alpine environments?

## Study areas

- **Bellinzona (TI):** model training and spatial cross-validation.
- **Maggia (TI):** independent external validation.
- **Heremence (VS):** spatial transfer and qualitative assessment.

## Models

Two Random Forest models were developed:

- **M1 – Geomorphological:** nine geomorphological predictors.
- **M2 – Climate:** the same predictors with an additional
  freeze-thaw variable.

### Predictors

| Predictor | M1 | M2 |
|---|---|---|
| Slope | Yes | Yes |
| Aspect (sine and cosine) | Yes | Yes |
| Roughness (26 m) | Yes | Yes |
| Topographic Position Index (1000 m) | Yes | Yes |
| Empirical Slope Angle Distribution | Yes | Yes |
| Distance to talus | Yes | Yes |
| Distance to unconsolidated deposits | Yes | Yes |
| Steep slope fraction (50 m) | Yes | Yes |
| Freeze-thaw days (2016–2025) | No | Yes |

## Methodology

Potential rockfall source areas were identified using
recorded rockfall polygons, geological information and
the upper elevation quartile of the event polygons.

The initial balanced training dataset contained 4,876
observations. After topographic and geological filtering,
4,449 observations remained:

- 2,418 positive observations
- 2,031 pseudo-absences

Model evaluation was based on five spatial folds,
2 km spatial blocks and a 1,500 m exclusion buffer
between training and validation observations.

## Main results

| Study area | Metric | M1 | M2 |
|---|---|---:|---:|
| Bellinzona | ROC-AUC | 0.8232 | 0.8896 |
| Bellinzona | Elevation-controlled AUC | 0.7570 | 0.7616 |
| Maggia | ROC-AUC | 0.8409 | 0.8677 |
| Maggia | Elevation-controlled AUC | 0.7506 | 0.7301 |

The climatic predictor improved conventional ROC-AUC.
However, the improvement was substantially smaller
when controlling for elevation.

M1 was preferred for the main susceptibility mapping
because of its geomorphological interpretability and
better elevation-controlled performance in Maggia.

## Repository structure

- `notebooks/`: main implementation and reproducibility notebooks.
- `data/`: raw and processed data directories.
- `models/`: trained Random Forest models.
- `outputs/metrics/`: evaluation and reproducibility results.
- `outputs/maps/`: susceptibility maps, where available.
- `outputs/figures/`: scientific figures.
- `docs/`: data sources and additional documentation.
- `config.json`: project configuration.
- `environment.yml`: Python environment.
- `requirements.txt`: Python dependencies.

## Installation

The project was developed using Python and Jupyter
at the University of Zurich.

To create the Conda environment:

    conda env create -f environment.yml

Activate the environment using the name specified
in environment.yml.

The environment specification reflects the original
development environment. Installation on other
platforms has not yet been independently verified.

## Notebook workflow

| Notebook | Purpose |
|---|---|
| 02_Predictor_Generation | Geomorphological predictor generation |
| 03_FreezeThaw_Generation | Climate predictor generation |
| 04_Training_Point_Generation | Positive and pseudo-absence sampling |
| 05_Training_Data_Preparation | Filtering and predictor extraction |
| 06_Model_Training_Evaluation | Model training and spatial evaluation |
| 07_Spatial_Transfer | External validation and prediction verification |

## Reproducibility

For a lightweight reproduction of the main results,
use notebooks 06 and 07 with the required prepared
datasets and trained models.

Both notebooks were successfully executed in independent
Python kernels at the University of Zurich.

Additional reproducibility tests confirmed:

- Seven geomorphological rasters reproduced at 100%
  of jointly valid pixels within the specified tolerance.
- Identical national freeze-thaw aggregation.
- Reproduction of all six initial sampling files.
- Identical selection of the 4,449 final observations.
- Identical spatial folds and exclusion buffers.
- Identical conventional ROC-AUC results in all ten
  model-fold combinations using reconstructed predictors.
- Reproduction of external validation scores in Maggia.
- Reproduction of predictions at 10,000 sampled
  raster pixels in Heremence.

Detailed numerical comparisons are provided in
outputs/metrics/.

The complete workflow from raw data acquisition
to final susceptibility maps has not been independently
rerun. Notebooks 02–05 require additional prepared
geographic inputs and intermediate datasets.

Data availability and redistribution conditions
are described separately in the data documentation.

## Limitations

- Recorded rockfall polygons do not necessarily
  represent exact release locations.
- Pseudo-absences are not confirmed stable locations.
- Inventory and sampling biases may influence the models.
- Freeze-thaw conditions are represented by daily
  air temperature at a native resolution of 1 km.
- Transferability may be affected by regional
  geological and environmental differences.
- The Heremence sample comparison is a numerical
  reproducibility test, not independent model validation.
- Susceptibility scores should not be interpreted
  as calibrated rockfall occurrence probabilities
  or hazard maps.

## AI assistance

ChatGPT was used to assist with code development,
debugging, workflow organisation, reproducibility
testing and documentation.

AI-assisted code and methodological choices were
reviewed and tested by the author.

## Reproducibility and execution requirements

The repository provides two levels of reproducibility.

### 1. Reproduction of the original processing workflow

Notebooks 02–05 document the original predictor
generation, sampling and training data preparation.

They require external geospatial datasets and
intermediate rasters that are not included in
the repository due to their size.

| Notebook | Execution requirements |
|---|---|
| 02 | DEM and geological input data |
| 03 | MeteoSwiss temperature data |
| 04 | Rockfall inventories and aligned predictor rasters |
| 05 | Prepared optimization data and intermediate rasters |

The principal processing steps were tested locally.
The complete portable workflow was not independently
executed from a fresh repository download.

### 2. Reproduction of the main scientific results

Notebooks 06 and 07 use the prepared datasets
and trained models.

- Notebook 06 reproduces the spatial cross-validation
  and final model evaluation.
- Notebook 07 reproduces the external validation
  in Maggia and sampled predictions in Heremence.

Both notebooks were successfully executed in
independent Jupyter kernels using the prepared data.
Notebook 07 was additionally tested with the reduced
public validation dataset.

Full susceptibility raster generation requires
the original spatial predictor layers.

### Data availability and attribution

See `docs/DATA_SOURCES.md` for data providers,
licences and attribution requirements.

Original development notebooks, large geospatial
files and unnecessary event-level information
are excluded from public distribution.

### Documentation

All six notebooks contain Markdown explanations
of the methodological steps, parameter choices,
scientific interpretation and relevant limitations.
