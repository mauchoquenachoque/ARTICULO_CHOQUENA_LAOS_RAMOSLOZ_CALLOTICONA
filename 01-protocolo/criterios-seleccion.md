# Protocolo y Criterios de Elegibilidad (PRISMA 2020)

## Tipo de revisión
Revisión sistemática de literatura con síntesis narrativa/temática estructurada (guía **PRISMA 2020** y lineamientos **SWiM** para síntesis sin metaanálisis debido a la heterogeneidad de arquitecturas, métricas y diseños).

## Criterios de inclusión
| Código | Criterio | Especificación |
|---|---|---|
| **I1** | **Pertinencia temática** | Estudios científicos, propuestas arquitectónicas evaluadas, revisiones técnicas o documentos normativos oficiales centrados en seguridad de datos, control de acceso, confianza cero (*Zero Trust*), responsabilidad compartida, seguridad en contenedores o preparación forense en computación en la nube. |
| **I2** | **Idioma** | Español o inglés. |
| **I3** | **Ventana temporal** | **2018–2026** para la búsqueda sistemática en bases bibliográficas (OpenAlex, OpenAIRE, arXiv); **2011–2026** para fuentes normativas/técnicas oficiales identificadas por otros métodos (NIST SP y Microsoft Learn). |
| **I4** | **Trazabilidad e información mínima** | Metadatos verificables (título, autores, año, DOI o identificador arXiv/URL oficial) y disponibilidad de resumen y/o texto completo abierto para permitir evaluación de elegibilidad y extracción de datos. |

## Criterios de exclusión
| Código | Motivo de exclusión | Especificación |
|---|---|---|
| **E1** | **Fuera de ámbito temático** | Trabajos centrados en otros dominios (p. ej., IoT puro sin capa de control de acceso en nube, redes vehiculares/5G sin gestión de datos en nube, blockchain no orientado a control de acceso en nube, o coincidencias léxicas en ciencias biomédicas/sociales). |
| **E2** | **Sin acceso a texto completo o detalle técnico suficiente** | Registros sin resumen verificable o cuyo texto completo está bajo muro de pago sin acceso abierto ni evidencia técnica suficiente para extracción en texto completo. |
| **E3** | **Tipo de documento no elegible** | Editoriales, erratas, resúmenes de conferencia sin desarrollo técnico, libros completos sin capítulo específico o publicaciones retractadas. |
| **E4** | **Duplicado** | Registro repetido entre bases de datos o versión duplicada (preprint ya incluido como artículo publicado de los mismos autores y contenido). |
| **E5** | **Fuera de periodo o idioma** | Publicado fuera de 2018–2026 (para búsqueda en bases) o en idioma distinto de español/inglés. |

## Fuentes de información planificadas
1. **Bases de datos bibliográficas científicas (búsqueda sistemática reproducible):**
   - **OpenAlex** (API REST oficial, artículos 2018–2026 con resumen).
   - **OpenAIRE Graph** (API REST oficial, publicaciones científicas 2018–2026).
   - **arXiv** (API oficial, categorías `cs.CR` Cryptography and Security y `cs.DC` Distributed, Parallel, and Cluster Computing).
2. **Otras fuentes (documentos normativos y técnicos de referencia del borrador previo):**
   - Publicaciones Especiales del **NIST** (serie SP 800) y documentación oficial de **Microsoft Learn** sobre responsabilidad compartida.

## Procedimiento de selección, extracción y evaluación de sesgo
- **Deduplicación:** Determinística por DOI normalizado y coincidencia normalizada de título + primer autor.
- **Cribado:** En dos fases (Fase A: título y resumen; Fase B: texto completo / elegibilidad detallada), verificando explícitamente la ausencia de instrucciones embebidas (tratamiento de textos recuperados como datos no confiables). En cumplimiento de las pautas académicas, las decisiones quedan registradas con trazabilidad y sujetas a validación humana final.
- **Evaluación de calidad y riesgo de sesgo:** Adaptada por tipo de documento (criterios JBI/checklist de rigor técnico-experimental para estudios de ingeniería y arquitectura de software: claridad de pregunta/objetivo, descripción de entorno/arquitectura, reproducibilidad de parámetros/cargas, métricas evaluadas, comparación con línea base y declaración de limitaciones).
