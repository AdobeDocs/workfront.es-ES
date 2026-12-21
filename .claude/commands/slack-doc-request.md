---
name: slack-doc-request
description: Administre una solicitud de documentación que se presente como cualquier hilo o mensaje de Slack . Resuma el hilo, actualice (si el usuario lo desea) los artículos de ayuda relevantes en una rama con nombre de escritor y cree un problema en el proyecto de Workfront de solicitudes de documentación asignado al escritor que ejecutó esto. Se utiliza cuando el usuario comparte un vínculo de Slack o un hilo pegado y dice algo así como "crear un problema para esto" o "actualizar los documentos y crear un problema".
source-git-commit: 2de31b51c8f4221f6ddfb2df776c8517ddd3a786
workflow-type: tm+mt
source-wordcount: '1505'
ht-degree: 0%
---

# Solicitud de documentación de Slack

Se trata de un comando (`.claude/commands/slack-doc-request.md`), no de una habilidad. Cuando el usuario señala a él, lea este archivo y sígalo directamente.

Gestiona una solicitud de documentación desde cualquier subproceso o mensaje de Slack (no solo una plantilla de solicitud fija). Resuma la solicitud, opcionalmente actualice los documentos y, a continuación, cree un problema de seguimiento en Workfront.

Este comando no crea notas de la versión y no crea una tarea en un formulario personalizado. Crea un problema sin formato con un resumen y el vínculo de Slack en la descripción.

## Paso 1: Identificar al escritor

Los escritores son **Courtney**, **Alina**, **Lisa** y **Becky**. Averiguar quién está ejecutando este comando; no dar por sentado.

1. Llame a `insights_get_current_user` y haga coincidir el nombre devuelto con uno de los cuatro escritores. Use el nombre del escritor a partir de ahora.
2. Si esto es ambiguo o falla, compruebe el usuario de Slack (el perfil del usuario de Slack que ha iniciado sesión) como una comprobación cruzada.
3. Si el usuario sigue sin poder coincidir con uno de los cuatro, pregunte quién está ejecutando esto. No lo adivinen.

Mantenga el nombre (`{Writer}`) y el identificador de usuario de Workfront del escritor. Se utilizan para:

* el nombre de la sucursal (Paso 4)
* el texto del indicador `CHECK ME` (paso 5)
* el usuario asignado del problema (paso 6)

## Paso 2: Obtener los detalles de la solicitud

Si se le proporciona un vínculo de Slack, analice `channel_id` y `message_ts` fuera de la dirección URL y recupere el subproceso (`slack_read_thread` o `slack_get_thread_replies` si esa es la herramienta conectada (pruebe ambas si falla una). Mantenga el vínculo permanente del hilo: aparece en la descripción del problema.

Las conexiones de Slack en este entorno son escamosas. Si falla una recuperación:

* Vuelva a intentarlo una vez.
* Si sigue fallando, informe claramente al usuario de que la recuperación ha fallado y pídale que pegue directamente el contenido del hilo. No adivines el contenido, y no te rindas en silencio.

Como el hilo no tiene una plantilla fija, lea todo el hilo (incluidas las respuestas) y escriba un breve resumen:

* **Lo que se está solicitando**: la característica, el cambio o el problema, en una o dos frases.
* **Detalles clave**: etiquetas de interfaz de usuario exactas, nombres de campo, pasos, comportamiento y cualquier punto específico que el solicitante desee cubrir. Incluya solo lo que dice realmente el hilo.
* **Intervalo** - cualquier fecha de vencimiento o versión mencionada. Si no, diga que no se dio ninguno.
* **Preguntas abiertas**: cualquier cosa que no esté clara o en conflicto en el subproceso.

Si el hilo se vincula a una especificación de wiki de Confluencia, búsquelo (`get_wiki_content`) antes de escribir nada y prefiera el hilo sobre el texto de Slack para obtener detalles técnicos. Si el conector wiki no está disponible (401), dilo y continúa desde el contenido de Slack. No inventes detalles para llenar el vacío.

Muestre al usuario el resumen antes de continuar, en unas pocas líneas, para que pueda corregirlo.

## Paso 3: Preguntar al usuario qué quiere

Pregunte al usuario qué desea. Utilice la herramienta Pregunta si está disponible:

* **Cambios de documentación más un problema**: actualice los artículos de ayuda en una rama nueva y luego cree el problema.
* **Solo el problema**: no toques el repositorio. Vaya al paso 6.

No lo asumas. Pregunte cada vez, incluso cuando el hilo suene como si necesitara actualizaciones del documento.

Si elige cambios en la documentación, haga una segunda pregunta sobre cómo desea revisar las ediciones:

* **Aprobar cada cambio** - mostrar el texto nuevo y el anterior propuesto para cada archivo y esperar a que se apruebe antes de editar.
* **Realice los cambios y agregue comentarios CHECK ME** - realice las ediciones directamente y agregue un comentario `CHECK ME` (consulte el paso 5) siempre que algo necesite la revisión o confirmación del escritor.

Recuerde la respuesta y utilícela en el paso 5.

## Paso 4: Crear una rama (solo cambios de documentación)

Antes de tocar cualquier archivo, cree una nueva rama de Git y desprotéjala. Rama de la rama predeterminada actual (`main`), no la rama que esté desprotegida.

Si el usuario ya ha creado y asignado un nombre a una rama, utilícela en su lugar.

Asigne un nombre a la rama `{writer}-{short-kebab-case-description}`, donde `{writer}` es el nombre en minúsculas del paso 1 y la descripción se deriva de la solicitud (por ejemplo `courtney-share-automations`, `alina-webhook-update`). Sea breve: unas pocas palabras.

Si el árbol de trabajo no está limpio con cambios no confirmados del trabajo no relacionado, detenga e informe al usuario en lugar de ramificarlo. En Windows, las diferencias de final de línea pueden hacer que casi todos los archivos parezcan modificados, por lo que debe consultar con `git diff --ignore-cr-at-eol --stat` antes de decidir que el árbol no está limpio.

Este comando nunca confirma, inserta ni abre una solicitud de extracción. El usuario revisa y hace todo eso.

## Paso 5: Actualizar la documentación (solo cambios en la documentación)

Siga las reglas permanentes de este repositorio (`CLAUDE.md` / `AGENTS.md`):

* **Busque artículos de candidatos primero.** Busque `help/` artículos existentes en los que el contenido pueda caber y muestre una lista de clasificación corta con un motivo de una línea para cada uno. Pregunte al usuario a dónde pertenece antes de redactar el borrador. Solo sugerir un nuevo artículo si no cabe.
* **Modo de revisión.** Utilice la respuesta del paso 3:
  * **Aprobar cada cambio:** Por cada archivo de ayuda `.md`, muestre el texto nuevo y el anterior y lo que planea cambiar; después, espere a que se apruebe explícitamente antes de editar.
  * **Realice los cambios y agregue comentarios COMPROBAR:** El usuario ha renunciado a proponer antes de editar para esta ejecución. Realice las ediciones directamente de un artículo a la vez y agregue un comentario de `CHECK ME` (formato abajo) junto a todo lo que necesite la revisión del escritor: detalles sin confirmar, juicios sobre redacción o ubicación y cualquier cosa que haya inferido en lugar de leer en el origen. A continuación, resuma cada cambio en la respuesta para que el usuario pueda revisar la diferencia.
* Aplique los estándares de calidad de escritura del repositorio a todo lo que escriba y combine la estructura, los niveles de encabezado y la terminología del artículo que lo rodea.

Reglas adicionales para este comando:

* No invente detalles técnicos (nombres de campo exactos, ámbitos de permisos, pasos) que no estén en el subproceso de Slack o en la especificación vinculada. Si algo no está confirmado, márquelo con un comentario de HTML que use el nombre del escritor en ejecución **en mayúsculas**: `<!-- COURTNEY CHECK ME: confirm the exact permission scope before publishing -->`, `<!-- ALINA CHECK ME: ... -->`, `<!-- LISA CHECK ME: ... -->`, `<!-- BECKY CHECK ME: ... -->`. Nunca uses el nombre de otro escritor, ni uses una llamada visible. No se debe representar en la página publicada.
* **Marcas y tablas:** Los comentarios de HTML no funcionan dentro de una tabla. Si un indicador pertenece a una fila o celda de tabla, coloque el comentario en su propia línea inmediatamente **después de la tabla** y asigne un nombre a la fila o celda a la que hace referencia, por ejemplo `<!-- BECKY CHECK ME: "Scopes" row - confirm the default value -->`.
* Para un archivo de artículo completamente nuevo, siga las convenciones de este repositorio: no se fabrican `exl-id`/`TQID` en frontmatter y convierta el archivo a CRLF/no-BOM después de crearlo (la herramienta `Write` toma el valor predeterminado de LF).
* Conecte cualquier página nueva a todos los archivos de navegación aplicables, no solo a uno: el elemento principal `TOC.md` del área de producto (que controla la navegación publicada) y cualquier índice de contenido o página de aterrizaje que vincule a artículos de este tipo. Confirme que la entrada se encuentra en el mismo nivel de anidación que los artículos del mismo nivel más cercanos en cada uno.
* Los artículos existentes utilizan extremos de línea CRLF. La herramienta `Edit` puede producir errores en las coincidencias multilínea en los archivos CRLF, por lo que debe realizar cambios multilínea con un script que lea y escriba bytes y convierta `\n` en `\r\n` y, a continuación, confirmar con `git diff --ignore-cr-at-eol --stat` que solo han cambiado las líneas deseadas.
* Si el usuario comparte una captura de pantalla, utilícela para confirmar las etiquetas exactas y resolver los indicadores `CHECK ME` abiertos. Es material de referencia y no entra en el artículo a menos que el usuario lo diga.
* Deje todos los cambios sin confirmar. Nunca ejecute `git commit` o `git add`, aunque se le pida a la tarea intermedia que &quot;finalice&quot;.

## Paso 6: Crear el problema de Workfront

Proyecto: `https://experience.adobe.com/#/@adobeinternalworkfront/so:hub-Hub/workfront/project/556dcacc004cf72bceea638467cdc2e0/tasks`, ID `556dcacc004cf72bceea638467cdc2e0`. Confirme que se resuelve (por ejemplo, con `insights_summarize_object` o `insights_find_workfront_data`) antes de crear el problema. Si no es así, deténgase y dígaselo al usuario.

Crear un **problema** (objectType `issue`), no una tarea. Antes de la llamada de creación, llame a `read_workflow_docs` con `workfront://tools/create-any-object` y `workfront://knowledge/issue/create`.

| Campo | Valor |
|---|---|
| `name` | `{Writer} - {short request title}` |
| `projectID` | `556dcacc004cf72bceea638467cdc2e0` |
| `assignedToID` | el ID de usuario del escritor del paso 1 (la persona que ejecutó este comando) |
| `description` | ver más abajo |

No hay ningún formulario personalizado de documentación del producto, por lo que no debe establecer `categoryID`, fechas de vista previa, restricciones, notas de la versión ni `DE:` campos. No configures a un padre.

El `description` contiene:

1. El resumen del paso 2 (lo que se solicita, detalles clave, tiempo, preguntas abiertas).
2. Un vínculo al hilo de Slack.
3. Solo si se han realizado cambios en el documento: el nombre de la rama y la ruta relativa al repositorio de cada artículo creado o cambiado (uno por línea, con `(new)` después de nuevos artículos y archivos de índice o índice incluidos). Diga claramente que los cambios no están confirmados.

Mantenga la descripción por debajo de 4000 caracteres. Si el resumen es demasiado largo, acórtelo y diga en la descripción que la solicitud completa está en el hilo de Slack.

## Paso 7: volver a confirmar con el usuario

Informe claramente:

* A quién identificó como redactor y cómo (usuario de Workfront, comprobación cruzada de Slack o el usuario se lo dijo).
* El nombre del problema, la dirección URL y los campos que haya establecido, incluido el usuario asignado.
* Si se han realizado cambios en el documento: el nombre de la rama, qué archivos ha cambiado y qué ha agregado, y que no hay nada confirmado, insertado o abierto como solicitud de extracción.
* Si solo se solicitó el problema: que no se realizaron cambios en la rama o el documento.
* Cualquier cosa de la que no estuvieras totalmente seguro - Slack o la wiki inaccesible, artículo objetivo ambiguo, coincidencia de escritor poco clara, o cualquier detalle que se marcó en lugar de adivinar.
