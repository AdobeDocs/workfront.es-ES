---
navigation-topic: get-started-with-workfront
title: Usar listas mejoradas
description: Las listas mejoradas utilizan un formato de tabla para mostrar los elementos de la lista y tienen un aspecto diferente al de las listas estándar.
author: Lisa
feature: Get Started with Workfront
exl-id: 4c25ed54-b147-4fd3-8d00-6f1ba61bbd38
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2h2QsF799S3w-QTA1sswerywOQvdO9uWZppf5Y-tZvk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0765c0f585fe3ac1f055d601ce2aa21fbe2da3d1
workflow-type: tm+mt
source-wordcount: '4295'
ht-degree: 2%
---
# Uso de listas mejoradas

{{preview-fast-release-general}}

Las listas mejoradas están disponibles en algunas áreas de Adobe Workfront. Estas listas utilizan un formato de tabla para mostrar los elementos de la lista, y tienen un aspecto diferente al de las listas estándar. También se mejora la administración de vistas, incluidos el filtrado, la agrupación, la administración de columnas y la búsqueda.

Para obtener información sobre las listas estándar, consulte [Introducción a las listas en Adobe Workfront](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/view-items-in-a-list.md).

>[!NOTE]
>
>Cada lista mejorada puede configurarse de forma diferente para ayudarle a mostrar los datos que necesita. No todas las listas utilizarán todas las características descritas en este artículo, y algunas listas pueden tener características especializadas que sólo se aplican a esa lista.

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
   <td>
   <p>Colaborador o superior</p>
   <p>Solicitud o superior</p></td>
  </tr>
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Objetos que utilizan listas mejoradas

A continuación se muestran algunos tipos de listas de objetos de Workfront que utilizan el formato de lista mejorado y algunas de las áreas en las que se muestran de forma predeterminada cuando tiene derechos para ver el objeto.

>[!NOTE]
>
>Esta lista no es completa. Cada una de estas listas de objetos también puede aparecer en un informe o en un panel de control. Por ejemplo, un informe de solicitud o un tablero que contenga un informe de solicitud también mostrará una lista de solicitudes.

| Lista de Workfront | Ubicación de la lista de objetos |
| --- | --- |
| Prioridades | <ul><li>Inicio > seleccione el icono Prioridades en el menú de la izquierda</li><li>Menú principal > Prioridades</li></ul> |
| Lista de solicitudes | <ul><li>Menú principal > Solicitudes (solo nueva experiencia)</li><li>Widget de Mis solicitudes en Inicio</li></ul> |
| Listas de estados, prioridades, gravedades, condiciones y tipos de cambio en Configuración | <ul><li>Configuración > Preferencias de proyecto > Estados</li><li>Configuración > Preferencias del proyecto > Prioridades</li><li>Configuración > Preferencias del proyecto > Gravedades</li><li>Configuración > Preferencias del proyecto > Condiciones</li><li>Configuración > Preferencias del proyecto > Tasas de cambio</li></ul> |
| Listas de acciones y campos rastreados en las fuentes de actualización | <ul><li>Pestaña Configuración > Interfaz > Actualizar fuentes > Campos rastreados</li> <li>Pestaña Configuración > Interfaz > Actualizar fuentes > Acciones</li></ul> |
| Lista de cuadros de resultados | Configuración > Cuadros de resultados |
| Lista de tipos de riesgos | Configuración > Tipos de riesgos |
| Lista de funciones y tarifas del puesto en una tarjeta de tarifas | Configuración > Tarjetas de tarifas > seleccione una tarjeta de tarifas > Funciones del puesto y tarifas |
| Lista de ubicaciones | Configuración > Ubicaciones |
| Lista de traducciones | Configuración > Localización |
| Listas de integraciones | <ul><li>Configuración > Documentos > Integración de SharePoint</li><li>Configuración > Documentos > Integración personalizada</li><li>Configuración > Documentos > Experience Manager Assets</li></ul> |
| <span class="preview">Lista de plantillas de diseño</span> | <span class="preview">Configuración > Interfaz > Plantillas de diseño</span> |
| <span class="preview">Lista de notificaciones de eventos</span> | <ul><li><span class="preview">Configuración > Correo electrónico > Notificaciones > Notificaciones de eventos</span></li><li><span class="preview">Página de detalles del grupo > Notificaciones de eventos</span></li></ul> |
| Lista de informes | Menú principal > Informes (**Usar carpetas que se pueden compartir** debe estar activado) |
| Listas de temas de colas, grupos de temas y reglas de enrutamiento | <ul><li>Proyecto o plantilla > Temas de cola</li><li>Proyecto o plantilla > Grupos de temas</li><li>Proyecto o plantilla > Reglas de enrutamiento</li></ul> |
| Lista de instantáneas | Proyecto > Instantáneas |
| Lista de medios para facturación | Proyecto > Recurso de facturación |
| Lista de predecesoras | Configuración > Tarea o Plantilla > Tarea > Predecesoras |
| Nuevas asignaciones avanzadas en una tarea | Tarea > Asignaciones > Avanzadas |
| Vista de todas las versiones de un documento | Proyecto > Documentos > Detalles del documento > Todas las versiones |
| Vista de administración de tableros | Tableros > Vista de administración |
| Documentos en el almacenamiento en la nube de Adobe | Proyecto, tarea, problema, portafolio, programa, plantilla, tarea de plantilla > Documentos |
| Listas de planes de escenario <!--and initiatives--> | Menú principal > Escenarios |
| Listas de perfiles de hojas de horas y tipos de horas | <ul><li>Configuración > Hojas de horas y Horas > Perfiles de hojas de horas</li><li>Configuración > Plantillas de horas y Horas > Tipos de horas</li></ul> |

<!--
| Lists of goals and progress indicators | <ul><li>Main Menu > Goals</li><li>Main Menu > Goals > Progress Indicators</li></ul> |
| <span class="preview">List of iterations</span> | <span class="preview">Team > Iterations</span> |
| <span class="preview">List of risks on a project</span> | <span class="preview">Project > Risks</span> |
| <span class="preview">List of schedules</span> | <span class="preview">Setup > Schedules</span> |
| <span class="preview">List of group schedules</span> | <span class="preview">Setup > Groups > Group > Schedules</span> |
| <span class="preview">List of access levels</span> | <span class="preview">Setup > Access Levels</span> |
| <span class="preview">List of Email Templates</span> | <span class="preview">Setup > Email > Notifications > Email Templates</span> |
| <span class="preview">List of Reminder Notifications</span> | <span class="preview">Setup > Email > Notifications > Reminder Notifications</span> |
| <span class="preview">List of Expense Types</span> | <span class="preview">Setup > Expense Types</span> |
| <span class="preview">List of Billing records for a project</span> | <span class="preview">Project > Billing records</span> |
| <span class="preview">List of Milestone Paths</span> | <span class="preview">Setup > Processes > Milestone Paths</span> |
-->
<!--
| List of expense types | Setup > Expense Types |
| List of rate cards | Setup > Rate Cards |
-->


<!--

| <span class="preview">List of layout templates</span> | <ul><li><span class="preview">Setup > Interface > Layout Templates</span></li><li><span class="preview">Group Detail page > Layout Templates</span></li></ul> |

Under Locations?
| <span class="preview">Lists of timesheet profiles and hour types</span> | <span class="preview"><ul><li>Setup > Timesheets and Hours > Timesheet Profiles</li><li>Setup > Timesheets and Hours > Hour Types</li></ul></span> |

Last, under Scenario Planner
| <span class="preview">Lists of goals and progress indicators</span> | <ul><li><span class="preview">Main Menu > Goals</span></li><li><span class="preview">Main Menu > Goals > Progress Indicators</span></li></ul> |

-->

## Agregar elementos a una lista mejorada

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

En función de la lista mejorada que esté viendo, realice una de las siguientes acciones:

1. Haz clic en el botón azul **Nuevo** o **Agregar** en la parte superior derecha de la lista. Esta opción abre un cuadro de diálogo en el que puede introducir información. Los datos se guardan como una nueva fila en la tabla.

   O

1. Haga clic en **Nueva fila** al final de la lista. Esta opción agrega una nueva fila a la tabla. Haga doble clic en una celda para introducir información en ella. Cada celda representa un campo para el elemento de la lista. Los campos deben existir antes de verlos en la lista.

   Las listas mejoradas admiten estos tipos de campos:

   * Texto de una sola línea: puede introducir información alfanumérica limitada.
   * Número: Debe introducir la información en formato de número.
   * Divisa: Debe introducir la información en formato numérico precedido de un símbolo de divisa.
   * Fecha: utilice el calendario para seleccionar una fecha.
   * Fecha y hora: utilice el calendario para seleccionar una fecha y una hora.
   * Lista desplegable de selección única o múltiple: Select ofrece una o varias opciones en un menú desplegable. Si se admite en una lista, puede crear nuevas opciones directamente desde la lista desplegable cuando no se encuentren resultados.
   * Escriba el nombre de un objeto existente (por ejemplo, el nombre de un grupo o proyecto) y elija el nombre de la lista de sugerencias.
   * Párrafo: puede introducir varias líneas de información alfanumérica.
   * Usuario asignado (uno o varios): Select asigna uno o más usuarios como el usuario asignado para el elemento de lista.
   * Selector de color: elija un color en el selector o escriba un código como Hex o RGB.

   Los campos desplegables Usuario asignado, Selección única y Selección múltiple admiten los siguientes comandos de teclado:

   * Utilice las flechas arriba y abajo del teclado para desplazarse por la lista de elementos.
   * Pulse la barra espaciadora para seleccionar un elemento.
   * Presione la tecla Supr para quitar un elemento seleccionado.

   >[!NOTE]
   >
   >Cada tipo de campo tiene sus propias opciones de edición. Algunos campos pueden ser de solo lectura.
   >
   >Tenga en cuenta que no todas las listas admiten todos los tipos de campos.

![Ejemplo de lista mejorada](assets/glist-exchange-rates.png)

## Editar elementos en línea

Algunas listas mejoradas permiten editar objetos en línea. Cuando se edita la información sobre los objetos mostrados en una lista, el objeto se actualiza inmediatamente.

En la lista:

1. Busque el elemento que desea editar y, a continuación, haga clic dentro de cualquier campo de la lista.
1. Edite la información dentro de esta celda y, a continuación, pulse Entrar.
1. Pulse Tab para desplazarse a la siguiente celda editable.
1. Cuando termine de modificar todas las celdas, presione Entrar para guardar los cambios.

![Editar lista mejorada en línea](assets/edit-enhanced-list-inline.png)

## Editar elementos mediante la barra de acciones

Puede utilizar la barra de acciones de una lista mejorada para editar los elementos de la lista. No todas las barras de acciones incluyen las mismas opciones. Además, es posible que algunas listas no le permitan seleccionar elementos y que la barra de acciones no esté disponible.

1. Select activa la casilla de verificación situada junto a un elemento de una lista mejorada.

   La barra de acciones aparece en la parte inferior de la pantalla.

   >[!NOTE]
   >
   >En función de la lista que edite, puede seleccionar uno o varios elementos para utilizarlos en la barra de acciones.

1. Haga clic en una acción de la barra para editar los elementos. Estos son algunos ejemplos de acciones que puede elegir:

   * Ver
   * Editar
   * Eliminar
   * Copiar
   * Mover a la carpeta
   * Compartir

   Si no hay acciones disponibles para el elemento seleccionado, la barra de acciones muestra &quot;No hay acciones disponibles&quot;.

   ![Ejemplo de barra de acciones](assets/glist-action-bar-statuses.png)

1. Pase el ratón sobre el campo principal de un elemento de la lista y luego haga clic en el **Más** icono de menú ![Más](assets/more-icon.png) para ver acciones adicionales. Algunas acciones pueden ser específicas de esa lista.

   >[!TIP]
   >
   >El campo principal se muestra en la primera columna de la lista.

   ![Ejemplo de menú más](assets/glist-more-menu-priorities.png)

## Personalizar columnas

En función de los objetos que visualice en una lista mejorada, puede ocultar, mostrar o reordenar las columnas de la lista.

1. Haga clic en **Columnas** sobre la lista.

   ![Ejemplo de columnas de visualización](assets/display-columns-090126.png)

1. Utilice las teclas de alternancia para mostrar u ocultar columnas de la lista.

   Puede buscar una columna en el cuadro de búsqueda.

1. Para reordenar las columnas, haga clic en el icono **Arrastrar** ![Arrastrar icono](assets/drag-icon.png) y mueva una columna a la ubicación que desee. Al mover columnas, la lista cambia automáticamente.

   >[!NOTE]
   >
   >El campo principal es la primera columna de la lista. Se fija en la primera posición y no se puede cambiar su columna. Si el número de columnas es grande, el campo principal se bloquea a la izquierda y, cuando se desplaza horizontalmente, siempre lo ve.
   >
   >El icono junto al nombre de un campo muestra el tipo de campo, como el campo de texto o de fecha.

   Aparece un indicador en el botón **Columnas** cuando las columnas están ocultas. El indicador no aparece cuando se reordenan las columnas.

   ![Indicador de columnas ocultas](assets/glist-columns-hidden-indicator.png)

   Algunas listas también permiten arrastrar y soltar las columnas en el orden preferido.

### Cambiar nombre de columnas

Algunas columnas permiten guardar un nombre personalizado para el título de la columna.

1. Pase el ratón sobre la columna, luego haga clic en la flecha hacia abajo y seleccione **Rename**.

   ![Cambiar nombre de Select en la columna](assets/glist-rename-or-sort-column.png)

1. En el cuadro de diálogo **Cambiar nombre**, escriba el nombre de la columna en el campo **Etiqueta personalizada** y haga clic en **Guardar**.

   El nuevo nombre de columna aparece en la lista.

### Agregar y quitar columnas con el Administrador de columnas

Puede usar **Administrador de columnas** en algunas listas mejoradas para agregar y quitar fácilmente columnas de la lista. Puede agregar o quitar campos personalizados y del sistema que ya existen en Workfront como columnas a una lista mejorada.

Para agregar y quitar columnas:

1. Haga clic en el icono + en la esquina superior derecha de la tabla para abrir el cuadro **Administrador de columnas**.
1. Busque un campo de objeto existente en la columna **Disponible** y, a continuación, haga clic en + a la derecha del nombre del campo para agregarlo a la columna **Seleccionado**.
1. Haga clic en - a la derecha de un campo en la columna **Seleccionado** para quitarlo de la lista.

   >[!NOTE]
   >
   >Algunos campos pueden ser fijos y no se pueden eliminar.

   <!-- Add info about Properties and KPIs when something gets released with those options -->

1. (Opcional) Para reordenar las columnas, pase el ratón sobre un nombre de columna en la sección **Seleccionado** y haga clic en el icono **Arrastrar** ![Icono de arrastrar](assets/drag-icon.png). Mueva las columnas verticalmente para colocarlas en orden.
1. Haga clic en **Guardar**.

   ![Administrador de columnas](assets/glist-column-manager.png)

   La lista actualiza las columnas según las opciones que haya realizado.

## Personalizar filas

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Para ver el número total de elementos de una lista, siga uno de estos procedimientos:

* En el entorno de producción:

  1. Abra una lista mejorada.
  1. Desplácese al final de la lista.

     El número total de elementos, teniendo en cuenta los filtros aplicados, se muestra en la esquina inferior derecha de la lista.

<div class="preview">

* En el entorno de vista previa:

  1. Abra una lista mejorada.
  1. Cuando esté disponible, vea el número total de elementos a la izquierda del cuadro de búsqueda rápida, en la esquina superior derecha de la lista.
  1. (Condicional) Si hay elementos que no se muestran en la pantalla de forma predeterminada, desplace la página para mostrar más.

</div>

Para cambiar el alto de fila en una vista:

1. Haga clic en el icono **Alto de fila** ![Icono de alto de fila](assets/row-height-icon.png) en una lista mejorada.

   Esto actualiza la longitud vertical de una fila. Elija entre las siguientes opciones:
   * Baja
   * Estándar. Esta es la opción predeterminada.
   * Media
   * Alta

Para cambiar el orden de las filas:

1. Arrastre y suelte las filas en su orden preferido.

   >[!NOTE]
   >
   >Si se ha aplicado una ordenación, no se puede cambiar el orden de filas manualmente.

## Actualizar elementos de lista mejorados

Los siguientes elementos son componentes de una lista mejorada:

* **Vista**: define las columnas, filtros y agrupaciones de la lista con ajustes preestablecidos
* **Filtros**: Limita la cantidad de información mostrada en la lista
* **Agrupaciones**: organice los elementos de la lista según campos comunes
* **Ordenar**: organiza los elementos de una lista según el orden que identifique para un campo determinado
* **Buscar**: Encuentra rápidamente un elemento usando una palabra clave de búsqueda

### Aplicación y creación de vistas

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Para aplicar o crear una vista:

1. Haga clic en el menú desplegable **Vistas** y seleccione una vista existente para aplicarla a la lista

   O

   Haga clic en **Nueva vista** para crear una.

1. (Condicional) Para agregar una vista nueva, escriba un nombre para la vista y haga clic en **Crear**.
1. (Opcional) Oculte, muestre o reorganice las columnas. Para obtener más información, vea [Personalizar columnas en una lista mejorada](#customize-columns-in-an-enhanced-list).
1. (Opcional) Filtre la lista. Para obtener más información, vea [Filtrar elementos en una lista mejorada](#filter-items-in-an-enhanced-list).
1. (Opcional) Agrupe los elementos de la lista. Para obtener más información, vea la sección [Agrupar elementos en una lista mejorada](#group-items-in-an-enhanced-list) en este artículo.

   Los cambios en las vistas se guardan automáticamente. La próxima vez que aplique esta vista, la configuración de columna y filtro seguirá siendo la misma que la establecida.

### Compartir una vista

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

En el menú desplegable **Vistas**, puede ver vistas organizadas en tres secciones:

* **Vistas del sistema**: vistas que le asignó el administrador del sistema. No puede compartir las vistas de sistema.
* **Vistas compartidas**: Vistas que otros usuarios han compartido con usted.
* **Mis vistas**: vistas que ha creado y que puede compartir con otros usuarios. Puede compartir vistas con otros usuarios, equipos o grupos.

Al compartir una vista, se incluyen todos los elementos de la vista (columnas, filtros y agrupaciones).

<span class="preview">También puede crear secciones personalizadas. Para obtener más información, consulte la sección [Crear secciones personalizadas para vistas](#create-custom-sections-for-views) de este artículo.</span>

Para compartir una vista:

1. En el menú desplegable **Vistas**, pasa el ratón sobre la vista de **Mis vistas** que quieras compartir, haz clic en el menú **Más** ![Menú más](assets/more-icon.png) y haz clic en **Compartir**.
1. En el cuadro de diálogo Compartir, escriba los nombres de los usuarios, equipos, grupos, empresas o roles con los que desea compartir la vista y, a continuación, selecciónelos en la lista cuando aparezcan.

   Puede conceder los siguientes permisos a los destinatarios:

   * **Vista**: los usuarios pueden aplicar la vista a la lista pero no compartirla.

     Cuando los usuarios de Acceso a la vista actualizan la vista, los cambios se guardan en las preferencias personales del usuario. Un punto azul en el nombre de la vista (en las **vistas compartidas** del usuario) muestra que se han aplicado actualizaciones personales a la vista.

   * **Administrar**: los usuarios pueden cambiar el nombre de la vista, compartirla o eliminarla, y editar sus elementos.

     Cuando los usuarios de Administración de acceso realizan cambios en la vista, todos los usuarios que tengan la vista compartida con ellos verán esas actualizaciones cuando la vista se aplique a la lista.

1. Haga clic en **Guardar**.

   Si comparte una vista con un usuario y, a continuación, quita ese acceso, la vista se eliminará de las **vistas compartidas** del usuario. Si el usuario tenía la vista compartida aplicada a la lista cuando se elimina su acceso, se aplica la vista predeterminada del sistema.

### Copiar una vista

Según el entorno que utilice para copiar una vista, realice una de las siguientes acciones, que se describen en las dos secciones siguientes.

#### Copiar una vista en el entorno de producción

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Cuando se comparte con usted una vista para la que no tiene permiso de edición, puede copiarla y guardarla con un nombre nuevo. Primero debe realizar cambios en la vista para poder copiarla.

1. En el menú desplegable Vistas, pase el ratón sobre la vista de **Vistas compartidas** en la que modificó la configuración de y que desea copiar. Haga clic en el menú **Más** ![Menú más](assets/more-icon.png) y luego haga clic en **Copiar con preferencias**.

   Se crea una nueva vista automáticamente. El nombre de la vista copiada sigue el patrón `Original view name (copy)` y se muestra en la sección de vistas **Mis vistas**.

   Usted es el propietario de esta vista y puede cambiarle el nombre, editarla, compartirla o eliminarla. Si el propietario de la vista original quita el acceso compartido a esa vista, seguirá teniendo acceso a la vista que creó copiando el original compartido.

   >[!NOTE]
   >
   >La opción **Copiar con preferencias** solo está disponible si ha realizado cambios en una vista que se compartió con usted.

<div class="preview">

#### Copiar una vista en el entorno de vista previa

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Existen dos formas de copiar una vista:

* Copiar una vista con su configuración original. Esta opción de copia está disponible para las vistas que administra en la sección **Mis vistas**, así como para las vistas que no tiene permiso para editar, como las vistas del sistema y las vistas que se compartieron con usted.

  Esta opción quita cualquier configuración que haya cambiado en la vista y copia la configuración original.

* Copie una vista que haya modificado. Esta opción de copia está disponible para vistas que no tiene permiso para editar, como las vistas del sistema y las vistas que se compartieron con usted.

  Esta opción copia todas las modificaciones realizadas en la configuración de la vista.

Para copiar una vista con su configuración original:

1. En el menú desplegable Vistas, pase el ratón sobre la vista de **Vistas del sistema**, **Vistas compartidas** o **Mis vistas** que quiera copiar, haga clic en el menú **Más** ![Menú más](assets/more-icon.png) y luego haga clic en **Copiar**.

   Se crea una nueva vista automáticamente. El nombre de la vista copiada sigue el patrón `Original view name (copy)` y se muestra en la sección de vistas **Mis vistas**.

   Usted es el propietario de esta vista y puede cambiarle el nombre, editarla, compartirla o eliminarla. Si la vista original se compartió con usted y su propietario quita el acceso compartido a esa vista, seguirá teniendo acceso a la vista que creó copiando la vista original.

   >[!NOTE]
   >
   >La opción **Copiar** está disponible en todas las vistas.

Para copiar una vista con las modificaciones:

1. En el menú desplegable Vistas, pase el ratón sobre la vista de **Vistas del sistema** o **Vistas compartidas** en la que modificó la configuración de y que desea copiar. Haga clic en el menú **Más** ![Menú más](assets/more-icon.png) y luego en **Copiar con mis cambios**.

   Se crea una nueva vista automáticamente. El nombre de la vista copiada sigue el patrón `Original view name (copy)` y se muestra en la sección de vistas **Mis vistas**.

   Usted es el propietario de esta vista y puede cambiarle el nombre, editarla, compartirla o eliminarla. Si el propietario de la vista original quita el acceso compartido a esa vista, seguirá teniendo acceso a la vista que creó copiando la original.

   >[!NOTE]
   >
   >La opción **Copiar con mis cambios** solo está disponible si ha realizado cambios en una vista del sistema o en una vista que se compartió con usted.

</div>

<!--
Old info - replaced - Dec 3, 2026: 
### Copy a view

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

When a view is shared with you to which you do not have permission to edit, you can copy the view and save it with a new name. You must first make changes to the view before you can copy it.

1. In the Views dropdown, hover over the view in **Shared Views** that you modified the settings of and which want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with preferences** .

   A new view is created automatically. The name of the copied view follows the following pattern: `Original view name (copy)`and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the shared original.

   >[!NOTE]
   >
   >The **Copy with preferences**  option is only available when you have made changes to a view that was shared with you.
-->


### Restablecer una vista

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Cuando se comparte con usted una vista para la que no tiene permiso de edición y la actualiza, puede restablecerla de nuevo a la vista original.

1. En el menú desplegable **Vistas**, pase el ratón sobre la vista de **Vistas compartidas** que quiera restablecer, haga clic en el menú **Más** ![Menú más](assets/more-icon.png) y luego haga clic en **Restablecer valores predeterminados**.

   Los elementos de vista (columnas, filtros y agrupaciones) se restablecen a su configuración original que se compartió con usted.

   >[!NOTE]
   >
   >La opción **Restablecer al valor predeterminado** solo está disponible si ha realizado cambios en una vista que se compartió con usted.

   ![Copiar y restablecer opciones de vista](assets/glist-copy-view-shared-with-you.png)

### Aplicar formato condicional en una vista

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

El formato condicional le ayuda a resaltar información importante en la vista en función de criterios comunes.

1. Haga clic en el icono **Formato de celdas** ![Formato de celdas](assets/format-cells-icon.png). Se abre el cuadro **Formato**.

1. Haga clic en **Agregar condición**.
1. En la línea **If**, seleccione un campo, elija un valor de campo y agregue un modificador. Los modificadores cambian según el tipo de campo elegido.

   >[!TIP]
   >
   >Solo los campos visibles en la lista mejorada están disponibles para el formato condicional.

1. (Opcional) En lugar de agregar un valor de campo, haga clic en el icono **Comparar con otro campo** ![Comparar con otro campo](assets/compare-to-another-field-icon.png) y elija un campo cuyo valor desee comparar con el valor del campo seleccionado. Por ejemplo, puede comparar los campos Asunto y Descripción en los elementos de solicitud.

   >[!TIP]
   >
   >Solo los campos visibles en la vista de lista están disponibles para el formato condicional. Los campos que compare deben ser del mismo tipo.

1. (Opcional) Haga clic en **Agregar condición** en la línea **If** para agregar más condiciones a la misma regla.

   >[!TIP]
   >
   >Puede agregar hasta 10 condiciones en una regla de condicionamiento y hasta 20 reglas para un campo.

1. Haga clic en el conector **Or** entre condiciones para cambiar a **And** e indicar que se deben cumplir varias condiciones al mismo tiempo. **Or** es el conector predeterminado.
1. En la línea **Format**, seleccione un campo para indicar a qué columna se dará formato.
1. (Opcional) Haga clic en el icono **círculo de color** ![Icono de formato de color](assets/color-format-icon.png) junto al campo seleccionado, para expandirlo y elegir otro color en el área **Relleno de celda** para cambiar el color del fondo de una celda o elegir un color del área **Color de texto** para cambiar el color del texto en una celda.
1. Haga clic en el icono **Formato de texto** ![Icono de formato de texto](assets/text-format-icon.png) y seleccione una de las siguientes opciones para dar formato al texto en una celda:
   * Negrita
   * Cursiva

1. Active la opción **Aplicar a fila** para aplicar el formato a toda la fila del campo que cumpla las condiciones.

1. (Opcional) Haga clic en **Agregar condición** en el cuadro **Formato** para agregar otra regla para otro campo y, a continuación, repita los pasos anteriores.
1. (Opcional) Haga clic en **Borrar todo** para quitar todo el formato.
1. Haga clic fuera del cuadro **Formato** para cerrarlo.

   Esto le devuelve a la vista de lista.
   El formato se aplica inmediatamente a la vista de lista.
   Hay un punto azul al lado del icono **Formato de celdas** para indicar que la vista tiene un formato especial aplicado.

### Filtrar elementos en una lista mejorada

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Los filtros le ayudan a reducir la cantidad de información que se muestra en la lista.

1. Haga clic en **Filtro** sobre la lista.
1. En el cuadro Filtro, haga clic en **Agregar condición**.
1. Select muestra un campo por el que filtrar.
1. Select usa un modificador de filtro, como &quot;Es cualquiera de&quot;, &quot;No es ninguno de&quot;, &quot;Es antes de&quot; o &quot;Es después de&quot;. Las opciones del modificador son diferentes según el tipo de campo por el que esté filtrando.

   <!--

   >[!TIP]
   >
   >   <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
   >
   >    <div class="preview">
   >
   >   * **Is today**
   >   * **Is yesterday**
   >   * **Is tomorrow**
   >   * **Is this month**
   >   * **Is last month**
   >   * **Is next month**
   >
   >  </div>

   -->

1. Select muestra el valor o los valores del campo. Según el tipo de campo por el que filtre, se le puede pedir que seleccione el elemento de una lista, lo busque o utilice un calendario para seleccionar un intervalo de fechas.

   ![Filtrar en listas mejoradas](assets/glist-filter-with-options.png)

   El filtro se aplica automáticamente a la lista.

   >[!TIP]
   >
   >Para aplicar un filtro personalizado, seleccione una de las siguientes opciones para un valor de campo:
   >
   >* **Yo (usuario conectado)** para hacer referencia al usuario conectado en los campos que hacen referencia a los usuarios.
   >
   >* **Mis equipos** o **Mi equipo de inicio** para hacer referencia a sus equipos en campos que hacen referencia a equipos.
   >
   >* **Mis grupos** o **Mi grupo de inicio** para hacer referencia a sus grupos en campos que hacen referencia a grupos.
   >
   >* **Mi compañía** para hacer referencia a su compañía en campos que hacen referencia a compañías.
   > 
   >* **Mis roles** o **Mi rol principal** para hacer referencia a sus roles en los campos que hacen referencia a los roles.

1. Haga clic en **Agregar condición** para agregar otra condición al filtro.

   Puede unir varios filtros mediante un conector AND u OR.

1. Cuando se aplique el filtro, puede volver a abrir las opciones de **Filter** para cambiar las opciones de filtro o borrar todos los filtros.

   Aparece un indicador en el botón **Filter** cuando se aplica un filtro a la lista.

   ![Indicador de filtro aplicado](assets/glist-filter-applied-indicator.png)

### Agrupar elementos en una lista mejorada

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Las agrupaciones separan los objetos de la lista en áreas basadas en criterios específicos.

Workfront proporciona un número limitado de agrupaciones predefinidas y no puede modificarlas.

1. Haga clic en **Agrupación** sobre la lista.
1. Select crea una agrupación para organizar la lista.

   ![Select es una agrupación](assets/glist-grouping-choose-a-group-by.png)

1. Haga clic en **Contraer todo** para mostrar la lista con todas las agrupaciones contraídas. La opción predeterminada es mostrar la lista con todas las agrupaciones expandidas.<!--Delete this line at January release-->
1. Cuando se aplique la agrupación, puede volver a abrir las opciones de Agrupación para contraer o expandir todas las agrupaciones a la vez, cambiar la agrupación para agruparla por un campo diferente o borrar todas las agrupaciones.

   ![Agrupación en listas mejoradas](assets/glist-group-by-due-date-priorities.png)<!--Swap this out at January release to not show the collapse all button-->

   Aparece un indicador en el botón **Agrupación** cuando se aplica una agrupación a la lista.

   ![Indicador aplicado de agrupación](assets/glist-grouping-applied-indicator.png)

   <span class="preview">Para contraer o expandir todas las agrupaciones de la lista, haga clic en la flecha situada junto al encabezado de la primera columna.</span>

   <span class="preview">![Contraer todas las agrupaciones](assets/collapse-expand-all-groupings.png)</span>

### Ordenar en una lista mejorada

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Para ordenar columnas individuales:

1. Pase el ratón sobre la columna, luego haga clic en la flecha abajo y seleccione **Ordenar**.

   Un icono junto al nombre de una columna indica que la lista está ordenada por los valores de esa columna y la dirección de la ordenación.

   >[!NOTE]
   >
   >Es posible que algunas columnas no se puedan ordenar, según la lista.

   ![Ordenar por una columna](assets/glist-sort-by-column.png)

1. (Opcional) Para ordenar su trabajo dentro de una agrupación, haga clic en **Agrupación**, vaya a la línea de la agrupación aplicada, haga clic en el menú desplegable del clasificador y seleccione un orden ascendente o descendente.

   ![Ordenar en una agrupación](assets/sort-in-groups.png)

   >[!TIP]
   >
   >El orden de clasificación difiere según el tipo de campo por el que ordene.

## Búsqueda en una lista mejorada

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

1. Escriba una palabra clave por la que desee buscar en el cuadro **Buscar** de la esquina superior derecha de la lista.

   En el entorno Producción, los resultados se resaltan en la lista a medida que escribe.

   <span class="preview">En el entorno de vista previa, la lista se filtra para mostrar solamente los elementos que coinciden con los criterios de búsqueda. El número total de registros a la izquierda del cuadro de búsqueda rápida se reemplaza por el número de elementos encontrados.</span>

   ![Término de búsqueda resaltado](assets/glist-search-highlighted.png)

   >[!NOTE]
   >
   >La búsqueda busca en todas las columnas de todos los elementos de la lista. Si la lista es larga, la búsqueda incluye elementos que es posible que tenga que desplazarse para ver. Cuando se filtra la lista, la búsqueda solo observa lo que se muestra actualmente.

## Exportación de una lista mejorada

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Puede exportar parte de la información de una lista mejorada a un archivo .CSV o de Excel.

1. En una lista mejorada, haz clic en **Exportar** en la esquina superior derecha de la página.
1. Select tiene una de las siguientes opciones:

   * CSV
   * XLSX
1. Busque un lugar donde guardar el archivo y guárdelo.

<div class="preview">

## Creación de secciones personalizadas para vistas

>[!NOTE]
>
>No todas las listas mejoradas tienen todos los elementos descritos en esta sección.

Además de las secciones predeterminadas por las que se organizan las vistas de lista, puede agregar secciones personalizadas.

1. (Opcional) Desde una vista que haya creado o que se comparta con usted, pase el ratón sobre el nombre de la vista y, a continuación, haga clic en el menú **Más** ![Menú más](assets/more-icon.png) > **Mover a la sección** > elija una sección para mover la vista a otra sección

   O

   Haga clic en **Nueva sección** para crear una sección.

   Se abre el cuadro **Nueva sección**.
1. (Condicional) En el cuadro **Nueva sección**, agregue un nombre para la sección y, a continuación, haga clic en **Crear**.


   La vista seleccionada se coloca debajo de la nueva sección. Puede mover vistas entre secciones en cualquier momento.
   Las secciones que cree solo serán visibles para usted. Otros usuarios pueden crear sus propias secciones.

1. (Opcional) Pase el ratón sobre el nombre de una sección, haga clic en el menú **Más** ![Menú más](assets/more-icon.png) y, a continuación, haga clic en **Cambiar nombre** para cambiar el nombre de una sección.

</div>



