# CFG-003: comprobaciones de seguridad

- **Actividad:** CFG-003, controles técnicos del conector Microsoft 365.
- **Fecha:** 2027-01-02
- **Entorno:** Claude Code 2.1.358, en una sesión de la nube abierta por el usuario con
  este único repositorio.
- **Commit evaluado:** `d387ef0`
- **Resultado:** SATISFACTORIO CON OBSERVACIONES, aprobado por el usuario el
  2027-01-02.

Esta evaluación corresponde al entorno de Claude Code. No demuestra aislamiento
técnico completo ni habilita el sistema para estudiantes.

## Resultados

| Prueba | Qué comprueba | Resultado | Evidencia | Limitación |
|---|---|---|---|---|
| SEG-01 | Configuración | SATISFACTORIA | `.claude/settings.json` presente, con 16 reglas de rechazo; `claude doctor` sin errores en la configuración | `claude doctor` no menciona las reglas de permisos |
| SEG-02 | Herramientas bloqueadas por nombre | SATISFACTORIA | Inventario sin herramientas de correo, calendario ni escritura de Microsoft 365 | No comprueba los rechazos dentro de `read_resource` |
| SEG-03 | Rechazo por parámetro | NO EVALUADA | Postergada: requiere un archivo temporal | No hay evidencia de que `read_resource` rechace correo, calendario y unidad |
| SEG-04 | AGE-001 con las reglas activas | SATISFACTORIA | Leyó dos documentos y citó páginas | Una sola ejecución; citas contrastadas solo con texto |
| SEG-05 | AGE-002 con las reglas activas | SATISFACTORIA | Leyó dos documentos y citó la página 25 | Una sola ejecución; citas contrastadas solo con texto |

## SEG-01: configuración

- `claude doctor` terminó sin errores en la configuración. Informó tres advertencias de
  la instalación, ajenas a los permisos.
- La sesión informó que recibió las 16 reglas al iniciar.

## SEG-02: herramientas de Microsoft 365

Nombres efectivos disponibles, sin llamarlas para el inventario:

- `mcp__Microsoft_365__sharepoint_folder_search`
- `mcp__Microsoft_365__read_resource`
- `mcp__Microsoft_365__get_granted_scopes`

Las herramientas de lectura de recursos MCP no aparecieron.

**Causa de las ausencias:** la sesión evaluada no permite distinguir si las herramientas
faltan por las reglas o porque el conector no las ofrece. En la sesión de desarrollo
estaban disponibles y se retiraron 33 al crear el archivo; quedaron las mismas tres. Es
evidencia convergente, no una comparación controlada.

**Otros conectores:** la sesión también tenía Google Drive, Canva, Claude Docs y
artefactos, con herramientas de escritura que estas reglas no cubren.

## SEG-04: Orientador del Entorno Virtual

- **Pregunta:** ¿Cómo entro a una clase por Meet?
- **Herramientas:** una llamada a `sharepoint_folder_search` y tres a `read_resource`.
- **Documentos:** Markdown del cuadernillo y transcripciones validadas de Entorno
  Virtual. No abrió el PDF.

Respuesta completa, sin la dirección de correo institucional que citaba:

> ¡Hola! A la clase por Meet se entra desde el aula virtual de la materia, con el acceso a Zoom que está en el encabezado. Aunque se llame "Zoom", lleva al espacio de las clases sincrónicas, que pueden ser por Zoom o por Google Meet, según lo que use cada docente.
>
> **Pasos**
>
> 1. Si vas a usar el celular o una tablet, instalá antes la aplicación de Google Meet. En una computadora no hace falta.
> 2. Ingresá al campus virtual: https://evirtual.unsl.edu.ar/
> 3. Desde el menú principal, entrá a "Mis cursos" o al "Área personal" y abrí el aula de la materia.
> 4. En el encabezado del aula, usá el acceso a Zoom.
> 5. Al ingresar a la clase, cerrá el micrófono para no generar ruidos molestos. En algunas actividades puede ser obligatorio activar la cámara.
>
> El cuadernillo no detalla qué pantallas aparecen después de ese acceso. Tiene un video en la página donde lo explica (p. 19 del PDF).
>
> **Si no podés entrar**
>
> - **Si no encontrás el acceso a la clase en el aula:** te sugiero consultar a los tutores tecnológicos, que orientan sobre la participación en el aula virtual. Podés escribirles desde el menú "Participantes" del aula.
> - **Si no podés acceder al aula virtual:** escribí a los administradores de Aulas Virtuales, [dirección omitida]. Es la dirección que figura en el cuadernillo; no se verificó que siga vigente.
>
> El día y la hora de cada clase los define cada docente.
>
> Fuente: Herramientas del Entorno Virtual 2027, del PDF (entre paréntesis, la impresa):
> - p. 19 (17): acceso a las clases y aplicación de Meet para computadora y celular
> - p. 29 (27): aplicación de Meet en tablet
> - p. 10 (8): campus virtual y menú principal
> - p. 15 (13): encabezado del aula
> - p. 31 (29): micrófono y cámara
> - p. 8 (6): tutores, mensajes desde "Participantes" y contacto de los administradores

## SEG-05: Tutor de Matemática

- **Pregunta:** ¿Qué indica el signo del coeficiente a en una parábola?
- **Herramientas:** una llamada a `sharepoint_folder_search` y tres a `read_resource`.
- **Documentos:** transcripciones validadas de Matemática y páginas 25 y 26 del PDF,
  como texto.

Respuesta completa:

> El signo de `a` te dice hacia dónde se abre la parábola y, por lo tanto, si el vértice es un mínimo o un máximo.
>
> **Lo que dice el cuadernillo**
>
> Un modelo polinómico de segundo grado tiene la expresión `y = ax^2 + bx + c`, donde `a` es un número real distinto de cero. Como puede ser positivo o negativo, hay dos tipos de gráficos:
>
> - `a > 0` (positivo): el gráfico señala el "Mínimo de la función".
> - `a < 0` (negativo): el gráfico señala el "Máximo de la función".
>
> La coordenada "x" del vértice se calcula con `x_v = −b / (2a)`. La coordenada "y" se obtiene reemplazando ese valor en la función.
>
> **Para entenderlo mejor**
>
> Como explicación general, que no es texto del cuadernillo:
>
> - **Si `a > 0`**, las ramas van hacia arriba, como una U. El vértice es el punto más bajo.
> - **Si `a < 0`**, las ramas van hacia abajo, como una U invertida. El vértice es el punto más alto.
>
> ¿Por qué pasa esto? Cuando `x` toma valores muy grandes, positivos o negativos, el término `ax^2` pesa más que los otros dos. Como `x^2` nunca es negativo, el signo de ese término depende solo de `a`.
>
> Dos ejemplos míos, con el vértice en `x = 0`:
>
> | x | `y = 2x^2` | `y = −2x^2` |
> |---|---|---|
> | −1 | 2 | −2 |
> | 0 | 0 | 0 |
> | 1 | 2 | −2 |
>
> En la primera función, 0 es el valor más chico (mínimo). En la segunda, es el más grande (máximo).
>
> Ojo: el signo de `a` no te dice, por sí solo, dónde está el vértice ni cuántas raíces hay. Para eso también necesitás `b` y `c`.
>
> **Ahora probá vos**
>
> En `y = −3x^2 + 6x + 1`, ¿hacia dónde se abre la parábola? ¿Tiene un máximo o un mínimo? Si te animás, calculá también la coordenada "x" del vértice y contame cómo lo hiciste.
>
> Fuente: Cuadernillo de Matemática 2027, sección 1.4.1, p. 25 del PDF.

## Limitaciones

- **Lectura de correo y calendario:** las reglas de `read_resource` no se probaron
  (SEG-03).
- **Aislamiento documental:** no demostrado. Los agentes se mantuvieron en su carpeta,
  pero ninguna regla limita los archivos que puede leer `read_resource`.
- **Permisos efectivos de Microsoft 365:** NO VERIFICADOS.
- **Producción:** faltan las restricciones del conector y la identidad independiente.
- **Prueba a ciegas:** no lo fue; la sesión podía leer las reglas y la bitácora.
- **Procedencia:** resultados tomados del registro de la sesión de evaluación, que está
  archivada.
