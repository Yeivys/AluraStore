# 📊 Análisis Unificado de Tiendas

## 🎯 Propósito del análisis
El objetivo de este proyecto es evaluar el desempeño de distintas tiendas a partir de sus datos de ventas.  
El Sr. Juan necesita decidir en qué tienda vender sus productos, para lo cual se analizan múltiples indicadores:

- Ingreso total por cada tienda 💵  
- Ventas por categoría de productos 🛒  
- Valoración media de los clientes ⭐  
- Productos más y menos vendidos 📈📉  
- Coste de envío promedio por tienda 🚚  

Finalmente, se presenta un **informe con recomendaciones** basadas en los hallazgos y visualizaciones.

---

## 📂 Estructura del proyecto

```
AluraLatam.ipynb   # Notebook principal con todo el análisis
README.md                  # Este archivo
```

El notebook está dividido en las siguientes secciones:

1. **Exploración inicial** de los datos.  
2. **Cálculos estadísticos** (ingresos, categorías, productos, valoraciones, envíos).  
3. **Visualizaciones gráficas** para comprender patrones y diferencias entre tiendas.  
4. **Informe final** con la recomendación de la tienda más conveniente.

---

## 📊 Ejemplos de gráficos e insights obtenidos

Durante el análisis se generan gráficos con **Matplotlib**, entre ellos:

- **Barras comparativas** de ingresos totales entre tiendas.  
- **Gráfico circular** de distribución de ventas por categoría.  
- **Barras horizontales** con la valoración media de clientes.  
- **Columnas** destacando los productos más y menos vendidos.  

🔎 **Insights clave**:
- Algunas tiendas concentran mayores ingresos, pero con altos costes de envío.  
- La satisfacción del cliente (valoración media) no siempre coincide con las ventas.  
- Se identifican categorías dominantes que pueden marcar el potencial de cada tienda.  

---

## ⚙️ Instrucciones para ejecutar el notebook

1. **Abrir en Google Colab**  
   - Sube el archivo `analisis_unificado.ipynb` a tu Google Drive.  
   - Ábrelo con Google Colab.

2. **Preparar los datos**  
   - Asegúrate de tener los datasets (`.csv`) de cada tienda disponibles.  

3. **Instalar dependencias** (si no están en Colab ya preinstaladas):  
   ```python
   pip install pandas matplotlib
   ```

4. **Ejecutar todas las celdas** en orden (`Runtime > Run all`).  

5. **Interpretar resultados**  
   - Revisa las salidas gráficas y el informe final.  
   - Identifica la tienda recomendada según los criterios analizados.  

---

✨ Con este notebook el Sr. Juan podrá tomar una **decisión informada** sobre dónde vender sus productos, considerando ingresos, popularidad, satisfacción de clientes y costes operativos.
