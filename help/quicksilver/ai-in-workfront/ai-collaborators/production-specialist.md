---
user-type: administrator
product-area: system-administration;setup
title: Especialista en producción
description: Descubra cómo el especialista en producción, un colaborador de IA creado previamente, cambia el tamaño de las imágenes cargadas según las especificaciones de la descripción de la tarea.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 8%
---
# Especialista en producción

<div class="preview">La información de esta página hace referencia a funcionalidades que aún no están disponibles de forma general. Solo está disponible en el entorno de vista previa para todos los clientes.</div>

El especialista en producción es un colaborador de IA creado previamente que produce imágenes en todos los tamaños que necesite, de modo que los diseñadores no tienen que cambiar su tamaño manualmente. Redimensiona las imágenes cargadas según las especificaciones de la descripción de la tarea.

Para obtener más información sobre los colaboradores de IA pregenerados, consulte [Configuración de colaboradores de IA pregenerados](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] paquete</td> 
   <td><p>Select, Prime o Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licencia</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configuraciones de nivel de acceso</td> 
   <td><p>Debe ser administrador de [!UICONTROL System Administrator] o de grupo para configurar el especialista en producción.</p><p>No se requiere un nivel de acceso determinado para utilizar el especialista en producción.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* Un administrador de Workfront debe habilitar el especialista en producción para poder utilizarlo.
* Su organización debe utilizar la nueva experiencia Documentos. Para obtener más información, consulte [Información general sobre el almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Su organización debe tener derechos de Adobe Firefly y créditos de Adobe Firefly.
* Su organización debe tener Adobe CX Coworker habilitado. Para obtener más información, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Debe tener suficientes créditos de CX Enterprise Coworker para realizar las operaciones que usa el especialista en producción.

## Configuración del especialista en producción

Para activar el especialista en producción:

{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. Haga clic en **Nuevo colaborador** en la esquina superior derecha de la pantalla.
1. En la página **Agregar colaborador**, en el área **Listo para usar**, active la opción **Especialista en producción**.

Para obtener más información sobre la página Agregar colaborador, consulte [Configurar un colaborador en el entorno de vista previa](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Uso del especialista en producción

Para que el especialista en producción cree versiones redimensionadas de una o varias imágenes:

1. Cree una tarea.
1. En el campo **Descripción** de la tarea, escriba las dimensiones de cada imagen y cualquier otro detalle que necesite el especialista en producción.
1. En el área **Documentos** de la tarea, adjunte la imagen o imágenes cuyo tamaño desee cambiar.
1. Realice una de las siguientes acciones:

   * Asigne el especialista en producción a la tarea. Para obtener información acerca de cómo asignar un colaborador a una tarea, vea [Usar agentes de trabajo](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).
   * En el área **Actualizaciones** de la tarea, escriba **@**, seleccione el especialista en producción y, a continuación, envíe la actualización.

   El especialista en producción tarda de 3 a 5 minutos en ejecutarse y publica su estado en el área de Actualizaciones.

1. (Condicional) Si el especialista en producción requiere más información, se publica en el área Actualizaciones. Responda a la publicación con la información solicitada.

   Los especialistas en producción detallan los cambios planificados en las imágenes del área de Actualizaciones.

   A continuación, el especialista en producción crea versiones con el tamaño modificado de la imagen adjunta en los tamaños enumerados en la tarea.
