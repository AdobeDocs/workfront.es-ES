---
product-area: projects
navigation-topic: manage-issues
title: Copiar problemas
description: Puede copiar un problema o una solicitud y guardarlo en el mismo o en otro proyecto. También puede copiar un problema de una tarea a otro proyecto.
author: Alina
feature: Work Management
exl-id: a28adc22-825f-401e-9ed2-efddaa297b8d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/y-P-xACJrapngrLH55mHRu5Xv56xUs3oO0OkTwHSA9M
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
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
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
source-wordcount: '1175'
ht-degree: 77%
---
# Copiar problemas

<!--Audited: 08/2025-->

Puede copiar un problema o una solicitud y guardarlo en el mismo o en otro proyecto. También puede copiar un problema de una tarea a otro proyecto.

Puede copiar problemas de los siguientes objetos:

* De un proyecto al mismo proyecto (duplicarlo en el mismo proyecto)
* De una tarea a la misma tarea (duplicarla si se encuentra en la misma tarea)
* De un proyecto a otro
* De una tarea a un proyecto

>[!TIP]
>
>&quot;Problemas&quot; y &quot;solicitudes&quot; se usan indistintamente en Workfront. Puede registrar los problemas tanto de los proyectos como de las tareas para indicar el trabajo imprevisto que debe resolverse. También puede enviar solicitudes que se registren como problemas en un proyecto designado como una cola de solicitudes.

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
   <ul><li><p>Colaborador o superior</p> </li>
   <li><p>Licencia básica o superior para copiar un problema en la sección Problemas de un proyecto</p></li></ul>
   O
   <ul><li><p>Solicitante o superior</p> </li>
   <li><p>Licencia del revisor o superior para copiar un problema en la sección Problemas de un proyecto</p></li></ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configuración de nivel de acceso</td> 
   <td> <p>Editar acceso a Problemas</p> <p>Acceso de visualización o superior a proyectos y tareas</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Permisos de objeto</td> 
   <td> <p>Permisos de administración para el problema</p> <p>Permisos de aportación para el elemento en el que está copiando el problema con la posibilidad de Añadir problemas.</p></td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información sobre el contenido de esta tabla, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Request or higher</p> <p>Review or higher license to copy an issue in the Issues section of a project.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level*</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> <p>Note: If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information about access to issues in your Access Level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/grant-access-issues.md" class="MCXref xref">Grant access to issues</a>. For information on how a Workfront administrator can change your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are copying the issue to with the ability to Add Issues.</p> <p> For information about granting permissions to issues, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/share-an-issue.md" class="MCXref xref">Share an issue </a></p> <p>For information on requesting additional permissions, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Consideraciones al copiar problemas

### Consideraciones generales al copiar problemas

Tiene la oportunidad de seleccionar si desea copiar algunos elementos asociados al problema en el problema copiado durante el proceso de copia. Sin embargo, algunos elementos se transfieren al nuevo problema de forma predeterminada, mientras que otros no, según la descripción de las listas siguientes.

Los siguientes elementos se copian en el nuevo problema de forma predeterminada:

* Contacto primario
* Formularios personalizados. La información de los campos personalizados se copia en el nuevo problema solo cuando se selecciona Datos personalizados en el proceso de copia.
* Aprobaciones
* Fechas de inicio planificado y finalización planificada

Los objetos siguientes no se copian en el nuevo problema de forma predeterminada:

* Horas registradas

### Consideraciones sobre problemas asociados a documentos o colas de solicitudes

Tenga en cuenta lo siguiente al copiar problemas que contienen documentos o están asociados a una cola de solicitudes:

* **Cuando un problema está asociado a una cola de solicitudes:** cuando se copia un problema en otro objeto y el problema está asociado a una cola de solicitudes, el problema copiado ya no se asocia a la cola original desde la que se originó el primer problema.
* **Cuando se adjunta un documento al problema:** cuando se copia un problema en otro objeto y el problema tiene un documento adjunto, el documento y sus versiones también se transfieren al nuevo problema. Las pruebas o aprobaciones asociadas al documento no se transfieren.
* **Cuando un problema está vinculado a un documento o a una carpeta:** al copiar un problema que tiene documentos o carpetas vinculados a un servicio de terceros como Google Drive, los vínculos a los documentos se transfieren al problema copiado.
* **Cuando copia problemas entre proyectos con diferentes tipos de almacenamiento**: puede copiar un problema de un proyecto de almacenamiento de Workfront heredado a un proyecto de almacenamiento de nube de Adobe. No puede copiar un problema de un proyecto de almacenamiento en la nube de Adobe a un proyecto de almacenamiento de Workfront heredado. Es posible que la instancia de Workfront no tenga ambos tipos de almacenamiento de documentos.

  Para obtener más información, consulte [Portabilidad de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) en [Novedades del almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* **Cuando copia un problema de un proyecto de almacenamiento heredado de Workfront en un proyecto de almacenamiento en la nube de Adobe**:

  * Se copian los campos personalizados y las asignaciones.
  * Los comentarios se copian al seleccionar la opción Actualizaciones. Los archivos adjuntos del documento en los comentarios no se copian.
  * Los documentos, las carpetas de archivos, las pruebas y las aprobaciones de trabajo no se copian.

  Workfront cambia automáticamente el nombre del problema copiado si el nombre no sigue las reglas de nomenclatura del almacenamiento en la nube de Adobe. Para obtener más información, consulte [Reglas de nomenclatura de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) en [Novedades del almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Copiar problemas en una lista

Puede copiar uno o varios problemas desde una lista de problemas o desde un informe de problemas.

1. Vaya al proyecto que contiene el problema que desea copiar.

   O

   Vaya a un informe de problema.

1. Si seleccionó ir a un proyecto, haga clic en **Problemas** en el panel izquierdo.
1. Seleccione el problema o problemas que desee copiar, haga clic en el **menú Más** en la parte superior de la lista de problemas y, a continuación, haga clic en **Copiar en**.

   ![Copiar problema en la lista](assets/copy-issue-in-list-nwe-350x169.png)

1. Continúe copiando el problema, tal como se describe en la sección [Copiar un solo problema](#copy-a-single-issue) a partir del paso 2.

   <!--
    
   (NOTE: ensure step number stays accurate)
    
   -->

## Copiar un solo problema {#copy-a-single-issue}

Puede copiar un problema al verlo.

1. Vaya a un problema que desee copiar y, a continuación, haga clic en el menú **Más** ![Menú más](assets/more-icon.png) que se encuentra a la derecha del nombre del problema. Después, **Copiar en**.

   ![Copiar en el nivel de problema](assets/nwe-copy-at-issue-level-highlighted-350x580.png)

   Se muestra el cuadro **Copiar problema**.

   ![Copiar cuadro de problema](assets/copy-issue-box-nwe-350x285.png)

1. En la sección **Seleccionar proyecto de destino**, especifique el nombre del proyecto donde desea copiar los problemas. El nombre del proyecto actual se muestra de forma predeterminada.

   >[!TIP]
   >
   >En la lista solo se muestran 100 proyectos.

1. (Condicional) Haga clic en **solicitar acceso** si no tiene acceso para copiar problemas en el proyecto.
1. (Condicional) Continúe copiando el problema en el proyecto de destino seleccionado sin solicitar acceso si tiene acceso para añadir problemas a una de las tareas del proyecto de destino.

   ![Copiar problema y solicitar acceso](assets/copy-issue-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >Se muestran mensajes similares si el proyecto seleccionado está pendiente de aprobación, completado o inactivo, cuando el administrador de Workfront impide añadir problemas a estos proyectos. Para obtener más información, consulte [Configurar las preferencias de proyecto de todo el sistema](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. (Opcional) En la sección **Opciones**, anule la selección de cualquiera de los elementos enumerados en la tabla siguiente para eliminarlos del nuevo problema. Todas las opciones están seleccionadas de forma predeterminada.

   >[!NOTE]
   >
   >Esto solo afecta a los problemas copiados, no a los problemas originales.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Asignaciones</td> 
      <td>Elimina los usuarios, funciones o equipos asignados al problema.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Progreso</td> 
      <td>Elimina el porcentaje completado, si lo hay, del problema.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documentos</td> 
      <td><span style="line-height: 1.5;">Quita todo lo que hay en la ficha de documentos, incluidas las versiones de documentos, los documentos vinculados y las carpetas.</span> <br>De manera predeterminada, las revisiones y aprobaciones de documentos no se pueden copiar en otro problema.
      <p>Cuando copia un problema de un proyecto de almacenamiento heredado de Workfront a un proyecto de almacenamiento en la nube de Adobe, esta opción no está seleccionada y no está disponible.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Permisos</td> 
      <td>Elimina las entidades con las que se comparte el problema. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Actualizaciones</td> 
      <td>Elimina los comentarios de la sección Actualizaciones del problema.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Datos personalizados</td> 
      <td>Elimina la información del formulario personalizado del problema, así como la información de los formularios personalizados asociados con los documentos adjuntos al problema, si también se copian con este. Los formularios personalizados permanecerán adjuntos a los problemas y documentos, pero la información de los formularios no se transferirá al nuevo problema. </td> 
     </tr> 
    </tbody> 
   </table>

1. (Opcional) En la sección **Seleccionar tarea**, seleccione la tarea a la que desea mover el problema.
1. Haga clic en **Copiar problema** o en **Copiar problemas** si ha seleccionado varios problemas en una lista.

   Los problemas copiados se añaden al proyecto especificado.


