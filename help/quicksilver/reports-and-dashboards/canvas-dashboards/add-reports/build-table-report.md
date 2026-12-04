---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Generar un informe de tabla en un panel de control del lienzo
description: Puede agregar un informe de tabla a un panel de lienzo para visualizar los datos en formato de tabla.
author: Courtney
feature: Reports and Dashboards
exl-id: a7aa8614-6e80-4fc1-88ff-d952d87ddcbc
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/Xcq8aeqqH-JPYtfmbcf1gld93O6N93O9j0wqohss7oQ
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 94d3b68729b0fec6c53a30a478a9177f5f813a3e
workflow-type: tm+mt
source-wordcount: '1290'
ht-degree: 11%
---
# Generar un informe de tabla en un panel de control del lienzo

{{highlighted-preview}}

>[!IMPORTANT]
>
>Actualmente, la función Paneles de lienzo solo está disponible para los usuarios que participan en la fase beta. Es posible que algunas partes de la función no estén completas o que no funcionen según lo previsto durante esta fase. Envíe cualquier comentario sobre su experiencia siguiendo las instrucciones de la sección [Proporcionar comentarios](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) del artículo Información general sobre la versión beta de los paneles de lienzo.<br>
>Si tiene comentarios acerca de un posible error o problema técnico, envíe un ticket al equipo de asistencia de Workfront. Para obtener más información, consulte [Póngase en contacto con Atención al cliente](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


Puede agregar un informe de tabla a un panel de lienzo para visualizar los datos en formato de tabla.

![Ejemplo de informe de tabla](assets/table-example-main.png)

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
   <td> 
<p>Cualquiera </p> 
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Licencia de Adobe Workfront</p></td> 
   <td> 
<p>Estándar </p> 
<p>Plan</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configuraciones de nivel de acceso</p></td> 
   <td><p>Editar el acceso a Informes, Paneles de control y Calendarios</p>
  </td> 
  </tr>  
</tbody> 
</table>

Para obtener más información sobre esta tabla, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
+++

## Requisitos previos

Debe crear un tablero para poder crear un informe de tabla. Para obtener más información, consulte [Crear un panel de lienzo](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).


## Generar un informe de tabla en un panel de control del lienzo

Hay muchas opciones de configuración disponibles para crear un informe de tabla. En esta sección, le guiaremos a través del proceso general de creación de uno.

{{step1-to-dashboards}}

1. En el panel izquierdo, haga clic en **Paneles de lienzo** y, a continuación, haga clic en el nombre del panel al que desee agregar el informe.

1. Haga clic en **Agregar informe** en la esquina superior derecha de la página.

1. En el cuadro **Agregar informe**, seleccione **Crear informe**.

1. En el lado izquierdo, seleccione **Tabla**.

1. En la esquina superior derecha, haga clic en **Crear informe**.

1. (Opcional) Siga los pasos a continuación para configurar la sección **Detalles**:

   1. Escriba un informe **Nombre**.

   1. Escriba un informe **Descripción**.

   1. (Opcional) En el campo **Ejecutar este informe con los derechos de acceso de**, empiece a escribir el nombre del usuario cuyos permisos desea que utilice el informe y, a continuación, seleccione el usuario cuando aparezca en la lista. Cuando configura un informe para que se ejecute como otro usuario, todos los visualizadores del tablero ven los mismos datos, independientemente de su propio nivel de acceso. Si no selecciona ningún usuario, cada usuario verá los datos en función de sus propios permisos.

      >[!IMPORTANT]
      >
      >Si el usuario seleccionado está desactivado o pierde el acceso a los espacios de trabajo o tipos de registro relevantes, el informe puede mostrar datos incompletos o no procesarse.

1. Siga los pasos a continuación para configurar la sección **Generar tabla**:

1. En el panel izquierdo, haga clic en el icono **Columnas de tabla** ![Icono de crear tabla](assets/drilldown-column.png).

   1. Agregar o quitar columnas:

      1. Haga clic en **Agregar columna** y, a continuación, seleccione el campo que desee mostrar como columna en la tabla. La columna aparece en la sección de vista previa de la derecha.
      1. Repita el paso anterior para cada columna que desee agregar.

   1. <span class="preview">Configurar opciones de ordenación predeterminadas:</span>

      1. <span class="preview">Para habilitar la ordenación de una columna, en la ficha **Columnas**, haga clic en el icono **Ordenar** ![Icono Ordenar](assets/add-sort-icon.png).</span>
      1. <span class="preview">Para establecer ascendente o descendente como predeterminado, haga clic en la ficha **Ordenar** cerca de la parte superior de la página y, a continuación, haga clic en el icono **Ascendente** ![Ascendente](assets/ascending-icon.png) o en el icono **Descendente** ![Descendente](assets/descending-icon.png) junto a la columna que desee. La vista previa de tabla se actualiza para reflejar el nuevo orden de clasificación.</span>
      1. <span class="preview">Para quitar la capacidad de ordenar por una columna, haga clic en la ficha **Ordenar** situada cerca de la parte superior de la página y, a continuación, haga clic en el **Eliminar** ![icono Ascendente](assets/delete.png) que aparece junto a la columna que desee. La vista previa de tabla se actualiza para reflejar el nuevo orden de clasificación.</span>

1. En el panel izquierdo, haga clic en el icono **Filtro** ![Icono de filtro](assets/filter-icon.png) y, a continuación, configure las condiciones que determinan qué datos se muestran.

   Para obtener más información, consulte [Filtrar un informe en un panel de lienzo](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

1. En el panel izquierdo, haga clic en el icono **Configuración de grupo** ![Icono de configuración de grupo](assets/drilldown-group-icon.png) y, a continuación, agregue agrupaciones para organizar las filas del informe.

   Para obtener más información, consulte [Agrupar datos de informe en un panel de lienzo](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Haga clic en **Guardar** para crear el informe y agregarlo al tablero.

## Generar un ejemplo de informe de tabla

En esta sección, explicaremos los pasos para crear un informe de tabla que muestre las aprobaciones de documentos pendientes.

Para obtener más información sobre ejemplos de informes de tabla, consulte [Crear un tablero de informes para revisión y aprobaciones](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-review-and-approval-dashboard.md).

{{step1-to-dashboards}}

1. En el panel izquierdo, haga clic en **Paneles de lienzo** y, a continuación, haga clic en el nombre del panel al que desee agregar el informe.

1. Haga clic en **Agregar informe** en la esquina superior derecha de la página.

1. En el cuadro **Agregar informe**, seleccione **Crear informe**.

1. En el lado izquierdo, seleccione **Tabla**.

1. En la esquina superior derecha, haga clic en **Crear informe**.

1. Siga los pasos a continuación para configurar la sección **Detalles**:

   1. Escriba _aprobaciones pendientes_ en el campo **Nombre**.
   1. Escriba una descripción en el campo **Descripción**. Este texto se muestra como información de objeto junto al nombre del gráfico.

1. Siga los pasos a continuación para configurar la sección **Generar tabla**:

   1. En el panel izquierdo, haga clic en el icono **Columnas de tabla** ![Icono de columnas de tabla](assets/drilldown-column.png).
   1. Haga clic en **Agregar columna**.
   1. Desplácese hacia abajo y seleccione **Aprobaciones de documentos** > **Estado**.
   1. Añada las siguientes columnas:

   <table>
    <tr>
    <td><strong>Nombre del proyecto</strong></td>
    <td>Versión del documento &gt; Documento &gt; Proyecto &gt; Nombre</td>
    </tr>
    <tr>
    <td><strong>Nombre de documento</strong></td>
    <td>Versión del documento &gt; Documento &gt; escriba <em>Nombre</em> en el cuadro de búsqueda.</td>
    </tr>
    <tr>
    <td><strong>Versión del documento</strong></td>
    <td>Versión del documento &gt; Documento &gt; Versión</td>
    </tr>
    <tr>
    <td><strong>Fecha límite</strong></td>
    <td>Aprobación de documento &gt; Fase de aprobación &gt; Plazo</td>
    </tr>
    <tr>
    <td><strong>Solicitado por</strong></td>
    <td>Aprobación de documento &gt; Fase de aprobación &gt; Participantes en la fase de aprobación* &gt; Solicitante &gt; escriba <em>Nombre</em> en el cuadro de búsqueda.</td>
    </tr>
    <tr>
    <td><strong>Fecha de solicitud</strong></td>
    <td>Aprobación de documento &gt; Fase de aprobación &gt; Participantes de fase de aprobación* &gt; Creado en</td>
    </tr>
    <tr>
    <td><strong>Aprobador</strong></td>
    <td>Aprobación de documento &gt; Fase de aprobación &gt; Participantes en la fase de aprobación* &gt; Usuario participante &gt; escriba <em>Nombre</em> en el cuadro de búsqueda.</td>
    </tr>
    </table>


   *Los participantes de la fase de aprobación se truncan a _fase de aprobación Pa.._


1. Siga los pasos a continuación para configurar la sección **Filter**:
   1. En el panel izquierdo, haga clic en el icono **Filtrar** ![icono de ficha de filtro](assets/filter-tab.png).
   1. Haga clic en **Editar filtro** y luego en **Agregar condición**.
   1. Haga clic en el filtro de condición vacío y luego haga clic en **Elegir un campo**.
   1. Select **Estado**.
   1. Cambie el operador a **Equal** y, a continuación, escriba _pending approval_ en el cuadro de texto.
      ![ejemplo de filtro de tabla de aprobación pendiente](assets/pending-approval-table-filter.png)
   1. (Opcional) Agregue filtros adicionales como se describe en la sección **Filtros opcionales** a continuación.
1. Haz clic en **Guardar** en la esquina superior derecha de la pantalla.

## Consideraciones al crear un informe de tabla

### Informes con datos financieros

Los usuarios con acceso de Vista o Edición en los datos financieros en su nivel de acceso seguirán viendo los datos financieros en las visualizaciones del Panel de lienzo, incluso si el permiso de Ver finanzas se elimina en el nivel de tarea o proyecto.

* Los usuarios sin derechos de datos financieros en el nivel de acceso no verán los datos financieros en los informes.
* Los usuarios que sí ven los datos financieros se limitan a registros para los que ya tienen permiso de visualización (proyectos, tareas, problemas, etc.). No verán los valores financieros de los registros a los que no pueden acceder.
* Los creadores de informes deben tener cuidado al incluir datos financieros en los paneles y tener en cuenta con quién los comparten para evitar el acceso no deseado.

Se trata de un límite conocido y tenemos previsto abordarlo en el futuro.

### Uso del selector de campos

La lista desplegable **Secciones** de la sección **Generar tabla** está diseñada para reducir las opciones de un selector de campo y facilitar la búsqueda de un objeto al crear un informe de tabla. Para empezar, debe seleccionar un objeto de entidad base.

* **Todas las secciones**: Todos los tipos de objetos en Workfront y Workfront Planning.
* **Objetos Workfront**: objetos Workfront nativos.
* **Tipos de registros de planificación**: tipos de registros personalizados definidos en Workfront Planning.

![Lista desplegable de secciones](assets/sections-dropdown.png)

Una vez seleccionado el objeto de entidad base, la lista desplegable **Secciones** se actualiza con las opciones de tipo de campo aplicables para elegir.

* **Todas las secciones**: campos nativos, campos personalizados y objetos relacionados.
* **Todos los campos**: campos nativos y personalizados (excluye relaciones).
* **Campos personalizados**: campos definidos por el cliente en un formulario personalizado o en un registro de Planning.
* **Campos de Workfront**: Solo campos nativos.
* **Relaciones**: Registros conectados.

![Selección de objetos de informe](assets/reportable-objects-selection.png)

### Referencia a objetos secundarios

Algunas relaciones principal-secundario están disponibles para columnas, filtros y agrupaciones. Para obtener más información, consulte [Referencia a objetos secundarios](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#referencing-children-objects) en [Referencia del filtro de informes para paneles de lienzo](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).

