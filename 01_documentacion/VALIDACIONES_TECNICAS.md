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
| `Cuadernillo_2027 LAyGD.pdf` | PDF | 100 | 15 | 85 | Parcial | Pendiente | Pendiente | Parcial |
| `cuadernillo_matematica_LAyGD_2027.md` | MD | No aplica | Inicio y final | Resto | Parcial | No aplica | Pendiente | Parcial |
| `Herramientas del Entorno Virtual (LAyGD 2027).pdf` | PDF | 31 | 3 | 28 | Parcial | Pendiente | Pendiente | Parcial |
| `cuadernillo_herramientas_entorno_virtual_LAyGD_2027.md` | MD | No aplica | Leído completo | Auditoría | Sin auditar | No aplica | Pendiente | Parcial |

"Revisada": se solicitó la extracción de texto de la página.
No implica validación de su contenido.

- **Matemática, revisadas:** 1–3, 8, 15, 20–22, 50–52, 90–92, 100.
- **Matemática, pendientes:** 4–7, 9–14, 16–19, 23–49, 53–89, 93–99.
- **Entorno Virtual, revisadas:** 1–3.
- **Entorno Virtual, pendientes:** 4–31.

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
- No se verificó visualmente ninguna página.
- No constituye una auditoría.

### Indicios para DOC-003 y DOC-004 (sin auditar)

- Entorno Virtual (MD): títulos sin marcas `#`, tabla de Meet y Zoom
  fragmentada, menciones a imágenes ausentes y "Ver Video" sin enlace.
- Matemática (MD): sistemas de ecuaciones en una sola línea y soluciones
  ausentes en los problemas 32 y 33.

## 6. Próximas validaciones

### DOC-002: Interpretación visual de PDF

- **Objetivo:** comprobar si se interpretan gráficos, imágenes, tablas y
  fórmulas en imagen.
- **Herramientas:** `read_resource` con `?as=file` y lectura visual de
  páginas en Claude Code. Ambas sin probar.
- **Concepto de IA:** comprensión multimodal de documentos.
- **Procedimiento:** obtener los PDF; revisar primero las páginas 15, 20,
  21 y 100 de Matemática y una muestra de Entorno Virtual; contrastar lo
  visto con el texto extraído; una persona confirma la interpretación.
- **Criterio de aceptación:** cada elemento de la muestra queda clasificado
  como legible, dudoso o ilegible, con confirmación humana.
- **Evidencia requerida:** página, elemento, interpretación y revisor.
- **Estado:** PENDIENTE DE APROBACIÓN.
- **Próximo paso:** autorizar el uso de los PDF en el entorno cloud.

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
