---
user-type: administrator
product-area: system-administration;setup
title: Configuración de colaboradores de IA pregenerados
description: Como administrador de Adobe Workfront, puede configurar los colaboradores de IA creados previamente desde Adobe, como el revisor de solicitudes, como agentes de trabajo que los usuarios pueden asignar a tareas y problemas.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '756'
ht-degree: 5%
---
# Configuración de colaboradores de IA pregenerados

<div class="preview">La información resaltada en esta página hace referencia a funcionalidades que aún no están disponibles de forma general. Solo está disponible en el entorno de vista previa para todos los clientes.</div>

## Información general

Los colaboradores de IA creados previamente son agentes de trabajo listos para usar de Adobe que están configurados para hacer un trabajo específico, como comprobar solicitudes de información que falta. Están disponibles como agentes de trabajo nativos de Adobe, por lo que no es necesario configurar un agente en una plataforma externa ni proporcionar credenciales de plataforma externa.

Al configurar un agente de trabajo, se selecciona un Collaborator creado previamente como origen del agente. A continuación, puede asignar un nombre al agente de trabajo, establecer su nivel de acceso y elegir las acciones que puede realizar. Los usuarios asignan el agente de trabajo configurado a tareas o problemas de la misma manera que asignan cualquier otro agente de trabajo. Los usuarios no necesitan saber que el agente es un Collaborator creado previamente.

Para obtener más información acerca de los agentes de trabajo y otros tipos de colaboradores de IA, consulte [Configurar colaboradores de IA](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md).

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
   <td>[!UICONTROL Administrador del sistema] o Administrador de grupo</td> 
  </tr> 
  </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## Requisitos previos

Su organización debe tener Adobe CX Coworker habilitado. Para obtener más información, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

## Configuración de un colaborador de IA creado previamente

### En el entorno de producción

Puede configurar un colaborador de IA creado previamente al configurar un agente de trabajo. En el área **Elegir el origen del agente**, seleccione **Adobe Native** y, a continuación, seleccione el Collaborator generado previamente que desee utilizar en la lista siguiente.

Para ver los pasos completos, consulte [Configurar un agente de trabajo en el entorno de producción](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront).

### En el entorno de vista previa

<div class="preview">

Activa un colaborador de IA creado previamente desde la página **Agregar colaborador**. En **Colaboradores nativos de Adobe**, haga clic en el colaborador que desee configurar, como **Revisor de solicitudes** o **CX Enterprise Coworker**. Algunos colaboradores creados previamente se enumeran en **Listo para usar**, donde se activan mediante un conmutador.

Para ver los pasos de las áreas Detalles y Déclencheur, consulte [Configuración de un colaborador en el entorno de vista previa](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

</div>

Una vez configurado el Collaborator, los usuarios podrán asignarlo a tareas o problemas. Para obtener más información, vea [Usar agentes de trabajo](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

## Colaboradores de IA creados previamente disponibles

### CX Enterprise Coworker {#cx-enterprise-coworker}

Utiliza Adobe CX Enterprise Coworker para satisfacer las solicitudes de trabajo.

Para obtener más información, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

### Revisor de solicitudes {#request-reviewer}

El revisor de solicitudes comprueba los detalles, los formularios personalizados y los archivos adjuntos de las solicitudes en busca de información que falte o sea incoherente. Publica comentarios o realiza cambios con la aprobación del usuario.

Para obtener más información, consulte [Revisor de solicitudes](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md).

>[!NOTE]
>
>Puede asignar el revisor de solicitudes a una regla de enrutamiento cuando se crea la regla, pero no puede asignarla posteriormente.

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## Preparado para usar los colaboradores de IA

<div class="preview">

Los siguientes colaboradores de IA están listos para usar. En la página **Agregar colaborador**, en el área **Listo para usar**, active la opción para el colaborador que desee usar.

### Generador de resumen de contexto {#context-summarizer}

El resumen de contexto resume los cambios realizados en un registro de Workfront Planning y publica el resumen en los proyectos conectados de ese registro. Mantiene información breve fluyendo río abajo para que el contexto no se disperse. Ayuda a los jefes de registro y a los jefes de proyecto a mantener actualizado el equipo de proyecto sin necesidad de escribir informes.

Requisitos: Un proyecto de Workfront y un proyecto de Workfront Planning deben estar conectados a un registro de Planning. El generador de resumen de contexto debe activarse para ejecutarse.

Para obtener más información, consulte [Resumen de contexto](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md).

### Especialista en producción {#production-specialist}

El especialista en producción produce imágenes en todos los tamaños que necesite, por lo que los diseñadores no tienen que cambiar su tamaño manualmente. Redimensiona las imágenes cargadas según las especificaciones de la descripción de la tarea.

Requisito: los usuarios deben asignar el especialista en producción a una tarea o un problema.

Para obtener más información, consulte [Especialista en producción](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md).

### Comparador de versiones {#version-comparer}

El comparador de versiones compara dos versiones de un documento para que los equipos de proyecto puedan mover el contenido más rápido en lugar de ver las diferencias a mano. Compara la última versión del documento con la versión anterior y los comentarios con un resumen de los cambios.

Requisito: el documento debe tener más de una versión.

Para obtener más información, consulte [Comparador de versiones](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md).

### Administrador de metadatos {#metadata-manager}

El administrador de metadatos ayuda a los equipos de marketing a encontrar, etiquetar y etiquetar documentos mientras el trabajo está en curso en lugar de más adelante en el proceso. Sugiere metadatos de imagen en los que se pueden buscar y luego los aplica después de la aprobación del usuario.

Requisito: el administrador de metadatos está disponible al cargar un documento. Los usuarios deben almacenarlo en déclencheur desde la barra de herramientas.

Para obtener más información, consulte [Administrador de metadatos](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md).

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
