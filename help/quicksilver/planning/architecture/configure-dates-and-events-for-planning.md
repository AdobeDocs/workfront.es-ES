---
title: Configuración de trimestres personalizados para Adobe Workfront Planning
description: Puede configurar trimestres, semanas, eventos y festivos personalizados en un calendario de nivel de sistema para que esté disponible en la vista de cronología de Planning.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1495'
ht-degree: 10%
---
<!--add to TOC-->
<!--add to miniTOC-->

# Configuración de trimestres personalizados para Adobe Workfront Planning

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


Como administrador de Workfront, puede crear un calendario de eventos personalizado para Adobe Workfront Planning a medida que configura los trimestres personalizados para su organización.

Según los productos que haya adquirido su compañía, puede configurar el siguiente número de trimestres en el área Configuración de Workfront:

* Los clientes que solo hayan comprado Workfront pueden configurar hasta ocho trimestres personalizados para su sistema Adobe Workfront.

* Los clientes que hayan adquirido Workfront y Workfront Planning, pueden configurar hasta 100 trimestres para su sistema Workfront, que también están disponibles en Planning.

* Los clientes que compraron Workfront y Workfront Planning, pueden configurar semanas personalizadas para cada trimestre personalizado. Las semanas personalizadas están visibles en las vistas Cronología de planificación.

Puede incluir lo siguiente en el calendario de eventos personalizados:

* Trimestres y semanas personalizados
* <span class="preview">Días festivos regionales que pertenecen a su ubicación</span>
* <span class="preview">Eventos personalizados</span>

Una vez configurados estos eventos, todos los miembros de la organización los verán en la vista de cronología si está activada en el área de Configuración de la vista.

Para obtener más información, consulte [administrar la vista de cronología](/help/quicksilver/planning/views/manage-the-timeline-view.md).

Esta funcionalidad también está disponible en Coworker para Workfront y otras herramientas de MCP.

>[!IMPORTANT]
>
>En este artículo se describe cómo puede configurar trimestres, semanas, fechas y eventos personalizados cuando su empresa adquirió un paquete de Workfront Planning además de un paquete de flujo de trabajo. La funcionalidad que se describe aquí no está disponible en Workfront cuando se adquiere como paquete independiente sin un paquete de Planning.
>
>Para obtener información sobre cómo configurar trimestres personalizados para Workfront Planning cuando su organización no ha adquirido un paquete de Planning, consulte [Habilitar trimestres personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] paquete</td> 
   <td><p>Cualquiera</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] paquete</td> 
   <td><p>Cualquier paquete de Planning además de un paquete de Workfront o cualquier paquete de Planning cuando se compra como producto independiente</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] licencia</td> 
   <td><p>[!UICONTROL Workflow Standard], si se compró un paquete de flujo de trabajo</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] licencia</td> 
   <td><p>[!UICONTROL Planning Standard]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>Configuraciones de nivel de acceso</td> 
   <td>[!UICONTROL System Administrator]</td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Configuración de trimestres, fechas y eventos personalizados para Workfront Planning

<!--title might change at production??-->

En función del entorno al que acceda, la configuración de trimestres, fechas y eventos personalizados difiere.

### Configurar trimestres personalizados para Workfront Planning en el entorno de producción

{{step-1-to-setup}}

1. Haga clic en **[!UICONTROL Trimestres personalizados]**.

1. Select **[!UICONTROL Habilitar trimestres personalizados]**.

1. Escriba un nombre para el trimestre personalizado. Por ejemplo, &quot;Primer trimestre fiscal de 2021&quot;.
1. Seleccione las fechas de inicio y finalización del trimestre personalizado.

1. (Opcional) Select **Inicia una nueva opción de secuencia de semanas personalizada**.

   Cuando se selecciona esta opción, el inicio del trimestre personalizado se establece como el inicio de la primera semana personalizada del trimestre en la vista de línea de tiempo de Planning.
1. (Opcional) En el área **Formato de etiqueta de semana personalizado**, elija el **Formato** para las etiquetas de semana personalizadas. Elija entre las siguientes opciones:

   * **W1, W2, W3 ...** . Este es el formato predeterminado.
   * **FW1, FW2, FW3...**
   * **Semana1, Semana 2, Semana 3, ...**
   * **Personalizada**

1. (Condicional) Si seleccionó **Personalizado** para el campo **Formato**, escriba una **Etiqueta personalizada** para identificar las semanas personalizadas.

   Las semanas personalizadas se muestran en las vistas de cronología de Planning.

   >[!TIP]
   >
   >Al agregar una etiqueta personalizada, puede escribir hasta 100 caracteres.
   >
   >Puede indicar el nombre de la primera semana, y las semanas siguientes utilizarán la misma etiqueta seguida de un número secuencial.
   >
   >Por ejemplo, una **etiqueta personalizada** de &quot;semana fiscal&quot; agregará las etiquetas de &quot;semana fiscal 1, semana fiscal 2, semana fiscal 3...&quot; al resto de las semanas de la secuencia.

1. (Opcional) Haga clic en **[!UICONTROL Add Custom Quarter]** para añadir trimestres personalizados adicionales al sistema.

1. (Opcional y condicional) Para ver trimestres y semanas personalizados en Workfront Planning, vaya a una página de tipo de registro y abra una vista de cronología. La vista muestra los nuevos trimestres y semanas personalizados.

   >[!TIP]
   >
   >Si acaba de configurarlos, es posible que tenga que actualizar la página.


   Para obtener más información, consulte [administrar la vista de cronología](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   >[!IMPORTANT]
   >
   > No puede guardar los trimestres personalizados si hay espacios o superposiciones entre los trimestres.
   >![Trimestres personalizados con advertencia de superposición](assets/custom-quarters-with-overlap-warning-red-outline.png)

   <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. (Opcional) Vaya a una página de tipo de registro y abra una vista de cronología. La vista muestra los nuevos trimestres personalizados.

   Para obtener más información, consulte [administrar la vista de cronología](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Para obtener información sobre cómo ver trimestres personalizados en Workfront, consulte [Habilitar trimestres personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

<div class="preview">

### Configurar trimestres personalizados para Workfront Planning en el entorno de vista previa

Además de trimestres y semanas personalizados, puede agregar eventos y días festivos personalizados a la vista de cronología de Planning.

{{step-1-to-setup}}

1. Haga clic en **[!UICONTROL Fechas y eventos]**.
1. Haga clic en una de las siguientes opciones y siga los pasos de las secciones siguientes:

   * [Trimestres personalizados](#configure-custom-quarters)
   * [Festividades regionales](#configure-regional-holidays)
   * [Eventos personalizados](#configure-custom-events)

#### Configuración de trimestres personalizados

1. Empiece a configurar **Fechas y eventos** como se ha descrito anteriormente y, a continuación, haga clic en **Trimestres personalizados**.

   ![Trimestres personalizados para Planning](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. Escriba un nombre para el trimestre personalizado. Por ejemplo, &quot;Primer trimestre fiscal de 2021&quot;.
1. Seleccione las fechas de inicio y finalización del trimestre personalizado.

1. (Opcional) Select **Inicia una nueva opción de secuencia de semanas personalizada**.

   Cuando se selecciona esta opción, el inicio del trimestre personalizado se establece como el inicio de la primera semana personalizada del trimestre en la vista de línea de tiempo de Planning.
1. (Opcional) En el área **Formato de etiqueta de semana personalizado**, elija el **Formato** para las etiquetas de semana personalizadas. Elija entre las siguientes opciones:

   * **W1, W2, W3 ...** . Este es el formato predeterminado.
   * **FW1, FW2, FW3...**
   * **Semana1, Semana 2, Semana 3, ...**
   * **Personalizada**

1. (Condicional) Si seleccionó **Personalizado** para el campo **Formato**, escriba una **Etiqueta personalizada** para identificar las semanas personalizadas.

   Las semanas personalizadas se muestran en las vistas de cronología de Planning.

   >[!TIP]
   >
   >Al agregar una etiqueta personalizada, puede escribir hasta 100 caracteres.
   >
   >Puede indicar el nombre de la primera semana, y las semanas siguientes utilizarán la misma etiqueta seguida de un número secuencial.
   >
   >Por ejemplo, una **etiqueta personalizada** de &quot;semana fiscal&quot; agregará las etiquetas de &quot;semana fiscal 1, semana fiscal 2, semana fiscal 3...&quot; al resto de las semanas de la secuencia.

1. (Opcional) Haga clic en **[!UICONTROL Add Custom Quarter]** para añadir trimestres personalizados adicionales al sistema.

   >[!IMPORTANT]
   >
   > Si su compañía compró [!DNL Workfront Planning], no puede guardar los trimestres personalizados si hay espacios o superposiciones entre los trimestres.
   >![Trimestres personalizados con advertencia de superposición](assets/custom-quarters-with-overlap-warning-red-outline.png)
   >Solo se permiten espacios y superposiciones entre los trimestres para [!DNL Workfront] clientes.

1. (Opcional y condicional) Para ver trimestres y semanas personalizados en Workfront Planning, vaya a una página de tipo de registro y abra una vista de cronología. La vista muestra los nuevos trimestres y semanas personalizados.

   Para obtener más información, consulte [administrar la vista de cronología](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Para obtener información sobre cómo ver trimestres personalizados en Workfront, consulte [Habilitar trimestres personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


#### Configurar festivos regionales

1. Empiece a configurar **Fechas y eventos** como se ha descrito anteriormente y, a continuación, haga clic en **Festivos regionales**.

   ![Vacaciones regionales en la instalación](assets/regional-holidays-in-setup.png)

1. Empiece a escribir el nombre de un país en el cuadro de búsqueda **Calendarios no seleccionados** y, a continuación, haga clic en el icono + para agregarlo a la lista **Calendarios seleccionados**, o bien seleccione los días no laborables o festividades individuales para agregarlo al calendario.

   En la vista previa del calendario que aparece a la derecha, puede ver los días festivos asociados con ese calendario o días festivos que ha elegido.

   Workfront configura los calendarios disponibles y no se pueden editar.
1. (Opcional) Expanda uno de los calendarios seleccionados y anule la selección de los festivos que no desee incluir.

   El calendario se guarda automáticamente.

1. Vaya a **Menú principal** > **Planificación** > un espacio de trabajo > un tipo de registro > una vista de cronología para ver la sección **Vacaciones y eventos** en la parte superior de la vista de cronología. Debe seleccionar mostrar esta sección en **Configuración** de su vista.

   Para obtener más información, consulte [administrar la vista de cronología](/help/quicksilver/planning/views/manage-the-timeline-view.md).

#### Configuración de eventos personalizados

1. Empiece a configurar **Fechas y eventos** como se ha descrito anteriormente y, a continuación, haga clic en **Eventos personalizados**.

   ![Eventos personalizados en la instalación](assets/custom-events-in-setup.png)

1. Realice una de las siguientes acciones:

   * Empiece a escribir el nombre de un evento en el calendario predeterminado **Eventos personalizados** y agregue **Fecha de inicio** y **Fecha de finalización**.

     >[!TIP]
     >
     >El calendario de eventos personalizados está disponible de forma predeterminada, pero un administrador puede cambiarle el nombre.
   * En el **menú desplegable**, seleccione otro calendario o haga clic en **Nuevo calendario de eventos** para crear uno. Agregue un **Nombre** y, a continuación, haga clic en **Crear**.
   * Haga clic en **Cargar archivo** para agregar un archivo CSV, Excel o iCalendar (.ics) que contenga los eventos.
   * Haga doble clic en un día del calendario para abrir el cuadro **Nuevo evento** y agregar un evento personalizado, elija un **Nombre**, un **Calendario de eventos**, un **Color**, una **Fecha de inicio** y una **Fecha de finalización** para guardarlo.

   En la vista previa del calendario a la derecha, verá los eventos del calendario seleccionado.

   El calendario se guarda automáticamente.
1. (Opcional) Para quitar un evento del calendario, pase el ratón sobre el nombre del evento en la lista que hay a la izquierda del calendario y luego haga clic en **Más** > **Eliminar**. El evento se elimina inmediatamente del calendario y no se puede recuperar.

1. Vaya a **Menú principal** > **Planificación** > un espacio de trabajo > un tipo de registro > una vista de cronología para ver la sección **Vacaciones y eventos** en la parte superior de la vista de cronología. Debe seleccionar mostrar esta sección en **Configuración** de su vista.

   Para obtener más información, consulte [Administrar la vista de cronología](/help/quicksilver/planning/views/manage-the-timeline-view.md).

</div>
