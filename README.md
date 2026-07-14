# 🌾 Análisis Económico de la Producción Agrícola en México (2024)

## 📖 Descripción del proyecto

La agricultura es una de las actividades económicas más importantes de México, ya que contribuye al abastecimiento de alimentos, la generación de empleo y el desarrollo regional. Analizar su comportamiento permite comprender cómo se distribuye la producción, qué cultivos generan un mayor valor económico y cuáles son las regiones con mayor especialización agrícola.

En este proyecto se realizó un análisis exploratorio y económico utilizando la base de datos **Cierre Agrícola Municipal 2024**, publicada por el **Servicio de Información Agroalimentaria y Pesquera (SIAP)**.

Aunque los datos originales se encuentran registrados a nivel municipal, el análisis se desarrolló principalmente mediante agregaciones por entidad federativa y cultivo para identificar patrones productivos y generar información útil para la toma de decisiones.

---

## 🎯 Objetivo

Analizar la producción agrícola en México durante 2024 para responder las siguientes preguntas:

- ¿Qué entidades federativas generaron el mayor valor económico de la producción agrícola?
- ¿Cuáles fueron los cultivos con mayor importancia económica?
- ¿Qué cultivos presentaron el mayor valor económico por hectárea?
- ¿Qué entidades mostraron una mayor eficiencia económica?
- ¿Qué relación existió entre la superficie cultivada, el rendimiento y el valor de la producción?

---

## 📂 Fuente de datos

- **Institución:** Servicio de Información Agroalimentaria y Pesquera (SIAP)
- **Base de datos:** Cierre Agrícola Municipal 2024
- **Cobertura:** Nacional
- **Periodo:** 2024

---

## 🛠️ Herramientas utilizadas

| Herramienta | Uso |
|-------------|-----|
| Python | Análisis de datos |
| Pandas | Limpieza y manipulación |
| NumPy | Operaciones numéricas |
| Matplotlib | Visualización |
| Seaborn | Visualización estadística |
| Jupyter Notebook | Desarrollo del proyecto |

---

## 🔍 Proceso de análisis

El proyecto se desarrolló en las siguientes etapas:

- Importación y exploración inicial de los datos.
- Limpieza y validación del conjunto de datos.
- Revisión de valores nulos y registros duplicados.
- Análisis de valores atípicos.
- Estadística descriptiva.
- Análisis económico por entidad federativa.
- Análisis económico por cultivo.
- Identificación de la especialización agrícola de las principales entidades.
- Construcción del indicador **Valor económico por hectárea**.
- Análisis de correlaciones entre variables.
- Elaboración de conclusiones y recomendaciones.

---

## 📊 Principales hallazgos

- 🌾 **Jalisco** fue la entidad con mayor valor económico de producción, con aproximadamente **117.22 mil millones de pesos**.

- 🌽 **Maíz grano** fue el cultivo con mayor valor económico del país, alcanzando aproximadamente **138.31 mil millones de pesos**.

- 🌸 **Hortensia** registró el mayor valor económico mediano por hectárea (**12.42 millones de pesos por hectárea**), destacando la alta rentabilidad de algunos cultivos ornamentales.

- 📍 **Baja California** presentó el mayor valor económico mediano por hectárea (**144 mil pesos por hectárea**), reflejando una elevada eficiencia económica de su producción agrícola.

- 📈 La superficie sembrada mostró una **correlación positiva moderada (r = 0.460)** con el valor económico de la producción, indicando que otros factores como el tipo de cultivo, el rendimiento y el precio medio rural también influyen significativamente.

---



## 📈 Visualizaciones destacadas

### Entidades con mayor valor económico de producción

La siguiente gráfica muestra las diez entidades federativas con mayor valor económico de producción agrícola durante 2024.

![Top entidades](images/top_estados_valor.png)

### Cultivos con mayor valor económico

El maíz grano, el aguacate y la caña de azúcar se posicionaron entre los cultivos con mayor contribución al valor económico nacional.

![Top cultivos](images/top_cultivos_valor.png)

### Entidades con mayor valor económico por hectárea

Este indicador permitió comparar la eficiencia económica de la producción agrícola entre entidades federativas.

![Top entidades por hectárea](images/top_estados_valor_ha.png)

### Cultivos con mayor valor económico por hectárea

Los cultivos ornamentales destacaron por generar los mayores ingresos por unidad de superficie.

![Top cultivos por hectárea](images/top_cultivos_valor_ha.png)## 📈 Visualizaciones destacadas

### Entidades con mayor valor económico de producción

La siguiente gráfica muestra las diez entidades federativas con mayor valor económico de producción agrícola durante 2024.

![Top entidades](images/top_estados_valor.png)

### Cultivos con mayor valor económico

El maíz grano, el aguacate y la caña de azúcar se posicionaron entre los cultivos con mayor contribución al valor económico nacional.

![Top cultivos](images/top_cultivos_valor.png)

### Entidades con mayor valor económico por hectárea

Este indicador permitió comparar la eficiencia económica de la producción agrícola entre entidades federativas.

![Top entidades por hectárea](images/top_estados_valor_ha.png)

### Cultivos con mayor valor económico por hectárea

Los cultivos ornamentales destacaron por generar los mayores ingresos por unidad de superficie.

![Top cultivos por hectárea](images/top_cultivos_valor_ha.png)

---

## 💡 Conclusiones

El análisis mostró que el desempeño económico de la agricultura mexicana depende no solo de la superficie cultivada, sino también de la especialización regional, el rendimiento de los cultivos y su valor comercial.

Asimismo, se identificó que los cultivos ornamentales generan los mayores valores económicos por unidad de superficie, mientras que estados como Jalisco y Michoacán concentran gran parte del valor económico nacional debido a su diversidad y especialización productiva.

Durante la preparación de los datos se identificó la existencia de diferentes unidades de medida para registrar la producción agrícola (toneladas, plantas, gruesas, manojos, entre otras). Esta característica fue considerada durante el análisis para garantizar comparaciones consistentes e interpretar correctamente los indicadores generados.

---

## 💼 Habilidades demostradas

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Data Validation
- Feature Engineering
- Statistical Analysis
- Data Visualization
- Business Insights
- Python (Pandas, NumPy)
- Matplotlib y Seaborn
- Comunicación de resultados

---

## 📁 Estructura del repositorio

```text
Analisis-Economico-Produccion-Agricola-Mexico-2024/
│
├── README.md
├── analisis_economico_produccion_agricola_mexico_2024.ipynb
├── cierre_agricola_mun_2024.csv
└── images/
```

---

## 👩‍💻 Autor

**Ximena Ornelas López**

Ingeniera Agrónoma | Data Analyst

📍 México

Apasionada por transformar datos en información útil para la toma de decisiones mediante análisis estadístico, visualización de datos y desarrollo de soluciones con Python.