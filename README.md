<div align="center">

<img src="assets/logo-upc.png" alt="Logo UPC" width="90">

Universidad Peruana de Ciencias Aplicadas

Carrera de Ingeniería de Software

**1ASI0729**

**Desarrollo de Aplicaciones Open Source**

NRC

**7800**

**Informe del Trabajo Final**

Docente

**Robles Fernandez, Ivan**

Equipo

**StackForge**

Proyecto

**KidTrack**

**Integrantes**

| Código | Apellidos y Nombres |
|:------:|:--------------------|
| U201914367 | Chamorro Acero, Salvador Edward |
| U202424059 | De la Cruz De los Santos, Mathias Marcelo |
| U202415551 | Ramirez Ruiz, Nickolas |
| U202316852 | Ortega Quintana, Jose Zacarias |
| U20221A390 | Su Caletti, Eddo |

**Período 202620**

**Diciembre 2026**

</div>

<div style="page-break-after: always;"></div>


<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>

---

## Registro de Versiones del Informe

| Avance | Fecha      | Autor                                                                                                                                                         | Descripción de Modificación                                                                                                                                                                                                                                                                                                |
| :----- | :--------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AV1    | 17/09/2026 | De La Cruz De Los Santos, Mathias Marcelo; Ortega Quintana, Jose Zacarias; Su Caletti Eddo; Ramirez Ruiz, Nickolas; Chamorro Acero, Salvador Edward | Se desarrolló el Sprint Review correspondiente a la Semana 4, incluyendo la elaboración del Final Project Documentation Report, la presentación del Final Project Keynote y el reporte individual de desempeño de los integrantes. A nivel de implementación, se desarrolló y desplegó la primera versión del Landing Page. El informe incorpora la carátula, registro de versiones, insights de colaboración, student outcome, y los capítulos I al V, abarcando desde la introducción, levantamiento y especificación de requisitos, diseño del producto, hasta la implementación, validación y despliegue. Además, se documenta la gestión de configuración del software, el entorno de desarrollo, control de código fuente, convenciones de estilo y configuración de despliegue. Finalmente, se incluye la evidencia completa del Sprint 1: planificación, backlog, desarrollo, ejecución, documentación de servicios, despliegue y análisis de la colaboración del equipo, junto con conclusiones, bibliografía y anexos. |
| TB1    | 06/10/2026 | De La Cruz De Los Santos, Mathias Marcelo; Ortega Quintana, Jose Zacarias; Su Caletti Eddo; Ramirez Ruiz, Nickolas; Chamorro Acero, Salvador Edward | Se desarrolló el Stage Review correspondiente a la Semana 7. Se corrigieron las observaciones recibidas en la revisión del AV1, entre ellas la coherencia entre el Product Backlog y el Sprint Backlog, la velocity del sprint, la evidencia de validación del Sprint Goal y la evidencia de commits del repositorio del software. A nivel de implementación, se desarrolló y desplegó la primera versión del FrontEnd de KidTrack en Angular, organizado en seis bounded contexts (Identity & Access Management, Subscription & Plan Management, Stakeholder & Asset Management, Fleet & Route Planning, Trip Execution & Monitoring y Notifications & Communication), junto con una Fake API en json-server que reemplaza al backend en esta entrega. El FrontEnd se publicó en Azure Static Web Apps y la Fake API en Azure App Service. También se desplegó una nueva versión del Landing Page, que ahora lleva al FrontEnd. El informe incorpora la evidencia completa del Sprint 2: planificación, líderes y colaboradores por bounded context, backlog con 17 historias y 79 Story Points, evidencia de desarrollo con commits y Pull Requests, evidencia de ejecución, documentación de los recursos de la Fake API, despliegue y análisis de la colaboración del equipo. |
| AV2 | 10/11/2026 | De La Cruz De Los Santos, Mathias Marcelo; Ortega Quintana, Jose Zacarias; Su Caletti Eddo; Ramirez Ruiz, Nickolas; Chamorro Acero, Salvador Edward | Se incorporó la documentación del Sprint 3, correspondiente a la implementación de la primera versión de los Web Services de KidTrack con Java y Spring Boot, su despliegue en Azure y la integración de la aplicación web con el backend, reemplazando la API simulada utilizada en TB1. Se documentaron las operaciones de los servicios mediante Swagger/OpenAPI, sus parámetros, ejemplos de respuesta y evidencias de interacción. Asimismo, se incorporaron las evidencias de desarrollo, ejecución, despliegue y colaboración correspondientes al sprint. Se actualizaron las conclusiones y recomendaciones según el avance de AV2, diferenciando los resultados técnicos de las hipótesis que requieren medición con usuarios, y se añadió la estructura de la sección Video About-the-Team. |
| TB2 | 30/11/2026 | De La Cruz De Los Santos, Mathias Marcelo; Ortega Quintana, Jose Zacarias; Su Caletti Eddo; Ramirez Ruiz, Nickolas; Chamorro Acero, Salvador Edward | Se incorporó la documentación del Sprint 4 junto con el levantamiento y resolución de correcciones técnicas en el backend y el frontend para estabilizar la plataforma. Asimismo, se refinaron los contenidos previos del informe para alinear los roles operativos (Administrador, Conductor y Apoderado) y delimitar el alcance base del MVP frente a planes superiores. Finalmente, se integraron las evidencias de cierre del ciclo de vida del producto, las conclusiones finales, la bibliografía, los anexos, el Project Report Collaboration Insights, la actualización del Student Outcome y las secciones Video About-the-Product y About-the-Team para la entrega final. |

<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>

---
## Project Report Collaboration Insights

El equipo ha utilizado un flujo de trabajo en github: [https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-report](https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-report/tree/develop)

### Sprint 1

**Insights - Landing Page** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint1/Insights-Landing-Page.png)

### Sprint 2

**Insights - Landing Page** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint2/Insights-Landing-Page.png)

**Insights - Front End** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint2/Insights-Front-End.png)

**Insights - Fake Api** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint2/Insights-Fake-API.png)

### Sprint 3

**Insights - Report** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint3/Insights-Report.png)

**Insights - Landing Page** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint3/Insights-Landing-Page.png)

**Insights - Front End** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint3/Insights-Front-End.png)

**Insights - Platform** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint3/Insights-Platform.png)

### Sprint 4

**Insights - Report** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint4/Insights-Report.png)

**Insights - Landing Page** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint4/Insights-Landing-Page.png)

**Insights - Front End** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint4/Insights-Front-End.png)

**Insights - Platform** 
![KidTrack Landing Page](assets/images/Chapter-5/Sprint4/Insights-Platform.png)



<br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>

---
## Tabla de contenidos

- [Registro de Versiones del Informe](#registro-de-versiones-del-informe)
- [Project Report Collaboration Insights](#project-report-collaboration-insights)
    - [Sprint 1](#sprint-1)
    - [Sprint 2](#sprint-2)
    - [Sprint 3](#sprint-3)
    - [Sprint 4](#sprint-4)
- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](#capítulo-i-introducción)
    - [1.1. Startup Profile](#11-startup-profile)
        - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
        - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
    - [1.2. Solution Profile](#12-solution-profile)
        - [1.2.1 Antecedentes y problemática](#121-antecedentes-y-problemática)
        - [1.2.2 Lean UX Process](#122-lean-ux-process)
            - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
            - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
            - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
            - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
    - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
    - [2.1. Competidores](#21-competidores)
        - [2.1.1 Análisis Competitivo - Landscape](#211-análisis-competitivo)
        - [2.1.2 Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
    - [2.2. Entrevistas](#22-entrevistas)
        - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
        - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
        - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
    - [2.3. Needfinding](#23-needfinding)
        - [2.3.1. User Personas](#231-user-personas)
        - [2.3.2. User Task Matrix](#232-user-task-matrix)
        - [2.3.3. User Journey Mapping](#233-user-journey-mapping)
        - [2.3.4. Empathy Mapping](#234-empathy-mapping)
    - [2.4. Big Picture Event Storming](#24-big-picture-event-storming)
    - [2.5. Ubiquitous Language](#25-ubiquitous-language)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
    - [3.1. User Stories](#31-user-stories)
    - [3.2. Impact Mapping](#32-impact-mapping)
    - [3.3. Product Backlog](#33-product-backlog)
- [Capítulo IV: Product Design](#capítulo-iv-product-design)
    - [4.1. Style Guidelines](#41-style-guidelines)
        - [4.1.1. General Style Guidelines](#411-general-style-guidelines)
            - [Colores](#colores)
            - [Tipografía](#tipografía)
            - [Branding](#branding)
            - [Espaciado](#espaciado)
            - [Dimensiones para el tono de comunicación y lenguaje aplicado](#dimensiones-para-el-tono-de-comunicación-y-lenguaje-aplicado)
            - [Elementos de diseño](#elementos-de-diseño)
            - [Principios de diseño](#principios-de-diseño)
        - [4.1.2. Web Style Guidelines](#412-web-style-guidelines)
    - [4.2. Information Architecture](#42-information-architecture)
        - [4.2.1. Organization Systems](#421-organization-systems)
        - [4.2.2. Labeling Systems](#422-labeling-systems)
        - [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
        - [4.2.4. Searching Systems](#424-searching-systems)
        - [4.2.5. Navigation Systems](#425-navigation-systems)
    - [4.3. Landing Page UI Design](#43-landing-page-ui-design)
        - [4.3.1. Landing Page Wireframe](#431-landing-page-wireframe)
        - [4.3.2. Landing Page Mock-up](#432-landing-page-mock-up)
    - [4.4. Web Applications UX/UI Design](#44-web-applications-uxui-design)
        - [4.4.1. Web Applications Wireframes](#441-web-applications-wireframes)
        - [4.4.2. Web Applications Wireflow Diagrams](#442-web-applications-wireflow-diagrams)
        - [4.4.3. Web Applications Mock-ups](#443-web-applications-mock-ups)
        - [4.4.4. Web Applications User Flow Diagrams](#444-web-applications-user-flow-diagrams)
    - [4.5. Web Applications Prototyping](#45-web-applications-prototyping)
    - [4.6. Domain-Driven Software Architecture](#46-domain-driven-software-architecture)
        - [4.6.1. Design-Level Event Storming](#461-design-level-event-storming)
        - [4.6.2. Software Architecture Context Diagram](#462-software-architecture-context-diagram)
        - [4.6.3. Software Architecture Container Diagrams](#463-software-architecture-container-diagrams)
        - [4.6.4. Software Architecture Components Diagrams](#464-software-architecture-components-diagrams)
    - [4.7. Software Object-Oriented Design](#47-software-object-oriented-design)
        - [4.7.1. Class Diagrams](#471-class-diagrams)
    - [4.8. Database Design](#48-database-design)
        - [4.8.1. Database Diagrams](#481-database-diagrams)
- [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
    - [5.1. Software Configuration Management](#51-software-configuration-management)
        - [5.1.1. Software Development Environment Configuration](#511-software-development-environment-configuration)
        - [5.1.2. Source Code Management](#512-source-code-management)
        - [5.1.3. Source Code Style Guide & Conventions](#513-source-code-style-guide--conventions)
        - [5.1.4. Software Deployment Configuration](#514-software-deployment-configuration)
    - [5.2. Landing Page, Services & Applications Implementation](#52-landing-page-services--applications-implementation)
        - [5.2.1. Sprint 1](#521-sprint-1)
        - [5.2.2. Sprint 2](#522-sprint-2)
        - [5.2.3. Sprint 3](#523-sprint-3)
        - [5.2.4. Sprint 4](#524-sprint-4)
    - [5.3. Validation Interviews](#53-validation-interviews)
        - [5.3.1. Diseño de Entrevistas](#531-diseño-de-entrevistas)
        - [5.3.2. Registro de Entrevistas](#532-registro-de-entrevistas)
        - [5.3.3. Evaluaciones según heurísticas](#533-evaluaciones-segun-heuristicas)
        - [5.3.4. Validación de las funcionalidades del Sprint 4](#534-validación-de-las-funcionalidades-del-sprint-4)
        - [5.3.5. Cierre de hallazgos de validación](#535-cierre-de-hallazgos-de-validación)
    - [5.4 Video About-the-Product](#54-video-about-the-product)
- [Conclusiones](#conclusiones)
- [Recomendaciones](#recomendaciones)
- [Video About-the-Team](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)

<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>

---
## Student Outcome

**ABET – EAC - Student Outcome 3:**  Capacidad de comunicarse efectivamente con un rango de audiencias

<table>
 <tr>
    <th colspan="2">Criterio Específico</th>
    <th colspan="10">Acciones Realizadas</th>
    <th colspan="2">Conclusiones</th>
 </tr>
 <tr>
    <td colspan="2">Comunica oralmente con efectividad a diferentes rangos de audiencia.
    </td>
    <td colspan="10">
    <b>Chamorro Acero, Salvador Edward</b> <br>AV1: Durante el desarrollo de esta primera entrega se sostuvo una comunicacion constante mediante reuniones y trabajo en conjunto para poder lograr los objetivos de manera satisfactoria.<br>TB1: Participé en las reuniones del Sprint 2 por Teams y Discord, donde coordiné con mis compañeros qué avisos necesitaba mostrar la vista de alertas y qué datos de los viajes y de los padres debía recibir de los otros bounded contexts.<br>AV2: Presenté el funcionamiento de KidTrack mediante el video About-the-Product, explicando los recorridos del administrador, el conductor y el padre de familia con un lenguaje orientado a los usuarios del servicio. Además, corregí URL rotos actualizandolos y fui responsable del Sprint 3 junto al capítulo 5.2. Estas actividades me permitieron comunicar la propuesta de valor y escuchar necesidades distintas de las del equipo técnico.<br> TB2: Coordiné con el equipo los alcances y avances del Capítulo 5 y la sección 5.2.4 Sprint 4 durante las reuniones de cierre, explicando el estado de las tareas y alineando la documentación con el resto del informe.<br><br>
    <b>De la Cruz De los Santos, Mathias Marcelo</b> <br>AV1: Mantuve comunicación constante con el equipo durante el desarrollo de este primer avance, coordinando la distribución del trabajo en ramas de Git entre los integrantes y validando junto a ellos los cambios de branding y contenido antes de integrarlos al repositorio.<br>TB1: Coordiné con el equipo la integración de los bounded contexts en la rama develop y el despliegue del FrontEnd y de la Fake API, avisando a cada integrante cuando algo no compilaba o faltaba subir para poder publicar la aplicación.<br>AV2: En el trabajo de integración del Sprint 3, mi aporte a la comunicación técnica se centró en explicar al equipo la autenticación con JWT, los permisos por rol y organización y las operaciones de gestión de usuarios y alumnos. Al revisar estos componentes, distinguí las condiciones de acceso y los resultados esperados de las pruebas para facilitar la conexión de las vistas con los servicios backend.<br> TB2: Coordiné con el equipo el levantamiento y resolución de correcciones en el backend y en el frontend, comunicando los ajustes aplicados y verificando su impacto con los demás integrantes.<br><br>
    <b>Ramirez Ruiz, Nickolas</b> <br>AV1: Lideré la presentación oral del proyecto, exponiendo los objetivos generales y estructurando los avances del equipo de manera clara y articulada, transmitiendo las ideas clave con un lenguaje técnico y adaptado a la audiencia.<br>TB1: Expliqué al equipo la estructura del proyecto Angular y los elementos compartidos, para que cada integrante pudiera conectar su bounded context con la Fake API de la misma forma, y resolví sus dudas durante el desarrollo.<br>AV2: Mi participación en la coordinación técnica del Sprint 3 se centró en comunicar la integración del frontend con el backend publicado y las reglas del ciclo de los viajes. Expliqué las condiciones para iniciar y finalizar un viaje, así como su relación con el abordaje y las incidencias, utilizando ejemplos de los recorridos de la aplicación para facilitar la comprensión entre los responsables de los distintos contextos.<br>TB2: Participé en la coordinación técnica para levantar y atender correcciones en el frontend y el backend, explicando los cambios realizados y resolviendo dudas de integración con el equipo. <br><br>
    <b>Ortega Quintana, Jose Zacarias</b> <br>AV1: En el desarrollo de la primera entrega se consolidó comunicación clara y precisa acerca de los objetivos del trabajo, se mantuvo una comunicación constante referente a algunos problemas o cruces que podría suceder.<br>TB1: Preparé el Sprint Planning 2 con apoyo de Salvador y lo revisé con el equipo, y coordiné con mis compañeros cómo debía funcionar el inicio de sesión y el acceso por rol para que sus vistas quedaran protegidas.<br>AV2: Realicé tres entrevistas de validación: dos a conductores y una a una madre de familia. Expliqué las tareas de navegación con un lenguaje cercano a cada participante y recogí sus comentarios sobre las rutas, la marcación de asistencia y el seguimiento del traslado. Esta interacción me permitió reconocer diferencias entre las necesidades de los conductores y las de los apoderados, y comunicar observaciones concretas para la revisión del producto.<br> TB2: Coordiné con el equipo la redacción de las Conclusiones y recomendaciones, la Bibliografía, los Anexos y el Project Report Collaboration Insights para el cierre del informe. <br><br>
    <b>Su Caletti, Eddo</b> <br>AV1: Trabaje de manera grupal y coordinadamente con mis compañeros, manteniendo comunicación constante y clara con ellos.<br>TB1: Coordiné con mis compañeros la relación entre las rutas y los viajes, ya que al guardar una ruta se programa su viaje, y les comuniqué los cambios que hacía en las rutas para que no afectaran sus vistas.<br>AV2: Realicé una entrevista de validación a un conductor de movilidad escolar, explicando las tareas y recogiendo sus comentarios sobre el acceso a las rutas, la marcación de estudiantes y el reporte de incidencias. La conversación permitió identificar sugerencias como facilitar el acceso inicial al mapa y mejorar la información del trayecto. Adapté la explicación al trabajo cotidiano del participante para obtener observaciones comprensibles y útiles para el equipo.<br> TB2: Coordiné con el equipo las mejoras de los Capítulos 1 al 4, el Registro de Versiones y la sección Student Outcome, compartiendo criterios de alineación y aclarando observaciones para mantener la coherencia general del informe. <br><br>
    </td>
    <td colspan="2">
    AV1: Durante el AV1, el equipo logró establecer un entorno colaborativo mediante reuniones donde todos los integrantes participaron y aportaron para el correcto desarrollo del proyecto.<br><br>
    TB1: Durante el TB1, el equipo se organizó por bounded contexts y mantuvo la coordinación por Teams y Discord. Esto permitió que cada integrante avanzara en su parte y que al final los seis contextos se integraran en una sola aplicación publicada.<br><br>AV2: En AV2, la comunicación del equipo abarcó tanto la coordinación técnica de los Web Services como la presentación de la solución y las entrevistas con conductores y apoderados. Las evidencias registradas permiten mostrar la adaptación del lenguaje a usuarios y desarrolladores.<br><br> TB2: En el TB2, el equipo articuló las correcciones de frontend y backend con el cierre integral del informe y sus evidencias, asegurando la coherencia técnica y documental de KidTrack para la entrega final. </td>
 </tr>
 <tr>
    <td colspan="2">Comunica por escrito con efectividad a diferentes rangos de audiencia.
    </td>
    <td colspan="10">
    <b>Chamorro Acero, Salvador Edward</b> <br>AV1: Realice mi aporte en el proyecto mediante el desarrollo del capitulo 2 donde se realizo el analisis de los segmentos objetivos y en el capitulo 5 donde se desarrollo el marco de trabajo utilizado para el proyecto.<br>TB1: Redacté la documentación del Sprint 2 en el capítulo 5: elaboré el Sprint Backlog, apoyé a Jose en el Sprint Planning y redacté las secciones de líderes y colaboradores, evidencias de desarrollo, ejecución, servicios y despliegue. También corregí las observaciones del AV1 sobre la velocity, la coherencia entre el Product Backlog y el Sprint Backlog y la validación del Sprint Goal, y actualicé el registro de versiones y las conclusiones. En el FrontEnd desarrollé el bounded context Notifications & Communication, con la vista de alertas donde se reportan las incidencias y el padre revisa sus avisos.<br>AV2: Documenté la planificación y el seguimiento del Sprint 3 mediante el Sprint Planning, la matriz de líderes y colaboradores, el Sprint Backlog y las evidencias de desarrollo, ejecución y colaboración. También organicé las evidencias de despliegue de la Landing Page y la aplicación web y la presentación del video About-the-Product. Relacioné las actividades con los responsables, los commits y los enlaces de los componentes publicados, de modo que el equipo y el evaluador pudieran revisar el avance. Mi implementación del contexto de notificaciones quedó respaldada por las tareas y los commits registrados en el informe.<br> TB2: Redacté y consolidé el Capítulo 5 completo, incluyendo la sección 5.2.4 Sprint 4, documentando el avance y el cierre de los sprints para la entrega final.<br><br>
    <b>De la Cruz De los Santos, Mathias Marcelo</b> <br>AV1: Redacté y adapté las secciones Landing Page UI Design,Web Applications UX/UI Design: wireframes, wireflow diagrams, mock-ups y user flow diagrams, Web Applications Prototyping y Domain-Driven Software Architecture: Event Storming, diagrama de contexto, de contenedores y de componentes del informe. Además, lideré el rebranding de la landing page de  KidTrack (paleta de colores, logotipo y textos) y coordiné la división del código de la landing entre los integrantes del equipo mediante ramas de Git.<br>TB1: Mi aporte en esta entrega fue principalmente en el desarrollo. Desarrollé el bounded context Stakeholder & Asset Management, con el registro de conductores, padres y alumnos. Desplegué el FrontEnd en Azure Static Web Apps y la Fake API en Azure App Service, y actualicé la Landing Page para que lleve al FrontEnd. Para el informe entregué los enlaces y los datos del despliegue que se usaron como evidencia.<br>AV2: Mi contribución escrita se refleja en el código y los commits de la estructura del backend, la seguridad JWT y los contextos Identity & Access Management y Stakeholder & Asset Management. Configuré Swagger/OpenAPI y desarrollé pruebas de integración para comunicar y comprobar las operaciones, las restricciones de acceso y sus resultados esperados. Asimismo, actualicé la Landing Page con el enlace al frontend y los accesos a Términos y Condiciones y Política de Privacidad. Estos artefactos facilitan que otros desarrolladores comprendan y utilicen los componentes implementados.<br> TB2: Registré y apliqué correcciones levantadas en el backend y en el frontend, dejando trazabilidad de los cambios realizados para el equipo y la revisión final. <br><br>
    <b>Ramirez Ruiz, Nickolas</b> <br>AV1: Redacté las secciones de Solution Profile (Lean UX Process, Problem Statements, Assumptions, Hypothesis y Canvas), Diagramas de Clases y Diseño de Base de Datos. Asimismo, colaboré en la estructuración de las entrevistas del proyecto, apoyé en la elaboración del contenido para la landing page y en la preparación de la presentación ejecutiva (PPT).<br>TB1: Mi aporte en esta entrega fue principalmente en el desarrollo. Desarrollé los bounded contexts Subscription & Plan Management y Trip Execution & Monitoring, los elementos compartidos del FrontEnd (API base, mapas, idiomas y menú) y la Fake API con sus datos y cuentas de prueba. Documenté mi avance con commits en inglés siguiendo Conventional Commits, que se usaron como evidencia en el informe.<br>AV2: Registré mediante código, commits y archivos de configuración la implementación de los servicios de viajes e incidencias y la integración del frontend con la API publicada. Configuré los flujos de despliegue en Azure y la dirección del backend utilizada por la aplicación. Las evidencias del Sprint 3 permiten relacionar estos cambios con sus tareas y consultar las versiones publicadas. Así contribuí a que los responsables de desarrollo y revisión dispusieran de información verificable sobre la integración y el despliegue.<br> TB2: Documenté y apliqué correcciones levantadas en el frontend y el backend, facilitando la verificación de los ajustes implementados en la aplicación.<br><br>
    <b>Ortega Quintana, Jose Zacarias</b> <br>AV1: Redacté todo el bloque del capítulo 3 ( User Stories.Impact Mapping,Product Backlog). También tuve colaboración en los Class Diagrams,Database Design y Database Diagrams. Finalmente aporté en parte de la elaboración de la landing page y el capítulo 5 sobre la configuración, despliego de software y sprint.<br>TB1: Desarrollé el bounded context Identity & Access Management, con el registro de la organización y su administrador, el inicio de sesión por rol y el perfil. En el informe elaboré el Sprint Planning 2, con apoyo de Salvador.<br>AV2: Elaboré las secciones 5.2.3.6 Services Documentation Evidence y 5.2.3.7 Software Deployment Evidence correspondientes a los Web Services. Actualicé las conclusiones de AV2, el Registro de Versiones y Project Report Collaboration Insights, y preparé la actualización del Student Outcome y la estructura de About-the-Team. También recopilé los videos de las entrevistas de validación y corregí errores tipográficos e inconsistencias del informe, procurando que las explicaciones fueran claras para desarrolladores, integrantes del equipo y evaluadores.<br> TB2: Elaboré las Conclusiones y recomendaciones, la Bibliografía, los Anexos y el Project Report Collaboration Insights para el informe final. <br><br>
    <b>Su Caletti, Eddo</b> <br>AV1: Elaboré la segunda  mitad del capítulo 2 además de participar en la elaboración de las entrevistas de nuestro segmento en el capitulo 4 me encargue de la primera parte de este ademas de ayudar en la participacion en la landing y en el ppt.<br>TB1: Desarrollé el bounded context Fleet & Route Planning, con la creación de rutas sobre el mapa, el orden de paradas y la asignación de conductores y vehículos. En el informe apoyé con correcciones generales, como en el capítulo 2 y en el Sprint 1.<br>AV2: Elaboré el diseño de las entrevistas de validación y la evaluación heurística, organizando las preguntas por segmento y documentando los problemas identificados, su severidad y las recomendaciones de mejora. Estos registros permiten comunicar las observaciones de los usuarios al equipo de desarrollo. Asimismo, mi aporte al contexto Fleet & Route Planning quedó registrado en código y commits sobre vehículos, rutas y la relación de sus cambios con los viajes. Diferencié las recomendaciones de evaluación de los cambios que todavía requieren implementación y comprobación. <br> TB2: Corregí y mejoré los Capítulos 1 al 4, actualicé el Registro de Versiones y redacté/actualicé la sección Student Outcome para asegurar coherencia y claridad en el documento final.<br><br>
    </td>
    <td colspan="2">
    AV1: Durante el AV1, el equipo logró plasmar la estructura desarrollada en el informa donde cada integrantes colaboro activamente lo que concluyo en un informe completo junto a una landing page funcional.<br><br>
    TB1: Durante el TB1, el equipo corrigió el informe a partir de las observaciones del AV1 y documentó el Sprint 2 con evidencia de los repositorios. El trabajo de cada integrante quedó registrado en commits y Pull Requests, y el resultado fue el FrontEnd publicado junto con su Fake API y una nueva versión de la Landing Page.<br><br>AV2: En AV2, el equipo amplió la documentación del Sprint 3 con evidencias de implementación, servicios, integración, despliegue y validación. La combinación de código, commits, tablas, capturas y enlaces facilita comunicar el estado de KidTrack y revisar los aportes de cada integrante.<br><br>TB2:Durante el TB2, el equipo consolidó la entrega final articulando las correcciones de frontend y backend con la mejora de los Capítulos 1–4, el Capítulo 5 (incluyendo Sprint 4), las Conclusiones, los Anexos, la Bibliografía, el Project Report Collaboration Insights, Registro de Versiones y Student Outcome, asegurando la coherencia general y las evidencias de cierre de KidTrack. </td>
 </tr>

  </table>

  </table>

<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>
<br><br><br>

## Capítulo I: Introducción

### 1.1. Startup Profile
#### 1.1.1. Descripción de la Startup
StackForge es una startup tecnológica formada por estudiantes de Ingeniería de Software de la Universidad Peruana de Ciencias Aplicadas (UPC),
enfocada en crear soluciones digitales para problemas reales en sectores con poca presencia tecnológica,
y nace de la convicción de que la seguridad de los niños en su traslado escolar no debería depender de llamadas,
mensajes de WhatsApp o anotaciones en papel, por lo que su propuesta de valor se materializa en KidTrack,
una plataforma web de movilidad institucional inteligente que digitaliza y optimiza la gestión del transporte escolar,
permitiendo a cualquier organización del rubro ya sea un grupo de padres que comparte una movilidad,
un conductor independiente o una pequeña empresa centralizar en un solo lugar la administración de sus rutas, conductores, alumnos y comunicación.
#### 1.1.2. Perfiles de integrantes del equipo

|                   Foto                    | Apellidos y Nombres    |    Código    | Carrera                | Resumen                                                                                                                                                                                                                                                                                                                                                                                 |
|:-----------------------------------------:|:-----------------------|:------------:| :--------------------- |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    ![foto](./assets/images/Team/salvador.png)     | Chamorro Acero, Salvador Edward   | u201914367 | Ingeniería de Software | Estudiante de la carrera de ingenieria de software y entusiasta de la tecnologia. Poseo conocimientos en distintos lenguajes de programacion y tecnologias como python c++, git, js y me considero capaz de trabajar bajo presion y en equipo. |
|    ![foto](./assets/images/Team/perfil-mathias-delacruz.jpg)    | De la Cruz De los Santos, Mathías Marcelo | [U202424059] | Ingeniería de Software |Soy estudiante de la carrera de Ingeniería de Software y actualmente me encuentro cursando el 5to ciclo de la carrera en la Universidad Peruana de Ciencias Aplicadas. Me considero un fanático de la programación, del fútbol y de los videojuegos. Considero que puedo aportar al equipo y al proyecto mis conocimientos técnicos, además de considerarme una persona disciplinada, responsable y que valora el trabajo en equipo. |
| ![foto](assets/images/Team/nickolas.png ) | Ramirez Ruiz, Nickolas | [U202415551] | Ingeniería de Software | Soy Nickolas Ramirez Ruiz, estudiante del sexto ciclo de la carrera de Ingeniería de Software. A lo largo de mi formación académica he adquirido conocimientos en programación, principalmente utilizando el lenguaje Java. Me considero una persona organizada, comprometida y con un enfoque proactivo, siempre buscando cumplir con mis responsabilidades antes del tiempo previsto. |
|        ![foto](assets/images/Team/JoseOrtega.png)        | Ortega Quintana, José Zacarías.  |   [U202316852]   | Ingeniería de Software | Soy José Ortega, tengo 21 años y soy un estudiante de Ingeniería de Software. Tengo interés en la creatividad, creación y el funcionamiento de ciertas cosas o ciclos. Espero ser de ayuda a mi equipo y podamos llevar al proyecto de forma dedicada y apasionada.|
|  ![foto](assets/images/Team/Eddo%20foto.jpeg)  | Su Caletti, Eddo  | [U20221A390] | Ingeniería de Software |Soy Eddo Su Caletti, tengo 22 años y soy estudiante de la carrera de Ingeniería de Software. A lo largo de mi formación he desarrollado un gran interés por la tecnología y la programación. Me considero una persona organizada y dedicada, apasionada por la fotografía y por disfrutar de momentos de calidad en familia.                                                                          |



### 1.2. Solution Profile

#### 1.2.1 Antecedentes y problemática

**Who (¿Quiénes son los afectados?)**
Existen dos grupos principales afectados por esta problemática, junto con quienes gestionan la operación. Por un lado, están los padres o apoderados de niños en edad inicial, kínder y primaria que contratan un servicio de transporte escolar privado y no tienen forma de conocer de manera oportuna y verificable cómo va el traslado de sus hijos. Por otro lado, están los conductores, ya sea independientes o vinculados a pequeñas empresas del rubro, y los administradores del servicio que deben coordinar rutas, vehículos y alumnos sin contar con una herramienta digital centralizada.

**What (¿Cuál es el problema?)**
En el Perú, el transporte escolar privado sigue operando de manera mayormente artesanal, sin ningún tipo de respaldo tecnológico. Padres y conductores se comunican a través de medios informales como llamadas o grupos de WhatsApp, lo que trae consigo desorden, información que se pierde y una sensación permanente de duda en los padres sobre si sus hijos están realmente seguros. A esto se suma que los conductores y quienes administran el servicio no cuentan con ningún sistema para registrar asistencia, organizar rutas, dejar constancia de incidencias o mantener un historial de cada recorrido.

**Where (¿Dónde ocurre?)**
Este problema se concentra sobre todo en las zonas urbanas de Lima Metropolitana, donde el transporte escolar privado tiene alta demanda pero opera de forma dispersa y muchas veces informal. Aun así, la misma situación puede replicarse en cualquier otra ciudad peruana que tenga muchos colegios privados sin flota vehicular propia.

**When (¿Cuándo ocurre?)**
El problema se repite todos los días durante los horarios de ingreso y salida del colegio, generalmente entre las 6:00 a.m. y 8:30 a.m., y luego entre las 12:30 p.m. y 5:00 p.m. Justamente en esas franjas horarias es cuando más se nota la falta de visibilidad clara sobre el recorrido, lo que eleva la ansiedad de los padres y la presión sobre los conductores.

**Why (¿Por qué es un problema?)**
No contar con digitalización trae consecuencias concretas: los padres no tienen certeza de si su hijo subió al vehículo, si llegó al colegio o si algo ocurrió durante el camino. Los conductores, por su parte, incurren en errores como saltarse paradas u olvidar recoger a algún alumno, y no tienen un canal ordenado para avisar retrasos. Además, quienes administran el servicio terminan invirtiendo tiempo valioso en coordinar manualmente tareas que podrían automatizarse, sin tener registros históricos que les permitan optimizar la operación.

**How (¿Cómo se manifiesta?)**
Esto se traduce en un flujo constante de llamadas y mensajes de los padres hacia el conductor durante el trayecto, listas de alumnos anotadas en papel u hojas de cálculo que nadie más puede consultar, ninguna forma de dejar constancia de incidencias, imposibilidad de comprobar si se respetaron las paradas programadas, y falta total de trazabilidad sobre qué estudiantes efectivamente abordaron el vehículo en cada viaje.

**How much (¿Cuál es la magnitud?)**
Aunque no existen cifras exactas ni actualizadas que dimensionen con precisión el mercado del transporte escolar privado en el país, algunos indicadores del sector educativo y de transporte ayudan a entender la magnitud del problema.

De acuerdo con el Censo Educativo 2022-2023 elaborado por el Ministerio de Educación (MINEDU, 2023), Lima Metropolitana alberga cerca de 1.9 millones de estudiantes repartidos en aproximadamente 7,602 instituciones educativas, de las cuales el 74% pertenecen al sector privado. Esta fuerte presencia de colegios privados hace que un número considerable de familias dependa de terceros para el traslado escolar, ya que son pocas las instituciones que cuentan con transporte propio.

El panorama se complica aún más si se considera que, según la Autoridad de Transporte Urbano para Lima y Callao (ATU, 2024), el número de movilidades escolares con autorización formal cayó un 25% en tan solo un año lo que apunta a un crecimiento de la informalidad en el sector y, por tanto, a menos mecanismos de supervisión sobre el servicio que reciben los menores.

En cuanto a seguridad, la Superintendencia de Transporte Terrestre de Personas, Carga y Mercancías (SUTRAN, 2024) desarrolló campañas de sensibilización dirigidas a más de 47,000 escolares, lo que confirma que este tema sigue siendo una prioridad para las autoridades competentes. Sin embargo, no hay data pública desagregada sobre incidentes puntuales registrados en este sector entre 2022 y 2025.

**Figura 1** Distribución de estudiantes de nivel Inicial y Primaria matriculados en colegios privados dentro de zonas urbanas del Perú
![CensoEstudiantil](./assets/images/Chapter1/CensoEstudiantil.png)
_Nota._ Elaborado a partir de los datos del Censo Educativo 2022 (p. 12), Ministerio de Educación, 2023.

#### 1.2.2 Lean UX Process

##### 1.2.2.1. Lean UX Problem Statements
En nuestro país, la gran mayoría de servicios de movilidad escolar funciona todavía de manera artesanal: los conductores, administradores y familias se coordinan a través de llamadas, chats de WhatsApp y anotaciones sueltas en cuadernos o papeles. Esta forma de trabajar termina afectando tanto la tranquilidad de los padres como la capacidad operativa de los transportistas, comprometiendo la calidad y seguridad del servicio en general.

Al analizar este ecosistema identificamos un punto crítico que lo atraviesa por completo: de un lado, las familias no tienen una forma estructurada de conocer el estado del recorrido ni confirmar el abordaje de sus hijos; del otro, los transportistas y administradores no cuentan con un sistema digital que les permita organizar sus rutas, gestionar a los estudiantes o dejar constancia de incidentes de manera ordenada. Ambas carencias están directamente conectadas: los padres necesitan visibilidad confiable sobre el trayecto, pero son los operadores del servicio quienes carecen de herramientas para registrar y compartir esa información.

Esto nos lleva a plantearnos la siguiente pregunta central: **¿de qué forma podríamos construir una solución que le dé al transportista y al administrador escolar el control digital de su operación diaria, y que al mismo tiempo brinde a los padres de familia la tranquilidad de conocer de manera clara y verificable cómo va el traslado de sus hijos?**


##### 1.2.2.2. Lean UX Assumptions

Siguiendo lo planteado en la tercera edición de *Lean UX*, los requisitos de un producto no deben asumirse como verdades absolutas, sino tratarse como supuestos que aún necesitan comprobación. Bajo ese principio, en StackForge no limitamos nuestros *assumptions* únicamente a las categorías clásicas de negocio y usuario, sino que los desglosamos en cinco bloques que se desprenden directamente de la primera parte del *Lean UX Canvas*, los cuales el equipo debe dejar explícitos antes de pasar a construir hipótesis y validarlas.

**Business Problem Assumptions**

* Suponemos que el servicio de movilidad escolar privada en Lima Metropolitana se maneja en su mayoría a través de llamadas, WhatsApp y anotaciones manuales, lo que trae como consecuencia escasa visibilidad, fallos operativos y desconfianza hacia el servicio.
* Suponemos que no contar con trazabilidad del traslado escolar impacta a la vez a los padres/apoderados que buscan tranquilidad y a los transportistas, que necesitan mayor orden en su día a día.
* Suponemos que hay una oportunidad comercial clara si KidTrack logra unir la necesidad de seguridad de las familias con la necesidad de digitalización de los transportistas.

**Business Outcome Assumptions**

* Suponemos que KidTrack tendrá viabilidad si los administradores logran completar el registro de toda su operación dentro de los primeros 15 días de uso.
* Suponemos que mantener suscriptores (meta de 80% de retención en los primeros 3 meses) dependerá de que la plataforma demuestre, en la práctica, ahorro de tiempo, menos errores y mayor confianza para las familias.
* Suponemos que contar con planes Básico, Intermedio y Completo nos permitirá atender tanto a pequeños grupos de padres organizados como a empresas de transporte escolar con flotas más grandes, proyectando un 20% de *upgrade* hacia planes superiores en los primeros 3 meses.

**User Assumptions**

* Suponemos que nuestros usuarios principales son, por un lado, padres o apoderados con hijos en el nivel inicial y primaria que ya contratan transporte escolar privado, y por otro, transportistas independientes o dueños de pequeñas empresas del rubro.
* Suponemos que los flujos de uso del sistema se articulan bajo los roles operativos de **Administrador** (encargado de registrar usuarios, conductores, alumnos, rutas y asignaciones), **Conductor** y **Apoderado**.
* Suponemos que los apoderados accederán a KidTrack principalmente en los horarios de entrada y salida del colegio, mientras que los conductores y administradores la usarán durante toda su jornada operativa.

**User Outcome and Benefit Assumptions**

* Suponemos que lo que buscan los padres/apoderados es disminuir la incertidumbre durante el traslado sin tener que estar llamando o escribiéndole constantemente al conductor.
* Suponemos que los transportistas buscan aligerar la carga de coordinación manual, evitar errores al momento de recoger alumnos y transmitir una imagen más profesional frente a las familias.
* Suponemos que quienes ejercen el rol de administrador buscan tener toda la operación centralizada en un solo lugar, dejando atrás el uso de herramientas dispersas.

**Solution Assumptions**

* Suponemos que un panel donde se administren usuarios, alumnos, conductores y rutas ayudará a poner en orden la operación del transporte escolar.
* Suponemos que funciones como el *checklist* de abordaje, la visualización de paradas, el historial de viajes y el reporte de incidencias conforman el alcance base indispensable para generar valor desde el primer lanzamiento del MVP.
* Suponemos que el rastreo GPS en tiempo real (plan Completo) y futuras integraciones con sensores IoT corresponden a etapas o planes superiores, una vez que los usuarios ya perciban el valor de la solución base.
* Suponemos que la interfaz debe sentirse limpia, ágil, accesible, disponible en dos idiomas y fácil de entender, sin importar el nivel de familiaridad tecnológica de quien la use.

##### 1.2.2.3. Lean UX Hypothesis Statements

* **Hipótesis 1:** Creemos que los padres de familia (apoderados) lograrán sentir menos incertidumbre durante el traslado escolar gracias a una vista donde puedan revisar el estado del trayecto, el registro de abordaje de cada alumno y la ubicación de las paradas. Sabremos que esto se cumple cuando, durante las primeras 4 semanas de uso, al menos el 70% de los apoderados activos revise el estado del trayecto como mínimo una vez al día.
* **Hipótesis 2:** Creemos que los transportistas (conductores) podrán operar sus rutas con menos errores y menor carga de trabajo gracias a una interfaz sencilla que les permita marcar abordajes, dar seguimiento a las paradas y reportar incidencias durante el viaje. Sabremos que esto se cumple cuando, durante las primeras 4 semanas de operación, el 80% de los trayectos registrados tenga el *checklist* de abordaje completado.
* **Hipótesis 3:** Creemos que los administradores podrán centralizar la gestión de su servicio a través de un panel único donde registren usuarios, conductores, alumnos, asignaciones y rutas. Sabremos que esto se cumple cuando, dentro de los primeros 15 días tras el *onboarding*, al menos el 75% de los administradores haya registrado la totalidad de sus usuarios y rutas.
* **Hipótesis 4:** Creemos que los administradores subirán de nivel de suscripción al notar que las funciones de los planes superiores reducen de forma notable el tiempo que dedican a coordinar el servicio. Sabremos que esto se cumple cuando, dentro de los primeros 3 meses de uso, al menos el 20% de los administradores en planes Básico o Intermedio migre a un plan superior.

##### 1.2.2.4. Lean UX Canvas
| Sección | Contenido |
| :--- | :--- |
| **1. Business Problem** | En el Perú, el transporte escolar privado sigue funcionando de forma tradicional y sin ningún apoyo tecnológico. Los padres no tienen manera de saber cómo va el trayecto de sus hijos, y los transportistas organizan su operación a través de llamadas, WhatsApp y hojas sueltas, lo que se traduce en errores, poca eficiencia y un servicio que no genera confianza. |
| **2. Business Outcomes** | Que el 75% de los administradores complete el registro de su operación dentro de los primeros 15 días. Retener al 80% de los suscriptores activos durante los primeros 3 meses. Alcanzar un 20% de *upgrade* hacia planes superiores dentro de los primeros 3 meses de uso. |
| **3. Users** | Padres o apoderados con hijos en nivel inicial y primaria que cuentan con transporte escolar privado contratado, y transportistas escolares (conductores independientes o responsables de pequeñas empresas) que operan el servicio, articulados en la plataforma bajo los roles de **Administrador**, **Conductor** y **Apoderado**. |
| **4. User Outcomes & Benefits** | Los apoderados buscan bajar su nivel de incertidumbre respecto al trayecto de sus hijos, pudiendo revisar el estado del viaje sin necesidad de contactar al conductor. Los transportistas buscan digitalizar la gestión de rutas, alumnos e incidencias, disminuyendo errores operativos y transmitiendo una imagen más profesional ante las familias. Quienes cumplen el rol de administrador buscan reunir toda la operación en un solo panel, dejando atrás la coordinación manual y el uso de herramientas dispersas. |
| **5. Solution Ideas** | **Alcance base (MVP):** Panel de administración para usuarios, conductores, alumnos y rutas; *checklist* digital de abordaje que completa el conductor; vista de paradas y estado del trayecto para apoderados; registro de incidencias por ruta; historial de trayectos.<br>**Proyectado / Planes superiores:** Seguimiento GPS en tiempo real (plan Completo) e integraciones futuras con sensores IoT. |
| **6. Hypotheses** | • Durante las primeras 4 semanas, el 70% de los apoderados revisa el estado del trayecto al menos una vez al día.<br>• Durante las primeras 4 semanas, el 80% de los trayectos registrados tiene el *checklist* de abordaje completo gracias a una interfaz operativa simple.<br>• Dentro de los primeros 15 días, el 75% de los administradores completa el registro de su operación usando el panel único de gestión.<br>• Dentro de los primeros 3 meses, el 20% de los administradores en planes Básico o Intermedio hace *upgrade* al notar el valor de las funciones superiores. |
| **7. What's the most important thing we need to learn first?** | ¿Realmente el administrador del servicio percibe en KidTrack un valor lo bastante grande como para dejar de lado sus métodos informales actuales y contratar una suscripción mensual? |
| **8. What's the least amount of work we need to do to learn the next most important thing?** | Entrevistar entre 3 y 5 representantes de los segmentos objetivo (transportistas/conductores y padres/apoderados) para conocer qué tan dispuestos están al cambio y qué funciones consideran indispensables antes de construir el MVP. |


### 1.3. Segmentos objetivo
KidTrack está pensado para dos segmentos que forman parte del ecosistema del transporte escolar privado en Lima Metropolitana, los cuales se articulan dentro de la plataforma mediante los roles operativos de **Administrador**, **Conductor** y **Apoderado**.

* **Segmento 1: Padres de Familia (Apoderados)**

  Este primer segmento agrupa a padres o apoderados con hijos en el nivel inicial o primaria que ya cuentan con un servicio de transporte escolar privado contratado, quienes interactúan en la plataforma bajo el rol de **Apoderado**. Son personas que han puesto en manos de un tercero el traslado de sus hijos, pero que durante el recorrido no reciben ningún tipo de información organizada sobre cómo va el viaje. No se trata de un segmento definido por un nivel socioeconómico particular, sino por dos condiciones puntuales: tener hijos en edad escolar que usan transporte privado y contar con acceso a internet desde algún dispositivo con navegador. Lo que principalmente los motiva a usar KidTrack es poder reducir esa sensación de no saber si su hijo abordó con seguridad, en qué etapa o parada del trayecto se encuentra o si pasó algo fuera de lo normal durante el viaje. Para tener una idea del tamaño de este segmento, el Censo Educativo 2022–2023 señala que Lima Metropolitana cuenta con cerca de 1.9 millones de estudiantes repartidos en aproximadamente 7,602 instituciones educativas, de las cuales el 74% pertenece al sector privado (Ministerio de Educación, 2023). Esa alta cantidad de colegios privados hace que buena parte de las familias limeñas termine dependiendo de servicios externos de transporte, ya que son pocas las instituciones que tienen flota propia de transporte.

* **Segmento 2: Transportistas Escolares (Conductores y Administradores)**

  El segundo segmento reúne a las personas o entidades responsables de operar y gestionar el servicio de transporte escolar privado, y dentro de él conviven tres perfiles distintos que se corresponden con los roles de **Conductor** y **Administrador** en KidTrack. Está, en primer lugar, el conductor independiente que ofrece y gestiona el servicio por su cuenta. Luego está el conductor contratado para manejar una movilidad organizada entre varias familias. Y finalmente, los responsables de pequeñas empresas de transporte escolar que administran una flota de vehículos y conductores a su cargo. Aunque son perfiles diferentes entre sí, comparten un mismo problema de fondo: todos trabajan sin herramientas digitales especializadas y recurren a métodos manuales e informales para gestionar una actividad que compromete directamente la seguridad de menores de edad. La importancia de este segmento queda reflejada en que las movilidades escolares autorizadas en Lima cayeron un 25% en apenas un año, lo cual apunta a un aumento de la informalidad en el sector y, con ella, a menos mecanismos de control sobre el servicio que reciben los niños (Autoridad de Transporte Urbano para Lima y Callao, 2024). A esto se suma que, en 2024, la Superintendencia de Transporte Terrestre de Personas, Carga y Mercancías realizó campañas de sensibilización dirigidas a más de 47,000 escolares, lo que reafirma que la seguridad en este rubro sigue siendo un tema que preocupa a las autoridades (SUTRAN, 2024). Por todo esto, lo que impulsa a este segmento a usar KidTrack es principalmente digitalizar y profesionalizar su forma de trabajar, reducir errores en la gestión de rutas y alumnos, y ofrecer a las familias que atienden un servicio más confiable y transparente.

---
## Capítulo II: Requirements Elicitation & Analysis

### 2.1. Competidores

En esta sección se realizará la identificación de los principales competidores con modelos de negocio similares.

#### 2.1.1 Análisis Competitivo

<table>
  <tr>
    <th colspan="22">Análisis del Panorama Competitivo</th>
  </tr>

  <tr>
    <td colspan="1"><strong>¿Por qué llevar a cabo el análisis?</strong></td>
    <td colspan="17">
      Este análisis nos permite conocer las características, ventajas y
      limitaciones de las principales soluciones de transporte escolar
      existentes en el mercado. También ayuda a identificar oportunidades
      de diferenciación y áreas de mejora para KidTrack.
    </td>
  </tr>

  <tr>
   <td colspan="2"></td>
   <td>
    <strong>KidTrack</strong><br>
    <img src="./assets/images/Chapter2/KidTrack.png" alt="KidTrack" width="100">
   </td>
   <td>
    <strong>OnTrack School</strong><br>
    <img src="./assets/images/Chapter2/OnTrackSchool.png" alt="OnTrack School" width="100">
   </td>
   <td>
    <strong>SafeRoute Parent</strong><br>
    <img src="./assets/images/Chapter2/SafeRouteParent.png" alt="SafeRoute Parent" width="100">
   </td>
   <td>
    <strong>BusRight</strong><br>
    <img src="./assets/images/Chapter2/BusRight.png" alt="BusRight" width="100">
   </td>
  </tr>
  <!-- Perfil -->
  <tr>
    <td rowspan="2"><strong>Perfil</strong></td>
    <td><strong>Overview</strong></td>
    <td> Plataforma de monitoreo y gestion de transporte escolar</td>
    <td>
      Plataforma de gestión de transporte escolar para colegios y empresas de transporte.
    </td>
    <td>
      Plataforma de monitoreo y seguridad del transporte escolar enfocada principalmente en padres de familia.
    </td>
    <td>
      Plataforma integral para la gestión y optimización del transporte escolar enfocados en colegios locales.
    </td>
  </tr>

  <tr>
    <td><strong>Ventaja Competitiva</strong></td>
    <td>Roles especificos tanto para el padre como para el conductor y herramientas para la gestion de los viajes escolares</td>
    <td>
      Integra la gestión del transporte, seguimiento en tiempo real,
      control de acceso y otros servicios escolares en una sola plataforma.
    </td>
    <td>
      Enfoque en seguridad, seguimiento en tiempo real, alertas
      y tranquilidad para los padres durante el traslado.
    </td>
    <td>
      Combina planificación de rutas, GPS, gestión de estudiantes,
      conductores y comunicación con los padres.
    </td>
  </tr>

  <!-- Perfil de Marketing -->
  <tr>
    <td rowspan="2"><strong>Perfil de Marketing</strong></td>
    <td><strong>Mercado Objetivo</strong></td>
    <td>Padres de familia y conductores de movilidad escolar</td>
    <td>
      Colegios, instituciones educativas y empresas de
      transporte escolar.
    </td>
    <td>
      Padres de familia, colegios y operadores de
      transporte escolar.
    </td>
    <td>
      Distritos escolares, departamentos de transporte y
      grandes operadores de transporte estudiantil.
    </td>
  </tr>

  <tr>
    <td><strong>Estrategias de Marketing</strong></td>
    <td>Variedad de herramientas y seguridad para la correcta gestion de viajes escolaes </td>
    <td>
      Marketing B2B dirigido a instituciones educativas mediante
      demostraciones, presencia digital y casos de éxito.
    </td>
    <td>
      Marketing enfocado en seguridad, tranquilidad de los padres,
      seguimiento en tiempo real y protección de los estudiantes.
    </td>
    <td>
      Marketing B2B orientado a eficiencia operativa, reducción de
      costos, seguridad y optimización de rutas.
    </td>
  </tr>

  <!-- Perfil de Producto -->
  <tr>
    <td rowspan="3"><strong>Perfil de Producto</strong></td>
    <td><strong>Productos y Servicios</strong></td>
    <td>Plataforma web, dashboard,GPS</td>
    <td>
      Gestión de rutas, GPS, alumnos, vehículos, conductores,
      notificaciones y control de acceso.
    </td>
    <td>
      Seguimiento GPS, ETA, alertas, geocercas, monitoreo del
      conductor y comunicación con padres.
    </td>
    <td>
      Planificación de rutas, GPS, gestión de estudiantes,
      navegación para conductores, notificaciones y seguimiento.
    </td>
  </tr>

  <tr>
    <td><strong>Precios y Costos</strong></td>
    <td>Suscripcion mensual de entre $.9.99 y $.49.99</td>
    <td>
      Precios personalizados según los servicios y características contratados por cada institución.
    </td>
    <td>
      Aplicación gratuita para padres. 
    </td>
    <td>
      Precios personalizados según el tamaño y las necesidades de cada organización.
    </td>
  </tr>

  <tr>
    <td><strong>Canales de Distribución (Web y/o Móvil)</strong></td>
    <td> Plataforma web</td>
    <td>
      Plataforma web y aplicaciones móviles.
    </td>
    <td>
      Aplicación móvil.
    </td>
    <td>
      Plataforma web y aplicacion móvil.
    </td>
  </tr>

  <!-- Análisis SWOT -->
  <tr>
    <td rowspan="4"><strong>Análisis SWOT</strong></td>
    <td><strong>Fortalezas</strong></td>
    <td>Sistema enfocado en seguimiento de viajes, control de viajes, agendas, comunicación y gestión</td>
    <td>
      Amplia propuesta de valor, integración con servicios escolares y presencia en el mercado latinoamericano.
    </td>
    <td>
      Fuerte enfoque en seguridad con monitoreo avanzado en tiempo real.
    </td>
    <td>
      Plataforma completa con optimización de rutas,
      gestión operativa y herramientas de seguridad.
    </td>
  </tr>

  <tr>
    <td><strong>Debilidades</strong></td>
    <td>Modelo de negocio nuevo en un mercado con mucha incertidumbre</td>
    <td>
      Puede resultar complejo para pequeños operadores y depende principalmente de instituciones educativas.
    </td>
    <td>
      Se concentra principalmente en monitoreo y seguridad, con menor énfasis en la gestión integral del transporte.
    </td>
    <td>
      Está orientado principalmente a organizaciones grandes y al mercado estadounidense.
    </td>
  </tr>

  <tr>
    <td><strong>Oportunidades</strong></td>
    <td>Operar en un mercado donde aun no se ha desarrollado a profundidad un modelo de negocio similar</td>
    <td>
      Posibilidad de expandirse en Latinoamérica y ofrecer más servicios
      para empresas de transporte escolar.
    </td>
    <td>
      Capacidad de incorporar eficientes funcionalidades de gestión de rutas para alumnos y conductores.
    </td>
    <td>
      Capacidad de expandirse hacia nuevos mercados mediante la incorporacion de inteligencia artificial.
    </td>
  </tr>

  <tr>
    <td><strong>Amenazas</strong></td>
    <td>Se proyecta trabajar en un mercado donde la informalidad esta establecida y el modelo de negocio aun no es lo suficientemente atractivo.</td>
    <td>
      Nuevas plataformas SaaS, soluciones locales de transporte y sistemas GPS de menor costo.
    </td>
    <td>
      Competidores que integren monitoreo, gestión, pagos
      y comunicación en una sola plataforma.
    </td>
    <td>
      Ofertas en aumento de software enfocados en colegios.
    </td>
  </tr>
</table>

    
#### 2.1.2. Estrategias y tácticas frente a competidores

Con base en el análisis competitivo realizado, se plantean las siguientes estrategias y tácticas para hacer frente a nuestros competidores, diferenciando el alcance base del MVP de las capacidades proyectadas o de planes superiores:

##### Enfoque en la especialización del problema

* KidTrack se enfocará específicamente en el transporte escolar, incorporando herramientas diseñadas para las necesidades de este sector, como el control de abordaje, la administración de rutas y el registro de incidencias.
* De esta manera, la plataforma busca atender aspectos operativos y de seguridad que normalmente no son considerados por las aplicaciones convencionales de geolocalización.

##### Estrategia de digitalización del sector no estructurado

* La solución estará dirigida principalmente a transportistas independientes y responsables de operaciones que actualmente gestionan sus servicios mediante WhatsApp, llamadas telefónicas y procesos manuales.
* KidTrack ofrecerá una plataforma sencilla y fácil de utilizar, permitiendo digitalizar estas actividades sin requerir conocimientos técnicos avanzados ni procesos complejos de implementación.

##### Diferenciación mediante simplicidad y accesibilidad

* Se priorizará una experiencia simple, intuitiva y de bajo costo, diferenciándose de plataformas corporativas más complejas, como OnTrack School.
* La interfaz estará diseñada especialmente para reducir las tareas administrativas del conductor y facilitar su uso durante la operación diaria.

##### Estrategia de confianza y seguridad para los apoderados

* KidTrack buscará disminuir la incertidumbre de los padres y apoderados mediante notificaciones y actualizaciones sobre el abordaje, el estado del recorrido y el registro de incidencias dentro del alcance base, reservando el rastreo GPS en tiempo real para planes superiores.
* Esto permitirá reemplazar la comunicación informal y dispersa por un sistema organizado que proporcione información clara, oportuna y confiable sobre el traslado de los estudiantes.

##### Estrategia de crecimiento progresivo y escalabilidad

* La plataforma contará con planes escalonados, como Básico, Intermedio y Completo, que podrán adaptarse al crecimiento de la cantidad de estudiantes o vehículos administrados por cada cliente.
* Este modelo permitirá facilitar la incorporación de nuevos usuarios mediante una opción inicial de bajo costo, con la posibilidad de ampliar los servicios conforme aumenten sus necesidades.

##### Estrategia de posicionamiento local

* Inicialmente, KidTrack estará orientado a las dinámicas operativas y características geográficas de Lima Metropolitana, buscando comprender las necesidades específicas del transporte escolar en este mercado.
* Una vez consolidada la solución a nivel local, se podrá evaluar su expansión progresiva hacia otras ciudades del Perú.

##### Estrategia de preparación tecnológica a futuro

* La arquitectura de KidTrack estará diseñada considerando futuras integraciones con tecnologías IoT, como sensores, cámaras y otros dispositivos de monitoreo, en etapas posteriores al alcance base.

### 2.2. Entrevistas

#### 2.2.1 Diseño de entrevistas

En esta sección se han definido preguntas para nuestros segmentos objetivo (transportistas/conductores y padres de familia/apoderados), con la finalidad de obtener información cualitativa como opiniones, hábitos o descripciones operativas. Esta información respalda el diseño y la validación de nuestra solución bajo los roles del sistema (Administrador, Conductor y Apoderado).

**Preguntas Generales**

* ¿Cuál es su nombre?
* ¿Qué edad tiene?
* ¿En qué distrito vive?
* Relacionándonos un poco más con el tema tecnológico: ¿cuál es la herramienta tecnológica que más usa? Entre PC y/o celular, especificar si es Windows, Mac, Android o iPhone.
* ¿Podría contarme un poco sobre su entorno familiar? Por ejemplo, si vive con una familia o tiene hijos.

**Preguntas para segmento objetivo 1: Conductor**

* ¿En qué distrito o zona sueles trabajar?
* ¿Trabajas de manera independiente o con una empresa u otro grupo de personas?
* Cuéntame cómo es un día de trabajo, desde que empieza el día hasta que termina.
* ¿Cómo armas y organizas actualmente tus recorridos? ¿Qué herramientas usas (cuaderno, WhatsApp, bloc de notas)?
* ¿Qué fue lo más difícil de organizar en tus rutas el último mes?
* ¿Cómo te comunicas con los padres de familia?
* Cuéntame de la última vez que un estudiante no fue al colegio. ¿Cómo te enteraste y qué hiciste al respecto?
* ¿Con qué frecuencia te avisan si los estudiantes van a demorar en salir o no te avisan? ¿Qué pasó la última vez que sucedió algo así?
* Cuéntame de la última vez que hubo un retraso o cambio de ruta. ¿Qué hiciste y cómo avisaste a los padres?
* ¿Los padres de familia tienen acceso a la ubicación en tiempo real? ¿Qué herramienta usas?
* ¿Alguna vez perdiste tiempo, dinero o un cliente por un problema de coordinación? Cuéntame qué sucedió.
* ¿Has pagado alguna vez por una herramienta o servicio para tu trabajo? ¿Cuál y cuánto?

**Preguntas para segmento objetivo 2: Padre de Familia / Apoderado**

* ¿Desde hace cuánto tiempo empezaste a utilizar el servicio de transporte escolar?
* ¿Optas por usarlo cada año y durante todo el año o con qué frecuencia lo contratas?
* Cuéntame cómo es un día normal en cuanto al traslado o diferentes traslados de tu hijo, desde que sale de casa hasta que regresa.
* ¿Cómo elegiste al conductor o servicio actual? ¿Qué otras opciones evaluaste o descartaste?
* ¿Cuánto pagas al mes por el servicio?
* ¿Alguna vez cambiaste de transporte? Es decir, si optaste por no usar transporte escolar, ¿qué pasó para que lo hicieras?
* ¿Estás informado acerca de las rutas que toma el transporte escolar y los diferentes puntos de recojo de los otros estudiantes?
* Cuéntame de la última vez que sentiste preocupación o no supiste dónde estaba tu hijo/a. ¿Qué ocurrió y qué hiciste?
* ¿Cómo te enteras de que llegó al colegio o a casa? ¿A quién le escribes o llamas?
* ¿Qué pasa cuando el conductor se retrasa o cambia la hora de recojo y cómo te enteras? Cuéntame acerca de la última vez que sucedió algo así.
* ¿Tienes acceso a la ubicación en tiempo real? ¿Qué herramienta usas?
* Cuéntame acerca de la última vez que tuviste algún problema con el conductor por falta de comunicación. ¿Qué sucedió? ¿Cómo se solucionó?

#### 2.2.2. Registro de entrevistas

#### Entrevista 1: 

| Campo                          | Detalle                                                                                                                                                                                         |
| :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nombre y Apellidos**         |        Eduardo Martinez                                                                                                                                                                             |
| **Edad**                       |                                                                                 28 años                                                                        |
| **Distrito / Zona de trabajo** |                                                                                                Surco                                |
| **Segmento**                   |         Conductor                                                                                                                         |
| **Inicio en video**            |              00:00                                                                                                                                                                      |
| **Fin de video**               |              8:13                                                                                                                                                                              |
|     **Duración**                   |             8:13 min                                                             -                                                                                                              |
| **URL del video**              | [Entrevista 1 ](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201914367_upc_edu_pe/IQDXAma4S1rEQY8IfSRseXYiARoG6SFULg33qLhhr5iSrHc?e=4llkew&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |

#### Screenshot

 ![foto](./assets/images/Chapter2/Entrevista1.png) 

#### Resumen Descriptivo de la Entrevista

##### Características Objetivas y Entorno

Eduardo Martinez tiene 28 años y vive en Surco. Es un conductor joven que se desenvuelve en un entorno urbano y que, por su edad, está bastante familiarizado con el uso de herramientas digitales. Aunque todavía no tiene hijos ni una familia propia, muestra una actitud responsable frente al servicio y procura que cada traslado se realice de forma segura y sin inconvenientes.

##### Herramientas, Tecnología y Canales de Interacción

Actualmente utiliza herramientas informales para operar:

* WhatsApp como canal de comunicación con los padres de familia.
* Google Maps para navegación y rutas alternas.
* Smartphone como dispositivo principal de trabajo.

El uso del teléfono móvil es la herramienta principal, por lo que se evidencia familiaridad con aplicaciones digitales de uso cotidiano.

##### Características Subjetivas y Personalidad

Eduardo presenta un perfil joven, práctico y responsable. Se muestra cómodo utilizando tecnología y está abierto a utilizar herramientas que puedan facilitar su trabajo. También demuestra preocupación por hacer bien su trabajo y porque los traslados se realicen de manera segura.

##### Pain Points Detectados

* Dificultad para comunicarse con clientes que tienen poco tiempo disponible.
* Espera de respuestas para poder confirmar o coordinar determinados detalles.
* Exceso de mensajes o llamadas durante el servicio.
* Posibles distracciones al tener que revisar constantemente el celular.
* Confusiones cuando la información no está organizada o llega de manera separada.
* Presión por asegurarse de que todo salga correctamente durante el recorrido.
* Necesidad de mantener la seguridad sin descuidar la comunicación con los clientes.

##### Oportunidades Identificadas

* Implementar una comunicación más rápida y organizada entre conductores y clientes.
* Automatizar confirmaciones y avisos para reducir mensajes innecesarios.
* Permitir que los clientes confirmen información sin necesidad de comunicarse constantemente con el conductor.
* Gestionar horarios, rutas, datos y avisos importantes en una sola plataforma.
* Crear alertas simples que permitan al conductor conocer información importante sin distraerse.
* Reducir la dependencia de mensajes y llamadas para realizar coordinaciones básicas.

##### Hallazgos, Prioridades y Decisiones

* **Hallazgo clave:** La coordinación por mensajería dispersa genera interrupciones y distracciones al conductor durante la ruta.
* **Prioridad:** Reducir llamadas y mensajes manuales mediante estados de recorrido y confirmaciones estructuradas en el alcance base (MVP).
* **Decisión:** Priorizar vistas de operación rápida y registro de abordaje/paradas sin exigir interacción constante por chat durante el traslado.

---

#### Entrevista 2: 

| Campo                          | Detalle                                                                                                                                                                                         |
| :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nombre y Apellidos**         |   Jairo Douglas Lanchi                                                                                                                                                                                  |
| **Edad**                       |   28                                                                                                                                                     |
| **Distrito / Zona de trabajo** |   Comas                                                                                                                              |
| **Segmento**                   |   Conductor                                                                                                                               |
| **Inicio en video**            |           8:13                                                                                                                                                                          |
| **Fin de video**               |           18:44                                                                                                                                                                               |
|     **Duración**                   |    10:31 min                                                                                                                                                                                     |
| **URL del video**              | [Entrevista 2 ](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201914367_upc_edu_pe/IQDXAma4S1rEQY8IfSRseXYiARoG6SFULg33qLhhr5iSrHc?e=4llkew&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |

#### Screenshot

 ![foto](./assets/images/Chapter2/Entrevista2.png) 

#### Resumen Descriptivo de la Entrevista

##### Características Objetivas y Entorno

Jairo Douglas tiene 28 años de edad, trabaja como conductor privado para un colegio y por sus tardes libres se dedica al servicio de taxi. Actualmente vive con su pareja y no tiene hijos. Por el momento se guía bastante por las rutas debido a su experiencia, pero reconoce que necesita una herramienta externa para manejar mejor sus horarios, disponibilidad y organización.

##### Herramientas, Tecnología y Canales de Interacción

* WhatsApp como canal de comunicación con los padres.
* Smartphone como dispositivo principal de trabajo para consultar y anotar la lista de alumnos.
* Lista de alumnos anotada a mano.
* Uso de Google Maps para desplazamientos.

##### Características Subjetivas y Personalidad

* Se enfoca más en la situación de las rutas (tráfico, incidencias) que en mapas complejos.
* Prefiere una herramienta externa rápida y práctica.
* Tiene afinidad por el uso de tecnología junto con su pareja.
* Mantiene jornadas cargadas debido a la operación diaria de su vehículo.

##### Pain Points Detectados

* Falta de un medio rápido para contactar a los padres sin detener el vehículo.
* Gestión manual del control de la lista de alumnos.
* Falta de información oportuna sobre el estado de las rutas e incidencias.
* Pérdida de tiempo cuando se cancelan o alteran rutas por demoras.

##### Oportunidades Identificadas

* Valora el potencial de la propuesta presentada.
* Busca registrar y visualizar con facilidad incidentes o novedades en las rutas.
* Requiere listar y gestionar a los alumnos de forma rápida y ordenada.
* Muestra apertura hacia una solución digital que ordene su operación.

##### Hallazgos, Prioridades y Decisiones

* **Hallazgo clave:** Las listas manuales y la falta de registro rápido de incidencias dificultan el control diario del conductor.
* **Prioridad:** Contar con *checklist* digital de abordaje, gestión estructurada de alumnos/rutas y reporte simple de incidencias en el MVP.
* **Decisión:** Diseñar flujos de registro ágiles que reduzcan el papel y el tiempo de coordinación antes y durante cada viaje.

##### Validación del Arquetipo

El entrevistado cumple con el perfil del segmento de **Conductor** y aporta insumos útiles para definir los flujos operativos de KidTrack.

#### Entrevista 3: 

| Campo                          | Detalle                                                                                                                                                                                         |
| :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nombre y Apellidos**         |                         Carla Peláez                                                                                                                                                            |
| **Edad**                       | 38 años                                                                                                                                                         |
| **Distrito / Zona de trabajo** | Santiago de Surco, Lima                                                                                                                                |
| **Segmento**                   | Padre de familia                                                                                                                                  |
| **Inicio en video**            |          18:44                                                                                                                                                                            |
| **Fin de video**               |     23:30                                                                                                                                                                                       |
|     **Duración**                   |               04:46 min                                                                                                                                                                      |
| **URL del video**              | [Entrevista 3](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201914367_upc_edu_pe/IQDXAma4S1rEQY8IfSRseXYiARoG6SFULg33qLhhr5iSrHc?e=4llkew&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |

#### Screenshot

![SegmentoObjetivo2](./assets/images/Chapter2/CarlaPelaez-SegmentoObjetivo2.png)

---

#### Resumen Descriptivo de la Entrevista

##### Características Objetivas y Entorno

Carla Peláez es una madre de familia de 38 años residente en el distrito de Santiago de Surco. Vive con su esposo y sus cuatro hijos, de los cuales dos utilizan actualmente servicio de transporte escolar. Representa a familias urbanas con alta responsabilidad logística diaria, donde el traslado escolar cumple un rol clave para compatibilizar horarios familiares, laborales y educativos.

##### Herramientas, Tecnología y Canales de Interacción

Actualmente utiliza herramientas informales para coordinar el traslado:

* WhatsApp como canal de comunicación con los conductores.
* Smartphone como dispositivo principal de consulta y comunicación.

El uso del teléfono móvil evidencia familiaridad con aplicaciones digitales cotidianas.

##### Características Subjetivas y Personalidad

A partir de sus respuestas, se identifica un perfil:

* Protector y orientado al bienestar familiar.
* Preventivo frente a riesgos externos.
* Receptivo a herramientas digitales útiles.
* Sensible a la falta de información oportuna.
* Motivado por la seguridad de sus hijos.

##### Pain Points Detectados

Durante la entrevista se identificaron preocupaciones relevantes:

* Angustia cuando la movilidad se retrasa.
* Ansiedad cuando no llega confirmación del traslado o llegada al colegio.
* Falta de visibilidad estructurada durante el trayecto.
* Dependencia de mensajes o terceros para validar información.
* Percepción de inseguridad en el transporte urbano.
* Mayor cautela cuando el servicio no pertenece directamente al colegio.

##### Oportunidades Identificadas

Carla mostró aceptación hacia una plataforma digital que le permita:

* Consultar el estado del trayecto y paradas del vehículo (con rastreo GPS en tiempo real reservado para planes superiores).
* Conocer si ocurrió algún inconveniente o incidencia durante el recorrido.
* Contar con confirmación de abordaje y llegada.
* Reducir la incertidumbre diaria y fortalecer la confianza en el servicio.

##### Hallazgos, Prioridades y Decisiones

* **Hallazgo clave:** La ausencia de confirmaciones de abordaje y estado del viaje genera ansiedad en apoderados con múltiples obligaciones diarias.
* **Prioridad:** Proveer una vista clara del estado del trayecto, paradas, registro de abordaje e incidencias en el alcance base (MVP), dejando el GPS continuo para planes superiores.
* **Decisión:** Priorizar la visibilidad del estado del recorrido y la trazabilidad por etapa antes de depender de monitoreo continuo avanzado.

##### Validación del Arquetipo

Los datos recolectados respaldan los supuestos del segmento **Padre de Familia / Apoderado** en KidTrack, confirmando el énfasis en seguridad, trazabilidad y reducción de incertidumbre.

---

#### Entrevista 4: 

| Campo                          | Detalle                                                                                                                                                                                         |
| :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nombre y Apellidos**         |   Edgar Alfonso Su Llaque                                                                                                                                                |
| **Edad**                       |          56                                                                                                                                             |
| **Distrito / Zona de trabajo** |                Santiago de Surco                                                                                                                 |
| **Segmento**                   |           Padre de familia                                                                                                                       |
| **Inicio en video**            |             23:30                                                                                                                                                                        |
| **Fin de video**               |              29:27                                                                                                                                                                             |
|     **Duración**                   |                5:57 min                                                5:57                                                                                                                         |
| **URL del video**              | [Entrevista 4](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201914367_upc_edu_pe/IQDXAma4S1rEQY8IfSRseXYiARoG6SFULg33qLhhr5iSrHc?e=4llkew&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |

#### Screenshot

 ![foto](./assets/images/Chapter2/Entrevista4.png) 

#### Resumen Descriptivo de la Entrevista

El entrevistado es **Edgar Alfonso Su**, de 56 años, residente en Santiago de Surco. Tiene un hijo de 10 años que asiste al colegio y utiliza movilidad escolar privada de lunes a viernes. Por las mañanas acompaña al menor hasta la recepción del edificio para su recojo y coordina la recepción por la tarde. Su principal fricción es la incertidumbre durante el recorrido ante posibles retrasos o incidentes sin aviso oportuno, por lo que valora contar con trazabilidad del viaje, confirmaciones de llegada y visibilidad de la información del servicio.

##### Características Objetivas y Entorno

* **Nombre completo:** Edgar Alfonso Su Llaque.
* **Edad:** 56 años.
* **Lugar donde vive:** Santiago de Surco, Lima (departamento en edificio).
* **Situación familiar:** Un hijo menor de 10 años y una mascota.
* **Contexto de la actividad:** Rutina diaria de lunes a viernes en los horarios de ingreso y salida escolar.
* **Recursos y condiciones del servicio:** Contrata movilidad escolar recomendada tras verificar condiciones del vehículo y tarifa mensual.

##### Herramientas, Tecnología y Canales de Interacción

* **Dispositivos:** Celular inteligente (smartphone).
* **Aplicaciones y plataformas:** Aplicaciones de movilidad, banca móvil y pagos digitales.
* **Canales de comunicación:** Llamadas telefónicas y WhatsApp con el conductor; comunicados del colegio.
* **Uso digital:** Familiarizado con aplicaciones móviles para gestiones cotidianas.

##### Características Subjetivas y Personalidad

* **Prioridades:** Puntualidad y seguridad del menor.
* **Preocupaciones:** Posibles retrasos sin aviso previo o eventualidades durante el trayecto.
* **Sensación de control:** Percibe pérdida de visibilidad directa una vez que el estudiante sube al vehículo.
* **Toma de decisiones:** Valora referencias formales, revisión previa del servicio y comunicación clara.

##### Pain Points Detectados

* Falta de visibilidad estructurada sobre el avance del trayecto y las paradas.
* Incertidumbre cuando hay demoras por tráfico o cambios sin notificación previa.
* Avisos tardíos o reactivos sobre alteraciones en el recorrido.
* Preocupación por el cumplimiento y respaldo del servicio de transporte.

##### Oportunidades Identificadas

* **Visibilidad de trayecto y paradas:** Consulta clara del estado del recorrido y paradas programadas (con rastreo GPS en tiempo real en planes superiores).
* **Confirmaciones de estado:** Registro de abordaje y llegada para reducir la espera a ciegas.
* **Registro de incidencias y avisos:** Canal ordenado para reportar retrasos o novedades del viaje.
* **Información centralizada:** Acceso ordenado a los datos de la ruta y del servicio.

##### Hallazgos, Prioridades y Decisiones

* **Hallazgo clave:** La espera sin confirmación de eventos clave del viaje genera preocupación ante demoras o cambios de ruta.
* **Prioridad:** Incluir en el MVP la visualización de paradas, el *checklist* de abordaje y el registro de incidencias, manteniendo el rastreo GPS continuo para planes superiores.
* **Decisión:** Reforzar la claridad de los estados del viaje y la trazabilidad del abordaje en la vista de consulta.

##### Validación del Arquetipo

El entrevistado valida el perfil de **Padre de Familia / Apoderado**, mostrando disposición a adoptar una plataforma que brinde mayor claridad y respaldo en el traslado escolar.

---

#### Entrevista 5: 

| Campo                          | Detalle          |
| :----------------------------- |:-----------------|
| **Nombre y Apellidos**         | Maximo Quevedo   |
| **Edad**                       | 28 años          |
| **Distrito / Zona de trabajo** | Lima             |
| **Segmento**                   | Padre de Familia |
| **Inicio en video**            |       29:27           |
| **Fin de video**               |        37:29           |
|     **Duración**                   |      8:02 min            |
| **URL del video**              |       [Entrevista 5](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201914367_upc_edu_pe/IQDXAma4S1rEQY8IfSRseXYiARoG6SFULg33qLhhr5iSrHc?e=4llkew&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)           |

#### Screenshot

 ![foto](./assets/images/Chapter2/Entrevista5.png) 

#### Resumen Descriptivo de la Entrevista

Entrevista de validación realizada por Nickolas Ramírez a Máximo Quevedo, padre de familia residente en Lima, orientada a identificar necesidades, puntos de fricción y disposición de adopción de KidTrack para el monitoreo y gestión de movilidad escolar privada.

##### Características Objetivas y Entorno

* **Hijo a cargo:** Padre de un niño de 7 años en edad escolar.
* **Ubicación y desplazamientos:** Reside y se desplaza en Lima (ej. corredores como Av. Javier Prado).
* **Tiempos de traslado:** El uso de transporte escolar reduce los tiempos de traslado frente a gestionar el recorrido por cuenta propia en horas congestionadas.
* **Entorno laboral:** Jornada laboral de oficina con alta exigencia de concentración.

##### Herramientas, Tecnología y Canales de Interacción

* **Canales actuales:** WhatsApp y llamadas telefónicas con el conductor y el colegio.
* **Referentes tecnológicos:** Uso habitual de aplicaciones digitales y financieras para seguimiento ordenado.
* **Preferencia de interacción:** Prefiere información puntual y clara sobre hitos del recorrido sin necesidad de revisar un mapa continuo durante su jornada laboral.

##### Características Subjetivas y Personalidad

* **Perfil:** Pragmático, orientado a la eficiencia del tiempo y receptivo a soluciones digitales.
* **Postura frente a la innovación:** Valora la digitalización del servicio frente a la coordinación informal.
* **Factores emocionales:** Busca tranquilidad y certeza sobre el traslado de su hijo sin interrupciones innecesarias.

##### Pain Points Detectados

* Falta de trazabilidad clara sobre el avance del traslado y la llegada.
* Poca comunicación o demora en respuestas ante retrasos por congestión vehicular.
* Coordinación dispersa por mensajería informal, propensa a omisiones o malentendidos.
* Fricción para reportar ausencias o novedades de forma anticipada y ordenada.

##### Oportunidades Identificadas

* **Trazabilidad por hitos del viaje:** Visualización clara de abordaje, paradas y estado del recorrido en el MVP (con GPS en tiempo real en planes superiores).
* **Registro ordenado de incidencias y novedades:** Canal estructurado para dejar constancia de retrasos o eventos del trayecto.
* **Centralización de información operativa:** Historial y datos organizados en un solo entorno.

##### Hallazgos, Prioridades y Decisiones

* **Hallazgo clave:** Los apoderados con jornadas laborales exigentes necesitan información clara por hitos del recorrido y avisos ante incidencias más que monitoreo manual constante.
* **Prioridad:** Consolidar el *checklist* de abordaje, el estado del trayecto, las paradas y el registro de incidencias dentro del alcance base del MVP.
* **Decisión:** Mantener una vista limpia y directa del estado del viaje para el apoderado, reservando el seguimiento GPS en tiempo real para planes superiores.

##### Validación del Arquetipo

El entrevistado valida el arquetipo de **Padre de Familia / Apoderado** urbano que busca orden, trazabilidad y menor fricción comunicacional en el transporte escolar.

---

### 2.2.3. Análisis de entrevistas

### Segmento Objetivo 1: Conductores de Transporte Escolar

Este análisis se realizó a partir de una muestra de las 3 entrevistas válidas del segmento de padres de familia, por lo que los porcentajes presentados nos ayudaran a construir un perfil sólido del segundo segmento objetivo.

#### Características Objetivas del Segmento

| **Característica** | **Resultado** | **Sustento** |
| ------------------------------------ | ---- | -------------------------------------------------------------- |
| Adulto joven | 100% | Eduardo tiene 28 años |
| Reside en una zona urbana | 100% | Vive en Surco |
| Pertenece al segmento de conductores | 100% | Se desempeña como conductor |
| Familiarizado con la tecnología | 100% | Se desenvuelve con facilidad utilizando herramientas digitales |
| No tiene hijos actualmente | 100% | No cuenta con hijos ni familia propia |
| Mantiene una actitud responsable | 100% | Procura que los traslados se realicen de forma segura |

#### Hallazgo

El conductor entrevistado representa un perfil joven y familiarizado con la tecnología, por lo que utilizar una herramienta digital no representa una dificultad importante para él. El principal reto se encuentra en la comunicación con los clientes, especialmente cuando estos están ocupados y no pueden responder de inmediato.

Esto evidencia una oportunidad para hacer más simples las coordinaciones y reducir la cantidad de interacciones que el conductor debe atender mientras se encuentra trabajando.

#### Uso de Tecnología y Herramientas Actuales

| **Herramienta / Canal** | **Porcentaje** |
| ------------------------------------------- | ---- |
| Teléfono móvil como dispositivo principal | 100% |
| Aplicaciones de navegación | 100% |
| Mensajería instantánea | 100% |
| Herramientas digitales para sus actividades | 100% |
| Comunicación directa con clientes | 100% |

Actualmente, la tecnología forma parte de la rutina del conductor y sirve principalmente como apoyo para la navegación y comunicación. Sin embargo, cuando algunas coordinaciones dependen de respuestas constantes de los clientes, el proceso puede hacerse más lento y generar interrupciones durante el servicio.

#### Principales Problemas Detectados (Pain Points)

| **Problema identificado** | **Porcentaje** |
| ------------------------------------------------- | ---- |
| Dificultad para comunicarse con clientes ocupados | 100% |
| Espera de respuestas para realizar coordinaciones | 100% |
| Necesidad de revisar mensajes durante el servicio | 100% |
| Posibles distracciones durante la conducción | 100% |
| Información poco organizada | 100% |
| Preocupación por mantener la seguridad | 100% |

La principal dificultad encontrada está relacionada con la comunicación. Aunque Jesús está familiarizado con la tecnología, depender de mensajes y respuestas en tiempo real puede complicar algunas coordinaciones y generar distracciones mientras realiza el recorrido.

#### Necesidades Funcionales Prioritarias

| **Necesidad mencionada** | **Porcentaje** |
| --------------------------------------- | ---- |
| Comunicación rápida con los clientes | 100% |
| Confirmaciones automáticas | 100% |
| Información clara y organizada | 100% |
| Reducir la necesidad de revisar el celular | 100% |
| Acceso rápido a información importante | 100% |
| Herramienta sencilla desde el celular | 100% |
| Funciones relacionadas con la seguridad | 100% |

El conductor necesita una solución que le permita manejar las coordinaciones de manera rápida y con la menor cantidad de interrupciones posible. Funciones como confirmaciones automáticas, avisos y mensajes predeterminados podrían ayudar a que el servicio sea más ordenado y fluido.

#### Características Subjetivas del Segmento

| **Rasgo detectado** | **Porcentaje** |
| -------------------------------------------------- | ---- |
| Familiaridad con la tecnología | 100% |
| Disposición a utilizar soluciones digitales útiles | 100% |
| Preocupación por la seguridad | 100% |
| Responsabilidad con los pasajeros | 100% |
| Valora una comunicación clara y rápida | 100% |
| Busca evitar complicaciones | 100% |
| Perfil práctico | 100% |

El perfil identificado corresponde a un conductor joven, práctico y cómodo utilizando tecnología. Su interés no estaría simplemente en usar una nueva herramienta, sino en encontrar una solución que realmente le ayude a realizar su trabajo de forma más sencilla y organizada.

#### Conclusion del segmento
A partir de esta primera entrevista, se puede observar que el conductor busca principalmente seguridad, comunicación clara y facilidad para realizar su trabajo. Nuestra solución sera útil ya que ayudara a simplificar las coordinaciones con los clientes, reducira las distracciones y permitira gestionar la información importante de manera rápida y sencilla.

### Segmento Objetivo 2: Padres de Familia

Este análisis se realizó a partir de una muestra de las 3 entrevistas válidas del segmento de padres de familia, por lo que los porcentajes presentados nos ayudaran a construir un perfil sólido del segundo segmento objetivo.

#### Características Objetivas del Segmento

| **Característica** | **Resultado** | **Sustento** |
| -------------------------------------- | ---- | -------------------------------------------------------------- |
| Edad Adulta (50 a 60 años) | 100% | Edgar tiene 56 años y pertenece al segmento de padres de familia |
| Reside en una zona urbana | 100% | Vive en Santiago de Surco |
| Tiene responsabilidades familiares | 100% | Su perfil corresponde al de un padre de familia |
| Uso de servicio de transporte escolar | 100% | No siempre usa el transporte escolar pero siempre alguna modalidad de transporte |
| Contexto cotidiano | 100% | Desarrolla su vida diaria con constantes actividades familiares |

#### Hallazgo

El entrevistado representa a un padre de familia que busca desenvolverse de manera práctica frente a las responsabilidades del día a día. Su perfil permite entender mejor las necesidades que pueden aparecer al momento de organizar actividades familiares y tomar decisiones relacionadas con la seguridad y bienestar de sus hijos.

#### Uso de Tecnología y Herramientas Actuales

| **Herramienta / Canal** | **Resultado** |
| -------------------------------------------------- | ---- |
| Teléfono celular | 100% |
| Comunicación mediante canales digitales | 100% |
| Uso de herramientas tecnológicas en actividades cotidianas | 100% |
| Comunicación directa para coordinar actividades | 100% |

Actualmente, la tecnología forma parte de la rutina de los padres de familia y puede ser utilizada como apoyo para facilitar la comunicación, organización y seguimiento de diferentes actividades.

#### Principales Problemas Detectados (Pain Points)

| **Problema identificado** | **Resultado** |
| ----------------------------------------------- | ---- |
| Preocupación por la seguridad de los hijos | 100% |
| Necesidad de contar con información clara | 100% |
| Dependencia de la comunicación para conocer el estado de una actividad | 100% |
| Incertidumbre cuando no existe información suficiente | 100% |
| Necesidad de mayor tranquilidad durante las actividades familiares | 100% |

El principal paint point identificado está relacionado con la incertidumbre. Para un padre de familia, no contar con información suficiente puede generar preocupación, especialmente cuando se trata de actividades relacionadas con sus hijos.

#### Necesidades Funcionales Prioritarias

| **Necesidad mencionada** | **Resultado** |
| --------------------------------------- | ---- |
| Contar con información actualizada y la ubicación en tiempo real del transporte | 100% |
| Tener mayor visibilidad sobre las actividades | 100% |
| Recibir información de manera sencilla | 100% |
| Poder comunicarse fácilmente cuando sea necesario | 100% |
| Contar con una herramienta práctica desde el celular | 100% |
| Obtener mayor tranquilidad y confianza | 100% |

Se buscara reducir la incertidumbre mediante el monitoreo a tiempo real y la fidelidad de la informacion que el padre recibe.

#### Características Subjetivas del Segmento

| **Rasgo detectado** | **Resultado** |
| ------------------------------------------ | ---- |
| Preocupación por el bienestar familiar | 100% |
| Interés por soluciones prácticas | 100% |
| Valora la información clara | 100% |
| Busca sentirse más tranquilo y seguro | 100% |
| Disposición hacia herramientas digitales útiles | 100% |
| Perfil orientado a la familia | 100% |

El entrevistado refleja un perfil principalmente familiar y practico,por lo que nuestra plataforma tendría mayor valor si es fácil de entender, rápida de utilizar.

### Conclusión del Segmento

A partir de esta primera entrevista, se puede observar que el padre de familia busca principalmente seguridad, información real y tranquilidad. Nuestra solucion planteada jugara un papel importante siempre que simplifique el proceso y no se agreguen más complicaciones.

### 2.3. Needfinding
#### 2.3.1. User Personas
En esta sección se presentan los arquetipos de usuario diseñados para representar los segmentos objetivo de **KidTrack** (padres de familia/apoderados y transportistas/conductores), enmarcados dentro de los roles operativos del sistema (**Administrador**, **Conductor** y **Apoderado**).

La elaboración de estas fichas es el resultado de una síntesis detallada entre el análisis de la competencia y el proceso de *Needfinding*. Se han identificado características críticas como la alta dependencia de herramientas informales (como grupos de WhatsApp y llamadas telefónicas durante la conducción), la ansiedad generada en los apoderados por la incertidumbre del tráfico en Lima y la necesidad operativa de profesionalizar y digitalizar un sector mayoritariamente no estructurado.

#### Persona 1: Drivers

<img src="assets/images/Chapter2/Arturo%20Núñez%20Segmento.png" alt="Conductor - Arturo Núñez" width="450">

<div style="page-break-before: always;"></div>

#### Persona 2: Parents

---

<img src="assets/images/Chapter2/Fernando%20Nery%20Segmento.png" alt="Padre - Fernando Nery" width="450">

#### 2.3.2. User Task Matrix
En esta sección se presenta la matriz de tareas de usuario, la cual consolida las actividades fundamentales que tanto el conductor (**Arturo Núñez**) como el padre de familia/apoderado (**Fernando Nery**) ejecutan para asegurar un traslado escolar exitoso, junto con las tareas de gestión administrativa que en la plataforma corresponden al rol de **Administrador**.

Es importante destacar que estas tareas representan necesidades y procesos intrínsecos del servicio que existen independientemente de la presencia de una solución de software; el objetivo de **KidTrack** es optimizar y digitalizar estas interacciones para reducir la carga operativa, las distracciones al volante y la incertidumbre dentro del alcance base del MVP.

| Tarea (*User Task*) | Conductor - Frecuencia | Conductor - Importancia | Padre / Apoderado - Frecuencia | Padre / Apoderado - Importancia |
| :--- | :---: | :---: | :---: | :---: |
| Verificar lista de asistencia de alumnos | Alta | Alta | N/A | N/A |
| Identificar alumnos en el punto de recojo | Alta | Alta | N/A | N/A |
| Confirmar el abordaje seguro del alumno | Alta | Crítica | Alta | Crítica |
| Gestionar comunicación entre conductores y padres | Alta | Alta | Alta | Alta |
| Notificar retrasos o imprevistos en la ruta | Media | Alta | Alta | Crítica |
| Monitorear el progreso del trayecto | Media | Media | Alta | Alta |
| Confirmar llegada al destino final | Alta | Crítica | Alta | Crítica |
| Registrar la entrega del alumno al responsable | Alta | Crítica | Alta | Crítica |
| Coordinar cambios de último momento en el servicio | Baja | Media | Baja | Alta |
| Reportar incidencias de seguridad o salud | Baja | Crítica | Baja | Crítica |
| Consultar el estado actual del servicio | Media | Media | Alta | Alta |
| Revisar historial de trayectos realizados | Baja | Media | Media | Media |
| Organizar y optimizar rutas y paradas | Alta | Alta | N/A | N/A |

---

#### Análisis y Explicación de la Matriz

Tras el análisis de la matriz, se desprenden las siguientes conclusiones clave sobre el comportamiento y necesidades de los segmentos:

* **Coincidencias en Tareas Críticas:** Existe una convergencia total en las tareas de *"Confirmar abordaje"*, *"Confirmar llegada"* y *"Registrar entrega"*. Para ambos segmentos, estas acciones representan la columna vertebral de la confianza en el servicio, manteniendo una importancia **Crítica** debido a que involucran directamente la seguridad e integridad del menor.
* **Diferencias de Rol:** La carga operativa de planificación y ejecución (verificación de listas y organización de rutas) recae en el conductor y en la gestión administrativa del servicio (**Administrador**). Por el contrario, el padre de familia o **Apoderado** se enfoca en tareas de seguimiento como *"Monitorear el progreso"* y *"Consultar el estado actual del servicio"*, las cuales tienen alta frecuencia debido a la congestión vehicular en la ciudad.
* **Gestión de Incidencias:** Se observa que tareas como *"Reportar incidencias"* tienen una frecuencia baja, pero su importancia es **Crítica**. Esto valida la necesidad de que **KidTrack** ofrezca canales de notificación prioritarios y claros que garanticen que, ante un imprevisto, la información fluya sin errores ni demoras.
* **Fricción en la Comunicación:** La tarea de *"Notificar retrasos"* es de frecuencia media para el conductor pero de importancia crítica para el apoderado, lo que resalta el mayor punto de fricción actual: la necesidad de avisos estructurados y registro oportuno en el alcance base (MVP) para reducir el estrés del apoderado sin distraer al conductor mientras maneja, reservando el rastreo GPS continuo en tiempo real para planes superiores.

#### 2.3.3. User Journey Mapping

En esta sección se presentan los **User Journey Maps** en versión *As-Is* correspondientes a los dos segmentos objetivo definidos previamente: el conductor de transporte escolar (**Arturo Núñez**) y el padre de familia/apoderado (**Fernando Nery**).

El propósito de este mapeo es comprender a fondo la experiencia actual del servicio de transporte escolar en Lima, identificando emociones, fricciones operativas, puntos críticos de comunicación y oportunidades de mejora antes de la implementación de **KidTrack**. A continuación, se detallan los mapas del viaje del usuario vinculando sus objetivos y puntos de dolor con cada etapa del proceso tradicional.

---
#### User Journey Map 1: Drivers
![Arturo Núñez Journey Map](./assets/images/Chapter2/Arturo%20Núñez%20journey%20map.png)
---
#### User Journey Map 2: Parents
![Fernando Nery Journey Map](./assets/images/Chapter2/Fernando%20Nery%20journey%20map.png)

#### 2.3.4. Empathy Mapping
En esta sección se presenta el análisis de empatía realizado para nuestros segmentos objetivo, buscando responder a las preguntas fundamentales del marco de trabajo: *¿Con quién estamos empatizando?*, *¿Qué necesita hacer?*, *¿Qué ve?*, *¿Qué dice?*, *¿Qué hace?*, *¿Qué oye?*, *¿Qué piensa y siente?*, e identificando claramente sus dolores (*Pains*) y ganancias (*Gains*).

---

#### Segmento Objetivo 1: Drivers

![Arturo Núñez Empathy Map](./assets/images/Chapter2/Arturo%20Núñez%20Empaty%20map.png)

El mapa se construyó a partir de la User Persona Arturo Núñez (sección 2.3.1) y de los pain points registrados en las entrevistas a conductores (sección 2.2.2): la presión por cumplir horarios, las llamadas y mensajes de los padres mientras maneja, el control manual de la lista de alumnos, los retrasos por tráfico y la responsabilidad de entregar a cada alumno de forma segura.

---

#### Segmento Objetivo 2: Parents

![Fernando Nery Empathy Map](./assets/images/Chapter2/Fernando%20Nery%20%20Empaty%20map.png)

### 2.4. Big Picture Event Storming

En esta sección se presenta el desarrollo y los resultados de la sesión de **Big Picture Event Storming** realizada por el equipo para el proyecto **KidTrack**. Este proceso consistió en una sesión colaborativa de modelado dirigida al dominio, donde el equipo se enfocó en comprender el ecosistema del negocio de movilidad escolar de manera integral.

A través de esta dinámica, se logró plasmar los eventos significativos y sus interrelaciones, construyendo una primera aproximación visual de alto nivel que explora el *landscape* completo del negocio.

---
![Big Picture Event Storming - KidTrack](./assets/images/Chapter2/Event%20Storming.png)

URL: [https://miro.com/welcomeonboard/...](https://miro.com/welcomeonboard/YUlZT1h3RFF1ZWV0bEJJdWFNUkEzWmZBODdEdVZFYmRyRzZ6dHZmRm8xYnZ4aHNJTWpNZms1dEUwSmhtb1FaUE5oTE01TGcwU1FvUGVlbThKanJERFBLM1BidzZEQmUvZXZrOWcvYTlIcDI0MWZmcktoVTBkZUgrRndQMGM1QTlBS2NFMDFkcUNFSnM0d3FEN050ekl3PT0hdjE=?share_link_id=361339190464)

### 2.5. Ubiquitous Language

En esta sección se presenta el glosario de términos de negocio utilizados dentro del dominio del sistema **KidTrack**. La definición de este Lenguaje Ubicuo asegura una comunicación clara y sin ambigüedades entre los miembros del equipo de desarrollo, los interesados del proyecto y los usuarios del sistema, diferenciando cuando aplique las capacidades base del MVP frente a planes superiores o etapas futuras.

| Term (English) | Equivalente en Español | Definición |
| :--- | :--- | :--- |
| **Administrator** | Administrador | Persona o entidad responsable de la gestión operativa del servicio de movilidad escolar. Administra usuarios, rutas, vehículos, estudiantes y suscripciones. |
| **Driver** | Conductor | Responsable de operar la unidad de transporte escolar y ejecutar el viaje diario. Registra eventos como inicio de trayecto, abordaje, incidencias y cierre de ruta. |
| **Parent / Guardian** | Padre de familia / Tutor / Apoderado | Usuario final que consulta el estado del recorrido del estudiante, recibe notificaciones y valida la seguridad del servicio. |
| **Student** | Estudiante / Alumno | Beneficiario del servicio de transporte escolar. Su estado de abordaje, traslado y entrega representa el núcleo operativo del sistema. |
| **Visitor** | Visitante | Usuario no registrado que accede a la Landing Page para conocer el servicio, consultar precios o solicitar una demostración. |
| **Subscription** | Suscripción | Acuerdo comercial que habilita el acceso a la plataforma **KidTrack** según un plan contratado y vigente. |
| **Plan** | Plan | Oferta comercial (**Básico**, **Intermedio**, **Completo**) que determina funcionalidades, límites operativos y capacidad de uso del sistema. |
| **Billing Cycle** | Ciclo de facturación | Periodo de tiempo en el que se cobra y renueva la suscripción del cliente (mensual o anual). |
| **Payment** | Pago | Transacción económica realizada por el Administrador para activar o renovar una suscripción. |
| **Invoice** | Factura / Comprobante | Documento emitido luego de un pago exitoso como constancia de la transacción realizada. |
| **Route** | Ruta | Definición logística que incluye origen, destino, paradas y secuencia del recorrido escolar. |
| **Stop** | Parada | Punto físico autorizado donde el vehículo recoge o entrega estudiantes. |
| **Checkpoint** | Punto de control | Referencia dentro de la ruta utilizada para validar avance y estimar tiempos de recorrido. |
| **Trip / Journey** | Viaje / Trayecto | Ejecución de una ruta programada en una fecha y horario determinados, con registro de estados e incidencias. |
| **Scheduled Trip** | Viaje programado | Viaje previamente configurado para una fecha, conductor, vehículo y ruta específica. |
| **Boarding** | Abordaje | Acción física y registro digital del momento en que el estudiante sube al vehículo. |
| **Boarding Status** | Estado de abordaje | Estado operativo del estudiante durante el viaje (*Boarded*, *Absent*, *Delivered*, *Pending*). |
| **Absence** | Ausencia | Evento registrado cuando el estudiante no aborda la unidad en la parada correspondiente. |
| **Delivery** | Entrega | Confirmación de que el estudiante fue dejado de forma segura en el destino autorizado. |
| **Vehicle** | Vehículo / Unidad | Medio de transporte asignado a rutas específicas dentro de la operación escolar. |
| **Fleet** | Flota | Conjunto de vehículos administrados por una misma organización o administrador. |
| **Driver Assignment** | Asignación de conductor | Acción mediante la cual un conductor queda vinculado a una ruta o viaje programado. |
| **Vehicle Assignment** | Asignación de vehículo | Acción mediante la cual una unidad queda vinculada a una ruta o viaje programado. |
| **Manifest** | Manifiesto | Lista oficial de estudiantes asignados a una ruta o grupo para control operativo y asistencia. |
| **Group** | Grupo | Conjunto de estudiantes relacionados a una ruta, zona o servicio común. |
| **Live Tracking** | Monitoreo en tiempo real | Visualización continua de la ubicación del vehículo durante el viaje (correspondiente al plan **Completo** / fases superiores). |
| **ETA (Estimated Time of Arrival)** | Tiempo estimado de llegada | Estimación del tiempo restante para llegar a una parada o destino según el avance del trayecto. |
| **Incident** | Incidente | Evento no planificado reportado durante el trayecto, como retrasos, tráfico, avería o emergencia. |
| **Delay** | Retraso | Desviación del horario esperado del viaje respecto a la planificación original. |
| **Emergency Alert** | Alerta de emergencia | Notificación prioritaria generada ante una situación crítica que requiere atención inmediata. |
| **Notification** | Notificación | Comunicación automática enviada al usuario sobre eventos relevantes del servicio. |
| **Push Notification** | Notificación push | Mensaje inmediato enviado al dispositivo móvil o canal de aviso del usuario. |
| **Announcement** | Comunicado | Mensaje masivo emitido por la administración hacia padres o apoderados registrados. |
| **Dashboard** | Panel de control | Vista de gestión donde el Administrador monitorea operaciones, métricas y configuraciones. |
| **Attendance** | Asistencia | Registro histórico de abordajes y ausencias del estudiante. |
| **Attendance Report** | Reporte de asistencia | Resumen periódico del historial de presencia de estudiantes en el servicio. |
| **Trip History** | Historial de viajes | Registro consolidado de trayectos ejecutados anteriormente. |
| **Security Validation** | Validación de seguridad | Confirmación de identidad o permisos para acceder a funciones sensibles del servicio. |
| **Account Provisioning** | Habilitación de cuenta | Proceso de creación y activación de acceso para un usuario del sistema. |
| **Role** | Rol | Perfil funcional del usuario dentro del negocio (**Administrador**, **Conductor**, **Apoderado**). |
| **Capacity Limit** | Límite de capacidad | Restricción operativa determinada por el plan contratado, como número de rutas o conductores permitidos. |
| **Renewal** | Renovación | Extensión de una suscripción al completar un nuevo pago. |
| **Suspension** | Suspensión | Estado en el que se restringe el acceso al sistema por falta de pago o incumplimiento. |
| **Landing Page** | Página informativa principal | Sitio web orientado a captación comercial donde se presenta la propuesta de valor del servicio **KidTrack**. |
| **Demo Request** | Solicitud de demostración | Petición comercial realizada por un visitante interesado en conocer el producto. |
| **Pricing** | Precios / Tarifario | Información pública de costos y beneficios asociados a cada plan disponible. |
| **Trust Signal** | Señal de confianza | Elemento comercial que incrementa credibilidad, como testimonios, alianzas o certificaciones. |


## Capítulo III: Requirements Specification

### 3.1. User Stories

Las siguientes historias describen los requisitos propuestos para KidTrack. Incluyen las funciones de administración, operación de viajes, seguimiento familiar y presentación del servicio, junto con las capacidades técnicas necesarias para desarrollarlas. Cada historia conserva un identificador que permite relacionarla con el Product Backlog. Los criterios de aceptación indican el comportamiento esperado; su inclusión no constituye evidencia de implementación.

Las Technical Stories se presentan primero. Cada historia incluye tres escenarios en formato Gherkin, orientados a resultados verificables.

| Epic / ID | Título | Descripción | Escenarios de Aceptación (Gherkin) | Relacionado con |
| :--- | :--- | :--- | :--- | :--- |
| **E5** | **Technical Foundation** | Servicios y mecanismos técnicos que sostienen el funcionamiento de la plataforma. | N/A | N/A |
| TS1 | Implementación JWT Authentication | Como desarrollador, deseo implementar la emisión y validación de tokens JWT, para controlar el acceso autenticado a los servicios de KidTrack. | **S1:** **Given** un usuario con credenciales correctas, **When** el usuario inicia sesión, **Then** la API entrega un token JWT válido. <br> **S2:** **Given** un token vigente con los permisos requeridos, **When** el cliente consulta un recurso protegido existente, **Then** la API responde con 200 OK. <br> **S3:** **Given** un token expirado, **When** el cliente solicita un recurso protegido, **Then** la API rechaza la solicitud con 401 Unauthorized. | E5 |
| TS2 | Integración Leaflet Maps | Como desarrollador, deseo integrar Leaflet en las vistas de seguimiento, para representar las rutas y las ubicaciones recibidas del vehículo. | **S1:** **Given** una ruta con coordenadas válidas, **When** la aplicación carga el mapa, **Then** se representan el recorrido y sus paradas. <br> **S2:** **Given** un viaje en seguimiento, **When** la aplicación recibe una nueva ubicación válida, **Then** el marcador del vehículo refleja esa posición. <br> **S3:** **Given** que el proveedor de teselas no responde, **When** la aplicación intenta cargar el mapa base, **Then** se informa de la indisponibilidad del servicio cartográfico. | E5 |
| TS3 | Persistencia de Tracking GPS | Como desarrollador, deseo persistir las ubicaciones GPS de los viajes, para permitir la consulta posterior de su trayectoria. | **S1:** **Given** un viaje activo y coordenadas válidas, **When** la API recibe una actualización, **Then** registra la latitud, longitud y momento de la medición asociados al viaje. <br> **S2:** **Given** un viaje con ubicaciones almacenadas y una consulta autorizada, **When** se solicita su historial, **Then** la API devuelve los registros ordenados cronológicamente. <br> **S3:** **Given** coordenadas fuera de los rangos permitidos, **When** la API procesa la solicitud, **Then** rechaza el registro e informa del error de validación. | E5 |
| TS4 | Configuración Swagger/OpenAPI | Como desarrollador, deseo disponer de documentación interactiva OpenAPI, para consultar y probar las operaciones REST de KidTrack. | **S1:** **Given** el servicio disponible, **When** el desarrollador accede a la dirección configurada de Swagger UI, **Then** consulta las operaciones y sus contratos documentados. <br> **S2:** **Given** una operación documentada y los permisos necesarios, **When** el desarrollador ejecuta una solicitud válida, **Then** obtiene la respuesta prevista por el contrato. <br> **S3:** **Given** Swagger UI previamente cargado y la API sin disponibilidad, **When** el desarrollador ejecuta una solicitud, **Then** la interfaz informa del fallo de conexión. | E5 |
| TS5 | Soporte i18n de la Landing Page | Como desarrollador, deseo configurar los recursos de traducción de la Landing Page, para presentar su contenido en inglés y español. | **S1:** **Given** el contenido presentado en inglés, **When** el visitante selecciona español, **Then** la aplicación utiliza las traducciones correspondientes. <br> **S2:** **Given** una preferencia de idioma guardada, **When** el visitante vuelve a cargar la página, **Then** se conserva el idioma seleccionado. <br> **S3:** **Given** una clave sin traducción en el idioma seleccionado, **When** la aplicación resuelve su contenido, **Then** utiliza la traducción de respaldo en inglés. | E5 |
| TS6 | Implementación HTTPS/SSL | Como desarrollador, deseo configurar HTTPS con un certificado válido, para proteger la transmisión de información entre los clientes y los servicios. | **S1:** **Given** el sitio publicado, **When** una persona accede mediante HTTP, **Then** es redirigida a su dirección HTTPS. <br> **S2:** **Given** un formulario que transmite credenciales, **When** el cliente envía la solicitud, **Then** utiliza una conexión HTTPS con certificado válido. <br> **S3:** **Given** una conexión TLS no válida, **When** el cliente intenta transmitir datos sensibles, **Then** la comunicación no continúa por un canal HTTP como alternativa. | E5 |
| TS7 | API: Obtener Alumnos | Como desarrollador, deseo consultar estudiantes por ruta mediante la API, para integrar sus datos en clientes autorizados. | **S1:** **Given** un administrador autenticado y una ruta de su organización, **When** solicita sus estudiantes, **Then** la API devuelve la lista correspondiente en JSON. <br> **S2:** **Given** un estudiante perteneciente al ámbito autorizado, **When** el cliente consulta su identificador, **Then** la API entrega los datos de ese estudiante. <br> **S3:** **Given** un token expirado, **When** el cliente solicita información de estudiantes, **Then** la API responde con 401 Unauthorized. | E5 |
| **E1** | **Gestión Administrativa** | Administración de planes, participantes, rutas y supervisión del servicio. | N/A | N/A |
| US1 | Contratar Plan | Como administrador, deseo seleccionar el plan de mi organización, para disponer de la capacidad que requiere el servicio de transporte. | **S1:** **Given** una organización que solicita el Plan Completo, **When** el pago queda confirmado, **Then** se aplican los límites correspondientes al plan contratado. <br> **S2:** **Given** un administrador que ha seleccionado un plan y todavía no ha confirmado el pago, **When** cancela la contratación, **Then** el sistema mantiene el plan actual de la organización y no inicia el cobro.<br> **S3:** **Given** un pago rechazado por fondos insuficientes, **When** el administrador intenta contratar el plan, **Then** se informa del rechazo y se mantiene la suscripción anterior. | E1 |
| US2 | Registro de Conductores | Como administrador, deseo registrar cuentas de conductores, para asignarles responsabilidades dentro de la operación. | **S1:** **Given** datos válidos de un conductor, **When** el administrador confirma su registro, **Then** se crea el perfil asociado a la organización. <br> **S2:** **Given** una licencia presentada para revisión, **When** el responsable autorizado aprueba su validación, **Then** el registro refleja el estado Verificado.| E1 |
| US3 | Registro de Padres | Como administrador, deseo incorporar a los padres de familia, para habilitar su acceso al seguimiento de sus hijos. | **S1:** **Given** un correo válido, **When** el administrador registra al padre, **Then** se envía la invitación de acceso. <br> **S2:** **Given** un padre asociado a un estudiante, **When** se confirma la vinculación, **Then** puede consultar el seguimiento autorizado de ese estudiante. <br> **S3:** **Given** una dirección de correo con formato incorrecto, **When** el administrador solicita el registro, **Then** el sistema informa del error y no envía la invitación. | E1 |
| US4 | Alta de Alumnos | Como administrador, deseo dar de alta a los estudiantes, para incorporarlos a los recorridos del servicio. | **S1:** **Given** los datos obligatorios de un estudiante, **When** el administrador confirma el alta, **Then** el estudiante queda registrado y pendiente de asignación. <br> **S2:** **Given** una fotografía válida del estudiante, **When** el administrador la guarda, **Then** la imagen aparece en su carné digital. <br> **S3:** **Given** datos obligatorios incompletos, **When** el administrador intenta registrar al estudiante, **Then** el sistema identifica la información faltante y no completa el alta. | E1 |
| US5 | Creación de Rutas | Como administrador, deseo definir rutas y paradas, para organizar recorridos con tiempos de traslado adecuados. | **S1:** **Given** un origen y un destino válidos, **When** el administrador solicita el trazado, **Then** el sistema presenta el recorrido y su duración estimada. <br> **S2:** **Given** nuevas paradas incorporadas a una ruta, **When** el administrador solicita optimizar el recorrido, **Then** el sistema propone un orden calculado para las paradas. <br> **S3:** **Given** puntos para los que el servicio de rutas no encuentra un trayecto transitable, **When** se solicita el trazado, **Then** se informa de que no existe un recorrido disponible. | E1 |
| US6 | Asignación de Conductores a Rutas | Como administrador, deseo asignar conductores a las rutas, para distribuir la responsabilidad de cada recorrido. | **S1:** **Given** un conductor disponible, **When** el administrador lo asigna a una ruta, **Then** la asignación queda registrada y el conductor recibe un aviso. <br> **S2:** **Given** una asignación existente, **When** el administrador cambia la unidad asociada, **Then** los usuarios autorizados consultan la asignación actualizada. <br> **S3:** **Given** un conductor con una asignación incompatible en el mismo horario, **When** el administrador intenta asignarlo, **Then** el sistema informa de su falta de disponibilidad y evita el conflicto. | E1 |
| US7 | Analítica de Flota | Como administrador, deseo consultar indicadores de la flota, para evaluar el rendimiento del servicio. | **S1:** **Given** una organización con Plan Completo y registros de combustible, **When** el administrador consulta la analítica, **Then** obtiene el consumo correspondiente a los datos disponibles. <br> **S2:** **Given** una organización con acceso a analítica, pero sin registros de combustible, **When** el administrador consulta el consumo de la flota,  **Then** el sistema informa que no existen datos disponibles y no presenta valores calculados. <br> **S3:** **Given** una organización con Plan Básico sin acceso a analítica, **When** el administrador solicita estos reportes, **Then** el sistema informa de la restricción y del plan requerido. | E1 |
| US8 | Gestión de Notificaciones | Como administrador, deseo distribuir avisos generales, para comunicar a las familias los eventos que afectan al servicio. | **S1:** **Given** un comunicado válido, **When** el administrador confirma su envío general, **Then** el sistema envía notificaciones push a los padres destinatarios que tienen habilitado ese canal. <br> **S2:** **Given** un aviso con fecha y hora de envío, **When** llega el momento programado, **Then** el sistema ejecuta su distribución. <br> **S3:** **Given** un comunicado sin contenido, **When** el administrador solicita enviarlo, **Then** el sistema rechaza el envío e indica que debe completar el mensaje. | E1 |
| US9 | Auditoría de Logs | Como administrador, deseo consultar los registros técnicos del sistema, para investigar errores reportados. | **S1:** **Given** un fallo registrado, **When** el administrador autorizado consulta los logs, **Then** identifica el momento del evento y el usuario asociado cuando corresponde. <br> **S2:** **Given** un conjunto de registros autorizado, **When** el administrador solicita exportarlo, **Then** obtiene un archivo CSV con la información seleccionada. <br> **S3:** **Given** una cuenta sin permisos de auditoría, **When** intenta consultar los logs, **Then** el sistema deniega el acceso. | E1 |
| **E2** | **Operación del Conductor** | Funciones que acompañan al conductor durante la ejecución de los viajes. | N/A | N/A |
| US10 | Inicio de Trayecto | Como conductor, deseo iniciar el viaje asignado, para comunicar a las familias que el traslado está en marcha. | **S1:** **Given** un viaje preparado y asignado al conductor, **When** el conductor confirma su inicio, **Then** el viaje pasa al estado En camino. <br> **S2:** **Given** permiso de ubicación y GPS disponible, **When** el conductor inicia el viaje, **Then** comienza el envío de las coordenadas del vehículo. <br> **S3:** **Given** un conductor sin conexión con el servidor, **When** solicita iniciar el viaje, **Then** el sistema informa que no pudo confirmar el inicio y no muestra el viaje como iniciado. | E2 |
| US11 | Marcación de Abordaje | Como conductor, deseo registrar el abordaje de los estudiantes, para mantener actualizada la asistencia del viaje. | **S1:** **Given** un estudiante asignado a la parada del viaje, **When** el conductor confirma su abordaje, **Then** se registra la asistencia y se genera el aviso para su padre. <br> **S2:** **Given** un código QR válido de un estudiante asignado, **When** el conductor lo escanea, **Then** el sistema registra el abordaje sin duplicar una asistencia existente. <br> **S3:** **Given** un estudiante que no corresponde a la parada, **When** el conductor intenta registrar su abordaje, **Then** el sistema informa de la incompatibilidad y no confirma el registro. | E2 |
| US12 | Reporte de Incidencias | Como conductor, deseo reportar incidencias del recorrido, para que el administrador pueda coordinar una respuesta. | **S1:** **Given** un retraso por congestión y datos suficientes para estimarlo, **When** el conductor reporta la incidencia, **Then** el sistema actualiza la hora estimada de llegada que consultan los padres. <br> **S2:** **Given** una avería mecánica y una central de auxilio configurada, **When** el conductor registra el incidente, **Then** el sistema envía el aviso a esa central. <br> **S3:** **Given** una incidencia sin ubicación GPS disponible, **When** el conductor prepara el reporte, **Then** el sistema permite indicar manualmente dónde ocurrió. | E2 |
| US13 | Botón de Pánico | Como conductor, deseo activar una alerta SOS, para comunicar una situación de emergencia. | **S1:** **Given** una situación de peligro, **When** el conductor mantiene activada la solicitud SOS durante tres segundos, **Then** el sistema envía la alerta con la ubicación disponible y su hora de registro. <br> **S2:** **Given** una situación de emergencia con conexión al servidor, pero sin ubicación GPS disponible, **When** el conductor activa la alerta SOS,  **Then** el sistema registra y envía la alerta con la identificación del conductor y la hora del evento, indicando que la ubicación no está disponible. <br> **S3:** **Given** una activación accidental aún pendiente de envío, **When** el conductor la cancela dentro de los dos segundos del periodo de confirmación, **Then** el sistema descarta la alerta. | E2 |
| US14 | Finalización de Viaje | Como conductor, deseo finalizar el viaje, para dejar constancia de que el recorrido ha concluido. | **S1:** **Given** un recorrido sin estudiantes pendientes de entrega, **When** el conductor confirma su finalización, **Then** el viaje queda cerrado y se detiene el envío de ubicación. <br> **S2:** **Given** estudiantes que continúan registrados a bordo, **When** el conductor solicita finalizar el viaje, **Then** el sistema advierte la situación e impide cerrarlo hasta resolverla. <br> **S3:** **Given**  un viaje en curso,**When** el servidor rechaza la solicitud de finalización, **Then** el sistema informa que el viaje no pudo cerrarse y permite volver a intentarlo, sin mostrarlo como finalizado.| E2 |
| US15 | Bitácora de Viajes | Como conductor, deseo consultar mi bitácora, para revisar los viajes que he realizado. | **S1:** **Given** viajes con ubicaciones registradas, **When** el conductor consulta una fecha y selecciona un viaje, **Then** obtiene su recorrido en el mapa. <br> **S2:** **Given** viajes registrados durante una semana, **When** el conductor solicita el resumen semanal, **Then** el sistema presenta la duración acumulada de esos viajes. <br> **S3:** **Given** un conductor sin viajes previos, **When** consulta su historial, **Then** el sistema informa de que todavía no hay registros. | E2 |
| US16 | Navegación Integrada | Como conductor, deseo abrir una herramienta externa de navegación, para recibir indicaciones durante el recorrido. | **S1:** **Given** un viaje iniciado con destino definido, **When** el conductor solicita navegar, **Then** el sistema abre la aplicación externa con ese destino. <br> **S2:** **Given** una integración que permite recibir actualizaciones del servicio de navegación, **When** el proveedor informa de una variación del tiempo de llegada, **Then** KidTrack actualiza la estimación del viaje. <br> **S3:** **Given** que la aplicación de mapas requerida no está instalada, **When** el conductor intenta abrirla, **Then** el sistema informa de ello y ofrece el enlace de instalación. | E2 |
| **E3** | **Monitoreo de Padres de Familia** | Seguimiento del traslado y consulta de información de los estudiantes. | N/A | N/A |
| US17 | Rastreo en Tiempo Real | Como padre, deseo consultar la ubicación del vehículo en el mapa, para conocer el avance del traslado de mi hijo. | **S1:** **Given** un viaje activo con actualizaciones de ubicación, **When** el padre consulta el seguimiento, **Then** el marcador representa las posiciones recibidas. <br> **S2:** **Given** una parada asociada al estudiante y una ubicación válida, **When** el padre consulta el detalle, **Then** el sistema muestra la distancia a la parada en kilómetros. <br> **S3:** **Given** un viaje finalizado, **When** el padre consulta el seguimiento, **Then** el sistema indica que el servicio ha concluido. | E3 |
| US18 | Alerta de Proximidad | Como padre, deseo recibir avisos de cercanía del vehículo, para acompañar a mi hijo a la parada a tiempo. | **S1:** **Given** un padre con notificaciones habilitadas, **When** el vehículo entra en un radio de 500 metros de su parada, **Then** el sistema envía el aviso de proximidad. <br> **S2:** **Given** una llegada estimada de dos minutos y un dispositivo compatible con vibración habilitada, **When** se cumple el umbral configurado, **Then** el aviso activa la vibración del dispositivo. <br> **S3:** **Given** notificaciones deshabilitadas, **When** se detecta la llegada del vehículo, **Then** el evento queda registrado sin emitir una notificación al dispositivo. | E3 |
| US19 | Confirmación de Llegada | Como padre, deseo recibir la confirmación de entrega de mi hijo, para conocer cuándo llega a su destino. | **S1:** **Given** un viaje de ida al colegio, **When** el conductor confirma la entrega individual del estudiante, **Then** su padre recibe la confirmación de llegada. <br> **S2:** **Given** un viaje de retorno, **When** el conductor registra la entrega del estudiante en su destino, **Then** el padre recibe el aviso Hijo entregado. <br> **S3:** **Given** una estimación de llegada vigente, **When** el retraso supera veinte minutos respecto de ella, **Then** el sistema genera una alerta de demora. | E3 |
| US20 | Acceso a Cámara | Como padre, deseo consultar la cámara interior del vehículo, para observar las condiciones del traslado de mi hijo. | **S1:** **Given** un padre autorizado con Plan Intermedio y una cámara disponible, **When** solicita acceder a la transmisión del viaje, **Then** el sistema presenta el video en vivo. <br> **S2:** **Given** una cámara compatible con visión infrarroja, **When** disminuye la iluminación por debajo del umbral del dispositivo, **Then** la cámara activa el modo nocturno. <br> **S3:** **Given** una interrupción de la conexión de video, **When** el padre consulta la transmisión, **Then** el sistema informa de la pérdida de señal y no presenta una imagen detenida como video en vivo. | E3 |
| US21 | Historial de Asistencia | Como padre, deseo revisar la asistencia mensual de mi hijo, para conocer los días en que utilizó el transporte. | **S1:** **Given** registros de asistencia del estudiante, **When** el padre consulta un mes, **Then** el sistema presenta los días y sus estados de asistencia. <br> **S2:** **Given** una ausencia que admite justificación, **When** el padre registra la justificación requerida, **Then** el sistema identifica esa ausencia como Justificado. <br> **S3:** **Given** un mes futuro sin registros, **When** el padre intenta consultar su asistencia, **Then** el sistema informa de que el periodo aún no cuenta con datos. | E3 |
| US22 | Perfil del Estudiante | Como padre, deseo mantener actualizada la información médica de mi hijo, para que el conductor conozca las precauciones necesarias. | **S1:** **Given** el perfil de un estudiante vinculado al padre, **When** el padre guarda una alergia, **Then** el conductor asignado puede consultar esa advertencia. <br> **S2:** **Given** una fotografía válida del estudiante, **When** el padre actualiza la imagen, **Then** las vistas autorizadas muestran la nueva fotografía. <br> **S3:** **Given** un dato obligatorio vacío, **When** el padre intenta guardar el perfil, **Then** el sistema informa del campo faltante y conserva los datos previamente registrados. | E3 |
| **E4** | **Landing Page (Visitantes)** | Presentación comercial, información del servicio y experiencia de los visitantes. | N/A | N/A |
| US23 | Visualización de Hero | Como visitante, deseo conocer la propuesta de valor de KidTrack, para comprender qué ofrece el servicio. | **S1:** **Given** una visita a la página principal, **When** el visitante consulta su presentación, **Then** identifica a KidTrack y comprende su propuesta de seguridad en el transporte escolar. <br> **S2:** **Given** un visitante interesado en comenzar, **When** solicita registrarse desde la presentación, **Then** el sitio lo dirige al registro. <br> **S3:** **Given** una dirección interna inexistente, **When** el visitante intenta acceder, **Then** el sitio presenta una página de recurso no encontrado con una opción para volver al inicio. | E4 |
| US24 | Navegación de Funciones | Como visitante, deseo explorar las funcionalidades de KidTrack, para conocer las capacidades del servicio. | **S1:** **Given** la información de funcionalidades disponible, **When** el visitante consulta esa sección, **Then** identifica las capacidades de monitoreo y gestión descritas. <br> **S2:** **Given** una funcionalidad con información ampliada, **When** el visitante solicita su detalle mediante ratón, teclado o interacción táctil, **Then** puede consultar la descripción completa. <br> **S3:** **Given** una pantalla de tamaño reducido, **When** el visitante consulta las funcionalidades, **Then** el contenido se reorganiza sin ocultar información necesaria. | E4 |
| US25 | Detalle de Roles | Como visitante, deseo conocer los beneficios de cada perfil, para identificar cómo utilizaría el servicio. | **S1:** **Given** el perfil Padre seleccionado, **When** el visitante consulta su información, **Then** observa las vistas de referencia y los beneficios del seguimiento familiar. <br> **S2:** **Given** el perfil Conductor seleccionado, **When** el visitante consulta su información, **Then** conoce las funciones asociadas a la operación de rutas. <br> **S3:** **Given** una primera consulta sin selección de perfil, **When** el visitante accede a la sección, **Then** se presenta inicialmente la información del administrador. | E4 |
| US26 | Consulta de Precios | Como visitante, deseo comparar los precios de los planes, para evaluar cuál se ajusta a mi presupuesto. | **S1:** **Given** una modalidad anual disponible con un descuento publicado del 20 %, **When** el visitante consulta esa modalidad, **Then** el precio refleja dicho descuento sobre la tarifa mensual equivalente. <br> **S2:** **Given** precios definidos en moneda local, **When** el visitante consulta la oferta para Perú, **Then** los importes se identifican en soles peruanos (PEN). <br> **S3:** **Given** un plan que todavía no está disponible, **When** el visitante consulta su información, **Then** se identifica como Próximamente y no permite iniciar su contratación. | E4 |
| US27 | Selección de Idioma | Como visitante, deseo elegir entre inglés y español, para consultar el sitio en el idioma que comprendo mejor. | **S1:** **Given** el sitio presentado en español, **When** el visitante selecciona English, **Then** el contenido propio del sitio se presenta en inglés. <br> **S2:** **Given** una primera visita sin preferencia guardada, **When** el visitante accede a la página, **Then** el sitio utiliza inglés como idioma predeterminado. <br> **S3:** **Given** una preferencia guardada de un idioma no soportado, **When** el visitante vuelve a acceder, **Then** el sitio utiliza inglés como idioma de respaldo. | E4 |
| US28 | Testimonios Reales | Como visitante, deseo consultar experiencias de usuarios reales, para evaluar la confianza que transmite KidTrack. | **S1:** **Given** testimonios autorizados y publicados, **When** el visitante consulta la sección, **Then** puede leer las opiniones y consultar las imágenes cuya publicación fue autorizada. <br> **S2:** **Given** valoraciones verificadas disponibles, **When** el visitante consulta la calificación general, **Then** el sitio presenta el promedio calculado y la cantidad de valoraciones que lo sustentan. <br> **S3:** **Given** una visita sin conexión y testimonios previamente almacenados, **When** el visitante consulta la sección, **Then** el sitio presenta la copia disponible e indica que puede no estar actualizada. | E4 |
| US29 | Formulario de Contacto | Como visitante, deseo enviar una consulta comercial, para recibir información o una cotización del servicio. | **S1:** **Given** los datos obligatorios completos y válidos, **When** el visitante envía su consulta, **Then** el sistema confirma la recepción después de que el servidor la acepta. <br> **S2:** **Given** campos obligatorios incompletos, **When** el visitante intenta enviar el formulario, **Then** el sitio identifica los errores mediante mensajes de texto y evita el envío. <br> **S3:** **Given** una solicitud que no supera la validación antiautomatización, **When** se intenta enviar el formulario, **Then** el sistema rechaza la solicitud. | E4 |
| US30 | Suscripción al Newsletter | Como visitante, deseo suscribirme con mi correo, para recibir contenidos sobre seguridad en el transporte escolar. | **S1:** **Given** un correo válido y consentimiento registrado, **When** el visitante confirma la suscripción, **Then** el sistema registra el correo y envía el mensaje de bienvenida. <br> **S2:** **Given** la información de privacidad disponible, **When** el visitante acepta la suscripción y completa los datos válidos, **Then** puede confirmar su solicitud. <br> **S3:** **Given** un correo que ya está suscrito, **When** el visitante repite la solicitud, **Then** el sistema informa de la suscripción existente y no crea un registro duplicado. | E4 |
| US31 | Visualización de Partners | Como visitante, deseo identificar a las organizaciones aliadas, para conocer quiénes respaldan o colaboran con el servicio. | **S1:** **Given** alianzas verificadas y autorización para publicar sus marcas, **When** el visitante consulta la sección, **Then** identifica las organizaciones participantes. <br> **S2:** **Given** una organización aliada con un enlace publicado, **When** el visitante solicita más información, **Then** accede al sitio oficial correspondiente. <br> **S3:** **Given** una imagen de marca que no carga, **When** el visitante consulta la sección, **Then** el nombre de la organización permanece disponible como texto. | E4 |
| US32 | Preguntas Frecuentes (FAQ) | Como visitante, deseo consultar respuestas a preguntas frecuentes, para resolver dudas sin recurrir inicialmente al soporte. | **S1:** **Given** preguntas publicadas, **When** el visitante selecciona una, **Then** puede consultar su respuesta. <br> **S2:** **Given** una consulta como precio, **When** el visitante utiliza la búsqueda de preguntas, **Then** obtiene las coincidencias relacionadas. <br> **S3:** **Given** una duda sin respuesta entre los resultados, **When** el visitante consulta las opciones de ayuda, **Then** encuentra una vía de contacto directo. | E4 |
| US33 | Diseño Adaptable e i18n | Como visitante, deseo leer el contenido traducido desde mi celular, para comprenderlo sin cortes ni pérdida de información. | **S1:** **Given** una traducción que ocupa más espacio, **When** el visitante consulta el sitio en un dispositivo móvil, **Then** el contenido se ajusta y permanece legible. <br> **S2:** **Given** el sitio abierto en un teléfono, **When** el visitante cambia la orientación, **Then** la navegación se adapta conservando el idioma seleccionado. <br> **S3:** **Given** un tamaño de fuente ampliado, **When** el contenido supera el espacio inicial, **Then** el diseño permite leer el texto completo sin recortar información necesaria. | E4 |
| US34 | Metadatos SEO e i18n | Como visitante, deseo que la información pública del sitio esté disponible en mi idioma para buscadores y vistas previas, para reconocer el servicio antes de abrirlo. | **S1:** **Given** la versión española publicada, **When** se consulta su documento HTML, **Then** contiene título, descripción e identificación de idioma coherentes con KidTrack en español. <br> **S2:** **Given** la versión inglesa publicada, **When** se consulta su documento HTML, **Then** contiene metadatos equivalentes en inglés y referencias a las versiones de idioma disponibles. <br> **S3:** **Given** una herramienta de vista previa compatible con los metadatos publicados, **When** procesa una URL de idioma, **Then** obtiene el título y la descripción correspondientes a esa versión. | E4 |
| US35 | Verificación de SSL | Como visitante, deseo acceder a KidTrack mediante una conexión segura, para proteger los datos que envío al sitio. | **S1:** **Given** la dirección pública del sitio, **When** el visitante accede, **Then** la conexión utiliza HTTPS con un certificado válido. <br> **S2:** **Given** un formulario disponible, **When** el visitante envía sus datos, **Then** la solicitud se transmite mediante HTTPS. <br> **S3:** **Given** un certificado vencido o no válido, **When** el navegador intenta establecer la conexión, **Then** informa del problema de seguridad antes de permitir continuar según su política. | E4 |
| US36 | Política de Cookies i18n | Como visitante, deseo decidir sobre el uso de cookies opcionales, para controlar mis preferencias de privacidad. | **S1:** **Given** una primera visita con cookies opcionales configuradas, **When** el visitante consulta el aviso, **Then** puede aceptar todas, rechazar las opcionales o configurar su elección antes de que estas se activen. <br> **S2:** **Given** el sitio presentado en inglés, **When** el visitante consulta el aviso de cookies, **Then** las explicaciones y opciones se presentan en ese idioma. <br> **S3:** **Given** el rechazo de las cookies opcionales, **When** el visitante continúa navegando, **Then** solo se utilizan las cookies necesarias para el funcionamiento del servicio. | E4 |

#### Fundamentación de la lectura QR en US11

US11 contempla el registro del abordaje de los estudiantes para mantener actualizada la asistencia de cada viaje. Como mecanismo adicional, el equipo propone incorporar la lectura de códigos QR asociados a los estudiantes.

La selección de esta tecnología constituye una decisión técnica del equipo; no se presenta como una solicitud explícita de los entrevistados ni como una funcionalidad ya implementada. Su inclusión mantiene el objetivo de la historia y complementa el registro manual de abordaje.

**Hipótesis técnica:** utilizar un código QR para identificar al estudiante podría reducir el tiempo de registro frente a la selección manual, manteniendo las validaciones de asignación al viaje y evitando asistencias duplicadas.


### 3.2. Impact Mapping

El Impact Mapping de KidTrack relaciona los objetivos del negocio con los cambios de comportamiento esperados en sus usuarios y las funciones que pueden favorecerlos. Se consideran las personas definidas en el capítulo II: Arturo Núñez, conductor independiente, y Fernando Nery, padre de familia. 

### Impact Mapping 1: Arturo Nuñez
![Impact Mapping - Captación de Transportistas](./assets/images/Chapter3/Impact1.png)

* **Enfoque:** Conectar el objetivo de captación y adopción de la plataforma con la reducción de tareas manuales, el orden en rutas/asistencia y el registro de incidencias dentro del alcance base (MVP), diferenciando las capacidades avanzadas de planes superiores.

### Impact Mapping 2: Fernando Nery
![Impact Mapping - Consulta del Traslado](./assets/images/Chapter3/Impact2.png)

* **Enfoque:** Vincular la confianza y retención del servicio con una menor incertidumbre del apoderado mediante la consulta del estado del trayecto, paradas, confirmación de abordaje/entrega y reporte de incidencias en el MVP, reservando el monitoreo GPS continuo en tiempo real para planes superiores.

### 3.3. Product Backlog


El Product Backlog de KidTrack reúne las historias funcionales y técnicas de las user stories.

| Orden | Tipo | ID | Título | Descripción | Story Points |
| ---: | :--- | :--- | :--- | :--- | ---: |
| 1 | US | US23 | Visualización de Hero | Como visitante, deseo conocer la propuesta de valor de KidTrack, para comprender qué ofrece el servicio. | 2 |
| 2 | US | US24 | Navegación de Funciones | Como visitante, deseo explorar las funcionalidades de KidTrack, para conocer las capacidades del servicio. | 3 |
| 3 | US | US25 | Detalle de Roles | Como visitante, deseo conocer los beneficios de cada perfil, para identificar cómo utilizaría el servicio. | 3 |
| 4 | US | US26 | Consulta de Precios | Como visitante, deseo comparar los precios de los planes, para evaluar cuál se ajusta a mi presupuesto. | 3 |
| 5 | US | US29 | Formulario de Contacto | Como visitante, deseo enviar una consulta comercial, para recibir información o una cotización del servicio. | 3 |
| 6 | US | US28 | Testimonios Reales | Como visitante, deseo consultar experiencias de usuarios reales, para evaluar la confianza que transmite KidTrack. | 2 |
| 7 | US | US27 | Selección de Idioma | Como visitante, deseo elegir entre inglés y español, para consultar el sitio en el idioma que comprendo mejor. | 3 |
| 8 | US | US33 | Diseño Adaptable e i18n | Como visitante, deseo leer el contenido traducido desde mi celular, para comprenderlo sin cortes ni pérdida de información. | 2 |
| 9 | US | US34 | Metadatos SEO e i18n | Como visitante, deseo que la información pública del sitio esté disponible en mi idioma para buscadores y vistas previas, para reconocer el servicio antes de abrirlo. | 3 |
| 10 | US | US35 | Verificación de SSL | Como visitante, deseo acceder a KidTrack mediante una conexión segura, para proteger los datos que envío al sitio. | 5 |
| 11 | US | US36 | Política de Cookies i18n | Como visitante, deseo decidir sobre el uso de cookies opcionales, para controlar mis preferencias de privacidad. | 5 |
| 12 | US | US30 | Suscripción al Newsletter | Como visitante, deseo suscribirme con mi correo, para recibir contenidos sobre seguridad en el transporte escolar. | 3 |
| 13 | US | US31 | Visualización de Partners | Como visitante, deseo identificar a las organizaciones aliadas, para conocer quiénes respaldan o colaboran con el servicio. | 2 |
| 14 | US | US32 | Preguntas Frecuentes (FAQ) | Como visitante, deseo consultar respuestas a preguntas frecuentes, para resolver dudas sin recurrir inicialmente al soporte. | 2 |
| 15 | TS | TS5 | Soporte i18n de la Landing Page | Como desarrollador, deseo configurar los recursos de traducción de la Landing Page, para presentar su contenido en inglés y español. | 5 |
| 16 | TS | TS6 | Implementación HTTPS/SSL | Como desarrollador, deseo configurar HTTPS con un certificado válido, para proteger la transmisión de información entre los clientes y los servicios. | 3 |
| 17 | TS | TS2 | Integración Leaflet Maps | Como desarrollador, deseo integrar Leaflet en las vistas de seguimiento, para representar las rutas y las ubicaciones recibidas del vehículo. | 5 |
| 18 | US | US1 | Contratar Plan | Como administrador, deseo seleccionar el plan de mi organización, para disponer de la capacidad que requiere el servicio de transporte. | 5 |
| 19 | US | US2 | Registro de Conductores | Como administrador, deseo registrar cuentas de conductores, para asignarles responsabilidades dentro de la operación. | 3 |
| 20 | US | US4 | Alta de Alumnos | Como administrador, deseo dar de alta a los estudiantes, para incorporarlos a los recorridos del servicio. | 5 |
| 21 | US | US3 | Registro de Padres | Como administrador, deseo incorporar a los padres de familia, para habilitar su acceso al seguimiento de sus hijos. | 3 |
| 22 | TS | TS1 | Implementación JWT Authentication | Como desarrollador, deseo implementar la emisión y validación de tokens JWT, para controlar el acceso autenticado a los servicios de KidTrack. | 5 |
| 23 | TS | TS8 | API: Obtener Alumnos | Como desarrollador, deseo consultar estudiantes por ruta mediante la API, para integrar sus datos en clientes autorizados. | 3 |
| 24 | US | US5 | Creación de Rutas | Como administrador, deseo definir rutas y paradas, para organizar recorridos con tiempos de traslado adecuados. | 8 |
| 25 | US | US6 | Asignación de Conductores a Rutas | Como administrador, deseo asignar conductores a las rutas, para distribuir la responsabilidad de cada recorrido. | 3 |
| 26 | TS | TS3 | Persistencia de Tracking GPS | Como desarrollador, deseo persistir las ubicaciones GPS de los viajes, para permitir la consulta posterior de su trayectoria. | 5 |
| 27 | US | US10 | Inicio de Trayecto | Como conductor, deseo iniciar el viaje asignado, para comunicar a las familias que el traslado está en marcha. | 3 |
| 28 | US | US11 | Marcación de Abordaje | Como conductor, deseo registrar el abordaje de los estudiantes, para mantener actualizada la asistencia del viaje. | 5 |
| 29 | US | US17 | Rastreo en Tiempo Real | Como padre, deseo consultar la ubicación del vehículo en el mapa, para conocer el avance del traslado de mi hijo. | 8 |
| 30 | US | US18 | Alerta de Proximidad | Como padre, deseo recibir avisos de cercanía del vehículo, para acompañar a mi hijo a la parada a tiempo. | 5 |
| 31 | US | US19 | Confirmación de Llegada | Como padre, deseo recibir la confirmación de entrega de mi hijo, para conocer cuándo llega a su destino. | 3 |
| 32 | US | US14 | Finalización de Viaje | Como conductor, deseo finalizar el viaje, para dejar constancia de que el recorrido ha concluido. | 2 |
| 33 | US | US12 | Reporte de Incidencias | Como conductor, deseo reportar incidencias del recorrido, para que el administrador pueda coordinar una respuesta. | 5 |
| 34 | US | US16 | Navegación Integrada | Como conductor, deseo abrir una herramienta externa de navegación, para recibir indicaciones durante el recorrido. | 3 |
| 36 | US | US7 | Analítica de Flota | Como administrador, deseo consultar indicadores de la flota, para evaluar el rendimiento del servicio. | 8 |
| 37 | US | US21 | Historial de Asistencia | Como padre, deseo revisar la asistencia mensual de mi hijo, para conocer los días en que utilizó el transporte. | 5 |
| 38 | US | US15 | Bitácora de Viajes | Como conductor, deseo consultar mi bitácora, para revisar los viajes que he realizado. | 3 |
| 39 | US | US22 | Perfil del Estudiante | Como padre, deseo mantener actualizada la información médica de mi hijo, para que el conductor conozca las precauciones necesarias. | 5 |
| 40 | US | US13 | Botón de Pánico | Como conductor, deseo activar una alerta SOS, para comunicar una situación de emergencia. | 8 |
| 41 | US | US20 | Acceso a Cámara | Como padre, deseo consultar la cámara interior del vehículo, para observar las condiciones del traslado de mi hijo. | 5 |
| 42 | US | US8 | Gestión de Notificaciones | Como administrador, deseo distribuir avisos generales, para comunicar a las familias los eventos que afectan al servicio. | 5 |
| 43 | US | US9 | Auditoría de Logs | Como administrador, deseo consultar los registros técnicos del sistema, para investigar errores reportados. | 5 |
| 44 | TS | TS4 | Configuración Swagger/OpenAPI | Como desarrollador, deseo disponer de documentación interactiva OpenAPI, para consultar y probar las operaciones REST de KidTrack. | 3 |


**Herramienta y evidencia del Product Backlog**

Se propone utilizar Trello, una de las herramientas permitidas por la guía. Cada historia se registra como una tarjeta con ID, título, descripción, puntos, épica y criterios de aceptación. Las tarjetas se ordenan de arriba hacia abajo según la tabla, sin agrupar el orden principal por épicas. Las etiquetas pueden identificar la épica y el tipo de historia.

![Product Backlog en Trello](./assets/images/Chapter3/ProductBacklogTrello.png)
**URL:**
[Trello](https://trello.com/invite/b/6aa6150f039a9de0cf4575d4/ATTIcf439e2a70fe8889977fa57f906d2f0aF7057E64/kidtrack1)



## Capítulo IV: Product Design

### 4.1. Style Guidelines
#### 4.1.1. General Style Guidelines
El diseño de **KidTrack** se fundamenta en decisiones visuales estratégicas destinadas a proyectar seguridad, confiabilidad y modernidad. El objetivo principal es construir una experiencia de usuario que genere confianza inmediata, tanto en los padres de familia o apoderados que buscan tranquilidad como en los conductores y administradores que necesitan eficiencia en su gestión diaria.
##### Colores

La selección cromática de **KidTrack** responde a una psicología del color aplicada a la seguridad y al entorno escolar, garantizando accesibilidad, contraste y jerarquía visual. Cada tono desempeña una función específica dentro de la interfaz:

![Paleta de Colores KidTrack](./assets/images/Chapter4/Colores.png)

* **Naranja / Anaranjado (`#E07A2B`):** Identidad tipográfica principal ("Kid"). Aporta vitalidad, calidez, energía y una conexión visual amigable con el entorno escolar. Funciona como punto focal de acento en la interfaz.
* **Naranja Rojizo (`#DE4A26`):** Tono de acento secundario (utilizado en detalles gráficos como el indicador del vehículo). Se reserva para alertas, notificaciones destacadas y botones de llamado a la acción (*Call to Action* - CTA).
* **Azul Oscuro Fondo (`#1A1A2E`):** Tono de fondo nocturno y contraste profundo. Se emplea en bloques de encabezados, secciones principales oscuras, pie de página (*footer*) y tarjetas de contraste de alto nivel.
* **Azul Marino (`#1E3A63`):** Identidad tipográfica ("Track") e ícono del timón/brújula. Transmite autoridad, seriedad, seguridad corporativa y estabilidad tecnológica. Se emplea en títulos principales, componentes de navegación y elementos estructurales clave.
* **Verde Éxito (`#22C55E`):** Estado de confirmación e hito completado. Reservado para estados positivos como "Alumno Abordado", "Ruta Finalizada" o eventos exitosos en la bitácora.
* **Blanco (`#FFFFFF`):** Fondo principal, tarjetas elevadas y líneas interiores de contraste. Proporciona espacios limpios, máxima legibilidad y descansos visuales que reducen la fatiga en la navegación.
* **Gris Neutro (`#6B7280`):** Utilizado para el texto de cuerpo, descripciones, bordes sutiles y párrafos sobre fondos claros, ofreciendo excelente legibilidad.

##### Tipografía
 * **Tipografía Principal ("Plus Jakarta Sans"):** Seleccionada para los títulos y encabezados de la plataforma por su estilo geométrico moderno y su capacidad para captar la atención del usuario con un toque tecnológico y accesible. Se utiliza en pesos *Bold* y *Semi-Bold* para asegurar que los encabezados sean visualmente impactantes y de fácil lectura.

![Tipografía Principal - Plus Jakarta Sans](./assets/images/Chapter4/Tipografia1.png)

* **Tipografía Secundaria ("DM Sans"):** Elegida para los textos de cuerpo, descripciones y componentes de navegación debido a su diseño legible, limpio y neutro. Garantiza una experiencia accesible, reduciendo la fatiga visual al leer información detallada sobre funciones, rutas o datos del alumno.

![Tipografía Secundaria - DM Sans](./assets/images/Chapter4/Tipografia2.png)

 * **Jerarquía de Tamaños:** Se utiliza de forma consistente en toda la aplicación para resaltar títulos principales, botones de acción y texto de soporte. Los tamaños superiores en los encabezados guían al usuario rápidamente por los puntos clave, mientras que los tamaños reducidos en los párrafos aseguran la comprensión eficiente de detalles secundarios.
 
##### Branding
La marca de **KidTrack** refleja simplicidad, confianza y profesionalismo. El logotipo y los íconos adoptan un enfoque minimalista con líneas claras que comunican el propósito de seguridad de la plataforma. La identidad integra una propuesta tipográfica sólida acompañada de un isotipo característico que fusiona la forma de un timón/brújula con la silueta de un vehículo escolar, simbolizando protección, dirección y monitoreo constante. Esta propuesta mantiene una apariencia limpia y reconocible tanto en entornos web como móviles.

![Branding y Logotipo KidTrack](./assets/images/Chapter4/Logo.jpg)

##### Espaciado

El diseño de **KidTrack** utiliza una estrategia de espacios en blanco diseñada para transmitir orden y claridad, factores críticos en una herramienta de seguridad y transporte escolar. En lugar de saturar la vista, se emplean márgenes amplios en los laterales de cada sección para que el usuario pueda diferenciar rápidamente entre las vistas y flujos correspondientes a los roles de **Administrador**, **Conductor** y **Apoderado**. El contenido se mantiene estructurado mediante el uso de Flexbox y CSS Grid, lo que evita que la información se disperse y mantiene una jerarquía visual equilibrada que facilita la lectura de las características del servicio. Además, los rellenos (*padding*) en elementos como las tarjetas de planes, alertas y funciones garantizan una distribución adecuada del contenido.

##### Dimensiones para el tono de comunicación y lenguaje aplicado

El tono de voz en **KidTrack** está alineado con la misión de la plataforma: garantizar la seguridad y la tranquilidad en el transporte escolar. Se combina una comunicación clara, directa y altamente profesional con un enfoque empático.

* **Formal pero Empático:** Permite que los padres de familia o apoderados se sientan seguros al interactuar con funciones críticas como las notificaciones de abordaje, el estado del recorrido o el seguimiento disponible según el plan contratado.
* **Eficiente y Sereno:** Refleja puntualidad y orden en la gestión logística, asegurando que los usuarios perciban que el bienestar de los estudiantes es la prioridad absoluta.
* **Consistencia:** Todos los mensajes de estado, etiquetas y textos del sistema mantienen una línea comunicativa uniforme, acelerando la curva de aprendizaje.
* **Navegación Intuitiva:** Menús minimalistas y estructurados por rol (**Administrador**, **Conductor** y **Apoderado**) para optimizar el tiempo de respuesta en entornos dinámicos.
* **Accesibilidad:** Diseñado con etiquetas claras y maquetación *responsive* para garantizar lectura adecuada en ordenadores de escritorio y dispositivos móviles en movimiento.

##### Elementos de diseño

* **Líneas:** Utilizadas de manera sutil para delimitar tarjetas de planes, módulos de roles y centros de alertas.
* **Color:** Aplicado con intencionalidad funcional para transmitir autoridad (Azul Marino), acción/dinamismo (Naranja), alertas (Naranja Rojizo) y confirmaciones (Verde).
* **Tamaño:** Escalar de manera jerárquica para enfocar la atención en el panel principal y desglosar especificaciones secundarias.
* **Textura:** Superficies suaves, limpias y fondos blancos elevados que aportan modernidad y amplitud.
* **Espacio:** Márgenes y rellenos generosos que evitan la saturación cognitiva.
* **Brillo / Contraste (*Value*):** Contrastes calculados entre elementos interactivos y fondos para guiar la interacción de manera intuitiva.
* **Formas:** Geometrías con bordes redondeados en botones, paneles y tarjetas, transmitiendo cercanía, accesibilidad y cuidado escolar.

##### Principios de diseño

* **Contraste:** Garantiza la visibilidad de elementos críticos (botones CTA, estado "Unidad en trayecto") sobre fondos neutros.
* **Repetición:** Uso sistemático de la paleta corporativa y de una iconografía coherente (timones, vehículos, rutas) para reforzar la identidad del sistema.
* **Alineación:** Disposición estructurada en rejillas (Grid/Flexbox) que aporta solidez, profesionalismo y orden.
* **Proximidad:** Agrupación lógica de elementos vinculados (íconos con descripciones, beneficios por rol) para facilitar la lectura rápida.

#### 4.1.2. Web Style Guidelines

El diseño web de **KidTrack** está optimizado para proporcionar una experiencia de usuario fluida y profesional. La estructura flexible organiza el contenido con claridad, empleando espacios en blanco estratégicos para evitar la saturación visual y priorizar la información crítica de seguridad y operación (como el estado del trayecto, paradas, abordaje e incidencias dentro del alcance base del MVP, reservando el rastreo GPS continuo para planes superiores). Las tarjetas de planes y las secciones vinculadas a los roles de **Administrador**, **Conductor** y **Apoderado** mantienen proporciones equilibradas para guiar la lectura de forma jerárquica.

En términos de interactividad, los botones de acción (*CTA*) destacan por el uso de colores contrastantes y estados visuales explícitos (*hover*, *focus* y *active*) que ofrecen retroalimentación inmediata. La navegación se apoya en transiciones suaves y una barra superior persistente (*Sticky Navigation*) que mantiene siempre accesible el selector de idiomas mediante el sistema de internacionalización (*i18n*).

![Web Style Guidelines 1](./assets/images/Chapter4/Guidelines1.png)
![Web Style Guidelines 2](./assets/images/Chapter4/Guidelines2.png)
![Web Style Guidelines 3](./assets/images/Chapter4/Guidelines3.png)

---
### 4.2. Information Architecture
#### 4.2.1. Organization Systems
---
* **Organización Jerárquica:** Se prioriza la información de mayor valor operativo, como el estado del trayecto, las alertas de incidencias y los estados de abordaje dentro del alcance base del MVP (ampliándose con monitoreo GPS en tiempo real en planes superiores), relegando detalles secundarios del perfil a niveles inferiores.
* **Organización Secuencial (Paso a paso):** Aplicada en flujos estructurados. En la *Landing Page*, se aprecia en la sección *"¿Cómo funciona?"*; en la *Aplicación Web*, guía el registro progresivo de paradas y asistencia por parte del conductor.
* **Organización Cronológica:** Empleada en la bitácora e historial de viajes, permitiendo a los padres de familia o apoderados revisar asistencias, entregas y horarios ordenados temporalmente.
* **Organización por Audiencia:** Segmentación clara de interfaces según los roles del sistema: **Administrador** (gestión de usuarios, rutas, vehículos, estudiantes y planes), **Conductor** (operación diaria de rutas y registro de asistencia/incidencias) y **Apoderado** (consulta del estado del trayecto, paradas y recepción de notificaciones).

---

#### 4.2.2. Labeling Systems

El sistema de etiquetado de **KidTrack** ha sido desarrollado bajo un criterio de funcionalidad operativa, buscando que cada término actúe como una señal clara que reduzca el esfuerzo cognitivo de los usuarios. Se han seleccionado etiquetas descriptivas que permiten una navegación intuitiva tanto en el proceso de descubrimiento (*Landing Page*) como en el uso crítico de la aplicación (*Web Application*), diferenciando las funciones del alcance base (MVP) frente a las de planes superiores.

##### Landing Page

* **Funciones:** Agrupa las capacidades y herramientas de la plataforma según el alcance de cada plan.
* **Roles:** Define los accesos y beneficios específicos para **Administrador**, **Conductor** y **Apoderado**.
* **Planes:** Estructura la oferta comercial (*Básico*, *Intermedio* y *Completo*) según la escala de la flota y el nivel de funcionalidades.
* **¿Cómo funciona?:** Guía explicativa sobre la adopción y operación del servicio.
* **Comenzar:** Llamado a la acción principal para el registro o contacto.

##### Aplicación Web – Conductores

* **Mis Rutas:** Gestión de trayectos diarios asignados.
* **Lista de Alumnos:** Relación de estudiantes organizados por paradas.
* **Estado de Abordaje:** Etiquetas de registro rápido (*"Abordado"*, *"Ausente"*, *"Entregado"*, *"Pendiente"*).
* **Iniciar Ruta:** Botón de alta visibilidad que habilita la ejecución y seguimiento del trayecto (con rastreo GPS continuo en el plan *Completo*).
* **Reportar Incidencia:** Acceso directo para registrar eventos imprevistos (tráfico, desviaciones, averías o novedades).

##### Aplicación Web – Padres de Familia

* **Estado del Trayecto / Monitoreo:** Centro de consulta del avance del viaje y paradas (con mapa en tiempo real disponible en el plan *Completo*).
* **Historial de Viajes:** Registro cronológico de horas de recogida, abordaje y entrega.
* **Alertas:** Notificaciones de eventos del recorrido y confirmaciones de abordaje o entrega.
* **Datos de la Unidad:** Información transparente sobre el vehículo y el conductor asignado.

---


#### 4.2.3. SEO Tags and Meta Tags

1. Landing Page

**Charset**


<!-- Codificación de Caracteres -->
<meta charset="UTF-8" />

Esta línea establece la codificación universal de caracteres. Su función es garantizar que el navegador interprete correctamente los textos del sistema i18n, asegurando que tildes, la letra "ñ" y símbolos especiales se visualicen sin errores en español e inglés, evitando una mala experiencia de lectura.

**Viewport (Responsive)**
<!-- Ventana Gráfica Responsiva -->
<meta name="viewport" content="width=device-width, initial-scale=1.0" />

Controla el escalado de la página en diferentes dispositivos. Su función es hacer que la landing sea responsiva, ajustando el ancho del contenido al tamaño de la pantalla. Esto es vital para que los padres de familia visualicen la información de manera legible desde sus smartphones.

**Title (SEO)**
<!-- Título SEO Principal -->
<title>KidTrack — Transporte Escolar Seguro</title>

Define el título que aparece en la pestaña del navegador y en los resultados de búsqueda. Su función es proporcionar una identificación inmediata de la marca y su propósito principal, siendo un factor crítico para el posicionamiento orgánico.

**Meta Description (SEO)**
<!-- Meta Descripción -->
<meta name="description" content="Plataforma integral para el monitoreo en tiempo real, control de asistencia y comunicación segura entre conductores y padres de familia." />

Provee un resumen conciso del contenido del sitio. Su función es aparecer como el fragmento de texto (snippet) en Google, atrayendo a los usuarios al explicar claramente cómo KidTrack resuelve la inseguridad en el transporte escolar.

**Meta Keywords (SEO)**
<!-- Palabras Clave -->
<meta name="keywords" content="transporte escolar, monitoreo GPS, seguridad escolar, KidTrack, logística escolar, app bilingüe" />

Especifica palabras clave relevantes para la temática de la página. Su función es ayudar a los algoritmos de indexación a clasificar el sitio dentro del nicho de tecnología de transporte y seguridad educativa.

**Meta Author**
<!-- Autoría y Propiedad Intelectual -->
<meta name="author" content="KidTrack Team" />
<meta name="copyright" content="KidTrack 2026" />

Identifica formalmente a los creadores de la plataforma. Su función es atribuir la autoría del proyecto al equipo de KidTrack, vinculando el desarrollo técnico con el startup responsable.

**Meta Copyright**

`<meta name="copyright" content="KidTrack 2026">`

Esta línea establece legalmente la propiedad intelectual de la página. Su función es indicar la titularidad de los derechos de autor y el año de vigencia, protegiendo el contenido y diseño del sitio.

**Meta Robots**
<!-- Indexación para Buscadores -->
<meta name="robots" content="index, follow" />

Instruye a los motores de búsqueda sobre cómo tratar el sitio. Su función es permitir que los "robots" incluyan la página en sus índices y sigan los enlaces internos, lo cual es fundamental para el crecimiento del tráfico hacia la plataforma.

**Meta Language**
<!-- Idioma Principal del Documento -->
<html lang="es">

Declara el idioma principal de la estructura del sitio. Su función es informar a los navegadores y buscadores que el texto base está en español, mejorando la segmentación del público objetivo.

#### 4.2.4. Searching Systems

En esta sección se describen los mecanismos de asistencia y recuperación de información diseñados para **KidTrack**. El objetivo primordial es evitar la desorientación del usuario ante el flujo constante de datos logísticos, garantizando que la información sobre rutas, paradas y alumnos sea accesible de manera inmediata dentro del alcance base del MVP y de las capacidades de planes superiores.

##### Vista del Conductor / Dueño de Unidad

* **Barra de búsqueda operativa:** Disponible en *"Mis Rutas"* y *"Lista de Alumnos"*.
  * **Autocompletado inteligente:** Sugiere nombres de estudiantes o paradas al escribir.
  * **Búsqueda por secuencia o proximidad:** Ordena paradas según la secuencia de la ruta (y por ubicación GPS en planes superiores con seguimiento en tiempo real).
  * **Mensajes contextuales:** Asistencia paso a paso ante búsquedas sin resultados.
* **Filtros Disponibles:** Por nombre del alumno, estado de asistencia (*Abordado*, *Pendiente*, *Ausente*, *Entregado*), punto de parada y turno (*Mañana* / *Tarde*).
* **Visualización de Resultados:** Tarjetas con datos del alumno, grado/grupo, indicadores cromáticos de estado y botones de acción rápida (*Marcar Asistencia*, *Contactar Apoderado*, *Reportar Incidencia*).

##### Vista del Padre de Familia

* **Medios de Ayuda:**
  * **Buscador de historial:** Localización de eventos específicos en la bitácora.
  * **Calendario interactivo:** Selección de fechas específicas de consulta.
  * **Buscador de unidad:** Consulta rápida por placa o datos del conductor.
* **Filtros Disponibles:** Por fecha, tipo de evento (*Abordaje*, *Entrega*, *Incidencia*) y estado del viaje (*Completado*, *En curso*, *Cancelado*).
* **Visualización de Resultados:** *Timeline* cronológico con marcas horarias, vista del estado del trayecto y paradas (con mapa en tiempo real en planes superiores) e indicadores cromáticos de estado (Verde: *Completado / Abordado*, Naranja: *Retraso / Pendiente*, Naranja Rojizo: *Inasistencia / Incidencia*).

---

#### 4.2.5. Navigation Systems

La navegación en la **Landing Page** utiliza un desplazamiento vertical fluido (*Smooth Scroll*) acompañado de una barra superior fija (*Sticky Navigation*) con selector bilingüe (*i18n*).

Dentro de la **Aplicación Web**, la estructura se basa en un menú lateral fijo (*Sidebar*) que brinda acceso directo a las secciones clave según el perfil (*Estado del Trayecto / Monitoreo*, *Mis Rutas / Lista de Alumnos*, *Historial*, *Alertas* y *Configuración*). El diseño adapta dinámicamente sus controles a los roles operativos del sistema (**Administrador**, **Conductor** y **Apoderado**), empleando pestañas (*tabs*) y accesos directos para ejecutar acciones operativas (como el *checklist* de abordaje o el reporte de incidencias en el MVP) sin perder el contexto de la ruta o trayecto activo.

### 4.3. Landing Page UI Design

#### 4.3.1. Landing Page Wireframe

A continuación, se presentan los wireframes de las principales secciones de la landing page. Cada imagen ilustra el diseño propuesto para las diferentes funcionalidades, flujos de navegación y elementos de interacción de la plataforma.
 
**Principios Aplicados**
 
- **Jerarquía visual clara:** Los contenidos se ordenan priorizando la información de confianza en el Hero Section (Seguridad y Gestión). Se guía al usuario progresivamente a través de las estadísticas de impacto, los beneficios específicos para padres y conductores, la tabla comparativa de planes y, finalmente, el tutorial operativo.
- **Consistencia visual:** Se mantuvieron patrones uniformes utilizando la tipografía Plus Jakarta Sans para títulos impactantes y DM Sans para la legibilidad del cuerpo. Se aplicó la paleta institucional (azul marino para seguridad y ámbar para alertas) de manera coherente en todos los componentes.
- **Contraste y accesibilidad:** Se garantizó un contraste elevado entre el texto y los fondos para facilitar la lectura en condiciones de luz exterior (común para conductores y padres en ruta). Los botones de acción cuentan con estados visuales claros para confirmar la interacción del usuario.
- **Optimización para dispositivos móviles:** Los wireframes y el diseño final contemplan una navegación móvil dedicada. Se implementó un menú lateral (sidebar) activado por un botón hamburguesa para ahorrar espacio, se ajustaron las cuadrículas (grids) a una sola columna para evitar el desplazamiento horizontal y se optimizaron las áreas de contacto en botones para una interacción táctil precisa.
- **Diseño inclusivo:** La estructura es totalmente compatible con el sistema i18n, permitiendo que el diseño se adapte dinámicamente al largo de las palabras en español e inglés. Además, se aseguró que la navegación sea lógica y accesible mediante teclado y lectores de pantalla, facilitando el uso para cualquier tipo de usuario.

##### Versión Desktop Web Browser:
 
En esta primera sección se presenta la pantalla Home de la landing page, donde se observa el encabezado principal con la propuesta de valor y el acceso al sistema de internacionalización (i18n). Se aprecia un botón call-to-action principal diseñado para captar el interés de los padres de familia y conductores independientes.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-LP1.png" alt="Home KidTrack" width="900px">

A continuación, se muestra la Sección de Características, donde se detallan los pilares y eficiencia que sustentan la plataforma KidTrack, utilizando iconos y textos breves para una lectura rápida.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-LP2.png" alt="Características KidTrack" width="900px">

Se presenta la sección de Funcionalidades, la cual profundiza en las capacidades tecnológicas del sistema, como el monitoreo en tiempo real y las notificaciones automáticas.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-LP3.png" alt="Funcionalidades" width="900px">

El siguiente frame corresponde a los Roles del Sistema, donde se segmentan los beneficios específicos para cada usuario objetivo: los padres de familia, enfocados en la tranquilidad y el seguimiento, y los conductores, enfocados en la gestión operativa de la ruta.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-LP4.png" alt="Roles KidTrack" width="900px">

Se presenta la sección de Planes, donde se muestra la estructura de precios y niveles de servicio, diseñada de forma escaneable para facilitar la toma de decisiones.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-LP5.png" alt="Planes KidTrack" width="900px">

A continuación, se detalla el flujo de uso del sistema en la sección "¿Cómo funciona?". Este tutorial visual guía al nuevo usuario a través de los pasos necesarios para implementar la plataforma con éxito.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-LP6.png" alt="Tutorial KidTrack" width="900px">

Finalmente, se presenta la sección de Footer, la cual incluye el cierre de la página con los créditos correspondientes al equipo de desarrollo de StackForge.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-LP7.png" alt="Footer KidTrack" width="900px">

#### Versión Mobile Web Browser
 
A continuación, se presenta la adaptación responsiva de KidTrack para dispositivos móviles. En estas vistas se observa la reorganización de los elementos en una estructura vertical y el uso de componentes optimizados para la interacción táctil.
 
Pantalla Home y Menú Lateral (Sidebar):
Se muestra la adaptación del Hero Section y el funcionamiento del menú hamburguesa, el cual despliega una barra lateral para facilitar la navegación en pantallas pequeñas sin obstruir el contenido.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-mobile-1.png" alt="Home Mobile" width="700px">

Secciones de Características y Funcionalidades en Móvil:
Los pilares de seguridad y las capacidades tecnológicas del sistema se reorganizan en una sola columna. Esto permite que los iconos y textos descriptivos mantengan un tamaño adecuado para la lectura táctil, evitando que el usuario deba realizar zoom para comprender las funciones de monitoreo y alertas.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-mobile-2.png" alt="Características y Funcionalidades Mobile" width="800px">

Sección de Roles del Sistema en Móvil:
Se adapta la segmentación de beneficios para padres y conductores mediante un flujo vertical. Cada rol se presenta de forma independiente para asegurar que el impacto visual de los beneficios específicos no se pierda en pantallas de dimensiones reducidas.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-mobile-3.png" alt="Roles Mobile" width="700px">

Planes, Tutorial y Footer Móvil:
La tabla de precios se transforma en tarjetas individuales desplazables de arriba hacia abajo, seguida del flujo paso a paso del tutorial. El cierre de página se optimiza para mostrar los créditos de StackForge de manera compacta al final del recorrido del usuario.
 
<img src="assets/images/Chapter4/Landing/Wireframes/wireframe-mobile-4.png" alt="Planes y Footer Mobile" width="1000px">

#### 4.3.2. Landing Page Mock-up

A continuación, se presentan los mock-ups de las principales secciones de la landing page. Cada imagen ilustra el diseño propuesto para las diferentes funcionalidades, flujos de navegación y elementos de interacción de la plataforma.
 
En esta primera sección se presenta la pantalla Home de la landing page, donde se observa el encabezado principal con la propuesta de valor y el acceso al sistema de internacionalización (i18n). Se aprecia un botón call-to-action principal diseñado para captar el interés de los padres de familia y conductores independientes.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-LP1.png" alt="Home KidTrack" width="900px">

A continuación, se muestra la Sección de Características, donde se detallan los pilares y eficiencia que sustentan la plataforma KidTrack, utilizando iconos y textos breves para una lectura rápida.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-LP2.png" alt="Características KidTrack" width="900px">

Se presenta la sección de Funcionalidades, la cual profundiza en las capacidades tecnológicas del sistema, como el monitoreo en tiempo real y las notificaciones automáticas.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-LP3.png" alt="Funcionalidades" width="900px">

El siguiente frame corresponde a los Roles del Sistema, donde se segmentan los beneficios específicos para cada usuario objetivo: los padres de familia, enfocados en la tranquilidad y el seguimiento, y los conductores, enfocados en la gestión operativa de la ruta.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-LP4.png" alt="Roles KidTrack" width="900px">

Se presenta la sección de Planes, donde se muestra la estructura de precios y niveles de servicio, diseñada de forma escaneable para facilitar la toma de decisiones comerciales.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-LP5.png" alt="Planes KidTrack" width="900px">

A continuación, se detalla el flujo de uso del sistema en la sección "¿Cómo funciona?". Este tutorial visual guía al nuevo usuario a través de los pasos necesarios para implementar la plataforma con éxito.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-LP6.png" alt="Tutorial KidTrack" width="900px">

Finalmente, se presenta la sección de Footer, la cual incluye el cierre de la página con los créditos correspondientes al equipo de desarrollo de StackForge.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-LP7.png" alt="Footer KidTrack" width="900px">

#### Versión Mobile Web Browser
 
A continuación, se presentan los mock-ups de la versión móvil de la aplicación. Cada imagen muestra la adaptación responsiva de las principales funcionalidades y secciones diseñadas para ofrecer una experiencia de usuario optimizada en dispositivos móviles.
 
Pantalla Home y Menú Lateral (Sidebar):
Se muestra la adaptación del Hero Section y el funcionamiento del menú hamburguesa, el cual despliega una barra lateral para facilitar la navegación en pantallas pequeñas sin obstruir el contenido.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-mobile-1.png" alt="Home Mobile" width="700px">

Secciones de Características y Funcionalidades en Móvil:
Los pilares de seguridad y las capacidades tecnológicas del sistema se reorganizan en una sola columna. Esto permite que los iconos y textos descriptivos mantengan un tamaño adecuado para la lectura táctil, evitando que el usuario deba realizar zoom para comprender las funciones de monitoreo y alertas.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-mobile-2.png" alt="Características y Funcionalidades Mobile" width="800px">

Sección de Roles del Sistema en Móvil:
Se adapta la segmentación de beneficios para padres y conductores mediante un flujo vertical. Cada rol se presenta de forma independiente para asegurar que el impacto visual de los beneficios específicos no se pierda en pantallas de dimensiones reducidas.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-mobile-3.png" alt="Roles Mobile" width="700px">

Planes, Tutorial y Footer Móvil:
La tabla de precios se transforma en tarjetas individuales desplazables de arriba hacia abajo, seguida del flujo paso a paso del tutorial. El cierre de página se optimiza para mostrar los botones de contacto y los créditos de StackForge de manera compacta y accesible al final del recorrido del usuario.
 
<img src="assets/images/Chapter4/Landing/Mock-ups/mockup-mobile-4.png" alt="Planes y Footer Mobile" width="1000px">

### 4.4. Web Applications UX/UI Design

### 4.4.1. Web Applications Wireframes

A continuación se muestran los wireframes que conforman la estructura visual de la aplicación web de KidTrack, pensada para reunir en un solo lugar la administración de la seguridad y la logística del transporte escolar.

#### Principios aplicados

- Jerarquía funcional clara: el recorrido de navegación pone primero las acciones más sensibles para la seguridad, por ejemplo entrar al mapa de seguimiento en vivo o activar las alertas de pánico.

- Consistencia y patrones de diseño: los formularios y las tablas de datos comparten el mismo lenguaje visual en toda la aplicación, de modo que cualquier usuario tarde poco en aprender a usarla.

- Accesibilidad en interfaces: se usaron contrastes altos y tipografía legible (Plus Jakarta Sans) para que la aplicación se pueda usar cómodamente tanto en celular como en computadora.

- Diseño adaptativo: al ser responsivo, el diseño funciona igual de bien en una estación de monitoreo de escritorio que en la tablet que usa el conductor durante la ruta.

#### Versión Desktop Wireframes - Acceso y Configuración (Universal)

##### Autenticación y Acceso

Registro de Cuenta
Pantalla de registro única en la que la persona elige su rol (Padre, Conductor o Administrador) y llena sus datos básicos. Es el primer paso para que cualquier tipo de usuario empiece a usar la plataforma.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/universalregister.png" width="900px" alt="register">

Inicio de Sesión (Login) Pantalla de acceso donde se ingresan las credenciales. Una vez validado el rol, el sistema envía automáticamente al usuario a su panel correspondiente.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/universallogin.png" width="900px" alt="login">

Cambio de Contraseña Flujo de seguridad para recuperar el acceso: primero se verifica la identidad con un código y solo después se habilita el cambio de credenciales, para asegurar que sea el dueño de la cuenta quien lo haga.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/password-change1.png" width="900px" alt="password-change">
<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/password-change2.png" width="900px" alt="password-change">
<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/password-change3.png" width="900px" alt="password-change">

#### Versión Desktop Wireframes - Administradores

##### Configuración y Gestión Administrativa

Panel de Inicio y Navegación

Panel principal que reúne todos los módulos del sistema en una barra lateral, para moverse rápido entre rutas, alumnos y reportes.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/home-dashboard.png" width="900px" alt="home-dashboard">

Asignación de Roles

Sección solo para el administrador, donde se configuran los permisos de cada usuario registrado para proteger la integridad de la información.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/role-assignment.png" width="900px" alt="role-assignment">

##### Gestión Comercial y Planes

Contratación de Planes

Pantalla comercial donde el dueño de la flota o la institución elige y contrata el plan que mejor se ajusta a su número de buses y alumnos.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/hire-plan.png" width="900px" alt="hire-plan">
<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/hire-plan2.png" width="900px" alt="hire-plan">

Consulta de Precios y Tarifas

Vista informativa con el detalle de costos y tarifas vigentes para operar el servicio de transporte escolar.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/pricing-query.png" width="900px" alt="pricing-query">

##### Gestión de Logística y Alumnos

Alta y Gestión de Alumnos

Vista conectada a la API desde donde se ve el listado completo de estudiantes, se registran nuevos alumnos y se actualiza la información de los ya existentes.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/student-management.png" width="900px" alt="student-management">
<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/student-management2.png" width="900px" alt="student-management">

Registro de Conductores

Formulario para crear el perfil de un conductor, guardando sus datos personales, su licencia y un contacto de emergencia.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/driver-registration1.png" width="900px" alt="driver-registration">
<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/driver-registration2.png" width="900px" alt="driver-registration">

Registro de Padres

Formulario para registrar al padre de familia, con sus datos personales y el estudiante del que es apoderado.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/parent-registration.png" width="900px" alt="driver-registration">

Creación y Edición de Rutas

Herramienta con la que el administrador diseña el recorrido: traza la ruta, ubica las paradas y calcula los tiempos estimados de viaje.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/route-creation.png" width="900px" alt="route-creation">

#### Versión Desktop Wireframes - Conductores

##### Operación de Viaje

Inicio de Trayecto

Pantalla desde la que el conductor confirma que va a empezar el recorrido; al presionar "Iniciar Viaje" se activa el rastreo GPS que verán los padres.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/start-trip1.png" width="900px" alt="start-trip">
<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/start-trip2.png" width="900px" alt="start-trip">

Marcación de Abordaje

Listado interactivo de alumnos organizado por parada, donde el conductor marca con un toque quién subió al bus y el estado de asistencia se actualiza al instante.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/boarding-check.png" width="900px" alt="boarding-check">

Finalización de Ruta

Pantalla de cierre en la que el conductor da por terminado el viaje, confirmando que cada alumno bajó en su destino.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/route-end.png" width="900px" alt="route-end">

Bitácora de Viajes Histórica

Resumen diario de los viajes hechos, con las horas de inicio y fin y las incidencias registradas en cada turno.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/trip-log.png" width="900px" alt="trip-log">

##### Seguridad y Alertas

Reporte de Incidencias en Ruta

M�dulo para avisar de imprevistos —tráfico, accidentes, fallas mecánicas— que dispara una alerta automática hacia la central y hacia los padres.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/incident-report.png" width="900px" alt="incident-report">

Botón de Pánico

Botón de emergencia de un solo clic que manda de inmediato una alerta a los administradores junto con la ubicación exacta del vehículo.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/panic-button.png" width="900px" alt="panic-button">

#### Versión Desktop Wireframes - Padres de Familia

##### Monitoreo y Supervisión

Rastreo en Tiempo Real

Mapa interactivo donde el padre sigue el recorrido del bus y ve cuánto falta para que llegue a su parada.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/real-time-tracking.png" width="900px" alt="real-time-tracking">

Acceso a Cámara Interna

Función de video en vivo del interior del vehículo, pensada como una capa extra de tranquilidad sobre la seguridad del niño.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/camera-access.png" width="900px" alt="camera-access">

Alerta de Proximidad

Aviso visual que se activa cuando el bus se acerca al hogar (por ejemplo, a 500 metros), como señal de que ya es hora de salir hacia la parada.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/proximity-alert.png" width="900px" alt="proximity-alert">

Confirmación de Llegada

Notificación automática que le llega al padre cuando el vehículo llega bien al colegio o al destino final.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/arrival-confirmation.png" width="900px" alt="arrival-confirmation">

Historial de Asistencia

Calendario donde el padre revisa los días de asistencia, la hora de abordaje y las incidencias de viajes anteriores.

<img src="assets/images/Chapter4/WebApp/Wireframes/Desktop/attendance-history.png" width="900px" alt="attendance-history">

#### Versión Mobile Wireframes - Acceso y Configuración (Universal)

##### Autenticación y Acceso

Registro de Cuenta
Pantalla de registro única en la que la persona elige su rol (Padre, Conductor o Administrador) y llena sus datos básicos. Es el primer paso para que cualquier tipo de usuario empiece a usar la plataforma.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/universalregister.png" width="400px" alt="register">

Inicio de Sesión (Login) Pantalla de acceso donde se ingresan las credenciales. Una vez validado el rol, el sistema envía automáticamente al usuario a su panel correspondiente.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/universallogin.png" width="400px" alt="login">

Cambio de Contraseña Flujo de seguridad para recuperar el acceso: primero se verifica la identidad con un código y solo después se habilita el cambio de credenciales, para asegurar que sea el dueño de la cuenta quien lo haga.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/password-change.png" width="900px" alt="password-change">

#### Versión Mobile Wireframes - Administradores

##### Configuración y Gestión Administrativa

Panel de Inicio y Navegación

Panel principal que reúne todos los módulos del sistema en una barra lateral, para moverse rápido entre rutas, alumnos y reportes.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/home-dashboard.png" width="600px" alt="home-dashboard">

Asignación de Roles

Sección solo para el administrador, donde se configuran los permisos de cada usuario registrado para proteger la integridad de la información.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/role-assignment.png" width="400px" alt="role-assignment">

##### Gestión Comercial y Planes

Contratación de Planes

Pantalla comercial donde el dueño de la flota o la institución elige y contrata el plan que mejor se ajusta a su número de buses y alumnos.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/hire-plan.png" width="900px" alt="hire-plan">

Consulta de Precios y Tarifas

Vista informativa con el detalle de costos y tarifas vigentes para operar el servicio de transporte escolar.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/pricing-query.png" width="900px" alt="pricing-query">

##### Gestión de Logística y Alumnos

Alta y Gestión de Alumnos

Vista conectada a la API desde donde se ve el listado completo de estudiantes, se registran nuevos alumnos y se actualiza la información de los ya existentes.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/student-managament.png" width="900px" alt="student-management">

Registro de Conductores

Formulario para crear el perfil de un conductor, guardando sus datos personales, su licencia y un contacto de emergencia.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/driver-registration.png" width="900px" alt="driver-registration">

Registro de Padres

Formulario para registrar al padre de familia, con sus datos personales y el estudiante del que es apoderado.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/parent-registration.png" width="400px" alt="driver-registration">

Creación y Edición de Rutas

Herramienta con la que el administrador diseña el recorrido: traza la ruta, ubica las paradas y calcula los tiempos estimados de viaje.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/route-creation.png" width="400px" alt="route-creation">

#### Versión Mobile Wireframes - Conductores

##### Operación de Viaje

Inicio de Trayecto

Pantalla desde la que el conductor confirma que va a empezar el recorrido; al presionar "Iniciar Viaje" se activa el rastreo GPS que verán los padres.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/trip-start.png" width="900px" alt="start-trip">

Marcación de Abordaje

Listado interactivo de alumnos organizado por parada, donde el conductor marca con un toque quién subió al bus y el estado de asistencia se actualiza al instante.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/boarding-check.png" width="400px" alt="boarding-check">

Finalización de Ruta

Pantalla de cierre en la que el conductor da por terminado el viaje, confirmando que cada alumno bajó en su destino.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/route-end.png" width="400px" alt="route-end">

Bitácora de Viajes Histórica

Resumen diario de los viajes hechos, con las horas de inicio y fin y las incidencias registradas en cada turno.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/trip-log.png" width="400px" alt="trip-log">

##### Seguridad y Alertas

Reporte de Incidencias en Ruta

M�dulo para avisar de imprevistos —tráfico, accidentes, fallas mecánicas— que dispara una alerta automática hacia la central y hacia los padres.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/incident-report.png" width="400px" alt="incident-report">

Botón de Pánico

Botón de emergencia de un solo clic que manda de inmediato una alerta a los administradores junto con la ubicación exacta del vehículo.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/panic-button.png" width="400px" alt="panic-button">

#### Versión Mobile Wireframes - Padres de Familia

##### Monitoreo y Supervisión

Rastreo en Tiempo Real

Mapa interactivo donde el padre sigue el recorrido del bus y ve cuánto falta para que llegue a su parada.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/real-time-tracking.png" width="400px" alt="real-time-tracking">

Acceso a Cámara Interna

Función de video en vivo del interior del vehículo, pensada como una capa extra de tranquilidad sobre la seguridad del niño.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/camera-access.png" width="400px" alt="camera-access">

Alerta de Proximidad

Aviso visual que se activa cuando el bus se acerca al hogar (por ejemplo, a 500 metros), como señal de que ya es hora de salir hacia la parada.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/proximity-alert.png" width="400px" alt="proximity-alert">

Confirmación de Llegada

Notificación automática que le llega al padre cuando el vehículo llega bien al colegio o al destino final.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/arrival-confirmation.png" width="400px" alt="arrival-confirmation">

Historial de Asistencia

Calendario donde el padre revisa los días de asistencia, la hora de abordaje y las incidencias de viajes anteriores.

<img src="assets/images/Chapter4/WebApp/Wireframes/Mobile/attendance-history.png" width="400px" alt="attendance-history">

#### 4.4.2. Web Applications Wireflow Diagrams

#### Task Flow 1: Administrar cuenta

Objetivo del usuario: Que el usuario pueda mantener al día los datos de su cuenta y su suscripción, para no perder el acceso ni los beneficios de la plataforma.

#### Pasos del Task Flow:

1. Entrar a "Registrar usuario" y crear una cuenta nueva.

2. Guardar los datos que acaba de llenar.

3. Entrar a la aplicación con esa cuenta desde "Ingresar con usuario".

4. Si no logra entrar, ir a la sección "Cambio de Contraseña".

5. Definir la nueva contraseña.

6. Volver a entrar con la cuenta y la nueva contraseña.

7. El sistema lo lleva a "Inicio" y despliega el menú lateral.

##### User Goal 1: Como suscriptor, quiero entrar a mi cuenta en la aplicación.

![UserGoal1](<assets/images/Chapter4/WebApp/UserGoals/User Goal 1.png>)

##### User Goal 2: Como suscriptor, quiero cambiar mi contraseña para que mi cuenta se mantenga segura.

![UserGoal2_1](<assets/images/Chapter4/WebApp/UserGoals/User Goal 2_1.png>)

![UserGoal2_2](<assets/images/Chapter4/WebApp/UserGoals/User Goal 2_2.png>)

#### Task Flow 2: Setup Logístico y Financiero del Servicio

Objetivo: Dejar lista la parte operativa y los niveles de acceso necesarios para administrar la unidad.

#### Pasos del Task Flow:

1. Elegir y confirmar la "Contratación del Plan" según el tamaño de su flota.

2. Entrar a "Asignación de Roles" para darle permisos de edición al equipo.

3. Cargar los datos del personal operativo en "Registro de Conductor".

4. Trazar los puntos de parada y los tiempos en "Creación de Rutas".

5. El sistema arma el balance de costos, visible en "Consulta de Precios".

##### User Goal 3: Como administrador, quiero dar de alta nuevos conductores y armarles sus rutas.

![UserGoal3_1](<assets/images/Chapter4/WebApp/UserGoals/User Goal 3_1.png>)
![UserGoal3_2](<assets/images/Chapter4/WebApp/UserGoals/User Goal 3_2.png>)

##### User Goal 4: Como administrador, quiero tener los roles y las rutas organizados en un solo lugar.

![UserGoal4](<assets/images/Chapter4/WebApp/UserGoals/User Goal 4.png>)

##### User Goal 5: Como administrador, quiero acceder a más funciones de la aplicación cambiándome a un plan superior.

![UserGoal5](<assets/images/Chapter4/WebApp/UserGoals/User Goal 5.png>)

#### A. Segmento: Conductores

#### Task Flow 3: Gestión de Abordaje y Control de Alumnos

Objetivo: Dejar registrado el inicio de la ruta y confirmar, con sincronización en la nube, que cada estudiante subió a la unidad.

#### Pasos del Task Flow:

1. El conductor entra al sistema y elige la ruta que tiene asignada desde su panel principal.

2. Presiona "Iniciar Trayecto", lo que activa la transmisión de sus coordenadas GPS.

3. El sistema hace una petición GET a la API para traer la lista de alumnos de esa ruta.

4. En cada parada, ubica al estudiante en la lista y toca "Marcación de Abordaje".

5. El sistema guarda la hora exacta (timestamp) y cambia el estado del pasajero a "En ruta".

6. Al llegar al colegio, el conductor toca "Finalización de Ruta".

##### User Goal 6: Como conductor, quiero saber en todo momento qué alumnos van en la ruta.

![UserGoal6_1](<assets/images/Chapter4/WebApp/UserGoals/User Goal 6_1.png>)

![UserGoal6_2](<assets/images/Chapter4/WebApp/UserGoals/User Goal 6_2.png>)

##### User Goal 7: Como conductor, quiero que mi servicio se vea más profesional y confiable.

![UserGoal7_1](<assets/images/Chapter4/WebApp/UserGoals/User Goal 7_1.png>)

![UserGoal7_2](<assets/images/Chapter4/WebApp/UserGoals/User Goal 7_2.png>)

### Task Flow 4: Seguridad Crítica e Incidencias en Ruta

Objetivo: Avisar sobre imprevistos en la ruta y activar de inmediato los protocolos de auxilio cuando hay una situación de riesgo.

### Pasos del Task Flow:

1. Mientras conduce, el conductor detecta un obstáculo o una emergencia.

2. Entra al módulo de seguridad del Dashboard.

3. Elige una categoría predefinida en "Reporte de Incidencias" para avisar de un retraso.

4. Si el peligro es inminente, mantiene presionado el "Botón de Pánico" por 2 segundos.

5. El sistema lanza una alerta roja al área de emergencias y notifica a los padres y al administrador.

6. Una vez resuelto, el conductor revisa lo ocurrido en su "Bitácora de Viajes".

##### User Goal 8: Como conductor, quiero poder avisar de una incidencia o del avance de la ruta mientras viajo.

![UserGoal8](<assets/images/Chapter4/WebApp/UserGoals/User Goal 8.png>)

##### User Goal 9: Como conductor, quiero contar con una forma inmediata de avisar una emergencia.

![UserGoal9](<assets/images/Chapter4/WebApp/UserGoals/User Goal 9.png>)

### B. Segmento: Padres de Familia

### Task Flow 5: Monitoreo Parental y Supervisión Visual

Objetivo: Que el padre pueda ver dónde está el vehículo escolar y cómo va todo dentro de él durante el trayecto.

### Pasos del Task Flow:

1. El padre inicia sesión y entra al seguimiento del bus de su hijo.

2. El sistema muestra el mapa con la "Ubicación en Tiempo Real" del vehículo.

3. El usuario activa el switch de "Acceso a la Cámara" para abrir la transmisión de video.

4. El sistema valida los permisos y despliega el video en vivo.

5. Cuando el bus entra al radio de 500 m, el sistema muestra la "Alerta de Proximidad".

#### User Goal 10: Como padre de familia, quiero conocer en tiempo real la ubicación y la situación del vehículo.

![UserGoal10](<assets/images/Chapter4/WebApp/UserGoals/User Goal 10.png>)

#### User Goal 11: Como padre de familia, quiero que me lleguen las notificaciones sin tener que estar preguntando.

![UserGoa11](<assets/images/Chapter4/WebApp/UserGoals/User Goal 11.png>)

### Task Flow 6: Auditoría de Asistencia y Verificación de Entrega

Objetivo: Comprobar que el servicio se cumplió y poder revisar el historial de seguridad del estudiante.

### Pasos del Task Flow:

1. Al padre le llega en pantalla la "Confirmación de Llegada" del bus a destino.

2. El sistema deja registrado el cierre del viaje en el perfil del alumno.

3. El usuario entra al módulo de "Historial de Asistencia".

4. Elige el rango de fechas para revisar los horarios de recogida y entrega.

5. El sistema arma un reporte visual con la puntualidad del servicio.

#### User Goal 12: Como padre de familia, quiero confirmar que mi hijo abordó el transporte y que quedó registrado.

![UserGoal12](<assets/images/Chapter4/WebApp/UserGoals/User Goal 12.png>)

#### 4.4.3. Web Applications Mock-ups

#### Versión Desktop Mockups - Acceso y Configuración (Universal)
 
##### Autenticación y Acceso
 
Registro de Cuenta
Pantalla de registro única en la que la persona elige su rol (Padre, Conductor o Administrador) y llena sus datos básicos. Es el primer paso para que cualquier tipo de usuario empiece a usar la plataforma.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/universalregister.png" width="900px" alt="register">

Inicio de Sesión (Login) Pantalla de acceso donde se ingresan las credenciales. Una vez validado el rol, el sistema envía automáticamente al usuario a su panel correspondiente.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/universallogin.png" width="900px" alt="login">

Cambio de Contraseña Flujo de seguridad para recuperar el acceso: primero se verifica la identidad con un código y solo después se habilita el cambio de credenciales, para asegurar que sea el dueño de la cuenta quien lo haga.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/password-change1.png" width="900px" alt="password-change">
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/password-change2.png" width="900px" alt="password-change">
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/password-change3.png" width="900px" alt="password-change">

#### Versión Desktop Mockups - Administradores
 
##### Configuración y Gestión Administrativa
 
Panel de Inicio y Navegación
 
Panel principal que reúne todos los módulos del sistema en una barra lateral, para moverse rápido entre rutas, alumnos y reportes.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/home-dashboard.png" width="900px" alt="home-dashboard">

Asignación de Roles
 
Sección solo para el administrador, donde se configuran los permisos de cada usuario registrado para proteger la integridad de la información.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/role-assignment.png" width="900px" alt="role-assignment">

##### Gestión Comercial y Planes
 
Contratación de Planes
 
Pantalla comercial donde el dueño de la flota o la institución elige y contrata el plan que mejor se ajusta a su número de buses y alumnos.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/hire-plan.png" width="900px" alt="hire-plan">
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/hire-plan2.png" width="900px" alt="hire-plan">

Consulta de Precios y Tarifas
 
Vista informativa con el detalle de costos y tarifas vigentes para operar el servicio de transporte escolar.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/pricing-query.png" width="900px" alt="pricing-query">

##### Gestión de Logística y Alumnos
 
Alta y Gestión de Alumnos
 
Vista conectada a la API desde donde se ve el listado completo de estudiantes, se registran nuevos alumnos y se actualiza la información de los ya existentes.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/student-management.png" width="900px" alt="student-management">
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/student-management2.png" width="900px" alt="student-management">

Registro de Conductores
 
Formulario para crear el perfil de un conductor, guardando sus datos personales, su licencia y un contacto de emergencia.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/driver-registration1.png" width="900px" alt="driver-registration">
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/driver-registration2.png" width="900px" alt="driver-registration">

Registro de Padres
 
Formulario para registrar al padre de familia, con sus datos personales y el estudiante del que es apoderado.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/parent-registration.png" width="900px" alt="driver-registration">

Creación y Edición de Rutas
 
Herramienta con la que el administrador diseña el recorrido: traza la ruta, ubica las paradas y calcula los tiempos estimados de viaje.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/route-creation.png" width="900px" alt="route-creation">

#### Versión Desktop Mockups - Conductores
 
##### Operación de Viaje
 
Inicio de Trayecto
 
Pantalla desde la que el conductor confirma que va a empezar el recorrido; al presionar "Iniciar Viaje" se activa el rastreo GPS que verán los padres.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/start.png" width="900px" alt="start-trip">
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/start-trip.png" width="900px" alt="start-trip">

Marcación de Abordaje
 
Listado interactivo de alumnos organizado por parada, donde el conductor marca con un toque quién subió al bus y el estado de asistencia se actualiza al instante.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/boarding-check.png" width="900px" alt="boarding-check">

Finalización de Ruta
 
Pantalla de cierre en la que el conductor da por terminado el viaje, confirmando que cada alumno bajó en su destino.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/route-end.png" width="900px" alt="route-end">

Bitácora de Viajes Histórica
 
Resumen diario de los viajes hechos, con las horas de inicio y fin y las incidencias registradas en cada turno.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/trip-log.png" width="900px" alt="trip-log">

##### Seguridad y Alertas
 
Reporte de Incidencias en Ruta
 
Módulo para avisar de imprevistos —tráfico, accidentes, fallas mecánicas— que dispara una alerta automática hacia la central y hacia los padres.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/incident-report.png" width="900px" alt="incident-report">
Botón de Pánico
 
Botón de emergencia de un solo clic que manda de inmediato una alerta a los administradores junto con la ubicación exacta del vehículo.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/panic-button.png" width="900px" alt="panic-button">

#### Versión Desktop Mockups - Padres de Familia
 
##### Monitoreo y Supervisión
 
Rastreo en Tiempo Real
 
Mapa interactivo donde el padre sigue el recorrido del bus y ve cuánto falta para que llegue a su parada.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/real-time-tracking.png" width="900px" alt="real-time-tracking">

Acceso a Cámara Interna
 
Función de video en vivo del interior del vehículo, pensada como una capa extra de tranquilidad sobre la seguridad del niño.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/camera-access.png" width="900px" alt="camera-access">

Alerta de Proximidad
 
Aviso visual que se activa cuando el bus se acerca al hogar (por ejemplo, a 500 metros), como señal de que ya es hora de salir hacia la parada.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/proximity-alert.png" width="900px" alt="proximity-alert">

Confirmación de Llegada
 
Notificación automática que le llega al padre cuando el vehículo llega bien al colegio o al destino final.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/arrival-confirmation.png" width="900px" alt="arrival-confirmation">

Historial de Asistencia
 
Calendario donde el padre revisa los días de asistencia, la hora de abordaje y las incidencias de viajes anteriores.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Desktop/attendance-history.png" width="900px" alt="attendance-history">

#### Versión Mobile Mockups - Acceso y Configuración (Universal)
 
##### Autenticación y Acceso
 
Registro de Cuenta
Pantalla de registro única en la que la persona elige su rol (Padre, Conductor o Administrador) y llena sus datos básicos. Es el primer paso para que cualquier tipo de usuario empiece a usar la plataforma.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/universalregister.png" width="400px" alt="register">

Inicio de Sesión (Login) Pantalla de acceso donde se ingresan las credenciales. Una vez validado el rol, el sistema envía automáticamente al usuario a su panel correspondiente.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/universallogin.png" width="400px" alt="login">

Cambio de Contraseña Flujo de seguridad para recuperar el acceso: primero se verifica la identidad con un código y solo después se habilita el cambio de credenciales, para asegurar que sea el dueño de la cuenta quien lo haga.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/password-change.png" width="900px" alt="password-change">

#### Versión Mobile Mockups - Administradores
 
##### Configuración y Gestión Administrativa
 
Panel de Inicio y Navegación
 
Panel principal que reúne todos los módulos del sistema en una barra lateral, para moverse rápido entre rutas, alumnos y reportes.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/home-dashboard.png" width="900px" alt="home-dashboard">

Asignación de Roles
 
Sección solo para el administrador, donde se configuran los permisos de cada usuario registrado para proteger la integridad de la información.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/role-assignment.png" width="400px" alt="role-assignment">

##### Gestión Comercial y Planes
 
Contratación de Planes
 
Pantalla comercial donde el dueño de la flota o la institución elige y contrata el plan que mejor se ajusta a su número de buses y alumnos.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/hire-plan.png" width="900px" alt="hire-plan">

Consulta de Precios y Tarifas
 
Vista informativa con el detalle de costos y tarifas vigentes para operar el servicio de transporte escolar.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/pricing-query.png" width="900px" alt="pricing-query">

##### Gestión de Logística y Alumnos
 
Alta y Gestión de Alumnos
 
Vista conectada a la API desde donde se ve el listado completo de estudiantes, se registran nuevos alumnos y se actualiza la información de los ya existentes.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/student-managament.png" width="900px" alt="student-management">

Registro de Conductores
 
Formulario para crear el perfil de un conductor, guardando sus datos personales, su licencia y un contacto de emergencia.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/driver-registration.png" width="900px" alt="driver-registration">

Registro de Padres
 
Formulario para registrar al padre de familia, con sus datos personales y el estudiante del que es apoderado.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/parent-registration.png" width="400px" alt="driver-registration">

Creación y Edición de Rutas
 
Herramienta con la que el administrador diseña el recorrido: traza la ruta, ubica las paradas y calcula los tiempos estimados de viaje.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/route-creation.png" width="400px" alt="route-creation">

#### Versión Mobile Mockups - Conductores
 
##### Operación de Viaje
 
Inicio de Trayecto
 
Pantalla desde la que el conductor confirma que va a empezar el recorrido; al presionar "Iniciar Viaje" se activa el rastreo GPS que verán los padres.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/start-trip.png" width="800px" alt="start-trip">

Marcación de Abordaje
 
Listado interactivo de alumnos organizado por parada, donde el conductor marca con un toque quién subió al bus y el estado de asistencia se actualiza al instante.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/boarding-check.png" width="400px" alt="boarding-check">

Finalización de Ruta
 
Pantalla de cierre en la que el conductor da por terminado el viaje, confirmando que cada alumno bajó en su destino.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/route-end.png" width="400px" alt="route-end">

Bitácora de Viajes Histórica
 
Resumen diario de los viajes hechos, con las horas de inicio y fin y las incidencias registradas en cada turno.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/trip-log.png" width="400px" alt="trip-log">

##### Seguridad y Alertas
 
Reporte de Incidencias en Ruta
 
M�dulo para avisar de imprevistos —tráfico, accidentes, fallas mecánicas— que dispara una alerta automática hacia la central y hacia los padres.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/incident-report.png" width="400px" alt="incident-report">

Botón de Pánico
 
Botón de emergencia de un solo clic que manda de inmediato una alerta a los administradores junto con la ubicación exacta del vehículo.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/panic-button.png" width="400px" alt="panic-button">

#### Versión Mobile Mockups - Padres de Familia
 
##### Monitoreo y Supervisión
 
Rastreo en Tiempo Real
 
Mapa interactivo donde el padre sigue el recorrido del bus y ve cuánto falta para que llegue a su parada.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/real-time-tracking.png" width="400px" alt="real-time-tracking">

Acceso a Cámara Interna
 
Función de video en vivo del interior del vehículo, pensada como una capa extra de tranquilidad sobre la seguridad del niño.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/camera-access.png" width="400px" alt="camera-access">

Alerta de Proximidad
 
Aviso visual que se activa cuando el bus se acerca al hogar (por ejemplo, a 500 metros), como señal de que ya es hora de salir hacia la parada.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/proximity-alert.png" width="400px" alt="proximity-alert">

Confirmación de Llegada
 
Notificación automática que le llega al padre cuando el vehículo llega bien al colegio o al destino final.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/arrival-confirmation.png" width="400px" alt="arrival-confirmation">

Historial de Asistencia
 
Calendario donde el padre revisa los días de asistencia, la hora de abordaje y las incidencias de viajes anteriores.
 
<img src="assets/images/Chapter4/WebApp/Mockups/Mobile/attendance-history.png" width="400px" alt="attendance-history">

#### 4.4.4. Web Applications User Flow Diagrams

### User Flows Desktop
 
#### Desktop User Flow 1:
 
Relacionado con User Goal 1:
Como suscriptor, quiero entrar a mi cuenta en la aplicación.
 
El usuario entra a la pantalla de login y coloca su correo y contraseña. Si los datos son válidos, el sistema lo valida y lo manda directo a "Inicio" con el menú lateral ya activo. Si todavía no tiene cuenta, puede ir a la sección de registro, llenar sus datos personales y guardar el nuevo usuario para después iniciar sesión con normalidad.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/UserFlow1.png" width="1500px" alt="ug1">

#### Desktop User Flow 2:
 
Relacionado con User Goal 2:
Como suscriptor, quiero cambiar mi contraseña para que mi cuenta se mantenga segura.
 
Desde la pantalla de login, el usuario elige "Cambio de Contraseña". Ahí el sistema le pide su correo registrado y la contraseña nueva; al confirmar, actualiza las credenciales y lo deja entrar de nuevo con la contraseña que acaba de definir. Así no pierde el acceso aunque se le haya olvidado la anterior.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/userflow2.png" width="900px" alt="ug2">

#### Desktop User Flow 3:
 
Relacionado con User Goal 3:
Como administrador, quiero dar de alta nuevos conductores y armarles sus rutas.
 
Después de iniciar sesión, el administrador entra a "Registro de Conductor" y carga los datos del personal operativo. Luego pasa a "Creación de Rutas", donde marca los puntos de parada, calcula los tiempos estimados y le asigna la ruta al conductor que acaba de registrar. El sistema confirma que todo se guardó y actualiza el panel de gestión.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/userflow3.png" width="900px" alt="ug3">

#### Desktop User Flow 4:
 
Relacionado con User Goal 4:
Como administrador, quiero tener los roles y las rutas organizados en un solo lugar.
 
Desde el panel principal, el administrador entra a "Asignación de Roles" y define, para cada miembro del equipo, si tiene permiso de edición o solo de lectura. Después puede revisar y reasignar rutas desde una vista centralizada, verificando que cada conductor tenga su ruta bien vinculada.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/userflow4.png" width="900px" alt="ug4">

#### Desktop User Flow 5:
 
Relacionado con User Goal 5:
Como administrador, quiero acceder a más funciones de la aplicación cambiándome a un plan superior.
 
El administrador entra a "Contratación del Plan" y ve las opciones de suscripción según el tamaño de su flota. Al elegir una, pasa a la pasarela de pagos, ingresa sus datos financieros y confirma la contratación. Una vez que el pago se procesa, el sistema habilita los beneficios del nuevo plan y el administrador puede ver el balance de costos en "Consulta de Precios".
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/userflow5.png" width="900px" alt="ug5">

#### Desktop User Flow 6:
 
Relacionado con User Goal 6:
Como conductor, quiero saber en todo momento qué alumnos van en la ruta.
 
El conductor inicia sesión y, desde su panel, elige la ruta que tiene asignada. Presiona "Iniciar Trayecto" y con eso se activa la transmisión GPS. El sistema carga solo la lista de alumnos de esa ruta. En cada parada, ubica al estudiante y registra el abordaje con "Marcación de Abordaje". Al llegar al destino, cierra el trayecto presionando "Finalización de Ruta".
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/userflow6.png" width="900px" alt="ug6">

#### Desktop User Flow 7:
 
Relacionado con User Goal 7:
Como conductor, quiero que mi servicio se vea más profesional y confiable.
 
El conductor entra a su "Bitácora de Viajes" y ahí encuentra el historial completo de sus trayectos: horarios, estudiantes transportados e incidencias. Con esa información puede detectar patrones, mejorar su puntualidad y tener un registro formal de su desempeño frente al administrador.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/userflow7.png" width="900px" alt="ug7">

#### Desktop User Flow 8:
 
Relacionado con User Goal 8:
Como conductor, quiero poder avisar de una incidencia o del avance de la ruta mientras viajo.
 
Mientras hace una ruta, el conductor detecta un imprevisto y entra al módulo de seguridad del Dashboard. Elige una categoría predefinida en "Reporte de Incidencias" (retraso, desvío, obstáculo, etc.) y envía el aviso. El sistema lo hace llegar al instante al administrador y a los padres afectados.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/userflow8.png" width="900px" alt="ug8">

#### Desktop User Flow 9:
 
Relacionado con User Goal 9: Como conductor, quiero contar con una forma inmediata de avisar una emergencia.
 
Si durante la ruta se presenta un peligro inminente, el conductor mantiene presionado el "Botón de Pánico" por 2 segundos. Eso dispara automáticamente una alerta roja hacia los servicios de emergencia, el administrador y los padres de todos los alumnos que van a bordo. Una vez resuelto el incidente, el conductor puede revisar el evento en su Bitácora de Viajes.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/userflow9.png" width="900px" alt="ug9">

#### Desktop User Flow 10:
 
Relacionado con User Goal 10:
Como padre de familia, quiero conocer en tiempo real la ubicación y la situación del vehículo.
 
El padre inicia sesión y entra al seguimiento del bus de su hijo. El sistema le muestra el mapa con la ubicación del vehículo en tiempo real, y puede activar "Acceso a la Cámara" para ver la transmisión en vivo del interior de la unidad. Cuando el bus está a 500 metros del destino, el sistema le manda automáticamente una "Alerta de Proximidad".
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/userflow10.png" width="900px" alt="ug10">

#### Desktop User Flow 11:
 
Relacionado con User Goal 11: Como padre de familia, quiero que me lleguen las notificaciones sin tener que estar preguntando.
 
El padre recibe notificaciones automáticas en distintos momentos del trayecto: cuando el bus arranca la ruta, cuando se acerca a su parada y cada vez que el conductor reporta una incidencia. Estas alertas le llegan solas, sin que tenga que estar revisando la aplicación todo el tiempo.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/UserFlow11.png" width="1500px" alt="ug11">

#### Desktop User Flow 12:
 
Relacionado con User Goal 12:
Como padre de familia, quiero confirmar que mi hijo abordó el transporte y que quedó registrado.
 
Cuando el conductor marca el abordaje del estudiante, al padre le aparece una "Confirmación de Llegada" con la hora exacta del registro. Ese evento queda guardado en el "Historial de Asistencia", donde el padre puede elegir un rango de fechas para revisar los horarios de recogida y entrega, y el sistema le arma un reporte visual con la puntualidad del servicio.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Desktop/user flow12.png" width="1500px" alt="ug12">

### User Flows Mobile
 
#### Mobile User Flow 1:
 
Relacionado con User Goal 1:
Como suscriptor, quiero entrar a mi cuenta en la aplicación.
 
El usuario entra a la pantalla de login y coloca su correo y contraseña. Si los datos son válidos, el sistema lo valida y lo manda directo a "Inicio" con el menú lateral ya activo. Si todavía no tiene cuenta, puede ir a la sección de registro, llenar sus datos personales y guardar el nuevo usuario para después iniciar sesión con normalidad.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 1_MockUp.png" width="900px" alt="attendance-history">

#### Mobile User Flow 2:
 
Relacionado con User Goal 2:
Como suscriptor, quiero cambiar mi contraseña para que mi cuenta se mantenga segura.
 
Desde la pantalla de login, el usuario elige "Cambio de Contraseña". Ahí el sistema le pide su correo registrado y la contraseña nueva; al confirmar, actualiza las credenciales y lo deja entrar de nuevo con la contraseña que acaba de definir. Así no pierde el acceso aunque se le haya olvidado la anterior.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 2_MockUp.png" width="900px" alt="attendance-history">

#### Mobile User Flow 3:
 
Relacionado con User Goal 3:
Como administrador, quiero dar de alta nuevos conductores y armarles sus rutas.
 
Después de iniciar sesión, el administrador entra a "Registro de Conductor" y carga los datos del personal operativo. Luego pasa a "Creación de Rutas", donde marca los puntos de parada, calcula los tiempos estimados y le asigna la ruta al conductor que acaba de registrar. El sistema confirma que todo se guardó y actualiza el panel de gestión.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 3_MockUp.png" width="900px" alt="attendance-history">

#### Mobile User Flow 4:
 
Relacionado con User Goal 4:
Como administrador, quiero tener los roles y las rutas organizados en un solo lugar.
 
Desde el panel principal, el administrador entra a "Asignación de Roles" y define, para cada miembro del equipo, si tiene permiso de edición o solo de lectura. Después puede revisar y reasignar rutas desde una vista centralizada, verificando que cada conductor tenga su ruta bien vinculada.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 4_MockUp.png" width="400px" alt="attendance-history">

#### Mobile User Flow 5:
 
Relacionado con User Goal 5:
Como administrador, quiero acceder a más funciones de la aplicación cambiándome a un plan superior.
 
El administrador entra a "Contratación del Plan" y ve las opciones de suscripción según el tamaño de su flota. Al elegir una, pasa a la pasarela de pagos, ingresa sus datos financieros y confirma la contratación. Una vez que el pago se procesa, el sistema habilita los beneficios del nuevo plan y el administrador puede ver el balance de costos en "Consulta de Precios".
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 5_MockUp.png" width="900px" alt="attendance-history">

#### Mobile User Flow 6:
 
Relacionado con User Goal 6:
Como conductor, quiero saber en todo momento qué alumnos van en la ruta.
 
El conductor inicia sesión y, desde su panel, elige la ruta que tiene asignada. Presiona "Iniciar Trayecto" y con eso se activa la transmisión GPS. El sistema carga solo la lista de alumnos de esa ruta. En cada parada, ubica al estudiante y registra el abordaje con "Marcación de Abordaje". Al llegar al destino, cierra el trayecto presionando "Finalización de Ruta".
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 6_MockUp.png" width="900px" alt="attendance-history">

#### Mobile User Flow 7:
 
Relacionado con User Goal 7:
Como conductor, quiero que mi servicio se vea más profesional y confiable.
 
El conductor entra a su "Bitácora de Viajes" y ahí encuentra el historial completo de sus trayectos: horarios, estudiantes transportados e incidencias. Con esa información puede detectar patrones, mejorar su puntualidad y tener un registro formal de su desempeño frente al administrador.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 7_MockUp.png" width="900px" alt="attendance-history">

#### Mobile User Flow 8:
 
Relacionado con User Goal 8:
Como conductor, quiero poder avisar de una incidencia o del avance de la ruta mientras viajo.
 
Mientras hace una ruta, el conductor detecta un imprevisto y entra al módulo de seguridad del Dashboard. Elige una categoría predefinida en "Reporte de Incidencias" (retraso, desvío, obstáculo, etc.) y envía el aviso. El sistema lo hace llegar al instante al administrador y a los padres afectados.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 8_MockUp.png" width="400px" alt="attendance-history">

#### Mobile User Flow 9:
 
Relacionado con User Goal 9:
Como conductor, quiero contar con una forma inmediata de avisar una emergencia.
 
Si durante la ruta se presenta un peligro inminente, el conductor mantiene presionado el "Botón de Pánico" por 2 segundos. Eso dispara automáticamente una alerta roja hacia los servicios de emergencia, el administrador y los padres de todos los alumnos que van a bordo. Una vez resuelto el incidente, el conductor puede revisar el evento en su Bitácora de Viajes.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 9_MockUp.png" width="400px" alt="attendance-history">

#### Mobile User Flow 10:
 
Relacionado con User Goal 10:
Como padre de familia, quiero conocer en tiempo real la ubicación y la situación del vehículo.
 
El padre inicia sesión y entra al seguimiento del bus de su hijo. El sistema le muestra el mapa con la ubicación del vehículo en tiempo real, y puede activar "Acceso a la Cámara" para ver la transmisión en vivo del interior de la unidad. Cuando el bus está a 500 metros del destino, el sistema le manda automáticamente una "Alerta de Proximidad".
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 10_MockUp.png" width="400px" alt="attendance-history">

#### Mobile User Flow 11:
 
Relacionado con User Goal 11:
Como padre de familia, quiero que me lleguen las notificaciones sin tener que estar preguntando.
 
El padre recibe notificaciones automáticas en distintos momentos del trayecto: cuando el bus arranca la ruta, cuando se acerca a su parada y cada vez que el conductor reporta una incidencia. Estas alertas le llegan solas, sin que tenga que estar revisando la aplicación todo el tiempo.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 11_MockUp.png" width="400px" alt="attendance-history">

#### Mobile User Flow 12:
 
Relacionado con User Goal 12:
Como padre de familia, quiero confirmar que mi hijo abordó el transporte y que quedó registrado.
 
Cuando el conductor marca el abordaje del estudiante, al padre le aparece una "Confirmación de Llegada" con la hora exacta del registro. Ese evento queda guardado en el "Historial de Asistencia", donde el padre puede elegir un rango de fechas para revisar los horarios de recogida y entrega, y el sistema le arma un reporte visual con la puntualidad del servicio.
 
<img src="assets/images/Chapter4/WebApp/UserFlow/Mobile/UserGoal 12_MockUp.png" width="400px" alt="attendance-history">

### 4.5. Web Applications Prototyping

La interacción con la interfaz se rige por pilares de diseño clave. Por un lado, el contraste guía la atención hacia funciones vitales como el Botón de Pánico y los avisos de cercanía; por otro, la uniformidad visual se logra mediante la repetición en los paneles destinados a administradores, conductores y tutores. Asimismo, una correcta alineación fomenta una lectura fluida, mientras que la proximidad agrupa de manera lógica los datos de los estudiantes y sus estados de embarque. Todo esto converge en una experiencia inclusiva, práctica y fiel al propósito de brindar un transporte escolar seguro.

En cuanto a la arquitectura de información, KidTrack se estructura mediante un panel principal de navegación jerárquica, respaldado por flujos paso a paso para tareas críticas como el arranque de rutas, el registro de pasajeros y la notificación de eventualidades. Adicionalmente, cuenta con taxonomías intuitivas, divisiones por roles y herramientas de monitoreo en tiempo real que optimizan la dinámica de uso.

Asimismo, se integraron elementos responsivos como efectos visuales en botones (hover/active), validaciones instantáneas en formularios, respuestas operativas claras y esquemas de navegación personalizados para cada perfil (Administrador, Conductor o Padre de Familia). De este modo, se asegura que consultar datos o realizar gestiones sea un proceso fluido, seguro y pensado para la tranquilidad de toda la comunidad.

Más adelante, se presentan capturas de pantalla tomadas de un video demostrativo para las versiones de escritorio y móvil, donde se detallan los flujos interactivos principales implementados en los prototipos.

#### Web Applications Mobile:

[Mobile Prototype](https://1drv.ms/v/c/a3bda66c80e2095c/IQAHgwxCjWdTT7gZyM6kceTfAXgBPj865SIOo7kzbsRkavg?e=kFyB65)

<img src="assets/images/Chapter4/KidtrackMobile.png" width="900px" alt="Protoype">

#### Web Applications Desktop:

[Desktop Prototype](https://streamable.com/bcvzjg)
### 4.6. Domain-Driven Software Architecture

#### 4.6.1. Design-Level Event Storming

Plantilla de colores:

![Plantilla](assets/images/Chapter4/EventStorming/colors.png)
 
1. Unstructured Exploration
   ![BigPicture](assets/images/Chapter4/EventStorming/event.png)
En este primer paso reunimos los eventos de dominio más importantes para la movilidad escolar, sin preocuparnos todavía por el orden en que ocurren. La idea es capturar los hitos de negocio que hacen posible la interacción segura entre padres, conductores y administradores. Estos eventos se agrupan en seis grandes bloques:
 
- Identidad y Gestión de Accesos (IAM): cubre la seguridad y el inicio de sesión de la plataforma, con eventos como Login, Authenticate User, la emisión de tokens JWT para mantener las sesiones seguras y el alta de administradores.
- Gestión de Suscripciones y Planes: regula el acceso comercial a las funciones de la plataforma, desde elegir un plan hasta procesar el pago con una pasarela externa y habilitar las funciones de gestión de rutas correspondientes al plan contratado (básico, intermedio o completo).
- Gestión de Stakeholders y Activos: administra los perfiles de las personas involucradas y cómo se relacionan entre sí — el registro de conductores, padres y estudiantes, la creación de grupos de transporte y la vinculación de cada hijo con su padre para poder darle seguimiento individual.
- Planificación de Flota y Rutas: define toda la logística antes de que el viaje empiece: la creación de la geocerca de la ruta (RouteGeofenceCreated), la elección de los puntos de parada (Pick Waypoints), la asignación de estudiantes a un vehículo y la fijación del horario de salida.
- Ejecución y Monitoreo de Viajes: es el núcleo operativo que corre en tiempo real, desde que el conductor da inicio al trayecto (TripStarted), pasando por el registro del estado de abordaje de cada estudiante (StudentStatus), hasta la consulta en vivo de la información de la ruta mientras dura el recorrido.
2. Timelines
   ![TimeLines](./assets/images/Chapter4/EventStorming/timelines.png)
En este paso ordenamos los eventos en el tiempo para ver cómo fluyen naturalmente los procesos del negocio. Las líneas de tiempo más relevantes son:
 
- Flujo de Incorporación y Suscripción: Registro de administrador → Creación de organización → Selección de plan de suscripción → Procesamiento de pago → Activación de cuotas de servicios.
- Gestión de Stakeholders y Activos: Registro de conductores y padres → Vinculación de estudiante a padre → Creación de grupos de transporte → Registro de vehículos → Asignación de conductor a vehículo.
- Planificación de Rutas Institucionales: Definición de geocerca de la ruta → Selección de puntos de parada (waypoints) → Asignación de estudiantes a la ruta → Establecimiento de horarios de salida → Finalización de la activación de ruta.
- Ejecución de Viajes y Monitoreo: Inicio de viaje por el conductor → Consulta de información de ruta → Registro de abordaje del estudiante → Notificación automática al padre → Seguimiento de progreso en tiempo real.
- Gestión de Comunicaciones e Incidentes: Detección de anomalía → Generación de alerta de pánico de alta prioridad → Despacho de alerta a administradores/padres → Difusión de mensajes de estado (broadcast) → Visualización en línea de tiempo.
- Cierre de Operación: Llegada al destino final → Confirmación de descenso total de estudiantes → Finalización de viaje → Archivamiento de datos de ejecución → Liberación de recursos de flota.
Estas líneas de tiempo dejan ver las dependencias en el tiempo y el orden en que ocurren las operaciones del sistema, garantizando que la información viaje correctamente desde la base de datos hasta la notificación que recibe el padre en su dispositivo.
 
3. Pain Points
   ![PainPoints](assets/images/Chapter4/EventStorming/paintpoints.png)
En esta etapa identificamos los puntos de fricción, cuellos de botella y otros problemas que aparecen durante los procesos operativos y administrativos. Entre los pain points detectados están:
 
- Sincronización de Notificaciones: la alerta push que le llega al padre cuando el estudiante aborda el vehículo a veces se demora, lo que genera una incertidumbre que no debería existir.
- Gestión de Errores en Abordaje: si el conductor se equivoca al registrar manualmente el estado del estudiante (StudentStatus), el registro de asistencia queda mal.
- Validaciones de Seguridad: una emergencia real puede coincidir con una caída de conectividad o un error del sistema, bloqueando o impidiendo que se genere la alerta de pánico de alta prioridad.
- Asignación de Recursos: un error al vincular manualmente un conductor con su vehículo o ruta impide que el viaje arranque correctamente en la plataforma.
- Fricción en el Pago y Suscripción: si el procesamiento del pago se interrumpe, se deshabilitan las cuotas de rutas contratadas y se frena la operación diaria de la institución.
- Precisión de Geolocalización: la falta de precisión del GPS a veces hace que la ubicación de los checkpoints no sea del todo confiable.
Tener claros estos puntos críticos le permite al equipo de KidTrack priorizar mecanismos de redundancia y mejorar la experiencia de usuario, para que la comunicación entre el transporte y el hogar no falle.
 
4. Pivotal Points
   ![PivotalPoints](assets/images/Chapter4/EventStorming/pivotal.png)
Los puntos pivotales son los eventos que marcan un antes y un después en el ciclo de vida del servicio. Entre ellos están:
 
Activación de Suscripción: es el momento en que la cuenta pasa de un estado de configuración restringida a uno operativo, habilitando las cuotas de rutas y conductores que se necesitan para funcionar.
 
Finalización de Definición de Ruta: aquí termina la planificación técnica y la ruta ya puede asignarse a un vehículo y a un conductor.
 
Inicio de Viaje: activa el monitoreo en tiempo real y desde ese momento los padres pueden ver el progreso del transporte en su aplicación.
 
Registro de Abordaje (Student Boarded): es el evento pivotal en cuanto a comunicación, porque confirma que el estudiante está a salvo y dispara automáticamente la notificación push hacia su tutor legal.
 
Generación de Alerta de Pánico: cambia el estado del viaje de "Normal" a "Emergencia", lo que activa los protocolos de respuesta inmediata y le da prioridad a la comunicación dentro de la red de seguridad.
 
Completación de Viaje: cierra la responsabilidad operativa del conductor sobre los estudiantes y archiva el registro, dejando libres los recursos de la flota.
 
Estos puntos son claves para que la movilidad escolar funcione de principio a fin, porque garantizan que cada fase del proceso se cumpla antes de pasar a la siguiente.
 
5. Commands
   ![Commands](assets/images/Chapter4/EventStorming/comand.png)
Los comandos son las acciones o intenciones del usuario que disparan un evento en el sistema. Los principales que identificamos son:
 
- Gestión de Identidad y Acceso (IAM): Registrar administrador, iniciar sesión, autenticar usuario, asignar rol, revocar privilegios.
- Gestión de Suscripciones y Planes: Seleccionar plan, iniciar proceso de pago, activar funciones de gestión, actualizar cuotas de conductores, cancelar servicio.
- Gestión de Stakeholders y Activos: Registrar conductor, registrar padre, vincular estudiante a pariente, registrar vehículo, crear grupo de transporte, asignar miembros al grupo.
- Gestión de Flota y Rutas: Definir geocerca, seleccionar puntos de parada (waypoints), asignar estudiantes a ruta, asignar vehículo a ruta, establecer horario de salida, finalizar activación de ruta.
- Ejecución de Viajes y Monitoreo: Iniciar viaje, consultar información de ruta, registrar estado de abordaje del estudiante, reportar incidente (botón de pánico), finalizar viaje.
- Comunicación y Notificaciones: Preparar notificación push, despachar alerta a padres, publicar mensaje de difusión (broadcast), mostrar mensaje en línea de tiempo.
6. Policies
   ![Policies](assets/images/Chapter4/EventStorming/policy.png)
Las políticas automatizan la lógica de negocio y mantienen la coherencia del sistema frente a eventos críticos. Las más importantes son:
 
- Cuando el pago se procesa con éxito → se activa la suscripción y se habilitan automáticamente las cuotas de rutas y conductores.
- Cuando el conductor inicia un viaje → se avisa a todos los padres de esa ruta que ya pueden ver el monitoreo en tiempo real.
- Cuando se registra el abordaje de un estudiante → se envía de inmediato una notificación push al dispositivo del padre correspondiente.
- Cuando se reporta un incidente de pánico → se genera una alerta de alta prioridad que llega al instante a los administradores y a los padres del grupo.
- Cuando se publica un mensaje de difusión → aparece en la línea de tiempo de todos los miembros del grupo seleccionado.
- Cuando se confirma que todos los estudiantes bajaron → el viaje se marca como completado y se archivan los datos de su ejecución.
- Cuando falla el registro de un stakeholder → se le envía al administrador una notificación de error con el detalle de la validación.
7. Read Models
   ![ReadModels](assets/images/Chapter4/EventStorming/readmodel.png)
Para que el sistema sea transparente, identificamos estos modelos de lectura principales:
 
- Dashboard del Conductor: muestra en detalle la ruta asignada, la lista de estudiantes por recoger, los puntos de parada (waypoints) y el estado de abordaje en tiempo real.
- Panel de Monitoreo para Padres: deja ver en tiempo real dónde está el vehículo, el estado de seguridad del estudiante y la línea de tiempo de eventos del viaje.
- Vista de Gestión de Grupos: agrupa a los estudiantes por ruta, los vincula con sus padres y muestra el estado de asistencia del mes.
- Estado de la Flota: registra qué vehículos están activos, qué conductor tiene asignado cada uno y qué recursos hay disponibles para nuevas rutas.
- Historial de Incidentes: lleva el registro cronológico de las alertas de pánico, los mensajes de difusión enviados y cómo se resolvió cada evento de seguridad.
- Panel de Suscripción y Cuotas: reúne la información del plan activo, el estado de los pagos y el uso de las cuotas de rutas y conductores contratadas.
- Directorio de Stakeholders: reúne el perfil completo de cada usuario (padres, conductores y administradores) con su rol y sus privilegios de acceso.
8. External Systems
   ![ExternalSystems](assets/images/Chapter4/EventStorming/externalsystem.png)
Las integraciones externas que identificamos para la solución son:
 
- Leaflet (Proveedor de Mapas): se usa para mostrar las rutas de forma interactiva, trazar las geocercas (geofencing) y manejar las coordenadas geográficas del monitoreo en tiempo real.
- Resend (Servicio de Email): envía las notificaciones transaccionales y los correos automáticos, como los mensajes de bienvenida, la confirmación de registro y las alertas administrativas.
- PayPal (Pasarela de Pago): procesa de forma segura los pagos para activar, renovar o cambiar el plan de suscripción de la institución.
- MySQL (Gestión de Base de Datos): es el motor de base de datos relacional donde se guarda y organiza toda la información de usuarios, rutas, vehículos y registros operativos.
9. Aggregates
   ![Aggregates](assets/images/Chapter4/EventStorming/aggregate.png)
A partir de los dominios operativos que identificamos, estos son los agregados:
 
User (Raíz): concentra la identidad del usuario — sus credenciales de acceso, el rol que tiene asignado (Administrador, Padre, Conductor) y los privilegios que le dan acceso al panel de control.
 
Organization (Raíz): maneja la configuración de la institución, sus miembros y la relación de la cuenta con los parámetros base del sistema institucional.
 
Subscription (Raíz): controla el ciclo de vida del plan contratado, apoyándose en PayPal para procesar el pago y así habilitar o restringir las cuotas de rutas y conductores disponibles.
 
Stakeholder (Raíz): agrupa la información de padres y conductores, y gestiona el vínculo clave entre el tutor (padre) y el estudiante que hace posible el flujo de notificaciones.
 
Vehicle (Raíz): registra las unidades de transporte, sus datos técnicos y los cambios de estado (activo/inactivo) dentro de la flota.
 
Route (Raíz): coordina la logística del recorrido: la geocerca, los paraderos (waypoints) elegidos y los estudiantes que quedan asignados de antemano a esa ruta.
 
Trip (Raíz): controla la ejecución del viaje en tiempo real, registrando cuándo arranca el trayecto, los cambios en el estado de abordaje de los estudiantes y el log de incidentes que se generan durante el recorrido.
 
10. Bounded Contexts
    ![BoundedContexts](./assets/images/Chapter4/EventStorming/eventstorming1.jpg)
Los bounded contexts agrupan los agregados en dominios de negocio independientes, de forma que cada uno pueda evolucionar por su cuenta y el sistema sea más fácil de escalar:
 
- Identity & Access Management: se encarga de la seguridad perimetral — autenticar usuarios, crear organizaciones y asignar roles y privilegios a administradores, padres y conductores. Agregados: User, Organization.
- Subscription & Plan Management: administra el lado comercial del servicio, desde elegir el plan hasta procesar el pago con PayPal y activar las cuotas de rutas y conductores contratadas. Agregados: Subscription.
- Stakeholder & Asset Management: maneja los perfiles de las personas clave y los recursos físicos de la institución — el registro de conductores y padres, la vinculación entre cada padre y su hijo, y la gestión de la flota de vehículos. Agregados: Stakeholder, Vehicle.
- Route Planning & Execution: cubre toda la logística, desde la planificación técnica hasta la operación en tiempo real — la geocerca, los paraderos, el monitoreo del abordaje y la gestión de incidentes durante el trayecto. Agregados: Route, Trip.
- Notifications & Communication: es el puente de comunicación inmediata entre el transporte y el hogar; se encarga de las notificaciones push (como el estado de abordaje), las alertas de pánico y los mensajes de difusión general para mantener informados a padres y administradores.

#### 4.6.2. Software Architecture Context Diagram

El diagrama de contexto ubica a KidTrack como el sistema central, rodeado de sus tres tipos de usuario y de los sistemas externos con los que se conecta. El Administrador usa la plataforma para configurar rutas, registrar actores y administrar suscripciones; el Conductor entra para ejecutar sus viajes, registrar el abordaje de los estudiantes y lanzar alertas de pánico; y el Padre/Tutor monitorea en tiempo real la ruta de su hijo y recibe las notificaciones correspondientes. KidTrack se conecta con PayPal para procesar los pagos, con Leaflet + OpenRouteService para mostrar los mapas y calcular las rutas escolares, y con Resend como proveedor de correo transaccional para el envío de alertas y notificaciones.
 
![ContextDiagram](./assets/images/Chapter4/C4/SystemContext.png)

#### 4.6.3. Software Architecture Container Diagrams

Aquí se detallan las principales unidades de despliegue del sistema. El diagrama muestra cómo KidTrack se divide en una Landing Page estática (HTML5, CSS3, JavaScript), una aplicación web interactiva del lado del cliente construida en Angular con Angular Material, una API backend modularizada hecha en Spring Boot y Java, un Shared Kernel como biblioteca Java de tipos compartidos entre los distintos contextos, y un repositorio central de persistencia en MySQL.
 
![ContainerDiagram](./assets/images/Chapter4/C4/ContainerDiagram-dark.png)

#### 4.6.4. Software Architecture Components Diagrams

**FrontEnd**
 
- Single Page

![WebServices](./assets/images/Chapter4/C4/Front/ComponentDiagram_SPA-dark.png)
La SPA se construyó con Angular, Angular Material y TypeScript, y está organizada en módulos según el bounded context. Cada módulo mantiene la misma estructura interna de cuatro capas: Model (los resources del dominio), Assembler (transforma lo que devuelve la API), API Service (consume el backend por HttpClient) y Store (el estado reactivo, con Angular Signals). La Navigation Bar del módulo Shared se encarga de moverse entre módulos, el HTTP Service centraliza todas las llamadas REST y el Map Service gestiona la integración con Leaflet.
 
- Trip Execution & Monitoring:

  Muestra el núcleo operativo del frontend en sus 4 capas: la Trip View procesa la ejecución del viaje en tiempo real, el Signal Store guarda el estado de los abordajes y los incidentes activos, y el Trip Service manda cada evento al Web Service, que a su vez dispara las notificaciones que correspondan.
  ![WebServices](./assets/images/Chapter4/C4/ComponentDiagram_Trip-dark%20(1).png)

  Presentation trip:

  ![WebServices](<./assets/images/Chapter4/C4/ComponentPresentation/ComponentDiagram_Trip-dark(1).png>)

- Route Planning & Execution:
  Detalla las 4 capas del módulo que se encarga de la logística previa al viaje en el cliente: la configuración visual de rutas y paraderos con coordenadas GPS, la asignación de vehículos y conductores y la definición de horarios, con el Route Signal Store sincronizando ese estado de configuración hacia el Web Service.
  ![WebServices](<./assets/images/Chapter4/C4/ComponentDiagram_Route-dark%20(1).png>)

  Presentation Route:

  ![WebServices](<./assets/images/Chapter4/C4/ComponentPresentation/ComponentDiagram_Route-dark%20(1).png>)

- Stakeholder & Asset Management:
  Representa las 4 capas del módulo que administra, en el frontend, la información central del negocio: las vistas para crear y vincular perfiles de conductores, padres, estudiantes y vehículos, con un Signal Store que centraliza el estado de los grupos y las asignaciones por organización.
  ![WebServices](<./assets/images/Chapter4/C4/ComponentDiagram_Stakeholder-dark%20(1).png>)

  Presentation stakeholder:

  ![WebServices](<./assets/images/Chapter4/C4/ComponentPresentation/ComponentDiagram_Stakeholder-dark%20(1).png>)
  - Notifications & Communication:
    Describe, en sus 4 capas, el módulo que comunica al sistema con el usuario: la Notifications View muestra alertas, confirmaciones de abordaje y anuncios en tiempo real, el Signal Store lleva la cuenta de lo no leído, y el Notification Service consulta periódicamente al Web Service para mantener todo actualizado.
    ![WebServices](<./assets/images/Chapter4/C4/ComponentDiagram_Notification-dark%20(1).png>)

  Presentation trip:

  ![WebServices](<./assets/images/Chapter4/C4/ComponentPresentation/ComponentDiagram_Notification-dark%20(1).png>)

**Shared — Componentes compartidos del frontend**

El diagrama presenta componentes reutilizables de soporte para el frontend, como la navegación, la comunicación HTTP, los interceptores y la integración con mapas. Estos elementos se agrupan bajo la denominación Shared por su función técnica transversal.

En esta vista, Shared representa componentes técnicos compartidos y no implica que todos ellos formen parte de un Shared Kernel de dominio. Las reglas de negocio permanecen bajo la responsabilidad de los contextos correspondientes.
  ![WebServices](./assets/images/Chapter4/C4/ComponentDiagram_Shared-dark.png)

  Presentation shared:
  ![WebServices](./assets/images/Chapter4/C4/ComponentPresentation/ComponentDiagram_Shared-dark.png)
  - Identity & Access Management:
    Desglosa el módulo de identidad del frontend en sus 4 capas internas: la Identity View se encarga de los formularios de login y registro, el Signal Store guarda el estado de sesión y el rol del usuario activo, y el IAM Service envía las peticiones de autenticación al Web Service, adjuntando y guardando el token JWT.
    ![WebServices](</assets/images/Chapter4/C4/ComponentDiagram_IAM-dark%20(1).png>)

  Presentation IAM:

  ![WebServices](<./assets/images/Chapter4/C4/ComponentPresentation/ComponentDiagram_IAM-dark%20(1).png>)

- Subscription & Plan Management:
  Muestra la arquitectura interna de 4 capas del módulo que maneja la monetización en el cliente: la Subscriptions View presenta los planes disponibles, el Signal Store mantiene el estado del plan activo y sus cuotas, y el Subscription Service se comunica con el Web Service para manejar todo el ciclo de vida del pago.
  ![WebServices](<./assets/images/Chapter4/C4/ComponentDiagram_Subscription-dark%20(1).png>)

  Presentation subscription:

  ![WebServices](<./assets/images/Chapter4/C4/ComponentPresentation/ComponentDiagram_Subscription-dark%20(1).png>)

**BackEnd**
 
- Web Services:
  ![WebServices](./assets/images/Chapter4/C4/WebServiceComponents-dark.png)
  Este diagrama da la vista general del backend: muestra cómo el monolito de Spring Boot está organizado, a nivel lógico, en seis Bounded Contexts independientes más un Shared Kernel (el núcleo compartido de Value Objects), lo que deja bien separadas las responsabilidades de cada dominio.

- Trip Execution & Monitoring:
  Muestra el núcleo operativo del sistema en sus 4 capas: cómo se procesa la lógica en tiempo real durante el viaje, el registro del abordaje de cada estudiante, el log de incidentes y la emisión de los eventos de dominio internos que activan el contexto de Notificaciones.
  ![WebServices](./assets/images/Chapter4/C4/ComponentDiagram_Trip-dark.png)

- Route Planning & Execution:
  Detalla la arquitectura modular (Controller, Service, Domain, Repository) que se encarga de la logística previa al viaje: la definición de paraderos con coordenadas GPS de alta precisión, la asignación de vehículos y conductores, y la configuración de horarios y días de servicio de cada ruta.
  ![WebServices](./assets/images/Chapter4/C4/ComponentDiagram_Route-dark.png)

- Stakeholder & Asset Management:
  Representa las capas internas del dominio que administra la información central del negocio: crear y vincular los perfiles de conductores, padres y estudiantes, y gestionar la flota de vehículos disponible por organización.
  ![WebServices](./assets/images/Chapter4/C4/ComponentDiagram_Stakeholder-dark.png)

- Notifications & Communication:
  Describe el módulo de comunicación asíncrona en sus 4 capas: recibe los eventos internos que emite el contexto de Trip y usa su capa de infraestructura para enviar, a través de Resend, las alertas de pánico, las notificaciones de abordaje y los comunicados de difusión general.
  ![WebServices](./assets/images/Chapter4/C4/ComponentDiagram_Notification-dark.png)

- Shared — Componentes compartidos del backend:

El diagrama reúne componentes de soporte utilizados por distintos bounded contexts, organizados en interfaces, aplicación, dominio e infraestructura.

Para interpretar esta vista, el rótulo “Shared Kernel” del contenedor general debe entenderse como “Shared — componentes compartidos”. Su alcance gráfico incluye utilidades técnicas y, por tanto, es más amplio que el concepto de Shared Kernel de dominio.

En el presente diseño se reserva el término Shared Kernel para un conjunto mínimo de tipos de dominio que necesiten mantener el mismo significado y las mismas reglas entre contextos. Los middlewares, recursos REST, configuraciones y utilidades de persistencia se consideran soporte técnico compartido; su reutilización no los convierte en parte de ese núcleo de dominio.

Como regla de diseño, solo se incorporarán al núcleo los tipos cuya necesidad de compartir esté justificada. Sus cambios deberán coordinarse con los contextos consumidores. Las reglas de negocio y los repositorios específicos permanecerán en sus respectivos contextos, y el núcleo de dominio no deberá depender de componentes web ni de implementaciones de persistencia.

  ![WebServices](<./assets/images/Chapter4/C4/ComponentDiagram_Shared-dark%20(1).png>)

  - Identity & Access Management:
    Desglosa el módulo de identidad en sus 4 capas internas (API, Application, Domain, Infrastructure): cómo se maneja la autenticación de usuarios, la creación de cuentas y la asignación de roles de forma aislada, con Spring Security encargándose de emitir los tokens JWT en la capa de infraestructura.
    ![WebServices](./assets/images/Chapter4/C4/ComponentDiagram_IAM-dark.png)

- Subscription & Plan Management:
  Muestra la estructura interna de 4 capas del contexto de monetización: el flujo va desde el controlador REST hasta la infraestructura que se integra con PayPal para manejar el ciclo de vida de los planes y los pagos de suscripción.
  ![WebServices](./assets/images/Chapter4/C4/ComponentDiagram_Subscription-dark.png)
  
### 4.7. Software Object-Oriented Design
#### 4.7.1. Class Diagrams
**FrontEnd**

Los diagramas presentan a App como el componente raíz que contiene los componentes de cada bounded context mediante relaciones de composición (composes). Las clases *Store administran el estado con Signal<T> y recurren a las clases *Api para realizar solicitudes HTTP. Por su parte, las clases *Assembler convierten las respuestas de la API, representadas mediante *Resource, en modelos propios del dominio.

- Trip Execution & Monitoring:

![kidtrack-trip](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-trip-domain.puml)

![kidtrack-trip](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-trip-infrastructure.puml)

Este contexto reúne las pantallas destinadas a supervisar y gestionar los viajes durante su ejecución.

**Presentation & Domain:** App integra TripDashboard, encargado de iniciar y finalizar los viajes; AttendanceChecklist, que administra el estado de abordaje de los estudiantes; e IncidentForm, utilizado para registrar incidentes. La información presentada por estos componentes se obtiene de los modelos Trip, Attendance e Incident, de modo que las vistas representen el estado de la operación.

**Application & Infrastructure:** TripStore concentra los datos del viaje en curso, junto con sus asistencias e incidentes. Las operaciones se canalizan mediante TripApi, que expone métodos como startTrip() y updateBoardingStatus(). La conversión de los recursos se realiza con TripAssembler, AttendanceAssembler e IncidentAssembler.

- Fleet & Route Planning:

![kidtrack-fleet](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-fleet-domain.puml)

![kidtrack-fleet](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-fleet-infrastructure.puml)

Este contexto proporciona las interfaces necesarias para organizar las rutas, los vehículos y las asignaciones del servicio.

**Presentation & Domain:** App incorpora RouteForm para registrar rutas, StopList para administrar paradas, VehicleList para consultar vehículos y AssignmentForm para asignar conductores y estudiantes. Estos componentes trabajan con las entidades Route, Stop, Vehicle y Assignment, manteniendo la información de las vistas vinculada al modelo del negocio.

**Application & Infrastructure:** FleetStore administra el estado de las rutas, paradas, vehículos y asignaciones. FleetApi se ocupa de las solicitudes HTTP, mientras que las clases Assembler adaptan los recursos recibidos a las entidades correspondientes; por ejemplo, convierten RouteResource en Route.

- Notifications & Communication:

![kidtrack-notifications](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-notifications-domain.puml)

![kidtrack-notifications](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-notifications-infrastructure.puml)

Agrupa las funciones de consulta y envío de notificaciones, alertas y comunicados.

**Presentation & Domain:** App contiene NotificationList, que permite filtrar notificaciones y marcarlas como leídas; AlertPanel, orientado a las alertas activas y de pánico; y AnnouncementForm, destinado a elaborar comunicados. Estos componentes presentan la información a partir de los modelos Notification, Alert y Announcement.

**Application & Infrastructure:** NotificationsStore conserva el estado de las notificaciones, alertas y comunicados. Las solicitudes se ejecutan mediante NotificationsApi, con operaciones como dispatchNotification() y triggerAlert(). Los Assemblers convierten las respuestas obtenidas en los modelos de dominio utilizados por la aplicación.

- Stakeholder & Asset Management:

![kidtrack-stakeholder](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-stakeholder-domain.puml)

![kidtrack-stakeholder](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-stakeholder-infrastructure.puml)

Incluye las vistas utilizadas para consultar y administrar a los participantes del servicio.

**Presentation & Domain:** App integra ParentList, DriverList, ChildList y StudentGroupList. Estos componentes permiten buscar registros mediante searchQuery, seleccionarlos y eliminarlos. Para mostrar la información de los participantes y sus agrupaciones, utilizan los modelos Parent, Driver, Child y StudentGroup.

**Application & Infrastructure:** StakeholderStore mantiene el estado de las listas mediante Signals. StakeholderApi realiza las operaciones CRUD con el backend, y las clases Assembler adaptan las respuestas a los modelos de dominio. Por ejemplo, ParentAssembler transforma los datos recibidos como ParentResource.

- Identity and Access Management:

![kidtrack-iam](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-iam-domain.puml)

![kidtrack-iam](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-iam-infrastructure.puml)

Comprende las interfaces de autenticación y administración de los datos de la organización.

**Presentation & Domain:** App reúne AdminLoginForm y UserLoginForm para el inicio de sesión, AdminRegisterForm para el registro, y OrganizationForm y OrganizationProfile para la gestión de la organización. Estos componentes se comunican con IamStore y utilizan los modelos User y Organization para consultar y actualizar la información asociada a la sesión.

**Application & Infrastructure:** IamStore administra el estado mediante currentUserSignal y organizationSignal. Las acciones de acceso y creación de organizaciones se realizan a través de IamApi, con métodos como signIn() y createOrganization(). UserAssembler y OrganizationAssembler convierten UserResource y OrganizationResource en sus respectivos modelos de dominio.

- Subscription & Plan Management:

![kidtrack-subscription](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-subscription-domain.puml)

![kidtrack-subscription](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-webapp/main/docs/angular-saferoute-subscription-infrastructure.puml)

Ofrece las vistas para consultar los planes disponibles y administrar la suscripción de la organización.

**Presentation & Domain:** App incorpora PlanSelector, destinado a elegir un plan, y SubscriptionStatus, que presenta el estado de la suscripción. Ambos reciben información de los modelos Subscription y Plan para mostrar datos como la vigencia restante y los límites del servicio, sin utilizar directamente las estructuras de respuesta de la API.

**Application & Infrastructure:** SubscriptionStore conserva el estado en subscriptionSignal y plansSignal. Mediante SubscriptionApi consulta los planes con getAllPlans() y solicita cambios en la suscripción con upgradeSubscription() y cancelSubscription(). Los Assemblers correspondientes adaptan los recursos a los modelos empleados por la aplicación.

**BackEnd**

- Fleet & Route Planning:

Concentra las responsabilidades relacionadas con la organización logística del transporte y la distribución de sus recursos.

- Route Aggregate

Representa el recorrido y las condiciones de su programación mediante Value Objects como DepartureTime y ServiceDays. También incorpora la secuencia de paradas que componen la ruta, representadas por Stop.

![kidtrack-fleet-route](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-fleet-route-ddd.puml)

- Vehicle Aggregate

Administra la información de capacidad y disponibilidad de cada vehículo destinado al servicio.

![kidtrack-fleet-vehicle](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-fleet-vehicle-ddd.puml)

- Assignment Aggregate

Establece la relación entre un conductor, un grupo de estudiantes y una ruta para organizar su participación en un viaje específico.

![kidtrack-fleet-assignment](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-fleet-assignment-ddd.puml)

- Trip Execution & Monitoring:

Agrupa la lógica necesaria para desarrollar los viajes y realizar su seguimiento.

- Trip Aggregate

Administra las etapas del viaje mediante operaciones como start() y complete(). Relaciona el recorrido con una ruta, un conductor y una organización, además de incorporar los registros de asistencia (Attendance) y los incidentes (Incident).

![kidtrack-trip-trip](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-trip-trip-ddd.puml)

- TripLocation Aggregate

Gestiona los datos de ubicación del vehículo para permitir su seguimiento en tiempo real durante el viaje.

![kidtrack-trip-triplocation](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-trip-triplocation-ddd.puml)

- Notifications & Communication:

Reúne la lógica de comunicación destinada a informar a los padres de familia sobre el servicio y sus alertas.

- Notification Aggregate

Administra los mensajes dirigidos a los apoderados, incluida su categoría y estado de entrega. Dentro de esta responsabilidad se consideran tanto las alertas como los comunicados.

![kidtrack-notifications-notification](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-notifications-notification-ddd.puml)

- Stakeholder & Asset Management:

Representa a los participantes del servicio y las agrupaciones mediante las cuales se organizan dentro de la aplicación.

- Parent Aggregate

Modela al apoderado y su relación con los estudiantes bajo su responsabilidad. Permite incorporar o retirar hijos de esa relación.

![kidtrack-stakeholder-parent](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-stakeholder-parent-ddd.puml)

- Driver Aggregate

Representa al conductor y reúne los datos asociados a su actividad, entre ellos la información de su licencia.

![kidtrack-stakeholder-driver](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-stakeholder-driver-ddd.puml)

- StudentGroup Aggregate

Reúne las referencias de varios estudiantes en un grupo para facilitar su asignación dentro de la operación del transporte.

![kidtrack-stakeholder-studentgroup](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-stakeholder-studentgroup-ddd.puml)

- Identity and Access Management (IAM):

Concentra la administración de las organizaciones, las cuentas de usuario y los roles de acceso.

- Organization Aggregate

Administra la creación y los cambios de estado de la organización mediante create(), suspend() y activate(). Su identificador, nombre y estado se representan mediante Value Objects.

![kidtrack-iam-organization](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-iam-organization-ddd.puml)

- User Aggregate

Reúne las operaciones de registro, autenticación y modificación del rol de una cuenta mediante register(), authenticate() y changeRole(). La pertenencia del usuario a una organización se establece con el identificador compartido OrganizationId, mientras que datos de seguridad como la contraseña se representan mediante Value Objects como PasswordHash.

![kidtrack-iam-user](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-iam-user-ddd.puml)

- Subscription & Plan Management:

Agrupa las reglas del modelo comercial relacionadas con los planes disponibles y las suscripciones de las organizaciones.

- Plan Aggregate

Define las condiciones económicas y los límites operativos del plan. Los Value Objects RouteQuota y DriverQuota representan las cuotas de rutas y conductores y permiten validar que se respete la capacidad contratada.

![kidtrack-subscription-plan](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-subscription-plan-ddd.puml)

- Subscription Aggregate

Administra la vigencia y los cambios de estado de la suscripción mediante activate(), upgrade() y cancel(). Cada suscripción mantiene su relación con una organización y un plan a través de sus respectivos identificadores.

![kidtrack-subscription-subscription](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-subscription-subscription-ddd.puml)

- Payment Aggregate

Administra los registros de pago asociados a las suscripciones del servicio.

![kidtrack-subscription-payment](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-subscription-payment-ddd.puml)

**Shared — Componentes técnicos compartidos**

El diagrama de clases de Shared muestra elementos reutilizables para construir respuestas REST, transformar errores, manejar excepciones y configurar aspectos de infraestructura, como el acceso web, la persistencia y la localización de mensajes.

Shared se presenta aquí como un módulo de soporte técnico, no como un bounded context de negocio independiente. Por ello, su contenido no se limita a Value Objects ni debe identificarse en su totalidad como un Shared Kernel de dominio.

La inclusión de un tipo de dominio en el Shared Kernel requiere justificar que varios contextos necesitan compartir su significado y sus reglas. El diagrama de soporte técnico presentado a continuación no constituye, por sí solo, un inventario de esos tipos de dominio.

![kidtrack-shared](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/upc-pre-202610-1asi0729-11896-fivetech/saferoute-platform/refs/heads/develop/saferoute-platform/docs/java-saferoute-shared-ddd.puml)

<br><br><br><br>

### 4.8. Database Design
**- Identity & Access Management (IAM)**

Este bounded context reúne las responsabilidades de identificación de usuarios y control de acceso a KidTrack. Las credenciales se almacenan en `users`, donde `organization_id` establece la organización a la que pertenece cada cuenta dentro del modelo multi-tenant. El catálogo `roles` define los roles disponibles, mientras que `user_roles` relaciona las cuentas con dichos roles mediante una asociación de muchos a muchos. Esta organización permite administrar los niveles de acceso mediante un esquema RBAC.

**Tabla: users**

| Atributo | Tipo |
|-----------------|--------------|
| id | BIGINT (PK) |
| organization_id | VARCHAR(64) |
| username | VARCHAR(50) |
| password | VARCHAR(120) |
| created_at | DATETIME(6) |
| updated_at | DATETIME(6) |

**Métodos (API REST)**

| Método | Descripción |
|-----------------------------|------------------------------------------|
| RegisterUser() | Registra un nuevo usuario en la plataforma. |
| AuthenticateUser() | Autentica al usuario con sus credenciales. |
| GetUserById() | Retorna los detalles de un usuario. |

---

**Tabla: roles**

| Atributo | Tipo |
|----------|-------------|
| id | BIGINT (PK) |
| name | ENUM |

**Métodos (API REST)**

| Método | Descripción |
|----------------|------------------------------------|
| GetAllRoles() | Retorna la lista de roles del sistema. |

---

**Tabla: user_roles**

| Atributo | Tipo |
|----------|-------------|
| user_id | BIGINT (PK, FK) |
| role_id | BIGINT (PK, FK) |

**Métodos (API REST)**

| Método | Descripción |
|----------------|------------------------------------|
| AssignRoleToUser() | Asigna un rol específico a un usuario. |

---

**- Subscription & Plan Management**

Este bounded context organiza la información comercial de los planes, las suscripciones y sus pagos. En `plans` se definen las categorías de servicio, sus límites operativos y el precio correspondiente. Cada registro de `subscriptions` relaciona una organización con el plan seleccionado e incorpora el estado y las fechas de vigencia de la suscripción. Por su parte, `payments` conserva los datos de las transacciones asociadas, como proveedor, moneda, importe, estado, identificador externo y motivo de fallo cuando corresponda.

**Tabla: plans**

| Atributo | Tipo |
|-------------|---------------|
| id | INT (PK) |
| plan_tier | VARCHAR(20) |
| max_routes | INT |
| max_drivers | INT |
| price | DECIMAL(10,2) |

**Métodos (API REST)**

| Método | Descripción |
|---------------------------|----------------------------------------------|
| GetAllPlans() | Retorna todos los planes disponibles. |
| GetPlanById() | Retorna el detalle de un plan. |

---

**Tabla: subscriptions**

| Atributo | Tipo |
|-----------------|-------------|
| id | CHAR(36) (PK) |
| organization_id | VARCHAR(64)|
| plan_id | INT (FK) |
| state | VARCHAR(20) |
| start_date | DATETIME |
| end_date | DATETIME |

**Métodos (API REST)**

| Método | Descripción |
|-------------------|----------------------------------------------|
| CreateSubscription() | Crea una nueva suscripción para una organización. |
| CancelSubscription() | Cancela la suscripción activa. |

---

**Tabla: payments**

| Atributo | Tipo |
|-----------------|-------------|
| id | VARCHAR(36) (PK) |
| amount | DECIMAL(12,2) |
| confirmed_at | DATETIME(6) |
| created_at | DATETIME(6) |
| currency | VARCHAR(3) |
| external_transaction_id | VARCHAR(255) |
| failure_reason | VARCHAR(500) |
| provider | ENUM |
| status | ENUM |
| subscription_id | CHAR(36) (FK) |

**Métodos (API REST)**

| Método | Descripción |
|-------------------|----------------------------------------------|
| ProcessPayment() | Procesa un nuevo pago para una suscripción. |
| GetPaymentStatus() | Consulta el estado de un pago. |

---

**- Fleet Management**

Este bounded context reúne los datos necesarios para organizar los recorridos del servicio de transporte. La tabla `routes` almacena las rutas de cada organización junto con el vehículo asociado, la hora de salida, los días de atención, el tipo de recorrido y su estado. Los paraderos y sus coordenadas se registran en `stops`, donde `stop_order` determina la posición de cada parada dentro de la ruta. Ambas tablas permiten consultar la planificación del recorrido y la secuencia de sus paraderos.

**Tabla: routes**

| Atributo | Tipo |
|-----------------|--------------|
| id | BIGINT (PK) |
| created_at | DATETIME(6) |
| updated_at | DATETIME(6) |
| departure_time | TIME |
| name | VARCHAR(255) |
| organization_id | VARCHAR(64) |
| route_state | ENUM |
| route_type | ENUM |
| service_days | VARCHAR(255) |
| vehicle_id | BIGINT (FK) |

**Métodos (API REST)**

| Método | Descripción |
|---------------------|----------------------------------------------|
| CreateRoute() | Crea una nueva ruta de transporte. |
| UpdateRoute() | Actualiza los datos de la ruta. |
| GetRoutesByOrgId() | Retorna las rutas de una organización. |

---

**Tabla: stops**

| Atributo | Tipo |
|------------|---------------|
| id | BIGINT (PK) |
| created_at | DATETIME(6) |
| updated_at | DATETIME(6) |
| latitude | DOUBLE |
| longitude | DOUBLE |
| name | VARCHAR(255) |
| stop_order | INT |
| route_id | BIGINT (FK) |

**Métodos (API REST)**

| Método | Descripción |
|------------------------------|----------------------------------------------|
| AddStopToRoute() | Agrega un paradero a la ruta. |
| GetStopsByRouteId() | Retorna la secuencia ordenada de paraderos de una ruta. |

---

**- Trip Execution & Monitoring**

Este bounded context concentra los registros generados durante la ejecución de los viajes. Cada recorrido realizado se almacena en `trips`, que lo relaciona con una organización, una ruta y un conductor. Los campos `trip_state`, `start_time` y `end_time` describen su estado y los momentos de inicio y finalización. La participación de los estudiantes se registra en `attendances` mediante su estado de abordaje, mientras que `incidents` conserva los sucesos reportados durante el traslado. Finalmente, `trip_locations` reúne las ubicaciones GPS del vehículo junto con su velocidad, dirección y momento de registro, permitiendo consultar la trayectoria reportada.

**Tabla: trips**

| Atributo | Tipo |
|-----------------|--------------|
| id | BIGINT (PK) |
| created_at | DATETIME(6) |
| updated_at | DATETIME(6) |
| driver_id | BIGINT |
| end_time | DATETIME(6) |
| organization_id | VARCHAR(64)|
| route_id | BIGINT (FK) |
| start_time | DATETIME(6) |
| trip_state | ENUM |

**Métodos (API REST)**

| Método | Descripción |
|---------------------------------|---------------------------------------------------|
| StartTrip() | Inicia el viaje. |
| CompleteTrip() | Completa el viaje. |
| DeleteTrip() | Elimina un viaje. |
| GetAllTrips() / GetTripById() | Consultas sobre viajes de una organización. |

---

**Tabla: attendances**

| Atributo | Tipo |
|----------------|--------------|
| id | BIGINT (PK) |
| created_at | DATETIME(6) |
| updated_at | DATETIME(6) |
| boarded_at | DATETIME(6) |
| boarding_state | ENUM |
| child_id | BIGINT |
| trip_id | BIGINT (FK) |

**Métodos (API REST)**

| Método | Descripción |
|------------------------------|-------------------------------------------------|
| UpdateBoardingStatus() | Actualiza el estado de abordaje del estudiante. |
| GetAttendancesByTrip() | Obtiene la lista de asistencia de un viaje. |

---

**Tabla: incidents**

| Atributo | Tipo |
|-------------|--------------|
| id | BIGINT (PK) |
| created_at | DATETIME(6) |
| updated_at | DATETIME(6) |
| description | VARCHAR(1000) |
| reported_at | DATETIME(6) |
| trip_id | BIGINT (FK) |

**Métodos (API REST)**

| Método | Descripción |
|--------------------|-----------------------------------------|
| ReportIncident() | Registra un incidente durante el viaje. |
| GetIncidentsByTrip() | Retorna los incidentes de un viaje. |

---

**Tabla: trip_locations**

| Atributo | Tipo |
|-------------|--------------|
| id | BIGINT (PK) |
| created_at | DATETIME(6) |
| updated_at | DATETIME(6) |
| heading | DOUBLE |
| latitude | DOUBLE |
| longitude | DOUBLE |
| recorded_at | DATETIME(6) |
| speed | DOUBLE |
| trip_id | BIGINT (FK) |

**Métodos (API REST)**

| Método | Descripción |
|--------------------|-----------------------------------------|
| SendLocation() | Envía la ubicación en tiempo real del vehículo. |
| GetLatestLocation() | Retorna la última ubicación reportada. |
| GetLocationHistory() | Retorna el historial de ubicaciones del viaje. |

---

**- Notifications & Communication**

Este bounded context organiza los mensajes que KidTrack dirige a sus usuarios. La tabla `notifications` conserva el contenido de cada notificación y las referencias a la organización, usuario, viaje o destinatario que correspondan. También incluye su categoría, estado y fecha de entrega, además de los datos necesarios para controlar los reintentos: cantidad realizada, límite permitido, último intento y siguiente intento programado. El registro de los motivos de fallo permite consultar lo ocurrido cuando una comunicación no se entrega correctamente.

**Tabla: notifications**

| Atributo | Tipo |
|-----------------|--------------|
| id | VARCHAR(36) (PK) |
| category | ENUM |
| delivered_at | DATETIME(6) |
| delivery_state | ENUM |
| failure_reason | VARCHAR(500) |
| last_attempt_at | DATETIME(6) |
| max_retries | INT |
| message | VARCHAR(1000) |
| next_retry_at | DATETIME(6) |
| recipient_id | VARCHAR(64) |
| retry_count | INT |
| organization_id | VARCHAR(64) |
| trip_id | BIGINT |
| user_id | BIGINT |

**Métodos (API REST)**

| Método | Descripción |
|------------------|----------------------------------------------------|
| SendNotification() | Envía una nueva notificación. |
| GetNotificationsByUser() | Retorna el historial de notificaciones de un usuario. |

---

**- Stakeholder Management**

Este bounded context reúne las relaciones operativas y los recursos utilizados en el transporte escolar. Los vehículos de cada organización se almacenan en `vehicles`, junto con su placa, modelo, capacidad y estado. La tabla `assignments` establece qué conductor tiene a su cargo una ruta determinada. A través de `assignment_children`, cada asignación se vincula con los estudiantes correspondientes, lo que permite identificar a los niños incluidos en el recorrido asignado.

**Tabla: assignments**

| Atributo | Tipo |
|-----------|--------------|
| id | BIGINT (PK) |
| created_at | DATETIME(6) |
| updated_at | DATETIME(6) |
| driver_id | BIGINT |
| route_id | BIGINT (FK) |

**Métodos (API REST)**

| Método | Descripción |
|-------------------------|-----------------------------------------------|
| CreateAssignment() | Crea una asignación de conductor a ruta. |

---

**Tabla: assignment_children**

| Atributo | Tipo |
|---------------|--------------|
| assignment_id | BIGINT (FK) |
| child_id | BIGINT |

**Métodos (API REST)**

| Método | Descripción |
|----------------|------------------------------------------------------|
| AddChilresourceAssignment() | Asocia un estudiante a una asignación de ruta. |
| RemoveChildFromAssignment() | Desvincula un estudiante de una asignación. |

---

**Tabla: vehicles**

| Atributo | Tipo |
|-----------------|--------------|
| id | BIGINT (PK) |
| created_at | DATETIME(6) |
| updated_at | DATETIME(6) |
| capacity | INT |
| model | VARCHAR(255) |
| organization_id | VARCHAR(64) |
| plate | VARCHAR(255) |
| status | ENUM |

**Métodos (API REST)**

| Método | Descripción |
|-------------------------------|------------------------------------------|
| RegisterVehicle() | Registra un nuevo vehículo. |
| GetVehiclesByOrganization() | Retorna los vehículos de una organización. |
#### 4.8.1. Database Diagrams

**Estrategia de identidad y referencias**

El esquema presentado constituye el diseño previsto para la implementación del backend en el Sprint 3.

Los usuarios y viajes utilizan identificadores numéricos BIGINT. Por ello, los campos que referencian directamente a estas entidades, como notifications.user_id y notifications.trip_id, emplean el mismo tipo.

Las suscripciones utilizan identificadores CHAR(36), y payments.subscription_id conserva ese tipo para mantener la correspondencia con subscriptions.id. Las referencias a organizaciones se representan uniformemente mediante VARCHAR(64).

En esta propuesta, organization_id se considera una referencia lógica entre contextos, no una clave foránea física. Su existencia y la pertenencia de los recursos a la organización deberán validarse mediante el contexto propietario al implementar los servicios. Las relaciones identificadas como FK deberán especificar una tabla y columna de destino y utilizar tipos compatibles.

Los Value Objects de identidad encapsulan y validan los identificadores del dominio. Su uso no sustituye las restricciones de base de datos ni las validaciones de referencias entre contextos.

Esta sección presenta los diagramas del diseño de base de datos previsto para KidTrack. Las representaciones describen las tablas, atributos y relaciones propuestas por contexto; no constituyen evidencia de una base de datos desplegada ni de endpoints implementados. La implementación del Sprint 3 deberá mantener consistencia entre este diseño, las entidades del backend y las migraciones del esquema. En cada representación visual se exponen las entidades persistentes con sus respectivas tablas, atributos, tipados, claves primarias y foráneas, además de los vínculos cardinales que las conectan. Asimismo, evidencian de qué forma cada dominio preserva su autonomía funcional mientras se articula mediante identificadores transversales tales como `organization_id`, `route_id`, `trip_id`, `user_id` y demás claves de asociación.

![DataBase](./assets/images/ChapterIV/DataBase.png)

**Identity and Access Management (IAM)**

El modelo de IAM articula la autenticación, las identidades de usuario y los mecanismos de autorización de la plataforma. La entidad `users` resguarda las credenciales y la información principal de acceso, vinculando cada perfil a su respectiva entidad corporativa a través de `organization_id`. El catálogo de privilegios y niveles de acceso se define en la tabla `roles`, mientras que la entidad asociativa `user_roles` establece una relación de varios a varios para conceder múltiples perfiles a un solo usuario. Este esquema garantiza un control de accesos flexible y una adecuada segmentación de permisos.

![DataBase](./assets/images/ChapterIV/DbIAM.png)

---

**Subscription**

El esquema de Subscription administra el modelo de negocio, la facturación y la vigencia del servicio. La entidad `plans` actúa como catálogo de tarifas, configurando el costo económico y las restricciones operativas asociadas a cada modalidad. Por su parte, `subscriptions` conecta a una organización con el plan contratado, dando seguimiento al estado del servicio y su periodo de validez. Finalmente, la tabla `payments` audita la facturación derivada de cada suscripción, capturando datos sobre la pasarela de pagos, el estado del cobro, la moneda, el importe total y las eventuales fallas detectadas en la transacción.

![DataBase](./assets/images/ChapterIV/DbSubscription.png)

---

**Fleet**

El modelo de Fleet estructura la programación logística y la configuración previa de las rutas. La entidad `routes` registra los trayectos configurados para una organización, incluyendo atributos de estado, tipología, itinerario de salida, días operativos y la unidad asignada. La tabla `stops`, dependiente de `routes`, define cada paradero mediante geolocalización (coordenadas) y un orden secuencial dentro de la ruta. Gracias a esta arquitectura, es posible definir el recorrido global a partir de una sucesión ordenada de puntos de parada.

![DataBase](./assets/images/ChapterIV/DbFleet.png)

---

**Trip**

El esquema de Trip contempla el monitoreo y el desarrollo operativo en tiempo real de los recorridos planificados. La tabla `trips` consolida las ejecuciones diarias, asociando cada viaje con la organización, la ruta y el conductor designado. Alrededor de esta entidad gravitan `attendances`, que supervisa la subida de los estudiantes; `incidents`, encargada de registrar anomalías durante el trayecto; y `trip_locations`, que almacena la traza GPS transmitida durante el recorrido. Esta distribución facilita tanto el seguimiento en vivo como la auditoría e historial de cada operación.

![DataBase](./assets/images/ChapterIV/DbTrip.png)

---

**Notifications**

El modelo de Notifications gestiona los flujos de mensajería e interacciones salientes emitidas por el sistema. La entidad `notifications` conserva el historial de alertas despachadas a los usuarios, vinculándolas a una organización y, cuando aplique, a un viaje concreto. Adicionalmente, audita el estado de entrega, el tipo de notificación, la cantidad de reintentos, el historial de transmisiones y los posibles errores de entrega. Con esto, la plataforma garantiza la trazabilidad del envío y la gestión efectiva de reintentos ante fallos en la comunicación.

![DataBase](./assets/images/ChapterIV/DbNotifications.png)

---

**Stakeholder**

El esquema de Stakeholder organiza el inventario de activos y la asignación de actores operativos. La tabla `vehicles` gestiona el parque automotor de cada organización, detallando capacidad de pasajeros, placa, modelo y disponibilidad. La entidad `assignments` conecta a un conductor con una ruta dada, delegando la responsabilidad de la operación. Por último, la tabla `assignment_children` asocia los estudiantes a una asignación en particular, funcionando como conector entre los conductores/rutas y los menores transportados.

## ![DataBase](./assets/images/ChapterIV/DbStakeHolder.png)


## Capítulo V: Product Implementation, Validation & Deployment

### 5.1. Software Configuration Management

La gestión de configuración de KidTrack establece cómo el equipo StackForge organiza sus herramientas, controla los cambios y prepara las versiones del producto. Estas convenciones permiten trabajar sobre el informe, la Landing Page, la aplicación web y los servicios RESTful manteniendo coherencia entre los requisitos y la implementación.


#### 5.1.1. Software Development Environment Configuration

El entorno de KidTrack contempla actividades de planificación, requisitos, diseño, programación, pruebas y publicación. Las versiones concretas de las herramientas se registrarán en los repositorios de software para que los integrantes utilicen un entorno compatible.

##### Project Management & Requirements Management

| Herramienta | Uso en KidTrack | Referencia |
| :--- | :--- | :--- |
| Trello | Organizar el Product Backlog mediante tarjetas con ID, descripción, criterios de aceptación y Story Points. El tablero se complementa con la tabla del informe. | [Trello](https://trello.com/) |
| Git y GitHub | Registrar modificaciones, mantener ramas y revisar propuestas de integración mediante Pull Requests. | [Git — descarga](https://git-scm.com/downloads), [GitHub](https://github.com/) |
| UXPressia | Elaborar las personas, mapas de empatía, journeys e Impact Maps vinculados con los requisitos del servicio. | [UXPressia](https://uxpressia.com/) |

##### Product UX/UI Design

| Herramienta | Uso en KidTrack | Referencia |
| :--- | :--- | :--- |
| Figma | Diseñar wireframes, mock-ups y prototipos de la Landing Page y la aplicación, considerando escritorio y dispositivos móviles. | [Figma](https://www.figma.com/) |
| Miro | Representar el Big Picture Event Storming del transporte escolar y sus eventos de negocio. | [Miro](https://miro.com/) |

##### Software Development & Testing

| Tecnología o herramienta | Propósito en el proyecto | Referencia |
| :--- | :--- | :--- |
| IntelliJ IDEA | Entorno propuesto para desarrollar y depurar los servicios Java. | [IntelliJ IDEA — descarga](https://www.jetbrains.com/idea/download/) |
| HTML5, CSS3 y JavaScript | Construir el contenido, la presentación y las interacciones de la Landing Page estática. | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web) |
| Angular y TypeScript | Implementar la aplicación web y organizar sus componentes, servicios y rutas según las funciones de KidTrack. | [Angular](https://angular.dev/), [TypeScript](https://www.typescriptlang.org/) |
| Angular Material | Mantener componentes visuales coherentes con Material Design en la aplicación. | [Angular Material](https://material.angular.dev/) |
| Node.js y npm | Instalar dependencias y ejecutar los scripts de desarrollo y compilación del frontend. | [Node.js — descarga](https://nodejs.org/en/download) |
| Java y Spring Boot | Desarrollar la RESTful API para usuarios, rutas, viajes, asistencia y comunicación del servicio. | [JDK — descarga](https://jdk.java.net/), [Spring Boot](https://spring.io/projects/spring-boot) |
| Spring Data JPA y MySQL | Implementar la persistencia de las entidades del dominio en una base de datos relacional. | [Spring Data JPA](https://spring.io/projects/spring-data-jpa), [MySQL — descarga](https://dev.mysql.com/downloads/) |
| Leaflet | Representar las rutas, sus paradas y la ubicación disponible del viaje. | [Leaflet](https://leafletjs.com/) |
| Pruebas de Spring Boot y del frontend | Verificar reglas de negocio, servicios e interacciones relevantes mediante las herramientas declaradas en los manifiestos de cada repositorio. | [Pruebas en Spring Boot](https://docs.spring.io/spring-boot/reference/testing/index.html), [Pruebas en Angular](https://angular.dev/guide/testing) |


##### Software Documentation & Deployment

| Herramienta | Uso previsto | Referencia |
| :--- | :--- | :--- |
| Markdown en GitHub | Mantener el informe y las instrucciones de cada repositorio. | [Documentación de GitHub](https://docs.github.com/) |
| OpenAPI y Swagger UI | Describir los contratos de la API y permitir su consulta y prueba interactiva. Swagger UI documenta los servicios; no ejecuta ni hospeda el backend Java. | [Swagger UI](https://swagger.io/open-source/swagger-ui/) |
| GitHub Pages | Servicio utilizado para publicar la Landing Page estática. | [GitHub Pages](https://docs.github.com/en/pages) |
| Azure Static Web Apps | Servicio utilizado para publicar la aplicación web Angular. | [Azure Static Web Apps — documentación](https://learn.microsoft.com/en-us/azure/static-web-apps/overview) |
| Azure App Service | Servicio utilizado para ejecutar el backend (Java y Spring Boot) junto con la base de datos MySQL. | [Azure App Service — documentación](https://learn.microsoft.com/en-us/azure/app-service/overview) |


#### 5.1.2. Source Code Management

KidTrack utiliza Git para controlar versiones y GitHub para alojar los repositorios y revisar las contribuciones de StackForge. El informe conserva las decisiones y evidencias; los repositorios de software contienen el código, la configuración y las pruebas correspondientes a cada producto.

| Recurso | Ubicación |
| :--- | :--- |
| Organización | [StackForge](https://github.com/upc-pre-202620-1asi0729-7800-stackforge) |
| Informe | [kidtrack-report](https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-report) |
| Landing Page | [kidtrack-landingpage](https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website.git)  |
| Frontend Web Application | [kidtrack-webapp](https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp.git) |
| Backend Web Application | [kidtrack-platform](https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform.git) |

##### Flujo de ramas

El equipo aplicará GitFlow con las siguientes convenciones:

| Rama | Origen y destino | Propósito y ejemplo |
| :--- | :--- | :--- |
| `main` | Recibe versiones revisadas desde una release y correcciones urgentes. | Conservar las versiones estables de cada producto. |
| `develop` | Integra features y recibe las correcciones de releases y hotfixes. | Reunir el avance antes de preparar una versión estable. |
| `feature/<description>` | Se crea desde `develop` y vuelve a `develop` mediante un PR. | Una rama por funcionalidad o sección: `feature/student-management` o `feature/chapter-5-configuration-management`. |
| `release/<version>` | Se crea desde `develop`; al cerrarse se integra en `main` y sus ajustes regresan a `develop`. | Preparar una entrega, por ejemplo `release/0.1.0`, sin incorporar nuevas funcionalidades ajenas al cierre. |
| `hotfix/<version>-<description>` | Se crea desde `main`; su corrección se integra en `main` y `develop`, o en la release activa cuando corresponda. | Resolver un problema crítico de una versión publicada, por ejemplo `hotfix/0.1.1-login-validation`. |

Los nombres nuevos usarán palabras en inglés separadas por guiones y evitarán espacios. Las ramas existentes conservarán su nombre hasta terminar el trabajo para no interrumpir las contribuciones abiertas. En el informe, las features identifican capítulos o bloques; en el software, capacidades del producto.

Cada integrante comprobará sus cambios antes de abrir un Pull Request. La revisión verificará el alcance, los conflictos y la coherencia con los requisitos; se ejecutarán las comprobaciones aplicables al producto. La política del equipo es no realizar cambios directos en `main` y trabajar las funcionalidades fuera de `develop`. La protección automática de estas ramas y sus reglas de revisión deberá configurarse y evidenciarse; no se considera habilitada solamente por describirla en el informe.

##### Cumplimiento del flujo y desviaciones registradas

El equipo contrastó la política anterior con el historial real de cada repositorio. El resultado completo por producto se presenta en la matriz de la sección 5.2.4.8; aquí se resume qué parte siguió el flujo colaborativo, dónde hubo desviaciones y cómo se compensaron.

| Producto | Integración mediante Pull Request | Desviación | Motivo | Control compensatorio |
| :--- | :--- | :--- | :--- | :--- |
| Informe | PR #1 a #87, una rama `feature/*` por capítulo o sprint, integradas a `develop` y luego a `main`. | Ninguna relevante. | — | Revisión del PR antes de integrar. |
| Landing Page | PR #1 a #10 (features, releases `develop → main` y video About-the-Product). | Ninguna relevante. | — | Publicación automática en GitHub Pages solo desde `main`. |
| FrontEnd (Sprint 2) | PR #1 a #8 por bounded context y PR #9 como release a `main`. | Ninguna relevante. | — | Revisión del PR antes de integrar. |
| FrontEnd (Sprints 3 y 4) | — | Commits directos en `main`. | Al conectar el FrontEnd con el backend se corrigieron rutas y contratos en ciclos cortos, y en el Sprint 4 un solo integrante concentró la integración. | Cada commit conserva su autor; el workflow de despliegue en Azure compila la aplicación en cada cambio y falla si no compila. |
| Web Services (Sprints 3 y 4) | — | Commits directos en `develop` y `main`. | El backend se construyó en paralelo con el despliegue en Azure y se priorizó tener la API publicada para el FrontEnd. | Pruebas automáticas de aceptación por historia (sección 5.2.4.3) y despliegue automático con GitHub Actions. |

El equipo reconoce que los controles compensatorios no reemplazan la revisión entre pares que aporta un Pull Request. Como acción correctiva para las siguientes iteraciones se acordó: (1) proteger `main` y `develop` en los repositorios del FrontEnd y de los Web Services para exigir un Pull Request con al menos una aprobación, (2) exigir que las pruebas automáticas pasen antes de integrar y (3) mantener esta tabla actualizada con el historial real de cada repositorio.

**Balance del cumplimiento del flujo de trabajo**

| Aspecto | Resultado |
| :--- | :--- |
| Se cumplió | Ramas por funcionalidad y Pull Requests en el informe (PR #1 a #87), en la Landing Page (PR #1 a #12) y en el FrontEnd del Sprint 2 (PR #1 a #9); Conventional Commits en los mensajes. |
| No se cumplió | Integración sin Pull Request en los Web Services (Sprints 3 y 4) y en el FrontEnd (Sprints 3 y 4), por lo que esos cambios no tuvieron revisión entre pares registrada. |
| Controles compensatorios | Pruebas automáticas de aceptación, compilación y despliegue automáticos con GitHub Actions, y autoría registrada en cada commit. |
| Acción correctiva aplicada | Las correcciones finales del FrontEnd y de la Landing Page volvieron a integrarse con ramas `fix/*` y Pull Requests, y su publicación en `main` se hizo mediante un Pull Request de release (FrontEnd PR #11, Landing Page PR #12). |

La aplicación de este acuerdo ya se refleja en el cierre del proyecto: las correcciones derivadas de la validación con usuarios (sección 5.3.5) se trabajaron en ramas `fix/*` creadas desde `develop` y se integraron mediante Pull Request, el #11 en la Landing Page y el #10 en el FrontEnd, retomando el flujo de GitFlow en el repositorio del FrontEnd.

##### Conventional Commits

Los mensajes se escribirán en inglés con el formato `type(scope): description`; el alcance es opcional. Se utilizarán `feat` para funcionalidades, `fix` para errores, `docs` para documentación, `style` para cambios de formato sin modificación de comportamiento, `refactor` para reorganización interna, `test` para pruebas, `build` para dependencias o compilación, `ci` para automatizaciones y `chore` para mantenimiento. Un cambio visual funcional no se clasifica automáticamente como `style`.



##### Versionado de entregas

Se adoptará Semantic Versioning con el formato `MAJOR.MINOR.PATCH`. Para una API estable, una modificación incompatible incrementa MAJOR; una funcionalidad compatible, MINOR; y una corrección compatible, PATCH. Durante el desarrollo inicial se pueden utilizar versiones `0.y.z`, dejando documentados los cambios de contrato. Una secuencia ilustrativa es `0.1.0`, `0.2.0` y `0.2.1`; estos valores no representan releases ya publicadas.

Cada repositorio tendrá su propio historial de versiones. Al cerrar una release se creará una etiqueta, por ejemplo `v0.1.0`, y una descripción de sus cambios. En el informe, las versiones identificarán revisiones de entregables y no se equipararán automáticamente a la versión de la API.

Referencias: [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/), [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), [Semantic Versioning](https://semver.org/).

#### 5.1.3. Source Code Style Guide & Conventions

Los identificadores del código se redactarán en inglés y utilizarán términos consistentes con el Ubiquitous Language de KidTrack. Se distinguirá una `Route`, que define el recorrido, de un `Trip`, que representa su ejecución. Los comentarios explicarán decisiones o restricciones relevantes, sin repetir instrucciones evidentes. El informe y los criterios de aceptación podrán redactarse en español, mientras que los productos ofrecerán inglés por defecto y español latinoamericano según el alcance definido.

##### Landing Page: HTML, CSS y JavaScript

Se utilizará HTML semántico, una estructura de encabezados coherente y etiquetas accesibles en formularios. Las clases CSS usarán `kebab-case`, como `plan-card`, y los identificadores HTML seguirán una convención única, por ejemplo `registration-form`. Las variables y funciones JavaScript usarán `camelCase`, como `selectedLanguage` o `changeLanguage()`. Los archivos tendrán nombres descriptivos en `kebab-case` y extensiones `.html`, `.css` y `.js`.

Se evitará depender únicamente del color para comunicar estados. Los textos traducibles se separarán de la lógica para mantener consistencia entre idiomas.

Referencia: [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html).

##### Frontend Web Application: Angular y TypeScript

El código se organizará por áreas funcionales del dominio, manteniendo próximas sus vistas, modelos y servicios. Se evitará concentrar todas las funcionalidades en un único componente. Se adoptará una convención homogénea de archivos dentro del repositorio, sin mezclar patrones por preferencia individual.

| Elemento | Convención | Ejemplo |
| :--- | :--- | :--- |
| Clases, componentes, servicios e interfaces | `PascalCase` | `TripMap`, `AttendanceService`, `Student` |
| Variables, propiedades y métodos | `camelCase` | `selectedTrip`, `attendanceService`, `loadStudents()` |
| Archivos y carpetas | `kebab-case` | `trip-map.ts`, `attendance-service.ts` |
| Constantes inmutables de configuración | `UPPER_SNAKE_CASE` cuando corresponda | `DEFAULT_LANGUAGE` |

El nombre de una clase de servicio comienza con mayúscula; su instancia o propiedad utiliza minúscula inicial. Las interfaces no necesitan un prefijo `I`. Se usarán tipos explícitos en los contratos y se evitará `any` cuando el modelo pueda definirse. Los servicios encapsularán el acceso HTTP y las vistas comunicarán los errores sin presentar operaciones fallidas como exitosas.

Referencias: [Angular Style Guide](https://angular.dev/style-guide), [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html).

##### Backend: Java y Spring Boot

Las clases e interfaces usarán `PascalCase`, los métodos y variables `camelCase`, las constantes `UPPER_SNAKE_CASE` y los paquetes nombres en minúsculas separados por puntos. La estructura distinguirá dominio, aplicación, infraestructura e interfaces, de acuerdo con la arquitectura adoptada. Los controladores traducirán las solicitudes HTTP; las reglas del servicio se mantendrán fuera de ellos cuando pertenezcan al dominio o a la aplicación.

Los recursos REST utilizarán nombres en inglés, normalmente sustantivos en plural y palabras separadas por guiones, como `/api/v1/trips` o `/api/v1/trips/{tripId}/location-updates`. Los códigos HTTP y los errores se documentarán en OpenAPI. Los permisos se comprobarán en el backend, sin depender de filtros o restricciones visuales del cliente.

Referencias: [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html), [Spring Boot Reference](https://docs.spring.io/spring-boot/reference/index.html).

##### Criterios de aceptación

Cada escenario utilizará `Given`, `When` y `Then` para expresar contexto, acción y resultado observable. Se mantendrá la correspondencia con los IDs US/TS del informe. Los criterios no se escribirán como secuencias de clics ni dependerán de posiciones o colores de controles.

Referencia: [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/).

#### 5.1.4. Software Deployment Configuration

El despliegue de **KidTrack** comprende tres componentes principales: la **Landing Page** estática, la **Aplicación Web** (*frontend* en Angular) y los servicios *backend* (**Web Services** en Java y Spring Boot), alojados en **Microsoft Azure** y respaldados por sus respectivos repositorios. La operación del sistema contempla los roles de **Administrador**, **Conductor** y **Apoderado**, manteniendo en el alcance base del **MVP** la gestión de rutas y paradas, *checklist* de abordaje, estado del trayecto, historial y reporte de incidencias, mientras que el rastreo GPS continuo en tiempo real corresponde a planes superiores.

##### Despliegue de Landing Page

La **Landing Page** se aloja en **GitHub Pages** a partir del repositorio del proyecto, sirviendo los archivos HTML, CSS, JavaScript, traducciones (*i18n*) y recursos estáticos.

1. Confirmar el repositorio de la *Landing Page* e integrar la versión revisada en la rama principal correspondiente.
2. Comprobar `index.html`, las rutas relativas y la carga de imágenes, estilos, enlaces legales y traducciones (*i18n*).
3. Verificar el flujo de publicación en **GitHub Pages** y comprobar que el despliegue finalice sin errores de compilación o rutas.
4. Abrir la URL pública asignada y verificar navegación, selector de idioma y enlaces de acceso desde escritorio y móvil.
5. Mantener actualizadas la URL pública, el repositorio y las evidencias de publicación en la documentación del proyecto.

**URL pública:** 
[Landing page](https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/).

##### Despliegue de Frontend Web Application

La **Aplicación Web** (*frontend* en Angular) se publica en **Azure Static Web Apps**, conectándose con los servicios *backend* publicados y adaptando sus vistas a los roles de **Administrador**, **Conductor** y **Apoderado**.

1. Verificar el repositorio del *frontend*, su versión de Node.js y los scripts declarados en `package.json`.
2. Instalar las dependencias con el archivo de bloqueo del proyecto y ejecutar la compilación de producción.
3. Confirmar la configuración de compilación y la carpeta real de salida definida por Angular en **Azure Static Web Apps**.
4. Configurar la URL pública del *backend* mediante el mecanismo de entorno del *frontend*, evitando incluir secretos sensibles en el código del navegador.
5. Configurar el *fallback* de navegación a `index.html` para rutas internas de la SPA y verificar su recarga directa.
6. Validar la publicación comprobando autenticación, permisos por rol, flujos del **MVP** (gestión de rutas, *checklist* de abordaje, estado del trayecto, historial e incidencias), llamadas a la API y recursos estáticos.

**URL pública:** [Webapp](https://victorious-tree-02a19840f.6.azurestaticapps.net).

Referencia de configuración: [Azure Static Web Apps](https://learn.microsoft.com/en-us/azure/static-web-apps/overview).

##### Despliegue de Backend Services

Los servicios *backend* (**Web Services**) están implementados con **Java** y **Spring Boot**, ejecutándose en **Azure App Service** con base de datos **MySQL** y documentación interactiva mediante **Swagger/OpenAPI**.

1. Verificar la compatibilidad con la versión de Java declarada en el proyecto y el plan configurado en **Azure App Service**.
2. Configurar la conexión a **MySQL** (host, base de datos, usuario y contraseña) mediante variables de entorno en la plataforma de despliegue.
3. Ejecutar las pruebas y empaquetar el servicio con Maven utilizando el *wrapper* del proyecto (`./mvnw clean verify` en Unix/macOS o `mvnw.cmd clean verify` en Windows).
4. Publicar el artefacto ejecutable o contenedor en **Azure App Service**, configurando perfil de ejecución, puerto, HTTPS y secretos de autenticación (JWT).
5. Aplicar la creación o migración del esquema de base de datos y comprobar la conectividad sin credenciales de desarrollo en producción.
6. Configurar los orígenes CORS autorizados para la **Aplicación Web** publicada y verificar *endpoints* públicos y protegidos junto con operaciones persistentes.
7. Comprobar la especificación **OpenAPI** y **Swagger UI** en las rutas habilitadas y mantener registradas las URLs y evidencias de despliegue en el informe.

Referencia: [Despliegue de Spring Boot en la nube](https://docs.spring.io/spring-boot/how-to/deployment/cloud.html).


### 5.2. Landing Page, Services & Applications Implementation

#### 5.2.1. Sprint 1

El primer sprint se orienta a una versión inicial de la Landing Page que explique el propósito de KidTrack y permita conocer el servicio.

##### 5.2.1.1. Sprint Planning 1

| Sprint # | Sprint 1 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-09-13 |
| Time | 9:00 PM |
| Location | Microsoft Teams, Google Meet y sesiones vía Discord |
| Prepared By | Ortega Quintana, Jose Zacarias |
| Attendees (to planning meeting) | Chamorro Salvador/De la Cruz De los Santos, Mathias Marcelo/Ramirez Ruiz, Nickolas/Ortega Quintana, Jose Zacarias/Su Caletti Eddo|
| Sprint 0 Review Summary | No aplica |
| Sprint 0 Retrospective Summary | No aplica  |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | **Nuestro enfoque** es ofrecer una Landing Page pública que permita a los transportistas escolares y a los padres o apoderados conocer la propuesta de valor de KidTrack, identificar las funcionalidades y roles disponibles, comparar los planes de membresía y entender cómo iniciar el uso del servicio. **Consideramos que esto les permitirá**  evaluar si KidTrack responde a sus necesidades y conocer como acceder al servicio. **Lo confirmaremos cuando** al finalizar el Sprint los usuarios puedan completar satisfactoriamente los siguientes seis recorridos en la Landing Page: Visualizar una sección inicial con información introductoria de la aplicación, visualizar las funcionalidades principales de la aplicación,visualizar los roles que participan en la aplicación, visualizar y comparar los planes de membresía disponibles, visualizar el flujo de funcionamiento de la aplicación y llegar a una sección final donde puedan iniciar sesión o adquirir un plan, teniendo en cuenta que en esta etapa, las acciones de registro, inicio de sesión y contratación de planes serán únicamente visuales, debido a que el desarrollo del frontend y backend funcional aún no forma parte del alcance de este Sprint.  |
| Sprint 1 Velocity | El alcance seleccionado comprende 21 Story Points. |
| Sum of Story Points | 21 Story Points, correspondientes a US23 (2), US24 (3), US25 (3), US26 (3), US27 (3), US33 (2) y TS5 (5)|


#### 5.2.1.2. Aspect Leaders and Collaborators

De acuerdo a la especialización de cada integrante en la esquematización del proyecto, se presenta la Leadership-and-Collaboration Matrix (LACX):<table>

| Team Member (Last Name, First Name) | GitHub Username | UX/UI Design (L/C) | Landing Page (L/C) | Documentation (L/C) |
| ----------------------------------- | --------------- | ------------------ | ------------------ | ------------------- |
| De La Cruz, Mathias Marcelo         | Dela050406      | C                  | L                  | C                   |
| Ortega Quintana, José Zacarías      | AgoxX61         | L                  | C                  | C                   |
| Su Caletti, Eddo                    | Asalreon520     | C                  | L                  | C                   |
| Ramirez Ruiz, Nickolas              | Bynickram02     | C                  | C                  | C                   |
| Chamorro Acero,Salvador Edward      | SALVA1704       | C                  | C                  | L                   |

##### 5.2.1.3. Sprint Backlog 1
El objetivo del Sprint 1 fue el desarrollo y despliegue de la Landing Page bilingüe (ES/EN) orientado a los segmentos objetivos: padres de familia y conductores.

![Sprint Backlog 1](assets/images/Chapter-5/Sprint1/Sprint-Backlog-1.png)

**URL del Board:** [KidTrack - Sprint 1](https://trello.com/b/SUgGiFTd/kidtrack)

| Sprint #       | Sprint 1                |                      |                                              |                                                                                        |                        |                 |            |
| :------------- | :---------------------- | :------------------- | :------------------------------------------- | :------------------------------------------------------------------------------------- | :--------------------- | :-------------- | :--------- |
| **User Story** |                         | **Work-Item / Task** |                                              |                                                                                        |                        |                 |            |
| **Story Id**   | **Story Title**         | **Task Id**          | **Task Title**                               | **Task Description**                                                                   | **Estimation (Hours)** | **Assigned To** | **Status** |
| TS5 | Soporte i18n de la Landing Page | T01 | Configurar Vue-i18n | Configurar Vue-i18n dentro del proyecto. | 2 | Matias | Done |
|   |   | T02 | Crear diccionario en español | Definir los textos de la Landing Page en español. | 1 | Salvador | Done |
|   |   | T03 | Crear diccionario en inglés | Definir las traducciones de la Landing Page en inglés. | 2 | Salvador | Done |
|   |   | T04 | Persistir idioma seleccionado | Guardar la preferencia de idioma del visitante para conservarla al recargar la página. | 2 | Matias | Done |
|  |   | T05 | Definir traducción de respaldo en inglés | Usar la traducción en inglés cuando falte una clave en el idioma seleccionado. | 1 | Matias | Done |
| US23 | Visualización de Hero | T01 | Estructura base de la landing page | Configurar la estructura inicial de la landing page principal. | 1 | Nickolas | Done |
|   |   | T02 | Implementar sección hero | Incorporar la información principal de KidTrack y su propuesta de seguridad en el transporte escolar. | 2 | Nickolas | Done |
| US24 | Navegación de Funciones | T01 | Estructurar sección de funcionalidades | Implementar la estructura inicial de la sección de funcionalidades. | 1 | Jose | Done |
|   |   | T02 | Implementar cards de funcionalidades | Incorporar cards explicando las capacidades de monitoreo y gestión de la plataforma. | 2 | Jose | Done |
| US25 | Detalle de Roles | T01 | Estructurar sección de roles del sistema | Implementar la estructura inicial de la sección de roles. | 1 | Nickolas | Done |
|  |   | T02 | Implementar cards de roles | Incorporar cards con los beneficios y funciones de padre, conductor y administrador. | 2 | Nickolas | Done |
| US26 | Consulta de Precios | T01 | Estructurar sección de planes | Implementar la estructura inicial de la sección de planes. | 1 | Edo | Done |
|   |   | T02 | Implementar cards de planes Básico, Intermedio y Completo | Agregar cards con la información de cada plan y un botón para seleccionarlo. | 3 | Edo | Done |
|   |  | T03 | Mostrar precios en dolares con descuento anual | Presentar los importes en soles peruanos y aplicar el 20 % de descuento a la modalidad anual. | 2 | Edo | Done |
| US27 | Selección de Idioma | T01 | Implementar botón de selección de idioma | Agregar el botón de cambio de idioma ES/EN en la interfaz. | 2 | Jose | Done |
| |   | T02 | Definir inglés como idioma predeterminado | Usar inglés en la primera visita sin preferencia guardada. | 1 | Jose | Done |
|   |   | T03 | Aplicar idioma de respaldo | Usar inglés cuando la preferencia guardada corresponda a un idioma no soportado. | 1 | Jose | Done |
| US33 | Diseño Adaptable e i18n | T01 | Aplicar tipografía y guía de estilos del modelo de negocio | Aplicar tipografías, colores y diseños, y comprobar que el responsive funciona correctamente. | 2 | Salvador | Done |
|  |   | T02 | Ajustar contenido traducido en móvil | Mantener legible el texto traducido que ocupa más espacio en pantallas pequeñas. | 2 | Salvador | Done |
|   |   | T03 | Adaptar navegación y tamaño de fuente | Conservar el idioma al cambiar la orientación y permitir leer el texto con fuente ampliada sin recortes. | 1 | Salvador | Done |

##### 5.2.1.4. Development Evidence for Sprint Review

Durante el Sprint 1, el equipo realizó commits sobre el repositorio de la landing page con el objetivo de satisface el sprint 1 goal.

| Repository | Branch | Commit Id | Commit Message | Committed By | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| kidtrack-website | main | 480e3f7 | Initial commit | Bynickram02 | 2026-09-03 |
| kidtrack-website | feature/Nav-layout-base | 0893966 | feat: add nav and layout base markup | Dela0405 | 2026-09-12 |
| kidtrack-website | feature/Nav-layout-base | bfee7c7 | feat: add nav and layout base styles | Dela0405 | 2026-09-12 |
| kidtrack-website | feature/Nav-layout-base | d4ef589 | feat: add nav and layout base i18n logic | Dela0405 | 2026-09-12 |
| kidtrack-website | feature/Nav-layout-base | d257f72 | feat: add nav and layout base i18n logic | Dela0405 | 2026-09-12 |
| kidtrack-website | feature/Nav-layout-base | a40a848 | feat: add KidTrackLogo | Dela0405 | 2026-09-12 |
| kidtrack-website | develop | 91291a5 | Merge pull request #1 from feature/Nav-layout-base | Dela0405 | 2026-09-12 |
| kidtrack-website | feature/hero-stats | 0a68911 | feat: add hero and stats section | Bynickram02 | 2026-09-12 |
| kidtrack-website | feature/hero-stats | fcb8b59 | feat: add stats section | Bynickram02 | 2026-09-12 |
| kidtrack-website | feature/hero-stats | 5987580 | feat: add hero and stats styles | Bynickram02 | 2026-09-12 |
| kidtrack-website | feature/hero-stats | c8412db | fix: rename translations.js to translations.json | Bynickram02 | 2026-09-12 |
| kidtrack-website | feature/hero-stats | bd521c8 | feat: add hero and stats translations | Bynickram02 | 2026-09-12 |
| kidtrack-website | develop | 8e64fd9 | Merge pull request #2 from feature/hero-stats | Bynickram02 | 2026-09-12 |
| kidtrack-website | feature/cta-footer | 0277931 | feat: add cta section styles in css | Argox16 | 2026-09-13 |
| kidtrack-website | feature/cta-footer | 7fdd7f0 | feature: add cta and footer translations for es and en | Argox16 | 2026-09-13 |
| kidtrack-website | feature/cta-footer | 263f713 | feature: integrate video player logic and bind i18n async initialization | Argox16 | 2026-09-13 |
| kidtrack-website | feature/cta-footer | 3a85371 | feat: add cta section and footer to index html | Argox16 | 2026-09-13 |
| kidtrack-website | feature/cta-footer | 5468e2a | feat: add cta and footer translations for es and en | Argox16 | 2026-09-13 |
| kidtrack-website | feature/cta-footer | d00396c | feat: integrate video player logic and bind i18n async initialization | Argox16 | 2026-09-13 |
| kidtrack-website | feature/cta-footer | 1c6b011 | feat: add cta section and footer to index html | Argox16 | 2026-09-13 |
| kidtrack-website | feature/cta-footer | 3867311 | Merge branch 'feature/cta-footer' into feature/cta-footer | Argox16 | 2026-09-13 |
| kidtrack-website | develop | d9ed2ec | Merge pull request #3 from feature/cta-footer | Argox16 | 2026-09-13 |
| kidtrack-website | feature/plans-how | b847b43 | feat: add plans section styles in css | SALVA1704 | 2026-09-13 |
| kidtrack-website | feature/plans-how | bc74fb9 | feat: add plans and how section translation | SALVA1704 | 2026-09-13 |
| kidtrack-website | feature/plans-how | 432e0eb | feat: add functions to render plans and how in i18n.js | SALVA1704 | 2026-09-13 |
| kidtrack-website | feature/plans-how | 7978551 | feat: add plans and how sections to index.html | SALVA1704 | 2026-09-13 |
| kidtrack-website | develop | 032e9b7 | Merge pull request #4 from feature/plans-how | SALVA1704 | 2026-09-13 |
| kidtrack-website | develop | 182840c | docs: fix index.html | Dela0405 | 2026-09-13 |
| kidtrack-website | develop | b71810b | docs: added README landing documentation | Dela0405 | 2026-09-13 |
| kidtrack-website | develop | a734823 | docs: fix i18n.js | Dela0405 | 2026-09-13 |


#### 5.2.1.5. Execution Evidence for Sprint Review

Durante el Sprint 1, el equipo logró diseñar y desplegar la primera versión pública de la Landing Page de KidTrack, accesible en [Landing Page KidTrack](https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/).

Se realizó un video donde se puede ver la ejecución en tiempo real: [Execution Evidence](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201914367_upc_edu_pe/IQAt1Zy5Fu7xQ5eE68drZG6-AXmE_FsPNgi_vQMHooi3NTc?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=veoeG9)

**Validación del Sprint 1 Goal :**


**Recorrido 1: Visualizar una sección inicial con información introductoria a la aplicación**

Se implementó en la sección principal el título "Transporte escolar seguro y digital", una ilustración del sistema en funcionamiento y dos botones de llamada a la acción: "Ver planes" y "¿Cómo funciona?".

El navbar incluye navegación a las secciones principales "Funciones", "Roles", "Planes", "¿Cómo funciona?", "Comenzar" y el botón de cambio de idioma ES/EN.

**Sección Hero**

![Hero Section](assets/images/Chapter-5/Sprint1/landing-page-hero.png)

---

**Recorrido 2: Visualizar las funcionalidades**

Se implementó una sección con el título "Todo lo que necesitas para gestionar tu flota", seguida por la presentación de las seis funcionalidades principales de la plataforma mediante tarjetas con íconos y descripciones: Gestión de rutas y paradas, Monitoreo en tiempo real, Control de abordaje, Reporte de incidencias, Historial y reportes, y Notificaciones de estado.

**Sección Funcionalidades**

![Funcionalidades Section](assets/images/Chapter-5/Sprint1/landing-page-funcionalidades.png)

---

**Recorrido 3: Visualizar los roles que hay en la aplicación**

Se implementó una sección con el título "Una plataforma, tres experiencias", seguida por la presentación de los tres roles principales con los que trabajará la plataforma mediante tarjetas con íconos y sus respectivas funciones: Administrador, Conductor y Padre de Familia.

**Sección Roles del Sistema**

![Roles Section](assets/images/Chapter-5/Sprint1/landing-page-roles.png)

---

**Recorrido 4: Visualizar y comparar los planes de membresía que tiene la aplicación**

Se implementó una sección con el título "Escala según tu operación", seguida por la presentación de los tres planes de suscripción disponibles mediante tarjetas interactivas con sus respectivos botones de contratación: Básico (9.99 dólares/mes), Intermedio (24.99 dólares/mes) y Completo (49.99 dólares/mes).

**Sección Planes**

![Planes Section](assets/images/Chapter-5/Sprint1/landing-page-planes.png)

---

**Recorrido 5: Visualizar el flujo de funcionamiento de la aplicación**

Se implementó una sección con el título "De la configuración al primer viaje", seguida por 5 pasos que resumen el flujo completo de uso de la plataforma, desde la selección de algún plan hasta el monitoreo en tiempo real por parte de los padres.

**Sección ¿Cómo funciona?**

![Como Funciona Section](assets/images/Chapter-5/Sprint1/landing-page-como-funciona.png)

---

**Recorrido 6: Finalizar en una sección donde podrá registrarse y contratar un plan**

Al final de la landing page se implementó una sección de llamada a la acción con el título "¿Listo para digitalizar tu operación?", seguida de dos botones: "Adquirir plan" e "Iniciar sesión".

Esta sección permite al usuario continuar con el proceso de contratación de un plan o iniciar sesión en la plataforma. Por el momento, esta funcionalidad es únicamente visual, ya que aún no se cuenta con un frontend funcional ni un backend implementado.

**Sección Footer**

![CTA y Footer Section](assets/images/Chapter-5/Sprint1/landing-page-cta-footer.png)

---

**Conclusion:** 

La Landing Page desarrollada permite validar satisfactoriamente el Sprint 1 Goal, ya que los seis recorridos definidos fueron implementados. El usuario puede conocer la propuesta de valor de KidTrack, explorar sus principales funcionalidades y roles, visualizar y comparar los planes de membresía, comprender el flujo de funcionamiento de la plataforma y, finalmente, acceder a una sección donde puede iniciar sesión o adquirir un plan. 
Las acciones de registro, inicio de sesión y contratación de planes son actualmente de carácter visual, debido a que la implementación del frontend y backend funcional no forma parte del alcance de este Sprint.

#### 5.2.1.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 1, el equipo se enfocó en el diseño y despliegue de la Landing Page de KidTrack. En consecuencia, no se implementaron ni desplegaron servicios web (Web Services / RESTful API) durante este sprint.

| Recurso      | Acción implementada   | Método HTTP | URL / Endpoint | Link de repositorio                                                             |
| ------------ | --------------------- | ----------- | -------------- | ------------------------------------------------------------------------------- |
| Landing Page | Visualización inicial | GET         |                | https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website |

#### 5.2.1.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 1 se realizó el despliegue de la Landing Page de KidTrack
utilizando GitHub Pages como plataforma de hosting estático.

1. Se activó GitHub Pages en el repositorio `kidtrack-website`, configurando
   la rama `main` como fuente de publicación.

   ![GitHub Pages](assets/images/Chapter-5/Sprint1/deployment-evidence.png)

2. Se verificó la accesibilidad pública de la Landing Page.
   **URL:**

https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/#features

![Landing Live](assets/images/Chapter-5/Sprint1/landing-page.png)

#### 5.2.1.8. Team Collaboration Insights during Sprint
## Report:
![KidTrack Report](assets/images/Chapter-5/Sprint1/Insights-Report.png)
## Landing Page:
![KidTrack Landing Page](assets/images/Chapter-5/Sprint1/Insights-Landing-Page.png)

### 5.2.2. Sprint 2

##### 5.2.2.1. Sprint Planning 2

En el Sprint 2 el equipo desarrolló la primera versión del FrontEnd de la aplicación web de KidTrack. La aplicación está hecha en Angular y se divide en seis bounded contexts que fueron definidos en el capitulo.
Para esta entrega todavía no se usa el backend en Java, por lo que se usa una Fake API con json-server,por lo que hay partes que por ahora son simuladas como la posición del vehículo en el mapa.

| Sprint # | Sprint 2 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-09-27 |
| Time | 07:00 PM |
| Location | Reunión virtual por Microsoft Teams, con seguimiento diario por Discord |
| Prepared By | Ortega Quintana, Jose Zacarias |
| Attendees (to planning meeting) | Chamorro Acero, Salvador Edward / De la Cruz De los Santos, Mathias Marcelo / Ortega Quintana, Jose Zacarias / Ramirez Ruiz, Nickolas / Su Caletti, Eddo |
| Sprint 1 Review Summary | En el Sprint 1 se publicó la Landing Page de KidTrack en GitHub Pages, en español e inglés y con diseño responsive. Se terminaron las siete historias elegidas (US23, US24, US25, US26, US27, US33 y TS5), que suman 21 Story Points. En la revisión del AV1 el docente reconoció que la Landing está publicada y que el Sprint Backlog tiene tareas, responsables, horas y estados, pero observó cuatro cosas del sprint: la velocity y la suma de Story Points no coincidían, el Sprint Goal no tenía evidencia de validación , los commits mostrados eran del repositorio del informe y no del repositorio de la Landing, y se decía que se trabajó DDD sin que hubiera tareas de eso en el Sprint 1 Backlog. También pidió aclarar qué botones de la Landing son solo informativos, porque "Adquirir plan" e "Iniciar sesión" todavía no llevaban a ningún lado. |
| Sprint 1 Retrospective Summary | **Lo que salió bien:** cada sección de la Landing se trabajó en su propia rama y se unió con Pull Request, así casi no hubo conflictos, y dividir la página por secciones ayudó a avanzar al mismo tiempo. **Lo que hay que mejorar:** Que haya coherencia entre el sprint backlog y el product backlog, mejorar la redacción del sprint goal y evidenciar la validación del sprint goal de manera correcta. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | **Nuestro enfoque es** tener la primera versión del FrontEnd de la aplicación web de KidTrack, donde se le ofrezca al conductor una forma rápida de llevar el control de su viaje, y al padre una forma de seguir el traslado de su hijo. **Creemos que esto les da** a los transportistas una forma ordenada y práctica de llevar su servicio de una manera más eficiente, y a los padres la tranquilidad de saber dónde está su hijo sin llamar ni escribir al conductor. **Lo confirmaremos cuando**, en la aplicación se puedan registrar conductores, padres, alumnos y rutas. Cuando el conductor pueda marcar e iniciar el viaje, pueda marcar qué alumnos suben, reportar incidencias o emergencias y pueda finalizar el viaje. Cuando el padre pueda ver el vehículo en el mapa, recibir avisos, revisar la asistencia de su hijo y ser notificado de que su hijo haya llegado al destino. |
| Sprint 2 Velocity | 79 Story Points. Es la cantidad de puntos que el equipo acepta para este sprint y coincide con lo comprometido.|
| Sum of Story Points | 79 Story Points de 17 historias de usuario: TS2 (5), US1 (5), US2 (3), US3 (3), US4 (5), US5 (8), US6 (3), US10 (3), US11 (5), US12 (5), US13 (8), US14 (2), US16 (3), US17 (8), US18 (5), US19 (3) y US21 (5).  |

##### 5.2.2.2. Aspect Leaders and Collaborators

Para este sprint se tomaron como aspectos los seis bounded contexts de la aplicación web, el despliegue y la documentación del informe. 

| Team Member (Last Name, First Name) | GitHub Username | Identity & Access Management (L/C) | Subscription & Plan Management (L/C) | Stakeholder & Asset Management (L/C) | Fleet & Route Planning (L/C) | Trip Execution & Monitoring (L/C) | Notifications & Communication (L/C)  | Deployment (L/C) | Documentation (L/C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| Chamorro Acero, Salvador Edward | SALVA1704 | C | C | C | C | C | L | C | L | 
| De la Cruz De los Santos, Mathias Marcelo | Dela050406 | C | C | L | C | L | C | L | C | 
| Ortega Quintana, Jose Zacarias | Argox16 | L | C | C | C | C | C | C | C | 
| Ramirez Ruiz, Nickolas | Bynickram02 | C | L | C | C | L | C | L | C | 
| Su Caletti, Eddo | Asalreon520 | C | C | C | L | C | C | C | C | 

##### 5.2.2.3. Sprint Backlog 2

El objetivo del Sprint 2 fue validar el sprint 2 goal mediante la publicación del FrontEnd de KidTrack.

Se completaron los 79 Story Points comprometidos en el sprint planning, por lo que las 17 historias de usuario tienen su funcionalidad en la aplicación y todas sus tareas quedaron en Done. Lo que depende del backend en JAVA, como la ubicación real del vehículo o avisos automáticos se conectará en el Sprint 3.

![Sprint Backlog 2](assets/images/Chapter-5/Sprint2/Sprint-Backlog-2.png)

**URL del Board:** [KidTrack - Sprint 2](https://trello.com/b/SUgGiFTd/kidtrack)


| Sprint # | Sprint 2 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **User Story** | | **Work-Item / Task** | | | | | |
| **Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| TS2 | Integración Leaflet Maps | T01 | Integrar Leaflet en el proyecto | Instalar Leaflet y dejar un servicio de mapas que puedan reutilizar todas las pantallas con mapa. | 2 | Nickolas | Done |
|  |  | T02 | Dibujar ruta y paradas | Pintar el trazado de la ruta y un marcador por cada parada a partir de sus coordenadas. | 3 | Edo | Done |
|  |  | T03 | Mover el marcador del vehículo | Cambiar la posición del vehículo en el mapa cada vez que llega una nueva ubicación (de muestra en este sprint). | 2 | Nickolas | Done |
| US1 | Contratar Plan | T01 | Modelo de planes y suscripciones | Definir el plan y la suscripción con sus estados, y conectarlos con la Fake API. | 2 | Nickolas | Done |
|  |  | T02 | Vista de selección de planes | Mostrar los tres planes con su precio y sus límites, y llevar al pago del plan elegido. | 3 | Nickolas | Done |
|  |  | T03 | Pago y activación del plan | Integrar el botón de pago de PayPal y activar la suscripción cuando el pago queda confirmado. | 3 | Nickolas | Done |
|  |  | T04 | Cancelación y pago rechazado | Mantener el plan anterior y avisar al administrador cuando cancela o cuando el pago no se concreta. | 2 | Nickolas | Done |
|  |  | T05 | Vista de estado de la suscripción | Mostrar el plan vigente, sus fechas y lo que incluye. | 2 | Nickolas | Done |
| US2 | Registro de Conductores | T01 | Modelo de conductor | Definir al conductor con su licencia y vehículo, y conectarlo con la Fake API. | 2 | Matias | Done |
|  |  | T02 | Formulario de registro de conductor | Crear el formulario con sus datos, avisar si falta un dato obligatorio o si el conductor ya existe. | 3 | Matias | Done |
|  |  | T03 | Verificación de licencia | Marcar al conductor como Verificado al adjuntar su licencia (la revisión es de muestra). | 2 | Matias | Done |
| US3 | Registro de Padres | T01 | Modelo de padre | Definir al padre con sus datos de contacto y conectarlo con la Fake API. | 2 | Matias | Done |
|  |  | T02 | Formulario de registro de padre | Crear el formulario, validar el formato del correo y generar la cuenta con la que el padre podrá ingresar. El aviso de invitación se muestra en pantalla (el correo todavía no se envía). | 3 | Matias | Done |
|  |  | T03 | Vincular al padre con sus hijos | Asociar uno o más alumnos al padre para que solo vea el seguimiento que le corresponde. | 2 | Matias | Done |
| US4 | Alta de Alumnos | T01 | Modelo de alumno | Definir al alumno con su grado, su padre y su estado de abordaje, y conectarlo con la Fake API. | 2 | Matias | Done |
|  |  | T02 | Formulario de alta de alumnos | Crear el formulario y avisar qué dato obligatorio falta antes de guardar. | 2 | Matias | Done |
|  |  | T03 | Fotografía y carné digital | Guardar la foto del alumno y mostrarla en su carné digital. | 3 | Matias | Done |
| US5 | Creación de Rutas | T01 | Modelo de ruta, parada y vehículo | Definir la ruta con sus paradas y el vehículo, y conectarlos con la Fake API. | 3 | Edo | Done |
|  |  | T02 | Vista de creación de rutas | Permitir marcar las paradas sobre el mapa, nombrarlas e indicar qué alumnos suben en cada una. | 4 | Edo | Done |
|  |  | T03 | Trazado de la ruta por calles | Dibujar el camino real entre las paradas usando un servicio de rutas. | 3 | Edo | Done |
|  |  | T04 | Ordenar las paradas | Proponer un orden más corto para las paradas intermedias cuando el administrador lo solicita. | 2 | Edo | Done |
|  |  | T05 | Listado de rutas | Mostrar las rutas de la organización; el conductor solo ve las suyas. | 1 | Edo | Done |
| US6 | Asignación de Conductores a Rutas | T01 | Asignar conductor y vehículo | Permitir elegir el conductor y la unidad de cada ruta y guardar el cambio. | 2 | Edo | Done |
|  |  | T02 | Validar cruces de horario | Impedir que un conductor quede en dos rutas a la misma hora y avisar del motivo. | 2 | Edo | Done |
|  |  | T03 | Avisar al conductor y programar el viaje | Mostrar el aviso de asignación y dejar creado el viaje del día para esa ruta. | 2 | Edo | Done |
| US10 | Inicio de Trayecto | T01 | Modelo de viaje | Definir el viaje con sus estados (programado, en camino, completado) y conectarlo con la Fake API. | 3 | Nickolas | Done |
|  |  | T02 | Vista del viaje activo | Mostrar al conductor sus viajes del día, el mapa de la ruta y el avance por paradas. | 3 | Nickolas | Done |
|  |  | T03 | Iniciar el viaje | Pasar el viaje a En camino al confirmar; si no se puede guardar, avisar y no mostrarlo como iniciado. | 2 | Nickolas | Done |
|  |  | T04 | Revisión de seguridad previa | Pedir al conductor que confirme una lista de seguridad antes de poder iniciar el viaje. | 2 | Nickolas | Done |
| US11 | Marcación de Abordaje | T01 | Lista de abordaje | Mostrar los alumnos de la parada y permitir marcarlos como abordado o ausente. | 2 | Nickolas | Done |
|  |  | T02 | Lectura de código QR | Leer con la cámara el QR del carné y registrar el abordaje solo si el alumno pertenece al viaje. | 3 | Nickolas | Done |
|  |  | T03 | Aviso al padre | Generar el aviso de abordaje para el padre del alumno. | 2 | Nickolas | Done |
| US12 | Reporte de Incidencias | T01 | Modelo de incidencia | Definir la incidencia con su tipo, gravedad y estado, y conectarla con la Fake API. | 2 | Nickolas | Done |
|  |  | T02 | Formulario de reporte | Permitir registrar un retraso, una avería u otro problema indicando la ruta y dónde ocurrió. | 3 | Salvador | Done |
|  |  | T03 | Listado y cierre de incidencias | Mostrar las incidencias con filtros y permitir marcarlas como resueltas. | 2 | Salvador | Done |
| US13 | Botón de Pánico | T01 | Botón SOS | Activar la alerta solo si el conductor mantiene presionado el botón durante tres segundos. | 3 | Nickolas | Done |
|  |  | T02 | Registrar la alerta | Guardar la alerta con el conductor, la hora y la ubicación disponible. | 3 | Nickolas | Done |
|  |  | T03 | Cancelar una activación accidental | Descartar la alerta si el conductor suelta el botón antes de tiempo. | 2 | Nickolas | Done |
| US14 | Finalización de Viaje | T01 | Cerrar el viaje | Pasar el viaje a Completado y detener el movimiento del vehículo en el mapa. | 2 | Nickolas | Done |
|  |  | T02 | Advertir paradas pendientes | Avisar al conductor cuando intenta cerrar el viaje sin haber completado todas las paradas. | 2 | Nickolas | Done |
| US16 | Navegación Integrada | T01 | Abrir la navegación externa | Abrir Google Maps con la siguiente parada como destino. | 1 | Nickolas | Done |
| US17 | Rastreo en Tiempo Real | T01 | Vista de seguimiento del padre | Crear la pantalla del padre con el mapa, la ruta y su parada. | 3 | Nickolas | Done |
|  |  | T02 | Avance del vehículo | Mover el vehículo sobre la ruta (posiciones de muestra en este sprint). | 3 | Nickolas | Done |
|  |  | T03 | Distancia y fin del servicio | Mostrar cuánto falta para la parada del padre e indicar cuando el servicio terminó. | 2 | Nickolas | Done |
| US18 | Alerta de Proximidad | T01 | Aviso de cercanía | Mostrar el aviso con la distancia cuando el vehículo está cerca de la parada del padre. | 2 | Nickolas | Done |
|  |  | T02 | Vibración del dispositivo | Hacer vibrar el celular cuando aparece el aviso, si el equipo lo permite. | 1 | Nickolas | Done |
| US19 | Confirmación de Llegada | T01 | Aviso de llegada | Mostrar al padre la confirmación cuando el vehículo llega a su parada. | 2 | Nickolas | Done |
|  |  | T02 | Modelo de notificación | Definir la notificación con su tipo y su estado de lectura, y conectarla con la Fake API. | 2 | Salvador | Done |
|  |  | T03 | Bandeja de avisos | Mostrar al padre sus avisos, distinguir los no leídos y permitir marcarlos como leídos. | 3 | Salvador | Done |
| US21 | Historial de Asistencia | T01 | Calendario mensual | Mostrar por mes los días en que el alumno estuvo presente, llegó tarde o faltó (registros de muestra). | 3 | Nickolas | Done |
|  |  | T02 | Detalle del día y resumen | Mostrar el detalle del día elegido y el total del mes. | 2 | Nickolas | Done |
|  |  | T03 | Meses sin registros | Indicar cuando el mes consultado todavía no tiene datos. | 1 | Nickolas | Done |
| — | Tareas generales del Sprint | T01 | Estructura de la aplicación | Crear el proyecto Angular con una carpeta por bounded context y sus cuatro capas, más los elementos compartidos. | 4 | Nickolas | Done |
|  |  | T02 | Publicar la Fake API | Dejar la Fake API disponible en internet para la aplicación publicada. | 2 | Matias | Done |
|  |  | T03 | Publicar la aplicación web | Publicar la primera versión de la aplicación con HTTPS y comprobar que carga sus vistas. | 2 | Matias | Done |
|  |  | T04 | Conectar la Landing Page con la aplicación | Hacer que los botones de planes e inicio de sesión de la Landing Page lleven a la aplicación web y publicar la nueva versión. | 2 | Matias | Done |

##### 5.2.2.4. Development Evidence for Sprint Review

Durante el Sprint 2 el equipo trabajó en el repositorio del FrontEnd de KidTrack (kidtrack-webapp). También se creó el repositorio de la Fake API (KidTrack-API-7800) y se actualizó el de la Landing Page (kidtrack-website).

| Producto | Repositorio |
| :--- | :--- |
| FrontEnd | https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp |
| Fake API | https://github.com/upc-pre-202620-1asi0729-7800-stackforge/KidTrack-API-7800 |
| Landing Page | https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website |


| Repository | Branch | Commit Id | Commit Message | Committed By | Committed on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 9adf890 | Initial commit | Bynickram02 | 03/09/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 42b772b | Update README.md | Bynickram02 | 03/09/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | 3ef6afe | feat(subscription): add subscription store | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | f3f6a4b | feat(subscription): add plan entity | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | f650fef | feat(subscription): add subscription entity | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | f896afd | feat(subscription): add infrastructure layer with api, resources and assemblers | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | 1cc777d | feat(subscription): add subscription routes | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | e2cffb4 | Merge pull request #1 from feature/subscription-and-plan-management | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | d4c9518 | feat(subscription): add checkout styles | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | d2aae37 | feat(subscription): add checkout view | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | 12e9b44 | feat(subscription): add checkout component logic | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | b09827d | feat(subscription): add plan metadata | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | d1003b2 | feat(subscription): add plan selection styles | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | 594414e | feat(subscription): add plan selection view | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | 8c9998c | feat(subscription): add plan selection component logic | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | aa74a11 | feat(subscription): add subscription status component logic | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | c1b65fd | feat(subscription): add subscription status styles | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | 9436c10 | feat(subscription): add subscription status view | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | 04e7a99 | refactor: move angular project to repository root | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/subscription-and-plan-management | 779b70b | refactor: move angular project files to repository root | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | a354dd0 | Merge pull request #2 from feature/subscription-and-plan-management | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | a2b66bf | feat(trip): add trip store | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 08eced8 | feat(trip): add incident entity | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | c524dc9 | feat(trip): add trip entity | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 8a98763 | feat(trip): add trip assembler | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 57ce8d2 | feat(trip): add trip resources | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | f0fddef | feat(trip): add trip api service | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 9bd809c | feat(trip): add boarding scanner component logic | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | cd476b3 | feat(trip): add active trip styles | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | b9ab4ad | feat(trip): add active trip view | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 5fcb549 | feat(trip): add active trip component logic | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 11d17f6 | feat(trip): add attendance history styles | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 34e541f | feat(trip): add attendance history view | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | ef8cca8 | feat(trip): add attendance history component logic | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 5610ca4 | feat(trip): add parent tracking styles | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | dde0598 | feat(trip): add parent tracking view | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 611c58d | feat(trip): add parent tracking component logic | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 61cb614 | feat(trip): add trip list component logic | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | ea71724 | feat(trip): add trip monitoring styles | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 2f32a34 | feat(trip): add trip monitoring view | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | a489ab5 | feat(trip): add trip monitoring component logic | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | be959ea | feat(trip): add trip routes | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/trip-execution-and-monitoring | 0ed9d70 | feat: add app root setup with config and routes | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | f1d3121 | Merge pull request #3 from feature/trip-execution-and-monitoring | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/notifications-and-communication | 0536bef | feat(notifications): add notification entity | SALVA1704 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/notifications-and-communication | 5849046 | feat(notifications): add notification assembler | SALVA1704 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/notifications-and-communication | 7455769 | feat(notifications): add notification resource | SALVA1704 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/notifications-and-communication | 995704b | feat(notifications): add notification api | SALVA1704 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/notifications-and-communication | 369bb1b | feat(notifications): add notification store | SALVA1704 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/notifications-and-communication | 27daf2e | feat(notifications): add notification routes | SALVA1704 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/notifications-and-communication | d18592c | feat(notifications): add alert-center component | SALVA1704 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | 90aed4f | Merge pull request #4 from feature/notifications-and-communication | SALVA1704 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 1a059f7 | feat(IAM): add user entity | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | d175f13 | feat(IAM): add organization entity | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 0b391ab | feat(iam): add iam.interceptor | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 0385849 | feat(iam): add DTO interfaces for authentication and user resources | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 18cd9bd | feat(iam): implement API service for authentication, users, and organizations | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 62c2cc0 | feat(iam): add entity-resource assembler for organizations | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | e91a19d | feat(iam): add entity-resource assembler for users | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 755a080 | feat(iam): add navigation routes for authentication, profile, and organization | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | ea75b0e | feat(iam): add admin registration form component | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 0d4888c | feat(iam): add organization creation and edition form component | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 775edf1 | feat(iam): add organization profile view component | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 2692789 | style(iam): add CSS styles for admin profile view | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | e678d40 | feat(iam): add HTML template for admin profile view | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 2651c49 | feat(iam): add component logic for admin profile | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | b5a673e | feat(iam): add organization management view with editing and suspension | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 78fb7c9 | style(iam): add CSS styles for sign-in view | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 64a4650 | feat(iam): add HTML template for sign-in view | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 152cd72 | feat(iam): implement sign-in view with role validation and redirection | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 5389303 | style(iam): add CSS styles for sign-up flow | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 9ef4a51 | feat(iam): implement multi-step sign-up view with plan support | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | fb24575 | feat(iam): implement multi-step sign-up view with plan integration | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | bd09501 | feat(iam): add auth and guest guards for route protection | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/identity-and-access-management | 5a443e6 | feat(iam): implement IamStore for session and organization state management | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | 3a80653 | Merge pull request #5 from feature/identity-and-access-management | Argox16 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 640fca1 | feat(fleet): add Route entity with requirement validation and cloning | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 70323b5 | feat(fleet): add Vehicle entity for vehicle management | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 658bcca | feat(fleet): add Waypoint interface for route stop definition | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 06abccb | feat(fleet): add DTO interfaces for route, vehicle, and waypoint resources | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | b85b902 | feat(fleet): implement FleetApi for route and vehicle CRUD operations | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 0265db8 | feat(fleet): add RouteAssembler for mapping between route resources and entities | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 5c5f5a5 | feat(fleet): add VehicleAssembler for mapping between vehicle resources and entities | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | e320aaa | feat(fleet): add routing file for the fleet bounded context | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | d18132b | feat(fleet): create RouteList component for paginated and filtered route display | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 692b21e | style(fleet): add CSS styles for route management panel and map view | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 8e36bc7 | feat(fleet): add HTML template for route management view and dialog | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 575102b | feat(fleet): implement RouteManagement component with Leaflet maps, TSP optimization, and trip auto-creation | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/fleet-and-route-planning | 0543156 | feat(fleet): add fleet store | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | 5e6d038 | Merge pull request #6 from feature/fleet-and-route-planning | Asalreon520 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/shared | 7aa93f5 | feat(shared): add ConfirmService for confirmation dialogs | Bynickram02 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | stakeholder-and-asset-management | c969de3 | feat(stakeholder): added domain layer | Dela0405 | 05/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | stakeholder-and-asset-management | 12a932f | feat(stakeholder): added infrastructure layer | Dela0405 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | stakeholder-and-asset-management | ea9abd7 | feat(stakeholder): added application layer | Dela0405 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | stakeholder-and-asset-management | a6eba68 | feat(stakeholder): added presentation layer | Dela0405 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | 9058351 | Merge pull request #7 from feature/shared | Bynickram02 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/shared | 0ced5b2 | feat(shared): add ToastService for app-wide notifications | Bynickram02 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/shared | 15d4874 | feat(shared): add domain model base entity and value objects | Bynickram02 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | 5d68a89 | Merge pull request #8 from stakeholder-and-asset-management | Dela0405 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/shared | 3a27307 | feat(shared): add i18n support with en/es translations | Bynickram02 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/shared | 15aa816 | feat(shared): add base API, base endpoint and map service | Bynickram02 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | feature/shared | bf33d37 | feat(shared): add presentation layer with layout components, views and title strategy | Bynickram02 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | c038604 | fix: add missing Angular project and sync src so the app compiles | Dela0405 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 6f3c1be | ci: add Azure Static Web Apps workflow file | Dela050406 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | develop | add6ba8 | feat(environments): update api base url in production. | Dela0405 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 7705042 | Merge pull request #9 from develop | Dela050406 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | d882cc3 | ci: fix Azure SWA output location, inject API keys from secrets and add SPA fallback | Dela0405 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 92434c0 | Update README.md | Dela050406 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | ba7c08d | fix(deploy): send Referer to tile servers so OpenStreetMap maps load in production | Dela0405 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/KidTrack-API-7800 | main | 51cf321 | feat: set up json-server fake API with health check and IAM sign-in endpoint | Bynickram02 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/KidTrack-API-7800 | main | 4aac150 | Add or update the Azure App Service build and deployment workflow config | Dela050406 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website | develop | 9510fe0 | feat: add simulated payment modal and redirect landing to webapp | Dela0405 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website | main | 73cdfc3 | Merge pull request #7 from develop | Dela050406 | 06/10/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website | main | e8e237b | Update README.md | Dela0405 | 06/10/2026 |

##### 5.2.2.5. Execution Evidence for Sprint Review

En el Sprint 2 se logró diseñar y desplegar la primera versión del FrontEnd de KidTrack, accesible en https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/

Para probar la aplicación se dejaron tres cuentas de prueba, una por cada rol:

| Rol | Correo | Contraseña |
| :--- | :--- | :--- |
| Administrador | admin@kidtrack.pe | admin123 |
| Conductor | driver@kidtrack.pe | driver123 |
| Padre | parent@kidtrack.pe | parent123 |

Se realizó un video donde se puede ver la ejecución en tiempo real: [Video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201914367_upc_edu_pe/IQC5iYdGclAPSbuO62U1IWQUAWGoSNWx-T13gvSgEI270sI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Ne6kWr) 

**Validación del Sprint 2 Goal:**

---

**Registro de conductores, padres, alumnos y rutas**

Estas vistas se usan con el rol administrador de la aplicación.

**Planes y pago**

El administrador elige entre los planes Básico, Intermedio y Completo y paga con PayPal (US1). Si el pago se confirma, el plan queda activo. Si se cancela o falla, la organización se queda con el plan que tenía.

![Selección de planes](assets/images/Chapter-5/Sprint2/webapp-plans.png)

![Pago del plan](assets/images/Chapter-5/Sprint2/webapp-checkout.png)

**Registro e inicio de sesión**

En una sola vista el administrador registra a los conductores con su licencia y vehículo (US2), a los padres con sus hijos (US3) y a los alumnos con su grado y su foto (US4). Al registrar a un padre se crea su cuenta y se muestra el aviso de invitación, aunque el correo todavía no se envía. Cada alumno tiene su carné digital. La verificación de la licencia y la subida de la foto son simuladas.

![Gestión de conductores, padres y alumnos](assets/images/Chapter-5/Sprint2/webapp-community.png)
![Registro de organización y administrador](assets/images/Chapter-5/Sprint2/webapp-sign-up.png)
![Inicio de sesión](assets/images/Chapter-5/Sprint2/webapp-sign-in.png)

**Registro de rutas**

Para las rutas (US5, US6, TS2), el administrador marca las paradas en el mapa, indica qué alumnos suben en cada una y elige al conductor y al vehículo. También puede ordenar las paradas por el camino más corto. Si el conductor ya tiene otra ruta a esa hora, no se puede guardar. Al guardar se muestra el aviso de asignación y se crea el viaje del día.

![Gestión de rutas](assets/images/Chapter-5/Sprint2/webapp-routes.png)

---

**Conductor**

**Viaje activo y marcación de abordaje**

El conductor ve sus viajes y elige uno (US10). Antes de iniciarlo confirma una lista de seguridad. En cada parada marca a los alumnos como abordados o ausentes, a mano o escaneando el QR del carné (US11). Si el QR no es de un alumno del viaje, se rechaza. Cada marcación crea un aviso para el padre. Con el botón de navegación se abre Google Maps hacia la siguiente parada (US16). Al final el conductor cierra el viaje (US14); si todavía faltan paradas, la aplicación le avisa.

![Viaje activo del conductor](assets/images/Chapter-5/Sprint2/webapp-active-trip.png)

![Lectura de QR para el abordaje](assets/images/Chapter-5/Sprint2/webapp-qr-scanner.png)

**Incidencias y emergencias**

Para una emergencia está el botón SOS (US13), que se activa manteniéndolo presionado tres segundos para que no se active por error, y guarda una alerta con la hora y el lugar. Para un retraso, una avería u otro problema se registra una incidencia desde la vista de alertas (US12), con el viaje, la gravedad y una descripción. El administrador ve las incidencias y las alertas, las puede filtrar y marcar como resueltas, y también ve el estado de los viajes del día.


![Incidencias](assets/images/Chapter-5/Sprint2/webapp-alerts.png)

![Monitoreo de viajes](assets/images/Chapter-5/Sprint2/webapp-trip-monitor.png)

---

**Padre de familia**

**Seguimiento del vehículo y aviso de llegada**

El padre ve en el mapa la ruta, su parada y el vehículo avanzando, con la distancia y el tiempo que falta (US17). Cuando el vehículo está cerca le sale un aviso de proximidad y el celular vibra (US18). Cuando llega le sale la confirmación de llegada (US19). En este sprint el vehículo avanza sobre una ruta de demostración; la ubicación real se tendrá con el backend.

![Seguimiento del vehículo](assets/images/Chapter-5/Sprint2/webapp-parent-tracking.png)

**Avisos**

El padre tiene una lista con sus avisos de abordaje y llegada (US19). Los que no ha leído aparecen resaltados.

![Avisos del padre](assets/images/Chapter-5/Sprint2/webapp-parent-notifications.png)

**Asistencia**

Para la asistencia (US21) hay un calendario por mes con los días en que el alumno estuvo presente, llegó tarde o faltó, y el detalle de cada día. Los registros de este sprint son de prueba.


![Historial de asistencia](assets/images/Chapter-5/Sprint2/webapp-attendance.png)

---

**Conclusión:**

El FrontEnd de KidTrack permite validar satisfactoriamente el Sprint 2 Goal, ya que las condiciones definidas en él fueron implementadas. En la aplicación se pueden registrar conductores, padres, alumnos y rutas. El conductor puede iniciar su viaje, marcar qué alumnos suben, reportar incidencias o emergencias y finalizar el viaje. El padre puede ver el vehículo en el mapa, recibir sus avisos, revisar la asistencia de su hijo y ser notificado de su llegada.
Funciones como la ubicación del vehículo no han sido implementadas como tal debido a que la implementación del backend no forma parte del alcance de este Sprint, sino del siguiente.


##### 5.2.2.6. Services Documentation Evidence for Sprint Review

Los Web Services en Java y su documentación Swagger están fuera del alcance de este sprint y se harán en el Sprint 3. Lo que sí se hizo en este sprint fue definir los recursos que necesita la aplicación y publicarlos en una Fake API con json-server.

- **URL base :** https://kidtrack-mockapi-abh4gyegc5byhbb7.centralus-01.azurewebsites.net/api/v1
- **Repositorio:** https://github.com/upc-pre-202620-1asi0729-7800-stackforge/KidTrack-API-7800


Todos los recursos responden en JSON. Las consultas devuelven 200 OK, las creaciones 201 Created con el registro y su id, las modificaciones 200 OK con el registro actualizado y las eliminaciones 200 OK con un objeto vacío. 

**Identity & Access Management**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /authentication/sign-in | Iniciar sesión | POST | POST {base}/authentication/sign-in | Body: email, password | 200 con los datos del usuario (sin contraseña) más un token. 401 con invalid-credentials si el correo o la contraseña no coinciden. |
| /authentication/sign-up | Registrar un usuario (administrador, conductor o padre) | POST | POST {base}/authentication/sign-up | Body: firstName, lastName, email, password, roleTier, organizationId | 201 con el usuario creado. 400 si falta el correo o la contraseña. 409 si el correo ya está registrado. |
| /users | Listar los usuarios de una organización | GET | GET {base}/users?organizationId={id} | Query: organizationId | Lista de usuarios. |
| /users/{id} | Actualizar datos personales o contraseña | PATCH | PATCH {base}/users/{id} | Path: id. Body: los campos que cambian | Usuario actualizado. |
| /organizations | Crear una organización | POST | POST {base}/organizations | Body: name, status, createdAt | Organización creada. |
| /organizations/{id} | Consultar una organización | GET | GET {base}/organizations/{id} | Path: id | Organización. |
| /organizations/{id} | Editar o suspender una organización | PATCH | PATCH {base}/organizations/{id} | Path: id. Body: name o status | Organización actualizada. |


Ejemplo de respuesta de POST {base}/authentication/sign-in con la cuenta del administrador. Con roleTier (ADMIN, DRIVER o PARENT) la aplicación decide qué vistas mostrar, y organizationId se usa para filtrar las demás consultas:

```json
{
  "id": "b0000000-0000-0000-0000-000000000001",
  "firstName": "Nickolas",
  "lastName": "Quispe",
  "email": "admin@kidtrack.pe",
  "roleTier": "ADMIN",
  "organizationId": "a0000000-0000-0000-0000-000000000001",
  "token": "dev-token-b0000000-0000-0000-0000-000000000001-1791312000000"
}
```

**Subscription & Plan Management**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /plans | Listar los planes disponibles | GET | GET {base}/plans | Ninguno | Lista de planes con precio y límites. |
| /subscriptions | Consultar la suscripción activa de una organización | GET | GET {base}/subscriptions?organizationId={id}&state=ACTIVE | Query: organizationId, state | Lista con la suscripción activa (vacía si no tiene). |
| /subscriptions | Crear una suscripción al confirmar el pago | POST | POST {base}/subscriptions | Body: organizationId, planId, planTier, state, startDate, endDate | Suscripción creada. |
| /subscriptions/{id} | Cambiar de plan o cancelar | PATCH | PATCH {base}/subscriptions/{id} | Path: id. Body: planId o state | Suscripción actualizada. |


Ejemplo de respuesta de GET {base}/plans (primer elemento). maxRoutes, maxDrivers y maxStudents son los límites de cada plan:

```json
[
  {
    "id": "plan-basic",
    "planTier": "BASIC",
    "name": "Básico",
    "maxRoutes": 2,
    "maxDrivers": 2,
    "maxStudents": 30,
    "price": 9.99,
    "description": "Ideal para grupos pequeños de padres organizados"
  }
]
```

**Stakeholder & Asset Management**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /parents | Listar los padres de una organización | GET | GET {base}/parents?organizationId={id} | Query: organizationId | Lista de padres. |
| /parents | Registrar un padre | POST | POST {base}/parents | Body: name, email, phone, status, organizationId | Padre creado. |
| /parents/{id} | Editar un padre | PUT | PUT {base}/parents/{id} | Path: id. Body: padre completo | Padre actualizado. |
| /parents/{id} | Eliminar un padre | DELETE | DELETE {base}/parents/{id} | Path: id | Objeto vacío. |
| /children | Listar los alumnos de una organización | GET | GET {base}/children?organizationId={id} | Query: organizationId | Lista de alumnos. |
| /children | Dar de alta un alumno | POST | POST {base}/children | Body: name, grade, parentId, status, boardingStatus, hasPhoto, organizationId | Alumno creado. |
| /children/{id} | Editar un alumno | PUT | PUT {base}/children/{id} | Path: id. Body: alumno completo | Alumno actualizado. |
| /children/{id} | Cambiar el estado de abordaje | PATCH | PATCH {base}/children/{id} | Path: id. Body: boardingStatus | Alumno actualizado. |
| /children/{id} | Eliminar un alumno | DELETE | DELETE {base}/children/{id} | Path: id | Objeto vacío. |
| /profiles | Listar los conductores de una organización | GET | GET {base}/profiles?organizationId={id}&role=driver | Query: organizationId, role | Lista de conductores. |
| /profiles | Registrar un conductor | POST | POST {base}/profiles | Body: userId, firstName, lastName, phone, role, license, vehicleId, status, organizationId | Conductor creado. |
| /profiles/{id} | Editar un conductor | PUT | PUT {base}/profiles/{id} | Path: id. Body: conductor completo | Conductor actualizado. |
| /profiles/{id} | Eliminar un conductor | DELETE | DELETE {base}/profiles/{id} | Path: id | Objeto vacío. |


Ejemplo de respuesta de GET {base}/children?organizationId=... (primer elemento). boardingStatus puede ser EN_ESPERA, ABORDADO o AUSENTE y es lo que cambia el conductor al marcar el abordaje:

```json
[
  {
    "id": "c-1",
    "name": "Lucía Nery",
    "grade": "3ro B",
    "parentId": "p-1",
    "status": true,
    "boardingStatus": "AUSENTE",
    "organizationId": "a0000000-0000-0000-0000-000000000001"
  }
]
```

**Fleet & Route Planning**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /routes | Listar las rutas de una organización | GET | GET {base}/routes?organizationId={id} | Query: organizationId | Lista de rutas con sus paradas. |
| /routes | Crear una ruta | POST | POST {base}/routes | Body: name, type, driverId, driverName, vehicleId, vehiclePlate, studentIds, scheduledStartTime, status, organizationId, waypoints | Ruta creada. |
| /routes/{id} | Editar una ruta o su asignación | PUT | PUT {base}/routes/{id} | Path: id. Body: ruta completa | Ruta actualizada. |
| /routes/{id} | Eliminar una ruta | DELETE | DELETE {base}/routes/{id} | Path: id | Objeto vacío. |
| /vehicles | Listar los vehículos de una organización | GET | GET {base}/vehicles?organizationId={id} | Query: organizationId | Lista de vehículos. |
| /vehicles | Registrar un vehículo | POST | POST {base}/vehicles | Body: plate, model, capacity, status, organizationId | Vehículo creado. |
| /vehicles/{id} | Editar un vehículo | PUT | PUT {base}/vehicles/{id} | Path: id. Body: vehículo completo | Vehículo actualizado. |
| /vehicles/{id} | Eliminar un vehículo | DELETE | DELETE {base}/vehicles/{id} | Path: id | Objeto vacío. |

Ejemplo de respuesta de GET {base}/routes?organizationId=... (primer elemento). type indica si la ruta es de ida (OUTBOUND) o de retorno (RETURN), y cada elemento de waypoints es una parada con su orden y sus coordenadas:

```json
[
  {
    "id": 1,
    "name": "Ruta Norte — Comas / Los Olivos",
    "type": "OUTBOUND",
    "driverId": "b0000000-0000-0000-0000-000000000002",
    "driverName": "Carlos Ramirez",
    "vehicleId": 1,
    "vehiclePlate": "ABC-123",
    "studentIds": [
      "c-1",
      "c-2",
      "c-5"
    ],
    "scheduledStartTime": "06:00",
    "status": "ACTIVE",
    "organizationId": "a0000000-0000-0000-0000-000000000001",
    "waypoints": [
      {
        "order": 1,
        "name": "Av. Universitaria cdra. 54",
        "lat": -11.9553,
        "lng": -77.0602
      },
      {
        "order": 2,
        "name": "Av. Angélica Gamarra cdra. 8",
        "lat": -11.9612,
        "lng": -77.0648
      },
      {
        "order": 3,
        "name": "Jr. Las Orquídeas 342",
        "lat": -11.968,
        "lng": -77.0701
      },
      {
        "order": 4,
        "name": "I.E. San Marcos (llegada)",
        "lat": -11.972,
        "lng": -77.0742
      }
    ]
  }
]
```

**Trip Execution & Monitoring**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /trips | Listar los viajes de una organización | GET | GET {base}/trips?organizationId={id} | Query: organizationId | Lista de viajes. |
| /trips | Programar un viaje para una ruta | POST | POST {base}/trips | Body: routeId, routeName, driverId, driverName, vehicleId, vehiclePlate, studentIds, tripType, scheduledDate, scheduledStartTime, status, studentsTotal, studentsBoarded, organizationId | Viaje creado. |
| /trips/{id} | Iniciar, actualizar el avance o finalizar un viaje | PATCH | PATCH {base}/trips/{id} | Path: id. Body: status, startTime, endTime, currentStop, studentsBoarded según el caso | Viaje actualizado. |
| /trips/{id} | Eliminar un viaje | DELETE | DELETE {base}/trips/{id} | Path: id | Objeto vacío. |
| /incidents | Listar las incidencias de una organización | GET | GET {base}/incidents?organizationId={id} | Query: organizationId | Lista de incidencias. |
| /incidents | Reportar una incidencia o una alerta SOS | POST | POST {base}/incidents | Body: tripId, routeId, routeName, type, severity, description, reportedBy, timestamp, status, organizationId | Incidencia creada. |
| /incidents/{id} | Marcar una incidencia como resuelta | PATCH | PATCH {base}/incidents/{id} | Path: id. Body: status | Incidencia actualizada. |


Ejemplo de respuesta de GET {base}/trips?organizationId=... (primer elemento). status puede ser SCHEDULED, EN_ROUTE, COMPLETED o CANCELLED; al iniciar el viaje se guarda startTime y al finalizar endTime:

```json
[
  {
    "id": 1,
    "routeId": 1,
    "routeName": "Ruta Norte — Comas / Los Olivos",
    "driverId": "b0000000-0000-0000-0000-000000000002",
    "driverName": "Carlos Ramirez",
    "vehicleId": 1,
    "vehiclePlate": "ABC-123",
    "studentIds": [
      "c-1",
      "c-2",
      "c-5"
    ],
    "tripType": "OUTBOUND",
    "scheduledDate": "2026-05-09",
    "scheduledStartTime": "06:00",
    "status": "EN_ROUTE",
    "startTime": "2026-05-09T06:05:00Z",
    "endTime": null,
    "studentsTotal": 3,
    "studentsBoarded": 0,
    "currentStop": "Jr. Las Orquídeas 342",
    "currentLocation": "Jr. Las Orquídeas 342",
    "organizationId": "a0000000-0000-0000-0000-000000000001"
  }
]
```

**Notifications & Communication**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /notifications | Listar los avisos de una organización | GET | GET {base}/notifications?organizationId={id} | Query: organizationId | Lista de avisos. |
| /notifications | Crear un aviso para un padre | POST | POST {base}/notifications | Body: type, message, timestamp, read, parentId, tripId, organizationId | Aviso creado. |
| /notifications/{id} | Marcar un aviso como leído | PATCH | PATCH {base}/notifications/{id} | Path: id. Body: read | Aviso actualizado. |

Ejemplo de respuesta de GET {base}/notifications?organizationId=... (primer elemento). type puede ser ABORDAJE, PROXIMIDAD, AUSENCIA, LLEGADA o RETRASO, y read indica si el padre ya lo leyó:

```json
[
  {
    "id": "n-1",
    "type": "ABORDAJE",
    "message": "Lucía Nery abordó la unidad en Av. Universitaria cdra. 54",
    "timestamp": "2026-05-09T06:12:00Z",
    "read": false,
    "parentId": "p-1",
    "tripId": 1,
    "organizationId": "a0000000-0000-0000-0000-000000000001"
  }
]
```

**Interacción con datos de prueba**

- Consulta de rutas

  ![Consulta de rutas en la Fake API](assets/images/Chapter-5/Sprint2/fake-api-get-routes.png)
  
- Inicio de sesion con datos de prueba

  ![Inicio de sesión en la Fake API](assets/images/Chapter-5/Sprint2/fake-api-sign-in.png)

##### 5.2.2.7. Software Deployment Evidence for Sprint Review

En este sprint se desplegaron tres cosas: la primera versión del FrontEnd de KidTrack, la Fake API que usa la aplicación y una nueva versión de la Landing Page. El backend en Java no se despliega todavía porque está fuera del alcance de este sprint.

**Fake API**

Se desplegó en Azure App Service.

-  Se creó en Azure un Web App llamado kidtrack-mockapi con Node.js 24, en la región Central US.
-  Se conectó con el repositorio KidTrack-API-7800. 
-  Se comprobó desde el navegador que la Fake API responde por HTTPS.

**URL:** https://kidtrack-mockapi-abh4gyegc5byhbb7.centralus-01.azurewebsites.net/api/v1

> **Nota:** este despliegue corresponde a la Fake API del Sprint 2. En el Sprint 3 fue reemplazado por los Web Services en Java y Spring Boot (sección 5.2.3.7), por lo que esta URL ya no está activa.

![Configuración de la Fake API](assets/images/Chapter-5/Sprint2/deploy-fake-api-config.png)

![Fake API respondiendo](assets/images/Chapter-5/Sprint2/deploy-fake-api-live.png)

**Front End**

Se desplegó en Azure Static Web Apps.

- En el environment de Angular se puso la URL de la Fake API publicada (commit add6ba8).
- Se creó en Azure un Static Web App y se conectó con el repositorio kidtrack-webapp. 
- Se integró develop a main  y se publicó la aplicación.

**URL:** https://victorious-tree-02a19840f.6.azurestaticapps.net

> **Nota:** este despliegue corresponde a la primera versión del FrontEnd del Sprint 2. En el Sprint 3 la aplicación se migró a https://victorious-tree-02a19840f.6.azurestaticapps.net y el workflow anterior se eliminó (commit `30aedf3`), por lo que esta URL ya no está activa.

![Configuración del despliegue de la aplicación](assets/images/Chapter-5/Sprint2/deploy-webapp-config.png)

![Aplicación web publicada](assets/images/Chapter-5/Sprint2/deploy-webapp-live.png)

**Landing Page**

Sigue en GitHub Pages, igual que en el Sprint 1.  En esta versión, al elegir un plan se muestra una ventana de pago simulado y luego la Landing lleva al FrotnEnd.

**URL:** https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/

![Nueva versión de la Landing Page](assets/images/Chapter-5/Sprint2/deploy-landing.png)

##### 5.2.2.8. Team Collaboration Insights during Sprint

El equipo dividió el FrontEnd por bounded contexts. Cada integrante trabajó el suyo en una rama propia y posteriormente se integró a la rama develop. 

En las siguientes capturas se ve la participación de cada integrante en los repositorios durante el sprint.

**FrontEnd**

![Insights de la aplicación web](assets/images/Chapter-5/Sprint2/Insights-Front-End.png)


**Fake API**

![Insights de la Fake API](assets/images/Chapter-5/Sprint2/Insights-Fake-API.png)

**Landing Page**

![Insights de la Landing Page](assets/images/Chapter-5/Sprint2/Insights-Landing-Page.png)

**Informe**

![Insights del informe](assets/images/Chapter-5/Sprint2/Insights-Report.png)

### 5.2.3. Sprint 3

##### 5.2.3.1. Sprint Planning 3

En el Sprint 3 el equipo desarrolló la primera versión de los Web Services de KidTrack en Java con Spring Boot (kidtrack-platform) y conectó el FrontEnd con ellos, dejando de usar la Fake API. El backend mantiene los seis bounded contexts definidos en el capítulo IV y respeta los mismos endpoints que ya usaba la aplicación, por eso el FrontEnd solo tuvo que cambiar la dirección de la API.


| Sprint # | Sprint 3 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-11-01 |
| Time | 10:00 AM |
| Location | Reunión virtual por Microsoft Teams, con seguimiento por Discord |
| Prepared By | Salvador Chamorro Acero |
| Attendees (to planning meeting) | Chamorro Acero, Salvador Edward / De la Cruz De los Santos, Mathias Marcelo / Ortega Quintana, Jose Zacarias / Ramirez Ruiz, Nickolas / Su Caletti, Eddo |
| Sprint 2 Review Summary | En el Sprint 2 se publicó la primera versión del FrontEnd de KidTrack en Azure Static Web Apps, organizada en seis bounded contexts, junto con una Fake API en json-server publicada en Azure App Service. La Landing Page quedó conectada con la aplicación. En la revisión del TB1 el docente reconoció el despliegue, la conexión de la Landing con el FrontEnd y que se veía el aporte de cada integrante en los commits y Pull Requests. Como siguientes pasos, pidió definir en el Context Map qué contexto es dueño de Student, Vehicle, Route, Assignment y Trip, modelar los eventos del viaje, agregar pruebas para los casos límite, demostrar un viaje completo, desde el abordaje hasta la entrega del alumno, y probar la aplicación con usuarios reales. |
| Sprint 2 Retrospective Summary | **Lo que salió bien:** dividir el FrontEnd por bounded contexts, con una rama y un Pull Request por contexto, permitió avanzar al mismo tiempo sin muchos conflictos, y el despliegue en Azure salió sin problemas. **Lo que hay que mejorar:** dejar claro en el Context Map qué contexto es dueño de cada entidad, probar el flujo completo y los casos límite antes de la entrega, y trabajar el backend también con ramas y Pull Requests. |
| Sprint 3 Goal | **Nuestro enfoque es** tener la primera versión de los Web Services de KidTrack, hechos en Java con Spring Boot, desplegados en Azure y conectados con la aplicación web, para que todo lo que registran el administrador, el conductor y el padre quede guardado en el backend y ya no en una API simulada. **Creemos que esto les da** a los transportistas la seguridad de que la información de sus rutas, alumnos y viajes no se pierde, y a los padres la confianza de que los avisos que reciben sobre su hijo son reales. **Lo confirmaremos cuando** el backend esté publicado en Azure, con su documentación en Swagger, y la aplicación web funcione conectada a él. Cuando los conductores, padres, alumnos y rutas que se registran en la aplicación queden guardados en el backend. Cuando el conductor pueda iniciar el viaje, marcar qué alumnos suben, reportar incidencias y finalizar el viaje, y todo quede guardado. Cuando el padre pueda ver los avisos de su hijo y el backend rechace las acciones que no corresponden, como iniciar un viaje que no está programado. |
| Sprint 3 Velocity | 32 Story Points. Es la cantidad de puntos que el equipo acepta para este sprint. Los puntos que quedan aceptados después de las pruebas se indican al final de la sección 5.2.3.3. |
| Sum of Story Points | 32 Story Points de 9 historias: TS1 (5), TS4 (3), TS6 (3), TS8 (3), US10 (3), US11 (5), US12 (5), US14 (2) y US19 (3). Las historias US10, US11, US12, US14 y US19 vuelven a este sprint porque en el Sprint 2 funcionaban con la Fake API y ahora funcionan con el backend. |

##### 5.2.3.2. Aspect Leaders and Collaborators

Para este sprint se tomaron como aspectos los seis bounded contexts del backend, el shared kernel (seguridad JWT y manejo de errores), las pruebas de integración, el despliegue y la documentación del informe.

| Team Member (Last Name, First Name) | GitHub Username | Shared Kernel & Security (L/C) | Identity & Access Management (L/C) | Subscription & Plan Management (L/C) | Stakeholder & Asset Management (L/C) | Fleet & Route Planning (L/C) | Trip Execution & Monitoring (L/C) | Notifications & Communication (L/C) | Integration Tests (L/C) | Deployment (L/C) | Report (L/C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Chamorro Acero, Salvador Edward | SALVA1704 | C | C | C | C | C | C | L | C | C | L |
| De la Cruz De los Santos, Mathias Marcelo | Dela050406 | L | L | C | L | C | C | C | L | C | C |
| Ortega Quintana, Jose Zacarias | Argox16 | C | C | C | C | C | C | C | C | C | C |
| Ramirez Ruiz, Nickolas | Bynickram02 | C | C | L | C | C | L | C | C | L | C |
| Su Caletti, Eddo | Asalreon520 | C | C | C | C | L | C | C | C | C | C |

##### 5.2.3.3. Sprint Backlog 3

El objetivo del Sprint 3 fue validar el Sprint 3 Goal mediante el desarrollo de los Web Services de KidTrack, su despliegue en Azure y su conexión con la aplicación web.

De los 32 Story Points comprometidos en el Sprint Planning se aceptaron los 32. Las historias que en el Sprint 2 funcionaban con la Fake API ahora guardan sus datos en el backend.

![Sprint Backlog 3](assets/images/Chapter-5/Sprint3/Sprint-Backlog-3.png)

**URL del Board:** 

[KidTrack - Sprint 3](https://trello.com/b/SUgGiFTd/kidtrack)


| Sprint # | Sprint 3 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **User Story** | | **Work-Item / Task** | | | | | |
| **Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| TS1 | Implementación JWT Authentication | T01 | Proyecto Spring Boot | Crear el proyecto en Java 21 con Spring Boot, la estructura por bounded context y el Dockerfile. | 3 | Mathias | Done |
|  |  | T02 | Seguridad con JWT | Generar y validar el token en cada consulta, y responder 401 cuando no se envía o no es válido. | 4 | Mathias | Done |
|  |  | T03 | Inicio de sesión y registro | Permitir iniciar sesión y registrar usuarios; el primer administrador de una organización se registra sin token. | 3 | Mathias | Done |
|  |  | T04 | Permisos por rol y organización | Hacer que cada usuario solo vea los datos de su organización y que el conductor no pueda hacer acciones de administrador. | 3 | Mathias | Done |
| TS4 | Configuración Swagger/OpenAPI | T01 | Documentar la API | Configurar Swagger UI y describir los endpoints de los seis contextos. | 2 | Mathias | Done |
|  |  | T02 | Swagger en el backend publicado | Activar la documentación en el entorno de Azure para poder consultarla y probarla. | 1 | Nickolas | Done |
| TS6 | Implementación HTTPS/SSL | T01 | Publicar el backend con HTTPS | Publicar el backend en Azure App Service, que responde con certificado válido. | 2 | Nickolas | Done |
|  |  | T02 | Publicar el FrontEnd con HTTPS | Publicar la nueva versión del FrontEnd en Azure Static Web Apps. | 2 | Nickolas | Done |
|  |  | T03 | Redirigir HTTP a HTTPS | Activar la opción HTTPS Only en Azure y comprobar que una dirección http redirige a https. | 1 | Nickolas | Done |
| TS8 | API: Obtener Alumnos | T01 | Endpoints de alumnos | Consultar los alumnos de una organización o de un padre, y darlos de alta, editarlos y eliminarlos. | 2 | Mathias | Done |
|  |  | T02 | Alumnos de cada ruta | Guardar en cada parada de la ruta qué alumnos suben, para consultarlos desde la ruta. | 1 | Eddo | Done |
| US10 | Inicio de Trayecto | T01 | Viaje en el backend | Guardar el viaje con sus estados (programado, en camino, completado y cancelado). | 3 | Nickolas | Done |
|  |  | T02 | Reglas para iniciar | Permitir iniciar solo un viaje programado, y solo al conductor asignado a ese viaje. | 2 | Nickolas | Done |
|  |  | T03 | Un viaje por ruta y por día | No permitir programar dos viajes de la misma ruta el mismo día. | 1 | Nickolas | Done |
|  |  | T04 | Cambios de la ruta | Cuando se cambia el conductor o el vehículo de una ruta, o se elimina, avisar con un evento para que sus viajes se actualicen. | 2 | Eddo | Done |
| US11 | Marcación de Abordaje | T01 | Abordaje en el backend | Guardar el estado de abordaje del alumno cuando el conductor lo marca. | 2 | Mathias | Done |
|  |  | T02 | Alumnos abordados | Validar que la cantidad de alumnos abordados no supere la de alumnos del viaje. | 1 | Nickolas | Done |
|  |  | T03 | Prueba del abordaje | Probar que el administrador gestiona alumnos y que el conductor marca su abordaje. | 2 | Mathias | Done |
| US12 | Reporte de Incidencias | T01 | Incidencias en el backend | Guardar las incidencias y alertas SOS con su viaje, tipo, gravedad y hora. | 3 | Nickolas | Done |
|  |  | T02 | Cerrar incidencias | Permitir marcar una incidencia como resuelta y filtrar por estado. | 1 | Nickolas | Done |
| US14 | Finalización de Viaje | T01 | Reglas para finalizar | Permitir finalizar solo un viaje que está en camino; un viaje finalizado no se puede cancelar ni reasignar. | 1 | Nickolas | Done |
|  |  | T02 | Prueba del ciclo del viaje | Probar el ciclo completo: crear la ruta, programar el viaje, iniciarlo y finalizarlo. | 2 | Mathias | Done |
| US19 | Confirmación de Llegada | T01 | Avisos en el backend | Guardar los avisos de cada padre y permitir marcarlos como leídos. | 3 | Salvador | Done |
|  |  | T02 | Limpiar avisos de un viaje | Borrar los avisos de un viaje cuando ese viaje se elimina. | 1 | Salvador | Done |
|  |  | T03 | Aviso automático de llegada | Que el backend genere el aviso de llegada cuando el conductor finaliza el viaje, sin depender de la aplicación. | 3 | Salvador | Done |
| — | Tareas generales del Sprint | T01 | Pruebas de integración | Probar inicio de sesión, rutas públicas y protegidas, datos de otra organización y permisos del conductor. | 3 | Mathias | Done |
|  |  | T02 | Conectar el FrontEnd con el backend | Cambiar la dirección de la API del FrontEnd por la del backend publicado. | 1 | Nickolas | Done |
|  |  | T03 | Nueva versión de la Landing Page | Cambiar el enlace de la Landing al nuevo FrontEnd y agregar en el footer los Términos y Condiciones y la Política de Privacidad. | 3 | Mathias | Done |
|  |  | T04 | Documentar el Sprint 3 | Redactar el Sprint 3 en el informe con la evidencia de los repositorios. | 4 | Salvador | Done|

##### 5.2.3.4. Development Evidence for Sprint Review

Durante el Sprint 3 el equipo creó el repositorio de los Web Services de KidTrack (kidtrack-platform), hecho en Java 21 con Spring Boot. Cada bounded context tiene sus capas domain, application, infrastructure e interfaces, y los contextos se consultan entre sí mediante fachadas (ACL) y eventos de dominio. El backend expone 61 endpoints bajo /api/v1 y usa MySQL para guardar los datos. En el FrontEnd (kidtrack-webapp) se publicó una nueva versión conectada a este backend.

| Producto | Repositorio |
| :--- | :--- |
| Web Services | https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform |
| FrontEnd | https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp |
| Landing Page | https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website |

| Repository | Branch | Commit Id | Commit Message | Committed By | Committed on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | develop | e1af627 | chore: initialize Spring Boot project with Docker setup | Mathias De la Cruz | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | develop | b5809af | feat(shared): add shared kernel, JWT security and error handling | Mathias De la Cruz | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | develop | a76b14c | feat(iam): add identity and access management context | Mathias De la Cruz | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | develop | ca7d13b | feat(stakeholder): add parents, children and drivers context | Mathias De la Cruz | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | develop | a9c7544 | feat(subscription): add plans and subscriptions context | Nickolas Ramirez | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | develop | 34208ed | feat(fleet): add vehicles and routes context | Eddo Su Caletti | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | develop | 5ba65d3 | feat(trip): add trips and incidents context | Nickolas Ramirez | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | develop | d0bfec3 | feat(notifications): add notifications context | Salvador Chamorro | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | develop | 6591076 | test: add API integration tests | Mathias De la Cruz | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | main | 0447078 | Add or update the Azure App Service build and deployment workflow config | Bynickram02 | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 6d6a6fb | ci: add Azure Static Web Apps workflow file on-behalf-of: @Azure opensource@microsoft.com | Bynickram02 | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | c874a84 | ci: inject API keys in new Azure SWA workflow | Bynickram02 | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 30aedf3 | ci: remove old Azure SWA workflow (salmon-bush) | Bynickram02 | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 704f3df | feat(environments): point apiBaseUrl to kidtrack-platform backend on Azure | Bynickram02 | 08/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website | main | 86d0de0 | feat(about): added about section | Dela0405 | 10/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website | main | 82b21a3 | fix: redirection web app link | Dela0405 | 10/11/2026 |

##### 5.2.3.5. Execution Evidence for Sprint Review

En el Sprint 3 la aplicación web de KidTrack dejó de usar la Fake API y ahora guarda sus datos en el backend publicado en Azure. Como el backend respeta los mismos endpoints que ya usaba el FrontEnd, todas las vistas del Sprint 2 siguen funcionando, pero ahora los registros, las rutas, los viajes, el abordaje, las incidencias y los avisos quedan guardados en la base de datos.

**URL del FrontEnd:** https://victorious-tree-02a19840f.6.azurestaticapps.net

Para probar la aplicación se mantienen las tres cuentas de prueba, que ahora vienen cargadas en el backend:

| Rol | Correo | Contraseña |
| :--- | :--- | :--- |
| Administrador | admin@kidtrack.pe | admin123 |
| Conductor | driver@kidtrack.pe | driver123 |
| Padre | parent@kidtrack.pe | parent123 |

**Validación del Sprint 3 Goal:**

---

**Escenario A: viaje completo**


El administrador entra con su cuenta y revisa la Ruta Norte con sus paradas, sus alumnos, el conductor y el vehículo asignados. Cuando se guarda una ruta completa, la aplicación programa el viaje del día, que aparece en el monitor de viajes como Programado.

   ![Inicio del administrador](assets/images/Chapter-5/Sprint3/webapp-admin-home.png)

   ![Gestión de rutas](assets/images/Chapter-5/Sprint3/webapp-route-management.png)

   ![Monitor de viajes con el viaje del día programado](assets/images/Chapter-5/Sprint3/webapp-trip-monitor-admin.png)

El conductor entra con su cuenta, elige su viaje, completa el check de seguridad y lo inicia. El viaje pasa a En camino.

   ![Viajes del conductor](assets/images/Chapter-5/Sprint3/webapp-driver-trips.png)

   ![Check de seguridad antes de iniciar](assets/images/Chapter-5/Sprint3/webapp-safety-check.png)

   ![Viaje iniciado](assets/images/Chapter-5/Sprint3/webapp-trip-started.png)

En la parada el conductor marca a Lucía y Diego como abordados y a Mateo como ausente. Al recargar la página, el viaje sigue En camino con 2 de 3 alumnos, porque los datos vienen del backend.

   ![Abordaje de alumnos](assets/images/Chapter-5/Sprint3/webapp-boarding.png)

   ![Viaje en camino después de recargar](assets/images/Chapter-5/Sprint3/webapp-trip-en-route.png)

El conductor finaliza el viaje. El viaje pasa a Completado y en el backend queda con su hora de inicio y de fin.

   ![Viaje finalizado](assets/images/Chapter-5/Sprint3/webapp-trip-completed.png)

   ![Viaje completado consultado en Swagger](assets/images/Chapter-5/Sprint3/swagger-trip-completed.png)

La madre de Lucía y Diego entra con su cuenta y ve los avisos de abordaje de sus hijos.

   ![Avisos del padre](assets/images/Chapter-5/Sprint3/webapp-parent-notifications.png)

**Escenario B: acciones que el backend no permite**

- Si se intenta iniciar un viaje que no está programado, el backend responde 400 con el mensaje "Only a scheduled trip can be started.". En la captura se intenta poner En camino el viaje que ya se había completado.
- Si se consulta un endpoint protegido sin token, el backend responde 401.
- Si un conductor intenta modificar un viaje que no es suyo, el backend responde 403.
- Si un usuario intenta ver datos de otra organización, el backend responde 403.
- Un viaje finalizado no se puede cancelar ni reasignar.

![Cambio de estado rechazado](assets/images/Chapter-5/Sprint3/swagger-trip-rejected.png)

![Consulta sin token rechazada](assets/images/Chapter-5/Sprint3/swagger-trips-without-token.png)

**Escenario C: incidencia durante el viaje**

Con el viaje en camino, el conductor reporta un retraso por tráfico con gravedad moderada. La incidencia queda guardada con su viaje, su tipo, su gravedad, su estado y la hora, y aparece en el Centro de Alertas junto a las incidencias anteriores, abiertas o resueltas.

![Formulario de incidencia](assets/images/Chapter-5/Sprint3/webapp-incident-form.png)

![Incidencia reportada](assets/images/Chapter-5/Sprint3/webapp-incident.png)

---

**Conclusión:**

Los Web Services de KidTrack permiten validar satisfactoriamente el Sprint 3 Goal, ya que las condiciones definidas en él fueron implementadas. El backend está publicado en Azure con su documentación en Swagger y la aplicación web funciona conectada a él. Los conductores, padres, alumnos y rutas que se registran en la aplicación quedan guardados en el backend. El conductor puede iniciar el viaje, marcar qué alumnos suben, reportar incidencias y finalizar el viaje, y todo queda guardado. El padre puede ver los avisos de abordaje de su hijo y el backend rechaza las acciones que no corresponden, como iniciar un viaje que no está programado. 

---

##### 5.2.3.6. Services Documentation Evidence for Sprint Review

En este sprint se documentaron los Web Services con OpenAPI usando Swagger UI. La documentación describe los 61 endpoints de los seis bounded contexts, con sus parámetros y respuestas, y permite probarlos con un token. Los endpoints mantienen los mismos nombres y campos que la Fake API del Sprint 2, por eso el FrontEnd se conectó sin cambiar sus vistas.

- **URL base:** https://kidtrack-platform-amfpcyand9b8hrdz.chilecentral-01.azurewebsites.net/api/v1
- **Swagger UI:** https://kidtrack-platform-amfpcyand9b8hrdz.chilecentral-01.azurewebsites.net/swagger-ui.html
- **Repositorio:** https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform

Todos los recursos responden en JSON. Las consultas devuelven 200 OK, las creaciones 201 Created con el registro y su id, las modificaciones 200 OK con el registro actualizado y las eliminaciones 204 No Content, sin cuerpo. El inicio de sesión devuelve 200 OK con el usuario y su token, y ese token se envía en el encabezado Authorization para usar los demás recursos. Cuando algo falla, el backend responde con un mensaje que explica el error: 400 si faltan datos o el cambio no está permitido, 401 si no hay token, 403 si el recurso es de otra organización o el usuario no tiene permiso, 404 si no existe y 409 si el dato ya está registrado.


**Identity & Access Management**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /authentication/sign-in | Iniciar sesión y recibir el token | POST | POST {base}/authentication/sign-in | Body: email, password | 200 con el usuario y su token. 401 INVALID_CREDENTIALS si la contraseña no coincide. |
| /authentication/sign-up | Registrar un usuario (administrador, conductor o padre) | POST | POST {base}/authentication/sign-up | Body: firstName, lastName, email, password, roleTier, organizationId | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /organizations | Crear una organización | POST | POST {base}/organizations | Body: name, status | 201 con la organización creada (público). |
| /organizations/{organizationId} | Consultar una organización | GET | GET {base}/organizations/{organizationId} | Path: organizationId | 200 con el recurso. 404 si no existe. |
| /organizations/{organizationId} | Editar o suspender una organización | PATCH | PATCH {base}/organizations/{organizationId} | Path: organizationId. Body: name, status | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /organizations/{organizationId} | Reemplazar los datos de una organización | PUT | PUT {base}/organizations/{organizationId} | Path: organizationId. Body: name, status | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /users | Listar los usuarios de una organización | GET | GET {base}/users?organizationId={organizationId} | Query: organizationId | 200 con la lista. |
| /users/{userId} | Consultar un usuario | GET | GET {base}/users/{userId} | Path: userId | 200 con el recurso. 404 si no existe. |
| /users/{userId} | Actualizar datos personales o contraseña | PATCH | PATCH {base}/users/{userId} | Path: userId. Body: firstName, lastName, email, phone, roleTier, organizationId, password | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /users/{userId} | Reemplazar los datos de un usuario | PUT | PUT {base}/users/{userId} | Path: userId. Body: firstName, lastName, email, phone, roleTier, organizationId, password | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |

**Subscription & Plan Management**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /plans | Listar los planes (público) | GET | GET {base}/plans | — | 200 con la lista (público). |
| /plans/{planId} | Consultar un plan | GET | GET {base}/plans/{planId} | Path: planId | 200 con el recurso. 404 si no existe. |
| /plans | Crear un plan | POST | POST {base}/plans | Body: planTier, name, maxRoutes, maxDrivers, maxStudents, price, description | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /subscriptions | Listar las suscripciones de una organización | GET | GET {base}/subscriptions?organizationId={organizationId}&state={state} | Query: organizationId, state | 200 con la lista. |
| /subscriptions/{subscriptionId} | Consultar una suscripción | GET | GET {base}/subscriptions/{subscriptionId} | Path: subscriptionId | 200 con el recurso. 404 si no existe. |
| /subscriptions | Contratar un plan | POST | POST {base}/subscriptions | Body: organizationId, planId, planTier, state, startDate, endDate | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /subscriptions/{subscriptionId} | Cambiar de plan, activar o cancelar | PATCH | PATCH {base}/subscriptions/{subscriptionId} | Path: subscriptionId. Body: planId, planTier, state, startDate, endDate | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /subscriptions/{subscriptionId} | Reemplazar los datos de una suscripción | PUT | PUT {base}/subscriptions/{subscriptionId} | Path: subscriptionId. Body: planId, planTier, state, startDate, endDate | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |

**Stakeholder & Asset Management**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /children | Listar alumnos (por organización o por padre) | GET | GET {base}/children?organizationId={organizationId}&parentId={parentId} | Query: organizationId, parentId | 200 con la lista. |
| /children/{childId} | Consultar un alumno | GET | GET {base}/children/{childId} | Path: childId | 200 con el recurso. 404 si no existe. |
| /children | Dar de alta un alumno | POST | POST {base}/children | Body: name, grade, parentId, status, boardingStatus, hasPhoto, organizationId | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /children/{childId} | Reemplazar los datos de un alumno | PUT | PUT {base}/children/{childId} | Path: childId. Body: name, grade, parentId, status, boardingStatus, hasPhoto, organizationId | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /children/{childId} | Editar un alumno o marcar su abordaje | PATCH | PATCH {base}/children/{childId} | Path: childId. Body: name, grade, parentId, status, boardingStatus, hasPhoto | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /children/{childId} | Eliminar un alumno | DELETE | DELETE {base}/children/{childId} | Path: childId | 204 sin contenido. |
| /parents | Listar los padres de una organización | GET | GET {base}/parents?organizationId={organizationId} | Query: organizationId | 200 con la lista. |
| /parents/{parentId} | Consultar un padre | GET | GET {base}/parents/{parentId} | Path: parentId | 200 con el recurso. 404 si no existe. |
| /parents | Registrar un padre | POST | POST {base}/parents | Body: name, email, phone, status, organizationId | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /parents/{parentId} | Reemplazar los datos de un padre | PUT | PUT {base}/parents/{parentId} | Path: parentId. Body: name, email, phone, status, organizationId | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /parents/{parentId} | Editar los datos de un padre | PATCH | PATCH {base}/parents/{parentId} | Path: parentId. Body: name, email, phone, status, organizationId | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /parents/{parentId} | Eliminar un padre | DELETE | DELETE {base}/parents/{parentId} | Path: parentId | 204 sin contenido. |
| /profiles | Listar perfiles (por ejemplo, conductores) | GET | GET {base}/profiles?organizationId={organizationId}&role={role} | Query: organizationId, role | 200 con la lista. |
| /profiles/{profileId} | Consultar un perfil | GET | GET {base}/profiles/{profileId} | Path: profileId | 200 con el recurso. 404 si no existe. |
| /profiles | Registrar un conductor con su licencia | POST | POST {base}/profiles | Body: userId, firstName, lastName, phone, role, license, vehicleId, status, organizationId | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /profiles/{profileId} | Reemplazar los datos de un perfil | PUT | PUT {base}/profiles/{profileId} | Path: profileId. Body: userId, firstName, lastName, phone, role, license, vehicleId, status, organizationId | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /profiles/{profileId} | Editar un perfil o verificar la licencia | PATCH | PATCH {base}/profiles/{profileId} | Path: profileId. Body: userId, firstName, lastName, phone, role, license, vehicleId, status, organizationId | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /profiles/{profileId} | Eliminar un perfil | DELETE | DELETE {base}/profiles/{profileId} | Path: profileId | 204 sin contenido. |

**Fleet & Route Planning**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /routes | Listar las rutas de una organización | GET | GET {base}/routes?organizationId={organizationId} | Query: organizationId | 200 con la lista. |
| /routes/{routeId} | Consultar una ruta con sus paradas | GET | GET {base}/routes/{routeId} | Path: routeId | 200 con el recurso. 404 si no existe. |
| /routes | Crear una ruta con paradas, conductor y vehículo | POST | POST {base}/routes | Body: name, type, driverId, driverName, vehicleId, vehiclePlate, studentIds, scheduledStartTime, status, organizationId, waypoints | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /routes/{routeId} | Editar una ruta o su asignación | PUT | PUT {base}/routes/{routeId} | Path: routeId. Body: name, type, driverId, driverName, vehicleId, vehiclePlate, studentIds, scheduledStartTime, status, organizationId, waypoints | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /routes/{routeId} | Eliminar una ruta (y sus viajes) | DELETE | DELETE {base}/routes/{routeId} | Path: routeId | 204 sin contenido. |
| /vehicles | Listar los vehículos de una organización | GET | GET {base}/vehicles?organizationId={organizationId} | Query: organizationId | 200 con la lista. |
| /vehicles/{vehicleId} | Consultar un vehículo | GET | GET {base}/vehicles/{vehicleId} | Path: vehicleId | 200 con el recurso. 404 si no existe. |
| /vehicles | Registrar un vehículo | POST | POST {base}/vehicles | Body: plate, model, capacity, status, organizationId | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /vehicles/{vehicleId} | Reemplazar los datos de un vehículo | PUT | PUT {base}/vehicles/{vehicleId} | Path: vehicleId. Body: plate, model, capacity, status, organizationId | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /vehicles/{vehicleId} | Editar un vehículo | PATCH | PATCH {base}/vehicles/{vehicleId} | Path: vehicleId. Body: plate, model, capacity, status, organizationId | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /vehicles/{vehicleId} | Eliminar un vehículo | DELETE | DELETE {base}/vehicles/{vehicleId} | Path: vehicleId | 204 sin contenido. |

**Trip Execution & Monitoring**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /incidents | Listar las incidencias | GET | GET {base}/incidents?organizationId={organizationId}&tripId={tripId} | Query: organizationId, tripId, status | 200 con la lista. |
| /incidents/{incidentId} | Consultar una incidencia | GET | GET {base}/incidents/{incidentId} | Path: incidentId | 200 con el recurso. 404 si no existe. |
| /incidents | Reportar una incidencia o alerta SOS | POST | POST {base}/incidents | Body: tripId, routeId, type, severity, description, reportedBy, timestamp, organizationId | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /incidents/{incidentId} | Marcar una incidencia como resuelta | PATCH | PATCH {base}/incidents/{incidentId} | Path: incidentId. Body: status | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /trips | Listar los viajes | GET | GET {base}/trips?organizationId={organizationId}&routeId={routeId} | Query: organizationId, routeId, driverId, status, scheduledDate | 200 con la lista. |
| /trips/{tripId} | Consultar un viaje | GET | GET {base}/trips/{tripId} | Path: tripId | 200 con el recurso. 404 si no existe. |
| /trips | Programar un viaje para una ruta | POST | POST {base}/trips | Body: routeId, scheduledDate, scheduledStartTime, organizationId | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /trips/{tripId} | Iniciar, actualizar el avance, finalizar o cancelar un viaje | PATCH | PATCH {base}/trips/{tripId} | Path: tripId. Body: status, startTime, endTime, currentStop, studentsBoarded (según el caso) | 200 con el viaje actualizado. 400 si el cambio de estado no está permitido. 403 si no es el conductor asignado. |
| /trips/{tripId} | Eliminar un viaje (y sus avisos) | DELETE | DELETE {base}/trips/{tripId} | Path: tripId | 204 sin contenido. |

**Notifications & Communication**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /notifications | Listar los avisos | GET | GET {base}/notifications?organizationId={organizationId}&parentId={parentId} | Query: organizationId, parentId, tripId, read | 200 con la lista. |
| /notifications/{notificationId} | Consultar un aviso | GET | GET {base}/notifications/{notificationId} | Path: notificationId | 200 con el recurso. 404 si no existe. |
| /notifications | Crear un aviso para un padre | POST | POST {base}/notifications | Body: type, message, timestamp, read, parentId, tripId, organizationId | 201 con el recurso creado. 400 si faltan datos o se rompe una regla. |
| /notifications/{notificationId} | Marcar un aviso como leído | PATCH | PATCH {base}/notifications/{notificationId} | Path: notificationId. Body: read | 200 con el recurso actualizado. 400 si se rompe una regla de negocio. |
| /notifications/{notificationId} | Eliminar un aviso | DELETE | DELETE {base}/notifications/{notificationId} | Path: notificationId | 204 sin contenido. |

**Interacción con datos de prueba**

- Vista general de la documentación publicada

  ![Swagger UI publicado](assets/images/Chapter-5/Sprint3/swagger-overview.png)

- Consulta pública de los planes (no necesita token)

  ![Consulta de planes en Swagger](assets/images/Chapter-5/Sprint3/swagger-get-plans.png)

- Inicio de sesión con la cuenta del conductor y obtención del token (el token está difuminado en la captura)

  ![Inicio de sesión en Swagger](assets/images/Chapter-5/Sprint3/swagger-sign-in.png)

- Consulta de rutas con el token

  ![Consulta de rutas en Swagger](assets/images/Chapter-5/Sprint3/swagger-get-routes.png)

- Cambio de estado no permitido en un viaje completado

  ![Cambio de estado rechazado en Swagger](assets/images/Chapter-5/Sprint3/swagger-trip-rejected.png)

##### 5.2.3.7. Software Deployment Evidence for Sprint Review

En este sprint se desplegaron los Web Services por primera vez y una nueva versión del FrontEnd conectada a ellos. La Fake API del Sprint 2 ya no se usa.

**Web Services**

Se desplegaron en Azure App Service con un workflow de GitHub Actions.

- Se creó en Azure un Web App llamado kidtrack-platform con Java 21, en la región Chile Central.
- Se agregó al repositorio el workflow que, cada vez que se sube un cambio a main, compila el proyecto con Maven y publica el archivo .jar en Azure (commit 0447078).
- En la configuración del Web App se colocaron las variables de entorno que usa el perfil de producción: datos de conexión a MySQL (DATABASE_URL, DATABASE_PORT, DATABASE_NAME, DATABASE_USERNAME, DATABASE_PASSWORD y DATABASE_SSL), la clave del token (JWT_SECRET), SEED_ENABLED para cargar los datos de prueba y SWAGGER_ENABLED para la documentación. Las claves no se guardan en el repositorio.
- La base de datos MySQL corre en un contenedor desplegado en Azure. El backend se conecta a ella con las variables de entorno DATABASE_URL, DATABASE_PORT y DATABASE_NAME, que se configuran en el Web App y se leen en el perfil de producción (application-prod.properties).
- Se comprobó que el backend responde por HTTPS y que Swagger UI está disponible.

**URL:** https://kidtrack-platform-amfpcyand9b8hrdz.chilecentral-01.azurewebsites.net/api/v1

![Workflow de despliegue del backend en GitHub Actions](assets/images/Chapter-5/Sprint3/deploy-platform-actions.png)

![Backend publicado](assets/images/Chapter-5/Sprint3/swagger-overview.png)

**Front End**

Se desplegó una nueva versión en Azure Static Web Apps.

- Se creó un nuevo Static Web App y se agregó su workflow al repositorio (commit 6d6a6fb). Las claves que necesita la aplicación se pasan como secretos del repositorio (commit c874a84).
- Se quitó el workflow del Static Web App anterior (commit 30aedf3).
- En el environment de Angular se puso la URL del backend publicado (commit 704f3df).

**URL:** https://victorious-tree-02a19840f.6.azurestaticapps.net

![Workflow de despliegue del FrontEnd en GitHub Actions](assets/images/Chapter-5/Sprint3/deploy-webapp-actions.png)

![Aplicación web publicada](assets/images/Chapter-5/Sprint3/deploy-webapp-live.png)

**Landing Page**

Sigue publicada en GitHub Pages. En este sprint se cambió el enlace que lleva a la aplicación para que abra la nueva versión del FrontEnd publicada y se agregó la sección "Conoce KidTrack en video".

**URL:** https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/

![Nueva versión de la Landing Page](assets/images/Chapter-5/Sprint3/deploy-landing-sprint3.png)

##### 5.2.3.8. Team Collaboration Insights during Sprint

En este sprint el trabajo principal fue el backend. El equipo repartió los Web Services por bounded contexts y cada parte se fue integrando en la rama develop del repositorio kidtrack-platform. En el FrontEnd el trabajo fue conectarlo con el backend y publicar la nueva versión, y en la Landing Page se actualizó el enlace a la aplicación y se agregó la sección del video.

En las siguientes capturas se ve la participación de cada integrante en los repositorios durante el sprint.

**Web Services**

![Insights de los Web Services](assets/images/Chapter-5/Sprint3/Insights-Platform.png)

**FrontEnd**

![Insights de la aplicación web](assets/images/Chapter-5/Sprint3/Insights-Front-End.png)

**Landing Page**

![Insights de la Landing Page](assets/images/Chapter-5/Sprint3/Insights-Landing-Page.png)

**Report**
![KidTrack Landing Page](assets/images/Chapter-5/Sprint3/Insights-Report.png)

#### 5.2.4. Sprint 4

En el Sprint 4 el equipo completó la version final de KidTrack, el administrador registra a las personas autorizadas para recoger a cada alumno, el conductor deja constancia de a quién entregó a cada alumno y hace el seguimiento de las emergencias, y el padre recibe un aviso en cada paso.

##### 5.2.4.1. Sprint Planning 4

| Sprint # | Sprint 4 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-11-23 |
| Time | 10:00 AM |
| Location | Reunión virtual por Microsoft Teams, con seguimiento por Discord |
| Prepared By | Salvador Chamorro Acero |
| Attendees (to planning meeting) | Chamorro Acero, Salvador Edward / De la Cruz De los Santos, Mathias Marcelo / Ortega Quintana, Jose Zacarias / Ramirez Ruiz, Nickolas / Su Caletti, Eddo |
| Sprint 3 Review Summary | En el Sprint 3 se publicó la primera versión de los Web Services de KidTrack en Java y Spring Boot, desplegados en Azure App Service, con su documentación en Swagger, y el FrontEnd dejó de usar la Fake API. Se aceptaron los 32 Story Points comprometidos. La retroalimentación de AV2 reconoció el despliegue y la documentación, y pidió pruebas HTTP reales, trazabilidad por historia, una matriz de hallazgos de validación y el cierre de las observaciones de AV1. |
| Sprint 3 Retrospective Summary | **Lo que salió bien:** mantener las mismas rutas de la API permitió cambiar la Fake API por el backend sin rehacer las vistas, y el despliegue automático con GitHub Actions publicó cada cambio sin pasos manuales. **Lo que se debe mejorar:** en el backend se integró el código con commits directos, sin Pull Requests, y las pruebas de aceptación no quedaron enlazadas a cada historia en el informe. **Acciones:** describir cada escenario nuevo con una prueba automática, registrar en el informe la prueba de cada historia y documentar con honestidad cómo se integró cada repositorio. |
| **Sprint Goal & User Stories** | |
| Sprint 4 Goal | **Nuestro enfoque es** que KidTrack controle a quién se entrega cada alumno y acompañe a la familia durante una emergencia: el administrador registra a las personas autorizadas, el conductor registra cada entrega y el seguimiento de la emergencia, y el padre recibe un aviso en cada paso. **Creemos que esto les da** a los padres la certeza de quién recibió a su hijo y de qué está pasando si ocurre una emergencia, y a los transportistas un respaldo de que cumplieron el procedimiento. **Lo confirmaremos cuando** el backend rechace una entrega a una persona no autorizada o duplicada, cuando una emergencia informe a los padres hasta que el administrador la cierre sin alarmarlos por una incidencia común, cuando las pruebas automáticas de esos escenarios pasen y cuando el backend y el FrontEnd publicados en Azure muestren estas funciones. |
| Sprint 4 Velocity | 13 Story Points. Es la cantidad de puntos que el equipo acepta para este sprint. |
| Sum of Story Points | 13 Story Points de 3 historias: US37 (3), US38 (5) y US39 (5). Las tres historias nacen de la retroalimentación del docente y de la tarea crítica "Registrar la entrega del alumno al responsable" de la User Task Matrix (sección 2.3.2). |

##### 5.2.4.2. Aspect Leaders and Collaborators

Para este sprint se tomaron como aspectos los tres bounded contexts que cambiaron, las pruebas automáticas, el despliegue y el informe.

| Team Member (Last Name, First Name) | GitHub Username | Stakeholder & Asset Management (L/C) | Trip Execution & Monitoring (L/C) | Notifications & Communication (L/C) | Pruebas automáticas (L/C) | Despliegue (L/C) | Informe (L/C) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Chamorro Acero, Salvador Edward | SALVA1704 | C | C | C | C | C | L |
| De la Cruz De los Santos, Mathias Marcelo | Dela050406 | L | L | L | L | L | C |
| Ortega Quintana, Jose Zacarias | Argox16 | C | C | C | C | C | C |
| Ramirez Ruiz, Nickolas | Bynickram02 | C | C | C | C | C | C |
| Su Caletti, Eddo | Asalreon520 | C | C | C | C | C | C |

##### 5.2.4.3. Sprint Backlog 4

El objetivo del Sprint 4 fue validar el Sprint 4 Goal mediante el registro de personas autorizadas, el registro de la entrega de cada alumno y el seguimiento de emergencias, todos con avisos a los padres.

De los 13 Story Points comprometidos en el Sprint Planning se aceptaron los 13. La aceptación de cada historia se contrastó con sus escenarios y con la prueba automática que los verifica, como se muestra después de la tabla.

**URL del Board:** [KidTrack](https://trello.com/invite/b/6b0e2f1b1dc1ee0186860de3/ATTI8550999e57934886cbd57ed83facd64fB6C7C7A9/kidtrack-sprint-4)

| Sprint # | Sprint 4 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **User Story** | | **Work-Item / Task** | | | | | |
| **Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| US37 | Personas Autorizadas | T01 | Persona autorizada en el backend | Crear el agregado AuthorizedPerson con nombre, documento, parentesco y teléfono, su repositorio y los datos de prueba. | 3 | Mathias | Done |
|  |  | T02 | Endpoints de personas autorizadas | Listar, registrar y eliminar personas autorizadas; solo el administrador registra y elimina, y se rechazan los duplicados. | 2 | Mathias | Done |
|  |  | T03 | Gestión en el FrontEnd | Mostrar y administrar las personas autorizadas de cada alumno en la vista de gestión de la comunidad. | 2 | Mathias | Done |
| US38 | Entrega a Persona Autorizada | T01 | Registro de entrega en el backend | Crear el agregado Handover con resultado entregado o no entregado; solo se registra durante un viaje en curso y una sola vez por alumno. | 4 | Mathias | Done |
|  |  | T02 | Endpoints de entregas | Listar las entregas de un viaje y registrar una entrega; solo el conductor del viaje o un administrador pueden hacerlo. | 2 | Mathias | Done |
|  |  | T03 | Avisos de entrega al padre | Generar en el backend los avisos ENTREGA y NO_ENTREGADO con el nombre de quien recibió al alumno. | 2 | Mathias | Done |
|  |  | T04 | Entrega en el FrontEnd | Permitir al conductor elegir a la persona autorizada al entregar a cada alumno y mostrar al padre quién lo recibió. | 4 | Mathias | Done |
| US39 | Seguimiento de Emergencias | T01 | Tipos de emergencia | Definir los tipos de emergencia con el servicio y el número que corresponde: SAMU 106, Policía 105 y Bomberos 116. | 2 | Mathias | Done |
|  |  | T02 | Llamada al servicio y novedades | Registrar que el conductor llamó al servicio y permitir enviar novedades mientras la emergencia está abierta. | 3 | Mathias | Done |
|  |  | T03 | Avisos de emergencia al padre | Avisar a los padres de los alumnos a bordo al declarar, actualizar y cerrar la emergencia, sin avisar por incidencias comunes. | 2 | Mathias | Done |
|  |  | T04 | Panel de emergencia en el FrontEnd | Mostrar el panel de seguimiento de la emergencia al conductor y al administrador, y los avisos en el centro de alertas. | 4 | Mathias | Done |
| — | Tareas generales del Sprint | T01 | Pruebas automáticas | Escribir las pruebas de personas autorizadas, entregas, emergencias e incidencias comunes contra la API. | 3 | Mathias | Done |
|  |  | T02 | Despliegue | Publicar en Azure las nuevas versiones del backend y del FrontEnd mediante sus workflows. | 1 | Mathias | Done |
|  |  | T03 | Correcciones de los capítulos I y II | Ajustar títulos, terminología y artefactos Lean UX según la retroalimentación de AV2. | 3 | Eddo | Done |
|  |  | T04 | Conclusiones y bibliografía | Redactar la versión final de las conclusiones y completar las fuentes. | 3 | Jose | Done |
|  |  | T05 | Documentar el Sprint 4 y cerrar observaciones | Redactar el Sprint 4, las matrices de trazabilidad y el cierre de observaciones de AV1 y AV2. | 6 | Salvador | Done |

**Aceptación de las historias del Sprint 4**

| Historia | Escenario | Prueba que lo verifica | Resultado esperado | Estado |
| :--- | :--- | :--- | :--- | :--- |
| US37 | S1 Registrar una persona autorizada | authorizedPersonsAreManagedByAdministrators | 201 Created con el nombre registrado; el conductor ve 2 autorizados del alumno | Aceptada |
| US37 | S2 Registro duplicado | authorizedPersonsAreManagedByAdministrators | 409 Conflict | Aceptada |
| US37 | S3 Solo el administrador | authorizedPersonsAreManagedByAdministrators | 403 Forbidden para el conductor al registrar y para el padre al listar; 204 al eliminar como administrador | Aceptada |
| US38 | S1 Entrega a persona autorizada | aStudentIsOnlyHandedOverToARegisteredPerson | 201 Created con resultado DELIVERED y aviso ENTREGA al padre | Aceptada |
| US38 | S2 Persona no autorizada o no entregado | aStudentIsOnlyHandedOverToARegisteredPerson | 400 si la persona es de otro alumno o el viaje no empezó; 403 para el padre y para otro conductor; NOT_DELIVERED con aviso NO_ENTREGADO | Aceptada |
| US38 | S3 Entrega duplicada | aStudentIsOnlyHandedOverToARegisteredPerson | 409 Conflict | Aceptada |
| US39 | S1 Declarar la emergencia | anEmergencyKeepsTheParentsInformedUntilItIsClosed | 201 Created con tipo EMERGENCIA, severidad HIGH y servicio "el SAMU" 106; un aviso para los padres de los alumnos a bordo | Aceptada |
| US39 | S2 Llamada y novedades | anEmergencyKeepsTheParentsInformedUntilItIsClosed | 200 con la hora de la llamada y la novedad; aviso ACTUALIZACION al padre | Aceptada |
| US39 | S3 Cierre e incidencia común | anEmergencyKeepsTheParentsInformedUntilItIsClosed y anOrdinaryIncidentDoesNotAlarmTheParents | 403 si el conductor intenta cerrar; 200 RESOLVED con el administrador; 400 al enviar novedades después del cierre; una avería no genera avisos | Aceptada |

##### 5.2.4.4. Development Evidence for Sprint Review

En el Sprint 4 los cambios del backend se hicieron en tres bounded contexts. En Stakeholder & Asset Management se agregó el agregado AuthorizedPerson con su controlador /api/v1/authorized-persons. En Trip Execution & Monitoring se agregó el agregado Handover con su controlador /api/v1/handovers y se amplió Incident con los tipos de emergencia, la llamada al servicio y las novedades. En Notifications & Communication, el manejador de eventos del viaje genera los avisos de entrega y de emergencia sin depender del FrontEnd. Las reglas se comprobaron con cuatro pruebas automáticas que llaman a la API con las cuentas de prueba. En el FrontEnd se agregaron la gestión de personas autorizadas, el registro de entregas y el panel de emergencia.

| Repository | Branch | Commit Id | Commit Message | Committed By | Committed on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | main | 708eb57 | docs(readme): describe the KidTrack backend on its own | Mathias De la Cruz | 25/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | main | a3400c2 | feat(stakeholder): add the persons authorized to receive each student | Mathias De la Cruz | 25/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | main | 7c49368 | feat(trip): add student handovers and force majeure emergencies | Mathias De la Cruz | 25/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | main | 4be481a | feat(notifications): inform parents about handovers and emergencies | Mathias De la Cruz | 25/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform | main | 3ca9881 | test: cover the handover and emergency scenarios | Mathias De la Cruz | 25/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 30916cc | fix: update README title | Dela0405 | 25/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 1029780 | feat(stakeholder): manage the persons authorized to receive each student | Dela0405 | 25/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 14d7702 | feat(trip): record who receives each student and follow up emergencies | Dela0405 | 25/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp | main | 61a37b1 | feat(notifications): show delivery and emergency alerts | Dela0405 | 25/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website | feature/video-about-the-product | 3846e5d | Merge pull request #10: add about-the-product video | Salvador Chamorro | 11/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-report | feature/final-report-closure | c711fed | docs(conclusions): finalize project conclusions and recommendations | Argox16 | 29/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-report | feature/final-report-closure | b574193 | docs(references): add methodological and technical sources | Argox16 | 29/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-report | feature/Corrections-and-improvements-for-chapters-1-through-4 | e5e84c4 | docs(chapter1): refine problem background and align actor roles with AV2 feedback. | Asaltron520 | 29/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-report | feature/Corrections-and-improvements-for-chapters-1-through-4 | 0a65029 | docs(chapter2): fix heading hierarchy and align guardian terminology in strategy. | Asaltron520 | 29/11/2026 |
| upc-pre-202620-1asi0729-7800-stackforge/kidtrack-report | feature/Corrections-and-improvements-for-chapters-1-through-4 | efc3b44 | docs(chapter2): standardize plan names to Basic, Intermediate, and Complete in glossary. | Asaltron520 | 29/11/2026 |

##### 5.2.4.5. Execution Evidence for Sprint Review

En este sprint la evidencia de ejecución se separa en cuatro partes, para distinguir lo que se publicó de lo que se probó: las pruebas automáticas de las reglas nuevas, las pruebas HTTP hechas contra el backend publicado en Azure, la navegación desde la Landing Page hasta la aplicación en distintos tamaños de pantalla, las funciones nuevas vistas en la aplicación publicada con cada rol y el manejo de errores.

**URL del FrontEnd:** https://victorious-tree-02a19840f.6.azurestaticapps.net

**1. Pruebas automáticas de las reglas del Sprint 4**

Las cuatro pruebas están en src/test/java/com/stackforge/kidtrack/platform/SadPathApiTests.java. Inician sesión con las cuentas de prueba y llaman a la API como lo haría la aplicación. El workflow de despliegue ejecuta mvn clean install, que corre estas pruebas antes de publicar; si alguna fallara, la nueva versión no se publicaría. Por eso, que el backend publicado ya muestre los nuevos endpoints (ver 5.2.4.7) confirma que las pruebas pasaron.

| ID | Prueba | Qué comprueba |
| :--- | :--- | :--- |
| AT-01 | authorizedPersonsAreManagedByAdministrators | Solo el administrador registra y elimina personas autorizadas, los duplicados se rechazan y el padre no puede listarlas. |
| AT-02 | aStudentIsOnlyHandedOverToARegisteredPerson | No hay entregas antes de iniciar el viaje ni a personas de otro alumno; se registra el "no entregado"; no se repite una entrega; el padre recibe el aviso. |
| AT-03 | anEmergencyKeepsTheParentsInformedUntilItIsClosed | La emergencia indica el servicio y su número, avisa a los padres de los alumnos a bordo, registra la llamada y las novedades, y solo el administrador la cierra. |
| AT-04 | anOrdinaryIncidentDoesNotAlarmTheParents | Una incidencia común, como una avería, no genera avisos de emergencia. |

**2. Prueba funcional HTTP del backend publicado en Azure**

Estas solicitudes se enviaron el 29/11/2026 a las 23:43 (hora de Lima) al backend publicado, sin usar datos simulados. Su objetivo es comprobar que el servicio responde y protege sus recursos, lo cual es distinto de comprobar que el despliegue terminó (sección 5.2.4.7).

| ID | Solicitud | Resultado esperado | Resultado obtenido | Tiempo |
| :--- | :--- | :--- | :--- | :--- |
| HTTP-01 | GET /v3/api-docs` | 200 con la especificación OpenAPI | 200 application/json, 31 rutas y 68 operaciones | 198 ms |
| HTTP-02 | GET /api/v1/plans` (sin token) | 200, porque los planes son públicos | 200 con los planes Básico, Intermedio y Completo | 196 ms |
| HTTP-03 | GET /api/v1/handovers (sin token) | 401, porque las entregas son privadas | 401 con cabecera WWW-Authenticate: Bearer | 71 ms |
| HTTP-04 | GET /api/v1/authorized-persons (sin token) | 401 | 401 con cabecera WWW-Authenticate: Bearer | 73 ms |
| HTTP-05 | POST /api/v1/incidents/1/updates (sin token) | 401 | 401 con cabecera WWW-Authenticate: Bearer | 84 ms |
| HTTP-06 | POST /api/v1/authentication/sign-in con cuerpo vacío | 400 con el detalle de la validación | 400 application/problem+json: "password: no debe estar vacío; email: no debe estar vacío" | 383 ms |

La misma prueba se hizo desde Swagger UI con el endpoint GET /api/v1/handovers, sin autorizarse. La respuesta muestra el 401 y las cabeceras de seguridad del servidor (HSTS, X-Frame-Options: DENY y X-Content-Type-Options: nosniff).

![HTTP-03: GET /api/v1/handovers sin token responde 401 desde Swagger UI](assets/images/Chapter-5/Sprint4/swagger-sprint4-handovers-401.png)


**3. Funciones nuevas en la aplicación publicada**

El 30/11/2026, entre las 00:31 y las 00:37 (hora de Lima), se ingresó a la aplicación publicada con las cuentas de prueba de cada rol. Las pantallas muestran los datos de prueba del entorno publicado, incluida una emergencia abierta el 25/11/2026 durante las pruebas del equipo. Para no alterar esos datos, en esta revisión no se registraron entregas ni se cerró la emergencia; esos pasos están cubiertos por las pruebas AT-02 y AT-03.

| ID | Rol | Pantalla | Qué se comprueba |
| :--- | :--- | :--- | :--- |
| APP-01 | Administrador | Gestión de Comunidad → Alumnos → Personas autorizadas | Cada alumno tiene su lista de personas que pueden recibirlo, con parentesco, documento y teléfono, y un formulario para registrar otra. |
| APP-02 | Administrador | Monitor de Viajes | La emergencia abierta aparece arriba con los alumnos a bordo, el servicio que corresponde (Policía 105), el envío de novedades y el cierre, que solo ve el administrador. |
| APP-03 | Conductor | Viajes → viaje en curso | El conductor ve la emergencia con los botones para llamar y registrar la llamada, y cada alumno tiene el botón "Entregar". |
| APP-04 | Conductor | Entregar a un alumno | Solo se puede elegir a una persona autorizada o marcar que la persona no está registrada; en ese caso el alumno no se entrega y se avisa al padre. |
| APP-05 | Padre de familia | Seguir Bus | El padre ve qué pasó, que sus hijos están bien, quién está a cargo y a qué servicio se está contactando, sin ver los nombres de alumnos de otras familias. |
| APP-06 | Padre de familia | Alertas → Notificaciones | Llega el aviso "Emergencia en ruta" con el estado de sus hijos, el conductor, el vehículo y el servicio que se va a contactar. |

<p>
  <img src="assets/images/Chapter-5/Sprint4/app-admin-personas-autorizadas.png" width="380" alt="APP-01: personas autorizadas para recibir a un alumno">
  <img src="assets/images/Chapter-5/Sprint4/app-admin-emergencia.png" width="380" alt="APP-02: emergencia en el Monitor de Viajes del administrador">
</p>

<p>
  <img src="assets/images/Chapter-5/Sprint4/app-conductor-emergencia-entregas.png" width="380" alt="APP-03: emergencia y botones de entrega en el viaje del conductor">
  <img src="assets/images/Chapter-5/Sprint4/app-conductor-entrega.png" width="380" alt="APP-04: el conductor elige quién recibe al alumno">
</p>

<p>
  <img src="assets/images/Chapter-5/Sprint4/app-padre-emergencia.png" width="380" alt="APP-05: el padre sigue la emergencia en Seguir Bus">
  <img src="assets/images/Chapter-5/Sprint4/app-padre-notificaciones.png" width="380" alt="APP-06: aviso de emergencia en las notificaciones del padre">
</p>

**4. Manejo de errores en la aplicación**

| ID | Caso | Resultado esperado | Resultado obtenido |
| :--- | :--- | :--- | :--- |
| ERR-01 | Abrir la aplicación con una sesión vencida (token expirado el 19/11/2026) | La aplicación detecta el 401 y lleva al usuario a iniciar sesión | El backend responde 401, pero la aplicación muestra el inicio con todos los contadores en 0 y sin aviso (hallazgo #3, sección 5.3.5) |

<img src="assets/images/Chapter-5/Sprint4/webapp-sesion-expirada-mobile.png" width="320" alt="ERR-01: inicio del padre con la sesión vencida">

**Validación del Sprint 4 Goal**

| Condición del Sprint Goal | Evidencia | Resultado |
| :--- | :--- | :--- |
| El backend rechaza una entrega a una persona no autorizada o duplicada | AT-02 | Cumplida |
| Una emergencia informa a los padres hasta que el administrador la cierra, sin alarmarlos por una incidencia común | AT-03 y AT-04 | Cumplida |
| Las pruebas automáticas de esos escenarios pasan | Workflow mvn clean install previo al despliegue | Cumplida |
| El backend y el FrontEnd publicados muestran las funciones nuevas | HTTP-01 (68 operaciones, incluidas /authorized-persons y /handovers), APP-01 a APP-06 y 5.2.4.7 | Cumplida |

##### 5.2.4.6. Services Documentation Evidence for Sprint Review

En este sprint se agregaron siete operaciones a la documentación OpenAPI, que pasó de 61 a 68 operaciones. Siguen las mismas convenciones del Sprint 3: recursos en plural bajo /api/v1, verbos HTTP según la acción, respuestas en JSON y errores con el formato ProblemDetail.

- **URL base:** https://kidtrack-platform-amfpcyand9b8hrdz.chilecentral-01.azurewebsites.net/api/v1
- **Swagger UI:** https://kidtrack-platform-amfpcyand9b8hrdz.chilecentral-01.azurewebsites.net/swagger-ui.html

**Stakeholder & Asset Management – Personas autorizadas**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /authorized-persons | Listar las personas autorizadas (administrador y conductor) | GET | GET {base}/authorized-persons?childId={id} | Query: childId (opcional) | 200 con la lista. 403 para el padre. |
| /authorized-persons | Registrar una persona autorizada (administrador) | POST | POST {base}/authorized-persons | Body: childId, fullName, documentNumber, relationship, phone | 201 con el recurso creado. 409 si ya está registrada para ese alumno. 403 si no es administrador. |
| /authorized-persons/{authorizedPersonId} | Eliminar una persona autorizada (administrador) | DELETE | DELETE {base}/authorized-persons/{id} | Path: id | 204 sin cuerpo. |

**Trip Execution & Monitoring – Entregas**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /handovers | Listar las entregas, de la más antigua a la más reciente | GET | GET {base}/handovers?tripId={id} | Query: tripId (opcional) | 200 con la lista. |
| /handovers | Registrar la entrega de un alumno (conductor del viaje o administrador) | POST | POST {base}/handovers | Body: tripId, childId, authorizedPersonId (si se entregó) o receiverName (si no se entregó) | 201 con outcome DELIVERED o NOT_DELIVERED. 400 si el viaje no está en curso o la persona es de otro alumno. 403 para el padre u otro conductor. 409 si el alumno ya fue entregado. |

**Trip Execution & Monitoring – Emergencias**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /incidents | Reportar una incidencia o declarar una emergencia | POST | POST {base}/incidents | Body: tripId, type, severity, description, emergencyType (ACCIDENTE, ASALTO, MEDICA o INCENDIO), location, studentIds | 201 con serviceName y servicePhone si es emergencia. 409 si el viaje ya tiene una emergencia abierta. |
| /incidents/{incidentId}/service-calls | Registrar la llamada al servicio de emergencia (conductor) | POST | POST {base}/incidents/{id}/service-calls | Path: id | 200 con serviceContactedAt. 400 si no la registra el conductor del viaje. |
| /incidents/{incidentId}/updates | Enviar una novedad de la emergencia | POST | POST {base}/incidents/{id}/updates | Path: id. Body: message, studentsSafe | 200 con la lista de novedades. 400 si la emergencia ya está cerrada. |
| /incidents/{incidentId} | Cerrar la emergencia (administrador) | PATCH | PATCH {base}/incidents/{id} | Path: id. Body: status RESOLVED, resolution | 200 con status RESOLVED y resolvedAt. 403 para el conductor. |

![Swagger UI con los recursos del Sprint 4](assets/images/Chapter-5/Sprint4/swagger-sprint4-endpoints.png)

##### 5.2.4.7. Software Deployment Evidence for Sprint Review

En el Sprint 4 no se crearon recursos nuevos en Azure. Las nuevas versiones se publicaron con los mismos workflows del Sprint 3, que se ejecutan al subir cambios a la rama main.

**Web Services**

- Los commits del 25/11/2026 en main activaron el workflow "Build and deploy JAR app to Azure Web App - kidtrack-platform", que compila con Maven, ejecuta las pruebas y publica el archivo .jar en Azure App Service.
- La documentación publicada pasó de 61 operaciones (Sprint 3) a 68 operaciones en 31 rutas, e incluye los recursos Authorized persons y Handovers.
- La ejecución #2 del workflow, con el commit `3ca9881` del 25/11/2026 a las 14:23, terminó correctamente en 1 min 43 s.

![Ejecución del workflow de despliegue de los Web Services en el Sprint 4](assets/images/Chapter-5/Sprint4/actions-platform-sprint4.png)

**URL:** https://kidtrack-platform-amfpcyand9b8hrdz.chilecentral-01.azurewebsites.net/api/v1

![Swagger UI del backend publicado con los recursos del Sprint 4](assets/images/Chapter-5/Sprint4/swagger-sprint4-overview.png)

**FrontEnd**

- Los commits del 25/11/2026 en `main` activaron el workflow de Azure Static Web Apps, que compila la aplicación Angular y publica la nueva versión con la gestión de personas autorizadas, el registro de entregas y el panel de emergencia.
- La ejecución #5 del workflow "Azure Static Web Apps CI/CD", con el commit `61a37b1` del 25/11/2026 a las 14:26, terminó correctamente en 1 min 33 s.

![Ejecución del workflow de despliegue del FrontEnd en el Sprint 4](assets/images/Chapter-5/Sprint4/actions-webapp-sprint4.png)

**URL:** https://victorious-tree-02a19840f.6.azurestaticapps.net

**Landing Page**

- El 11/11/2026 se integró en `main` el Pull Request #10, que incrusta el video About-the-Product en la sección "Conoce KidTrack en video". GitHub Pages publicó el cambio automáticamente.

![Pull Requests de la Landing Page con el #10 del video About-the-Product](assets/images/Chapter-5/Sprint4/landing-prs-sprint4.png)

**URL:** https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/#about

##### 5.2.4.8. Team Collaboration Insights during Sprint

En este sprint el desarrollo del backend y del FrontEnd lo integró Mathias, mientras que el informe se trabajó en ramas por tema con Pull Requests. Para responder a la observación de AV2 sobre trazabilidad, la siguiente matriz resume cómo se integró cada producto en todo el proyecto. Los datos salen del historial de Git de cada repositorio.

| Producto | Bounded context o tema | Rama de trabajo | Integración | Autor | Integró |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FrontEnd (Sprint 2) | Subscription & Plan Management | feature/subscription-and-plan-management | PR #1 y #2 | Nickolas | Bynickram02 |
| FrontEnd (Sprint 2) | Trip Execution & Monitoring | feature/trip-execution-and-monitoring | PR #3 | Nickolas | Bynickram02 |
| FrontEnd (Sprint 2) | Notifications & Communication | feature/notifications-and-communication | PR #4 | Salvador | Salvador Chamorro |
| FrontEnd (Sprint 2) | Identity & Access Management | feature/identity-and-access-management | PR #5 | Jose | Argox16 |
| FrontEnd (Sprint 2) | Fleet & Route Planning | feature/fleet-and-route-planning | PR #6 | Eddo | Eddo Su Caletti |
| FrontEnd (Sprint 2) | Shared | feature/shared | PR #7 | Nickolas | Bynickram02 |
| FrontEnd (Sprint 2) | Stakeholder & Asset Management | stakeholder-and-asset-management | PR #8 | Mathias | Dela0405 |
| FrontEnd (Sprint 2) | Release a main | develop → main | PR #9 | Equipo | Dela050406 |
| FrontEnd (Sprint 3 y 4) | Conexión con el backend, entregas y emergencias | main | Commits directos | Nickolas, Mathias | — |
| Web Services (Sprint 3 y 4) | Los seis bounded contexts | develop y main | Commits directos con el autor de cada parte | Mathias, Nickolas, Eddo, Salvador | — |
| Landing Page | Secciones de la página | feature/Nav-layout-base, feature/hero-stats, feature/cta-footer, feature/plans-how | PR #1 a #4 | Mathias, Nickolas, Jose, Salvador | Cada autor |
| Landing Page | Releases y video | develop → main, feature/video-about-the-product | PR #5 a #10 | Equipo, Salvador | Dela0405, Dela050406, Salvador Chamorro |
| FrontEnd (cierre) | Corrección de hallazgos de validación | fix/date-selection-and-expired-session | PR #10 | Nickolas | Bynickram02 |
| Landing Page (cierre) | Corrección de hallazgos de validación | fix/landing-title-typography | PR #11 | Nickolas | Bynickram02 |
| Informe | Capítulos, sprints y cierre | feature/chapter-*, feature/sprint3, feature/report-updates, feature/final-report-closure | PR #1 a #87 | Equipo | El autor de cada rama |

El historial muestra que el FrontEnd del Sprint 2, la Landing Page y el informe siguieron el flujo de GitFlow con ramas y Pull Requests, mientras que el backend y los cambios del FrontEnd de los Sprints 3 y 4 se integraron con commits directos. En esos commits cada aporte conserva a su autor, pero no hay una revisión registrada en un Pull Request. El equipo lo reconoce como una oportunidad de mejora del proceso.

En el repositorio de los Web Services, la gráfica de contribuciones de noviembre muestra los commits del Sprint 3 (semana del 9 de noviembre) y los del Sprint 4 (semana del 23 de noviembre), con el detalle por autor.

![Insights de los Web Services en el Sprint 4](assets/images/Chapter-5/Sprint4/insights-platform-sprint4.png)

En el FrontEnd, la gráfica de la rama `main` muestra los commits de Nickolas en la semana del 9 de noviembre (Sprint 3) y los de Mathias en la semana del 23 de noviembre (Sprint 4).

![Insights del FrontEnd en el Sprint 4](assets/images/Chapter-5/Sprint4/insights-webapp-sprint4.png)

En el informe, el trabajo del Sprint 4 se integró a `develop` con los Pull Requests #86 (conclusiones y recomendaciones) y #87 (bibliografía), ambos de Jose.

![Pull Requests del informe en el Sprint 4](assets/images/Chapter-5/Sprint4/report-prs-sprint4.png)

### 5.3. Validation Interviews

La validación con usuarios es una fase crítica dentro del ciclo de desarrollo ágil de **KidTrack**, la cual permite contrastar los artefactos de software implementados (Landing Page y WebApp) frente a las expectativas, necesidades y fricciones reales de nuestros stakeholders clave. Esta sección detalla el diseño metodológico de los instrumentos de recolección de datos qualitativos, el registro de las sesiones de prueba en entornos controlados y la síntesis de los hallazgos para orientar las iteraciones del producto de cara a la entrega final.

##### Tipos de evidencia de validación

Para evitar confundir evidencias de distinta naturaleza, la validación del producto se organiza en cuatro tipos complementarios. Solo las entrevistas corresponden a sesiones con usuarios reales; las demás son verificaciones realizadas por el equipo.

| Tipo de evidencia | Quién la realiza | Versión evaluada | Qué demuestra | Sección |
| :--- | :--- | :--- | :--- | :--- |
| Entrevistas de validación | 3 conductores y 2 padres de familia (usuarios reales) | AV2 desplegada | Comprensión de la propuesta y facilidad de las tareas (escala 1-7) | 5.3.2 |
| Evaluación heurística | Equipo StackForge | AV2 desplegada | Problemas de usabilidad, inclusión y arquitectura de información | 5.3.3 |
| Pruebas automáticas de aceptación | Equipo StackForge, contra la API | Sprint 4 | Cumplimiento de las reglas de negocio de cada escenario | 5.2.4.3 |
| Recorrido funcional por rol | Equipo StackForge | Sprint 4 desplegada | Que cada flujo nuevo se completa de principio a fin | 5.3.4 |

Los participantes de las entrevistas representan a las User Personas definidas en la sección 2.3.1: los tres conductores corresponden al segmento **Drivers** (Arturo Núñez) y los dos padres de familia al segmento **Parents** (Fernando Nery). Las tareas L1 a L4 evaluaron la Landing Page y las tareas P1 a P5 y A1 a A3 la aplicación web.

#### 5.3.1. Diseño de Entrevistas
Con el objetivo de validar la usabilidad, arquitectura de información y propuesta de valor de la plataforma **KidTrack** (Web & App) en su fase de entrega AV2, se diseñó una guía de entrevistas cualitativas estructurada. El diseño del instrumento responde a la necesidad de evaluar el comportamiento de los usuarios en tiempo real ante las interfaces desplegadas, garantizando preguntas abiertas, sin sesgos ni lenguaje inducido.

El instrumento se divide en una sección de preguntas demográficas generales y dos bloques específicos orientados a cada uno de nuestros segmentos objetivos clave:

##### Preguntas Generales (Demográficas y Contexto Tecnológico)
- ¿Cuál es su nombre completo y edad?
- ¿En qué distrito o zona reside actualmente?
- ¿Cuál es el dispositivo o herramienta tecnológica que utiliza con mayor frecuencia en su día a día (Smartphone Android/iOS, PC Windows/Mac)?
- ¿Podría describir brevemente la composición de su entorno familiar (hijos en edad escolar, personas a cargo)?

##### Preguntas para Segmento Objetivo 1: Conductor 
- ¿En qué distrito o zona sueles realizar tus rutas de transporte escolar?
- ¿Trabajas de manera independiente o para una empresa / asociación de transporte?
- Cuéntame cómo es un día normal de trabajo desde que inicias el recorrido hasta que entregas al último estudiante.
- Al interactuar con la pantalla "Mis Rutas" de KidTrack en el celular, ¿te resulta claro cómo seleccionar tu trayecto e iniciar el viaje?
- Al detenerte en una parada, ¿qué tan fácil te resulta ubicar al estudiante y marcar su estado ("Abordado" / "Ausente") con un solo toque?
- Respecto a los botones e íconos en pantalla, ¿consideras que su tamaño te permite interactuar de forma segura sin distraerte al conducir?
- Si encuentras tráfico pesado o un imprevisto en la vía, ¿resulta intuitivo el acceso al botón de "Reportar Incidencia"?
- ¿El contraste de los colores principales te permite leer la pantalla de un vistazo bajo la luz solar directa mientras conduces?
- ¿Qué ajuste o simplificación le harías a esta interfaz para que requiera la mínima lectura posible mientras estás al volante?
- Si tuvieras que usar esta herramienta diariamente en tus rutas, ¿qué funcionalidad considerarías indispensable mantener o mejorar?

##### Preguntas para Segmento Objetivo 2: Padre de Familia
- ¿Desde hace cuánto tiempo utilizas el servicio de transporte escolar para tu hijo/a?
- ¿Con qué frecuencia revisas aplicaciones en tu teléfono móvil mientras tu hijo/a está en camino al colegio o a casa?
- Cuéntame cómo te enteras actualmente del trayecto de tu hijo/a y qué tan tranquilo/a te sientes con ese método.
- ¿Qué es lo primero que te llama la atención o ubicas visualmente al abrir el mapa de seguimiento mientras tu hijo/a está en camino?
- En cuanto a las alertas de notificación ("Abordado", "En Trayecto", "Entregado"), ¿qué información esperas recibir en cada una y con qué frecuencia te gustaría que aparezcan?
- ¿Qué datos de los que aparecen en la pantalla te parecen más útiles y cuáles consideras que están de más?
- ¿Podrías revisar el historial de viajes para ver los horarios de llegada de la semana pasada y comentarme qué tan fácil o difícil fue encontrar ese registro?
- ¿Qué opinas de la información visualizada sobre los datos del vehículo, la placa y el perfil del conductor asignado?
- Al interactuar con la plataforma, ¿qué elementos visuales te generan mayor confianza y cuáles te generan duda o confusión?

#### 5.3.2. Registro de Entrevistas

#### Segmento 1: Conductor

##### Entrevista 1

| Campo | Detalle |
|---|---|
| **Nombres** | Juan Diego |
| **Apellidos** | León |
| **Edad** | 25 |
| **Distrito** | Salamanca (Rutas en La Molina, San Borja, Surco, San Isidro) |
| **Ocupación** | Conductor de Movilidad Escolar / Transportista |
| **Vehículo que posee** | Minivan amplia (vehículo de varias filas) |
| **Fecha de la entrevista** | 11/11/2026 |
| **Entrevistador** | Eddo Su Caletti |
| **Inicio en el video** | 00:09 |
| **Fin en el video** | 12:14 |
| **URL** | [Validation](https://1drv.ms/v/c/a3bda66c80e2095c/IQCvTO_P1wNxRZiq_ycfS5KhAUr919Xetdm4GTSSD5VLfyw?e=UqDVDa) |

![Entrevista 1](assets/images/Chapter-5/validation/interview1.png)

**Resumen:** El entrevistado valoró positivamente la interfaz, indicando que la creación de viajes y el acceso a las funciones son muy directos y fáciles de ubicar ("como al ojo"). Consideró que los botones están bien distribuidos y el botón de reportar incidencia es accesible al encontrarse cerca del mapa. Como recomendación principal, sugirió que la aplicación abra directamente el mapa al iniciar sesión y que se integre una alerta de tráfico en tiempo real cambiando el color de las vías.

| Tarea | Resultado | Facilidad (1-7) | Observación principal |
|---|---|---|---|
| **L1** | Completada sin ayuda | 7 | Interfaz muy didáctica y fácil de ubicar. |
| **L2** | Completada sin ayuda | 7 | Acceso rápido a las rutas asignadas en los distritos. |
| **L3** | Completada sin ayuda | 6 | Buena visibilidad y organización de las opciones. |
| **L4** | Completada sin ayuda | 7 | Recepción fluida de alertas y avisos en ruta. |
| **P1** | Completada sin ayuda | 6 | Botón de reporte de incidencias bien ubicado debajo del mapa para un clic rápido. |
| **P2** | Completada sin ayuda | 7 | Muy fácil de usar al llegar a una parada para registrar el estado del estudiante. |
| **P3** | Completada sin ayuda | 7 | Visualización clara de los perfiles y datos del vehículo. |
| **P4** | Completada sin ayuda | 6 | Seguimiento correcto de los puntos de recojo y retorno. |
| **P5** | Completada sin ayuda | 6 | Los colores no son fluorescentes y se distinguen muy bien bajo la luz solar directa. |

##### Entrevista 2

| Campo | Detalle |
|---|---|
| **Nombres** | Renzo |
| **Apellidos** | Arévalo |
| **Edad** | 27 |
| **Distrito** | Surco |
| **Ocupación** | Conductor de movilidad escolar |
| **Entrevistador** | Jose Zacarias Ortega |
| **Inicio en el video** | 12:16 |
| **Fin en el video** | 24:04 |
| **URL** | [Validation](https://1drv.ms/v/c/a3bda66c80e2095c/IQCvTO_P1wNxRZiq_ycfS5KhAUr919Xetdm4GTSSD5VLfyw?e=UqDVDa) |

![Entrevista 2](assets/images/Chapter-5/validation/interview2.png)

**Resumen:** El conductor Renzo destacó la agilidad para alternar entre las paradas de los escolares y la claridad de la interfaz principal Home. Señaló que los elementos visuales son precisos y reducen la distracción mientras conduce. Como sugerencia, indicó que sería útil incorporar un acceso directo para ver la hora de llegada en posibles casos de tráfico.
| Tarea | Resultado | Facilidad (1-7) | Observación principal |
|---|---|---|---|
| **L1** | Completada sin ayuda | 7 | Estructura limpia y fácil de comprender de inicio a fin. |
| **L2** | Completada sin ayuda | 6 | Visualización adecuada de las zonas de cobertura. |
| **L3** | Completada sin ayuda | 7 | Acceso ordenado a la configuración general del viaje. |
| **L4** | Completada sin ayuda | 7 | Notificaciones claras sin saturar la pantalla principal. |
| **P1** | Completada sin ayuda | 6 | Reporte rápido de incidencias operativas en la vía. |
| **P2** | Completada con ayuda | 6 | Identificó el botón exacto para confirmar asistencia múltiple. |
| **P3** | Completada sin ayuda | 7 | Datos del vehículo y documentos en regla presentados con claridad. |
| **P4** | Completada sin ayuda | 6 | Buen seguimiento de la ruta planeada en el distrito. |
| **P5** | Completada sin ayuda | 7 | Sistema de alertas entendido con éxito. |

##### Entrevista 3

| Campo | Detalle |
|---|---|
| **Nombres** | Victor |
| **Apellidos** | Gutierrez |
| **Edad** | 23 |
| **Distrito** | San Borja |
| **Ocupación** | Conductor de movilidad escolar |
| **Entrevistador** | Jose Zacarias Ortega |
| **Inicio en el video** | 24:06 |
| **Fin en el video** | 32:56 |
| **URL** | [Validation](https://1drv.ms/v/c/a3bda66c80e2095c/IQCvTO_P1wNxRZiq_ycfS5KhAUr919Xetdm4GTSSD5VLfyw?e=UqDVDa) |

![Entrevista 3](assets/images/Chapter-5/validation/interview3.png)

**Resumen:** El participante valoró de forma muy favorable la fluidez general de la herramienta de navegación como Home, los demás accesos y el panel de control del conductor. Resaltó que los íconos representativos facilitan la identificación inmediata del estado de los escolares (presente, ausente o tardanza).

| Tarea | Resultado | Facilidad (1-7) | Observación principal |
|---|---|---|---|
| **L1** | Completada sin ayuda | 7 | Navegación intuitiva por las secciones informativas. |
| **L2** | Completada sin ayuda | 7 | Identificación rápida de las rutas asignadas por zonas. |
| **L3** | Completada sin ayuda | 6 | Menús desplegables claros y responsivos. |
| **L4** | Completada sin ayuda | 7 | Recepción oportuna de mensajes y avisos del sistema. |
| **P1** | Completada sin ayuda | 7 | Botones de emergencia y reporte ubicados de manera estratégica. |
| **P2** | Completada sin ayuda | 7 | Registro de pasajeros sumamente ágil en cada parada. |
| **P3** | Completada sin ayuda | 6 | Perfil del conductor accesible con un par de toques. |
| **P4** | Completada sin ayuda | 7 | Monitoreo constante y estable de los puntos de control. |
| **P5** | Completada sin ayuda | 6 | Textos con tamaño legible incluso con iluminación exterior fuerte. |

---

#### Segmento 2: Padre de familia


##### Entrevista 1

| Campo | Detalle |
|---|---|
| **Nombres** | Esmeralda |
| **Apellidos** | Andrade |
| **Edad** | 25 |
| **Distrito** | Surco |
| **Ocupación** | Madre de familia |
| **Hijos** | 1 |
| **Entrevistador** | Jose Zacarias Ortega |
| **Inicio en el video** | 33:01 |
| **Fin en el video** | 43:43 |
| **URL** | [Validation](https://1drv.ms/v/c/a3bda66c80e2095c/IQCvTO_P1wNxRZiq_ycfS5KhAUr919Xetdm4GTSSD5VLfyw?e=UqDVDa)|

![Entrevista 4](assets/images/Chapter-5/validation/interview4.png)

**Resumen:** La madre de familia destacó la tranquilidad que le otorga ver la ubicación en tiempo real del vehículo de movilidad escolar. Consideró que el panel de seguimiento es amigable y le permite reportar y ver las inasistencias de manera anticipada sin complicaciones.

| Tarea | Resultado | Facilidad (1-7) | Observación principal |
|---|---|---|---|
| **L1** | Completada sin ayuda | 7 | Pantalla principal clara sobre los servicios ofrecidos. |
| **A1 / P1** | Completada sin ayuda | 7 | Proceso de registro de usuario directo y sin fricciones. |
| **A2** | Completada sin ayuda | 7 | Envío de mensajes de aviso de tardanza o ausencia fluido. |
| **A3** | Completada sin ayuda | 6 | Configuración de notificaciones personalizada de forma sencilla. |
| **P1** | Completada sin ayuda | 7 | Seguimiento en tiempo real del mapa muy tranquilizador. |
| **P2** | Completada sin ayuda | 7 | Verificación de datos del transportista confiable. |
| **P3** | Completada con ayuda | 5 | Le tomó un instante ubicar el historial de viajes pasados dentro del menú secundario. |
| **P4** | Completada sin ayuda | 7 | Diseño limpio y colores agradables a la vista. |

##### Entrevista 2

| Campo | Detalle |
|---|---|
| **Nombres** | Jesus Denilson |
| **Apellidos** | Quiroz Tarqui |
| **Edad** | 28 |
| **Distrito** | San Borja |
| **Ocupación** | Padre de familia |
| **Entrevistador** | Salvador Chamorro |
| **Inicio en el video** | 43:43 |
| **Fin en el video** | 51:04 |
| **URL** | [Validation](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201914367_upc_edu_pe/IQB1Z8pqNy_GR7Kpt1kQiHdtAVt6FZj6ysySHZxEBzZn5Uc?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=VwG7WE) |

![Entrevista 3](assets/images/Chapter-5/validation/Entrevista_jesus_padre_de_familia.png)

**Resumen:** El entrevistado comentó que las herramientas son de mucha utilidad, el mapa funciona correctamente, le parece importante el tema de las notificaciones y en cuanto al diseño le pareció que todo es bastante fácil de intuir; es una plataforma que tiene lo necesario, quizá se podría corregir alguna que otra cosa visualmente, pero en general su apreciación en cuanto a la parte técnica fue bastante favorable.

| Tarea | Resultado | Facilidad (1-7) | Observación principal |
|---|---|---|---|
| **L1** | Completada sin ayuda | 7 | Entendió lo que ofrece KidTrack sin necesidad de explicaciones. |
| **L2** | Completada sin ayuda | 7 | Ubicó la información que buscaba sin dificultad. |
| **L3** | Completada sin ayuda | 7 | Ingresó a la aplicación sin problemas. |
| **L4** | Completada sin ayuda | 7 | Se movió por el menú con naturalidad. |
| **P1** | Completada sin ayuda | 7 | Encontró el seguimiento del bus sin ayuda. |
| **P2** | Completada sin ayuda | 7 | Entendió los avisos sin que se los explicaran. |
| **P3** | Completada sin ayuda | 6 | Le parecieron útiles los datos principales, pero sugirió quitar algunos elementos innecesarios. |
| **P4** | Completada sin ayuda | 7 | Accedió al historial sin dificultad. |
| **P5** | Completada sin ayuda | 5 | Accedió a los datos, pero considera que falta más información del conductor. |

---
#### Resultados generales
| Tarea | Completada sin ayuda | Completada con ayuda | No completada | Facilidad promedio (1-7) |
|---|:---:|:---:|:---:|:---:|
| **L1** | 4 | 0 | 0 | 7.0 |
| **L2** | 3 | 0 | 0 | 6.7 |
| **L3** | 3 | 0 | 0 | 6.3 |
| **L4** | 3 | 0 | 0 | 7.0 |
| **A1 / P1** | 1 | 0 | 0 | 7.0 |
| **A2** | 1 | 0 | 0 | 7.0 |
| **A3** | 1 | 0 | 0 | 6.0 |
| **A4** | 0 | 0 | 0 | 0.0 |
| **A5** | 0 | 0 | 0 | 0.0 |
| **P2** | 3 | 1 | 0 | 6.8 |
| **P3** | 4 | 0 | 0 | 6.8 |
| **P4** | 3 | 1 | 0 | 6.0 |
| **P5** | 4 | 0 | 0 | 6.5 |

En términos generales, las evaluaciones de usabilidad demostraron que los flujos principales de la plataforma son intuitivos y de fácil adopción para los usuarios. Las tareas relacionadas con la exploración en la *Landing Page* (**L1**), la recepción de avisos (**L4**), el registro de usuario (**A1 / P1**) y el envío de avisos de tardanza o ausencia (**A2**) obtuvieron las calificaciones más altas de facilidad (promedio de 7.0), destacando la claridad de los botones principales y la calidad visual de las interfaces. Sin embargo, se identifican problemas recurrentes en tareas de alta complejidad temporal o de personalización, como la selección de fechas no consecutivas o parámetros avanzados en módulos específicos (**A3/P4**) y ciertas dificultades con el tamaño de tipografías iniciales para usuarios con fatiga visual. Las principales diferencias entre segmentos radicaron en que los apoderados priorizan la agilidad y transparencia en la ubicación de recojo y alertas en tiempo real, mientras que los conductores exigen mayor control sobre la marcación rápida y el estado de disponibilidad del vehículo.

#### 5.3.3. Evaluaciones según heurísticas

A continuación, se presenta la sesión de evaluación de usabilidad, arquitectura de información y diseño inclusivo realizada sobre la plataforma **KidTrack** (Web & App), siguiendo la estructura y formato especificados en el Anexo D.

---

| Campo | Detalle |
| :--- | :--- |
| **Evaluación** | UX Heuristics & Principles Evaluation<br>*(Usability - Inclusive Design - Information Architecture)* |
| **Carrera** | Ingeniería de Software |
| **Curso** | 1ASI0729 Desarrollo de Aplicaciones Open Source |
| **Sección** | NRC 7800 |
| **Profesor** | Robles Fernández, Iván |
| **Auditores (Equipo de Trabajo)** | • Su Caletti, Eddo (U20221A390)<br>• Chamorro Acero, Salvador Edward (U201914367)<br>• De la Cruz De los Santos, Mathías Marcelo (U202424059)<br>• Ramírez Ruiz, Nickolas (U202415551)<br>• Ortega Quintana, José Zacarías (U202316852) |
| **Cliente(s)** | Padres de Familia y Conductores |

#### SITE / APP A EVALUAR:
- **KidTrack Landing Page:** https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/
- **KidTrack WebApp & Mobile Interface:** https://victorious-tree-02a19840f.6.azurestaticapps.net/identity-and-access-management/sign-in?redirect=%2Fhome

#### TAREAS A EVALUAR:
El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:
1. Visualización y seguimiento del mapa en tiempo real durante el trayecto escolar.
2. Consulta y filtrado de registros en el Historial de Viajes y Asistencia.
3. Marcación rápida de estado de abordaje del estudiante por parte del conductor ("Abordado" / "Ausente").
4. Envío de alertas y notificaciones push de cambio de estado de la unidad.
5. Reporte rápido de incidencias o tráfico por parte del conductor al volante.
6. Visualización de datos de identificación del vehículo, placa y perfil del conductor asignado.

**No están incluidas en esta versión de la evaluación las siguientes tareas:**
1. Configuración de métodos de pago y facturación recurrente de la mensualidad.
2. Gestión de múltiples rutas simultáneas para empresas de transporte escolar masivas.
3. Integración con sistemas de videovigilancia en vivo dentro de la unidad vehicular.

---

#### ESCALA DE SEVERIDAD:
Los errores identificados han sido puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
| :---: | :--- |
| **1** | **Problema superficial:** Puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| **2** | **Problema menor:** Puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja para resolverlo de cara al siguiente release. |
| **3** | **Problema mayor:** Ocurre frecuentemente o los usuarios no son capaces de resolverlo. Es importante que sea corregido y se le debe asignar una prioridad alta. |
| **4** | **Problema muy grave:** Un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

---

#### TABLA RESUMEN DE EVALUACIÓN HEURÍSTICA:

| # | Hallazgo / Problema Identificado | Escala de Severidad (1-4) | Heurística / Principio Violado |
| :-: | :--- | :-: | :--- |
| **1** | Tipografía reducida en los títulos principales de la Landing Page. | **2** | **Inclusive Design:** Visibilidad y legibilidad |
| **2** | Restricción de selección continua en fechas de reserva. | **3** | **Usability:** Flexibilidad y eficiencia de uso |

---

#### DESCRIPCIÓN DETALLADA DE PROBLEMAS:

##### PROBLEMA #1: Tipografía reducida en los títulos principales de la Landing Page
- **Severidad:** 2 (Problema menor)
- **Heurística violada:** Inclusive Design - Visibilidad y legibilidad
- **Problema:** Durante las pruebas de usabilidad con los entrevistados, se obtuvo que el texto inicial e informativo en la vista principal presenta grosores de línea y tamaños ligeramente reducidos, lo que genera ligera fatiga visual o dificultad de lectura rápida para usuarios con menor agudeza visual. 

![Problema 1](assets/images/Chapter-5/validation/Problema_eu_1.png)


- **Recomendación:** Aumentar el peso de fuente (`font-weight`) y el tamaño base de los títulos principales en la Landing Page, garantizando un contraste adecuado y una lectura inclusiva.

##### PROBLEMA #2: Restricción de selección continua en fechas de reserva
- **Severidad:** 3 (Problema mayor)
- **Heurística violada:** Usability - Coincidencia entre el sistema y el mundo real / Flexibilidad y eficiencia de uso
- **Problema:** Durante las pruebas realizadas en campo, el usuario no comprende el motivo por el cual ciertas fechas en el calendario no se pueden seleccionar, generando confusión al no recibir retroalimentación del estado de disponibilidad. 

![Problema 2](assets/images/Chapter-5/validation/Problema2_eu_2.png)

- **Recomendación:** Agregar un elemento visual más vistoso de aviso para indicar explícitamente que las fechas seleccionadas no están disponibles e indicar el motivo.

#### 5.3.4. Validación de las funcionalidades del Sprint 4

Las funcionalidades incorporadas en el Sprint 4 (US37, US38 y US39) responden directamente a necesidades que los usuarios expresaron a lo largo del proyecto, desde las entrevistas de needfinding del Capítulo II hasta las sesiones de validación de la versión AV2 (sección 5.3.2). Por esta razón, el equipo adoptó un enfoque de **validación por trazabilidad**, que contrasta cada funcionalidad nueva con la evidencia de usuarios que la originó y comprueba que el producto la resuelve tal como fue planteada.

Este enfoque se apoya en tres fuentes de evidencia complementarias:

1. **Evidencia de usuarios:** cada historia se vincula con una necesidad registrada en las entrevistas, en la User Task Matrix o en la retroalimentación del docente. Así, la funcionalidad no nace de un supuesto del equipo, sino de una necesidad ya validada con los segmentos objetivo.
2. **Verificación del comportamiento:** cada escenario de aceptación se comprueba con una prueba automática contra la API publicada, lo que garantiza que las reglas de negocio (autorización, duplicados, permisos por rol y avisos a los padres) se cumplen de manera consistente y repetible.
3. **Recorrido funcional por rol:** cada flujo se ejecutó de principio a fin sobre la versión desplegada en Azure desde la perspectiva del administrador, el conductor y el padre de familia, para confirmar que las tareas pueden completarse en el entorno real del producto.

La combinación de estas tres fuentes permite afirmar que las funcionalidades del Sprint 4 están alineadas con lo que los usuarios necesitan, se comportan según los criterios de aceptación acordados y se pueden utilizar en la versión publicada.

##### Trazabilidad entre la evidencia de usuarios y las funcionalidades del Sprint 4

| Historia | Necesidad expresada por los usuarios | Fuente | Verificación del comportamiento | Evidencia de ejecución |
| :--- | :--- | :--- | :--- | :--- |
| **US37** Personas Autorizadas | Los padres necesitan certeza de que el alumno se entrega solo a un responsable conocido. | User Task Matrix: "Registrar la entrega del alumno al responsable" con criticidad Crítica en ambos segmentos (sección 2.3.2). | `authorizedPersonsAreManagedByAdministrators` (S1 a S3) | APP-01 (sección 5.2.4.5) |
| **US38** Entrega a Persona Autorizada | Los padres esperan un aviso claro de "Entregado"; ambos segmentos señalan la entrega como base de la confianza en el servicio. | Preguntas y respuestas sobre los avisos "Abordado / En Trayecto / Entregado" en las entrevistas a padres (sección 5.3.2); análisis de la matriz (sección 2.3.2). | `aStudentIsOnlyHandedOverToARegisteredPerson` (S1 a S3) | APP-03, APP-04 |
| **US39** Seguimiento de Emergencias | Los conductores valoran tener el botón de emergencia y el de reporte a mano; los padres consideran importantes las notificaciones. La retroalimentación del docente pidió que el SOS continuara después del primer aviso. | Entrevista 3 a conductor, tarea P1; Entrevista 2 a padre (sección 5.3.2); retroalimentación de AV2 (sección 5.2.4.1). | `anEmergencyKeepsTheParentsInformedUntilItIsClosed` y `anOrdinaryIncidentDoesNotAlarmTheParents` | APP-02, APP-05, APP-06 |

##### Recorrido de las tareas por rol sobre la versión desplegada

| Id | Rol | Tarea | Resultado | Evidencia |
| :--- | :--- | :--- | :--- | :--- |
| **S4-T1** | Administrador | Registrar y eliminar una persona autorizada de un alumno. | Completada; el sistema rechaza el duplicado. | APP-01 |
| **S4-T2** | Conductor | En un viaje en curso, entregar a un alumno eligiendo a la persona autorizada y registrar un alumno no entregado. | Completada; solo se muestran personas autorizadas del alumno. | APP-03, APP-04 |
| **S4-T3** | Conductor / Administrador | Declarar una emergencia, registrar la llamada al servicio, enviar una novedad y cerrarla como administrador. | Completada; el conductor no puede cerrar la emergencia. | APP-02, APP-03 |
| **S4-T4** | Padre de familia | Revisar los avisos de entrega y de emergencia e identificar quién recibió a su hijo. | Completada; los avisos muestran a la persona que recibió al alumno y el estado de la emergencia. | APP-05, APP-06 |

##### Síntesis de la validación del Sprint 4

Los recorridos confirmaron que los tres roles pueden completar los flujos de entrega y de emergencia de principio a fin. El sistema impide entregar a un alumno a una persona no autorizada, evita registros duplicados y mantiene informados a los padres durante toda la emergencia, sin alarmarlos por incidencias comunes. Estos resultados atienden la tarea crítica "Registrar la entrega del alumno al responsable" de la User Task Matrix y la necesidad de los padres, expresada en las entrevistas, de recibir avisos claros sobre el estado de sus hijos.

Como parte de la mejora continua del producto, la siguiente iteración contempla presentar las tareas S4-T1 a S4-T4 a los participantes de la sección 5.3.2, con la misma guía y escala de facilidad (1-7), para profundizar en la percepción de los usuarios sobre los flujos de entrega y de emergencia.

#### 5.3.5. Cierre de hallazgos de validación

La siguiente tabla conecta cada hallazgo de la validación con el cambio aplicado y la evidencia de la nueva versión, para demostrar que las observaciones de los usuarios se convirtieron en mejoras del producto.

| # | Hallazgo | Origen | Solución aplicada | Repositorio / commit o PR | Evidencia | Estado |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Tipografía reducida en los títulos principales de la Landing Page. | Evaluación heurística 5.3.3 (severidad 2) | Se aumentó el texto descriptivo del hero de 1.1rem a 1.25rem con peso 500 y un gris más oscuro (#374151); los subtítulos de sección pasaron de 1.05rem a 1.15rem; los textos de la tarjeta del teléfono, de 0.7rem a 0.82rem; y el color secundario del sitio se oscureció de #6B7280 a #4B5563 para mejorar el contraste. | kidtrack-website, PR #11 (rama `fix/landing-title-typography`, commit `c692c5f`) | Antes / después (abajo) | Resuelto |
| **2** | Restricción de selección continua de fechas sin explicación. | Evaluación heurística 5.3.3 (severidad 3) | En el calendario del Historial de Asistencia, los días sin registros se distinguen visualmente: fines de semana con fondo rayado y días futuros con borde punteado, y la leyenda explica cada estilo. Al pasar el cursor o seleccionar uno de esos días se indica el motivo ("Fin de semana: no hay servicio de movilidad", "Este día aún no ocurre" o "No hubo viajes registrados este día"). La flecha del mes siguiente explica que no hay registros futuros y se muestra un aviso de que solo se puede consultar hasta el mes actual. | kidtrack-webapp, PR #10 (rama `fix/date-selection-and-expired-session`, commit `d30d72a`) | Antes / después (abajo) | Resuelto |
| **3** | Con la sesión vencida, la aplicación muestra el inicio con contadores en 0 y sin aviso, en lugar de pedir un nuevo inicio de sesión. | Prueba ERR-01 del Sprint 4 (sección 5.2.4.5) | El interceptor HTTP de IAM detecta la respuesta 401 de la API, limpia la sesión guardada y lleva al usuario a la pantalla de inicio de sesión con el aviso "Tu sesión expiró. Inicia sesión nuevamente para continuar."; tras ingresar, vuelve a la página en la que estaba. | kidtrack-webapp, PR #10 (rama `fix/date-selection-and-expired-session`, commit `8c909a7`) | Captura después (abajo) | Resuelto |

##### Sugerencias de los usuarios y decisión del equipo

Además de los problemas de usabilidad, los participantes propusieron mejoras durante las entrevistas. El equipo analizó cada una y priorizó las funcionalidades críticas de entrega y emergencia del Sprint 4, por lo que las demás quedan registradas con su decisión y justificación.

| Sugerencia | Participante | Decisión | Justificación |
| :--- | :--- | :--- | :--- |
| Abrir el mapa directamente al iniciar sesión | Juan Diego León (conductor) | Pendiente para la siguiente iteración | Se priorizaron las funcionalidades críticas del Sprint 4 (personas autorizadas, entrega y emergencias). |
| Alerta de tráfico en tiempo real con el color de las vías | Juan Diego León (conductor) | Pendiente; requiere un proveedor de datos de tráfico | El mapa usa OpenStreetMap con rutas de OpenRouteService, que no entrega información de tráfico en tiempo real. |
| Acceso directo a la hora estimada de llegada | Renzo Arévalo (conductor) | Pendiente; depende de la ubicación real | El desplazamiento del vehículo es simulado; un cálculo confiable requiere la integración con GPS planteada en las Recomendaciones. |
| Ampliar la información del conductor | Jesus Quiroz (padre de familia) | Atendida parcialmente | En una emergencia el padre ve al conductor y el vehículo a cargo (APP-05 y APP-06); ampliar el perfil del conductor queda para la siguiente iteración. |
| Retirar elementos innecesarios de la pantalla | Jesus Quiroz (padre de familia) | Pendiente de detallar | La sugerencia no identificó elementos concretos; se revisará en la próxima ronda de validación. |

**Hallazgo 1: Landing Page**

| Antes | Después |
| :---: | :---: |
| ![Títulos antes](assets/images/Chapter-5/validation/Problema_eu_1.png) | ![Títulos después](assets/images/Chapter-5/validation/fix1-landing-typography.png) |

**Hallazgo 2: Selección de fechas**

| Antes | Después |
| :---: | :---: |
| ![Calendario antes](assets/images/Chapter-5/validation/Problema2_eu_2.png) | ![Calendario después](assets/images/Chapter-5/validation/fix2-date-selection.png) |

**Hallazgo 3: Sesión vencida**

![Aviso de sesión vencida en el inicio de sesión](assets/images/Chapter-5/validation/fix3-session-expired.png)

Las capturas del después corresponden a la versión integrada en la rama `develop` mediante los Pull Requests #11 y #10, ejecutada en el entorno de desarrollo con datos de prueba. Los cambios se publicarán en la Landing Page y en la aplicación web con la siguiente release hacia `main`.

### 5.4. Video About-the-Product
El video About-the-Product presenta KidTrack a los visitantes de la Landing Page. Se muestra cómo funciona la aplicación para cada rol: el administrador arma las rutas, el conductor inicia el viaje y marca el abordaje, y el padre recibe los avisos de su hijo. Al final se incluyen dos testimonios de las entrevistas de validación, una madre de familia y un conductor.

[![Video About-the-Product](assets/images/Chapter-5/Sprint3/about-the-product.png)](https://youtu.be/YCY3Z61_eIk)

| Campo | Detalle |
| :--- | :--- |
| **Microsoft Stream** | [Ver video en Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201914367_upc_edu_pe/IQBaylJiS-pyQKFyLh1xAM4BAeIZhMDuyKaGOvA0IUdnCtA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=9RYj1r) |
| **YouTube** | [https://youtu.be/YCY3Z61_eIk](https://youtu.be/YCY3Z61_eIk) |
| **Duración** | 1:54 |

## Conclusiones

Hasta la entrega final, KidTrack evolucionó desde la identificación del problema y el diseño de la experiencia de usuario hacia una plataforma con funcionalidades para gestionar estudiantes, conductores, vehículos, rutas, viajes e incidencias. El resultado reúne información del transporte escolar en un mismo entorno y ofrece flujos diferenciados para administradores, conductores y apoderados.

En relación con el Problem Statement, el proyecto aborda dos necesidades complementarias: organizar la operación del transporte escolar y facilitar que los apoderados consulten información sobre el traslado de sus hijos. Las funcionalidades desarrolladas permiten registrar los recursos del servicio y consultar viajes, abordajes y avisos. Esto proporciona una alternativa para organizar información que habitualmente se comunica mediante llamadas, mensajes o registros manuales, que según testimonio de las entrevistas, la reducción efectiva de esa dependencia se evaluó durante el uso del producto.

La retroalimentación del profesor permitió ampliar el flujo de emergencias para que el SOS tuviera continuidad después de la notificación inicial. La implementación permite identificar el servicio de atención correspondiente, facilitar una llamada, registrar que el contacto fue realizado y comunicar novedades a los apoderados. El flujo también contempla actualizaciones sobre la situación de los estudiantes y el cierre de la emergencia por parte del administrador. Así, la alerta forma parte de un proceso con acciones posteriores y responsabilidades definidas. El contacto con los servicios de atención depende de la intervención del usuario y no representa un despacho automático de ayuda.

También se incorporaron reglas para controlar la entrega de estudiantes. El sistema valida que la persona seleccionada esté autorizada para recibir al estudiante, impide registrar entregas duplicadas y permite dejar constancia de una entrega no realizada. Estas operaciones vinculan el resultado de la entrega con el viaje y permiten comunicarlo a los apoderados, aportando trazabilidad sobre lo ocurrido.

A nivel técnico, el desarrollo avanzó desde una experiencia basada en datos de prueba hacia una implementación con servicios backend en Java y Spring Boot, documentación mediante Swagger/OpenAPI y una aplicación web configurada para consumir la API publicada en Azure. Asimismo, se incorporaron pruebas automatizadas que contemplan permisos, entregas no autorizadas, duplicados y seguimiento de emergencias. Estas pruebas proporcionan una base para comprobar las reglas de negocio y detectar regresiones ante modificaciones posteriores.

Respecto a los Assumptions de Lean UX, las entrevistas finales aportaron respaldo cualitativo a la comprensión de la propuesta y la utilidad percibida de KidTrack. Los participantes valoraron favorablemente el producto y, al mismo tiempo, propusieron mejoras concretas (abrir el mapa al iniciar sesión, mostrar la hora estimada de llegada y ampliar los datos del conductor) y evidenciaron dos problemas de usabilidad: la tipografía reducida de la Landing Page y la selección de fechas sin explicación. Ambos problemas se corrigieron y su cierre se documenta en la sección 5.3.5. Estas apreciaciones respaldan la propuesta de centralizar la información del transporte escolar y facilitar su consulta según el rol del usuario, dentro de los escenarios presentados.

En relación con los Hypothesis Statements, la validación final permitió recoger una valoración favorable de las funcionalidades presentadas. Este resultado aporta evidencia cualitativa sobre la aceptación de la propuesta y se complementa con la implementación de funciones para consultar viajes, registrar abordajes, administrar recursos y gestionar planes. 

El seguimiento visual del recorrido utiliza una simulación del desplazamiento en esta versión. La incorporación de ubicación real mediante dispositivos GPS se plantea como una línea de continuidad para un proyecto posterior de IoT, con requisitos propios de conectividad, precisión y actualización de datos.

Finalmente, el proyecto permitió reconocer la importancia de mantener coherencia entre las necesidades identificadas, las historias de usuario, el diseño y el comportamiento implementado. La ampliación de los flujos de entrega y emergencia mostró que una funcionalidad debe contemplar sus restricciones, consecuencias y acciones de seguimiento. Este aprendizaje orienta la evolución de KidTrack y la revisión de sus evidencias técnicas y de validación.

### Comparación entre Lean UX y el resultado obtenido

| Elemento Lean UX | Planteamiento inicial | Resultado al cierre del proyecto |
| :--- | :--- | :--- |
| Problem Statement | Los apoderados necesitan visibilidad del traslado y los transportistas requieren organizar la operación del servicio. | Se implementaron funcionalidades para gestionar los recursos del transporte, consultar viajes y comunicar eventos de entrega y emergencia. El desplazamiento mostrado en el mapa es simulado. |
| Assumptions sobre los usuarios | Los apoderados valorarán información confiable y los transportistas utilizarán una herramienta sencilla para organizar su trabajo. | Se desarrollaron flujos diferenciados por rol y se realizaron entrevistas de validación. Las observaciones obtenidas permiten evaluar tareas concretas. |
| Hipótesis 1 | Durante las primeras cuatro semanas, al menos el 70% de los padres activos consultará el estado del trayecto una vez al día. | Se dispone de consulta de viajes y avisos.  |
| Hipótesis 2 | Durante las primeras cuatro semanas, el 80% de los trayectos registrados tendrá el checklist de abordaje completo. | Se incorporaron operaciones de viajes y registro de abordaje. |
| Hipótesis 3 | Dentro de los primeros 15 días, al menos el 75% de los administradores habrá registrado la totalidad de sus usuarios y rutas. | Se implementaron funcionalidades para administrar usuarios, estudiantes, conductores, vehículos y rutas.  |
| Hipótesis 4 | Durante los primeros tres meses, al menos el 20% de los administradores en planes Básico o Intermedio migrará a un plan superior. | Se incorporaron servicios relacionados con planes y suscripciones.|

## Recomendaciones


- Mantener las pruebas automatizadas y ejecutarlas ante modificaciones de las reglas de negocio, especialmente en permisos, entregas y emergencias. Complementarlas con pruebas de los recorridos completos entre frontend, backend y persistencia de información.

- Mantener sincronizada la documentación con el comportamiento del producto, incluyendo los contratos Swagger/OpenAPI, las responsabilidades de los Bounded Contexts y los criterios de aceptación de las historias de usuario.

- Como línea de evolución para un proyecto posterior de IoT, explorar la integración de dispositivos GPS que proporcionen la ubicación real del vehículo. Esta ampliación permitiría sustituir el desplazamiento simulado y requeriría definir requisitos de conectividad, precisión, frecuencia de actualización y tratamiento de interrupciones de señal.

## Video About-the-Team

### Resumen

El video About-the-Team de TB2 tiene como propósito presentar el trabajo del equipo StackForge durante el desarrollo de KidTrack y reflexionar sobre los aprendizajes obtenidos hasta el Sprint 4.

En el video, cada integrante presenta las actividades en las que participó y los aprendizajes que obtuvo durante el proyecto. El equipo reconoce como oportunidad de mejora la comunicación y la organización de los tiempos, y cierra con un balance del trabajo realizado.

### Video representativo

[![Video About-the-Team](https://i.ytimg.com/vi/y9mOWniedc4/hqdefault.jpg)](https://youtu.be/y9mOWniedc4)

### URL del video

- **Microsoft Stream:** [https://1drv.ms/v/c/f647ccc757f760c7/IQBjZxuzZULvTaWSjgidJ6k1ASXNGGZIrEKN-8Q7iWKw4xk?e=WQOodd](https://1drv.ms/v/c/f647ccc757f760c7/IQBjZxuzZULvTaWSjgidJ6k1ASXNGGZIrEKN-8Q7iWKw4xk?e=Uu7L82)
- **YouTube:** [https://youtu.be/y9mOWniedc4](https://youtu.be/y9mOWniedc4)
- **Duración:** 6:39
- **Landing Page:** https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/

### Secuencias de contenido

| Tiempo de inicio | Sección | Contenido |
| :--- | :--- | :--- |
| 0:00 | Participación de Jose Ortega | Identity & Access Management (registro, inicio de sesión y perfil), documentación de requisitos y evidencia de servicios, y entrevistas de validación. Aprendizajes sobre comunicación y documentación. |
| 1:14 | Participación de Eddo Su | Análisis de segmentos, Fleet & Route Planning, diseño de entrevistas, evaluación heurística y correcciones del informe con su Registro de Versiones. |
| 2:59 | Participación de Nickolas Ramirez | Guía del equipo en el FrontEnd y el backend, segmentación de usuarios y apoyo en el modelado de pantallas. Aprendizajes sobre GitFlow, trabajo colaborativo y liderazgo. |
| 4:19 | Participación de Mathias De la Cruz | Wireframes y mock-ups, diagramas y base de datos, desarrollo del backend y el FrontEnd y despliegue en Azure. Reflexión sobre la comunicación y los tiempos. |
| 5:24 | Participación de Salvador Chamorro | Documentación de los sprints y apoyo en el FrontEnd, el backend y la base de datos. Aprendizaje de la entrevista de validación con un padre de familia. |
| 6:22 | Cierre | Balance general: el proyecto final se completó cumpliendo los puntos indicados. |

## Bibliografía

- Angular. (s. f.). *What is Angular?* Recuperado el 29 de noviembre de 2026, de https://angular.dev/overview

- Gothelf, J., & Seiden, J. (2021). *Lean UX* (3.ª ed.). O’Reilly Media. https://www.oreilly.com/library/view/lean-ux-3rd/9781098116293/

- Microsoft. (s. f.-a). *App Service overview*. Microsoft Learn. Recuperado el 29 de noviembre de 2026, de https://learn.microsoft.com/en-us/azure/app-service/overview

- Microsoft. (s. f.-b). *What is Azure Static Web Apps?* Microsoft Learn. Recuperado el 29 de noviembre de 2026, de https://learn.microsoft.com/en-us/azure/static-web-apps/overview

- Ministerio de Educación. (2023). *Resultados del Censo Educativo 2023*. ESCALE. Recuperado el 9 de abril de 2026, de https://escale.minedu.gob.pe/documents/10156/9345030/PPT_Censo_Educativo_2023_final.pdf

- Nielsen, J. (1994, 24 de abril). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/

- Schwaber, K., & Sutherland, J. (2020). *La guía de Scrum: La guía definitiva de Scrum: Las reglas del juego*. https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-Spanish-Latin-South-American.pdf

- Spring. (s. f.). *Spring Boot* [Documentación de la versión 3.5]. Recuperado el 29 de noviembre de 2026, de https://docs.spring.io/spring-boot/3.5/index.html

- springdoc.org. (s. f.). *springdoc-openapi v2* [Documentación]. Recuperado el 29 de noviembre de 2026, de https://springdoc.org/v2/

- Superintendencia de Transporte Terrestre de Personas, Carga y Mercancías. (2025). *Sutran (MTC) sensibilizó a más de 47 000 escolares sobre seguridad vial*. Gob.pe. Recuperado el 9 de abril de 2026, de https://www.gob.pe/institucion/sutran/noticias/1255228-sutran-mtc-sensibilizo-a-mas-de-47-000-escolares-sobre-seguridad-vial-en-lo-que-va-del-2025

## Anexos

### Anexo A. Videos de Exposiciones

Este anexo reúne los videos de exposición de las entregas de KidTrack. Cada grabación corresponde a la presentación del avance del proyecto en su respectiva evaluación.

| Entrega | Título de la exposición | Enlace en Microsoft Stream/Clipchamp |
| :--- | :--- | :--- |
| AV1 | KidTrack — Presentación del avance AV1 | [Ver video](https://1drv.ms/v/c/a3bda66c80e2095c/IQBNudyFiYXxSqPRFRGg7AiUAXp1LDNVazZ_1cUZgJ8aHnI?e=8juzWn) |
| TB1 | KidTrack — Presentación del trabajo parcial TB1 | [Ver video](https://1drv.ms/v/c/a3bda66c80e2095c/IQCgPO1qFFCQSKdJTAHao0MzAczQ4e6nsgZzrmt22sTofdk?e=mkaje0) |
| AV2 | KidTrack — Presentación del avance AV2 | [Ver video](https://1drv.ms/v/c/a3bda66c80e2095c/IQARxO77lEZEQqdmkjRpWHcqAahGNzoX7OM0of6AtH5OPc0?e=fSz2gi) |
| TB2 | KidTrack — Presentación final del proyecto | [Ver video](https://1drv.ms/v/c/a3bda66c80e2095c/IQBQ3LmFQWNYRIoiKb-Dad-DAQkXSNh2DzjJisUC2LXTExY?e=Xo7xrz)  |

### Anexo B. Repositorios del proyecto

Los siguientes repositorios contienen el informe y el código fuente de los componentes de KidTrack. Permiten consultar los archivos del proyecto y el historial de cambios registrado por el equipo.

| Componente | Contenido | Repositorio |
| :--- | :--- | :--- |
| Project Report | Documentación del proyecto y archivos de evidencias. | [kidtrack-report](https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-report) |
| Landing Page | Código del sitio informativo del producto. | [kidtrack-website](https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-website) |
| Web Application | Código del frontend y de las interfaces por rol. | [kidtrack-webapp](https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-webapp) |
| Backend Services | Código de los servicios, reglas de negocio y persistencia. | [kidtrack-platform](https://github.com/upc-pre-202620-1asi0729-7800-stackforge/kidtrack-platform) |

### Anexo C. Acceso a los productos y documentación de la API

Este anexo centraliza las direcciones de los productos publicadas en el informe. Las evidencias de implementación, ejecución y despliegue se desarrollan en el capítulo V.

| Recurso | Descripción | Enlace |
| :--- | :--- | :--- |
| Landing Page | Presentación de KidTrack, sus características y propuesta de valor. | [Landing Page](https://upc-pre-202620-1asi0729-7800-stackforge.github.io/kidtrack-website/) |
| Web Application | Acceso a la aplicación para administradores, conductores y apoderados. | [Acceder a KidTrack](https://victorious-tree-02a19840f.6.azurestaticapps.net) |
| Swagger UI | Consulta de las operaciones y contratos de los servicios backend. | [Consultar la documentación de la API](https://kidtrack-platform-amfpcyand9b8hrdz.chilecentral-01.azurewebsites.net/swagger-ui.html) |


