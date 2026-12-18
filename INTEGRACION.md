# Cómo se complementan los ocho proyectos

Esta es una arquitectura conceptual; no existe aún una integración ejecutable entre los repositorios.

## 1. Funciones conectadas

```mermaid
flowchart TD
    A[Datos históricos y noticias] --> B[06 Regímenes de mercado]
    A --> C[03 Clustering de activos]
    A --> D[01 Predicción LSTM]
    A --> E[04 Sentimiento financiero adaptado]
    B --> F[02 Selección y optimización de cartera]
    C --> F
    D -. señales opcionales validadas .-> F
    E -. señales opcionales validadas .-> F
    F --> G[07 Control de riesgo]
    H[05 Valoración de opciones] -. cobertura opcional .-> G
    G --> I[Simulador y ejecución: por desarrollar]
    J[08 Supervisión de agentes] -. controla procesos y errores .-> A
    J -. diagnóstico .-> I
```

En términos simples: el régimen identifica el contexto, el clustering agrupa activos similares, la optimización distribuye capital y riesgo, y los demás modelos aportan señales o herramientas especializadas. Los proyectos 01 y 04 no deben convertirse directamente en órdenes sin validación.

## 2. Matriz de compatibilidad

| Combinación | Relación funcional | Solapamiento o condición |
|---|---|---|
| 02 + 07 | Selección, asignación, métricas y límites de riesgo | Ambos optimizan carteras; unificar el cálculo de pesos y la definición de retornos. |
| 02 + 03 | Grupos de activos y diversificación | Ambos usan clustering; medir el aporte extra del segundo. |
| 02 + 06 | Adaptación de la cartera según estado del mercado | Definir régimen conocido antes de operar. |
| 06 + 07 | Riesgo adaptativo, comparación HMM frente a VIX/VVIX | Comparar y no contar dos veces la misma información de volatilidad. |
| 01 + 06 + 07 | Señales de precio contextualizadas y control de exposición | Validar pronósticos contra una referencia simple y alinear horizontes. |
| 04 + 01/02/06 | Señales textuales como variable adicional | Reentrenar/validar con lenguaje financiero, hora de publicación y activo relevante. |
| 05 + 07 | Valoración de opciones y eventual cobertura | Solo si existen opciones disponibles, datos de volatilidad y modelo adecuado. |
| 08 + todos | Diagnóstico y control del flujo técnico | Supervisión, sin autoridad autónoma sobre dinero u órdenes. |

## 3. Dos configuraciones posibles

**Cartera multiactivo de acciones:** 02 + 03 + 06 + 07. Rebalanceo mensual (o una frecuencia explícita) y control de riesgo entre rebalanceos. Las señales LSTM y de sentimiento pueden evaluarse como módulos opcionales.

**Trading de corto plazo:** 01 + 06 + 07, con 04 como insumo opcional. Requiere modelos entrenados para la frecuencia real y reglas de entrada/salida, comisiones, ejecución y riesgo. El modelo LSTM original es diario, no intradiario.

El proyecto 05 queda especializado para derivados y el 08 para operación técnica, diagnóstico y trazabilidad.

## 4. Requisitos previos

1. Crear una fuente de precios históricos con ajustes uniformes, un universo válido para cada fecha y noticias fechadas.
2. Normalizar formatos, tiempos, unidades y frecuencia. Separar señales (pronósticos) de decisiones (pesos) y permisos de ejecución.
3. Corregir los fallos reproducidos y fijar versiones de dependencias.
4. Ejecutar backtesting cronológico, sin información futura, con costes, formas realistas de ejecución y comparación contra benchmark.
5. Comparar cada módulo añadido frente a una versión base: retorno neto, drawdown, Sharpe, rotación y estabilidad fuera de muestra.
6. Para CFDs añadir spread, financiación, margen y apalancamiento; para opciones validar valoración y coberturas.
7. Probar en simulación antes de considerar cualquier integración con un broker; incorporar límites y autorización fuera del agente.

Los componentes conservados son prototipos independientes; la adaptación e integración descritas no se han implementado.
