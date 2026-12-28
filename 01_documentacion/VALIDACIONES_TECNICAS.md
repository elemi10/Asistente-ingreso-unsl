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
| `Cuadernillo_2027 LAyGD.pdf` | PDF | 100 | 15 | 85 | Parcial | Muestra: 4 páginas | Pendiente | Parcial |
| `cuadernillo_matematica_LAyGD_2027.md` | MD | No aplica | Inicio y final | Resto | Parcial | No aplica | Pendiente | Parcial |
| `Herramientas del Entorno Virtual (LAyGD 2027).pdf` | PDF | 31 | 3 | 28 | Parcial | Muestra: 10 páginas | Pendiente | Parcial |
| `cuadernillo_herramientas_entorno_virtual_LAyGD_2027.md` | MD | No aplica | Leído completo | Auditoría | Sin auditar | No aplica | Pendiente | Parcial |

"Revisadas" y "Pendientes" se refieren a la extracción de texto de la
página. No implican validación de su contenido. La revisión visual se
cuenta aparte.

- **Matemática, revisadas:** 1–3, 8, 15, 20–22, 50–52, 90–92, 100.
- **Matemática, pendientes:** 4–7, 9–14, 16–19, 23–49, 53–89, 93–99.
- **Entorno Virtual, revisadas:** 1–3.
- **Entorno Virtual, pendientes:** 4–31.
- **Matemática, revisión visual:** 15, 20, 21 y 100.
- **Entorno Virtual, revisión visual:** 3–6, 10, 15, 21, 25, 29 y 30.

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
- **Estado:** PENDIENTE DE APROBACIÓN.
- **Próximo paso:** aprobar la actividad.

### DOC-004: Comparación PDF contra Markdown

- **Objetivo:** medir la fidelidad de la conversión.
- **Herramientas:** `read_resource` por rangos y resultados de DOC-002.
- **Concepto de IA:** evaluación de fidelidad entre fuente y derivado.
- **Procedimiento:** comparar por rangos y clasificar: contenido omitido,
  fórmulas incorrectas, tablas incompletas, gráficos ausentes, consignas
  alteradas, relaciones matemáticas perdidas y procedimientos
  institucionales incompletos.
- **Criterio de aceptación:** toda página tiene resultado o figura como
  pendiente.
- **Evidencia requerida:** página del PDF, fragmento del Markdown y
  clasificación.
- **Estado:** PENDIENTE DE APROBACIÓN.
- **Próximo paso:** completar DOC-002 y DOC-003.

### DOC-005: Registro de errores y cobertura documental

- **Objetivo:** reunir los hallazgos y calcular la cobertura real.
- **Herramientas:** resultados de DOC-002 a DOC-004 y matriz de cobertura.
- **Concepto de IA:** evaluación y trazabilidad de la base de conocimiento.
- **Procedimiento:** registrar cada error con identificador, ubicación,
  tipo, gravedad y estado; actualizar la matriz.
- **Criterio de aceptación:** todo error tiene ubicación y evidencia, y
  todo porcentaje se apoya en páginas verificadas.
- **Evidencia requerida:** registro de errores y matriz actualizada.
- **Estado:** PENDIENTE DE APROBACIÓN.
- **Próximo paso:** completar DOC-004.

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
- **Estado:** PENDIENTE DE APROBACIÓN.
- **Próximo paso:** completar DOC-005.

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
| DOC-REG-002 | EN EJECUCIÓN | NO EVALUADO | GIT-001, GIT-002, DOC-REG-001 | Separa estado, aprobación y resultado; convierte la comprobación de GIT-002 en política |

### Herramientas utilizadas

| Herramienta | Uso | Actividades |
|---|---|---|
| Claude Code Cloud | Ejecución, lectura de imágenes y documentación | Todas |
| GitHub | Ramas, commits, Pull Request y merge | GIT-001, GIT-002, DOC-REG-001, DOC-REG-002 |
| Microsoft 365 MCP | Acceso a los documentos | INT-004, DOC-001, DOC-002 |
| OneDrive | Fuente documental | INT-004, DOC-001, DOC-002 |

### Capacidades comprobadas

- Localizar, listar y leer documentos de OneDrive (INT-004).
- Leer texto por página y por rango (DOC-001).
- Obtener el PDF original en el entorno cloud, con autorización (DOC-002).
- Publicar ramas y crear Pull Requests en GitHub (GIT-001).
- Verificar la sincronización con `main` (GIT-002).

### Capacidades parcialmente comprobadas

- Interpretar gráficos, tablas, capturas y fórmulas en imagen: 14 de 131
  páginas (DOC-002).
- Recuperar fórmulas y tablas de texto: posible, con pérdida de estructura
  (DOC-001).

### Limitaciones

- La lectura textual omite las imágenes sin aviso.
- La búsqueda por nombre del PDF de Matemática no dio resultados.
- Los Markdown no fueron auditados.
- La sincronización con `main` vale solo para el momento en que se comprueba.

### Pruebas futuras

DOC-003, DOC-004, DOC-005 y DOC-006: PENDIENTE DE APROBACIÓN. Sus fichas
están en la sección 7.
