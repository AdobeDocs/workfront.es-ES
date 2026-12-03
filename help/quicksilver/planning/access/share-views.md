---
title: Compartir vistas
description: Puede compartir una vista con otros usuarios para garantizar la colaboración cuando se utiliza Planificación de Workfront de Adobe.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 673dd888-3135-48b0-8198-c8d6d6706ddf
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/PTCSU18oqb-nFiNWaJB57FgtBkNOpeN5yuLP3Rrp-08'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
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
source-git-commit: fa658b5cb085e16da5c92763a0b5d5dcc778ea13
workflow-type: tm+mt
source-wordcount: '2111'
ht-degree: 37%
---
# Compartir vistas

<!--
there are several mentions on how to share public links for global record types in secondary workspaces in this articel; you have to update all of these mentions when something changes
-->


<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Puede compartir una vista con otros usuarios para garantizar la colaboración cuando se trabaja con registros en Planificación de Workfront de Adobe.

>[!IMPORTANT]
>
>* La concesión de permisos a un espacio de trabajo no significa que se conceden permisos a otros usuarios para ver las páginas de tipo de registro. Es preciso conceder permisos a las vistas individuales de una página de tipo de registro para compartirlas con otros usuarios.
>
>* La concesión de permisos a una vista no cambia los permisos de visualización de los registros. Los permisos de registro se conceden al compartir espacios de trabajo.
>
>* Cuando comparte una vista, concede permisos a otros usuarios para que accedan a todos los elementos de la vista. Por ejemplo, cuando les concede permisos de administración para una vista, pueden modificar su agrupación, filtro, ordenación o apariencia de barra.


<!--
This article describes how you can share a view with others. For information about requesting, granting, or denying permissions to a view, see [Request permissions to a view or a workspace](/help/quicksilver/planning/access/request-permissions.md).
-->

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo. 

<!--at GA, check that the Workfront plans article linked below has Planning info-->

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
   <td role="rowheader"><p>Paquete de Adobe Workfront</p></td> 
   <td> 
<p>Cualquier Workfront o flujo de trabajo con un paquete de Planning</p> 
O
<p>Cualquier Workfront Planning como paquete de producto independiente</p> 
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
   <td>  <p>Permisos de administración de una vista</p> 
   <p><b>IMPORTANTE</b></p> 
   <p>Solo los usuarios con permisos de Administración para un espacio de trabajo pueden compartir una vista públicamente.</p></td> 
  </tr>

</tbody> 
</table>

Para obtener más información acerca de los requisitos de acceso de Workfront, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>Your organization must be onboarded to the Adobe Unified Experience for users to be able to request and grant permissions to a view from a permission request. </p>
<p>Users must be added to the Adobe Admin Console in order to gain permissions to Workfront Planning views.</p>
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>  <p>Manage permissions to a view</p>  
   <p>Only users with Manage permissions to a workspace can share a view publicly.</p></td> 
  </tr> 

</tbody> 
</table>
-->

## Consideraciones al compartir vistas

* Puede compartir una vista de las siguientes maneras:

  * Internamente, con usuarios, grupos, equipos, empresas y funciones de Workfront
  * Públicamente, con usuarios de fuera de Workfront
  * Al copiar y luego compartir un vínculo a una vista
  * Exportándolo a un archivo de Excel o CSV. Sólo se puede exportar la vista de tabla a un archivo. Para obtener más información, consulte [Administrar la vista de tabla](/help/quicksilver/planning/views/manage-the-table-view.md).

* Para obtener información general sobre cómo compartir objetos en Workfront Planning, consulte también [Información general sobre los permisos de uso compartido en Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md).
* Puede conceder permisos de visualización o administración para una vista a usuarios internos de Workfront.

* Los usuarios con permisos de administración pueden modificar la configuración de vista, compartirla, duplicarla o eliminarla.

* Puede compartir vistas con personas de fuera de su organización mediante un vínculo público.

* Cuando comparte una vista públicamente, cualquier persona de fuera de la compañía puede acceder al vínculo durante un tiempo limitado, como lo indica su fecha de caducidad. No se requiere iniciar sesión para ver la vista compartida.

  >[!NOTE]
  >
  >No se puede compartir una vista públicamente desde un tipo de registro global en un espacio de trabajo secundario. Para obtener más información, vea [Agregar tipos de registros existentes desde otro área de trabajo](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md).


* Las personas de fuera de la organización que tienen acceso a una vista no pueden crear otras vistas, editar la vista compartida ni añadir, eliminar o editar la información de registro de la vista.
* <span class="preview"> Las vistas que contienen campos locales del área de trabajo secundaria de un tipo de registro global no son accesibles en ningún otro área de trabajo. Los campos de registro global local solo son visibles en el área de trabajo donde se crearon.</span>

## Compartir permisos para una vista internamente

Puede compartir las vistas que ha creado o las vistas en las que tiene permiso de administración con usuarios, grupos, equipos, empresas y roles en Workfront Planning.

>[!NOTE]
>
>Los administradores del sistema no pueden ver ni compartir vistas que no hayan creado ellos mismos. Solo pueden acceder o compartir las vistas que se han compartido con ellos.
>
>Los administradores del sistema solo pueden tener permisos de administración para una vista.

{{step1-to-planning}}

1. Abra el espacio de trabajo cuya vista desee compartir y, a continuación, haga clic en una tarjeta de tipo de registro.

   Se abre la página de tipo de registro.

1. En la pestaña de la vista, realice una de las siguientes acciones:

   * Haga clic en la pestaña de la vista, pase el cursor sobre la vista en el menú desplegable, haga clic en el menú **Más** ![Menú más](assets/more-menu.png) y, a continuación, haga clic en **Compartir**.

     ![Menú más para una vista](assets/more-menu-for-views-expanded-with-share-option.png)

   * Haga clic en **Compartir** en la esquina superior derecha de la pantalla y, a continuación, **Compartir la vista actual**.

     ![Botón Compartir con tipo de registro y ver opciones de uso compartido](assets/share-button-with-record-type-and-view-sharing-options.png)

   Se abre el cuadro **Compartir vista** y la ficha **Uso compartido interno** debe estar seleccionada de forma predeterminada.

1. (Opcional) En el área **Quién tiene acceso**, seleccione una de las siguientes opciones:

   * **Solo las personas invitadas pueden tener acceso**: debe especificar los usuarios, grupos, equipos, empresas o roles con los que desea compartir la vista. Esta es la opción predeterminada.

   >[!NOTE]
   >
   >* Además de los equipos, grupos, empresas y funciones del puesto, solo puede compartir con los usuarios que se han añadido a Adobe Admin Console. No puede agregar usuarios solo de Workfront. Para obtener más información, consulte [Administrar usuarios en Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).
   >
   >* Cuando comparte una vista con un usuario, su función de trabajo principal y su correo electrónico también se muestran en el campo. Debe tener activada la configuración Ver información de contacto para el objeto Usuarios en su nivel de acceso para poder ver el correo electrónico del usuario.

   * **Todos los usuarios del espacio de trabajo pueden ver**: todos los usuarios que tengan permisos de visualización o superiores en los espacios de trabajo pueden acceder a la vista.

1. En el campo **Conceder acceso a esta vista**, empiece a escribir el nombre de un usuario, un grupo, un equipo, una empresa o un rol y, a continuación, haga clic en él cuando se muestre en la lista.

   ![Compartir una vista con grupos](assets/sharing-a-view-ui-with-groups.png)

1. (Opcional) Cuando comparta con un grupo, equipo, función o empresa, pase el ratón sobre el nombre de la entidad y haga clic en la flecha que señala a la derecha para expandir una lista de usuarios que reciben los permisos.

   ![Compartir vista con el equipo](assets/share-view-with-team-expanding-arrow-highlighted.png)

1. Seleccione uno de los siguientes niveles de permisos en el menú desplegable:
   * Ver
   * Administrar

     Para obtener información acerca de los niveles de permisos y las acciones que los usuarios pueden realizar en cada nivel, consulte [Información general sobre los permisos de uso compartido en Planificación de Workfront de Adobe](/help/quicksilver/planning/access/sharing-permissions-overview.md).

     Los administradores del sistema siempre reciben permisos de administración para las vistas compartidas con ellos.

1. Haga clic en **Guardar**.

   Los usuarios con los que compartió la vista reciben una notificación dentro de la aplicación y por correo electrónico sobre si tienen permisos para ella. <!--<span class="preview">Shared views display in users' **Shared views** section. </span>-->

1. Comparta el vínculo copiado con otros usuarios. Los usuarios que reciban el vínculo deben ser usuarios activos e iniciar sesión en Workfront para poder acceder a la página de tipo de registro y mostrarla en la vista seleccionada.

1. (Opcional) Pase el ratón sobre el nombre de una vista para conocer el nombre del propietario de la vista y si esta se comparte de forma privada o pública.

   Existen las siguientes etiquetas:

   * **Público**: la vista se comparte públicamente. Para obtener más información, consulte la sección [Compartir permisos para una vista públicamente](#share-permissions-to-a-view-publicly) en este artículo.
   * **Propiedad suya**: usted crea la vista.
   * **Compartida con usted**: la vista la crean otros usuarios y se comparte con usted. También se muestra el nombre del propietario.
   * **Privado**: usted creó la vista o lo crearon otros, pero no se comparte públicamente.

   ![La vista compartida en privado pasa el ratón sobre la etiqueta](assets/privately-shared-view-hover-over-label.png)

## Compartir permisos para una vista públicamente

Puede compartir las vistas que ha creado o las vistas para las que tiene permisos de administración con personas que no tienen una licencia de Workfront y que pueden ser ajenas a su organización.

No se puede compartir una vista públicamente desde un tipo de registro global en su espacio de trabajo secundario.

>[!IMPORTANT]
>
>Solo los usuarios con permisos de administración para un espacio de trabajo pueden compartir las vistas del espacio de trabajo públicamente.


Para compartir una vista públicamente en Planificación de Workfront:

{{step1-to-planning}}

1. Abra el espacio de trabajo cuya vista desee compartir y, a continuación, haga clic en una tarjeta de tipo de registro.

   Se abre la página de tipo de registro.

1. En la pestaña Ver, realice una de las siguientes acciones:

   * Pase el ratón sobre el nombre de la ficha de la vista que quiera compartir y haga clic en el menú **Más** ![Menú más](assets/more-menu.png) que se encuentra a la derecha del nombre de la vista; a continuación, haga clic en **Compartir**.

   ![Menú más para vistas expandido con la opción de uso compartido](assets/more-menu-for-views-expanded-with-share-option.png)
   * Haga clic en **Compartir** > **Compartir la vista actual**

   Se abre el cuadro **Compartir vista**.

1. Haga clic en **Uso compartido público**.

   ![Ficha de uso compartido público para vistas](assets/public-sharing-tab-for-views.png)

1. Habilitar la configuración **Crear vínculo público**.

   Aparecerá un vínculo disponible. Este es un vínculo público. Cuando se comparte, cualquier persona que tenga el vínculo, incluidas las personas de fuera de la organización, puede acceder a la página de tipo de registro y ver los registros y campos de la página.

   >[!TIP]
   >
   >La ficha **Uso compartido público** se ha eliminado para un tipo de registro global en su área de trabajo secundaria.


1. Haga clic en el icono **Copiar vínculo** ![Copiar vista de vínculo](assets/copy-link-view.png) para copiar el vínculo en el portapapeles.

1. Introduzca una fecha manualmente o use el calendario del campo **Fecha de caducidad del vínculo** para seleccionar una fecha de caducidad para el vínculo público. No se podrá acceder a la vista de página del registro después de la fecha seleccionada.

1. Haga clic en **Guardar**.

1. (Opcional) Pase el ratón sobre el nombre de la vista en la lista de vistas y observe que la vista indica que ahora se comparte públicamente.

   ![La vista compartida públicamente pasa el ratón sobre la etiqueta](assets/publicly-shared-view-hover-over-label.png)

1. (Opcional) Pegue el vínculo que ha copiado en un correo electrónico, mensaje de chat, documento o comentario de Workfront para compartirlo con otros usuarios.

   Cuando otros usuarios abren una vista pública, ven la siguiente información sobre la vista en el encabezado:

   * El nombre y el icono de la vista. El icono indica el tipo de vista: una tabla, una cronología o un calendario.
   * El nombre del tipo de registro que muestra la vista

## Copia de un vínculo a una vista

Puede copiar un vínculo a una vista en el portapapeles e incluirlo en otra aplicación o compartirlo con otros usuarios.

Para copiar un vínculo a una vista compartida públicamente, consulte la sección [Compartir permisos en una vista compartida públicamente](#share-permissions-to-a-view-publicly) en este artículo.

Esta sección describe cómo compartir una vista internamente.

>[!IMPORTANT]
>
>En primer lugar, debe compartir la vista con los usuarios antes de compartir el vínculo a la vista para que puedan verlo.


{{step1-to-planning}}

1. Abra el espacio de trabajo cuya vista desee copiar y compartir el vínculo y, a continuación, haga clic en una tarjeta de tipo de registro.

   Se abre la página de tipo de registro.

1. En la pestaña de una vista, realice una de las siguientes acciones:

   * Pase el ratón sobre la pestaña de la vista que quiera compartir y haga clic en el menú **Más** ![Menú más](assets/more-menu.png) a la derecha del nombre de la vista, luego haga clic en **Compartir** > **Copiar vínculo** en el cuadro **Compartir vista**.
   * Haga clic en **Compartir** > **Copie el vínculo de vista** de la página de tipo de registro.

   Se copia un vínculo a la vista en el portapapeles y se recibe una confirmación en la parte inferior de la pantalla.

   Ahora puede pegar el vínculo en otra aplicación o enviarlo a otras personas.

## Conceder permisos a una vista desde una solicitud de permiso

Los usuarios que acceden a un vínculo a una vista para la que no tienen permisos pueden solicitar permisos. Todos los usuarios con permisos de Administración de la vista reciben la solicitud de permiso y pueden concederlos o denegarlos.

1. (Condicional) Si es el administrador de una vista, es posible que otro usuario le solicite el acceso a la vista en las áreas siguientes:

   * Una notificación en la aplicación
     ![Notificación en la aplicación para solicitud de acceso de vista](assets/in-app-notification-for-access-request-for-view.png)
   * Una notificación por correo electrónico
     ![Notificación en la aplicación para solicitud de acceso de vista](assets/in-app-notification-for-access-request-for-view.png)
1. (Condicional) En el área de notificación de Workfront, haga clic en la notificación dentro de la aplicación
O
En la notificación por correo electrónico, haga clic en **Ver todas las notificaciones** y, a continuación, haga clic en la notificación en la lista.

   Se muestra el cuadro **Solicitudes de acceso pendientes**.

   ![Cuadro de aprobación de lista de notificaciones](assets/notifications-list-approval-box.png)
1. (Opcional) Para el usuario cuyos permisos desea aprobar, seleccione una de las siguientes opciones en el menú desplegable situado a la derecha del nombre del usuario:
   * **Vista**
   * **Administrar**
1. Select al usuario para el que desea aprobar o denegar el permiso y, a continuación, haga clic en **Aprobar todo** o **Denegar todo**.
1. Haga clic en la flecha que señala a la izquierda de **Solicitudes de acceso pendientes** y, a continuación, haga clic en **Guardar**.

   Si ha aprobado la solicitud, los usuarios se agregan al cuadro para compartir de la vista. El usuario que solicita el permiso recibe un correo electrónico de confirmación de que su solicitud se ha aprobado. <!--will they also get an in-app notification??-->

## Quitar permisos para una vista

{{step1-to-planning}}

1. Abra el espacio de trabajo cuya vista desee dejar de compartir y, a continuación, haga clic en una tarjeta de tipo de registro. Se abre la página de tipo de registro.
1. En la pestaña Ver, realice una de las siguientes acciones:

   * Pase el ratón sobre el nombre de la ficha de la vista que quiera compartir y haga clic en el menú **Más** ![Menú más](assets/more-menu.png) que se encuentra a la derecha del nombre de la vista; a continuación, haga clic en **Compartir**.

   * Haga clic en **Compartir** > **Compartir la vista actual**

   Se abre el cuadro **Compartir vista**.
1. Para quitar el uso compartido interno de una vista, haga lo siguiente:

   1. Asegúrese de que la pestaña **Uso compartido interno** esté seleccionada.
   1. Busque el usuario, grupo, equipo, empresa o rol que desea quitar, expanda el menú desplegable de permisos a la derecha del nombre de la entidad con la que comparte la vista y, a continuación, haga clic en **Quitar**.

1. Para quitar el uso compartido público de una vista, haga lo siguiente:

   1. Haga clic en la pestaña **Uso compartido público**.
   1. Anule la selección de la opción **Crear vínculo público**.

1. Haga clic en **Guardar**.

   Las personas ya no tienen acceso a la vista. A los usuarios a los que se les ha retirado el acceso a la vista no se les notifica de ninguna manera que ya no tienen acceso a ella.
