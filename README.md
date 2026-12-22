# Catálogo y Depuración de 60 Herramientas de IA Corporativa (2026)

> **Proyecto de práctica (no cliente real):** Muestra de portafolio para servicios de **Entrada de datos, Investigación web y Limpieza de hojas de cálculo**.

📥 <a href="./Analisis_Herramientas_IA_Productividad_Corporativa_2026.xlsx"><strong>Descargar archivo Excel completo (Analisis_Herramientas_IA_Productividad_Corporativa_2026.xlsx)</strong></a>

---

## Vista Previa

### Resumen Ejecutivo (KPIs, tablas dinámicas y gráficos)
<img src="./Analisis_IA_Resumen_Ejecutivo.jpg" alt="Resumen Ejecutivo" width="100%">

### Datos Crudos Simulados y Bitácora de Limpieza (*Antes vs. Después*)
<img src="./Analisis_IA_Datos_Crudos.jpg" alt="Datos Crudos y Limpieza" width="100%">

---

## El reto

Cuando un equipo necesita comparar herramientas SaaS, casi siempre termina con hojas de cálculo llenas de enlaces rotos, precios mezclados como texto o en distintas monedas, duplicados, categorías ambiguas y supuestos sin respaldo. Ese desorden impide filtrar, calcular promedios confiables o auditar de dónde salió cada dato.

## Qué hice

1. **Investigación y verificación en fuentes oficiales:** Recopilé **60 herramientas activas** en 9 categorías corporativas (asistentes LLM, redacción, diseño, automatización, código, reuniones, BI/analítica, conocimiento y CRM), contrastando precios vigentes, planes gratuitos, integraciones y certificaciones públicas (*SOC 2*, *ISO 27001*, *GDPR*, *HIPAA*).
2. **Estructuración y control de calidad:** Diseñé una base normalizada de **14 columnas** con listas desplegables (`Categoría`, `Modelo de Precios`, `Plan Gratis`), hipervínculos auditables y celdas vacías intencionales en las 8 soluciones que solo cotizan vía ventas (*Enterprise*) para no distorsionar los promedios.
3. **Tablero ejecutivo y documentación:** Construí la hoja `Resumen Ejecutivo` con fórmulas dinámicas y gráficos por categoría y modelo de precios, más un `Diccionario y Metodología` con reglas de validación, registro de vacíos, cambios de marca en 2026 y glosario de *SOC 2*.
4. **Demostración de limpieza de datos (*Antes vs. Después*):** Añadí la pestaña simulada `Datos Crudos y Limpieza` con **24 ejemplos típicos de entrada defectuosa** (duplicados, *outliers* como `1800` o `-15`, precios como texto, fechas en distintos formatos, celdas vacías, URLs incompletas y mayúsculas mezcladas), documentando qué se corrigió y con qué regla.

## Qué demuestra sobre mí

Capacidad para investigar en fuentes primarias sin inventar cifras, detectar y corregir errores típicos de bases operativas, aplicar reglas de validación y entregar hojas de cálculo pensadas tanto para quien filtra datos como para quien toma decisiones.

## Herramientas usadas

- **Microsoft Excel:** Fórmulas dinámicas (`COUNTA`, `COUNTIF`, `COUNTIFS`, `AVERAGEIF`, `SEARCH`, `IFERROR`), validación de datos con listas desplegables, filtros, formato condicional/visual y gráficos nativos.
- **Investigación web estructurada:** Consulta y contraste directo en páginas oficiales de precios y *Trust Centers* de cada proveedor (diciembre de 2026).
- **Documentación y gobierno de datos:** Diccionario de campos, listas maestras y bitácora de remediación.

---

## Estructura del archivo Excel

| Pestaña | Contenido |
| :--- | :--- |
| **`Resumen Ejecutivo`** | 4 KPIs dinámicos, tablas por categoría y modelo de precios, y 2 gráficos comparativos. |
| **`Base de Datos`** | 60 registros verificados en 14 columnas con filtros, encabezados fijos y enlaces oficiales. |
| **`Diccionario y Metodología`** | Reglas por campo, listas maestras de validación, registro de vacíos 2026 y glosario de *SOC 2*. |
| **`Datos Crudos y Limpieza`** | Muestra simulada de 24 registros con errores marcados en color y bitácora exacta de correcciones. |

> **Nota sobre integridad de datos:** Las 8 herramientas que en diciembre de 2026 operan exclusivamente bajo cotización comercial *Enterprise* (`Cohere`, `Adobe Firefly for Enterprise`, `Tabnine`, `Sourcegraph Cody`, `Akkio`, `Dataiku`, `Glean` y `Guru`) mantienen en blanco la columna *Precio Inicial (USD)* de forma intencional. Esta decisión evita introducir estimaciones no oficiales y protege la exactitud de los promedios y gráficos del resumen ejecutivo.
