# Prediccion de Explotabilidad de Vulnerabilidades

Proyecto de Machine Learning para predecir si una vulnerabilidad de ciberseguridad puede ser explotada, utilizando datos CVE, CVSS, EPSS y el catalogo KEV de CISA.

## Dataset

- **Fuente:** [francescomanzoni/vulnerability-management-datasets](https://www.kaggle.com/datasets/francescomanzoni/vulnerability-management-datasets) (Kaggle)
- **Filas:** 341,439 vulnerabilidades
- **Columnas:** 17 (CVSS, EPSS, KEV, vectores de ataque, etc.)
- **Variable objetivo:** `cisa_kev` (1 = explotada conocida, 0 = no explotada)
- **Desbalance:** 99.52% no explotadas vs 0.48% explotadas

## Modelos evaluados

| Modelo | Recall | Precision | F1-score | Accuracy |
|---|---|---|---|---|
| Regresion Logistica | 0.939 | 0.051 | 0.096 | 0.916 |
| XGBoost | 0.881 | 0.078 | 0.144 | 0.950 |
| Decision Tree | 0.875 | 0.070 | 0.129 | 0.944 |
| SVM | 0.844 | 0.065 | 0.121 | 0.942 |
| Random Forest | 0.762 | 0.136 | 0.231 | 0.976 |

**Metrica prioritaria:** Recall (minimizar falsos negativos en ciberseguridad).

## Analisis adicionales

- **SMOTE:** Tecnica de oversampling sintetico para balancear la clase minoritaria
- **Threshold:** Analisis del trade-off Precision vs Recall al variar el umbral de clasificacion
- **scale_pos_weight:** Analisis del impacto del parametro de peso en XGBoost

## Estructura del proyecto

```
ML_PF/
├── data/
│   └── dataset.csv                  # Dataset original
├── notebooks/
│   └── proyecto_ml_vulnerabilidades.ipynb  # Notebook principal
├── outputs/
│   ├── figuras/                     # 9 graficos generados
│   └── tablas/
│       └── comparacion_modelos.csv  # Tabla comparativa
├── notebook_completo.md             # Version markdown del notebook
├── requirements.txt                 # Dependencias
└── README.md
```

## Instalacion

```bash
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

## Ejecucion

Abre el notebook `notebooks/proyecto_ml_vulnerabilidades.ipynb` en Jupyter y ejecuta las celdas en orden.

```bash
jupyter notebook notebooks/proyecto_ml_vulnerabilidades.ipynb
```

## Dependencias

- pandas, numpy
- scikit-learn, imbalanced-learn
- xgboost
- matplotlib, seaborn
- kagglehub
- jupyter, notebook, ipykernel
