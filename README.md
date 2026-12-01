# 📊 Proyecto de Analítica de Datos & Optimización Salarial y de Rutas (Sprint 8)

¡Bienvenido a este repositorio! Este proyecto presenta una solución integral de análisis de datos corporativos (ficticios/reales) que abarca desde la extracción y curación de datos hasta la integración multivariable con reglas de negocio dinámicas y algoritmos de optimización aplicados.

El proyecto se divide en tres niveles progresivos diseñados con buenas prácticas de ingeniería de software y ciencia de datos.

---

## 🗺️ Estructura del Proyecto

```bash
├── sprint8_complex.xlsx             # Dataset principal de empleados
├── ciutats_context.csv              # Datos contextuales de ciudades europeas
├── politica_salarial.json           # Reglas de negocio para incrementos de sueldo
├── matriu_distancies.xlsx           # Matriz de distancias terrestres entre sedes
├── informe_salarial_consolidado.xlsx # Reporte final consolidado Excel multi-pestaña
├── visualizaciones_empleados_final/ # Gráficos de auto-EDA de la plantilla
├── visualizaciones_penguins_demo/   # Gráficos del demo de auto-EDA (Seaborn)
└── README.md                        # Documentación del proyecto (este archivo)
```

---

## 🚀 Resumen del Proceso Analítico

### 🔹 Nivel 1: EDA Estructurado, Limpieza y Transformación
* **Diagnóstico Estructural Inicial:** Identificación de cabeceras rotas (`Unnamed`) y filas de metadatos en la carga del archivo Excel.
* **Tratamiento de Identidades & Duplicados:** 
  * Eliminación de registros duplicados idénticos bajo diferentes identificadores.
  * Validación estricta del patrón oficial de DNI español (8 dígitos y 1 letra).
  * Consolidación de DNIs duplicados: eliminación de inconsistencias de identidad críticas y retención priorizada del registro clave de **Oriol Gómez (ID 759)**.
  * El dataset pasó de **1.007 registros iniciales a 988 filas limpias** listas para el análisis.
* **Normalización de Variables:**
  * **Género:** Unificación inteligente cruzando nombres propios conocidos de la plantilla para resolver 10 variaciones ortográficas a categorías estándar (`Femení`, `Masculí`, `No consta`).
  * **Salarios:** Limpieza de símbolos de divisa (`€`, `euros`) y parseo seguro a punto flotante numérico (`Salari_mensual_EUR`).
  * **Movilidad:** Saneamiento lógico forzando métricas de kilometraje y consumo a `0.0` para no poseedores de coche e imputando conductores activos con medianas de su grupo.
  * **Familia:** Unificación de las columnas correlacionadas `Fills`, `No Fills` y `Nombre_fills` en una sola variable limpia: `Hijos`.
  * **Imputación de Salarios Faltantes:** Uso de estrategia jerárquica predictiva basada en la mediana salarial del **Grupo Profesional** y **Cargo** específico.

### 🔹 Nivel 2: Datos Ricos, Modelado de Reglas de Negocio & Formatos
* **Integración Multivariable (Left Join):** Enriquecimiento de datos uniendo la base limpia de empleados con el archivo contextual de ciudades europeas controlando homónimos geográficos.
* **Motor de Reglas Modular de Compensación:** Implementación del cálculo de incrementos basados en el archivo JSON corporativo (evaluando Grupo, Hijos, Edad, Coste de vida e Índice de transporte público) aplicando de forma estricta un **tope de incremento del 15%** y un **salario mínimo garantizado de 800 €**.
* **Restructuración de Datos (Formato Largo):** Conversión analítica del DataFrame mediante `pd.melt()` para agilizar futuros dashboards, visualizaciones y resúmenes de agregación rápida.
* **Feature Engineering (Variables Derivadas):** 
  * Creación del *Índice de Dependencia Familiar*.
  * Creación del *Ratio Salario / Coste de Vida*.
  * Creación del *Indicador de Etapa Vital* (Segmentación demográfica avanzada).

### 🔹 Nivel 3: Visualización Automatizada y Optimización de Rutas
* **Motor Gráfico de Auto-EDA:** Desarrollo de una función automatizada `auto_explorador_visual()` que analiza dinámicamente cada tipo de datos de columna y exporta de forma automática histogramas, diagramas de caja y diagramas de barras con formatos estéticos.
* **Optimización de Rutas (Heurística del Vecino más Cercano):** 
  * Depuración de ciudades insulares no viables para el transporte terrestre continuo (`Palma`, `Las Palmas de Gran Canaria`).
  * Implementación del algoritmo heurístico del Vecino más Cercano para aproximar rutas de desplazamientos por carretera entre sedes españolas con controles de avance geográfico.

---

## 📊 Resultados Destacados

### 📈 Resumen Agregado por Grupo Profesional
El reporte ejecutivo final consolidado muestra la siguiente distribución salarial y de edad:

| Grupo Profesional | Total Trabajadores | Salario Medio Base | Salario Medio Ajustado | Edad Media |
| :--- | :---: | :---: | :---: | :---: |
| **Grup A** | 458 | 1.075,51 € | 1.160,79 € | 42.8 años |
| **Grup B** | 350 | 1.642,68 € | 1.746,69 € | 42.9 años |
| **Grup C** | 139 | 2.389,00 € | 2.513,18 € | 44.9 años |
| **Grup D** | 41  | 3.119,51 € | 3.458,39 € | 39.1 años |

### 🗺️ Ruta de Prueba Piloto Optimizada (Barcelona -> Sevilla)
* **Ruta de Desplazamiento Recomendada:** `Barcelona -> Hospitalet de Llobregat -> Zaragoza -> Valencia -> Alicante -> Murcia -> Córdoba -> Sevilla`
* **Distancia Total Recorrida:** `1,138.00 km`

---

## 🛠️ Requisitos e Instalación

Para ejecutar este notebook localmente, instala las dependencias necesarias:

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```


"""

with open("/content/README.md", "w", encoding="utf-8") as f:
    f.write(readme_content)

print("[✔] ¡Archivo README.md generado con éxito en /content/README.md!")
