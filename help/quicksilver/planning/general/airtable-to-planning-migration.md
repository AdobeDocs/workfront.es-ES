---
title: Migración de Airtable a Workfront Planning con CX Enterprise Coworker
description: Puede mover una base de Airtable a Adobe Workfront Planning mediante Adobe CX Enterprise Coworker. El compañero lee la base, propone cómo su estructura se asigna a Planning, crea un espacio de trabajo coincidente y carga los datos en él. Revisa el plan y aprueba cada cambio antes de que se realice.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-14T20:15:30.359Z'
TQID: 'https://experienceleague.adobe.com/sbbvb1V9vuwmJI88eASryDKMy2m-e48IY34u8K5qFiI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# Migración de Airtable a Workfront Planning con CX Enterprise Coworker

<!-- add to TOC and miniTOC-->
<!--below - from Claude, not edited yet, as of D ec 18, 2026-->

## Información general

Puede mover una base de Airtable a Adobe Workfront Planning mediante el complemento de migración de Airtable para Adobe CX Enterprise Coworker. El compañero lee la base, propone cómo su estructura se asigna a Planning, crea un espacio de trabajo coincidente y carga los datos en él. Revisa el plan y aprueba cada cambio antes de que se realice.

El compañero convierte el contenido Airtable en Planning de la siguiente manera:

* **Base:** se convierte en un área de trabajo de Planning.
* **Tablas:** se convierten en tipos de registro.
* **Campos:** se convierten en campos del tipo de registro coincidente. Los campos de selección única conservan sus opciones originales. Las fechas se convierten en campos de fecha, el presupuesto en un campo de moneda, las horas estimadas en un campo de número y los campos de texto largo como el objetivo permanecen como texto largo.
* **Registros:** se han cargado en los tipos de registros coincidentes.
* **Registros vinculados:** se convierten en conexiones de Planning. Airtable almacena cada vínculo en ambas tablas, por lo que Coworker crea cada relación una vez y omite los campos inversos duplicados.

El compañero carga los datos en este orden: espacio de trabajo, tipos de registro y campos, registros y, a continuación, conexiones. Cuando termina, compara los recuentos de registros de cada tabla y los registros de comprobaciones puntuales.

El compañero tiene acceso de solo lectura a su base Airtable. No cambia ni elimina nada en Airtable.

El ejemplo de este artículo migra una base de lanzamiento de productos de primavera con cuatro tablas (Equipo, Canales, Campañas y Entregables) y 33 registros.

### Requisitos de acceso

* Un administrador de Workfront debe completar la configuración única que se describe en este artículo.
* Necesita una cuenta Airtable que pueda acceder a la base que desea migrar y pueda crear un token de acceso personal.
* Necesita permiso para crear espacios de trabajo en Workfront Planning.

### Limitaciones

* Airtable es la única fuente compatible. La migración desde monday.com se mostrará próximamente.
* El compañero no hace una comparación registro por registro independiente con Airtable. Revise los datos cuando finalice la migración.
* Los campos de divisa utilizan USD si el Compañero de trabajo no puede determinar el código de divisa a partir de la configuración Airtable.

## Completar la configuración única

Complete estos dos pasos antes de la primera migración. No es necesario que los repita para migraciones posteriores.

### Permitir herramientas de escritura

Un administrador completa este paso una vez por cada instancia de Workfront. Sin herramientas de escritura, el compañero puede leer Workfront, pero no puede crear nada.

1. En Workfront, vaya a **Configuración** > **Sistema** > **Preferencias**.
2. En la sección **Preferencias de compañeros de trabajo y MCP**, active **Escribir herramientas de MCP**.
3. Seleccione **Guardar**.

### Instalación del complemento de migración de Airtable

Cada usuario instala el complemento una vez. Como alternativa, un administrador puede instalarlo una vez para toda la organización.

1. En Workfront, abra el conmutador de aplicaciones y seleccione **Compañero**.
2. Vaya a **Personalizaciones** > **Complementos**.
3. Busque **Airtable**.
4. Instale el complemento **Migración de Airtable**. Una vez instalado, la tarjeta muestra el botón **Quitar**.
5. (Opcional) Para instalar el complemento para toda la organización, un administrador selecciona la pestaña **Organización** en la parte superior de la página y la instala allí en lugar de en la pestaña **Usuario**.

## Migre su base Airtable

### Paso 1: Inicio de la migración

1. En Workfront Planning, vaya a la página **Workspaces** y seleccione **Crear espacio de trabajo**.
2. Select **Migrar datos**.
3. En el cuadro de diálogo **Migrar datos desde otra herramienta**, seleccione **Airtable** y, a continuación, seleccione **Iniciar**.

El compañero se abre en un panel junto a la página.

### Paso 2: Conectar Airtable

El compañero necesita un token de acceso personal que le proporcione acceso de solo lectura a su base.

1. En el diálogo **Conectar Airtable**, seleccione **Crear un token en Airtable**. Airtable Builder Hub se abre en una nueva pestaña.
2. En Builder Hub, seleccione **Crear token**.
3. En el campo **Nombre**, escriba un nombre para el token, por ejemplo `Workfront Planning read access`.
4. En **Acceso**, seleccione **Agregar una base** y agregue solamente la base que desee migrar.
5. En **Ámbitos**, seleccione **Agregar un ámbito** y agregue ambos ámbitos:
   * `data.records:read` para leer sus registros
   * `schema.bases:read` para leer la estructura de su base
6. Select **Crear token** y copie el token.
7. Vuelva a Workfront, pegue el token en el campo **Token de acceso personal** y seleccione **Conectar e iniciar**.

Coworker guarda el token en sus secretos de Coworker y comienza a leer su base.

### Paso 3: Revisar el plan

Coworker lista sus bases Airtable, inventario las tablas y recuentos de registros, y luego propone un plan. En el ejemplo, encontró las cuatro tablas y los 33 registros.

Antes de cambiar nada, el compañero resume cómo asignará su base a Planning y pregunta dónde cargar los datos.

1. Revise la asignación propuesta de tablas, campos y vínculos.
2. En la pregunta **Workspace**, seleccione una de estas opciones:
   * **Nuevo espacio de trabajo:** crea un espacio de trabajo con el nombre de su base y usa la asignación tal como se muestra.
   * **Espacio de trabajo existente:** carga los datos en un espacio de trabajo al que usted asigne un nombre.
   * **Cambiar asignación:** permite describir primero los cambios en la asignación.
3. Seleccione **Enviar**.

También puede escribir una pregunta aclaratoria o indicarle a su compañero que haga algo diferente en el cuadro de mensaje.

### Paso 4: Aprobar los cambios

El compañero crea el espacio de trabajo después de enviar la respuesta. Solicita permiso una vez para cada nuevo tipo de cambio, por ejemplo, para crear tipos de registros y crear registros.

1. Cuando aparezca una tarjeta **Compañero de trabajo que necesita su permiso para realizar la siguiente operación**, revise la operación.
2. Active la marca de verificación para aprobarla o seleccione la X para rechazarla.
3. Repita el proceso para cada tarjeta que aparezca hasta que finalice el trabajo.

Si un paso falla, el compañero lo reintenta. En el ejemplo, los campos de fecha fallaron en el formato y el Compañero de trabajo los volvió a intentar junto con los campos de conexión.

## Verificar los resultados

Cuando finaliza la migración, el compañero informa de lo que se ha movido. El resumen incluye una tabla que compara el recuento de registros de cada tabla Airtable con el número de registros creados en Planning y notas sobre cómo se asignaron los campos y los vínculos.

1. En el resumen, seleccione **Abrir espacio de trabajo**.
2. Abra cada tipo de registro y confirme que los registros, los valores de campo y las conexiones tienen el aspecto correcto. Por ejemplo, en el tipo de registro Campañas, compruebe que se han completado las opciones Estado, Presupuesto, Objetivo, Fecha de lanzamiento, Propietario, Canales y Entregables.
3. Compara los recuentos con tu base Airtable. En el ejemplo, Equipo tenía 6 registros, Canales 7, Campañas 5 y Entregables 15, y se crearon todos.

Su base Airtable ya está lista para planificarse en Workfront.
