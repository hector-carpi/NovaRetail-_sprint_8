# NovaRetail-_sprint_8
# 📊 Proyecto 8: Explorando Drivers de Comportamiento en NovaRetail+

## Descripción del proyecto

Este proyecto tiene como objetivo identificar **qué factores del comportamiento del cliente están más asociados con el ingreso anual generado** dentro de la plataforma de comercio electrónico **NovaRetail+** en Latinoamérica.

Se trata de un análisis **exploratorio y correlacional**, enfocado en entender patrones de comportamiento y generar **insights accionables para negocio**, sin asumir causalidad.

---

## 🎯 Objetivos

* Identificar relaciones entre variables de comportamiento y el ingreso generado
* Aplicar distintos métodos de correlación según el tipo de variables
* Detectar posibles correlaciones engañosas
* Traducir hallazgos en recomendaciones de negocio
* Documentar limitaciones del análisis

---

## 🗂️ Dataset

* 📁 Fuente: Dataset simulado de NovaRetail+
* 📊 Registros: 15,000 clientes
* 📌 Variables principales:

  * `visitas_mes`
  * `compras_mes`
  * `gasto_publicidad_dirigida`
  * `miembro_premium`
  * `abandono`
  * `ingreso_anual` (variable objetivo)

---

## 🛠️ Herramientas utilizadas

* Python 🐍
* Pandas
* NumPy
* Seaborn
* Matplotlib
* Jupyter Notebook

---

## 🔎 Metodología

El análisis se desarrolló en 6 etapas:

1. **Carga y exploración de datos**
2. **Limpieza y tipificación de variables**
3. **Visualización (heatmaps y scatterplots)**
4. **Análisis de correlación:**

   * Pearson
   * Spearman
   * Punto biserial
   * V de Cramér
5. **Interpretación de resultados**
6. **Conclusiones y recomendaciones**

---

##  Principales hallazgos

### 1. El ingreso está fuertemente asociado con la frecuencia de compra

* Correlación: **~0.97**
* Insight: El comportamiento transaccional es el principal driver del valor del cliente

---

### 2. Las visitas no garantizan ingresos

* Correlación: **~0.34**
* Insight: Existe una brecha importante de conversión

---

### 3. La publicidad genera tráfico, pero no necesariamente ingresos

* Correlación con ingreso: **~0.20**
* Correlación con visitas: **~0.58**

---

### 4. Usuarios premium generan más valor (ligeramente)

* Correlación: **~0.09**
* Menor abandono relativo

---

### 5. Variables demográficas no son determinantes

* Edad e ingreso del cliente → correlación casi nula

---

## 💼 Implicaciones de negocio

* Priorizar estrategias para **incrementar compras**
* Optimizar **conversión (visitas → compras)**
* Mejorar la **eficiencia del marketing**
* Fortalecer la **propuesta premium**
* Implementar **segmentación basada en comportamiento**

---

## ⚠️ Limitaciones

* Correlación ≠ causalidad
* No se incluyen variables externas relevantes
* Presencia de usuarios con ingreso cero
* Posibles relaciones no lineales no capturadas

---

##  Próximos pasos

* Modelos predictivos (regresión, machine learning)
* Segmentación de clientes (clustering, RFM)
* A/B testing para validar hipótesis
* Optimización de funnels de conversión

---

##  Conclusión

El análisis demuestra que el valor del cliente en NovaRetail+ está determinado principalmente por su **comportamiento de compra**, más que por sus características demográficas o nivel de exposición.

Esto sugiere un cambio de enfoque estratégico hacia:
 **conversión**
 **recurrencia**
 **experiencia del usuario**

---

## 👤 Autor

**Hector Carpinteyro**
Ingeniero Industrial | Data Analyst

---

## ⭐ Nota

Este proyecto forma parte de mi portafolio de análisis de datos, enfocado en la generación de insights de negocio a partir de datos reales/simulados.
