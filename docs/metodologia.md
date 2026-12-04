# Metodología del proyecto

## 1. Objetivo y alcance

El proyecto analiza comparativamente el desempeño financiero de cuatro entidades del sistema financiero peruano durante el periodo 2020–2025:

- Banco de Crédito del Perú (BCP).
- Interbank.
- CMAC Huancayo.
- CMAC Piura.

El análisis comprende estados financieros, indicadores financieros y tasas de interés, considerando las diferencias entre banca múltiple y cajas municipales.

## 2. Fuentes de información

La fuente principal fue la Superintendencia de Banca, Seguros y AFP (SBS), mediante sus series estadísticas anuales a diciembre para el periodo 2020–2025. La consulta de información se realizó en noviembre de 2026.

Se utilizaron los siguientes reportes:

| Información | Reporte SBS |
|---|---|
| Estados financieros | B-2201 y C-1101 |
| Indicadores financieros | B-2401 y C-1301 |
| Tasas de interés | FTAMN, FTAME, FTIPMN y FTIPME |

El archivo Excel fuente del proyecto contiene el detalle de los datos y su diccionario completo.

## 3. Tratamiento de la información

Se organizaron los datos por entidad, periodo y moneda, según correspondiera a cada reporte.

Se diferenciaron los indicadores oficiales publicados por la SBS de los cálculos propios realizados a partir de los saldos de cierre de los estados financieros.

Los importes financieros se expresan en millones de soles (S/ millones), según corresponda.

## 4. Indicadores oficiales y cálculos propios

**Indicadores tomados directamente de la SBS:**

- ROE.
- ROA.
- Morosidad.
- Liquidez en moneda nacional.

Estos indicadores se utilizaron sin recalcularlos.

**Indicadores calculados a partir de los saldos de cierre:**

- Crecimiento de activos.
- Apalancamiento.
- Eficiencia operativa.
- Cobertura de provisiones.
- Tasa activa implícita en moneda nacional.
- Costo de fondeo implícito en moneda nacional.
- Brecha implícita de tasas.

Las fórmulas y definiciones se detallan en el diccionario de datos.

## 5. Metodología de tasas de interés

Se analizaron las tasas efectivas anuales (TEA) promedio de las operaciones correspondientes a los últimos 30 días útiles al cierre de diciembre de cada año.

La comparación comprende siete categorías de tasas activas y tres categorías de tasas pasivas presentes en ambos segmentos: banca múltiple y cajas municipales.

Se excluyeron categorías sin presencia en las cajas municipales, como leasing, factoring y comercio exterior, para mantener la comparabilidad.

Se utilizó el promedio aritmético de los valores publicados. En las tasas activas se consideró el promedio general de cada categoría.

Las tasas comerciales se analizaron por separado de las tasas implícitas calculadas a partir de los estados financieros.

## 6. Tratamiento de datos faltantes

Una celda vacía representa ausencia de información publicada por la SBS y no debe interpretarse como un valor igual a cero.

El crecimiento de activos para 2020 no se presenta porque su cálculo requiere el saldo de cierre de 2019, que no forma parte del periodo de análisis considerado.

## 7. Consideraciones para la interpretación

- Las entidades pertenecen a segmentos diferentes y presentan tamaños y características distintas.
- Los indicadores deben interpretarse considerando sus respectivas fórmulas y unidades.
- CMAC Piura incorporó el bloque patrimonial de CMAC Sullana durante 2024. Este hecho debe considerarse al interpretar las variaciones de sus cifras financieras.
- La brecha de tasas implícita es una aproximación basada en ingresos y gastos contables; no representa el margen financiero contable de la entidad.
