---
product-area: documents;workfront-integrations
navigation-topic: adobe-cloud-drive
title: Instalar Adobe Cloud Drive
description: Instale Adobe Cloud Drive en su equipo con Mac o Windows para poder trabajar con sus proyectos de almacenamiento en la nube de Adobe directamente en el Finder o el Explorador de archivos.
author: Courtney
feature: Digital Content and Documents, Workfront Integrations and Apps
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: eb8e99bec12b161958e9127e28ef208de7a0c2cf
workflow-type: tm+mt
source-wordcount: '552'
ht-degree: 6%
---
# Instalar Adobe Cloud Drive

Para trabajar con sus proyectos de almacenamiento en la nube de Adobe en su equipo de escritorio, instale Adobe Cloud Drive en su equipo con Mac o Windows.

Para obtener información sobre qué es Adobe Cloud Drive y qué puede hacer con ella, consulte [Información general sobre Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/adobe-cloud-drive-overview.md).

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Versión de Adobe Workfront</td> 
   <td><p>Debe contar con una versión de Workfront que admita el almacenamiento en la nube de Adobe. Si su organización aún no tiene una versión compatible, póngase en contacto con el representante de cuentas de Adobe.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Productos adicionales</td> 
   <td><p>Un Adobe ID para iniciar sesión en Adobe Cloud Drive</p></td> 
  </tr> 
 </tbody> 
</table>

Para obtener más información, consulte [Requisitos de acceso en la documentación de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Requisitos previos

Antes de instalar Adobe Cloud Drive, asegúrese de lo siguiente:

* El dispositivo cumple los requisitos del sistema enumerados en la sección [Requisitos del sistema](#system-requirements) de este artículo.
* Su organización dispone de una versión de Workfront que admite el almacenamiento en la nube de Adobe.

Si su organización administra las instalaciones de aplicaciones por usted y no ve que Adobe Cloud Drive esté disponible para descargar, póngase en contacto con su administrador de Workfront.

## Requisitos del sistema

**Sistemas operativos:**

* macOS 13.5 o posterior (Intel y Apple Silicon)
* Windows 11 22H2 (22621.6060) o posterior (x64)
* Windows 11 23H2 (22631.6199) o posterior (ARM)

**Hardware:**

* Mínimo de 4 GB de RAM
* 500 MB de espacio libre en disco para la aplicación
* Espacio adicional para archivos en caché (varía según el uso)

**Red:**

* Conexión a Internet para la configuración y sincronización iniciales
* Se recomienda una conexión estable para el rendimiento

Para asegurarse de que Adobe Cloud Drive puede llegar a los servicios de los que depende, permita los extremos de red enumerados en [extremos de red de Adobe](https://helpx.adobe.com/in/enterprise/kb/network-endpoints.html).

## Descargar el instalador

1. Vaya a [Distribución de software de Adobe](https://experience.adobe.com/#/downloads).

1. Inicie sesión con su Adobe ID.
1. En la lista de descargas de **General**, busque **Adobe Cloud Drive**.
1. Select instala el instalador para su sistema operativo:

   * **macOS:** Adobe Cloud Drive para Mac (ARM64 o Intel)
   * **Windows:** Adobe Cloud Drive para Windows (x64 o ARM64)

1. Haga clic en **Descargar**.

   >[!IMPORTANT]
   >
   >Si no ve el programa de instalación de Adobe Cloud Drive, es posible que su organización no esté en una versión de Workfront que admita el almacenamiento en la nube de Adobe. Póngase en contacto con el administrador de Workfront.

## Instalar Adobe Cloud Drive

Utilice el procedimiento del sistema operativo.

### Instalar en macOS

1. Abra el archivo `.dmg` descargado.
1. Haga doble clic en el icono de instalación que aparece.
1. Siga el asistente de configuración en pantalla.

1. Cuando se le solicite, inicie sesión con su Adobe ID.

   Si ya se está ejecutando otra aplicación de escritorio de Adobe y ha iniciado sesión, Adobe Cloud Drive utilizará esa sesión activa automáticamente.

### Instalar en Windows

1. Ejecute el programa de instalación de `.exe` descargado.

1. Siga las indicaciones del asistente de instalación.
1. Haga clic en **Instalar** cuando se le solicite.
1. Inicie **Adobe Cloud Drive** desde el menú Inicio.
1. Cuando se le solicite, inicie sesión con su Adobe ID.

## Compruebe la instalación

Después de la instalación, Adobe Cloud Drive aparecerá como una unidad montada en el equipo:

* **macOS:** en la barra lateral del Finder en **Ubicaciones**, como **Adobe Cloud Drive**.
* **Windows:** en el Explorador de archivos bajo **Este equipo**, como **Adobe Cloud Drive**.

>[!NOTE]
>
>En Mac, los usuarios deben hacer clic en Habilitar en Finder la primera vez que seleccionan Adobe Cloud Drive en Ubicaciones después de la instalación.


Debería ver los proyectos de almacenamiento en la nube de Adobe enumerados como carpetas dentro de la unidad.

Para obtener información acerca de cómo trabajar con sus proyectos en la unidad, vea [Usar Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md).
