---
product-area: projects
navigation-topic: approvals
title: Delegar solicitud de aprobación
description: La delegación de solicitudes de aprobación le permite asignar a otro usuario para que apruebe sus solicitudes durante un período de tiempo, por ejemplo, si va a estar fuera de la oficina en vacaciones.
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 01b76dd5-98cb-4f0d-97ff-7e665f843a9c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/NaHz1Kof1NTCYBST3qhAy-K8BQZKvqOoI1VCEyA2yXM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b2851ec8394a87b9ea4c73950c170bcb73aeb2e1
workflow-type: tm+mt
source-wordcount: '1499'
ht-degree: 58%
---
# Delegar solicitud de aprobación

{{highlighted-preview}}

Puede delegar temporalmente el trabajo al que esté asignado mientras esté fuera de la oficina. Puede delegar asignaciones de tareas y problemas, o delegar solicitudes de aprobación. Este artículo describe cómo delegar solicitudes de aprobación. Para obtener información sobre la delegación de asignaciones de tareas y problemas, consulte [Delegar tareas y problemas](../../manage-work/delegate-work/how-to-delegate-work.md).

Puede delegar los siguientes tipos de aprobaciones, independientemente de cómo se le haya asignado la aprobación (ya sea directamente a usted, a un equipo del que sea miembro o a su función):

* Aprobaciones de proyecto
* Aprobaciones de tarea
* Aprobaciones de problema
* <span class="preview">Aprobaciones de documentos</span>

No puede delegar aprobaciones de hojas de horas, documentos o pruebas. <span class="preview">En el entorno de vista previa, ahora puede delegar aprobaciones de documentos. </span>

>[!NOTE]
>
>Para garantizar que no se produzcan incoherencias con las fechas programadas para delegar sus aprobaciones, recomendamos que la zona horaria del perfil de usuario coincida con la de su programación. Para obtener más información, consulte los siguientes artículos:
>
>* [Crear una programación](../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md)
>* [Editar el perfil de un usuario](../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)
>

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><p>Paquete de Adobe Workfront</p></td> 
   <td> <p>Cualquiera</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licencia de Adobe Workfront</p></td> 
   <td>
   <p>Ligero o superior</p>
   <p>Revisión o superior</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Comprender el acceso de los usuarios para aprobaciones delegadas

Durante el período de aprobación designado, el usuario al que delega una solicitud de aprobación tiene las siguientes capacidades:

* Puede aprobar o rechazar solicitudes de aprobación existentes cuando no se haya tomado ninguna decisión
* Pueden aprobar y rechazar nuevas solicitudes de aprobación recibidas durante un período de tiempo especificado
* Se concede acceso de visualización a los objetos que esperan aprobación

  >[!NOTE]
  >
  >El administrador de Adobe Workfront puede restringir el acceso de los usuarios a ciertos tipos de objetos. Cuando un usuario no tiene acceso a un tipo de objeto y se le delega una aprobación de ese tipo, el usuario no tiene acceso de visualización al objeto. Sin embargo, el usuario puede aprobar o rechazar solicitudes de aprobación desde la página **Inicio**, tal como se describe en [Aprobación del trabajo](../../review-and-approve-work/manage-approvals/approving-work.md).\
  >Por ejemplo, el usuario A pertenece al Grupo A. El administrador de Workfront ha restringido los derechos de acceso del Grupo A, de modo que los usuarios de este grupo no pueden ver las tareas dentro de Workfront. Si se delega una solicitud de aprobación de tarea al Usuario A, este no podrá ver la tarea a la que está asociada la aprobación. Sin embargo, el Usuario A puede aprobar o rechazar la solicitud de aprobación desde la página de inicio.

  Para obtener información acerca de cómo el administrador de Workfront puede restringir el acceso a los tipos de objeto en la Configuración, consulte  [Crear o modificar niveles de acceso personalizados](../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md). 

Una vez cancelada o detenida la delegación de aprobación, el usuario designado como aprobador:

* Ya no tiene acceso para aprobar el trabajo de los elementos que requieren aprobación
* Sigue teniendo acceso de visualización de los elementos de trabajo\
  Los usuarios a los que se les ha concedido el acceso de Vista a objetos a través de una delegación de aprobación conservan ese acceso de Vista incluso después de que la delegación de aprobación se detenga o se recupere. Para eliminar el acceso de visualización a cualquier objeto al que el usuario tuviera acceso durante el tiempo en que se delegaban las aprobaciones, debe ir al objeto y eliminar los derechos de acceso directamente del objeto.

<div class="preview">

## Comprender el acceso de los usuarios a las aprobaciones de documentos delegados en Vista previa

Durante el periodo de delegación, el usuario en el que delega puede hacer lo siguiente para las aprobaciones de documentos:

* Tome decisiones sobre las solicitudes existentes de aprobación y revisión de documentos que se le hayan asignado, incluidas las solicitudes sobre las que ya haya tomado una decisión.
* Tome decisiones sobre las nuevas solicitudes de aprobación y revisión de documentos que reciba durante el período de delegación.
* Vea los documentos que están a la espera de su aprobación.
* Realice acciones desde el widget Mis aprobaciones, la página de detalles del documento o el panel de resumen.

Solo pueden realizar las acciones disponibles para su función:

* Si usted es un aprobador, puede seleccionar Aprobar, Aprobar con cambios o Necesita trabajo.
* Si es usted un revisor, puede seleccionar Revisión completa. No pueden tomar decisiones de aprobación sobre el documento.

Las decisiones que toma el usuario cuentan como sus decisiones, por lo que las aprobaciones de documentos se siguen moviendo mientras no está. Cuando vuelva, puede revisar sus decisiones y cambiarlas o revocarlas si es necesario.

En el flujo de trabajo de aprobación, las decisiones delegadas muestran ambos nombres, para que pueda ver quién tomó cada decisión en su nombre.

Una vez detenida la delegación, el usuario al que ha delegado ya no podrá tomar ni cambiar decisiones sobre las aprobaciones de documentos, incluidas las revisiones que ya tenga abiertas. Mantienen el acceso de Ver a los documentos a los que recibieron acceso a través de la delegación. Para quitar este acceso, quítelo de cada documento.

>[!IMPORTANT]
>
>Esto no se aplica a las aprobaciones de pruebas. Las aprobaciones de prueba no se pueden delegar y los usuarios que son aprobaciones de documento delegadas no tienen acceso a las aprobaciones de prueba.


</div>

## Delegar sus aprobaciones a otro usuario {#delegate-your-approvals-to-another-user}

Puede delegar los siguientes tipos de aprobaciones, independientemente de cómo se le haya asignado la aprobación (ya sea directamente a usted, a un equipo del que sea miembro o a su función):

* Aprobaciones de proyecto
* Aprobaciones de tarea
* Aprobaciones de problema
* <span class="preview">Aprobaciones de documentos</span>

No puede delegar aprobaciones de hojas de horas, documentos o pruebas. <span class="preview">En el entorno de vista previa, ahora puede delegar aprobaciones de documentos.</span>

Tenga en cuenta lo siguiente al delegar aprobaciones:

* Al delegar aprobaciones, se delegan todas las aprobaciones. No puede delegar solicitudes de aprobación individuales.
* Puede delegar aprobaciones a un solo usuario; no puede delegarlas a varios usuarios al mismo tiempo.\
  Todas las aprobaciones de todos los proyectos, tareas, problemas y <span class="preview">documentos</span> se delegarán al usuario que usted designe.
* Un máximo de 5 usuarios puede delegar aprobaciones al mismo usuario al mismo tiempo. En otras palabras, un solo usuario no puede designarse como aprobador temporal para más de 5 usuarios al mismo tiempo.
* La actividad relacionada con las aprobaciones se muestra en la pestaña Updates > System activity. Tanto el usuario que delega la aprobación como el usuario al que se delegan las aprobaciones reciben una notificación por correo electrónico en relación con la actividad de aprobación.


### Delegar aprobaciones desde el área de Inicio


Para delegar aprobaciones a otro usuario:

1. Haga clic en el **[!UICONTROL Menú principal]** ![icono del menú principal](assets/main-menu-icon.png) en la esquina superior derecha y, a continuación, haga clic en **[!UICONTROL Inicio]**.
1. (Condicional) Haga clic en **Personalizar** para agregar el widget **Mis aprobaciones**.
1. Vaya al widget Mis aprobaciones y haga clic en **Delegar mis aprobaciones**.

   >[!NOTE]
   >
   >Los administradores de Workfront pueden deshabilitar las delegaciones de aprobación desde el área de configuración. Si las delegaciones de aprobación están desactivadas, no verá el botón Delegar aprobaciones.

   ![Delegar aprobaciones en inicio](assets/delegate-approvals-home.png)

1. Especifique la siguiente información en la sección Delegar mis aprobaciones:

   * **Nombre**: empiece a escribir el nombre del usuario al que desea delegar las aprobaciones y, a continuación, haga clic en el nombre cuando aparezca en el menú desplegable.
   * **Fecha de inicio**: seleccione la fecha para que las aprobaciones comiencen a reenviarse. El reenvío comienza a las 12:00 a.m. en la fecha que seleccione.\
     La Fecha de inicio debe ser la fecha actual o una fecha futura.
   * **Fecha de finalización**: realice una de las siguientes acciones:
     * Seleccione la fecha para que las aprobaciones dejen de reenviarse. El reenvío finaliza a las 23:59 en la fecha que seleccione.
     * Seleccione **Sin fecha de finalización** para configurar Workfront para delegar aprobaciones indefinidamente.

1. Haga clic en **Guardar**.

### Delegación de aprobaciones desde el perfil de usuario

1. Haga clic en el icono **Menú principal** > **su nombre** > **Días libres** en el panel izquierdo.
1. Haga clic en **Delegar aprobaciones**.

   >[!NOTE]
   >
   >Los administradores de Workfront pueden deshabilitar las delegaciones de aprobación desde el área de configuración. Si las delegaciones de aprobación están desactivadas, no verá el botón Delegar aprobaciones.

1. Especifique la siguiente información en la sección Delegar mis aprobaciones:

   * **Nombre**: empiece a escribir el nombre del usuario al que desea delegar las aprobaciones y, a continuación, haga clic en el nombre cuando aparezca en el menú desplegable.
   * **Fecha de inicio**: seleccione la fecha para que las aprobaciones comiencen a reenviarse. El reenvío comienza a las 12:00 a.m. en la fecha que seleccione.\
     La Fecha de inicio debe ser la fecha actual o una fecha futura.
   * **Fecha de finalización**: realice una de las siguientes acciones:
     * Seleccione la fecha para que las aprobaciones dejen de reenviarse. El reenvío finaliza a las 23:59 en la fecha que seleccione.
     * Seleccione **Sin fecha de finalización** para configurar Workfront para delegar aprobaciones indefinidamente.

## Actualización o detención de una delegación de aprobación {#update-or-stop-an-approval-delegation}

1. Haga clic en el **[!UICONTROL Menú principal]** ![icono del menú principal](assets/main-menu-icon.png) en la esquina superior derecha y, a continuación, haga clic en **[!UICONTROL Inicio]**.
1. (Condicional) Haga clic en **Personalizar** para agregar el widget **Mis aprobaciones**.

1. Vaya al widget Mis aprobaciones y haga clic en **Editar delegación**.
   ![Editar delegaciones](assets/edit-delegations.png)
<!--
   Or

   If your system or group administrator enabled task and issue delegation, click **Edit delegation**, then click **Delegate approvals**.
   -->

1. (Condicional) Realice una de las acciones siguientes:

   * Para actualizar la delegación de aprobación existente: cambie la información mostrada y haga clic en **Guardar**.

   * Para detener la delegación existente: haga clic en **Detener delegación** y luego haga clic en **Detener delegación** para confirmar.

## Ver aprobaciones delegadas {#view-delegated-approvals}

Solo puede ver los siguientes tipos de delegaciones de aprobación en el widget Mis aprobaciones:

* Aprobaciones de proyecto
* Aprobaciones de tarea
* Aprobaciones de problema
* <span class="preview">Aprobaciones de documentos</span>

Para ver aprobaciones delegadas:

1. Haga clic en el **[!UICONTROL Menú principal]** ![icono del menú principal](assets/main-menu-icon.png) en la esquina superior derecha y, a continuación, haga clic en **[!UICONTROL Inicio]**.
1. (Condicional) Haga clic en **Personalizar** para agregar el widget **Mis aprobaciones**.
1. En el widget **Mis aprobaciones**, haga clic en el menú desplegable **Filtro** y luego haga clic en **Aprobaciones delegadas**.\
   Todas las aprobaciones delegadas a usted se muestran en la lista. <span class="preview">Las aprobaciones delegadas de documentos muestran el nombre del usuario que se las delegó.</span>
