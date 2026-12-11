# PrediccionesOcupacionHotelera
# Predicción de ocupación hotelera y calendario de campañas

Proyecto final de Minería de datos. Pronosticamos la ocupación hotelera mensual de 63 destinos de México y detectamos los **meses valle** (ocupación menor a 40 %) para proponer cuándo y dónde lanzar campañas.

## Equipo
- Rosa Gutierrez
- Daniela Vazquez
- Ana Sofia Conde
- Andrea Cardalda


## Datos
- **Fuente:** Compendio Estadístico del Turismo en México (CETM), DataTur, Secretaría de Turismo.
- **Periodo:** enero 2024 a diciembre 2025 (`data2024.xlsx` y `data2025.xlsx`).
- **Nivel de análisis:** destino por mes, 63 destinos × 24 meses = 1,512 registros.
- En 2025 el reparto por categoría de hotel fue estimado con el patrón de 2024. Por eso no modelamos a nivel categoría.

## Metodología (CRISP-DM)
1. **Negocio:** metas fijadas antes de modelar: error medio (MAE) de 5 pp o menos y mejor que repetir el año anterior; F1 de meses valle de al menos 0.80; silhouette mayor a 0.25.
2. **Comprensión de los datos:** calidad, estacionalidad y diferencias entre destinos.
3. **Preparación:** limpieza documentada, tasas en lugar de quitar outliers, mes cíclico, rezagos y perfil de cada destino con 2024.
4. **Modelado:**
   - Clustering K-means de destinos (K = 3).
   - Pronóstico con baseline (mismo mes del año anterior), M1 (año anterior + w × tendencia), Ridge, Random Forest y Gradient Boosting.
   - **Partición temporal:** entrenamiento 2024 (756), validación ene–jun 2025 (378), prueba jul–dic 2025 (378), usada una sola vez.
   - **Ajuste:** `GridSearchCV` con `GroupKFold` por mes (4 pliegues). Para M1, backtest de w entre 0 y 1; el mejor fue w = 0.6.
5. **Evaluación:** MAE, intervalo de confianza bootstrap contra el baseline, F1 de valles y validación de negocio.
6. **Despliegue y mantenimiento:** ver abajo.

## Resultados clave
| Resultado | Valor |
|---|---|
| Clusters | 3 perfiles (playas internacionales, baja ocupación, ciudades estables), silhouette 0.30 |
| MAE en prueba | M1 4.48 pp · RF 4.66 · baseline 4.74 · GB 4.74 |
| M1 vs baseline | +0.26 pp, no concluyente (IC 95 % [−0.04, +0.54]) |
| F1 meses valle | 0.86 |
| Lista priorizada | 28 de los 30 destino-mes marcados como más vacíos sí lo fueron |
| Calendario 2026 | 214 de 756 destino-mes en valle |

M1 cumple las metas de error y F1. La mejora significativa sobre el baseline queda como parcial.

## Despliegue y monitoreo
- **En operación:** M1. Random Forest queda como retador y se promueve si gana dos revisiones seguidas.
- **Salidas** (carpeta `salidas/`): `modelo_tendencia.json`, `calendario_campanas_2026.csv` y `modelo_challenger_rf.joblib`. El CSV alimenta un tablero en Excel.
- **Actualización:** mensual.
- **Alerta de error:** MAE móvil de 3 meses mayor a 6.0 pp. En la simulación el máximo fue 4.65.
- **Alerta de cambio en los datos:** PSI mayor a 0.25. Entre 2024 y 2025 fue 0.010.
- **Recalibración:** w cada trimestre y clusters cada año.
- **Piloto:** comparar destino-mes con y sin campaña para medir el impacto real.

## Contenido del repositorio
- `Proyecto_Ocupacion_Hotelera_CRISP_DM.ipynb`: versión final del proyecto, organizada por las 6 fases de CRISP-DM, con evaluación, validación de negocio y propuesta de despliegue.
- `ProyectoFMineria.ipynb`: versión paso a paso del flujo (exploración, clustering, modelos y calendario).

## Cómo correrlo en Google Colab
1. Abre el notebook en Colab (Archivo > Abrir cuaderno > GitHub y pega la URL del repositorio).
2. Ejecuta las celdas en orden (Entorno de ejecución > Ejecutar todas).
3. Cuando lo pida, sube `data2024.xlsx` y `data2025.xlsx`. También puedes ponerlos en una carpeta `data/`.
4. Las gráficas y los archivos de `salidas/` se generan al final.

Librerías: pandas, numpy, scikit-learn, matplotlib, seaborn y openpyxl (todas vienen en Colab).
