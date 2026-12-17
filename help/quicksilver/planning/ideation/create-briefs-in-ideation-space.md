---
title: Creación de informes en el espacio de ideación
description: Este artículo describe cómo puede crear ideas y estrategias en el espacio de ideación para crear informes. Puede exportar los informes de ideación finalizados a un archivo o a Workfront Planning para crear o actualizar registros.
feature: Workfront Planning
role: User, Admin
author: Alina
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
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '2414'
ht-degree: 2%
---

# Creación de informes en el espacio de ideación

<!--add to TOC and miniTOC-->

<span class="preview">La información de esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible como parte del programa **Beta** del espacio de ideación. </span>

<span class="preview">Para obtener más información, consulte [Introducción al espacio de ideación para Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).</span>


>[!IMPORTANT]
>
>La información de este artículo hace referencia a la funcionalidad disponible solo para clientes de Workfront que también tienen Adobe Workfront Planning. Su empresa debe adquirir un paquete de Planning adicional.
>
>La funcionalidad que se describe aquí no está disponible si su organización ha adquirido Workfront Planning como producto independiente.
>
>Para obtener información general sobre Workfront Planning, consulte [Introducción a Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>

<!--
Future - when they make it available in Planning: replace the above with this OR ... insert the snippet:

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning which your organization can purchase either as an Adobe Workfront package or a standalone product. 
>
>Not all capabilities included in the Planning package are available to Workfront Planning when it is purchased as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>For information about Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 
>
-->

Con el Espacio de ideas, una nueva funcionalidad de Adobe Workfront Planning, puede convertir informes en registros de Planning o guardarlos como un archivo externo. Los informes exportados crean registros nuevos o actualizan los existentes.

Este artículo describe cómo puede crear ideas y estrategias en el espacio de ideación para crear informes.

Puede hacer lo siguiente:

* Para crear o actualizar registros, exporte los informes de ideación finalizados a Workfront Planning.

* Para utilizar la información de un resumen en otra aplicación, exporte la información a uno de los siguientes tipos de archivo:

  * PDF
  * Palabra
  * PowerPoint
  * Plantilla de PowerPoint

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo. 

<!--
are there additional license restrictions or packages to be purchased to have access to Ideation space?? If yes, update the table below
-->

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
   <td role="rowheader"><p>Requisitos del proveedor de nube</p></td> 
   <td><p>Amazon Web Service (AWS)</p>
   <p><b>NOTA:</b></p>
   <p>No admitimos ningún otro proveedor de la nube.</p>
   </td> 
  </tr>
<tr> 
   <td role="rowheader"><p>Paquete de Adobe Workfront</p></td> 
   <td> 
<ul> 
<li><p>Cualquier flujo de trabajo con un paquete de Planning</p></li>
<!--
Add this at GA - not available in beta:
Or
<li><p>Any Planning package when purchased as a standalone product</p></li>
-->
</ul>
   </td> 
<!--
<tr> 
<td role="rowheader"><p>Additional products</p></td> 
<td><ul>
<li><p>Adobe GenStudio for Performance Marketing</p></li>
<li><p>Adobe Customer Journey Analytics</p></li>
</ul>
</td> 
</tr> 
-->
<tr> 
   <td role="rowheader"><p>Requisitos del sistema</p></td> 
   <td><p>Los ajustes de preferencias de Compañero de trabajo y MCP en las Preferencias del sistema en el área de Configuración deben estar activados</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licencia de Adobe Workflow</p></td> 
   <td><p>Estándar</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Licencia de planificación de Adobe</p></td> 
   <td><p>Estándar</p>
   </td> 
  </tr>  
<tr> 
   <td role="rowheader"><p>Configuración de nivel de acceso</p></td> 
   <td> 
   <ul>
   <li><p>Debe agregar un tipo de licencia de flujo de trabajo y de Planning al nivel de acceso <!--when you have both a Workflow and a Planning package--></p>   </li>
   <li><p>La configuración Deshabilitar espacio de ideación en su nivel de acceso debe estar deseleccionada</p></li>
   <li><p>Debe anular la selección de la configuración Deshabilitar el panel CX Coworker en Workfront en el nivel de acceso</p></li></ul>
</td> 
  </tr>  
   <tr> 
   <td role="rowheader"><p>Permisos de objeto</p></td> 
   <td> <p>Permisos de contribución o superiores al espacio de trabajo y tipo de registro donde desee agregar registros </p>
      <p>Los administradores del sistema tienen permisos para todos los espacios de trabajo, incluidos los que no crearon</p>
      <!--
      not available right now:
      <p>View permissions to Workfront objects to add them to briefs </p>
      -->
      <p>Permisos de editor en el espacio de ideación para crear informes</p>
   </td> 
  </tr>  
    <!--
    <tr> 
    <td role="rowheader"><p>Adobe GenStudio for Performance Marketing user roles</p></td> 
    <td><p><ul><li>Any GenStudio user role to access Campaigns, Products, and Personas</li>
    <li>GenStudio System Manager to access Activations and Events</li></ul>
    For information, see <a href="https://experienceleague.adobe.com/es/docs/genstudio-for-performance-marketing/user-guide/intro/user-roles">User roles and permissions</a>. 
    </p>
    </td> 
    </tr> 
    -->
</tbody> 
</table>

Para obtener más información acerca de los requisitos de acceso de Workfront, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++  

## Creación de informes de espacio de ideación

Puede crear informes para crear o editar registros de Planning o para crear archivos que se pueden exportar a otras aplicaciones.

1. Inicie sesión en Workfront con Planning donde se ha activado Colaborador y realice una de las siguientes acciones para abrir el espacio de ideación por primera vez para crear informes:

   * Vaya al **Menú principal** ![Menú principal](assets/main-menu-lines.png) > haga clic en **Espacio de ideas**

     Se abre el área principal **Espacio de ideas**.

     ![Espacio de ideación en el menú principal](assets/ideation-space-area-icon-in-main-menu.png)

   * Vaya a **Menú principal** ![Menú principal](assets/main-menu-lines.png) > **Planning** > haga clic en un área de trabajo > haga clic en un tipo de registro > haga clic en **Nuevo registro** > haga clic en **Iniciar espacio de ideación**

     Se abre un nuevo lienzo conectado inmediatamente a un nuevo registro.

     ![Espacio de ideación en nuevo registro](assets/ideation-space-in-planning-new-record.png)

   * Vaya a **Menú principal** ![Menú principal](assets/main-menu-lines.png) > **Planning** > haga clic en un área de trabajo > haga clic en un tipo de registro > haga clic en un registro existente > haga clic en **Abrir en el espacio de ideación**

     Se abre el lienzo conectado al registro seleccionado.

     ![Detalles del espacio de ideación en el registro](assets/ideation-space-button-in-details-page.png)

     Para obtener más información acerca de cómo crear registros de Planning mediante el espacio de ideación, vea [Crear registros de Planning a partir de informes del espacio de ideación](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md).

     >[!IMPORTANT]
     >
     >El punto desde el que se inicia el espacio de ideación determina la estructura breve. Se dan los siguientes escenarios:
     >
     >* Cuando se inicia desde el botón Nuevo registro en Planning, el informe contiene los mismos campos que el tipo de registro con el que se comienza.
     >
     >* Cuando se inicia desde un registro existente de Planning, el informe contiene los mismos campos con los mismos valores que el registro.
     >
     >* Al iniciarlo desde el menú principal de Workfront, la información breve contiene campos e información de los archivos que se cargan en el lienzo.

1. Lea el contrato de versión beta y haga clic en **Aceptar**. Debe firmar el acuerdo para utilizar el espacio de ideación.
1. (Condicional) Si ha accedido al espacio de ideación desde el **Menú principal**, realice una de las siguientes acciones para abrir un lienzo de ideación:

   * Haga clic en un lienzo abierto recientemente.
   * Haga clic en **Crear nuevo lienzo** para abrir un lienzo nuevo y comenzar a crear un informe de ideación.

     El lienzo del espacio de ideación se abre y la nueva ideación se titula automáticamente después del siguiente formato:

     `Untitled ideation - Month date, year at time`

     ![Lienzo de ideación vacío con informe minimizado y compañero](assets/empty-ideation-space-with-brief-minimized.png)
   * Busque lienzos existentes en la esquina superior derecha de la lista **Todos los lienzos** y, a continuación, haga clic en ellos cuando aparezcan en la lista

     ![Área residencial del espacio de ideación](assets/ideation-space-home-area.png)

     >[!TIP]
     >
     >No todos los lienzos del área de Inicio del espacio de ideación están conectados a registros de Planning.

1. (Opcional) En el área **Todos los lienzos**, realice una de las siguientes acciones:

   * Haga clic en el icono **Filtro** ![Icono de filtro](assets/filter-icon.png) para aplicar un filtro a la lista de lienzos. Puede filtrar por los siguientes criterios:

     * Tipos de registro conectados a un lienzo de espacio de ideación
     * Fecha de la última modificación o creación para la última vez que se modificó o creó el lienzo.
   * Haga clic en **Actualizar** ![Actualizar icono](assets/refresh-icon.png) para renovar la lista de todos los lienzos disponibles.
   * Haga clic en el **icono de tarjeta** ![icono de tarjeta](assets/card-icon.png) para mostrar los lienzos disponibles como tarjetas.
   * Haga clic en el **icono de lista** ![icono de lista](assets/list-icon.png) para mostrar los lienzos disponibles en una vista de lista.
1. (Opcional) Desde un lienzo abierto, haga clic en el icono **Inicio** ![Icono de inicio del espacio de ideación](assets/ideation-space-home-icon.png) en el área superior izquierda de la pantalla para regresar al área principal de **Espacio de ideación**.

   >[!TIP]
   >
   >El icono del espacio de ideación Inicio ![Icono del espacio de ideación Inicio](assets/ideation-space-home-icon.png) está disponible dentro de cualquier lienzo, incluso cuando lo ha abierto desde Workfront Planning.

1. (Recomendado) Haga clic en el nombre de la ideación para cambiar el nombre, si lo ha abierto por primera vez.

1. (Condicional y opcional) Para abrir otro lienzo existente, haga clic en el menú desplegable a la derecha del nombre de la ideación, búsquelo por su nombre y, a continuación, haga clic en la ideación cuando se muestre en la lista.

1. Utilice el símbolo del sistema de Compañero de trabajo para describir el tipo de informe que desea crear.

   Por ejemplo, escriba &quot;Crear una campaña de regreso a la escuela para estudiantes de K-12 que se ejecute durante el mes de agosto, para padres y maestros en los Estados Unidos&quot;.  Para que la información sea lo más completa posible, indique la mayor cantidad de información disponible sobre qué tipo de campaña, cronología, partes interesadas, puntos de comprobación de aprobaciones y otros detalles.
1. (Opcional) Haga clic en el icono **+** del cuadro Petición de datos a Coworker y adjunte información de las siguientes maneras:

   * **Comandos**: Use un comando de la lista para solicitar contenido a Coworker.
   * **Adjuntar archivo**: adjunte un archivo al cuadro de mensaje para agregarlo o su información al lienzo de ideación. Debe pedir a su compañero que cree tarjetas basadas en el archivo para posteriormente enviar las tarjetas al informe.
   * **Hacer referencia a un objeto**: Select usa un objeto de la lista para hacer referencia a él en su ideación. El objeto debe existir en Workfront.

1. Pulse Intro.

1. Responda a las preguntas del compañero para continuar con la idea y luego haga clic en **Enviar**

   O

   Haga clic en **Omitir cuestionario** para omitir preguntas adicionales.

1. (Condicional) Cuando el Compañero de trabajo ofrezca crear tarjetas para la ideación, responda **Sí**.

   Las tarjetas se añaden al lienzo de ideación y puede ver las fuentes de cada tarjeta y decidir cuál añadir a la información breve.

   >[!TIP]
   >
   >No puede agregar archivos directamente al informe. Primero debe transferir la información del archivo a las tarjetas que puede enviar al informe.

1. (Opcional) Haga clic en el icono **Chats** ![Icono de Chats](assets/chats-icon-coworker.png) en la esquina superior derecha del panel Compañero de trabajo y, a continuación, haga clic en **Nuevo chat** para abrir un nuevo mensaje o haga clic en uno de los chats anteriores de la lista para regresar a uno más antiguo.

   Para obtener más información sobre chats, consulta [Administrar tus chats](https://experienceleague.adobe.com/es/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/ui-guide#manage-your-chats) en la documentación de Adobe CX Enterprise Coworker.

1. Haga clic en el icono **Buscar** ![Icono de búsqueda](assets/search-icon.png) para buscar elementos en el lienzo de ideación y, a continuación, haga clic en cuando se muestre en la lista para navegar hasta él.

1. (Opcional) Haga clic en **Fuentes** en la parte inferior de cada tarjeta para saber de dónde se recopiló la información.

   La información se puede importar desde Workfront Planning o desde la Web.

   También puede hacer clic en el icono **Fuentes** ![Icono de fuentes](assets/sources-icon.png) en la esquina superior derecha del espacio para mostrar una lista de fuentes para todas las tarjetas del espacio.
1. (Opcional) Haga clic en **Comentarios** ![Icono de comentario](assets/comments-icon.png) en la esquina superior derecha del lienzo y **@** etiquete a otros para iniciar una lluvia de ideas dentro del espacio.

   Los usuarios recibirán una notificación por correo electrónico sobre la etiqueta.

   >[!TIP]
   >
   >Puede agregar comentarios para una tarjeta o un conjunto de tarjetas.

1. (Opcional) Haga clic en el icono **Filtro** ![Icono de filtro](assets/filter-comments-icon.png) dentro de la tarjeta de comentarios para filtrar los comentarios según los siguientes criterios:


   * Revisores
   * Hora a la que se añadió el comentario
   * Estado (donde se resolvió el comentario o está pendiente)
   * No leído (solo muestra los comentarios no leídos)
1. (Opcional) Use los iconos **Pulgares hacia arriba** o **Pulgares hacia abajo** en una tarjeta ![Iconos de pulgares hacia arriba o hacia abajo](assets/thumbs-up-and-down-icons.png) para proporcionar comentarios sobre la precisión de la información en la tarjeta.
1. Haga clic en una tarjeta o en el marco que contiene todas las tarjetas y, a continuación, haga clic en **Agregar al informe** para agregar su información al informe.

   Workfront hace coincidir cada fragmento de información con el campo que encuentra con mayor probabilidad de almacenarla.

   Por ejemplo, las líneas de tiempo se agregan a los campos de tipo fecha y las descripciones a los campos de tipo párrafo.

1. (Condicional) Haga clic en una tarjeta y, a continuación, haga clic en **Preguntar a AI a ...** para obtener ideas sobre el siguiente paso, antes de agregar la información al resumen. Las respuestas se encuentran en el contexto de la información de cada tarjeta.
1. Haga clic en el icono **Agregar documentos** ![Agregar documentos](assets/add-documents-in-ideation-space.png) en la esquina superior izquierda del lienzo Ideación para cargar documentos en el espacio. Puede agregar nuevos documentos o documentos que ya haya agregado al espacio anteriormente.

   >[!TIP]
   >
   >La configuración Documents debe estar activada para poder acceder a los documentos y cargarlos en el espacio.
   >Para obtener más información, consulte la sección [Configurar el lienzo del espacio de ideación](#configure-the-ideation-space-canvas) en este artículo.
   > 
1. Haga clic en el icono **Agregar registros de Workfront Connected Planning** ![Agregar registros de Workfront Connected Planning](assets/add-from-wf-planning-on-ideations-space.png) y seleccione un tipo de registro conectado y, a continuación, un registro de cada tipo para agregar la información de ese registro al tipo de registro seleccionado.

   Se creará una tarjeta para el registro seleccionado para añadirlo al espacio. El tipo de registro se muestra en la esquina superior izquierda de la tarjeta del registro.

   >[!TIP]
   >
   >* El icono **Agregar registros de Planning conectados de Workfront** no está disponible cuando se accede al espacio de ideación desde el menú Principal y la información no está conectada a un registro de Planning.
   >
   >* Solo los registros de planificación conectados estarán disponibles para agregarlos al lienzo del espacio de ideación como contexto para su ideación. Cada tarjeta de registro conectada agregada al lienzo influirá en el tipo de contenido creado y utilizará ese contexto cuando corresponda durante su ideación.
   >
   >   Por ejemplo, si desea crear una campaña que debe aprovechar los tipos de registros existentes, agregue esos registros al lienzo.

1. (Opcional) Haga clic en el menú **Más** ![Más menú](assets/more-menu.png) en la tarjeta de registro conectada y haga clic en **Ver en Workfront**.

   La página de detalles del registro se abre en otra ficha del explorador de Workfront Planning.
1. (Opcional) Select el marco de ideación o una tarjeta, haga clic en el icono **Eliminar** y, a continuación, haga clic en **Eliminar** para confirmar. La tarjeta se eliminará del lienzo del espacio de ideación.

   Al eliminar las tarjetas correspondientes a un documento almacenado o a un registro, los elementos se quitan del lienzo, pero permanecen en sus aplicaciones respectivas.

1. (Opcional) Use el cuadro **Preguntar a su compañero(a) cualquier cosa** en la esquina inferior derecha en cualquier momento para refinar su idea.

   Por ejemplo, escriba `regenerate` para que una tarjeta específica rehaga esa tarjeta usando un contexto actualizado. El espacio de ideación vuelve a ejecutar sus pasos de razonamiento (buscar, sintetizar, citar) y actualiza las tarjetas afectadas.

1. (Opcional) Haga clic en uno de los conectores morados de cualquier conjunto de tarjetas de ideación y, a continuación, haga clic en el icono **Copiar mensaje completo** para copiar el mensaje que generó la tarjeta en el portapapeles y péguelo en el cuadro Mensaje de compañeros.

   ![Copiar al icono de la barra de mensajes](assets/copy-to-prompt-bar-icon-highlighted.png)

1. (Opcional) Haga clic en los iconos **Deshacer** o **Rehacer** ![Deshacer y rehacer](assets/undo-redo-icons.png) de la parte superior del lienzo para cancelar o revertir una acción.
1. Aleja para ver la imagen completa: tu objetivo original de la campaña, todas las tarjetas de concepto generadas por IA con citas, documentos adicionales, los registros reales de Workfront Planning que has extraído (productos, personalidades, etc.). La tarjeta de resumen **Brief** de la esquina inferior izquierda lo reúne todo.

1. Haga clic en la imagen de vista previa breve en la esquina inferior izquierda, revise la información y, a continuación, haga clic en una de las siguientes opciones:

   * **Exportar a archivo**. Puede exportar las instrucciones a los siguientes tipos de archivo:

     * PDF
     * Palabra
     * PowerPoint (con o sin plantilla)
   * **Exportar a Workfront Planning**. La exportación sobrescribe todos los datos de campo existentes en el registro de Planning correspondiente a la ideación.

   >[!TIP]
   >
   >**Exportar a Workfront Planning** se atenúa al acceder al espacio de ideación desde el menú Principal y el informe no está conectado a un registro de Planning.

   Esto finaliza la creación del registro o del archivo con la información adicional. Si ha empezado desde un registro existente, la información del informe se agrega al registro. Si ha empezado con un registro nuevo, el registro se crea con la información del resumen.

   Para obtener más información acerca de la actualización de registros de Planning mediante informes, vea la sección &quot;ConsideracionesConsideraciones acerca del uso del espacio de ideación para crear registros&quot; en el artículo [Crear registros de Planning a partir de informes del espacio de ideación](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md).
1. (Opcional) Haga clic en **Compartir** para compartir el lienzo de ideación con otros usuarios.

   Para obtener más información, vea [Compartir un espacio de ideas con otros](/help/quicksilver/planning/ideation/share-the-ideation-space.md).

## Configuración del lienzo del espacio de ideación

Existen controles para el espacio de ideación que configuran lo que se ve en la pantalla, así como que le ayudan a navegar por el lienzo.

1. Haga clic en el icono **Configuración** ![Configuración](assets/setting-icon.png) para controlar de dónde extrae información AI y, a continuación, elija entre los siguientes **tipos de Source**:

   * **Documentos**: documentos cargados en el espacio seleccionado
   * **Búsqueda web**: investigación web externa
   <!--
     **CJA** — Adobe Customer Journey Analytics
    -->
1. Haga clic en **Guardar**.

1. Haga clic en el menú desplegable **nivel de zoom** que hay a la izquierda del icono **Ayuda** ![Icono de Ayuda](assets/more-information-icon.png) para seleccionar una opción.

   Elija entre las siguientes opciones:

   * **Zoom para ajustar**
   * **Acercar**
   * **Alejar**
   * Zoom de **50**, **100**, **150** o **200%**
   * **Mostrar cuadrícula de puntos**: active la selección para mostrar la cuadrícula de puntos.
   * **Recorrido del producto**: desactive la selección para no recibir sugerencias de guía mientras usa el espacio de ideación.

1. Haga clic en el icono **Ayuda** ![Icono de Ayuda](assets/more-information-icon.png) para revisar los métodos abreviados de teclado que puede usar para navegar por el lienzo o seleccionar un valor de zoom diferente:

| Acción | Método abreviado |
| --- | --- |
| Acercar/alejar | Ctrl/⌘ + / − |
| Zoom de 100% / | Ctrl/⌘ 1 / 1 |
| Zoom de 200% / | Ctrl/⌘ 2 / 2 |
| Ajustar al tamaño | Ctrl/⌘ 0 / 0 |
| Ajustar al tamaño de la selección | Alt Ctrl 0 |
| Zoom hasta el cursor | Desplazamiento Ctrl/⌘ |
| Panorámica | Mantener arrastre de espacio |
| Mostrar u ocultar cuadrícula de puntos | G |

<!--

    Once opened, the Ideation space agent goes through the following steps:

    1. **Data ingestion and synthesis**:  Pulls relevant information from connected sources. For example: 
    
        * Existing record types or the existing record type that you started from. 
        * Recent documents you might have uploaded in the ideation space. 
        * Web information that matches your prompt criteria.

            >[!TIP]
            >
            >The Web search setting must be turned on for AI to be able to look for information on the web.  
            >For information, see the section [Configure the Ideation space](#configure-the-ideation-space)in this article.
            >
    1. **Audience definition**: Identifies or recommends target audience parameters based on historical patterns
    1. **Strategy framing**: Structures the strategic narrative for the campaign
    1. **Messaging and concept ideation**: Generates initial message options and creative concept directions
    1. **Brief generation and planning handoff**: Produces a structured brief that feeds back into the Workfront Planning workspace

        When the Ideation agent finishes the process of collecting all the information, the following things occur: 
    
        * Five cards are created and are organized by relevant and like-information. 

            The cards are titled using various steps in the creation of the requested record, for easy recognition. 
    
            For example, they could be named:

            * Plan
            * Timeline
            * Segments
            * Mechanics  
            * Messaging 

        The cards titles are custom to each card in the ideation. 

        * The cards are placed inside the same frame indicating this is the result of one ideation. 

        * A brief is created and displays in a preview image in the lower-left corner of the Ideation space. <!
    
        The brief contains suggested fields that the system considers pertinent to the ideas you are exploring. 
-->






