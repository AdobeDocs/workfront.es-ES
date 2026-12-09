---
product-area: templates
navigation-topic: templates-navigation-topic
title: Copiar y mover tareas de plantilla
description: Puede copiar o mover una tarea de plantilla a la misma plantilla o a otra plantilla.
author: Alina
feature: Work Management
exl-id: a2e09e63-5c88-460c-9996-3a39fbb82150
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/aOCabFAMwrIrdKvjbjYgGcVTV5tBPbCL-rIdjs3FB64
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
source-wordcount: '2554'
ht-degree: 77%
---
# Copiar y mover tareas de plantilla

<!--Audited: 05/2026-->

Puede copiar una tarea de plantilla de una plantilla a otra o moverla a otra plantilla o a otro lugar de la misma plantilla.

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
   <td> <p>Estándar</p>
   <p>Plan</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configuraciones de nivel de acceso</td> 
   <td> <p>Acceso de edición a las plantillas</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Permisos de objeto</td> 
   <td> <p>Administrar permisos para una plantilla.</p> <p>No puede compartir una tarea de plantilla.</p> </td> 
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
   <td> <p>Plan </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to templates</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a template.</p> <p>You cannot share a template task.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Consideraciones para copiar o mover tareas de plantilla

Tenga en cuenta lo siguiente a la hora de copiar tareas de plantilla:

* La siguiente información no se transfiere a la tarea copiada:

  * Hitos

* Puede seleccionar copiar algunos elementos asociados con la tarea de plantilla en la tarea copiada durante el proceso de copia. Sin embargo, de forma predeterminada, los siguientes objetos no se transfieren a la tarea copiada:

  * Comentarios del usuario

* Los formularios personalizados se copian con la tarea de plantilla al copiar una tarea de plantilla. La información de los campos personalizados se transfiere a la nueva tarea de plantilla solo cuando selecciona copiar Datos personalizados.

* Los siguientes elementos se transfieren a la tarea de plantilla copiada de forma predeterminada:

  * Subtareas

Tenga en cuenta lo siguiente a la hora de mover tareas de plantilla:

* La siguiente información se transfiere a la tarea movida de forma predeterminada:

  * Información de formularios y campos personalizados
  * Subtareas
  * Comentarios del usuario

* La siguiente información no se transfiere a la tarea movida:

  * Hitos.

* Puede copiar o mover una tarea de plantilla entre plantillas que utilicen el mismo modelo de almacenamiento. También puede copiar o mover una tarea de plantilla de una plantilla de almacenamiento heredada de Workfront a una plantilla de almacenamiento en la nube de Adobe. No puede copiar ni mover una tarea de plantilla de una plantilla de almacenamiento en la nube de Adobe a una plantilla de almacenamiento de Workfront heredada. Es posible que la instancia de Workfront no tenga ambos tipos de almacenamiento de documentos.

  Para obtener más información, consulte [Portabilidad de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) en [Novedades del almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* Cuando copia una tarea de plantilla de una plantilla de almacenamiento heredada de Workfront a una plantilla de almacenamiento en la nube de Adobe:

  * Las subtareas se incluyen en la copia.
  * Los documentos, las carpetas de archivos, las pruebas y las aprobaciones de trabajo no se copian.
  * Los archivos adjuntos del documento en los comentarios no se copian.

* Cuando mueve una tarea de plantilla de una plantilla de almacenamiento de Workfront heredada a una plantilla de almacenamiento de Adobe en la nube:

  * Las subtareas se mueven con la tarea de plantilla.
  * Los documentos, las carpetas de archivos, las pruebas y los flujos de trabajo de aprobación permanecen en la plantilla original.
  * Se eliminan las aprobaciones de trabajo y los enlaces de objetos de resolución.
  * Se eliminan los archivos adjuntos del documento en los comentarios.

* Cuando copia o mueve una tarea de plantilla de una plantilla de almacenamiento de Workfront heredada a una plantilla de almacenamiento de Adobe en la nube, Workfront cambia automáticamente el nombre de la tarea de plantilla y sus subtareas si sus nombres no siguen las reglas de nomenclatura de almacenamiento de Adobe en la nube. Para obtener más información, consulte [Reglas de nomenclatura de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) en [Novedades del almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Copiar tareas de plantilla

Puede copiar una sola tarea de plantilla o copiar varias tareas de plantilla por lotes.

1. Vaya a la plantilla que contiene la tarea de plantilla o las tareas de plantilla que desea copiar.
1. Haga clic en **Tareas de plantilla** en el panel de la izquierda.
1. Realice una de las siguientes acciones:
   * Seleccione el nombre de una tarea de plantilla para abrirla.
   * Seleccione una o varias tareas de plantilla en la lista.
1. (Condicional) Haga clic en el menú **Más** ![Icono de más](assets/more-icon.png) en la parte superior de la lista de tareas de plantilla o a la derecha del nombre de la tarea de plantilla si ha abierto la tarea y, a continuación, haga clic en **Copiar en** o **Copiar**, según desde dónde acceda a la opción Copiar.
Se abre el cuadro Copiar tarea de plantilla.
   ![Copiar cuadro de tareas de plantilla](assets/copy-template-task-box-unshimmed.png)
1. (Opcional) Cambie el nombre de la tarea de plantilla en el campo **Nombre de tarea de plantilla**.

   >[!TIP]
   >
   >Este campo aparece atenuado y no se puede editar al seleccionar copiar varias tareas de plantilla en una lista. Puede pasar el puntero por encima del campo Nombre de tarea de plantilla y se mostrará una lista de todas las tareas de plantilla seleccionadas.

1. Empiece a escribir el nombre de la **Plantilla de destino** en la que desea copiar la tarea de plantilla en el campo **Seleccionar plantilla de destino** y, a continuación, selecciónela cuando se muestre en la lista.

   >[!TIP]
   >
   >También puede empezar a escribir el número de referencia o introducir el ID de la plantilla. Esto puede ayudarle a distinguir entre plantillas con nombres idénticos.

   El nombre de la plantilla actual se muestra de forma predeterminada. Si desea copiar la tarea de plantilla dentro de la misma plantilla, deje este campo sin cambiar.

   >[!TIP]
   >
   >Puede copiar tareas de plantilla en una plantilla con el mismo modelo de almacenamiento o desde una plantilla de almacenamiento de Workfront heredada a una plantilla de almacenamiento de nube de Adobe. No puede copiar tareas de plantilla de una plantilla de almacenamiento en la nube de Adobe a una plantilla de almacenamiento de Workfront heredada. Es posible que la instancia de Workfront no tenga ambos tipos de almacenamiento de documentos.
   >
   >Para obtener más información, consulte [Portabilidad de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) en [Novedades del almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).


1. (Condicional) Haga clic en **solicitar acceso** para solicitar acceso a la plantilla de destino si no tiene acceso a la plantilla seleccionada.
1. (Condicional) Continúe copiando la tarea de plantilla en la plantilla de destino seleccionada sin solicitar acceso si tiene acceso para añadir tareas de plantilla a una de las tareas de plantilla de la plantilla de destino.

1. Haga clic en **Opciones** en el panel izquierdo y, a continuación, anule la selección de los atributos de tarea de plantilla que no desee copiar con la tarea de plantilla. Todas las opciones están seleccionadas de forma predeterminada.

   >[!TIP]
   >
   >Si anula la selección de **Seleccionar todo**, se anularán todas las opciones.

   Anule la selección de las siguientes opciones para no transferirlas a la tarea de plantilla copiada. En la tabla siguiente se describe lo que sucede cuando se anula la selección de las opciones:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
    <tr> 
      <td role="rowheader">Seleccionar todo</td> 
      <td>Anule la selección de esta opción para eliminar toda la información de la tarea de plantilla al copiarla en su nueva ubicación. </td> 
     </tr>
     <tr> 
      <td role="rowheader">Restricción</td> 
      <td> <p>La restricción de tarea de plantilla se establece en Lo antes posible o Lo más tarde posible según la configuración del modo de programación de la plantilla.</p> <p> Si se selecciona, la restricción actual de la tarea de plantilla se transfiere a la tarea de plantilla copiada. </p> 
      <p><b>NOTA</b>

   Cuando se copia una tarea de plantilla con restricciones específicas de fecha en otra plantilla y las fechas de restricción de la tarea de plantilla están fuera de las fechas de la nueva plantilla, la delimitación de la tarea de plantilla cambia a Lo antes posible o Lo más tarde posible o se ajustan las fechas planificadas de inicio o finalización de las plantillas.

   Los siguientes son ejemplos de restricciones específicas de la fecha:
   <ul>
      <li> Debe iniciarse el</li>
      <li> Debe finalizarse el</li>
      <li> No iniciar antes del</li>
      <li> No iniciar después del</li>
      </ul>
     </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Asignaciones</td> 
      <td> <p>Todas las asignaciones se quitan de la tarea de plantilla. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Proceso de aprobación</td> 
      <td><p>Todos los procesos de aprobación se eliminan de la tarea de plantilla.</p>
      <p>Cuando copia una tarea de plantilla de una plantilla de almacenamiento heredada de Workfront a una plantilla de almacenamiento en la nube de Adobe, esta opción no está seleccionada y no está disponible.</p></td> 
     </tr>

   <tr> 
      <td role="rowheader">Todas las predecesoras</td> 
      <td> <p>Esto significa que las dependencias no se transferirán a las tareas de plantilla copiadas. </p> <p>Si se selecciona esta opción, se conservan las tareas predecesoras dentro del grupo de tareas de plantilla copiadas y se eliminan otras.</p> </td> 
     </tr>
     <tr> 
      <td role="rowheader">Datos personalizados</td> 
      <td> <p>Los valores de los campos personalizados se borran y los formularios personalizados se transfieren a la tarea de plantilla copiada. </p> <p>Cuando se seleccionan, tanto los formularios como los valores de los campos personalizados se transfieren a la tarea de plantilla copiada. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Información financiera</td> 
      <td>La información financiera de la tarea de plantilla copiada se elimina y Workfront actualiza el tipo de coste de la tarea de plantilla a Sin coste y el tipo de ingresos de la tarea de plantilla a No facturable.
      </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documentos</td> 
      <td> <p>Los documentos adjuntos a la tarea de plantilla no se transfieren a la tarea de plantilla copiada. Esto incluye versiones, pruebas y documentos vinculados.</p> <p><b>NOTA</b></p>

   <p>Esto no incluye las aprobaciones de documentos. Las aprobaciones de documentos nunca se pueden copiar cuando se copia una tarea de plantilla.</p>
      <p>Cuando copia una tarea de plantilla de una plantilla de almacenamiento heredada de Workfront a una plantilla de almacenamiento en la nube de Adobe, esta opción no está seleccionada y no está disponible.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Notificaciones de recordatorio</td> 
      <td>Los recordatorios de la tarea de plantilla no se transfieren a la tarea de plantilla copiada. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Gastos</td> 
      <td>Los gastos registrados en la tarea de plantilla no se transfieren a la tarea de plantilla copiada. </td> 
     </tr>  
    </tbody> 
   </table>


1. (Opcional) Haga clic en **Seleccionar principal** en el panel izquierdo y, a continuación, seleccione la tarea de plantilla en la plantilla de destino que desea que sea la principal de la tarea de plantilla copiada.

   >[!TIP]
   >
   >Al seleccionar copiar varias tareas de plantilla en una lista, todas las tareas de plantilla seleccionadas se convierten en las tareas secundarias de la tarea principal seleccionada y se añaden después de las tareas secundarias existentes.

   Seleccione un elemento principal mediante una de las siguientes acciones:

   * En la lista de tareas de plantilla, seleccione una de las tareas principales del plan de la plantilla.
   * Haga clic en el icono de búsqueda ![Icono de búsqueda](assets/search-icon.png) y busque una tarea de plantilla principal por nombre.

   La tarea de plantilla debe aparecer en la lista.

1. Seleccione el botón de opción del elemento principal, una vez encontrado.

   Si no selecciona una tarea de plantilla principal, las tareas de plantilla se copian como tareas de plantilla principales en lugar de subtareas y se colocan al final de la lista de tareas de plantilla en la plantilla de destino.

1. Haga clic en **Copiar tarea de plantilla**.

   Las tareas de plantilla copiadas ahora están en la plantilla especificada y son subtareas de la tarea de plantilla principal seleccionada o las últimas tareas de plantilla de la plantilla.


## Mover tareas de plantilla

Puede mover una tarea de plantilla a otra tarea de plantilla de la misma plantilla o a otra plantilla. Puede mover una o varias tareas de plantilla en lotes.

1. Vaya a la plantilla que contiene la tarea de plantilla o las tareas de plantilla que desea mover.
1. Haga clic en **Tareas de plantilla** en el panel de la izquierda.
1. Realice una de las siguientes acciones:
   * Seleccione el nombre de una tarea de plantilla para abrirla.
   * Seleccione una o varias tareas de plantilla en la lista.
1. (Condicional) Haga clic en el menú **Más** ![Icono de más](assets/more-icon.png) en la parte superior de la lista de tareas de plantilla o a la derecha del nombre de la tarea de plantilla si ha abierto la tarea y, a continuación, haga clic en **Mover a** o **Mover**, según desde dónde acceda a la opción Mover.
Se abre el cuadro Mover tarea de plantilla.
   ![Mover cuadro de tarea de plantilla](assets/move-template-task-box-unshimmed.png)

1. (Opcional) Cambie el nombre de la tarea de plantilla en el campo **Nombre de tarea de plantilla**.

   >[!TIP]
   >
   >Este campo aparece atenuado y no se puede editar al seleccionar mover varias tareas de plantilla en una lista. Puede pasar el puntero por encima del campo Nombre de tarea de plantilla y se mostrará una lista de todas las tareas de plantilla seleccionadas.

1. Empiece a escribir el nombre de la **Plantilla de destino** a la que desea mover la tarea de plantilla en el campo **Seleccionar plantilla de destino** y, a continuación, selecciónela cuando se muestre en la lista.

   >[!TIP]
   >
   >* También puede empezar a escribir el número de referencia o introducir el ID de la plantilla. Esto puede ayudarle a distinguir entre plantillas con nombres idénticos.
   >
   >* Puede mover tareas de plantilla a una plantilla con el mismo modelo de almacenamiento o de una plantilla de almacenamiento de Workfront heredada a una plantilla de almacenamiento de nube de Adobe. No puede mover tareas de plantilla de una plantilla de almacenamiento en la nube de Adobe a una plantilla de almacenamiento de Workfront heredada. Es posible que la instancia de Workfront no tenga ambos tipos de almacenamiento de documentos.
   >
   >Para obtener más información, consulte [Portabilidad de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) en [Novedades del almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

1. (Condicional) Haga clic en **solicitar acceso** para solicitar acceso a la plantilla si no tiene acceso a la plantilla de destino.
1. (Condicional) Continúe moviendo la tarea de plantilla a la plantilla de destino seleccionada sin solicitar acceso si tiene acceso para añadir tareas de plantilla a una de las tareas de plantilla de la plantilla de destino.

1. Haga clic en **Opciones** en el panel izquierdo y, a continuación, anule la selección de los atributos de tarea de plantilla que no desee copiar con la tarea de plantilla. Todas las opciones están seleccionadas de forma predeterminada.

   >[!TIP]
   >
   >* La sección Opciones solo está disponible después de seleccionar una plantilla de destino.
   >* Si anula la selección de **Seleccionar todo**, se anularán todas las opciones.

   Anule la selección de las siguientes opciones para no transferir la información a la tarea de plantilla movida. En la tabla siguiente se describe lo que sucede cuando se anula la selección de las opciones:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
    <tr> 
      <td role="rowheader">Seleccionar todo</td> 
      <td>Anule la selección de esta opción para eliminar toda la información de la tarea de plantilla al moverla a su nueva ubicación. </td> 
     </tr>
     <tr> 
      <td role="rowheader">Restricción</td> 
      <td> <p>La restricción de tarea de plantilla se establece en Lo antes posible o Lo más tarde posible según la configuración del modo de programación de la plantilla.</p> <p> Cuando se selecciona, la restricción actual de la tarea de plantilla se transfiere a la tarea de plantilla movida. </p>

   <p><b>NOTA</b>

   Cuando se mueve una tarea de plantilla con restricciones específicas de la fecha a otra plantilla y las fechas de restricción de la tarea de plantilla están fuera de las fechas de la nueva plantilla, la restricción de la tarea de plantilla cambia a Lo antes posible o Lo más tarde posible, o bien se ajustan las fechas de inicio planificadas o de finalización planificada de las plantillas.

   Los siguientes son ejemplos de restricciones específicas de la fecha:
   <ul>
      <li> Comenzar el</li>
      <li> Debe finalizarse el</li>
      <li> No iniciar antes del</li>
      <li> No iniciar después del</li>
      </ul>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Asignaciones</td> 
      <td> <p>Todas las asignaciones se quitan de la tarea de plantilla. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Proceso de aprobación</td> 
      <td><p>Todos los procesos de aprobación se eliminan de la tarea de plantilla.</p>
      <p>Cuando se mueve una tarea de plantilla de una plantilla de almacenamiento de Workfront heredada a una plantilla de almacenamiento de nube de Adobe, esta opción no está seleccionada y no está disponible.</p></td> 
     </tr>

   <tr> 
      <td role="rowheader">Todas las predecesoras</td> 
      <td> <p>Esto significa que las dependencias no se transferirán con las tareas de plantilla que se hayan movido. </p> <p>Si se seleccionan, se conservan las predecesoras dentro del grupo de tareas de plantilla que se han movido y se eliminan otras.</p> </td> 
     </tr>
     <tr> 
      <td role="rowheader">Datos personalizados</td> 
      <td> <p>Los valores de los campos personalizados se borran y los formularios personalizados se transfieren con la tarea de plantilla movida. </p> <p>Cuando se seleccionan, tanto los formularios como los valores de los campos personalizados se transfieren con la tarea de plantilla que se ha movido. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Información financiera</td> 
      <td>La información financiera de la tarea de plantilla que se ha movido se elimina y Workfront actualiza el tipo de coste de la tarea de plantilla a Sin coste y el tipo de ingresos de la tarea de plantilla a No facturable.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documentos</td> 
      <td> <p>Los documentos adjuntos a la tarea de plantilla no se transfieren con la tarea de plantilla transferida. Esto incluye versiones, pruebas y documentos vinculados.</p>

   <p><b>NOTA</b></p>

   <ul><li>
      <p>Esto no incluye las aprobaciones de documentos. Las aprobaciones de documentos nunca se pueden mover cuando se mueve una tarea de plantilla.</p> </li>
      <li>Si opta por no mover los documentos con la tarea de plantilla, los documentos se eliminan y se colocan en la papelera de reciclaje durante 30 días. Un administrador puede restaurarlos y estos se restaurarán en la tarea de plantilla que se ha movido.

   Si la tarea de plantilla se elimina después de moverla, los documentos restaurados se colocarán en el área Documentos de la página de usuario del administrador que los restaura. </li> </ul>

   <p>Cuando se mueve una tarea de plantilla de una plantilla de almacenamiento de Workfront heredada a una plantilla de almacenamiento de nube de Adobe, esta opción no está seleccionada y no está disponible. Los documentos permanecen en la plantilla original.</p>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Notificaciones de recordatorio</td> 
      <td>Los recordatorios de la tarea de plantilla no se transfieren a la tarea de plantilla que se ha movido. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Gastos</td> 
      <td>Los gastos registrados en la tarea de plantilla no se transfieren con la tarea de plantilla que se ha movido. </td> 
     </tr>  
    </tbody> 
   </table>

1. (Opcional) Haga clic en **Seleccionar principal** en el panel izquierdo y, a continuación, seleccione la tarea de plantilla en la plantilla de destino que desea que sea la plantilla principal de la tarea de plantilla que se ha movido.

   >[!TIP]
   >
   >Al seleccionar las opciones para mover varias tareas de plantilla en una lista, todas las tareas de plantilla seleccionadas se convierten en las tareas secundarias de la tarea principal seleccionada y se añaden después de las tareas secundarias existentes.

   Seleccione un elemento principal mediante una de las siguientes acciones:

   * En la lista de tareas de plantilla, seleccione una de las tareas principales del plan de la plantilla.
   * Haga clic en el icono de búsqueda ![Icono de búsqueda](assets/search-icon.png) y busque una tarea de plantilla principal por nombre.

   La tarea de plantilla debe aparecer en la lista.

1. Seleccione el botón de opción del elemento principal, una vez encontrado.

   Si no selecciona una tarea de plantilla principal, las tareas de plantilla se mueven como tareas de plantilla principales en lugar de subtareas y se colocan al final de la lista de tareas de plantilla en la plantilla de destino.

1. Haga clic en **Mover tarea de plantilla**.

   Las tareas de plantilla que se han movido ahora se encuentran en la plantilla especificada y son subtareas de la tarea de plantilla principal seleccionada o las últimas tareas de plantilla en la plantilla.
