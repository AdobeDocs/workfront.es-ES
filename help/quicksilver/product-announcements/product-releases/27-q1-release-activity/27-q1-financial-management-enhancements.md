---
title: Mejoras de Financial Management en el primer trimestre de 2027
description: Mejoras de Financial Management en el primer trimestre de 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 9a7d78f5d4d248a7335e9ae53e72c42b5eb2a9f0
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 5%
---

# Mejoras de Financial Management en el primer trimestre de 2027

Esta página describe las mejoras de Financial Management realizadas con la versión del primer trimestre de 2027 en el entorno de vista previa. Estas mejoras estarán disponibles en el entorno de producción, como se ha indicado.

Para obtener una lista de todos los cambios disponibles en este punto del ciclo de la versión del primer trimestre de 2027, consulte [Información general de la versión del primer trimestre de 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Funciones del puesto efectivas por fecha para los usuarios

>[!NOTE]
>
>Vista previa: 3 de diciembre de 2026
>Versión rápida de producción: 17 de diciembre de 2026
>Producción para todos: 21 de enero de 2027

Ahora puede asignar a un usuario diferentes funciones para diferentes periodos de tiempo. Cuando edite el perfil de un usuario, haga clic en **Definir roles por fecha**, seleccione el Rol principal y otros roles, introduzca el porcentaje de asignación para cada rol y seleccione la fecha en la que se activarán los roles. Puede establecer la fecha de inicio en el futuro, ver las funciones anteriores del usuario y quitar la definición de la fecha.

Workfront utiliza los roles activos en la fecha del trabajo cuando calcula la información financiera. Por ejemplo, las horas que un usuario ha iniciado sesión mientras era un Designer junior se contabilizan y facturan a la tarifa de Designer junior, incluso después de que el usuario haya sido promocionado a Designer sénior. Los roles en vigor por fecha se utilizan en el coste e ingresos reales, en el coste e ingresos planificados, en los planes de plantilla y en el coste por hora del Planificador de recursos.

Una tasa de coste o de facturación que se establezca directamente en el perfil del usuario sigue teniendo prioridad sobre una tasa de rol.

Para obtener más información, consulte [Editar el perfil de un usuario](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md) y [Información general sobre la jerarquía de ingresos y costos](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md).

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## Desactivar tasas de cambio

>[!NOTE]
>
>Vista previa: 3 de diciembre de 2026
>Versión rápida de producción: 17 de diciembre de 2026
>Producción para todos: 21 de enero de 2027

Los administradores del sistema ahora pueden desactivar divisas de la lista de tipos de cambio.

Desactivar una moneda en lugar de eliminarla le permite activarla nuevamente más tarde.

Las monedas desactivadas no se muestran como opciones de la lista. Por ejemplo, una moneda desactivada no se puede establecer como predeterminada en un proyecto. Si un proyecto se establece con esa moneda y tipo de cambio antes de la desactivación, la moneda permanecerá en el proyecto.

Para obtener más información, consulte [Configuración de tipos de cambio](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md).
