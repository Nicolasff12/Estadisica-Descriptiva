# 📊 Análisis Financiero de las Empresas Más Grandes de Colombia

## 📌 Descripción del proyecto

Este proyecto realiza un análisis exploratorio de datos (EDA) sobre las empresas más grandes de Colombia, utilizando R. El objetivo es identificar patrones clave relacionados con el tamaño empresarial, el endeudamiento y la rentabilidad, apoyándose en visualizaciones claras y técnicas estadísticas.

---

## 🎯 Objetivos

* Analizar la distribución de activos de las empresas por región
* Identificar los sectores con mayores ingresos
* Evaluar el nivel de endeudamiento empresarial
* Analizar la rentabilidad de las empresas
* Comparar diferencias regionales en indicadores financieros

---

## 🛠️ Tecnologías utilizadas

* **R**
* **ggplot2** → Visualización de datos
* **dplyr** → Manipulación de datos
* **readxl** → Carga de archivos Excel
* **scales** → Formato de valores numéricos

---

---

## 🔄 Proceso de análisis

### 1. Carga de datos

Se importan los datos desde un archivo Excel que contiene información financiera de empresas.

### 2. Limpieza de datos

* Eliminación de valores nulos
* Validación de consistencia
* Creación de variables clave:

  * **Endeudamiento** = Pasivos / Patrimonio
  * **Rentabilidad** = Ganancia / Ingresos

### 3. Análisis exploratorio

Se generan estadísticas descriptivas para entender el comportamiento de las variables principales.

---

## 📊 Visualizaciones realizadas

### 📈 1. Top sectores con mayores ingresos

Identifica los macrosectores con mayor impacto económico.

### 🗺️ 2. Distribución de activos por región

* Uso de **violin plot + boxplot**
* Aplicación de **escala logarítmica**
* Permite visualizar empresas pequeñas y grandes simultáneamente

### 🏢 3. Tamaño empresarial

Comparación del total de activos entre regiones.

### 💰 4. Endeudamiento por sector

* Promedio de endeudamiento por macrosector
* Identificación de sectores con mayor riesgo financiero

### 📉 5. Endeudamiento por región

Distribución del nivel de deuda de las empresas.

### 📊 6. Rentabilidad por región

Análisis del rendimiento financiero empresarial.

---

## 🧠 Principales hallazgos

* Existe una **alta concentración de activos en pocas empresas grandes**
* Algunas regiones presentan **mayor desigualdad empresarial**
* El endeudamiento varía significativamente entre sectores
* La rentabilidad muestra **alta dispersión**, indicando diferencias en eficiencia empresarial
* No se observa una relación fuerte entre endeudamiento y rentabilidad

---

## 📌 Conclusiones

Este análisis evidencia que:

* El tejido empresarial colombiano es **heterogéneo**
* Existen diferencias marcadas entre regiones y sectores
* Las visualizaciones con escala logarítmica son clave para interpretar correctamente los datos
* Separar variables (endeudamiento y rentabilidad) permite un análisis más claro

---


---

## 📌 Autor

Proyecto desarrollado por **Nataly Vargas, Andres Felipe Vanegas,Nicolás Fonseca**


---

## ⭐ Notas finales

Este proyecto es un ejemplo de análisis exploratorio aplicado a datos reales, enfocado en generar **insights claros mediante visualización efectiva**.
