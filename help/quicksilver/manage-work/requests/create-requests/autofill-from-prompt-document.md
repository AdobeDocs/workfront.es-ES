---
title: Utilice Rellenar formulario con tecnología de IA para rellenar una solicitud mediante mensajes o documentos
content-type: reference
description: Puede utilizar IA para rellenar automáticamente los campos de solicitud introduciendo una solicitud o suministrando un documento.
author: Alina, Becky
feature: Get Started with Workfront
exl-id: 4a22f9ea-c9ee-4947-8683-9989c54903b1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Z2t6RQBsQZK6MNRd3w2gWEY8k9YU48Jsco7pev7papM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1875'
ht-degree: 7%
---
# Utilice Rellenar formulario con tecnología de IA para rellenar una solicitud mediante mensajes o documentos

>[!IMPORTANT]
>
>Para utilizar esta funcionalidad, su organización debe cumplir los requisitos para utilizar Workfront AI Assistant. Para obtener más información, consulte [Requisitos previos para el asistente de IA](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
>
>A partir de septiembre de 2026, AI Assistant pasará a ser CX Enterprise Coworker, una interfaz conversacional para realizar el trabajo.
>
>Actualmente, los compañeros de trabajo no están disponibles para las organizaciones de atención médica, finanzas u otras industrias con datos confidenciales.
>
>Estas organizaciones disponen de un asistente de IA si aceptaron el acuerdo de IA antes del lanzamiento de CX Enterprise Coworker.
>
>El asistente de IA no estará disponible después del 15 de abril de 2027.
>
>Para obtener información sobre el compañero, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

Rellenar formularios de IA puede ayudarle a rellenar automáticamente los campos de solicitud en función de una solicitud que haya introducido. También puede rellenar campos basados en la siguiente información que agregue al mensaje:

* Un correo electrónico
* Documentos cargados
* Un vínculo a un proyecto, tarea o problema.

Puede aprobar o rechazar estas sugerencias antes de enviar la solicitud.

Esta funcionalidad está disponible al crear una solicitud en el área Solicitudes de Workfront, tanto para solicitudes de Workfront como de Workfront Planning.

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront o paquete de flujo de trabajo</td> 
   <td> <p>Cualquiera </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licencia de Adobe Workfront</td> 
   <td> <p>Colaborador o superior</p>
   <p>Solicitud o superior</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configuraciones de nivel de acceso</td> 
   <td> <p>Editar acceso a Problemas</p>  </td> 
  </tr> 
   <td role="rowheader">Permisos de objeto</td> 
   <td><p>Acceso para añadir solicitudes a una cola de solicitudes</p> <p>Ver permisos superiores en la solicitud existente</p> <p>Para obtener información sobre cómo configurar una cola de solicitudes, consulte <a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Crear una cola de solicitudes</a>. </p> </td> 
  <tr>
  </tr>
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

Para usar el relleno de formulario con tecnología de IA para rellenar una solicitud mediante un aviso o documento, se deben aplicar **todas** las siguientes opciones:

* Su organización debe tener un paquete de Select, Prime o Ultimate Workfront o Workflow
* La siguiente configuración debe haberse habilitado antes del lanzamiento de CX Coworker en septiembre de 2026. La configuración siguiente ya no está disponible. Si desea habilitarlas para su organización, póngase en contacto con el representante de su cuenta de Workfront:
  * El administrador de Workfront debe haber firmado el acuerdo de Adobe Gen AI para su organización

    Para obtener más información sobre la firma del acuerdo, consulte [Firmar el acuerdo de Adobe Gen AI](/help/quicksilver/ai-in-workfront/ai-assistant/sign-adobe-gen-ai-agreement.md).
  * El administrador de Workfront debe haber habilitado el asistente de IA en la configuración del sistema de su organización

    Para obtener más información sobre cómo habilitar el Asistente de IA en la configuración del sistema, consulte [Habilitar o deshabilitar el Asistente de IA](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md).

## Consideraciones al utilizar Rellenar formulario con tecnología de IA

Tenga en cuenta lo siguiente al utilizar Rellenar formulario con tecnología de IA

* El relleno de formulario de IA no sobrescribe los campos que ya haya rellenado.
* Los usuarios no reciben sugerencias de datos a los que no tienen acceso de otro modo.
* No se admiten campos que dependan de datos calculados. Por ejemplo, si el campo A es un campo calculado y las opciones del campo B se derivan del campo A, el relleno de formulario no puede rellenar automáticamente el campo B.

<!--
* Files that you use in Form Fill powered by AI are uploaded to Azure storage for 24 hours. This is necessary for document processing. 
* All files uploaded to Azure are currently stored in US Azure clusters for the 24 hour storage window. 
-->

## Habilite el rellenado de formularios con tecnología de IA para su organización

>[!NOTE]
>
>El relleno de formulario con tecnología IA está habilitado en el nivel de organización y no se puede habilitar ni deshabilitar para usuarios o niveles de acceso específicos.

Para obtener más información, consulte [Configurar las preferencias del sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

<!--

This should point to the System Preferences article, since it's not a user function: 

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **[!UICONTROL Setup]** ![Setup icon](/help/_includes/assets/gear-icon-setup.png).
1. Click **System**, then under System, click **Preferences**.
1. In the AI preference section, turn on the **Enable AI** setting.
1. Turn on the **AI Form Fill** setting.
1. To disable Form Fill powered by AI, turn off **AI Form Fill**.

-->

## Obtener sugerencias de un mensaje de texto

El relleno de formulario AI puede sugerir valores de campo basados en texto como correos electrónicos. Se pega en un bloque de texto y Workfront procesa el texto para sugerir valores de campo basados en el texto.

Por ejemplo, si el correo electrónico incluye &quot;Vence el 1 de junio&quot; y el formulario de solicitud tiene un campo para la fecha de vencimiento, el rellenado del formulario de IA sugeriría el 1 de junio para ese valor de campo.

Al rellenar un formulario, Workfront también comprueba las solicitudes anteriores de contextos similares. Por ejemplo, si el mensaje indica que la solicitud es para un cliente determinado, Workfront puede localizar e introducir la dirección de facturación de ese cliente automáticamente, en función de solicitudes anteriores.

Puede pegar el texto para aplicarlo a todo el formulario o a una sola sección del formulario.

Para utilizar sugerencias basadas en un mensaje de texto pegado:

1. Comience a crear una solicitud.

   Para obtener instrucciones, consulte [Crear y enviar solicitudes](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Para aplicar el mensaje de texto a todo el formulario, haga clic en el icono de IA ![Icono de IA](assets/request-prompt-icon.png) bajo el nombre del formulario.

   O

   Para aplicar el mensaje de texto para una sola sección, haga clic en el icono de IA ![Icono de IA](assets/request-prompt-icon.png) junto al nombre de la sección.

1. Pegue el texto en el cuadro de mensaje.
1. Haga clic en **Rellenar el formulario**.

   Workfront genera sugerencias para el formulario.
1. Para cada sugerencia de campo, seleccione **Aceptar** o **Rechazar** para ese campo.

   ![Aceptar o rechazar sugerencia](assets/accept-reject-suggestion.png)

   O

   Select **Acepta todas** o **Rechaza todas** en la parte superior de la página para aceptar o rechazar todas las sugerencias.

   >[!NOTE]
   >
   >Las sugerencias que no se hayan revisado se aceptarán automáticamente cuando envíe la solicitud.
1. Haga clic en **Enviar** para enviar la solicitud.

### Ejemplos de mensajes de texto

Estos ejemplos muestran solicitudes de varias formas en las que la IA puede hacer referencia a otros proyectos.

#### Referencia a una campaña de clientes anterior

>[!BEGINSHADEBOX]

Cree una solicitud de campaña similar a la que hicimos para el lanzamiento del segundo trimestre de (empresa del cliente), pero esta vez para su división de Automoción. Mantenga el mismo conjunto de entregables y perfil de audiencia.

>[!ENDSHADEBOX]

#### Creación de un proyecto existente

>[!BEGINSHADEBOX]

Utilice la misma configuración que tuvimos en el inicio del proyecto (nombre del proyecto) la primavera pasada. Quiero ejecutar una campaña de publicidad digital dirigida a la misma audiencia ejecutiva, pero con fechas actualizadas para este trimestre.

>[!ENDSHADEBOX]

#### Reutilización de un estilo de un resultado anterior

>[!BEGINSHADEBOX]

Prepare una solicitud similar a la campaña de promoción de verano (de la compañía del cliente) que ejecutamos el año pasado. Céntrese en los activos de las redes sociales, mantenga el español como idioma principal y ajuste el presupuesto a $75,000.

>[!ENDSHADEBOX]

#### Ampliación de un tipo de campaña anterior

>[!BEGINSHADEBOX]

Tome como referencia la campaña de la serie de seminarios web (nombre de la campaña) del primer trimestre. Quiero el mismo flujo de trabajo de registro y activos, pero esta vez el tema es &quot;IA en la planificación financiera&quot; y la audiencia son profesionales jóvenes.

>[!ENDSHADEBOX]

#### Repetición de una solicitud para un producto diferente

>[!BEGINSHADEBOX]

Configure una solicitud de campaña como el proyecto de cambio de marca (de la empresa del cliente) que gestionamos, pero reemplace por (nueva empresa del cliente) como cliente. Mantenga todos los entregables alineados con la marca corporativa.

>[!ENDSHADEBOX]

#### Estilo narrativo con referencias implícitas

>[!BEGINSHADEBOX]

Estamos planeando una campaña similar a los anuncios sociales de las fiestas que publicamos el año pasado. El presupuesto debe ser de unos 50 000, el objetivo es la generación de posibles clientes y las entregas deben incluir recursos de Instagram y TikTok.

>[!ENDSHADEBOX]


## Obtener sugerencias basadas en un documento que cargue

El relleno de formulario con tecnología IA puede rellenar una solicitud mediante indicadores o puede sugerir valores de campo basados en un documento que cargue.

Este tipo de sugerencia también comprueba las solicitudes anteriores para contextos similares. Por ejemplo, si el mensaje indica que la solicitud es para un cliente determinado, Workfront puede localizar e introducir la dirección de facturación de ese cliente automáticamente, en función de solicitudes anteriores.

### Protecciones de carga de documentos

#### Tipos de archivos compatibles

Se admiten los siguientes tipos de archivo:

<table>
<tr style="border: 0;">
<td>
<ul>
<li>BMP</li>
<li>DOC</li>
<li>DOCX</li>
<li>GIF</li>
<li>JPEG</li>
<li>ODP</li>
</ul>
</td>
<td>
<ul>
<li>ODS</li>
<li>ODT</li>
<li>PDF</li>
<li>PNG</li>
<li>PPT</li>
<li>PPTX</li>
</ul>
</td>
<td>
<ul>
<li>RTF</li>
<li>TIFF</li>
<li>TXT</li>
<li>WEBP</li>
<li>XLS</li>
<li>XLSX</li>
</ul>
</td>
</tr>
</table>

#### Tamaño de archivo compatible

Cada archivo puede tener un tamaño de hasta 100 MB

#### Número de archivos

Puede cargar hasta 50 archivos (páginas, diapositivas u hojas).

>[!IMPORTANT]
>
>Los documentos se convierten en una serie de imágenes, cada una de las cuales se considera un archivo independiente.
>
>Por ejemplo, puede cargar un archivo de PowerPoint con 50 diapositivas o 5 documentos de Word con 10 páginas cada uno.

#### Tipos de campo admitidos

Los tipos de campo de Workfront afectan a si un campo determinado se puede rellenar automáticamente.

<table>
<tr>
<td><b>Se puede rellenar el formulario </b><br> compatible con tecnología de IA</td>
<td><b>No compatible</b> <br>El relleno de formulario con tecnología de IA no se rellena</td>
</tr>
<tr>
<td>
<ul>
<li>Texto de línea única</li>
<li>Área de texto o párrafo</li>
<li>Campo de fecha</li>
<li>Casilla de verificación</li>
<li>Botones de radio</li>
<li>desplegables de Select únicos y múltiples</li>
<li>Búsqueda externa</li>
<li>Búsqueda interna</li>
<li>Referencia</li>
<li>Campos incrustados de Workfront Planning</li>
</ul>
</td>
<td><li>Escritura anticipada</li>
</ul>
</td>
</tr>
</table>

#### Otras prácticas recomendadas

Tenga en cuenta lo siguiente al cargar un documento en un relleno de formulario AI:

* El relleno de formulario AI está optimizado actualmente para el alfabeto latino.
* Se recomienda utilizar un tamaño de texto de 8 puntos o superior.
* El relleno de formulario de IA puede tener dificultades con las imágenes del documento, como imágenes rotadas o distorsionadas, gráficos y recuentos o usos de motivos espaciales en los objetos de las imágenes.
* Como siempre, recomendamos comprobar la precisión de los resultados antes de enviar la solicitud.

### Cargar un documento para rellenar automáticamente una solicitud

Puede cargar un documento para aplicarlo a todo el formulario o a una sola sección del formulario.

1. Comience a crear una solicitud.

   Para obtener instrucciones, consulte [Crear y enviar solicitudes](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Para aplicar el documento a todo el formulario, haga clic en el icono de IA ![Icono de IA](assets/request-prompt-icon.png) bajo el nombre del formulario.

   O

   Para aplicar el documento a una sola sección, haga clic en el icono de IA ![Icono de IA](assets/request-prompt-icon.png) junto al nombre de la sección.

1. Haga clic en **Cargar archivos** y, a continuación, seleccione el archivo en el administrador de archivos.

   O

   Arrastre el documento desde el administrador de archivos hasta el cuadro **Cargar archivos para rellenar automáticamente el formulario de solicitud**.
1. Haga clic en **Rellenar el formulario** o **Rellenar la sección**.

   Workfront genera sugerencias para el formulario.
1. Para cada sugerencia de campo, seleccione **Aceptar** o **Rechazar** para ese campo.

   ![Aceptar o rechazar sugerencia](assets/accept-reject-suggestion.png)

   O

   Select **Acepta todas** o **Rechaza todas** en la parte superior de la página para aceptar o rechazar todas las sugerencias.

   >[!NOTE]
   >
   >Las sugerencias que no se hayan revisado se aceptarán automáticamente cuando envíe la solicitud.
1. Haga clic en **Enviar** para enviar la solicitud.

### Agregar un vínculo a otro objeto para rellenar automáticamente una solicitud

Puede agregar un vínculo a un proyecto, tarea o problema existente para que se aplique a todo el formulario o a una sola sección del formulario.

1. Vaya a un proyecto, tarea o problema cuya información desee incluir en una nueva solicitud y copie el vínculo del objeto de la línea de dirección del explorador al portapapeles.

   El proyecto, la tarea o el problema deben estar en la misma instancia de Workfront que la solicitud.

1. Comience a crear una solicitud.

   Para obtener instrucciones, consulte [Crear y enviar solicitudes](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Para aplicar información de un objeto vinculado a todo el formulario, haga clic en el **icono de IA** ![icono de IA](assets/request-prompt-icon.png) debajo del nombre del formulario.

   O

   Para aplicar la información del objeto vinculado para una sola sección, haga clic en el **icono de IA** ![icono de IA](assets/request-prompt-icon.png) junto al nombre de la sección.

1. Comience a añadir la solicitud y, a continuación, pegue el vínculo copiado del proyecto, tarea o problema en la ventana de solicitud.
1. (Condicional) Haga clic en **Aplicar al formulario** o **Aplicar a la sección**.
1. Haga clic en **Rellenar el formulario** o **Rellenar la sección**.

   Workfront genera sugerencias para el formulario.
1. Para cada sugerencia de campo, haga clic en los iconos **Aceptar sugerencia** o **Rechazar sugerencia** para ese campo.

   ![Aceptar o rechazar sugerencia](assets/accept-reject-suggestion.png)

   O

   Select **Acepta todas** o **Rechaza todas** en la parte superior de la página para aceptar o rechazar todas las sugerencias.

   >[!NOTE]
   >
   >Las sugerencias que no se hayan revisado se aceptarán automáticamente cuando envíe la solicitud.
1. Haga clic en **Enviar** para enviar la solicitud.

## Resolución de problemas

Si no recibe las sugerencias esperadas, puede deberse a una de las siguientes causas:

* Debe tener al menos un mes de datos de solicitud en el sistema para poder sugerir valores de campo de solicitudes anteriores.
* Es posible que no haya seguido las protecciones de carga de documentos al cargar un documento desde el que extraer sugerencias. Para obtener más información, consulte [Protecciones de carga de documentos](#document-upload-guardrails) en este artículo.
* El relleno de formulario AI puede rellenar un valor de campo de búsqueda externo. Sin embargo, si el campo de búsqueda externo depende de un campo de fórmula, la API no puede recuperar las opciones del campo con precisión y no rellenará ese valor de campo.


