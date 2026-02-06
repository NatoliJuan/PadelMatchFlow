# Padel Match Flow

<img src="img/PadelMatchFlow.png" alt="Logo PadelMatchFlow" width="300">

Proyecto de *sports analytics* aplicado a pádel, centrado en entender cómo se mueven la bola y la pareja inferior a lo largo del punto, qué zonas de la pista se ocupan y qué patrones de posicionamiento aparecen según el tipo de golpe.

## Objetivo del proyecto

- Preparar y unificar datos de anotaciones tipo COCO y posiciones de la bola en un dataset limpio listo para análisis. 
- Realizar un análisis exploratorio del partido: distribución de golpes, zonas de la pista y profundidad de los intercambios.
- Analizar la sincronía de la pareja (distancias, alineaciones, desajustes) a lo largo del punto. 
- Relacionar la posición de la bola con la colocación de la pareja inferior a nivel táctico (zonas de profundidad y lateralidad, porcentajes de tiempo y patrones de avance/retroceso).

## Estructura del repositorio

├── data/
│   ├── raw/          # Datos originales (anotaciones, tracking, etc.)
│   ├── processed/    # Pickle/CSV generados por los notebooks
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
├── src/              # (opcional) Funciones reutilizables
├── README.md
└── requirements.txt

> Nota: los vídeos originales no se suben al repositorio; solo los datos derivados (pickle/CSV) necesarios para reproducir el análisis.

## Flujo de trabajo de los notebooks

### 01_data_preparation.ipynb

- Carga las anotaciones COCO y otros datos de partida en distintos DataFrames (anotaciones, categorías, imágenes, etc.).
- Limpia y renombra columnas (por ejemplo, `hasshotx` → `hasshot`, `categoryx` → `category`) para simplificar el trabajo posterior.
- Genera ficheros procesados (`dffinal.pkl`, `dfball.pkl`, etc.) que se guardan en `data/processed/`.

### 02_eda.ipynb

- Realiza el análisis exploratorio del partido a partir de los datos preparados en el notebook 01.
- Normaliza las coordenadas de la bola (`cxnorm`, `cynorm`) y filtra solo los frames donde hay golpe (`hasshot == 1`).
- Clasifica los golpes por zonas verticales (Defensa / Transición / Ataque) mediante cortes en `cynorm`, y calcula conteos y porcentajes por tipo de golpe y zona.
- Genera tablas y gráficos que ayudan a entender en qué zonas de la pista se producen los diferentes golpes.

### 03_pair_synchrony.ipynb

- Carga datos de la pareja inferior (dos jugadores) y de la bola para el partido analizado.
- Calcula métricas de sincronía de la pareja: distancias entre los jugadores, diferencias de profundidad, alineaciones y situaciones de desajuste.
- Analiza cómo varía la colocación conjunta de la pareja a lo largo de los puntos, identificando patrones de movimiento coordinado o descoordinado.

### 04_ball_pair_position.ipynb

- Carga los datos de la pareja inferior y de la bola desde ficheros `dfbottompair.pkl` y `dfball.pkl`.
- Define funciones para clasificar la bola en zonas tácticas: profundidad (fondo / medio / red), lateralidad (izquierda / centro / derecha) y separación por campo propio vs campo rival.
- Une por frame la información de bola y pareja y crea etiquetas combinadas de zona de bola y profundidad de la pareja (por ejemplo, `upmid` + `pairmid`).
- Calcula porcentajes de tiempo que la bola pasa en cada zona y cómo se reparte la profundidad de la pareja en cada una de esas zonas, generando tablas y gráficos de barras.
- Extrae conclusiones descriptivas sobre cuándo la pareja avanza, se mantiene o se hunde en función de la posición de la bola (tanto en campo propio como en campo rival).

## Limitaciones de los datos

En este proyecto solo se analizan los jugadores de la parte inferior de la pista, ya que la posición de la cámara dificulta obtener datos fiables de la pareja superior. Esto condiciona el análisis a la perspectiva de un único lado de la red.
