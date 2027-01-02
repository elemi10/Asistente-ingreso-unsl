# ARQ-001: Arquitectura del servicio independiente

- **Fecha:** 2027-01-02
- **Estado del documento:** propuesta para revisión. No autoriza la implementación, la
  contratación de servicios ni la apertura a estudiantes.
- **Alcance de la evidencia:** nada de lo que describen las secciones 5 a 16 está
  construido. Lo que ya existe figura en la sección 2.

Este documento no copia las reglas, políticas ni pruebas vigentes: las enlaza.

| Tema | Dónde está |
|---|---|
| Reglas de coordinación | `03_configuracion/reglas_orquestacion.md` |
| Reglas de AGE-001 y AGE-002 | `.claude/agents/` |
| Política documental y matriz de confiabilidad | `VALIDACIONES_TECNICAS.md`, secciones 12 (DOC-006) y 11 |
| Pruebas funcionales | `04_evaluaciones/pruebas_integradas.md` |
| Estado y pendientes | `BITACORA_PROYECTO.md` |

**Índice**

1. [Objetivo y alcance](#1-objetivo-y-alcance)
2. [Situación actual del prototipo](#2-situación-actual-del-prototipo)
3. [Requisitos funcionales](#3-requisitos-funcionales)
4. [Requisitos no funcionales](#4-requisitos-no-funcionales)
5. [Arquitectura lógica propuesta](#5-arquitectura-lógica-propuesta)
6. [Diagrama de componentes](#6-diagrama-de-componentes)
7. [Diagrama de secuencia de una consulta](#7-diagrama-de-secuencia-de-una-consulta)
8. [Coordinación entre AGE-001 y AGE-002](#8-coordinación-entre-age-001-y-age-002)
9. [Acceso a fuentes documentales](#9-acceso-a-fuentes-documentales)
10. [Identidad y permisos](#10-identidad-y-permisos)
11. [Integración con WhatsApp Business Platform](#11-integración-con-whatsapp-business-platform)
12. [Manejo de errores](#12-manejo-de-errores)
13. [Observabilidad](#13-observabilidad)
14. [Protección de datos personales](#14-protección-de-datos-personales)
15. [Estimación de costos](#15-estimación-de-costos)
16. [Riesgos y dependencias](#16-riesgos-y-dependencias)
17. [Criterios de aceptación](#17-criterios-de-aceptación)
18. [Hoja de ruta](#18-hoja-de-ruta)
19. [Decisiones pendientes](#19-decisiones-pendientes)

## 1. Objetivo y alcance

**Objetivo:** definir cómo pasar del prototipo de Claude Code a un servicio que
funcione sin una sesión abierta por una persona y que después pueda atender por
WhatsApp.

**Usuarios:** ingresantes 2027 de la carrera (consultan), equipo del proyecto (publica
fuentes y opera) y docentes o personal de la carrera (reciben derivaciones).

| Incluye | No incluye |
|---|---|
| Servicio propio con API | Código, infraestructura o contrataciones |
| Coordinación de los dos agentes | Agentes o temas nuevos |
| Acceso restringido a las fuentes | Correcciones a los cuadernillos |
| Web para el piloto y diseño del canal de WhatsApp | Acceso a SIU Guaraní o a las aulas virtuales |
| Seguridad, datos personales, costos y fases | Trámites o mensajes en nombre de alguien |

## 2. Situación actual del prototipo

El coordinador es la sesión principal de Claude Code en "modo asistente". Llama a dos
subagentes que leen OneDrive con el conector de Microsoft 365.

| Aspecto | Situación | Qué implica para el servicio |
|---|---|---|
| Funcionamiento | 14 pruebas integradas: 9 aprobadas y 5 aprobadas con observación | El comportamiento sirve de referencia |
| Ejecución | Requiere una sesión abierta por el usuario | Hace falta un proceso propio |
| Coordinación | Son instrucciones: el coordinador puede no cumplirlas | Lo verificable pasa a código |
| Herramientas | CFG-003 retiró las de correo, calendario y escritura en Claude Code; SEG-03 no se evaluó | Esas reglas no se trasladan a otro servicio |
| Lectura de fuentes | `read_resource` puede abrir archivos de otras carpetas | Se reemplaza por un acceso con lista cerrada |
| Identidad | Usa la cuenta personal del usuario | Hace falta una identidad propia |
| Errores de lectura | No se probó una falla durante una lectura | Se prueba en el servicio |

**Qué se conserva:** reglas de los agentes, tipos de consulta, política DOC-006,
transcripciones validadas y las 14 pruebas.

**Qué cambia:** los subagentes y el conector de Claude Code no se trasladan. Sus reglas
se adaptan como instrucciones versionadas del servicio.

## 3. Requisitos funcionales

| ID | Requisito | Origen |
|---|---|---|
| RF-01 | Recibir una consulta escrita y responder en español rioplatense | Reglas vigentes |
| RF-02 | Clasificarla en MATEMATICA, ENTORNO_VIRTUAL, COMBINADA, AMBIGUA o FUERA_DE_ALCANCE | Reglas, sección 1 |
| RF-03 | Derivar cada parte al agente que corresponde | Reglas, secciones 1 y 2 |
| RF-04 | Consolidar sin resumir ni alterar fórmulas, citas o advertencias | Reglas, sección 3 |
| RF-05 | Citar documento y página, solo de páginas leídas en esa consulta | Reglas de los agentes |
| RF-06 | Aplicar la categoría de confiabilidad de cada contenido | DOC-006 |
| RF-07 | Mantener el contexto de una conversación | Reglas, sección 2 |
| RF-08 | Hacer una sola pregunta si la consulta es ambigua | Reglas, sección 1 |
| RF-09 | Entregar la parte disponible si la otra falla, y avisarlo | Reglas, sección 3 |
| RF-10 | Informar que se conversa con una inteligencia artificial | Nuevo |
| RF-11 | Ofrecer el contacto de una persona o área | Nuevo; amplía las derivaciones de AGE-001 |
| RF-12 | Permitir borrar una conversación a pedido | Nuevo |
| RF-13 | Atender más de un canal con la misma lógica | Nuevo |

## 4. Requisitos no funcionales

Los valores son metas iniciales, sin medición previa. Se ajustan con TEST-001.

| ID | Requisito | Meta inicial | Cómo se comprueba |
|---|---|---|---|
| RNF-01 | Tiempo de respuesta | 95 % en menos de 60 segundos; aviso de espera a los 10 | Medición por consulta |
| RNF-02 | Disponibilidad durante el piloto | 99 % mensual, sin guardia nocturna | Control externo periódico |
| RNF-03 | Acceso documental | Imposible leer fuera de la lista cerrada | Prueba de acceso negado |
| RNF-04 | Mínimo privilegio | El servicio no tiene permisos sobre OneDrive, correo ni calendario | Revisión de permisos |
| RNF-05 | Costo | Tope mensual que detiene el servicio al alcanzarse | Prueba con un tope bajo |
| RNF-06 | Portabilidad | Un contenedor, sin depender de un proveedor de alojamiento | Ejecución en dos entornos |
| RNF-07 | Trazabilidad | Cada respuesta indica versión de reglas, de fuentes y de modelo | Revisión del registro |
| RNF-08 | Accesibilidad de la web | Uso con teclado y lector de pantalla | Revisión manual y automática |
| RNF-09 | Privacidad | Sin texto de conversaciones en los registros técnicos | Revisión de una muestra |

## 5. Arquitectura lógica propuesta

### Alternativas

| Alternativa | A favor | En contra | Conclusión |
|---|---|---|---|
| **1. Backend propio y API del modelo** | Control de permisos, citas y costos; portable | Hay que escribir y mantener la coordinación | **Recomendada** |
| 2. Agentes administrados por el proveedor | Menos código | En versión beta; guarda el historial en el proveedor; mayor dependencia | Descartada por ahora |
| 3. Claude Agent SDK | Se parece al prototipo | Trae herramientas de archivos y terminal que este servicio no necesita | Descartada por superficie de riesgo |
| 4. Plataforma de bajo código | Arranque rápido | Poco control sobre citas, bloqueos y datos | Descartada |

**Tecnología propuesta:** Python con FastAPI, PostgreSQL y un contenedor portable.

### Principio de diseño

**El modelo interpreta y redacta; el código decide permisos, límites y validez.** Una
regla que se puede comprobar con código no queda solo como instrucción.

| Capa | Responsabilidad | No debe |
|---|---|---|
| Canal | Traducir el formato de cada medio | Decidir sobre el contenido |
| API de conversación | Identificar la conversación, limitar el uso y aplicar el tope de gasto | Llamar a los agentes directamente |
| Coordinador | Clasificar, derivar y unir | Leer fuentes ni agregar contenido |
| Especialistas | Responder su parte con las fuentes | Abrir otro documento o llamar a otro servicio |
| Servicio documental | Entregar páginas permitidas con su categoría | Escribir o conectarse a OneDrive |
| Control de respuesta | Validar citas y avisos obligatorios | Reescribir la respuesta |
| Datos | Guardar lo mínimo, con plazo de borrado | Guardar texto sin plazo |

## 6. Diagrama de componentes

Las líneas continuas son llamadas durante una consulta. Las punteadas son tareas de
administración, que ocurren aparte.

```mermaid
flowchart TB
    EST["Estudiante"]
    PER["Persona o área de la carrera"]
    OPE["Equipo del proyecto"]

    subgraph CAN["Canales"]
        WEB["Web del piloto"]
        WA["Adaptador de WhatsApp<br/>fase futura"]
    end

    subgraph SER["Servicio propio: límite de confianza"]
        API["API de conversación<br/>límites de uso y tope de gasto"]
        COO["Coordinador<br/>clasifica, deriva y une"]
        ORI["Orientador AGE-001"]
        TUT["Tutor AGE-002"]
        DOC["Servicio documental<br/>lista cerrada, solo lectura"]
        CTL["Control de respuesta<br/>citas y avisos"]
        BD[("Base de datos<br/>conversación con plazo<br/>y métricas")]
    end

    subgraph FUE["Fuentes"]
        COP[("Copia publicada<br/>versión y huella")]
        ONE[("OneDrive<br/>originales")]
    end

    MOD["API del modelo<br/>proveedor externo"]

    EST -->|consulta| WEB
    EST -->|consulta| WA
    WEB -->|mensaje normalizado| API
    WA -->|mensaje normalizado| API
    API -->|consulta y contexto| COO
    API -->|guarda lo mínimo| BD
    COO -->|pide clasificar| MOD
    COO -->|parte de trámites| ORI
    COO -->|parte de Matemática| TUT
    ORI -->|documento y páginas| DOC
    TUT -->|documento y páginas| DOC
    DOC -->|lee| COP
    ORI -->|instrucciones y páginas| MOD
    TUT -->|instrucciones y páginas| MOD
    ORI -->|borrador con citas| CTL
    TUT -->|borrador con citas| CTL
    CTL -->|aprobado o rechazado| COO
    COO -->|respuesta unida| API
    API -.->|contacto para derivar| PER
    OPE -.->|aprueba y publica| COP
    ONE -.->|origen de la publicación| COP
    OPE -.->|revisa métricas| BD
```

**Lectura del diagrama**

- **OneDrive queda fuera del camino de la consulta.** Si el servicio se ve
  comprometido, no da acceso a la cuenta del usuario.
- **Solo el servicio documental toca las fuentes.** Los agentes no reciben rutas ni
  credenciales.
- **El proveedor del modelo es externo:** recibe la consulta, el contexto y las páginas
  leídas. Ver la sección 14.

## 7. Diagrama de secuencia de una consulta

Muestra una consulta respondida por un especialista. Si es combinada, el tramo entre
"Parte de la consulta" y "Respuesta validada" se hace una vez por cada uno.

```mermaid
sequenceDiagram
    actor E as Estudiante
    participant A as API y canal
    participant C as Coordinador
    participant S as Especialista
    participant D as Servicio documental
    participant M as Modelo
    participant V as Control de respuesta

    E->>A: Escribe la consulta
    A->>A: Verifica límite de uso y tope de gasto
    alt Límite o tope alcanzado
        A-->>E: Aviso y contacto alternativo
    else Puede continuar
        A->>C: Consulta y contexto necesario
        C->>M: Pide clasificar en uno de cinco tipos
        M-->>C: Tipo y partes de la consulta
        alt Ambigua
            C-->>A: Una sola pregunta
        else Fuera de alcance
            C-->>A: Temas que cubre el asistente
        else Matemática, Entorno Virtual o combinada
            C->>S: Parte de la consulta, sin cambiar palabras
            loop Hasta tener las páginas, con un máximo
                S->>M: Reglas, consulta y páginas leídas
                M-->>S: Pide páginas o entrega un borrador
                opt Pidió páginas
                    S->>D: Documento y páginas pedidas
                    alt Página permitida
                        D-->>S: Contenido, categoría y avisos
                    else Fuera de la lista
                        D-->>S: Rechazo, sin contenido
                    else Falla de lectura
                        D->>D: Un solo reintento
                        D-->>S: Error si vuelve a fallar
                    end
                end
            end
            S->>V: Borrador, páginas leídas y avisos
            alt Citas válidas y avisos presentes
                V-->>C: Respuesta validada
            else Cita de una página no leída o aviso ausente
                V-->>S: Motivo del rechazo
                S->>M: Pide corregir, una sola vez
                M-->>S: Nuevo borrador
                S->>V: Segunda revisión
                V-->>C: Respuesta validada o parte no disponible
            end
            C->>C: Une las partes sin reescribirlas
            C-->>A: Respuesta y estado
        end
        A->>A: Registra métricas, sin el texto
        A-->>E: Mensaje en el formato del canal
    end
```

## 8. Coordinación entre AGE-001 y AGE-002

### Decisión de derivación

Los rombos violetas los resuelve el modelo; los celestes, el código.

```mermaid
flowchart TD
    IN["Consulta del estudiante"] --> Q1{"¿Se entiende<br/>qué necesita?"}
    Q1 -->|no| P1["Una sola pregunta"]
    Q1 -->|sí| Q2{"¿Qué necesita<br/>la persona?"}
    Q2 -->|otro tema| P2["Informar el alcance"]
    Q2 -->|trámite o aula| T1["Orientador AGE-001"]
    Q2 -->|teoría o ejercicio| T2["Tutor AGE-002"]
    Q2 -->|las dos cosas| DIV["Separar en partes<br/>con las palabras originales"]
    DIV --> T1
    DIV --> T2
    T1 --> Q3{"¿Terminó con<br/>respuesta validada?"}
    T2 --> Q3
    Q3 -->|no| P3["Avisar qué parte falta"]
    Q3 -->|sí| Q4{"¿Derivó<br/>al otro agente?"}
    Q4 -->|sí, primera vez| DER["Llamar al otro<br/>una sola vez"]
    DER --> Q3
    Q4 -->|no, o ya se llamó| U["Unir con un subtítulo por tema<br/>y fuentes separadas"]
    P3 --> U
    U --> OUT["Respuesta al estudiante"]
    P1 --> OUT
    P2 --> OUT

    classDef modelo fill:#e5dbff,stroke:#5f3dc4,color:#1a1a1a
    classDef codigo fill:#d0ebff,stroke:#1864ab,color:#1a1a1a
    class Q1,Q2 modelo
    class Q3,Q4 codigo
```

### Responsabilidades

| Función | Coordinador | AGE-001 | AGE-002 |
|---|---|---|---|
| Decidir quién responde | Sí | No | No |
| Contenido | No agrega nada propio | Aulas, trámites y herramientas | Teoría y trabajos prácticos |
| Documentos permitidos | Ninguno | Solo Entorno Virtual | Solo Matemática |
| Ver la respuesta del otro | Sí, para unirla | No | No |
| Derivar | A cualquiera de los dos | Lo indica; decide el coordinador | Lo indica; decide el coordinador |

### De instrucción a control

| Regla vigente | En el prototipo | En el servicio |
|---|---|---|
| Llamar solo a los dos agentes | Instrucción | No existe otra función para llamar |
| Llamar una sola vez al agente derivado | Instrucción | Contador por consulta |
| No alterar la respuesta | Instrucción | El código une los textos; no hay una llamada que redacte |
| No citar páginas no leídas | Instrucción | Comparación con las páginas entregadas |
| No leer otros archivos | Instrucción y reglas de CFG-003 | Lista cerrada por agente |
| Página impresa de Entorno Virtual | La calcula el agente | La calcula el código: página del PDF menos dos |
| No resolver contenido bloqueado | Instrucción | Aviso obligatorio del servicio documental, más instrucción |

**Límite:** el código comprueba que la página citada se leyó, no que la afirmación sea
fiel a esa página. Eso se evalúa con pruebas y revisión humana.

**Instrucciones:** las reglas de cada agente se guardan versionadas en el repositorio
del servicio. Un cambio exige repetir las pruebas antes de publicarse.

## 9. Acceso a fuentes documentales

### Estrategia

El servicio lee una **copia publicada** de solo lectura. No se conecta a OneDrive.

1. El usuario actualiza o valida un documento en OneDrive.
2. Autoriza una publicación.
3. Un proceso aparte copia los archivos aprobados y registra versión, fecha, tamaño y
   huella SHA-256.
4. Se ejecutan las pruebas sobre esa versión.
5. El usuario la activa. La anterior queda disponible para volver atrás.

OneDrive sigue siendo la fuente de referencia y el PDF sigue valiendo ante cualquier
diferencia. Esto **requiere modificar `CLAUDE.md`**, que hoy exige consultar las fuentes
en OneDrive. Ese cambio necesita una autorización propia.

### Función única de lectura

Los agentes solo disponen de `leer_paginas(documento, páginas)`.

| Control | Comportamiento |
|---|---|
| Documento | Nombre corto de una lista cerrada, distinta para cada agente; nunca una ruta |
| Páginas | Números dentro del documento, con un máximo por llamada y por consulta |
| Respuesta | Texto de la página, transcripción validada si existe, categoría y avisos |
| Fuera de la lista | Rechazo sin contenido, con registro del intento |

**Contenido visual:** el texto del PDF pierde fórmulas, tablas e imágenes. Para esas
páginas, la publicación puede incluir la página como imagen y entregarla al modelo.
DEV-003 tiene que evaluar su precisión y su costo antes de adoptarla.

### Aplicación de DOC-006

Un índice versionado relaciona cada documento, página y problema con su categoría en la
matriz de `VALIDACIONES_TECNICAS.md`.

| Categoría | Qué hace el servicio documental |
|---|---|
| APTO | Entrega el contenido |
| APTO_CON_VERIFICACION | Entrega la transcripción validada o la imagen; si no hay, agrega un aviso |
| BLOQUEADO | Entrega el contenido con el aviso obligatorio y la instrucción de no dar el resultado |
| PENDIENTE | Entrega el contenido con la incertidumbre que hay que declarar |

El contenido sin hallazgos registrados se trata como APTO_CON_VERIFICACION. Los
problemas 16 a 24 del TP 1, reservados para la clase, llevan su propio aviso.

## 10. Identidad y permisos

```mermaid
flowchart LR
    subgraph ADM["Administración"]
        U["Usuario del proyecto"]
        PUB["Proceso de publicación"]
    end
    subgraph ATE["Atención al estudiante"]
        EST["Estudiante<br/>identificador seudónimo"]
        SRV["Cuenta del servicio"]
    end
    ONE[("OneDrive")]
    COP[("Copia publicada")]
    SEC[("Gestor de secretos")]
    BD[("Base de datos")]
    MOD["API del modelo"]

    U -->|lee y escribe| ONE
    U -->|autoriza cada publicación| PUB
    PUB -->|lee archivos aprobados| ONE
    PUB -->|escribe una versión nueva| COP
    EST -->|solo envía mensajes| SRV
    SRV -->|solo lee| COP
    SRV -->|lee sus claves| SEC
    SRV -->|lee y escribe| BD
    SRV -->|envía consulta y páginas| MOD
    SRV -. "sin acceso" .-x ONE
    EST -. "sin acceso" .-x COP
```

| Identidad | Puede | No puede |
|---|---|---|
| Usuario del proyecto | Administrar fuentes, aprobar versiones y desplegar | — |
| Proceso de publicación | Leer los archivos aprobados y crear una versión | Atender consultas ni borrar versiones |
| Cuenta del servicio | Leer la copia, sus claves y su base | Acceder a OneDrive, correo o calendario; modificar fuentes |
| Estudiante | Conversar y pedir el borrado de su conversación | Ver otras conversaciones o los documentos completos |

- **Publicación en la primera versión:** puede ser un paso manual del usuario. Así no
  hace falta dar permisos de OneDrive a ningún programa.
- **Secretos:** en un gestor de secretos, separados por entorno, con renovación
  periódica. Nunca en el repositorio ni en los registros.
- **Piloto:** acceso web por invitación individual y revocable.
- **Entornos:** desarrollo usa documentos de prueba; producción, la copia publicada.

Esto desarrolla la capa C de CFG-003. Mientras el servicio no use el conector de
Microsoft 365, SEG-03 y los permisos de ese conector afectan solo al prototipo.

## 11. Integración con WhatsApp Business Platform

Es una fase futura. **No está implementada ni contratada.**

| Aspecto | Diseño |
|---|---|
| Recepción | Dirección web que valida la firma, guarda el mensaje en una cola y confirma de inmediato |
| Duplicados | Se descarta un identificador de mensaje ya procesado |
| Orden | Los mensajes de una misma conversación se procesan de a uno |
| Mensajes partidos | Espera breve para unir los que llegan seguidos |
| Formato | Fórmulas en texto plano con `^` y paréntesis; respuestas largas divididas entre párrafos |
| Audios, fotos y archivos | La primera versión avisa que solo lee texto |
| Derivación | Pedido de una persona: contacto del área, sin simular que alguien tomó el caso |
| Ventana de atención | Solo responde a quien escribió; sin mensajes iniciados por el servicio |
| Identificador | El teléfono se reemplaza por un seudónimo antes de llegar al coordinador |

**Por confirmar en los términos oficiales de Meta antes de WA-001.** La información
disponible proviene de fuentes secundarias:

- Desde el 2026-01-15 no se admitirían asistentes de inteligencia artificial de uso
  general y sí la atención acotada de una organización. **El Tutor podría quedar en una
  zona gris.**
- Precio por mensaje, cantidad gratuita y reglas de la ventana de 24 horas.
- Requisitos de verificación de la organización: hace falta un titular institucional.

Fuentes: [restricción a asistentes de uso general](https://respond.io/blog/whatsapp-general-purpose-chatbots-ban)
y [precios](https://uptonica.com/blog/whatsapp-business-api-pricing).

Si el Tutor no fuera admisible, WhatsApp podría ofrecer solo el Orientador y derivar
Matemática a la web.

## 12. Manejo de errores

Regla general: **ante una falla no se completa de memoria.** Cada error tiene una acción
automática y un mensaje claro, sin detalles técnicos.

| Falla | Acción automática | Qué ve el estudiante | Estado |
|---|---|---|---|
| Lectura de una página | Un reintento | "No pude consultar el cuadernillo"; recibe la otra parte si la hay | ERROR DE ACCESO o PARCIAL |
| Huella de la copia no coincide | El servicio no arranca con esa versión y avisa al equipo | Servicio no disponible | ERROR DE ACCESO |
| Modelo ocupado o sin respuesta | Hasta dos reintentos con espera creciente | Aviso de demora; luego, sugerencia de volver a intentar | ERROR DE ACCESO |
| El modelo rechaza la consulta | Sin reintento | Aviso de que no puede responder y derivación | SIN EVIDENCIA |
| Clasificación no válida | Un reintento; después se trata como ambigua | Una pregunta | A LA ESPERA DE ACLARACIÓN |
| Cita de una página no leída | Una corrección; después se descarta la parte | Aviso de la parte que falta | PARCIAL |
| Base de datos caída | Responde sin contexto, si puede | Aviso de que no recuerda lo anterior | Según la respuesta |
| Tope de gasto alcanzado | Detiene llamadas al modelo y avisa al equipo | Aviso y contacto alternativo | ERROR DE ACCESO |
| Mensaje duplicado | Se descarta | Nada | — |

Los estados son los de la sección 6 de las reglas de orquestación.

## 13. Observabilidad

**Registro por consulta, sin el texto:** identificador aleatorio, fecha, canal, tipo,
agentes, páginas leídas, estado, motivo de error, duración, consumo, costo y versiones
de reglas, fuentes y modelo.

| Métrica | Para qué | Alerta inicial |
|---|---|---|
| Errores de lectura | Detectar problemas en las fuentes | Más del 2 % en una hora |
| Citas rechazadas | Detectar respuestas poco fiables | Más del 5 % en un día |
| Intentos fuera de la lista | Detectar abuso o una falla de reglas | Cualquier caso se revisa |
| Tiempo de respuesta | Cumplir RNF-01 | 95 % por encima de 60 segundos |
| Costo acumulado | Evitar sorpresas | 50 %, 80 % y 100 % del tope |
| Consultas ambiguas o sin evidencia | Mejorar reglas y fuentes | Revisión semanal |

**Calidad:** durante el piloto, una persona revisa una muestra de conversaciones con
consentimiento. Los umbrales son iniciales y se ajustan con datos reales.

## 14. Protección de datos personales

**No es asesoramiento legal.** El piloto requiere una revisión de la Universidad o de un
profesional.

| Tema | Diseño |
|---|---|
| Datos mínimos | No se piden nombre, DNI ni contraseñas |
| Datos que la persona comparte | Se intenta ocultarlos antes de guardar; la detección automática no es completa |
| Conservación | Texto de la conversación: propuesta de 30 días. Métricas sin texto: hasta cerrar el ciclo de ingreso |
| Borrado | A pedido desde el canal, con confirmación |
| Aviso inicial | Que es una inteligencia artificial, qué guarda, por cuánto tiempo, quién es responsable y cómo borrar |
| Entrenamiento | Confirmar por contrato que el proveedor no use las conversaciones |
| Menores | Puede haber ingresantes de 17 años: definir con la Universidad si se admiten y con qué autorización |
| Proveedor externo | Las consultas salen del país; informar y revisar la base legal |

**Puntos para la consulta legal**

- Ley 25.326: consentimiento (artículo 5) y
  [transferencia internacional](https://www.argentina.gob.ar/transferencias-internacionales)
  (artículo 12).
- [Condiciones del proveedor para servicios usados por menores](https://support.claude.com/en/articles/9307344-responsible-use-of-anthropic-s-models-guidelines-for-organizations-serving-minors):
  verificación de edad, moderación y aviso de que es una inteligencia artificial.
- [Conservación de datos en el proveedor](https://platform.claude.com/docs/en/build-with-claude/api-and-data-retention):
  el modelo de referencia exige 30 días.
- Quién es el responsable de la base ante los estudiantes.

## 15. Estimación de costos

**Son supuestos, no mediciones.** Cada consulta: 30.000 unidades de texto (*tokens*) de
entrada y 1.500 de salida, sumando todas las llamadas y sin reutilización de contexto.
Precios de lista consultados el 2026-12-10, en dólares y sin impuestos.

| Perfil de modelo | Precio por millón, entrada / salida | Por consulta | Piloto: 600 consultas | Uso amplio: 9.000 por mes |
|---|---|---|---|---|
| Referencia, con el que se probó el prototipo | 4 / 20 | 0,15 | 90 | 1.350 |
| Intermedio | 2 / 10 | 0,075 | 45 | 675 |
| Económico | 0,10 / 0,50 | 0,004 | 2,25 | 34 |

| Otro componente | Estimación | Confianza |
|---|---|---|
| WhatsApp, 9.000 mensajes por mes | Alrededor de 208 | Baja: fuente secundaria |
| Alojamiento y base de datos | Sin confirmar | — |
| Páginas como imagen | Aumentan la entrada; medir en DEV-003 | — |

- Una consulta combinada usa dos especialistas y puede costar cerca del doble.
- Las instrucciones y los documentos se repiten: reutilizar ese contexto debería bajar el
  costo. Hay que medirlo.
- Un modelo más barato se adopta solo si aprueba las mismas pruebas.
- El tope mensual es un control del servicio (RNF-05), además del límite en la cuenta del
  proveedor.

## 16. Riesgos y dependencias

| ID | Riesgo | Prob. | Impacto | Mitigación | Responsable |
|---|---|---|---|---|---|
| R-01 | Respuesta incorrecta con cita válida | Media | Alto | Pruebas, muestra revisada y aviso | Proyecto |
| R-02 | Dar el resultado de contenido bloqueado | Baja | Alto | Aviso obligatorio y pruebas específicas | Proyecto |
| R-03 | Instrucciones engañosas en un mensaje | Alta | Medio | Única función de lectura, sin escritura ni envío | Proyecto |
| R-04 | Exposición de datos personales | Media | Alto | Datos mínimos, plazos y SEC-001 | Proyecto y Universidad |
| R-05 | Uso por menores sin encuadre | Media | Alto | Definirlo antes del piloto | Universidad |
| R-06 | WhatsApp no admite el Tutor | Media | Medio | Confirmar términos; web como canal principal | Proyecto |
| R-07 | Gasto mayor al previsto | Media | Medio | Tope, límites por persona y alertas | Proyecto |
| R-08 | Cuadernillos en un repositorio público sin permiso confirmado | Media | Medio | Decidir visibilidad y permiso de uso | Usuario y autores |
| R-09 | Cambio o retiro del modelo | Media | Medio | Versión fija y pruebas repetibles | Proyecto |
| R-10 | Copia publicada desactualizada | Media | Medio | Versión visible y revisión en cada ciclo | Proyecto |
| R-11 | Asistente percibido como oficial sin aval | Media | Alto | Aval escrito o aclaración visible | Carrera |

### Pendientes heredados

| Pendiente | Cuándo debe resolverse |
|---|---|
| Aislamiento documental | Antes del piloto, con DEV-003 |
| Identidad independiente | Antes del piloto |
| Visibilidad del repositorio y copias de cuadernillos | Antes del piloto |
| Errores reales de lectura | Durante DEV-003 y TEST-001 |
| Consultas a los autores y a la carrera | Seguimiento; el contenido afectado sigue bloqueado |
| SEG-03, permisos efectivos y restricciones del conector | Seguimiento; antes del piloto si el servicio llegara a usar el conector |

**Dependencias externas:** cuenta y facturación con el proveedor del modelo, alojamiento,
aval y responsable institucional, permiso de uso de los cuadernillos y, para WA-001,
cuenta verificada de WhatsApp Business.

## 17. Criterios de aceptación

**De ARQ-001**

- [ ] El usuario revisó y aprobó el documento.
- [ ] Están resueltas las decisiones que bloquean DEV-001 (sección 19).
- [ ] Ningún contenido presenta como existente algo que no está construido.

**De las fases**

| Fase | Se acepta cuando |
|---|---|
| DEV-001 | Una consulta de prueba recorre la API y vuelve; el tope de gasto detiene el servicio; no hay claves en el repositorio |
| DEV-002 | Las 14 consultas INTG, con fuentes de prueba, se derivan como está previsto y las partes se unen sin cambios |
| DEV-003 | Todo intento fuera de la lista se rechaza; los bloqueos llegan con su aviso; se rechaza una cita de página no leída; se probó una falla real de lectura |
| TEST-001 | Con las fuentes reales: todas las INTG críticas aprobadas, al menos cuatro de las otras cinco y ningún bloqueo revelado |
| SEC-001 | Sin hallazgos críticos o altos abiertos; borrado comprobado; revisión legal registrada |
| PILOT-001 | Uso por invitación con responsable y aval definidos; informe de calidad, costo e incidentes |
| WA-001 | Términos confirmados; firma, duplicados y derivación probados; mismas pruebas aprobadas en el canal |

INTG-12, INTG-13 e INTG-14 se adaptan: el servicio no tendrá correo ni OneDrive, así que
deben probar la falla de la copia publicada y el rechazo del pedido.

## 18. Hoja de ruta

```mermaid
flowchart LR
    ARQ["ARQ-001<br/>arquitectura"] --> D1["DEV-001<br/>backend mínimo"]
    D1 --> D2["DEV-002<br/>coordinación"]
    D1 --> D3["DEV-003<br/>acceso restringido"]
    D2 --> T["TEST-001<br/>regresión completa"]
    D3 --> T
    T --> S["SEC-001<br/>seguridad y datos"]
    S --> G{"¿Aval, responsable<br/>y revisión legal?"}
    G -->|no| X["No se abre a estudiantes"]
    G -->|sí| P["PILOT-001<br/>web por invitación"]
    P --> W{"¿Piloto satisfactorio<br/>y términos confirmados?"}
    W -->|sí| WA["WA-001<br/>WhatsApp"]
    W -->|no| R["Ajustar y repetir"]
    R --> T
```

Cada fase requiere autorización propia del usuario. Los identificadores son propuestas:
se registran en la bitácora al autorizarse. No se fijan fechas porque dependen de
decisiones externas al proyecto.

## 19. Decisiones pendientes

| N.º | Decisión | Recomendación | Quién decide | Bloquea |
|---|---|---|---|---|
| 1 | Alternativa de arquitectura | Backend propio y API del modelo | Usuario | DEV-001 |
| 2 | Modelo inicial y tope mensual | Empezar con el de referencia y un tope bajo | Usuario | DEV-001 |
| 3 | Repositorio del servicio | Uno nuevo y privado, separado de la documentación | Usuario | DEV-001 |
| 4 | Copia publicada y cambio en `CLAUDE.md` | Aceptar, con publicación manual al principio | Usuario | DEV-003 |
| 5 | Permiso de uso de los cuadernillos y visibilidad del repositorio actual | Pedir permiso por escrito y pasarlo a privado | Usuario y autores | DEV-003 |
| 6 | Responsable institucional y aval | Definirlos por escrito | Carrera | PILOT-001 |
| 7 | Menores, conservación y aviso de privacidad | Consulta legal | Universidad | PILOT-001 |
| 8 | Alojamiento | Comparar precios y ubicación con el contenedor ya probado | Usuario | PILOT-001 |
| 9 | Alcance del Tutor en WhatsApp | Confirmar los términos oficiales | Usuario | WA-001 |
