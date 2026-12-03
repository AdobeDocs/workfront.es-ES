---
product-area: requests
navigation-topic: create-requests
title: Creación y envío de solicitudes
description: En Adobe Workfront, el trabajo planificado se representa mediante proyectos y tareas. Sin embargo, es posible que se trabaje en un entorno en el que el trabajo no planificado (en forma de solicitudes aleatorias) pueda llegar en cualquier momento. Workfront proporciona un flujo de trabajo para dar cabida a este tipo de entorno mediante el uso de colas de solicitudes.
author: Alina
feature: Work Management
exl-id: 8b023a3d-326d-4d63-9e1e-8171553a9e23
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/6meiGiiAKIASHWC5a8p7WnQ9W1JY0xL71LsUqbAAukY
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '2953'
ht-degree: 68%
---
# Crear y enviar solicitudes

<!--Audited: 03/2026-->

<!--
<p>(NOTE: Linked to the UI - do not change/ remove; THIS IS NOW SPLIT IN THREE ARTICLES>> MAKE SURE THE TRANSITION TO THE OTHER TWO IS CLEAR SINCE THIS IS LINKED TO UI)</p>
<p>(NOTE: this article is linked from Submitting Workfront Requests from Salesforce) </p>
-->

<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

En Adobe Workfront, el trabajo planificado se representa mediante proyectos y tareas. Sin embargo, es posible que se trabaje en un entorno en el que el trabajo no planificado, en forma de solicitudes, pueda llegar en cualquier momento. Workfront proporciona un flujo de trabajo para dar cabida a este tipo de entorno mediante el uso de colas de solicitudes.

Después de crear una solicitud en una cola de solicitudes, puede asignarla para que se complete o puede convertirla en una tarea o un proyecto.\
Para obtener más información sobre la conversión de problemas en una tarea o proyecto, consulte el artículo [Información general sobre la conversión de problemas en Adobe Workfront](../../../manage-work/issues/convert-issues/convert-issues.md).

Puede crear una solicitud de Workfront de las siguientes maneras:

* Desde cero como se describe en este artículo.
* A partir de borradores. Para obtener más información, consulte [Crear solicitudes a partir de borradores](../../../manage-work/requests/create-requests/create-requests-from-drafts.md).
* A partir de una solicitud existente, copiando y enviando una copia. Para obtener más información, consulte [Copiar y enviar solicitudes](../../../manage-work/requests/create-requests/copy-and-submit-requests.md).

Si su empresa ha adquirido Adobe Workfront Planning, también puede crear una solicitud de Workfront Planning desde cero de las siguientes maneras:

* Desde un vínculo a un formulario de solicitud de Workfront Planning.

* Desde un formulario de solicitud de Workfront Planning en el área de solicitudes de Workfront.

Las solicitudes de Planning crean registros en Workfront Planning.

Para obtener más información, consulte la sección [Crear solicitudes mediante un formulario de solicitud de Workfront Planning](#create-requests-using-a-workfront-planning-request-form) en este artículo.

En este artículo se describe cómo crear y enviar solicitudes de Workfront mediante colas de solicitudes de Workfront.

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
 <tbody> 
  <tr> 
   <td role="rowheader">Paquete de Adobe Workfront</td> 
   <td> <p>Cualquier paquete de flujo de trabajo o Workfront</p>
   <p>Debe tener cualquier paquete de Adobe Workfront Planning para crear solicitudes de Planning</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licencia de Adobe Workfront</td> 
   <td> <p>Workfront Contributor o superior</p>
   <p>Solicitud Workfront o superior</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configuraciones de nivel de acceso</td> 
   <td> <p>Editar acceso a Problemas</p>  </td> 
  </tr>  
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos para utilizar colas de solicitudes

La información de esta sección hace referencia a las colas de solicitudes de Workfront. Para obtener información acerca de los formularios de solicitud de Planning, vea [Crear y administrar un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

La persona con la función de administrador de Workfront debe crear colas de solicitudes y ponerlas a disposición de los usuarios para que puedan utilizar esta funcionalidad. Un usuario con licencia de Planificador y con acceso de edición a proyectos y permisos de administración para un proyecto específico también puede crear colas de solicitudes.

Para obtener información sobre la creación de colas de solicitudes, consulte el artículo [Crear una cola de solicitudes](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

Una persona con la función de administrador de Workfront debe crear los siguientes componentes de una cola de solicitudes:

* Un proyecto en estado Actual, publicado como cola de solicitudes de ayuda.
* Temas de colas.\
  Para obtener más información, consulte el artículo [Crear temas de colas](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

* Reglas de enrutamiento\
  Para obtener más información, consulte el artículo [Crear reglas de enrutamiento](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).

* (Opcional) Grupos de temas.\
  Para obtener más información, consulte el artículo [Crear grupos de temas](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md).

* (Opcional) Formulario personalizado de solicitud.\
  Para obtener más información, consulte el artículo [Crear un formulario personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

* (Opcional) Proceso de aprobación de la solicitud.\
  Para obtener más información, consulte el artículo [Crear un proceso de aprobación para elementos de trabajo](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).

## Crear solicitudes y generar borradores en la aplicación web de Workfront

Al crear una solicitud en la aplicación web de Workfront, Workfront la guarda como borrador antes de enviarla. Workfront crea un borrador en cuanto se selecciona la cola de solicitudes y se empieza a introducir información sobre esta.

Puede seguir enviando la solicitud o puede completar toda la información que tenga disponible y salir de ella para terminarla más tarde. Workfront guarda el borrador de la solicitud que ha iniciado.

Puede encontrar solicitudes redactadas en las siguientes áreas de las siguientes experiencias de solicitud:

* Nueva experiencia de solicitud: La lista de solicitudes. Los borradores son solicitudes con el estado Borrador.
* Experiencia de solicitud heredada: la carpeta Borradores de la lista de solicitudes.

>[!IMPORTANT]
>
>Tenga en cuenta lo siguiente al trabajar con borradores:
>
>* Workfront no crea solicitudes de borrador cuando las envía desde una aplicación de terceros, como cuando las envía por correo electrónico a Workfront o las crea con cualquier otra aplicación. Cuando envía una solicitud desde fuera de la aplicación web de Workfront, se guarda en la sección Enviada.
>* Si la estructura de una cola de solicitudes cambia, ya no se puede acceder a los borradores existentes. Por ejemplo, si se quita un tema de la cola o se añade un grupo de temas, los borradores guardados ya no estarán accesibles.
>
>* Los borradores nunca se eliminan. Se mantienen en Workfront hasta que los envía y se convierten en solicitudes enviadas o las elimina.

Para obtener información sobre la creación de solicitudes a partir de borradores existentes, consulte [Crear solicitudes a partir de borradores](../../../manage-work/requests/create-requests/create-requests-from-drafts.md). Para obtener información acerca de cómo eliminar borradores de solicitudes, vea también [Eliminar un borrador de solicitud o solicitud enviado](../../../manage-work/requests/create-requests/delete-request-draft.md).

Para crear una solicitud en la aplicación web de Workfront:

{{step1-to-requests}}

1. (Opcional y condicional) Select cambió el ajuste **Cambiar a una nueva experiencia** en la parte superior derecha de la pantalla.

1. (Condicional) Si está usando la experiencia de solicitud heredada, haga clic en **Nueva solicitud** en la esquina superior derecha de la página.

   >[!TIP]
   >
   >* Puede acceder a la opción Nueva solicitud desde cualquier sección del área Solicitudes.
   >* La opción Nueva solicitud se atenúa cuando no tiene acceso para crear problemas.

   Se abre el cuadro **Nueva solicitud**.

1. (Condicional) Si ha cambiado a la nueva experiencia, siga uno de estos procedimientos:

   * Select es una de las rutas o formularios de la cola de solicitudes de Workfront
   * Haga clic en el cuadro de conversación en la parte superior de la página
   * <span class="preview">En el entorno de vista previa, haga clic en **Solicitud** en el cuadro de conversación.</span>

     Al hacer clic en el cuadro de conversación, aparece una lista desplegable que muestra primero las colas y los formularios utilizados más recientemente. Select uno de la lista o empiece a escribir y seleccione la cola o el formulario cuando aparezca.

     >[!TIP]
     >
     >La lista incluye tanto las colas de solicitud de Workfront como los formularios de solicitud de Workfront Planning.

1. (Condicional) Si ha cambiado a la nueva experiencia, seleccione los grupos de temas y los temas de la cola y continúe actualizando el formulario.

   En la experiencia heredada, haga clic dentro del campo **Tipo de solicitud** y realice una de las siguientes acciones:

   * En la sección **Rutas recientes**, seleccione una que haya utilizado recientemente para abrir una cola de solicitudes. Una ruta de acceso incluye la cola de solicitudes, los grupos de temas y el tema de la cola que se ha enviado recientemente. Las tres últimas rutas se muestran de forma predeterminada.

     >[!NOTE]
     >
     >Workfront guarda una ruta solo cuando realmente se le ha enviado una solicitud. No crea rutas para las solicitudes en borrador.

     ![Lista de rutas recientes y colas de solicitud al introducir una nueva solicitud](assets/list-of-recent-paths-and-request-queues-when-entering-new-request-nwe-350x295.png)

   * En la sección **Colas de solicitudes**, seleccione una cola de solicitudes.
   * Introduzca una palabra clave que pertenezca a una ruta a la que se haya accedido anteriormente para buscar una cola de solicitudes.

     Por ejemplo, si tiene una cola de solicitudes llamada “Servicio de asistencia” con un grupo de temas llamado “Ubicación” y un tema de colas llamado “Remoto”, puede escribir “remoto” y se mostrarán todas las colas de solicitudes que contengan “remoto” en cualquier elemento de su ruta.

     >[!TIP]
     >
     >Cuando se escribe un nombre que contiene un carácter especial, la cola de solicitudes, el tema de la cola o el grupo de temas se muestran incluso cuando se omite escribir el carácter.

     ![Solicitar resultados de búsqueda en cola con resultados resaltados](assets/request-queue-search-findings-with-highlighted-results-350x210.png)

     La lista de colas de solicitud disponibles y las rutas recientes se actualiza dinámicamente para incluir solo las rutas que contienen la palabra clave resaltada en los resultados.

     Los resultados de la búsqueda se muestran en las siguientes áreas:

     <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
       <tr> 
        <td role="rowheader">Colas de solicitudes</td> 
        <td>Colas de solicitudes que contienen la palabra clave en su nombre</td> 
       </tr> 
       <tr> 
        <td role="rowheader">Solicitar rutas</td> 
        <td> <p>Rutas (que incluyen colas de solicitudes, grupos de temas y temas de cola) que contienen la palabra clave en cualquiera de los nombres de sus elementos</p> </td> 
       </tr> 
      </tbody> 
     </table>

   >[!TIP]
   >
   >* Las 200 primeras colas de solicitudes se muestran de forma predeterminada en orden alfabético.
   >* El nombre de la cola de solicitudes es el nombre del proyecto que se ha publicado como cola de solicitudes de ayuda.
   >* La descripción del proyecto configurado como cola de solicitudes seleccionada se muestra a la derecha del nombre de la cola de solicitudes.
   >   
   >Para obtener más información sobre la publicación de un proyecto como cola de solicitudes de ayuda, consulte el artículo [Crear una cola de solicitudes](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

1. (Condicional) Si envía la solicitud desde la experiencia de Nueva solicitud y su organización permite **Rellenar formulario** con tecnología de IA, puede cargar documentos, correos electrónicos o vínculos a otros objetos (proyectos, tareas o problemas) cuando se le solicite. AI utiliza estos elementos para rellenar el formulario, y puede aceptar o rechazar las sugerencias de AI antes de enviar la solicitud.


   Para obtener instrucciones, consulte [Usar el relleno de formulario con tecnología de IA para rellenar una solicitud mediante avisos o documentos](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).

1. En el formulario **Nueva solicitud**, realice una de las siguientes acciones:

   * (Condicional) Seleccione un borrador disponible en el mensaje de notificación que se muestra en el campo Tipo de solicitud.

     Esta área solo se muestra si ha guardado borradores antes sin enviarlos.

     Los tres borradores más recientes de tres temas de cola diferentes se muestran de forma predeterminada.

     ![Nuevos borradores después de eliminar el área de solicitud](assets/new-drafts-after-new-request-area-was-removed-350x162.png)

   * Comience a introducir una nueva solicitud en la cola seleccionada.

     Un nuevo borrador se guardará automáticamente en la sección **Borradores** después de que empiece a escribir información para la nueva solicitud y asigne un nombre a la solicitud en el campo Asunto.

1. (Opcional) Si la cola de solicitudes incluye grupos de temas, seleccione el nombre del grupo de temas en el primer campo desplegable. De lo contrario, seleccione un tema de la cola.

   >[!TIP]
   >
   >Al pasar el puntero por encima de un grupo de temas o un tema de la cola, el campo Descripción aparece a la derecha. Contiene información adicional sobre el grupo de temas o el tema de la cola.
   >
   >
   >![Mostrar descripción del tema de la cola al enviar la solicitud](assets/show-description-on-queue-topic-when-submitting-request-nwe-350x81.png)
   >

   Puede tener hasta 10 niveles de grupos de temas integrados en la cola de solicitudes.\
   Para obtener más información sobre la creación de grupos de temas, consulte el artículo [Crear grupos de temas](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md). Para obtener más información sobre la creación de temas de la cola, consulte el artículo [Crear temas de la cola](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

   >[!TIP]
   >
   >Si ha seleccionado un borrador o una ruta anterior, los grupos de temas y los temas de la cola ya están seleccionados. Puede seleccionar otro diferente, si es necesario.

1. Según los campos que haya habilitado la persona con rol de administrador de Workfront en la sección **Nuevos campos de problema** de la subpestaña **Detalles de la cola** del proyecto, podría encontrar cualquiera de los siguientes campos al enviar una nueva solicitud:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"><strong>Asunto</strong> </td> 
      <td>Especifique un nombre para la solicitud. Este campo es obligatorio.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Descripción</strong> </td> 
      <td>Especifique una descripción para la solicitud.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>URL</strong> </td> 
      <td> <p>Especifique una dirección URL que pueda estar relacionada con la solicitud.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Prioridad</strong> </td> 
      <td> <p>Especifique una prioridad para la solicitud. La prioridad debe definir la rapidez con la que cree que se debe resolver esta solicitud. Las opciones predeterminadas son: </p> 
       <ul> 
        <li>Ninguno</li> 
        <li>Bajo </li> 
        <li>Normal</li> 
        <li>Alto</li> 
        <li>Urgente</li> 
       </ul> <p>El administrador del sistema puede modificar los nombres de las prioridades.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Gravedad</strong> </td> 
      <td> <p>Especifique una gravedad para la solicitud. La gravedad debe definir el impacto que esta solicitud tiene en su trabajo en caso de que no se resuelva a tiempo. Las opciones predeterminadas son:</p> 
       <ul> 
        <li>Cosmético</li> 
        <li>Causa confusión</li> 
        <li>Error con solución</li> 
        <li>Error sin solución</li> 
        <li>Error fatal</li> 
       </ul> <p>El administrador del sistema puede modificar los nombres de las gravedades.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Contacto principal</strong> </td> 
      <td>El contacto principal de una solicitud es de forma predeterminada usted, ya que es la persona indicada para responder a cualquier pregunta relacionada con la solicitud. Sin embargo, puede cambiarlo por cualquier otro usuario de Workfront.</td> 
     </tr> 
     <tr data-mc-conditions="QuicksilverOrClassic.Quicksilver"> 
      <td role="rowheader"><strong>Asignaciones</strong> </td> 
      <td> <p><span>Especifique el nombre de un usuario activo, función o equipo al que se debe asignar la solicitud.</span> </p> <p>Solo puede especificar un equipo.</p>

   <p> Según la configuración de la cola de solicitudes, es posible que solo pueda asignar uno o dos tipos de recursos a la solicitud, en lugar de los tres (por ejemplo, puede que solo pueda asignar la solicitud a los usuarios).</p>

   <p>Si una regla de enrutamiento también está asociada a la cola de solicitudes y enruta automáticamente la solicitud a un tipo diferente de recurso (por ejemplo, un equipo), la solicitud se asigna tanto a la entidad que especifique manualmente al enviar la solicitud (usuarios) como al recurso especificado en la regla de enrutamiento (el equipo). </p>

   <p> Para obtener más información, consulte los siguientes artículos:</p> 
      <ul> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Crear una cola de solicitudes</a> </p> </li> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md" class="MCXref xref">Crear reglas de enrutamiento</a> <br> </p> </li> 
      </ul> </p>

   <p><span>Recomendamos utilizar reglas de enrutamiento para las colas de solicitudes de modo que se puedan enrutar automáticamente a los recursos apropiados.</span> </p> </td> 
     </tr>

   <tr> 
      <td role="rowheader"><strong>Horas planificadas</strong> </td> 
      <td> <p>Calcule cuántas horas tardaría esta solicitud en completarse.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Fecha de inicio planificada</strong> </td> 
      <td> <p>Especifique la fecha en la que debe comenzar el trabajo en esta solicitud.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Fecha planificada de finalización</strong> </td> 
      <td>Especifique la fecha en la que desea que se resuelva esta solicitud.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Estado</strong> </td> 
      <td>El estado predeterminado de una nueva solicitud es "Nuevo". Es posible que el administrador del sistema haya cambiado el nombre de este estado. También puede cambiar el estado a otro en este menú desplegable.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Documentos</strong> </td> 
      <td> <p>Añada documentos a su solicitud. </p> <p> Según la configuración de la cola de solicitudes, la sección Documentos podría mostrarse antes o después de los campos personalizados. </p> <p>Los documentos que se cargan en Workfront se almacenan durante 24 horas en un borrador de solicitud. Después, debe volver a adjuntarlos cuando vuelva a editar y enviar el borrador. Los documentos vinculados desde unidades externas se guardan en el borrador de forma permanente. </p> 
      <p>Según el tipo de almacenamiento de documentos que haya seleccionado el administrador de Workfront para su entorno, los documentos adjuntos a las solicitudes se añaden a lo siguiente:</p>
      <ul><li>Para las solicitudes que utilizan el almacenamiento de Workfront, los documentos se agregan a la sección Documentos de la solicitud recién creada.</li>
      <li>Para las solicitudes que utilizan el almacenamiento en la nube de Adobe, los documentos se agregan a una carpeta recién creada con el mismo nombre que la solicitud, añadida automáticamente a la solicitud durante el proceso de envío. </li></ul>
      <p>Es posible que la instancia de Workfront no tenga ambos tipos de almacenamiento de documentos.</p>
      <p>El tipo de almacenamiento de problema y solicitud se hereda del proyecto. </p>
      <p>Para obtener más información, vea <a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">Información general sobre la administración de documentos de proyectos y objetos relacionados</a>.</p> 
      </td> 
     </tr> 
    </tbody> 
   </table>

1. (Opcional) Si el administrador de Workfront ha asociado un formulario personalizado a la cola de solicitudes o al tema de la cola, especifique los campos dentro del formulario personalizado.

   Los formularios personalizados son diferentes para cada instancia de Workfront.

1. (Opcional y condicional) En cualquier momento mientras escribe la solicitud, haga clic en [!UICONTROL **Descartar borrador**] si desea eliminar el borrador que se crea automáticamente. Esto elimina el borrador que no se puede recuperar. Se mostrará un mensaje de confirmación para confirmar que lo está eliminando.

1. (Opcional) Haga clic en [!UICONTROL **Deshacer**] en el mensaje de confirmación si desea revertir la acción y conservarlo.

1. Realice una de las siguientes acciones:

   * Haga clic en **Enviar** si está listo para enviar la solicitud. La solicitud se guarda en la sección Enviada. En función de la regla de enrutamiento de la cola de solicitudes, esta solicitud puede redirigirse a un proyecto diferente al designado como cola de solicitudes. Para obtener información acerca de las reglas de enrutamiento, consulte [Crear reglas de enrutamiento](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).

     O

     Haga clic en **Cerrar** si no estás listo para enviarlo y puede volver y terminarlo más adelante. La solicitud se guardará en la sección Borradores y estará disponible la próxima vez que envíe una solicitud para esta cola de solicitudes.

     ![Enviar, cerrar, descartar botón de borrador en nueva solicitud](assets/nwe-submit-close-discard-draft-buttons-on-new-request-350x340.png)

   Al enviar la solicitud, el borrador se eliminará automáticamente y no se podrá restaurar.

   Las solicitudes enviadas se enumeran en la sección **Enviadas** del área de Solicitudes, al utilizar la experiencia heredada. Si utiliza la nueva experiencia, las solicitudes enviadas por Workfront se muestran en la lista de solicitudes.

   >[!NOTE]
   >
   >Tenga en cuenta lo siguiente en relación con la lista de solicitudes de la nueva experiencia de solicitud:
   >
   >* Puede filtrar la lista por tipo de objeto.
   >
   >* Los borradores se encuentran en la misma lista que las solicitudes enviadas.

   Para obtener información acerca de cómo direccionar las solicitudes de entrada, consulte el artículo [Administración de solicitudes de trabajo y equipo](../../../people-teams-and-groups/work-with-team-requests/manage-work-and-team-requests.md).

   Para obtener información sobre cómo buscar solicitudes enviadas o redactadas, vea también [Ver solicitudes enviadas](../../../manage-work/requests/create-requests/locate-submitted-requests.md).

## Creación de solicitudes desde fuera de Workfront

Puede compartir un vínculo directo a una cola de solicitudes cuando envíe una nueva solicitud e incrustarla en otras aplicaciones. Los usuarios que acceden a este vínculo desde la web o desde otras aplicaciones también deben iniciar sesión con una cuenta activa de Workfront para poder acceder a esta cola y enviar solicitudes a la misma.

Para obtener más información, consulte [Compartir un vínculo a una cola de solicitudes](../../../manage-work/requests/create-requests/share-link-to-request-queue.md).

## Creación de solicitudes por correo electrónico en Workfront

Si la cola de solicitudes está habilitada para recibir solicitudes por correo electrónico, puede enviarlas por correo electrónico directamente a la dirección de correo electrónico asociada a la cola.

El texto del cuerpo del correo electrónico se añade como descripción de la solicitud.

>[!NOTE]
>
>El formato de HTML se elimina cuando la solicitud entra en Workfront, pero las firmas y el contenido del hilo Responder a existente no se eliminan y aparecen en la descripción de la solicitud.

Para obtener información acerca de cómo habilitar una cola de solicitudes para recibir solicitudes por correo electrónico, consulte [Permitir que los usuarios envíen un problema por correo electrónico a un proyecto de cola de solicitudes](../../../manage-work/requests/create-requests/enable-email-issues-into-projects.md).

## Creación de solicitudes con la aplicación móvil de Workfront

Puede enviar solicitudes mediante la aplicación móvil en su smartphone. Puede crear una nueva solicitud y enviarla a las colas de solicitudes a las que tiene acceso de visualización en la aplicación web.

Para obtener información sobre el envío de solicitudes a través de la aplicación móvil, consulte la sección Solicitudes en los artículos:

* [Adobe Workfront para Android](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-android.md#requests)
* [Adobe Workfront para iOS](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-ios.md#requests)

## Creación de solicitudes desde otras aplicaciones

Puede enviar solicitudes utilizando cualquier aplicación que se haya integrado con Workfront:

* Puede crear una integración personalizada entre Workfront y otra aplicación que le permita enviar solicitudes a Workfront desde la otra aplicación.\
  Para obtener más información acerca de las integraciones de Workfront personalizadas, consulte el artículo [Integraciones de Adobe Workfront](../../../administration-and-setup/configure-integrations/workfront-integrations-1.md).

## Creación de solicitudes mediante un formulario de solicitud de Workfront Planning

Puede agregar una solicitud de Workfront Planning mediante un formulario de solicitud de Planning. Si agrega solicitudes de Workfront Planning, puede crear registros de Planning si el formulario de solicitud está aprobado o si no requiere aprobación.

Su organización debe adquirir un paquete de Workfront Planning para poder enviar solicitudes de Planning.

Para obtener más información, consulte los siguientes artículos:

* [Crear y administrar un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).
* [Envíe solicitudes de Adobe Workfront Planning para crear registros](/help/quicksilver/planning/requests/submit-requests.md).

## Localizar solicitudes enviadas

Para obtener información sobre cómo buscar solicitudes enviadas o redactadas, consulte [Ver solicitudes enviadas](../../../manage-work/requests/create-requests/locate-submitted-requests.md).
