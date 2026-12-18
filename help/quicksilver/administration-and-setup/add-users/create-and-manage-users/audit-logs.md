---
title: Resumen de registros de auditoría
user-type: administrator
product-area: system-administration;user-management
navigation-topic: create-and-manage-users
description: Como administrador de Adobe Workfront, puede realizar un seguimiento de los cambios de usuario activados en el sistema durante los últimos 90 días mediante registros de auditoría.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 6adb4146-42fd-4eda-b46f-c61d7ff71df6
TQID: 'https://experienceleague.adobe.com/b8KE8bhRtjvjNMP7PITNODthh1ihA-RufLVZZFo427A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1661'
ht-degree: 6%
---
# Información general de registros de auditoría

<!--Audited: 08/2025-->

Como administrador de Adobe Workfront, puede realizar un seguimiento de los cambios de usuario activados en el sistema durante los últimos 90 días mediante los registros de auditoría que se describen a continuación.

Para obtener instrucciones sobre cómo ver y filtrar lo que desea ver en estos registros de auditoría, consulte [Ver y exportar registros de auditoría](../../../administration-and-setup/add-users/create-and-manage-users/view-and-export-audit-logs.md).

## Información que puede encontrar en un registro de auditoría

En cada entrada de registro de auditoría se registran los campos siguientes:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Fecha y hora</td> 
   <td>Cuando se produjo la acción.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td>Tipo de registro de auditoría, como nivel de acceso o formulario personalizado.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nombre de usuario</td> 
   <td> <p>Nombre del usuario que realizó la acción.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Acción</td> 
   <td> Acciones realizadas por el usuario, como Cambiar, Crear y Eliminar. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objeto</td> 
   <td> Nombre del objeto afectado como resultado de la acción. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Detalles</td> 
   <td>Detalles adicionales sobre la acción. Pase el ratón sobre el texto para leer el mensaje completo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Dirección IP</td> 
   <td> <p>Dirección IP del usuario que realizó la acción en el momento de la acción.</p> <p>La dirección IP no está disponible para algunas acciones del sistema.</p> </td> 
  </tr> 
 </tbody> 
</table>

## Tipos de registros de auditoría y las acciones que los almacenan en déclencheur

* [Todos los tipos de registros](#all-log-types)
* [Nivel de acceso](#access-level)
* [Perfiles de empresa](#business-profiles)
* [Reglas empresariales](#business-rules)
* [Compañía](#company)
* [Condición](#condition)
* [Campo personalizado](#custom-field)
* [Formulario personalizado](#custom-forms)
* [Sección personalizada](#custom-section)
* [Tasa de cambio](#exchange-rate)
* [Grupo](#group)
* [Función](#job-role)
* [Conversión de Portfolio](#portfolio-conversion)
* [Carpeta principal](#primary-folder)
* [Prioridad](#priority)
* [Preferencia del proyecto](#project-preference)
* [Gravedad](#severity)
* [Estado](#status)
* [Actualización de la zona protegida](#sandbox-refresh)
* [Preferencias de tareas y problemas](#tasks-issues-preferences)
* [Usuario](#user)
  <!--* [Login Attempt](#login-attempt)-->

### Todos los tipos de registros

Los registros de auditoría registran lo siguiente:

* Un inicio de sesión correcto
* Un cierre de sesión explícito
* Un evento de inicio de sesión con error procesado por Workfront, incluidos los eventos recibidos de su servicio de autenticación después de la incorporación de Adobe Admin Console.

La cobertura depende del flujo de autenticación. Estos registros no son un registro completo de los intentos de autenticación fallidos de Adobe IMS o del proveedor de identidad externo, y no todas las caducidades o finalizaciones de sesión se registran necesariamente.

Las entradas no distinguen entre la actividad del explorador y la actividad móvil y no representan necesariamente un nuevo inicio de sesión interactivo.

Cuando un administrador de Workfront utiliza Iniciar sesión como, la entrada de auditoría de inicio de sesión resultante muestra Sistema en el campo Nombre de usuario en lugar del nombre de un usuario individual. La atribución del sistema también se utiliza para otros eventos de contexto del sistema y no identifica, por sí sola, una acción Iniciar sesión como.

### Nivel de acceso {#access-level}

El sistema genera una entrada de registro de nivel de acceso cuando un usuario realiza una de las siguientes acciones:

* Crea un nivel de acceso
* Elimina un nivel de acceso
* Cambia un nivel de acceso:

  * Modifica el tipo de licencia
  * Cambia los permisos a Proyectos, Tareas, Problemas, Portafolios, Programas, Informes, Documentos, Usuarios o Plantillas

    >[!NOTE]
    >
    >El sistema no registra ningún cambio de permiso en los datos financieros o en los siguientes tipos de acceso: Ver y Editar.
    >
    >Por ejemplo, si un usuario cambia el tipo de acceso del Planificador de Ver a Editar, el sistema no muestra la información contenida en el menú desplegable Ajustar la configuración.

### Perfiles de empresa

El sistema genera una entrada de registro de auditoría de perfil empresarial cuando un usuario realiza una de las siguientes acciones:

* Crea un perfil empresarial
* Edita un perfil empresarial:
* Elimina un perfil empresarial

### Reglas empresariales

Las reglas empresariales solo están disponibles para los clientes que han adquirido un paquete de Ultimate Workfront. Para obtener más información, consulte [Crear y editar reglas empresariales](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/business-rules.md).

El sistema genera una entrada de registro de auditoría de regla de negocio cuando un usuario realiza una de las siguientes acciones:

* Crea una regla de negocio
* Edita una regla de negocio:

  * Cambiarle el nombre
  * Añade o elimina expresiones
  * Cambia un déclencheur

* Elimina una regla de negocio

### Compañía {#company}

El sistema genera una entrada de registro de auditoría de la compañía cuando un usuario realiza una de las siguientes acciones:

* Crea una empresa
* Cambia una compañía:

  * Cambiarle el nombre
  * Agrega o quita miembros
  * Agrega, edita o elimina el valor en su campo Grupo
  * Agrega o edita una tarifa de facturación de compañía para un rol
  * Quita una tarifa de facturación de la compañía para un rol
  * La establece como la compañía principal de la organización
  * Adjunta o quita un formulario personalizado

* Elimina una compañía

Para obtener más información sobre los estados, vea [Información general sobre los estados](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md).

### Condición {#condition}

El sistema genera una entrada de registro de auditoría de condiciones cuando un usuario realiza una de las siguientes acciones:

* Crea una condición
* Cambia una condición:

  * Cambia el nombre
  * Cambia el color
  * La establece como predeterminada
  * Cambia o quita la descripción de la condición
  * Oculta o muestra la condición

* Elimina una condición

Para obtener más información acerca de cómo configurar los roles, vea [Crear o editar una condición personalizada](../../../administration-and-setup/customize-workfront/create-manage-custom-conditions/create-edit-custom-conditions.md).

### Campo personalizado {#custom-field}

El sistema genera una entrada de registro de auditoría de campo personalizado cuando un usuario realiza una de las siguientes acciones:

* Crea un campo personalizado
* Cambia un campo personalizado:

  * Cambia el nombre, etiqueta, instrucciones o formato de la API
  * Cambia el tipo de visualización

    Esta opción solo está disponible si el campo es de uno de los siguientes tipos: línea única, párrafo, lista desplegable, casilla de verificación o botón de opción

  * Cambia el tamaño del campo

    Esto solo está disponible si el campo es de uno de los siguientes tipos: una sola línea, párrafo, texto enriquecido

  * Agrega, quita u oculta una opción de campo
  * Edita una etiqueta de opción de campo o un valor
  * Configura la opción de campo que se va a seleccionar o no seleccionar de forma predeterminada
  * Configura un campo desplegable para permitir varias selecciones o una sola
  * Configura un campo de fecha para mostrar o no la hora del día
  * Edita el hipervínculo o cambia el valor en un campo de texto descriptivo

* Elimina un campo personalizado
* Comparte un campo personalizado

### Formulario personalizado {#custom-form}

El sistema genera una entrada de registro de auditoría de Forms personalizada cuando un usuario realiza una de las siguientes acciones:

* Crea un formulario personalizado
* Cambia un formulario personalizado:

  * Cambia el nombre o la descripción
  * Activa o desactiva la opción
  * Agrega o quita un campo o sección
  * Para una sección personalizada, cambia una configuración en Configuración adicional
  * Cambia un campo a obligatorio o no obligatorio
  * Cambia un cálculo en un campo personalizado
  * Oculta o muestra la fórmula asociada a un campo calculado en el texto de desplazamiento Instrucciones
  * Activa o desactiva la actualización de cálculos anteriores
  * Agrega o cambia la lógica del campo

    <!--   
     <li data-mc-conditions="QuicksilverOrClassic.Draft mode"><p>Adds or changes a filter for a typeahead field</p></li>   
     -->

* Elimina un formulario personalizado
* Comparte un formulario personalizado

### Sección personalizada {#custom-section}

El sistema genera una entrada de registro de auditoría de sección personalizada cuando un usuario realiza una de las siguientes acciones en un formulario personalizado:

* Crea una sección personalizada
* Cambia el nombre o la descripción de una sección personalizada
* Elimina una sección personalizada

Para obtener información acerca de las secciones personalizadas de los formularios personalizados, consulte [Crear un formulario personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

### Tarifa de cambio {#exchange-rate}

El sistema genera una entrada de registro de auditoría de tasa de cambio cuando un usuario realiza una de las siguientes acciones:

* Crea un tipo de cambio
* Cambia un tipo de cambio:

  * Agrega una moneda
  * Cambia la tasa de la moneda
  * Establece la moneda como la moneda base (predeterminada) para todos los proyectos e informes del sistema

* Elimina una tasa de cambio

Para obtener más información acerca de cómo configurar tasas de cambio, vea [Configurar tasas de cambio](../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md).

### Grupo {#group}

El sistema genera una entrada de registro de auditoría de grupo cuando un usuario realiza una de las siguientes acciones:

* Crea un grupo
* Elimina un grupo
* Cambia un grupo:

  * Agrega o quita usuarios
  * Agrega o quita subgrupos

### Roles {#job-role}

El sistema genera una entrada de registro de auditoría de funciones de trabajo cuando un usuario realiza una de las siguientes acciones:

* Crea un rol
* Cambia un rol:

  * Cambia el nombre
  * Agrega, cambia o quita la descripción
  * Agrega, cambia o quita el costo por hora (costo/hora)
  * Agrega, cambia o elimina la tarifa de facturación (factura/hora)

* Elimina un rol

Para obtener más información acerca de cómo configurar los roles, consulte [Crear y administrar los roles](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md).

### Conversión del portafolio

Registra cuándo se convierte un portafolio para utilizar el almacenamiento empresarial.

Para obtener más información, consulte [Información general sobre el almacenamiento en la nube de Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).

### Carpeta principal

Registra la creación, el cambio de nombre, la transferencia, la eliminación y el uso compartido de cambios en la carpeta de documentos principal asociada con una tarea o un proyecto de problema que almacena documentos de almacenamiento en la nube de Adobe.


<!--

### Login Attempt {#login-attempt}

this filter was removed, no longer visible in the UI; however this information is still visible if you choose "All Log Types", so I moved what Garnik Nersisyan told me to update here to that section instead - see slack - https://workfront.slack.com/archives/CK10D8X53/p1795437469739109?thread_ts=1795162441.606009&cid=CK10D8X53
-->

<!--
Old note for this section:
Delete me October 2026
-->

<!--
Old text, Garnik asked me to replace it with the below text instead:

The system generates a Login Attempt audit log entry when a user does one of the following actions:

* Logs in, logs out, or fails a login attempt in Workfront (in a browser and in the mobile app)
* Logs in, logs out, or fails a login attempt in any Workfront integration (such as Workfront for Slack)
* Logs in or logs out of the Workfront API

Login Attempt Logs do not record when a Workfront administrator uses the Log In As feature.
-->

<!--

I got a slack from Miyuki Hazeyama and Garnik Nersisyan on Dec 2 that said this is still working, so I made the note available again (above) and I hid this note because they said this is inaccurate: 

>[!NOTE]
>
>Because all organizations have been onboarded to the Adobe Admin Console, this feature is no longer available.See your network or IT administrator if you need more information.
-->

<!-- 
this info is valid, per Garnik, but needs to be under All Log Types; I moved it there: 

The audit logs record the following: 

* A successful login
* An explicit logout
* A failed-login event processed by Workfront, including events received from its authentication service after Adobe Admin Console onboarding.

Coverage depends on the authentication flow. These logs are not a complete record of failed Adobe IMS or external identity-provider authentication attempts, and not every session expiration or termination is necessarily recorded. 

Entries do not distinguish browser from mobile activity and do not necessarily represent a fresh interactive login.

When a Workfront administrator uses Log In As, the resulting login audit entry displays System in the User Name field rather than an individual user's name. System attribution is also used for other system-context events and does not, by itself, identify a Log In As action.
-->


### Prioridad {#priority}

El sistema genera una entrada de registro de auditoría de prioridad cuando un usuario realiza una de las siguientes acciones:

* Crea una prioridad
* Cambia una prioridad:

  * Cambia el nombre
  * Cambia el color
  * La establece como predeterminada
  * Agrega, cambia o quita la descripción de la prioridad
  * Oculta o muestra la prioridad

* Elimina una prioridad

Para obtener más información acerca de la configuración de prioridades, vea [Crear y personalizar prioridades](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-priorities.md).

### Preferencia del proyecto {#project-preference}

El sistema genera una entrada de registro de auditoría Preferencias del proyecto cuando un usuario realiza una de las siguientes acciones:

* Crea un trimestre personalizado
* Cambia una preferencia de proyecto:

  * Lo bloquea o desbloquea
  * Cambia una de sus configuraciones
  * Lo habilita, deshabilita o edita
  * Edita un cálculo de escala de tiempo

* Elimina un trimestre personalizado

Para obtener más información acerca de las preferencias de proyecto, consulte [Configurar las preferencias de proyecto de todo el sistema](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

### Gravedad {#severity}

El sistema genera una entrada de registro de auditoría de gravedad cuando un usuario realiza una de las siguientes acciones:

* Crea una gravedad del problema
* Cambia la gravedad de un problema:

  * Cambia el nombre
  * Cambia el color
  * La establece como predeterminada
  * Cambia o elimina la descripción de la gravedad
  * Oculta o muestra la gravedad

* Elimina una gravedad del problema

Para obtener más información acerca de cómo configurar los roles, consulte [Crear o personalizar gravedades de problemas](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-issue-severities.md).

### Actualización de la zona protegida

Registra la programación y la cancelación de una actualización de zona protegida. No registra la finalización de la actualización.

### Estado {#status}

El sistema genera una entrada de registro de auditoría de estado cuando un usuario realiza una de las siguientes acciones:

* Crea un estado en el nivel de sistema o grupo
* Cambia un estado en el sistema o en el nivel de grupo:

  * Cambiarle el nombre
  * Lo convierte en un estado predeterminado
  * Lo bloquea o desbloquea
  * Lo oculta o no lo oculta
  * Cambia el color o la descripción

* Elimina un estado en el sistema o en el nivel de grupo

Para obtener más información sobre los estados, vea [Información general sobre los estados](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md).

### Preferencias de tareas y problemas {#tasks-issues-preferences}

El sistema genera una entrada de registro de auditoría Preferencias de tareas y problemas cuando un usuario cambia una preferencia de tareas y problemas de una de las siguientes maneras:

* Bloquea o desbloquea una preferencia
* Cambia la configuración de una preferencia
* Cambia una configuración de Access para tareas, problemas o solicitudes

Para obtener más información acerca de las preferencias de tareas y problemas, consulte [Configurar las preferencias de tareas y problemas en todo el sistema](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md).

### Usuario {#user}

El sistema genera una entrada de registro de auditoría de usuario cuando un usuario realiza una de las siguientes acciones:

* Crea un usuario

  <!--
  DRAFTED IN FLARE:
  Gevorg checking with Jonah on whether this note should be here:
  
  -->

  >[!NOTE]
  >
  >Debido a que todas las organizaciones se han incorporado a Adobe Admin Console, esta función ya no está disponible.Consulte al administrador de red o de TI si necesita más información.

* Elimina un usuario
* Cambia el nivel de acceso, la empresa, el equipo o el grupo de un usuario
* Activa un usuario
* Desactiva un usuario
