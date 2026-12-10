---
title: Envío de solicitudes para objetos de Workfront Planning mediante un formulario de solicitud unificado
description: Envíe una solicitud a través de un formulario de solicitud unificado, luego haga un seguimiento, compártala y colabore en ella.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:00:48.388Z'
TQID: 'https://experienceleague.adobe.com/RZCtTXokbyKv5otyrUjQq9HyTq3tRpaxOlp8ntbRwCU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '763'
ht-degree: 2%
---

# Envío de solicitudes para objetos de Workfront Planning mediante un formulario de solicitud unificado

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">La información de esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Envíe una solicitud a través de un formulario de solicitud unificado, luego haga un seguimiento, compártala y colabore en ella. Para obtener más información, consulte Información general de admisión unificada (unified-entry-overview.md).

## Quién puede enviar una solicitud

| Tipo de usuario | Cómo se envían |
| --- | --- |
| Administradores del sistema | Cualquier formulario |
| Usuarios estándar | Forms los compartió con ellos, con los formularios que administran o con los formularios de (en el caso de los formularios de Planning) para los tipos de registro a los que tienen acceso |
| Usuarios ligeros/en equipo y libres (colaborador) | Forms compartido con ellos |
| Usuarios externos (sin cuenta de Workfront) | Solo a través de un vínculo público. No pueden buscar formularios |

Si no encuentra un formulario, pídale al propietario del formulario que lo comparta con usted.

## Antes de empezar

- Asegúrese de que el formulario se publique y comparta con usted o de que tenga su vínculo público.
- Si usa Workfront, inicie sesión antes de abrir un formulario interno.
- Si tiene un vínculo público, ábralo mientras se cierre la sesión. Los vínculos públicos solo se abren para las personas que no han iniciado sesión.

## Envíe una solicitud

1. Abra el formulario de una de estas formas:
   - Busque el formulario por nombre (no disponible para usuarios externos).
   - Abra el formulario desde un vínculo compartido con usted.
   - Abra el vínculo público (usuarios externos).
2. Rellene los campos.
   - Rellene todos los campos obligatorios.
   - Si un campo muestra un mensaje de error, corrija el valor. Algunos campos tienen reglas de validación con un mensaje personalizado.
   - Algunos campos pueden ser de sólo lectura, tener un valor predeterminado o aparecer sólo después de responder a otros campos. Esto se controla mediante la lógica del formulario.
3. Envíe el formulario.

Después de enviar, Workfront crea el proyecto, la tarea o el problema configurados para el formulario.

## Qué sucede después de enviar

- **Su acceso:** Usted obtiene acceso de Administración a su solicitud, o al nivel de acceso que el administrador del formulario haya establecido. No puede eliminar su propio acceso de administración.
- **Aprobaciones:** Si el formulario tiene aprobadores, la solicitud se dirigirá a ellos para su revisión. Solamente los aprobadores designados pueden aprobarla.
- **Remitentes externos:** Solo puede enviar. No tiene una cuenta de Workfront ni acceso a la solicitud.

## Seguimiento de la solicitud

1. Abra la lista de solicitudes.
2. Encuentre su solicitud. Verá las solicitudes que ha enviado y las solicitudes a las que se le ha concedido acceso.
3. Compruebe la columna **Estado**. Muestra el estado exacto de la solicitud, incluidos los estados personalizados para las solicitudes de problemas.

Puede filtrar, agrupar, ordenar y dar formato a la lista por estado. También puede agregar campos de tarea como columnas.

## Compartir una solicitud

Puede compartir una solicitud con usuarios, equipos, funciones, grupos o empresas específicos. Solo puede compartir en su propio nivel de acceso o por debajo de él.

| Su acceso | Puede compartir con |
| --- | --- |
| Ver | Ver |
| Aportar | Ver o contribuir |
| Administrar | Ver, contribuir o administrar |

1. Abra la solicitud.
2. Seleccione **Compartir**.
3. Agregue las personas, los equipos, las funciones, los grupos o las empresas.
4. Elija un nivel de acceso para cada uno.
5. Guardar.

## Niveles de acceso para una solicitud

| Nivel | Puede |
| --- | --- |
| Ver | Ver y comentar |
| Aportar | Ver, editar y comentar |
| Administrar | Todo lo que Contribute permite y eliminar la solicitud |

Los administradores pueden ver y administrar todas las solicitudes. La eliminación puede estar restringida en algunas configuraciones, por lo que un usuario con acceso de administración puede editar una solicitud, pero no eliminarla.

## Comentario sobre una solicitud

Cualquier persona con acceso de visualización o superior puede realizar comentarios, incluidos los usuarios que obtuvieron acceso mediante uso compartido o herencia. Los aprobadores y revisores también pueden realizar comentarios.

1. Abra la solicitud.
2. Introduzca su comentario.
3. Publícalo.

## Resolución de problemas

| Problema | Causa probable y corrección |
| --- | --- |
| No puedo encontrar el formulario | Los usuarios Ligeros/Equipo y Libres solo encuentran formularios compartidos con ellos. Pida al propietario del formulario que lo comparta |
| El vínculo público no se abre | Los vínculos públicos solo se abren para usuarios que han cerrado sesión. Cierre la sesión e inténtelo de nuevo |
| No puedo editar mi solicitud | La edición requiere acceso de contribución o superior. Solicite a alguien con acceso de Administración que lo comparta con usted en ese nivel |
| No puedo eliminar mi solicitud | La eliminación requiere acceso de Administración y puede estar restringida por la configuración del formulario |
| No puedo aprobar una solicitud | Solo los aprobadores designados pueden aprobarla, independientemente de otros permisos |
| Mi solicitud no aparece en la lista | La lista muestra las solicitudes enviadas o a las que tiene acceso. Compruebe sus filtros |

