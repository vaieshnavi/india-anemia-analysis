# Geographical Boundary Data

## Source

The district and state geographical boundaries used in this project were obtained from the **DHS Spatial Data Repository**.

**Dataset:** India 2020 – Subnational Boundaries  
**Repository:** [DHS Spatial Data Repository](https://spatialdata.dhsprogram.com/boundaries/)

## Files Used

Two shapefiles were used:

- `sdr_subnational_boundaries.shp` – State-level (Admin 1) boundaries, containing 36 features.
- `sdr_subnational_boundaries2.shp` – District-level (Admin 2) boundaries, containing 707 features.

## Data Preparation

The district-level geographical boundaries were matched with the NFHS-5 district factsheet data using district and state identifiers.

District and state names were standardised to address spelling differences between the two sources.

The final merged dataset contained 707 district boundaries, with no unmatched records.

## Coordinate Reference System

The geographical data was analysed using EPSG:4326 (WGS 84).

## Important Notes and Limitations

- The boundary dataset is labelled India 2020. Its precise administrative boundary vintage and compatibility with NFHS-5 district definitions have not been independently established.
- A provisional name-based match was made between Chandel in Mizoram in the NFHS-5 data and Saiha in the geographical boundary dataset. This match requires further historical and administrative verification.
- The boundary data was used for geographical visualisation and spatial analysis, not as an independent source of health statistics.

## Original Download

The downloaded archive was named:

`India 2020 DHS - sdr_subnational_boundaries_2026-12-27.zip`

The archive was extracted locally for analysis.
