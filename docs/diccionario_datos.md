# Diccionario de datos

## 1. Objetivo

Este documento describe las principales variables e indicadores utilizados en el proyecto de análisis financiero comparativo de BCP, Interbank, CMAC Huancayo y CMAC Piura durante el periodo 2020–2025.

Su finalidad es facilitar la comprensión de los datos y los criterios empleados en los dashboards de Power BI.

## 2. Variables de identificación

| Variable | Descripción |
|---|---|
| Entidad financiera | Nombre de la institución analizada. |
| Año | Año correspondiente al registro financiero. |
| Moneda | Moneda en la que se presenta la información: moneda nacional (MN) o moneda extranjera (ME). |
| Categoría | Clasificación de la información, según el reporte analizado. |

## 3. Indicadores financieros

| Indicador | Descripción | Interpretación |
|---|---|---|
| ROE | Rentabilidad sobre el patrimonio. | Mide la rentabilidad generada respecto al patrimonio de la entidad. |
| ROA | Rentabilidad sobre los activos. | Mide la capacidad de los activos para generar resultados. |
| Morosidad | Proporción de créditos atrasados respecto a la cartera de créditos, según la definición SBS utilizada. | Un mayor valor representa una mayor proporción de créditos atrasados. |
| Liquidez | Ratio de liquidez publicado por la SBS. | Permite evaluar la disponibilidad de recursos líquidos según la definición regulatoria. |
| Apalancamiento | Pasivo total dividido entre patrimonio. | Expresa la relación entre las obligaciones y los recursos propios. |
| Eficiencia operativa | Gastos administrativos divididos entre margen financiero bruto. | Un menor resultado representa una menor proporción de gastos administrativos respecto al margen financiero bruto. |
| Cobertura de provisiones | Provisiones divididas entre créditos atrasados. | Permite evaluar el nivel de cobertura de la cartera atrasada mediante provisiones. |
| Crecimiento de activos | Variación porcentual de los activos respecto al año anterior. | Permite observar la expansión o reducción del tamaño de la entidad. |

## 4. Variables de tasas de interés

| Variable | Descripción |
|---|---|
| Tasa activa | Tasa de interés cobrada por las entidades financieras en sus operaciones de crédito. |
| Tasa pasiva | Tasa de interés pagada por las entidades financieras por los depósitos captados. |
| Moneda nacional (MN) | Operaciones expresadas en soles. |
| Moneda extranjera (ME) | Operaciones expresadas en moneda extranjera. |
| Categoría de tasa | Clasificación de las tasas según el tipo de operación o producto financiero. |
| Estado del valor | Identifica si el registro corresponde a un valor publicado y considerado en el análisis. |

## 5. Indicadores derivados

### Apalancamiento

**Fórmula:**

Pasivo total / Patrimonio

### Eficiencia operativa

**Fórmula:**

Gastos administrativos / Margen financiero bruto

### Cobertura de provisiones

**Fórmula:**

Provisiones / Créditos atrasados

### Crecimiento de activos

**Fórmula:**

(Activos del año actual / Activos del año anterior - 1) × 100

El crecimiento de activos para 2020 no se presenta debido a que el análisis comienza en ese año y no se considera el cierre de 2019.

## 6. Consideraciones de interpretación

- Los indicadores ROE, ROA y morosidad corresponden a valores publicados por la SBS.
- Los indicadores calculados utilizan las fórmulas especificadas en la metodología del proyecto.
- Las tasas mostradas corresponden al promedio aritmético simple de los valores publicados disponibles.
- Los valores financieros deben interpretarse considerando las diferencias de tamaño y características de cada entidad.
- La información de CMAC Piura debe analizarse considerando la incorporación del bloque patrimonial de CMAC Sullana en 2024.
