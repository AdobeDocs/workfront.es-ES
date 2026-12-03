---
title: Crear y usar constantes de fórmula
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: Las constantes de fórmula son expresiones reutilizables y definidas globalmente a las que se puede hacer referencia en campos calculados.
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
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
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '716'
ht-degree: 6%
---
# Crear y usar constantes de fórmula

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

Las constantes de fórmula son expresiones reutilizables y definidas globalmente a las que se puede hacer referencia en campos calculados en Adobe Workfront.

Al igual que un campo calculado, una constante de fórmula tiene tres componentes:

* **Nombre:** Identificador único que no se puede cambiar después de crear la constante.
* **Expresión:** Una expresión de fórmula válida.
* **Descripción:** (opcional) el propósito de la constante de fórmula.

A diferencia de los campos calculados, cuyas expresiones se definen dentro de un formulario personalizado específico, las constantes de fórmula se definen globalmente. Puede reutilizar la misma expresión en varios formularios personalizados sin duplicar la lógica de cálculo.

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Paquete de Adobe Workfront</td> 
   <td><p>Cualquiera</p></td> 
  </tr> 
  <tr> 
   <td>Licencia de Adobe Workfront</td> 
   <td><p>Estándar</p>
       <p>Plan</p></td>
  </tr> 
  <tr> 
   <td>Configuraciones de nivel de acceso</td> 
   <td> <p>Acceso administrativo a formularios personalizados</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Crear una constante de fórmula

{{step-1-to-setup}}

1. En el panel izquierdo, haga clic en **Forms personalizado** y luego en **Constantes de fórmula**.

   La página Constantes de fórmula muestra una lista de las constantes de fórmula existentes.

1. Haga clic en **Nueva constante de fórmula**.
1. Introduzca un nombre único para la constante de fórmula.

   No puede cambiar el nombre después de guardar la constante de fórmula.
1. Introduzca una expresión válida.
1. (Opcional) Introduzca una descripción.
1. Haga clic en **Guardar**.

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**Ejemplo:** La constante de fórmula siguiente calcula el número de días entre la fecha de inicio planeada de un proyecto y una fecha de lanzamiento personalizada.
>
><table style="table-layout:auto">
>&gt; <col>
>&gt; <col>
>&gt; <tbody>
>&gt;  <tr><td role="rowheader">Nombre</td><td>DaysUntilRelease</td></tr>
>&gt;  <tr><td role="rowheader">Expresión</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>&gt;  <tr><td role="rowheader">Descripción</td><td>Calcula el número de días entre la fecha de inicio planificada y la fecha de lanzamiento.</td></tr>
>&gt; </tbody>
>&gt;</table>
>
>Esta expresión combina un campo nativo (`plannedStartDate`) y un campo personalizado (`releaseDate`).

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## Usar una constante de fórmula en un campo calculado

1. Abra un formulario personalizado.
1. Select es un campo calculado.
1. Haga clic en **Maximizar** para abrir el editor de cálculos.
1. Busque la sección **Constantes de fórmula** en el lado derecho del editor.
1. Haga clic en la constante de fórmula para insertarla en la expresión o introduzca su referencia directamente en el editor de expresiones.

Las referencias de constantes de fórmula utilizan la sintaxis `{CONST:constantName}`, similar a las referencias de campo personalizadas, que utilizan la sintaxis `{DE:fieldName}`.

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**Ejemplo:** Para hacer referencia a la constante de fórmula DaysUntilRelease, escriba `{CONST:DaysUntilRelease}`.
>
>También puede combinar constantes de fórmula con otras funciones, campos y operadores. Por ejemplo, la siguiente expresión comprueba si el número de días hasta la publicación supera los 30:
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

Para obtener más información acerca de los campos calculados, vea [Agregar campos calculados a un formulario](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md).

## Utilizar campos nativos y personalizados en constantes de fórmula

Los campos calculados están asociados a los tipos de objeto de sus formularios personalizados, por lo que sus expresiones solo pueden hacer referencia a los campos admitidos por esos tipos de objeto. Por ejemplo, puede utilizar el campo nativo `{firstName}` en un campo calculado en un formulario personalizado de usuario, pero no en un formulario personalizado de proyecto.

Las constantes de fórmula no están asociadas a un tipo de objeto específico. Al definir uno, puede hacer referencia a cualquier campo nativo o personalizado del sistema.

Las restricciones de tipo de objeto se siguen aplicando cuando se utiliza una constante de fórmula en una expresión. Por ejemplo, una constante de fórmula denominada FullName tiene esta expresión:

`CONCAT({firstName}, " ", {lastName})`

Puede utilizar esta constante en un campo calculado en un formulario personalizado de usuario. No se puede utilizar en un formulario personalizado de Project, ya que el tipo de objeto Project no admite los campos a los que se hace referencia.

La definición de una constante de fórmula globalmente no anula las restricciones de tipo de objeto.

## Anidar constantes de fórmula

Una constante de fórmula puede hacer referencia a otras constantes de fórmula. Esto permite dividir cálculos complejos en expresiones más pequeñas y reutilizables.

>[!INFO]
>
>**Ejemplo:** La constante de fórmula ReleaseDurationInWeeks hace referencia a la constante de fórmula DaysUntilRelease para calcular la duración en semanas.
>
>Nombre: `ReleaseDurationInWeeks`
>
>Expresión: `{CONST:DaysUntilRelease} / 7`

## Edición de una constante de fórmula

Después de crear una constante de fórmula, no se puede cambiar su nombre. Puede actualizar su expresión.

Cuando se edita una constante de fórmula, el cuadro de diálogo de edición muestra los formularios personalizados que hacen referencia a ella en sus expresiones de campo calculado.

Al guardar los cambios, la casilla de verificación **Aplicar a los cálculos existentes** controla si los valores de los campos calculados existentes se vuelven a calcular con la expresión actualizada:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Seleccionado</td> 
   <td>Después de guardar, se vuelven a calcular los cálculos de todos los objetos existentes que tienen adjuntos los formularios personalizados afectados.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">No seleccionado</td> 
   <td>Los valores de campos calculados existentes no cambian al guardar. Los cálculos posteriores utilizan la expresión actualizada.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## Limitaciones constantes de fórmula

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Unicidad de nombre</td> 
   <td>Cada constante de fórmula debe tener un nombre único.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Modificación de nombre</td> 
   <td>No puede cambiar los nombres después de crear la constante.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Constantes por expresión calculada</td> 
   <td>Máximo de 100.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Profundidad constante anidada</td> 
   <td>Máximo de 10 niveles.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Compatibilidad de tipo de objeto</td> 
   <td>Todos los campos a los que se hace referencia deben ser compatibles con el tipo de objeto en el que se utiliza la constante.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
