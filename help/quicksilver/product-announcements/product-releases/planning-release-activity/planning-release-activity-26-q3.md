---
content-type: release-notes
title: Actividad de la versión del tercer trimestre de 2026 para Adobe Workfront Planning
description: Esta es la actividad de lanzamiento del producto Adobe Workfront Planning para el tercer trimestre de 2026.
author: Alina
feature: Product Announcements
role: Admin
recommendations: noDisplay, noCatalog
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: a29813d3-f0cc-4b60-9396-13b558370803
    internal-label: Product announcements
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 9a6ee6e2dfdb3de09092fffd8b4575e093c80703
workflow-type: tm+mt
source-wordcount: '3286'
ht-degree: 6%
---
# Actividad de la versión del tercer trimestre de 2026 para Adobe Workfront Planning

<!--

take the next sentence out when we start listing features

-->

<!--
There are no features released during the Third Quarter Release for 2026. When features are released for this quarter, we will document them in this article. 
-->

<!--keep the sentence below for all future quarterly release pages-->

Este artículo describe las funciones que se lanzarán para Workfront Planning durante la versión del tercer trimestre de 2026.

Para obtener una lista de todas las características publicadas para Adobe Workfront Planning, consulte [Actividad de la versión de Adobe Workfront Planning: índice de artículo](/help/quicksilver/product-announcements/product-releases/planning-release-activity/planning-release-activity-article-index.md).


## Nuevos campos de tipo de licencia para los niveles de acceso

>[!NOTE]
>
>Vista previa y producción para todos los clientes: 16 de julio de 2026
>[!BADGE Fuera del horario]{type=Neutral}


Hemos realizado los siguientes cambios en el campo del cuadro Nivel de acceso:

* Hemos cambiado el nombre del campo Tipo de licencia en el cuadro Nivel de acceso a Tipo de licencia de flujo de trabajo. No hay cambios en la funcionalidad al volver a etiquetar.

  Para obtener más información, vea [Crear y modificar niveles de acceso personalizados](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

* Para los clientes que también han adquirido un paquete de Workfront Planning, se ha añadido un nuevo campo Tipo de licencia de planificación para ilustrar la licencia de un usuario en Workfront Planning.
Los clientes que han adquirido el mismo número de licencias de flujo de trabajo y planificación tienen disponibles los siguientes tipos de licencias:

  * Estándar de planificación
  * Colaborador de Planning
  * Ninguno

>[!NOTE]
>
>Puede asignar a los usuarios una combinación mixta de licencias entre flujo de trabajo y Planning, pero los usuarios deben tener una licencia de flujo de trabajo de pago para tener una licencia de Planning Standard.
>
>Por ejemplo, no se puede asignar una licencia de Planning Standard a un usuario colaborador de flujo de trabajo. A un usuario con una licencia Workflow Light ahora se le puede otorgar una licencia Standard a Planning y, por lo tanto, administrar espacios de trabajo y su contenido. Anteriormente, solo podían tener acceso de solo vista a los datos de Planning.
>
>Los nuevos clientes pueden adquirir licencias de Planning y Workflow en diferentes cantidades y utilizarlas con cualquier combinación. En esta situación, el tipo de licencia de colaborador de Planning no está disponible.

Para obtener más información, consulte [Información general sobre el acceso a Adobe Workfront Planning](/help/quicksilver/planning/access/access-overview.md).

## Control de acceso automatizado para Workfront Planning en Snowflake

>[!IMPORTANT]
>
>Vista previa y producción para todos los clientes: 16 de julio de 2026
>[!BADGE Fuera del horario]{type=Neutral}


Esta versión incluye la administración de acceso automatizada y basada en derechos para los datos de Workfront Planning en Snowflake como parte de Workfront Data Connect.

Comienza ampliando la generación de vistas seguras a las tablas de Planning, estableciendo la base necesaria para el control de acceso descendente y haciendo posibles las concesiones basadas en derechos.

Basándose en esto, el aprovisionamiento de cuentas de Reader ahora comprueba los derechos de TMS en el momento de la creación y aplica o retiene automáticamente las subvenciones a la base de datos de Planning, lo que garantiza que sean correctas.

Antes de esta mejora, solo estaba disponible para Workfront.

La actualización incluye las siguientes capacidades:

* Un trabajo diario automatizado detecta los cambios de derechos de los clientes existentes
* El nuevo trabajo concede, revoca o conserva el acceso en función de los derechos
* Cobertura completa del ciclo vital mediante el aprovisionamiento, la creación de cuentas y los cambios continuos de autorizaciones.

El artículo de [Workfront Data Connect data dictionary](/help/quicksilver/reports-and-dashboards/data-lake/data-dictionary.md) se actualizará después de la fecha de lanzamiento.


## Establecer permisos predeterminados para los registros

>[!NOTE]
>
>Vista previa: 7 de julio de 2026
>Versión rápida de producción: 15 de julio de 2026
>Producción para todos: 16 de julio de 2026

Los administradores de Workspace ahora pueden establecer una regla de permiso predeterminada (Abierta o Restringida) para cada tipo de registro, de modo que los registros recién creados se protegen automáticamente sin ningún paso manual.

Al seleccionar Restringido, sólo el creador de registros y los usuarios, grupos, equipos, roles o compañías seleccionados específicamente pueden editar el registro, mientras que todos los demás conservan el acceso de sólo vista.

Esta regla se aplica automáticamente a los nuevos registros, independientemente de cómo se haya creado el registro (botón Nuevo registro, formularios de solicitud, API, mediante una automatización de Fusion o un asistente de IA). Los cambios en la regla solo afectan a los registros creados a partir de ahora, nunca a los existentes.

Una vez creado un registro, sus permisos se pueden actualizar de forma independiente sin afectar a la regla predeterminada para registros futuros.

Para obtener más información, vea [Establecer permisos predeterminados para registros](/help/quicksilver/planning/access/set-default-record-permissions.md).

## Diseño de agrupación de calles para la vista de cronología

>[!NOTE]
>
>Vista previa: 7 de julio de 2026
>Versión rápida de producción: 15 de julio de 2026
>Producción para todos: 16 de julio de 2026

Las vistas de línea de tiempo agrupadas ahora admiten un diseño de carril de baño, con grupos que se representan como una columna de encabezado izquierdo congelada en lugar de bandas horizontales de desplazamiento. Este tipo de agrupación es adicional a la agrupación apilada actual.

Los niveles de agrupación anidados se muestran como subcolumnas con sangría y los registros de cada carril permanecen subapilados y ordenados.

Puede arrastrar y soltar registros en la vista agrupada para actualizar sin problemas su información y las fechas.

Todos los usuarios que vean la vista podrán ver las agrupaciones aplicadas.

Para obtener más información, consulte [administrar la vista de cronología](/help/quicksilver/planning/views/manage-the-timeline-view.md).


## Elementos visitados recientemente en el cuadro de búsqueda global

>[!NOTE]
>
>Vista previa y producción para todos los clientes: 30 de junio de 2026
>[!BADGE Fuera del horario]{type=Neutral}

El cuadro de búsqueda global de Planning ahora recuerda las búsquedas más recientes: los últimos 7 espacios de trabajo, tipos de registro y vistas visitados aparecen en secciones específicas claramente etiquetadas para que pueda acceder a ellos rápidamente sin volver a ejecutar una consulta.

Los resultados recientes respetan los permisos actuales y la lista de los elementos más recientes es visualmente distinta de los resultados de la búsqueda en directo. Como antes, puede acceder a la búsqueda desde la página de aterrizaje de Planning o desde cualquier página mediante una combinación de teclas.

Para obtener más información, consulte [Información general de Workspace](/help/quicksilver/planning/architecture/workspaces-overview.md).


## Compatibilidad con los campos de planificación de moneda en los paneles de lienzo

>[!NOTE]
>
>Vista previa: 25 de junio de 2026
>Versión rápida de producción: 15 de julio de 2026
>Producción para todos: 16 de julio de 2026

Ahora puede incluir campos de planificación de moneda en los informes de tablas, KPI y gráficos en los paneles de lienzo.

Antes de esta mejora, los campos de moneda no eran compatibles con los paneles de lienzo.

Para obtener más información, consulte [Usar campos monetarios en paneles de lienzo](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-canvas-dashboards/switch-currencies.md).

## Mejora de la interfaz de controles de color de fila

>[!NOTE]
>
>Vista previa: 22 de junio de 2026
>Versión rápida de producción: 15 de julio de 2026
>Producción para todos: 16 de julio de 2026

Hemos actualizado el aspecto del control Colores de fila en la vista de tabla.

Para obtener más información, consulte [Administrar la vista de tabla](/help/quicksilver/planning/views/manage-the-table-view.md).

## Agregar opciones predeterminadas para los campos de tipo Seleccionar y Personas

>[!NOTE]
>
>Vista previa: 18 de junio de 2026
>Versión rápida de producción: 15 de julio de 2026
>Producción para todos: 16 de julio de 2026

Al crear un campo de selección única o múltiple o un campo de tipo Personas, ahora puede indicar un valor predeterminado para estos campos. Los valores predeterminados siempre se aplican cuando el campo es visible en un registro.

Puede cambiar la configuración predeterminada del campo una vez guardado. Puede reemplazar los valores predeterminados de los campos al trabajar con registros.

Para obtener más información, consulte [Crear campos](/help/quicksilver/planning/fields/create-fields.md).

## Mejoras en la interfaz de la vista de tabla

>[!NOTE]
>
>Vista previa: 11 de junio de 2026
>Versión rápida de producción: 15 de julio de 2026
>Producción para todos: 16 de julio de 2026

Hemos actualizado el aspecto de la vista de tabla para las siguientes áreas en Workfront Planning:

* Todas las páginas de tipo de registro

* Todas las páginas de tipo de registro conectadas, excepto Proyectos

Además de algunos cambios de navegación y mejoras de diseño, algunas mejoras en esta actualización incluyen las siguientes:

* Suma de una fila de agregación situada en la parte inferior de la tabla que resume los campos de número, moneda, porcentaje y algunas fórmulas mediante los siguientes acumuladores: SUM, AVG, MAX, MIN.

* Un formato de fecha más sencillo con menos tipos de formato al agregar un campo Fecha.

* Posibilidad de seleccionar una zona horaria visible para todos los usuarios, independientemente de la zona horaria de su perfil, al añadir un campo de fecha.

* Eliminación de la numeración de filas para un aspecto más limpio

* Cuadro de selección de fila persistente, en lugar de visible solo al pasar el ratón por encima de la fila

* Líneas de separación de columnas persistentes para mejorar la legibilidad

* Una experiencia de ordenación más sencilla al ordenar desde un encabezado de columna

Para obtener más información, consulte [Administrar la vista de tabla](/help/quicksilver/planning/views/manage-the-table-view.md).


## Ahora, las marcas GenStudio for Performance Marketing se pueden agregar a los formularios de solicitud de Planning

>[!NOTE]
>
>Vista previa y producción para todos los clientes: 5 de junio de 2026
>Disponible solo para clientes de Adobe Workfront Planning que también tienen Adobe GenStudio for Performance Marketing.
>[!BADGE Fuera del horario]{type=Neutral}


Para permitirle agregar marcas a sus campañas empezando por enviar una solicitud, ahora puede agregar el campo de registro Marcas conectadas a un formulario de solicitud de Planning.

Cuando un tipo de registro de Planning está conectado con el tipo de registro Marcas de GenStudio, puede agregar el campo Marcas conectadas a un formulario de solicitud de Planning asociado al tipo de registro de Planning.

Para obtener más información, consulte [Introducción a la integración de Adobe Workfront Planning y Adobe GenStudio for Performance Marketing](/help/quicksilver/planning/planning-and-genstudio-integration/get-started-with-workfront-planning-and-genstudio-integration.md).


## Nueva pestaña Espacios de trabajo de muestra agregada a la página de aterrizaje de Planning

>[!NOTE]
>
>Vista previa: 1 de junio de 2026
>Versión rápida de producción: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026


Se ha añadido la pestaña Espacios de trabajo de muestra en el área de aterrizaje de Planning, donde puede ver un ejemplo de espacios de trabajo de prácticas recomendadas. Los espacios de trabajo no se pueden editar. Los administradores de Workspace pueden modificar las vistas en espacios de trabajo de ejemplo. La pestaña está visible para los usuarios de Standard y de System Administrator.

Se recomienda ver los espacios de trabajo de ejemplo como ejemplos y utilizar el paquete de plantillas de varios espacios de trabajo para crear, editar y compartir espacios de trabajo resultantes como uso de esa plantilla.  El paquete de plantilla contiene los mismos espacios de trabajo que la pestaña Espacios de trabajo de ejemplo.

Para obtener más información, vea [Información general sobre espacios de trabajo](/help/quicksilver/planning/architecture/workspaces-overview.md).

>[!NOTE]
>
>La creación de espacios de trabajo a partir de paquetes de plantillas solo está disponible para organizaciones con paquetes de flujo de trabajo Prime o Ultimate.

## API de Workfront Planning versión 2

>[!NOTE]
>
>Disponible para todos los clientes: 28 de mayo de 2026
>[!BADGE Fuera del horario]{type=Neutral}

La versión 2 de la API de Workfront Planning ya está disponible y amplía considerablemente las capacidades de la versión 1.

En la versión 2 de se incluyen las siguientes mejoras:

* Cree, actualice y elimine espacios de trabajo, tipos de registro y campos mediante programación.

* Administrar registros por completo.
* Mejoras en la estructura de la URL, control de errores, paginación, filtrado y permisos.
* Incluye actualizaciones parciales mediante PATCH
* Incluye operaciones de registro en masa.

La versión 1 sigue disponible, aunque le recomendamos que cambie a la versión 2.

>[!NOTE]
>
>El conector de Workfront Planning para Fusion no se ha actualizado a la versión 2 de la API y seguirá utilizando la versión 1 hasta nuevo aviso.

Para obtener más información, consulte [Conceptos básicos de la API de Adobe Workfront Planning](/help/quicksilver/planning/general/planning-api-basics.md).

Para ver las especificaciones de la API de Workfront Planning, consulte la [documentación para desarrolladores de la API de Workfront Planning](https://developer.adobe.com/wf-planning/).

## Conceder permisos a registros

>[!NOTE]
>
>Vista previa: 28 de mayo de 2026
>Versión rápida de producción: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026


Ahora puede ajustar permisos de registro individuales para controlar quién puede administrarlos dentro de un tipo de registro.

De forma predeterminada, los usuarios heredan los permisos de registro del espacio de trabajo y el tipo de registro. Ahora puede anular los permisos heredados en registros específicos para conceder acceso de Ver o Administrar a un subconjunto de usuarios. Las invalidaciones de permisos se pueden aplicar a registros individuales o actualizar de forma masiva en varios registros.

<!-- 
Laurel asked for this to be replaced with the above: 

Users inherit record permissions from the workspace and record type by default. To give only select users with record type permissions Manage permissions to only certain records, you can disable inherited permissions on select records and grant only those users Manage access to those records. You can adjust permissions for one record, or for multiple records at the same time, in bulk.

You can give users the following permissions levels: 

* View 
* Manage 
-->

>[!NOTE]
>
>* Los permisos de nivel de registro de un usuario no pueden superar sus permisos de tipo de registro. Por ejemplo, a un usuario con acceso de Vista a un tipo de registro no se le puede otorgar acceso de Administración a registros individuales de ese tipo.
>* En este momento no se pueden quitar los permisos de un usuario de un registro. Cualquier usuario con al menos acceso de Vista al tipo de registro puede ver todos los registros de ese tipo.

Para obtener más información, consulte [Compartir registros](/help/quicksilver/planning/access/share-records.md).

## Adición optimizada del tipo de registro global

>[!NOTE]
>
>Vista previa: 28 de mayo de 2026
>Versión rápida de producción: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026

Para reducir los clics y ayudarle a encontrar rápidamente los tipos de registros que necesita, hemos mejorado la experiencia de agregar registros para que sea más rápido e intuitivo al agregar tipos de registros globales a otro espacio de trabajo.

Cuando decida agregar un registro de tipos de registros existentes, ahora verá inmediatamente una lista de todos los tipos de registros globales disponibles.

Puede seleccionar y agregar uno o varios tipos de registros globales al mismo tiempo directamente desde esta pantalla.

Para obtener más información, vea [Agregar tipos de registros existentes desde otro área de trabajo](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md).

## Planning Designer ya está disponible en Beta para todos los clientes de Workfront Planning

>[!NOTE]
>
>Vista previa: 28 de mayo de 2026
>Versión rápida de producción: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026
>[!BADGE En Beta]{type=Neutral}

Ahora puede utilizar Adobe Planning Designer con tecnología de IA para configurar sus espacios de trabajo y estructuras de datos con facilidad. Planning Designer admite desde la creación y configuración de espacios de trabajo hasta la definición de campos y fórmulas, la administración de registros, la revisión del historial de cambios y la creación de vistas personalizadas.

Ya sea que se utilice directamente o a través del Asistente de IA, Planning Designer proporciona un entorno flexible y potente para crear y mantener información estructurada y conectada.

Un administrador de Workfront puede administrar la disponibilidad de Planning Designer desde el área Preferencias del sistema en Configuración.

Para obtener más información, consulte [Introducción a Adobe Workfront Planning Designer](/help/quicksilver/planning/general/planning-ai-designer.md).


## Sincronización de metadatos de Planning a AEM Assets

>[!NOTE]
>
>Previsualización y producción para todos: 28 de mayo de 2026
>Disponible solo para clientes de Adobe Workfront Planning que también tienen Adobe GenStudio for Performance Marketing y Adobe Experience Manager.
>[!BADGE Fuera del horario]{type=Neutral}

Para mejorar la integridad de los datos, hemos lanzado una sincronización de metadatos fluida entre los tipos de registros de GenStudio for Performance Marketing y los AEM Assets cuando los AEM Assets están vinculados a tipos de registros de GenStudio en Workfront Planning.

Se pueden conectar los siguientes tipos de registros de GenStudio for Performance Marketing a los AEM Assets: Campaign, Product, Persona, Region y Channel.

La información agregada a un tipo de registro de GenStudio en Workfront Planning se muestra en una pestaña de Campaign independiente de un recurso de AEM en AEM. La información sobre el producto, el persona, la región y el canal de esa campaña también se muestra en esa pestaña en modo de solo lectura.

Con esta versión, los metadatos clave son coherentes en ambas plataformas y reflejan las actualizaciones en tiempo casi real, lo que reduce la reconciliación manual.

Para obtener más información, consulte [Administrar el espacio de trabajo de GenStudio en Adobe Workfront Planning](/help/quicksilver/planning/planning-and-genstudio-integration/manage-gen-studio-workspace-in-planning.md).

## Sincronizar metadatos de Planning a fragmentos de contenido de AEM

>[!NOTE]
>
>Previsualización y producción para todos: 28 de mayo de 2026
>Disponible solo para clientes de Adobe Workfront Planning que también tienen Adobe GenStudio for Performance Marketing y Adobe Experience Manager.
>[!BADGE Fuera del horario]{type=Neutral}

Para mejorar la integridad de los datos, hemos lanzado una sincronización de metadatos fluida entre los tipos de registros de Planning en el espacio de trabajo de GenStudio y los fragmentos de contenido de AEM cuando los fragmentos de contenido están vinculados a campañas de GenStudio for Performance Marketing.

La información de la campaña de GenStudio ahora se muestra en la pestaña Metadatos de un fragmento de contenido en AEM.  La información sobre el producto, el persona, la región y el canal de esa campaña también se muestra en esa pestaña en modo de solo lectura.

Con esta versión, los metadatos clave son coherentes en ambas plataformas y reflejan las actualizaciones en tiempo casi real, lo que reduce la reconciliación manual.

Para obtener más información, consulte [Administrar el espacio de trabajo de GenStudio en Adobe Workfront Planning](/help/quicksilver/planning/planning-and-genstudio-integration/manage-gen-studio-workspace-in-planning.md).

## Funciones de Planning disponibles en el servidor MCP de Workfront

>[!NOTE]
>
>* Vista previa: 28 de mayo de 2026
>* Versión rápida de producción: 11 de junio de 2026
>* Producción para todos: 16 de julio de 2026

Ahora se puede acceder a las funciones de Workfront Planning desde el servidor MCP de Workfront, de modo que los equipos puedan hacer referencia al contexto de Planning y ejecutar la configuración y las aprobaciones con las nuevas herramientas del conector MCP.

Para obtener más información, consulte [Herramientas de servidor MCP de Adobe Workfront](/help/quicksilver/ai-in-workfront/workfront-mcp-server/workfront-mcp-server-tools.md).

## Actualizaciones de vista de lista

>[!NOTE]
>
>Vista previa: 27 de mayo de 2026
>Versión rápida de producción: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026

Se han actualizado varios tipos de campos en la vista de lista para incluir la navegación mediante el teclado y otras mejoras.

Los campos Múltiple, Selección única y Usuario asignado ahora ofrecen navegación mediante el teclado en la vista de lista:

* Utilice las flechas arriba y abajo del teclado para desplazarse por la lista de personas.

* Pulse la barra espaciadora para seleccionar una persona o para eliminar una persona seleccionada.

En campos de selección única y múltiple en la vista de lista:

* Puede añadir nuevas opciones directamente desde el editor cuando no se encuentren resultados. Tenga en cuenta que esta función puede no estar disponible en todas las listas.

* La interacción de campo ahora es accesible mediante el teclado. Esto incluye la navegación entre las etiquetas, las opciones de búsqueda y la lista mediante las flechas arriba y abajo. Pulse la barra espaciadora para seleccionar un elemento o quitar un elemento seleccionado.

Los campos de referencia, como los campos de escritura anticipada y búsqueda externa, han recibido algunas mejoras en la interfaz.

Además, cuando está disponible, la experiencia de arrastrar y soltar columnas se ha mejorado visualmente.

Para obtener más información, consulte [Administrar la vista de lista en Adobe Workfront Planning](/help/quicksilver/planning/views/manage-the-list-view.md).

## Los campos de referencia de Workfront se habilitan como campos de búsqueda para las conexiones de Planning

>[!NOTE]
>
>Vista previa: 27 de mayo de 2026
>Versión rápida de producción: 11 de junio de 2026\
>Producción para todos: 16 de julio de 2026

Ahora puede agregar campos de referencia de Workfront como campos de búsqueda al conectar un tipo de registro de Planning con un tipo de objeto de Workfront.

Por ejemplo, puede agregar la información de Portfolio, Programa, Grupo o Empresa del objeto Proyecto a un campo de conexión de proyecto de una campaña en Planning.

Para obtener más información, consulte [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).

## Nuevos filtros para la función de desglose de vista de cronología

>[!NOTE]
>
>Vista previa: 27 de mayo de 2026
>Versión rápida de producción: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026

Ahora puede filtrar la información en la vista de la cronología en función de criterios que coincidan con los objetos incluidos en el desglose de los registros.

Antes de esta mejora, solo se podían aplicar filtros para los registros principales en la vista de cronología.

Para obtener más información, consulte [administrar la vista de cronología](/help/quicksilver/planning/views/manage-the-timeline-view.md).

## Nueva indicación de que los campos editados y eliminados afectan a los formularios de solicitud

>[!NOTE]
>
>Vista previa: 27 de mayo de 2026
>Versión rápida de producción: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026

Se ha agregado un recordatorio de que los campos de registro que edita o elimina pueden afectar a los formularios de solicitud que contienen esos campos. Ahora tendrá la oportunidad de revisar los formularios afectados y asegurarse de que los cambios que desee realizar en los campos no afecten a la información existente.

Para obtener más información, consulte [Editar configuración de campo](/help/quicksilver/planning/fields/edit-fields.md).

## Editar solicitudes de Planning enviadas

>[!NOTE]
>
>Vista previa: 27 de mayo de 2026
>Versión rápida de producción: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026

Ahora puede editar las solicitudes de Planning después de enviarlas, antes de crear un registro a partir de la solicitud.

Los siguientes usuarios pueden editar una solicitud enviada:

* El creador de la solicitud
* Administradores de Workspace para el espacio de trabajo donde se envió la solicitud
* Administradores del sistema

Antes de esta mejora, no se podían editar las solicitudes enviadas.

Para obtener más información, consulte [Enviar solicitudes de Adobe Workfront Planning para crear registros](/help/quicksilver/planning/requests/submit-requests.md).

## Nueva ventana de vista previa para fragmentos de contenido de AEM

>[!NOTE]
>
>Vista previa y producción para todos los clientes: 14 de mayo de 2026
>[!BADGE Fuera del horario]{type=Neutral}

Para obtener una mejor visibilidad al trabajar con fragmentos de contenido de AEM conectados a registros de Workfront Planning, se ha agregado una ventana de vista previa que muestra información sobre los fragmentos en Workfront Planning.

Esta funcionalidad estaba disponible anteriormente para los recursos de AEM y ahora se ha añadido a los fragmentos de contenido.

Para obtener más información, consulte [Conectar registros](/help/quicksilver/planning/records/connect-records.md).

## Los campos de búsqueda ya están disponibles para los fragmentos de contenido de AEM en Workfront Planning

>[!NOTE]
>
>Vista previa y producción para todos los clientes: 14 de mayo de 2026
>Disponible solo para clientes de Adobe Workfront Planning que también tienen Adobe Experience Manager.
>[!BADGE Fuera del horario]{type=Neutral}

Ahora puede agregar los siguientes campos de búsqueda al conectar un tipo de registro de Planning a un fragmento de contenido de AEM:

* Creado por
* Creado el
* Modificado por
* Modificado el

Antes de esta mejora, los campos de búsqueda solo estaban disponibles para carpetas y recursos de AEM.

Para obtener más información, consulte [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).



## Vistas personalizadas para la página Detalles de un registro

>[!NOTE]
>
>Vista previa: 14 de mayo de 2026
>Versión rápida de producción: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026

Para permitir una mejor flexibilidad de visualización de la información en la página de detalles de un registro, hemos introducido la capacidad de crear vistas personalizadas para esta página.

Además de agregar dos vistas de página de detalles ya creadas que contienen todos los campos de registros o sólo los campos visibles en la vista de tabla, ahora puede crear vistas personalizadas para las páginas de detalles de un registro. Las vistas que cree serán visibles para todos los usuarios que tengan acceso al registro.

Esta actualización elimina la configuración **Mostrar todos los campos** y la reemplaza por vistas de detalles personalizadas.

Para obtener más información, consulte [Administrar la página de registros](/help/quicksilver/planning/records/manage-the-record-page.md).

## Agregar agrupaciones a una página de registros conectados de proyectos

>[!NOTE]
>
>Vista previa: 14 de mayo de 2026\
>Producción rápida: 11 de junio de 2026
>Producción para todos: 16 de julio de 2026

Ahora puede agrupar la información en la página de registros conectados de proyectos de un registro en Workfront Planning. Esta capacidad no existía en esta área antes de esta mejora.

Para obtener más información, consulte [Administrar la vista de lista](/help/quicksilver/planning/views/manage-the-list-view.md).

