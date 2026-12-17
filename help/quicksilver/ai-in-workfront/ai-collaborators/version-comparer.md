---
user-type: administrator
product-area: system-administration;setup
title: Comparador de versiones
description: Descubra cómo el comparador de versiones, un colaborador de IA creado previamente, compara la última versión de un documento con la versión anterior y comenta con un resumen de los cambios.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 8%
---
# Comparador de versiones

<div class="preview">La información de esta página hace referencia a funcionalidades que aún no están disponibles de forma general. Solo está disponible en el entorno de vista previa para todos los clientes.</div>

El comparador de versiones es un colaborador de IA creado previamente que compara dos versiones de un documento para que los equipos de proyecto puedan mover el contenido más rápido en lugar de identificar las diferencias a mano. Compara la última versión del documento con la versión anterior y los comentarios con un resumen de los cambios.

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
   <td><p>Debe ser administrador de [!UICONTROL System Administrator] o de grupo para configurar el comparador de versiones.</p><p>No se requiere un nivel de acceso determinado para utilizar el comparador de versiones.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

* Un administrador de Workfront debe habilitar el comparador de versiones para poder utilizarlo.
* Su organización debe utilizar la nueva experiencia Documentos. Para obtener más información, consulte [Información general sobre el almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Su organización debe tener Adobe CX Coworker habilitado. Para obtener más información, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Debe tener suficientes créditos de CX Enterprise Coworker para realizar las operaciones que usa el comparador de versiones.

## Configurar el comparador de versiones

**Requisito:** El documento debe tener más de una versión.

Para activar el comparador de versiones:

{{step-1-to-setup}}

1. En el panel de navegación izquierdo, haga clic en **Colaboradores de IA**.
1. Haga clic en **Nuevo colaborador** en la esquina superior derecha de la pantalla.
1. En la página **Agregar colaborador**, en el área **Listo para usar**, active la opción **Comparador de versiones**.

Para obtener más información sobre la página Agregar colaborador, consulte [Configurar un colaborador en el entorno de vista previa](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Usar el comparador de versiones

Para comparar versiones de un documento:

1. En una lista de documentos, seleccione el documento cuyas versiones desee comparar.
1. En la barra azul de la parte inferior de la pantalla, haz clic en **Comparar versiones**.

   >[!NOTE]
   >
   >Es posible que tengas que hacer clic en el icono **Más** (tres puntos) de la barra para ver la opción **Comparar versiones**.

El comparador de versiones agrega comentarios en el área **Actualizaciones** con un breve resumen de los cambios.
