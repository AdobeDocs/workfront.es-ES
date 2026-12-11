---
user-type: administrator
content-type: tips-tricks-troubleshooting
product-area: system-administration;user-management
navigation-topic: tips-tricks-troubleshooting-setup-admin
title: 'Mensaje de error: error de autenticación de SAML 2.0: no se encontró el identificador de usuario'
description: Cuando se utiliza SAML 2.0, el error "No se encontró el identificador de usuario con error de autenticación SAML 2.0" significa que no se pasa un ID UID o NAME desde las reglas de notificación de ADFS.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 9467cdff-7965-49ba-ac13-ed79c496a725
TQID: 'https://experienceleague.adobe.com/YxLEE1OvD-Wo3FSd5ewXMfijsTaCjjCjzAx-EWWlBPE'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '225'
ht-degree: 15%
---
# Mensaje de error: Error de autenticación de SAML 2.0: Identificador de usuario no encontrado

## Problema

Recibo este error al usar SAML 2.0: &quot;Error de autenticación de SAML 2.0: no se encontró el identificador de usuario&quot;.

## Causa

Esto sucede cuando no se pasa un **UID** o **ID. DE NOMBRE** desde las **reglas de notificación de ADFS**.

En ADFS, la **confianza de usuario de confianza** necesita tener una **regla de reclamación** que pase un **UID** o un valor de **NAME ID**. Cuando ejecuta una conexión de prueba **[!DNL Workfront]**, debería mostrarla si se realiza correctamente.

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
   <td><p>Estándar</p>
       <p>Plan</p></td>
  </tr> 
  <tr> 
   <td>Configuraciones de nivel de acceso</td> 
   <td>[!UICONTROL System Administrator]</td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Solución

1. Al editar la **[!UICONTROL INFORMACIÓN DE ADFS]**, en **[!UICONTROL Confianzas de usuario de confianza]** > Objeto de Select >**[!UICONTROL Editar reglas de notificación]**.

1. El **[!UICONTROL atributo LDAP]** (columna izquierda) debe tener **[!UICONTROL direcciones de correo electrónico]** (o cualquier identificador único).

1. El **[!UICONTROL tipo de notificación saliente]** (columna derecha) debe ser **[!UICONTROL identificador de nombre]**.

   >[!NOTE]
   >
   >No tiene que tener las direcciones de correo electrónico de atributos LDAP. Se puede usar cualquier identificador único que identifique al usuario, pero debe pasarse a [!DNL Adobe Workfront] como **NAME ID**.
