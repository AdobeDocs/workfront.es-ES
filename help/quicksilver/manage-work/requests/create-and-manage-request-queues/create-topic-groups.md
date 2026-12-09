---
product-area: requests
navigation-topic: create-and-manage-request-queues
title: Crear grupos de temas
description: Los grupos de temas están asociados a las colas de solicitudes. Permiten clasificar las colas de solicitudes en varias categorías según la naturaleza de las solicitudes.
author: Alina
feature: Work Management, Requests
topic: Collaboration
role: User, Admin
exl-id: 7c5959f4-f33f-4f5e-b031-748dbe1a24a5
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/7odH8kf-VPRXoOVlMEiX3dWFLTsDDuy-f4TJgHAUsk8
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '514'
ht-degree: 75%
---
# Crear grupos de temas

<!-- Audited: 2/2024 -->

Los grupos de temas están asociados a las colas de solicitudes. Las colas de solicitudes se pueden clasificar en varias categorías, según la naturaleza de las solicitudes, mediante grupos de temas.

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Paquete de Adobe Workfront</td> 
   <td> <p>Cualquiera </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p role="rowheader">Licencia de Adobe Workfront</p> </td> 
   <td>   
      <p>Estándar</p>
      <p>Plan</p>
 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configuraciones de nivel de acceso</td> 
   <td> <p>Acceso de edición a proyectos</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Permisos de objeto</td> 
   <td> <p> Administrar permisos del proyecto</p> </td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Información general sobre los grupos de temas

Por ejemplo, si tiene una cola de solicitudes para solicitudes de marketing, puede tener un grupo de temas de “Campaña del día de la madre”, con uno de segundo nivel de “Medios digitales” y otro de segundo nivel de “Medios impresos”. Entonces, puede tener varios temas de la cola dentro de cada grupo de temas. Por ejemplo, “Publicidad tipo titular” y “Blog” pueden ser temas de la cola para el grupo de temas “Medios digitales”.

Para obtener más información sobre cómo crear colas de solicitudes, consulte [Crear una cola de solicitudes](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

Tenga en cuenta lo siguiente al trabajar con grupos de temas:

* Puede crear hasta 10 niveles de grupos de temas dentro de una cola de solicitudes.
* No hay límite en el número de temas de cola que se pueden asociar a un grupo de temas.
* Los grupos de temas son un objeto notificable.
* No se pueden mover grupos de temas de un proyecto a otro.

## Crear grupos de temas

Se recomienda crear grupos de temas antes de crear un tema de cola. Sin embargo, se puede crear un grupo de temas dentro en el generador de temas de cola. Para obtener más información sobre cómo crear temas de colas, consulte [Crear temas de cola](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

Para crear un grupo de temas:

1. Vaya al proyecto que ha publicado como Cola de solicitudes de ayuda.\
   Para obtener más información sobre cómo publicar un proyecto como cola de solicitud de ayuda, consulte [Crear una cola de solicitud](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

1. Haga clic en **Grupos de temas** en el panel izquierdo.
1. Haga clic en **Nuevo grupo de temas**.

   Se abre el cuadro **Nuevo grupo de temas**.

   <!--   ![New topic group box](assets/new-topic-group-box-nwe-350x306.png) -->

1. Especifique la siguiente información:

   * **Nombre**: el nombre es visible para los usuarios que envían solicitudes a esta cola de solicitudes.
   * **Descripción**: la descripción se muestra cuando los usuarios seleccionan el grupo de temas en el proceso de envío de una nueva solicitud.
   * **Añadir al grupo de temas**: puede añadir el nuevo grupo de temas a uno existente o directamente al proyecto publicado como Cola de solicitudes de ayuda.

1. Haga clic en **Guardar**.\
   Esto crea un nuevo grupo de temas en la cola de solicitudes. Ahora puede seleccionar categorías adicionales en el primer menú desplegable debajo de una cola de solicitudes.\
   Para obtener más información sobre cómo enviar solicitudes, consulte [Crear y enviar solicitudes de Adobe Workfront](../../../manage-work/requests/create-requests/create-submit-requests.md).

1. Para editar un grupo de temas existente, seleccione la casilla de verificación situada junto al grupo de temas en la lista Grupos de temas, haga clic en **Editar** en la barra de acciones de la parte inferior de la pantalla y, a continuación, edite los detalles en la ventana que se abre. Haga clic en **Guardar** para guardar los cambios.

1. (Opcional) Haga clic en **Exportar** en la esquina superior derecha de una lista de grupos de temas para exportar la lista a los siguientes tipos de archivos:

   * CSV
   * XLSX
