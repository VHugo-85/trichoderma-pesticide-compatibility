# Compatibilidad de *Trichoderma* spp. con plaguicidas

Análisis estadístico en R y reporte reproducible sobre el efecto de distintos ingredientes activos sobre el crecimiento radial y la esporulación de *Trichoderma* spp.

## Vista rápida

- **Reporte HTML:** [`analisis_tricho_pesticide.html`](analisis_tricho_pesticide.html)
- **Código fuente:** [`analisis_tricho_pesticide.qmd`](analisis_tricho_pesticide.qmd)
- **Datos:** [`esporas_germinadas.xlsx`](esporas_germinadas.xlsx)

## Objetivo

Evaluar la compatibilidad de *Trichoderma* spp. con azufre, glyphosate, oxamyl y *Cinnamomum verum*, comparándolos con un testigo sin plaguicida.

El estudio analiza dos respuestas:

1. **Crecimiento radial micelial** a las 24, 48, 72 y 96 horas.
2. **Esporulación o viabilidad** a las 9, 12, 15 y 18 horas.

## Métodos estadísticos

El diagnóstico de normalidad y homogeneidad de varianzas determinó el uso de métodos no paramétricos:

- Pruebas de Kruskal-Wallis para comparar tratamientos.
- Pruebas de Dunn con ajuste de valores p para comparaciones post hoc.
- Pruebas de Wilcoxon para comparaciones frente al testigo y entre tiempos.
- Prueba de Friedman y comparaciones de Nemenyi para datos pareados por tratamiento.
- Resúmenes por mediana e intervalo intercuartílico.
- Comparación del crecimiento acumulado mediante AUDPC.

## Contenido del repositorio

```text
.
├── analisis_tricho_pesticide.qmd  # Informe reproducible en Quarto
├── analisis_tricho_pesticide.html # Informe renderizado
├── esporas_germinadas.xlsx        # Datos de crecimiento y esporulación
├── LICENSE                        # Licencia MIT
└── README.md
```

El archivo Excel contiene dos hojas:

| Hoja | Variable |
|---|---|
| `crecimiento_radial` | Crecimiento radial del micelio |
| `viabilidad ` | Esporulación o viabilidad |

## Requisitos

Se recomienda utilizar RStudio o una instalación de R con Quarto.

- R 4.2 o posterior
- Quarto
- Paquetes de R: `readxl`, `dplyr`, `purrr`, `ggplot2`, `car`, `tidyr`, `rstatix`, `multcompView` y `PMCMRplus`

Instale los paquetes desde R:

```r
install.packages(c(
  "readxl", "dplyr", "purrr", "ggplot2", "car",
  "tidyr", "rstatix", "multcompView", "PMCMRplus"
))
```

## Reproducir el análisis

1. Clone el repositorio:

```bash
git clone https://github.com/VHugo-85/trichoderma-pesticide-compatibility.git
cd trichoderma-pesticide-compatibility
```

2. Abra una terminal en la raíz del proyecto.

3. Renderice el informe:

```bash
quarto render analisis_tricho_pesticide.qmd
```

También puede abrir `analisis_tricho_pesticide.qmd` en RStudio y ejecutar **Render**.

Para reproducir el archivo `.qmd`, ajuste en el código la ruta local del archivo Excel si corresponde. El archivo está incluido en la raíz del repositorio.

## Autor

**Víctor Hugo Rodríguez Salguera**

## Licencia

Este proyecto se distribuye bajo la [Licencia MIT](LICENSE).
