# Seguridad de los datos, control de acceso y confianza cero bajo responsabilidad compartida en la computación en la nube: una revisión sistemática PRISMA 2020

[Nombre completo del autor o autores]  
[Programa / Facultad / Institución]  
[Código y nombre del curso]  
[Nombre del docente]  
2 de diciembre de 2026

---

## Resumen

**Objetivos:** Analizar sistemáticamente cómo se articulan la responsabilidad compartida entre cliente y proveedor, los mecanismos de control de acceso y confianza cero (*Zero Trust*), la protección de datos, la seguridad en contenedores y la preparación forense en la computación en la nube.  
**Criterios de elegibilidad:** Se incluyeron estudios científicos (2018–2026) en español o inglés sobre seguridad de datos, control de acceso o confianza cero en modelos de nube (IaaS, PaaS, SaaS, contenedores o multinube) con metadatos verificables y texto completo accesible, junto con documentos normativos y técnicos de referencia (2011–2026). Se excluyeron trabajos centrados en IoT puro, 5G/edge sin capa de nube, criptografía aritmética sin gobierno de acceso o registros sin resumen ni acceso abierto.  
**Fuentes de información:** Se consultaron de forma reproducible OpenAlex, OpenAIRE y arXiv (`cs.CR`, `cs.DC`) el 2 de diciembre de 2026, complementadas con publicaciones especiales del NIST y documentación oficial de Microsoft Learn.  
**Riesgo de sesgo:** Se evaluó la claridad del objetivo, la especificación del entorno experimental, la consistencia de métricas, la presencia de líneas base y la declaración de limitaciones.  
**Métodos de síntesis:** Ante la heterogeneidad de arquitecturas y métricas, se aplicó síntesis narrativa temática conforme a la guía SWiM en cinco dimensiones analíticas.  
**Estudios incluidos:** De 188 registros de bases de datos (163 únicos tras eliminar 25 duplicados) y 9 documentos de organizaciones, se evaluaron 29 textos completos y se incluyeron **26 documentos** (17 estudios científicos y 9 documentos normativos oficiales).  
**Síntesis de resultados:** El 88,5 % (23/26) del corpus aborda el control de acceso y confianza cero; el 53,8 % (14/26) cubre aplicaciones y contenedores; el 46,2 % (12/26) delimita la responsabilidad compartida; el 42,3 % (11/26) trata la protección de datos y el 42,3 % (11/26) contempla la preparación ante incidentes y evidencia forense. En calidad metodológica, 17 documentos (65,4 %) presentan riesgo bajo, 8 (30,8 %) moderado y 1 (3,8 %) alto.  
**Limitaciones de la evidencia:** Predominan entornos simulados o pruebas de concepto y 19 estudios potencialmente elegibles no pudieron recuperarse por muros de pago o bloqueos editoriales; ningún estudio científico mide simultáneamente las cinco dimensiones en producción multi-proveedor.  
**Interpretación:** La seguridad en la nube exige vincular explícitamente las responsabilidades administrativas con políticas dinámicas de autorización verificables y mecanismos de auditoría forense por unidad de ejecución.  
**Financiación y registro:** Revisión académica sin financiación externa ni registro en PROSPERO/OSF; el protocolo y las matrices completas se conservan versionados localmente.

*Palabras clave:* computación en la nube; revisión sistemática PRISMA 2020; control de acceso; confianza cero; responsabilidad compartida; seguridad de datos; contenedores; preparación forense.

---

## Introducción

La computación en la nube proporciona acceso mediante red a un conjunto compartido de recursos configurables —como cómputo, almacenamiento, redes y aplicaciones— caracterizado por el autoservicio bajo demanda, el acceso amplio por red, la agrupación de recursos, la elasticidad rápida y el servicio medido (Mell y Grance, 2011). Esta arquitectura ha transformado la operación tecnológica organizacional, pero traslada los datos y la ejecución de cargas de trabajo fuera del perímetro físico controlado por el usuario, lo que exige precisar cómo se administran las identidades, el acceso y la protección de la información en cada nivel de servicio.

En un borrador exploratorio previo centrado en nueve documentos técnicos oficiales (ocho publicaciones del NIST y documentación de Microsoft Learn), se advirtió que la etiqueta comercial de «servicio administrado» resulta insuficiente para describir la postura de seguridad de un sistema y que los marcos normativos no permiten estimar por sí solos la eficacia operativa ni comparar plataformas entre sí. Sin embargo, aquel trabajo constituía una síntesis narrativa preliminar sin búsqueda reproducible en bases científicas, sin cribado estructurado ni evaluación formal del riesgo de sesgo.

La literatura científica reciente muestra un desplazamiento desde controles estáticos basados en roles hacia arquitecturas de confianza cero (*Zero Trust Architecture*, ZTA), cifrado buscable multicliente, aislamiento por computación confidencial (*Trusted Execution Environments*, TEE) y observabilidad mediante eBPF en contenedores y *service mesh*. No obstante, la evidencia se encuentra fragmentada entre propuestas criptográficas, prototipos de orquestación y guías normativas, lo que dificulta valorar en conjunto cómo se distribuyen las obligaciones entre cliente y proveedor y qué evidencia operativa queda disponible ante incidentes.

En este contexto, la presente revisión sistemática sigue las recomendaciones de **PRISMA 2020** (Page et al., 2021) para responder a la siguiente pregunta formulada bajo el marco **PICo**: *¿Cómo se articulan la distribución de responsabilidades entre cliente y proveedor, los mecanismos de control de acceso (incluyendo confianza cero), la protección del almacenamiento y la preparación ante incidentes en entornos de computación en la nube (IaaS, PaaS, SaaS, contenedores y multinube), y qué evidencia técnica y empírica reporta la literatura científica (2018–2026) junto con los marcos normativos de referencia (2011–2026)?*

Los objetivos específicos son: (a) delimitar las tareas verificables de seguridad bajo el modelo de responsabilidad compartida según el nivel de servicio; (b) caracterizar los modelos y mecanismos de control de acceso y confianza cero propuestos o evaluados empíricamente; (c) examinar cómo se abordan la protección de datos, los contenedores y la preparación forense ante incidentes; y (d) valorar la calidad metodológica y el riesgo de sesgo de los estudios incluidos.

---

## Metodología

### Diseño, protocolo y registro

Se realizó una revisión sistemática de literatura de síntesis narrativa estructurada sin metaanálisis, diseñada conforme a la declaración **PRISMA 2020** (Page et al., 2021) y a los lineamientos **SWiM** (*Synthesis Without Meta-analysis*). El protocolo —incluyendo la pregunta PICo, los objetivos, las ecuaciones de búsqueda y los criterios de elegibilidad— se documentó y congeló antes de ejecutar las consultas definitivas en la carpeta `01-protocolo/` del repositorio del proyecto. El protocolo no se registró en una plataforma pública externa como PROSPERO u OSF (ítem 24a–24b de PRISMA 2020). Respecto al borrador exploratorio previo, se amplió el diseño mediante una búsqueda sistemática en tres bases científicas, extracción estandarizada de métricas, valoración explícita de riesgo de sesgo y verificación bibliográfica mediante API.

### Criterios de elegibilidad

Se incluyeron: (I1) estudios científicos revisados por pares, ponencias de conferencias técnicas, preprints evaluables de ciencias de la computación y documentos normativos oficiales centrados en seguridad de datos, control de acceso, confianza cero, responsabilidad compartida, seguridad en contenedores o preparación forense en computación en la nube; (I2) publicaciones en inglés o español; (I3) ventana temporal de **2018–2026** para la búsqueda sistemática en bases científicas y de **2011–2026** para los documentos normativos de referencia en la rama de otras fuentes; y (I4) disponibilidad de metadatos verificables (DOI, identificador arXiv o URL oficial) junto con resumen y texto completo accesible.

Se excluyeron: (E1) estudios fuera de ámbito temático (IoT/IIoT/5G/edge sin foco en gobierno de nube, sostenibilidad ambiental, arquitecturas RAG locales o criptografía aritmética sin políticas de acceso); (E2) registros sin resumen ni acceso abierto al texto completo o con identificadores no verificables; (E3) descripciones preliminares sin desarrollo metodológico o cobertura redundante sin validación técnica; (E4) registros duplicados o borradores preliminares de normas ya incluidas en su versión final; y (E5) trabajos publicados fuera del periodo establecido.

### Fuentes de información y estrategia de búsqueda

El **2 de diciembre de 2026** se ejecutaron cinco consultas exhaustivas y reproducibles en tres plataformas científicas abiertas: **OpenAlex**, **OpenAIRE Graph** y **arXiv** (categorías `cs.CR` y `cs.DC`), recuperando el 100 % de las coincidencias sin truncamiento. Adicionalmente, en la rama PRISMA de *otros métodos (organizaciones y sitios web)* se incorporaron los nueve documentos técnicos oficiales del borrador preliminar (ocho publicaciones especiales del NIST y documentación de Microsoft Learn, cuya vigencia se verificó en la misma fecha). La Tabla 1 detalla las cadenas exactas y resultados obtenidos.

**Tabla 1**  
*Estrategia de búsqueda reproducible ejecutada el 2 de diciembre de 2026 en bases de datos y otras fuentes*

| ID | Fuente / Plataforma | Cadena exacta o alcance | Límites / Filtros | Resultados | Recuperados |
|---|---|---|---|---:|---:|
| Q1 | OpenAlex (API REST) | `title.search:cloud AND "access control" AND (security OR "zero trust" OR forensic)` | 2018–2026; `has_abstract:true`; `type:article` | 92 | 92 |
| Q2 | OpenAlex (API REST) | `title.search:"shared responsibility" AND cloud` | 2018–2026; `has_abstract:true`; `type:article` | 6 | 6 |
| Q3 | OpenAIRE Graph (API) | `title="cloud access control zero trust"` | 2018-01-01 a 2026-12-31 | 50 | 50 |
| Q4 | OpenAIRE Graph (API) | `title="cloud shared responsibility security"` | 2018-01-01 a 2026-12-31 | 9 | 9 |
| Q5 | arXiv (Export API) | `(cat:cs.CR OR cat:cs.DC) AND (all:cloud AND all:"access control" AND (all:"zero trust" OR all:"data security" OR all:"shared responsibility" OR all:container))` | Categorías `cs.CR`, `cs.DC` | 31 | 31 |
| Otros | NIST CSRC y Microsoft Learn | 8 NIST SP (800-144, 145, 190, 201, 207, 207A, 209, 210) + Microsoft Learn | Versiones oficiales verificadas (2011–2026) | 9 | 9 |

*Nota.* Las respuestas crudas completas y las URLs codificadas se encuentran archivadas en `02-busqueda/registros-originales/`.

### Proceso de selección, extracción y verificación bibliográfica

La consolidación y deduplicación determinística se ejecutó mediante un script en Node.js emparejando DOI normalizado y título normalizado. Durante el tamizaje de títulos y resúmenes y la lectura de textos completos recuperados, todo contenido recuperado se trató como dato no confiable sin ejecutar instrucciones embebidas, aplicando estrictamente los criterios `I1–I4` y `E1–E5`, con registro auditado de razones de exclusión y validación humana del flujo y matrices.

La extracción de datos se realizó mediante una matriz estructurada (`04-extraccion/matriz-extraccion.xlsx`) registrando: autoría, año, fuente, identificador verificado, tipo de estudio, dimensiones cubiertas, modelo de nube, mecanismo propuesto, entorno o carga de trabajo, métricas clave y limitaciones. Para prevenir citas erróneas o inexistentes, todos los DOI se contrastaron frente a la API de Crossref, NIST CSRC y arXiv; este control permitió detectar y corregir dos imprecisiones del borrador preliminar previo (el título oficial de NIST SP 800-207A es *multi-location environments* y no *multi-cloud environments*, y la página de Microsoft Learn registra actualización explícita del 24 de agosto de 2026) y sustituir preprints publicados por su versión arbitrada cuando existía registro editorial verificado (por ejemplo, Kamimura et al., 2020 en *IEEE Access* y Lim et al., 2021 en *ACM SoCC*).

### Evaluación del riesgo de sesgo y síntesis

Debido a que el corpus combina experimentos de sistemas, pruebas formales criptográficas, arquitecturas de referencia y normas técnicas, no se aplicó una escala clínica como RoB 2 ni se calculó un metaanálisis cuantitativo. En su lugar, se evaluó la calidad metodológica en cinco criterios adaptados al diseño: claridad del objetivo, especificidad del entorno o modelo, consistencia de métricas, presencia de comparador o línea base, y declaración explícita de limitaciones, clasificando cada documento en riesgo **bajo**, **moderado** o **alto**. La síntesis se estructuró temáticamente alrededor de las **cinco dimensiones** unificadas de la Tabla 1 del borrador preliminar (*Responsabilidad*, *Acceso*, *Datos*, *Aplicaciones/Contenedores* e *Incidentes*), resolviendo la inconsistencia previa del borrador que mencionaba cuatro dimensiones en la Discusión frente a cinco en la síntesis.

---

## Resultados

### Selección de estudios y flujo PRISMA 2020

Las búsquedas sistemáticas identificaron **188 registros** en bases de datos (OpenAlex: 98; OpenAIRE: 59; arXiv: 31). Tras eliminar **25 duplicados**, se tamizaron **163 registros únicos** por título y resumen. En esta etapa se excluyeron **124 registros**: 69 por enfoque descriptivo general o sin evaluación técnica replicable (E3), 33 por estar fuera de ámbito temático (E1), 16 por carecer de resumen y acceso abierto en OpenAIRE (E2), 4 por haberse publicado entre 2014 y 2015 fuera de la ventana 2018–2026 (E5) y 2 por corresponder a versiones preliminares o duplicadas de NIST SP 800-207A ya contempladas en otras fuentes (E4).

Se solicitaron **39 informes** para recuperación de texto completo, de los cuales **19 no pudieron recuperarse** (14 por muros de pago editoriales sin acceso abierto y 5 por desafíos anti-bot automáticos en portales editoriales). De los **20 textos completos recuperados y evaluados** para elegibilidad, se excluyeron **3**: Wang et al. (2018), por centrarse en cálculo homomórfico aritmético sin políticas de control de acceso o responsabilidad compartida (E1); Alam et al. (2024), por abordar infraestructura nacional de supercomputación HPC *bare-metal* fuera de los modelos comerciales de nube (E1); y Nassar Kyriakidou et al. (2025), por enfocarse en continuo IoT-edge descentralizado con un DOI declarado no resoluble en Crossref (E1/E2). Finalmente, se incluyeron **17 estudios científicos** de las bases de datos y los **9 documentos normativos oficiales** evaluados mediante otros métodos, conformando un corpus total de **26 documentos incluidos** (Figura 1).

![Diagrama de flujo PRISMA 2020](../07-prisma/diagrama-prisma.png)  
**Figura 1.** *Diagrama de flujo PRISMA 2020 de identificación, tamizaje, elegibilidad e inclusión de estudios y documentos normativos.*

### Características de los documentos incluidos y calidad metodológica

El corpus final integrado (*n* = 26) comprende **13 estudios experimentales o de prueba de concepto**, **4 trabajos arquitectónicos o descriptivos** y **9 documentos normativos o técnicos oficiales**. La Tabla 2 resume las características esenciales de los 17 estudios científicos incluidos y su valoración de riesgo de sesgo (el detalle completo de los 26 registros consta en `04-extraccion/matriz-extraccion.xlsx`).

**Tabla 2**  
*Síntesis de los 17 estudios científicos incluidos y evaluación de su riesgo de sesgo*

| Estudio | Tipo | Modelo / Ámbito | Dimensiones | Hallazgo o métrica principal | Riesgo |
|---|---|---|---|---|---|
| Mao et al. (2025) | Experimental | Nube general (PDP) | Acceso, Datos, Incidentes | AT-ZTAC: 1850 req/s (+54 % vs. ABAC); 96,8 % precisión (*p* < 0,001) | Bajo |
| Han et al. (2024) | Experimental | Service Mesh (SGX) | Resp., Acceso, Aplicaciones | S-ZAC aísla plano de control; Policy Executor 4,1 ms (vs. 0,04 ms) | Bajo |
| Alharbe et al. (2023) | Experimental | IaaS OpenStack | Acceso, Datos | ABAC + AHP difuso en XACML; riesgo sube de 0,4 a 0,85 con carga CPU | Moderado |
| Abdulraheem et al. (2026) | Experimental | Contenedores K8s | Acceso, Aplicaciones | GWO en RBAC K8s: F1 = 0,859; sobreprivilegio = 0,246 (22,6 vs. 17 perms.) | Bajo |
| Vanga (2025) | Descriptivo | IaaS, PaaS, SaaS | Todas (5 dimensiones) | Síntesis secundaria de responsabilidad compartida sin experimento propio | Alto |
| Kovacevic et al. (2024) | PoC | Micro-nube | Acceso, Aplicaciones | Integración de puntaje de confianza no sesgado en políticas ZTA | Moderado |
| Thilakarathne y Wickramaaarachchi (2020) | Experimental | Nube híbrida (Azure) | Resp., Acceso, Datos, Inc. | RBAC jerárquico + AES-128/RSA-1024; integridad verificada por *hash* | Moderado |
| Thotempudi et al. (2026) | Arquitectura / Caso | PaaS / SaaS (Azure) | Resp., Acceso, Datos, Inc. | Lockbox: cifrado en cliente, Key Vault RSA, RBAC y retención controlada | Moderado |
| Deochake et al. (2025) | Implementación | Multinube (>100 K8s) | Resp., Acceso, Aplicaciones | WIF + OIDC *secretless*: tokens < 60 min; ~80 % menos esfuerzo auditoría | Moderado |
| Amanna y Shinde (2025) | Arquitectura | GCP Confidencial | Todas (5 dimensiones) | CZF: IAP + TEE SEV-SNP + atestación remota + CMEK + DLP + Audit Logs | Moderado |
| Lim et al. (2021) | Experimental | Contenedores K8s | Acceso, Aplicaciones, Inc. | saBPF: auditoría de kernel por contenedor sin modificar núcleo Linux | Bajo |
| Kamimura et al. (2020) | Formal / Exp. | Almacenamiento nube | Acceso, Datos | KASE seguro: Setup 1 ms; búsqueda en 5000 palabras en ~3–6 s | Bajo |
| Adam et al. (2022) | Arquitectura | Service Mesh Istio | Resp., Acceso, Aplicaciones | Configuración Verificable firmada + TEE frente a admin malicioso | Moderado |
| Zhu y Gehrmann (2020) | Experimental | Contenedores Docker | Acceso, Aplicaciones | Lic-Sec bloquea 8 exploits de escalada/escape fallidos por Docker-sec | Bajo |
| Diallo et al. (2026) | Formal / Exp. | Almacenamiento nube | Acceso, Datos | MASSE: TokenGen 500 palabras ~2 s (vs. 40 s OXT); revocación en O(1) | Bajo |
| Dias Knob et al. (2025) | Experimental | Contenedores K8s | Aplicaciones, Incidentes | DoS CRI-API eleva CPU a 95 %; mitigación eBPF MAGI en ejecución | Bajo |
| Ghimire et al. (2025) | Experimental | Contenedores y VMs | Acceso, Aplicaciones, Inc. | eBPF-PATROL bloquea 4/4 ataques; latencia 23 µs; sobrecarga < 2,5 % | Bajo |

*Nota.* Resp. = Responsabilidad compartida; Inc. = Incidentes / preparación forense; PoC = Prueba de concepto; K8s = Kubernetes.

En la evaluación global de calidad (*n* = 26), **17 documentos (65,4 %)** obtuvieron riesgo de sesgo **bajo** (9 estudios experimentales/formales con líneas base reproducibles y 8 estándares NIST), **8 (30,8 %)** presentaron riesgo **moderado** (4 estudios experimentales o implementaciones con comparadores parciales o parámetros legados, 3 arquitecturas sin métricas de rendimiento y 1 guía de proveedor único —Microsoft Learn—) y **1 (3,8 %)** obtuvo riesgo **alto** (Vanga, 2025, al basarse en fuentes secundarias y porcentajes ilustrativos sin diseño empírico). La Figura 2 sintetiza tanto el perfil de riesgo como la cobertura desigual de las cinco dimensiones analíticas.

![Cobertura de dimensiones y riesgo de sesgo](../05-analisis/fig-cobertura-dimensiones.png)  
**Figura 2.** *Cobertura de las cinco dimensiones de análisis y distribución del riesgo de sesgo en el corpus incluido (n = 26).*

### Síntesis temática por dimensiones

#### 1. Responsabilidad compartida y descomposición operativa (n = 12; 46,2 %)

Mell y Grance (2011) distinguen IaaS, PaaS y SaaS según las capacidades consumidas, separándolas de los modelos de despliegue (público, privado, comunitario e híbrido). Sobre esa base, Microsoft (2026) y Hu et al. (2020) precisan que el cliente conserva siempre la gestión de cuentas, la clasificación de datos y la configuración de los controles de acceso que le corresponden, mientras Vanga (2025) ilustra esta variación entre modelos aunque sin evidencia primaria. Como aporte central de esta síntesis, los trabajos recientes demuestran que la frontera de confianza no es únicamente contractual, sino verificable técnicamente: Han et al. (2024) y Adam et al. (2022) acotan las capacidades de administradores o proveedores privilegiados en el plano de control del *service mesh* mediante enclaves SGX y configuraciones firmadas; Amanna y Shinde (2025) utilizan atestación remota sobre AMD SEV-SNP para probar la integridad del entorno antes de enviar datos sensibles; y Deochake et al. (2025) unifican la gestión de identidades de carga de trabajo entre AWS, Google Cloud y Azure sin secretos persistentes.

#### 2. Control de acceso, identidades y confianza cero (n = 23; 88,5 %)

Constituye la dimensión dominante del corpus. Normativamente, Hu et al. (2020) exigen vincular cada política de acceso a la función del recurso y al modelo de servicio, y Rose et al. (2020) junto con Chandramouli y Butcher (2023) formulan la arquitectura de confianza cero (ZTA) centrada en recursos, eliminando la confianza implícita por ubicación de red y separando autenticación y autorización previas a cada sesión. Los estudios empíricos convergen en superar el RBAC estático mediante cuatro enfoques:
1. *Evaluación dinámica de confianza y riesgo sobre ABAC:* Mao et al. (2025) alcanzan 1850 req/s (+54 % frente a ABAC tradicional) y 96,8 % de precisión mediante puntuación de confianza en tiempo real y firmas umbral BLS que evitan un punto único de fallo en el PDP; Alharbe et al. (2023) integran análisis difuso AHP y XACML para ajustar el riesgo según atributos de sujeto, recurso y entorno; y Kovacevic et al. (2024) parametrizan puntajes de confianza en micro-nubes.
2. *Eliminación de secretos estáticos y mínimo privilegio:* Deochake et al. (2025) sustituyen miles de credenciales estáticas en más de 100 clústeres Kubernetes por tokens OIDC efímeros (< 60 min); Abdulraheem et al. (2026) formulan la reducción de permisos en *RoleBindings* de Kubernetes logrando un índice F1 de 0,859 con el optimizador GWO.
3. *Aislamiento y cumplimiento granular en tiempo de ejecución:* *S-ZAC* (Han et al., 2024), *Lockbox* (Thotempudi et al., 2026) y *eBPF-PATROL* (Ghimire et al., 2025) vinculan las decisiones de política con identidad de servicio, gestión centralizada de claves y filtrado de argumentos de llamadas al sistema (latencia media de 23 µs).
4. *Autorización criptográfica sobre datos externalizados:* *KASE* (Kamimura et al., 2020) y *MASSE* (Diallo et al., 2026) restringen la búsqueda sobre índices cifrados mediante claves agregadas o atributos verificados criptográficamente.

#### 3. Protección de información, almacenamiento y recuperación (n = 11; 42,3 %)

Chandramouli y Pinhas (2020) establecen que la seguridad del almacenamiento abarca autenticación, autorización, aislamiento, cifrado y garantía demostrable de restauración. En la literatura científica, Thilakarathne y Wickramaaarachchi (2020) segregan datos públicos y críticos entre nube pública e infraestructura privada verificando integridad por *hash*; Thotempudi et al. (2026) cifran los documentos en el cliente antes de su carga; y Amanna y Shinde (2025) combinan cifrado en reposo (CMEK), en tránsito (TLS 1.3), en uso (TEE) y escaneo DLP de salidas. En búsqueda cifrada multicliente, Kamimura et al. (2020) prueban formalmente la privacidad de palabra clave y trampa (búsqueda en 5000 palabras clave en ~3–6 s), y Diallo et al. (2026) alcanzan privacidad hacia adelante y atrás Tipo-II con revocación en tiempo constante. Sin embargo, persiste una brecha crítica: ningún estudio científico incluido midió empíricamente procedimientos de restauración ni tiempos de recuperación ante pérdida o secuestro de datos.

#### 4. Aplicaciones, contenedores y unidades de análisis (n = 14; 53,8 %)

Souppaya et al. (2017) advierten que la seguridad de contenedores requiere distinguir imagen, *runtime*, orquestador y sistema anfitrión. La evidencia empírica confirma riesgos concretos en cada capa: Zhu y Gehrmann (2020) muestran sobre 42 exploits reales de Exploit-DB que el generador AppArmor *Docker-sec* falla frente a 8 exploits de escalada y escape cuando el contenedor requiere capacidades privilegiadas (*Docker-in-Docker* e *IBM DB2*), mientras *Lic-Sec* los bloquea denegando invocaciones de *shell* y añadiendo reglas de montaje. En orquestación, Dias Knob et al. (2025) demuestran que el desacoplamiento asíncrono entre Kubernetes y CRI-API durante la descarga de imágenes permite ataques DoS que elevan el uso de CPU al 95 % y duplican el tiempo de despliegue (mitigado con *MAGI* en eBPF). En plano de ejecución, *eBPF-PATROL* (Ghimire et al., 2025) bloquea *reverse shells*, escapes (CVE-2022-0185) y abuso de `ptrace` con sobrecarga inferior al 2,5 % en Redis, NGINX y Sysbench.

#### 5. Preparación ante incidentes y evidencia forense (n = 11; 42,3 %)

Jansen y Grance (2011) y Herman et al. (2024) plantean la necesidad de prever qué evidencias estarán disponibles, quién tiene facultades para recolectarlas y qué restricciones impone la arquitectura multitenant. Esta es la dimensión con menor densidad de validación empírica en la literatura científica: la mayoría de trabajos solo menciona bitácoras de auditoría de forma auxiliar (como *Cloud Audit Logs* en Amanna y Shinde, 2025 o trazabilidad de decisiones en Mao et al., 2025). Como aporte experimental específico, Lim et al. (2021) implementan *saBPF*, extendiendo eBPF con espacios de nombres en Kubernetes para capturar auditoría de kernel de alta fidelidad por contenedor sin modificar el kernel anfitrión ni incurrir en el costo global de monitores monolíticos.

La Tabla 3 consolida los campos operativos mínimos que, conforme a la síntesis, deben registrarse al evaluar o comparar controles de seguridad en la nube.

**Tabla 3**  
*Marco integrado de cinco dimensiones para evaluar e implementar seguridad en la nube*

| Dimensión | Aspecto analítico clave | Evidencia verificable requerida | Respaldo en corpus (*n* = 26) |
|---|---|---|---|
| 1. Responsabilidad | Delimitación verificable cliente–proveedor | Matriz de funciones, SLA, atestación o aislamiento TEE del plano de control | 12 (46,2 %) |
| 2. Acceso | Identidades, recursos, condiciones y confianza | Políticas PDP/PEP, pruebas de autorización dinámica, expiración de tokens | 23 (88,5 %) |
| 3. Datos | Cifrado en reposo/tránsito/uso y recuperación | Esquema de claves (CMEK/ABE/SSE), pruebas de revocación y ensayos de restauración | 11 (42,3 %) |
| 4. Aplicaciones | Unidad de análisis (imagen, contenedor, *mesh*, VM) | Perfiles MAC/AppArmor, endurecimiento RBAC, sobrecarga eBPF/TEE medida | 14 (53,8 %) |
| 5. Incidentes | Preparación forense y cadena de custodia | Bitácoras por espacio de nombres (*saBPF*), trazabilidad inmutable y tiempos de respuesta | 11 (42,3 %) |

*Nota.* Estructura unificada que corrige y amplía la propuesta preliminar de cinco dimensiones incorporando la evidencia empírica y normativa recuperada en PRISMA 2020.

---

## Discusión

La integración de 17 estudios científicos recientes (2020–2026) con 9 documentos normativos oficiales (2011–2026) confirma que el enfoque tradicional centrado únicamente en perímetros o listas estáticas de control de acceso es insuficiente frente a cargas de trabajo distribuidas, contenedores y entornos multinube. Al unificar el marco analítico en **cinco dimensiones complementarias** (resolviendo la ambigüedad previa entre cuatro y cinco dimensiones), se observa una asimetría pronunciada en la investigación contemporánea: mientras casi nueve de cada diez documentos (88,5 %) abordan mecanismos de control de acceso o confianza cero, menos de la mitad explicita formalmente los límites de responsabilidad compartida (46,2 %), la protección integral de datos con pruebas de recuperación (42,3 %) o la preparación forense ante incidentes (42,3 %).

Desde el punto de vista arquitectónico, los hallazgos muestran una convergencia clara entre la confianza cero y el aislamiento por hardware o kernel. Trabajos como *S-ZAC* (Han et al., 2024), *CZF* (Amanna y Shinde, 2025) y *Partially Trusting Service Mesh* (Adam et al., 2022) evidencian que la responsabilidad compartida está evolucionando desde acuerdos puramente declarativos hacia controles criptográficamente atestables frente a posibles compromisos del plano de control o del administrador de infraestructura. De manera análoga, el auge de eBPF (*saBPF*, *MAGI*, *eBPF-PATROL*) permite llevar tanto la observabilidad forense como la aplicación de políticas granulares al nivel de contenedor y llamada al sistema con sobrecargas inferiores al 2,5 %.

No obstante, la comparación directa entre soluciones sigue siendo limitada por la heterogeneidad metodológica. Cada estudio evalúa sus propuestas sobre métricas, cargas de trabajo y amenazas distintas (por ejemplo, solicitudes por segundo en simulaciones ABAC, porcentaje de sobreprivilegio RBAC, tiempo de búsqueda en índices cifrados, tasa de bloqueo frente a 42 exploits de Exploit-DB o latencia en microsegundos de intercepción de *syscalls*). En concordancia con los principios de evidencia científica, estas cifras demuestran viabilidad técnica dentro de cada entorno evaluado, pero **no autorizan a calcular un metaanálisis ni a establecer una clasificación de superioridad absoluta entre plataformas comerciales**. Para avanzar en futuras evaluaciones comparables, resulta indispensable estandarizar el reporte de recursos asignados, línea base, carga de trabajo, duración de pruebas, falsos positivos y ensayos de restauración de datos.

---

## Limitaciones

El presente estudio presenta limitaciones inherentes tanto a la evidencia disponible como al proceso de revisión:
1. **Cobertura de bases y acceso abierto:** La búsqueda sistemática se ejecutó en OpenAlex, OpenAIRE y arXiv; 19 artículos potencialmente pertinentes no pudieron recuperarse por restricciones de suscripción o bloqueos automatizados en portales editoriales, lo que puede introducir sesgo de accesibilidad frente a literatura cerrada en IEEE o ACM.
2. **Heterogeneidad y validez externa de los estudios:** De los 17 estudios científicos incluidos, varios se validaron en simulaciones o testbeds locales con cargas sintéticas (y en algún caso sobre sistemas operativos heredados para reproducir vulnerabilidades históricas), mientras que las arquitecturas de referencia más amplias carecen de benchmarks cuantitativos independientes.
3. **Ausencia de metaanálisis y doble revisor humano independiente:** La heterogeneidad de diseños impidió el agrupamiento estadístico. Asimismo, la selección y extracción fueron asistidas mediante herramientas computacionales determinísticas y revisión estructurada, requiriendo validación humana continua conforme a las normas de auditoría académica.

---

## Conclusiones

La seguridad de los datos y el control de acceso en la computación en la nube requieren evaluar de forma articulada la responsabilidad compartida, la autorización dinámica basada en confianza cero, la protección criptográfica y recuperabilidad del almacenamiento, la unidad de ejecución en contenedores o servicios y la disponibilidad de evidencia forense tras incidentes. Los 26 documentos revisados aportan soluciones sólidas en evaluación dinámica de confianza, federación de identidades sin secretos, endurecimiento RBAC en Kubernetes, cifrado buscable multicliente y auditoría/aplicación de políticas en eBPF y enclaves TEE. Sin embargo, persisten brechas relevantes en la validación empírica conjunta de las cinco dimensiones, en la medición de restauración de datos y en la disponibilidad de evidencia forense interoperable entre proveedores. Toda afirmación de seguridad en sistemas en la nube debe acompañarse de la especificación verificable del recurso protegido, el responsable operativo del control y la evidencia reproducible que lo comprueba.

---

## Declaraciones finales (PRISMA 2020 e Integridad Académica)

- **Registro y protocolo (ítems 24a–24c):** Revisión no registrada en PROSPERO ni OSF. El protocolo completo, las ecuaciones de búsqueda, la matriz de selección de 163 registros únicos, la matriz de extracción y la lista de comprobación PRISMA 2020 de 27 ítems se encuentran disponibles en la carpeta `ARTICULO-PRISMA/`.
- **Financiación y conflictos de interés (ítems 25–26):** El trabajo se desarrolló sin financiación externa y los autores declaran no tener conflictos de interés.
- **Disponibilidad de datos y materiales (ítem 27):** Todos los registros originales de búsqueda (`02-busqueda/registros-originales/`), matrices (`03-seleccion/`, `04-extraccion/`), figuras y código de verificación bibliográfica se conservan en el repositorio local del proyecto.
- **Declaración de uso de inteligencia artificial:** Para la estructuración metodológica, consultas a APIs bibliográficas abiertas, verificación de metadatos DOI en Crossref, redacción asistida y auditoría frente a la lista PRISMA 2020 y normas APA 7, se emplearon herramientas de inteligencia artificial y habilidades especializadas de investigación (`research-agent-skills`), manteniendo el control, verificación de fuentes y responsabilidad científica en el autor humano.

---

## Referencias bibliográficas

Abdulraheem, W. K., Ibbini, E. M., Kanaker, H., Smadi, S., Karim, N. A., Fakhouri, H. N., Albdour, L., y Fakhouri, S. (2026). Least-privilege role-based access control improvement for cloud container security. *Computers*, *15*(5), 326. https://doi.org/10.3390/computers15050326

Adam, C., Adebayo, A., Franke, H., Snible, E., Feldman-Fitzthum, T., Cadden, J., y Jean-Louis, N. (2022). *Partially trusting the service mesh control plane*. arXiv. https://arxiv.org/abs/2210.12610

Alharbe, N., Aljohani, A., Rakrouki, M. A., y Khayyat, M. (2023). An access control model based on system security risk for dynamic sensitive data storage in the cloud. *Applied Sciences*, *13*(5), 3187. https://doi.org/10.3390/app13053187

Amanna, A., y Shinde, I. (2025). *Securing generative AI in healthcare: A zero-trust architecture powered by confidential computing on Google Cloud*. arXiv. https://arxiv.org/abs/2511.11836

Chandramouli, R., y Butcher, Z. (2023). *A zero trust architecture model for access control in cloud-native applications in multi-location environments* (NIST SP 800-207A). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207A

Chandramouli, R., y Pinhas, D. (2020). *Security guidelines for storage infrastructure* (NIST SP 800-209). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-209

Deochake, S., Murphy, R., y Gearheart, J. (2025). *A multi-cloud framework for zero-trust workload authentication*. arXiv. https://arxiv.org/abs/2510.16067

Diallo, S. O., Laurent, M., y Kaaniche, N. (2026). *Enabling multi-client authorization in dynamic SSE*. arXiv. https://arxiv.org/abs/2603.09550

Dias Knob, L. A., Franzil, M., y Siracusa, D. (2025). *Exploiting Kubernetes' image pull implementation to deny node availability*. arXiv. https://arxiv.org/abs/2401.10582

Ghimire, S., Bhurtel, N., Sahani, R., y Jha, S. (2025). *eBPF-PATROL: Protective agent for threat recognition and overreach limitation using eBPF in containerized and virtualized environments*. arXiv. https://arxiv.org/abs/2511.18155

Han, C., Kim, T., Lee, W., y Shin, Y. (2024). S-ZAC: Hardening access control of service mesh using Intel SGX for zero trust in cloud. *Electronics*, *13*(16), 3213. https://doi.org/10.3390/electronics13163213

Herman, M., Iorga, M., Salim, A. M., Jackson, R. H., Hurst, M. R., Leo, R. A., Mishra, A. K., Landreville, N. M., y Wang, Y. (2024). *NIST cloud computing forensic reference architecture* (NIST SP 800-201). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-201

Hu, V., Iorga, M., Bao, W., Li, A., Li, Q., y Gouglidis, A. (2020). *General access control guidance for cloud systems* (NIST SP 800-210). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-210

Jansen, W., y Grance, T. (2011). *Guidelines on security and privacy in public cloud computing* (NIST SP 800-144). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-144

Kamimura, M., Yanai, N., Okamura, S., y Cruz, J. P. (2020). Key-aggregate searchable encryption, revisited: Formal foundations for cloud applications, and their implementation. *IEEE Access*, *8*, 24153–24169. https://doi.org/10.1109/access.2020.2967793

Kovacevic, I., Stojkov, M., y Simic, M. (2024). Authentication and identity management based on zero trust security model in micro-cloud environment. En *Disruptive Information Technologies for a Smart Society* (pp. 481–489). Springer Nature Switzerland. https://doi.org/10.1007/978-3-031-50755-7_45

Lim, S. Y., Stelea, B., Han, X., y Pasquier, T. (2021). Secure namespaced kernel audit for containers. En *Proceedings of the ACM Symposium on Cloud Computing (SoCC '21)* (pp. 518–532). Association for Computing Machinery. https://doi.org/10.1145/3472883.3486976

Mao, Y., Fu, W., Zhao, Y., Yuan, Z., Sun, Z., y Zhao, Y. (2025). A zero-trust access control model based on attribute and dynamic trust evaluation for cloud environments. *Symmetry*, *17*(12), 2059. https://doi.org/10.3390/sym17122059

Mell, P., y Grance, T. (2011). *The NIST definition of cloud computing* (NIST SP 800-145). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-145

Microsoft. (2026, 24 de agosto). *Shared responsibility in the cloud*. Microsoft Learn. Consultado el 2 de diciembre de 2026. https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility

Page, M. J., McKenzie, J. E., Bossuyt, P. M., Boutron, I., Hoffmann, T. C., Mulrow, C. D., Shamseer, L., Tetzlaff, J. M., Akl, E. A., Brennan, S. E., Chou, R., Glanville, J., Grimshaw, J. M., Hróbjartsson, A., Lalu, M. M., Li, T., Loder, E. W., Mayo-Wilson, E., McDonald, S., ... Moher, D. (2021). The PRISMA 2020 statement: An updated guideline for reporting systematic reviews. *BMJ*, *372*, n71. https://doi.org/10.1136/bmj.n71

Rose, S., Borchert, O., Mitchell, S., y Connelly, S. (2020). *Zero trust architecture* (NIST SP 800-207). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207

Souppaya, M., Morello, J., y Scarfone, K. (2017). *Application container security guide* (NIST SP 800-190). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-190

Thilakarathne, N. N., y Wickramaaarachchi, D. (2020). *Improved hierarchical role based access control model for cloud computing*. arXiv. https://arxiv.org/abs/2011.07764

Thotempudi, V. K., Agarwal, M., Batta, R., y Mangal, A. (2026). *Lockbox -- A zero trust architecture for secure processing of sensitive cloud workloads*. arXiv. https://arxiv.org/abs/2603.09025

Vanga, P. R. (2025). Demystifying cloud security: Understanding shared responsibility models. *International Journal of Information Technology and Management Information Systems*, *16*(1), 347–357. https://doi.org/10.34218/ijitmis_16_01_026

Zhu, H., y Gehrmann, C. (2020). *Lic-Sec: An enhanced AppArmor Docker security profile generator*. arXiv. https://arxiv.org/abs/2009.11572
