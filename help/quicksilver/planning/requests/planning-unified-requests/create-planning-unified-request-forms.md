---
title: Crear Forms de solicitud unificada de Adobe Workfront Planning
description: Las solicitudes unificadas son una experiencia de formulario de solicitud única en Workfront Planning. Utilícelo para recopilar solicitudes de trabajo, dirigirlas al lugar correcto y controlar quién puede ver, compartir y actuar en cada solicitud.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T16:16:12.330Z'
TQID: 'https://experienceleague.adobe.com/NIO9f8e9U7PgCBZ-jItYK-mo4LtyJLM-voXD8tKyTDs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4cf202e9fcb76213cce2c7d3bc1f2db38149ac92
workflow-type: tm+mt
source-wordcount: '977'
ht-degree: 5%
---

# Creación de formularios de solicitud unificados de Adobe Workfront Planning

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">La información de esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Cree un formulario de solicitud que recopile solicitudes y cree un proyecto, tarea o problema en función de la configuración de enrutamiento. Para obtener información general, consulte [Resumen de solicitudes unificadas de Adobe Workfront Planning](/help/quicksilver/planning/requests/planning-unified-requests/planning-unified-requests-overview.md).

## Requisitos de acceso

Necesita una de las siguientes opciones:

- Acceso de administrador del sistema
- Licencia estándar con permiso para crear formularios (para Planning, Administrar el acceso al tipo de registro)

Los usuarios ligeros/de equipo y los usuarios libres no pueden crear formularios.

## Antes de empezar

- Decida para qué módulo es el formulario: Flujo de trabajo o Planificación.
- Decida qué debe crear una solicitud enviada: un proyecto, una tarea o un problema.
- Si el formulario crea una tarea o un problema, identifique el proyecto de destino.
- Si planea compartir el formulario públicamente, no utilice campos calculados, búsquedas, referencias de campos nativos, campos de conexión o campos privados. Consulte Compartir el formulario (#4-share-the-form).

## &#x200B;1. Creación del formulario

1. Inicie un nuevo formulario de solicitud.
2. Select el módulo: **Flujo de trabajo** o **Planificación**.

   Aquí puede elegir el módulo, no el tipo de objeto. Elija el tipo de objeto en la configuración de enrutamiento.
3. Asigne un nombre al formulario.

## &#x200B;2. Agregar y configurar campos

1. En el generador de formularios de entrada, agregue campos de al formulario. Para crear un nuevo campo, utilice la opción de creación de campos del generador. Los nuevos campos también se agregan a la biblioteca de campos en el creador de formularios personalizado.
2. Abra la configuración de cada campo para configurarla, como etiquetas y estado requerido.
3. Evite estos tipos de campo, que no son compatibles: Conexión de Planning, Acumulación, Acumulación de una sola línea y Documentos.

### Agregar lógica (opcional)

Utilice el generador de lógicas para agregar condiciones sin escribir expresiones.

| Tipo de lógica | Cómo se configura |
| --- | --- |
| Validación | Defina las condiciones e introduzca el mensaje de error que se muestra cuando no se cumplen |
| Capacidad de edición | Elija **Editable** o **Solo lectura** cuando se cumplan las condiciones |
| Valor predeterminado | Select de las opciones de valor predeterminado ofrecidas para el tipo de campo |
| Formato | Elija un estado de color (negativo, positivo, informativo, de aviso) y estilos de texto (negrita, cursiva, subrayado) |
| Mostrar/omitir | Definir las condiciones que muestran u omiten el campo |

La lógica se admite en los campos de opción, fecha y escritura anticipada.

## &#x200B;3. Definir creación y enrutamiento de objetos

1. Vaya a **Configuración → Creación y enrutamiento de objetos**.
2. En el menú desplegable **Acción**, seleccione una de las siguientes opciones. La configuración que aparece debajo depende de su elección.

### Crear un proyecto único

| Configuración | Notas |
| --- | --- |
| Plantilla de proyecto | Plantilla utilizada para crear el proyecto |
| Formularios personalizados | Formularios personalizados para adjuntar |
| Propietario del proyecto | Propietario del nuevo proyecto |
| Selector de módulos | Flujo de trabajo o planificación de Select |

- Si selecciona **Flujo de trabajo** en el selector de módulos, también puede establecer **Portfolio** y **Programa**.
- Si selecciona **Planning**, debe establecer el campo de conexión **Workspace**, **Tipo de registro**, **Registro** y **Proyecto**.

### Crear una tarea única

| Configuración | Notas |
| --- | --- |
| Proyecto de destino | Requerido |
| Asignado | |
| Formularios personalizados | |
| Prioridad | |
| Tarea principal | |

### Crear un problema único

| Configuración | Notas |
| --- | --- |
| Proyecto de destino | Requerido |
| Tipo de problema | |
| Asignado | |
| Formularios personalizados | |
| Prioridad | |

> **Nota:** Al cambiar la acción entre &quot;Crear una sola tarea&quot; y &quot;Crear un solo problema&quot; se conservan intencionalmente los campos compartidos compatibles (Proyecto principal, Usuario asignado, Prioridad) y solo se borran los campos no válidos para el tipo de objeto de destino. <!--from Clint G in slack: https://workfront.slack.com/archives/C0CSDVBLXV3/p1797287893591089-->

<!--
Old, not accurate: 
Changing the **Action** clears any fields you already configured and shows only the fields for the new selection. Choose the action before you fill in the other settings.
-->

## &#x200B;4. Compartir el formulario

Decida quién puede enviar el formulario.

- **Uso compartido interno:** Compartir con usuarios, equipos, roles, grupos o compañías específicos. Siempre está disponible.
- **Vínculo público (formularios de flujo de trabajo):** Active la opción público (&quot;Cualquier persona con el vínculo&quot;) en el cuadro de diálogo Compartir y, a continuación, guarde los cambios. Si la opción pública no aparece, no está habilitada para su entorno.

### Se corrigió un mensaje que indicaba que no se podía compartir o guardar

Workfront bloquea un recurso compartido público o lo guarda si el formulario tiene campos que los usuarios externos no pueden utilizar. El mensaje enumera los nombres de campo.

- **Uso compartido:** &quot;No puede compartir el formulario públicamente porque contiene los siguientes campos que no están disponibles para los usuarios externos: {fields}. Elimine estos campos e inténtelo de nuevo&quot;.
- **Guardar un formulario que ya es público:** &quot;No puede guardar ni publicar el formulario porque se comparte públicamente y contiene los siguientes campos que no están disponibles para los usuarios externos: {fields}. Elimine estos campos e inténtelo de nuevo&quot;.

Para solucionarlo, elimine los campos enumerados y, a continuación, comparta o guarde de nuevo. Los campos dentro de una sección de solo administración se cuentan como restringidos, incluso si los propios campos no están marcados como privados.

## &#x200B;5. Definición de permisos de solicitud

1. Elija el permiso predeterminado que reciben los remitentes en sus solicitudes:
   - **Ver:** puede ver y comentar
   - **Contribute:** puede ver, editar y comentar
   - **Administrar:** todo lo que Contribute permite, además de eliminar
2. Opcionalmente, agregue aprobadores. Cada solicitud enviada a través del formulario va a su aprobación.

## &#x200B;6. Publicación del formulario

1. Revise los campos, la lógica, el enrutamiento y la configuración de uso compartido.
2. Publique el formulario.

La publicación es necesaria para poder compartir el formulario y enviarlo.

## &#x200B;7. Verificar el formulario

1. Abra el formulario como remitente y envíe una solicitud de prueba.
2. Confirme que se ha creado el proyecto, la tarea o el problema correcto.
3. En la lista de solicitudes enviadas, confirme que la solicitud aparece con el estado esperado.

## Resolución de problemas

| Problema | Causa probable y corrección |
| --- | --- |
| Falta la opción de uso compartido público | El uso compartido público no está habilitado para su entorno |
| No se puede guardar un formulario | El formulario se comparte públicamente y contiene un campo que los usuarios externos no pueden utilizar. Eliminar los campos enumerados |
| Campos de enrutamiento desaparecidos | Cambió la **acción**. Volver a configurar los campos de la nueva selección |
| Un tipo de campo no está disponible | No se admiten la conexión de Planning, el resumen, el resumen de una sola línea y los documentos |
| Los remitentes no pueden encontrar el formulario | Los usuarios Ligeros/Equipo y Libres solo pueden encontrar formularios compartidos con ellos. Los usuarios externos solo pueden enviar contenido a través de un vínculo público |


