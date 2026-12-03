---
user-type: administrator
product-area: system-administration;user-management
navigation-topic: organization-setup
title: Resumen del rol
description: Una función representa una capacidad funcional o un conjunto de habilidades que un usuario podría desempeñar. En este artículo se describen los distintos usos de las funciones en Adobe Workfront.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: dead6081-dfd2-4b1a-8be2-32a0ba813bc3
TQID: 'https://experienceleague.adobe.com/mnbklDR2PuLvTiu1QgzPih4Cp-jkZ2wy-pYj4-Qa5Zo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b524776012c6437f9b753b437093ecfd8a8d387b
workflow-type: tm+mt
source-wordcount: '504'
ht-degree: 86%
---
# Información general sobre una función

<!-- becky check me: Added the Preview notice below because this article now has highlighted date-effective job role content. The source says the date-effective-user-job-roles flag is currently on only for some customers (agency package, some sandboxes). Confirm whether the notice should instead say this is limited availability. Remove the notice and the preview highlighting when the feature is GA. -->

<div class="preview">La información resaltada en esta página hace referencia a funcionalidades que aún no están disponibles de forma general. Solo está disponible en el entorno de vista previa para todos los clientes.</div>


Una función representa una capacidad funcional o un conjunto de habilidades que un usuario podría desempeñar. En este artículo se describen los distintos usos de las funciones en [!DNL Adobe Workfront].

Para obtener más información sobre la administración de funciones, consulte los siguientes artículos:

* [Crear y administrar funciones de trabajo](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)
* [Eliminar funciones](../../../administration-and-setup/set-up-workfront/organizational-setup/delete-job-roles.md)
* [Desactivar funciones](../../../administration-and-setup/set-up-workfront/organizational-setup/deactivate-job-roles.md)

Puede utilizar las funciones para los siguientes fines:

* Puede asociar un usuario con funciones para indicar las competencias que puede desempeñar. Puede asociar un usuario con varias funciones. Para obtener más información, consulte [Añadir usuarios](../../../administration-and-setup/add-users/create-and-manage-users/add-users.md) y [Editar el perfil de un usuario](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).
<!-- becky check me: Added the next bullet to point to date effective job roles. Confirm the wording and placement. -->

* <span class="preview">Puede asignar a un usuario diferentes roles para diferentes periodos de tiempo. A continuación, Workfront utiliza la función que es válida en la fecha del trabajo cuando calcula los costes e ingresos. Para obtener más información, consulte [Editar el perfil de un usuario](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).</span>
* Debe asociar usuarios con funciones al usar las herramientas de administración de recursos de [!DNL Workfront]. En algunos casos, se trata de un requisito previo para administrar los recursos en [!DNL Workfront]. Para obtener más información, consulte [Introducción a la administración de recursos](../../../resource-mgmt/resource-mgmt-overview/get-started-resource-management.md).
* Puede añadir funciones a conjuntos de recursos. Todos los usuarios asociados con las funciones añadidas pasan a formar parte del conjunto de recursos. Para obtener más información, consulte [Crear conjuntos de recursos](../../../resource-mgmt/resource-planning/resource-pools/create-resource-pools.md)
* Puede utilizar las funciones como marcadores de posición para asignarlas a elementos de trabajo cuando aún no sepa quién puede completar el trabajo.

  Por ejemplo, le recomendamos que asocie tareas con funciones al crear plantillas, cuando aún no esté claro qué usuario podría asignarse posteriormente al trabajo real. Para obtener más información, consulte los siguientes artículos:

  * [Crear una plantilla de proyecto](../../../manage-work/projects/create-and-manage-templates/create-template.md)
  * [Asignar tareas](../../../manage-work/tasks/assign-tasks/assign-tasks.md)
  * [Asignar problemas](../../../manage-work/issues/manage-issues/assign-issues.md)

* Puede asociar funciones con procesos de aprobación de proyectos, tareas o problemas, y cualquiera de los usuarios que pueda desempeñar la función puede tomar una decisión sobre la aprobación. Para obtener más información, consulte [Crear un proceso de aprobación de elementos de trabajo](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).
* Puede compartir los siguientes objetos con las funciones:

  * Proyectos
  * Tareas
  * Problemas
  * Portafolios
  * Programas
  * Plantillas
  * Tareas de plantilla
  * Informes
  * Paneles de control

    Para obtener información acerca de cómo compartir objetos, consulte [Información general sobre los permisos de uso compartido en objetos](../../../workfront-basics/grant-and-request-access-to-objects/sharing-permissions-on-objects-overview.md).

* Puede asociar funciones con reglas de enrutamiento al crear colas de solicitud. Para obtener más información, consulte [Crear reglas de enrutamiento](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).
* Puede asignar plantillas de diseño a las funciones. Cualquier persona que tenga la función asignada como función principal puede ver [!DNL Workfront] según la plantilla de diseño asignada.

  >[!NOTE]
  >
  >Si se asigna a los usuarios una plantilla de diseño en su perfil de usuario, esa plantilla tiene prioridad sobre la asignada a su función principal. Para obtener más información, consulte [Asignar usuarios a una plantilla de diseño](../../../administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md).

* Puede asignar funciones a planes e iniciativas para administrar la disponibilidad de los recursos al usar [!DNL Adobe Workfront Scenario Planner]. Esto requiere una licencia adicional para [!DNL Scenario Planner]. Para obtener más información, consulte [Introducción a [!DNL Scenario Planner]](../../../scenario-planner/get-started-with-scenario-planning.md).

