---
title: Información general sobre las limitaciones de objetos de Planificación de Workfront de Adobe
description: Planificación de Workfront de Adobe tiene límites en cuanto a la cantidad de objetos que se pueden crear en la instancia. Existen límites de objetos para mejorar el rendimiento del producto y la experiencia con Planificación de Workfront.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 2a640cd5-f4a8-4ff3-81b6-32f85f6e4535
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/WmG-52JaTKD-0-bH2qKniwUBrpGyOKz5jJ3s9nwd12A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: fa658b5cb085e16da5c92763a0b5d5dcc778ea13
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 29%
---
<!--keep the 30 connection limit in yellow till Jan 2026-->

# Información general sobre las limitaciones de objetos de Planificación de Workfront de Adobe

<span class="preview">La información resaltada en esta página hace referencia a una funcionalidad que aún no está disponible de forma general. Solo está disponible en el entorno de vista previa para todos los clientes. Después del lanzamiento en Vista previa, las mismas características también están disponibles mensualmente en el entorno Producción para los clientes que habilitaron lanzamientos rápidos.</span>

<span class="preview">Para obtener información sobre las versiones rápidas, consulte [Habilitar o deshabilitar las versiones rápidas para su organización](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}


Planificación de Workfront de Adobe tiene límites en cuanto a la cantidad de objetos que se pueden crear en la instancia. Existen límites de objetos para mejorar el rendimiento del producto y la experiencia con Planificación de Workfront.

En la tabla siguiente se muestran los límites de la cantidad de objetos que se pueden crear en Planificación de Workfront. Las limitaciones están sujetas a cambios.

| Objeto de Planificación de Workfront de Adobe | Límite |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
| Número de espacios de trabajo de una instancia de Workfront | Ilimitado* |
| Número de secciones de un espacio de trabajo | 50 |
| Número de tipos de registro para un espacio de trabajo | 100 (incluye los tipos de registro de todas las secciones y los que se crean al utilizar una plantilla de espacio de trabajo) |
| Número de registros para un tipo de registro en Producción | 25,000 |
| <span class="preview">Número de registros para un tipo de registro en vista previa</span> | <span class="preview">Planning Select: 25.000 <br> Planning Prime: 50.000 <br> Planning Ultimate: 100.000</span> |
| Número de registros de un espacio de trabajo | Planning Select: 25 000 <br> Planning Prime: 500 000 <br> Planning Ultimate: 1 000 000 |
| Número de registros totales de una instancia de Workfront Planning | Planning Select: 500.000 <br> Planning Prime: 2.000.000 <br> Planning Ultimate: Unlimited |
| Número de campos para un tipo de registro o taxonomía | 500 |
| Número de caracteres de un campo de texto de una sola línea | 1.000 caracteres |
| Número de caracteres de un campo de párrafo | 10.000 caracteres |
| Número de campos de párrafo para un tipo de registro | 20 campos de párrafo |
| Tamaño del archivo que puede utilizar para importar información en una tabla de tipo de registro | 1 MB |
| Tamaño del archivo que puede utilizar para importar información en una tabla de tipo de registro a través de la API | 1,5 MB |
| Velocidad a la que se pueden realizar solicitudes de API | 200 solicitudes por minuto |
| Número de vistas que un usuario puede crear para un tipo de registro | 100 |
| Tamaño del archivo CSV de Excel que puede importar para crear tipos de registros | 5 MB |
| Número de filas que puede importar en un archivo CSV o de Excel para crear tipos de registros | 25.000 |
| Número de columnas que se pueden importar en un archivo CSV o de Excel para crear tipos de registros | 500 |
| Número de filas que se pueden importar en un archivo CSV o de Excel con CX Enterprise Coworker para crear registros | más de 10.000 |
| Número de campos de fórmula para un tipo de registro | 20 |
| Número de campos de conexión para un tipo de registro | 30 |
| Número de caracteres en una expresión de campo de fórmula | 50.000 |
| Número de entidades (usuarios, funciones, equipos, empresas y grupos) con las que puede compartir un objeto de Planning | 100 |
| Número de registros que se pueden compartir de forma masiva al mismo tiempo | 100 |
| Número de tipos de registro en una jerarquía | 4 |
| Número de jerarquías en un espacio de trabajo | 5 |
| Número de registros de un tipo de registro principal conectados a un registro de un tipo de registro secundario, dentro de una jerarquía | 10 |
| Número de registros conectados a un registro en un tipo de conexión de selección múltiple, sin una jerarquía configurada entre los registros | 500 |
| <span class="preview">Número de campos de búsqueda por tipo de registro</span> | 40 |
| <span class="preview">Número de campos de búsqueda de texto largo por tipo de registro</span> | 5 |
| <span class="preview">Número de caracteres en el valor de una sola celda de campo de búsqueda de texto largo (en la vista de tabla)</span> | 50 000 caracteres |
| <span class="preview">Número de espacios de trabajo en los que se puede importar un tipo de registro global en </span> | 100 |
| <span class="preview">Número de campos que un tipo de registro global puede tener </span> | <span class="preview">500 en el espacio de trabajo original principal <br> 100 campos locales en todos los demás espacios de trabajo secundarios</span> |



* Recomendamos no tener demasiados espacios de trabajo, ya que podrían resultar difíciles de administrar y los flujos de trabajo podrían estar demasiado fragmentados.

Para obtener información sobre los precios y el empaquetado de Workfront Planning, póngase en contacto con su administrador de cuentas.

<!--
****************KEEP THIS COMMENTED OUT:

**This functionality has been temporarily removed and it will be available at a later date.**********************
-->


<!--
OLD limitations (before GA:)

|       Adobe Workfront Planning  object                                                          |                                                        Limit                                                    |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
|     Number of Workspaces for one Workfront instance                                      |   1,000                                                                                                         |
|     Number of sections for one workspace                                      |   50                                                                                                         |
|     Number of Record Types for one workspace                                            |   1,000 (this includes record types from all sections and those that are created when using a workspace template)  |
|     Number of records for one record type                                               |   50,000                                                                                                        |
|     Number of fields for one record type or taxonomy                            |   500                                                                                                           |
|     Number of characters for a text field                                                               |   1,000 characters                                                                                              |
|     Size of file that you can paste in a record type table                    |   1MB                                                                                                           |
|     Size of file that you can import through the API for a record type table  |   1.5MB                                                                                                         |
|     The rate at which API requests can be made                                    |   200 requests per minute                                                                                       |
| Number of views one user can create for one record type | 100 |

-->
<!--| Size of CSV of Excel file you can import* | 5MB |-->

<!--
[!IMPORTANT]
>
>*This functionality has been temporarily removed and it will be available at a later date.
-->
