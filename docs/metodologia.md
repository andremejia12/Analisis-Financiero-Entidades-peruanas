# Metodología del proyecto

## 1. Descripción general

El proyecto tiene como objetivo analizar y comparar la evolución financiera de cuatro entidades del sistema financiero peruano durante el periodo 2020–2025:

- Banco de Crédito del Perú (BCP).
- Interbank.
- CMAC Huancayo.
- CMAC Piura.

El análisis comprende información financiera, indicadores de desempeño y tasas de interés, utilizando herramientas de procesamiento de datos y Business Intelligence.

## 2. Fuentes de información

La fuente principal de información fue la **Superintendencia de Banca, Seguros y AFP (SBS)**, de donde se obtuvieron los reportes estadísticos correspondientes al periodo de estudio.

Se utilizaron archivos relacionados con:

- Estados financieros.
- Indicadores financieros.
- Tasas de interés activas.
- Tasas de interés pasivas.

La información fue organizada por entidad, año y moneda, según la disponibilidad de cada reporte.

## 3. Extracción y procesamiento de datos

Se utilizó Python para automatizar la lectura, extracción y consolidación de los archivos Excel descargados de la SBS.

El procesamiento comprendió:

1. Lectura de los archivos originales.
2. Identificación de las entidades y periodos.
3. Extracción de las variables necesarias.
4. Organización y consolidación de la información.
5. Preparación de los datos para su utilización en Power BI.

También se realizaron comprobaciones de estructura, valores faltantes y consistencia de los datos utilizados.

## 4. Construcción de indicadores

Se trabajó con indicadores publicados por la SBS y otros calculados a partir de la información financiera.

Entre los principales indicadores analizados se encuentran:

| Indicador | Criterio utilizado |
|---|---|
| ROE | Indicador publicado por la SBS. |
| ROA | Indicador publicado por la SBS. |
| Morosidad | Indicador publicado por la SBS. |
| Liquidez | Ratio publicado por la SBS, según moneda. |
| Apalancamiento | Pasivo total / Patrimonio. |
| Eficiencia operativa | Gastos administrativos / Margen financiero bruto. |
| Cobertura de provisiones | Provisiones / Créditos atrasados. |
| Crecimiento de activos | Variación porcentual anual de los activos. |

Los indicadores ROE y ROA se tomaron directamente de las publicaciones de la SBS, sin recalcularlos a partir de los estados financieros.

## 5. Análisis de tasas de interés

Se analizaron las tasas activas y pasivas publicadas por la SBS, diferenciándolas según moneda y categoría.

Para la visualización de las tasas se utilizó el promedio aritmético simple de los valores publicados disponibles, sin ponderación por volumen de operaciones.

Las tasas comerciales se analizaron por separado de las tasas implícitas calculadas a partir de información contable.

## 6. Visualización y análisis

Se utilizó Power BI para construir un modelo de datos y desarrollar dashboards interactivos.

Se emplearon medidas DAX, relaciones entre tablas y filtros para facilitar la comparación entre entidades, años y monedas.

El dashboard se organizó en cinco secciones:

- Metodología y diccionario de datos.
- Análisis financiero.
- Indicadores financieros.
- Tasas de interés.
- Resumen ejecutivo.

## 7. Consideraciones y limitaciones

- El periodo de análisis comprende los años 2020–2025.
- El crecimiento de activos para 2020 no se calcula debido a que se requiere información del cierre de 2019.
- Los resultados de las entidades no deben interpretarse sin considerar sus diferencias de tamaño y tipo de institución.
- CMAC Piura incorporó el bloque patrimonial de CMAC Sullana durante 2024, por lo que algunos cambios en sus cifras deben interpretarse considerando este acontecimiento.
- El promedio de tasas utilizado es aritmético simple y no representa necesariamente la tasa promedio ponderada de las operaciones del sistema financiero.

## 8. Herramientas utilizadas

- **Python:** extracción, procesamiento y consolidación de datos.
- **Pandas y herramientas de lectura Excel:** manipulación de información.
- **Power BI:** modelado, visualización y análisis.
- **DAX:** elaboración de medidas e indicadores.
- **Excel:** almacenamiento y revisión de información.
- **GitHub:** documentación y presentación del proyecto.
