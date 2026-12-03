---
title: Personalización de las páginas ancladas con una plantilla de diseño
user-type: administrator
product-area: system-administration;templates;setup
navigation-topic: layout-templates
description: En una plantilla de diseño, puede anclar las páginas que desea que los usuarios tengan siempre disponibles en la parte superior de Adobe Workfront. Pueden ser páginas a las que se accede mediante el menú principal o los paneles de control.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 55cc75c5-8b8c-48e7-b114-b41fe3d545d8
TQID: 'https://experienceleague.adobe.com/B-e1dKHbwsebC--FculRfneM-uqojz6REb1Fo6O486I'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: fceb5125-bb41-419a-b0db-31958cb42f6c
    internal-label: Workfront Goals
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4dfc527b7be90a1d9cba77bad4fa0bf79ea6f50a
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 61%
---
# Personalización de las páginas ancladas con una plantilla de diseño

{{preview-fast-release-general}}

En una plantilla de diseño, puede anclar las páginas que desea que los usuarios tengan siempre disponibles en la parte superior de Adobe Workfront. Pueden ser páginas a las que se accede a través del ![icono del menú principal](assets/main-menu-icon-left-nav.png) o paneles.

Todos los anclajes que los usuarios hayan añadido por su cuenta se mostrarán a la derecha de los anclajes que añada en la plantilla de diseño.

Para obtener más información sobre cómo anclar páginas, consulte [Anclar páginas para personalizar el espacio de trabajo](../../../workfront-basics/the-new-workfront-experience/pin-pages.md).

Para obtener más información sobre las plantillas de diseño, consulte [Crear y administrar plantillas de diseño](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).

Para obtener más información sobre las plantillas de diseño para grupos, consulte [Crear y modificar plantillas de diseño de un grupo](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-layout-templates.md).

Después de configurar una plantilla de diseño, debe asignarla a usuarios para que los cambios que ha realizado sean visibles para otros. Para obtener información acerca de cómo asignar una plantilla de diseño a los usuarios, consulte [Asignar usuarios a una plantilla de diseño](../use-layout-templates/assign-users-to-layout-template.md).

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Paquete de Adobe Workfront</td> 
   <td><p>Cualquiera</p></td> 
  </tr> 
  <tr> 
   <td>Licencia de Adobe Workfront</td> 
   <td><p>Estándar</p>
       <p>Plan</p></td>
  </tr> 
  </tr> 
  <tr> 
   <td>Configuraciones de nivel de acceso</td> 
   <td> <p>Para realizar estos pasos en el sistema, necesita el nivel de acceso de administrador del sistema.</p>
        <p>Para realizarlos para un grupo, debe ser administrador de ese grupo.</p> </td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Anclaje de páginas con una plantilla de diseño

1. Empiece a trabajar en una plantilla de diseño, tal como se describe en [Crear y administrar plantillas de diseño](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).
1. En el **área de navegación superior**, haga clic en **Añadir nuevo anclaje**.

1. En el menú desplegable que aparece, realice una de las siguientes acciones:

   * Select desde las siguientes áreas:

     * Calendarios
     * Paneles de control
     * Documentos
     * Metas
     * Inicio
     * Mis actualizaciones
     * Portafolios
     * Programas
     * Proyectos
     * Informes
     * Solicitudes
     * Asignando recursos
     * Escenarios
     * Equipos
     * Plantillas
     * Hojas de horas
     * Usuarios
     * Modelos
     * Planificación
     * <span class="preview">Aplicación personalizada</span>

     >[!NOTE]
     >
     > <span class="preview">Las aplicaciones personalizadas deben crearse por separado antes de que estén disponibles como opciones del menú principal. Para obtener más información, consulte [Crear una aplicación personalizada para Workfront con Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).</span>

     >[!IMPORTANT]
     >
     >Para ver las áreas de objetivos, escenarios y planificación se requieren licencias adicionales.
     >
     >* Para obtener información sobre Workfront Goals, consulte [Información general sobre Adobe Workfront Goals](../../../workfront-goals/goal-management/wf-goals-overview.md).
     >
     >* Para obtener información sobre el Planificador de escenarios de Workfront, consulte [Información general sobre el Planificador de escenarios](../../../scenario-planner/scenario-planner-overview.md).
     >
     >* Para obtener información acerca de Workfront Planning, consulte [Introducción a Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

   * Haga clic en **Agregar panel**.
     * Escriba un nombre descriptivo en el campo **Nombre de vínculo rápido**.
     * Select el tipo de panel y, a continuación, elija un panel.
     * Haga clic en **Add**.

1. Repita el paso anterior para anclar cualquier otra página.

1. (Opcional) Para cambiar el nombre, reordenar y quitar páginas ancladas:

   1. Haga clic en el icono del menú Más ![Icono de Más](assets/more-icon.png) en la fila de anclajes y seleccione **Administrar anclajes**.
   1. En el cuadro **Administrar anclajes**, realice una o más de las siguientes acciones:

      * Haga clic en el icono **Editar** para cambiar el nombre de una página anclada. Escriba el nuevo nombre y haga clic en el icono de marca de verificación para confirmar.
      * Arrastre y suelte las páginas ancladas en el orden en que desee que aparezcan.
      * Haga clic en el icono **Eliminar** para eliminar una página anclada de la lista.

1. Siga personalizando la plantilla de diseño. Puede hacer clic en **Aplicar** en cualquier momento para guardar el progreso.

   O

   Si ha terminado de personalizar, haga clic en **Guardar y cerrar**.
