---
user-type: administrator
product-area: system-administration;setup
title: Revisor de solicitudes
description: Obtenga información sobre cómo el revisor de solicitudes, un colaborador de IA creado previamente, comprueba las solicitudes para detectar información que falte, que no sea clara o incoherente.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 4122da6486db9acb0d3cddb9b6bd39cbc6fd8198
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 5%
---
# Revisor de solicitudes

<div class="preview">La información de esta página hace referencia a funcionalidades que aún no están disponibles de forma general. Solo está disponible en el entorno de vista previa para todos los clientes.</div>

El revisor de solicitudes es un colaborador de IA creado previamente que comprueba los detalles, los formularios personalizados y los archivos adjuntos de las solicitudes en busca de información que falte, que no sea clara o incoherente. Publica comentarios o realiza cambios con la aprobación del usuario.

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
   <td><p>Debe ser administrador de [!UICONTROL System Administrator] o de grupo para configurar el revisor de solicitudes.</p><p>No se requiere un nivel de acceso determinado para utilizar el Revisor de solicitudes.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

* Su organización debe tener Adobe CX Coworker habilitado. Para obtener más información, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Debe contar con suficientes créditos de CX Enterprise Coworker para realizar las operaciones que utiliza el revisor de solicitudes.

## Configuración del revisor de solicitudes

{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. Haga clic en **Nuevo colaborador** en la esquina superior derecha de la pantalla.
1. En la página **Agregar colaborador**, en **Colaboradores nativos de Adobe**, haga clic en **Revisor de solicitudes**.
1. En el campo **Nombre de colaborador de IA**, escriba un nombre para el colaborador. Este es el nombre que aparece en la lista de usuarios asignados disponibles en una tarea.
1. En el campo **Descripción del colaborador de IA**, escriba una descripción del propósito del colaborador o de las acciones que realiza.
1. En el campo **Nivel de acceso**, seleccione un nivel de acceso para este colaborador. Este nivel de acceso controla lo que puede hacer el colaborador, del mismo modo que un nivel de acceso controla lo que un usuario puede hacer.
1. (Opcional) En el campo **Grupos**, seleccione los grupos a los que estará asociado el colaborador.

   >[!NOTE]
   >
   >Si es administrador de un grupo, este campo sólo muestra los grupos para los que es administrador. Los administradores de grupo deben seleccionar al menos un grupo.

1. En el área **Déclencheur**, revise cuándo comienza el colaborador con las tareas o problemas a los que está asignado. De forma predeterminada, el colaborador se inicia cuando se le asigna y el trabajo está listo para iniciarse. Para cambiar esto, haga clic en el icono **Editar** y seleccione un déclencheur. Para obtener más información, haga clic en **Cómo funcionan estos déclencheur**.
1. Haga clic en **Guardar**.

   >[!NOTE]
   >
   >No es necesario que proporcione credenciales de plataforma externa para el Revisor de solicitudes. Después de encenderlo, se tarda unos 30 segundos en aprovisionar. Se muestra un control de número hasta que el colaborador esté listo.

Para obtener más información acerca de la página Agregar colaborador y otros tipos de colaboradores, vea [Configurar un colaborador en el entorno de vista previa](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Uso del revisor de solicitudes

Para que el revisor de solicitudes compruebe una solicitud:

1. Vaya a la solicitud que desea revisar.
1. Asigne el Revisor de solicitudes a la solicitud. Para obtener información acerca de cómo asignar un colaborador, vea [Usar agentes de trabajo](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

   El revisor de solicitudes publica sus resultados en el área **Actualizaciones** de la solicitud. La información de la lista de resultados falta o no coincide.
1. (Opcional) Responda al mensaje del revisor de solicitudes en el área de **Actualizaciones**.

   El revisor de solicitudes actualiza la solicitud según la respuesta.
