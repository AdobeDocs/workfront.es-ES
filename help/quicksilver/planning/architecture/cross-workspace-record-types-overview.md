---
title: Información general del tipo de registro entre espacios de trabajo
description: Puede habilitar los tipos de registro para que sean globales o conectables. Los tipos de registros globales se pueden agregar a varios espacios de trabajo desde un espacio de trabajo central o principal en Adobe Workfront Planning, mientras que los tipos de registros conectables se pueden conectar a desde otros espacios de trabajo que no sean los suyos propios.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: aeedd871-dcd3-4fb3-bfc5-99db3e7c9296
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/G0zsfMcj1dSM-QN3lPprt8rPSoG1Wli4lWqDzMiG3c4'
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
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: b0fe98167b8547ff05fc964e5d21593560b6e7bd
workflow-type: tm+mt
source-wordcount: '2078'
ht-degree: 2%
---
# Información general sobre el tipo de registro entre espacios de trabajo

<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información acerca de las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).</span>


{{planning-important-intro}}

Puede habilitar las funciones entre espacios de trabajo para un tipo de registro en Adobe Workfront Planning. Se puede hacer referencia a un tipo de registro entre espacios de trabajo o se puede acceder a él desde más de un espacio de trabajo.

>[!IMPORTANT]
>
>Su organización debe adquirir los siguientes paquetes para poder habilitar las funciones entre espacios de trabajo para los tipos de registros:
>
>Para configurar tipos de registros conectables:
>
>
>* Cualquier paquete Workfront y cualquier paquete Planning
>
>   O
>
>* Cualquier flujo de trabajo y un paquete de Planning Prime o Ultimate
>
>Para configurar tipos de registros globales:
>
>* Cualquier paquete Workfront y un paquete Planning Plus
>     
>   O
>
>* Cualquier flujo de trabajo y un paquete de Planning Prime o Ultimate
>
>Para obtener más información sobre lo que se incluye en cada paquete de Workfront Planning, póngase en contacto con su representante de cuentas de Workfront.
>Para obtener más información, consulte [Información general sobre el acceso a Adobe Workfront Planning](/help/quicksilver/planning/access/access-overview.md).

Las siguientes son funciones de varios espacios de trabajo de los tipos de registro:

* **Tipos de registros globales**: los usuarios pueden agregar tipos de registros globales a otros espacios de trabajo que administren.

* **Tipos de registros conectables**: los usuarios pueden conectarse a este tipo de registro desde otros espacios de trabajo.

Este artículo le ofrece una descripción general de los tipos de registros de espacio de trabajo cruzado. Para obtener información acerca de cómo definir las capacidades entre espacios de trabajo de un tipo de registro, vea [Configurar las capacidades entre espacios de trabajo para los tipos de registros](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).

## Información general sobre los tipos de registros globales

Los tipos de registros globales se pueden agregar a varios espacios de trabajo desde un espacio de trabajo central o principal en Workfront Planning.

Al implementar Workfront Planning para una organización de varios equipos con flujos de trabajo comunes, es posible que necesite definir una estructura y metadatos coherentes para los tipos de registro clave (como Campañas o Entregables) que se pueden agregar a los espacios de trabajo de cada equipo para capturar y administrar su trabajo.

También es posible que necesite el trabajo de cada equipo para llegar a un nivel central.

En un flujo de trabajo de este tipo, puede asegurarse de que los equipos capturan su trabajo de forma coherente y, al mismo tiempo, desbloquean la visibilidad entre equipos, sin necesidad de agregar todo a un espacio de trabajo o a todos los miembros de la organización en cada uno de ellos. Puede utilizar tipos de registros globales para conseguirlo.

Para utilizar tipos de registros globales, haga lo siguiente:

1. Desde un espacio de trabajo que administre, configure un tipo de registro para que sea global.

   Un administrador de espacio de trabajo puede otorgar permisos a usuarios con una licencia Standard o a equipos, grupos, funciones y empresas para agregar un tipo de registro elegido a un espacio de trabajo que administren.

   El tipo de registro original existirá en su espacio de trabajo original, pero será visible en otros espacios de trabajo.

   Para obtener más información, vea [Configurar las capacidades entre espacios de trabajo para los tipos de registro](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).
1. Agregue un tipo de registro a un espacio de trabajo secundario desde uno existente que se haya configurado como tipo de registro global.

   El tipo de registro existe en los siguientes espacios de trabajo:

   * Su espacio de trabajo original donde se designó como tipo de registro global.
   * Un espacio de trabajo secundario.

   Para obtener más información, vea [Agregar tipos de registros existentes desde otro área de trabajo](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md).

   En las secciones siguientes se describen consideraciones acerca de los tipos de registros globales y cómo funcionan en sus espacios de trabajo originales o secundarios.

### Consideraciones sobre los tipos de registros globales en su espacio de trabajo principal original

El tipo de registro configurado para ser global tiene las siguientes propiedades:

* Toda su información (aspecto, campos originales) solo se puede editar en el espacio de trabajo original.

* Puede realizar las siguientes acciones en el tipo de registro global desde su espacio de trabajo original:

  * Edítela

    La edición de un tipo de registro global incluye la edición de su aspecto, las funciones entre espacios de trabajo y todos los campos creados en el espacio de trabajo original.
  * Compartirlo

    Al compartir un tipo de registro, se agregan usuarios al espacio de trabajo y también se comparten los registros con esos usuarios.
  * Eliminarlo

    Sólo se puede eliminar un tipo de registro global de su espacio de trabajo original después de eliminar todas las instancias de si de todos los espacios de trabajo secundarios en los que se agregó.

    Para obtener más información, vea [Eliminar tipos de registros](/help/quicksilver/planning/architecture/delete-record-types.md).
  * Posibilidad de conexión desde otros espacios de trabajo
  * Creación y administración de formularios de solicitud
  * Creación y administración de automatizaciones
  * Crear y administrar reglas empresariales

* Los siguientes registros se muestran en el espacio de trabajo principal de un tipo de registro global:

  * Registros agregados desde el tipo de registro global en el espacio de trabajo principal
  * Registros agregados a partir de tipos de registros globales en los espacios de trabajo secundarios donde se agregaron

    Los registros que agregue desde un espacio de trabajo secundario se acumulan y se muestran en el espacio de trabajo principal. Todos los miembros del espacio de trabajo principal original obtienen permisos de Vista para ellos y los registros sólo son visibles para ellos desde el espacio de trabajo principal, incluso cuando no tienen permisos para el espacio de trabajo secundario.
* Existen los siguientes escenarios para el tipo de permisos que tiene para los registros mostrados en el espacio de trabajo principal, según desde dónde se agregaron:

  * Tiene los mismos permisos para los registros creados en el espacio de trabajo principal que para el espacio de trabajo y para el tipo de registro global original.
  * Tiene los mismos permisos para los registros creados en un espacio de trabajo secundario que para el espacio de trabajo secundario y para el tipo de registro global de ese espacio.

  <!--
    Removed this as this was too confusing: 
    * When the original global record type is added to multiple secondary workspaces, users gain the following visibility to the records added to the global record types: 
        * Members of the original workspace automatically gain View permissions to all records added from any workspace, even if they are  not members of those workspaces. They can view these records in the following workspaces, only if they are a member of these following workspaces: 
            * The primary workspace
            * The secondary workspace where the records were added. Secondary workspace members can view only records from workspaces where they are a member.
    -->

* Los tipos de registro conectados a un tipo de registro global estarán disponibles para la conexión desde los espacios de trabajo donde se agregue este tipo de registro.

  Por ejemplo, si tiene un tipo de registro global de campaña que tiene una conexión con un tipo de registro de regiones y agrega el tipo de registro de campaña a un espacio de trabajo secundario, las regiones se podrán conectar entre espacios de trabajo desde el espacio de trabajo secundario. Los miembros del espacio de trabajo secundario ahora pueden crear campañas y vincularlas a regiones.

* Los campos creados para un tipo de registro global desde el espacio de trabajo original son visibles desde todos los espacios de trabajo donde se agrega el tipo de registro.

  Se pueden añadir hasta 500 campos a un tipo de registro en el espacio de trabajo principal.

  Solo se puede editar la configuración de campo desde el espacio de trabajo original.

  La configuración de los campos creados en el espacio de trabajo original es de sólo lectura en los espacios de trabajo secundarios para todos los miembros, independientemente de sus permisos en el espacio de trabajo secundario.

  Los administradores del espacio de trabajo secundario no pueden modificar la configuración de campos de los campos configurados en el espacio de trabajo original. Sólo los administradores del espacio de trabajo original pueden modificar la configuración de campos del espacio de trabajo original.

  <span class="preview">Los campos creados para los tipos de registros globales en sus espacios de trabajo secundarios no son visibles en el espacio de trabajo principal.</span>

### Consideraciones sobre los tipos de registros globales en un espacio de trabajo secundario

* Los colaboradores secundarios del espacio de trabajo obtienen permiso de contribución para el tipo de registro global en el espacio de trabajo de su equipo. Pueden agregar y administrar registros desde el espacio de trabajo secundario.

* Los visualizadores de espacio de trabajo secundario obtienen permiso de visualización para el tipo de registro global en el espacio de trabajo de su equipo. No pueden agregar ni administrar registros en él.

* Los gestores de espacio de trabajo secundario pueden realizar las siguientes acciones adicionales en el tipo de registro añadido desde un tipo de registro global en un espacio de trabajo secundario:

  * Elimínelo.

    Al eliminar el tipo de registro de un espacio de trabajo secundario, solo se elimina de este. Los registros que se le agregan desde el espacio de trabajo secundario también se eliminan del espacio secundario. Los registros añadidos en el espacio secundario permanecen en el espacio de trabajo principal. Esto no elimina el tipo de registro de su espacio de trabajo original ni de ningún otro espacio de trabajo secundario donde se haya agregado.

    Para obtener más información, vea [Eliminar tipos de registros](/help/quicksilver/planning/architecture/delete-record-types.md).

  * Compartirlo

    Al compartir un tipo de registro global en un espacio de trabajo secundario, también se produce lo siguiente:

    * Los usuarios se añaden al espacio de trabajo con permisos de Vista.
    * Los usuarios reciben los mismos permisos para todos los registros del tipo de registro global en el espacio de trabajo secundario.
  * Comparta las vistas de los tipos de registros.

    No se puede compartir una vista públicamente desde un tipo de registro global en un espacio de trabajo secundario. Solo puede compartir vistas internamente desde un espacio de trabajo secundario. Puede compartir una vista interna y públicamente para un tipo de registro global en su espacio de trabajo original.

    Para obtener más información, consulte [Compartir vistas](/help/quicksilver/planning/access/share-views.md).

  <div class="preview">

  * Crear y administrar reglas empresariales

    Las reglas de negocio agregadas a un tipo de registro en el espacio de trabajo secundario sólo se aplican a los registros de este espacio de trabajo.

  </div>

  <div class="preview">

  * Añadir campos nuevos

    Los campos solo existen en el espacio de trabajo secundario y no son visibles en ningún otro espacio de trabajo.

    Puede añadir hasta 100 campos locales a un tipo de registro en el espacio de trabajo secundario.

    Una vista compartida desde el espacio de trabajo secundario no será accesible en ningún otro espacio de trabajo si contiene campos creados en esos espacios de trabajo.

    Solo los campos creados en el espacio de trabajo principal son visibles en otros espacios de trabajo.

  </div>



<!--
These two capabilities will come later - and edit some of the bullets below after these capabilities are released:
 
* Add request forms to it
* Add automations to it
-->

* Ningún usuario puede realizar las siguientes acciones en un tipo de registro global en un espacio de trabajo secundario:

  * Edítela

    No se puede editar su aspecto, sus funciones entre espacios de trabajo ni los campos añadidos desde el espacio de trabajo original.
  * Creación y administración de automatizaciones
  * Creación y administración de formularios de solicitud

    Puede crear registros para un tipo de registro secundario utilizando un formulario de solicitud desde la página de tipo de registro secundario o indicando específicamente en qué espacio de trabajo debe guardarse el registro al rellenar un formulario de solicitud creado para el tipo de registro global principal y al actualizar el campo de Workspace.
    Para obtener más información, consulte [Enviar solicitudes de Adobe Workfront Planning para crear registros](/help/quicksilver/planning/requests/submit-requests.md).


* Los registros añadidos en un espacio de trabajo secundario son visibles desde los siguientes espacios de trabajo, cuando tiene permisos de Vista o superiores en estos espacios de trabajo:

  * El lugar secundario donde se agregaron
  * Espacio de trabajo principal original del tipo de registro global

* Existen los siguientes escenarios para acceder a registros creados en espacios de trabajo secundarios:

  * Si tiene permisos de Administración en el espacio de trabajo original y no tiene permisos en espacios de trabajo secundarios, puede ver los registros agregados desde los espacios de trabajo secundarios en el espacio de trabajo original, pero no puede administrarlos desde el espacio de trabajo original.
  * Si tiene permisos de administración en los espacios de trabajo original y secundario, puede administrar los registros tanto del espacio de trabajo original del tipo de registro global como del espacio de trabajo secundario donde se agregaron.
  <!--
    not anymore: * You can view the records in additional secondary workspaces where the global record type is added only if you have View permissions to those workspaces
    -->
* No se pueden compartir públicamente vistas de un tipo de registro global en un espacio de trabajo secundario.

### Acceso a las conexiones de un tipo de registro global

* Los tipos de registro conectados al tipo de registro global en el espacio de trabajo original se hacen visibles desde otros espacios de trabajo donde se agrega el tipo de registro global y están disponibles para conexiones desde los espacios de trabajo secundarios donde se agrega el tipo de registro global.

<div class="preview">

* Cuando se agregan dos tipos de registros globales conectados a un espacio de trabajo secundario, puede desactivar la conectividad entre espacios de trabajo y seguir vinculando registros localmente.

  Cada tipo de registro secundario muestra únicamente sus propios registros para ambos tipos de registro y pueden conectarlos entre sí. Ya no se muestran los registros del espacio de trabajo global ni de otros espacios de trabajo secundarios.

</div>

### Acceso a la API de un tipo de registro global

Al agregar registros a un tipo de registro global desde un espacio de trabajo secundario mediante la API de Workfront Planning, el sistema comprueba si el usuario tiene acceso para crear registros en el espacio de trabajo original del tipo de registro global.

Se dan los siguientes casos:

* Si el usuario tiene acceso, el registro se crea en el espacio de trabajo original de los tipos de registro global.

* Si el usuario no tiene acceso, recibe el error de que no tiene acceso al espacio de trabajo original del tipo de registro global y debe proporcionar el ID del espacio de trabajo donde tenga acceso para crear registros.

## Información general sobre los tipos de registros conectables

Puede conectarse a un tipo de registro que se haya definido como conectable desde cualquier espacio de trabajo que administre.

Es posible que sus equipos necesiten registros vinculados a tipos de registros de otros espacios de trabajo o ver información capturada en registros que pertenecen a registros de otros espacios de trabajo. Puede conseguir esta configuración designando un tipo de registro como conectable.

Para utilizar tipos de registros conectables, haga lo siguiente:

1. Configure un tipo de registro para que se pueda conectar en un espacio de trabajo específico.

   Un gestor de espacio de trabajo puede seleccionar a qué espacios de trabajo está disponible un tipo de registro designado para conectarse.

   El tipo de registro original existirá en su espacio de trabajo original y se puede acceder a él desde otro espacio de trabajo.

   >[!TIP]
   >
   >Solo los administradores del sistema pueden designar un tipo de registro que se pueda conectar desde todos los espacios de trabajo del sistema. Todos los demás gestores de espacio de trabajo pueden designar espacios de trabajo específicos desde los que conectarse al tipo de registro.
   >
   >Para obtener más información, vea [Configurar las capacidades entre espacios de trabajo para los tipos de registro](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).
1. Conéctese a un tipo de registro designado como conectable desde otro espacio de trabajo que administre.

   Para obtener más información, consulte [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).
