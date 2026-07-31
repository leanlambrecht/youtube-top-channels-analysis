# ¿Qué hace exitoso a un canal de YouTube?

## Análisis global de suscriptores, vistas, ingresos y patrones geográficos

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Imputation-F7931E?logo=scikitlearn&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-Visualization-4C72B0)

Se analizan los canales de YouTube con mayor cantidad de suscriptores en 2023 para identificar qué tipos de contenido, países y combinaciones de audiencia se asocian con más suscriptores, visualizaciones e ingresos anuales estimados. El proyecto incluye control de calidad de datos, imputación de valores faltantes, tratamiento de observaciones anómalas, análisis descriptivo y visualizaciones.

## Descripción del proyecto

YouTube reúne creadores, audiencias y modelos de monetización muy diferentes. Por eso, el éxito de un canal no se evalúa con una única variable. En este análisis se consideran tres dimensiones:

- **audiencia:** cantidad de suscriptores;
- **alcance acumulado:** visualizaciones de videos;
- **desempeño económico:** mayor ingreso anual estimado.

La dimensión geográfica permite comparar la concentración total de canales y vistas con el desempeño promedio por canal. Esta distinción evita concluir que los países con mayor presencia necesariamente presentan la mejor productividad media.

## Preguntas de investigación

1. ¿Qué canales reúnen la mayor cantidad de suscriptores?
2. ¿Qué tipos de canal concentran más suscriptores y visualizaciones?
3. ¿Qué categorías presentan mayores ingresos anuales estimados?
4. ¿Cómo se distribuyen los canales y sus resultados entre países?
5. ¿La concentración geográfica se mantiene al comparar promedios por canal?

## Datos

El análisis utiliza **Global YouTube Statistics 2023**, con 995 canales y 27 variables. El notebook puede obtener el archivo automáticamente desde Kaggle mediante `kagglehub` o leerlo desde:

```text
data/Global YouTube Statistics.csv
```

El CSV principal no se incluye en el repositorio. Al ejecutar el notebook, se descarga desde la fuente pública si no está disponible localmente.

El análisis inicial utilizó una base auxiliar para completar parte de los países faltantes. Como ese archivo no está disponible en este repositorio, el flujo admite opcionalmente:

```text
data/country_lookup.csv
```

Debe contener las columnas `youtuber` y `country`. Las asignaciones manuales que sí quedaron documentadas se encuentran en `data/country_manual_overrides.csv`. Los casos sin evidencia suficiente se conservan como `Unknown` en lugar de inventar una procedencia.

## Metodología

### 1. Preparación y calidad de datos

- estandarización de nombres de variables;
- revisión de tipos, dimensiones y faltantes;
- imputación de `channel_type` mediante la moda condicionada por categoría;
- tratamiento de `country` mediante fuentes documentadas;
- imputación KNN de suscriptores recientes;
- estimación de vistas recientes mediante tasas por tipo de canal;
- eliminación de registros que no pueden resolverse de manera consistente.

### 2. Tratamiento de observaciones anómalas

El análisis conserva los máximos de suscriptores y vistas porque pueden representar canales realmente excepcionales. En cambio, se revisan valores mínimos incompatibles con una base de canales líderes:

- se conservan canales con más de 10 millones de visualizaciones acumuladas;
- se construye `earn_sus`, relación entre mayor ingreso anual y suscriptores;
- se eliminan relaciones extremadamente bajas según el percentil 0,5;
- se conserva un mayor ingreso anual superior a USD 10.000.

### 3. Análisis descriptivo

Se comparan suscriptores, vistas e ingresos por:

- canal;
- país;
- tipo de contenido;
- combinación entre país y tipo de canal;
- valores totales y valores promedio por canal.

## Resultados principales

La muestra analítica documentada contiene aproximadamente **825 canales**, **44 países** y **14 tipos de canal**.

- T-Series, MrBeast y Cocomelon encabezan el ranking de suscriptores.
- Entertainment y Music dominan en suscriptores y visualizaciones acumuladas.
- Education alcanza una presencia destacada al ordenar las categorías por vistas.
- Entertainment, Music, People y Comedy lideran los ingresos anuales estimados.
- Estados Unidos e India concentran más de la mitad de los canales líderes.
- La concentración se reduce cuando se comparan vistas promedio por canal: aparecen combinaciones destacadas de Turquía, Canadá, Rusia, Pakistán, Alemania, Colombia y Argentina.

![Top 10 canales por suscriptores](assets/figures/04_top_10_subscribers.png)

## Total frente a promedio

Los valores absolutos favorecen a países con más canales y poblaciones más grandes. Sin embargo, al calcular las vistas promedio por combinación de país y tipo de canal, las diferencias se reducen y emergen mercados con menor cantidad de canales pero alto rendimiento medio.

Esta comparación es central para la interpretación: **concentración de volumen no equivale necesariamente a mejor desempeño unitario**.

## Estructura del repositorio

```text
youtube-top-channels-analysis/
├── assets/
│   └── figures/                 # visualizaciones del análisis
├── data/
│   └── country_manual_overrides.csv
├── notebooks/
│   └── youtube-top-channels-analysis.ipynb
├── reports/
│   ├── informe_youtube_top_channels.pdf
│   └── informe_youtube_top_channels.docx
├── results/                     # métricas y tablas documentadas
├── .gitattributes
├── .gitignore
├── README.md
└── requirements.txt
```

## Ejecución

```bash
git clone https://github.com/leanlambrecht/youtube-top-channels-analysis.git
cd youtube-top-channels-analysis
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/youtube-top-channels-analysis.ipynb
```

En Windows, la activación del entorno es:

```bash
.venv\Scripts\activate
```

## Limitaciones

- Los ingresos son estimaciones y no representan estados financieros auditados de los canales.
- La base reúne canales líderes; no representa a la totalidad de creadores de YouTube.
- Las visualizaciones acumuladas y los ingresos máximos anuales corresponden a horizontes temporales diferentes.
- El archivo auxiliar utilizado para parte de la imputación geográfica no está disponible; por eso el repositorio conserva `Unknown` cuando no existe evidencia verificable.
- Las asociaciones observadas son descriptivas y no deben interpretarse como relaciones causales.

## Informe

El informe técnico desarrolla el contexto, la calidad de datos, cada estrategia de imputación, el tratamiento de valores anómalos, los resultados descriptivos, la interpretación geográfica, las limitaciones y los anexos metodológicos.

## Contacto

**Lea Lambrecht**  
[LinkedIn](https://www.linkedin.com/in/lealambrecht/) · [GitHub](https://github.com/leanlambrecht)
