---
product-area: projects
navigation-topic: manage-issues
title: Mover problemas
description: Puede mover problemas entre proyectos y tareas.
author: Alina
feature: Work Management
exl-id: 8ab9be3e-0412-43d9-ad1e-75c43613fa82
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/lGDC7Da-QD5o3ItkgZ96T2el-yLo-j1hzzzMz0cj5mw
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1054'
ht-degree: 72%
---
# Mover problemas

<!--Audited: 12/2024-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

Puede mover problemas entre los siguientes objetos:

* De un proyecto a otro
* De una tarea a otra tarea del mismo proyecto o de otro proyecto
* De una tarea al proyecto o a otro proyecto
* De un proyecto a una tarea del mismo proyecto o a una tarea de otro proyecto

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Paquete de Adobe Workfront</td> 
   <td> <p>Cualquiera</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licencia de Adobe Workfront</td> 
   <td> 
   <ul><li>Colaborador o superior</li>
   <li>Ligero o superior para mover problemas en la sección Problemas de un proyecto</li></ul>
   O
   <ul>   <li><p>Solicitud o superior</p></li>
   <li><p>Revise o aumente la licencia para mover problemas en la sección Problemas de un proyecto.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configuraciones de nivel de acceso</td> 
   <td> <p>Editar acceso a Problemas</p> <p>Acceso de visualización o superior a proyectos y tareas</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Permisos de objeto</td> 
   <td> <p>Permisos de administración para el problema</p> <p>Permisos de aportación para el elemento al que está moviendo el problema con la posibilidad de Añadir problemas.</td> 
  </tr> 
 </tbody> 
</table>

*Para obtener información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>New:</p> 
   <ul><li>Contributor or higher</li>
   <li>Light or higher to move issues in the Issues section of a project</li></ul>
   <p>Current:</p>
   <ul>
   <li><p>Request or higher</p></li>
   <li><p>Review or higher license to move issues in the Issues section of a project.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are moving the issue with the ability to Add Issues.</td> 
  </tr> 
 </tbody> 
</table>
-->

## Consideraciones sobre cómo mover problemas

Tenga en cuenta lo siguiente al mover problemas que contienen documentos o están asociados a una cola de solicitudes:

* El administrador del sistema o del grupo puede impedir que se muevan los problemas que tienen horas registradas, según la configuración de la preferencia Permitir a los usuarios mover tareas y problemas con horas registradas en el área Configuración. Para obtener más información, consulte [Configurar las preferencias de tareas y problemas de todo el sistema](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md).

* **Cuando un problema está asociado con una cola de solicitudes:** cuando mueve un problema a otro objeto y el problema está asociado con una cola de solicitudes, el problema movido ya no se asocia con la cola original desde la que se originó el primer problema.
* **Cuando se adjunta un documento al problema:** cuando se mueve un problema a otro objeto y el problema tiene un documento adjunto, el documento, sus versiones y revisiones también se mueven al nuevo problema. Las aprobaciones asociadas con el documento no se mueven.
* **Cuando un problema está vinculado a un documento o a una carpeta:** cuando mueve un problema que tiene documentos o carpetas vinculados a un servicio de terceros como Google Drive, los vínculos a los documentos se mueven con el problema.
* **Cuando mueve problemas entre proyectos con diferentes tipos de almacenamiento**: puede mover un problema de un proyecto de almacenamiento de Workfront heredado a un proyecto de almacenamiento de nube de Adobe. No puede mover un problema de un proyecto de Adobe Cloud Storage a un proyecto de Workfront Storage heredado. Es posible que la instancia de Workfront no tenga ambos tipos de almacenamiento de documentos.

  Para obtener más información, consulte [Portabilidad de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) en [Novedades del almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* **Cuando mueve un problema de un proyecto de almacenamiento heredado de Workfront a un proyecto de almacenamiento en la nube de Adobe**:

  * Los comentarios, los campos personalizados y las asignaciones se mueven con el problema.
  * Los documentos, las carpetas de archivos, las pruebas y los flujos de trabajo de aprobación permanecen en el proyecto original.
  * Se eliminan las aprobaciones de trabajo y los enlaces de objetos de resolución.
  * Se eliminan los archivos adjuntos del documento en los comentarios.

  Workfront cambia automáticamente el nombre del problema si el nombre no sigue las reglas de nomenclatura del almacenamiento en la nube de Adobe.

  Para obtener más información, consulte [Reglas de nomenclatura de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) en [Novedades del almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Desplazamiento de problemas a una lista

Puede mover uno o varios problemas de una lista de problemas o de un informe de problemas.

1. Vaya al proyecto que contiene el problema o problemas que desea mover.

   O

   Vaya a un informe de problema.

1. Si seleccionó ir a un proyecto, haga clic en **Problemas** en el panel izquierdo.
1. Seleccione el problema o problemas que desee mover, haga clic en el **menú Más** en la parte superior de la lista de problemas y luego haga clic en **Mover a**.

   ![Copiar y mover a vínculos](assets/copy-and-move-to-links-for-issue-in-a-list-nwe-350x119.png)

1. Continúe moviendo los problemas, tal como se describe en la sección [Mover un solo problema](#move-a-single-issue) a partir del paso 2.

## Desplazamiento de un solo problema {#move-a-single-issue}

Puede mover un problema al verlo.

### Desplazamiento de un solo problema

1. Vaya a un problema que desee mover, haga clic en el menú **Más** ![Menú más](assets/more-icon.png) que se encuentra a la derecha del nombre del problema y, a continuación, haga clic en **Mover a**.

   ![Mover en el nivel de problema](assets/nwe-move-at-issue-level-highlighted-350x579.png)

   Se muestra el cuadro **Mover problema**.

   ![Mover cuadro de problema](assets/move-issue-box-nwe-350x280.png)

1. En la sección **Seleccionar proyecto de destino**, especifique el nombre del proyecto al que desea mover los problemas. El nombre del proyecto actual se muestra de forma predeterminada.

   >[!TIP]
   >
   >En la lista solo se muestran 100 proyectos.

1. (Condicional) Haga clic en **Solicitar acceso** si no cuenta con acceso para mover problemas al proyecto.
1. (Condicional) Continúe moviendo el problema en el proyecto de destino seleccionado sin solicitar acceso si tiene acceso para añadir problemas a una de las tareas del proyecto de destino.

   ![Mover problema y solicitar acceso](assets/move-issue-request-access-from-project-nwe-350x118.png)

   >[!TIP]
   >
   >Se muestran mensajes similares si el proyecto seleccionado está pendiente de aprobación, completado o inactivo, cuando el administrador de Workfront impide añadir problemas a estos proyectos. Para obtener más información, consulte [Configurar las preferencias de proyecto de todo el sistema](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. (Opcional) En la sección **Opciones**, anule la selección de cualquiera de los elementos enumerados en la tabla siguiente para eliminarlos del problema que se movió. Todas las opciones están seleccionadas de forma predeterminada.

   >[!IMPORTANT]
   >
   >Si se anula la selección de elementos en la lista Opciones, se pierden datos. La información del problema existente se eliminará y no se podrá recuperar.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Seleccionar todo</td> 
      <td>Anule la selección de esta opción para eliminar toda la información del problema al moverlo a su nueva ubicación. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Asignaciones</td> 
      <td>Elimina los usuarios, funciones o equipos asignados al problema.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Progreso</td> 
      <td>Elimina el porcentaje completado, si lo hay, del problema. </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><p>Documentos</p></td> 
      <td> <p>Elimina todo lo que hay en la pestaña de documentos, incluidas las versiones de los documentos, los documentos vinculados y las carpetas.

   <b>NOTA</b>

   Si decide que los documentos no se muevan con el problema, los documentos se eliminarán y se enviarán a la papelera de reciclaje durante 30 días. Un administrador puede restaurarlos y se restaurarán en el problema movido.

   Si el problema se elimina después de haberlo movido, los documentos restaurados se colocarán en el área Documentos de la página del usuario del administrador que los restaura.
   <br> </p>
   <p>Cuando se mueve un problema de un proyecto de almacenamiento heredado de Workfront a un proyecto de almacenamiento en la nube de Adobe, esta opción no está seleccionada y no está disponible. Los documentos permanecen en el proyecto original.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Permisos</td> 
      <td>Elimina las entidades con las que se comparte el problema. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Actualizaciones</td> 
      <td>Elimina los comentarios de la sección Actualizaciones del problema.</td> 
     </tr> 
    </tbody> 
   </table>


1. (Opcional) En la sección **Seleccionar tarea**, seleccione la tarea a la que desea mover el problema.
1. Haga clic en **Mover problema** o en **Mover problemas**, si ha seleccionado varios problemas en una lista.

   Los problemas movidos se añaden al proyecto especificado.




