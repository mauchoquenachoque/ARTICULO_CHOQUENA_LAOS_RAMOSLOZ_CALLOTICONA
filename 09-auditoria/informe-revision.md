# Informe de Auditoría Metodológica, Bibliográfica y PRISMA 2020

**Fecha de auditoría:** 2026-12-02  
**Manuscrito auditado:** `06-manuscrito/articulo-final.docx` (comparado contra el borrador previo `Articulo.pdf` y las pautas de `Pautas para desarrollar artículo de revisión.docx`).  
**Habilidades aplicadas:** `systematic-review-prisma`, `literature-review`, `database-lookup`, `citation-verification`, `scientific-writing`, `peer-review`, `apa7`, `abstract-and-title`, `unslop-academic-writing`.

---

## 1. Hallazgos corregidos respecto al borrador inicial (`Articulo.pdf`)

| Área | Hallazgo detectado en `Articulo.pdf` | Corrección aplicada en `articulo-final` |
|---|---|---|
| **Alcance y diseño** | El PDF era una revisión narrativa exploratoria de 9 documentos sin búsqueda en bases científicas, cribado ni evaluación de sesgo. | Ampliado a revisión sistemática PRISMA 2020 real con búsqueda reproducible en OpenAlex, OpenAIRE y arXiv (188 registros) + 9 documentos normativos en rama de otros métodos. |
| **Inconsistencia interna (4 vs. 5 dimensiones)** | La Tabla 1 (p. 6) definía 5 dimensiones (*Responsabilidad, Acceso, Datos, Aplicaciones, Incidentes*), pero la Discusión (p. 7) hablaba de «cuatro dimensiones» omitiendo *Aplicaciones*. | Unificado y armonizado en **5 dimensiones** en Resumen, Metodología, Resultados, Tablas, Figura 2 y Discusión. |
| **Error de cita en NIST SP 800-207A** | La lista de referencias indicaba *"in multi-cloud environments"*, pero el registro DOI oficial `10.6028/NIST.SP.800-207A` corresponde a *"in multi-location environments"*. | Corregido en `referencias.bib` y en el manuscrito final tras verificación directa en Crossref. |
| **Metadatos de Microsoft Learn** | Citado como `(s. f.)` y con guion roto en OCR de URL. | Verificada la página en vivo (`HTTP 200`): fecha explícita de actualización `2026-08-24` (`Microsoft, 2026, 24 de agosto`) y URL limpia. |
| **Estructura y declaraciones PRISMA 2020** | Faltaban resumen estructurado, secciones formales de Metodología y Resultados, diagrama PRISMA, evaluación de sesgo y declaraciones de registro/financiación/conflictos/datos/IA. | Incorporados todos los apartados requeridos por `Pautas` (Secciones 6, 7 y 12) y los 27 ítems PRISMA 2020 (`07-prisma/checklist-prisma.xlsx`). |
| **Formato APA 7** | Sin portada APA 7, sin sangría francesa verificada en referencias y con títulos en mayúsculas iniciales mixtas. | Portada APA 7 con marcadores de autoría, Times New Roman 12 pt, interlineado doble, márgenes de 1 pulgada, tablas sin líneas verticales, títulos de artículos en *sentence case* y sangría francesa de 0,5 in. |

---

## 2. Verificación de referencias bibliográficas (`citation-verification`)

Se verificaron las **27 referencias** incluidas en `referencias.bib` (17 estudios científicos + 9 documentos normativos + Page et al., 2021 para PRISMA 2020):

- **Verificadas en Crossref API (sin retractaciones):**
  - `10.3390/sym17122059` (Mao et al., 2025) — `OK`, `retracted=false`.
  - `10.3390/electronics13163213` (Han et al., 2024) — `OK`, `retracted=false` (se corrigió el nombre del primer autor de *Chengzhi Han* en OpenAlex a *Changhee Han* según Crossref/MDPI).
  - `10.3390/app13053187` (Alharbe et al., 2023) — `OK`, `retracted=false`.
  - `10.3390/computers15050326` (Abdulraheem et al., 2026) — `OK`, `retracted=false`.
  - `10.34218/ijitmis_16_01_026` (Vanga, 2025) — `OK`, `retracted=false` (PDF verificado; marcado con riesgo de sesgo **Alto** por falta de diseño empírico).
  - `10.1007/978-3-031-50755-7_45` (Kovacevic et al., 2024) — `OK`, `retracted=false`.
  - `10.1145/3472883.3486976` (Lim et al., 2021) — `OK`, `retracted=false` (actualizado desde preprint arXiv a versión publicada en *ACM SoCC '21*).
  - `10.1109/access.2020.2967793` (Kamimura et al., 2020) — `OK`, `retracted=false` (actualizado desde preprint arXiv a versión publicada en *IEEE Access*, vol. 8).
  - `10.1136/bmj.n71` (Page et al., 2021) — `OK`, `retracted=false`.
  - Los 8 DOIs `10.6028/NIST.SP.*` — `OK` en Crossref (completando la autoría de `Herman, M.` en SP 800-201 mediante verificación en `csrc.nist.gov/pubs/sp/800/201/final`).
- **Verificadas en arXiv (`HTTP 200`, PDF/HTML completo leído):**
  - `arXiv:2011.07764`, `arXiv:2603.09025`, `arXiv:2510.16067`, `arXiv:2511.11836`, `arXiv:2210.12610`, `arXiv:2009.11572`, `arXiv:2603.09550`, `arXiv:2401.10582v2`, `arXiv:2511.18155`.
- **Verificada en web oficial (`HTTP 200`):**
  - `https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility` (Microsoft, 2026).
- **Exclusión por discrepancia detectada:** `REC-154` (Nassar Kyriakidou et al., 2025) reportaba el DOI `10.1145/3721889.372192` que devolvió `HTTP 404` en Crossref y se encontraba además fuera de alcance IaaS/PaaS/SaaS, por lo que fue excluido en texto completo.

---

## 3. Conciliación aritmética PRISMA 2020 y consistencia interna

- **Bases de datos:** `98 (OpenAlex) + 59 (OpenAIRE) + 31 (arXiv) = 188` identificados.
- **Deduplicación:** `188 - 25 = 163` registros tamizados.
- **Tamizaje:** `163 - 124 excluidos (E3=69, E1=33, E2=16, E5=4, E4=2) = 39` solicitados.
- **Recuperación:** `39 - 19 no recuperados = 20` evaluados a texto completo.
- **Elegibilidad:** `20 - 3 excluidos (E1=2, E1/E2=1) = 17` estudios científicos incluidos.
- **Otros métodos:** `9` documentos normativos identificados, `9` evaluados, `0` excluidos, `9` integrados.
- **Total incluido:** `17 + 9 = 26` documentos en la revisión.
- **Consistencia numérica:** Todos los conteos en `diagrama-prisma.png`, `fig-cobertura-dimensiones.png`, `matriz-seleccion.xlsx`, `matriz-extraccion.xlsx`, `sintesis-resultados.md`, Resumen y Resultados coinciden exactamente.

---

## 4. Verificación de entregables del repositorio (`Pautas`, Secciones 7 y 13)

| Entregable requerido | Ruta en `ARTICULO-PRISMA/` | Estado |
|---|---|---|
| Pregunta de investigación (PICo), objetivos y criterios | `01-protocolo/` (`pregunta-investigacion.md`, `objetivos.md`, `criterios-seleccion.md`) | Completo |
| Ecuaciones reproducibles, fuentes y registros crudos | `02-busqueda/` (`ecuaciones-busqueda.md`, `bases-datos.md`, `registros-originales/`) | Completo |
| Duplicados, matriz de selección y motivos de exclusión | `03-seleccion/` (`duplicados/`, `matriz-seleccion.xlsx`, `motivos-exclusion.xlsx`) | Completo |
| Matriz de extracción y evaluación de riesgo de sesgo | `04-extraccion/matriz-extraccion.xlsx` | Completo |
| Síntesis de resultados, tablas y figura de cobertura | `05-analisis/` (`sintesis-resultados.md`, `tablas/`, `fig-cobertura-dimensiones.png`) | Completo |
| Borrador y versión final del manuscrito en APA 7 | `06-manuscrito/` (`articulo-borrador.docx`, `articulo-final.docx`, `articulo-final.md`) | Completo |
| Diagrama de flujo y checklist PRISMA 2020 (27 ítems) | `07-prisma/` (`diagrama-prisma.png`, `checklist-prisma.xlsx`, `prisma-counts.json`) | Completo |
| Referencias verificadas en BibTeX | `08-referencias/referencias.bib` | Completo |
| Informe de auditoría y revisión | `09-auditoria/informe-revision.md` | Completo |

**Nota de control humano:** De acuerdo con las pautas académicas, el autor humano deberá sustituir los marcadores de la portada (`[Nombre completo del autor o autores]`, `[Programa / Facultad / Institución]`, `[Código y nombre del curso]`, `[Nombre del docente]`) en `articulo-final.docx` y revisar las decisiones de inclusión/exclusión antes de la entrega final.
