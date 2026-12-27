# Jurgen Maldonado

**Consultor senior de BI y datos, Lima. Convierto datos dispersos en decisiones confiables.**

> **English summary:** senior BI and data consultant in Lima, Peru. I lead BI, data and applied AI projects, from
> the requirement with the business to the solution in production. More than 7 years in mining, banking,
> healthcare and education. The site is also in English at [jurgenmaldonado.com/en/](https://jurgenmaldonado.com/en/).

Lidero proyectos de BI, datos e IA aplicada: del requerimiento con el negocio a la solución en producción.
Más de 7 años de experiencia, más de 50 pipelines de datos construidos y más de 100 reportes y dashboards
entregados en minería, banca, salud y educación.

Mi método, con cualquier herramienta: requerimiento, ingesta, calidad, modelo y reporte, en producción y con su
prueba.

[jurgenmaldonado.com](https://jurgenmaldonado.com) | [LinkedIn](https://www.linkedin.com/in/jurgenmaldonado/) |
[CV](https://jurgenmaldonado.com/cv/) | contacto@jurgenmaldonado.com

## Proyecto destacado

### [itsm-analytics-e2e](https://github.com/jurgen0609/itsm-analytics-e2e)

¿La mesa de servicio de TI cumple sus SLA, dónde se traba el trabajo y se puede confiar en la cifra? Una API ITSM
simulada, ingesta incremental idempotente, un data warehouse en SQL Server con 16 reglas declarativas de data
quality, 9 cifras de control que deben cuadrar antes de publicar y un reporte Power BI de 6 páginas que se abre
sin cuenta.

[![Página Resumen del reporte: SLA, tiempos de resolución y volumen de marzo a mayo de 2016](https://raw.githubusercontent.com/jurgen0609/itsm-analytics-e2e/main/docs/img/resumen-claro.png)](https://app.powerbi.com/view?r=eyJrIjoiNTU5M2M2MTYtOWZmZC00OTIyLWJiMWEtNTY3OGRlNWQ5YWRiIiwidCI6IjcwMTVkNGQxLTA2YmMtNDg0MS04NmM3LTBhOWQxMmZiYTgyZiIsImMiOjR9)

[Abrir el reporte en vivo](https://app.powerbi.com/view?r=eyJrIjoiNTU5M2M2MTYtOWZmZC00OTIyLWJiMWEtNTY3OGRlNWQ5YWRiIiwidCI6IjcwMTVkNGQxLTA2YmMtNDg0MS04NmM3LTBhOWQxMmZiYTgyZiIsImMiOjR9) |
[Leer el caso](https://jurgenmaldonado.com/proyectos/itsm-analytics-e2e/)

## Agente de IA

### [itsm-data-agent](https://github.com/jurgen0609/itsm-data-agent)

¿Puede un agente de IA responder sobre la mesa de servicio con la misma cifra que el reporte, o decir que no puede?
Un agente con la API de Claude elige una de 11 métricas de un catálogo cerrado mediante 4 herramientas estrictas; el
código escribe el SQL, pone cada número en la respuesta y deja el enlace a la página del reporte donde comprobarlo.
60 de 60 preguntas correctas en su set dorado, a 0.00060 USD por pregunta en promedio.

[![Respuesta del agente en la consola: el backlog al 31 de mayo de 2016, con la definición, la población, el SQL y el enlace al reporte](https://raw.githubusercontent.com/jurgen0609/itsm-data-agent/main/docs/img/demo-poster.png)](https://jurgenmaldonado.com/proyectos/itsm-data-agent/)

[Ver el video](https://jurgenmaldonado.com/proyectos/itsm-data-agent/#video) |
[Leer el caso](https://jurgenmaldonado.com/proyectos/itsm-data-agent/) |
[Código](https://github.com/jurgen0609/itsm-data-agent)

## Reportes por área

Reportes de Power BI diseñados para quien los lee, sobre datos sintéticos de empresas ficticias.

**Planeamiento financiero** (Finanzas, banca): ¿cumplimos la utilidad del plan?
[Ver la ficha](https://jurgenmaldonado.com/reportes/finanzas-banca/) |
[Código](https://github.com/jurgen0609/bi-report-gallery#planeamiento-financiero)

[![Planeamiento financiero: cinco cifras grandes, puente del plan al real y acumulado del año](https://raw.githubusercontent.com/jurgen0609/bi-report-gallery/main/docs/img/finanzas-banca-p1.png)](https://jurgenmaldonado.com/reportes/finanzas-banca/)

**Seguimiento comercial** (Comercial, banca): ¿llegamos a la meta de desembolsos de la semana y quién nos dejó atrás?
[Ver la ficha](https://jurgenmaldonado.com/reportes/comercial-banca/) |
[Código](https://github.com/jurgen0609/bi-report-gallery#seguimiento-comercial)

[![Seguimiento comercial: avance de la semana y zona más atrasada, cuatro cifras, ranking de zonas y embudo de solicitudes](https://raw.githubusercontent.com/jurgen0609/bi-report-gallery/main/docs/img/comercial-banca-p1.png)](https://jurgenmaldonado.com/reportes/comercial-banca/)

**Retención de enfermería** (Recursos humanos, salud): ¿se va más gente que el año pasado, y dónde? Los datos se cargan en
Microsoft Fabric, con PySpark en el Lakehouse y T-SQL en el Warehouse.
[Ver la ficha](https://jurgenmaldonado.com/reportes/retencion-salud/) |
[Código](https://github.com/jurgen0609/bi-report-gallery#retención-de-enfermería)

[![Retención de enfermería: cuatro cifras, salidas por servicio con su acción y su responsable, y motivos de salida](https://raw.githubusercontent.com/jurgen0609/bi-report-gallery/main/docs/img/retencion-salud-p1.png)](https://jurgenmaldonado.com/reportes/retencion-salud/)

**Producción de mina** (Operaciones, minería): ¿vamos al ritmo del plan del turno? Los datos se cargan en
Databricks, con un pipeline de Lakeflow en PySpark y SQL.
[Ver la ficha](https://jurgenmaldonado.com/reportes/operaciones-mineria/) |
[Código](https://github.com/jurgen0609/bi-report-gallery#producción-de-mina)

[![Producción de mina: avance vs plan, variación por pala, avisos por prioridad y camiones produciendo](https://raw.githubusercontent.com/jurgen0609/bi-report-gallery/main/docs/img/operaciones-mineria-p1.png)](https://jurgenmaldonado.com/reportes/operaciones-mineria/)

**Deserción estudiantil** (Retención, educación superior): ¿a qué alumnos llamo primero y por qué?
[Ver la ficha](https://jurgenmaldonado.com/reportes/desercion-educacion/) |
[Código](https://github.com/jurgen0609/bi-report-gallery#deserción-estudiantil)

[![Deserción estudiantil: lista de alumnos por riesgo de abandono, con sus razones y los que caben en la semana marcados](https://raw.githubusercontent.com/jurgen0609/bi-report-gallery/main/docs/img/desercion-educacion-p1.png)](https://jurgenmaldonado.com/reportes/desercion-educacion/)

## Este sitio

[jurgenmaldonado.com](https://github.com/jurgen0609/jurgenmaldonado.com): el sitio, en español y en inglés. Astro
sobre Cloudflare Workers, con una content security policy estricta, CI y un quality gate local que revisa estilo,
enlaces, secretos, rendimiento y cifras contra su fuente.

## Stack en el código público

Python, SQL Server, T-SQL, Microsoft Fabric (Lakehouse, Warehouse, Data Pipelines), Databricks (Lakeflow,
Auto Loader), PySpark, DuckDB, dbt, Power BI (PBIP, TMDL, DAX, Deneb), API de Claude (Messages API, tool use), Docker,
GitHub Actions, Astro, Cloudflare Workers.

Certificación: Microsoft Power BI Data Analyst (PL-300), en el [CV](https://jurgenmaldonado.com/cv/).
