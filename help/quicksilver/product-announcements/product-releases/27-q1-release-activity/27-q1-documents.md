---
title: Mejoras en los documentos del primer trimestre de 2027
description: Mejoras en los documentos del primer trimestre de 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: ff4e9e992a9f0cb216bc788a5811e7a34fb51f1b
workflow-type: tm+mt
source-wordcount: '624'
ht-degree: 4%
---

# Mejoras en los documentos del primer trimestre de 2027

Esta página describe las mejoras realizadas en los documentos con la versión del primer trimestre de 2027 en el entorno de vista previa. Estas mejoras estarán disponibles en el entorno de producción, como se ha indicado.

Para obtener una lista de todos los cambios disponibles en este punto del ciclo de la versión del primer trimestre de 2027, consulte [Información general de la versión del primer trimestre de 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Delegar aprobaciones de documentos unificados

>[!NOTE]
>
>Vista previa: 3 de diciembre de 2026
>Versión rápida de producción: 17 de diciembre de 2026
>Producción para todos: 21 de enero de 2027

Ahora puede delegar las aprobaciones de documentos unificadas a otro usuario, que puede aprobar, rechazar o marcar las revisiones completadas en su nombre durante el período de delegación. Las decisiones delegadas muestran ambos nombres en el flujo de trabajo de aprobación, por lo que está claro quién tomó cada decisión.

Las aprobaciones de documentos y pruebas heredadas siguen sin ser compatibles.

Para obtener más información, consulte [Delegar solicitud de aprobación](/help/quicksilver/review-and-approve-work/manage-approvals/delegate-approval-requests.md).

## Evaluar los escenarios de Workfront Fusion para el almacenamiento en la nube de Adobe y la revisión y aprobación unificadas

>[!NOTE]
>
>Se trata de una herramienta de evaluación de migración de autoservicio. No se ha lanzado la funcionalidad de Workfront y no cambia Workfront ni sus escenarios.


Ahora puede utilizar la habilidad de evaluación de la migración a Fusion para averiguar cuál de sus escenarios de Workfront Fusion necesita actualizaciones antes de pasar a una versión de Workfront que admita el almacenamiento en la nube de Adobe y la revisión y aprobación unificadas.

La aptitud se ejecuta en una plataforma independiente compatible, como Claude, ChatGPT o Copilot, y lee sus escenarios a través del servidor MCP de Adobe Workfront Fusion. Para cada escenario afectado, se explica qué debe cambiar y qué hacer a continuación.

Importante: La aptitud es una herramienta de migración y no cambia Workfront ni sus situaciones.

Para obtener más información, consulte [Actualizar escenarios de Workfront Fusion para una revisión y aprobación unificadas](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/fusion-remediation-for-unified-approvals.md).

## Nuevas funciones en Adobe Cloud Drive v1.2.0

>[!NOTE]
>
>Vista previa: 25 de noviembre de 2026
>Versión rápida de producción: 25 de noviembre de 2026
>Producción para todos: 25 de noviembre de 2026
>[!BADGE Versión simultánea]{type=Neutral}
>[!BADGE Flujo de trabajo Ultimate]{type=Informative}

Adobe Cloud Drive v1.2.0 presenta nuevas formas de cargar archivos, administrar la sincronización y trabajar con el contenido de la nube:

* **Cargar a la nube (carga directa):** Haga clic con el botón secundario en un archivo del Finder o del Explorador de archivos para cargarlo directamente en un proyecto del almacenamiento en la nube de Adobe, sin copiarlo primero a la carpeta Adobe Cloud Drive. Monitorice el progreso en la sección Carga directa de la actividad de sincronización.
* **Pausar y reanudar la sincronización:** Pausar Adobe Cloud Drive en una conexión lenta o con contador y reanudarla cuando esté listo.
* **Historial de versiones:** Examine las versiones guardadas en la nube de un archivo, edite los nombres y las descripciones de las versiones y vuelva a una versión anterior.
* **Administrar almacenamiento local:** Supervisar el uso del disco local, establecer un límite de almacenamiento y ver los archivos marcados como Siempre en este dispositivo.
* **Actividad de sincronización:** Revisa las cargas, descargas y cambios recientes e identifica los elementos que no se pudieron sincronizar.
* **Abrir en Workfront:** Abrir la ubicación de Workfront de un elemento directamente desde el Finder, el Explorador de archivos o la Actividad de sincronización.

Para obtener más información, consulte [Usar Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md) y [Solucionar problemas de Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/troubleshoot-adobe-cloud-drive.md).

<!--

## Consistent review and approval buttons across documents

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

Review and approval buttons now look and work the same everywhere you review documents: My approvals widget in Home, Document summary panel, the Document Details page, and the document preview page.

In addition to a new look and feel, some buttons have new names:

| Previous name | New name |
| --- | --- |
| Open proof | Open viewer |
| Review and approve | Make decision |
| Complete my review | Complete review |
| Open in Frame.io | Open viewer |

For more information, see [Review and approve documents](/help/quicksilver/documents/review-and-approve-documents.md).

-->

<!--

## Turn the Approved with changes decision on or off

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

If your organization uses Adobe cloud storage, System Administrators can now turn the "Approved with changes" decision on or off for document approvals. When it's on, reviewers see three decisions (Approved, Approved with changes, and Needs Work) in both the Workfront approval interface and the Frame.io viewer. When it's off, reviewers see only Approved and Needs Work.

The setting lives on the Approval Settings page in Setup, and a live preview on that page shows exactly which decisions reviewers currently see.

For more information, see [Configure the Approved with changes decision](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/configure-approved-with-changes.md).

-->

## Configurar notificaciones unificadas por correo electrónico de revisión y aprobación


>[!NOTE]
>
>Vista previa: 5 de noviembre de 2026
>Versión rápida de producción: 12 de noviembre de 2026
>Producción para todos: 21 de enero de 2027

Ahora puede configurar notificaciones de correo electrónico de revisión y aprobación unificadas. Workfront siempre ha enviado estos correos electrónicos, pero hasta ahora no se podían configurar. Ahora hay 18 notificaciones agrupadas como Aprobaciones unificadas y activas de forma predeterminada. Los administradores de Workfront pueden activarlos o desactivarlos para todos los usuarios en la configuración y los usuarios pueden administrarlos en sus perfiles.

Como parte de esta actualización, las líneas de asunto de los correos electrónicos para estas notificaciones cambian ligeramente. Las líneas de asunto ahora llevan al resultado, como &quot;Se necesita su aprobación para {Document}&quot;. Las notificaciones sobre el resultado general de una aprobación comienzan con &quot;Decisión final&quot;, para que pueda distinguirlas de la decisión de un aprobador individual.

Para obtener más información, consulte [Configurar notificaciones de los eventos para todos los usuarios del sistema](/help/quicksilver/administration-and-setup/manage-workfront/emails/configure-event-notifications-for-everyone-in-the-system.md).
