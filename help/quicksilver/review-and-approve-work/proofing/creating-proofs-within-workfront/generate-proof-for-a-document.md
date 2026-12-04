---
product-area: documents
navigation-topic: create-proofs-within-workfront
title: Crear una prueba para este documento
description: Puede generar una prueba para un documento en el momento en que lo esté cargando en Workfront. También puede generar una prueba para un documento ya cargado en Adobe Workfront o para una nueva versión de una prueba ya cargada en Workfront.
author: Courtney
feature: Digital Content and Documents
exl-id: 609e95fa-1fb3-4cc4-9ee8-403fd2f30e10
TQID: 'https://experienceleague.adobe.com/Pn0eWLEK9gi1eqztoZCg-aR9s7zm60M-SLkRudYGdnU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9405aecd5043a8e626e5999461c28f08f81ae249
workflow-type: tm+mt
source-wordcount: '651'
ht-degree: 92%
---
# Crear una prueba para este documento

<!-- Audited: 1/2024 -->

Puede generar una prueba para un documento en el momento en que lo esté cargando en Workfront.

También puede generar una prueba para un documento ya cargado en Adobe Workfront o para una nueva versión de una prueba ya cargada en Workfront.

<!--
If a proof fails to generate after following the steps described in the following sections, see [Troubleshoot proof creation failures](../../../review-and-approve-work/proofing/tips-tricks-and-troubleshooting/troubleshooting-proof-creation-failures.md).
-->

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Paquete de Adobe Workfront</td> 
   <td> 
   <p>Cualquiera </p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licencia de Adobe Workfront</td> 
   <td> 
   <p>Estándar</p>
   <p>Trabajo o plan</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Perfil de permiso de prueba </td> 
   <td>Administrador o superior</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configuraciones de nivel de acceso</td> 
   <td> <p>Acceso de edición a documentos</p> </td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Cargar un documento y crear una prueba

1. Vaya al proyecto, tarea o problema en el que desea crear una nueva prueba.
1. Haga clic en la pestaña **Documentos**.
1. Haga clic en el icono Documentos ![Documentos](assets/document-icon.png) en el panel izquierdo.
1. Haga clic en **Añadir nuevo** y, a continuación, haga clic en **Prueba** en el menú que aparece.

   >[!TIP]
   >
   >Puede habilitar la configuración **Generar revisiones automáticamente al cargar documentos** en su perfil de usuario para automatizar este proceso. Para obtener más información, consulte [Configurar mis opciones](../../../workfront-basics/manage-your-account-and-profile/configuring-your-user-profile/configure-my-settings.md). <br>
   >Esta configuración no funciona si el documento se carga en una carpeta vinculada a Adobe Experience Manager Assets. Para obtener más información, consulte [Probar un recurso vinculado para Experience Manager Assets o Assets Essentials](/help/quicksilver/documents/adobe-workfront-for-experience-manager-assets-essentials/proof-linked-asset-aem.md).

1. En la página **Nueva prueba** que aparece, puede

   * [Crear una prueba avanzada con un flujo de trabajo básico](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [Crear una revisión avanzada con un flujo de trabajo automatizado](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## Cargar un documento y crear una nueva versión de una prueba

1. Vaya al proyecto, tarea o problema en el que desea crear una nueva versión de una prueba existente.
1. Haga clic en la pestaña **Documentos**.
1. Seleccione el documento en el que desea añadir una nueva versión.
1. Haga clic en **Añadir nuevo** > **Versión** > **Prueba**.
1. En la página **Nueva versión de prueba** que aparece, puede

   * [Crear una prueba avanzada con un flujo de trabajo básico](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [Crear una revisión avanzada con un flujo de trabajo automatizado](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## Utilice arrastrar y soltar para generar una prueba sencilla para una nueva versión

Puede arrastrar y soltar un documento desde el sistema de archivos (como el escritorio) para crear una nueva prueba o una nueva versión de una prueba existente. La prueba contiene la siguiente configuración, en función de si va a crear una nueva prueba o una nueva versión:

* **Nueva prueba:** crea una prueba simple que se comparte solamente con usted. Puede modificar la configuración del recurso compartido una vez que se haya creado la prueba tal como se describe en [Editar la configuración de una revisión](../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md).

* **Nueva versión de revisión existente:** crea una nueva versión con la misma configuración de revisión que la versión anterior.

Para generar una nueva prueba o una nueva versión de prueba mediante arrastrar y soltar:

1. Asegúrese de que las pruebas estén configuradas para generarse automáticamente, tal como se describe en.
1. Continúe con  [Añadir documentos a Adobe Workfront desde su sistema de archivos](../../../documents/adding-documents-to-workfront/add-documents-from-file-system.md), donde se explica el método de arrastrar y soltar para añadir documentos. 

## Crear una prueba para este documento

1. Vaya al proyecto, tarea o problema donde desee la prueba y, a continuación, haga clic en la sección **Documentos**.
1. Pase el puntero por encima del documento y luego haga clic en el vínculo **Crear prueba** que aparece debajo del nombre del documento.

   >[!NOTE]
   >
   >Si tiene la opción **Generar pruebas automáticamente al cargar documentos** habilitada en su perfil de usuario, el sistema crea automáticamente una prueba simple.

1. Seleccione una de las siguientes opciones:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Prueba sencilla</td> 
      <td>Esta opción crea una prueba sin flujo de trabajo adjunto y aplica la configuración de prueba predeterminada. Puede actualizar la configuración de prueba predeterminada o añadir un flujo de trabajo después de crear la prueba. Para obtener más información sobre la configuración de la prueba, consulte <a href="../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md" class="MCXref xref">Editar configuración de prueba</a>.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Prueba avanzada</td> 
      <td> <p>Esta opción le permite configurar un flujo de trabajo Básico o Avanzado y modificar la configuración de prueba de la prueba que cree. Para obtener más información, consulte </p> 
       <ul> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md" class="MCXref xref">Crear una prueba avanzada con un flujo de trabajo básico</a> </p> </li> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md" class="MCXref xref">Crear una prueba avanzada con un flujo de trabajo automatizado</a> </p> </li> 
       </ul> </td> 
     </tr> 
    </tbody> 
   </table>
