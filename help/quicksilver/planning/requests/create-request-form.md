---
title: Creación y administración de un formulario de solicitud en Adobe Workfront Planning
description: Después de seleccionar un tipo de registro en el área de Adobe Workfront Planning, puede crear un formulario de solicitud y asociarlo a ese tipo de registro. A continuación, puede compartir un vínculo con otros usuarios internos o externos. Los usuarios con un vínculo al formulario pueden rellenar los valores de campo que contiene y, al enviarlo, pueden agregar un nuevo registro para el tipo de registro asociado a él.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 49f25b03-90bb-4317-9e48-289fd61df791
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/j4ZFzyPot9XkML8u1-kmO6x4lRR3X2SGBwfthepmir0'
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '3468'
ht-degree: 5%
---
# Crear y administrar un formulario de solicitud en Planificación de Workfront de Adobe

<!--update the metadata with real information when making this available in TOC and in the left nav-->

<!--this article needs to be re-built - the structure is odd; some of the information needs to move to other articles - like the approval information - there is a standalone approval article - move there-->

<!--take Preview and Production references at Production time-->


<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Puede crear un formulario de solicitud y asociarlo a un tipo de registro en Adobe Workfront Planning. A continuación, puede compartir el formulario con otros usuarios y estos pueden enviar solicitudes para crear registros de ese tipo.

Este artículo describe cómo un administrador del espacio de trabajo puede crear un formulario de solicitud asociado a un tipo de registro.

Para obtener información sobre cómo enviar una solicitud a un tipo de registro para crear un registro, consulte [Enviar solicitudes de Adobe Workfront Planning para crear registros](/help/quicksilver/planning/requests/submit-requests.md).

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
<ul> 
<li><p>Cualquier Workfront o flujo de trabajo con un paquete de Planning</p></li>
   O
<li><p>Cualquier paquete de Planning cuando se adquiere como producto independiente</p></li></ul>
   </td> </tr>
  <tr> 
   <td role="rowheader"><p>Licencia de Adobe Workfront</p></td> 
   <td><p>Workflow Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Licencia de planificación de Adobe</p></td> 
   <td><p>Estándar de planificación</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Configuración de nivel de acceso</p></td> 
   <td> <p>Debe agregar un tipo de licencia de flujo de trabajo y de Planning al nivel de acceso cuando tenga un flujo de trabajo y un paquete de Planning a la vez</p>   
</td> 
  </tr>  
  <tr> 
   <td role="rowheader"><p>Permisos de objeto</p></td> 
   <td>   <p>Administración de permisos de un espacio de trabajo o tipo de registro</p>  
   <p>Los administradores del sistema tienen permisos para todos los espacios de trabajo, incluidos los que no crearon</p>  </td> 
  </tr>  
</tbody> 
</table>

Para obtener más información acerca de los requisitos de acceso de Workfront, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Limitaciones de visualización de campos y valores en formularios de solicitud

Existen limitaciones en la forma en que se muestran ciertos campos en el formulario de solicitud y en la forma en que sus valores se muestran posteriormente en los registros o en la página de detalles de la solicitud después de enviar una solicitud.

Para obtener información sobre cómo enviar solicitudes de Workfront Planning, consulte [Enviar solicitudes de Adobe Workfront Planning para crear registros](/help/quicksilver/planning/requests/submit-requests.md).

* Las siguientes son limitaciones de la forma en que se muestran ciertos campos en los formularios de solicitud, los registros creados por un formulario de solicitud o en la página de detalles de la solicitud:

  * No se pueden agregar campos de los siguientes tipos a un formulario de solicitud:

    * Creado por, Última modificación por, Aprobado por
    * Fecha de creación, Fecha de la última modificación, Fecha de aprobación
    * ID de registro
    * Campos de búsqueda de objetos Workfront
    * Campos de búsqueda de registros conectados de Workfront Planning

* Las siguientes son diferencias entre la forma en que se muestran los formatos de campo en el generador de formularios de solicitud y el formato de los valores de los campos en el registro o en la página de detalles de la solicitud:

  * Los campos Moneda, Número y Porcentaje se muestran como un campo de texto de una sola línea en el generador de formularios.

    Sin embargo, el formato de campo se conserva y los valores de campo se muestran como moneda, números y porcentajes después de enviar la solicitud, en el tipo de registro y en la página de detalles de la solicitud.

* A continuación se describe cómo se muestran algunos valores de campo en los formularios de solicitud y en las páginas de detalles de solicitud:

  * No se conserva el formato especial de los campos Moneda, Número y Porcentaje. Por ejemplo, la precisión decimal no se conserva para los valores de estos campos en estas áreas.
  * Los valores del campo Personas se muestran como ID.
  * Los campos de fórmula que no hacen referencia a otros campos o cálculos no muestran ningún valor. Por ejemplo, un campo con una fórmula `STRING` muestra un valor &quot;N/A&quot;.
  * Los campos de fórmula que hacen referencia a los campos Moneda muestran los valores sin tener en cuenta los tipos de cambio.
  * Los valores de los campos de párrafo muestran un valor &quot;N/A&quot; en el formulario de solicitud y muestran etiquetas html en lugar del texto con formato en la página de detalles de la solicitud.

* No se pueden agregar formularios de solicitud a los tipos de registro global en el espacio de trabajo secundario.

  Para obtener más información, vea [Información general sobre el tipo de registro entre espacios de trabajo](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

## Creación de un formulario de solicitud

Para crear un formulario de solicitud, debe completar los siguientes pasos:

* Agregar un nuevo formulario y configurar sus campos y elementos de contenido
* Configure los ajustes del formulario para añadir aprobaciones y opciones de finalización para solicitudes futuras
* Publicar formulario

### Añadir un nuevo formulario

{{step1-to-planning}}

1. Haga clic en el espacio de trabajo donde desee añadir registros.

   El espacio de trabajo se abre y los tipos de registro se muestran como tarjetas.

1. Haga clic en una tarjeta de tipo de registro. Para obtener información acerca de cómo crear un tipo de registro, consulte [Crear tipos de registros](/help/quicksilver/planning/architecture/create-record-types.md).

   La página de tipo de registro se abre en la vista a la que se accedió por última vez. De forma predeterminada, se abre una página de tipo de registro en la vista de lista.

1. Haga clic en el menú **Más** ![Menú más](assets/more-menu.png) que se encuentra a la derecha del nombre del tipo de registro en el encabezado de la página y, a continuación, haga clic en **Crear formulario de solicitud** si está creando el formulario por primera vez. Haga clic en **Formularios de solicitud**.

   Se abre la página **Formularios de solicitud** y las solicitudes se muestran en la vista de lista.

   ![Página de formularios de solicitud](assets/request-forms-in-list-view.png)

1. Haga clic en **Nuevo formulario de solicitud** para agregar un nuevo formulario.

   Se abre el cuadro **Crear formulario de solicitud**.

1. En el cuadro **Crear formulario de solicitud**, actualice el nombre del formulario de solicitud. De manera predeterminada, el nombre del formulario es **Formulario sin título**. <!--check this; you logged a bug to rename it to 'Untitled request form' but was it fixed?-->
1. (Recomendado) Haga clic en el menú **Más** junto al nombre del formulario de solicitud y, a continuación, haga clic en **Cambiar nombre** para actualizar su nombre

   O

   <span class="preview">En el entorno de vista previa, haga clic dentro del campo nombre del formulario en el formulario de solicitud para actualizar el nombre.</span>
1. (Opcional) Agregue una **Descripción** para el formulario de solicitud.

   <!--Not possible yet: The Description is visible when you access the request form from the Requests area of Workfront.-->

1. Haga clic en **Crear**.

   El generador de formularios de solicitud del tipo de registro seleccionado se abrirá en la ficha **Formulario**.

   ![Modo de edición del formulario de solicitud de campañas](assets/campaigns-request-form-edit-mode.png)

   El formulario de solicitud contiene la siguiente información de forma predeterminada:

   * Campos de registro disponibles en la vista de tabla del tipo de registro seleccionado.

     Los campos contenidos en el formulario de solicitud serán visibles para todos los que envíen una solicitud a este tipo de registro.

   * **Sección predeterminada**: Este es el salto de sección predeterminado que Workfront aplica al formulario de solicitud. Todos los campos de registro se muestran en el área **Sección predeterminada**.
   * Campo **Asunto**: Campo que identificará la solicitud en Workfront. La configuración y el valor del campo **Subject** no se pueden editar.

     >[!NOTE]
     >
     >* El campo **Asunto** requiere un valor cuando esté visible en el formulario de solicitud. Sin embargo, puede quitar el campo **Subject** si es necesario, y los solicitantes no lo verán en el formulario cuando envíen la solicitud.
     >* Cuando falta el campo **Subject** en un formulario de solicitud, pero hay un campo Nombre para el nombre del registro futuro, se asigna automáticamente el mismo nombre a la solicitud que al registro creado.
     >* Cuando faltan los campos **Subject** y **Name** en el formulario de solicitud, se asigna un nombre a la solicitud según el siguiente patrón: `< Request form name > < Entry date of the request >`; el registro se denomina **Untitled**.
     >* Para ver la información del campo **Subject** en Workfront Planning, puede agregar el campo de conexión **Solicitud original** al tipo de registro asociado con el formulario de solicitud. Para obtener más información, consulte [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).


1. (Opcional) Pase el ratón sobre cualquier campo del formulario que quiera quitar y luego haga clic en el icono **x** para quitarlo. Se agregarán a la ficha **Campos** situada a la izquierda del formulario.

1. (Opcional) Para quitar la **sección predeterminada** del formulario, haga lo siguiente:

   1. Quitar todos los campos de la **sección predeterminada**.
   1. Haga clic en la ficha **Elementos de contenido**, agregue una nueva sección y, a continuación, agregue un nombre para la sección.
   1. Agregue campos a la nueva sección.
   1. Haga clic en el icono **x** para quitar la **sección predeterminada**.
1. Haga clic en cualquier campo y, a continuación, utilice los controles del panel derecho del formulario para definir su tamaño o cualquiera de las siguientes informaciones:

   * **Tamaño**: controla el espacio que ocupa el campo en el formulario. No disponible para todos los tipos de campo.
   * **Etiqueta**: este es el nombre del campo tal como aparecerá en el formulario de solicitud. Esto no cambia el nombre del campo de registro.
   * **Instrucciones**: Agregue más información sobre el campo.

   * **Opciones**: esto solo está disponible para campos seleccionados. Realice una de las siguientes acciones:

     * Haga clic en **Ordenar opciones A-Z** para ordenarlas automáticamente.
     * Arrastre y suelte las opciones o ordénelas manualmente.
     * Haga clic en el icono **Configuración** ![Icono de configuración](assets/settings-icon.png) y, a continuación, en **Select de forma predeterminada** para indicar qué opción es la predeterminada o en **Ocultar opción** para ocultarla.

   >[!TIP]
   >
   >No puede cambiar el nombre ni eliminar opciones en un formulario de solicitud de Planning. Debe editar las opciones de campo en la vista de tabla del tipo de registro.

1. En el área **Configuración avanzada**, seleccione una de las opciones que se indican a continuación. No todas las opciones están disponibles para todos los tipos de campo.

   * **Crear un campo obligatorio**: cuando se selecciona, el campo debe tener un valor. De lo contrario, el formulario no se podrá enviar.
   * **Agregar lógica**: defina qué condiciones deben cumplirse para que el campo se muestre o se oculte. La lógica de adición solo está disponible cuando los campos son de selección única y múltiple o están precedidos por ellos. Las reglas de validación y valor predeterminado no están disponibles para todos los tipos de campo.

   Seleccione entre las siguientes opciones:

   * **Pantalla**
   * **Omitir**
   * **Valor predeterminado**
   * **Validación**
   * **Formato**
   * **Editabilidad**

   Para obtener más información, consulte [Agregar reglas lógicas a formularios y campos personalizados](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

   >[!TIP]
   >
   >El tipo de campo de cada campo se muestra en la parte superior del panel derecho, después de seleccionar el campo en el formulario.

1. (Opcional) Haga clic con el botón largo en un campo, arrástrelo y suéltelo en otra posición del formulario.
1. (Opcional) Haga clic en la pestaña **Elementos de contenido** de la parte izquierda del formulario y agregue cualquiera de los siguientes elementos:

   * **Texto descriptivo**: Agregue instrucciones para una nueva sección, por ejemplo.
   * **Salto de sección**: se trata de un área del formulario que contiene varios campos.

     >[!TIP]
     >
     >Crear un formulario de solicitud de Planning es similar a crear un formulario personalizado de Workfront. Para obtener más información, consulte [Crear un formulario personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

1. (Opcional) Haga clic en **Vista previa** para ver cómo se mostrará el formulario a los demás usuarios cuando lo usen para enviar una solicitud.
1. Continúe con una de las siguientes acciones:

   * [Configurar opciones de formulario](#configure-form-settings) si desea configurar más detalles para el formulario
   * [Publicar formulario](#publish-form) para publicar el formulario y que los usuarios puedan enviarle solicitudes
   * [Compartir un formulario de solicitud](#share-a-request-form) para compartir el formulario con otras personas o públicamente

### Configurar ajustes del formulario

En la pestaña Configuración, puede establecer reglas de aprobación, configurar cuándo se marcará como Completada una solicitud creada a partir de este formulario y asignar permisos predeterminados a los usuarios que interactúen con solicitudes futuras enviadas mediante el formulario.

Las reglas de aprobación definen el proceso de aprobación en función de los valores de los campos de las solicitudes enviadas.

Por ejemplo, si un formulario de solicitud tiene el campo &quot;Tipo de campaña&quot;, se puede crear una regla que envíe la solicitud a una persona cuando el campo tenga el valor &quot;Digital&quot; y a una persona diferente cuando tenga el valor &quot;Imprimir&quot;.

Se admiten varias fases en el proceso de aprobación. Cuando se toman todas las decisiones necesarias en una fase, comienza la siguiente fase y los aprobadores de la nueva fase reciben una notificación por correo electrónico.

Para obtener más información sobre cómo agregar aprobaciones, consulte [Agregar aprobación a un formulario de solicitud](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

Las opciones de finalización permiten establecer si una solicitud se marca como completada cuando se crea el objeto solicitado o cuando se completa el objeto creado. El usuario define cuándo se completa el objeto en función de una condición especificada.

Utilice la sección Permisos en el área Configuración de un formulario de solicitud para definir los permisos predeterminados de los solicitantes <span class="preview"> y los no solicitantes </span> para las solicitudes creadas con el formulario.

Para configurar el formulario:

1. Comience a crear o editar un formulario de solicitud, tal como se describe en la sección [Comience a crear un formulario de solicitud](#begin-creating-a-request-form).

   El formulario de solicitud del tipo de registro seleccionado se abre en la pestaña Formulario.
1. (Opcional) Configure cualquier detalle del formulario, tal como se describe en [Configurar detalles del formulario](#set-up-form-details).

1. Para comenzar a configurar las reglas de aprobación, haga clic en **Aprobaciones** ![Icono de aprobaciones](assets/approvals-icon-on-form.png) en el panel de navegación izquierdo.

   Puede crear reglas de aprobación de una o varias etapas y asignar usuarios o equipos a una aprobación.

   Para obtener más información sobre cómo agregar aprobaciones, consulte [Agregar aprobación a un formulario de solicitud](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

1. Haga clic en **Opciones de finalización de solicitudes** en el panel izquierdo.
1. Seleccione entre las siguientes opciones:

   * **La solicitud se completa cuando se crea el objeto solicitado**: Esto completará la solicitud cuando se cree el registro.
   * **La solicitud se completa cuando se complete el objeto solicitado**: Esto completará la solicitud cuando el registro se marque como completado.

1. (Condicional) Si ha seleccionado que la solicitud se marque como completada cuando se complete el objeto solicitado, seleccione el campo y el valor que indica cuándo se completa el objeto. Por ejemplo, puede seleccionar el campo Estado y el valor Completar para completar la solicitud cuando el estado del objeto creado se establece en Completar.

1. Haga clic en **Permisos** en el panel izquierdo para configurar los permisos que tendrán los usuarios en las solicitudes enviadas mediante este formulario de forma predeterminada. Los permisos que concede aquí surtirán efecto de inmediato para solicitudes futuras y no afectarán a las solicitudes existentes.
1. <span class="preview">En la sección **Acceso de solicitante**,</span> Select muestra el nivel de permiso para las solicitudes enviadas a este formulario para los usuarios que envían solicitudes mediante este formulario:

   * **Ver**: todos los solicitantes pueden realizar comentarios en el formulario y compartirlo.
   * **Contribute**: todos los solicitantes pueden realizar comentarios en el formulario, compartirlo y editarlo.
   * **Administrar**: todos los solicitantes pueden realizar comentarios sobre el formulario, compartirlo, editarlo y eliminarlo. Este es el permiso predeterminado.

1. (Opcional) <span class="preview">En la sección **Acceso de solicitante**,</span> Anule la selección de cualquiera de los permisos granulares para cada nivel de permiso con el fin de evitar que **cualquiera que envíe esta solicitud** realice las siguientes acciones:

   * Comentario
   * Compartir
   * Editar. No disponible para Ver.
   * Eliminar. No disponible para Contribute y Ver.

     >[!TIP]
     >
     >El permiso granular que anule la selección aquí se atenuará al compartir la solicitud con esos usuarios desde la página de solicitud.

1. <span class="preview">En la sección **Acceso de otros usuarios**, seleccione el nivel de permiso para las solicitudes enviadas a este formulario para **Todos los que están en este espacio de trabajo**: </span>

   <div class="preview">

   * **Sin acceso**: Ningún usuario del área de trabajo puede tener acceso a las solicitudes enviadas mediante este formulario.
   * **Ver**: los usuarios de Workspace pueden realizar comentarios en el formulario y compartirlo. Este es el permiso predeterminado.
   * **Contribute**: los usuarios de Workspace pueden realizar comentarios en el formulario, compartirlo y editarlo.
   * **Administrar**: los usuarios de Workspace pueden realizar comentarios en el formulario, compartirlo, editarlo y eliminarlo.

   </div>

1. <span class="preview">(Opcional) En la lista de permisos posibles, anule la selección de cualquiera de los permisos granulares para cada nivel de permisos con el fin de evitar que los usuarios de Workspace realicen las siguientes acciones:</span>

   <div class="preview">

   * Comentario
   * Compartir
   * Editar. No disponible para Ver.
   * Eliminar. No disponible para Contribute y Ver.

   </div>

1. <span class="preview"> Agregue personas, grupos, equipos y roles de compañías en el cuadro que se muestra en la parte inferior de esta sección, para indicar qué usuarios que no enviaron la solicitud tendrán los permisos especificados. </span>

1. <span class="preview"> En el campo **Buscar personas, grupos, equipos, roles y compañías**, comience a agregar entidades y asígneles permisos de Ver, Contribuir o Administrar.</span>
   >[!TIP]
   >
   ><span class="preview">El permiso granular que anula la selección aquí se atenuará al compartir la solicitud con esos usuarios desde la página de solicitud.</span>

1. <span class="preview">Haga clic en **Rellenar formulario de IA** para configurar una solicitud personalizada al usar la funcionalidad **Rellenar formulario** al enviar solicitudes. </span>

   >[!TIP]
   >
   ><span class="preview">Debe adjuntar un archivo al usar IA para rellenar el formulario de solicitud y que la solicitud surta efecto. </span>

1. <span class="preview">Active **Habilitar la configuración predeterminada del mensaje** y, a continuación, agregue un mensaje predeterminado. </span>

   <span class="preview">Haga que el mensaje sea lo más detallado posible. Por ejemplo, si siempre utiliza archivos con fechas cuando utiliza Rellenar formulario, puede agregar &quot;Almacenar siempre fechas en formato europeo&quot; al mensaje. </span>

   <span class="preview">Cuando usa la capacidad **Rellenar formulario** y adjunta un archivo al enviar una solicitud mediante este formulario, AI realizará las ediciones que le indique en esta solicitud predeterminada en la nueva solicitud. Tendrá un cambio para revisar los cambios antes de enviarlos. </span>

   ![Ejemplo de cumplimentación de formulario AI predeterminado](assets/ai-form-fill-with-default-prompt-example.png)

1. Continuar a [Publicar formulario](#publish-form).

1. Haga clic en **Guardar**.

### Publicar formulario

1. Después de crear el formulario y guardarlo, haga clic en **Publicar** para publicar el formulario y obtener un vínculo único para él.

   Ocurren lo siguiente:

   * Se ha quitado el botón **Publicar**.

     El formulario está disponible en el área de Solicitudes del menú principal de Workfront.
   * El botón **Cancelar publicación** reemplaza el botón **Publicar**. Si hace clic en él, se impedirá el acceso al formulario.
   * Se agrega un botón **Compartir** al formulario.

1. Haga clic en **Compartir** para compartir el formulario con otros usuarios.

   Para obtener información sobre cómo compartir un formulario de solicitud, consulte la sección [Compartir un formulario de solicitud](#share-a-request-form) en este artículo
1. Haga clic en la flecha que señala a la izquierda del nombre del formulario en el encabezado para cerrar el formulario.

   Se abre la lista **Formularios de solicitud** y el formulario se muestra en la lista.

## Compartir un formulario de solicitud

1. Vaya a una lista de formularios de solicitud y realice una de las siguientes acciones:

   * Haga clic en el menú **Más** ![Menú más](assets/more-menu.png) que se encuentra a la derecha del nombre del formulario de solicitud en la página del tipo de registro.
   * Haga clic en el nombre de un formulario de solicitud en la lista para abrirlo.

1. Haga clic en **Compartir** para compartir el formulario con otros usuarios.

1. Para compartir el formulario internamente, seleccione la pestaña **Uso compartido interno**, busque el nombre de un usuario, equipo, rol de trabajo, grupo o compañía en el campo **Conceder acceso para enviar este formulario** y, a continuación, selecciónelo cuando aparezca en la lista. El permiso **Enviar** está seleccionado de forma predeterminada para cada entidad.

1. (Opcional) Haga clic en el menú desplegable situado después del nombre de una entidad y, a continuación, haga clic en **Quitar** para quitarlos de la lista y dejar de compartir el formulario con ellos.

   >[!NOTE]
   >
   >Además de los equipos, grupos, empresas y funciones del puesto, solo puede compartir con los usuarios que se han añadido a Adobe Admin Console. No puede agregar usuarios solo de Workfront. Para obtener más información, consulte [Administrar usuarios en Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

1. En la sección **Quién puede enviar solicitudes a través de este formulario**, seleccione entre las siguientes opciones para indicar qué tipos de usuarios pueden acceder a este formulario:

   * Solo pueden acceder las personas invitadas
   * Cualquiera con acceso de visualización o más alto al espacio de trabajo
   * Cualquiera con acceso de aportación o más alto al espacio de trabajo

   ![Compartir la casilla del formulario de solicitud](assets/share-box-for-request-form.png)

1. (Opcional) Haga clic en **Copiar vínculo** para compartir el vínculo al formulario con las personas que tengan acceso al formulario y envíen solicitudes. El vínculo se copia en el portapapeles y se puede compartir con otros usuarios.
1. Para compartir el formulario públicamente, selecciona la pestaña **Uso compartido público** y, a continuación, activa la configuración **Crear vínculo público**. Está desactivada de forma predeterminada.

   ![Uso compartido público del formulario de solicitud](assets/share-request-form-publicly-tab.png)

   >[!WARNING]
   >
   >* Al habilitar la configuración **Crear vínculo público**, cualquier persona podrá obtener acceso al formulario y enviar un nuevo registro, incluso las personas que no pertenezcan a su organización y que no tengan una cuenta de Workfront.
   >
   >* Un formulario que contenga los siguientes tipos de campo no se puede compartir públicamente:
   >
   >     * Conexiones de Workfront o Adobe Experience Manager
   >     * Personas
   >

1. Elija una **fecha de caducidad del vínculo**.

   Puede seleccionar fechas futuras en un plazo de 180 días a partir de la fecha actual.

   >[!TIP]
   >
   >Una vez que caduca la fecha de uso compartido, el formulario de solicitud ya no está disponible en el área de Solicitudes de Workfront y ya no se puede acceder a los vínculos compartidos con otros usuarios.

   Las personas recibirán un error una vez que caduque el vínculo y debe actualizar la fecha del vínculo y generar un nuevo vínculo para compartirlo antes de que las personas puedan acceder al formulario de nuevo.

1. (Opcional y condicional) Haga clic en **Guardar** para guardar los detalles de uso compartido del formulario.
1. (Condicional) Si el formulario se guardó anteriormente, haga clic en **Copiar vínculo**.

   Las opciones de uso compartido de formularios se guardan y el vínculo se copia en el portapapeles. Ahora puede compartirlo con otros usuarios.

   Para obtener información sobre cómo crear registros mediante un vínculo a un formulario de solicitud, consulte [Enviar solicitudes de Adobe Workfront Planning](/help/quicksilver/planning/requests/submit-requests.md).

1. (Condicional) Si ha abierto el formulario, haga clic en **Guardar** en la esquina inferior derecha de la ficha **Formulario** para guardar el formulario.

## Administrar formularios de solicitud existentes

1. Haga clic en el espacio de trabajo donde desee administrar los formularios de solicitud.

   El espacio de trabajo se abre y los tipos de registro se muestran como tarjetas.

1. Haga clic en una tarjeta de tipo de registro. Para obtener información acerca de cómo crear un tipo de registro, consulte [Crear tipos de registros](/help/quicksilver/planning/architecture/create-record-types.md).

1. Haga clic en el menú **Más** ![Menú más](assets/more-menu.png) que se encuentra a la derecha del nombre del tipo de registro en el encabezado de la página y, a continuación, haga clic en **Formularios de solicitud**.

   Se abre la página **Formularios de solicitud** y todos los formularios de solicitud asociados con el tipo de registro se muestran en una vista de lista.
1. (Opcional) Actualice los siguientes elementos de vista en la página **Formularios de solicitud** para cambiar el modo en que se muestra la información en la tabla:

   * Columnas
   * Agrupación
   * Altura de la fila

   Para obtener más información, consulte [Administrar la vista de lista](/help/quicksilver/planning/views/manage-the-list-view.md).

1. (Opcional) Pase el ratón sobre el nombre de un formulario de solicitud en la vista de lista, luego haga clic en el menú **Más** ![Menú Más](assets/more-menu.png) a la derecha del nombre del formulario y haga clic en una de las siguientes opciones:

   * **Editar formulario**: haga clic aquí para editar más información en el formulario.
   * **Cancelar publicación**: haga clic aquí para cancelar la publicación del formulario que lo quita del área de solicitudes en Workfront.
   * **Compartir**: haga clic aquí para modificar quién tiene acceso al formulario.
   * **Copiar vínculo**: haga clic aquí para copiar rápidamente el vínculo del formulario de solicitud sin abrir el formulario.
   * **Eliminar**: haga clic aquí para eliminar el formulario. No se eliminan todas las solicitudes y registros agregados mediante el formulario. El formulario no se puede recuperar.

   ![Menú más en el formulario de solicitud de la lista de formularios de solicitud](assets/more-menu-on-request-form-from-request-forms-list.png)

1. Haga clic en la flecha que señala a la izquierda de **Formularios de solicitud** en el encabezado para cerrar la lista de Formularios de solicitud.

   <!--
   Not possible anymore: 
      The record type page opens. 
   1. (Optional and conditional) Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record type name in the header, then do one of the following: 
      
      1. Click **Update request form** to make any changes to the request form, then click a request form to open and edit it.
      1. Click **Copy link to request form**  to share the link to the form with others. 
   -->

1. (Opcional) Vaya al área de **Solicitudes** en Workfront y busque el formulario compartido para enviar una solicitud. Para obtener más información, consulte [Enviar solicitudes de Adobe Workfront Planning para crear registros](/help/quicksilver/planning/requests/submit-requests.md).

<!--

This information is for unified intake process: 

<div class="preview">

#### Create a request form from the Requests area of Workfront

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon.png) in the upper-right corner of Adobe Workfront, or (if available), click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **Requests**.
1. In the upper-right corner of the screen, click **Request forms**.
1. (Conditional) If you are editing an existing request form, select it from the list, then continue to [Configure the form](#confgure-the-form).
1. If you are creating a new request form, in the upper-right corner of the screen, click **New request form**.

   The Create request form box opens

1. In the Create request form box, update the name of the request form. By default, the name of the form is **Untitled form**. 
1. In the Object types field, select the record type that the request form will be associated with. Record types are grouped into the workspace that they exist within.
1. (Optional) Add a **Description** for the request form. 

1. Click **Create**. 

   The request form for the selected record type opens in the Form tab.
1. Continue to [Set up details for the request form](#set-up-details-for-the-request-form).

</div>

-->

<!--
#### Set up Configuration details

>[!NOTE]
>
>This tab is available only in the Production environment.

On the Configuration tab, you can set the approval process and configure when a request created from this form will be marked as Completed.

1. Begin creating or editing a request form, as described in the section [Begin creating a request form](#begin-creating-a-request-form).
   
    The request form for the selected record type opens in the Form tab. 
1. (Optional) Set up any form details, as described in [Set up Form details](#set-up-form-details).    

1. (Optional) If you want to add approvers, click the **Configuration** tab, then add at least one user or team to the **Approvers** field to approve new requests for this record form. 

   ![Configuration tab](assets/configuration-tab.png)

   (******)-below bullet list is duplicated in the Add approval to a request form article(****)

   * You can add one or several approvers to a request form.
   * If at least one approver rejects the request, the request is rejected and the record is not created. The request remains in the Requests area of Workfront.
   * If you add more than one approver, and the Only one decision is required option is not enabled, all approvers must make a decision before a request is either approved or rejected.
   * If a team is set as an approver, only one decision is required from the team.

   For more information about adding approvals to request forms, see [Add approval to a request form](/help/quicksilver/planning/requests/add-approval-to-request-form.md). 

1. (Conditional) If you want the record to be created after any one of the approvers has approved it, check the **Only one decision is required** checkbox.

1. Select whether you want a request created from this form to be marked complete when the requested object is created, or when the requested object is completed.
1. (Conditional) If you have selected for the request to be marked complete when the requested object is completed, select the field and value that indicate when the object is complete. For example, you could select the field Status and the value Complete to complete the request when the created object's status is set to Complete.
1. Continue to [Set up Automations details](#set-up-configuration-details) if you want to configure more details for the form, or go to [Complete request form creation](#complete-request-form-creation).

-->

<!--
 
<div class="preview">

#### Set up Automations

You can configure automations in Adobe Workfront Planning that, when activated, create objects in Workfront or records in Workfront Planning when triggered from a Planning record. 

For information on creating automations in other areas of Workfront Planning, see [Configure Adobe Workfront Planning automations](/help/quicksilver/planning/records/configure-automations-to-create-records.md).

1. On the automation's details page, update the following fields in the **Triggers** section: 

   * **Trigger**: Select the action that will trigger the automation. Currently, the only available trigger for request form automation is `When request object status equals pending creation`.

1. Update the following fields in the **Actions** section: 

   * **Actions**: Select the action that you want Workfront to perform when triggering the automation. This is a required field. 
   Currently, the only available Action for request form automation is `Create record`.

     >[!TIP]
     >
     >After you saved the automation, you can no longer change the action selected in this field.
1. Continue to  [Complete request form creation](#complete-request-form-creation).


</div>

-->




