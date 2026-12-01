---
product-area: documents
navigation-topic: approvals
title: Actualización de escenarios de Workfront Fusion para una revisión y aprobación unificadas
description: Haga un inventario, clasifique y corrija los escenarios de Workfront Fusion basados en las pruebas de Workfront heredadas a medida que su organización adopta el almacenamiento en la nube de Adobe y la revisión y aprobación unificadas.
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 090bfa3ad1685d5f760abd7ddb0763290a4e9304
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 0%
---
# Actualización de escenarios de Workfront Fusion para una revisión y aprobación unificadas

Cuando su organización se traslada al almacenamiento en la nube de Adobe, algunos escenarios de Workfront Fusion necesitan actualizaciones para trabajar con proyectos que utilizan el almacenamiento en la nube de Adobe. Los escenarios que utilizan Workfront Proof, crean proyectos o trabajan con documentos son los que tienen más probabilidades de verse afectados. Los escenarios que solo funcionan con proyectos en el almacenamiento heredado de Workfront siguen funcionando como en la actualidad.

La aptitud de evaluación de la migración a Fusion lee sus escenarios a través del servidor de MCP de Adobe Workfront Fusion y le informa de cuáles necesitan cambios y qué hacer a continuación. Lo utiliza en una plataforma independiente compatible, como Claude, ChatGPT o Copilot.

Ejecute la evaluación antes de que el administrador de Workfront active el almacenamiento en la nube de Adobe para los grupos cuyos proyectos utilicen sus escenarios. Esto le da tiempo para actualizar primero los escenarios afectados.

Para ver un resumen de los cambios que se producen cuando su organización se traslada al almacenamiento en la nube de Adobe, consulte [Trasladarse a Workfront en el almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/workfront-storage.md).

## Requisitos previos

Antes de poder utilizar la aptitud, debe:

* Conecte Fusion a su plataforma de IA mediante el servidor MCP de Adobe Workfront Fusion. Para obtener más información, consulte [Configuración del servidor MCP de Adobe Workfront Fusion](https://experienceleague.adobe.com/es/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server) en la documentación de Workfront Fusion.
* Tenga una licencia activa de Adobe Workfront Fusion y acceso a la organización de Fusion que desee revisar.
* Tener una función de usuario y funciones de equipo de Fusion que otorguen acceso a los escenarios que desee revisar.
* Tener acceso a una plataforma independiente de IA compatible con MCP que admita habilidades como Claude, ChatGPT o Copilot.

>[!IMPORTANT]
>
>La aptitud solo lee sus escenarios. No los crea, ejecuta, actualiza ni elimina.


## Instalar la aptitud

Instale la habilidad una vez en la plataforma agéntica de IA y, a continuación, inicie una nueva conversación para utilizarla.

* **Claude**: Cargue el archivo de aptitudes en Personalizar > Aptitudes. Para obtener más información, consulte [Usar habilidades en Claude](https://support.claude.com/en/articles/12512180-use-skills) en la documentación de Claude.
* **ChatGPT**: Cargue la aptitud en Complementos > Aptitudes. Para obtener más información, consulte [Habilidades en ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) en la documentación de ChatGPT.
* **Copilot**: Agregue la aptitud a su agente de Copilot o espacio de trabajo. Para obtener más información, consulte los siguientes artículos:
  * [Agregue aptitudes existentes a su agente](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing) en la documentación de Microsoft Copilot Studio.
  * [Agregar habilidades de agente para el copiloto de GitHub](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) en la documentación del copiloto de GitHub

Para confirmar que la aptitud está instalada, pídale al agente que enumere sus aptitudes disponibles.

## Qué puede hacer con la aptitud

Después de instalar la aptitud, pídale al agente que revise los escenarios en lenguaje natural. Puede utilizar la aptitud para lo siguiente:

* **Revisar un solo escenario.** Descubra si un escenario se ve afectado, por qué y cómo solucionarlo. Se recomienda comenzar con un escenario.
* **Revise todos sus escenarios.** Obtenga un resumen que agrupe sus escenarios según la cantidad de atención que necesitan, para que pueda planificar el trabajo.
* **Buscar escenarios que utilicen Workfront Proof.** Estos escenarios son los más propensos a necesitar una reconstrucción.
* **Despeje los pasos siguientes.** Para cada escenario afectado, la aptitud explica si se debe actualizar, reconstruir o reemplazar con una función nativa como plantillas de aprobación.
* **Compruebe los nuevos escenarios a medida que los genera.** Revise los escenarios que cree en el futuro para asegurarse de que funcionan con el almacenamiento en la nube de Adobe y con la revisión y aprobación unificadas.

### Ejemplos de peticiones

* *Use la habilidad de evaluación de migración de Fusion para revisar mis escenarios activos y decirme cuáles necesitan cambios antes de que pasemos al almacenamiento en la nube de Adobe.*
* *¿Cuál de mis escenarios usa Workfront Proof?*
* *¿Qué necesita este escenario para poder funcionar con proyectos de almacenamiento en la nube de Adobe?*

Si tiene acceso a más de una organización de Fusion, puede cambiar de organización durante la conversación. Pida al agente que enumere sus organizaciones y, a continuación, pídale que cambie a la que desee revisar. Por ejemplo: _Cambie a la organización Operaciones de marketing_.

Cuando vuelva a generar un escenario, le recomendamos que utilice el conector Unified Review and Approvals de Adobe Workfront. Para obtener más información, consulte [Módulos unificados de revisión y aprobaciones de Adobe Workfront](https://experienceleague.adobe.com/es/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules) en la documentación de Workfront Fusion.

>[!NOTE]
>
>A veces, la aptitud no puede determinar los pasos siguientes para un escenario. Cuando esto ocurra, póngase en contacto con Asistencia al cliente de Workfront. Dígales que ha utilizado la habilidad de evaluación de migración de Fusion e incluya los resultados de la habilidad para ese escenario.

## Descargar la aptitud

[Descargue la habilidad de evaluación de migración de Fusion](assets/fusion-acs-ura-migration.zip)

## Artículos relacionados

* [Configuración del servidor MCP de Adobe Workfront Fusion](https://experienceleague.adobe.com/es/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [Migración a Workfront en el almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [Resumen de revisión y aprobación unificadas](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [Introducción a la revisión y aprobación unificadas](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
