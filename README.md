[README.md](https://github.com/user-attachments/files/36291109/README.md)
# Sistemas predictivos para el monitoreo de la calidad del aire y agua

Código y resultados del proyecto de grado **«Sistemas predictivos para el monitoreo de la calidad del aire y agua: modelos de alerta temprana basados en series temporales y aprendizaje automático»**.

- **Autor:** Fabio Ernesto Ortiz Otálora
- **Asesor:** Rafael Gaitán Ospina
- **Programa:** Especialización en Ciencia de Datos y Analítica, Universidad Nacional Abierta y a Distancia (UNAD), Escuela de Ciencias Básicas, Tecnología e Ingeniería (ECBTI), 2026
- **Metodología:** CRISP-DM

## Alcance

El proyecto entrega el componente analítico de un sistema de alerta temprana de la calidad del aire: el pronóstico a un día del PM2.5 diario en diez departamentos de Colombia (2022–2025) y su evaluación frente a una línea base de persistencia. La calidad del agua (SIRH e IRCA) se caracteriza de forma descriptiva y no se modela. El despliegue operativo queda como trabajo futuro.

## Contenido

| Archivo | Cuaderno en el documento | Contenido |
|---|---|---|
| `1. Proyecto de Grado - Consolidacion- ajuste.ipynb` | Cuaderno 1 | Descarga mensual del SISAIRE, reparación de los días omitidos, reconstrucción de los valores de 2022 y 2023, integración y control de calidad; consolidación de los datos del SIRH. |
| `2. Proyecto de Grado - EDA.ipynb` | Cuaderno 2 | Análisis exploratorio: selección de departamentos, series diarias, comparación con la norma, patrones temporales, meteorología, episodios de PM2.5 alto y calidad del agua. |
| `3. Proyecto de Grado - Modelado.ipynb` | Cuaderno 3 | Persistencia, ARIMA y ARIMAX, Prophet, LSTM y PatchTST (local y global); experimentos de periodo de entrenamiento y periodo atípico; evaluación y métricas de alerta. |
| `resultados/resultados_modelos_final.csv` | Cuaderno 3 | MAE, RMSE, MAPE, R² y mejora frente a la persistencia, por modelo y departamento (Tabla B1 del documento). |
| `resultados/resultados_alerta.csv` | Cuaderno 3 | Umbral (percentil 80), días altos, avisos, precisión, sensibilidad y F1. |
| `resultados/pronosticos_final.csv` | Cuaderno 3 | Pronósticos diarios de cada modelo en el periodo de prueba (julio a diciembre de 2025). |
| `resultados/resultados_grid_configuraciones.csv` | Cuaderno 3 | Resultados de los experimentos de periodo de entrenamiento y periodo atípico. |
| `resultados/anomalia_feb_may_2024.csv` | Cuaderno 2 | PM2.5 medio de febrero a mayo por año y razón del periodo de 2024. |

Los cuadernos se ejecutan en orden: cada uno guarda sus productos en archivos que consume el siguiente. Fueron desarrollados en Google Colab.

## Datos

Los datos originales no se incluyen por su tamaño. Son datos abiertos:

- **SISAIRE (IDEAM):** API de datos abiertos de datos.gov.co, recurso `g4t8-zkc3`.
- **SIRH (IDEAM):** sábanas de datos del Registro de Usuarios del Recurso Hídrico, un archivo por autoridad ambiental.
- **IRCA (Instituto Nacional de Salud, SIVICAP):** datos abiertos por municipio y año.

## Cómo citar

Ortiz Otálora, F. E. (2026). *Cuadernos y archivos de resultados del proyecto Sistemas predictivos para el monitoreo de la calidad del aire y agua* [Código fuente y conjuntos de datos]. GitHub. https://github.com/FabioOrtizO/Proy-Sistemas-predictivos-para-el-monitoreo-de-la-calidad-del-aire-y-agua
