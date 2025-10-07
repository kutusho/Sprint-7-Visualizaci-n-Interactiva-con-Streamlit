# Sprint 7 – Visualización Interactiva con Streamlit (Vehículos en EE.UU.)

## 📄 Descripción
Proyecto correspondiente al **Sprint 7 del Bootcamp de Data Analytics – TripleTen**, enfocado en la creación de **visualizaciones interactivas** mediante **Streamlit**.  
El objetivo fue transformar un análisis exploratorio tradicional (EDA) en una **aplicación web dinámica** que permita a cualquier usuario explorar los datos de vehículos en venta en Estados Unidos según sus características principales: precio, kilometraje, tipo, año y condición.

---

## 🎯 Objetivo
Diseñar una aplicación interactiva que facilite la **exploración y análisis visual** de un dataset de automóviles, permitiendo filtrar, comparar y comprender la relación entre variables numéricas y categóricas.

---

## 🧩 Dataset
- **Fuente:** `vehicles_us.csv`
- **Descripción:** conjunto de datos con información sobre vehículos listados para venta en EE. UU.  
- **Variables principales:**
  - `price`: precio en USD  
  - `odometer`: kilometraje  
  - `model_year`, `manufacturer`, `condition`, `fuel`, `type`, `is_4wd`  
  - `days_listed`: tiempo que el vehículo permaneció en venta  

---

## 🧠 Metodología

1. **Limpieza y preprocesamiento de datos**
   - Manejo de valores faltantes en `model_year`, `odometer` y `is_4wd`.  
   - Normalización de tipos de datos y detección de outliers.  

2. **Exploración inicial (EDA)**
   - Histogramas de distribución de precios.  
   - Análisis de correlación entre `price`, `odometer` y `model_year`.  

3. **Construcción de la app con Streamlit**
   - Panel lateral para filtros: fabricante, tipo de vehículo, rango de precios.  
   - Visualizaciones dinámicas con **Plotly** y **Matplotlib**.  
   - Widgets interactivos (selectbox, slider, checkbox) para personalizar vistas.  

4. **Despliegue**
   - App publicada en Streamlit Cloud y vinculada al repositorio.  
   - Interfaz limpia, responsive y con navegación intuitiva.

---

## 📊 Resultados principales

- La aplicación permite analizar más de **50 000 registros** de manera ágil e intuitiva.  
- Se identificaron **patrones claros**:
  - Los vehículos **más nuevos** y con **bajo kilometraje** presentan precios más altos.  
  - Las **SUV** y **pickup trucks** dominan el mercado en volumen y valor medio.  
  - La mayoría de autos con tracción 4WD pertenecen a fabricantes estadounidenses.  
- La herramienta mejora la comprensión del mercado y puede ser usada por analistas o concesionarios.

---

## 📈 Conclusiones
Este proyecto demuestra la importancia de combinar **análisis de datos y visualización interactiva** para comunicar hallazgos de manera efectiva.  
Streamlit permite llevar el análisis más allá del notebook, creando experiencias visuales que facilitan la exploración y la toma de decisiones informadas.

---

## 🧰 Herramientas y tecnologías
- **Lenguaje:** Python  
- **Librerías:** pandas · numpy · plotly · streamlit · matplotlib  
- **IDE:** Jupyter Notebook / VS Code  
- **Despliegue:** Streamlit Cloud  
- **Control de versiones:** Git + GitHub  

---
