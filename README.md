# Análisis Ejecutivo de Ventas y Rentabilidad — Superstore (Power BI)

Dashboard ejecutivo interactivo diseñado para monitorear el desempeño comercial, la evolución mensual de ingresos y la rentabilidad por categoría y segmento de clientes.

![Vista general del dashboard](Dashboard_Superstore.jpg)

## Objetivos del Proyecto
- Consolidar los indicadores clave de rendimiento (KPIs): **Ventas Totales ($2.30M)**, **Utilidad Total ($286.40K)**, **Margen de Rentabilidad (12.47%)** y **Total de Pedidos (5,009)**.
- Identificar patrones estacionales y picos de facturación mediante series temporales mensuales.
- Detectar oportunidades de optimización de márgenes comparando ventas vs. utilidad por categoría de producto.

## Arquitectura y Herramientas
- **Modelado de Datos:** Esquema en estrella (*Star Schema*), compuesto por una tabla de hechos (`fact_ventas`) y dimensiones de clientes (`dim_clientes`), fecha (`dim_fecha`), geografía (`dim_geografia`) y productos (`dim_productos`).
- **Power BI & DAX:** Creación de medidas dinámicas (`DISTINCTCOUNT`, `SUM`, ratios de margen y formato personalizado).
- **UI/UX:** Diseño minimalista en escala de grises y tarjetas blancas con jerarquía visual orientada a la toma de decisiones ejecutivas.

## Principales Hallazgos (Insights)
- **Estacionalidad:** Los picos máximos de ventas y utilidad se concentran en el último trimestre de cada año (septiembre–diciembre), alcanzando su punto más alto en noviembre–diciembre de 2016.
- **Rentabilidad por Categoría:** *Technology* lidera tanto en ingresos como en utilidad neta, mientras que *Furniture* presenta un volumen de ventas alto pero un margen significativamente reducido.
- **Concentración por Segmento:** El segmento *Consumer* representa más de la mitad de la facturación total (**50.56%**), seguido por *Corporate* (**30.74%**) y *Home Office* (**18.70%**).

## Archivos del Repositorio
- `Dashboard_Superstore.pbix`: Archivo fuente interactivo de Power BI Desktop.
- `Dashboard_Superstore.pdf`: Exportación ejecutiva en alta resolución vectorial.
- `Dashboard_Superstore.jpg`: Vista previa del tablero.
