---
title: Resumen de solicitudes unificadas de Adobe Workfront Planning
description: Las solicitudes unificadas son una experiencia de formulario de solicitud única en Workfront. Utilícelo para recopilar solicitudes de trabajo, dirigirlas al lugar correcto y controlar quién puede ver, compartir y actuar en cada solicitud.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '987'
ht-degree: 2%
---

# Resumen de solicitudes unificadas de Adobe Workfront Planning

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">La información de esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

La entrada unificada es una experiencia de formulario de solicitud única en Workfront. Utilícelo para recopilar solicitudes de trabajo, dirigirlas al lugar correcto y controlar quién puede ver, compartir y actuar en cada solicitud.

## Qué hace la ingesta unificada

- **Un formulario puede crear diferentes objetos de trabajo.** Un formulario de solicitud única puede crear un proyecto, una tarea o un problema en función del enrutamiento configurado. Ya no necesita un formulario independiente para cada tipo de objeto.
- **Forms funciona en varios módulos.** Al crear un formulario, se elige el módulo, el flujo de trabajo o Planning. Los formularios de flujo de trabajo crean objetos de trabajo de Workfront. Los formularios de Planning crean registros en un tipo de registro.
- **El acceso se controla por formulario y por solicitud.** Usted decide quién puede administrar un formulario, quién puede enviarlo y quién puede ver, contribuir o administrar cada solicitud enviada.

## Funcionalidades clave

### Campos y configuración de campos

Los administradores pueden crear nuevos campos directamente en el generador de formularios de entrada. Los nuevos campos también aparecen en la biblioteca de campos del creador de formularios personalizados.

Se admiten todos los tipos de campo, excepto estos:

- Conexión de planificación
- Resumen
- Resumen de línea única
- Documentos

Los administradores pueden utilizar la configuración de campo disponible en el creador de formularios personalizados para cada tipo de campo admitido. Es posible que algunos valores no estén disponibles para algunos tipos de campo.

### Generador de lógica

Los administradores pueden crear lógica de formulario avanzada en un generador basado en la interfaz de usuario sin necesidad de sintaxis de expresión calculada. El generador admite estos tipos de lógica:

| Tipo de lógica | Qué hace |
| --- | --- |
| Validación | Comprueba valores y muestra un mensaje de error personalizado cuando no se cumplen las condiciones |
| Capacidad de edición | Hace que un campo sea editable o de solo lectura |
| Valor predeterminado | Sugiere valores predeterminados válidos para el campo y su tipo |
| Formato | Aplica un estado de color (negativo, positivo, informativo, aviso) y estilos de texto (negrita, cursiva, subrayado) |
| Mostrar/omitir | Muestra u omite campos basados en condiciones |

El generador de lógica admite los campos de opción, fecha y tipo de avance. La lógica de formulario existente se migra al nuevo modelo lógico.

### Creación y enrutamiento de objetos

En **Configuración → Creación y enrutamiento de objetos**, el administrador elige lo que crea una solicitud enviada: un solo proyecto, una sola tarea o un solo problema. La configuración mostrada depende de esa opción. Consulte Crear un formulario de solicitud unificado (unified-input-create-request-form.md) para ver los pasos completos.

### Uso compartido y permisos

**Solicitar niveles de acceso**

| Nivel | Lo que la persona puede hacer |
| --- | --- |
| Ver | Ver la solicitud y realizar comentarios sobre ella |
| Aportar | Ver, editar y comentar |
| Administrar | Todo lo que Contribute permite y eliminar la solicitud |

- Los administradores pueden establecer el permiso predeterminado que reciben los remitentes cuando crean una solicitud. A los solicitantes se les concede acceso de Administración a sus propias solicitudes de forma predeterminada, o al nivel configurado por el administrador.
- Los administradores pueden ver todas las solicitudes y tener acceso de administración a todas ellas.
- Los remitentes y los usuarios con acceso suficiente pueden compartir una solicitud con usuarios, equipos, funciones, grupos y empresas específicos. Las personas solo pueden compartir una solicitud en su propio nivel de acceso o por debajo de él:
  - Los usuarios de vista pueden compartir con el acceso de vista.
  - Los usuarios de Contribute pueden compartir con Ver o Contribute.
  - Los usuarios de Administrar pueden compartir con Ver, Contribuir o Administrar.
- Los usuarios con acceso de Administración a un tipo de registro de Planning heredan el acceso de Administración al formulario de entrada y a las solicitudes enviadas a través del mismo.

**Quién puede crear y enviar formularios**

- Los usuarios estándar que pueden administrar un tipo de registro pueden crear formularios para él. Los creadores obtienen automáticamente acceso de administración a los formularios que crean.
- Los usuarios ligeros/de equipo y los usuarios libres (colaboradores) no pueden crear ni administrar formularios. Pueden buscar y enviar formularios compartidos con ellos.
- Los usuarios externos (personas sin cuenta de Workfront) solo pueden realizar envíos a través de un vínculo público. No pueden buscar formularios.

**Uso compartido público de formularios de flujo de trabajo**

Un formulario de flujo de trabajo se puede compartir con un vínculo público denominado &quot;Cualquier persona con el vínculo&quot; para que las personas que no sean de Workfront puedan enviarlo. Dado que los remitentes públicos son anónimos, cada campo del formulario debe ser uno que pueda rellenar un usuario externo. Workfront bloquea el recurso compartido público o el guardado si el formulario contiene cualquiera de las siguientes opciones:

- Campos calculados
- Búsquedas internas
- Búsquedas externas
- Referencias de campo nativas
- Campos de conexión o de referencia de planificación (se permiten referencias de tipo de registro)
- Campos privados (solo de administrador), incluido cualquier campo dentro de una sección de solo administración

Cuando se bloquea un formulario, Workfront muestra los campos que se van a eliminar. El uso compartido interno siempre está disponible. Los formularios de entrada de planificación mantienen las reglas de uso compartido público existentes.

El uso compartido público de formularios de flujo de trabajo solo está disponible si está habilitado para su entorno.

### Aprobaciones y comentarios

Un formulario puede incluir aprobadores. Cada solicitud enviada a través de él va a esos aprobadores para su revisión. Solamente los aprobadores designados pueden aprobar una solicitud. Los permisos superiores, incluido el acceso de administrador, no otorgan derechos de aprobación. Los comentarios siguen a la solicitud de acceso, por lo que cualquier persona con acceso de Vista o superior puede realizar comentarios.

### Lista de solicitudes y estados

La nueva lista de solicitudes realiza un seguimiento de las solicitudes en curso. Admite estados de solicitud de problemas heredados, incluidos estados personalizados, asignados de uno a uno. Filtrar, agrupar, ordenar y dar formato funcionan en el campo de estado. Los usuarios pueden agregar campos de tarea en la lista de solicitudes enviadas, y los campos de proyecto, problema y tarea se combinan en un conjunto de campos de flujo de trabajo en el administrador de columnas.

## Límites conocidos y trabajo en curso

- Los campos de documento aún no son compatibles. Una prueba de concepto es evaluar si los documentos se pueden administrar sin un objeto principal.
- Los Forms que no están vinculados a un objeto principal (formularios independientes) aún no se han implementado. En la actualidad, los formularios se crean a partir de un objeto principal, como un tipo de registro de Planning.


