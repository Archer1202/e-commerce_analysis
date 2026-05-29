# Análisis de ventas E-commerce Global

Proyecto de análisis exploratorio y descriptivo sobre ventas globales de e-commerce, desarrollado en Python a partir de un dataset transaccional con información de pedidos, clientes, regiones, productos, descuentos, costos de envío, métodos de pago y rentabilidad.

El objetivo principal del proyecto es transformar datos comerciales en hallazgos útiles para la toma de decisiones, identificando qué mercados, categorías, productos y segmentos aportan mayor valor al negocio, así como posibles áreas de mejora relacionadas con descuentos, logística y margen de ganancia.

## Objetivo del proyecto

Analizar el desempeño comercial de una operación global de e-commerce para responder preguntas de negocio como:

- ¿Cuáles son las regiones y países con mayores ventas?
- ¿Qué categorías y productos generan más ingresos y rentabilidad?
- ¿Cómo se comportan las ventas a lo largo del tiempo?
- ¿Qué segmentos de cliente concentran el mayor valor comercial?
- ¿Qué métodos de pago predominan en las compras?
- ¿Cómo impactan los descuentos en la ganancia obtenida?
- ¿Dónde existen oportunidades para optimizar inventario, promociones y costos de envío?

## Herramientas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- HTML para dashboard exploratorio
- CSV como formato de salida para reportes y herramientas externas

## Dataset

El archivo base utilizado es `global_ecommerce_sales.csv`, el cual contiene 2,000 órdenes registradas entre el 2 de enero de 2023 y el 31 de diciembre de 2025.

Entre las variables principales se encuentran:

- Fecha de orden
- Segmento de cliente
- País y región
- Categoría y nombre del producto
- Cantidad vendida
- Precio unitario
- Porcentaje de descuento
- Ventas totales
- Costo de envío
- Ganancia
- Método de pago

## Preparación de datos

Antes del análisis se realizó un proceso de limpieza y transformación para asegurar que los cálculos fueran consistentes:

- Conversión de `Order_Date` a formato de fecha.
- Validación de columnas monetarias como variables numéricas.
- Creación de variables temporales como año, mes y trimestre.
- Cálculo de venta bruta antes de descuento.
- Estimación del monto descontado.
- Cálculo de ganancia neta después del costo de envío.
- Cálculo del margen de ganancia por venta.
- Exportación de archivos limpios y tablas agregadas para análisis posterior.

## Indicadores principales

| Indicador | Resultado |
|---|---:|
| Periodo analizado | 2023-01-02 a 2025-12-31 |
| Órdenes analizadas | 2,000 |
| Ventas totales | $484,559.34 |
| Ganancia total | $158,872.32 |
| Margen de ganancia general | 32.8% |
| Ticket promedio | $242.28 |
| Descuento promedio | 8.57% |

## Hallazgos del análisis

### Desempeño por región

Europa fue la región con mayor volumen de ventas, alcanzando $137,006.20. Sin embargo, al considerar América como un bloque compuesto por Norteamérica y Sudamérica, el continente americano supera de forma importante el desempeño europeo.

Norteamérica destaca especialmente por mantener un margen de ganancia de 33.8%, ligeramente superior al de Europa. Esto indica que, además de tener un volumen alto de ventas, conserva una rentabilidad saludable.

### Desempeño por país

México fue el país con mayores ventas, seguido por Canadá y Estados Unidos. Los tres países presentan márgenes cercanos al 33.8%, lo que sugiere un comportamiento comercial sólido y rentable.

Un punto relevante es que México también aparece entre los países con mayor porcentaje promedio de descuento. Esto puede indicar que el mercado mexicano responde favorablemente a promociones, por lo que conviene evaluar estrategias comerciales que mantengan el volumen de ventas sin deteriorar el margen.

### Desempeño por categoría

La categoría con mayor venta acumulada fue Furniture, con $256,274.68. Su desempeño supera ampliamente a Technology, la segunda categoría con mayor venta.

Aunque Furniture lidera en ingresos, Clothing & Accessories presenta el margen de ganancia más alto, con 37.6%. Por otro lado, Office Supplies registra el margen más bajo, con 17.1%, por lo que representa una categoría que requiere revisión en costos, precios o descuentos.

### Desempeño por producto

El producto con mayor recaudación fue Standing Desk Converter, con $46,614.22 en ventas. Este producto registró 215 unidades vendidas en 57 órdenes, pero su margen de ganancia fue de 31.5%, menor al de otros productos líderes.

Ergonomic Office Chair también destaca, ya que fue el segundo producto con mayor venta acumulada y logró un margen de 33.3% con menos órdenes y menos unidades vendidas. Esto lo convierte en un producto atractivo desde el punto de vista comercial, ya que combina alto ingreso con mejor eficiencia de rentabilidad.

### Evolución temporal

El análisis mensual muestra picos relevantes en octubre de 2023 y octubre de 2024, mientras que en 2025 el mayor desempeño se presentó en julio. Este comportamiento puede servir como referencia para planear inventario, campañas comerciales y disponibilidad de productos durante meses de alta demanda.

### Segmento de cliente

El segmento Consumer fue el más importante en ventas, con $256,287.74, y también obtuvo el margen de ganancia más alto entre los segmentos principales, con 34.1%.

Esto confirma que el consumidor final representa el núcleo más fuerte del negocio, tanto por volumen de compra como por rentabilidad.

### Método de pago

Credit Card fue el método de pago más utilizado, con $192,717.89 en ventas, seguido por PayPal con $143,112.87. Esta distribución muestra la importancia de mantener una experiencia de pago sencilla, confiable y optimizada para tarjetas y billeteras digitales.

### Relación entre descuento y ganancia

El análisis confirma que, a mayor descuento, la ganancia tiende a disminuir. Aun así, una parte importante de las ventas se realiza sin descuentos altos, lo que permite conservar un margen general favorable.

Este hallazgo sugiere que los descuentos deben utilizarse de forma estratégica, priorizando productos o mercados donde realmente impulsen volumen adicional sin comprometer la rentabilidad.

## Recomendaciones de negocio

1. Priorizar inventario y campañas comerciales en regiones con alto desempeño, especialmente Europa y Norteamérica.
2. Fortalecer las estrategias comerciales en México, Canadá y Estados Unidos, ya que combinan altos ingresos con márgenes saludables.
3. Revisar la estrategia de descuentos en México para mantener su alto volumen de ventas sin afectar la rentabilidad.
4. Impulsar la categoría Furniture por su peso en ventas, pero monitorear su margen frente a categorías más rentables como Clothing & Accessories.
5. Analizar oportunidades de optimización en Office Supplies, debido a su bajo margen de ganancia.
6. Promover productos líderes como Standing Desk Converter y Ergonomic Office Chair mediante bundles, campañas cruzadas o recomendaciones personalizadas.
7. Planificar campañas e inventario considerando los meses de mayor demanda detectados en el análisis temporal.
8. Optimizar la experiencia de pago con foco en Credit Card y PayPal, al ser los métodos más utilizados.
9. Evaluar costos de envío por región para identificar mercados donde la logística pueda estar reduciendo la ganancia neta.
10. Utilizar las tablas agregadas como base para dashboards en Power BI, Tableau Public o herramientas internas de seguimiento.

## Archivos generados

El notebook genera archivos de apoyo para facilitar la reutilización del análisis:

```text
outputs_notebook/
  clean_global_ecommerce_sales.csv
  dashboard_ecommerce.html
  summary_by_category.csv
  summary_by_country.csv
  summary_by_month.csv
  summary_by_payment.csv
  summary_by_product.csv
  summary_by_region.csv
  summary_by_segment.csv
```

También existe una carpeta `outputs/` con versiones adicionales de resúmenes, diccionario de datos, métricas generales y dashboard HTML.

## Cómo ejecutar el proyecto

1. Abrir el notebook `ecommerce_analysis.ipynb`.
2. Ejecutar las celdas en orden.
3. Revisar las visualizaciones y conclusiones por apartado.
4. Consultar los archivos exportados en `outputs_notebook/`.
5. Abrir `dashboard_ecommerce.html` para visualizar el dashboard generado.

## Valor del proyecto

Este proyecto demuestra un flujo completo de análisis de datos aplicado a un caso de negocio: carga de información, limpieza, transformación, análisis exploratorio, visualización, interpretación de resultados y generación de entregables reutilizables.

Además de mostrar habilidades técnicas en Python y análisis de datos, el proyecto traduce los resultados en recomendaciones prácticas para mejorar decisiones comerciales relacionadas con inventario, promociones, rentabilidad, segmentación y operación logística.
