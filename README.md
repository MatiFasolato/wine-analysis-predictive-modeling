# 🍷 Wine Analysis & Predictive Modeling

Análisis de las características fisicoquímicas de vinos mediante modelos de regresión lineal y logística.

*Trabajo realizado para el **Taller de Pre-procesamiento de Datos** — Licenciatura en Ciencia de Datos, Universidad Austral.*

---

## 📌 Descripción

La calidad y composición de los vinos depende de múltiples características fisicoquímicas. Este trabajo busca comprender esas relaciones para explicar diferencias entre tipos de vino, aplicando dos enfoques de modelado estadístico sobre un dataset de vinos tintos y blancos sometidos a análisis de laboratorio:

- Un modelo de **regresión lineal múltiple** para explicar la graduación alcohólica en función de sus componentes químicos.
- Un modelo de **regresión logística** para clasificar un vino como tinto o blanco a partir de sus propiedades fisicoquímicas.

## 🎯 Objetivos

- **Regresión Lineal:** analizar los factores asociados a la graduación alcohólica.
- **Regresión Logística:** determinar qué características permiten identificar si un vino es tinto o blanco.

## 📊 Dataset

- **Fuente:** [Kaggle](https://www.kaggle.com/)
- **Descripción:** colección de vinos tintos y blancos sometidos a análisis fisicoquímicos de laboratorio.
- **Registros:** 6.497 originales → 5.320 luego de eliminar 1.177 registros duplicados.
- **Variables:** 13 en total (12 numéricas + 1 dicotómica).

**Variables objetivo**
| Variable | Descripción |
|---|---|
| `graduacion_alcoholica` | Porcentaje de alcohol en el vino (% vol) — respuesta en regresión lineal. |
| `tipo_vino` | Tipo de vino: Blanco o Tinto — respuesta en regresión logística. |

**Variables explicativas**
| Variable | Descripción |
|---|---|
| `acidez_fija` | Ácidos no volátiles que aportan estructura y estabilidad. |
| `acidez_volatil` | Ácidos volátiles; valores altos pueden indicar defectos en la fermentación. |
| `acido_citrico` | Concentración de ácido cítrico que aporta frescura y equilibrio. |
| `azucar_residual` | Azúcar que permanece en el vino tras la fermentación. |
| `cloruros` | Concentración de sales de cloruro presentes en el vino. |
| `dioxido_azufre_libre` | Dióxido de azufre libre disponible como conservante y antioxidante. |
| `dioxido_azufre_total` | Cantidad total de dióxido de azufre presente en el vino. |
| `densidad` | Densidad del vino, relacionada con el alcohol y los azúcares. |
| `ph` | Medida de acidez o alcalinidad: valores bajos indican mayor acidez. |
| `sulfatos` | Concentración de sulfatos asociada a la conservación y estabilidad. |
| `calidad` | Calificación sensorial del vino (valores más altos = mejor calidad). |

## 🔬 Metodología

### 1. Pre-procesamiento
- Renombrado de variables.
- Recodificación de categorías (`tipo_vino`: Blanco / Tinto).
- Verificación de datos faltantes.
- Eliminación de 1.177 registros duplicados, ya que podrían sesgar la estimación de los coeficientes al otorgar peso excesivo a determinadas observaciones.

### 2. Análisis exploratorio de datos (EDA)
- Distribución de la graduación alcohólica (media = 10,55 %, mediana = 10,4 %).
- Distribución de vinos por tipo: 74,5 % blancos (3.961) y 25,5 % tintos (1.359).
- Relación entre densidad y graduación alcohólica: correlación negativa fuerte (r = -0,67).
- Comparación de distribuciones de alcohol entre tintos y blancos.
- Diferencias químicas marcadas entre tipos de vino (acidez volátil, azúcar residual, SO₂ total), con alto potencial predictivo para la clasificación logística.

### 3. Regresión Lineal — Graduación alcohólica
- Ajuste del modelo completo con 10 predictores (R² ajustado = 0,781).
- Selección automática de variables por métodos **Backward**, **Forward** y **Stepwise**, que convergieron al mismo modelo final de 8 predictores (se eliminan `cloruros` y `dioxido_azufre_libre`, no significativas).
- Diagnóstico de supuestos: linealidad, homocedasticidad (Breusch-Pagan), normalidad (Shapiro-Wilk, Anderson-Darling) e independencia (Durbin-Watson).
  - Se detectaron incumplimientos de homocedasticidad y normalidad, atribuibles en parte al gran tamaño muestral (n = 5.320); no se consideraron invalidantes para el objetivo explicativo del modelo.
- Identificación de observaciones atípicas e influyentes (outliers, leverage, Distancia de Cook, DFFITS, DFBETAS).
- Evaluación de una transformación **Box-Cox** (λ óptimo = -0,667): no mejoró el cumplimiento de los supuestos y redujo la interpretabilidad, por lo que se conservó el modelo original.

### 4. Regresión Logística — Tipo de vino
- Partición estratificada train/test (75 % / 25 %: 3.991 / 1.329 observaciones).
- Variable respuesta: `tipo_vino` (Tinto = 1, Blanco = 0).
- Predictores: `acidez_volatil`, `azucar_residual`, `dioxido_azufre_total`, `densidad`, `cloruros`.
- Interpretación mediante Odds Ratios.
- Evaluación con matriz de confusión, accuracy, sensibilidad, especificidad, curva ROC y AUC.

## 🛠️ Tecnologías

- **Lenguaje:** R
- **Formato del análisis:** Quarto (`.qmd`)
- **Ecosistema de librerías:** manipulación y visualización de datos (p. ej. `tidyverse`, `ggplot2`), modelado estadístico y diagnóstico de supuestos (p. ej. `car`, `MASS`, `lmtest`), y evaluación de modelos de clasificación (p. ej. `pROC`, `caret`). El detalle completo de paquetes puede consultarse en el encabezado de [`wine_analysis.qmd`](./analysis/wine_analysis.qmd).


## 📑 Documentación

- Código fuente completo: [`analysis/wine_analysis.qmd`](./analysis/wine_analysis.qmd)
- Reporte renderizado: [`reports/wine_analysis.html`](./reports/wine_analysis.html)

## 🎞️ Presentación

📎 [`presentation/wine_analysis_presentation.pdf`](./presentation/wine_analysis_presentation.pdf)

## 📁 Estructura del proyecto

```
wine-analysis-predictive-modeling/
├── analysis/
│   └── wine_analysis.qmd            # Script principal en Quarto
├── data/
│   └── vinos.csv                    # Dataset original (Kaggle)
├── presentation/
│   └── wine_analysis_presentation.pdf
├── reports/
│   ├── wine_analysis_files/         # Recursos generados al renderizar el .qmd
│   └── wine_analysis.html           # Reporte renderizado
├── .gitignore
└── README.md
```

## 👤 Autor

**Fasolato, Matías**
Licenciatura en Ciencia de Datos — Universidad Austral