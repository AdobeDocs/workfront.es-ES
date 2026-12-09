---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: Crear cuadro de resultados
description: Un cuadro de resultados mide en qué medida un proyecto se ajusta a los criterios previamente establecidos de un portafolio. Un cuadro de resultados suele reflejar la misión, los valores y las metas estratégicas de una organización.Los administradores de Portfolio suelen definir las preguntas y respuestas del cuadro de resultados para garantizar que sean significativas y valiosas durante la priorización y selección del proyecto. Un administrador de [!DNL Adobe Workfront] crea los cuadros de resultados basándose en las recomendaciones de los administradores de portafolios.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 89c9b450-72a6-4b72-98d1-22956696543a
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Moddac2gKcXbmssSrzrMMcxuj-7al8Md76Vkjw-CSoY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '868'
ht-degree: 58%
---
# Crear cuadro de resultados

<!--Audited: 11/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->


<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>



Un cuadro de resultados mide en qué medida un proyecto se ajusta a los criterios previamente establecidos de un portafolio. Un cuadro de resultados suele reflejar la misión, los valores y las metas estratégicas de una organización.

Como administrador de portafolios, puede definir las preguntas y respuestas del cuadro de resultados para asegurarse de que sean significativas y valiosas durante la priorización y selección de proyectos.

Como administrador de [!DNL Adobe Workfront], puede crear cuadros de resultados basados en las recomendaciones de los administradores de portafolios.

Las preguntas y respuestas seleccionadas para un cuadro de resultados deben ser cuantificables a fin de proporcionar un valor de alineación para comparar distintos proyectos.

Puede crear un informe de valoración de la siguiente manera:

* Desde cero
* Al copiar una existente

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">paquete de Workfront</td> 
   <td><p>Workfront o Workflow Prime o superior</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licencia de Adobe Workfront</td> 
   <td><p>Estándar</p> <p>Plan</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configuraciones de nivel de acceso</td> 
   <td>Debe ser administrador de Workfront. </td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Crear un informe de valoración desde cero

{{step-1-to-setup}}

1. Haga clic en **[!UICONTROL Cuadros de resultados]** y luego haga clic en **[!UICONTROL Nuevo cuadro de resultados]**.

   Se abre la casilla **Nueva tarjeta de puntuación**.

   ![Nuevo cuadro de mandos](assets/new-scorecard-350x173.png)

1. Especifique un **[!UICONTROL Nombre de cuadro de resultados]** y una **[!UICONTROL Descripción]**.

   El nombre se muestra al asociar el cuadro de resultados con el proyecto. La descripción se muestra junto al nombre del cuadro de resultados en la lista del cuadro de resultados.

1. Haga clic en el menú desplegable **[!UICONTROL Añadir pregunta]** para abrir la sección [!UICONTROL pregunta del cuadro de resultados] y, a continuación, especifique la siguiente información para la pregunta:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Question]</td> 
      <td>Escriba la pregunta que desee incluir en el cuadro de resultados.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Points]</td> 
      <td>Escriba el máximo de puntos posibles para esta pregunta.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Negative Points]</td> 
      <td>Seleccione esta opción para indicar que debe restarse [!DNL Workfront] del total de puntos posibles. Las puntuaciones negativas no se pueden añadir al máximo de puntos posibles de un cuadro de resultados.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Display Type]</td> 
      <td>Seleccione <strong>[!UICONTROL Value(0-100)]</strong> si desea mostrar un campo numérico en el cuadro de resultados donde los usuarios puedan especificar cualquier valor entre 0 y 100.<p>O bien, seleccione <strong>[!UICONTROL Drop Down]</strong> o <strong>[!UICONTROL Radio Buttons]</strong> para crear una respuesta que los usuarios puedan especificar mediante ese control. Haga clic en <strong>[!UICONTROL Add Answer]</strong> y, a continuación, escriba el <strong>[!UICONTROL Value]</strong> en puntos porcentuales para esta respuesta, en caso de que se complete. Si elige 100 %, el número de puntos asignados para esta pregunta se alcanza por completo. Si desea indicar que esta respuesta solo incluye una parte de la cantidad total de puntos asignados a esta pregunta, seleccione un valor porcentual inferior. Por ejemplo, si su pregunta tiene un valor de 10 puntos y desea que esta respuesta contenga 5 de esos puntos, elija 50 % para su valor.</p>
      <p>Seleccione <strong>[!UICONTROL Default]</strong> si desea indicar que esta respuesta es la predeterminada.</strong></p>
     </tr> 
    </tbody> 
   </table>

1. Haga clic en **[!UICONTROL Añadir pregunta]** para añadir más preguntas y respuestas a su cuadro de resultados, siguiendo los mismos pasos.

   >[!NOTE]
   >
   >Puede reordenar las preguntas del cuadro de resultados arrastrando y soltando las preguntas en el orden correcto.

1. Haga clic en **[!UICONTROL Guardar]**.

   Esto crea el cuadro de resultados y los jefes de proyecto ahora pueden adjuntarlo a su caso comercial del proyecto.


1. <span class="preview">(Opcional) Para editar un cuadro de mandos, selecciónelo en la lista de cuadros de mandos y, a continuación, haga clic en **Editar** ![Editar cuadro de mandos](assets/edit-scorecard-icon.png) en la parte inferior de la lista. </span>

1. <span class="preview">(Opcional) Para eliminar un cuadro de mandos, selecciónelo en la lista de cuadros de mandos y, a continuación, haga clic en **Eliminar** ![Eliminar cuadro de mandos](assets/delete-scorecard-icon.png) en la parte inferior de la lista. </span>

## Copiar un informe de valoración existente

Puede crear un informe de valoración copiando y editando uno existente.

{{step-1-to-setup}}

1. Haga clic en **[!UICONTROL Cuadros de resultados]** en el panel izquierdo.
1. Select un cuadro de mandos en la lista y, a continuación, haga clic en **Copiar** en la parte superior de la lista del cuadro de mandos <span class="preview"> o en **Copiar** ![Copiar icono del cuadro de mandos](assets/copy-scorecard-icon.png) en la parte inferior de la lista</span>.

   Se abre el cuadro de resultados **Copiar**.

   ![Copiar cuadro de mandos](assets/copy-scorecard-box.png)

   >[!TIP]
   >
   >El nombre del cuadro de resultados se muestra en el título del cuadro.

1. Especifique la siguiente información:

   * **informe de valoración**: actualice el nombre del informe de valoración.  De forma predeterminada, el nombre se actualiza automáticamente según el siguiente formato:

     `Original scorecard name (Copy)`
   * **Descripción**: escriba información adicional sobre el cuadro de mandos.
1. Haga clic en **Guardar**.

   Esto crea un nuevo cuadro de resultados con la misma información que el original. Los jefes de proyecto ahora pueden adjuntarlo a su caso empresarial de proyecto.
1. (Opcional) Haga clic en **Exportar** y, a continuación, elija **CSV** o **XLSX** para exportar una lista de cuadros de resultados a un archivo de Excel o separado por comas.

## Aplicar un cuadro de resultados a un proyecto

Un usuario con permisos para [!UICONTROL administrar] en un proyecto puede aplicar un cuadro de resultados a un proyecto una vez que el administrador de [!DNL Workfront] haya creado el cuadro de resultados.

Se añade un cuadro de resultados a un proyecto como parte de la creación de un caso empresarial para el proyecto. Para obtener más información sobre cómo añadir un cuadro de resultados a un proyecto, consulte [Aplicar un cuadro de resultados a un proyecto y generar una puntuación de alineación](../../../manage-work/projects/define-a-business-case/apply-scorecard-to-project-to-generate-alignment-score.md).

Para obtener más información acerca de los permisos del proyecto, consulte [Compartir un proyecto en [!DNL Adobe Workfront]](../../../workfront-basics/grant-and-request-access-to-objects/share-a-project.md).


