# Data Sources and Availability

All spatial data are processed in the Swiss
coordinate reference system CH1903+ / LV95
(EPSG:2056).

## 1. Digital elevation model

- Dataset: swissALTI3D
- Provider: Federal Office of Topography swisstopo
- Resolution used: 2 m
- Derived terrain resolution: 10 m
- Access: https://www.swisstopo.admin.ch/
- Attribution: Source: Federal Office of Topography swisstopo

Used to calculate slope, aspect, roughness,
topographic position and steep slope fraction.

## 2. Geological data

- Dataset: swissGEOCOVER2D
- Provider: swisstopo
- Access: https://www.swisstopo.admin.ch/

Used to distinguish consolidated bedrock,
lithological groups and unconsolidated deposits.

The geological layers were rasterised at 10 m
for the empirical SAD predictor and distance
calculations.

## 3. Land cover

- Dataset: swissTLM3D
- Provider: swisstopo
- Access: https://www.swisstopo.admin.ch/

Used during the initial training sample
preparation and exploratory modelling.

## 4. Administrative boundaries

- Dataset: swissBOUNDARIES3D
- Provider: swisstopo
- Access: https://www.swisstopo.admin.ch/

Used to delimit the three study areas.

## 5. Climate data

- Datasets: TminD and TmaxD
- Provider: MeteoSwiss
- Temporal resolution: daily
- Spatial resolution: 1 km
- Period: 2016–2025
- Attribution: Source: MeteoSwiss

Data catalogue:

https://data.geo.admin.ch/api/stac/v1/collections/ch.meteoschweiz.ogd-surface-derived-grid/items

Documentation:

https://opendatadocs.meteoswiss.ch/

Potential freeze-thaw days are defined by
daily minimum temperature below 0 degrees C
and daily maximum temperature above 0 degrees C.

The final predictor represents the mean annual
number of potential freeze-thaw days over
the ten-year period.

## 6. Rockfall inventories

Rockfall event inventories were used for
training, external validation and qualitative
assessment.

Study areas:

- Bellinzona: polygon-based inventory
- Maggia: polygon-based inventory
- Heremence: point-based inventory

Official information on the Ticino StorMe inventory:

https://www4.ti.ch/dt/da/sf/temi/pericoli-naturali/pericoli-naturali/catasto-eventi-naturali-storme/storme-catasto-eventi-naturali

The exact original inventory delivery details
and redistribution permissions must be verified.

Raw inventories and derived datasets containing
event locations should not be publicly redistributed
until the applicable permissions are confirmed.

## 7. Terms of use

### swisstopo

https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices

https://www.swisstopo.admin.ch/en/source-reference-ogd-swisstopo

### MeteoSwiss

https://opendatadocs.meteoswiss.ch/general/terms-of-use

The original providers' terms of use remain
applicable to their respective datasets.

## 8. Reproducibility inputs

The lightweight reproduction workflow requires:

### Notebook 06

- data/processed/Final_Training_Input.joblib
- data/processed/Reconstructed_Training_Input.joblib

### Notebook 07

- data/processed/Maggia_Validation_Public.csv
- data/processed/Heremence_Reproducibility_Samples.csv
- models/M1_Geomorphological.joblib
- models/M2_Climate.joblib

Notebooks 02–05 require additional DEM tiles,
geological layers, predictor rasters and
intermediate training datasets.

Large geographic inputs are not automatically
included in the public GitHub repository.

Only datasets with confirmed redistribution
permissions should be made publicly available.

## 9. Data version information

Exact release versions and acquisition dates
should be retained from the original metadata
where available.

Official terms of use reviewed: 11 December 2026.



## Data licences and attribution

Terms reviewed on 13 December 2026.

### swisstopo
Datasets: swissALTI3D, swissGEOCOVER2D,
swissBOUNDARIES3D and swissTLM3D.

Source: © swisstopo

Open geodata may be reused and redistributed
with attribution.

https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices

### MeteoSwiss
Datasets: TminD and TmaxD, 2016–2025.

Source: MeteoSwiss
Licence: CC BY 4.0

Temperature data were processed to calculate
mean annual freeze-thaw frequency.

https://opendatadocs.meteoswiss.ch/general/terms-of-use

### Natural hazard event inventories

Source: geodienste.ch
Natural hazard event cadastre, ID 167.1,
version 1.0.

https://geodienste.ch/services/naturereigniskataster?locale=fr

#### Ticino
Fonte: Amministrazione cantonale - Canton Ticino

Free use with mandatory source attribution,
subject to cantonal terms.

https://www4.ti.ch/dt/sg/sai/ugeo/temi/geoportale-ticino/geoportale/condizioni-utilizzo

Dataset: Extended natural hazard event cadastre
(Naturereigniskataster umfassend), freely accessible.

https://geodienste.ch/services/naturereigniskataster_umfassend

#### Valais
Source: Canton du Valais

The cantonal geodata portal specifies CC BY-SA 4.0.
Dataset-specific conditions must also be respected.

https://www.vs.ch/fr/web/egeo/geodonnees

### Derived data

Training and validation datasets were generated
through spatial sampling, filtering and predictor
extraction.

Original third-party data remain subject to their
respective licences and attribution requirements.
No project-wide software licence overrides these
data licences.
