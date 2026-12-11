---
user-type: administrator
product-area: system-administration;setup
title: Generador de resumen de contexto
description: Obtenga información sobre cómo el generador de resumen de contexto, un colaborador de IA creado previamente, resume un registro de Workfront Planning y publica el resumen como una actualización de sus objetos de Workfront conectados.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 16%
---
# Generador de resumen de contexto

<div class="preview">La información de esta página hace referencia a funcionalidades que aún no están disponibles de forma general. Solo está disponible en el entorno de vista previa para todos los clientes.</div>

El generador de resumen de contexto es un colaborador de IA creado previamente que resume un registro de Workfront Planning y publica el resumen como una actualización de sus objetos de Workfront conectados. Cada vez que resume el registro de Planning, el objeto conectado recibe una actualización sobre los cambios. Esto mantiene una breve información que fluye hacia abajo para que el contexto no se pierda entre Workfront Planning y Workfront.

Para obtener más información sobre los colaboradores de IA pregenerados, consulte [Configuración de colaboradores de IA pregenerados](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] paquete</td> 
   <td><p>Cualquier paquete de flujo de trabajo y cualquier paquete de Planning</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licencia</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configuraciones de nivel de acceso</td> 
   <td><p>Debe ser administrador de [!UICONTROL System Administrator] o de grupo para habilitar el generador de resumen de contexto.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

* Debe habilitarse el generador de resumen de contexto para poder utilizarlo.

  Para obtener instrucciones, consulte [Conectar registros](/help/quicksilver/planning/records/connect-records.md)
* Un objeto de Workfront debe estar conectado a un registro de Workfront Planning antes de que el generador de resumen de contexto pueda actualizar ese objeto con cambios en el registro.
* Su organización debe tener Adobe CX Coworker habilitado. Para obtener más información, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Debe contar con créditos CX Enterprise Coworker suficientes para realizar las operaciones que utiliza el generador de resumen de contexto.

## Activación del resumen de contexto

Para activar el generador de resumen de contexto:

{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. Haga clic en **Nuevo colaborador** en la esquina superior derecha de la pantalla.
1. En la página **Agregar colaborador**, en el área **Listo para usar**, active la opción **Resumen de contexto**.

Para obtener más información sobre la página Agregar colaborador, consulte [Configurar un colaborador en el entorno de vista previa](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Uso del resumen de contexto

{{step1-to-planning}}

1. Haga clic en el espacio de trabajo cuyos registros desee conectar.

   El espacio de trabajo se abre y los tipos de registro se muestran como tarjetas.
1. Haga clic en la tarjeta de un tipo de registro para abrir la página del tipo de registro.
1. Haga clic en la casilla de verificación situada junto al registro que desee resumir.
1. Haga clic en **Resumir actualizaciones** en la barra azul de la parte inferior de la pantalla.

El resumen, incluidos los cambios realizados desde el último, aparece en el área Actualizaciones del objeto de Workfront.
