---
title: Configurar integraciones de documentos
user-type: administrator
product-area: system-administration;workfront-integrations;setup
navigation-topic: administrator-integrations
description: Como administrador de Adobe Workfront, puede configurar integraciones de documentos para administrar documentos en Workfront.
author: Courtney, Becky
feature: System Setup and Administration, Workfront Integrations and Apps, Digital Content and Documents
role: Admin
exl-id: cf5c4e3d-b45f-46cd-a938-22e412d1c491
TQID: 'https://experienceleague.adobe.com/RUHFPYpCgZq0qAMGB8-Na2olK7uHVtViIcygLUiTkSo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: c4a58f26-aa43-4761-aafe-56f1e034d7d5
    internal-label: Adobe Workfront for Outlook
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '1184'
ht-degree: 8%
---
# Configurar integraciones de documentos

{{highlighted-preview}}

<!-- Audited: 12/2023 -->

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">***DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **</p>
-->

Como administrador de [!DNL Adobe Workfront], puede configurar integraciones de documentos para administrar documentos en [!UICONTROL Workfront]. También puede configurar [!UICONTROL Workfront] para que los documentos se almacenen únicamente en aplicaciones de servicios de documentos y no en el propio [!UICONTROL Workfront]. Para obtener más información, consulte [Actualizar y vincular un documento de [!UICONTROL Workfront] a un proveedor de nube externo](../../documents/adding-documents-to-workfront/link-documents-from-external-apps.md#update-and-link-a-document-from-workfront-to-an-external-cloud-provider) en [Vincular documentos de aplicaciones externas](../../documents/adding-documents-to-workfront/link-documents-from-external-apps.md).

>[!NOTE]
>
>Para permitir la comunicación abierta entre [!DNL Workfront Proof] y los servidores [!DNL Workfront], es posible que tenga que agregar ciertas direcciones IP a la lista de permitidos. Para obtener más información, consulte [Configurar la lista de permitidos del cortafuegos](../../administration-and-setup/get-started-wf-administration/configure-your-firewall.md).

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table>
  <tr>
   <td>Paquete de Adobe Workfront
   </td>
   <td> <p>PRIME o ULTIMATE</p>
    <p>Workflow Ultimate</p>
   </td>
  </tr>
    <tr>
   <td>Licencias de Adobe Workfront
   </td>
   <td>Estándar
   <p>Plan</p>
   </td>
  </tr>
   <tr>
   <td>Configuraciones de nivel de acceso
   </td>
   <td>Debe ser administrador de [!DNL Workfront].
   </td>
  </tr>
</table>

Para obtener más información sobre esta tabla, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++



## Integraciones compatibles

<!--DON'T DELETE, DRAFT OR HIDE THIS SECTION IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->

Puede configurar las siguientes integraciones para administrar documentos:

<!--
   Experience Manager Assets Essentials </p>
   -->

* [!DNL Workfront DAM]

* [!DNL Workfront Proof]

  Vincular pruebas de [!DNL Workfront Proof] le permite hacer que las pruebas creadas originalmente en [!DNL Workfront Proof] estén disponibles en [!DNL Workfront].

* [!DNL Microsoft SharePoint]

  Para obtener información sobre la integración con [!DNL SharePoint], consulte [Configurar la [!DNL SharePoint] integración](../../administration-and-setup/configure-integrations/configure-sharepoint-integration.md).

* Proveedores de documentos de nube de terceros:

  * [!DNL Box]
  * [!DNL Dropbox]
  * [!DNL Dropbox Business]
  * [!DNL WebDAM]
  * [!DNL Microsoft OneDrive]
  * [!DNL Microsoft SharePoint]
  * [!UICONTROL Unidad Google]
  * Quip

  >[!TIP]
  >
  >Puede revisar y aprobar documentos enlazados desde un proveedor de nube externo de la misma manera que revisa y aprueba documentos cargados directamente en [!DNL Workfront].

* Otros proveedores de documentos (mediante integraciones de documentos personalizadas).

Además, puede mejorar su experiencia con documentos de [!DNL Workfront] con integraciones DAM de terceros. Los administradores deben habilitar estas características para que los usuarios puedan vincular el servicio a su cuenta de [!DNL Workfront].

## Configurar integraciones para administrar documentos

{{step-1-to-setup}}

1. En el panel izquierdo, haga clic en **[!UICONTROL Documentos]** > **[!UICONTROL Proveedores de nube].**

1. (Opcional) Para almacenar documentos en una aplicación de servicios de documentos y no en [!DNL Workfront], seleccione **[!UICONTROL Impedir que los usuarios almacenen documentos en [!DNL Workfront]].**

1. Select habilita las integraciones que desea.
1. Haga clic en **[!UICONTROL Guardar]**.

Si está configurando integraciones con [!DNL Workfront DAM], puede permitir que [!DNL Workfront] incluya metadatos con los documentos. Para obtener información acerca de la asignación de metadatos, vea [Configurar la asignación de metadatos](../../administration-and-setup/configure-integrations/set-up-metadata-mapping.md).

## Configurar integraciones de documentos personalizadas

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">(NOTE: ***DON'T DELETE, DRAFT OR HIDE THIS SECTION IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **)</p>
-->

Una integración de documentos personalizada permite a los usuarios de [!DNL Workfront] vincular archivos a [!DNL Workfront] prácticamente desde cualquier sistema, siempre que el sistema funcione con [!DNL Workfront].

Para que la integración personalizada esté disponible para los usuarios de, primero debe crear la integración de. Para obtener información acerca de cómo generar integraciones para usarlas con [!DNL Workfront], consulte [API de Document Webhooks](../../wf-api/doc-wbhks-api/docu-webhook-api.md).

Una vez creada la integración de documentos personalizada, puede ponerla a disposición de los usuarios de su sitio.

{{step-1-to-setup}}

1. En el panel izquierdo, haga clic en **[!UICONTROL Documentos]** > **[!UICONTROL Integración personalizada]**.

1. Haga clic en **[!UICONTROL Agregar integración personalizada]**.
1. Introduzca la siguiente información para configurar la integración:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Name]</td> 
      <td>Nombre de la integración personalizada. Este es el nombre que los usuarios ven al utilizar la integración en Workfront.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL URL de API base] </td> 
      <td>La dirección URL HTTP base o HTTP segura para llamadas a la API. Por ejemplo: <code>https://&lt;documentprovider&gt;.com/api/v2</code></td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Tipo de autenticación]</td> 
      <td> <p>El método de autenticación que se utiliza al realizar llamadas de API autorizadas a la integración personalizada.</p> 
       <ul> 
        <li>Si elige <strong>[!UICONTROL OAuth]</strong>, continúe con el paso 5.</li> 
        <li>Si elige <strong>[!UICONTROL ApiKey]</strong>, continúe con el paso 6.</li> 
       </ul> </td> 
     </tr> 
    </tbody> 
   </table>

1. (Condicional) Si seleccionó la autenticación **[!UICONTROL OAuth]** para el **[!UICONTROL Tipo de autenticación]**, escriba la siguiente información:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Authentication URL]</td> 
      <td>Dirección URL completa que se utiliza para la autenticación de usuarios. [!DNL Workfront] desplaza a los usuarios a esta dirección como parte del proceso de aprovisionamiento de OAuth.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Token Endpoint URL]</td> 
      <td>Dirección de URL de API completa que sirve para recuperar tokens de OAuth.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Client ID]</td> 
      <td>El ID de cliente de OAut para esta integración.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Client Secret]</td> 
      <td>Secreto de cliente de OAut para esta integración.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Parámetros de solicitud]</td> 
      <td> <p>Introduzca valores opcionales que se añadirán a la cadena de consulta de cada llamada de API. Por ejemplo, access_type=offline.</p> <p>Para agregar varios parámetros de solicitud, haga clic en <strong>+Agregar parámetro de solicitud</strong>.</p> </td> 
     </tr> 
    </tbody> 
   </table>

   >[!TIP]
   >
   >El URI de redireccionamiento [!DNL Workfront] que aparece en la parte inferior de la página [!UICONTROL Integración personalizada] enumera el URI usado para registrar esta integración con el proveedor de documentos externo.

1. (Condicional) Si seleccionó la autenticación **[!UICONTROL ApiKey]** para el **[!UICONTROL Tipo de autenticación]**, escriba la clave de API que emitió el proveedor de documentos personalizados.

   [!DNL Workfront] utiliza esta clave de API para realizar llamadas de API autorizadas al proveedor de documentos.

1. (Opcional) <span class="preview">Para habilitar la compatibilidad con archivos de gran tamaño, seleccione **[!UICONTROL Habilitar la carga interrumpida para archivos de gran tamaño]** en la sección **[!UICONTROL Compatibilidad con archivos de gran tamaño]** y, a continuación, introduzca el tamaño máximo del fragmento, en MB, en el campo **[!UICONTROL Umbral de carga interrumpida (MB)]**. Este campo acepta valores de hasta 100 MB. Cuando se habilita, los archivos de más de 25 MB se cargan en fragmentos de este tamaño en lugar de en una sola solicitud.</span>

1. Haga clic en **[!UICONTROL Guardar]** para crear la integración.

## Uso de integraciones de documentos

Para obtener información acerca de cómo los usuarios pueden utilizar la revisión, vea [Crear revisiones](../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-proofs-in-wf.md).

Para obtener información sobre cómo los usuarios pueden usar integraciones de documentos de terceros después de configurarlas, consulte [Enlazar documentos desde aplicaciones externas](../../documents/adding-documents-to-workfront/link-documents-from-external-apps.md).

### Configurar [!DNL Workfront] para enviar metadatos a [!UICONTROL [!DNL Workfront] DAM] {#configure-workfront-to-send-metadata-to-workfront-dam}

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">(NOTE: ***DON'T DELETE, DRAFT OR HIDE THIS SECTION IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **) </p>
-->

Al enviar un documento de [!DNL Workfront] a [!DNL Workfront DAM], también puede enviar información asociada con ese documento. La información sobre el documento se ha asignado a [!DNL Workfront DAM] como metadatos.

La información se asigna en una sola dirección, de [!DNL Workfront] a [!DNL Workfront DAM] y se transfiere solamente cuando el documento se carga a [!DNL Workfront DAM]. Cualquier cambio futuro en los campos de Workfront no actualizará los campos de metadatos en [!DNL Workfront DAM] después de que ya se haya cargado el documento.\
Puede asignar el mismo campo [!DNL Workfront] a varios campos [!DNL Workfront DAM], pero no puede usar el mismo campo [!DNL Workfront DAM] para varios campos [!DNL Workfront].

Si debe configurar varios campos [!DNL Workfront] para exportarlos a un campo [!DNL Workfront DAM], cree primero un campo personalizado calculado en [!DNL Workfront] para mostrar todos los campos personalizados individuales de un objeto. A continuación, asigne el campo [!DNL Workfront] calculado a un campo [!DNL Workfront DAM].\
Para obtener más información sobre los campos personalizados calculados, consulte [Añadir campos calculados a un formulario](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md).

La asignación afecta a todos los documentos cargados por cualquier usuario de [!DNL Workfront] a [!UICONTROL Workfront] DAM.

Como administrador de [!DNL Workfront], debe habilitar [!DNL Workfront DAM] en Workfront para poder asignar los campos para el proceso de asignación de metadatos.

Para configurar [!DNL Workfront] para enviar metadatos a [!DNL Workfront DAM]:

{{step-1-to-setup}}

1. Haga clic en **[!UICONTROL Documentos]** > **[!UICONTROL Asignación de metadatos]**.

1. En el campo **[!UICONTROL Campo de Source de Select para la asignación]**, empiece a escribir el nombre del campo de Workfront que desea asignar a [!DNL Workfront DAM] y, a continuación, selecciónelo cuando lo vea en la lista.
1. En el **[!UICONTROL Campo de destino de Select para la asignación]**, seleccione el campo [!DNL Workfront DAM] que desee rellenar con la información del campo [!DNL Workfront] seleccionado.

   >[!NOTE]
   >
   > Todos los documentos enviados a [!DNL Workfront DAM] por usuarios que tienen derechos para hacerlo tienen sus metadatos actualizados con los campos de [!DNL Workfront] asignados aquí, cuando se cargan en [!DNL Workfront DAM].

1. Haga clic en **[!UICONTROL Add Mapping]**.

1. Continúe agregando más [!UICONTROL campos de Workfront] y los [!DNL Workfront DAM] campos correspondientes.

### Eliminar campos asignados

{{step-1-to-setup}}

1. Expanda **[!UICONTROL Documentos]** y, a continuación, haga clic en **[!UICONTROL Asignación de metadatos]**.

1. En la lista de campos, seleccione cualquiera de los campos que desee eliminar de la asignación de metadatos.
1. Haga clic **[!UICONTROL eliminar]**.

   Los campos se quitan de la asignación de metadatos y la información que contienen no se transfiere a [!DNL Workfront DAM] con los documentos cargados.


## Limitaciones

### Integración con Google Drive

* Cuando se agrega una carpeta vinculada a Workfront, los archivos de la carpeta ya no se agregan automáticamente.
  * Puede agregar la carpeta de Google a Workfront sin los archivos y, a continuación, agregar los archivos individuales a Workfront. Los archivos se agregan automáticamente a la carpeta Google en Workfront.
    O
  * Puede crear una carpeta de documentos en Workfront y, a continuación, seleccionar todos los archivos de la carpeta de Google y agregarlos a la carpeta de Workfront.


* La integración de documentos de Google Drive permite agregar archivos desde el área Mi unidad de Google Drive. No puede agregar carpetas o imágenes desde una unidad compartida. Más información sobre [Unidades compartidas de Google](https://support.google.com/a/users/answer/7212025?hl=en).
