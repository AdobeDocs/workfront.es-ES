---
title: Crear campos
description: En Planificación de Workfront de Adobe, puede crear campos personalizados para cada tipo de registro. A continuación, puede asociar el campo con los registros de Planificación de Workfront.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 7e2bb0ee-5f25-4307-9fec-876590c0ae1a
last-update: '2026-04-01T18:23:03.000Z'
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/S5Cb-wdfeCKuogJgIlfVZ-J3rUn0ca0NG1-SSD2SPJA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '6351'
ht-degree: 40%
---
<!--
Should the structure of this article be like this other one: https://experienceleague.adobe.com/docs/workfront/using/administration-and-setup/customize/custom-forms/custom-form-builder/use-the-custom-form-builder/add-a-custom-field-to-a-custom-form.html?lang=es ??
-->

<!--
will they add a way to create fields elsewhere than in a table?! - how will that change the structure of this article? 
-->

<!--
Do we need this for FORMULAS: when we release permissions to RECORDS and we release referring lookup fields in a formula field, update considerations to say that lookup fields from linked records depends on the permissions to the record; if they have no permissions to view a linked record, they won't be able to use that records's lookup fields in a formula - not sure is needed??
-->

# Crear campos


<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas funciones también están disponibles mensualmente en el entorno de producción para los clientes que habilitaron lanzamientos rápidos. </span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

En Planificación de Workfront de Adobe, puede crear campos personalizados para los tipos de registro. A continuación, puede asociar los campos con los registros de Planificación de Workfront para mejorar la información de los registros.

Debe crear tipos de registro antes de poder crear campos que se asocien a ellos. Para obtener más información, consulte [Crear tipos de registro](/help/quicksilver/planning/architecture/create-record-types.md).

Puede crear campos de las siguientes maneras en Planificación de Workfront:

* [Desde cero](#create-fields-from-scratch)
* [Conectando tipos de registro](#create-fields-by-connecting-record-types)
* [Creando un tipo de registro](#create-fields-by-creating-a-record-type)
* [Creando un espacio de trabajo a partir de una plantilla](#create-fields-by-creating-a-workspace-from-a-template)
* [Mediante la importación de tipos de registro mediante un archivo CSV o de Excel](#create-fields-when-importing-record-types-from-a-csv-or-excel-file)
* [Mediante la importación de copias de campos de Workfront existentes](#create-fields-by-importing-them-from-workfront)

Para obtener más información acerca de los campos de Workfront Planning, vea [Información general sobre los campos de Workfront Planning](/help/quicksilver/planning/fields/fields-overview.md).

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Paquete de Adobe Workfront</p></td> 
   <td> 
<ul> 
<li><p>Cualquier Workfront o flujo de trabajo con un paquete de Planning</p></li>
O
<li><p>Cualquier paquete de Planning cuando se adquiere como producto independiente</p></li></ul>
   </td> 
  <tr> 
   <td role="rowheader"><p>Licencia de Adobe Workfront</p></td> 
   <td><p>Workflow Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Licencia de planificación de Adobe</p></td> 
   <td><p>Estándar de planificación</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Configuración de nivel de acceso</p></td> 
   <td> <p>Debe agregar un tipo de licencia de flujo de trabajo y de Planning al nivel de acceso cuando tenga un flujo de trabajo y un paquete de Planning a la vez</p>   
</td> 
  </tr>
  <tr> 
   <td role="rowheader"><p>Permisos de objeto</p></td> 
   <td>   <p>Administración de permisos en un espacio de trabajo</p>  
   <p>Los administradores del sistema tienen permisos para todos los espacios de trabajo, incluidos los que no crearon</p>  </td> 
  </tr>  
</tbody> 
</table>

Para obtener más información acerca de los requisitos de acceso de Workfront, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++   

<!--

Old:
 <table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard </p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a workspace and record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create.</p> </td> 
  </tr> 
</tbody> 
</table>
-->


## Consideraciones sobre los campos de registro

* Solo puede crear campos desde la vista de tabla.
* En el entorno de producción, se añaden los campos recién añadidos y son visibles desde todas las vistas de tabla.

  <span class="preview">En el entorno de vista previa, los campos recién agregados se agregan como campos ocultos en todas las vistas de tabla que los contienen. Los nuevos campos son visibles en la vista que se utiliza para agregarlos. </span>
* Para obtener una lista completa de consideraciones acerca de los campos de registro, vea [Información general sobre los campos de Workfront Planning](/help/quicksilver/planning/fields/fields-overview.md).

## Creación de campos conectando tipos de registro

Puede crear campos de registro vinculados al añadir una nueva conexión entre dos tipos de registro o un tipo de registro y un tipo de objeto de otras aplicaciones.

Para obtener información acerca de cómo conectar tipos de registros de Workfront Planning, vea [Conectar tipos de registros](/help/quicksilver/planning/architecture/connect-record-types.md).

<!--

## Create fields by importing record types using an Excel or CSV file
For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).
-->

## Creación de campos creando un tipo de registro

Al crear un tipo de registro, también se crean de forma predeterminada varios campos asociados al nuevo tipo de registro. Para obtener más información, consulte [Crear tipos de registro](/help/quicksilver/planning/architecture/create-record-types.md).

## Creación de campos creando un espacio de trabajo a partir de una plantilla

Planificación de Workfront de Adobe crea campos para los tipos de registro al crear un espacio de trabajo a partir de una plantilla.

Para obtener más información, consulte [Crear espacios de trabajo](/help/quicksilver/planning/architecture/create-workspaces.md).



## Crear campos al importar tipos de registros desde un archivo CSV o de Excel

Puede importar campos al importar tipos de registros mediante un archivo CSV o de Excel.

Para obtener más información, consulte [Crear tipos de registros](/help/quicksilver/planning/architecture/create-record-types.md).

## Cree campos importándolos desde Workfront

>[!IMPORTANT]
>
>La creación de campos mediante su importación desde Workfront no está disponible para los clientes que compraron Planning como producto independiente.

Puede importar copias de campos de Workfront existentes.

Al importar campos desde Workfront, se crea una copia de cada campo para un tipo de registro de Workfront Planning.

Después de copiar los campos, estos son independientes entre sí y no intercambian información.

Para obtener más información, consulte [Importar campos de Workfront](/help/quicksilver/planning/fields/import-fields-from-workfront.md).


## Crear campos desde cero {#create-fields-from-scratch}

<!--in a table (not sure if this can be done elsewhere?!-->

<!--the first 3 steps are the same as in Import fields from Workfront-->

{{step1-to-planning}}

1. Haga clic en el espacio de trabajo para cuyos registros desee crear campos.

   Se abre el espacio de trabajo y se muestran los tipos de registro.

   >[!TIP]
   >
   >No se pueden crear campos para tipos de registros globales en sus espacios de trabajo secundarios en el entorno Producción.
   >
   ><span class="preview">Puede crear campos para un tipo de registro global en el espacio de trabajo secundario en el entorno de vista previa. Los campos que son locales de un espacio de trabajo secundario solo son visibles desde ese espacio de trabajo. </span>


1. Haga clic en la tarjeta de un tipo de registro.

   Todos los registros existentes asociados al tipo de registro se muestran en las filas de la vista de tabla.

   >[!TIP]
   >
   >    Si no se muestra ningún registro, es posible que aún no tenga ningún registro, o que tenga aplicado un filtro que limite lo que ve en la pantalla.

   Todos los campos existentes asociados al tipo de registro se muestran en las columnas de la vista de tabla.

   >[!TIP]
   >
   >    Algunos campos pueden estar ocultos. Haga clic en Campos y habilite el conmutador de los campos que desee ver como columnas en la vista de tabla.

1. Haga clic en el icono **+** en la esquina superior derecha de la vista de tabla

   O

   Pase el puntero por encima del encabezado de cualquier columna, haga clic en la flecha hacia abajo después del nombre del campo y, a continuación, haga clic en **Insertar a la izquierda** o **Insertar a la derecha** para añadir el nuevo campo.
1. En la pestaña **Nuevo campo**, busque un tipo de campo en el cuadro **Tipo de campo** o seleccione uno de los siguientes tipos de campo:

   En la ficha **Nuevo campo**, busque un tipo de campo en el cuadro **Tipo de campo** con cualquier palabra clave relacionada, o seleccione uno de los tipos de campo que se enumeran a continuación.

   >[!TIP]
   >
   >    Puede escribir &quot;Presupuesto&quot; y los tipos de campo de Número y Moneda se muestran en una lista corta.



   * [Texto de línea única](#single-line-text)
   * [Párrafo](#paragraph)
   * [Selección múltiple](#multi-select)
   * [Selección única](#single-select)
   * [Fecha](#date)
   * [Número](#number)
   * [Porcentaje](#percentage)
   * [Divisa](#currency)
   * [Casilla de verificación](#checkbox)
   * [Fórmula](#formula)
   * [Personas](#people)
   * [Creado por](#created-by)
   * [Fecha de creación](#created-date)
   * [Última modificación realizada por](#last-modified-by)
   * [Fecha de la última modificación](#last-modified-date)
   * [ID de registro](#record-id)
   <!--
    * [Approved date](#approved-date)
    * [Approved by](#approved-by)
    -->
   <!--
    * [Object](#object-field-type)
    
    <div class="preview">

    * [Document](#document)

    </div>
    -->

   >[!IMPORTANT]
   >
   >* Los nombres de campo deben ser únicos por tipo de registro.
   >
   ><!--* <span class="preview">Field names cannot contain brackets, parentheses, colons, braces, or formula expressions.</span>-->
   >
   >* No se puede cambiar el tipo de campo después de guardarlo.
   >
   >* Puede utilizar cualquier palabra clave que pueda estar relacionada con cualquiera de los nombres de tipo de campo. Por ejemplo, si se busca &quot;Presupuesto&quot;, se mostrará el tipo de campo Número o Moneda.

1. Siga añadiendo cada campo, tal como se describe en las secciones siguientes.
1. (Opcional y condicional) Después de agregar un campo, pase el ratón sobre el nombre del campo en el encabezado de columna de la vista de tabla y haga clic en el menú desplegable **Más**; a continuación, seleccione **Editar campo** para editar el campo.

   Para obtener más información, consulte [Editar campos](/help/quicksilver/planning/fields/edit-fields.md).
1. (Opcional y condicional) Después de agregar un campo, pase el ratón sobre el nombre del campo en el encabezado de columna de la vista de tabla y haga clic en el menú desplegable **Más**, a continuación, **Eliminar** para eliminar el campo.

   Para obtener más información, consulte [Eliminar campos](/help/quicksilver/planning/fields/delete-fields.md).

1. (Opcional y condicional) Después de agregar un campo, pase el ratón sobre el nombre del campo en el encabezado de columna de la vista de tabla y haga clic en el menú desplegable **Más**; a continuación, seleccione **Compartir campo** para compartir el campo.

   Para obtener más información, consulte [Compartir campos](/help/quicksilver/planning/access/share-fields.md).

### Texto de línea única {#single-line-text}

Los campos de texto de una sola línea capturan información alfanumérica limitada. Por ejemplo, puede capturar la información del propietario, del responsable de departamento, del equipo o la unidad organizativa en un campo de texto de una sola línea. El contenido de un campo de texto de una sola línea puede tener hasta 1.000 caracteres. <!-- used to be 250 but just tested with 1000 and it allowed this as a maximum. -->

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Texto de una sola línea**.

   ![Tipo de campo de texto de una sola línea](assets/single-line-text-field-type.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:
   * **Nombre**: El nombre del campo, tal como aparecerá en una tabla o en la página Detalles del registro. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra cuando pasa el ratón sobre el encabezado de columna del campo en una tabla o cuando hace clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.

   * <span class="preview">**Hacer que los valores de este campo sean únicos para todos los registros**: Active esta configuración si desea que los valores de campo de todos los registros de este tipo sean únicos. Por ejemplo, si este campo almacena un identificador de texto único como código de serie, el código debe ser único para cada registro. Si el campo se importa en un espacio de registro secundario de un tipo de registro global, la restricción de campo también se aplica en el espacio de trabajo secundario. Sin embargo, los valores sólo están restringidos para registros que pertenecen al mismo espacio de trabajo. A medida que crea o edita registros, los valores duplicados se resaltan con una advertencia. La advertencia se aplica a todos los registros, independientemente de cómo los cree o edite (manualmente, importándolos, utilizando el formulario de solicitud o el servidor MCP de Workfront). </span>

   * **Acceso al campo**: indique los permisos que desea que tengan otros usuarios en este campo.
1. Haga clic en **Crear**.

   El nuevo campo de una sola línea se añade como una columna al tipo de registro y sus valores se pueden asociar con registros.


### Párrafo {#paragraph}

Los campos de párrafo capturan información alfanumérica adicional sobre un registro, similar al campo Descripción.

>[!TIP]
>
>* Puede tener un máximo de 20 campos de párrafo para un tipo de registro.
>
>* El contenido de un campo de párrafo puede tener hasta 10.000 caracteres.
>* Puede utilizar el formato de texto enriquecido para mejorar el contenido de los campos de párrafo cuando se muestran en la vista de tabla o en la página Detalles de un registro. Para obtener más información, consulte [Editar registros](/help/quicksilver/planning/records/edit-records.md).
>


1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Párrafo**.

   ![Tipo de campo de párrafo](assets/paragraph-field-type.png)


1. Añada la siguiente información en la pestaña **Nuevo campo**:
   * **Nombre**: El nombre del campo, tal como aparecerá en una tabla o en la página Detalles del registro. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Acceso al campo**: indique los permisos que desea que tengan otros usuarios en este campo.
1. Haga clic en **Crear**.

   El nuevo campo de párrafo se añade como una columna al tipo de registro y sus valores se pueden asociar con registros.


### Selección múltiple {#multi-select}

Puede utilizar un campo de selección múltiple para capturar información adicional en cualquier formato, seleccionando más de una opción en un menú desplegable.

>[!NOTE]
>
>Además de la funcionalidad descrita en esta sección, puede agregar nuevas opciones al editar el valor de campo de selección múltiple de un registro en línea, en la vista de tabla. Para obtener más información, consulte la sección &quot;Editar información sobre campos de selección única o múltiple&quot; en el artículo [Editar registros](/help/quicksilver/planning/records/edit-records.md).
>

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Selección múltiple**.

   ![Tipo de campo de selección múltiple](assets/multi-select-field-type.png)


1. Añada la siguiente información en la pestaña **Nuevo campo**:
   * **Nombre**: El nombre del campo, tal como aparecerá en una tabla o en la página Detalles del registro. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Opciones**: las opciones que los usuarios pueden seleccionar al actualizar este campo. Puede utilizar números y letras para el nombre de cada opción.
1. Haga clic en **Agregar opción** para agregar más opciones. No hay límite en la cantidad de opciones que se pueden añadir a un campo de selección múltiple.
1. (Opcional) Arrastre y suelte manualmente cada opción en el orden deseado o seleccione la
   Seleccione la opción **Ordenar opciones A-Z** si desea que las opciones se enumeren automáticamente en orden alfabético. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Opcional) Para quitar una opción, haga clic en el icono **x** a su derecha.
1. Haga clic en la muestra de color que hay a la izquierda de la opción para expandir el selector de color y personalizar el color de cada opción.

1. Haga clic en **Muestras** para seleccionar un color predefinido

   O

   Haga clic en **Personalizado** para seleccionar un color personalizado mediante un selector de color o un código hexadecimal.
1. Haga clic fuera del cuadro de color para cerrarlo.

1. En el campo **Opciones predeterminadas**, seleccione las opciones que desee mostrar en este campo de forma predeterminada. Puede elegir más de una opción. Los usuarios pueden eliminar las opciones predeterminadas al actualizar este campo.

1. Haga clic en **Crear**.

   El nuevo campo de selección múltiple se añadirá en forma de columna al tipo de registro y sus valores se podrán asociar a registros.

1. (Opcional) Pase el ratón sobre el nombre del campo en la vista de tabla, haga clic en el menú desplegable situado a la derecha del nombre del campo y, a continuación, haga clic en **Editar campo**.
1. Active la configuración **Mostrar valores** para mostrar los valores de cada opción. Los valores son los nombres de cada opción, tal como aparecen en la base de datos de Workfront.

   >[!NOTE]
   >
   >* Workfront asigna valores únicos a cada opción.
   >
   >* Los valores coinciden con el nombre de la opción en formato de minúsculas. Las palabras múltiples se separan con un guion bajo.
   >
   >* Los valores se pueden repetir entre varios campos, pero deben ser únicos para un campo.
   >
   > ![Mostrar alternancia de valor](assets/show-values-toggle-and-choices-with-values.png)

1. (Opcional) Utilice los valores de opción en sus llamadas de API y otras integraciones.
1. Actualice el campo **Acceso al campo** para indicar los permisos que desea que tengan otros usuarios en este campo.

### Selección única {#single-select}

Los campos de selección única capturan información adicional en cualquier formato mediante la selección de una opción en un menú desplegable.

>[!NOTE]
>
>Además de la funcionalidad descrita en esta sección, puede agregar nuevas opciones al editar el valor de campo de selección única de un registro en línea, en la vista de tabla. Para obtener más información, consulte la sección &quot;Editar información sobre campos de selección única o múltiple&quot; en el artículo [Editar registros](/help/quicksilver/planning/records/edit-records.md).
>

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Selección única**.

   ![Tipo de campo de selección única](assets/single-select-field-type.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:
   * **Nombre**: El nombre del campo, tal como aparecerá en una tabla o en la página Detalles del registro. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Opciones**: opciones disponibles para seleccionar en el menú desplegable después de guardar el campo. El nombre de cada opción puede tener tanto números como letras.

1. Haga clic en **Agregar opción** para agregar más opciones. No hay límite en la cantidad de opciones que se pueden añadir a un campo de selección única.
1. (Opcional) Arrastre y suelte manualmente cada opción en el orden deseado o seleccione la opción **Ordenar opciones A-Z** si desea que las opciones se enumeren automáticamente en orden alfabético. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Opcional) Para quitar una opción, haga clic en el icono **x** a su derecha.
1. Haga clic en la muestra de color que hay a la izquierda de la opción para expandir el selector de color y personalizar el color de cada opción.
1. Haga clic en **Muestras** para seleccionar un color predefinido

   O

   Haga clic en **Personalizado** para seleccionar un color personalizado mediante un selector de color o un código hexadecimal.

1. En el campo **Opción predeterminada**, seleccione la opción que desee mostrar en este campo de forma predeterminada. Solo puede elegir una opción. Los usuarios pueden eliminar la opción predeterminada al actualizar este campo.

1. Haga clic fuera del cuadro de color para cerrarlo.
1. Haga clic en **Crear**.

   El nuevo campo de selección única se añadirá en forma de columna al tipo de registro y sus valores se podrán asociar a registros.

1. (Opcional) Pase el ratón sobre el nombre del campo en la vista de tabla, haga clic en el menú desplegable situado a la derecha del nombre del campo y, a continuación, haga clic en **Editar campo**.
1. Active la configuración **Mostrar valores** para mostrar los valores de cada opción. Los valores son los nombres de cada opción, tal como aparecen en la base de datos de Workfront.

   >[!NOTE]
   >
   >* Workfront asigna valores únicos a cada opción.
   >
   >* Los valores coinciden con el nombre de la opción en formato de minúsculas. Las palabras múltiples se separan con un guion bajo.
   >
   >* Los valores se pueden repetir entre varios campos, pero deben ser únicos para un campo.
   >
   > ![Mostrar alternancia de valor](assets/show-values-toggle-and-choices-with-values.png)

1. (Opcional) Utilice los valores de opción en sus llamadas de API y otras integraciones.
1. Actualice el **acceso al campo** para indicar los permisos que desea que tengan otros usuarios en este campo.

### Fecha {#date}

Puede utilizar un campo de fecha para capturar información adicional en formato de fecha y hora.

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Fecha**.

   ![Tipo de campo de fecha](assets/date-field-type.png)


1. Añada la siguiente información en la pestaña **Nuevo campo**:

   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Formato de fecha**: El tipo de formato de fecha que desea mostrar en este campo. <!--update this casing - submitted bug for it-->
   * Seleccione entre los siguientes formatos:
     * **Corto**: 9/6/26
     * **Medium**: 9 de junio de 2026
     * **Long** 9 de junio de 2026
     * **Incluir hora**: Select utiliza esta opción si deseas incluir una marca de tiempo. De forma predeterminada, esta opción no está seleccionada. No se puede incluir un tiempo después de guardar el campo.

   * Seleccione entre las siguientes opciones:

     * **24hr**: Por ejemplo: 18:00
     * **12hr**: Por ejemplo: 6:00 PM
     * **Mostrar la misma zona horaria a todos los usuarios** y, a continuación, seleccionar **Zona horaria**: utilice Select si desea mostrar la misma marca de tiempo para todas las personas que vean el campo, independientemente de la zona horaria del usuario. La zona horaria seleccionada se añade al encabezado de columna de este campo.
   * **Acceso al campo**: indique los permisos que desea que tengan otros usuarios en este campo.

1. Haga clic en **Crear**.

   El nuevo campo de fecha se añadirá en forma de columna al tipo de registro y sus valores se podrán asociar a registros.

### Número {#number}

Los tipos de campo numéricos capturan información en formato numérico.

>[!TIP]
>
>Los campos de número se muestran como un campo de texto de una sola línea en un generador de formularios de solicitud.
>
>Sin embargo, el formato de campo se conserva y los valores de estos campos se muestran como números después de enviar la solicitud, en el tipo de registro y en la página de detalles de la solicitud.
>Para obtener más información, consulte [Crear y administrar un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).


1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Número**.

   ![Tipo de campo numérico](assets/number-field-type.png)
1. Añada la siguiente información en la pestaña **Nuevo campo**:

   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro.
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.

   * <span class="preview">**Hacer que los valores de este campo sean únicos para todos los registros**: Active esta configuración si desea que los valores de campo de todos los registros de este tipo sean únicos. Por ejemplo, si este campo almacena un identificador de número único como un número de serie, el número debe ser único para cada registro. Si el campo se importa en un espacio de registro secundario de un tipo de registro global, la restricción de campo también se aplica en el espacio de trabajo secundario. Sin embargo, los valores sólo están restringidos para registros que pertenecen al mismo espacio de trabajo. A medida que crea o edita registros, los valores duplicados se resaltan con una advertencia. La advertencia se aplica a todos los registros, independientemente de cómo los cree o edite (manualmente, importándolos, utilizando el formulario de solicitud o el servidor MCP de Workfront). </span>

   * **Precisión**: el número de decimales que desee registrar para el campo. Se pueden mostrar hasta 6 decimales.
   * **Permitir números negativos**: seleccione esta opción si desea permitir números negativos en este campo. Esta opción está desactivada de forma predeterminada.
   * **Acceso al campo**: indique los permisos que desea que tengan otros usuarios en este campo.

   >[!NOTE]
   >
   >    Si selecciona Permitir números negativos y los valores negativos se almacenan en los registros a los que está adjunto el campo, ya no podrá anular la selección de la configuración en el futuro.

1. Haga clic en **Crear**.

   El nuevo campo de número se añade como una columna al tipo de registro y sus valores se pueden asociar con registros.

### Porcentaje {#percentage}

Los tipos de campo de porcentaje capturan información en un formato numérico seguido de un signo de porcentaje.

>[!TIP]
>
>Los campos de porcentaje se muestran como un campo de texto de una sola línea en un generador de formularios de solicitud.
>
>Sin embargo, el formato de campo se conserva y los valores de estos campos se muestran como porcentajes después de enviar la solicitud, en el tipo de registro y en la página de detalles de la solicitud.
>Para obtener más información, consulte [Crear y administrar un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).


1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Porcentaje**.

   ![Tipo de campo de porcentaje](assets/percentage-field-type.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:
   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro.
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Precisión**: el número de decimales que desee registrar para el campo. Se pueden mostrar hasta 6 decimales.
   * **Permitir números negativos**: seleccione esta opción si desea permitir valores de porcentaje negativos en este campo. Esta opción está desactivada de forma predeterminada.

     >[!NOTE]
     >
     >Si selecciona Permitir números negativos y los valores negativos se almacenan en los registros a los que está adjunto el campo, ya no podrá anular la selección de la configuración en el futuro.

   * **Mostrar como**: en el menú desplegable, elija cómo desea que se muestren los valores de porcentaje en la vista de tabla. Seleccione entre las siguientes opciones:
     * **Número**: el valor porcentual se muestra como un número seguido del signo de porcentaje.
     * **Barra**: El valor porcentual se muestra como una barra junto al número de porcentaje. El color de relleno de la barra indica el valor porcentual. Esta es la selección predeterminada.
     * **Círculo**: el valor porcentual se muestra como el contorno de un círculo junto al número porcentual. El color de relleno del contorno del círculo indica el valor porcentual.
   * **Acceso al campo**: indique los permisos que desea que tengan otros usuarios en este campo.

   >[!NOTE]
   >
   >* La selección que realice en el campo Mostrar como solo se aplica al valor porcentual visible en la vista de tabla. El valor porcentual del campo se muestra como un número seguido del signo de porcentaje en cualquier otra parte de Workfront Planning. Esto también se aplica al campo de tipo porcentual cuando se muestra como un campo de búsqueda en las vistas de tabla de otros registros.
   >* Puede cambiar la selección Mostrar como cuando edite el campo más adelante.

1. Haga clic en **Crear**.

   El nuevo campo de porcentaje se añade como una columna al tipo de registro y sus valores se pueden asociar con registros.

### Divisa {#currency}

Los tipos de campo Divisa capturan información en un formato de número precedido por un símbolo de moneda.

>[!TIP]
>
>Los campos de moneda se muestran como un campo de texto de una sola línea en un generador de formularios de solicitud.
>
>Sin embargo, el formato de campo se conserva y los valores de estos campos se muestran como moneda una vez enviada la solicitud, en el tipo de registro y en la página de detalles de la solicitud.
>Para obtener más información, consulte [Crear y administrar un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Divisa**.

   ![Tipo de campo de divisa](assets/currency-field-type.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:
   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Divisa**: el tipo de divisa que desea mostrar en este campo. Esta es una lista de monedas según la Organización Internacional de Normalización (ISO).
   * **Precisión**: el número de decimales que desea registrar para el campo. Se pueden mostrar hasta seis decimales.

   <div class="preview">

   * **Tipo de acceso a datos financieros**: Select proporciona la opción para el tipo de acceso a datos financieros que los usuarios deben tener en su nivel de acceso para poder ver o editar este campo. Select desde las siguientes opciones;

     * **No se requieren permisos**: no necesitarán acceso a datos financieros para acceder a este campo.
     * **General**: si tienen **Ver finanzas generales**, pueden ver el campo; si tienen **Editar finanzas generales**, pueden editar los valores de campo.
     * **Facturación**: si tienen **Ver tarifas de facturación**, pueden ver el campo; si tienen **Editar tarifas de facturación**, pueden editar los valores de campo.
     * **Costo**: si tienen **Ver tarifas de costo**, pueden ver el campo; si tienen **Editar tarifas de costo**, pueden editar los valores de campo.

   </div>

   >[!NOTE]
   >
   ><span class="preview">Solo los campos de tipo Moneda requieren permisos para datos financieros. Para obtener más información, consulte [Conceder acceso a los datos financieros](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-financial.md).</span>


   * **Permitir números negativos**: seleccione esta opción si desea permitir valores de divisa negativos en este campo. Esta opción está desactivada de forma predeterminada.
   * **Acceso al campo**: indique los permisos que desea que tengan otros usuarios en este campo.

   >[!NOTE]
   >
   >    Si selecciona Permitir números negativos y los valores negativos se almacenan en los registros a los que está adjunto el campo, ya no podrá anular la selección de la configuración en el futuro.

1. Haga clic en **Crear**.

   El nuevo campo de divisa se añade como una columna al tipo de registro y sus valores se pueden asociar con registros.

### Casilla de verificación

Puede utilizar el tipo de campo Casilla de verificación para añadir una sola opción de casilla de verificación a un registro. Puede utilizar este campo para indicar un atributo o estado específico para ese registro en particular. Por ejemplo, puede utilizarlo como indicador para realizar un seguimiento de la finalización, la aprobación o cualquier otro atributo binario de cada registro.

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Casilla de verificación**.

   ![Tipo de campo de casilla de verificación](assets/checkbox-field-type.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:
   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Acceso al campo**: indique los permisos que desea que tengan otros usuarios en este campo.
1. Haga clic en **Crear**.

   El nuevo campo de casilla de verificación se añade como una columna al tipo de registro y sus valores se pueden asociar con registros.

### Fórmula

Los campos de fórmula generan un nuevo valor utilizando los valores existentes de otros campos en un tipo de registro y una función que indica cómo se deben calcular los valores existentes.

Para obtener más información, consulte [Información general sobre campos de fórmula](/help/quicksilver/planning/fields/formula-fields.md).

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Fórmula**.

   ![Nuevo campo de fórmula con lista de expresiones](assets/new-formula-field-with-list-of-expressions.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:

   * **Nombre**: escriba un nombre para el nuevo campo.
   * **Descripción**: agregue información sobre el nuevo campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Fórmula**: empiece a escribir al menos un carácter para tener acceso a una expresión y selecciónela cuando se muestre en la lista.
   * **Acceso al campo**: indique los permisos que desea que tengan otros usuarios en este campo.

1. Haga clic en la expresión seleccionada para mostrar la definición y ver su formato.

   ![Descripción de la expresión de fórmula](assets/description-of-formula-expression.png)

   Para obtener más información acerca de las expresiones admitidas, consulte [Información general sobre campos de fórmula](/help/quicksilver/planning/fields/formula-fields.md).


   >[!TIP]
   >
   >Recibirá un mensaje de advertencia al editar o crear un campo de fórmula que pueda causar una referencia circular a sí mismo o a campos compartidos. No se puede guardar un campo de fórmula que haga referencia a sí mismo o a elementos a los que se hace referencia en su cálculo.


1. Añada los nombres de campo tal y como se muestran en Planificación de Workfront para hacer referencia a ellos en una fórmula.

   >[!NOTE]
   >
   >* No se pueden añadir campos de tipo Selección múltiple en una fórmula.
   >
   >
   >* Debe escribir el nombre de los campos que incluye en las fórmulas tal como los ve en Workfront Planning. La sintaxis en modo de texto y los caracteres comodín de Workfront no se admiten en las fórmulas de Workfront Planning.
   >
   >* Puede hacer referencia a un campo que esté hasta 4 campos (y objetos) fuera del tipo de registro actual. Por ejemplo, si está creando un campo de fórmula para un tipo de registro Actividad (1) y la actividad está conectada al tipo de registro Campaña (2) que está conectado a un proyecto Workfront (3), puede hacer referencia al campo Presupuesto del proyecto (4) en la fórmula que está creando para el tipo de registro Actividad.
   >
   >![Se quitaron cuatro campos del presupuesto del proyecto de ejemplo de fórmula &#x200B;](assets/formula-example-project-budget-four-fields-removed.png)
   >

1. (Opcional) Haga clic en **Maximizar** para abrir el cuadro Fórmula en un área más grande.

   El cuadro Fórmula se abre en una ventana más grande.
1. (Opcional y condicional) Si ha abierto el cuadro Fórmula en un área más grande, haga clic en **Minimizar** para volver al cuadro del campo Fórmula original.

1. En el campo **Formato**, seleccione entre las siguientes opciones para identificar el formato del resultado mostrado en el campo de tipo de fórmula:

   * **Texto**: el resultado del campo de fórmula se muestra como texto sin formato.
   * **Número**: el resultado del campo de fórmula se muestra como un número.
   * **Porcentaje**: el resultado del campo de fórmula se muestra como un número seguido de un símbolo de porcentaje.
   * **Moneda**: el resultado del campo de fórmula se muestra como un número precedido o seguido por un símbolo de moneda.
   * **Etiquetas**: el resultado del campo de fórmula se muestra como una etiqueta con el nombre del objeto.

     >[!TIP]
     >
     >Recomendamos las etiquetas para los campos que muestran matrices. En este caso, cada miembro de la matriz se muestra como una etiqueta independiente.

     ![lista de formatos de campo de fórmula con etiqueta seleccionada resaltada](assets/formula-field-formats-list-with-tag-selected-highlighted.png)

   * **Fecha**: el resultado del campo de fórmula se muestra como una fecha.

     Se muestra una vista previa del aspecto que tendrá el resultado en el campo **Formato**.

     >[!WARNING]
     >
     >Si el resultado de la fórmula no coincide con el formato seleccionado, el campo mostrará un mensaje de error donde se muestra.

1. &#x200B;
   * Actualice el campo **Acceso al campo** para indicar los permisos que desea que tengan otros usuarios en este campo.

1. Haga clic en **Crear**.

   El nuevo campo de fórmula se añade como una columna al tipo de registro y sus valores se pueden asociar con registros.

### Personas

Puede utilizar el tipo de campo Personas para agregar un usuario a un registro. Este es un campo de escritura anticipada y solamente puede añadir usuarios de <!--, roles, or teams--> que ya existen en su instancia de Workfront.

>[!TIP]
>
>* Cuando se añade el nombre de un usuario en un campo Personas, su función de trabajo principal y su correo electrónico también se muestran en el campo. Debe tener activada la configuración Ver información de contacto para el objeto Usuarios en su nivel de acceso para poder ver el correo electrónico del usuario.
>
>* Solo los usuarios que se han añadido a Adobe Admin Console se muestran en los campos Personas. Los usuarios de Workfront no se muestran al intentar agregarlos en un campo Personas.
>
>* Los campos de personas se muestran como un tipo de campo de referencia (o conexión) en un generador de formularios de solicitud.
>
>Para obtener más información, consulte [Crear y administrar un formulario de solicitud en Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Personas**.

   ![Tipo de campo de persona](assets/people-field-type.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:
   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro.
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Permitir varios valores**: seleccione esta opción si desea permitir que los usuarios añadan más de un usuario en este campo. Esta opción está desactivada de forma predeterminada.

   >[!NOTE]
   >
   >    Si selecciona Permitir varios valores y se almacenan varios usuarios en los registros a los que se adjunta el campo, ya no podrá anular la selección de la configuración en el futuro al editar este campo.

1. En el campo **Usuario predeterminado** o **Usuarios predeterminados**, seleccione los usuarios que desee mostrar en este campo de forma predeterminada.

   Puede elegir más de un usuario si también seleccionó la opción **Permitir varios valores**.

   Los usuarios pueden eliminar los usuarios predeterminados cuando actualicen este campo.

   >[!TIP]
   >
   >Al desactivar usuarios seleccionados como predeterminados en esta configuración, se conservan los nombres de los usuarios como predeterminados. No quita el usuario desactivado del valor del campo y no hay indicación para otros de que el usuario haya sido desactivado.

1. Actualice el campo **Acceso al campo** para indicar los permisos que desea que tengan otros usuarios en este campo.

1. Haga clic en **Crear**.

   El nuevo campo de tipo Personas se añade como una columna al tipo de registro y sus valores se pueden asociar con registros.

### Creado por

Puede utilizar el tipo de campo Creado por para añadir el usuario que creó el registro a un registro. Este campo es de solo lectura y se rellena automáticamente con el nombre del usuario que había iniciado sesión cuando se creó el registro.

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Creado por**.

   ![Creado por tipo de campo](assets/created-by-field-type.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:

   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro. <!--this might change and they might prepopulate it with "Created by"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.

1. Haga clic en **Crear**.

   El nuevo campo Creado por tipo se añade como una columna al tipo de registro y sus valores se rellenan previamente con el nombre del usuario que creó cada registro.


### Fecha de creación

Puede utilizar el tipo de campo Fecha de creación para añadir la fecha en la que se creó el registro a un registro. Este es un campo de solo lectura y se rellena automáticamente con la fecha (y opcionalmente con la hora) en que se creó el registro.

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Fecha de creación**.

   ![Tipo de campo de fecha de creación](assets/created-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Añada la siguiente información en la pestaña **Nuevo campo**:

   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro. <!--this might change and they might prepopulate it with "Created date"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Formato de fecha**: seleccione entre los siguientes formatos:

     * **Configuración regional**: coincide con la configuración regional del explorador.
     * **Estándar**: 16/5/2023
     * **Largo**: 16 de mayo de 2023
     * **Europeo**: 16/5/2023
     * **ISO**: 16-5-2023
   * **Incluir hora**: Select utiliza esta opción si deseas incluir una marca de tiempo. De forma predeterminada, esta opción no está seleccionada. No se puede incluir un tiempo después de guardar el campo.

     Seleccione entre las siguientes opciones:

     * **24hr**: Por ejemplo: 18:00
     * **12hr**: Por ejemplo: 6:00 PM

1. Haga clic en **Crear**.

   El nuevo tipo de campo Fecha de creación se añade como una columna al tipo de registro y sus valores se rellenan previamente con la fecha (o fecha y hora) a la que se creó el registro.

### Última modificación realizada por

Puede utilizar el tipo de campo Última modificación realizada por para añadir a un registro el usuario que lo modificó por última vez. Este es un campo de solo lectura y se rellena automáticamente con el nombre del usuario que ha iniciado sesión cuando se actualizó el registro por última vez.

1. Empiece a crear un campo tal como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Última modificación realizada por**.

   ![Última modificación por tipo de campo](assets/last-modified-by-field-type.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:

   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro. <!--this might change and they might prepopulate it with "Created by"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.

1. Haga clic en **Crear**.

   El nuevo tipo de campo Última modificación realizada por se añade como una columna al tipo de registro y sus valores se rellenan previamente con el nombre del usuario que modificó cada registro por última vez.

### Fecha de la última modificación

Puede utilizar el tipo de campo Fecha de la última modificación para añadir la fecha en la que se modificó por última vez un registro a un registro. Este es un campo de solo lectura y se rellena automáticamente con la fecha (y opcionalmente con la hora) en la que se modificó el registro por última vez.

1. Empiece a crear un campo tal como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Fecha de creación**.

   ![Tipo de campo de fecha de última modificación](assets/last-modified-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Añada la siguiente información en la pestaña **Nuevo campo**:

   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro. <!--this might change and they might prepopulate it with "Created date"-->
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.
   * **Formato de fecha**: seleccione entre los siguientes formatos:

     * **Configuración regional**: coincide con la configuración regional del explorador.
     * **Estándar**: 16/5/2023
     * **Largo**: 16 de mayo de 2023
     * **Europeo**: 16/5/2023
     * **ISO**: 16-5-2023
   * **Incluir hora**: Select utiliza esta opción si deseas incluir una marca de tiempo. De forma predeterminada, esta opción no está seleccionada. No se puede incluir un tiempo después de guardar el campo.

     Seleccione entre las siguientes opciones:

     * **24hr**: Por ejemplo: 18:00
     * **12hr**: Por ejemplo: 6:00 PM

1. Haga clic en **Crear**.

   El nuevo tipo de campo Fecha de la última modificación se añade como una columna al tipo de registro y sus valores se rellenan previamente con la fecha (o fecha y hora) a la que se creó el registro.
<!--

### Approved date

You can use the Approved date field type to add the date when a request was approved and it resulted in the creation of the record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the request was approved by the last approver. In this case, the approval date should coincide with the date the record was created. 

>[!TIP]
>
>The Approved date field populates with information only for records that were created by submitting a request form associated with approvers. 
>
>If the form is associated with more than one approver, only the date of the last approval decision is recorded in the Approved date field.

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Approved date field type](assets/approved-date-field-type.png)

   1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field.  
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Approved date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record request was approved, if the record was created by submitting a request associated with approvers. 

### Approved by

You can use the Approved by field type to add the user who last approved the request to create a record. This is a read-only field, and it automatically populates with the name of the user who approved the request to create the record.

>[!TIP]
>
>The Approved by field populates with information only for records that were created by submitting a request form associated with approvers.
>
>If the form is associated with more than one approver, the name of all approvers are recorded in the Approved date field, separated by commas.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Approved by** field type.
 
   ![Approved by field type](assets/approved-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Approved by-type field is added as a column to the record type and its values are prefilled with the name of the user who last modified each record.  

-->

## ID de registro

Puede utilizar el tipo de campo Id. de registro para mostrar un identificador de solo lectura generado por el sistema para cada registro.

Cuando se crea, el campo de ID de registro se rellena automáticamente con un valor alfanumérico. Puede utilizarlo en campos de fórmula y en integraciones de API para identificar cada registro de forma exclusiva.

No se puede modificar manualmente el valor de un campo de Id. de registro.

1. Comience a crear un campo como se describe en la sección [Crear campos desde cero](#create-fields-from-scratch) de este artículo y, a continuación, seleccione el tipo de campo **Id. de registro**.

   ![Tipo de campo de id. de registro](assets/record-id-field-type.png)

1. Añada la siguiente información en la pestaña **Nuevo campo**:

   * **Nombre**: Nombre del campo tal como aparecerá en una tabla o en la página de registro.
   * **Descripción**: información adicional sobre el campo. La descripción de un campo se muestra al pasar el ratón por encima de la columna del campo en una tabla o al hacer clic en el icono de información situado junto al nombre del campo en la página de detalles del registro.

1. Haga clic en **Crear**.

   El nuevo campo de tipo Record ID se agrega como una columna al tipo de registro y sus valores se rellenan previamente con un valor alfanumérico.

<!--
<div class="preview">

## Document

You can use the Document field type to store and attach documents to records. 

(************add something about the limits - how many documents, what kind/ format are allowed*************)
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Document** field type.
 
(************add screen shot************ )

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
    
1. Click **Create**.

    The new Record ID-type field is added as a column to the record type and its values are prefilled with an alpha-numeric value. 

</div>
-->
<!--

## Object field type

You can use the Object field type when you need to store several fields that might include several pieces of information. For example, you can store the source, code, error message, or details of an object in one field. In this case, instead of having several separate single-line text fields for that, you can use an Object field to store all information in one place. 

For example, when using an Object-type field, you can store the following type of information: 

```
"{
""source"": ""string"",
""code"": ""string"",
""subCode"": ""string"",
""message"": ""string"",
""details"": ""string""
}"

```

You can also store an array of values in one field and you would rather rely on user input for each element of the array, instead of using a multi-select field type for the same purpose. For example, you can store information in the following format: 

`["EMEA", "APAC"] `

Consider the following when using Object-type fields:

* In addition to strings and arrays, you can store other value formats like HTML.
* There is no format validation for this field. 
* Object-type fields have a limit of 10,000 characters.

Create an Object field: 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.

    ![Object field type](assets/object-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. (***********this might change and they might prepopulate it with "Created date"********)
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.

1. Click **Create**.

    The new Object-type field is added as a column to the record type.

-->




