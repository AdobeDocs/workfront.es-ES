---
title: Preguntas frecuentes y prácticas recomendadas del Asistente de IA
content-type: reference
description: Conozca las prácticas recomendadas para utilizar el Asistente de IA y vea una lista de ejemplos rápidos.
author: Jenny
feature: Get Started with Workfront
exl-id: 34a60482-e060-49f9-bbaf-8aed85845e26
TQID: 'https://experienceleague.adobe.com/FTfet4al9-gwRXHYFzVlC3qrDfW8HUJA22sHN00eKOM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 0de9444072216df04c81e0fe669a9ae2a19d6404
workflow-type: tm+mt
source-wordcount: '785'
ht-degree: 5%
---
# Preguntas frecuentes y prácticas recomendadas del Asistente de IA

>[!IMPORTANT]
>
>A partir de septiembre de 2026, AI Assistant pasará a ser CX Enterprise Coworker, una interfaz conversacional para realizar el trabajo. El asistente de IA no estará disponible después del 15 de abril de 2027. Para obtener información sobre el compañero, consulte [Información general sobre CX Enterprise Coworker en Workfront](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md).

El asistente de IA de Workfront es una potente herramienta que puede ayudarle a realizar su trabajo de forma más eficaz al ofrecer información útil acerca de los datos de su cuenta y los tipos de objetos específicos.

En este artículo, aprenderá las prácticas recomendadas actuales para el Asistente de IA, incluyendo cómo escribir indicadores claros, sobre qué tipos de objetos puede solicitar información y cómo acceder a recursos adicionales para comprobar la información cuando sea necesario.

Para obtener más información sobre el Asistente de IA, consulte [Descripción general del Asistente de IA](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md).

>[!NOTE]
>
>A medida que evolucionan las capacidades del asistente de IA, se ampliará el tipo de solicitudes y preguntas que puede hacer. Se recomienda volver a consultar este artículo a medida que se publiquen nuevas funciones del asistente de IA para obtener más información acerca de las indicaciones disponibles que puede utilizar.


## Tipos de objetos disponibles en el asistente de IA

El asistente de IA puede proporcionar datos para los siguientes tipos de objetos:

* Portafolios
* Programas
* Proyectos
* Tareas
* Problemas
* Formularios personalizados
* Usuarios
* Registros de Planificación de Workfront

>[!NOTE]
>
>Debe tener los permisos necesarios en el nivel de acceso para un objeto antes de poder solicitar sus datos al Ayudante de IA.

## Prácticas recomendadas

### Introducir mensajes claros

Para acceder a la información más útil de AI Assistant, es importante crear indicadores que le proporcionen la respuesta que está buscando. La siguiente lista contiene principios que pueden ayudarle a formular mejor los indicadores adecuados:

* **Use un lenguaje claro y específico**: si evita las indicaciones vagas y generales, ayudará al asistente de IA a guiarse por los datos que intenta recibir.
* **No incluya marcos de tiempo**: si asigna al Asistente de IA marcos de tiempo específicos para un objeto, se reducirán los datos que necesita procesar y se obtendrá información más específica en su respuesta.
* **Pida solo una cosa a la vez**: cuando se incluyen varias solicitudes no relacionadas en una sola solicitud, el Ayudante de IA no podrá proporcionar la información correcta.

Para obtener información acerca de los mensajes recomendados, vea la siguiente sección en este artículo: [Ejemplos de mensajes](#prompt-examples).


### Verificar respuestas del asistente de IA

En esta fase del desarrollo de AI Assistant, se recomienda verificar la información que proporciona al solicitar información sobre los procesos de Workfront. Para ello, haga clic en el vínculo del artículo que aparece en la sección Fuentes de la respuesta de solicitud.

![Sección de orígenes](assets/sources-section.png)

Para obtener más información sobre las solicitudes de procesos de Workfront, consulte [Solicitudes para obtener más información acerca de las acciones de Workfront](#prompts-to-learn-about-workfront-actions) en este artículo.


## Ejemplos de indicaciones

Las tablas siguientes contienen ejemplos de indicadores que puede utilizar para generar información sobre su trabajo y obtener más información acerca de los procesos o acciones específicos de Workfront que desea realizar.

### Le pide que encuentre información sobre su trabajo

<table>
    <tr>
        <td><b>Tipo de objeto</b></td>
        <td><b>Solicitud</b></td>
    </tr>
        <tr>
        <td>Proyectos</td>
        <td><em>¿Cuál es la fecha límite de [NOMBRE DE PROYECTO]?</em>
        </td>
    </tr>
    <tr>
        <td>Proyectos</td>
        <td><em>¿Cuál es el estado de [NOMBRE DE PROYECTO]?</em>
        </td>
    </tr>
    <tr>
        <td>Proyectos </td>
        <td><em>¿Quién es el propietario del proyecto de [NOMBRE DEL PROYECTO]?</em></td>
    </tr>
    <tr>
        <td>Tareas</td>
        <td><em>¿Qué tareas se me han asignado esta semana?</em></td>
    </tr>
       <tr>
        <td>Problemas </td>
        <td><em>¿Qué problemas pendientes se asignan a mi equipo?</em></td>
           <tr>
        <td>Usuarios</td>
        <td><em>¿Quién forma parte del equipo creativo de [NOMBRE DEL PROYECTO]?</em></td>
    </tr>
           <tr>
        <td>Usuarios </td>
        <td><em>¿Cuántas tareas se asignan a [USER]?</em></td>
    </tr>
   </table>


### Solicita información sobre las acciones de Workfront

<table>
    <tr>
        <td><b>Tipo de objeto</b></td>
        <td><b>Solicitud</b></td>
    </tr>
    <tr>
        <td>Proyectos</td>
        <td><em>¿Cómo se crea un nuevo proyecto a partir de una plantilla?</em>
        </td>
    </tr>
    <tr>
        <td>Proyectos </td>
        <td><em>¿Cuál es la diferencia entre un proyecto y un programa?</em></td>
    </tr>
    <tr>
        <td>Tareas</td>
        <td><em>¿Cómo puedo asignar una tarea a varios usuarios?</em></td>
    </tr>
       <tr>
        <td>Tareas</td>
        <td><em>¿Qué significa el estado Listo para empezar?</em></td>
    </tr>
       <tr>
        <td>Problemas </td>
        <td><em>¿Cómo convierto una solicitud en una tarea?</em></td>
    </tr>
           <tr>
        <td>Problemas </td>
        <td><em>¿Cuál es el ciclo de vida de un problema en Workfront?</em></td>
    </tr>
        </tr>
           <tr>
        <td>Problemas </td>
        <td><em>¿Cómo envío una solicitud?</em></td>
    </tr>
           <tr>
        <td>Documentos</td>
        <td><em>¿Cómo se carga una nueva versión de un documento?</em></td>
    </tr>
           <tr>
        <td>Documentos </td>
        <td><em>¿Puedo establecer flujos de trabajo de aprobación de documentos?</em></td>
    </tr>
   </table>


## Limitaciones actuales del Asistente de IA

El asistente de IA es una herramienta potente, pero hay ciertos tipos de preguntas y solicitudes para las que no puede proporcionar datos en esta fase de desarrollo actual. La tabla siguiente contiene ejemplos de mensajes para los que el Asistente de IA no puede mostrar datos.

<table>
    <tr>
        <td><b>Tipo de mensaje</b></td>
        <td><b>Ejemplo</b></td>
    </tr>
    <tr>
        <td>Preguntas sobre configuraciones personalizadas</td>
        <td><em>¿Qué lógica de integración personalizada se está ejecutando en nuestra instancia de Workfront?</em>
        </td>
    </tr>
    <tr>
        <td>Preguntas sobre datos fuera de Workfront </td>
        <td><em>¿Puede mostrarme el calendario de Outlook para hoy?</em></td>
    </tr>
             <tr>
        <td>Preguntas sobre productos de Adobe no integrados </td>
        <td><em>¿Cómo edito un PDF en Acrobat desde aquí?</em></td>
         <tr>
        <td>Preguntas que requieren el juicio humano</td>
        <td><em>¿Se debería poner en espera este proyecto?</em></td>
    </tr>
    </tr>
       <tr>
        <td>Solicitudes de actualizaciones masivas</td>
        <td><em>Reasignar todas las tareas vencidas para [USER].</em></td>
    </tr>
       <tr>
        <td>Solicitudes de análisis predictivo</td>
        <td><em>Sugiera un nuevo plan de proyecto basado en nuestros datos históricos.</em></td>
    </tr>
           <tr>
        <td>Solicitudes de información por encima del nivel de acceso</td>
        <td><em>Enumerar todas las tarifas de facturación de la cuenta.</em></td>
    </tr>
           <tr>
        <td>Solicitudes que contienen información vaga </td>
        <td><em>Arreglar mi proyecto.</em></td>
    </tr>
   </table>
