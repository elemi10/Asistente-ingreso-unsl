# Bitácora del proyecto: Asistente de Ingreso UNSL 2027

Registro cronológico. Las entradas nuevas se agregan al final;
las existentes no se sobrescriben.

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

## Cambios aprobados

- Creación de esta bitácora y de `VALIDACIONES_TECNICAS.md`.

## Actividades pendientes

- [ ] Aprobar DOC-002 y autorizar el uso de los PDF en el entorno cloud.
- [ ] Aprobar DOC-003, DOC-004, DOC-005 y DOC-006.

## Prompt de restauración de contexto

```text
Proyecto: Asistente de Ingreso UNSL 2027 (asistente académico
multiagente, Facultad de Ciencias Físico Matemáticas y Naturales).

Leé primero 01_documentacion/BITACORA_PROYECTO.md y
01_documentacion/VALIDACIONES_TECNICAS.md.

Fuente documental: exclusivamente OneDrive, mediante Microsoft 365 MCP,
en Asistente-ingreso-unsl/02_conocimiento/ (matematica, entorno_virtual).
El PDF es la referencia principal; el Markdown es un derivado a validar.
No uses las copias de GitHub como fuente documental.

Estado: INT-004 aprobada. DOC-001 completada con limitaciones.
DOC-002 a DOC-006 pendientes de aprobación.

Restricciones: no modificar ni eliminar documentos fuente, no descargar
documentos ni crear archivos sin autorización, no inventar contenido
faltante y no presentar resultados pendientes como comprobados.

Resumí el estado y esperá instrucciones.
```
