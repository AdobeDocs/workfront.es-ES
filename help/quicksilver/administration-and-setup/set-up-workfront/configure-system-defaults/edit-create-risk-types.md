---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: Editar y crear tipos de riesgo
description: Puede añadir riesgos a un proyecto en la fase de planificación para identificar posibles obstáculos antes de la aprobación de cualquier trabajo. Los riesgos son posibles eventos que podrían impedir la finalización del proyecto a tiempo o dentro del presupuesto.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: f929806f-9087-4b64-be4b-70bbceaaeab0
TQID: 'https://experienceleague.adobe.com/KwUrEyHt6dqTcmP3JrTObsfvkcjP9q7O6-msiBuZVP4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '558'
ht-degree: 37%
---
# Editar y crear tipos de riesgo

<!--Audited: 03/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->

<!--remove preview and production references-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

Adobe Workfront tiene una serie de tipos de riesgo predeterminados que puede asociar con proyectos en la fase de planificación para identificar posibles obstáculos antes de la aprobación de cualquier trabajo.

Los riesgos son posibles eventos que podrían impedir la finalización del proyecto a tiempo o dentro del presupuesto.

Además de los tipos de riesgo predeterminados, puede agregar nuevos tipos de riesgo para reflejar las necesidades de su organización.

Puede asociar tipos de riesgos con riesgos de proyecto para identificar el tipo de riesgo que podría presentar un proyecto.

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
   <td>[!DNL Adobe Workfront] licencia</td> 
   <td><p>[!UICONTROL Standard]</p>
       <p>[!UICONTROL Plan]</p></td>
  </tr> 
  <tr> 
   <td>Configuraciones de nivel de acceso</td> 
   <td>[!UICONTROL System Administrator]</td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Tipos de riesgos

Los tipos de riesgo son etiquetas que puede utilizar para clasificar los riesgos con fines de creación de informes.

Como administrador de [!DNL Workfront], puede crear [!UICONTROL tipos de riesgos] en el área de [!UICONTROL **Configuración**].

Después de configurar los tipos de riesgo, son universales para su sistema.

Todos los propietarios de proyecto pueden utilizar los mismos tipos de riesgo para sus proyectos.

## Editar y crear tipos de riesgo

Algunos tipos de riesgos ya están en [!DNL Workfront], de manera predeterminada.


Puede hacer lo siguiente para mejorar el número de tipos de riesgo en la instancia de Workfront:

* [Editar tipos de riesgo existentes](#edit-existing-risk-types)
* [Crear tipos de riesgos](#create-risk-types)

### Editar tipos de riesgo existentes {#edit-existing-risk-types}

{{step-1-to-setup}}

1. Haga clic en **[!UICONTROL Tipos de riesgo]**.
1. Seleccione el tipo de riesgo que desea editar.
1. Haz clic en el icono **[!UICONTROL Editar]** en la barra azul de la parte inferior de la lista.

   Se abre el cuadro [!UICONTROL **Editar tipo de riesgo**].

   ![Editar cuadro de tipo de riesgo](assets/edit-risk-type-box.png)

   >[!TIP]
   >
   >Puede editar la información de tipo de riesgo en línea, al hacer doble clic en el Nombre o la Descripción de un tipo de riesgo en una lista de tipos de riesgo.

1. (Opcional) Cambie el nombre y la descripción del tipo de riesgo.

   Hay un límite de 50 caracteres para los campos **[!UICONTROL Nombre]** y **[!UICONTROL Descripción]**.

1. Haga clic en **[!UICONTROL Guardar cambios].**

1. (Opcional) Para eliminar un tipo de riesgo, selecciónelo en la lista, haga clic en el icono [!UICONTROL **Eliminar**] y, a continuación, en [!UICONTROL **Sí, eliminarlo**]. El tipo de riesgo se elimina y no se puede recuperar.

1. (Opcional) Para exportar una lista de tipos de riesgos, haga clic en [!UICONTROL **Exportar**]. Puede exportar a los siguientes tipos de archivo:

* Excel (xlsx)
* CSV

  <!--
      * PDF
      * Excel
      * Tab Delimited
    -->


  <!--
    PM confirmed that these lists should be the same: https://workfront.slack.com/archives/C05DPT67BD3/p1788465805975249?thread_ts=1788436678.273019&cid=C05DPT67BD3 
      <div class="preview">
      * In the Preview environment: 
        * CSV
        * XLSX 
      </div>
    -->

<!--
  >[!TIP]
  >
  >In the Production environment, you can first select a limited number of risk types, and then export them for a smaller list.
  ><span class="preview">This capability has been removed from the Preview environment.</span> 
-->

<!--
not sure if this should be logged as a bug because it's not working with the new Gtable list in Preview??
-->

### Crear tipos de riesgos {#create-risk-types}

Puede crear tipos de riesgo, además de los predeterminados.

{{step-1-to-setup}}

1. Haga clic en **[!UICONTROL Tipos de riesgo]**.

1. Haga clic en **[!UICONTROL Nuevo tipo de riesgo]** para abrir el cuadro [!UICONTROL **Nuevo tipo de riesgo**]

   O

   Haga clic en [!UICONTROL **Nueva fila**] al final de la lista de tipos de riesgo para agregar tipos de riesgo en línea.

   ![Nuevo cuadro de tipo de riesgo](assets/new-risk-type-box.png)

1. (Condicional) Si ha abierto el cuadro **Nuevo tipo de riesgo**, agregue un **[!UICONTROL Nombre]** (obligatorio) y una **[!UICONTROL Descripción]** (opcional) para el tipo de riesgo.

   Hay un límite de 50 caracteres para los campos **[!UICONTROL Nombre]** y **[!UICONTROL Descripción]**.

1. Haga clic en **[!UICONTROL Crear tipo de riesgo]**,

   O bien, si usó la edición en línea para agregar su tipo de riesgo, haga clic en **[!UICONTROL Introducir]** cuando haya terminado.

   >[!TIP]
   >
   >Para editar un tipo de riesgo personalizado, consulte la sección [[!UICONTROL Editar los tipos de riesgo existentes]](#edit-existing-risk-types) en este artículo.

## Adjuntar riesgos con tipos de riesgo en proyectos

Puede utilizar tipos de riesgos para etiquetar los riesgos agregados a sus proyectos.

Para obtener más información sobre cómo añadir riesgos a los proyectos, consulte [Crear y editar riesgos en proyectos](../../../manage-work/projects/define-a-business-case/create-edit-risks-on-projects.md).
