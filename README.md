# Predicción temprana del rendimiento académico

Proyecto final de **Aprendizaje Automático** (3.º Grado en Ingeniería Matemática, Universidad Francisco de Vitoria).
Autoras: **María Carlota Abad Esteban** y **Adriana Soria Franco**.

Queremos saber si se puede detectar qué alumnos van a suspender (nota final < 10 sobre 20)
**antes de conocer ninguna nota** (escenario A) y cuánto mejora el aviso si añadimos
la **nota del primer trimestre** (escenario B).

## Contenido

| Archivo / carpeta | Qué es |
|---|---|
| `articulo_entrega3.pdf` | **Artículo final** (Entrega 3) |
| `entrega3_final.ipynb` | **Notebook final**: EDA, validación cruzada, ajuste con GridSearchCV, umbral, prueba final, factores, justicia, Matemáticas y regresión |
| `entrega2_eda_y_primeros_modelos.ipynb` | Notebook del primer avance (Entrega 2) |
| `student-por.csv` | Datos de Lengua portuguesa (649 alumnos), conjunto principal |
| `student-mat.csv` | Datos de Matemáticas (395 alumnos), para replicar |
| `figuras/` | Figuras del artículo (se generan al ejecutar el notebook) |

## Cómo reproducir los resultados

### En Google Colab (recomendado)
1. Abrir [colab.research.google.com](https://colab.research.google.com) → **Subir cuaderno** → `entrega3_final.ipynb`.
2. En el panel de archivos (📁) subir `student-por.csv` y `student-mat.csv`.
3. **Entorno de ejecución → Ejecutar todas**. Tarda unos 5 minutos.

### En local
```bash
pip install pandas matplotlib scikit-learn jupyter
jupyter notebook entrega3_final.ipynb
```
Los dos `.csv` deben estar en la misma carpeta que el notebook.

## Reproducibilidad

- Semilla fija `SEMILLA = 42` en la separación de los datos, la validación cruzada y los modelos.
- Resultados obtenidos en Google Colab (versiones de las librerías de noviembre de 2026).
- Con otras versiones de scikit-learn, los resultados del **bosque aleatorio** pueden variar
  ligeramente, porque cambia la forma de generar los árboles al azar. La regresión logística
  y el árbol de decisión dan exactamente los mismos resultados.

## Datos

Cortez, P. (2008). *Student Performance* [conjunto de datos]. UCI Machine Learning Repository.
https://archive.ics.uci.edu/dataset/320/student+performance. Licencia **CC BY 4.0**.

## Uso de inteligencia artificial

Ver el apartado *"Uso de inteligencia artificial"* del artículo.
