---
title: Administrar la vista de cronología
description: Acceda y edite registros en una vista de cronología de la página de tipo de registro de Adobe Workfront Planning. Este artículo describe cómo crear una vista de escala de tiempo y editar o eliminar una existente. Personalice la cronología con filtros, agrupaciones y ajustes. Utilice la función Desglose para mostrar los registros conectados.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: f348af7f-5bb9-4d88-9bcb-3bef7e8892dd
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/LLfVzbK4pCfwB24Hbf9hx0m-xKMVwuDGBP1l-Kxy6Oo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 57c4c4bfe458a186975bed0ef048e4001ee54f83
workflow-type: tm+mt
source-wordcount: '5209'
ht-degree: 31%
---
# Administrar la vista de cronología

<!--remove Production and Preview references at release-->

<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Puede mostrar registros en una vista de cronología al acceder a la página de tipo de registro en Planificación de Workfront de Adobe.

Para obtener información sobre las vistas de registros, consulte [Administrar vistas de registros](/help/quicksilver/planning/views/manage-record-views.md).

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
   <td role="rowheader"><p>Paquete de Adobe Workfront</p></td> 
   <td> 
<ul> 
<li><p>Cualquier Workfront o flujo de trabajo con un paquete de Planning</p></li>
O
<li><p>Cualquier paquete de Planning cuando se adquiere como producto independiente</p></li></ul>
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Licencia de Adobe Workfront</p></td> 
   <td><p>Flujo de trabajo ligero o superior</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licencia de planificación de Adobe</p></td> 
   <td><p> Planning Standard para crear y eliminar vistas</p>
   <p>Planning Contributor o superior para actualizar los elementos de vista</p>
   <p><b>NOTA</b><p>
   <p>No todos los clientes tienen licencias de Planning Contributor</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configuración de nivel de acceso</p></td> 
   <td> <p>Debe agregar un tipo de licencia de flujo de trabajo y de Planning al nivel de acceso cuando tenga un flujo de trabajo y un paquete de Planning a la vez</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Permisos de objeto</p></td> 
   <td>   <p>Permisos de administración de una vista</p>  
   <p>Ver permisos en una vista para cambiar temporalmente la configuración de la vista o para duplicarla</p> </td> 
  </tr>

</tbody> 
</table>

Para obtener más información acerca de los requisitos de acceso de Workfront, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++ 

<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
    <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## Administrar una vista de cronología {#manage-a-timeline-view}

Al crear una vista de cronología, todos los registros del tipo de registro seleccionado se muestran en una cronología cronológica.

Tenga en cuenta lo siguiente:

* Solo puede crear una vista de cronología si tiene al menos dos campos de fecha asociados a un tipo de registro. Cuando hay uno o ningún campo de fecha asociado a un tipo de registro, la opción de vista de cronología aparece atenuada.

  Puede seleccionar los siguientes campos de fecha al crear una vista de cronología:

  * Registrar fechas
  * Registrar campos generados por el sistema: fecha de creación, fecha de la última modificación
  * Buscar fechas de tipos de objeto o registro conectados (sólo cuando agregó un agregador para ellos cuando conectó los tipos de objeto o registro)
* Según las fechas asociadas con los registros, es posible que algunos registros no se muestren en la vista de escala de tiempo en los siguientes casos:

  * Cuando las fechas de inicio y finalización no tienen valores
  * Cuando las fechas de inicio y finalización no tienen valor
  * Cuando la fecha de inicio es posterior a la fecha de finalización

Para administrar una vista de cronología:

1. Vaya a la página del tipo de registro cuya cronología desea ver.
1. Cree una vista de cronología, tal como se describe en el artículo [Administrar vistas de registros](/help/quicksilver/planning/views/manage-record-views.md).

   ![Ejemplo de vista de escala de tiempo](assets/timeline-view-example.png)

   Los registros asociados con el tipo de registro seleccionado se muestran como barras en una cronología y se ordenan automáticamente en orden cronológico de su Fecha de inicio, de forma predeterminada.

   <span class="preview">Los primeros 1000 registros se muestran de forma predeterminada. Los registros adicionales seguirán mostrándose a medida que desplace la página, en lotes de 1000.</span>

   <span class="preview">El número total de registros se muestra a la izquierda del cuadro de búsqueda rápida, en la esquina superior derecha de la tabla.</span>

   <!-- must check here to see if the timeline is not getting the same button at the bottom of the page that says "Load more" like the calendar view-->

   >[!TIP]
   >
   >    La ordenación automática de los registros de la cronología no es visible en la vista Compacta.

1. (Condicional) Si el administrador ha habilitado trimestres personalizados y Workfront detecta problemas con la configuración de estos, es posible que reciba una advertencia al abrir la vista de cronología.

   Se dan los siguientes escenarios:

   * Si se han detectado espacios o superposiciones entre las fechas de los trimestres, podría recibir una notificación que indique que ahora se pueden configurar trimestres personalizados y que es posible que sea necesario editarlos.

     ![Falta notificación de trimestres personalizados o hay espacios entre trimestres](assets/custom-quarter-notification-missing-or-gaps.png)

     >[!TIP]
     >
     >Este mensaje debe mostrarse inmediatamente después de que su organización compre Planning y los trimestres personalizados ya estaban habilitados antes de la compra. No se permiten superposiciones y espacios entre los trimestres después de habilitar Workfront Planning para su organización.

   * Si los trimestres se han configurado parcialmente y faltan algunos meses del mismo año, puede recibir una notificación cuando se desplace para mostrar los trimestres que faltan y que el resto del año debe configurarse con los trimestres que faltan.

   ![Falta el mensaje original de trimestres personalizados en la vista de escala de tiempo](assets/missing-custom-quarters-original-message-on-timeline-view.png)

   Los mensajes de advertencia sobre los trimestres personalizados se muestran una vez por cada usuario.

   >[!NOTE]
   >
   >Sin un trimestre personalizado guardado correctamente, la vista de la cronología muestra los trimestres clásicos.
   >Después de configurar trimestres personalizados en el área de Configuración, la vista de cronología muestra los trimestres personalizados en lugar de los trimestres clásicos.
   >Para obtener más información, consulte [Habilitar trimestres y semanas personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

1. (Condicional) Si es administrador de Workfront, haga clic en **Ir a la instalación** para configurar sus trimestres. Si no es así, haga clic en **Aceptar** y pídale al administrador de Workfront que configure los trimestres personalizados.

   >[!TIP]
   >
   >El botón Ir a la configuración solo aparece para el administrador de Workfront.

1. (Opcional y condicional) Cuando el nombre del registro esté truncado, pase el ratón sobre una barra de registros para mostrar el nombre completo del registro y la información adicional. Para obtener información acerca de cómo configurar el truncamiento de la barra de registro en la escala de tiempo, vea la sección [Editar la configuración de la vista de la escala de tiempo](#edit-the-timeline-view-settings) en este artículo.

1. Realice una de las siguientes acciones para navegar por la cronología:

   * Haga clic en los iconos izquierdo y derecho de la esquina superior izquierda o utilice el desplazamiento horizontal para moverse hacia atrás y hacia adelante en la cronología. Al actualizar la página, se conserva el lapso de tiempo seleccionado.
   * Haga clic en **Hoy** en la esquina superior derecha para centrar la cronología en la fecha de hoy.
   * Select cuenta con una de las siguientes opciones del menú desplegable lapso de tiempo para actualizar los incrementos de tiempo y actualizar la vista:

     * **Year**: muestra trimestres y meses con indicación de año.
     * **Trimestre**: muestra meses y semanas con indicación de trimestre.
     * **Mes**: muestra semanas y días.

     La vista de cronología muestra de forma predeterminada las semanas personalizadas según los trimestres clásicos. Si el administrador de Workfront activa Trimestres personalizados y Semanas personalizadas en el área de Configuración, la vista de cronología muestra los trimestres y semanas personalizados en los modos Trimestre y Mes.

     Para obtener más información, consulte [Habilitar trimestres y semanas personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).



1. (Opcional) Haga clic en **Cambiar a la vista Compacta** para mostrar los registros cuyas fechas no se cruzan en la misma línea. <!--check to see if they updated the name of the setting here-->
1. (Condicional) Si cambió el modo a **Compacto**, haga clic en **Cambiar a la vista Estándar** para mostrar los registros en líneas separadas. La opción **Standard** es la predeterminada.  <!--check to see if they updated the name of the setting here-->

1. Haga lo siguiente para buscar rápidamente registros que coincidan con una palabra clave:

   1. Haga clic en el icono **Buscar** ![Icono de búsqueda](assets/search-icon.png) y empiece a escribir una palabra clave asociada a cualquier campo de un registro que se muestra en la pantalla.

      El número de coincidencias correctas se muestra junto al elemento de búsqueda y el registro con la coincidencia correcta se resalta.

      <span class="preview">El número total de registros mostrados a la izquierda del cuadro de búsqueda se reemplaza por el número de registros encontrados en la búsqueda. </span>

      ![Vista de cuadro de búsqueda y escala de tiempo de resultados](assets/search-box-and-results-timeline-view.png)

      Puede utilizar cualquier palabra o carácter especial que esté visible en la pantalla.

      No se pueden utilizar palabras clave asociadas a campos que no se muestran en la vista de cronología.

      >[!TIP]
      >
      ><span class="preview">La búsqueda rápida funciona para todos los registros y no solo para los que se muestran actualmente en la página. Se muestran 1000 registros de forma predeterminada. Haga clic en **Cargar más** para mostrar más registros encontrados en la búsqueda rápida. </span>

   1. Pulse Intro en el teclado para ir al siguiente campo encontrado.
   1. (Opcional) Si hay más de una coincidencia, haga clic en las flechas arriba y abajo situadas a la derecha de la palabra clave de búsqueda para encontrar todas las coincidencias de la tabla.
   1. Haga clic en el icono **x** en el cuadro de búsqueda para borrar la palabra clave de búsqueda.

1. (Opcional) Haga clic en el icono **Pantalla completa** ![Abrir icono de pantalla completa](assets/open-full-screen-icon.png) para abrir la vista en pantalla completa y, a continuación, en el icono **Salir de pantalla completa** ![Salir del icono de pantalla completa](assets/exit-full-screen-icon.png) o Escape del teclado para salir de la pantalla completa.

1. (Opcional) Haga clic en **Desglose** para mostrar los registros conectados en la cronología.

   Para obtener más información, vea la sección [Use la característica Desglose para mostrar los registros conectados en la vista de escala de tiempo](#break-down-connected-records-in-the-timeline-view) en este artículo.
1. Para crear registros en la vista de escala de tiempo o editar sus fechas, realice una de las siguientes acciones:

   * Haga doble clic en cualquier lugar de la cronología para crear un registro.

     Para obtener más información, consulte [Crear registros](/help/quicksilver/planning/records/create-records.md).

   >[!TIP]
   >
   >No es posible hacer doble clic para crear registros en la cronología dentro de una agrupación.

   * Haga clic en el margen izquierdo o derecho de una barra de registros y, a continuación, arrástrela y suéltela en una nueva posición. Al cambiar el tamaño de las barras de los registros, se actualizan inmediatamente las fechas de inicio y finalización.

   * Arrastre y suelte los registros para actualizar su posición y fechas en la cronología. Al mover las barras de los registros, se actualizan las fechas de inicio y finalización inmediatamente.

     Para obtener más información, consulte [Editar registros](/help/quicksilver/planning/records/edit-records.md).

   >[!TIP]
   >
   >No es posible cambiar el tamaño de los registros ni arrastrarlos y soltarlos en la cronología para los tipos de objetos de Workfront y Adobe Experience Manager que se muestran en los desgloses.

1. Actualice los siguientes elementos de vista como se describe en las subsecciones siguientes:
   * [Filtros](#add-filters)
   * [Agrupación](#add-grouping)
   * [Configuración](#edit-the-timeline-view-settings)
     <!--* [Sort](#add-sort) not yet in timeline; also check the anchor and make sure it's correct-->

### Añadir filtros

Puede reducir la cantidad de información que se muestra en la pantalla mediante filtros.

Tenga en cuenta lo siguiente al trabajar con filtros en la vista de cronología:

<!-- this list is almost identical to the one for the table view - update both-->

* Los filtros que cree para una vista de cronología funcionarán de forma independiente de los filtros de cualquier otra vista aplicada al mismo tipo de registro.

* Los filtros son exclusivos de la vista que seleccione. Dos vistas de cronología del mismo tipo de registro pueden tener diferentes filtros aplicados.

* Dos usuarios que ven la misma vista de cronología ven el mismo filtro que se aplica actualmente.

* No puede asignar un nombre a los filtros que genere para una vista de cronología.

* Al eliminar los filtros, se eliminan de todos los usuarios que tengan acceso al mismo tipo de registro que usted y que muestren la misma vista que usted.

* Puede filtrar por campos de registro conectados o por campos de búsqueda.
* Puede filtrar por campos de búsqueda que muestren varios valores.
* <span class>Puede filtrar por los tipos de registro de la vista de escala de tiempo o por cualquier tipo de registro conectado que forme parte de la estructura de desglose de la vista. </span>

Para agregar un filtro a una vista de cronología:

1. Cree una vista de escala de tiempo para una página de tipo de registro, tal como se describe en el artículo [Administrar vistas de registros](/help/quicksilver/planning/views/manage-record-views.md).
1. Select una vista de escala de tiempo y, a continuación, haga clic en **Filtros** en la esquina superior izquierda de la tabla.
1. <span class>(Condicional) Si agregó una estructura de desglose a la vista de cronología, expanda el tipo de registro en la primera lista desplegable del cuadro de filtro. Es el tipo de registro cuya vista de escala de tiempo se está mostrando. </span>
1. Haga clic en **Añadir condición** y añada la siguiente información:

   * **Select creó un campo** para buscar un campo y seleccionarlo en la lista.

   * **Select tiene una opción** (o un modificador de filtro) para definir qué tipo de condición debe cumplir el campo.

     En la tabla siguiente se muestran los modificadores disponibles para cada tipo de campo.

     <table>
        <thead>
        <tr>
            <th><b>Tipo de campo</b></th>
            <th><b>Modificadores</b></th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <td>Una sola línea, párrafo, fórmula </td>
            <td><p>Contiene</p>
            <p>No contiene</p>
            <p>Es</p>
            <p>No es</p>
            <p>Está vacío</p>
            <p>No está vacío</p></td>
        </tr>
        <tr><td>Selección única</td>
            <td><p>Es</p>
            <p>No es</p>
            <p>Es cualquiera de</p>
            <p>No es ninguno de</p>
            <p>Está vacío</p>
            <p>No está vacío</p></td>
        </tr>
        <tr>
            <td>Selección múltiple, Personas</td>
            <td><p>Es cualquiera de</p>
            <p>Tiene todas de</p>
            <p>Es exactamente</p>
            <p><p>No es ninguno de</p>
            <p>Está vacío</p>
            <p>No está vacío</p></td>
        </tr>
        <tr>
            <td>Número, Porcentaje, Moneda</td>
            <td><p>=</p>
            <p>≠</p>
            <p> &lt; </p>
            <p>&gt;</p>
            <p>≤</p>
            <p>≥</p>
            <p>Está vacío</p>
            <p>No está vacío</p></td>
        </tr>
        <tr>
            <td>Fecha</td>
            <td><p>Es</p>
            <p>No es</p>
            <p>Es después de</p>
            <p>Es anterior a</p>
            <p>Está entre</p><p>No está entre</p>
            <p>Está vacío</p><p>No está vacío</p></td>
        </tr>

     <tr>
            <td>Casilla de verificación</td>
            <td><p>Es</p>
        </tr>
        </tbody>
        </table>

   * Seleccione un valor para el campo seleccionado.

   ![Vista de tabla de IU de filtro](assets/filter-ui-table-view.png)

   No hay límite en cuanto a las condiciones de filtrado que se pueden añadir.

1. (Opcional) Haga clic en **Añadir condición** para añadir otra opción de filtrado y repita los pasos anteriores. El número de filtros aplicados se muestra a la izquierda del icono **Filters**.
1. Haga clic en los siguientes operadores a la izquierda para indicar cómo se unen y deben aplicarse las condiciones de filtro:

   * **AND**: se deben cumplir todas las condiciones especificadas.
   * **OR**: se debe cumplir cualquiera de las condiciones especificadas.
     Esta es la opción predeterminada.

1. (Opcional) Agregue agrupaciones de filtros adicionales y únase a ellas con los operadores **AND** o **OR**.

   La lista de registros se filtra automáticamente según los criterios de filtro.  <!--at this time, you can't name and save the filter - but will this change?!-->
   <!-- asked on the task for the simple filters whether there is a limitation for how many statements a filter can have?!-->

1. (Opcional) Haga clic en el icono **x** para quitar una condición de filtro.
1. (Opcional y condicional) Si ha añadido una estructura de desglose a la vista de cronología, expanda el tipo de registro en el siguiente menú desplegable y repita los mismos pasos que se describen arriba para añadir un filtro a un tipo de registro incluido en el desglose.

   Repita el proceso para cada tipo de registro del desglose.

   ![Filtro de varios niveles con desglose para la vista de escala de tiempo](assets/multi-tiered-filters-with-breakdown-for-timeline-view.png)

   Solo puede filtrar por tipos de registro de desglose desde la vista de cronología.
1. (Opcional) Haga clic en **Filtros** o en cualquier otra parte de la página para cerrar el cuadro de filtros. <!--right now you cannot "clear all" for filters, but this might come later-->


### Agregar agrupación

<!-- groupings are almost identical between this view and table  but they display a little differently, so I kept the steps for both; update in both places if they make changes to groupings-->

Es posible agrupar registros por información similar al aplicar una agrupación a una vista.

Tenga en cuenta lo siguiente al trabajar con agrupaciones en la vista de cronología:

* Es posible aplicar agrupaciones tanto en las vistas de tabla como de cronología. Las agrupaciones de la vista de tabla son independientes de las de la vista de cronología del mismo tipo de registro.
* Se pueden aplicar 3 niveles de agrupación en una vista. Los registros se agrupan en el orden de agrupaciones que se seleccione.
&lt;!—!—* Puede aplicar hasta 4 niveles de agrupación al utilizar la API. --comprobando este ahora-->
* Las agrupaciones son únicas para la vista que se seleccione. Dos vistas de tabla del mismo tipo de registro pueden tener diferentes agrupaciones aplicadas. Dos usuarios que vean la misma vista de tabla verán la misma agrupación que se aplique en ese momento.
* No se puede asignar un nombre a las agrupaciones que se generen para una vista de tabla.
* Al quitar las agrupaciones, se quitarán de cualquier usuario que tenga acceso al mismo tipo de registro y que muestre la misma vista que usted.
* Es posible editar los registros enumerados bajo una agrupación.
* Es posible agrupar por campos de registro conectados o campos de búsqueda.
* Cuando se agrupan por campos de búsqueda con varios valores (que no se hayan resumido por un agregador), los registros se agruparán según cada combinación única de valores de campo.
* Puede hacer referencia a un campo que esté situado a una distancia de hasta 4 niveles del tipo de registro actual. Por ejemplo, si se crea una agrupación para un tipo de registro de actividad y la actividad estuviera conectada al tipo de registro de producto, que está conectado al tipo de registro de campaña, y que está conectado a un proyecto de Workfront, se podrá hacer referencia al estado del proyecto en la agrupación que esté creando para el tipo de registro de actividad.
* Las agrupaciones se muestran en el orden alfabético de sus valores.
<!--checking into this: * You can apply up to 4 levels of grouping when using the API. -->
<!-- checking also into this: * You cannot group by a Paragraph-type field.-->

Para añadir una agrupación en la vista de cronología:

1. Cree una vista de cronología para un tipo de registro, tal y como se describe en el artículo [Administración de vistas de registros](/help/quicksilver/planning/views/manage-record-views.md).
1. Haga clic en **Agrupación** en la esquina superior derecha de la vista de cronología.

   ![Vista de línea de tiempo de IU de agrupación con campos vinculados](assets/grouping-ui-timeline-view-with-linked-fields.png)

1. Haga clic en uno de los campos sugeridos o haga clic en **Elija un campo diferente** y busque un campo diferente; a continuación, haga clic en él cuando se muestre en la lista.

   La agrupación se aplica automáticamente a la cronología y los registros se muestran dentro del cuadro de agrupación.
1. (Opcional) Haga clic en **Agregar condición** para agregar hasta tres campos para agrupar por.
1. (Opcional y condicional) Según el tipo de campo por el que haya seleccionado agrupar, seleccione una de las siguientes opciones de clasificación para ordenar las agrupaciones en orden ascendente o descendente:

   * **A -> Z** o **Z -> A** para campos de Select, campos de texto, campos de párrafo, registros u objetos conectados, campos de personas
   * **0 -> 9** o **9 -> 0** para los campos Número, Moneda o Porcentaje.
   * **más antiguo -> más reciente** o **más reciente -> más antiguo** para los campos de fecha

   Las agrupaciones de la vista de cronología se ordenan según corresponda. Los registros dentro de las agrupaciones se ordenan en el orden de **fecha de inicio**, que es la ordenación predeterminada.

1. (Opcional) Repita los pasos anteriores para añadir hasta 3 agrupaciones.

   El número de campos seleccionados para la agrupación se muestra junto al icono de Agrupación.

   ![Agrupación aplicada en la vista de cronología](assets/grouping-applied-in-timeline-view.png)

1. En el cuadro **Agrupar registros por**, arrastre y suelte las agrupaciones en el orden correcto.

1. En el área **Diseño** del cuadro **Agrupar registros por**, seleccione una de las siguientes opciones:

   * **Apiladas**: las agrupaciones se muestran sin una columna izquierda inmovilizada y se ajustan al ancho de las escalas de tiempo de sus elementos.

     ![Agrupación apilada en la vista de escala de tiempo](assets/stacked-grouping-in-timeline-view.png)
   * **Carretera de la piscina**: las agrupaciones se muestran con un panel izquierdo congelado que enumera los elementos agrupados y las agrupaciones se ajustan a la anchura de la vista de escala de tiempo.

     ![Agrupación de calles en la vista de cronología](assets/swimlane-grouping-in-timeline-view.png)

   Las agrupaciones se aplican inmediatamente.

   <!--
    <div class="preview">
    *** Not sure which one will be released: 
    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Continue to scroll to upload all records. 

    OR

    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Click **Load more** to load all records. 
    </div>
    -->
1. (Opcional) Haga clic en el icono **Agrupación** ![Icono de agrupación](assets/grouping-icon.png) en la barra de herramientas para abrir el cuadro **Agrupar registros por** y, a continuación, haga clic en **Expandir todo** para expandir todas las agrupaciones o **Contraer todo** para contraer todas las agrupaciones y contraer manualmente solo las que necesite.
1. (Opcional y condicional) En la pantalla de carril de baño, arrastre y suelte el separador del panel izquierdo para ajustar su anchura. La anchura del panel de cada usuario se guarda entre sesiones, con una anchura predeterminada para los usuarios nuevos.
1. (Opcional) Para nombres de agrupación largos, pase el ratón sobre la línea de una agrupación para ver su nombre completo en la información sobre herramientas.

1. (Opcional) Dentro del cuadro **Agrupar registros por**, haga clic en el icono **x** a la derecha de un campo seleccionado para la agrupación para quitar la agrupación

   O

   Haga clic en **Borrar todo** para quitar todos los campos.

1. Haga clic fuera del cuadro **Agrupar registros por** para cerrarlo.
1. (Opcional) Arrastre y suelte elementos en la vista de cronología para ajustar sus fechas.

   >[!TIP]
   >
   >Cuando arrastra y suelta registros de una agrupación a otra, los campos seleccionados en la agrupación actualizan automáticamente los valores de los registros movidos.
1. (Opcional) Haga clic en **Configuración** y, a continuación, en **Color** para añadir agrupaciones con códigos de color. Para obtener más información, consulte la sección [Editar la configuración de la vista de cronología](#edit-the-timeline-view-settings) en este artículo.

1. <span class="preview">(Opcional) Desde la disposición **Carretera de baño** o **Apilada**, coja una agrupación en la vista de cronología y suéltela en otra posición.</span>

   <span class="preview">Esto cambia el orden de agrupación y cambia la ordenación de la agrupación a **Personalizado**. Para obtener más información, consulte la sección [Agregar ordenación](#add-sort) en este artículo.</span>

### Agregar orden

Puede ordenar registros y agrupaciones en la vista de escala de tiempo.

Tenga en cuenta lo siguiente cuando trabaje con la ordenación de registros en la vista de cronología:

* Puede aplicar la ordenación en las vistas Tabla y Cronología. La ordenación de la vista de tabla es independiente de la vista de escala de tiempo del mismo tipo de registro.
* Puede aplicar 10 condiciones de ordenación para los registros y tantas condiciones de ordenación como agrupaciones tenga en la vista de escala de tiempo (puede tener hasta 3 condiciones de agrupación en la vista de escala de tiempo).

* Las ordenaciones son únicas para la vista que seleccione. Dos vistas de escala de tiempo del mismo tipo de registro pueden tener diferentes ordenamientos aplicados. Dos usuarios que ven la misma vista de cronología ven el mismo orden que se aplica actualmente.
* No puede asignar un nombre a la ordenación que genere para una vista de escala de tiempo.
* Al quitar la ordenación, se quita de cualquier usuario que tenga acceso al mismo tipo de registro que usted y que muestre la misma vista que usted.

* Puede ordenar por campos de registro conectados o campos de búsqueda.

Para agregar un orden en la vista de cronología:

1. Cree una vista de cronología para un tipo de registro, tal y como se describe en el artículo [Administración de vistas de registros](/help/quicksilver/planning/views/manage-record-views.md).
1. Haga clic en **Ordenar** en la barra de herramientas de la vista.

   Se abrirá el cuadro de orden.

   ![Ordenar en la cronología con orden de agrupación](assets/sort-in-timeline.png)
1. En el menú desplegable, seleccione **Ordenar registros** y, a continuación, haga clic en un campo enumerado en la lista **Comenzar con un campo sugerido** o haga clic en **Elegir un campo diferente**; a continuación, busque un campo y haga clic en él cuando se muestre en la lista.
1. Select indica la dirección en la que desea aplicar la ordenación de registros (alfabético, descendente inverso, etc.).

   Por ejemplo, la ordenación de un campo de texto podría ser A -> Z o Z -> A.

   >[!TIP]
   >
   ><span class="preview">Si la vista de escala de tiempo tiene agrupaciones y ha cambiado manualmente el orden de las agrupaciones, la dirección de la clasificación se mostrará como **Personalizada**. </span>

   La dirección en la que se aplica un orden depende del formato del campo seleccionado.
1. (Opcional) Haga clic en **Agregar condición** para agregar un máximo de 10 condiciones.
1. (Opcional) Haga clic en **Borrar todo** para quitar todas las condiciones.
1. En el menú desplegable de la esquina superior izquierda del cuadro de ordenación, seleccione **Ordenar agrupaciones**.

   >[!TIP]
   >
   >Si no hay agrupaciones aplicadas a la vista de escala de tiempo, la opción **Ordenar agrupaciones** no está disponible.
1. (Opcional) Select indica la dirección en la que desea aplicar la ordenación de agrupación (alfabético, descendente inverso, etc.). La dirección en la que se aplica un orden depende del formato del campo seleccionado.
1. (Condicional) Haga clic en **Restablecer todo** para restablecer la dirección de ordenación si la modificó a partir del valor predeterminado.
1. Para reordenar el orden de los campos, haga clic en **Agrupación** en la barra de herramientas y reordene las agrupaciones. El orden de los campos de ordenación también cambia.
1. (Opcional) Para quitar la ordenación de grupos, quite los grupos de la vista de escala de tiempo.

   La ordenación se aplica inmediatamente.
1. Haga clic en cualquier lugar de la página para cerrar el cuadro de ordenación.

### Editar la configuración de la vista de cronología {#edit-the-timeline-view-settings}

Actualice la configuración de la vista de cronología para indicar qué información se muestra en la sección de cronología de la vista y cómo se muestra.

1. Cree una vista de cronología para un tipo de registro, tal y como se describe en el artículo [Administración de vistas de registros](/help/quicksilver/planning/views/manage-record-views.md).
1. Haga clic en **Configuración**.
1. Haga clic en **Fecha y hora** en el panel izquierdo, luego seleccione una **Fecha de inicio** y una **Fecha de finalización** para mostrar en la cronología. Puede elegir las fechas de inicio y finalización predeterminadas, o bien puede elegir cualquier campo de fecha disponible.

   Las barras que representan los registros comienzan en la fecha que se indica para la Fecha de inicio y finalizan en la fecha correspondiente a la Fecha de finalización.

   >[!NOTE]
   >
   >* Los registros que no tienen valores para las fechas de inicio o finalización o que tienen una fecha de inicio posterior a la fecha de finalización no se muestran en la vista de cronología.
   >
   >* Si muestra registros adicionales mediante la opción Desglose, las fechas de inicio y finalización son las del registro principal. No puede elegir fechas de inicio y finalización para los registros conectados en esta área.

1. (Condicional y opcional) Si es administrador de Workfront, haga clic en **Ir a la instalación** en el cuadro **Usar trimestres personalizados** para ir al área de instalación y configurar trimestres personalizados. Después de configurar trimestres personalizados, puede mostrarlos en la vista de cronología en lugar de en los trimestres clásicos. Si no es administrador de Workfront, puede solicitar que un administrador habilite los trimestres personalizados para su organización.

   Para obtener más información, consulte [Habilitar trimestres y semanas personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

   ![Usar advertencia de trimestres personalizados dentro de la configuración de vista de cronología](assets/use-custom-quarters-warning-inside-timelive-view-settings.png)

   >[!TIP]
   >
   >El botón Ir a la configuración solo aparece para el administrador de Workfront.

1. Haga clic en **Estilo de barra** en el panel izquierdo para indicar qué información desea mostrar en las barras de registro.

   Puede definir el estilo de barra del registro principal, así como para los registros conectados, al utilizar la opción Desglose en la vista Estándar.

   El campo principal (o título) del registro, tal como se define en la vista de tabla del registro, está seleccionado de forma predeterminada.
   <!--adjust this when the primary field is released??-->

1. (Opcional y condicional) Si agregó miniaturas a los registros, seleccione la opción **Miniatura** para mostrar la imagen asociada a los registros en su barra de registros.

   >[!NOTE]
   >
   >    Primero debe añadir miniaturas en la vista de tabla para poder mostrarlas en la vista de cronología. Para obtener más información, consulte [Añadir una miniatura a un registro](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

1. Haga clic en **Agregar campo**, luego haga clic dentro del cuadro **Buscar campos** y luego haga clic en el campo que desee agregar.

   >[!TIP]
   >
   >   * Debe crear los campos antes de poder añadirlos a las barras de registro.
   > 
   >   * Debe tener al menos un campo seleccionado. **Nombre** está seleccionado de manera predeterminada.
   >
   >   * Se pueden añadir hasta cinco campos.

   A la derecha aparece una vista previa del aspecto que tendrán las barras en la línea de tiempo.

   ![Registrar configuración de escala de tiempo del panel de detalles con vista previa](assets/record-details-panel-timeline-settings-with-preview.png)

1. (Opcional y condicional) Si muestra la cronología en el modo Estándar, seleccione la configuración **Detalles de la barra de truncado**. Al seleccionarla, la información de las barras de registros se trunca y sólo se muestra completamente al pasar el ratón por encima de las barras. Esta configuración no está seleccionada de forma predeterminada y la información de registro se muestra completamente en las barras.

   ![Se ha resaltado la configuración de truncado en el cuadro de configuración de la cronología](assets/truncate-setting-enabled-on-timeline-settings-highlighted.png)

   >[!TIP]
   >
   >La configuración Truncar detalles de la barra no está disponible cuando se muestra la vista de línea de tiempo en el modo Compacto.
   >

1. Haga clic en **Color** en el panel izquierdo para personalizar los colores de los registros y agrupaciones en la cronología.

   ![Vista de la cronología de la ficha de color](assets/color-tab-timeline-view.png)

   Puede definir el color del registro principal y de los registros conectados al utilizar la opción Desglose en la vista Estándar.

1. (Condicional y opcional) Si ha añadido una agrupación a la vista de cronología, seleccione una de las siguientes opciones para establecer un color para la agrupación en la sección **Establecer color de agrupación**:

   * **Predeterminado (gris)**: el color de las agrupaciones está establecido en gris. Es la opción predeterminada.
   * **Valores de campo**: el color de las agrupaciones coincide con el color del campo por el que se agrupa.

   >[!NOTE]
   >
   >* Puede hacer coincidir el color solo con los campos con opciones codificadas por colores. Por ejemplo, puede hacer coincidir el color con campos de Estado, o campos con opciones asociadas a colores.
   >    
   >* Puede hacer coincidir el color con los registros conectados, pero no con sus campos de búsqueda.


   Si agrupa por campos sin opciones codificadas por colores, el color de agrupación permanece gris.

   >[!TIP]
   >
   >Si no ha añadido agrupaciones a la vista de línea de tiempo, esta sección no aparece.

1. En la sección **Establecer color de registro**, seleccione entre las siguientes opciones para establecer un color para los registros:

   * **Tipo de registro**: el color de los registros coincide con el color del tipo de registro seleccionado. Esta es la opción predeterminada.
   * **Valores de campo**: el color de los registros coincide con el color de un campo que especifique. Continúe con el paso 10. <!--ensure this stays accurate-->
   * **Registro**: El color coincide con los colores de los registros.
   * **Agrupación**: el color de los registros coincide con el color indicado para las agrupaciones. Esta opción aparece atenuada cuando no se han aplicado agrupaciones a la vista de cronología.

1. (Condicional) Si ha seleccionado **Valores de campo** para los colores de registro, seleccione un campo en el menú desplegable **Hacer coincidir el color del registro con**.

   ![Menú desplegable de selector de campo en la vista de cronología](assets/field-selector-drop-down-menu-timeline-view.png)

   En el menú desplegable solo se muestran los campos con opciones codificadas por colores.

   Por ejemplo, los campos de selección múltiple o de selección única pueden tener opciones codificadas por colores.

   Si no tiene ningún campo con opciones codificadas por colores para el tipo de registro seleccionado, esta opción aparece atenuada.

1. (Opcional) Si está usando la opción **Desglose**, repita los pasos que comienzan con el paso 4 para cada registro conectado que se muestre en la cronología.

1. <span class="preview">Haz clic en **Vacaciones y eventos**. Si el administrador de Workfront agregó calendarios de vacaciones y eventos al sistema, seleccione los calendarios que desee ver en la cronología.</span>

1. <span class="preview">Elija entre lo siguiente:</span>

   * <span class="preview">Select **Eventos personalizados** para ver eventos</span>
   * <span class="preview">Select usa un calendario en **Vacaciones** para ver las vacaciones de ese país</span>

   <span class="preview">Ambas opciones están seleccionadas de forma predeterminada, si están disponibles.</span>

1. <span class="preview">(Condicional y opcional) Si es administrador del sistema, haga clic en una de las siguientes opciones para ir al área Configuración y configurar eventos o calendarios de vacaciones:</span>

   * <span class="preview">**Editar calendarios de eventos**</span>
   * <span class="preview">**Editar calendarios de vacaciones**</span>

   Para obtener más información, vea [Configurar trimestres personalizados para Adobe Workfront Planning](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

1. Haga clic en **Guardar**.

   Los registros se muestran en la vista de cronología con las especificaciones seleccionadas.

### Desglose de registros conectados en la vista de cronología

Puede mostrar los registros conectados en la vista de escala de tiempo de un registro mediante la función Desglose. El desglose de registros por sus conexiones le permite ver las cronologías de otros registros conectados y comprender cómo pueden afectar al rendimiento y a los plazos de los registros.

#### Consideraciones al utilizar la función Desglose

Tenga en cuenta lo siguiente al desglosar la cronología de los registros según los tipos de registros conectados:

* Puede mostrar registros u objetos conectados debajo de los registros del tipo de registro seleccionado en la vista de escala de tiempo.
* Puede mostrar los registros conectados en la vista de la cronología únicamente cuando vea los registros en modo Estándar. No se puede utilizar la opción Desglose en el modo Compacto de la vista de línea de tiempo.
* Puede mostrar lo siguiente en la vista de cronología mediante la función Desglose:
  * Registros de Workfront Planning conectados al tipo de registro seleccionado.
  * Tipos de objeto Workfront o Experience Manager conectados al tipo de registro seleccionado.
  * Registros u objetos de Workfront Planning de otras aplicaciones conectadas a registros conectados al tipo de registro seleccionado.

    Por ejemplo, puede conectar campañas a portafolios. Además, puede conectar otro tipo de registro, productos, con proyectos, así como con campañas. Cuando genere la vista de la cronología de la campaña, puede desglosar las campañas por portafolios, productos y proyectos.

* No se pueden mostrar tipos de objetos que sólo están conectados a objetos de Workfront en Workfront, pero que no están conectados a un tipo de registro de Workfront Planning. Sólo se pueden mostrar los tipos de objetos o registros conectados en Workfront Planning.

  Por ejemplo, las tareas están conectadas a proyectos en Workfront. Con la función Desglose, puede mostrar los proyectos que están conectados a campañas en Planning, pero no las tareas conectadas a proyectos en Workfront.

  Si desea mostrar tanto los portafolios como los proyectos en la vista de escala de tiempo de un tipo de registro de Workfront Planning, tanto los portafolios como los proyectos deben estar conectados al registro de Planning o a un registro conectado al registro de Planning cuya vista de escala de tiempo esté administrando.
* No se pueden mostrar marcas de Adobe GenStudio conectadas a tipos de registros de Planning.
Para obtener más información, consulte [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).
* Solo puede mostrar tipos de registro asociados con al menos dos campos de fecha.
* Los campos de fecha para los tipos de registro que desea mostrar en la vista de escala de tiempo deben estar visibles en la vista de tabla del tipo de registro seleccionado, como campos de búsqueda.
* Las fechas de inicio y finalización de los tipos de registro que desea mostrar en la vista de escala de tiempo deben estar en orden cronológico. Por ejemplo, si un registro tiene una fecha de inicio del 31 de enero y una fecha de finalización del 1 de enero, no se muestra en la vista de escala de tiempo. Para obtener más información, consulte la sección [Administrar una vista de escala de tiempo](#manage-a-timeline-view) en este artículo.
* Hay un límite de 5 tipos de registros que puede incluir en el desglose de un registro.

#### Desglose de registros conectados

1. Cree una vista de cronología para un tipo de registro, tal y como se describe en el artículo [Administración de vistas de registros](/help/quicksilver/planning/views/manage-record-views.md).
1. En los modos **Estándar** o **Compacto**, haga clic en **Desglose** en la esquina superior derecha de la vista de la escala de tiempo.
1. Expanda el cuadro **Select a tipo de registro vinculado** y seleccione un tipo de registro conectado. <!--add a new screen shot - submitted a bug to remove the "the"-->

   ![Selector de desglose y botón en la vista de cronología](assets/breakdown-picker-and-button-on-timeline.png)

   >[!TIP]
   >
   >    Si no tiene ningún registro conectado, o si los registros conectados no tienen al menos dos campos de fecha, la casilla **Select a linked record type** no está disponible.

1. Elija **fecha de inicio** y **campo de fecha de finalización**.

   >[!TIP]
   >
   >    Las fechas de inicio y finalización deben ser secuenciales. Si la fecha de finalización es anterior a la fecha de inicio, no se mostrará ningún registro en la cronología.

   Si están conectados con otros registros, aparecerá una flecha hacia la derecha en la barra del registro seleccionado de la escala de tiempo.
1. Haga clic en la flecha que señala a la derecha para expandir un tipo de registro y mostrar sus conexiones. <!--update screen shot at production-->

   ![Campañas desglosadas por programas en la vista de escala de tiempo](assets/campaigns-broken-down-by-programs-in-timeline-highlighted.png)

   >[!IMPORTANT]
   >
   >    Cuando se muestran varios registros conectados en el desglose, no están en orden jerárquico.
   >
   >Por ejemplo, si está viendo la cronología de las campañas y agrega Productos y, a continuación, Programas al desglose, los Programas no necesariamente están conectados primero a los Productos.
   >
   >Tanto los productos como los programas deben estar conectados a las campañas para que se muestren como opciones en la opción de desglose y puede agregarlos al desglose en cualquier orden.

1. (Condicional) Si está viendo la escala de tiempo en el modo Compacto, haga clic en **Cambiar vista**. El desglose no es visible en el modo **Compacto**.

   >[!TIP]
   >
   >Select **No volver a mostrar esto** en **Cambiar a la vista estándar?** antes de cambiar de vista.
   >
   >Esta preferencia solo se recuerda en el navegador actual. Si cambia de explorador o de equipo, tendrá que volver a seleccionar esta preferencia.
   >
   >No puede volver al modo Compacto después de cambiar la vista a Estándar y mostrar los registros conectados en la vista.
1. (Opcional) Repita los pasos anteriores para agregar más registros conectados.



