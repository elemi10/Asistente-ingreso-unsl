# Bitácora del proyecto: Asistente de Ingreso UNSL 2027

Registro cronológico. Las entradas nuevas se agregan al final;
las existentes no se sobrescriben.

## Índice general de actividades

Los estados siguen la sección "Estados normalizados". Las fechas corresponden
a la hora local (UTC-3), salvo indicación.

| ID | Actividad | Objetivo resumido | Estado | Fecha | Evidencia | Próximo paso |
|---|---|---|---|---|---|---|
| INT-001 | Integración con GitHub | Versionar el proyecto desde Claude Code | COMPLETADO | Sin registro formal | Indirecta: commits `3caab3e` y `c01f96d`, PR #1 | Ninguno |
| INT-002 | Sin descripción registrada | Sin registro | PENDIENTE DE VERIFICACIÓN | Sin registro | No encontrada | Que el usuario indique objetivo y resultado |
| INT-003 | Conexión con Microsoft 365 | Conectar Claude Code con OneDrive | COMPLETADO | Sin registro formal | Indirecta: INT-004 usó el conector | Ninguno |
| INT-004 | Lectura de OneDrive mediante MCP | Localizar, listar y leer los documentos | COMPLETADO | 2026-12-27 | `VALIDACIONES_TECNICAS.md`, sección 4 | Ninguno |
| INT-005 | Sin descripción registrada | Sin registro | PENDIENTE DE VERIFICACIÓN | Sin registro | No encontrada | Que el usuario indique objetivo y resultado |
| INT-006 | Sin descripción registrada | Sin registro | PENDIENTE DE VERIFICACIÓN | Sin registro | No encontrada | Que el usuario indique objetivo y resultado |
| DOC-001 | Lectura textual de PDF | Leer páginas específicas como texto | COMPLETADO CON LIMITACIONES | 2026-12-27 | `VALIDACIONES_TECNICAS.md`, sección 5 | Ninguno |
| DOC-002 | Lectura visual de PDF | Interpretar gráficos, tablas y fórmulas en imagen | VALIDACIÓN PARCIAL | 2026-12-27 | `VALIDACIONES_TECNICAS.md`, sección 6 | Consultar a los autores por la página 21 de Matemática |
| DOC-003 | Calidad estructural de Markdown | Auditar los dos Markdown | PENDIENTE DE APROBACIÓN | Sin ejecutar | No corresponde | Aprobación del usuario |
| DOC-004 | Comparación PDF contra Markdown | Medir la fidelidad de la conversión | PENDIENTE DE APROBACIÓN | Sin ejecutar | No corresponde | Completar DOC-003 |
| DOC-005 | Errores y cobertura documental | Reunir hallazgos y calcular cobertura | PENDIENTE DE APROBACIÓN | Sin ejecutar | No corresponde | Completar DOC-004 |
| DOC-006 | Estrategia documental | Definir qué fuente usa el asistente | PENDIENTE DE APROBACIÓN | Sin ejecutar | No corresponde | Completar DOC-005 |
| GIT-001 | Primera integración documental | Incorporar DOC-001 y DOC-002 a `main` | COMPLETADO | 2026-12-28 (UTC) | PR #1, merge `03e951a` | Ninguno |
| GIT-002 | Validación de versión actualizada | Comprobar que se trabaja sobre el último `main` | COMPLETADO | 2026-12-28 | `main` y rama en `03e951a` | Repetir al iniciar cada actividad |
| DOC-REG-001 | Normalización de trazabilidad | Unificar el registro de actividades | EN EJECUCIÓN | 2026-12-28 | Este documento | Revisión y merge del usuario |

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

### Equivalencia de estados anteriores

Las entradas históricas conservan su texto original.

| Actividad | Estado original | Estado normalizado | Motivo |
|---|---|---|---|
| INT-004 | Aprobada | COMPLETADO | "Aprobada" confundía aprobación con resultado |
| DOC-001 | COMPLETADA CON LIMITACIONES | COMPLETADO CON LIMITACIONES | Unificación de redacción |
| DOC-002 | COMPLETADA SOBRE UNA MUESTRA | VALIDACIÓN PARCIAL | Se revisaron 14 de 131 páginas |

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
| Evidencia | Archivos, commits, PR o resultados |
| Limitaciones | Problemas o verificaciones pendientes |
| Decisiones | Acciones aprobadas por el usuario |
| Próxima actividad | Siguiente paso propuesto |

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
- **Estado:** COMPLETADO. Cambios aprobados por el usuario.
- **Responsable de aprobación:** usuario del proyecto.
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
- **Estado:** EN EJECUCIÓN.
- **Evidencia:** este documento, `VALIDACIONES_TECNICAS.md` y el Pull Request
  titulado "[DOC-REG-001] Normalizar trazabilidad del proyecto".
- **Limitaciones:** INT-002, INT-005 e INT-006 no tienen descripción ni
  evidencia en el repositorio. INT-001 e INT-003 no tienen registro propio.
- **Decisiones:** publicar requiere aprobación previa del usuario; el merge lo
  realiza el usuario.
- **Próxima actividad:** DOC-003, sujeta a aprobación.

## Cambios aprobados

- Creación de esta bitácora y de `VALIDACIONES_TECNICAS.md`.
- Registro de DOC-002 en ambos archivos.

## Actividades pendientes

- [x] Aprobar DOC-002 y autorizar el uso de los PDF en el entorno cloud.
- [ ] Consultar a los autores por la página 21 de Matemática.
- [ ] Aprobar DOC-003, DOC-004, DOC-005 y DOC-006.
- [ ] Verificar el merge de DOC-REG-001 y actualizar su estado.
- [ ] Aportar descripción y evidencia de INT-002, INT-005 e INT-006.

## Prompt de restauración de contexto

```text
Vas a retomar el proyecto Asistente de Ingreso UNSL 2027. No dependas del
historial de conversación: el estado oficial está en el repositorio.

ANTES DE PROPONER O MODIFICAR ALGO:
1. Actualizá las referencias remotas y confirmá que tu rama parte del último
   commit de main. Si no podés verificarlo, informalo y detenete.
2. Leé completos 01_documentacion/BITACORA_PROYECTO.md (empezá por el índice)
   y 01_documentacion/VALIDACIONES_TECNICAS.md.
3. Si este prompt y el índice no coinciden, vale el índice.

OBJETIVO: asistente académico multiagente para el ingreso 2027 de la
Universidad Nacional de San Luis, Facultad de Ciencias Físico Matemáticas y
Naturales. Agentes previstos, aún no implementados: Tutor de Matemática y
Orientador del Entorno Virtual.

ARQUITECTURA DEL MVP:
- Claude Code Cloud: desarrollo.
- GitHub (elemi10/Asistente-ingreso-unsl): versionado y configuración.
- OneDrive: fuente documental académica.
- Microsoft 365 MCP: acceso a OneDrive.

ESTRUCTURA:
- GitHub: 01_documentacion, 02_conocimiento, 03_configuracion,
  04_evaluaciones, .claude/agents y .claude/skills.
- OneDrive: Asistente-ingreso-unsl/02_conocimiento/ con matematica y
  entorno_virtual; cada una tiene un PDF y un Markdown.

INTEGRACIONES VALIDADAS: GitHub (INT-001) y Microsoft 365 / OneDrive
(INT-003, INT-004).

COMPLETADAS: DOC-001 con limitaciones, GIT-001 y GIT-002.
VALIDACIÓN PARCIAL: DOC-002, sobre una muestra de 14 páginas.
EN EJECUCIÓN: DOC-REG-001, hasta verificar su merge a main.
PENDIENTES DE APROBACIÓN: DOC-003, DOC-004, DOC-005 y DOC-006.
PENDIENTES DE VERIFICACIÓN: INT-002, INT-005 e INT-006.

DECISIONES:
- La fuente documental es OneDrive; no usar las copias de GitHub.
- El PDF es la referencia principal; el Markdown es un derivado a validar.
- Se validan siempre ambos formatos.
- Los Markdown actuales no deben ser la única fuente del asistente.
- El usuario revisa y fusiona los Pull Requests manualmente.

RESTRICCIONES: no modificar ni eliminar documentos fuente; no descargar
documentos ni crear archivos sin autorización; no inventar contenido ni
evidencias; no presentar resultados pendientes como comprobados; no hacer
merge a main; registrar cada actividad con el estándar de trazabilidad.

PRÓXIMA ACTIVIDAD AUTORIZADA: ninguna. La siguiente propuesta es DOC-003 y
requiere aprobación explícita del usuario.

Resumí el estado y esperá instrucciones.
```
