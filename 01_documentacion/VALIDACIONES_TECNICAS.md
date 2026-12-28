# Validaciones técnicas: Asistente de Ingreso UNSL 2027

## 1. Política de calidad documental

1. Todo cuadernillo se valida en sus dos formatos: PDF y Markdown.
2. El PDF es la referencia; el Markdown es una representación derivada.
3. Leer texto no equivale a validar visualmente.
4. Una fórmula, solución o gráfico anunciado y ausente se registra como
   faltante. No se completa ni se inventa.
5. Todo hallazgo cita documento y página o sección.
6. Los porcentajes se calculan solo sobre páginas verificadas.

**Cobertura:** porcentaje del documento revisado.

**Fidelidad:** correspondencia entre PDF y Markdown.

**Exactitud:** corrección del contenido interpretado.

## 2. Arquitectura involucrada

OneDrive (PDF y Markdown) → Microsoft 365 MCP → Claude Code Cloud →
documentación en GitHub.

El Markdown se obtuvo del PDF con Microsoft MarkItDown.

## 3. Matriz de cobertura

| Documento | Formato | Páginas | Revisadas | Pendientes | Textual | Visual | PDF/MD | Estado |
|---|---|---|---|---|---|---|---|---|
| `Cuadernillo_2027 LAyGD.pdf` | PDF | 100 | 63 | 37 | Parcial | Muestra: 39 páginas | Solo hallazgos de DOC-003 | Parcial |
| `cuadernillo_matematica_LAyGD_2027.md` | MD | No aplica | Leído completo | Ninguna | Auditado (DOC-003) | No aplica | Solo hallazgos de DOC-003 | Parcial |
| `Herramientas del Entorno Virtual (LAyGD 2027).pdf` | PDF | 31 | 31 | 0 | Completa | Muestra: 13 páginas | Solo hallazgos de DOC-003 | Parcial |
| `cuadernillo_herramientas_entorno_virtual_LAyGD_2027.md` | MD | No aplica | Leído completo | Ninguna | Auditado (DOC-003) | No aplica | Solo hallazgos de DOC-003 | Parcial |
| `transcripciones_validadas_entorno_virtual_LAyGD_2027.md` | MD | No aplica | Leído completo | Ninguna | Completa | No aplica | Páginas 3, 4, 6 y 29 | Validado por el usuario |
| `transcripciones_validadas_matematica_LAyGD_2027.md` | MD | No aplica | Leído completo | Ninguna | Completa | No aplica | Páginas 24, 25, 37 a 42, 50, 51, 63, 68, 96 y 97 | Validado por el usuario |

"Revisadas" y "Pendientes" se refieren a la extracción de texto de la
página. No implican validación de su contenido. La revisión visual se
cuenta aparte.

- **Matemática, revisadas:** 1–3, 8, 15, 20–26, 34–47, 50–52, 60–69, 74–85 y
  89–100.
- **Matemática, pendientes:** 4–7, 9–14, 16–19, 27–33, 48, 49, 53–59, 70–73 y
  86–88.
- **Entorno Virtual, revisadas:** 1–31.
- **Matemática, revisión visual:** 15, 20, 21, 23–26, 34–42, 45–47, 50, 51, 60,
  62–65, 67–69, 75, 77, 79, 85, 90, 92, 96, 97, 99 y 100.
- **Entorno Virtual, revisión visual:** 3–7, 10, 15, 19, 21, 25 y 29–31.

## 4. INT-004: Integración Microsoft 365

- **Objetivo:** comprobar el acceso de lectura a OneDrive.
- **Descripción funcional:** localizar, listar y leer documentos.
- **Herramientas:** `get_granted_scopes`, `sharepoint_folder_search`,
  `read_resource`.
- **Procedimiento:** consultar permisos, buscar la carpeta
  `Asistente-ingreso-unsl`, listar sus subcarpetas y leer los archivos.
- **Resultado:** 4 documentos localizados y accesibles.
- **Limitación:** una respuesta extensa se guardó automáticamente en un
  archivo temporal de la sesión.
- **Evidencia:** el Markdown de Matemática se recibió con 154.667 bytes,
  igual que en OneDrive.
- **Concepto de IA:** uso de herramientas externas mediante MCP.
- **Criterio de aceptación:** listar y leer los documentos sin usar GitHub.
- **Estado:** APROBADA.

## 5. DOC-001: Verificación técnica de lectura PDF

- **Objetivo:** determinar cómo leer páginas específicas de los PDF.
- **Descripción funcional:** extraer texto por página o rango.
- **Herramienta:** `read_resource` con `startPage` y `endPage`.
- **Concepto de IA:** recuperación de información para fundamentar
  respuestas (grounding).
- **Criterio de aceptación:** recuperar una página y un rango
  identificados, y documentar las limitaciones.
- **Estado:** COMPLETADA CON LIMITACIONES.

### Procedimiento reproducible

1. Listar `02_conocimiento/matematica/` con `read_resource`.
2. Leer una página: `startPage=15`, `endPage=15`.
3. Leer un rango: `startPage=20`, `endPage=22`.
4. Confirmar el total en el pie de la respuesta.

### Resultados y evidencia

| Capacidad | Resultado | Evidencia |
|---|---|---|
| Total de páginas | Comprobado | "of 100" y "of 31" |
| Página específica | Comprobado | Páginas 8 y 15 |
| Rango | Comprobado | 20–22, 50–52, 90–92 |
| Tabla de texto | Comprobado, sin separación clara de columnas | Página 92 |
| Fórmulas de texto | Comprobado, con pérdida de estructura | Páginas 50, 51 y 90 |
| Fórmulas en imagen | No disponible | Página 21 |
| Gráficos e imágenes | No disponible | Páginas 15 y 20 |

### Limitaciones

- La página 1 de Matemática no tiene texto extraíble.
- Las omisiones no se señalan.
- La búsqueda por nombre del PDF de Matemática no dio resultados.
- No se verificó visualmente ninguna página (ver DOC-002).
- No constituye una auditoría.

### Indicios para DOC-003 y DOC-004 (sin auditar)

- Entorno Virtual (MD): títulos sin marcas `#`, tabla de Meet y Zoom
  fragmentada, menciones a imágenes ausentes y "Ver Video" sin enlace.
- Matemática (MD): sistemas de ecuaciones en una sola línea y soluciones
  ausentes en los problemas 32 y 33. DOC-002 comprobó que la línea única
  ya está en el PDF y que las soluciones son imágenes.

## 6. DOC-002: Interpretación visual de PDF

- **Fecha:** 2026-12-27
- **Objetivo:** comprobar si se interpretan gráficos, imágenes, tablas y
  fórmulas en imagen.
- **Descripción funcional:** convertir páginas del PDF en imágenes y leerlas.
- **Herramientas:** `read_resource` con `?as=file`, `pdftoppm` y lectura de
  imágenes en Claude Code.
- **Concepto de IA:** comprensión multimodal de documentos.
- **Criterio de aceptación:** cada elemento de la muestra queda clasificado
  como legible, dudoso o ilegible, con confirmación humana.
- **Revisión humana:** responsable del proyecto.
- **Estado:** COMPLETADA SOBRE UNA MUESTRA.

### Procedimiento reproducible

1. Obtener cada PDF con `read_resource`, agregando `?as=file` al URI.
2. Comprobar que el SHA-256 coincide con el informado por el conector.
3. Convertir las páginas elegidas a PNG con `pdftoppm` (80 a 90 ppp; 200 ppp
   para ampliar detalles).
4. Leer cada imagen y clasificar sus elementos.
5. Pedir la confirmación de una persona.

### Resultados y evidencia

Los números corresponden a la página del PDF. En las páginas revisadas de
Entorno Virtual, el número impreso es dos menos.

| Documento | Página | Interpretación | Clasificación |
|---|---|---|---|
| Matemática | 15 | Tabla de 10000 a 5000, bajando 500 por año; `=B2-0,05*10000` | Legible |
| Matemática | 20 | Tabla de 10000 a 5987,369392; gráfico `y = 10.000e^(-0,0513x)`, `R² = 1` | Legible |
| Matemática | 21 | `V = 10000e^(-0,051293t)`, `y = k·e^(a·x)`, `y = k·a^x` y dos gráficos | Legible, con probable error en el original |
| Matemática | 100 | Soluciones (6, 4, 4) y (21, 18, 3) | Legible |
| Entorno Virtual | 3 | Seis características del estudiante a distancia | Legible; algunas palabras de la nube, dudosas |
| Entorno Virtual | 4 | Diez reglas de netiqueta | Legible |
| Entorno Virtual | 5 | Tres inscripciones a cargo del estudiante en SIU Guaraní | Legible |
| Entorno Virtual | 6 | Tres pasos en SIU Guaraní y tres en Aulas Virtuales | Legible |
| Entorno Virtual | 10 y 15 | Capturas con sectores A, B, C y D | Legible |
| Entorno Virtual | 21 y 25 | Capturas de una tarea y de un cuestionario | Legible; letra pequeña |
| Entorno Virtual | 29 | Tabla de Meet y Zoom completa, con 5 filas | Legible |
| Entorno Virtual | 30 | Controles de Meet y Zoom | Legible; rótulos de Zoom, pequeños |

### Hallazgos

1. **Probable error en el original (Matemática, página 21).** El gráfico de
   `y = a^x` indica "decreciente, a < 0" y "creciente, a > 0". Debería ser
   0 < a < 1 y a > 1, porque el texto pide una base positiva distinta de 1.
   No corregir sin consultar a los autores.
2. **Contenido ausente en el Markdown de Entorno Virtual:** reglas de
   netiqueta, perfil del estudiante a distancia y esquema de SIU Guaraní y
   Aulas Virtuales. En el PDF son imágenes.
3. **Corrección a DOC-001:** los sistemas de ecuaciones de la página 100 ya
   están en una sola línea en el PDF; no es un error de conversión.

### Limitaciones

- Muestra de 14 páginas; no constituye una auditoría.
- Sin revisión visual: 96 páginas de Matemática y 21 de Entorno Virtual.
- Requiere una copia temporal del PDF en el entorno cloud.

## 7. Próximas validaciones

### DOC-003: Calidad estructural de Markdown

- **Objetivo:** evaluar títulos, unidades, definiciones, fórmulas, tablas,
  ejercicios, referencias a imágenes, omisiones y alteraciones semánticas.
- **Herramientas:** `read_resource` y búsqueda de patrones en el texto.
- **Concepto de IA:** preparación y segmentación de conocimiento (chunking).
- **Procedimiento:** leer ambos Markdown completos, contrastar su
  estructura con el índice y registrar los defectos.
- **Criterio de aceptación:** ambos documentos revisados completos en los
  nueve puntos del objetivo.
- **Evidencia requerida:** sección, fragmento y tipo de defecto.
- **Estado:** COMPLETADO CON LIMITACIONES. Resultados en la sección 9.
- **Próximo paso:** resolver ENV-005 y consultar a los autores y a la carrera.

### DOC-004: Evaluación de confiabilidad documental

El usuario cambió el alcance el 2026-12-28. La ficha original se llamaba
"Comparación PDF contra Markdown" y buscaba medir la fidelidad de la
conversión página por página. Esa comparación no se realizó.

- **Objetivo:** convertir los hallazgos de DOC-003 en decisiones de uso para
  cada agente.
- **Herramientas:** resultados documentados de DOC-001, DOC-002 y DOC-003.
- **Concepto de IA:** grounding y control de respuestas sin fundamento.
- **Procedimiento:** asignar a cada hallazgo una categoría de confiabilidad y
  un comportamiento, sin repetir auditorías.
- **Criterio de aceptación:** hallazgos clasificados, riesgos y reglas
  definidos, contenidos bloqueados e incertidumbres identificados.
- **Estado:** COMPLETADO CON LIMITACIONES. Resultados en la sección 10.
- **Próximo paso:** autorizar las dos pruebas mínimas o DOC-005.

### DOC-005: Registro de errores y cobertura documental

- **Objetivo:** reunir los hallazgos y calcular la cobertura real.
- **Herramientas:** resultados de DOC-002 a DOC-004 y matriz de cobertura.
- **Concepto de IA:** evaluación y trazabilidad de la base de conocimiento.
- **Procedimiento:** registrar cada error con identificador, ubicación,
  tipo, gravedad y estado; actualizar la matriz.
- **Criterio de aceptación:** todo error tiene ubicación y evidencia, y
  todo porcentaje se apoya en páginas verificadas.
- **Evidencia requerida:** registro de errores y matriz actualizada.
- **Estado:** COMPLETADO CON LIMITACIONES. Resultados en la sección 11.
- **Próximo paso:** enviar las consultas y autorizar las pruebas mínimas.

### DOC-006: Estrategia documental del asistente

- **Objetivo:** definir qué fuente usa el asistente en cada caso.
- **Herramientas:** resultados de DOC-005.
- **Concepto de IA:** recuperación aumentada (RAG) y control de respuestas
  sin fundamento.
- **Procedimiento:** comparar tres opciones (solo PDF, Markdown corregido o
  combinación) según fidelidad, costo y mantenimiento.
- **Criterio de aceptación:** estrategia aprobada, con reglas para citar
  fuentes y para informar contenido faltante.
- **Evidencia requerida:** comparación de opciones y decisión registrada.
- **Estado:** COMPLETADO CON LIMITACIONES. Resultados en la sección 12; la
  comparación de opciones está en la sección 10.
- **Próximo paso:** preparar y validar las transcripciones.

## 8. Trazabilidad y capacidades

Los estados normalizados y sus equivalencias con los anteriores están en
[BITACORA_PROYECTO.md](BITACORA_PROYECTO.md). Las secciones 4 a 6 conservan
el texto original.

La validación previa obligatoria está definida en la bitácora, sección
"POLÍTICA DE INICIO DE ACTIVIDADES".

### Referencias cruzadas

| Actividad | Estado normalizado | Resultado | Se relaciona con | Vínculo |
|---|---|---|---|---|
| DOC-001 | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | DOC-002, GIT-001 | Sus límites con imágenes motivaron DOC-002; se publicó en GIT-001 |
| DOC-002 | VALIDACIÓN PARCIAL | SATISFACTORIO CON OBSERVACIONES | DOC-001, GIT-001 | Corrigió un indicio de DOC-001; se publicó en GIT-001 |
| GIT-001 | COMPLETADO | SATISFACTORIO | DOC-001, DOC-002, GIT-002 | Incorporó ambos resultados a `main` con el PR #1 |
| GIT-002 | COMPLETADO | SATISFACTORIO | GIT-001, DOC-REG-001 | Comprobó que la rama incluye el merge de GIT-001 |
| DOC-REG-001 | COMPLETADO | SATISFACTORIO | Todas las anteriores | Normalizó sus registros y estados; PR #2, merge `dccca41` |
| DOC-REG-002 | COMPLETADO | SATISFACTORIO | GIT-001, GIT-002, DOC-REG-001 | Separa estado, aprobación y resultado; convierte la comprobación de GIT-002 en política; PR #3, merge `9aa7d0e` |
| DOC-003 | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | DOC-001, DOC-002, DOC-004 | Audita los Markdown y usa evidencia visual de DOC-002; PR #4, merge `a677320` |
| DOC-004 | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | DOC-001, DOC-002, DOC-003, DOC-005, DOC-006 | Clasifica los hallazgos de DOC-003 por confiabilidad; prepara DOC-005 y DOC-006; PR #5, merge `f8fcb98` |
| DOC-005 | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | DOC-003, DOC-004, DOC-006 | Consolida hallazgos, cobertura y pendientes; PR #6, merge `7ab3c35` |
| DOC-006 | COMPLETADO CON LIMITACIONES | SATISFACTORIO CON OBSERVACIONES | DOC-004, DOC-005 | Define la política documental a partir de la matriz de DOC-005; PR #6, merge `7ab3c35`; ampliada con las transcripciones de las secciones 13 y 14 |

### Herramientas utilizadas

| Herramienta | Uso | Actividades |
|---|---|---|
| Claude Code Cloud | Ejecución, lectura de imágenes y documentación | Todas |
| GitHub | Ramas, commits, Pull Request y merge | GIT-001, GIT-002, DOC-REG-001, DOC-REG-002, DOC-003 a DOC-006 |
| Microsoft 365 MCP | Acceso a los documentos | INT-004, DOC-001, DOC-002, DOC-003, DOC-006 (ampliación) |
| OneDrive | Fuente documental | INT-004, DOC-001, DOC-002, DOC-003, DOC-006 (ampliación) |

### Capacidades comprobadas

- Localizar, listar y leer documentos de OneDrive (INT-004).
- Leer texto por página y por rango (DOC-001).
- Obtener el PDF original en el entorno cloud, con autorización (DOC-002).
- Publicar ramas y crear Pull Requests en GitHub (GIT-001).
- Verificar la sincronización con `main` (GIT-002).
- Distinguir un error del original de uno de conversión (DOC-003).
- Recuperar los enlaces incluidos en un PDF (DOC-003).

### Capacidades parcialmente comprobadas

- Interpretar gráficos, tablas, capturas y fórmulas en imagen: 52 de 131
  páginas (DOC-002 y DOC-003).
- Recuperar fórmulas y tablas de texto: posible, con pérdida de estructura
  (DOC-001).

### Limitaciones

- La lectura textual omite las imágenes sin aviso.
- La búsqueda por nombre del PDF de Matemática no dio resultados.
- Los Markdown se auditaron en su estructura; su fidelidad completa al PDF
  sigue sin medirse. DOC-004 cambió de alcance y no la midió.
- La sincronización con `main` vale solo para el momento en que se comprueba.

### Pruebas futuras

- Pruebas mínimas de ENV-005 y de los sistemas de MAT-009 (sección 10), sin
  autorizar.
- Prueba de las reglas de la sección 12 con agentes, cuando se implementen.
- Acceso documental en producción, incluidos los permisos de un estudiante.

## 9. DOC-003: Resultados de la auditoría y validación cruzada

- **Fecha:** 2026-12-28
- **Alcance:** auditoría estructural de los dos Markdown y ampliación para
  contrastar los 24 hallazgos con los PDF originales.
- **Herramientas:** `read_resource`, búsqueda de patrones, recálculo de
  resultados, `pdftoppm`, `pdfinfo -url` y lectura de imágenes.
- **Conceptos de IA:** segmentación (chunking), grounding, comprensión
  multimodal y análisis del origen de un error.
- **Estado:** COMPLETADO CON LIMITACIONES.
- **Revisión humana:** diagnóstico aprobado por el usuario del proyecto.

### Procedimiento reproducible

1. Leer completos ambos Markdown desde OneDrive.
2. Contar encabezados, tablas, enlaces y problemas; recalcular los resultados
   dudosos.
3. Leer el texto de las páginas del PDF relacionadas con cada hallazgo.
4. Comprobar que el tamaño de las copias de los PDF coincide con OneDrive y su
   SHA-256 con el informado por el conector.
5. Ver como imagen solo las páginas necesarias y clasificar el origen.
6. Borrar las imágenes temporales.

### Clasificación del origen

| Clase | Significado |
|---|---|
| ERROR_CONVERSION | El PDF es correcto; el Markdown lo altera |
| ERROR_ORIGINAL | El problema ya está en el PDF |
| ERROR_EXTRACCION | El dato existe en el PDF, pero no se extrajo |
| PERDIDA_VISUAL | El contenido es una imagen y falta en el Markdown |
| PENDIENTE_VERIFICACION | Falta evidencia |
| SIN_INCONSISTENCIA | El PDF y el Markdown coinciden |

### Cobertura de los hallazgos

| Medida | Cantidad |
|---|---|
| Detectados | 24 |
| Comparados con el PDF, total o parcialmente | 24 |
| Confirmados | 20 |
| Descartados como error de conversión | 3 (MAT-012, MAT-015, ENV-008) |
| Pendientes | 1 (ENV-005) |

### Matriz: Matemática

"Muestra" indica que se confirmó en las páginas citadas, no en todo el
documento. TP significa trabajo práctico. Las páginas son las del PDF.

| ID | Sección y página | Markdown | Contenido verificado y diferencia | Clasificación | Severidad | Recomendación | Estado |
|---|---|---|---|---|---|---|---|
| MAT-001 | Secciones 1.4 y 2.5; 24 y 63 | `1202`, `202` | `120²`, `20²` | ERROR_CONVERSION | CRÍTICO | Reescribir exponentes | Confirmado, muestra |
| MAT-002 | TP 2, problema 22; 68 y 96 | `800−2𝑝` | `800 − 2^p` | ERROR_CONVERSION | CRÍTICO | Corregir Markdown | Confirmado |
| MAT-003 | TP 2, problema 24; 97 | `103.10` | `10^3.10` | ERROR_CONVERSION | CRÍTICO | Corregir Markdown | Confirmado |
| MAT-004 | Sección 1.4 y respuestas del TP 1; 24, 75, 77, 79 y 85 | Cinco valores incorrectos | Los mismos valores | ERROR_ORIGINAL | CRÍTICO | Consultar a los autores | Confirmado |
| MAT-005 | TP 2, problema 23; 68 y 96 | `ln ln` y luego `ln` | Igual; la captura de GeoGebra usa un solo `ln` | ERROR_ORIGINAL | ALTO | Consultar a los autores | Confirmado |
| MAT-006 | Secciones 1.4.1 y 2.3.3; 25, 50 y 51 | Fracciones partidas | Fracciones y raíces bien armadas | ERROR_CONVERSION | ALTO | Transcribir en LaTeX | Confirmado, muestra |
| MAT-007 | TP 1, problemas 5, 7–10 y 15–22; 37–42 | Datos ausentes | 12 tablas y una imagen con tarifas | PERDIDA_VISUAL | ALTO | Transcribir | Confirmado |
| MAT-008 | Secciones 1.3 y 2.2; 21, 45 y 46 | Fórmulas anunciadas y ausentes | Son imágenes | PERDIDA_VISUAL | ALTO | Transcribir o describir | Confirmado, muestra |
| MAT-009 | Sistemas: 60, 62, 99 y 100. Subíndices: 26, 51 y 60 | Sistemas en una línea; subíndices separados | Los sistemas ya están así; los subíndices están bien | ERROR_ORIGINAL (sistemas) y ERROR_CONVERSION (subíndices) | ALTO | Separar ecuaciones; reescribir subíndices | Confirmado |
| MAT-010 | TP 2, problemas 7, 13 y 29; 67, 69, 90 y 92 | Datos contradictorios | Los mismos datos | ERROR_ORIGINAL | ALTO | Consultar a los autores | Confirmado |
| MAT-011 | Títulos; ej. 25, 26, 45 y 47 | Sin jerarquía | Títulos con formato propio | ERROR_CONVERSION | MEDIO | Agregar encabezados | Confirmado, muestra |
| MAT-012 | Trabajos prácticos; 39, 67, 85 y 92 | Números de problema repetidos | La misma numeración | SIN_INCONSISTENCIA | MEDIO | Usar identificadores únicos | Descartado como error |
| MAT-013 | 23, 36 y 47 | Texto como tabla y tablas como texto | Párrafo junto a una imagen; tablas correctas | ERROR_CONVERSION | MEDIO | Rehacer | Confirmado |
| MAT-014 | Consignas de los TP; 34 y 64 | "Tené presente que:" sin continuación | Sigue una cita de Pierre Levy, en imagen | PERDIDA_VISUAL | BAJO (antes MEDIO) | Transcribir la cita | Confirmado |
| MAT-015 | Encabezados y pies; ej. 23 y 25 | Repetidos | También están en el PDF | SIN_INCONSISTENCIA | BAJO | Quitarlos al segmentar | Descartado como error |

**Evidencia de MAT-004.** No corregir sin consultar a los autores.

| Página | Dice el texto | Evidencia en contra |
|---|---|---|
| 24 | `3∙10⁻¹⁴` = 0,00000000000014 | El decimal no corresponde a `3∙10⁻¹⁴` |
| 75 | Exponente `−0.0002803q` | El gráfico muestra `−0.0028039353x` |
| 77 | `1800000∙0.95ᵗt` | La tabla empieza en 180000 y da 139280.57 en el año 5 |
| 79 | `120³` | El gráfico muestra `−0.05q²` |
| 85 | 17966 abonados con 8 aumentos | Según el enunciado: 20000 − 339 × 8 = 17288 |

### Matriz: Entorno Virtual

| ID | Sección y página | Markdown | Contenido verificado y diferencia | Clasificación | Severidad | Recomendación | Estado |
|---|---|---|---|---|---|---|---|
| ENV-001 | Netiqueta; 4 | Lista ausente | Diez reglas en imagen | PERDIDA_VISUAL | ALTO | Transcribir | Confirmado (DOC-002) |
| ENV-002 | Perfil; 3 | Lista ausente | Seis características en imagen | PERDIDA_VISUAL | ALTO | Transcribir | Confirmado (DOC-002) |
| ENV-003 | Cursar una materia; 6 | Esquema ausente | Tres pasos por sistema | PERDIDA_VISUAL | MEDIO | Transcribir | Confirmado (DOC-002) |
| ENV-004 | Meet y Zoom; 29 | Tabla partida | Tabla completa | ERROR_CONVERSION | ALTO | Rehacer | Confirmado (DOC-002) |
| ENV-005 | Capturas y ejemplos; faltan ver 27 y 28, entre otras | Imágenes ausentes | Vistas solo en parte | PENDIENTE_VERIFICACION | MEDIO | Revisar después | Pendiente |
| ENV-006 | "Ver Video"; 13–31 | 10 menciones sin enlace | El PDF contiene los 10 enlaces | ERROR_EXTRACCION | MEDIO | Recuperarlos | Confirmado; enlaces sin probar |
| ENV-007 | Títulos y rótulos; ej. 7, 10 y 15 | Sin jerarquía; letras sueltas | Títulos con formato; letras dentro de las capturas | ERROR_CONVERSION | MEDIO | Agregar encabezados y limpiar | Confirmado, muestra |
| ENV-008 | Excepción para ingresantes; 6 y 7 | Separada de la regla | Igual en el PDF | SIN_INCONSISTENCIA | ALTO, por riesgo al segmentar | Mantenerlas juntas | Descartado como error |
| ENV-009 | Clases grabadas; 19 y 31 | "Podrán" y "quedan" | La misma contradicción | ERROR_ORIGINAL | ALTO | Consultar a la carrera | Confirmado |

### Observaciones sin identificador

- Matemática, página 41, problema 19: el enunciado dice "miles de millones de
  dólares" y la tabla, "millones de U$S". Consultar a los autores.
- Entorno Virtual: una captura incluye datos de acceso a una reunión. No
  transcribirlos a la base de conocimiento.

### Estrategia de segmentación propuesta (sin implementar)

Hoy no es posible segmentar automáticamente por encabezados.

- **Teoría:** un fragmento por subsección, con definiciones y ejemplos.
- **Ejercicios:** un fragmento por problema, con sus apartados, tablas e
  identificador único, por ejemplo `TP2-P22`.
- **Respuestas:** separadas de las consignas y vinculadas por identificador.
- **Procedimientos:** pasos, excepciones y contactos siempre juntos.
- **Datos de cada fragmento:** documento, unidad o eje, sección, página, tipo
  y aviso de imagen faltante.

### Recomendaciones e impacto en los agentes

1. Corregir MAT-001 a MAT-003: hoy el Tutor de Matemática calcularía con
   fórmulas equivocadas.
2. Consultar a los autores por MAT-004, MAT-005, MAT-010 y la página 21;
   mientras tanto, avisar que esos pasajes están en revisión.
3. Transcribir MAT-007, ENV-001 y ENV-002: sin esos datos no se pueden
   responder 13 problemas ni las reglas de netiqueta.
4. Consultar a la carrera por ENV-009, para no prometer grabaciones.
5. Rehacer fórmulas, tablas, enlaces y encabezados antes de segmentar.
6. Si falta una fórmula, tabla o imagen, el agente debe avisarlo.
7. No resolver los problemas 16 a 24 del TP 1: el cuadernillo los reserva
   para discutir en clase.

### Limitaciones

- No es la comparación completa entre PDF y Markdown (DOC-004).
- Los hallazgos marcados como muestra no se comprobaron en todo el documento.
- No se verificó la vigencia de enlaces, correos ni límites de Meet y Zoom.

## 10. DOC-004: Evaluación de confiabilidad documental

Esta evaluación reutiliza las evidencias de DOC-003 y no constituye una nueva
auditoría de los cuadernillos.

- **Fecha:** 2026-12-28
- **Evidencias reutilizadas:** secciones 5 (DOC-001), 6 (DOC-002) y 9
  (DOC-003). No se consultaron los cuadernillos ni se cambiaron
  clasificaciones o severidades.
- **Estado:** COMPLETADO CON LIMITACIONES.
- **Revisión humana:** evaluación aprobada por el usuario del proyecto.

### Categorías

| Categoría | Significado | Matemática | Entorno Virtual | Total |
|---|---|---|---|---|
| APTO | Hay evidencia suficiente para usarlo | 2 | 1 | 3 |
| APTO_CON_VERIFICACION | Se usa solo después de consultar el PDF | 9 | 6 | 15 |
| BLOQUEADO | Tiene inconsistencias que impiden usarlo | 3 | 1 | 4 |
| PENDIENTE | Falta evidencia para decidir | 1 | 1 | 2 |

- La categoría vale solo para el contenido y las páginas citadas.
- **Contenido sin hallazgos:** no está verificado. Se trata por defecto como
  APTO_CON_VERIFICACION.
- **Consultar el PDF significa verlo como imagen.** La lectura de texto omite
  imágenes y pierde la estructura de las fórmulas (DOC-001).

### Matriz de confiabilidad

Las páginas son las del PDF. TP significa trabajo práctico. El detalle y la
evidencia de cada hallazgo están en la sección 9.

#### Matemática

| ID | Sección | Páginas | Clasificación DOC-003 | Severidad | Riesgo | Categoría | Comportamiento recomendado | Estado |
|---|---|---|---|---|---|---|---|---|
| MAT-001 | 1.4 y 2.5 | 24, 63 | ERROR_CONVERSION | CRÍTICO | Leer `120²` como 1202 | APTO_CON_VERIFICACION | No calcular con exponentes del Markdown | Confirmado, muestra |
| MAT-002 | TP 2, problema 22 | 68, 96 | ERROR_CONVERSION | CRÍTICO | Tratar una exponencial como lineal | APTO_CON_VERIFICACION | Usar `800 − 2^p` | Confirmado |
| MAT-003 | TP 2, problema 24 | 97 | ERROR_CONVERSION | CRÍTICO | Resultado falso | APTO_CON_VERIFICACION | Usar `10^3.10` | Confirmado |
| MAT-004 | 1.4 y respuestas del TP 1 | 24, 75, 77, 79, 85 | ERROR_ORIGINAL | CRÍTICO | Validar valores erróneos | BLOQUEADO | No usar esos cinco valores; avisar | Confirmado |
| MAT-005 | TP 2, problema 23 | 68, 96 | ERROR_ORIGINAL | ALTO | Resolver otra función | BLOQUEADO | No elegir entre `ln ln` y `ln` | Confirmado |
| MAT-006 | 1.4.1 y 2.3.3 | 25, 50, 51 | ERROR_CONVERSION | ALTO | Reconstruir mal una fórmula | APTO_CON_VERIFICACION | Usar la fórmula vista en el PDF | Confirmado, muestra |
| MAT-007 | TP 1, problemas 5, 7–10 y 15–22 | 37–42 | PERDIDA_VISUAL | ALTO | Inventar datos | APTO_CON_VERIFICACION | No calcular sin la tabla | Confirmado |
| MAT-008 | 1.3 y 2.2 | 21, 45, 46 | PERDIDA_VISUAL | ALTO | Inventar fórmulas o gráficos | APTO_CON_VERIFICACION, salvo los rótulos de la página 21 | Avisar que falta el elemento | Confirmado, muestra |
| MAT-009 | Sistemas | 60, 62, 99, 100 | ERROR_ORIGINAL | ALTO | Separar mal las ecuaciones | PENDIENTE | Confirmar el sistema con el estudiante | Confirmado |
| MAT-009 | Subíndices | 26, 51, 60 | ERROR_CONVERSION | ALTO | Confundir variables | APTO_CON_VERIFICACION | Usar la notación del PDF | Confirmado |
| MAT-010 | TP 2, problemas 7, 13 y 29 | 67, 69, 90, 92 | ERROR_ORIGINAL | ALTO | Dar por correcto un dato contradictorio | BLOQUEADO | Explicar el método, sin resultado final | Confirmado |
| MAT-011 | Títulos | Ej. 25, 26, 45, 47 | ERROR_CONVERSION | MEDIO | Citar mal la sección | APTO_CON_VERIFICACION | Confirmar sección y página | Confirmado, muestra |
| MAT-012 | Numeración de los TP | 39, 67, 85, 92 | SIN_INCONSISTENCIA | MEDIO | Responder otro problema | APTO | Pedir siempre TP y número | Descartado como error |
| MAT-013 | Tablas y párrafos | 23, 36, 47 | ERROR_CONVERSION | MEDIO | Leer mal una tabla | APTO_CON_VERIFICACION | Usar la tabla del PDF | Confirmado |
| MAT-014 | Consignas de los TP | 34, 64 | PERDIDA_VISUAL | BAJO | Consigna incompleta | APTO_CON_VERIFICACION | No completar la cita | Confirmado |
| MAT-015 | Encabezados y pies | Ej. 23, 25 | SIN_INCONSISTENCIA | BAJO | Ruido al buscar | APTO | Excluir al segmentar | Descartado como error |

MAT-009 tiene dos partes; en el conteo figura con la más restrictiva.

#### Entorno Virtual

| ID | Sección | Páginas | Clasificación DOC-003 | Severidad | Riesgo | Categoría | Comportamiento recomendado | Estado |
|---|---|---|---|---|---|---|---|---|
| ENV-001 | Netiqueta | 4 | PERDIDA_VISUAL | ALTO | Inventar reglas | APTO_CON_VERIFICACION | Usar solo las diez del PDF | Confirmado (DOC-002) |
| ENV-002 | Perfil del estudiante | 3 | PERDIDA_VISUAL | ALTO | Inventar características | APTO_CON_VERIFICACION | Usar solo las seis del PDF | Confirmado (DOC-002) |
| ENV-003 | Cursar una materia | 6 | PERDIDA_VISUAL | MEDIO | Omitir pasos | APTO_CON_VERIFICACION | Dar los tres pasos de cada sistema | Confirmado (DOC-002) |
| ENV-004 | Meet y Zoom | 29 | ERROR_CONVERSION | ALTO | Cruzar datos entre plataformas | APTO_CON_VERIFICACION | Usar la tabla del PDF; avisar que los límites pueden cambiar | Confirmado (DOC-002) |
| ENV-005 | Capturas y ejemplos | 27, 28 y otras | PENDIENTE_VERIFICACION | MEDIO | Describir algo no visto | PENDIENTE | Avisar que la imagen no fue revisada | Pendiente |
| ENV-006 | "Ver Video" | 13–31 | ERROR_EXTRACCION | MEDIO | Inventar un enlace | APTO_CON_VERIFICACION | Dar solo enlaces extraídos y probados | Confirmado, sin probar |
| ENV-007 | Títulos y rótulos | Ej. 7, 10, 15 | ERROR_CONVERSION | MEDIO | Citar letras sin sentido | APTO_CON_VERIFICACION | No usar A–D sin la captura | Confirmado, muestra |
| ENV-008 | Excepción para ingresantes | 6, 7 | SIN_INCONSISTENCIA | ALTO | Dar la regla sin su excepción | APTO | Presentarlas siempre juntas | Descartado como error |
| ENV-009 | Clases grabadas | 19, 31 | ERROR_ORIGINAL | ALTO | Prometer una grabación | BLOQUEADO | No afirmarlo; derivar a la carrera | Confirmado |

### Contenidos bloqueados

| Contenido | Quién lo desbloquea |
|---|---|
| MAT-004, MAT-005 y MAT-010 | Autores del cuadernillo |
| Rótulos del gráfico de `y = a^x`, página 21 (DOC-002) | Autores del cuadernillo |
| Unidades del problema 19 del TP 1, página 41 (observación de DOC-003) | Autores del cuadernillo |
| ENV-009 | La carrera |

Los datos de acceso a una reunión que muestra una captura de Entorno Virtual
quedan excluidos siempre.

### Riesgos

La probabilidad es un juicio cualitativo basado en DOC-003, no una medición.

| Riesgo | Agente | Probabilidad | Impacto | Mitigación |
|---|---|---|---|---|
| Fórmulas incorrectas | Matemática | Alta | Alto | Transcripción validada; no calcular desde el Markdown |
| Ejercicios ambiguos | Matemática | Media | Alto | Bloquear e informar la contradicción |
| Pérdida de datos visuales | Matemática | Alta | Alto | Transcribir las tablas; no completar datos |
| Pérdida de contenido visual | Entorno Virtual | Alta | Medio | Transcribir ENV-001 a ENV-003 |
| Procedimientos incompletos | Entorno Virtual | Media | Alto | Pasos, excepciones y contactos juntos |
| Información institucional sin confirmar | Entorno Virtual | Media | Alto | Derivar a la carrera |
| Recuperar un fragmento equivocado | Matemática | Alta | Medio | Identificadores como `TP2-P22` |
| Recuperar un fragmento equivocado | Entorno Virtual | Media | Medio | Encabezados y metadatos |
| Respuestas sin evidencia documental | Ambos | Media | Alto | Cita obligatoria |

### Reglas propuestas para los agentes (sin implementar)

**Ambos agentes**

1. Citar documento, sección y página del PDF.
2. Si falta una fórmula, tabla o imagen, avisarlo y no completarla.
3. Separar lo que dice el cuadernillo de la explicación propia.
4. No presentar como verificado un contenido bloqueado o pendiente.

**Tutor de Matemática**

1. No calcular con fórmulas del Markdown sin verificar.
2. Pedir trabajo práctico y número de problema antes de responder.
3. Informar los errores del original como "observación del cuadernillo, en
   consulta con los autores", sin corregirlos. Usar esa frase recién cuando
   la consulta se haya enviado.
4. En contenido bloqueado, enseñar el método con un ejemplo propio e
   identificado como tal.
5. No resolver los problemas 16 a 24 del TP 1, reservados para la clase.

**Orientador del Entorno Virtual**

1. Dar la regla general junto con la excepción para ingresantes.
2. No afirmar que las clases quedan grabadas.
3. No presentar como vigentes los enlaces, correos ni límites de Meet y Zoom.
4. No mencionar los rótulos A–D sin la captura.
5. No difundir datos de acceso a reuniones.

### Estrategia documental propuesta para DOC-006

1. Buscar en el Markdown y comprobar la categoría del contenido.
2. **APTO:** responder y citar.
3. **APTO_CON_VERIFICACION:** usar una transcripción validada por una persona.
   Si no existe, indicar la página del PDF y no dar el dato como cierto.
4. **BLOQUEADO:** informar el problema, sin dar un resultado.
5. **PENDIENTE:** declarar la incertidumbre y pedir la información que falta.

| Opción | Ventaja | Desventaja |
|---|---|---|
| Solo PDF | Es la fuente de referencia | Requiere lectura visual en cada consulta |
| Solo Markdown corregido | Búsqueda simple | Exige corregir y validar todo |
| Híbrida con transcripciones validadas (recomendada) | Corrige solo lo necesario | Hay que mantener las categorías al día |

Falta decidir quién valida las transcripciones y dónde se guardan.

### Brechas de información

Pruebas propuestas, no ejecutadas ni autorizadas.

| Hallazgo | Evidencia faltante | Riesgo de no verificar | Prueba mínima |
|---|---|---|---|
| ENV-005 | Páginas 27, 28 y otras no enumeradas | Orientación incompleta | Ubicar las 10 menciones a imágenes y ver solo las páginas no revisadas |
| MAT-009, sistemas | Si las ecuaciones se separan sin ambigüedad | Resolver otro sistema | Revisar las páginas 60, 62, 99 y 100 |

### Preparación de DOC-005

La información disponible alcanza para consolidar inventario, estados,
cobertura, riesgos, evidencias y pendientes sin repetir auditorías. No permite
calcular un porcentaje de fidelidad.

### Limitaciones

- No se midió la fidelidad completa entre PDF y Markdown.
- Las categorías se apoyan en evidencia previa, no en verificaciones nuevas.
- Las reglas no se probaron con ningún agente.

## 11. DOC-005: Consolidación de hallazgos y cobertura

- **Fecha:** 2026-12-28
- **Evidencias reutilizadas:** secciones 3, 6, 9 y 10. No se consultaron los
  cuadernillos ni se cambiaron clasificaciones.
- **Estado:** COMPLETADO CON LIMITACIONES.
- **Revisión humana:** resultados aprobados por el usuario del proyecto.

### Totales

| Severidad | APTO | APTO_CON_VERIFICACION | BLOQUEADO | PENDIENTE | Total |
|---|---|---|---|---|---|
| CRÍTICO | 0 | 3 | 1 | 0 | 4 |
| ALTO | 1 | 6 | 3 | 1 | 11 |
| MEDIO | 1 | 5 | 0 | 1 | 7 |
| BAJO | 1 | 1 | 0 | 0 | 2 |
| **Total** | 3 | 15 | 4 | 2 | 24 |

Se comprobó que los 24 identificadores son únicos y que los totales coinciden
con las secciones 9 y 10. MAT-009 ocupa dos filas, pero cuenta una sola vez,
con su categoría más restrictiva.

### Matriz consolidada

Las páginas son las del PDF. En la columna "Evidencia", "Muestra" significa
confirmado solo en las páginas citadas; "Completa", comprobado en todas las
páginas indicadas para ese hallazgo. El detalle está en la sección 9.

#### Matemática: `Cuadernillo_2027 LAyGD.pdf`

| ID | Sección | Páginas | Tipo | Severidad | Confiabilidad | Evidencia | Estado | Acción pendiente |
|---|---|---|---|---|---|---|---|---|
| MAT-001 | 1.4 y 2.5 | 24, 63 | ERROR_CONVERSION | CRÍTICO | APTO_CON_VERIFICACION | Muestra | Confirmado | Transcripto y validado, muestra (sección 14) |
| MAT-002 | TP 2, problema 22 | 68, 96 | ERROR_CONVERSION | CRÍTICO | APTO_CON_VERIFICACION | Completa | Confirmado | Transcripto y validado (sección 14) |
| MAT-003 | TP 2, problema 24 | 97 | ERROR_CONVERSION | CRÍTICO | APTO_CON_VERIFICACION | Completa | Confirmado | Transcripto y validado (sección 14) |
| MAT-004 | 1.4 y respuestas del TP 1 | 24, 75, 77, 79, 85 | ERROR_ORIGINAL | CRÍTICO | BLOQUEADO | Gráficos, tablas y recálculo | Confirmado | Consultar a los autores |
| MAT-005 | TP 2, problema 23 | 68, 96 | ERROR_ORIGINAL | ALTO | BLOQUEADO | Completa | Confirmado | Consultar a los autores |
| MAT-006 | 1.4.1 y 2.3.3 | 25, 50, 51 | ERROR_CONVERSION | ALTO | APTO_CON_VERIFICACION | Muestra | Confirmado | Transcripto y validado, muestra (sección 14) |
| MAT-007 | TP 1, problemas 5, 7–10 y 15–22 | 37–42 | PERDIDA_VISUAL | ALTO | APTO_CON_VERIFICACION | Completa | Confirmado | Transcripto y validado (sección 14) |
| MAT-008 | 1.3 y 2.2 | 21, 45, 46 | PERDIDA_VISUAL | ALTO | APTO_CON_VERIFICACION, salvo los rótulos de la página 21 | Muestra | Confirmado | Transcribir; consultar la página 21 |
| MAT-009 | Sistemas | 60, 62, 99, 100 | ERROR_ORIGINAL | ALTO | PENDIENTE | No consta si se separan sin ambigüedad | Confirmado | Prueba mínima |
| MAT-009 | Subíndices | 26, 51, 60 | ERROR_CONVERSION | ALTO | APTO_CON_VERIFICACION | Completa | Confirmado | Transcribir |
| MAT-010 | TP 2, problemas 7, 13 y 29 | 67, 69, 90, 92 | ERROR_ORIGINAL | ALTO | BLOQUEADO | Completa | Confirmado | Consultar a los autores |
| MAT-011 | Títulos | Ej. 25, 26, 45, 47 | ERROR_CONVERSION | MEDIO | APTO_CON_VERIFICACION | Muestra | Confirmado | Agregar jerarquía |
| MAT-012 | Numeración de los TP | 39, 67, 85, 92 | SIN_INCONSISTENCIA | MEDIO | APTO | Completa | Descartado como error | Usar ID únicos |
| MAT-013 | Tablas y párrafos | 23, 36, 47 | ERROR_CONVERSION | MEDIO | APTO_CON_VERIFICACION | Completa | Confirmado | Rehacer tablas |
| MAT-014 | Consignas de los TP | 34, 64 | PERDIDA_VISUAL | BAJO | APTO_CON_VERIFICACION | Completa | Confirmado | Transcribir la cita |
| MAT-015 | Encabezados y pies | Ej. 23, 25 | SIN_INCONSISTENCIA | BAJO | APTO | Completa | Descartado como error | Quitar al segmentar |

#### Entorno Virtual: `Herramientas del Entorno Virtual (LAyGD 2027).pdf`

| ID | Sección | Páginas | Tipo | Severidad | Confiabilidad | Evidencia | Estado | Acción pendiente |
|---|---|---|---|---|---|---|---|---|
| ENV-001 | Netiqueta | 4 | PERDIDA_VISUAL | ALTO | APTO_CON_VERIFICACION | DOC-002 | Confirmado | Transcripto y validado (sección 13) |
| ENV-002 | Perfil del estudiante | 3 | PERDIDA_VISUAL | ALTO | APTO_CON_VERIFICACION | DOC-002 | Confirmado | Transcripto y validado (sección 13) |
| ENV-003 | Cursar una materia | 6 | PERDIDA_VISUAL | MEDIO | APTO_CON_VERIFICACION | DOC-002 | Confirmado | Transcripto y validado (sección 13) |
| ENV-004 | Meet y Zoom | 29 | ERROR_CONVERSION | ALTO | APTO_CON_VERIFICACION | DOC-002 | Confirmado | Transcripto y validado (sección 13) |
| ENV-005 | Capturas y ejemplos | 27, 28 y otras | PENDIENTE_VERIFICACION | MEDIO | PENDIENTE | Parcial | Pendiente | Prueba mínima |
| ENV-006 | "Ver Video" | 13–31 | ERROR_EXTRACCION | MEDIO | APTO_CON_VERIFICACION | Enlaces del PDF, sin probar | Confirmado | Extraer y probar |
| ENV-007 | Títulos y rótulos | Ej. 7, 10, 15 | ERROR_CONVERSION | MEDIO | APTO_CON_VERIFICACION | Muestra | Confirmado | Agregar jerarquía |
| ENV-008 | Excepción para ingresantes | 6, 7 | SIN_INCONSISTENCIA | ALTO | APTO | Completa | Descartado como error | Mantener unida a la regla |
| ENV-009 | Clases grabadas | 19, 31 | ERROR_ORIGINAL | ALTO | BLOQUEADO | Completa | Confirmado | Consultar a la carrera |

### Cobertura

| Medida | Matemática | Entorno Virtual | Total |
|---|---|---|---|
| Páginas del PDF | 100 | 31 | 131 |
| Texto leído | 63 (63 %) | 31 (100 %) | 94 (72 %) |
| Vistas como imagen | 39 (39 %) | 13 (42 %) | 52 (40 %) |
| Sin consultar | 37 | 0 | 37 |

- **Verificado:** solo lo que describe cada hallazgo, en sus páginas.
- **No auditado contra el PDF:** todo lo demás, aunque el Markdown se haya
  leído completo. Leer una página no equivale a verificarla.
- **Fidelidad total de la conversión:** no se midió.

### Confirmaciones externas

Los borradores de las consultas están preparados fuera del repositorio. No
consta que se hayan enviado.

| Destinatario | Temas |
|---|---|
| Autores del cuadernillo | MAT-004, MAT-005, MAT-010, rótulos de la página 21, unidades del problema 19 del TP 1 y las observaciones menores de la sección 14 |
| La carrera | ENV-009 |

### Riesgos pendientes

Se suman a los de la sección 10.

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Usar contenido no auditado como verificado | Alta | Alto | Categoría por defecto APTO_CON_VERIFICACION |
| Leer las copias de los cuadernillos que están en GitHub | Media | Alto | Limitar las rutas y decidir si se retiran |
| Modificar OneDrive por error | Baja | Alto | Habilitar solo herramientas de lectura |
| Demora en las respuestas externas | Media | Medio | Mantener el bloqueo y avanzar con el resto |
| Fallo o falta de permisos del conector en producción | Sin evidencia | Alto | Prueba específica antes de publicar |

## 12. DOC-006: Política documental del MVP

- **Fecha:** 2026-12-28
- **Conceptos de IA:** recuperación aumentada (RAG), grounding, segmentación y
  mínimo privilegio en las herramientas de un agente.
- **Estado:** COMPLETADO CON LIMITACIONES. Política aprobada, sin implementar
  ni probar con agentes.
- **Destino previsto:** `CLAUDE.md` y los agentes, con otra autorización.

**Decisión:** estrategia híbrida. El Markdown sirve para buscar, el PDF es la
referencia y una transcripción validada por una persona cubre lo que el
Markdown perdió. Evita depender de la lectura visual del PDF en cada respuesta.

### A. Fuentes

| Fuente | Función |
|---|---|
| OneDrive | Fuente documental oficial |
| PDF | Referencia original; prevalece ante cualquier diferencia |
| Markdown | Representación textual para localizar contenido |
| Transcripción validada | Fórmulas, tablas e imágenes revisadas por el usuario del proyecto y guardadas por él en OneDrive, en un archivo separado |
| GitHub | Código, configuración y documentación; no es fuente de respuestas |

### B. Recuperación

1. Identificar el tema. Si es un ejercicio, pedir trabajo práctico y número.
2. Localizar el contenido en el Markdown.
3. Buscar su categoría en la sección 11. Sin hallazgos, tratarlo como
   APTO_CON_VERIFICACION.
4. Actuar según la categoría.
5. Citar la fuente y separar lo que dice el cuadernillo de la explicación
   propia.

| Categoría | Qué hace el agente |
|---|---|
| APTO | Responde y cita |
| APTO_CON_VERIFICACION | Usa la transcripción validada o el PDF. Si no puede, indica la página y aclara que no verificó el dato |
| BLOQUEADO | Informa el problema, sin dar un resultado |
| PENDIENTE | Declara la incertidumbre y pide la información que falta |

**Formato de cita:** `Cuadernillo de Matemática 2027, sección 1.4, p. 24 del
PDF`. En Entorno Virtual se indican la página del PDF y la impresa, que es dos
menos.

### C. Tutor de Matemática

| Tema | Regla |
|---|---|
| Fórmulas | No calcular con expresiones del Markdown sin verificar |
| Ejercicios | Pedir trabajo práctico y número; no resolver los problemas 16 a 24 del TP 1, reservados para la clase |
| Gráficos | Describir solo los transcriptos o vistos; si faltan, avisar |
| Errores documentados | Informarlos como observación del cuadernillo, sin corregirlos |
| Contenido bloqueado | Enseñar el método con un ejemplo propio e identificado, sin dar el resultado del ejercicio |
| Explicaciones pedagógicas | Guiar por pasos y aclarar qué es explicación complementaria |
| Referencias | Citar sección y página en cada respuesta basada en el cuadernillo |

### D. Orientador del Entorno Virtual

| Tema | Regla |
|---|---|
| Procedimientos | Dar todos los pasos, con la regla general y la excepción para ingresantes |
| Capturas de pantalla | No mencionar los rótulos A–D ni describir imágenes no revisadas |
| Información institucional | Responder solo con fuente; si falta, derivar a la carrera |
| Enlaces | Dar solo los extraídos del PDF y probados |
| Actividades | Explicar cómo funciona la herramienta; fechas y criterios los define cada docente |
| Contenido no confirmado | No afirmar que las clases quedan grabadas ni que los límites de Meet y Zoom siguen vigentes |

### E. Seguridad documental

1. Acceso de solo lectura por defecto, sin modificar originales.
2. Limitar las herramientas de cada agente a las de lectura. El conector
   también tiene permisos de escritura (INT-004); una instrucción no alcanza.
3. No inventar contenido institucional ni presentar errores como válidos.
4. Registrar en cada respuesta las fuentes usadas.
5. No decir que algo está en consulta con los autores hasta que la consulta se
   haya enviado.
6. No difundir datos de acceso a reuniones.

### F. Limitaciones

- Cuatro hallazgos bloqueados, dos pendientes y 37 páginas del PDF de
  Matemática sin consultar.
- Dependencia del conector MCP. Si falla, el agente lo avisa y no responde de
  memoria como si citara el cuadernillo.
- La lectura de texto omite imágenes sin aviso y pierde la estructura de las
  fórmulas. La lectura visual requirió una copia temporal del PDF.
- Falta validar el acceso documental en producción.
- Solo hay transcripciones validadas de ENV-001 a ENV-004 (sección 13) y de
  MAT-001, MAT-002, MAT-003, MAT-006 y MAT-007 (sección 14).

### G. Segmentación inicial (chunking), sin implementar

| Tipo | Un fragmento contiene | Ejemplo de ID |
|---|---|---|
| Teoría | Una subsección, con definiciones y ejemplos | `MAT-U1-1.4` |
| Ejercicio | Un problema completo, con apartados y tablas | `TP2-P22` |
| Respuesta | La solución, vinculada a su ejercicio | `TP2-P22-R` |
| Procedimiento | Pasos, excepciones y contactos juntos | `ENV-E3-TAREA` |

**Metadatos:** documento, unidad o eje, tema, sección, página, tipo, categoría,
hallazgos asociados y aviso de imagen faltante. Los ID son ejemplos; los
definitivos se fijan al implementar.

### Recomendaciones para el MVP

1. Empezar por el Orientador del Entorno Virtual: tiene un solo hallazgo
   bloqueado y ENV-001 a ENV-004 ya se leyeron como imagen.
2. Transcribir primero ENV-001 a ENV-004 (hecho, sección 13) y, después,
   MAT-001, MAT-002, MAT-003 y MAT-007 (hecho, sección 14).
3. Enviar las consultas a los autores y a la carrera.
4. Preparar preguntas de prueba en `04_evaluaciones/`, con casos aptos,
   bloqueados y sin respuesta en el cuadernillo.

## 13. Ampliación de DOC-006: Transcripciones validadas

- **Fecha:** 2026-12-28
- **Objetivo:** incorporar una fuente complementaria con el contenido que el
  Markdown de Entorno Virtual perdió.
- **Fuente incorporada:** `transcripciones_validadas_entorno_virtual_LAyGD_2027.md`
- **Ubicación:** OneDrive,
  `Asistente-ingreso-unsl/02_conocimiento/entorno_virtual/`.
- **Conceptos de IA:** comprensión multimodal, grounding y validación humana.
- **Revisión humana:** texto validado por el usuario del proyecto.

### Procedimiento reproducible

1. Ver como imagen las páginas 3, 4, 6 y 29 del PDF, en la misma copia
   temporal usada en DOC-003, comprobada por tamaño y SHA-256.
2. Transcribir de forma literal, con la ortografía y la puntuación originales.
3. Obtener la validación del usuario y crear el archivo fuera del repositorio.
4. El usuario lo sube a OneDrive.
5. Listar la carpeta y leer el archivo en modo de solo lectura.
6. Borrar las imágenes temporales.

### Comprobación en OneDrive

| Control | Resultado |
|---|---|
| Archivo en la carpeta prevista | Cumplido; 6.979 bytes, igual que el validado |
| Contiene ENV-001 a ENV-004 | Cumplido |
| Cuadernillos originales en su lugar | Cumplido; PDF y Markdown conservan su tamaño |

### Contenido, observaciones y limitaciones

| ID | Página del PDF | Contenido | Observaciones y limitaciones |
|---|---|---|---|
| ENV-001 | 4 | Diez reglas de netiqueta | La primera oración de la regla 6 está incompleta en el original; no completarla |
| ENV-002 | 3 | Seis características y nube de palabras | Las palabras dudosas en DOC-002 se leyeron al ampliar la imagen |
| ENV-003 | 6 | Tres pasos en SIU Guaraní y tres en Aulas Virtuales | Puede variar en cada cuatrimestre, según el cuadernillo; usar siempre con la excepción para ingresantes de la página 7 (ENV-008) |
| ENV-004 | 29 | Tabla de Meet y Zoom | No se verificó que los límites sigan vigentes |

- **Ortografía:** se conservan los errores del original, como "se" por "sé" y
  "has" por "haz".
- **Créditos:** las infografías de ENV-001 y ENV-002 indican autoría de Mg.
  Paola Allendes (Centro de Informática Educativa, UNSL) y licencia Creative
  Commons BY-NC-SA. El agente debe conservar la atribución al reproducirlas.
- **Relación con ENV-009:** según la tabla, las versiones gratuitas de Meet y
  Zoom no permiten grabar, salvo en Zoom sin invitados. Refuerza la necesidad
  de consultar a la carrera; ENV-009 sigue BLOQUEADO.
- **Control del texto:** ENV-004 se comparó con el texto extraído del PDF. ENV-001
  a ENV-003 son imágenes y dependen de la validación humana.

### Uso por parte del agente

- El archivo complementa al PDF y no lo reemplaza. Ante cualquier diferencia,
  vale el PDF.
- La categoría sigue siendo APTO_CON_VERIFICACION: la verificación se cumple
  consultando esta transcripción.
- Citar la página del PDF, no el archivo de transcripciones.
- Las notas para el agente no son contenido del cuadernillo.

## 14. Segunda ampliación de DOC-006: Transcripciones de Matemática

- **Fecha:** 2026-12-28
- **Objetivo:** incorporar una fuente complementaria con las fórmulas y tablas
  que el Markdown de Matemática perdió o convirtió mal.
- **Fuente incorporada:** `transcripciones_validadas_matematica_LAyGD_2027.md`
- **Ubicación:** OneDrive, `Asistente-ingreso-unsl/02_conocimiento/matematica/`.
- **Conceptos de IA:** comprensión multimodal, grounding y validación humana.
- **Revisión humana:** texto validado por el usuario del proyecto.

### Procedimiento

Se siguió el de la sección 13, con las páginas 24, 25, 37 a 42, 50, 51, 63, 68,
96 y 97 del PDF. La copia temporal coincide en tamaño con el PDF de OneDrive.

El archivo tuvo dos versiones. La primera (6.445 bytes) contenía MAT-001,
MAT-002, MAT-003 y MAT-007. La segunda sumó MAT-006 y la reemplazó, sin cambiar
las transcripciones anteriores.

### Comprobación en OneDrive

| Control | Resultado |
|---|---|
| Archivo en la carpeta prevista | Cumplido; 9.079 bytes, igual que la segunda versión creada |
| Contiene MAT-001, MAT-002, MAT-003, MAT-006 y MAT-007 | Cumplido |
| Una sola versión en la carpeta | Cumplido |
| Cuadernillos originales en su lugar | Cumplido; PDF de 5.748.090 bytes y Markdown de 154.667 |

### Contenido y control de los datos

| ID | Páginas del PDF | Contenido | Control además de la lectura visual |
|---|---|---|---|
| MAT-001 | 24 y 63 | Exponentes de las secciones 1.4 y 2.5 | Cálculos rehechos; coinciden |
| MAT-002 | 68 y 96 | TP 2, problema 22, enunciado y respuesta | Cálculos rehechos; coinciden |
| MAT-003 | 68, 96 y 97 | TP 2, problema 24, enunciado y respuesta | Cálculos rehechos; coinciden |
| MAT-006 | 25, 50 y 51 | Expresión, vértice y raíces de la función cuadrática; problema de las hectáreas | Las dos soluciones cumplen la ecuación |
| MAT-007 | 37 a 42 | TP 1: imagen de tarifas y 12 tablas | Problemas 5, 7, 8 y 10: coherentes con las respuestas del cuadernillo. Problemas 9 y 15: siguen un patrón regular. Problemas 16 a 22: solo la validación del usuario |

### Observaciones del original, sin corregir

- **TP 1, problema 19:** el enunciado dice "miles de millones de dólares" y la
  tabla, "millones de U$S". Ya estaba entre las consultas a los autores.
- **Observaciones menores nuevas,** que no cambian los resultados:
  1. TP 1, problema 15: la tabla usa kilogramos y las preguntas, "productos".
  2. TP 2, problema 22: el precio está en dólares y la respuesta dice "$ 9.53".
  3. TP 2, problema 24: la respuesta a llama "ecuación de demanda" a la de
     oferta.
  4. Página 50: el enunciado usa "U$S 480000" y el esquema, "$ 480.000".
  5. Página 51: al descartar −80 habla de hectáreas "compradas", pero `x`
     representa las vendidas.

### Limitaciones

- MAT-001 y MAT-006 cubren una muestra. Puede haber otros exponentes, fracciones
  o raíces mal convertidos en páginas sin revisar.
- MAT-004 y MAT-005 siguen BLOQUEADOS. El archivo no transcribe el decimal
  erróneo de la página 24 ni el problema 23 del TP 2.
- La comprobación del problema de las hectáreas, en la página 52, no está
  transcripta.

### Uso por parte del agente

Rigen las reglas de uso de la sección 13. Además:

- `^` indica exponente y `√( )`, la raíz cuadrada de todo el paréntesis.
- No resolver los problemas 16 a 24 del TP 1, reservados para la clase; sus
  tablas sirven para explicar el enunciado y el método.
- En el problema 19 del TP 1, informar la diferencia de unidades sin elegir una.
