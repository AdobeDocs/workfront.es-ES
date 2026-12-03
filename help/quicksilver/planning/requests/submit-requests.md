---
title: Envío de solicitudes de Planificación de Workfront de Adobe
description: Una vez que alguien comparta un vínculo a un formulario de solicitud con usted desde una página de tipo de registro en Planificación de Workfront de Adobe, puede añadir una solicitud para crear registros para el tipo de registro asociado al formulario de solicitud.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 635045c5-17e6-483e-912b-4e9617571137
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/-ksnbkmFi7s42lp3Fnb6uVaO3JCseU48W9VSacVY-GI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '3300'
ht-degree: 4%
---
# Enviar solicitudes de Planificación de Workfront de Adobe para crear registros

<!--update title when there will be more functionality added to the Planning requests, besides creating records-->


<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Después de que un administrador de espacio de trabajo cree un formulario de solicitud para un tipo de registro en Adobe Workfront Planning, puede utilizar el formulario para enviar solicitudes que crearán registros para el tipo de registro asociado al formulario.

Puede enviar una solicitud de Workfront Planning desde las siguientes áreas:

* Desde el área Solicitudes de Workfront o desde el widget Mis solicitudes en Inicio.
* Desde un vínculo directo al formulario de solicitud compartido.
* Desde la página de tipo de registro, cuando se añade un nuevo registro enviando una solicitud. Para obtener más información, consulte [Crear registros](/help/quicksilver/planning/records/create-records.md).

En este artículo se describe cómo puede enviar una solicitud para agregar nuevos registros a un tipo de registro desde el área Solicitudes de Workfront o desde un vínculo compartido.

Los administradores de Workspace pueden crear formularios de solicitud que puede utilizar, como usuario o como persona externa, para enviar solicitudes a los tipos de registro de Planning. Las solicitudes crean registros para el tipo de registro asociado al formulario de solicitud.

Para obtener información sobre cómo un administrador del área de trabajo puede crear un formulario de solicitud y asociarlo a un tipo de registro, vea [Crear y administrar un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Paquete de Adobe Workfront</p></td> 
   <td> 
<p>Cualquier Workfront o flujo de trabajo con un paquete de Planning</p> 
O
<p>Cualquier planificación de Workfront cuando se compra como producto independiente</p> 
 </tr> 
  <tr> 
   <td role="rowheader"><p>Licencia de Adobe Workfront</p></td> 
   <td><p>Cualquiera</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licencia de planificación de Adobe</p></td> 
   <td><p>Cualquiera</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configuración de nivel de acceso</p></td> 
   <td> <p>Debe agregar un tipo de licencia de flujo de trabajo y de Planning al nivel de acceso cuando tenga un flujo de trabajo y un paquete de Planning a la vez</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Permisos de objeto</p></td> 
   <td>   <p>Permisos de visualización o superiores para un espacio de trabajo y tipo de registro, si es un usuario de Workfront</p>  </td> 
  </tr>  
</tbody> 
</table>

Para obtener más información acerca de los requisitos de acceso de Workfront, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

Para poder enviar una solicitud a un formulario de solicitud de Workfront Planning, debe disponer de los siguientes elementos:

* Debe existir lo siguiente en Workfront Planning:

  * Un espacio de trabajo
  * Un tipo de registro
  * Un formulario de solicitud asociado a un tipo de registro.

    Para obtener más información, consulte [Crear un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

* El formulario de solicitud debe compartirse para que pueda acceder a él. Se dan los siguientes escenarios:

  * Internamente, el formulario debe compartirse con los usuarios que tengan permisos de Vista o superiores del espacio de trabajo.

    Los usuarios de Workfront pueden acceder al formulario desde un vínculo o encontrarlo en el área de solicitudes de Workfront.

  * Externamente, compartiendo un vínculo al formulario de registro con personas externas que no tienen cuenta de Workfront.

    Los usuarios de Workfront también pueden acceder al vínculo compartido con personas externas.

* Si se comparte con un vínculo, el vínculo al formulario no debe caducar.

## Consideraciones sobre el envío de solicitudes a Workfront Planning

* Solo puede editar una solicitud enviada antes de crear un registro a partir de ella. Una vez creado el registro, ya no puede editar la solicitud enviada.
* Cada solicitud enviada crea un registro para el tipo de registro asociado al formulario que utiliza, si el formulario no está asociado a una aprobación o si la aprobación ha sido concedida por todos los aprobadores.
* Los registros creados al enviar formularios de solicitud son idénticos a los registros agregados mediante cualquier otro método en Workfront Planning.

  Para obtener más información, consulte [Crear registros](/help/quicksilver/planning/records/create-records.md).
* Los registros creados al enviar formularios de solicitud están conectados a la solicitud original. No se puede quitar esta conexión.
* Puede ver los registros creados y las solicitudes utilizadas para crearlos en las siguientes áreas:
  * Área de solicitudes en Workfront.
  * En un campo conectado de una página de tipo registro en Workfront Planning cuando se agrega la solicitud como registro conectado.
  * En un campo conectado del área de Detalles de un registro en Workfront Planning cuando se agrega la solicitud como registro conectado.

  >[!TIP]
  >
  >Puede ver el nombre de la solicitud en el campo Asunto del área Solicitudes de Workfront o en el campo Conexión de solicitud original de Workfront Planning.

* Las solicitudes de Planning enviadas solo son visibles en la nueva experiencia de solicitud. No puede ver solicitudes de Planning en la experiencia de solicitudes heredadas.

  Para obtener más información, consulte [Crear y enviar solicitudes](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).
* Existen limitaciones en la forma en que se muestran ciertos tipos de campo en un formulario de solicitud o en la página de detalles de la solicitud después de enviar un formulario.

  Para obtener más información, consulte [Crear y administrar un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

* Cuando se envía un formulario de solicitud para crear registros a partir de un tipo de registro global, los nuevos registros se guardan en el tipo de registro principal o secundario, dependiendo de desde dónde se envíen.

  <!--
   Depending on which environment you use to submit requests and create records,
   -->
  Cuando se envían formularios para formularios de solicitud asociados a tipos de registro global, se dan los siguientes casos:

  * Cuando se envía un formulario de solicitud desde la página de un tipo de registro global secundario, el registro se muestra en la página de tipo de registro secundario. Los usuarios también verán el nuevo registro en la página del tipo de registro principal si tienen acceso para ver el espacio de trabajo secundario.
  * Cuando se envía un formulario de solicitud desde la página de tipo de registro principal o se utiliza cualquier otro método descrito en este artículo, los registros se muestran en la página de tipo de registro principal.
  * Si el campo **Workspace** está disponible en el formulario de solicitud y el usuario elige manualmente un área de trabajo específica a la que agregar el registro, el registro se guardará en ese espacio, independientemente de si el formulario se seleccionó desde las páginas de tipo de registro principal o secundario.

  <!--
   * In the Production environment:
        * If you submit a request form associated with a global record type using any method described in this article, the records display in the primary record type's page. 
   -->

  Para obtener más información, vea [Información general sobre el tipo de registro entre espacios de trabajo](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

* Puede compartir una solicitud con otros una vez que se haya enviado.

  Para obtener más información, consulte [Compartir solicitudes de Planning](/help/quicksilver/planning/requests/share-requests.md).


<!--
Not sure how to change the request status, but dev also said: Changing the names of the statuses might lead to some inconsistency between unified-approvals-service and intake-approvals-flow.
-->

## Envíe una solicitud a Workfront Planning en el área de solicitudes de Workfront

{{step1-to-requests}}

1. Activar la configuración **Usar nueva experiencia**, en la esquina superior derecha de la pantalla.
Al activar esta configuración, los formularios de solicitud de Workfront Planning estarán disponibles en el área **Solicitudes** de Workfront.

   >[!TIP]
   >
   >
   >Para poder ejecutar solicitudes de Workfront Planning en esta área, debe cumplir las siguientes condiciones:
   >
   >* Su compañía ha adquirido una licencia de Workfront Planning.
   >
   >* Tiene acceso para ver al menos un espacio de trabajo.

1. Haga clic dentro de **¿Qué solicitud desea enviar?** cuadro de diálogo para abrir una lista de formularios de solicitud

   O

   <span class="preview">En el entorno de vista previa, haga clic en **Solicitud** dentro del cuadro de conversación. </span>
1. Select un formulario de solicitud de la lista o empiece a escribir su nombre y, a continuación, selecciónelo cuando aparezca en la lista.

   Se abrirá una ventana con el nombre del formulario de solicitud en la parte superior.

   >[!TIP]
   >
   >Las colas de solicitudes de Workfront contienen el nombre de la cola y el nombre del formulario en la lista de solicitudes. Los formularios de solicitudes de Planning solo muestran el nombre del formulario en la lista de solicitudes.

1. Actualice el campo **Asunto**. Nombre de la solicitud. Este campo es obligatorio.
1. Actualice el campo **Nombre**. Este es el nombre del registro futuro.

   >[!TIP]
   >
   >El campo **Nombre** es único para su organización y podría mostrar una etiqueta diferente en su instancia de Workfront. El campo es el campo principal del registro.

1. Actualice los campos restantes del formulario de solicitud. Los campos con un asterisco rojo son obligatorios.

   >[!TIP]
   >
   >Los valores de los campos de registro conectados dependientes están limitados por las reglas de dependencia entre los registros. Para obtener más información, consulte [Administrar conexiones dependientes](/help/quicksilver/planning/architecture/manage-dependent-connections.md).
   >
   ><span class="preview">Cuando hay un conflicto en los valores seleccionados de un campo dependiente en el formulario de solicitud, debe resolverlo antes de guardar el formulario.</span>

1. (Opcional y condicional) Haga clic en **Rellenar formulario** para adjuntar un archivo y hacer que AI rellene el formulario con información incluida en el archivo. <!--Workfront fills in the fields on the form based on information from previous requests.-->

   >[!TIP]
   >
   >* Su organización debe permitir que **AI Form Fill** se encuentre en el área de Preferencias del sistema para poder usar la capacidad Rellenar formulario.
   >
   >     Para obtener instrucciones, consulte [Usar el relleno de formulario con tecnología de IA para rellenar una solicitud mediante avisos o documentos](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
   >
   >* <span class="preview">Si el administrador del espacio de trabajo agregó un aviso predeterminado al formulario de solicitud, AI rellenará el formulario con información basada en las reglas establecidas en el aviso predeterminado.
   >
   >     Para obtener más información, consulte [Crear y administrar un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).



1. (Condicional) Si su organización permite **Rellenar formulario AI**, puede cargar documentos como mensajes. AI utiliza estos documentos para rellenar el formulario, y puede aceptar o rechazar las sugerencias de AI antes de enviar la solicitud.


   Para obtener instrucciones, consulte [Usar el relleno de formulario con tecnología de IA para rellenar una solicitud mediante avisos o documentos](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
1. Haga clic en **Enviar**.

   El formulario de solicitud se cerrará y volverá al área **Solicitudes**.

   El formulario se enviará y se producirán los siguientes eventos:

   * Si el formulario de solicitud no estaba asociado a una aprobación, esta se agrega a la lista Solicitudes del área Solicitudes de Workfront y al widget Mis solicitudes de Inicio, y se agrega un nuevo registro al tipo de registro asociado al formulario.

     Los siguientes campos muestran la información de solicitud y registro en el área Solicitudes y en el widget Mis solicitudes de Inicio:

     * **Asunto**: El nombre de la solicitud original tal como se agregó en el área de solicitudes. No puede ocultar ni quitar el campo **Asunto** de la lista de solicitudes. El nombre tiene un vínculo que abre la página de solicitud en Planning.
     * **Objeto creado**: El nombre del registro que se creó a partir de la solicitud tal como se muestra en Planning. El nombre del objeto Creado tiene un vínculo que abre el registro creado a partir de la solicitud.
     * **Tipo de objeto**: Nombre del área de trabajo y tipo de registro donde se crearon registros a partir de la solicitud en Planning.
     * **Estado**: El estado del objeto de solicitud. Para obtener más información sobre los estados de solicitudes, consulte [Ver solicitudes enviadas](/help/quicksilver/manage-work/requests/create-requests/locate-submitted-requests.md).
     * **Formulario de solicitud**: Nombre del formulario de solicitud asociado al tipo de registro en Planning.
     * **Estado del objeto creado**: El estado del registro creado.

   * Si el formulario de solicitud estaba asociado a una aprobación, esta se agregará a la lista de solicitudes en el área de solicitudes de Workfront y al widget Mis solicitudes con un estado de **Revisión pendiente**. Un nuevo registro se agrega a la página de tipo de registro sólo después de que los aprobadores lo hayan aprobado.

     Para obtener más información, vea [Agregar una aprobación a un formulario de solicitud](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

   * Puede agregar el campo de conexión **Solicitud original** a un tipo de registro en Planning para mostrar el nombre de la solicitud original que creó un registro. Para obtener más información, consulte [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).
   * La solicitud solo es visible para el propietario, el aprobador y las personas que tienen al menos permisos de visualización en el espacio de trabajo. Los administradores de Workfront pueden ver todas las solicitudes enviadas a cualquier espacio de trabajo del sistema.
   * Recibirá una notificación en la aplicación y por correo electrónico que le avisa de que la solicitud se ha enviado correctamente o que se ha enviado para su revisión.
   * Si el formulario de solicitud estaba asociado a una aprobación, los aprobadores reciben una notificación en la aplicación y por correo electrónico para revisar y aprobar la solicitud.

     Hay un vínculo a la solicitud en la confirmación de correo electrónico o la notificación de aprobación.

1. (Opcional) Haga clic en **Ver su solicitud** en el mensaje de confirmación o en el nombre de la solicitud en la lista para abrir la solicitud, o haga clic en el icono **X** para cerrar la confirmación.
1. (Opcional) Para administrar la forma en que se muestra la información en la lista de solicitudes, actualice los siguientes elementos de vista para la lista:

   * Ver
   * Filtro
   * Columnas
   * Agrupación
   * Formatear celdas
   * Altura de la fila

   Para obtener más información, consulte [Usar listas mejoradas](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

1. Haga clic en el nombre de una solicitud en la lista.

   Se abre la página de detalles de la solicitud.

   ![Solicitar página con comentario](assets/new-request-page-with-comment.png)

1. (Opcional) Escriba un comentario en el área **Comentarios**.
1. (Opcional y condicional) Si la solicitud está esperando aprobación y la ha abierto, haga clic en el icono **Más** ![Menú más](assets/more-menu.png) a la derecha del nombre de la solicitud y, a continuación, haga clic en **Editar** o haga doble clic en los campos de la solicitud para editarlos.

   >[!NOTE]
   >
   >
   >* La edición de una solicitud solo es posible cuando aún no se ha creado un registro y la solicitud está pendiente de aprobación.
   >* Algunos campos son de solo lectura y no se pueden editar.
   >* Ya no puede editar una solicitud después de crear un registro a partir de ella.
   >* <span class="preview">Cuando hay un conflicto en los valores seleccionados de un campo dependiente en la solicitud, debe resolverlo antes de guardar la solicitud.</span>

1. (Opcional) Después de editar la solicitud, haga clic en **Enviar cambios**.
1. (Condicional) Si el formulario de solicitud no está asociado a una aprobación, o si la solicitud se ha aprobado, haga clic en el nombre de la solicitud y, a continuación, haga clic en el nombre del registro en el campo **Objeto creado**.

   La página del registro se abre en Workfront Planning.

   >[!TIP]
   >
   >* Si el campo principal del registro no se actualizó en el formulario de solicitud, el nombre del registro en el campo Registro de la solicitud se mostrará como **Sin título**.
   >
   >* Si el formulario de solicitud está asociado a una aprobación, esta debe concederse antes de que pueda acceder al registro desde la página de solicitud. El registro no se crea hasta que se concede la aprobación.
   >  Para obtener información acerca de cómo aprobar solicitudes, vea [Aprobar una solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/approve-request.md).

1. (Opcional) Haga clic en el nombre de **Tipo de registro**.

   La página de tipo de registro se abre en Workfront Planning.

<!-- 
Moved from line 223, just after the "For information, see [Use enhanced lists]..." This is due to rendering bug.
Removing this as this is covered at a higher level in the Use enhanced lists article: 
1. (Optional) From the requests list, do any of the following:
   * Click **Filters** and start adding conditions for what requests you want to view in the Requests list. 
      ![Editing filters in the Requests area](assets/filters-editing-box-in-requests-planning-tab.png)
      You can filter by the following fields:  
      * **Workspace**: The workspace the request form is associated with.
      * **Object type**: The record type the request form is associated with.
      * **Entry date**: The date when the request was submitted.
      * **Request form**: The name of the request form used to submit the request.
      * **Status**: The status of the request.
      * **Entered by**: The name of the user who added the request. If the request was added by someone outside of Workfront, the **Entered by** field shows `N/A`.
      You can have multiple filters joined by either **And** or **Or**.
      The request list is filtered automatically, as you add the filter conditions.  
   * Click **Columns** to open the **Fields visibility and order** box, then hide, show, or rearrange the columns in the request list. 
      >[!TIP]
      >
      >You cannot add any more columns. 
      ![Columns editing box in Requests area](assets/columns-editing-box-in-requests-planning-tab.png)
   * Click the **+** icon in the upper-right corner of the request list to open the **Column manager** and add or remove columns in the requests list. 
-->

## Enviar una solicitud de Planning desde una página de tipo de registro

Puede enviar una solicitud cuando agregue nuevos registros desde una página de tipo de registro.

{{step1-to-planning}}

1. Haga clic en la tarjeta de un espacio de trabajo y, a continuación, en la tarjeta de un tipo de registro al que tenga acceso para crear registros.
1. En cualquier vista de la página de tipo de registro, haga clic en Nuevo registro y, a continuación, haga clic en **Enviar una solicitud**.

   >[!TIP]
   >
   >Los formularios de solicitud deben crearse y publicarse antes de que la opción **Enviar una solicitud** se agregue a la capacidad **Nuevo registro**.

1. Haga clic en **Continuar**.

1. (Condicional) Si el tipo de registro tiene más de un formulario de solicitud, haga clic en el formulario de solicitud que desee utilizar en el cuadro **Nueva solicitud**.

   Se abrirá el formulario de solicitud.
1. Comience a introducir toda la información en todos los campos disponibles

   O haga clic en **Rellenar formulario** para que AI lo rellene por usted. Workfront rellena los campos del formulario en función de la información de solicitudes anteriores.

   >[!TIP]
   >
   >Si su organización permite **rellenar formulario de IA** en el área de Preferencias del sistema, puede cargar los documentos como mensajes. AI utiliza estos documentos para rellenar el formulario, y puede aceptar o rechazar las sugerencias de AI antes de enviar la solicitud.
   >
   >Para obtener instrucciones, consulte [Usar el relleno de formulario con tecnología de IA para rellenar una solicitud mediante avisos o documentos](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).


1. Haga clic en **Enviar solicitud**.

   Se envía la solicitud.

1. (Opcional) Haga clic en una de las siguientes opciones:

   * **Envíe otra solicitud** para abrir un nuevo formulario.
   * **Vea su solicitud** para abrir su nueva solicitud.
   * El icono **X** en la esquina superior derecha del cuadro para volver a la página de tipo de registro.

   Si su solicitud no tiene asociada ninguna aprobación, se ha agregado un registro al tipo de registro seleccionado en el paso 2. <!--accurate??-->


## Envíe una solicitud a Workfront Planning desde un vínculo compartido a un formulario de solicitud

La información de esta sección se aplica solo a las personas que envían una solicitud desde un vínculo compartido y que pueden no tener una cuenta de Workfront.

Las personas externas no pueden acceder a las áreas internas de Workfront, como **Solicitudes** o **Hogar**.

1. Vaya al vínculo compartido con usted desde un tipo de registro de Workfront Planning.

1. Actualice los campos disponibles en el formulario. Los campos con asterisco son obligatorios.

   >[!TIP]
   >
   >   Si el campo **Asunto** está disponible, no será visible en Workfront Planning una vez enviada la solicitud.
   >
   >Se recomienda actualizar tantos campos de la solicitud como sea posible para que el nuevo registro sea identificable cuando se añada al tipo de registro en Workfront Planning.

1. Haga clic en **Enviar**.

   El formulario se enviará y recibirá una confirmación.

   Si el formulario está asociado a una aprobación, debe aprobarse antes de crear un registro.

1. (Opcional) Haga clic en **Enviar otra solicitud** para agregar otra solicitud utilizando el mismo vínculo compartido.

   * Si el formulario de solicitud no estaba asociado a una aprobación, esta se agrega a la lista Solicitudes del área Solicitudes de Workfront y al widget Mis solicitudes de Inicio, y se agrega un nuevo registro al tipo de registro asociado al formulario. Esto solo está disponible cuando inicia sesión en Workfront.

   * Si el formulario de solicitud estaba asociado a una aprobación, la solicitud se agrega a la lista Solicitudes en el área Solicitudes de Workfront y al widget Mis solicitudes con el estado Pendiente de revisión. Un nuevo registro se agrega a la página de tipo de registro sólo después de que todos los aprobadores lo hayan aprobado. Esto solo está disponible cuando inicia sesión en Workfront.

     Para obtener más información, vea [Agregar una aprobación a un formulario de solicitud](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

     >[!IMPORTANT]
     >
     >Solo puede ver las solicitudes enviadas por usted o por cualquier otra persona a los espacios de trabajo para los que tiene al menos permisos de Vista. Los administradores de Workfront pueden ver todas las solicitudes enviadas a cualquier espacio de trabajo del sistema.

   * Recibirá una notificación en la aplicación y por correo electrónico que le avisa de que la solicitud se ha enviado correctamente o que se ha enviado para su revisión.
   * Si el formulario de solicitud estaba asociado a una aprobación, los aprobadores reciben una notificación en la aplicación y por correo electrónico para revisar y aprobar la solicitud.

     Una vez aprobada la solicitud y creado el registro, los campos de fecha Aprobado por y Aprobado muestran información sobre la aprobación en el registro.

1. (Opcional) Haga clic en **Ver su solicitud** para abrir la solicitud en Workfront.

   O

   Haga clic en [Enviar otra solicitud](https://pulsar.devtest.workfront-dev.com/intake/6740a1ff44bf3a5600cf4481/request) para abrir el formulario de solicitud y agregar uno nuevo.

   Se abre la página de detalles de la solicitud.

   ![Solicitar página con comentario](assets/new-request-page-with-comment.png)

1. (Opcional) Escriba un comentario en el área **Comentarios**.
1. (Condicional) Si el formulario de solicitud no está asociado a una aprobación, o si la solicitud se ha aprobado, haga clic en el nombre de la solicitud y, a continuación, haga clic en el nombre del registro en el campo **Objeto creado**.

   La página del registro se abre en Workfront Planning.

   >[!TIP]
   >
   >* Si no se agregó el nombre del registro al formulario de solicitud, el nombre del registro en el campo Registro de la solicitud se mostrará como **Sin título**.
   >
   >* Si el formulario de solicitud está asociado a una aprobación, esta debe concederse antes de que pueda acceder al registro desde la página de solicitud.

1. (Opcional) Haga clic en el nombre de **Tipo de objeto**.

   La página de tipo de registro se abre en Workfront Planning.

## Crear una solicitud copiando una solicitud existente

Puede copiar una solicitud en la lista de solicitudes de Workfront, luego editar los detalles y enviarla como una solicitud nueva.

Esto solo está disponible en la nueva experiencia de solicitud.

Copiar una solicitud de Planning existente y enviarla como una nueva es similar a copiar una solicitud de Workfront existente.

Para obtener más información, consulte [Copiar y enviar solicitudes](/help/quicksilver/manage-work/requests/create-requests/copy-and-submit-requests.md).

## Crear borradores y solicitudes a partir de borradores existentes

Puede crear un borrador de una solicitud, luego volver al borrador y enviarlo como solicitud más adelante.

Esto solo está disponible en la nueva experiencia de solicitud. Crear borradores y solicitudes a partir de borradores existentes en Workfront Planning es idéntico a crearlos a partir de Adobe Workfront.

Para obtener más información, consulte [Crear solicitudes a partir de borradores](/help/quicksilver/manage-work/requests/create-requests/create-requests-from-drafts.md).

## Eliminar borradores o solicitudes enviadas

Puede eliminar las solicitudes enviadas o sus borradores al utilizar la experiencia de nuevas solicitudes.

Al eliminar una solicitud de Planning, se producen los siguientes problemas:

* La solicitud no se puede recuperar.
* El registro creado a partir de la solicitud no se elimina.
* Los borradores eliminados no se pueden recuperar. No hay registros asociados a borradores.

Eliminar solicitudes de Planning de una lista es similar a eliminar solicitudes de Workfront.

Para obtener más información, consulte [Eliminar una solicitud enviada o un borrador de solicitud](/help/quicksilver/manage-work/requests/create-requests/delete-request-draft.md).

Para suprimir una solicitud de Planning después de abrirla:

1. Abra una solicitud de Planning haciendo clic en su nombre en la lista Solicitudes.
1. Haga clic en el icono **Más** ![Menú más](assets/more-menu.png) a la derecha del nombre de la solicitud y, a continuación, haga clic en **Eliminar**.
1. Haga clic en **Eliminar** en el cuadro **Eliminar permanentemente** para confirmar.

   La solicitud se elimina y no se puede recuperar.







