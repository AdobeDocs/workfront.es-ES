---
title: Creación de jerarquías de Workspace
description: Como administrador de espacio de trabajo, puede crear varias jerarquías de espacio de trabajo entre los tipos de registro en Adobe Workfront Planning. Después de conectar los tipos de registro en un espacio de trabajo y crear una jerarquía, los tipos de registro se conectan entre sí, con un tipo de registro designado como principal y hasta tres tipos de registro configurados como secundarios.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 2f83c427-4439-499d-a0b2-fc8630552cae
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/SrMrI5ZjxxF1E40TcOgwNjTwWUMpQ3EeXREFjDmr45E'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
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
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 4%
---
# Crear jerarquías de espacio de trabajo

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>    

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

Como administrador de espacio de trabajo, puede crear varias jerarquías de espacio de trabajo entre tipos de registro en Adobe Workfront Planning.

Una vez que los tipos de registros están conectados en un espacio de trabajo, puede crear una jerarquía que organice esas conexiones.

Las jerarquías organizan los tipos de registro y de objeto en relaciones principal-secundario y pueden contener hasta 4 tipos de objeto cada uno. Se pueden crear hasta cinco jerarquías en un espacio de trabajo.

Si todavía no existe una conexión entre dos tipos de registro, se puede crear a medida que se configura la jerarquía. Una vez definida, la jerarquía establece una ruta estructurada entre los tipos de registros relacionados dentro del espacio de trabajo.

Las jerarquías generan rutas de exploración <!--<span class="preview"> and hierarchy maps </span>--> para sus registros respectivos que se muestran en sus encabezados. De este modo, los usuarios saben dónde se encuentran en la jerarquía en cualquier fase del flujo de trabajo.

Para obtener información general acerca de jerarquías y rutas de exploración, vea [Información general sobre jerarquías y rutas de exploración](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md).

<!--
<div class="preview">

For information about record hierarchies, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>
-->

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para realizar los pasos de este artículo:  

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
   <td>   <p>Administración de permisos en un espacio de trabajo</p>  
   <p>Los administradores del sistema tienen permisos para todos los espacios de trabajo, incluidos los que no crearon</p>  </td> 
  </tr>  
</tbody> 
</table>

Para obtener más información acerca de los requisitos de acceso de Workfront, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Creación de una jerarquía de Workspace

{#step1-to-planning}

1. Haga clic en una tarjeta de Workspace.
1. Haga clic en el menú **Más** ![Menú más](assets/more-menu.png) que se encuentra a la derecha del nombre del área de trabajo y, a continuación, haga clic en **Configuración**.
La sección **Jerarquías** se abre de manera predeterminada.
1. Haga clic en **Nueva jerarquía** en la esquina superior derecha de la página **Jerarquías**.
1. Haga clic en **Agregar objeto** y seleccione un tipo de objeto en el menú desplegable. Va a ser el primer tipo de objeto de la jerarquía. <!--logged bug to correct to "Add object type"-->

   El primer tipo de objeto sólo puede ser un tipo de registro de Planning.

   Los proyectos de Workfront no se pueden seleccionar como principales de otros tipos de objeto en una jerarquía.

1. Haga clic en **Agregar objeto** para agregar un segundo tipo de objeto, que es el primer elemento secundario de la jerarquía, y después seleccione otro tipo de objeto en el menú desplegable.
Cada tipo de objeto adicional se convierte en secundario de los tipos de objeto anteriores.

   ![Nuevo cuadro de jerarquía sin campo seleccionado](assets/new-hierarchy-modal-without-connecte-fielf-selected.png)

1. Haga clic en **Campo conectado de Select** para indicar qué campo conecta los dos objetos.
1. (Condicional) Si hay varios campos de conexión, seleccione uno en la lista,

   O

   Haga clic en **Agregar nueva conexión** para agregar un nuevo campo de conexión.

   Esto crea un campo de conexión a partir del tipo de registro que está utilizando como principal y un campo de conexión correspondiente a él desde el tipo de registro que está utilizando como secundario.

   Si está creando una conexión con proyectos de Workfront, no se crea ningún campo en el proyecto.

1. (Condicional) Si no hay campos conectados disponibles, haga clic en **Crear conexión**, agregue una nueva conexión y haga clic en **Guardar**.

1. (Condicional) Si va a agregar una nueva conexión, haga lo siguiente:

   1. Agregue un nombre para el campo conectado en el cuadro **Nombre**.
   1. Select de los siguientes tipos de conexión:

      * **Varios a varios**
      * **Uno a varios**
      * **Varios a uno**
      * **Uno a uno**

   1. Select cuenta con uno de los siguientes tipos de apariciones en registros:

      * **Nombre e imagen**
      * **Nombre**
      * **Imagen**

      Para obtener más información, consulte [Conectar tipos de registro](/help/quicksilver/planning/architecture/connect-record-types.md).

   1. Haga clic en **Guardar**.

1. (Condicional) Si el campo **Crear correspondiente en el tipo de registro vinculado** no se seleccionó cuando se creó el campo conectado, se produce un error y debe realizar primero lo siguiente: <!--check back on these steps; this is supposed to be seamless, but now you have to abandon creating a hierarchy to do this-->

   1. Haga clic en **Cancelar** en el cuadro **Nueva jerarquía**.
   1. Haga clic en la flecha hacia atrás situada a la izquierda del nombre del espacio de trabajo y, a continuación, haga clic en la tarjeta del tipo de registro que desee elegir como principal.
   1. Abra la vista de tabla del tipo de registro seleccionado en el paso anterior, vaya al campo de conexión con el tipo de objeto que desea utilizar como secundario, pase el ratón sobre el encabezado de la columna y, a continuación, haga clic en el campo **Editar**.
   1. Active la configuración **Crear campo correspondiente en el tipo de registro vinculado** y, a continuación, haga clic en **Guardar**.
   1. Vuelva al área **Configuración** del área de trabajo y haga clic de nuevo en **Nueva jerarquía**; a continuación, siga los pasos para crear una jerarquía.

1. (Opcional) Siga agregando hasta 4 tipos de objetos a las jerarquías siguiendo los pasos anteriores. Puede agregar primero todos los tipos de objetos y, a continuación, agregar los campos de conexión entre ellos.
1. (Opcional) Haga clic en el icono **Quitar** ![Quitar icono](assets/minus-icon.png) para quitar una conexión.
1. Haga clic en **Guardar** para guardar la jerarquía.

   >[!TIP]
   >
   >El botón **Guardar** aparece atenuado si no dispone de todos los campos conectados.

   Ocurren lo siguiente:

   * La jerarquía se agrega a la sección **Jerarquías** del área de trabajo.
   * Los registros que rellenan los campos de conexión muestran todas las conexiones en sus rutas de exploración, cuando va a la página de un registro.

   <!--
   <div class="preview">

   * The hierarchy map is created for the record's Connections page. For information, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md).
   
   </div>
   -->

   >[!NOTE]
   >
   >Puede conectar un registro de un tipo de registro secundario hasta 10 registros de un tipo de registro principal.
   >
   >Para obtener más información, consulte [Información general sobre jerarquía y ruta de exploración](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md).

1. (Opcional) Pase el ratón sobre una jerarquía y luego haga clic en el menú **Más**.

   ![Menú Más de jerarquía expandido](assets/hierarchy-more-menu-expanded.png)

1. Haga clic en una de las siguientes opciones:

   * **Editar**: Se abre el cuadro **Editar jerarquía** donde puede realizar cambios.
   * **Eliminar**: Esto elimina la jerarquía de forma permanente. Las jerarquías eliminadas no se pueden recuperar. Los campos de conexión no se eliminan.

1. (Opcional) Haga clic en el nombre del último tipo de registro de la jerarquía y, a continuación, en el nombre de un registro de la vista de ese tipo de registro. Se abre la página de detalles del registro. Busque la jerarquía que creó en la ruta de exploración de un registro en la parte superior de la página del registro.

   Para obtener más información, consulte [Administrar el diseño de la página de registros](/help/quicksilver/planning/records/manage-the-record-page.md).





