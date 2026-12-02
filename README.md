# ARTICULO-PRISMA — Revisión Sistemática de Literatura (PRISMA 2020)

**Título del artículo:** Seguridad de los datos, control de acceso y arquitectura de confianza cero bajo el modelo de responsabilidad compartida en la computación en la nube: una revisión sistemática PRISMA 2020

## Estructura del repositorio (según guía académica y estándares PRISMA 2020)

```text
ARTICULO-PRISMA/
├── README.md
├── 01-protocolo/
│   ├── pregunta-investigacion.md
│   ├── objetivos.md
│   └── criterios-seleccion.md
├── 02-busqueda/
│   ├── ecuaciones-busqueda.md
│   ├── bases-datos.md
│   └── registros-originales/
├── 03-seleccion/
│   ├── duplicados/
│   ├── matriz-seleccion.xlsx
│   └── motivos-exclusion.xlsx
├── 04-extraccion/
│   └── matriz-extraccion.xlsx
├── 05-analisis/
│   ├── sintesis-resultados.md
│   └── tablas/
├── 06-manuscrito/
│   ├── articulo-borrador.docx
│   └── articulo-final.docx
├── 07-prisma/
│   ├── diagrama-prisma.png
│   └── checklist-prisma.xlsx
├── 08-referencias/
│   └── referencias.bib
└── 09-auditoria/
    └── informe-revision.md
```

## Trazabilidad metodológica y habilidades aplicadas
El desarrollo de la revisión aplicó las habilidades del repositorio `KalarisLabs/research-agent-skills` adaptadas al entorno local:
- `systematic-review-prisma`: diseño del protocolo PICo, bitácora de búsquedas (`search_log`), control aritmético del diagrama PRISMA 2020 y lista de verificación de 27 ítems.
- `literature-review` y `database-lookup`: consultas reproducibles en **OpenAlex**, **OpenAIRE** y **arXiv**, complementadas con documentos normativos oficiales de **NIST** y **Microsoft Learn**.
- `citation-verification`: verificación directa de metadatos, autores, años, títulos y ausencia de retractaciones mediante **Crossref API**, **NIST CSRC** y **arXiv**.
- `apa7`, `scientific-writing`, `abstract-and-title`, `unslop-academic-writing` y `peer-review`: estructuración IMRyD/PRISMA, normalización APA 7.ª edición, trazabilidad de afirmaciones y auditoría de rigor metodológico.
