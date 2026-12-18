---
title: Administrar registros en la sección de planificación de objetos de Adobe Workfront
description: Puede mostrar los registros de Workfront Planning conectados a objetos de Adobe Workfront en la sección Planning de un objeto de Workfront, en el panel izquierdo.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: d86cf3f9-cacc-4457-acb3-a5122ae91be8
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/-QH0K-HG7X7i6xwKxrBkXQzUbefI2-HI1RliZJMCIDU'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d6b8847675bdda4450ffbd635019881090626e4c
workflow-type: tm+mt
source-wordcount: '1790'
ht-degree: 5%
---
<!--add also Group and Company when they are available-->

# Administrar conexiones de registro desde objetos de Workfront

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).</span>
-->

{{planning-important-intro}}

Puede mostrar registros de Workfront Planning en Workfront en las siguientes áreas de los objetos conectados a ellos:

* La sección Planning de un objeto Workfront: muestra todos los tipos de registros conectados a un objeto y sus registros conectados respectivos.
* Campo personalizado de conexión de Planning: muestra un tipo de registro, sus registros conectados respectivos y hasta 7 campos de búsqueda de los registros conectados.

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Paquete de Adobe Workfront</p></td> 
   <td> 
<p>Cualquier Workfront o flujo de trabajo con un paquete de Planning</p>
O
<p>Cualquier paquete de Planning cuando se adquiere como producto independiente</p>
   </td> 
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
   <td><p>Debe agregar un tipo de licencia de flujo de trabajo y de Planning al nivel de acceso cuando tenga un flujo de trabajo y un paquete de Planning a la vez</p> 
   <p>Acceso de visualización o superior a Proyectos, Programas y Portafolios</p> 
</td>
  </tr>
<tr>
   <td role="rowheader"><p>Permisos de objeto</p></td>
   <td>
   <p>En Workfront, vea o supere los permisos de un proyecto, portafolio o programa</a> </p> 
   <p>En Workfront Planning:</p>
   <ul><li>Ver permisos de un espacio de trabajo y tipo de registro para ver los registros conectados </li>
   O
   <li> Permisos de contribución o superiores a un espacio de trabajo y tipo de registro y permisos de administración a un registro para conectar o desconectar registros</a></li></ul> 
   <p>Los administradores del sistema tienen permisos para todos los espacios de trabajo de Workfront Planning, incluidos los que no crearon</p> 
  </td>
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
<p>Any</p>
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p>
   </td>

<tr>
   <td role="rowheader"><p>Adobe Workfront platform</p></td>
   <td>
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p>
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p>
   </td>
  </tr>
  </tr>
  <tr>
   <td role="rowheader"><p>Adobe Workfront license*</p></td>
   <td>
   <p>Standard</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p>
  </td>
  </tr>
  <tr>
   <td role="rowheader"><p>Access level configuration</p></td>
   <td> <p>View or higher access to Projects, Programs, and Portfolios</p>  
   <p>There is no access level configuration for Workfront Planning. </p>
</td>
  </tr>
<tr>
   <td role="rowheader"><p>Object permissions</p></td>
   <td>
   <p>In Workfront, View or higher permissions to a project, portfolio, or program</a> </p> 
   <p>In Workfront Planning:
   <ul><li>
   View permissions to a workspace and record type to view any connected records </li>
   or
   <li> Contribute or higher permissions to a workspace and record type  to connect or disconnect records</a></li></ul> </p>  
   <p>System Administrators have permissions to all Workfront Planning workspaces, including the ones they did not create</p> 
  </td>
  </tr>
 </tbody>
</table>
-->


## Administrar registros en la sección Planificación

Puede utilizar la sección Planning de un objeto Workfront para ver todos los tipos de registros y sus registros respectivos conectados al objeto Workfront.
La sección Planificación está disponible para los siguientes objetos de Workfront:

* Proyecto
* Portafolio
* Programa
<!--
* Group
* Company
-->

### Consideraciones sobre la sección Planificación de objetos de Workfront

Tenga en cuenta lo siguiente cuando vea los registros de Workfront Planning desde la sección Planning de un objeto Workfront:

* Los tipos de registros de Workfront Planning deben conectarse primero a los tipos de objetos de Workfront.

  Para obtener más información, consulte los siguientes artículos:

  * [Conectar tipos de registro](/help/quicksilver/planning/architecture/connect-record-types.md)
  * [Conectar registros](/help/quicksilver/planning/records/connect-records.md)
* Puede ver la sección de Planning desde un objeto de Workfront, incluso cuando no haya registros asociados al objeto de Workfront.
* Un tipo de registro sólo se muestra en el área de Planning de un objeto Workfront cuando se habilita la opción Crear campo correspondiente en el tipo de registro vinculado al crear la conexión entre dos tipos de registro.

  Para obtener más información, consulte [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).

### Administrar conexiones de registro desde la sección de Planning

{{step1-to-planning}}

1. Haga clic en la tarjeta de un espacio de trabajo.

   El espacio de trabajo se abre y los tipos de registro se muestran como tarjetas.

1. Haga clic en la tarjeta de un tipo de registro conectado a un proyecto, portafolio o programa de Workfront.
1. Vaya a un campo de registro conectado que tenga una conexión con un objeto Workfront, ya sea en la vista de tabla o desde la página de detalles de un registro. Para obtener más información, consulte [Conectar registros](/help/quicksilver/planning/records/connect-records.md).
1. Haga clic en el nombre de un objeto Workfront en el campo de registro conectado.
La página del objeto se abre en Workfront.

   >[!NOTE]
   >
   >  Si conoce un objeto de Workfront que ya está conectado a un registro de Planning, puede desplazarse a la sección de Planning desde el objeto de Workfront.

1. Haga clic en **Planificación** en el panel izquierdo.

   >[!NOTE]
   >
   >   El administrador de Workfront o de grupo debe agregar la sección de planificación a la plantilla de diseño para que se muestre para un proyecto, portafolio o programa de Workfront.

   La sección Planificación se muestra con la siguiente información:

   * Los registros conectados se muestran en tarjetas individuales que contienen la siguiente información:
     * Nombre del registro
     * La miniatura del registro
     * Nombre del campo de registro conectado tal como se muestra en Workfront Planning.
   * Los registros se muestran bajo su respectivo espacio de trabajo y tipo de registro.

   ![Sección de planificación en el proyecto](assets/planning-section-on-project.png)

1. (Opcional) Haga clic en **Mostrar todas las conexiones** para mostrar todos los tipos de registros conectados, incluidos los que no tienen registros conectados. De forma predeterminada, no se muestran los tipos de registros sin registros conectados.
1. Haga clic en una tarjeta de registro para mostrar más información sobre el registro. Se muestra el cuadro de vista previa de registros.
1. (Opcional) Comience a modificar los campos en el cuadro de vista previa del registro. Los cambios se guardarán automáticamente.
1. (Opcional) Haga clic en el icono **Abrir en una ficha nueva** ![Abrir detalles en un icono de ficha nueva](assets/open-details-in-a-new-tab-icon.png) en la esquina superior derecha del cuadro de vista previa para abrir la página de detalles del registro. Se abre la página de detalles del registro en Workfront Planning.
1. (Opcional) Pase el ratón sobre una tarjeta de registro, haga clic en el icono de registro de desconexión **-** y, a continuación, haga clic en **Desconectar**.
Ocurren lo siguiente:
   * El registro ya no está conectado al objeto Workfront.
   * El objeto Workfront también se quita del campo conectado del registro de Workfront Planning.
   * También se eliminan los valores de los campos de búsqueda de Workfront conectados al registro de Planning.
1. Haga clic en **Conectar** para conectar más registros para los tipos de registros conectados.

   Para obtener más información, consulte [Conectar registros](/help/quicksilver/planning/records/connect-records.md).
1. (Opcional) Si no encuentra un registro para conectarse y desea agregarlo, haga clic en **+ Agregar** para agregar un nuevo registro. Para obtener más información, vea la sección &quot;Crear registros a medida que los conecta desde otros registros&quot; en el artículo [Crear registros](/help/quicksilver/planning/records/create-records.md).

   Ocurren lo siguiente:

   * Los registros se conectan inmediatamente al objeto Workfront y se muestran en la sección Planificación.
   * El objeto Workfront se agrega al campo conectado del registro de Workfront Planning.
   * Los valores de los campos de búsqueda de Workfront conectados al registro de Planning se rellenan en Workfront Planning.

## Administrar registros en el tipo de campo de conexión de Planning

Puede utilizar un campo personalizado de conexión de Planning en un objeto Workfront para ver un tipo de registro y sus registros respectivos conectados al objeto Workfront.

Puede controlar qué tipos de registros de Planning se muestran para el objeto de Workfront al crear campos personalizados de conexión de Planning.

* El campo Conexión de Planning muestra registros de Planning después de establecer una conexión y cuando el campo está adjunto a formularios para los siguientes objetos de Workfront:

  * Proyecto
  * Portafolio
  * Programa
  * Grupo
  * Compañía

Para obtener más información, consulte [Crear un formulario](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

### Consideraciones acerca del tipo de campo de conexión de Planning

Tenga en cuenta lo siguiente cuando vea los registros de Workfront Planning desde un campo de conexión de Planning de un objeto de Workfront:

* Un campo de conexión de Planning se muestra de las siguientes maneras en el formulario personalizado de un objeto de Workfront, después de que los registros de Planning estén conectados al objeto de Workfront:

  * Si sólo se selecciona el campo principal del registro conectado, el campo de conexión de Planning se muestra como un campo con varios valores, si la conexión permite vincular varios registros. Para obtener más información, consulte [Información general sobre los tipos de registros de Connect](/help/quicksilver/planning/architecture/connect-record-types-overview.md).
  * Si el administrador del grupo o de Workfront agregó campos de búsqueda adicionales desde el registro conectado en el formulario personalizado, el campo Conexión de Planning se mostrará como una tabla. Se pueden seleccionar hasta 7 campos para el campo Planning connection. La vista de tabla es de solo lectura.

* Sólo puede asociar un tipo de registro con un campo de conexión de Planning. No hay límite en cuanto a la cantidad de campos de conexión de Planning que tiene en un formulario.
* Debe tener el acceso y los permisos correctos para el objeto, el registro y Workfront Planning para adjuntar un formulario personalizado con un campo personalizado de conexión de Planning a un objeto de Workfront.
* Debe tener permisos de contribución para un espacio de trabajo en Workfront Planning para poder conectar o desconectar registros del campo de conexión de Planning de un objeto de Workfront.
* Los tipos de registros de Workfront Planning deben conectarse primero a los tipos de objetos de Workfront. Para obtener más información, consulte [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).Esto hace que los registros de Workfront Planning sean accesibles desde Workfront.
* Puede conectar o desconectar registros del campo de conexión de Planning de un objeto de Workfront sólo para objetos que puedan tener conexiones de Workfront Planning.

  Por ejemplo, puede adjuntar un formulario personalizado con un campo de conexión de Planning a las tareas, pero no puede conectar objetos de Workfront Planning a las tareas.
* No se puede editar un campo de conexión de Planning al editar objetos de Workfront de forma masiva.
* Un tipo de registro solo se muestra en un campo personalizado de conexión de Planning de un objeto de Workfront cuando se habilita la opción Crear campo correspondiente en el tipo de registro vinculado al crear la conexión entre dos tipos de registro.

  Para obtener más información, consulte [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).

### Administrar conexiones de registro desde el tipo de campo Conexión de Planning

1. Vaya a uno de los siguientes tipos de objetos que se han conectado con un tipo de registro de Workfront Planning:

   * Proyecto
   * Portafolio
   * Programa
   * Compañía
   * Grupo

1. Haga clic en **&lt; Objeto > Detalles** en el panel izquierdo.
1. (Condicional) Agregue un formulario personalizado con al menos un campo de conexión de Planning para el objeto seleccionado, si no hay ninguno presente.

   >[!NOTE]
   >
   >El administrador de Workfront o de grupo debe crear primero el formulario y agregarle un campo de conexión de Planning para poder agregarlo a un objeto.


1. Haga clic dentro del campo para agregar registros conectados y, a continuación, haga clic en la flecha hacia abajo dentro del campo para seleccionar registros de la lista.

   ![Campo de conexión de Planning en el proyecto con la lista de registros abierta](assets/planning-connection-field-on-project-with-record-list-open.png)

   >[!TIP]
   >
   >No se pueden agregar registros a los campos de conexión de Planning asociados a objetos de Workfront que no sean el objeto seleccionado cuando se configuró el campo.
   >
   >Por ejemplo, no se pueden agregar registros a un campo de conexión de Planning creado para una conexión de Portfolio desde el formulario personalizado de un proyecto.
   >
   >Hay una indicación de que el objeto del campo y el objeto seleccionado no coinciden.
   >
   >![Advertencia: campo de conexión de Planning de objeto no compatible en el formulario](assets/warning-unsupported-object-planning-connection-field-on-form.png)

1. Haga clic fuera de la lista para cerrarla.

   Ocurren lo siguiente:

   * Los registros se conectan inmediatamente al objeto Workfront y se muestran en el campo Planning connection y en la sección Planning del objeto Workfront.
   * El objeto Workfront se agrega al campo conectado del registro de Workfront Planning.
   * Los valores de los campos de búsqueda de Workfront conectados al registro de Planning se rellenan en Workfront Planning.
   * Si el administrador de grupo o Workfront agregó campos de búsqueda de registros al crear el formulario personalizado, los campos de búsqueda del registro se rellenarán automáticamente en una vista de tabla. La vista de tabla del campo de conexión de Planning es de sólo lectura.

     ![Campo de conexión de Planning con tabla en el formulario personalizado de detalles del proyecto](assets/planning-connection-field-with-table-on-project-details-custom-form.png)

     >[!NOTE]
     >
     >La vista de tabla solo se muestra cuando se han agregado campos de búsqueda al campo Conexiones de Planning en el formulario personalizado.


1. (Opcional) Haga clic en el nombre de un registro o pase el ratón sobre el nombre del registro de la tabla y, a continuación, haga clic en el icono **Abrir registro** ![Icono Abrir registro en el formulario personalizado de conexión de Planning](assets/open-record-icon-on-planning-connection-custom-form.png) en el campo Conexión de Planning para abrirlo en Workfront Planning.
Se abre el cuadro de vista previa de detalles del registro de Workfront Planning.
1. Revise o edite la información sobre el registro o haga clic en el icono **Abrir en una ficha nueva** ![Abrir registro en una ficha nueva](assets/open-details-in-a-new-tab-icon.png) para abrir la página de detalles del registro.

1. (Opcional) En el formulario personalizado de Workfront, haga clic en el icono **Quitar** ![Quitar icono](assets/remove-icon.png) situado junto al nombre del registro para quitarlo del campo de conexión de Planning y desconectarlo del objeto de Workfront.
El objeto Workfront se desconecta del registro de Planning y cualquier información de búsqueda de Workfront se quita del registro.

1. Haga clic en **Guardar cambios** para guardar el formulario personalizado y cualquier otro cambio que haya realizado en el objeto de Workfront.
