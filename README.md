# Compatibilidad de *Trichoderma* spp. con insecticidas: Análisis de datos en R

Repositorio para el procesamiento, análisis estadístico y visualización de datos sobre la compatibilidad de ***Trichoderma*** spp. frente a insecticidas utilizando **R**.

## Objetivo del proyecto
Evaluar el efecto de distintos insecticidas (y dosis o concentraciones) sobre parámetros como crecimiento micelial, esporulación, germinación o viabilidad de ***Trichoderma*** spp.

## Estructura prevista en R
Cuando trabajes el proyecto en local con R / RStudio, se sugiere organizar los archivos así:

- `data/raw/` — Archivos originales de datos (`.csv` o `.xlsx`) sin modificar.
- `data/processed/` — Datos limpios y tablas resumidas generadas en R.
- `scripts/` — Scripts de R numerados (`01_limpieza.R`, `02_analisis.R`, `03_graficos.R`).
- `output/` — Gráficos (`.png`, `.tiff`, `.pdf`) y tablas de resultados exportadas.
- `.gitignore` — Exclusión de archivos temporales de R (`.RData`, `.Rhistory`, `.Rproj.user`) o datos pesados.

## Paquetes de R previstos
- `tidyverse` (`dplyr`, `ggplot2`, `readr`, `tidyr`) — limpieza, transformación y gráficos.
- `readxl` — importación de hojas de cálculo `.xlsx` (si aplica).
- `agricolae` / `emmeans` / `multcomp` — comparaciones múltiples y letras de significancia (si aplica).
- `drc` — curvas dosis-respuesta o inhibición (si aplica).

```r
install.packages(c("tidyverse", "readxl", "emmeans"))
