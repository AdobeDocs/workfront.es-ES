---
product-area: reporting
navigation-topic: create-and-manage-reports
title: Filtrado de informes por intervalos de tiempo
description: Puede filtrar un informe por el periodo de tiempo de una fecha que exista en un objeto. Por ejemplo, puede filtrar un informe de horas para un intervalo de tiempo concreto de cuándo se ingresaron las horas.
author: Courtney
feature: Reports and Dashboards
exl-id: 7dea484c-d38e-4786-85d0-f4c106cfa46f
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/6D9KNoW0cNsODeSbO-Oqi99xcggMKdnKnfJDCZAfLjg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c6dd2ac5-f5bd-4e59-9101-25b156918623
    internal-label: Reports and dashboards
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ccfa144db57972aa6a43f169964ea3c792d782bc
workflow-type: tm+mt
source-wordcount: '956'
ht-degree: 67%
---
# Filtrado de informes por intervalos de tiempo

<!-- Audited: 4/2025 -->

Puede filtrar un informe por el periodo de tiempo de una fecha que exista en un objeto. Por ejemplo, puede filtrar un informe de horas para un intervalo de tiempo concreto de cuándo se ingresaron las horas.

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Paquete de Adobe Workfront</td> 
   <td> <p>Cualquiera</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licencia de Adobe Workfront</td> 
   <td> 
      <p>Estándar</p>
      <p>Plan</p>
   </td>
  </tr> 
  <tr> 
   <td role="rowheader">Configuraciones de nivel de acceso</td> 
   <td> <p>Acceso de Edición a informes, paneles de control y calendarios</p> <p>Acceso de edición a filtros, vistas y agrupaciones</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Permisos de objeto</td> 
   <td> <p>Permisos de administración para un informe</p></td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información sobre esta tabla, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

El informe debe crearse antes de poder filtrar sus resultados.

Para obtener más información sobre la creación de informes, consulte [Crear un informe](../../../reports-and-dashboards/reports/creating-and-managing-reports/create-report.md).

## Filtrado de informes por el periodo de tiempo de una fecha {#filter-a-report-by-the-timeframe-of-a-date}

{{step1-to-reports}}

1. En la esquina superior izquierda, haga clic en **Nuevo informe** y, a continuación, seleccione el tipo de informe que desea crear.

1. En la página **Nuevo informe**, seleccione la pestaña **Filtros**.

1. Haga clic en **Agregar una regla de filtro** y, a continuación, **Select un campo**.

1. En el cuadro de diálogo **Select a field**, seleccione **Hora** y después **Fecha de entrada**.
   ![Filtrado del informe de horas por intervalo de tiempo](assets/qs-filtering-hour-report-by-timeframe-350x357.png)

1. En la lista desplegable que aparece, seleccione una de las siguientes opciones:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Igual (con distinción de mayúsculas y minúsculas)</td> 
      <td>Después de seleccionar este modificador, especifique la fecha en la que se introdujeron las horas.</td> 
     </tr>

   <tr> 
      <td role="rowheader">No es igual a (con distinción de mayúsculas y minúsculas)</td> 
      <td>Después de seleccionar este modificador, especifique la fecha en la que se ingresaron las horas para excluir esta fecha del informe. El informe muestra las horas registradas en todas las fechas, excepto en la fecha especificada.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Menor que</td> 
      <td>Después de seleccionar este modificador, especifique una fecha antes de la cual se introdujeron las horas. El informe muestra las horas ingresadas antes de la fecha especificada, sin incluir la fecha especificada.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Menor o igual a</td> 
      <td>Después de seleccionar este modificador, especifique una fecha antes de la cual se introdujeron las horas. El informe muestra las horas introducidas antes de la fecha especificada, incluida la fecha especificada.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Mayor que</td> 
      <td>Después de seleccionar este modificador, especifique una fecha después de la cual se introdujeron las horas. El informe muestra las horas ingresadas después de la fecha especificada, sin incluir la fecha especificada.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Mayor o igual a</td> 
      <td> Después de seleccionar este modificador, especifique una fecha después de la cual se introdujeron las horas. El informe muestra las horas introducidas después de la fecha especificada, incluida la fecha especificada. </td> 
     </tr>

   <tr> 
      <td role="rowheader">Entre</td> 
      <td>Después de seleccionar este modificador, especifique un intervalo de fechas en el que introducir las horas. El informe muestra las horas introducidas entre las fechas especificadas.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Nulo</td> 
      <td>Seleccione este modificador para mostrar solo las horas en las que falta la fecha de entrada.</td> 
     </tr>

   <tr> 
      <td role="rowheader">No es nulo</td> 
      <td>Seleccione este modificador para mostrar solo las horas en las que la fecha de entrada tiene un valor.</td> 
     </tr>

   </tbody> 
   </table>

1. Haga clic en **Guardar + Cerrar**.

## Modificadores de periodo de tiempo integrados {#built-in-timeframe-modifiers}

Adobe Workfront tiene modificadores de periodo de tiempo integrados que se pueden utilizar sin definir una fecha específica. Estos modificadores están disponibles para cualquier campo de fecha de un filtro o para una solicitud de datos de cualquier informe.

Por ejemplo, si está generando un informe de horas y desea mostrar las horas ingresadas en un intervalo de tiempo específico, puede elegir entre las siguientes opciones de filtro de intervalo de tiempo integradas:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Hoy</td> 
   <td>Muestra las horas cuya fecha de entrada es hoy.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Esta semana</td> 
   <td>Muestra las horas en las que la fecha de entrada es una fecha de la semana actual, donde la semana comienza un domingo y termina un sábado.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Próxima semana</td> 
   <td>Muestra las horas en las que la fecha de entrada es una fecha de la semana siguiente a la semana actual, donde la semana comienza un domingo y termina un sábado. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Última semana</td> 
   <td>Muestra las horas en las que la fecha de entrada es una fecha de la semana anterior a la semana actual, en la que la semana comienza un domingo y termina un sábado. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Este mes</td> 
   <td>Muestra las horas en las que la fecha de entrada es una fecha del mes actual.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Próximo mes</td> 
   <td>Muestra las horas en las que la fecha de entrada es una fecha del mes siguiente al mes actual.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Último mes</td> 
   <td>Muestra las horas en las que la fecha de entrada es una fecha del mes anterior al mes actual</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Este trimestre</td> 
   <td> <p>Muestra las horas en las que la fecha de entrada es una fecha del trimestre actual, en las que los trimestres se definen como:</p> 
    <ul> 
     <li>Primer trimestre: del 1 de enero al 30 de marzo</li> 
     <li>Segundo trimestre: del 1 de abril al 30 de junio</li> 
     <li>Tercer trimestre: del 1 de julio al 30 de septiembre</li> 
     <li>Cuarto trimestre: del 1 de octubre al 31 de diciembre</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Próximo trimestre</td> 
   <td>Muestra las horas en las que la fecha de entrada es una fecha del trimestre siguiente al trimestre actual, en el que los trimestres se han definido anteriormente.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Último trimestre</td> 
   <td> <p>Muestra las horas en las que la fecha de entrada es una fecha del trimestre anterior al actual, donde los trimestres se han definido anteriormente.</p> <p><b>NOTA</b></p>  Si el administrador de Workfront ha habilitado y definido trimestres personalizados para su sistema, los filtros integrados para trimestres se sustituyen por la información de trimestre personalizada. Para obtener más información acerca de cómo habilitar trimestres personalizados, vea <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md" class="MCXref xref">Habilitar trimestres y semanas personalizados</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Este año</td> 
   <td>Muestra las horas en las que la fecha de entrada es una fecha del año actual, donde este comienza el 1 de enero y finaliza el 31 de diciembre.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Último año</td> 
   <td>Muestra las horas en las que la fecha de entrada es una fecha del año pasado, en el que el año pasado comienza 12 meses antes de la fecha actual.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Año pasado</td> 
   <td> <p>Muestra las horas en las que la fecha de entrada es una fecha del último año, donde el último año comienza el 1 de enero y finaliza el 31 de diciembre del año anterior al año actual.</p> <p>Nota: No hay ningún período de tiempo integrado para el año fiscal. Puede crear un informe y filtrar la información por fecha utilizando un modificador personalizado para el intervalo de fecha del año fiscal, tal como está definido en su organización. Si desea elegir un periodo de tiempo para un año fiscal en el momento, debe utilizar un mensaje en lugar de un filtro. </p> </td> 
  </tr> 
 </tbody> 
</table>
