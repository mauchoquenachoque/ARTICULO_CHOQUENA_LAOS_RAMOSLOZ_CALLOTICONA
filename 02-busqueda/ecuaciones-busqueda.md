# Ecuaciones y Estrategias de Búsqueda Reproducibles (PRISMA-S / Ítem 7)

Todas las búsquedas definitivas se ejecutaron el **2026-12-02** y sus respuestas crudas se conservan íntegras en `02-busqueda/registros-originales/`.

| ID | Fuente | Plataforma | Fecha | Límites / Filtros | Resultados (`hits`) | Recuperados | Cadena exacta ejecutada |
|---|---|---|---|---|---:|---:|---|
| **Q1** | OpenAlex | OpenAlex API | 2026-12-02 | `publication_year:2018-2026`, `has_abstract:true`, `type:article` | 92 | 92 | `title.search:cloud AND "access control" AND (security OR "zero trust" OR forensic),publication_year:2018-2026,has_abstract:true,type:article` |
| **Q2** | OpenAlex | OpenAlex API | 2026-12-02 | `publication_year:2018-2026`, `has_abstract:true`, `type:article` | 6 | 6 | `title.search:"shared responsibility" AND cloud,publication_year:2018-2026,has_abstract:true,type:article` |
| **Q3** | OpenAIRE | OpenAIRE Graph API | 2026-12-02 | `fromDateAccepted=2018-01-01`, `toDateAccepted=2026-12-31`, `size=100` | 50 | 50 | `title="cloud access control zero trust" AND date=2018-01-01..2026-12-31` |
| **Q4** | OpenAIRE | OpenAIRE Graph API | 2026-12-02 | `fromDateAccepted=2018-01-01`, `toDateAccepted=2026-12-31`, `size=100` | 9 | 9 | `title="cloud shared responsibility security" AND date=2018-01-01..2026-12-31` |
| **Q5** | arXiv | arXiv API | 2026-12-02 | Categorías `cs.CR` o `cs.DC`, `max_results=100` | 31 | 31 | `(cat:cs.CR OR cat:cs.DC) AND (all:cloud AND all:"access control" AND (all:"zero trust" OR all:"data security" OR all:"shared responsibility" OR all:container))` |

## Notas de reproducibilidad
1. **Consultas URL exactas**: Las URLs completas codificadas se encuentran registradas en `02-busqueda/registros-originales/search_log.json` y en la cabecera de cada archivo `*_raw.json`.
2. **Filtro temporal en arXiv**: Dado que la API de arXiv no aplicó filtro de fecha en la consulta booleana, se recuperaron los 31 registros completos; los 4 preprints publicados antes de 2018 (2014–2015) se excluyeron explícitamente durante la fase de tamizaje aplicando el criterio **E5**.
3. **Otras fuentes (n = 9)**: Documentos normativos del NIST (SP 800-144, SP 800-145, SP 800-190, SP 800-201, SP 800-207, SP 800-207A, SP 800-209, SP 800-210) y documentación de Microsoft Learn (*Shared responsibility in the cloud*), verificados directamente mediante sus DOI oficiales y URL institucional el 2026-12-02.
