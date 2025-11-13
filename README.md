# Cod-size-at-age

Data and analyses for the Pacific cod size-at-age project. This project analyzes the relationship between environmental factors (temperature, location) and Pacific cod growth patterns in the Eastern Bering Sea.

## System Requirements

- R version 3.4.3 or higher
- Compatible with Windows, macOS, and Linux

## Data Files

The project uses 4 main data files:

1. **Age.txt**: Pacific cod otolith ageing data - age in years for individuals subsampled for otolith analyses
2. **Catch.txt**: Pacific cod catches - weight and numbers of cod caught in Bering Sea survey, including station information and environmental variables
3. **Length.txt**: Pacific cod size measurements - length in mm of individuals caught
4. **BeringDepth.txt**: Bathymetry data from the Bering Sea (NOAA repository)
5. **Station_Data_1992_2012.csv**: Additional station data spanning 1992-2012

These data are from the Eastern Bering Sea groundfish survey and span the period 1994-2016.

## R Dependencies

The analysis requires the following R packages:

```r
install.packages(c("mgcv", "maps", "mapdata", "spacetime", "fields", 
                   "nlme", "colorRamps", "itsadug", "RColorBrewer"))
```

## Running the Analysis

Execute the main script:

```r
source("Cod_GitHub_Sept_26_2019.R")
```

Or from the command line:

```bash
Rscript Cod_GitHub_Sept_26_2019.R
```

The script performs GAM (Generalized Additive Models) analyses and generates multiple figures in TIFF format showing:
- Spatial distribution of cod catches
- Temperature effects on growth
- Age-length relationships
- Cohort analyses

## Additional Scripts

- **distance.function.R**: Calculates great circle distance given coordinates
- **vis.gam_COLORS.R**: Custom plotting function for GAM visualizations with color legends

## Output

The script generates multiple figures (Fig1.tiff, Fig2.tif, etc.) showing the results of the spatial and temporal analyses of Pacific cod growth patterns.

## Uso Académico

Este código ha sido actualizado y adaptado para uso en actividades académicas del programa de **Ingeniería en Pesquerías** de la **Universidad Autónoma de Baja California Sur (UABCS)**. El proyecto sirve como material didáctico para el análisis de datos pesqueros utilizando modelos aditivos generalizados (GAM) y técnicas de análisis espacial.

## Agradecimientos

Agradecemos al autor original **lciannel** por desarrollar y compartir este código y los datos asociados. El trabajo original proporciona una base sólida para el análisis de patrones de crecimiento del bacalao del Pacífico en el Mar de Bering. Esta versión adaptada mantiene la estructura y metodología del código original, con modificaciones para compatibilidad multiplataforma y uso educativo.

## Notes

- Original code was developed for macOS; this version has been adapted for cross-platform compatibility
- Graphics windows use `windows()` on Windows and `quartz()` on macOS
- Updated version maintained for educational purposes at UABCS
