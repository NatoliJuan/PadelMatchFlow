# PadelMatchFlow

![PadelMatchFlow](img/PadelMatchFlow.png)

PadelMatchFlow es un proyecto de análisis de partidos de pádel que combina visión por computador, datos de tracking y métricas tácticas para extraer información accionable sobre el juego. El objetivo es pasar de los vídeos en bruto a insights claros sobre posiciones, sincronía de la pareja y patrones de intercambio.

## 🎯 Objetivo del proyecto

- Analizar un partido de pádel a partir de datos ya extraídos (anotaciones tipo COCO, posiciones de la bola, etc.).
- Estudiar cómo se posicionan los jugadores, cómo se mueven en pareja y cómo se relaciona la posición de la bola con la táctica.
- Construir un flujo de trabajo reproducible (notebooks + estructura de datos) que sirva como base para futuros análisis de partidos.

> Nota: este proyecto **no incluye** el modelo de detección de poses ni el proceso de extracción de datos desde vídeo, sino que parte de los datos ya generados (JSON/CSV/pickle) para centrarse en el análisis.

## 🧩 Flujo de trabajo

1. **Preparación de datos**  
   Unificación de las distintas fuentes (anotaciones, tracking de jugadores, posición de la bola) en un único dataset estructurado y listo para análisis.

2. **Análisis exploratorio (EDA)**  
   - Distribución de golpes.
   - Zonas de la pista más utilizadas.
   - Patrones básicos de intercambio y duración de puntos.

3. **Sincronía de la pareja**  
   - Distancias entre los dos jugadores de una misma pareja.
   - Alineaciones y desajustes en defensa y ataque.
   - Momentos de “desorden” en la pareja y su relación con el desarrollo del punto.

4. **Relación bola–posicionamiento**  
   - Relación entre la posición de la bola y la colocación de la pareja inferior.
   - Zonas del campo donde la pareja se descoloca más.
   - Situaciones típicas de ataque/defensa según la altura y profundidad de la bola.

## 📁 Estructura del repositorio

```text
PadelMatchFlow/
├── data/
│   ├── raw/                  # Datos originales (anotaciones, tracking, etc.)
│   ├── processed/            # Pickle/CSV generados por los notebooks
│   └── .gitkeep
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_pair_synchrony.ipynb
│   ├── 04_ball_pair_position.ipynb
│   └── .gitkeep
├── img/
│   ├── PadelMatchFlow.png
│   └── .gitkeep
├── src/                      # (Opcional) Funciones reutilizables
├── README.md
└── requirements.txt
```

> Nota: los vídeos originales no se suben al repositorio; solo los datos derivados (pickle/CSV) necesarios para reproducir el análisis.

## 🗂️ Notebooks principales

- `01_data_preparation.ipynb`: carga de datos, limpieza y creación del dataset final para análisis.
- `02_eda.ipynb`: análisis exploratorio del partido (golpes, zonas de pista, patrones generales).
- `03_pair_synchrony.ipynb`: análisis de la sincronía de la pareja (distancias, alineaciones, desajustes).
- `04_ball_pair_position.ipynb`: relación entre posición de la bola y colocación de la pareja inferior.

## 🧠 Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- (Datos de entrada generados previamente con modelos de visión por computador)

## 🚀 Próximos pasos (ideas)

- Añadir más partidos para comparar patrones entre diferentes parejas/niveles.
- Incorporar métricas avanzadas (probabilidad de ganar el punto según situación).
- Explorar visualizaciones interactivas (dashboards) para entrenadores y jugadores.

---

Cualquier sugerencia o idea de mejora es bienvenida.  
Este proyecto forma parte de mi portfolio como **Junior Data Analyst / Junior Data Scientist**.
