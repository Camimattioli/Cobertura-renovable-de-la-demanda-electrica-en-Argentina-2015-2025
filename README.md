# Camino al 20 % — Cobertura renovable de la demanda eléctrica en Argentina (2015–2025)

Dashboard en **Power BI** que analiza si Argentina alcanzó la meta de la **Ley 27.191** (20 % de la demanda eléctrica cubierta con energías renovables) y cómo se movieron la generación y la demanda entre 2015 y 2025.

![Portada del dashboard](img/1-portada.png)

## Reporte interactivo

Este README muestra capturas del tablero, pero en Power BI el reporte es totalmente interactivo:

- **Filtros activos** por año, región, tecnología, tipo de energía (renovable / no renovable) y estación del año.
- **Los gráficos y los indicadores se actualizan juntos** al cambiar cualquier filtro.
- **Conclusiones dinámicas:** los textos de respuesta se recalculan con DAX según la selección (por ejemplo, si elegís una región o un año puntual).
- **Navegación por botones** entre las 7 páginas, como si fuera una pequeña app.

## Preguntas que responde

1. **Generación vs. demanda:** ¿cómo evolucionó la generación respecto a la demanda? ¿Alcanza?
2. **Región:** ¿cuánta energía generó y demandó cada región del país?
3. **Tecnologías:** ¿cuánto aportó cada tecnología renovable?
4. **Meta:** ¿se alcanzó el 20 % que fija la ley?

## Hallazgos principales

- La cobertura renovable de la demanda pasó de **~1,9 % en 2015 a ~18,9 % en 2025**: casi 10 veces más.
- En 2025 **no se llegó a la meta**: faltó ~1,1 punto porcentual para el 20 %, per estamos más cerca que el año anterior.
- La **eólica** aporta cerca del **70 %** de la generación renovable de 2025, seguida por la solar (~19 %). Hay mucha dependencia de una sola fuente.
- El **Gran Buenos Aires** es la región con mayor déficit: cubrió solo 55 % de su demanda con generación propia. Los mayores excedentes están en Comahue (generó 4 veces lo que demandó), la provincia de Buenos Aires y el Noreste.

*(Cifras calculadas a partir del modelo del tablero; el período evaluado es 2015–2025.)*

## Estructura del reporte (7 páginas)

| Página | Contenido |
|---|---|
| Portada | Navegación y preguntas guía |
| Generación contra demanda | Generación renovable / no renovable vs. demanda total, y % de demanda cubierta vs. meta del 20 % |
| Región | Generación y demanda por región, demanda por categoría de tarifa |
| Tecnologías | Aporte por tecnología renovable, evolución en el tiempo, Top 3 |
| Meta | Indicador (gauge) de cobertura del último año, brecha vs. meta y variación interanual |
| Conclusiones | Respuesta a cada pregunta, generada dinámicamente con DAX |
| Recomendaciones | Cerrar la brecha en 2026, llevar energía del interior al AMBA, diversificar la matriz |

## Modelo de datos

Esquema en estrella:

- **Hechos:** `Hechos_Generacion_Mensual` (~9.700 filas) y `Hechos_Demanda_Mensual` (~5.300 filas), a nivel mensual
- **Dimensiones:** `Dim_Calendario`, `Dim_Region`, `Dim_Tecnologia`
- Tabla `Medidas` separada para organizar el DAX

![Modelo de datos](img/8-modelo de datos.png)

**Relaciones** (todas muchos-a-uno, con filtro en una dirección: de la dimensión hacia la tabla de hechos):

| Tabla de hechos | Columna | Dimensión | Columna |
|---|---|---|---|
| `Hechos_Generacion_Mensual` | `FECHA` | `Dim_Calendario` | `Fecha` |
| `Hechos_Generacion_Mensual` | `REGION` | `Dim_Region` | `REGION` |
| `Hechos_Generacion_Mensual` | `TECNOLOGIA ID` | `Dim_Tecnologia` | `TECNOLOGIA ID` |
| `Hechos_Demanda_Mensual` | `FECHA` | `Dim_Calendario` | `Fecha` |
| `Hechos_Demanda_Mensual` | `REGION` | `Dim_Region` | `REGION` |

Las dos tablas de hechos comparten las dimensiones de **fecha** y **región**, así que un mismo filtro afecta a generación y demanda a la vez. Eso permite compararlas (cobertura = generación renovable / demanda). La **tecnología** solo se relaciona con la generación, porque la demanda no se clasifica por tecnología.

## Qué hice

**Power Query (ETL)**
- Unión de las bases de demanda y generación por períodos (2015-2018, 2019-2022, 2023-2026) en una sola tabla de hechos
- Limpieza de columnas, tipos de datos y configuración regional `es-AR`
- Agrupación a nivel mensual por región y tecnología
- Filtrado del período 2015–2025 y eliminación de registros sin región o sin tecnología
- Armado de las dimensiones (tecnologías clasificadas según la Ley 27.191, calendario con estaciones)

**DAX**
- Medidas base: generación total, renovable y no renovable; demanda total
- `% Demanda Cubierta Renovable`, `Brecha vs Meta`, `Cobertura Año Anterior` y variación interanual
- Rankings dinámicos con `TOPN` (tecnología líder, región líder)
- Textos de conclusión que cambian con los filtros (`VAR`, `FORMAT`, `CONCATENATEX`)

**Visualización**
- Navegación con botones, segmentadores (año, región, tecnología, estación) y storytelling pregunta → respuesta → recomendación

## Fuente de datos

Datos de generación y demanda eléctrica mensual de Argentina (CAMMESA). *(Completá acá el link o dataset exacto.)*

## Herramientas

Power BI Desktop · Power Query (M) · DAX · Modelado dimensional

## Capturas
```

![Meta](img/2-Meta.png)

![Tecnologías](img/3-Tecnolog%C3%ADa.png)

![Generación vs demanda](img/4-Generaci%C3%B3n%20vs%20demanda.png)

![Región](img/5-Regi%C3%B3n.png)

![Conclusiones](img/6-Conclusiones.png)

![Recomendaciones](img/7-Recomendaciones.png)
```

## Archivos

- `/img`: capturas del dashboard y del modelo de datos

## Autora

**Camila** — Estudiante de la Tecnicatura en Ciencia de Datos e Inteligencia Artificial (ISTEA)
