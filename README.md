# Biblioteca de proyectos cuantitativos

Ocho proyectos originales de investigación financiera, machine learning y supervisión de agentes. Esta es una recopilación de proyectos de terceros; contiene copias saneadas para revisión técnica y documentación en español. No implica autoría ni transferencia de derechos.

## Descargar los ocho proyectos

[Proyectos_Cuantitativos_GitHub_Publico.zip](Proyectos_Cuantitativos_GitHub_Publico.zip) contiene los 116 archivos, incluidos los ocho directorios y el código, con las rutas originales saneadas. Descargá y descomprimí el archivo para acceder a los notebooks, repositorios, dataset y pruebas. Los documentos de integración y validación también están disponibles directamente en la raíz.

## Índice del paquete ZIP
| Carpeta | Proyecto | Función principal |
|---|---|---|
| 01_Prediccion_LSTM | Predicción de precios | Estimar el próximo cierre de un activo. |
| 02_Optimizacion_Carteras | Optimización de carteras | Selección de acciones y distribución de capital. |
| 03_Clustering_Acciones | Agrupación de activos | Identificar similitudes y concentraciones de riesgo. |
| 04_Analisis_Sentimiento | Clasificación de textos | Identificar contenido positivo o negativo. |
| 05_Valoracion_Opciones | Árbol binomial | Calcular el valor teórico de una opción Call. |
| 06_Regimenes_Mercado | Detección de regímenes | Clasificar estados del mercado para adaptar reglas. |
| 07_Gestion_Riesgo | Herramientas de riesgo | Medir riesgo, optimizar cartera y ajustar exposición. |
| 08_Supervision_Agentes | Introspection 180° | Detectar intentos fallidos repetitivos y replantearlos. |

## Documentos generales
- [INTEGRACION.md](INTEGRACION.md): cómo se pueden complementar, solapamientos y requisitos.
- [VALIDACION.md](VALIDACION.md): resultados y límites de las pruebas realizadas.
- `validacion/validar.py` (dentro del ZIP): script reproducible de pruebas locales parciales.
- `validacion/resultados.txt` (dentro del ZIP): salida de ejecución.
- Resumen_Proyectos_Cuantitativos.pdf: resumen anterior de los primeros cinco proyectos (no incluye los tres más recientes).

Cada carpeta contiene un README en español. Los tres repositorios adicionales están descomprimidos bajo codigo_original/. Se eliminaron las copias ZIP de origen y las salidas de notebooks para evitar que reaparezcan identificadores. Se conservan el dataset y las licencias aplicables. Consulta PRIVACIDAD_Y_LICENCIAS.md.

## Alcance
No se trata de un producto financiero terminado ni de una estrategia validada para operar dinero real. Se retiraron metadatos, nombres y enlaces personales detectados; la lógica ejecutable no se modificó, no se instaló ningún agente y no se estableció una conexión con brokers. Los ejemplos históricos de los autores no equivalen a rendimiento verificado.
