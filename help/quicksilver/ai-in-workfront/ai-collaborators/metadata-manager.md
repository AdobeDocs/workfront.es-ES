---
user-type: administrator
product-area: system-administration;setup
title: Administrador de metadatos
description: Descubra cómo el administrador de metadatos, un colaborador de IA creado previamente, sugiere metadatos de imagen en los que se puede buscar y luego los aplica después de la aprobación del usuario.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 7%
---
# Administrador de metadatos

<div class="preview">La información de esta página hace referencia a funcionalidades que aún no están disponibles de forma general. Solo está disponible en el entorno de vista previa para todos los clientes.</div>

El administrador de metadatos es un colaborador de IA creado previamente que ayuda a los equipos de marketing a encontrar, etiquetar y etiquetar documentos mientras el trabajo está en curso en lugar de más adelante en el proceso. Sugiere metadatos de imagen en los que se pueden buscar y luego los aplica después de la aprobación del usuario.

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
   <td><p>Debe ser administrador de [!UICONTROL System Administrator] o de grupo para configurar el Administrador de metadatos.</p><p>No se requiere un nivel de acceso determinado para utilizar el Administrador de metadatos.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

* Un administrador de Workfront debe habilitar el administrador de metadatos para poder utilizarlo.
* Su organización debe utilizar la nueva experiencia Documentos. Para obtener más información, consulte [Información general sobre el almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Su organización debe tener Adobe CX Coworker habilitado. Para obtener más información, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Debe tener suficientes créditos de CX Enterprise Coworker para realizar las operaciones que utiliza el administrador de metadatos.

## Configuración del administrador de metadatos

Para activar el Administrador de metadatos:

{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. Haga clic en **Nuevo colaborador** en la esquina superior derecha de la pantalla.
1. En la página **Agregar colaborador**, en el área **Listo para usar**, active la opción **Administrador de metadatos**.

Para obtener más información sobre la página Agregar colaborador, consulte [Configurar un colaborador en el entorno de vista previa](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Uso del Administrador de metadatos

El Administrador de metadatos está disponible al cargar un documento. Los usuarios deben almacenarlo en déclencheur desde la barra de herramientas.

Para generar metadatos:

1. Vaya a la lista de documentos que contiene los documentos para los que desea generar metadatos.
1. Haga clic en para seleccionar cada documento cuyos metadatos desee generar.
1. En la barra azul cerca de la parte inferior de la pantalla, haga clic en **Generar metadatos**.

   Se generan metadatos para los documentos. El administrador de metadatos adjunta un formulario personalizado al documento y agrega una actualización al documento que describe los metadatos agregados.

   Además, se publica un comentario en el área Actualizaciones del objeto principal al que pertenecen los documentos. Esta actualización enumera los vínculos a los documentos afectados y etiqueta al usuario que ejecutó la generación de metadatos.

1. Vea los metadatos publicados en la actualización del documento.

1. Para ajustar o refinar los metadatos, responda a la actualización publicada en el documento. El administrador de metadatos realizará una acción en función de su respuesta.

