---
title: Establecer permisos predeterminados para los registros
description: Puede establecer permisos predeterminados para los registros al modificar el tipo de registro o la configuración del espacio de trabajo. Puede conceder permisos de Apertura o Restringido a todos los registros que se agregarán para un tipo de registro.
feature: Workfront Planning
role: User
author: Alina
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
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 5%
---

# Establecer permisos predeterminados para los registros

<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>\
<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}


Puede establecer permisos predeterminados para los registros al modificar el tipo de registro o la configuración del espacio de trabajo.

Puede conceder permisos de Apertura o Restringido a todos los registros que se agregarán para un tipo de registro.


## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo. 

<!--
at GA, check that the Workfront plans article linked below has Planning info
-->

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr>

<tr> 
   <td role="rowheader"><p>Paquete de Adobe Workfront</p></td> 
   <td> 
<p>Cualquier Workfront o flujo de trabajo con un paquete de Planning</p> 
O
<p>Cualquier Workfront Planning como paquete de producto independiente</p> 
 </tr>

<tr> 
   <td role="rowheader"><p>Licencia de Adobe Workfront</p></td> 
   <td><p>Cualquiera</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licencia de planificación de Adobe</p></td> 
   <td><p>Cualquiera</p> 
   <p><b>NOTA</b></p>
   <p>Solo se pueden conceder permisos de administración a los registros a las personas con una licencia de Planning Standard. Todas las demás licencias solo pueden tener permisos de visualización y la opción Administrar aparece atenuada para ellas.</p>
  </td> 
  </tr> 
<td role="rowheader"><p>Configuración de nivel de acceso</p></td> 
   <td> <p>Debe agregar un tipo de licencia de flujo de trabajo y de Planning al nivel de acceso cuando tenga un flujo de trabajo y un paquete de Planning a la vez</p>   
</td>   
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Permisos de objeto</p></td> 
   <td>  <p>Administración de permisos de un espacio de trabajo y un tipo de registro</p>  
   <p><b>IMPORTANTE</b></p>
   <p>Solo los usuarios con permisos de Administración de un espacio de trabajo pueden compartir un registro</p></td> 
  </tr>
</tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Consideraciones para establecer permisos de registro predeterminados

Tenga en cuenta lo siguiente al configurar los permisos de registro predeterminados:

* Solo puede haber una regla de permiso predeterminada activa por tipo de registro a la vez.
* Cambiar la regla solo afecta a los registros creados después del cambio. Los registros existentes conservan sus permisos actuales.
* Los administradores del sistema y los administradores del espacio de trabajo siempre conservan el acceso de Administración a cada registro, independientemente de la regla.
* Una vez creado un registro, sus permisos se pueden cambiar de forma independiente en el cuadro de diálogo de uso compartido sin afectar a la regla predeterminada.
* Para los tipos de registro globales, cada espacio de trabajo (principal y secundario) puede configurar su propia regla predeterminada, y los registros nuevos asumen la regla del espacio de trabajo en el que se crean.

## Configuración de permisos de registro predeterminados para un espacio de trabajo

>[!IMPORTANT]
>
><span class="preview">Ya no es posible configurar los permisos de registro predeterminados para un área de trabajo en el entorno de vista previa.</span>


1. Vaya a un área de trabajo > **Más** menú ![Más menú](assets/more-menu.png) > **Configuración** > **Tipos de registro**.

   ![Área de configuración de tipos de registros de Workspace](assets/workspace-record-types-settings-area.png)

1. (Opcional) Haga clic dentro de la celda de un **Tipo de registro** para editar los nombres de tipo de registro.

1. En la columna **Nuevo permiso de registro predeterminado**, haga clic en la celda del tipo de registro cuyos permisos desee actualizar.

1. Elija entre las siguientes opciones:

   * **Abrir**: todos los colaboradores del área de trabajo pueden administrar el registro recién creado. Este es el comportamiento predeterminado actual para todos los tipos de registro nuevos y existentes.
   * **Restringido**: solo el creador de registros y cualquier persona que agregue explícitamente pueden editar los registros recién creados. Todos los demás obtienen acceso de solo vista.

1. (Condicional) Si está cambiando los permisos predeterminados de **Restringido** a **Abrir**, haga clic en **Cambiar** en el cuadro **Cambiar a Abrir** para confirmar su elección.
1. (Condicional) Si seleccionó **Restringido**, agregue editores adicionales en la columna **Quién puede editar registros**. Puede agregar usuarios, grupos, equipos, funciones o empresas.

   >[!NOTE]
   >
   >* El creador de registros siempre se incluye y no se puede quitar.
   >* Sólo se pueden seleccionar entidades que ya tengan permisos de contribución o gestión para el tipo de registro.

   Los cambios se guardan automáticamente. Una vez guardada, la regla se aplica inmediatamente y se aplica automáticamente a todos los registros creados para ese tipo de registro a partir de ahora.

## Configurar permisos de registro predeterminados para un tipo de registro

En función del entorno que utilice para acceder a los registros, la configuración de los permisos de registro predeterminados para un tipo de registro es diferente.

### Configurar permisos de registro predeterminados para un tipo de registro en Producción

1. Vaya a un tipo de registro > **Más** menú ![Más menú](assets/more-menu.png) > **Configuración** > **Configuración de registro**.

   ![Ficha Configuración de registro en el área Configuración de tipo de registro](assets/record-settings-tab-in-record-type-settings-area.png)

1. En el campo **Tipo de permiso de registro**, haga clic en una de las siguientes opciones:

   * **Abrir**: todos los colaboradores del área de trabajo pueden administrar el registro recién creado. Este es el comportamiento predeterminado actual para todos los tipos de registro nuevos y existentes.
   * **Restringido**: solo el creador de registros y cualquier persona que agregue explícitamente pueden editar los registros recién creados. Todos los demás obtienen acceso de solo vista.
1. (Condicional) Si está cambiando los permisos predeterminados de **Restringido** a **Abrir**, haga clic en **Cambiar** en el cuadro **Cambiar a Abrir** para confirmar su elección.
1. (Condicional) Si seleccionó **Restringido**, agregue editores adicionales en el campo **Quién puede editar registros**. Puede agregar usuarios, grupos, equipos, funciones o empresas.

   >[!NOTE]
   >
   >* El creador de registros siempre se incluye y no se puede quitar.
   >* Sólo se pueden seleccionar entidades que ya tengan permisos de contribución o gestión para el tipo de registro.

   Los cambios se guardan automáticamente. Una vez guardada, la regla se aplica inmediatamente y se aplica automáticamente a todos los registros creados para ese tipo de registro a partir de ahora.


<div class="preview">

### Configuración de permisos de registro predeterminados para un tipo de registro en Vista previa

1. Vaya a un tipo de registro > **Más** menú ![Más menú](assets/more-menu.png) > **Configuración** > **Configuración de registro**.

   ![Ficha Configuración de registro en el área Configuración de tipo de registro](assets/record-settings-tab-in-record-type-settings-area-with-only-invited-drop-down.png)
1. Select **Todas las personas con acceso al tipo de registro pueden ver** en el menú desplegable de permisos para que todos tengan acceso a la vista de todos los registros de este tipo de registro.
1. (Opcional) Anule la selección de la configuración **Desactivado** para **Permisos heredados** del tipo de registro. Ningún usuario heredará permisos del tipo de registro cuando se anule su selección.

   Los creadores de registros siempre tienen permisos para administrar sus registros.

1. En el menú desplegable de permisos, seleccione **Solo las personas invitadas pueden acceder a** y, a continuación, agregue usuarios, grupos, equipos, roles o compañías en el campo **Personas de Select**.
1. Ajuste los permisos para cada entidad agregada.

   >[!NOTE]
   >
   >El creador de registros siempre se incluye y no se puede quitar.

   Los cambios se guardan automáticamente. Una vez guardada, la regla se aplica inmediatamente y se aplica automáticamente a todos los registros creados para ese tipo de registro a partir de ahora.

</div>
