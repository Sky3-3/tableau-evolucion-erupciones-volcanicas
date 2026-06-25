# Tableau: Análisis Histórico y Evolución de Erupciones Volcánicas Globales

Este repositorio contiene un proyecto práctico de Business Intelligence desarrollado en **Tableau** enfocado en el análisis exploratorio y secuencial de datos geológicos y climatológicos globales relacionados con erupciones volcánicas. El tablero integra registros históricos estructurados para evaluar la evolución temporal del impacto humanitario (mortalidad), clasificar la destructividad según la morfología del relieve y cuantificar los costos económicos derivados de estos desastres naturales.

---

## 📊 Visualización del Dashboard

Para que tu trabajo se previsualice de forma directa en el repositorio, descarga tu captura de pantalla, guárdala en la raíz con el nombre exacto de `dashboard_volcanes.png` y se enlazará automáticamente aquí:

<img width="1417" height="562" alt="image" src="https://github.com/user-attachments/assets/2cdb3a70-2d11-43dc-92fe-78787d8ca5df" />

🔗 **[Interactuar con el Tablero en Vivo en Tableau Public](https://public.tableau.com/app/profile/maria.del.cielo.robledo/viz/VolcanEruptionEvolution/Dashboard1)**

---

## 📈 Componentes y Métricas del Tablero

El diseño del lienzo organiza las variables críticas a través de un enfoque centrado en la narrativa de datos (*Data Storytelling*) para responder a preguntas clave de impacto ambiental:

### 1. Evolución Temporal del Impacto Humanitario (*Evolution over time*)
* **Línea de Tiempo Histórica:** Gráfico de líneas e indicadores de dispersión cronológica que abarca desde el año 1000 hasta la actualidad. Mapea de forma continua la relación entre las fechas de erupción y las consecuencias críticas de mortalidad, permitiendo identificar patrones estocásticos y picos de fatalidades a lo largo de los siglos.

### 2. Clasificación Morfológica por Índice de Explosividad Volcánica (*VEI*)
* **Análisis de Tipologías de Volcanes:** Gráfico de barras horizontales que desglosa la intensidad destructiva media basándose en la estructura geológica del terreno (*Volcano Type*: Calderas, Conos de ceniza, Volcanes complejos, Escudos, entre otros). Permite auditar qué configuraciones geográficas registran los mayores índices de energía liberada de manera sistemática.

### 3. Evaluación de Consecuencias Socioeconómicas y Daños
* **Mapeo de Pérdidas Materiales:** Integración de etiquetas e información sobre herramientas (*Tooltips*) configuradas de forma dinámica. El modelo resalta cómo los picos extremos en el Índice de Explosividad Volcánica (VEI) se traducen directamente en devastación de infraestructura y grandes pérdidas monetarias globales, facilitando la comprensión del alcance real de las catástrofes naturales.

---

## 🛠️ Conceptos Técnicos Aplicados en Tableau

* **Análisis de Series Temporales Continuas:** Configuración y parametrización de ejes de tiempo dinámicos para procesar registros históricos de amplio espectro cronológico sin perder la resolución de los eventos individuales de los últimos siglos.
* **Segmentación Avanzada por Atributos Geológicos:** Agrupación y ordenamiento de variables categóricas complejas (tipos de volcanes) cruzadas con métricas agregadas continuas (VEI) para estructurar comparativas limpias y legibles.
* **Narrativa de Impacto Dirigida (*Insight Injection*):** Implementación de textos de soporte estratégico dentro del lienzo para guiar al usuario en la interpretación de los datos, conectando los indicadores técnicos de explosividad con las conclusiones de riesgo socioeconómico.
