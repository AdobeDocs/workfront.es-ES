---
title: Editar espacios de trabajo
description: Puede editar la información de un espacio de trabajo existente, como cambiarle el nombre.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 374b6d9c-69a9-4a73-8708-51c14a78c7c9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/krlFOQ-FeaEJt6oJgGp6FuE-6OaOxeW7sz48WmmuRbE'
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
source-git-commit: 578d30796b90bde9123847cc231e1a7948de4d52
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 9%
---
# Editar espacios de trabajo


<span class="preview">La información de esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>



{{planning-important-intro}}

En Planificación de Workfront de Adobe, los espacios de trabajo son ubicaciones centralizadas para que los equipos planifiquen el trabajo.

Un espacio de trabajo es un conjunto de tipos de registros que utiliza un equipo y que representa el ciclo de vida del trabajo del equipo. Puede personalizar por completo los espacios de trabajo en Planificación de Workfront de Adobe.

Para obtener información acerca de cómo crear espacios de trabajo, vea [Crear espacios de trabajo](/help/quicksilver/planning/architecture/create-workspaces.md).

Todos los cambios que realice en un espacio de trabajo son visibles para todos los que tengan al menos permisos de visualización en el espacio de trabajo.

Un espacio de trabajo se puede editar de las siguientes maneras:

* Manualmente.

  Este artículo describe cómo editar manualmente un espacio de trabajo.

* Uso de Planning Designer con tecnología de IA. Actualmente, esta funcionalidad solo está disponible en un programa limitado de Beta.

  Para obtener más información, consulte [Introducción a Adobe Workfront Planning Designer](/help/quicksilver/planning/general/planning-ai-designer.md).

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
<ul> 
<li><p>Cualquier Workfront o flujo de trabajo con un paquete de Planning</p></li>
O
<li><p>Cualquier paquete de Planning cuando se adquiere como producto independiente</p></li></ul>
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
   <td>  <p>Manage permissions to the workspace </p>   </td> 
  </tr> 
</tbody> 
</table>
-->

## Editar un espacio de trabajo

{{step1-to-planning}}

1. (Condicional) Si es administrador de Workfront, haga clic en una de las siguientes opciones:

   * **Espacios de trabajo en los que participo** para acceder a los espacios de trabajo que ha creado
   * **Todos los espacios de trabajo** para tener acceso a los espacios de trabajo compartidos con usted o creados

   >[!NOTE]
   >
   >No puede editar los espacios de trabajo en la ficha **Espacios de trabajo de ejemplo**. Se recomienda utilizar el paquete de plantillas de varios espacios de trabajo para crear espacios de trabajo similares a los de la pestaña Espacio de trabajo de muestra y editar los suyos propios. Para obtener más información, consulte [Creación de espacios de trabajo](/help/quicksilver/planning/architecture/create-workspaces.md).
1. (Opcional) Haga clic en **Mostrar todo** para mostrar espacios de trabajo adicionales. El vínculo **Mostrar todo** solo se muestra cuando tiene más de dos filas de tarjetas de área de trabajo.
1. (Opcional) Haga clic en **Mostrar menos** para limitar el número de espacios de trabajo que se muestran en la pantalla.
1. <span class="preview"> (opcional y condicional) En la ficha **Espacios de trabajo en los que estoy**, pase el ratón sobre una tarjeta de área de trabajo, haga clic en el menú **Más** y, a continuación, haga clic en **Fijar**.</span>

   <span class="preview">El área de trabajo está anclada en la parte superior de la pestaña. Todos los demás espacios de trabajo se muestran después de los espacios de trabajo anclados, en orden alfabético.</span>

1. <span class="preview">(Opcional y condicional) Haga clic en el icono **Anclar** ![](assets/pin-icon.png) en un área de trabajo anclada o en el menú **Más** y, a continuación, **Desanclar** para quitar un área de trabajo del área anclada de áreas de trabajo en la parte superior de la pestaña.</span>

1. Para editar un espacio de trabajo, realice una de las siguientes acciones:

   * Pase el ratón sobre la tarjeta del área de trabajo y luego haga clic en el menú **Más** ![Menú Más](assets/more-menu.png) en la esquina superior derecha de la tarjeta
     O
   * Haga clic en el icono **search** ![icono de búsqueda](assets/search-icon.png) en la esquina superior derecha de la página de Workspaces para buscar un área de trabajo por nombre y haga clic en una tarjeta de área de trabajo para abrir el área de trabajo; a continuación, haga clic en el menú **Más** ![Menú Más](assets/more-menu.png) situado a la derecha del nombre del área de trabajo.

   >[!TIP]
   >
   >Puede utilizar la siguiente combinación de teclas para abrir el cuadro de búsqueda global desde cualquier página de Workfront Planning y buscar espacios de trabajo
   >
   >* CTRL+K para Windows
   >* ⌘+K para Mac
   >
   >![Cuadro de búsqueda global](assets/global-search-box.png)

1. Haga clic en **Editar**.

   Se muestra el cuadro **Editar espacio de trabajo**.

   ![Editar cuadro de área de trabajo](assets/edit-workspace-box.png)

1. Actualice la siguiente información en el cuadro **Editar espacio de trabajo**:

   * Añada un nombre al espacio de trabajo. <!--did they add a label for this field?-->
   * **Descripción**: agrega información sobre el área de trabajo.
   * Select muestra un icono para asociarlo al espacio de trabajo.

1. Haga clic en **Guardar** para cerrar el cuadro Editar espacio de trabajo y aplicar los cambios.

1. (Opcional) Para agregar una nueva sección de espacio de trabajo, siga uno de estos procedimientos:

   * Haga clic en **Agregar sección** en la parte inferior del área de trabajo.
   * Pase el ratón sobre el nombre de una sección y haga clic en el menú **Más** ![Menú más](assets/more-menu.png), luego haga clic en **Agregar sección arriba** o en **Agregar sección abajo**.

1. (Opcional) Para cambiar la ubicación de una sección, siga uno de estos procedimientos:

   * Pase el ratón sobre el nombre de una sección y haga clic en el icono **asir** ![Icono de asir](assets/grab-icon.png); a continuación, arrástrelo y suéltelo en el lugar correcto.
   * Pase el ratón sobre el nombre de una sección y haga clic en el menú **Más** ![Menú más](assets/more-menu.png), luego haga clic en **Subir** o **Bajar**. La sección se mueve hacia arriba o hacia abajo dentro del espacio de trabajo.

1. (Opcional) Para eliminar una sección de Workspace, haga lo siguiente:

   1. Pase el ratón sobre el nombre de una sección, luego haga clic en el menú **Más** ![Menú más](assets/more-menu.png) y, a continuación, haga clic en **Eliminar**. <!--add screen shot when UI is final?-->
   1. Select una nueva sección para mover todos los tipos de registros a ella y, a continuación, haga clic en **Eliminar**. <!--check the button name; logged a bug to change it to "Delete" from "Delete section".-->

      Todos los tipos de registro se mueven a la sección de selección y esta se elimina.

1. (Opcional) Haga clic en **Agregar tipo de registro** para agregar tipos de registro al área de trabajo.

   Para obtener más información, consulte [Crear tipos de registros](/help/quicksilver/planning/architecture/create-record-types.md).

1. (Opcional) Pase el ratón sobre una tarjeta de tipo de registro, haga clic en el menú **Más** ![Menú más](assets/more-menu.png) en la esquina superior derecha y, a continuación, haga clic en **Editar** para modificar el aspecto de un tipo de registro.

   Para obtener más información, consulte [Editar tipos de registros](/help/quicksilver/planning/architecture/edit-record-types.md).

1. (Opcional) Pase el ratón sobre una tarjeta de tipo de registro, haga clic en el menú **Más** ![Menú más](assets/more-menu.png) en la esquina superior derecha y, a continuación, haga clic en **Eliminar** para eliminar un tipo de registro.

   Para obtener más información, vea [Eliminar tipos de registros](/help/quicksilver/planning/architecture/delete-record-types.md).

1. (Opcional) Pulse y haga clic en una tarjeta de tipo de registro para arrastrarla y soltarla en un nuevo lugar. Puede arrastrar y soltar tipos de registros de una sección de Workspace a otra.

   ![Arrastrar y soltar tipos de registros en un espacio de trabajo](assets/drag-and-drop-record-types-in-a-workspace.png)

1. (Opcional) Haga clic en **Compartir** en la esquina superior derecha del área de trabajo para compartir el área de trabajo con otros usuarios.

   Para obtener más información, vea [Compartir espacios de trabajo](/help/quicksilver/planning/access/share-workspaces.md).
