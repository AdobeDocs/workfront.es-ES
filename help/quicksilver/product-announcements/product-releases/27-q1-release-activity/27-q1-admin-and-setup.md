---
title: Mejoras del administrador en el primer trimestre de 2027
description: Mejoras del administrador en el primer trimestre de 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 19024c853245ac50d6935ecb999ba611ee5db091
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 3%
---

# Mejoras del administrador en el primer trimestre de 2027

Esta página describe las mejoras realizadas por el administrador con la versión del primer trimestre de 2027 en el entorno de vista previa. Estas mejoras estarán disponibles en el entorno de producción, como se ha indicado.

Para obtener una lista de todos los cambios disponibles en este punto del ciclo de la versión del primer trimestre de 2027, consulte [Información general de la versión del primer trimestre de 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Nueva preferencia del sistema para aplicar lógica de visualización avanzada en ediciones masivas

>[!NOTE]
>
>Vista previa: 3 de diciembre de 2026
>Versión rápida de producción: 17 de diciembre de 2026
>Producción para todos: 21 de enero de 2027
>[!BADGE Flujo de trabajo Prime o superior]{type=Informative}

Ahora puede configurar si la lógica de visualización avanzada funcionará al editar objetos por lotes, utilizando un nuevo ajuste en las preferencias del sistema.

Cuando se selecciona **Habilitar lógica de visualización avanzada en la edición en lotes**, la lógica de visualización avanzada se evalúa y aplica durante la edición en lotes de objetos. La visibilidad y el comportamiento de los campos se controlan dinámicamente en función de las reglas y condiciones configuradas.

Cuando la opción no está seleccionada, la lógica no se aplica a los campos de los objetos seleccionados por lotes.

En este momento, la opción solo está disponible para la lógica de visualización avanzada y no para ningún otro tipo de lógica.

Para obtener más información, consulte [Configurar las preferencias del sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md) y [Agregar reglas lógicas a formularios y campos personalizados](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Convertir lógica de visualización básica en lógica de visualización avanzada

>[!NOTE]
>
>Vista previa: 3 de diciembre de 2026
>Versión rápida de producción: 17 de diciembre de 2026
>Producción para todos: 21 de enero de 2027
>[!BADGE Flujo de trabajo Prime o superior]{type=Informative}

Cuando se aplica lógica de visualización básica a un campo de un formulario personalizado y se activa la opción de lógica avanzada, la lógica básica existente se convierte automáticamente en una fórmula de lógica de visualización avanzada. No es necesario volver a crear la lógica.

Para obtener más información, consulte [Agregar reglas lógicas a formularios y campos personalizados](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Agregar aplicaciones personalizadas como páginas ancladas en plantillas de diseño

>[!NOTE]
>
>Vista previa: 3 de diciembre de 2026
>Versión rápida de producción: 17 de diciembre de 2026
>Producción para todos: 21 de enero de 2027

Actualmente, los usuarios del sistema pueden ir a una aplicación personalizada en Workfront y configurarla como una página personal anclada. Esta mejora permite a los administradores añadir una aplicación personalizada como página anclada en una plantilla de diseño.

Las aplicaciones personalizadas deben crearse por separado antes de que estén disponibles como opciones de página ancladas en la plantilla de diseño.

Para obtener más información, consulte [Personalizar páginas ancladas con una plantilla de diseño](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md) y [Crear aplicaciones personalizadas para Workfront con Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## Cambios en trimestres personalizados

>[!NOTE]
>
>Vista previa: 3 de diciembre de 2026
>Versión rápida de producción: 17 de diciembre de 2026
>Producción para todos: 21 de enero de 2027

Se ha cambiado el nombre del área Trimestres personalizados en Configuración a Fechas y eventos.

Según los paquetes que haya adquirido su empresa, es posible que experimente lo siguiente como administrador del sistema:

* Para los clientes con un paquete de Workfront, se ha cambiado el nombre del área Trimestres personalizados de la Configuración a Fechas y eventos. La funcionalidad de esa área no ha cambiado para estos clientes.
* Para los clientes con un Workfront y un paquete de Planning, además de cambiar el nombre del área de Trimestres personalizados a Fechas y eventos, también se han añadido las tres secciones siguientes a la nueva área:
  * Trimestres personalizados
  * Festividades regionales
  * Eventos personalizados

Ahora puede configurar un calendario personalizado en las áreas adicionales que incluyen días festivos o eventos personalizados. Los días festivos y los eventos personalizados se muestran en las vistas Calendario y Cronología de Workfront Planning. No son visibles desde Workfront.

Para obtener más información, consulta [Configurar trimestres, fechas y eventos personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

## Constantes de fórmula

>[!NOTE]
>
>Vista previa: 2 de diciembre de 2026
>Versión rápida de producción: por determinar
>Producción para todos: por determinar

Los administradores ahora pueden crear constantes de fórmula: expresiones reutilizables definidas globalmente a las que se puede hacer referencia en los campos calculados. Defina una expresión una vez en **Configuración** > **Forms personalizado** > **Constantes de fórmula** y, a continuación, haga referencia a ella con la sintaxis {CONST:constantName} en los campos calculados de varios formularios personalizados sin duplicar la lógica de cálculo. Las constantes de fórmula también pueden hacer referencia a otras constantes de fórmula.

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## Actualización de la interfaz para perfiles de hojas de horas y listas de tipos de horas

>[!NOTE]
>
>Vista previa: 19 de noviembre de 2026
>Versión rápida de producción: 19 de noviembre de 2026
>Producción para todos: 19 de noviembre de 2026
>[!BADGE Fuera del horario]{type=Neutral}

Hemos actualizado el aspecto de las listas Perfiles de hojas de horas y Tipos de horas en la sección Configuración y las hemos convertido en listas mejoradas.

Para obtener más información, consulte [Usar listas mejoradas](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

## Promoción de entorno disponible para Workfront Planning

>[!NOTE]
>
>Versión rápida de producción y zonas protegidas: 12 de noviembre de 2026
>Producción, previsualización, zonas protegidas para todos: 17 de diciembre de 2026
>[!BADGE Fuera del horario]{type=Neutral}

>[!NOTE]
>
>La promoción de entornos para Workfront Planning solo está disponible para los clientes que han adquirido un paquete de Workfront Planning además de un paquete de flujo de trabajo. No está disponible para los clientes que hayan adquirido Workfront Planning como producto independiente.

Los administradores de Workfront ahora pueden promocionar los espacios de trabajo de Workfront Planning y sus objetos de un entorno a otro, por lo que ya no es necesario reconstruir las configuraciones manualmente. Esto ahorra tiempo y reduce los errores que se producen con la configuración manual.

Los registros, automatizaciones y campos que no pertenecen a los espacios de trabajo exportados no se pueden promocionar.

Esta capacidad requiere paquetes de Prime o Ultimate Workflow y Planning, una licencia Standard y acceso de administrador de Workfront.

Para obtener más información, consulte [Usar promoción de entorno para Workfront Planning](/help/quicksilver/planning/general/planning-environment-promotion.md).

## Permisos para quitar un formulario personalizado adjunto

>[!NOTE]
>
>Vista previa: 29 de octubre de 2026
>Versión rápida de producción: 12 de noviembre de 2026
>Producción para todos: 21 de enero de 2027

Al compartir un formulario personalizado, ahora puede establecer permisos para los usuarios con acceso de Administración para quitar el formulario de los objetos a los que está adjunto.

Para obtener más información, consulte [Compartir un formulario personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md).

## Marcar un campo personalizado como campo destacado

>[!NOTE]
>
>Vista previa: 29 de octubre de 2026
>Versión rápida de producción: 17 de diciembre de 2026
>Producción para todos: 21 de enero de 2027

Ahora puede marcar un campo personalizado como campo destacado, ya sea en la lista de campos o en el diseñador de formularios personalizados. Cuando trabaja en determinadas listas e informes (como listas de proyectos, tareas y problemas) y crea filtros, vistas y agrupaciones, estos campos aparecen en la parte superior de la lista de campos disponibles en la sección **Campos destacados**.

Los campos marcados como destacados también aparecen en la parte superior de la biblioteca de campos en el diseñador de formularios.

Para obtener más información, consulte [Crear un formulario personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Valores verificados en campos personalizados al cambiar el formato

>[!NOTE]
>
>Vista previa: 29 de octubre de 2026
>Versión rápida de producción: 12 de noviembre de 2026
>Producción para todos: 21 de enero de 2027

El sistema ahora comprueba si hay valores incompatibles cuando cambia un formato de campo personalizado de texto existente a Número o Moneda.

Si todos los valores existentes del campo son numéricos, el sistema simplemente actualiza el formato del campo. Sin embargo, si alguno de los valores existentes no es numérico, el sistema muestra un mensaje de advertencia indicando que los valores incompatibles se borrarán al guardar el campo.

Para obtener más información, consulte [Crear un formulario personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Cambiar historial ahora rastrea objetos de panel de lienzo

>[!NOTE]
>
>Vista previa: 29 de octubre de 2026
>Versión rápida de producción: 29 de octubre de 2026
>Producción para todos: 29 de octubre de 2026
>[!BADGE Fuera del horario]{type=Neutral}

Historial de cambios ahora registra los cambios en los paneles del lienzo. Se puede ver quién creó, actualizó o eliminó un tablero o informe, cuándo lo hizo y qué cambió.

Para iniciar el seguimiento de los cambios del panel de lienzo, debe configurar los objetos **Dashboard**, **Report** y **Report Config** en Configuración > Seguimiento de cambios > Configuración.

Para obtener más información, vea [Ver y administrar el historial de cambios](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md).
