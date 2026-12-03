---
user-type: administrator
product-area: system-administration;setup
navigation-upperic: configure-locations
title: Configuración de colaboradores de IA
description: Como administrador de Adobe Workfront, puede configurar los colaboradores de IA y asignarlos a proyectos y tareas.
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: c38801ee-9750-4ffb-a912-cdcccfc7c60a
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 36439072c82a799e02dc30103292c16a65a52a46
workflow-type: tm+mt
source-wordcount: '2681'
ht-degree: 2%
---
# Configuración de colaboradores de IA

<!--
becky check me: Added the Preview notice below because this article now has highlighted content for the new Add Collaborator page. Confirm the Preview and release dates and remove the notice and the preview highlighting when the feature is GA.
-->

<div class="preview">La información resaltada en esta página hace referencia a funcionalidades que aún no están disponibles de forma general. Solo está disponible en el entorno de vista previa para todos los clientes.</div>

Los colaboradores de IA son una forma de incorporar agentes de IA en sus proyectos, tareas y problemas. Puede configurar un colaborador de IA y, a continuación, asignarlo como lo haría con un usuario.

Por ejemplo, puede configurar un colaborador de IA de tipo revisor con directrices de marca y, a continuación, asignar ese colaborador para que revise un documento.

Los tipos de AI Collaborator disponibles incluyen:

* Revisor de IA: cree un colaborador con marcas o Adobe Brand Intelligence y, a continuación, asígnelo como revisor en los recursos.

  Para obtener más información, consulte [Introducción al Revisor de IA de Workfront](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/wf-ai-reviewer.md).

* Agente de trabajo: cree un colaborador con tecnología de Adobe CX Coworker, utilice un colaborador creado previamente o conecte un agente desde una plataforma externa admitida y, a continuación, asigne al colaborador a una tarea o problema para completar los elementos de trabajo.

  Para obtener más información, vea [Usar agentes de trabajo](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

  Para obtener más información sobre Adobe CX Enterprise Coworker, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md).

Las licencias utilizadas por los colaboradores de IA no se facturan. Si su organización tiene 200 licencias de Workfront y crea un colaborador de IA, se utilizan 201 licencias, pero solo se facturan 200.

* Coordinador del proyecto: un colaborador listo para usar que supervisa el estado del proyecto y envía actualizaciones de proyecto, sin necesidad de configurar un agente externo.

  Para obtener más información, vea [Usar el colaborador del coordinador del proyecto](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

<!--
becky check me: Added the next section to describe the new Add Collaborator page, based on screenshots. Please check:
1. The page title (Add Collaborator) and the three group names: Custom Collaborators, Adobe Native Collaborators, Ready to use.
2. The card names: Review agent, Project coordinator, Intake coordinator, CX Coworker. The Production environment sections still use the names AI Reviewer, Work Agent, and Project Coordinator. Confirm the terms to use for each environment. Work Agent is not a term in Preview, so the Preview sections do not use it.
5. Added Production environment and Preview environment sections to each procedure, because the new UI is in Preview only. Confirm the heading names and that the Production steps still match the product.
3. The Ready to use collaborators: Metadata Manager, Production Specialist, Version Comparer, Context Summarizer. Confirm whether these are live and whether more display below the screenshot (for example, Resource PTO Detector).
4. What the Ready to use toggle does (creates the collaborator? requires a name, access level, and groups?). The screenshot shows only On/Off toggles.
-->

<div class="preview">

En el entorno de vista previa, la página **Agregar colaborador** reemplaza la selección de un tipo de colaborador (Revisor, Agentes de trabajo o Coordinador de proyectos) seguido de **Continuar** que se usa en el entorno de producción. La página organiza las opciones en las siguientes áreas:

* **Colaboradores personalizados**: Conecte un agente desde otra plataforma (**Conecte un agente de terceros**) o conecte un agente que haya creado en el Creador de agentes de Adobe (**Conectar un agente personalizado**).
* **Colaboradores nativos de Adobe**: Select es uno de los colaboradores que Adobe proporciona: **Agente de revisión**, **Coordinador del proyecto**, **Coordinador de admisión** o **CX Coworker**. Cada tarjeta muestra el tipo de trabajo que realiza el colaborador, como revisiones, proyectos o tareas/problemas.
* **Listo para usar**: active un colaborador creado previamente, como administrador de metadatos, especialista en producción, comparador de versiones o generador de resumen de contexto, con un conmutador.

Para obtener descripciones de los colaboradores creados previamente, consulte [Configurar colaboradores de IA creados previamente](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

</div>


## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] paquete</td> 
   <td><p>Select, Prime o Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licencia</td> 
   <td><p>[!UICONTROL Standard]</p>
  </tr> 
  <tr> 
   <td>Configuraciones de nivel de acceso</td> 
   <td>[!UICONTROL Administrador del sistema] o Administrador de grupo</span></td> 
  </tr> 
  </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

* [Para revisores de IA](#for-ai-reviewers)
* [Para agentes de trabajo](#for-work-agents)

### Para revisores de IA:

* Su organización debe tener registrado un Contrato de IA de Adobe Gen firmado.

  Para obtener más información, consulte [Firmar el acuerdo de IA general de Adobe](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md#sign-the-adobe-gen-ai-agreement) en el artículo Asistente de IA en Workfront.
* Debe tener configurada una marca en Workfront para poder utilizarla para un revisor de IA.

  Para obtener instrucciones, consulte [Crear y administrar marcas para el revisor de IA](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-a-brand.md).
* Para utilizar Adobe Brand Intelligence como revisor de IA, su organización debe utilizar la experiencia de revisión y aprobación unificadas en Workfront.

  Para obtener más información, consulte [Introducción a la revisión y aprobación unificadas](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md).

### Para agentes de trabajo

Los requisitos previos dependen del origen del agente:

* Adobe Native: Para utilizar CX Enterprise Coworker Collaborator, su organización debe tener Adobe CX Enterprise Coworker habilitado. No es necesario configurar un agente en una plataforma externa ni proporcionar credenciales de plataforma externa.
* Plataforma externa o agente personalizado: configure el agente en la plataforma a la que planea conectarse antes de crear el agente de trabajo en Workfront.

>[!NOTE]
>
>Nuestro objetivo es conectar con cualquier proveedor de agentes, de modo que si el proveedor que está utilizando no es compatible actualmente con los agentes de trabajo, póngase en contacto con el equipo de la cuenta para obtener ayuda.

## Crear nuevo revisor de IA

Los revisores de IA se pueden configurar para que utilicen marcas de Workfront o Adobe Brand Intelligence.

* **Marcas**: Las marcas se crean en Workfront. Puede crear marcas en Workfront cargando archivos de PDF que contengan las directrices de marca o introduciendo manualmente elementos de marca.
* **Adobe Brand Intelligence**: cuando un colaborador de IA revisa un recurso mediante Adobe Brand Intelligence, puede ver los comentarios realizados por el revisor de IA en Frame.io.


{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. Haga clic en **Nuevo colaborador** en la esquina superior derecha de la pantalla.
1. En el entorno Producción, haz clic en **Revisor** y luego haz clic en **Continuar**.

   O

   <span class="preview">En el entorno de vista previa, en la página **Agregar colaborador**, en **Colaboradores nativos de Adobe**, haga clic en **Revisar agente**.</span>

1. En el campo Nombre del colaborador, introduzca un nombre para el colaborador. Este es el nombre que aparece en la lista de usuarios asignados disponibles en una tarea.
1. Select especifica si el colaborador utilizará una marca o Adobe Brand Intelligence para sus críticas.
1. (Condicional) Si AI Collaborator va a utilizar una marca, seleccione la marca y las directrices de marca que utilizará.
1. Haga clic en **Guardar**.

## Configuración de un agente de trabajo

Los agentes de trabajo son agentes que se pueden asignar a tareas o problemas en Workfront. Configure el agente de trabajo con un nombre, un nivel de acceso y otros detalles, y asígnelo a una tarea como asignaría a un usuario.

Como los agentes de trabajo son agentes, sus acciones y capacidades se configuran donde se configuran los agentes. Los agentes de trabajo pueden ser agentes de trabajo pregenerados, agentes que utilizan Coworker o pueden ser de una plataforma externa compatible como Copilot Studio, Claude, OpenAI y IBM.

>Los agentes de trabajo se pueden asignar a tareas o problemas.

Las licencias utilizadas por los agentes de trabajo no se facturan. Si su organización tiene 200 licencias de Workfront y crea un agente de trabajo, se utilizan 201 licencias, pero solo se facturan 200.

Para obtener una lista de prácticas recomendadas al crear un agente para trabajar como agente de trabajo, consulte [Prácticas recomendadas para crear un agente para un agente de trabajo](#best-practices-for-creating-an-agent-for-a-work-agent).

* [Configuración de un agente de trabajo en el entorno de producción](#configure-a-work-agent-in-workfront)
* [Configuración de un colaborador en el entorno de vista previa](#configure-a-collaborator-in-the-preview-environment)
* [Prácticas recomendadas para crear un agente para un agente de trabajo](#best-practices-for-creating-an-agent-for-a-work-agent)

### Configuración de un agente de trabajo en el entorno de producción {#configure-a-work-agent-in-workfront}

{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. Haga clic en **Nuevo colaborador** en la esquina superior derecha de la pantalla.
1. Select **Agentes de trabajo** y después haga clic en **Continuar**.
1. En el campo Nombre del colaborador de IA, introduzca un nombre para el colaborador. Este es el nombre que aparece en la lista de usuarios asignados disponibles en una tarea.
1. En el campo Descripción de AI Collaborator, introduzca una descripción del propósito del colaborador o de las acciones que realiza.
1. En el campo Nivel de acceso, seleccione un nivel de acceso para este colaborador. Este nivel de acceso controla lo que puede hacer el colaborador, del mismo modo que un nivel de acceso controla lo que un usuario puede hacer.
1. (Opcional) En el campo Grupos, seleccione los grupos a los que se asociará el agente de trabajo.

   >[!NOTE]
   >
   >Si es administrador de un grupo, este campo sólo muestra los grupos para los que es administrador. Los administradores de grupo deben seleccionar al menos un grupo.

1. En el área **Elegir el origen del agente**, seleccione si desea utilizar Adobe Native, conectar un agente creado en una plataforma común como Copilot o utilizar un agente personalizado.
1. (Condicional) Si selecciona Adobe Native, seleccione el Collaborator que desee utilizar: CX Enterprise Coworker Collaborator o un colaborador de IA creado previamente, como Intake Coordinator. Para obtener más información sobre los colaboradores creados previamente, incluidas las descripciones, consulte [Configuración de colaboradores de IA creados previamente](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >Después de activar un colaborador de IA generado previamente, se tarda unos 30 segundos en aprovisionar. Aparece un indicador de número hasta que el Colaborador esté listo.

1. (Condicional) Si utiliza un agente de una plataforma común, introduzca los detalles de autenticación de la plataforma del agente:

   | Plataforma | Autenticación requerida |
   |---|---|
   | Agentes gestionados de Claude | Clave API antrópica<br>Id. de agente<br>Id. de entorno |
   | Copilot Studio | Secreto del canal web |
   | IBM watsonx Orchestrate | URL del servicio<br>Clave de API<br> ID del agente |
   | Agentes OpenAI | Clave de API <br>ID de agente |
   | Libros de reproducción de Writer | Clave de API </br>ID de guía de estrategias |

1. Haga clic en **Probar conexión**. Esto le permite saber si la conexión se ha configurado correctamente.
1. En el área **Después de que el colaborador finalice su trabajo, puede**, activar las acciones que desea que realice el colaborador.

   * Enviar notificación: el agente realiza un comentario en el flujo de actualización, etiquetando al usuario que solicitó el trabajo, asignó al agente o es propietario del proyecto.
   * Cargar documentos basados en texto
   * Marcar tarea como completada
   * Escribir campos de tarea: Select especifica los formularios y campos en los que el agente puede escribir.
   * Escribir campos de proyecto: Select especifica los formularios y campos en los que el agente puede escribir.

1. Haga clic en **Guardar**.

### Configuración de un colaborador en el entorno de vista previa {#configure-a-collaborator-in-the-preview-environment}

<div class="preview">

{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. Haga clic en **Nuevo colaborador** en la esquina superior derecha de la pantalla.
1. En la página **Agregar colaborador**, haga clic en el tipo de colaborador que desea configurar:

   * Para conectar un agente desde una plataforma como Copilot Studio, Claude, OpenAI, IBM o Writer, en **Colaboradores personalizados**, haga clic en **Conectar un agente de terceros**.
   * Para conectar un agente que creó en Adobe Agent Builder, en **Colaboradores personalizados**, haga clic en **Conectar un agente personalizado**.
   * Para usar un colaborador que proporciona Adobe, en **Colaboradores nativos de Adobe**, haga clic en **CX Coworker** o en **Coordinador de admisión**.

1. En el campo Nombre del colaborador de IA, introduzca un nombre para el colaborador. Este es el nombre que aparece en la lista de usuarios asignados disponibles en una tarea.
1. En el campo Descripción de AI Collaborator, introduzca una descripción del propósito del colaborador o de las acciones que realiza.
1. En el campo Nivel de acceso, seleccione un nivel de acceso para este colaborador. Este nivel de acceso controla lo que puede hacer el colaborador, del mismo modo que un nivel de acceso controla lo que un usuario puede hacer.
1. (Opcional) En el campo Grupos, seleccione los grupos a los que estará asociado el colaborador.

   >[!NOTE]
   >
   >Si es administrador de un grupo, este campo sólo muestra los grupos para los que es administrador. Los administradores de grupo deben seleccionar al menos un grupo.

1. (Condicional) Si ha seleccionado un colaborador nativo de Adobe, no necesita proporcionar credenciales de plataforma externa. Para obtener más información sobre los colaboradores nativos de Adobe, incluidas sus descripciones, consulte [Configuración de colaboradores de IA pregenerados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >Después de activar un colaborador de IA generado previamente, se tarda unos 30 segundos en aprovisionar. Aparece un indicador de número hasta que el Colaborador esté listo.

1. (Condicional) Si seleccionó **Conectar un agente de terceros**, especifique los detalles de autenticación de la plataforma del agente:

   | Plataforma | Autenticación requerida |
   |---|---|
   | Agentes gestionados de Claude | Clave API antrópica<br>Id. de agente<br>Id. de entorno |
   | Copilot Studio | Secreto del canal web |
   | IBM watsonx Orchestrate | URL del servicio<br>Clave de API<br> ID del agente |
   | Agentes OpenAI | Clave de API <br>ID de agente |
   | Libros de reproducción de Writer | Clave de API </br>ID de guía de estrategias |

1. (Condicional) Si seleccionó **Conectar un agente de terceros** o **Conectar un agente personalizado**, haga clic en **Probar conexión**. Esto le permite saber si la conexión se ha configurado correctamente.
1. En el área **Déclencheur**, revise cuándo comienza el colaborador con las tareas o problemas a los que está asignado. De forma predeterminada, el colaborador se inicia cuando se le asigna y el trabajo está listo para iniciarse. Para cambiar esto, haga clic en el icono **Editar** y seleccione un déclencheur. Para obtener más información, haga clic en **Cómo funcionan estos déclencheur**.
1. (Condicional) Si ha seleccionado un tercero o un agente personalizado, en el área **Después de que Collaborator finalice su trabajo, puede** activar las acciones que desea que realice el colaborador.

   * Enviar notificación: el agente realiza un comentario en el flujo de actualización, etiquetando al usuario que solicitó el trabajo, asignó al agente o es propietario del proyecto.
   * Cargar documentos basados en texto
   * Marcar tarea como completada
   * Escribir campos de tarea: Select especifica los formularios y campos en los que el agente puede escribir.
   * Escribir campos de proyecto: Select especifica los formularios y campos en los que el agente puede escribir.

1. Haga clic en **Guardar**.

</div>

Para obtener más información sobre los agentes de trabajo, incluido cómo asignarlos a tareas, vea [Usar agentes de trabajo](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

### Prácticas recomendadas para crear un agente para un agente de trabajo

Puede encontrar útiles las siguientes prácticas recomendadas al crear un agente para utilizarlo como agente de trabajo en Workfront. Para ver las prácticas recomendadas, haga clic en la sección de la aplicación donde está creando el agente.

+++ Claude

1. Vaya a Claude Console en [platform.claude.com](https://platform.claude.com/).
1. Cree una clave de API.
   1. En Claves de API, haga clic en **Crear clave** en la esquina superior derecha.
   1. Proporcione un nombre y una fecha de caducidad.
   1. Copie la clave y guárdela en un lugar seguro. Necesitará esta clave para configurar el agente de trabajo en Workfront.

1. Cree un entorno.
   1. En **Agentes administrados** > **Entornos**, haga clic en **Crear entorno** en la esquina superior derecha.
   1. Proporcione un nombre y un tipo de alojamiento, según corresponda.
   1. Configure los paquetes compartidos y los metadatos según sea necesario. Los entornos se pueden reutilizar en varios agentes y permiten compartir paquetes y metadatos.
      El ID de entorno aparece debajo del nombre del entorno en la esquina superior izquierda.

1. Cree un agente.
   1. En Agentes administrados > Agentes, haga clic en **Crear agente** en la esquina superior derecha.
   1. Proporcione un nombre, modelo, mensaje del sistema, habilidades y herramientas según corresponda. Sea descriptivo, ya que los agentes de trabajo pasan el contexto de la tarea a este agente, que luego ejecuta el trabajo.
      El ID del agente aparece debajo del nombre del agente en la esquina superior izquierda.

1. Configure el agente de trabajo en Workfront.
   1. Introduzca su clave de API, ID de entorno e ID de agente
   1. Haga clic en **Probar conexión** para verificarla.

1. Asigne el agente de trabajo a una tarea de Workfront.
   1. El agente de trabajo se activa una vez completadas todas las tareas predecesoras.

+++
<!--
+++ Copilot Studio


+++
-->

## Configurar un coordinador de proyecto

El coordinador del proyecto es un colaborador incorporado que supervisa el estado del proyecto y ayuda a mantener el trabajo en curso. A diferencia de los agentes de trabajo, el coordinador de proyectos no requiere que configure un agente externo.


{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. Haga clic en **Nuevo colaborador** en la esquina superior derecha de la pantalla.
1. En el entorno Producción, seleccione **Coordinador del proyecto** y haga clic en **Continuar**.

   O

   <span class="preview">En el entorno de vista previa, en la página **Agregar colaborador**, en **Colaboradores nativos de Adobe**, haga clic en **Coordinador del proyecto**.</span>

1. En el campo **Nombre de colaborador de IA**, escriba un nombre para Coordinador de proyectos. Este es el nombre que aparece como el colaborador en el proyecto.
1. (Opcional) En el campo **Descripción del colaborador de IA**, escriba una descripción de lo que hace el coordinador del proyecto para su propósito.
1. En el campo **Nivel de acceso**, seleccione un nivel de acceso para el Coordinador de proyectos. Este nivel de acceso controla lo que el colaborador puede hacer en los proyectos, del mismo modo que un nivel de acceso controla lo que un usuario puede hacer.
1. (Opcional) En el campo **Grupos**, seleccione los grupos a los que estará asociado el coordinador del proyecto.

   >[!NOTE]
   >
   >Si es administrador de un grupo, este campo sólo muestra los grupos para los que es administrador. Los administradores de grupo deben seleccionar al menos un grupo.

1. En el área **Acciones de coordinador**, especifique cómo enviará el coordinador del proyecto las actualizaciones. El coordinador del proyecto debe tener permiso para realizar estas acciones. Un coordinador de proyecto también puede realizar comentarios sobre el proyecto y sus tareas.

   Las actualizaciones de proyectos pueden incluir un resumen del progreso, el estado del proyecto, las tareas o aprobaciones vencidas o en riesgo, y los campos o asignaciones que faltan.

   * En el campo **Cadencia**, seleccione si el coordinador del proyecto enviará actualizaciones diaria o semanalmente.
   * (Condicional) Si seleccionó semanalmente, en el campo **Día**, seleccione el día de la semana en que se enviarán las actualizaciones.
   * En el campo **Hora**, seleccione la hora a la que se enviarán las actualizaciones.
   * En el campo **Zona horaria**, seleccione la zona horaria de la hora de actualización.
   * En el campo **Quién obtiene la actualización**, seleccione si la actualización va al propietario del proyecto o a las partes interesadas del proyecto. El valor predeterminado es el propietario del proyecto.

1. Haga clic en **Guardar**.

Después de guardar el Coordinador del proyecto, agregue el campo **Coordinador del proyecto** al encabezado del proyecto en las plantillas de diseño que utilizan los usuarios. Los usuarios no pueden asignar un coordinador de proyecto a un proyecto hasta que el campo esté disponible en el encabezado.

Para obtener instrucciones, vea [Personalizar encabezados de objeto mediante una plantilla de diseño](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-object-headers.md).

Para obtener más información sobre el coordinador de proyectos, incluido cómo asignarlo a proyectos, vea [Usar el colaborador del coordinador de proyectos](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

## Administrar colaboradores de IA

Puede editar, copiar y eliminar colaboradores de IA existentes.

>[!NOTE]
>
>Los administradores de grupos solo pueden ver e interactuar con los colaboradores de IA asociados con los grupos para los que son administradores. Si otros grupos también están asociados a un colaborador de IA determinado, un administrador de grupo puede verlo, pero no editarlo.

{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. (Condicional) Para editar un Collaborator, haga clic en el nombre del Collaborator que desee editar, realice las modificaciones que desee en la ventana Editar Collaborator y haga clic en **Guardar**.
1. (Condicional) Para eliminar un Collaborator, haga clic en el icono Eliminar ![Icono Eliminar](assets/delete-collaborator-icon.png) en la fila del AI Collaborator que desee eliminar y, a continuación, haga clic en **Eliminar**.
