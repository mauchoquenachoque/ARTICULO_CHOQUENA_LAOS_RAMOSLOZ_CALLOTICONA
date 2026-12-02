# Bases de Datos y Fuentes de Información Consultadas

## 1. Bases de datos bibliográficas científicas (búsqueda sistemática)
| Base de datos | Plataforma / API | Cobertura temática | Fecha de consulta | Registros identificados |
|---|---|---|---|---|
| **OpenAlex** | OpenAlex REST API (`api.openalex.org/works`) | Índice multidisciplinario abierto de literatura científica revisada por pares | 2026-12-02 | 98 (92 + 6) |
| **OpenAIRE** | OpenAIRE Graph API (`api.openaire.eu/search/publications`) | Publicaciones científicas europeas e internacionales indexadas en repositorios y editoriales | 2026-12-02 | 59 (50 + 9) |
| **arXiv** | arXiv Export API (`export.arxiv.org/api/query`) | Preprints de Ciencias de la Computación (`cs.CR` Criptografía y Seguridad; `cs.DC` Computación Distribuida) | 2026-12-02 | 31 |
| **Subtotal bases de datos** | — | — | 2026-12-02 | **188** |

## 2. Otras fuentes (documentación normativa y técnica oficial de referencia)
| Fuente / Organización | Tipo de fuente | Periodo | Fecha de verificación | Documentos identificados |
|---|---|---|---|---|
| **National Institute of Standards and Technology (NIST)** | Publicaciones Especiales (serie NIST SP 800: 144, 145, 190, 201, 207, 207A, 209, 210) | 2011–2024 | 2026-12-02 | 8 |
| **Microsoft Learn** | Documentación técnica oficial de arquitectura en la nube (*Shared responsibility in the cloud*) | 2026 (última actualización verificada: 2026-08-24; consulta previa: 2026-11-23) | 2026-12-02 | 1 |
| **Subtotal otras fuentes** | — | — | 2026-12-02 | **9** |

## 3. Justificación metodológica de la selección de fuentes
- La combinación de **OpenAlex**, **OpenAIRE** y **arXiv** garantiza cobertura tanto de artículos revisados por pares publicados en revistas de acceso abierto y editoriales principales (SpringerOpen, MDPI, IEEE, Wiley, Taylor & Francis) como de literatura técnica reciente de ciencias de la computación (`cs.CR`, `cs.DC`).
- Todas las consultas se ejecutaron de manera exhaustiva (100 % de los resultados coincidentes recuperados y almacenados sin truncamiento en `02-busqueda/registros-originales/`).
- Los 9 documentos normativos y técnicos de **NIST** y **Microsoft Learn** se incorporan en la rama PRISMA 2020 de *Identificación de estudios mediante otros métodos (organizaciones y sitios web)* para preservar íntegramente el corpus fundacional del manuscrito preliminar y contrastarlo con la evidencia científica reciente.
