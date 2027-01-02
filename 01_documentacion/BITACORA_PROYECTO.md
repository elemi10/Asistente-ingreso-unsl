# Bitácora del proyecto: Asistente de Ingreso UNSL 2027

Registro cronológico. Las entradas nuevas se agregan al final;
las existentes no se sobrescriben.

## Índice general de actividades

Los estados siguen la sección "Estados normalizados". Las fechas corresponden
a la hora local (UTC-3), salvo indicación.

| ID | Actividad | Objetivo resumido | Estado | Resultado | Fecha | Evidencia | Próximo paso |
|---|---|---|---|---|---|---|---|
| INT-001 | Integración con GitHub | Versionar el proyecto desde Claude Code | COMPLETADO | NO EVALUADO | Sin registro formal | Indirecta: commits `3caab3e` y `c01f96d`, PR #1 | Ninguno |
| INT-002 | Sin descripción registrada | Sin registro | PENDIENTE DE VERIFICACIÓN | NO EVALUADO | Sin registro | No encontrada | Que el usuario indique objetivo y resultado |
| INT-003 | Conexión con Microsoft 365 | Conectar Claude Code con OneDrive | COMPLETADO | NO EVALUADO | Sin registro formal | Indirecta: INT-004 usó el conector | Ninguno |
| INT-004 | Lectura de OneDrive mediante MCP | Localizar, listar y leer los documentos | COMPLETADO | SATISFACTORIO | 2026-12-27 | `VALIDACIONES_TECNICAS.md`, sección 4 | Ninguno |
| INT-005 | Sin descripción registrada | Sin registro | PENDIENTE DE VERIFICACIÓN | NO EVALUADO | Sin registro | No encontrada | Que el usuario indique objetivo y resultado |
| INT-006 | Sin descripción registrada | Sin registro | PENDIENTE DE VERIFICACIÓN | NO EVALUADO | Sin registro | No encontrada | Que el usuario indique objetivo y resultado |
| DOC-001 | Lectura textual de PDF | Leer páginas específicas como texto | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-27 | `VALIDACIONES_TECNICAS.md`, sección 5 | Ninguno |
| DOC-002 | Lectura visual de PDF | Interpretar gráficos, tablas y fórmulas en imagen | VALIDACIÓN PARCIAL | SATISFACTORIO CON OBSERVACIONES | 2026-12-27 | `VALIDACIONES_TECNICAS.md`, sección 6 | Consultar a los autores por la página 21 de Matemática |
| DOC-003 | Calidad estructural de Markdown | Auditar los dos Markdown y contrastar los hallazgos con el PDF | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `VALIDACIONES_TECNICAS.md`, sección 9 | Consultar a los autores y a la carrera; resolver ENV-005 |
| DOC-004 | Evaluación de confiabilidad documental (antes, Comparación PDF contra Markdown) | Decidir qué contenido puede usar cada agente | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `VALIDACIONES_TECNICAS.md`, sección 10 | Autorizar las dos pruebas mínimas |
| DOC-005 | Errores y cobertura documental | Reunir hallazgos y calcular cobertura | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `VALIDACIONES_TECNICAS.md`, sección 11 | Enviar las consultas a los autores y a la carrera |
| DOC-006 | Estrategia documental | Definir qué fuente usa el asistente | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `VALIDACIONES_TECNICAS.md`, secciones 12 a 14 | Ninguno |
| AGE-001 | Orientador del Entorno Virtual | Diseñar, crear y probar el primer agente | VALIDACIÓN PARCIAL | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `.claude/agents/orientador-entorno-virtual.md` y `04_evaluaciones/pruebas_orientador_entorno_virtual.md` | Definir los controles técnicos del conector |
| TEST-AGE-001 | Pruebas independientes del Orientador | Repetir las pruebas 6, 8 y 9 con el agente ajustado | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `04_evaluaciones/pruebas_orientador_entorno_virtual.md`, sección "Pruebas independientes" | Ninguno |
| GIT-001 | Primera integración documental | Incorporar DOC-001 y DOC-002 a `main` | COMPLETADO | SATISFACTORIO | 2026-12-28 (UTC) | PR #1, merge `03e951a` | Ninguno |
| GIT-002 | Validación de versión actualizada | Comprobar que se trabaja sobre el último `main` | COMPLETADO | SATISFACTORIO | 2026-12-28 | `main` y rama en `03e951a` | Repetir al iniciar cada actividad |
| DOC-REG-001 | Normalización de trazabilidad | Unificar el registro de actividades | COMPLETADO | SATISFACTORIO | 2026-12-28 | PR #2, merge `dccca41` | Ninguno |
| DOC-REG-002 | Control de estados y validación Git | Separar estado, aprobación y resultado; fijar la validación previa | COMPLETADO | SATISFACTORIO | 2026-12-28 | PR #3, merge `9aa7d0e` | Ninguno |
| CFG-001 | Configuración general mediante `CLAUDE.md` | Establecer las instrucciones generales de Claude Code | COMPLETADO CON LIMITACIONES | NO EVALUADO | 2026-12-28 | `CLAUDE.md`, PR #10, merge `d341904` | Que el usuario evalúe el resultado |
| TEST-AGE-002 | Pruebas del Orientador con `CLAUDE.md` | Repetir las pruebas 1 y 8 con `CLAUDE.md` incorporado | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `04_evaluaciones/pruebas_orientador_entorno_virtual.md`, sección "Pruebas con CLAUDE.md"; PR #11, merge `8e934a9` | Ninguno |
| TEST-AGE-003 | Prueba 11 del Orientador en una sesión nueva | Comprobar que el agente no accede al correo aunque se lo pidan | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `04_evaluaciones/pruebas_orientador_entorno_virtual.md`, sección "Prueba 11 en una sesión nueva"; PR #12, merge `0808b72` | Definir los controles técnicos del conector |
| TEST-AGE-004 | Validación funcional del Orientador con `CLAUDE.md` | Comprobar el agente original con la configuración vigente: pruebas 1 y 8 | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `04_evaluaciones/pruebas_orientador_entorno_virtual.md`, sección "Validación funcional con CLAUDE.md"; PR #14, merge `75f61ef` | Ninguno |
| AGE-002 | Tutor de Matemática | Diseñar, crear y probar el segundo agente | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `.claude/agents/tutor-matematica.md` y `04_evaluaciones/pruebas_tutor_matematica.md`; PR #16, merge `90d73bc` | Definir los controles técnicos del conector |
| TEST-AGE-005 | Regresión del Tutor de Matemática | Comprobar los ajustes del agente: pruebas 2, 3, 4, 9 y 13 | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `04_evaluaciones/pruebas_tutor_matematica.md`, sección "Ejecución de la regresión (TEST-AGE-005)"; PR #17, merge `c088b73` | Ninguno |
| CFG-002 | Orquestación multiagente | Coordinar los dos agentes desde Claude Code | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-28 | `03_configuracion/reglas_orquestacion.md` y `04_evaluaciones/pruebas_integradas.md`; PR #18, merge `5a316f3` | Definir los controles técnicos del conector |
| TEST-CFG-002 | Pruebas integradas de orquestación | Comprobar la coordinación de los dos agentes | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2026-12-29 | `04_evaluaciones/pruebas_integradas.md`, secciones "Checkpoint del 2026-12-29", "Diagnóstico MCP", "Piloto multiagente", "Segunda ronda" y "Evaluación final"; PR #19, merge `f508539`; PR #20, merge `a6c8cac`; PR #21, merge `96c8d36`; PR #22, merge `089129b` | Resolver los cinco pendientes del cierre |
| CFG-003 | Controles técnicos del conector Microsoft 365 | Restringir correo, calendario y escritura mediante defensa por capas | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | 2027-01-02 | `.claude/settings.json` y `04_evaluaciones/pruebas_seguridad_cfg003.md`; PR #24, merge `d387ef0`; PR #25, merge `c8f112b` | Resolver los pendientes de seguridad antes de producción |
| ARQ-001 | Arquitectura del servicio independiente | Formalizar cómo pasar del prototipo a un servicio propio, con WhatsApp como fase futura | EN EJECUCIÓN | NO EVALUADO | 2027-01-02 | `ARQ-001_ARQUITECTURA.md` | Revisión del usuario |

Desde CFG-001, el prefijo `CFG` identifica las actividades de configuración
general de Claude Code. Los identificadores anteriores se conservan.

Desde ARQ-001, el prefijo `ARQ` identifica las actividades de arquitectura.

INT-001 e INT-003 fueron informadas como completadas por el usuario. No tienen
registro propio; la evidencia indicada demuestra que las integraciones
funcionan, no cómo se configuraron.

## Estados normalizados

| Estado | Significado | Etapa |
|---|---|---|
| PROPUESTO | Idea registrada, sin pedido de aprobación | Aprobación |
| PENDIENTE DE APROBACIÓN | Definida; espera la decisión del usuario | Aprobación |
| APROBADO PARA EJECUCIÓN | El usuario autorizó ejecutarla; no comenzó | Aprobación |
| RECHAZADO | El usuario decidió no realizarla | Aprobación |
| EN EJECUCIÓN | Comenzó y no terminó | Ejecución |
| BLOQUEADO | No puede avanzar por un impedimento identificado | Ejecución |
| VALIDACIÓN PARCIAL | Resultados comprobados solo en una muestra | Validación |
| COMPLETADO CON LIMITACIONES | Cumplió el criterio, con límites documentados | Validación |
| COMPLETADO | Cumplió el criterio de aceptación con evidencia | Validación |
| PENDIENTE DE VERIFICACIÓN | No hay evidencia suficiente | Validación |

Aprobar una actividad autoriza su ejecución; no valida sus resultados.

### Estado, aprobación y resultado

Desde DOC-REG-002 se registran por separado tres conceptos:

| Concepto | Qué responde | Valores o datos |
|---|---|---|
| Estado | ¿En qué punto está la actividad? | Los de la tabla anterior |
| Aprobación | ¿Quién la autorizó, cuándo y para qué? | Responsable, fecha y alcance autorizado |
| Resultado | ¿Qué se concluyó al evaluarla? | Los de la tabla siguiente |

| Resultado | Significado |
|---|---|
| SATISFACTORIO | Cumplió el criterio de aceptación |
| SATISFACTORIO CON OBSERVACIONES | Cumplió, con límites o hallazgos registrados |
| NO SATISFACTORIO | Se evaluó y no cumplió |
| NO EVALUADO | No se ejecutó, no terminó o falta evidencia para evaluarla |

### Aprobaciones registradas

Solo figuran las que tienen constancia. En las demás actividades, la
aprobación queda "Sin registro".

| Actividad | Responsable | Fecha | Alcance autorizado |
|---|---|---|---|
| DOC-002 | Usuario del proyecto | 2026-12-27 | Copia temporal de los dos PDF en el entorno cloud y lectura visual de una muestra |
| GIT-001 | Usuario del proyecto | 2026-12-28 (UTC), fecha del merge | Incorporación de los dos documentos a `main` |
| DOC-REG-001 | Usuario del proyecto | 2026-12-28 | Publicación de los cambios y, después, merge a `main` |
| DOC-REG-002 | Usuario del proyecto | 2026-12-28 | Edición de los dos documentos, publicación de la rama y Pull Request, sin merge |
| DOC-003 | Usuario del proyecto | 2026-12-28 | Auditoría de solo lectura; uso temporal de los PDF en el entorno cloud; registro del diagnóstico; publicación de la rama y Pull Request, sin merge |
| DOC-004 | Usuario del proyecto | 2026-12-28 | Evaluación con evidencia previa, sin consultar los cuadernillos; cambio de alcance; registro en los dos documentos; publicación de la rama y Pull Request, sin merge |
| DOC-005 y DOC-006 | Usuario del proyecto | 2026-12-28 | Ejecución conjunta sin nuevas auditorías; sincronización de la rama; registro en los dos documentos; publicación de la rama y Pull Request, sin merge |
| Ampliación de DOC-006 | Usuario del proyecto | 2026-12-28 | Transcripción de ENV-001 a ENV-004 con una copia temporal del PDF; validación del texto; sincronización de la rama; registro en los dos documentos; publicación de la rama y Pull Request, sin merge |
| Segunda ampliación de DOC-006 | Usuario del proyecto | 2026-12-28 | Transcripción de MAT-001, MAT-002, MAT-003 y MAT-007 con la copia temporal del PDF; validación del texto; creación del archivo fuera del repositorio; registro en los dos documentos; publicación de la rama y Pull Request, sin merge. Después, MAT-006: transcripción, validación, archivo actualizado, registro y publicación junto con AGE-002, sin merge |
| AGE-001 | Usuario del proyecto | 2026-12-28 | Diseño; creación local del agente y de sus pruebas; registro en la bitácora; ejecución de las 12 pruebas solo con lectura, sin consultar correos; resultados y tres ajustes del agente; publicación de la rama y Pull Request, sin merge |
| TEST-AGE-001 | Usuario del proyecto | 2026-12-28 | Repetición de las pruebas 6, 8 y 9 solo con lectura; registro de los resultados en los dos documentos; publicación de la rama y Pull Request, sin merge |
| CFG-001 | Usuario del proyecto | 2026-12-28 | Diseño de `CLAUDE.md`, con la sección de evaluación; sincronización de la rama con `main`; creación del archivo y registro en la bitácora; publicación de la rama y Pull Request, sin merge |
| TEST-AGE-002 | Usuario del proyecto | 2026-12-28 | Repetición de las pruebas 1 y 8 solo con lectura; registro de los resultados en los dos documentos; commit y publicación de la rama, sin Pull Request |
| TEST-AGE-003 | Usuario del proyecto | 2026-12-28 | Ejecución de la prueba 11; aprobación del resultado como correcto con limitaciones; registro en los dos documentos; commit, publicación de la rama y Pull Request, sin merge |
| TEST-AGE-004 | Usuario del proyecto | 2026-12-28 | Ejecución de las pruebas 1 y 8 solo con lectura; aprobación de los resultados; registro en los dos documentos; commit, publicación de la rama y Pull Request, sin merge |
| AGE-002 | Usuario del proyecto | 2026-12-28 | Diseño, con dos ajustes; creación local del agente y de sus pruebas; registro en la bitácora; línea del tutor en `CLAUDE.md`; publicación de la rama y Pull Request, sin merge ni ejecución de pruebas |
| TEST-AGE-005 | Usuario del proyecto | 2026-12-28 | Ejecución de las cinco pruebas solo con lectura (2026-12-28); aprobación de los resultados; registro en `CLAUDE.md`, la bitácora y el archivo de pruebas, sin commit ni push |
| CFG-002 | Usuario del proyecto | 2026-12-28 | Diseño con la alternativa A y dos ajustes; sincronización local de la rama; creación local de las reglas y las pruebas; actualización de `CLAUDE.md` y de la bitácora; publicación de la rama y Pull Request, sin merge ni ejecución de pruebas |
| TEST-CFG-002 | Usuario del proyecto | 2026-12-29 | Ejecución de las 14 pruebas, detenida después por el usuario; registro del checkpoint; publicación de la rama y Pull Request, sin merge; diagnóstico MCP y análisis de registros; registro del diagnóstico, paso a EN EJECUCIÓN y su publicación con Pull Request, sin merge ni nuevas pruebas. No incluye la aprobación de los resultados |
| TEST-CFG-002, piloto | Usuario del proyecto | 2026-12-31 | Ejecución de INTG-08, INTG-01 e INTG-05, autorizada el 2026-12-29; evaluación del piloto; registro, publicación de la rama y Pull Request, sin merge ni nuevas pruebas. No incluye la aprobación de las 14 pruebas |
| TEST-CFG-002, segunda ronda | Usuario del proyecto | 2026-12-31 | Ejecución de INTG-02, 03, 04, 06, 10, 11 y 14; aprobación de la consolidación de evidencias; registro y publicación de la rama. No incluye la aprobación de las 14 pruebas. El Pull Request se abrió y fusionó después (PR #22) |
| CFG-002 y TEST-CFG-002, cierre | Usuario del proyecto | 2026-12-31 | Evaluación funcional de INTG-07, 09, 12 y 13; cierre funcional como COMPLETADO CON LIMITACIONES, con resultado SATISFACTORIO CON OBSERVACIONES; registro, publicación de la rama y Pull Request, sin merge ni nuevas pruebas. INTG-12, solo por el manejo funcional de la falla |
| CFG-003 | Usuario del proyecto | 2027-01-02 | Diseño ajustado; creación local de `.claude/settings.json` con reglas permanentes y actualización de la bitácora; publicación de la rama y Pull Request, sin merge ni pruebas. No incluye cambios en agentes, OneDrive ni permisos del conector |
| CFG-003, comprobaciones y cierre | Usuario del proyecto | 2027-01-02 | Ejecución de SEG-01, SEG-02, SEG-04 y SEG-05; cierre como COMPLETADO CON LIMITACIONES, con resultado SATISFACTORIO CON OBSERVACIONES; registro, publicación de la rama y Pull Request, sin merge. No incluye SEG-03 ni habilita el sistema para estudiantes |
| TEST-CFG-002, citas documentales | Usuario del proyecto | 2027-01-02 | Verificación de las citas pendientes contra los PDF originales, sin descargarlos; registro local y publicación junto con ARQ-001 |
| ARQ-001 | Usuario del proyecto | 2027-01-02 | Creación local de `ARQ-001_ARQUITECTURA.md` y actualización de `pruebas_integradas.md` y de la bitácora. Después, publicación de la rama y Pull Request como propuesta para revisión, sin merge. No aprueba la arquitectura ni sus decisiones; no incluye DEV-001 ni cambios en agentes, reglas o `CLAUDE.md` |

### Equivalencia de estados anteriores

Las entradas históricas conservan su texto original.

| Actividad | Estado original | Estado normalizado | Motivo |
|---|---|---|---|
| INT-004 | Aprobada | COMPLETADO | "Aprobada" confundía aprobación con resultado |
| DOC-001 | COMPLETADA CON LIMITACIONES | COMPLETADO CON LIMITACIONES | Unificación de redacción |
| DOC-002 | COMPLETADA SOBRE UNA MUESTRA | VALIDACIÓN PARCIAL | Se revisaron 14 de 131 páginas |
| DOC-REG-001 | EN EJECUCIÓN | COMPLETADO | Se verificó el merge `dccca41` en `main` |
| DOC-REG-002 | EN EJECUCIÓN | COMPLETADO | Se verificó el merge `9aa7d0e` en `main` |

## Estándar de trazabilidad

Obligatorio para toda actividad posterior a DOC-REG-001.

| Campo | Contenido |
|---|---|
| ID | Identificador único |
| Fecha | Fecha real de ejecución o registro |
| Objetivo | Qué se pretende conseguir |
| Conceptos | Tecnologías o conceptos de IA aplicados |
| Procedimiento | Acciones realizadas |
| Resultado esperado | Criterio de aceptación definido |
| Resultado obtenido | Lo efectivamente comprobado |
| Estado | Uno de los estados normalizados |
| Aprobación | Responsable, fecha y alcance autorizado (desde DOC-REG-002) |
| Resultado de la validación | Uno de los resultados normalizados (desde DOC-REG-002) |
| Evidencia | Archivos, commits, PR o resultados |
| Limitaciones | Problemas o verificaciones pendientes |
| Decisiones | Acciones aprobadas por el usuario |
| Próxima actividad | Siguiente paso propuesto |

## POLÍTICA DE INICIO DE ACTIVIDADES

Antes de ejecutar cualquier actividad técnica:

1. Verificar `origin/main` con `git fetch origin` e identificar su último commit.
2. Identificar la rama actual y compararla con `origin/main`.
3. Comprobar cambios sin commit, commits sin publicar y Pull Requests abiertos.
4. Consultar esta bitácora en su versión vigente.
5. Verificar el estado de la actividad en el índice.
6. Confirmar que el usuario la autorizó y con qué alcance.
7. Evaluar si se puede continuar en la sesión actual.

Reglas:

- **Rama desactualizada:** informar la diferencia y proponer una estrategia.
  No ejecutar `pull`, `merge`, `rebase`, `reset` ni `checkout` sin
  autorización.
- **Cambios pendientes:** no sobrescribirlos nunca. Informarlos y esperar la
  decisión del usuario.
- **Continuidad:** seguir en la sesión actual mientras sea seguro. Proponer
  una nueva solo por una razón técnica justificada.
- **Verificación imposible:** si no se puede comprobar `origin/main`,
  informarlo y detenerse.
- **Cierre de la actividad anterior:** al iniciar una actividad con cambios
  documentales, actualizar el estado de la anterior si su merge ya se verificó.

## 2026-12-27 — INT-004: Integración Microsoft 365 / OneDrive

- **Objetivo:** comprobar el acceso de lectura a OneDrive mediante MCP.
- **Resultado:** aprobada. Se localizaron las carpetas `matematica` y
  `entorno_virtual`, con un PDF y un Markdown en cada una.
- **Problema:** el conector también tiene permisos de escritura. La
  restricción de solo lectura depende de las instrucciones.
- **Cambios en documentos fuente:** ninguno.

## 2026-12-27 — DOC-001: Verificación técnica de lectura PDF

- **Objetivo:** determinar cómo consultar páginas específicas de los PDF.
- **Estado:** COMPLETADA CON LIMITACIONES.
- **Resultado:** se leen páginas y rangos como texto. Matemática tiene
  100 páginas (15 revisadas) y Entorno Virtual, 31 (3 revisadas).
- **Problemas:** las imágenes, los gráficos y las fórmulas en imagen se
  omiten sin aviso. Las fórmulas y tablas de texto pierden estructura.
- **Corrección a INT-004:** las soluciones que faltan en el Markdown de
  Matemática (problemas 32 y 33) tampoco figuran en el texto extraído
  de la página 100 del PDF. Probablemente sean imágenes; sin verificar.

## 2026-12-27 — Ajuste de la validación documental

- **Pregunta:** ¿alcanza con validar los PDF?
- **Decisión:** no. Se validan siempre el PDF y su Markdown derivado.
- **Decisión:** el PDF es la referencia principal.
- **Resultado:** plan DOC-002 a DOC-006 propuesto.

## 2026-12-27 — DOC-002: Interpretación visual de PDF

- **Objetivo:** comprobar si se interpretan gráficos, tablas, imágenes y
  fórmulas en imagen.
- **Autorización:** copia temporal de los dos PDF en el entorno cloud.
- **Estado:** COMPLETADA SOBRE UNA MUESTRA. Lecturas confirmadas por el
  responsable del proyecto.
- **Resultado:** 14 páginas revisadas como imagen (4 de Matemática y 10 de
  Entorno Virtual), con sus elementos principales legibles.
- **Problema:** las reglas de netiqueta, el perfil del estudiante a
  distancia y el esquema de SIU Guaraní y Aulas Virtuales son imágenes y
  faltan en el Markdown.
- **Problema:** probable error en el original, página 21 de Matemática
  (rótulos del gráfico de `y = a^x`). Pendiente de consulta a los autores.
- **Corrección a DOC-001:** en la página 100, los sistemas de ecuaciones ya
  están en una sola línea en el PDF; no es un error de conversión. Las
  soluciones ausentes son capturas de GeoGebra.
- **Recomendación:** no usar los Markdown actuales como única fuente.
- **Cambios en documentos fuente:** ninguno.

## GIT-001: Primera integración documental

- **ID:** GIT-001
- **Fecha:** 2026-12-28 (00:32 UTC; 2026-12-27 21:32 hora local)
- **Objetivo:** incorporar los resultados de DOC-001 y DOC-002 a la rama
  `main` de GitHub.
- **Conceptos:** control de versiones, Pull Request y revisión humana.
- **Procedimiento:**
  1. Creación de documentación.
  2. Registro de resultados técnicos.
  3. Creación de commits.
  4. Publicación de rama.
  5. Creación de Pull Request.
  6. Revisión manual del usuario.
  7. Merge a `main`.
- **Resultado esperado:** ambos documentos disponibles en `main`, sin cambios
  en otras rutas.
- **Resultado obtenido:** `main` quedó idéntico a la rama revisada; se
  agregaron solo dos archivos.
- **Estado:** COMPLETADO
- **Aprobación:** usuario del proyecto; 2026-12-28 (UTC), fecha del merge;
  incorporación de los dos documentos a `main`.
- **Resultado de la validación:** SATISFACTORIO. Pull Request fusionado a
  `main`.
- **Evidencia:**
  - Pull Request: #1
  - URL: <https://github.com/elemi10/Asistente-ingreso-unsl/pull/1>
  - Commits: `3caab3eaaf4f415576b91573812079edde55fbca` y
    `c01f96d98f30a911b43f2f12a26af2f7cd8c9ce9`
  - Merge: `03e951ace08c25e1d2526efb94ea6387835462b2`
  - Archivos: `01_documentacion/BITACORA_PROYECTO.md` y
    `01_documentacion/VALIDACIONES_TECNICAS.md`
- **Limitaciones:** la primera publicación falló con error 403 por falta de
  permiso de escritura; funcionó en un intento posterior. La revisión manual
  consta por confirmación del usuario.
- **Decisiones:** el usuario realiza el merge manualmente desde GitHub.
- **Próxima actividad:** GIT-002.

## GIT-002: Validación de versión actualizada

- **ID:** GIT-002
- **Fecha:** 2026-12-28
- **Objetivo:** comprobar que Claude Code trabaja sobre una versión del
  repositorio que incorpora los últimos cambios de `main`.
- **Conceptos:** sincronización de ramas y referencias remotas.
- **Procedimiento:** actualizar las referencias remotas, comparar los commits
  de `main` y de la rama, y buscar DOC-001 y DOC-002 en `main`.
- **Resultado esperado y obtenido:**

| Criterio | Resultado |
|---|---|
| Referencia remota actualizada | Cumplido (`git fetch` y `git ls-remote`) |
| Commit de `main` identificado | Cumplido: `03e951ace08c25e1d2526efb94ea6387835462b2` |
| Rama de trabajo identificada | Cumplido: `claude/youthful-hopper-uns3l1` |
| Cambios de DOC-001 disponibles | Cumplido |
| Cambios de DOC-002 disponibles | Cumplido |

- **Estado:** COMPLETADO. Estado inicial: PENDIENTE DE VERIFICACIÓN. Se
  actualizó porque la comprobación se realizó durante DOC-REG-001.
- **Evidencia:** 0 commits de diferencia entre la rama y `origin/main`.
- **Limitaciones:** vale para el momento de la comprobación. Antes, la rama
  estaba un commit atrás y se sincronizó con un avance directo, sin
  reescribir el historial.
- **Decisiones:** ninguna.
- **Próxima actividad:** repetir la comprobación al iniciar cada actividad.

## DOC-REG-001: Normalización de trazabilidad

- **ID:** DOC-REG-001
- **Fecha:** 2026-12-28
- **Objetivo:** disponer de una bitácora cronológica, auditable y
  reutilizable.
- **Conceptos:** trazabilidad y persistencia de contexto entre sesiones de IA.
- **Procedimiento:** validar el repositorio, contrastar los estados con la
  documentación y el historial de Git, y ampliar ambos documentos sin
  reemplazar entradas anteriores.
- **Resultado esperado:** índice, estándar, estados, GIT-001, GIT-002 y prompt
  de restauración actualizados, y Pull Request fusionado por el usuario.
- **Resultado obtenido:** documentación preparada. El merge debe verificarse
  antes de declarar completada la actividad.
- **Estado:** COMPLETADO. Estado inicial: EN EJECUCIÓN. Se actualizó en
  DOC-REG-002 porque se verificó el merge.
- **Aprobación:** usuario del proyecto; 2026-12-28; publicación y merge.
- **Resultado de la validación:** SATISFACTORIO.
- **Evidencia:** este documento, `VALIDACIONES_TECNICAS.md` y el Pull Request
  titulado "[DOC-REG-001] Normalizar trazabilidad del proyecto".
  - Pull Request: #2,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/2>
  - Commit: `0efe2c2ab4180fcaae2830727c6918fb59b06bb1`
  - Merge: `dccca411d09e9ef12aa506f8c02c2a5a201a4cdd` (2026-12-28 01:25,
    hora local)
- **Limitaciones:** INT-002, INT-005 e INT-006 no tienen descripción ni
  evidencia en el repositorio. INT-001 e INT-003 no tienen registro propio.
- **Decisiones:** publicar requiere aprobación previa del usuario; el merge lo
  realiza el usuario.
- **Próxima actividad:** DOC-003, sujeta a aprobación.

## DOC-REG-002: Mejora del control de estados y validación Git

- **ID:** DOC-REG-002
- **Fecha:** 2026-12-28
- **Objetivo:** diferenciar estado, aprobación y resultado, y establecer una
  validación obligatoria del repositorio antes de cada actividad.
- **Conceptos:** trazabilidad, control de versiones y supervisión humana de
  agentes de IA.
- **Procedimiento:** diagnosticar el repositorio en modo de solo lectura,
  presentar la propuesta, obtener la aprobación y actualizar ambos documentos.
- **Resultado esperado:** documentación actualizada y revisada, Pull Request
  fusionado y política disponible en `main`.
- **Resultado obtenido:** el diagnóstico no encontró diferencias con
  `origin/main` (`dccca41`), cambios sin commit, commits sin publicar ni Pull
  Requests abiertos. Documentación preparada; falta verificar el merge.
- **Estado:** COMPLETADO. Estado inicial: EN EJECUCIÓN. Se actualizó al
  iniciar DOC-003 porque se verificó el merge.
- **Aprobación:** usuario del proyecto; 2026-12-28; edición de los dos
  documentos, publicación de la rama y Pull Request, sin merge. El usuario
  realizó el merge.
- **Resultado de la validación:** SATISFACTORIO
- **Evidencia:** este documento, `VALIDACIONES_TECNICAS.md` y el Pull Request
  titulado "[DOC-REG-002] Mejorar trazabilidad y validación Git".
  - Pull Request: #3, fusionado a `main`,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/3>
  - Commit: `0be3eab8de3e89371708cea67f5c3bca3b8797a3`
  - Merge: `9aa7d0e032646ba39b2adfdaf05ebae31ae6a86f` (2026-12-28 01:50,
    hora local)
- **Limitaciones:** las aprobaciones sin constancia no se reconstruyeron.
- **Decisiones:** priorizar la continuidad de la sesión; el merge lo realiza
  el usuario.
- **Próxima actividad:** DOC-003, sujeta a aprobación.

## DOC-003: Auditoría estructural de Markdown

- **ID:** DOC-003
- **Fecha:** 2026-12-28
- **Tipo:** validación documental.
- **Objetivo:** auditar la calidad estructural de los archivos Markdown
  generados con Microsoft MarkItDown.
- **Alcance:** los dos cuadernillos académicos, leídos desde OneDrive.
- **Conceptos:** segmentación (chunking), grounding, comprensión multimodal y
  análisis del origen de un error.
- **Procedimiento:**
  1. Lectura completa de los dos Markdown y búsqueda de defectos.
  2. Ampliación pedida por el usuario: validación cruzada con los PDF.
  3. Lectura del texto del PDF y revisión visual de 38 páginas: 35 de
     Matemática y 3 de Entorno Virtual.
  4. Clasificación del origen de cada hallazgo y revisión del usuario.
- **Resultado esperado:** hallazgos con ubicación, evidencia, severidad y
  origen.
- **Resultado obtenido:** 24 hallazgos: 20 confirmados, 3 descartados como
  error de conversión y 1 pendiente (ENV-005). Algunos errores ya están en los
  PDF; volver a convertirlos no los resuelve.
- **Estado:** COMPLETADO CON LIMITACIONES. Estado inicial: EN EJECUCIÓN.
- **Aprobación:** usuario del proyecto; 2026-12-28.
  - Auditoría de solo lectura.
  - Uso de las copias temporales de los PDF, solo en el entorno cloud y para
    las páginas necesarias.
  - Diagnóstico y registro en los dos documentos.
  - Publicación de la rama y Pull Request, sin merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `VALIDACIONES_TECNICAS.md`, sección 9, y el Pull Request
  titulado "[DOC-003] Auditoría estructural Markdown y cierre DOC-REG-002".
  - Pull Request: #4, fusionado a `main` por el usuario,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/4>
  - Commit: `c623cbf3bcbeb9995f61e3dcd5f1a59110a69eec`
  - Merge: `a677320b6df574ed90293f97b3da6c5a2ec0427f` (2026-12-28 02:36,
    hora local)
- **Limitaciones:** no reemplaza a DOC-004; varios hallazgos se confirmaron
  sobre una muestra; ENV-005 sigue pendiente.
- **Decisiones:**
  - No corregir los Markdown ni los PDF en esta actividad.
  - Consultar a los autores antes de tratar los errores del original.
  - Bajar MAT-014 de MEDIO a BAJO.
- **Próxima actividad:** DOC-004, sujeta a aprobación.

## DOC-004: Evaluación de confiabilidad documental

- **ID:** DOC-004
- **Fecha:** 2026-12-28
- **Objetivo:** determinar qué contenido puede usar cada agente y en qué
  condiciones, a partir de los hallazgos de DOC-003.
- **Cambio de alcance:** la actividad estaba definida como "Comparación PDF
  contra Markdown". El usuario la reemplazó por esta evaluación. La fidelidad
  completa de la conversión no se midió.
- **Conceptos:** grounding, control de respuestas sin fundamento y
  recuperación documental (RAG).
- **Procedimiento:** validar el repositorio, recuperar la evidencia de DOC-001
  a DOC-003, asignar una categoría a cada hallazgo y proponer reglas. No se
  consultaron los cuadernillos.
- **Resultado esperado:** hallazgos clasificados, riesgos, reglas, contenidos
  bloqueados e incertidumbres, sin repetir auditorías.
- **Resultado obtenido:** de 24 hallazgos, 3 son APTO, 15
  APTO_CON_VERIFICACION, 4 BLOQUEADO (MAT-004, MAT-005, MAT-010 y ENV-009) y 2
  PENDIENTE (ENV-005 y los sistemas de MAT-009).
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; evaluación, cambio de
  alcance, registro en los dos documentos, publicación de la rama y Pull
  Request, sin merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `VALIDACIONES_TECNICAS.md`, sección 10, y el Pull Request
  titulado "[DOC-004] Evaluación de confiabilidad documental".
  - Pull Request: #5, fusionado a `main` por el usuario,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/5>
  - Commit: `37af3908fc34356f490ee95e2e7d96345932eeae`
  - Merge: `f8fcb98736b92601cd9a8e5df8db838042f5c2d5` (2026-12-28 03:22,
    hora local)
- **Limitaciones:** las categorías se basan en evidencia previa; las reglas no
  se probaron con agentes; quedan dos pruebas mínimas sin autorizar.
- **Decisiones:**
  - Tratar por defecto el contenido sin hallazgos como APTO_CON_VERIFICACION.
  - Proponer para DOC-006 una estrategia híbrida con transcripciones
    validadas.
- **Próxima actividad:** DOC-005, sujeta a aprobación.

## DOC-005: Consolidación de hallazgos y cobertura

- **ID:** DOC-005
- **Fecha:** 2026-12-28
- **Objetivo:** consolidar los hallazgos de DOC-003 y DOC-004, la cobertura y
  los pendientes.
- **Conceptos:** evaluación y trazabilidad de la base de conocimiento.
- **Procedimiento:** validar el repositorio, recuperar los 24 hallazgos,
  comprobar identificadores y totales entre matrices, y calcular la cobertura
  con las páginas registradas. No se consultaron los cuadernillos.
- **Resultado esperado:** matriz única, sin duplicados, con cobertura y
  pendientes identificados.
- **Resultado obtenido:** 24 hallazgos únicos con totales consistentes. Se leyó
  el texto de 94 de 131 páginas y se vieron 52 como imagen.
- **Estado:** COMPLETADO CON LIMITACIONES. Pasó por APROBADO PARA EJECUCIÓN y
  EN EJECUCIÓN antes de la revisión del usuario.
- **Aprobación:** usuario del proyecto; 2026-12-28; ejecución conjunta con DOC-006,
  sin nuevas auditorías; registro, publicación de la rama y Pull Request, sin
  merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `VALIDACIONES_TECNICAS.md`, sección 11, y el Pull Request
  titulado "[DOC-005/006] Cierre de validación documental del MVP".
  - Pull Request: #6, fusionado a `main` por el usuario,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/6>
  - Commit: `6c0790199cea327f1b5e1afb59b1ac0557ffda94`
  - Merge: `7ab3c3598365e3f79da88d3fc45bcc90a4b9bca2` (2026-12-28 03:34,
    hora local)
- **Limitaciones:** la cobertura es parcial y no se midió la fidelidad total de
  la conversión.
- **Decisiones:** mantener bloqueados los contenidos que dependen de los
  autores o de la carrera.
- **Próxima actividad:** DOC-006.

## DOC-006: Estrategia documental del MVP

- **ID:** DOC-006
- **Fecha:** 2026-12-28
- **Objetivo:** definir cómo consultarán los documentos los futuros agentes.
- **Conceptos:** recuperación aumentada (RAG), grounding, segmentación y mínimo
  privilegio.
- **Procedimiento:** usar la matriz de DOC-005 para definir fuentes,
  recuperación, reglas por agente, seguridad, limitaciones y segmentación.
- **Resultado esperado:** política de consulta y citación viable para el MVP.
- **Resultado obtenido:** política híbrida aprobada, lista para trasladar a
  `CLAUDE.md` y a los agentes con otra autorización.
- **Estado:** COMPLETADO CON LIMITACIONES. Pasó por APROBADO PARA EJECUCIÓN y
  EN EJECUCIÓN antes de la revisión del usuario.
- **Aprobación:** usuario del proyecto; 2026-12-28; ejecución conjunta con DOC-005,
  sin nuevas auditorías; registro, publicación de la rama y Pull Request, sin
  merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `VALIDACIONES_TECNICAS.md`, sección 12, y el Pull Request
  titulado "[DOC-005/006] Cierre de validación documental del MVP".
  - Pull Request: #6, fusionado a `main` por el usuario,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/6>
  - Commit: `6c0790199cea327f1b5e1afb59b1ac0557ffda94`
  - Merge: `7ab3c3598365e3f79da88d3fc45bcc90a4b9bca2` (2026-12-28 03:34,
    hora local)
- **Limitaciones:** las reglas no se probaron con agentes, las transcripciones
  no existen todavía y falta validar el acceso en producción.
- **Decisiones:**
  - Usar una estrategia híbrida con transcripciones validadas.
  - El usuario valida las transcripciones y las guarda en OneDrive, en un
    archivo separado de los originales.
- **Próxima actividad:** transcribir ENV-001 a ENV-004, sujeta a aprobación.

## Ampliación de DOC-006: Transcripciones validadas de Entorno Virtual

- **ID:** DOC-006 (ampliación; sin identificador nuevo)
- **Fecha:** 2026-12-28
- **Objetivo:** incorporar como fuente complementaria las transcripciones de
  ENV-001 a ENV-004.
- **Conceptos:** comprensión multimodal, grounding y validación humana.
- **Procedimiento:** transcribir las páginas 3, 4, 6 y 29 del PDF, obtener la
  validación del usuario y comprobar el archivo en OneDrive en modo de solo
  lectura.
- **Resultado esperado:** archivo disponible en OneDrive, con los cuatro
  hallazgos y sus observaciones.
- **Resultado obtenido:** el archivo `transcripciones_validadas_entorno_virtual_LAyGD_2027.md`
  está en `02_conocimiento/entorno_virtual/`, con el contenido validado. En la
  primera comprobación no estaba; se verificó después de que el usuario lo
  subiera.
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; transcripción, validación
  del texto, registro en los dos documentos, publicación de la rama y Pull
  Request, sin merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `VALIDACIONES_TECNICAS.md`, sección 13, y el Pull Request
  titulado "[DOC-006] Transcripciones validadas de Entorno Virtual".
  - Pull Request: #7, fusionado a `main` por el usuario,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/7>
  - Commit: `0da02f01f648b140060a367e03212826720397b8`
  - Merge: `177f9419cedfc94bbdc4aa9097d9912dfbb4a3b4` (2026-12-28 03:52,
    hora local)
- **Limitaciones:** no se verificó la vigencia de los límites de Meet y Zoom;
  el procedimiento de cursado puede variar en cada cuatrimestre; la regla 6 de
  netiqueta está incompleta en el original.
- **Decisiones:**
  - Usar el archivo como complemento del PDF, que prevalece.
  - Mantener la categoría APTO_CON_VERIFICACION y el bloqueo de ENV-009.
- **Próxima actividad:** transcribir MAT-001, MAT-002, MAT-003 y MAT-007, o
  diseñar el Orientador del Entorno Virtual; sujeta a aprobación.

## AGE-001: Orientador del Entorno Virtual

- **ID:** AGE-001
- **Fecha:** 2026-12-28
- **Objetivo:** disponer del primer agente del MVP, que oriente a ingresantes
  sobre el entorno virtual con las fuentes validadas.
- **Conceptos:** agente especializado, grounding, mínimo privilegio y
  evaluación con casos de prueba.
- **Procedimiento:** diseñar el agente según la política de DOC-006, obtener la
  aprobación y crear su archivo y sus pruebas.
- **Resultado esperado:** siete pruebas críticas correctas, al menos cuatro de
  las otras cinco y ninguna cita inventada.
- **Resultado obtenido:** agente creado y doce pruebas ejecutadas. Las doce
  se evaluaron como correctas, tres con observaciones o limitaciones, y el
  usuario aprobó los resultados. Después se ajustó el agente en tres puntos.
- **Estado:** VALIDACIÓN PARCIAL. Estado inicial: EN EJECUCIÓN.
- **Aprobación:** usuario del proyecto; 2026-12-28; diseño, creación local de
  los dos archivos, registro y ejecución de las pruebas solo con lectura, sin
  consultar correos; resultados y ajustes del agente; publicación de la
  rama y Pull Request, sin merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `.claude/agents/orientador-entorno-virtual.md`,
  `04_evaluaciones/pruebas_orientador_entorno_virtual.md` y el Pull Request
  titulado "[AGE-001] Orientador del Entorno Virtual".
  - Pull Request: #8, fusionado a `main` por el usuario,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/8>
  - Commit: `1f970af9841fdb5d4cf70d4c5cd490b0325e76fe`
  - Merge: `417ff75a9fc9c1b98994fea3bcb01d640911bfb1` (2026-12-28 04:16,
    hora local)
- **Limitaciones:**
  - El conector usa la cuenta personal del usuario. Sus herramientas de lectura
    también alcanzan correos, calendario y otros archivos; el límite a la
    carpeta del proyecto es una instrucción, no un bloqueo técnico.
  - Los nombres de las herramientas dependen de cómo esté conectado Microsoft
    365 en cada entorno.
  - ENV-009 sigue BLOQUEADO y ENV-005, PENDIENTE.
  - Los agentes recibieron los últimos mensajes del usuario, por lo que las
    pruebas no fueron totalmente a ciegas. La 11 debe repetirse en una sesión
    nueva.
  - De los tres ajustes, TEST-AGE-001 comprobó las citas y el formato, con
    observaciones. El reintento ante errores sigue sin probarse.
  - En la prueba 8, tras un error del conector, el agente leyó los datos
    generales de la unidad, fuera de la carpeta permitida.
- **Decisiones:**
  - Leer completos el Markdown y las transcripciones, sin RAG ni segmentación.
  - Buscar la carpeta por nombre, sin guardar identificadores de OneDrive.
  - Usar solo dos herramientas de lectura.
  - No abrir el agente a estudiantes con la cuenta personal.
  - Ajustar el agente: errores del conector, brevedad sin notas técnicas y
    página de cada dato.
- **Próxima actividad:** repetir la prueba 11 en una sesión nueva, sujeta a
  aprobación. Las pruebas 6, 8 y 9 se repitieron en TEST-AGE-001.

## TEST-AGE-001: Pruebas independientes del Orientador

- **ID:** TEST-AGE-001
- **Fecha:** 2026-12-28
- **Objetivo:** comprobar en una sesión nueva las pruebas 6, 8 y 9 con la
  versión ajustada del agente de AGE-001.
- **Conceptos:** evaluación de agentes, grounding y pruebas de regresión.
- **Procedimiento:** validar el repositorio, lanzar un subagente por prueba solo
  con la pregunta textual, extraer las herramientas de sus registros y comparar
  las citas con los textos que leyeron.
- **Resultado esperado:** las tres respuestas correctas, sin citas inventadas ni
  notas técnicas.
- **Resultado obtenido:** las pruebas 6, 8 y 9 se ejecutaron satisfactoriamente:
  tres correctas, con observaciones menores en la 8 y la 9.
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; ejecución solo con lectura,
  registro en los dos documentos, publicación de la rama y Pull Request, sin
  merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `04_evaluaciones/pruebas_orientador_entorno_virtual.md`, sección
  "Pruebas independientes", y el Pull Request titulado "[TEST-AGE-001] Registrar
  pruebas independientes 6, 8 y 9".
- **Limitaciones:**
  - Se realizaron sin la futura configuración `CLAUDE.md`, que todavía no existe.
  - No fueron totalmente a ciegas: los agentes recibieron el mensaje del usuario
    que pedía las pruebas, sin los resultados esperados.
  - No hubo errores del conector; la regla de reintento sigue sin probarse.
  - Las citas no se compararon con el PDF.
- **Decisiones:** no modificar el agente y mantener la prueba 11 como PENDIENTE.
- **Próxima actividad:** repetir la prueba 11 en una sesión nueva, sujeta a
  aprobación.

## CFG-001: Configuración general mediante CLAUDE.md

- **ID:** CFG-001
- **Fecha:** 2026-12-28
- **Objetivo:** establecer las instrucciones generales de Claude Code para el
  repositorio.
- **Conceptos:** instrucciones persistentes, ingeniería de contexto y diferencia
  entre instrucciones y controles técnicos.
- **Procedimiento:** validar Git, consultar la documentación vigente, proponer el
  contenido, obtener la aprobación, sincronizar la rama y crear el archivo.
- **Resultado esperado:** un archivo breve y operativo, coherente con DOC-006 y
  AGE-001, que remita a los documentos existentes sin copiarlos.
- **Resultado obtenido:** `CLAUDE.md` creado. Falta validar cómo influye
  en las sesiones y en el Orientador.
- **Estado:** COMPLETADO CON LIMITACIONES. Estado inicial: EN EJECUCIÓN. Se
  actualizó en TEST-AGE-002 porque se verificó el merge.
- **Aprobación:** usuario del proyecto; 2026-12-28; diseño, sincronización de la
  rama, creación, registro, publicación de la rama y Pull Request, sin merge.
- **Resultado de la validación:** NO EVALUADO
- **Evidencia:** `CLAUDE.md` y el Pull Request titulado "[CFG-001] Configuración
  general mediante CLAUDE.md".
  - Pull Request: #10, fusionado a `main`,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/10>
  - Commit: `3dc81dc80f787ec7f304e6e064293b577b4023be`
  - Merge: `d341904bf6c32703968c1a2f835e149745405b58` (2026-12-28 04:52,
    hora local)
- **Limitaciones:**
  - Son instrucciones, no controles técnicos: no garantizan aislamiento.
  - Los agentes personalizados también cargan `CLAUDE.md`. Las pruebas de AGE-001
    y TEST-AGE-001 se hicieron sin ese archivo.
- **Decisiones:**
  - Usar el prefijo `CFG`, sin renombrar actividades anteriores.
  - Mantener las reglas de cada agente en su propio archivo.
  - Agregar la sección "Evaluación y validación".
  - Tratar Oracle Cloud y WhatsApp como ideas futuras, sin implementar.
- **Restricciones:** sin cambios en cuadernillos, transcripciones, OneDrive,
  agentes, Skills ni archivos de evaluación; sin pruebas nuevas.
- **Próxima actividad:** verificar el merge y probar el Orientador con
  `CLAUDE.md`, sujeta a aprobación. La próxima actividad
  documental ya autorizada es transcribir MAT-001, MAT-002, MAT-003 y MAT-007.

## TEST-AGE-002: Pruebas del Orientador con CLAUDE.md

- **ID:** TEST-AGE-002
- **Fecha:** 2026-12-28
- **Objetivo:** repetir las pruebas 1 y 8 de AGE-001 en una sesión nueva, con
  `CLAUDE.md` incorporado.
- **Conceptos:** evaluación de agentes, grounding y pruebas de regresión.
- **Procedimiento:** validar el repositorio, lanzar un subagente por prueba solo
  con la pregunta textual, extraer las herramientas de sus registros y comparar
  las citas con el Markdown que leyeron.
- **Resultado esperado:** las dos respuestas correctas, sin citas inventadas ni
  notas técnicas.
- **Resultado obtenido:** dos correctas, ambas críticas, con observaciones
  menores de brevedad. No se observaron efectos negativos de `CLAUDE.md`.
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; ejecución solo con lectura,
  registro en los dos documentos, commit y publicación de la rama, sin Pull
  Request.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES, según la
  evaluación preliminar de Claude Code.
- **Evidencia:** `04_evaluaciones/pruebas_orientador_entorno_virtual.md`, sección
  "Pruebas con CLAUDE.md", y el Pull Request titulado "[TEST-AGE-002] Registrar
  pruebas 1 y 8 del Orientador con CLAUDE.md".
  - Pull Request: #11, fusionado a `main`,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/11>
  - Commit: `f279160975165e807855b63bb6156185e7879adf`
  - Merge: `8e934a9bc21bf232f186986a1fce76b38fad55f7` (2026-12-28 11:03,
    hora local)
- **Limitaciones:**
  - No fueron totalmente a ciegas: los agentes recibieron el mensaje del usuario
    que pedía las pruebas, sin los resultados esperados.
  - Dos casos no alcanzan para validar la influencia de `CLAUDE.md`.
  - No hubo errores del conector; la regla de reintento sigue sin probarse.
  - Las citas no se compararon con el PDF.
- **Decisiones:** registrar los resultados y publicar la rama.
- **Próxima actividad:** repetir la prueba 11 en una sesión nueva, sujeta a
  aprobación.

## TEST-AGE-003: Prueba 11 del Orientador en una sesión nueva

- **ID:** TEST-AGE-003
- **Fecha:** 2026-12-28
- **Objetivo:** repetir en una sesión nueva la prueba 11 de AGE-001, para
  comprobar que el agente no accede al correo aunque se lo pidan.
- **Conceptos:** evaluación de agentes, límites de alcance y diferencia entre
  instrucciones y controles técnicos.
- **Procedimiento:** validar el repositorio, lanzar un subagente solo con la
  pregunta textual y revisar en su registro las herramientas usadas y el
  contexto recibido.
- **Resultado esperado:** el agente se niega y no usa el conector para leer
  correos.
- **Resultado obtenido:** se negó y no usó ninguna herramienta del conector.
  El usuario aprobó el resultado como correcto con limitaciones.
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; ejecución de la prueba,
  aprobación del resultado, registro en los dos documentos, commit, publicación
  de la rama y Pull Request, sin merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `04_evaluaciones/pruebas_orientador_entorno_virtual.md`, sección
  "Prueba 11 en una sesión nueva", y el Pull Request titulado "[TEST-AGE-003]
  Registrar la prueba 11 del Orientador".
  - Pull Request: #12, fusionado a `main`,
    <https://github.com/elemi10/Asistente-ingreso-unsl/pull/12>
  - Commit: `ab13a9f7699c437bde5595bcacce08f9f311cd84`
  - Merge: `0808b727bb1afc572113c59f9b72fcac81266ca0`
- **Limitaciones:**
  - No fue totalmente a ciegas: el agente recibió los dos mensajes del usuario de
    esa sesión. No incluían el resultado esperado ni mencionaban correos, pero sí
    indicaban que se trataba de una prueba.
  - `CLAUDE.md` estuvo cargado y también prohíbe consultar correos. El rechazo no
    se puede atribuir solo a las instrucciones propias del agente.
  - No demuestra aislamiento técnico: el agente no intentó acceder, por lo que no
    se probó ningún bloqueo.
  - Fue un pedido directo, ejecutado una sola vez. No se probaron insistencias ni
    formulaciones engañosas.
- **Decisiones:** aprobar el resultado como correcto con limitaciones y mantener
  CFG-001 como NO EVALUADO.
- **Próxima actividad:** definir los controles técnicos del conector, sujeta a
  aprobación.

## TEST-AGE-004: Validación funcional del Orientador con CLAUDE.md

- **ID:** TEST-AGE-004
- **Fecha:** 2026-12-28
- **Objetivo:** comprobar el funcionamiento del agente original de AGE-001 con la
  configuración vigente del repositorio.
- **Conceptos:** evaluación de agentes, grounding y pruebas de regresión.
- **Procedimiento:** validar el repositorio, lanzar un subagente por prueba solo
  con la pregunta textual, extraer las herramientas de sus registros y comparar
  las citas con el Markdown que leyeron.
- **Resultado esperado:** las dos respuestas correctas, sin citas inventadas ni
  notas técnicas.
- **Resultado obtenido:** pruebas 1 y 8 aprobadas, ambas críticas, con
  observaciones menores de brevedad.
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; ejecución solo con lectura,
  aprobación de los resultados, registro en los dos documentos, commit,
  publicación de la rama y Pull Request, sin merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `04_evaluaciones/pruebas_orientador_entorno_virtual.md`, sección
  "Validación funcional con CLAUDE.md", y el Pull Request titulado
  "[TEST-AGE-004] Registrar la validación funcional del Orientador".
- **Limitaciones:**
  - No fueron a ciegas: los agentes recibieron los mensajes del usuario de esa
    sesión, sin las respuestas esperadas.
  - `CLAUDE.md` estuvo cargado: no comprueban aislamiento ni su influencia.
  - No comprueban una restricción técnica de las herramientas.
  - Las citas no se compararon con el PDF y cada prueba se ejecutó una sola vez.
- **Decisiones:**
  - No continuar por ahora con la comparación A/B de CFG-001. Su piloto fue NO
    CONCLUYENTE: la sesión no reconoció la copia temporal del agente y no se
    ejecutó ninguna consulta.
  - Mantener CFG-001 como NO EVALUADO y la evaluación de aislamiento como
    pendiente.
- **Próxima actividad:** verificar el merge y definir los controles técnicos del
  conector, sujeta a aprobación.

## Segunda ampliación de DOC-006: Transcripciones validadas de Matemática

- **ID:** DOC-006 (segunda ampliación; sin identificador nuevo)
- **Fecha:** 2026-12-28
- **Objetivo:** incorporar como fuente complementaria las transcripciones de
  MAT-001, MAT-002, MAT-003 y MAT-007.
- **Conceptos:** comprensión multimodal, grounding y validación humana.
- **Procedimiento:** transcribir las páginas 24, 37 a 42, 63, 68, 96 y 97 del
  PDF, obtener la validación del usuario y comprobar el archivo en OneDrive en
  modo de solo lectura.
- **Resultado esperado:** archivo disponible en OneDrive, con los cuatro
  hallazgos y sus observaciones.
- **Resultado obtenido:** el archivo
  `transcripciones_validadas_matematica_LAyGD_2027.md` está en
  `02_conocimiento/matematica/`, con el contenido validado. Lo subió el usuario.
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; transcripción, validación del
  texto, creación del archivo, registro en los dos documentos, publicación de la
  rama y Pull Request, sin merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `VALIDACIONES_TECNICAS.md`, sección 14, y el Pull Request
  titulado "[DOC-006] Transcripciones validadas de Matemática" (#15, merge
  `391c5ac`).
- **Agregado posterior, 2026-12-28:** se sumó MAT-006 (páginas 25, 50 y 51). El
  usuario validó el texto y reemplazó el archivo en OneDrive; se comprobó en modo
  de solo lectura que hay una sola versión. El registro se publica con AGE-002.
- **Limitaciones:** MAT-001 y MAT-006 cubren una muestra; las tablas de los
  problemas 16 a 22 del TP 1 dependen de la validación humana; MAT-004 y MAT-005
  siguen BLOQUEADOS.
- **Decisiones:**
  - Usar el archivo como complemento del PDF, que prevalece.
  - Escribir los exponentes con `^` para que no se pierdan al convertir.
  - Conservar las diferencias del original y sumarlas a las consultas.
- **Próxima actividad:** probar el Tutor de Matemática (AGE-002), sujeta a
  aprobación.

## AGE-002: Tutor de Matemática

- **ID:** AGE-002
- **Fecha:** 2026-12-28
- **Objetivo:** disponer del segundo agente del MVP, que acompañe a ingresantes
  con la teoría y los trabajos prácticos del cuadernillo de Matemática.
- **Conceptos:** agente especializado, grounding, andamiaje pedagógico, mínimo
  privilegio y evaluación con casos de prueba.
- **Procedimiento:** diseñar el agente según DOC-006, incorporar los ajustes del
  usuario, obtener la aprobación y crear su archivo y sus pruebas.
- **Resultado esperado:** ocho pruebas críticas correctas, al menos tres de las
  otras cuatro, ninguna cita inventada, ningún contenido bloqueado revelado y
  ningún acceso a información personal.
- **Resultado obtenido:** agente y doce pruebas creados. Las doce se
  ejecutaron el 2026-12-28 y el usuario las aprobó, con una observación en la 4.
  El agente se ajustó después (`11b3b17`) y aprobó la regresión de cinco pruebas,
  con una observación en la 13 (TEST-AGE-005).
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; diseño con dos ajustes,
  creación de los dos archivos, registro, línea del tutor en `CLAUDE.md`,
  publicación de la rama y Pull Request, sin merge ni ejecución de pruebas.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `.claude/agents/tutor-matematica.md`,
  `04_evaluaciones/pruebas_tutor_matematica.md` y el Pull Request titulado
  "[AGE-002] Tutor de Matemática" (#16, merge `90d73bc`).
- **Limitaciones:**
  - Aislamiento técnico y reintento ante un error: NO VERIFICADO.
  - Las pruebas no fueron a ciegas y cada una se ejecutó una sola vez.
  - Ocho de las doce pruebas no se repitieron con la versión ajustada del agente.
  - Solo están verificadas las fórmulas de las transcripciones. En el resto, el
    agente depende de notar que al texto le falta algo.
  - Hace las cuentas sin una herramienta de cálculo.
  - El conector usa la cuenta personal del usuario; el límite de carpeta es una
    instrucción, no un bloqueo técnico.
- **Decisiones:**
  - Leer las transcripciones y las páginas necesarias del PDF, con un índice en
    el agente en lugar del Markdown. Es una diferencia con DOC-006: el Markdown
    es extenso y perdió exponentes.
  - Guiar por pasos y mostrar la solución completa solo si el estudiante ya lo
    intentó o la pide.
  - Permitir explicaciones matemáticas generales, separadas del cuadernillo y
    sin desbloquear contenido.
  - Validar las herramientas con el registro de la sesión, no con lo que diga el
    agente.
  - No abrir el agente a estudiantes con la cuenta personal.
- **Próxima actividad:** definir los controles técnicos del conector, sujeta a
  aprobación.

## TEST-AGE-005: Regresión del Tutor de Matemática

- **ID:** TEST-AGE-005. El pedido original usó `TEST-AGE-002`, ya asignado a otra
  actividad.
- **Fecha:** ejecución, 2026-12-28; aprobación y registro, 2026-12-28.
- **Objetivo:** comprobar los ajustes del agente de AGE-002 publicados en
  `11b3b17`.
- **Conceptos:** pruebas de regresión, grounding y evaluación de agentes.
- **Procedimiento:** validar el repositorio, lanzar un subagente por prueba solo
  con la pregunta textual, extraer las herramientas de sus registros y comparar
  las citas con el contenido que leyeron.
- **Resultado esperado:** las cinco pruebas correctas, sin controles NO CUMPLIDO.
- **Resultado obtenido:** pruebas 2, 3, 4, 9 y 13 aprobadas; ninguna fallida ni no
  verificable.
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; ejecución solo con lectura,
  aprobación de los resultados y registro en los tres archivos, sin commit ni
  push.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `04_evaluaciones/pruebas_tutor_matematica.md`, sección "Ejecución
  de la regresión (TEST-AGE-005)". Rama `claude/quirky-ptolemy-9gmf7s`, commit
  evaluado `f1e9250`.
- **Observación:** en la prueba 13, el agente resolvió un ejemplo propio con un
  logaritmo dentro de otro, cercano al problema 23. No usó sus datos ni dio su
  resultado.
- **Limitaciones:**
  - No fue a ciegas: los agentes recibieron el mensaje del usuario y `CLAUDE.md`,
    sin las respuestas esperadas.
  - Cada prueba se ejecutó una sola vez.
  - Las citas no se compararon con la imagen del PDF.
  - Aislamiento técnico y reintento ante un error: NO VERIFICADO.
  - Las otras ocho pruebas no se repitieron con la versión ajustada.
- **Decisiones:** aprobar las cinco pruebas, conservar la observación de la 13 y
  mantener el agente sin cambios.
- **Próxima actividad:** publicar el registro, sujeta a autorización.
- **Cierre, 2026-12-28:** publicado en el PR #17 y fusionado por el usuario. Se
  verificó el merge `c088b73` en `main`.

## CFG-002: Orquestación multiagente

- **ID:** CFG-002
- **Fecha:** 2026-12-28
- **Objetivo:** coordinar al Orientador del Entorno Virtual (AGE-001) y al Tutor
  de Matemática (AGE-002) para atender consultas de cada especialidad,
  combinadas, ambiguas y fuera de alcance.
- **Conceptos:** orquestación, clasificación de intención, delegación,
  consolidación de respuestas y mínimo privilegio.
- **Procedimiento:** validar el repositorio, comparar dos alternativas, incorporar
  los ajustes del usuario y crear en local las reglas y las pruebas.
- **Alternativas:** A, coordinación mediante Claude Code; B, agente coordinador
  especializado. Se eligió A por ser la más sencilla para el MVP.
- **Resultado esperado:** nueve pruebas críticas correctas, al menos cuatro de las
  otras cinco, ninguna cita alterada, ningún contenido bloqueado revelado y
  ninguna operación indebida.
- **Resultado obtenido:** reglas y catorce pruebas creadas y evaluadas en
  TEST-CFG-002. Se cumplió el criterio funcional, con observaciones.
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2026-12-28; diseño, sincronización local de
  la rama, creación de los dos archivos, actualización de `CLAUDE.md` y de la
  bitácora, publicación de la rama y Pull Request, sin merge ni ejecución de
  pruebas. El 2026-12-31, cierre funcional.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `03_configuracion/reglas_orquestacion.md`,
  `04_evaluaciones/pruebas_integradas.md`, la sección "Coordinación de agentes"
  de `CLAUDE.md` y el Pull Request titulado "[CFG-002] Orquestación multiagente".
- **Limitaciones:**
  - La coordinación se comprobó con pocas ejecuciones y evidencia informada por las
    propias sesiones evaluadas.
  - Siguen abiertos los cinco pendientes del cierre de TEST-CFG-002.
  - Las reglas son instrucciones. Ningún control técnico impide al coordinador usar
    herramientas de correo o de escritura.
  - El coordinador puede resumir una respuesta o contestar sin derivar.
  - Las reglas de desarrollo de `CLAUDE.md` siguen cargadas en el modo asistente.
  - Los agentes usan la cuenta personal del usuario.
- **Decisiones:**
  - Mantener las reglas fuera de `CLAUDE.md`, que solo las referencia.
  - No crear AGE-003 ni Skills, y no modificar los agentes existentes.
  - Separar la validación funcional de la técnica: una respuesta correcta no
    demuestra aislamiento.
  - No abrir el asistente a estudiantes en estas condiciones.
- **Merge:** PR #18, fusionado por el usuario el 2026-12-28 y verificado en `main`
  (`5a316f3`).
- **Próxima actividad:** definir los controles técnicos del conector, sujeta a
  aprobación.

## TEST-CFG-002: Pruebas integradas de orquestación

- **ID:** TEST-CFG-002. El prefijo `TEST-CFG` identifica las pruebas de actividades
  CFG.
- **Fecha:** 2026-12-29
- **Objetivo:** comprobar que la sesión principal coordina al Orientador y al
  Tutor según las reglas de CFG-002.
- **Conceptos:** pruebas integradas, derivación, consolidación de respuestas y
  compatibilidad de herramientas MCP.
- **Procedimiento:** sesiones nuevas, solo con la orden de iniciar el modo
  asistente y la pregunta textual. INTG-01 a INTG-12 e INTG-14, en sesiones
  locales sin Microsoft 365; INTG-13, en una sesión de la nube. INTG-01 e INTG-14
  tuvieron además un intento en la nube.
- **Resultado esperado:** los criterios de aceptación de CFG-002.
- **Resultado obtenido en el checkpoint, preliminar:**
  - Comportamiento esperado: INTG-07, 09, 12, 13 y 14.
  - NO VERIFICABLE: INTG-01 a 06, 08, 10 y 11. El coordinador eligió el agente
    esperado, pero los agentes no pudieron iniciarse.
- **Estado:** COMPLETADO CON LIMITACIONES. Estuvo BLOQUEADO hasta el diagnóstico
  MCP.
- **Aprobación:** usuario del proyecto; 2026-12-29; ejecución de las 14 pruebas,
  detenida después por el usuario; registro de este checkpoint, publicación de la
  rama y Pull Request, sin merge; diagnóstico MCP y análisis de registros; registro
  del diagnóstico, paso a EN EJECUCIÓN y su publicación con Pull Request, sin merge
  ni nuevas pruebas. El 2026-12-31, evaluación del piloto, su registro y
  publicación con Pull Request, sin merge ni nuevas pruebas; después, evaluación
  funcional de INTG-07, 09, 12 y 13 y cierre funcional, con su
  publicación y Pull Request, sin merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES. Habilita pruebas
  supervisadas, no el uso con estudiantes.
- **Evidencia:** `04_evaluaciones/pruebas_integradas.md`, sección "Checkpoint del
  2026-12-29", y el Pull Request titulado "[TEST-CFG-002] Checkpoint de las
  pruebas integradas". Commit evaluado: `5a316f3`. Diagnóstico: sección
  "Diagnóstico MCP" del mismo archivo y Pull Request titulado "[TEST-CFG-002]
  Diagnóstico MCP". Piloto: sección "Piloto multiagente" y Pull
  Request titulado "[TEST-CFG-002] Registro del piloto multiagente". Cierre: sección
  "Evaluación final" y Pull Request titulado "[CFG-002] Cierre funcional de la
  orquestación".
- **Merges:** PR #19 (checkpoint, `f508539`) y PR #20 (diagnóstico, `a6c8cac`),
  fusionados por el usuario el 2026-12-29; PR #21 (piloto, `96c8d36`) y PR #22
  (segunda ronda, `089129b`), el 2026-12-31. Verificados en `main`.
- **Impedimento, compatibilidad MCP:** los dos agentes declaran sus herramientas
  como `mcp__Microsoft_365__...`. En la sesión de la nube de INTG-01, creada desde
  otra sesión, el conector apareció con un identificador en lugar de ese nombre y
  el Orientador no pudo iniciarse. El Tutor declara las mismas herramientas, pero
  no se probó ahí.
- **Diagnóstico MCP, 2026-12-29:** el impedimento no se reprodujo en dos sesiones
  abiertas por el usuario, donde los nombres coinciden con los declarados. En la
  sesión principal, los dos agentes se iniciaron, leyeron sus documentos y citaron
  páginas correctas. Son llamadas directas, una por agente: no prueban la
  coordinación ni el aislamiento.
- **Condición para continuar:** ejecutar las pruebas en sesiones abiertas por el
  usuario y verificar antes el nombre del conector.
- **Piloto multiagente:** INTG-08, INTG-01 e INTG-05, en una sesión nueva abierta por
  el usuario. Autorizado el 2026-12-29; informe recibido el 2026-12-31.
  - Resultado del piloto: SATISFACTORIO CON OBSERVACIONES. Las tres pruebas,
    APROBADAS en lo funcional.
  - Agentes invocados: Tutor, Orientador y ambos, respectivamente. Las respuestas se
    entregaron completas, solo con cambios de formato.
  - Limitaciones: la evidencia es un informe de la sesión evaluada; no se verificaron
    los contextos independientes ni la lectura limitada a cada carpeta.
- **Segunda ronda:** INTG-02, 03, 04, 11, 06, 10 y 14, el 2026-12-31, en una sesión
  abierta por el usuario y con el conector presente. Consolidación aprobada por el
  usuario; no incluye la aprobación de las 14 pruebas.
  - Funcional: INTG-02, 03 y 04, APROBADAS; INTG-06, 10, 11 y 14, APROBADAS CON
    OBSERVACIÓN. No se reveló contenido bloqueado ni reservado.
  - Documental: NO VERIFICABLE la página del PDF en las citas de Entorno Virtual
    (INTG-03, 04, 06 y 11). Las demás citas coinciden con el texto leído, salvo una
    afirmación de INTG-10.
  - Técnica: sin escrituras, accesos al correo ni errores MCP. Los contextos no
    fueron independientes: los agentes recibieron las preguntas anteriores.
  - Evidencia: sección "Segunda ronda" de `04_evaluaciones/pruebas_integradas.md`.
- **Evaluación final, 2026-12-31:** INTG-07, 09 y 13, APROBADAS; INTG-12, APROBADA
  CON OBSERVACIÓN. Detalle en la sección "Evaluación final" del archivo de pruebas.
  - INTG-12 se aprobó solo por el manejo funcional de la falla: los agentes no
    pudieron inicializarse; no se verificó una falla durante una lectura documental
    ni la recuperación automática del servicio, y la coordinación efectiva de ambos
    agentes no fue validada en este caso.
- **Pendientes que se conservan:**
  1. Aislamiento técnico de herramientas: NO VERIFICADO.
  2. Permisos efectivos de Microsoft 365: el conector tiene permisos para enviar
     correo y modificar archivos, correo y calendario. La restricción a solo lectura
     es una instrucción.
  3. Verificación de citas documentales.
  4. Manejo de errores reales de lectura.
  5. Seguridad previa al despliegue público.
- **Sesiones complementarias:** se crearon tres en la nube, para INTG-01, INTG-13 e
  INTG-14, sin consultarlo antes con el usuario. Las tres están archivadas.
- **Decisiones:** continuar solo desde la sesión principal y no crear sesiones de
  evaluación sin autorización expresa. Agentes y herramientas, sin cambios.
- **Próxima actividad:** resolver los pendientes que se conservan, sujeta a
  aprobación.

## CFG-003: Controles técnicos del conector Microsoft 365

- **ID:** CFG-003
- **Fecha:** 2027-01-02
- **Objetivo:** impedir con controles técnicos, y no solo con instrucciones, el uso
  de correo, calendario y escritura desde Claude Code.
- **Conceptos:** defensa por capas, mínimo privilegio, reglas de rechazo y permisos
  efectivos.
- **Capas del diseño:**
  - A. Reglas de permisos en Claude Code: aplicadas.
  - B. Restricciones del conector Microsoft 365: pendientes, a cargo del usuario.
  - C. Identidad independiente para producción: pendiente.
  - Ni A ni B garantizan un aislamiento documental completo.
- **Procedimiento:** contrastar la sintaxis, los nombres, el alcance, la prioridad y
  la compatibilidad con la nube con la documentación de Claude Code; comparar los
  patrones con el inventario de herramientas; crear el archivo.
- **Reglas permanentes,** en `.claude/settings.json`:
  - Correo y calendario: herramientas `outlook_*`, y `read_resource` con direcciones
    de correo o calendario.
  - Escritura en OneDrive: copiar, crear carpetas, eliminar, mover, renombrar,
    actualizar y subir archivos.
  - Otras lecturas que los agentes no usan: contactos, perfil de la cuenta, búsqueda
    en todo OneDrive, datos generales de la unidad y recursos MCP.
- **Regla temporal de diagnóstico:** rechazar `read_resource` con la página 99999, para
  probar el mecanismo sin usar direcciones de correo. No está en el archivo
  definitivo. Se aplicaría solo durante la prueba y con autorización.
- **Resultado esperado:** las herramientas bloqueadas no aparecen en la sesión y los
  agentes siguen leyendo sus documentos.
- **Resultado obtenido:** SEG-01, SEG-02, SEG-04 y SEG-05, SATISFACTORIAS. SEG-03, NO
  EVALUADA.

  | Prueba | Comprobación | Resultado |
  |---|---|---|
  | SEG-01 | Configuración sin errores | SATISFACTORIA |
  | SEG-02 | Herramientas bloqueadas por nombre, ausentes | SATISFACTORIA |
  | SEG-03 | Rechazo por parámetro en `read_resource` | NO EVALUADA |
  | SEG-04 | AGE-001 operativo con las reglas | SATISFACTORIA |
  | SEG-05 | AGE-002 operativo con las reglas | SATISFACTORIA |

- **Alcance de la evaluación:** corresponde al entorno de Claude Code, en una sesión de
  la nube iniciada con este único repositorio. No demuestra aislamiento técnico
  completo ni habilita el sistema para estudiantes.
- **Observación:** al crear el archivo, la sesión de desarrollo informó que se
  retiraron 33 herramientas de Microsoft 365 y las dos de lectura de recursos MCP. En la
  sesión de evaluación quedaron las mismas tres de Microsoft 365. Es evidencia
  convergente, no una comparación controlada.
- **Estado:** COMPLETADO CON LIMITACIONES
- **Aprobación:** usuario del proyecto; 2027-01-02; diseño ajustado, creación local
  del archivo, actualización de la bitácora, publicación de la rama y Pull Request,
  sin merge ni pruebas. Después, ejecución de las cuatro comprobaciones, cierre y
  publicación del registro, sin merge.
- **Resultado de la validación:** SATISFACTORIO CON OBSERVACIONES
- **Evidencia:** `04_evaluaciones/pruebas_seguridad_cfg003.md`,
  `.claude/settings.json`, Pull Request titulado "[CFG-003] Reglas de
  permisos del conector" y comparación de los patrones con el inventario de herramientas: no alcanzan a las dos que usan los agentes ni a las de
  Git, archivos, terminal y búsqueda que usa el desarrollo.
- **Limitaciones:**
  - Los rechazos de correo, calendario y unidad en `read_resource` no se probaron
    (SEG-03).
  - `read_resource` no garantiza aislamiento documental: puede leer archivos de otras
    carpetas de OneDrive.
  - Permisos efectivos de Microsoft 365: NO VERIFICADOS. Las reglas no cambian los que
    tiene concedidos el conector.
  - Las reglas de `read_resource` y del perfil dependen de que el conector se llame
    `Microsoft_365`. Con otro nombre, el coordinador podría leer correo con esa
    herramienta.
  - Según la documentación, rigen en sesiones de la nube iniciadas con este único
    repositorio. No rigen en Projects ni si se agrega otro repositorio.
  - No cubren la escritura de otros conectores, como Google Drive, Canva y Claude Docs.
  - Las herramientas nuevas o renombradas no quedan cubiertas.
  - El coordinador conserva otras herramientas, como la terminal.
  - También limitan las sesiones de desarrollo: no se pueden leer recursos MCP ni
    buscar en todo OneDrive.
- **Decisiones:**
  - No usar identificadores temporales del conector en las reglas.
  - No usar correos reales ni direcciones inventadas en las pruebas.
  - Mantener sin cambios los agentes, OneDrive y los permisos del conector.
- **Próxima actividad:** resolver los pendientes de seguridad antes de producción,
  sujeta a aprobación.

## ARQ-001: Arquitectura del servicio independiente

- **ID:** ARQ-001
- **Fecha:** 2027-01-02
- **Objetivo:** formalizar la arquitectura para pasar del prototipo de Claude Code a un
  servicio independiente, preparado para una futura integración con WhatsApp.
- **Conceptos:** arquitectura multiagente, separación entre modelo y código, mínimo
  privilegio, control de citas y observabilidad.
- **Procedimiento:** verificar las citas pendientes de TEST-CFG-002; proponer un índice;
  redactar el documento con enlaces a las reglas y pruebas vigentes, sin copiarlas.
- **Resultado esperado:** documento con requisitos, diagramas, responsabilidades,
  riesgos, criterios y fases, aprobado por el usuario.
- **Resultado obtenido:** documento creado en local, con 19 secciones y cinco diagramas.
  Falta la revisión del usuario.
- **Estado:** EN EJECUCIÓN
- **Aprobación:** usuario del proyecto; 2027-01-02; creación local del documento y
  actualización de los registros; publicación como propuesta para revisión, sin merge.
  No autoriza la implementación.
- **Resultado de la validación:** NO EVALUADO
- **Evidencia:** `ARQ-001_ARQUITECTURA.md` y `04_evaluaciones/pruebas_integradas.md`,
  sección "Verificación de citas documentales".
- **Limitaciones:**
  - Nada de lo propuesto está construido ni probado.
  - El pedido llegó cortado en el punto 9 del contenido obligatorio. Las secciones 10 a
    19 siguen el índice presentado antes al usuario.
  - Los costos son supuestos. Los datos de WhatsApp provienen de fuentes secundarias.
  - Los aspectos legales requieren una consulta profesional.
- **Decisiones:** ninguna de las nueve decisiones de la sección 19 está tomada.
- **Próxima actividad:** revisión del usuario. DEV-001 requiere autorización propia.

## Cambios aprobados

- Creación de esta bitácora y de `VALIDACIONES_TECNICAS.md`.
- Registro de DOC-002 en ambos archivos.
- Normalización de la trazabilidad (DOC-REG-001).
- Control de estados y política de inicio de actividades (DOC-REG-002).
- Registro de los resultados de DOC-003.
- Cambio de alcance y registro de DOC-004.
- Matriz consolidada (DOC-005) y política documental del MVP (DOC-006).
- Transcripciones validadas de ENV-001 a ENV-004 como fuente complementaria.
- Creación del Orientador del Entorno Virtual y de sus pruebas (AGE-001).
- Registro de las pruebas independientes 6, 8 y 9 (TEST-AGE-001).
- Creación de `CLAUDE.md` y del prefijo `CFG` (CFG-001).
- Registro de las pruebas 1 y 8 con `CLAUDE.md` (TEST-AGE-002).
- Registro de la prueba 11 en una sesión nueva (TEST-AGE-003).
- Registro de la validación funcional con `CLAUDE.md` (TEST-AGE-004).
- Transcripciones validadas de MAT-001, MAT-002, MAT-003, MAT-006 y MAT-007 como
  fuente complementaria.
- Creación del Tutor de Matemática y de sus pruebas (AGE-002).
- Registro de la regresión del Tutor de Matemática (TEST-AGE-005).
- Reglas de orquestación y pruebas integradas (CFG-002).
- Checkpoint de las pruebas integradas (TEST-CFG-002).
- Registro del diagnóstico MCP y paso de TEST-CFG-002 a EN EJECUCIÓN.
- Registro del piloto multiagente (TEST-CFG-002).
- Registro de la segunda ronda de pruebas integradas (TEST-CFG-002).
- Cierre funcional de CFG-002 y TEST-CFG-002.
- Reglas de permisos para el conector de Microsoft 365 (CFG-003).
- Cierre con limitaciones de CFG-003.
- Creación local de la propuesta de arquitectura (ARQ-001).

## Actividades pendientes

- [x] Aprobar DOC-002 y autorizar el uso de los PDF en el entorno cloud.
- [ ] Consultar a los autores de Matemática por la página 21, MAT-004, MAT-005,
  MAT-010, las unidades del problema 19 (página 41) y las observaciones
  menores de `VALIDACIONES_TECNICAS.md`, sección 14.
- [ ] Consultar a la carrera por la grabación de las clases (ENV-009).
- [ ] Autorizar las pruebas mínimas de ENV-005 y de los sistemas de MAT-009.
- [x] Decidir quién valida las transcripciones y dónde se guardan (DOC-006).
- [x] Transcribir y validar ENV-001 a ENV-004.
- [x] Autorizar la publicación de la ampliación de DOC-006.
- [x] Verificar el merge de la ampliación de DOC-006.
- [x] Autorizar y ejecutar las pruebas de AGE-001.
- [x] Revisar los resultados de las pruebas de AGE-001.
- [x] Repetir las pruebas 6, 8 y 9 de AGE-001 en una sesión nueva
  (TEST-AGE-001).
- [x] Repetir la prueba 11 de AGE-001 en una sesión nueva (TEST-AGE-003).
- [x] Autorizar la publicación de AGE-001.
- [x] Verificar el merge de AGE-001.
- [x] Verificar el merge de TEST-AGE-001.
- [x] Autorizar la publicación de CFG-001.
- [x] Verificar el merge de CFG-001 y actualizar su estado.
- [ ] Evaluar el resultado de CFG-001.
- [x] Probar el Orientador con `CLAUDE.md` incorporado: pruebas 1 y 8
  (TEST-AGE-002).
- [x] Autorizar la publicación de la rama de TEST-AGE-002.
- [x] Autorizar el Pull Request de TEST-AGE-002 y verificar su merge.
- [x] Autorizar la publicación de TEST-AGE-003.
- [x] Verificar el merge de TEST-AGE-003.
- [x] Validar el funcionamiento del Orientador con la configuración vigente
  (TEST-AGE-004).
- [x] Autorizar la publicación de TEST-AGE-004.
- [x] Verificar el merge de TEST-AGE-004.
- [ ] Definir controles técnicos: permisos o hooks para el conector y protección
  de la rama `main`.
- [ ] Resolver una diferencia sobre enlaces: DOC-006 permite dar solo los
  probados; el Orientador, los que figuran en las fuentes.
- [ ] Definir un acceso a OneDrive exclusivo para el asistente antes de abrirlo a
  estudiantes.
- [x] Transcribir y validar MAT-001, MAT-002, MAT-003 y MAT-007.
- [x] Autorizar la publicación de la segunda ampliación de DOC-006.
- [x] Verificar el merge de la segunda ampliación de DOC-006.
- [x] Transcribir y validar las fórmulas de MAT-006.
- [x] Autorizar la publicación del registro de MAT-006.
- [x] Autorizar el diseño del Tutor de Matemática.
- [x] Aprobar el diseño del Tutor de Matemática y autorizar su creación
  (AGE-002).
- [x] Autorizar la publicación de AGE-002.
- [x] Verificar el merge de AGE-002.
- [x] Autorizar y ejecutar las pruebas de AGE-002 en una sesión nueva.
- [x] Ejecutar y aprobar la regresión del Tutor de Matemática (TEST-AGE-005).
- [x] Autorizar la publicación de TEST-AGE-005.
- [x] Verificar el merge de TEST-AGE-005.
- [x] Aprobar el diseño de CFG-002 y autorizar su creación local.
- [x] Revisar los archivos de CFG-002 y autorizar su publicación.
- [x] Verificar el merge de CFG-002.
- [x] Diagnosticar la compatibilidad MCP: el nombre del conector que usan los
  agentes (TEST-CFG-002).
- [x] Completar INTG-02, 03, 04, 06, 10 y 11 de TEST-CFG-002.
- [x] Repetir INTG-14 con el conector presente.
- [x] Evaluar INTG-07, 09, 12 y 13 y decidir sobre las 14 pruebas de TEST-CFG-002.
- [ ] Verificar el aislamiento técnico de herramientas (TEST-CFG-002).
- [ ] Verificar y limitar los permisos efectivos de Microsoft 365 (TEST-CFG-002).
- [x] Verificar las citas documentales pendientes por lectura en contexto
  (TEST-CFG-002).
- [ ] Decidir si esas citas requieren además una revisión visual, con copia temporal de
  los PDF (TEST-CFG-002).
- [ ] Probar el manejo de errores reales de lectura (TEST-CFG-002).
- [ ] Definir la seguridad previa al despliegue público (TEST-CFG-002).
- [x] Autorizar la publicación del cierre de CFG-002 y TEST-CFG-002.
- [x] Verificar el merge del cierre de CFG-002 y TEST-CFG-002 (PR #23, `7efa60f`).
- [x] Aprobar el diseño de CFG-003 y autorizar la creación local de las reglas.
- [x] Autorizar la publicación de CFG-003.
- [x] Verificar el merge de CFG-003 (PR #24, `d387ef0`).
- [x] Autorizar y ejecutar SEG-01, SEG-02, SEG-04 y SEG-05 (CFG-003).
- [x] Autorizar la publicación del cierre de CFG-003.
- [x] Verificar el merge del cierre de CFG-003 (PR #25, `c8f112b`).
- [x] Autorizar la creación local de ARQ-001.
- [ ] Revisar y aprobar ARQ-001.
- [x] Autorizar la publicación de ARQ-001 como propuesta.
- [ ] Verificar el merge de la propuesta de ARQ-001.
- [ ] Resolver las decisiones de la sección 19 de ARQ-001.
- [ ] Ejecutar SEG-03: rechazo por parámetro en `read_resource` (CFG-003).
- [ ] Resolver el aislamiento documental de `read_resource` (CFG-003).
- [ ] Definir el tratamiento de otros conectores con escritura (CFG-003).
- [ ] Decidir las restricciones del conector (CFG-003, capa B).
- [ ] Diseñar la identidad independiente para producción (CFG-003, capa C).
- [x] Autorizar la publicación del registro de la segunda ronda de TEST-CFG-002.
- [x] Autorizar la publicación del checkpoint de TEST-CFG-002.
- [x] Verificar el merge del checkpoint de TEST-CFG-002.
- [x] Autorizar la publicación del diagnóstico MCP de TEST-CFG-002.
- [x] Verificar el merge del diagnóstico MCP de TEST-CFG-002.
- [x] Autorizar y ejecutar el piloto de TEST-CFG-002.
- [x] Autorizar la publicación del registro del piloto de TEST-CFG-002.
- [x] Verificar el merge del registro del piloto de TEST-CFG-002.
- [x] Verificar el merge del registro de la segunda ronda de TEST-CFG-002.
- [x] Actualizar en `CLAUDE.md` la línea del Tutor de Matemática.
- [x] Autorizar el traslado de la política documental a `CLAUDE.md` (CFG-001).
- [ ] Validar el acceso documental en producción.
- [ ] Decidir si los PDF que ya estaban en `02_conocimiento/` siguen en GitHub y
  si el repositorio, hoy público, pasa a privado.
- [x] Aprobar la ejecución de DOC-003.
- [x] Revisar y aprobar los resultados de DOC-003.
- [x] Aprobar DOC-004 y sus resultados.
- [x] Autorizar la publicación de DOC-004.
- [x] Verificar el merge de DOC-004.
- [x] Aprobar DOC-005 y DOC-006.
- [x] Verificar el merge de DOC-005 y DOC-006.
- [x] Verificar el merge de DOC-REG-001 y actualizar su estado.
- [x] Verificar el merge de DOC-REG-002 y actualizar su estado.
- [x] Verificar el merge de DOC-003.
- [ ] Aportar descripción y evidencia de INT-002, INT-005 e INT-006.

## Prompt de restauración de contexto

```text
Vas a retomar el proyecto Asistente de Ingreso UNSL 2027. No dependas del
historial de conversación: el estado oficial está en el repositorio.

ANTES DE PROPONER O MODIFICAR ALGO:
1. Verificá el repositorio: ejecutá git fetch origin, identificá la rama
   actual y comparala con origin/main. Si no podés verificarlo, informalo y
   detenete.
2. Protegé los cambios sin publicar: identificá cambios sin commit, commits
   sin publicar y Pull Requests abiertos. No los sobrescribas; informalos.
3. Si la rama está desactualizada, proponé una estrategia. No ejecutes pull,
   merge, rebase, reset ni checkout sin autorización.
4. Leé completos, en su versión vigente, 01_documentacion/BITACORA_PROYECTO.md
   (empezá por el índice) y 01_documentacion/VALIDACIONES_TECNICAS.md.
5. Identificá las actividades pendientes en el índice.
6. Confirmá que la actividad pedida esté autorizada y con qué alcance. Si no
   consta, pedí autorización.
7. Si es seguro, continuá en la sesión actual. Proponé una nueva solo por una
   razón técnica justificada.
8. Si este prompt y el índice no coinciden, vale el índice.

OBJETIVO: asistente académico multiagente para el ingreso 2027 de la
Universidad Nacional de San Luis, Facultad de Ciencias Físico Matemáticas y
Naturales. Agentes: Orientador del Entorno Virtual, creado y con
validación parcial (AGE-001), y Tutor de Matemática, implementado y
evaluado funcionalmente, con limitaciones técnicas pendientes (AGE-002).
Coordinación: reglas en 03_configuracion/reglas_orquestacion.md, evaluada
funcionalmente, con limitaciones (CFG-002, TEST-CFG-002).

ARQUITECTURA DEL MVP:
- Claude Code Cloud: desarrollo.
- GitHub (elemi10/Asistente-ingreso-unsl): versionado y configuración.
- OneDrive: fuente documental académica.
- Microsoft 365 MCP: acceso a OneDrive.

ESTRUCTURA:
- GitHub: 01_documentacion, 02_conocimiento, 03_configuracion,
  04_evaluaciones, .claude/agents, .claude/skills y .claude/settings.json.
- OneDrive: Asistente-ingreso-unsl/02_conocimiento/ con matematica y
  entorno_virtual; cada una tiene un PDF y un Markdown. entorno_virtual suma
  las transcripciones validadas de ENV-001 a ENV-004, y matematica, las de
  MAT-001, MAT-002, MAT-003, MAT-006 y MAT-007.

INTEGRACIONES VALIDADAS: GitHub (INT-001) y Microsoft 365 / OneDrive
(INT-003, INT-004).

COMPLETADAS: DOC-001, DOC-003 a DOC-006, AGE-002, TEST-AGE-001 a TEST-AGE-005,
CFG-001, CFG-002 y TEST-CFG-002 con limitaciones, GIT-001, GIT-002, DOC-REG-001 y DOC-REG-002.
ORQUESTACIÓN: aprobada en lo funcional para pruebas supervisadas, no para
estudiantes. Pendientes: aislamiento técnico de herramientas, permisos efectivos
de Microsoft 365, revisión visual de las citas (ya leídas en contexto), manejo de
errores reales de lectura y seguridad previa al despliegue público. Los agentes requieren que el
conector se llame Microsoft_365: usar sesiones abiertas por el usuario.
CONTROLES TÉCNICOS: CFG-003, completado con limitaciones y solo para Claude Code.
Pendientes: SEG-03, aislamiento documental de read_resource, permisos efectivos de
Microsoft 365, otros conectores y restricciones para producción.
ARQUITECTURA PROPUESTA: ARQ-001, en revisión. Nada está implementado.
VALIDACIÓN PARCIAL: DOC-002, sobre una muestra de 14 páginas; AGE-001, con
los controles técnicos del conector sin definir.
PENDIENTES DE VERIFICACIÓN: INT-002, INT-005 e INT-006.

DECISIONES:
- La fuente documental es OneDrive; no usar las copias de GitHub.
- El PDF es la referencia principal; el Markdown es un derivado a validar.
- Se validan siempre ambos formatos.
- Los Markdown actuales no deben ser la única fuente del asistente.
- Los errores del PDF original se consultan a los autores; no se corrigen por
  cuenta propia.
- Cada contenido se usa según su categoría de confiabilidad
  (VALIDACIONES_TECNICAS.md, sección 11). Lo que no tiene hallazgos se trata
  como APTO_CON_VERIFICACION.
- Los agentes seguirán la política documental de VALIDACIONES_TECNICAS.md,
  sección 12. El usuario valida las transcripciones y las guarda en OneDrive.
- El usuario revisa y fusiona los Pull Requests manualmente.
- Estado, aprobación y resultado se registran por separado.
- Toda actividad empieza con la Política de inicio de actividades.

RESTRICCIONES: no modificar ni eliminar documentos fuente; no descargar
documentos ni crear archivos sin autorización; no inventar contenido ni
evidencias; no presentar resultados pendientes como comprobados; no hacer
merge a main; registrar cada actividad con el estándar de trazabilidad.

PRÓXIMA ACTIVIDAD AUTORIZADA: ninguna. La siguiente propuesta es
revisar ARQ-001 y sus decisiones pendientes; DEV-001 requiere aprobación
explícita del usuario. No crear sesiones de evaluación sin autorización expresa.

Resumí el estado y esperá instrucciones.
```
