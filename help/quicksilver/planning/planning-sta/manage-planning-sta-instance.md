---
title: Administre su instancia de Adobe Workfront Planning como producto independiente
description: En este artículo se describe cómo administrar las preferencias y la información de los clientes para Adobe Workfront Planning cuando su organización ha adquirido es como un producto independiente.
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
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
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '731'
ht-degree: 6%
---

# Administre su instancia de Adobe Workfront Planning como producto independiente

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>La información de este artículo hace referencia a Adobe Workfront Planning, cuando se compra como producto independiente. Consulte este artículo cuando su empresa haya adquirido un paquete exclusivo de Adobe Workfront Planning y no un paquete de flujo de trabajo de Workfront.
>
>Para obtener información acerca de Adobe Workfront Planning cuando se adquiere junto con un paquete de Workfront, consulte [Introducción a Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

Como administrador de Workfront Planning, puede administrar su instancia de Adobe Workfront Planning.

Además de iniciar sesión como otros usuarios, puede establecer las siguientes opciones en Workfront Planning:

* [Trimestres personalizados o <span class="preview">Fechas y eventos</span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
-->

* [Inform. de cliente](#configure-customer-info)
* [Preferencias](#configure-your-systems-preferences)
* Equipos

  Para obtener más información, consulte [Administrar equipos en Adobe Workfront Planning como producto independiente](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md).
* Usuarios

  Para obtener más información, consulte [Administrar usuarios en Adobe Workfront Planning como producto independiente](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md).

La configuración de Workfront Planning como producto independiente es similar a la configuración de algunas de las opciones de Adobe Workfront. Sin embargo, existen limitaciones en cuanto a la información disponible en Workfront Planning.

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
   <td role="rowheader"><p>Paquete de planificación de Adobe Workfront</p></td> 
   <td> 
<p>Cualquier Workfront Planning como paquete independiente</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Licencia de Adobe Workfront</p></td> 
   <td><p>Administrador de Planning</p>
   </td> 
  </tr>

</tbody> 
</table>

Para obtener más información sobre el acceso necesario para Workfront como paquete independiente, consulte [Acceso necesario para Adobe Workfront Planning como producto independiente](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).
+++    

## Iniciar sesión como otro usuario

Como administrador de Planning, puede iniciar sesión como otro usuario para solucionar problemas. Iniciar sesión como otro usuario en Workfront Planning es similar a iniciar sesión como otro usuario en Workfront.

Para iniciar sesión como otro usuario:

1. Inicie sesión como administrador del sistema en Workfront Planning.
1. Haga clic en el icono **Menú principal** ![Menú principal](assets/main-menu-shell.png).
1. Haga Clic En **Iniciar Sesión Como**.

Para obtener más información, consulte [Iniciar sesión como otro usuario](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md).


## Configuración de fechas y eventos

Puede configurar trimestres personalizados, semanas personalizadas, <span class="preview"> días festivos y eventos personalizados para su sistema. Luego están disponibles en las vistas de cronología de los registros. </span>

Para configurar trimestres, semanas, festivos y eventos personalizados:

1. Inicie sesión como administrador del sistema en Workfront Planning.
1. Haga clic en el icono **Menú principal** ![Menú principal](assets/main-menu-shell.png).
1. Haga clic en **Fechas y eventos** y, a continuación, elija una de las siguientes opciones:

   * **Trimestres personalizados**: es posible que desee crear trimestres personalizados si los trimestres de su organización se basan en criterios específicos que no sean fechas de calendario (como días laborables o días de compras).

     Puede configurar hasta 100 trimestres para la instancia de Workfront Planning. Puede utilizar estos trimestres personalizados en la vista de cronología.

     La configuración de trimestres personalizados en Workfront Planning es similar a la configuración de trimestres personalizados en Workfront.

   <div class="preview">

   * **Días festivos regionales**: puede agregar días festivos al calendario de su organización.
   * **Eventos personalizados**: puede agregar eventos exclusivos a su organización que podrían afectar la disponibilidad del equipo.

     Para obtener más información, consulte [Configuración de trimestres personalizados para Adobe Workfront Planning](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## Configurar la información del cliente

Como parte de la configuración del producto de Adobe Workfront Planning, puede administrar los detalles sobre su organización en la sección Información del cliente de Configuración.

La configuración de la sección Información del cliente en Workfront Planning es similar a la configuración en Workfront.

1. Inicie sesión como administrador del sistema en Workfront Planning.
1. Haga clic en el icono **Menú principal** ![Menú principal](assets/main-menu-shell.png).
1. Haga clic en **Sistema** y, a continuación, en **Información del cliente**.

   Para obtener más información, consulte [Configurar la información básica del sistema](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md).


## Configure las preferencias de su sistema

Como administrador de Planning, puede configurar las preferencias de su sistema de Workfront Planning.

Los cambios que realice en el área Preferencias del sistema de Configuración afectan a todos los usuarios del sistema y a su experiencia en Workfront Planning.

Le recomendamos que configure las preferencias del sistema durante la Workfront Planning como implementación de producto independiente y que solo las vuelva a consultar ocasionalmente después de dicha implementación.

Configurar las preferencias del sistema de Workfront Planning es similar a configurarlas en Workfront.

1. Inicie sesión como administrador del sistema en Workfront Planning.
1. Haga clic en el icono **Menú principal** ![Menú principal](assets/main-menu-shell.png).
1. Haga clic en **Sistema** y, a continuación, haga clic en **Preferencias**.

   Para obtener más información, consulte [Configurar las preferencias del sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

