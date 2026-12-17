---
title: Administrar usuarios en Adobe Workfront Planning como producto independiente
description: En este artículo se describe cómo administrar usuarios y equipos en Adobe Workfront Planning cuando Planning se adquiere como producto independiente.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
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
source-wordcount: '850'
ht-degree: 1%
---

# Administrar usuarios en Adobe Workfront Planning como producto independiente

>[!IMPORTANT]
>
>La información de este artículo hace referencia a Adobe Workfront Planning, cuando se compra como producto independiente. Consulte este artículo cuando su empresa haya adquirido un paquete exclusivo de Adobe Workfront Planning y no un paquete de flujo de trabajo de Workfront.
>
>Para obtener información acerca de Adobe Workfront Planning cuando se adquiere junto con un paquete de Workfront, consulte [Introducción a Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
>

Puede administrar usuarios en Adobe Workfront Planning como producto independiente de forma similar a como lo hace en Adobe Workfront.

Existen algunas limitaciones en los niveles de acceso que puede asignar a los usuarios en Workfront Planning.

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

## Niveles de acceso en Adobe Workfront Planning

Puede asignar los siguientes niveles de acceso a los usuarios en Workfront Planning cuando se adquiera como producto independiente:

* Administrador de Planning
* Estándar de planificación

Para obtener más información sobre las funcionalidades incluidas en cada acceso, consulte [Acceso necesario para Adobe Workfront Planning como producto independiente](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).

Tenga en cuenta lo siguiente al trabajar con niveles de acceso en Workfront Planning como producto independiente:

<!--* In the Production environment: modify indent here*******-->

* No puede crear ni modificar los niveles de acceso en Workfront Planning. Están preconfiguradas.

* Después de agregar un usuario a Adobe Admin Console, se le asigna automáticamente este nivel de acceso en Workfront Planning y su nivel de acceso no se puede editar en Planning. Cuando se agrega un usuario a Adobe Admin Console como administrador, se le asigna automáticamente como administrador del sistema en Planning.
* Sólo puede asignar un nivel de acceso de Planning Standard a los usuarios de Planning después de agregarlos a Admin Console. Este es el único nivel de acceso que puede asignar manualmente a un usuario.

<!--
<div class="preview">

* In the Preview environment:

    * You can configure and assign custom access levels in Workfront Planning. 

    * After you add a user to the Adobe Admin Console, you can assign them a custom access level in Planning. 
    * You can only assign a Planning Standard license to an access level in Planning. This is the only license available to assign to an access level in Planning when purchased as a standalone product. 

        For information, see [Manage your instance of Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/manage-planning-sta-instance.md). 

</div>
-->

## Administrar usuarios en Workfront Planning como producto independiente

1. Como administrador de Planning, realice una de las siguientes acciones:

   * Si es un cliente nuevo de Workfront Planning, recibe un correo electrónico de Adobe Workfront que le avisa de que ahora tiene una cuenta en Adobe Workfront. Utilice el vínculo del correo electrónico para iniciar sesión en Admin Console.

   * Si ya es administrador de Workfront Planning y desea agregar otros a su cuenta, inicie sesión en Admin Console.

   Para obtener más información, consulte [Administrar usuarios en Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

1. En Admin Console, empiece a agregar usuarios en una de las siguientes pestañas:

   * **Administradores**: Los usuarios se crean automáticamente como un usuario administrador de Planning en Planning.
   * **Usuarios**: Debe asignar un nivel de acceso en Workfront Planning.

1. (Condicional) Inicie sesión en Workfront desde la página de inicio de Adobe CX Enterprise.

   Se abre Workfront Planning.
1. Haga clic en **Menú principal** > **Usuarios** > **Nuevo usuario**.

   ![Cuadro de nuevo usuario en Planning independiente](assets/new-user-box-planning-sta.png)

1. En el cuadro **Nuevo usuario**, actualice la siguiente información:

   * **Nombre(s)**: El mismo nombre que agregó a Admin Console.
   * **Apellido**: El mismo nombre que agregó a Admin Console.
   * **Dirección de correo electrónico (nombre de usuario)**: El mismo correo electrónico que agregó a Admin Console.
   * **El usuario está activo**: Para indicar que el usuario está activo, que puede iniciar sesión en Workfront Planning y que se le pueden asignar registros, active la configuración.
   * **Nivel de acceso**: Select Planning Standard para un usuario que no es administrador. Es la única opción.

     >[!TIP]
     >
     >Al agregar un usuario que ya estaba configurado como administrador en Admin Console, se agrega automáticamente al usuario el nivel de acceso de administrador de Planning. No se puede editar.

   * **Equipos**: en el menú desplegable, seleccione los equipos que desea asociar con el usuario. Se deben crear equipos para poder asignarlos a usuarios.

     Para obtener más información, consulte [Administrar equipos](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md).

1. Haz clic en **Cargar ahora** para agregar una imagen de perfil y luego haz clic en **Guardar**.

1. Haga clic en **Guardar** o **Agregar persona y comenzar otra** para guardar el usuario y agregar otra.

   Los usuarios se agregan y reciben un correo electrónico para iniciar sesión en Workfront Planning.
1. (Opcional) Para editar un usuario existente, realice una de las siguientes acciones:

   * Pase el ratón sobre el nombre del usuario en la lista y luego haga clic en el menú **Más** ![Menú más](assets/more-menu.png) > **Editar usuario**
   * Select al usuario en la lista y luego haz clic en **Editar usuario** en la barra de herramientas azul en la parte inferior de la página.
1. (Opcional) Para eliminar un usuario, realice una de las siguientes acciones:

   * Pase el ratón sobre el nombre del usuario en la lista y luego haga clic en el menú **Más** ![Menú más](assets/more-menu.png) > **Eliminar usuario**
   * Select al equipo en la lista y luego haz clic en **Eliminar usuario** en la barra de herramientas azul en la parte inferior de la página
1. Haga clic en **Eliminar** para confirmarlo.
1. (Opcional) Para desactivar un usuario, realice una de las siguientes acciones:

   * Pase el ratón sobre el nombre del usuario en la lista y luego haga clic en el menú **Más** ![Menú más](assets/more-menu.png) > **Desactivar**
   * Select al equipo en la lista y luego haz clic en **Desactivar** en la barra de herramientas azul al final de la página
1. Haga clic en **Desactivar** para confirmar.

   Para mantener registros históricos de su trabajo, recomendamos desactivar usuarios, en lugar de eliminarlos.

