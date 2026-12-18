# Validación local de los ocho proyectos

**Fecha:** 18 de diciembre de 2026.  
**Alcance:** inspección del código y pruebas parciales en entorno local. Las pruebas se repitieron después del saneamiento; se observaron los mismos resultados. La lógica de las celdas de código y las funciones se conserva; las salidas de notebooks se limpiaron. No se descargaron cotizaciones, no se reentrenó LSTM ni se reprodujeron los backtests completos. No hay validación de rendimiento de inversión.

## Resultado resumido

| Proyecto | Estado | Evidencia y límite |
|---|---|---|
| 01 LSTM | Parcial / fallo reproducido | Ventana original de entrenamiento correcta, corte final devuelve 59 datos en vez de 60. Sin TensorFlow. |
| 02 Carteras | Parcial / fallos reproducidos | KeyError al eliminar cluster inexistente; se demuestra dependencia de datos futuros y capitalización incorrecta. Sin backtest completo. |
| 03 Clustering | Parcial satisfactorio | K-Means distingue cinco grupos simulados (ARI 1,0); enlace jerárquico funciona sobre esos datos. Sin cotizaciones reales. |
| 04 Sentimiento | Prueba adaptada satisfactoria | 10.662 frases balanceadas; SGD logística 75,19% y SVM 74,11% sobre 2.132 frases. No replicación idéntica ni prueba financiera. |
| 05 Binomial | Call verificada / Put fallida | USD 10,1457358 en ambas versiones y referencia independiente. Parámetro Put no implementado. |
| 06 Regímenes | Parcial / incompatibilidad | Cambio direccional, Naive Bayes y SVM funcionan en ejemplos artificiales; LR necesita ajuste de compatibilidad. HMM no ejecutado. |
| 07 Riesgo | Parcial / defecto de métrica | Retorno anualizado, volatilidad y drawdown verificados en ejemplo; Calmar con signo inconsistente. Algunas funciones pendientes. |
| 08 Agentes | Suite original aprobada | 18/18 tests unitarios originales. Sin instalación ni integración de un agente real. |

## Evidencia técnica seleccionada

- **Carteras:** agregar datos futuros al final de una serie sintética modifica retornos históricos procesados (diferencia máxima 0,0008). Con rendimientos simples +10% y -10%, la capitalización correcta es -1%; la fórmula aplicada en el notebook a los mismos retornos logarítmicos produce aproximadamente -2,0092%.
- **LSTM:** preparación original con 120 cierres artificiales produce 60 muestras de 60 observaciones; el corte final produce una sola muestra de 59 observaciones.
- **Sentimiento:** se empleó el CSV original y la última partición estratificada de cinco del notebook. Se sustituyeron stopwords NLTK por scikit-learn, se ajustó TF-IDF solo con el conjunto de entrenamiento, y se utilizó formato disperso y parámetros compatibles. No se compara directamente como repetición exacta del experimento original.
- **Riesgo:** precios artificiales 100, 120, 90, 110; tres períodos por año en el ejemplo. Rentabilidad +10%, volatilidad 46,15%, máxima caída -25%. Calmar original -0,4: el denominador de la fórmula usa el drawdown negativo en vez de su magnitud.
- **Regímenes:** la serie artificial produjo cinco eventos direccionales. Naive Bayes y SVM predijeron las dos clases de prueba. LogisticRegression(penalty='none') falló con scikit-learn 1.8.0; la alternativa penalty=None entrenó y clasificó los ejemplos. No se corrigieron los originales.

## Entorno y reproducción

Se utilizó Python 3.12.16, NumPy 2.3.5, pandas 2.2.3, scikit-learn 1.8.0 y SciPy 1.17.0. No estaban disponibles TensorFlow, NLTK, yfinance, pandas-datareader, pandas-ta, yahoo_fin, PyPortfolioOpt, hmmlearn, statsmodels, empyrical, pmdarima y ta.

El script incluido ejecuta celdas y funciones seleccionadas de los originales, una adaptación explícita de sentimiento, y la suite original del proyecto de agentes. No descarga datos ni instala el plugin. Requiere Python y los paquetes NumPy, pandas, scikit-learn y SciPy. Desde la carpeta raíz del paquete ejecutar:

```bash
python validacion/validar.py
```

La salida registrada está en validacion/resultados.txt.

**Conclusión de alcance:** la mayoría de estos resultados verifican lógica puntual o confirman errores, no estrategias completas ni capacidad operativa. Para una validación integral se necesitan las dependencias originales o actualizadas, datos históricos adecuados y una metodología de prueba fuera de muestra, con costos.
