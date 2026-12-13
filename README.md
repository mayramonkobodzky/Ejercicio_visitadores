# Ejercicio_visitadores
# ¿Conviene visitar a los que nadie visita?
### Evaluación causal de la expansión de fuerza de ventas en anticonceptivos hormonales (AMBA ampliado)

Trabajo final de la materia **Aplicaciones de Ciencia de Datos** — *Especialización en Ciencia de Datos, Universidad Nacional del Oeste (UNO)* (Diciembre 2026).

---

## Resumen Ejecutivo

La gerencia comercial del **Laboratorio A** evalúa incorporar **5 nuevos representantes médicos** en su línea de salud femenina en **AMBA ampliado** para visitar a **1.000 ginecólogos y obstetras** que actualmente no integran ninguna lista de visita (ausentes en el corte C, sobre un universo de 2.955 elegibles).

Dado que la asignación de listas de visita no es aleatoria —el laboratorio prioriza médicos por volumen de prescripción y otras características basales—, se implementó un diseño de **Diferencia en Diferencias (DiD) estratificado** comparando médicos que ingresaron a visita (`0-1-1`, *empezó*) frente a médicos nunca visitados (`0-0-0`, *nunca*) entre el período previo (meses 1 a 8) y posterior (meses 24 a 32), controlando por categoría de volumen previo, antigüedad de matrícula, hábito prescriptivo histórico y especialidad.

### Resultados Principales

* **Impacto causal de la visita médica:** El ingreso a una lista de visita incrementa el *share* de marcas promocionadas del Laboratorio A en **+6,27 puntos porcentuales** (IC 95 % bootstrap: `[+3,13; +9,28]` pp). El efecto sobre el *share* total del laboratorio asciende a **+6,53 pp** (IC 95 %: `[+2,83; +10,26]` pp), explicado íntegramente por las marcas promocionadas.
* **Ganancia anual estimada (escala del archivo):** Aplicado sobre las **89.103 recetas** registradas en los últimos 12 meses (meses 21 a 32) del Top 1.000 de médicos elegibles, la expansión genera **+5.587 recetas adicionales/año** (IC 95 %: `[2.789; 8.269]`).
* **Proyección en el mercado real (factor 4× a 5×):** Dado que la muestra captura entre el 20 % y el 25 % del mercado, el impacto real se estima entre **+22.347 recetas/año** (IC 95 %: `[11.156; 33.075]`) y **+27.934 recetas/año** (IC 95 %: `[13.945; 41.344]`), lo que equivale a **4.470 – 5.587 recetas adicionales por año por representante**.
* **Selección óptima de 1.000 profesionales (`top1000_go.csv`):** Priorizar a los 1.000 ginecólogos y obstetras sin visita en el corte C con mayor volumen reciente (meses 21–32) concentra el **95,8 %** de todas las recetas generadas por la población elegible (corte mínimo de 11 recetas/año y mediana de 44 recetas/año), casi triplicando el rendimiento de una selección aleatoria (+1.966 recetas/año en archivo).

---

## Estrategia Metodológica y Validación

1. **Modelo Causal (DAG):** Se explicitan los mecanismos de selección hacia las listas (volumen previo, matrícula, especialidad, hábito previo y factores no observados $U$) y su efecto sobre la prescripción.
2. **Identificación (Estratificación + DiD):** El emparejamiento exacto en 28 celdas de covariables pre-tratamiento bloquea los confusores observados (logrando un soporte común del 98,3 % de los tratados activos), mientras que la doble diferencia cancela la afinidad basal fija no observada ($U$).
3. **Pruebas de Falsación:**
   * **Visita falsa (placebo temporal, meses 1–4 vs. 5–8):** **-1,79 pp** (IC 95 %: `[-4,82; +2,03]`), estadísticamente indistinguible de cero, respaldando el supuesto de tendencias paralelas condicionales.
   * **Marcas no promocionadas (placebo de resultado):** **+0,27 pp** (IC 95 %: `[-2,61; +3,38]`), confirmando que el efecto proviene de la promoción en consultorio y no de choques generales sobre el laboratorio.

---

## Estructura del Repositorio

```text
├── README.md                    # Documentación principal del proyecto
├── Ejercicio_visitadores.Rmd    # Código fuente completo y análisis en R Markdown
├── Ejercicio_visitadores.html   # Informe técnico autocontenido con gráficos y tablas
├── top1000_go.csv               # Nómina de los 1.000 ginecólogos/obstetras recomendados
└── datos/                       # Dataset original del desafío
    ├── marcas.csv               # Catálogo de marcas, moléculas, formatos y promoción en visita
    ├── medicos.csv              # Padrón de 33.205 médicos de AMBA ampliado
    ├── recetas.csv.gz           # Panel de prescripciones (meses 1 a 32)
    └── visitas.csv              # Fotos de listas de visita en cortes A (mes 8), B (mes 24) y C (mes 32)
