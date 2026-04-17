# herramientasbasicas-IGNACIO_BARTOLOME
TRABAJO FINAL  HERRAMIENTAS BASICAS PARA EL ANALISIS DE DATOS
# Trabajo Final Integrador: Análisis de la Gira Oasis Live '25
**Curso:** Herramientas Básicas para el Análisis de Datos  
**Alumno:** Ignacio Bartolomé  
---

## 1. Descripción del Proyecto
Este proyecto realiza un análisis exhaustivo de la gira de reunión de la banda Oasis programada para el año 2025. El objetivo es evaluar el impacto económico y la distribución de la asistencia a nivel global, identificando los mercados más rentables y la escala de los eventos.

### Pregunta de Investigación:
> ¿Cuál es el impacto económico y de asistencia estimado de la gira "Oasis Live '25" a nivel global y cómo se distribuye por regiones?

---

## 2. Dataset Utilizado
*   **Origen:** [Kaggle - Oasis Live '25 Dataset](https://kaggle.com)
*   **Volumen:** 41 registros (conciertos) con 12 variables clave.
*   **Variables principales:** Fecha, Ciudad, País, Estadio, Asistencia estimada y Recaudación estimada (USD).

---

## 3. Tecnologías Utilizadas
*   **Python:** Para la limpieza de datos y análisis exploratorio (Pandas).
*   **Plotly:** Para la creación de un dashboard interactivo 
*   **GitHub:** Para el control de versiones y documentación del proyecto.
*   **Google Colab:** Entorno de desarrollo para la ejecución del código.

---

## 4. Análisis y Visualizaciones (Dashboard)
El análisis se centró en tres pilares fundamentales:
1.  **Distribución Geográfica:** Se mapearon los conciertos identificando una fuerte concentración en el Reino Unido e Irlanda.
2.  **Rentabilidad por Ciudad:** Se generó un ranking de ingresos donde ciudades como Londres y Manchester lideran el impacto económico.
3.  **Correlación Asistencia/Recaudación:** Se analizó cómo la escala de los estadios influye directamente en los ingresos proyectados por fecha.

---

## 5. Conclusiones
A partir del análisis de los datos, se concluye que:
*   La gira "Oasis Live '25" es un fenómeno masivo con una asistencia promedio que supera los 50.000 fans por noche.
*   Existe una correlación directa entre la ubicación geográfica (Reino Unido) y el éxito comercial, aunque la expansión a mercados internacionales muestra una diversificación de ingresos saludable para la banda.
*   Los datos procesados no presentaron valores atípicos (outliers) negativos, lo que indica una alta demanda constante en todas las locaciones programadas.

---

## 6. Estructura del Repositorio
*   `/data`: Contiene el dataset original y el limpio.
*   `/notebooks`: Incluye el archivo `.ipynb` con todo el proceso de limpieza y gráficos.
*   `README.md`: Documentación del proyecto.
