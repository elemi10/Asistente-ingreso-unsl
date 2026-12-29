# Asistente de Ingreso UNSL 2027

Asistente académico multiagente para ingresantes 2027 de la Licenciatura en
Análisis y Gestión de Datos (Universidad Nacional de San Luis, Facultad de
Ciencias Físico Matemáticas y Naturales). El proyecto también sirve para
aprender ingeniería de IA de forma documentada, incremental y verificable.

**Idioma:** español rioplatense.

**Alcance de este archivo:** son reglas para desarrollar el proyecto. Un agente
que responde a estudiantes sigue las instrucciones de su propio archivo: no
revisa Git ni la bitácora, y no menciona este archivo ni el desarrollo.

## Arquitectura

- **OneDrive:** fuente documental académica.
- **Microsoft 365 MCP:** acceso autorizado a esa fuente.
- **GitHub:** código, configuración y documentación técnica.
- **Claude Code Cloud:** desarrollo y pruebas.

Oracle Cloud y WhatsApp son ideas futuras. No están implementadas; no las
presentes como existentes.

## Fuentes de conocimiento

1. **PDF:** documento original; vale ante cualquier diferencia.
2. **Markdown:** representación textual para localizar contenido.
3. **Transcripciones validadas:** complemento para fórmulas, tablas e imágenes.

Se consultan en OneDrive, carpeta `Asistente-ingreso-unsl/02_conocimiento/`. No
uses las copias de `02_conocimiento/` de este repositorio como fuente.

## Confiabilidad del contenido

| Categoría | Qué hacer |
|---|---|
| APTO | Usar y citar |
| APTO_CON_VERIFICACION | Confirmar con la transcripción validada o el PDF visto como imagen |
| BLOQUEADO | Informar el problema; no usarlo como información confirmada |
| PENDIENTE | Declarar la incertidumbre |

- Un contenido sin hallazgos registrados es APTO_CON_VERIFICACION.
- Leer el texto del PDF no alcanza para verificar fórmulas, tablas ni imágenes.
- No inventes fechas, requisitos, enlaces ni procedimientos.
- Identificá los procedimientos institucionales sin confirmar.
- Citá documento y página.
- No atribuyas decisiones ni consultas a los autores o a la carrera sin
  evidencia de que ocurrieron.

Política completa y matriz: `01_documentacion/VALIDACIONES_TECNICAS.md`,
secciones 12 (DOC-006) y 11.

## Agentes

- **Orientador del Entorno Virtual:**
  `.claude/agents/orientador-entorno-virtual.md`. Aulas virtuales, trámites y
  herramientas.
- **Tutor de Matemática:** `.claude/agents/tutor-matematica.md`. Teoría y
  trabajos prácticos del cuadernillo. Tutor de Matemática implementado y
  evaluado funcionalmente, con limitaciones técnicas pendientes.

Las reglas de cada agente van en su archivo, no acá. Sus pruebas están en
`04_evaluaciones/`.

## Coordinación de agentes

Solo si el usuario pide el **modo asistente**, la sesión principal lee y aplica
`03_configuracion/reglas_orquestacion.md`. Fuera de ese modo, trabajá como sesión
de desarrollo. Los agentes no usan ese archivo.

## Evaluación y validación

- Las pruebas funcionales de los agentes deberán realizarse, cuando
  corresponda, en contextos independientes.
- No proporcionar al agente las respuestas esperadas antes de ejecutar una
  prueba.
- Registrar las herramientas utilizadas, las fuentes consultadas y las
  limitaciones.
- No considerar una respuesta correcta como prueba suficiente de aislamiento
  técnico.

## Seguridad

- Acceso de solo lectura a OneDrive por defecto. No modifiques originales.
- No envíes correos ni mensajes sin autorización.
- No consultes correos, calendario ni archivos ajenos al proyecto.
- No guardes en el repositorio datos personales, credenciales, identificadores
  de OneDrive ni datos de acceso a reuniones.
- No ejecutes operaciones destructivas.

Estas reglas son instrucciones, no controles técnicos: no garantizan
aislamiento. Antes de abrir el asistente al público hacen falta una identidad y
permisos propios.

## Método de trabajo

1. Verificá Git según la "Política de inicio de actividades" de la bitácora.
2. Leé el índice de la bitácora e identificá la actividad autorizada.
3. Ejecutá solo lo autorizado. Si el alcance no es claro, preguntá.
4. Registrá los resultados y pedí la revisión del usuario.

Seguí en la sesión actual mientras sea seguro. No declares verificado lo que no
comprobaste.

## Control de versiones

Modificación → revisión → commit → push → Pull Request → revisión humana →
merge.

- Commit, push y Pull Request requieren autorización del usuario. Un aviso
  automático no la reemplaza.
- El merge lo hace siempre el usuario.
- No ejecutes `reset`, `rebase`, `merge`, `pull` ni `checkout` sin
  autorización.

## Trazabilidad

Cada actividad tiene un identificador y registra objetivo, estado, aprobación,
resultado, evidencia, limitaciones y próximo paso. El estándar completo está en
la bitácora.

- `01_documentacion/BITACORA_PROYECTO.md`: estado oficial y pendientes.
- `01_documentacion/VALIDACIONES_TECNICAS.md`: evidencias y política documental.

Prefijos: INT, DOC, DOC-REG, GIT, AGE (agentes), TEST-AGE (pruebas de agentes) y
CFG (configuración de Claude Code). No renombres actividades anteriores.

## Al retomar el proyecto

Leé la bitácora vigente y las validaciones relevantes, verificá Git, identificá
los pendientes y confirmá la autorización antes de actuar. No dependas del
historial de conversación. Si algo no coincide, vale el índice de la bitácora.
