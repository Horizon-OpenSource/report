<div align="center">

<img src="assets/chapter-01/logo-upc.png" alt="Logo UPC" width="70"/>

Universidad Peruana de Ciencias Aplicadas<br>
Carrera de Ingeniería de Software

1ASI0729

Desarrollo de Aplicaciones Open Source

<b>NRC</b>

7753

<h3>Informe de Trabajo Final</h3>

<b>Docente</b>

Bautista Ubillús, Efraín Ricardo

Equipo<br>
<b>Horizon</b>

Proyecto<br>
<b>EcoTrack</b>

<b>Integrantes</b>

<table>
<tr><th align="left">Código</th><th align="left">Apellidos y Nombres</th></tr>
<tr><td>u20241g396</td><td>Lacuta Lima, Alex Rodrigo</td></tr>
<tr><td>u202218387</td><td>Tello Murga, Javier Oswaldo</td></tr>
</table>

<b>Periodo 202620</b>

<b>Noviembre 2026</b>

</div>

<div style="page-break-after: always;"></div>

# Registro de Versiones del Informe

| Versión | Fecha      | Autor                          | Descripción de modificación                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------- | ---------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0.1     | 10/09/2026 | Tello Murga, Javier Oswaldo    | Se creó la estructura base del Project Report y se inició la integración de la documentación del proyecto EcoTrack.                                                                                                                                                                                                                                                                                                                                                                                                         |
| 0.2     | 14/09/2026 | Espinoza Flores, Aaron André   | Se desarrolló el Capítulo II: Requirements Elicitation & Analysis, incluyendo Competitive Analysis, entrevistas, análisis de resultados, User Personas, User Task Matrix, User Journey Mapping, Empathy Mapping, Big Picture Event Storming y Ubiquitous Language.                                                                                                                                                                                                                                                          |
| 0.3     | 16/09/2026 | Torres Diaz, Rolando Andre     | Se desarrollaron artefactos del Capítulo III: Requirements Specification, incluyendo User Stories, Epics, Product Backlog e Impact Mapping, además de apoyar en la organización de referencias bibliográficas.                                                                                                                                                                                                                                                                                                              |
| 0.4     | 18/09/2026 | Payesa Torres, Harrison Hubert | Se desarrollaron las secciones 4.4 Web Applications UX/UI Design y 4.5 Web Applications Prototyping, incluyendo Wireframes, Mock-ups, User Flow Diagrams y prototipos de la Web Application.                                                                                                                                                                                                                                                                                                                                |
| 0.5     | 19/09/2026 | Lacuta Lima, Alex Rodrigo      | Se desarrollaron las secciones desde 4.6 Domain-Driven Software Architecture hasta el cierre del Capítulo IV, incluyendo Design-Level Event Storming, Software Architecture Context, Container and Components Diagrams, Class Diagrams y Database Design.                                                                                                                                                                                                                                                                   |
| 0.6     | 20/09/2026 | Tello Murga, Javier Oswaldo    | Se integraron y revisaron los artefactos del AV1, incluyendo el Capítulo I, Style Guidelines, Information Architecture, Student Outcome y la documentación correspondiente al Sprint 1.                                                                                                                                                                                                                                                                                                                                     |
| 0.7     | 01/10/2026 | Espinoza Flores, Aaron André   | Se corrigieron timings de entrevistas, trazabilidad de User Personas, Big Picture Event Storming e Impact Mapping con objetivos SMART de acuerdo con el feedback del AV1.                                                                                                                                                                                                                                                                                                                                                   |
| 0.8     | 02/10/2026 | Payesa Torres, Harrison Hubert | Se corrigieron y ampliaron las secciones 4.4 Web Applications UX/UI Design y 4.5 Web Applications Prototyping, incorporando wireframes, wireflows, mock-ups y user flows faltantes según el feedback del AV1.                                                                                                                                                                                                                                                                                                               |
| 0.9     | 03/10/2026 | Lacuta Lima, Alex Rodrigo      | Se completó y corrigió el Design-Level Event Storming para los Bounded Contexts definidos en EcoTrack.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 0.10    | 04/10/2026 | Lacuta Lima, Alex Rodrigo      | Se completaron y actualizaron los Class Diagrams de Frontend y Backend y el Database Design correspondientes al Capítulo IV.                                                                                                                                                                                                                                                                                                                                                                                                |
| 0.11    | 05/10/2026 | Tello Murga, Javier Oswaldo    | Se corrigió el Capítulo I, se actualizaron User Stories y Epics, se reconstruyó y priorizó el Product Backlog, se actualizó el enlace público de Trello y se corrigieron referencias del repositorio Frontend y perfiles del equipo.                                                                                                                                                                                                                                                                                        |
| 0.12    | 13/11/2026 | Payesa Torres, Harrison Hubert | Se corrigieron las secciones 4.4 Web Applications UX/UI Design y 4.5 Web Applications Prototyping, relacionando los wireframes y mock-ups con las User Stories, se actualizó la sección Student Outcome con las acciones del AV2 y se unieron las entrevistas de la sección 2.2.2 en un único video de Stream.                                                                                                                                                                                                              |
| 0.13    | 13/11/2026 | Espinoza Flores, Aaron André   | Se actualizaron las correcciones del Capítulo III, incluyendo criterios de aceptación, terminología de eventos y métricas del Impact Mapping. Se incorporaron evidencias del backend de Emissions Management y sus mejoras en Angular.                                                                                                                                                                                                                                                                                      |
| 0.14    | 13/11/2026 | Lacuta Lima, Alex Rodrigo      | Se actualizaron los diagramas de Event Storming, arquitectura, clases y base de datos del Capítulo IV. Se documentaron los avances de implementación de Carbon Footprint Calculation en Spring Boot y Angular.                                                                                                                                                                                                                                                                                                              |
| 0.15    | 13/11/2026 | Tello Murga, Javier Oswaldo    | Se integraron las correcciones del informe correspondientes al AV2, se documentó el Sprint 3 con evidencias de los repositorios, pruebas de Swagger, colaboración y despliegues. Se incorporó la actualización del Landing Page con los videos About-the-Product y About-the-Team, las conclusiones del AV2 y las actualizaciones del Student Outcome.                                                                                                                                                                      |
| 0.16    | 29/11/2026 | Lacuta Lima, Alex Rodrigo      | Se corrigieron en el Capítulo II las tildes, las preguntas de entrevistas y las traducciones, y se rehízo el Big Picture Event Storming. Se actualizó el Capítulo IV a partir del código implementado: Design-Level Event Storming, diagramas C4, de componentes, de clases y de base de datos por bounded context, Information Architecture y diseños UX/UI de Emissions Management, Carbon Footprint Calculation, Goals & Reduction Plans y Data Integration. Se actualizó el Capítulo V (5.1 y evidencias del Sprint 4). |
| 0.17    | 29/11/2026 | Tello Murga, Javier Oswaldo    | Se actualizó la sección de colaboración TB2, el seguimiento de hallazgos de validación, las conclusiones y recomendaciones, las referencias técnicas y el anexo de exposiciones; se conservaron las limitaciones y pendientes verificables.                                                                                                                                                                                                                                                                                 |
| 0.18    | 29/11/2026 | Tello Murga, Javier Oswaldo    | Se consolidaron las evidencias de colaboración presencial y Trello, se actualizaron los sustentos del Student Outcome 3 y se contrastaron las hipótesis Lean UX con las evidencias disponibles para el cierre del TB2.                                                                                                                                                                                                                                                                                                      |
| 0.19 | 01/12/2026 | Tello Murga, Javier Oswaldo | Se documentó la corrección del TB2 de selección y cambio de plan, con evidencias locales y limitaciones pendientes. |
| 0.20 | 01/12/2026 | Lacuta Lima, Alex Rodrigo | Se revisó el informe completo frente al enunciado: se corrigieron términos penalizados del Anexo E (metodologías, apartado), tildes y erratas; se eliminaron diagramas de componentes duplicados; se ordenó el Student Outcome y los niveles de encabezado del Sprint 4; se incorporaron la captura del tablero de Trello en el Sprint Backlog 4, las evidencias de ejecución de los bounded contexts core y Data Integration, y la interacción con Swagger UI y los commits de documentación en el Sprint 4. |
| 0.21 | 01/12/2026 | Lacuta Lima, Alex Rodrigo | Se actualizaron las referencias a releases según la numeración por entrega (v1.0.0 AV1, v2.0.0 TB1, v3.0.0 AV2 y v4.0.0 TB2) en el Landing Page, la Web Application, los Web Services y el Project Report; se agregó la tabla de releases del Project Report, la cuenta de prueba en la sección 5.2.4.7 y el Anexo B, y se ajustó la carátula al formato oficial. |

---

# Project Report Collaboration Insights

## Repositories

Los repositorios de EcoTrack se encuentran alojados en la organización pública de GitHub **Horizon-OpenSource**. Cada repositorio corresponde a un producto de software o artefacto del proyecto.

| Repositorio                                          | URL                                                                                                           |
| :--------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| **GitHub Organization**                              | [Horizon-OpenSource](https://github.com/Horizon-OpenSource)                                                   |
| **Project Report**                                   | [Horizon-OpenSource/report](https://github.com/Horizon-OpenSource/report)                                     |
| **Landing Page**                                     | [Horizon-OpenSource/landing-page](https://github.com/Horizon-OpenSource/landing-page)                         |
| **Frontend Web Application**                         | [Horizon-OpenSource/frontend-web-application](https://github.com/Horizon-OpenSource/frontend-web-application) |
| **Backend Web Services**                             | [Horizon-OpenSource/backend-web-services](https://github.com/Horizon-OpenSource/backend-web-services)         |
| **EcoTrack Platform Mock API** (histórico, Sprint 2) | [Horizon-OpenSource/ecotrack-platform-mock](https://github.com/Horizon-OpenSource/ecotrack-platform-mock)     |

---

## AV1

Durante el desarrollo del AV1, el equipo Horizon utilizó GitHub como plataforma de colaboración y control de versiones. Las funcionalidades y artefactos del Project Report fueron desarrollados mediante ramas `feature/*` e integrados mediante Pull Requests, siguiendo el flujo de trabajo definido por el equipo.

### Project Report Collaboration Insights

#### GitHub Contributors

El gráfico de contribuciones de GitHub permite visualizar la participación de los integrantes del equipo durante la elaboración inicial del Project Report correspondiente al AV1, identificando la actividad individual y la distribución temporal de los commits.

![Project Report Contributors - AV1](assets/collaboration-insights/av1-report-contributors.png)

#### Commit History

La siguiente evidencia muestra los commits realizados por los integrantes del equipo durante la elaboración del Project Report correspondiente al AV1.

![Project Report Commits - AV1](assets/collaboration-insights/av1-report-commits.png)

#### Pull Requests

La siguiente evidencia muestra los Pull Requests utilizados para integrar las contribuciones realizadas en las diferentes secciones del Project Report.

![Project Report Pull Requests - AV1](assets/collaboration-insights/av1-report-pull-requests.png)

---

## TB1

Durante el desarrollo del TB1, el equipo Horizon realizó correcciones y mejoras al Project Report a partir del feedback recibido en el AV1. Para organizar la colaboración se continuó utilizando GitHub mediante ramas `feature/*`, commits individuales y Pull Requests hacia la rama `develop`.

### Project Report Collaboration Insights

#### GitHub Contributors

Durante el TB1, los integrantes del equipo realizaron contribuciones orientadas a corregir las observaciones recibidas en el AV1 y complementar los artefactos del Project Report.

El siguiente gráfico evidencia la actividad de los integrantes durante este periodo.

![Project Report Contributors - TB1](assets/collaboration-insights/tb1-report-contributors.png)

#### GitHub Collaboration Network

La siguiente evidencia muestra el flujo de trabajo colaborativo utilizado durante la actualización del Project Report para el TB1.

![Project Report Collaboration Network - TB1](assets/collaboration-insights/tb1-report-network.png)

#### Commit History

La siguiente evidencia muestra los commits realizados por los integrantes del equipo durante las correcciones y mejoras del Project Report correspondientes al TB1.

![Project Report Commits - TB1](assets/collaboration-insights/tb1-report-commits.png)

#### Pull Requests

La siguiente evidencia muestra los Pull Requests utilizados para integrar las contribuciones de los integrantes del equipo durante la preparación del TB1.

![Project Report Pull Requests - TB1](assets/collaboration-insights/tb1-report-pull-requests.png)

---

## AV2

Durante el desarrollo del AV2, el equipo Horizon continuó utilizando GitHub como plataforma de control de versiones y colaboración para la actualización del Project Report. Las contribuciones estuvieron orientadas a la documentación de los avances de implementación, arquitectura de software, entrevistas de validación y evidencias correspondientes al Sprint 3.

### Project Report Collaboration Insights

#### GitHub Contributors

El siguiente gráfico presenta las contribuciones registradas por los integrantes del equipo durante el periodo correspondiente al AV2.

![Project Report Contributors - AV2](assets/collaboration-insights/av2-report-contributors.png)

#### Project Report Release

Como parte del proceso de control de versiones mediante GitFlow y Semantic Versioning, se publicó la release `v3.0.0`, correspondiente al estado del Project Report entregado durante el AV2.

La publicación se realizó posteriormente a la entrega académica, conservando el contenido original del informe.

- **Versión:** v3.0.0
- **Entrega:** AV2
- **Sprint:** Sprint 3
- **Commit de referencia:** 90f58d7
- **Release:** [Project Report AV2 - v3.0.0](https://github.com/Horizon-OpenSource/report/releases/tag/v3.0.0)

---

## TB2

Durante el desarrollo del TB2, el equipo Horizon continuó utilizando GitHub para gestionar las contribuciones relacionadas con las correcciones del Project Report, las nuevas funcionalidades y la documentación correspondiente al Sprint 4.

### Project Report Collaboration Insights

#### GitHub Contributors

La siguiente evidencia registra la actividad del Project Report durante el cierre del TB2. El historial conserva las contribuciones de las entregas anteriores y las actividades de los dos integrantes activos del Sprint 4.

![Project Report Contributors - TB2](assets/collaboration-insights/tb2-report-contributors.png)

#### Commit History and Pull Requests

- [Historial de commits de la rama de correcciones TB2](https://github.com/Horizon-OpenSource/report/commits/feature/tb2-report-corrections).
- [Pull Requests del Project Report](https://github.com/Horizon-OpenSource/report/pulls?q=is%3Apr).
- [PR de correcciones del Capítulo II](https://github.com/Horizon-OpenSource/report/pull/31) y [PR del Capítulo IV](https://github.com/Horizon-OpenSource/report/pull/33).

El trabajo del TB2 incluye la revisión de artefactos de investigación, requisitos, arquitectura y diseño, la actualización de diagramas, la integración de evidencias de implementación y la documentación del Sprint 4. La release final del informe debe publicarse después de integrar y revisar esta versión.


#### Project Report Releases

Las releases del Project Report siguen Semantic Versioning y se numeran por entrega: una versión mayor por cada entrega académica. Cada release apunta al commit que representa el estado del informe en esa entrega.

| Release | Entrega | Sprint | Commit de referencia | Enlace |
| --- | --- | --- | --- | --- |
| v1.0.0 | AV1 | Sprint 1 | `45b6191` | [Project Report AV1 - v1.0.0](https://github.com/Horizon-OpenSource/report/releases/tag/v1.0.0) |
| v2.0.0 | TB1 | Sprint 2 | `b2c8369` | [Project Report TB1 - v2.0.0](https://github.com/Horizon-OpenSource/report/releases/tag/v2.0.0) |
| v3.0.0 | AV2 | Sprint 3 | `90f58d7` | [Project Report AV2 - v3.0.0](https://github.com/Horizon-OpenSource/report/releases/tag/v3.0.0) |
| v4.0.0 | TB2 | Sprint 4 | Integración final en `main` | [Project Report TB2 - v4.0.0](https://github.com/Horizon-OpenSource/report/releases/tag/v4.0.0) |

Las releases de los productos de software siguen la misma numeración por entrega; su detalle se presenta en la sección 5.2.4.7.

---

# Contenido

1. [Student Outcome](#student-outcome)

2. [Capítulo I: Introducción](#capítulo-i-introducción)
   - [1.1. Startup Profile](#11-startup-profile)
     - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
     - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
   - [1.2. Solution Profile](#12-solution-profile)
     - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
     - [1.2.2. Lean UX Process](#122-lean-ux-process)
       - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
       - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
       - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
       - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
   - [1.3. Segmentos objetivo](#13-segmentos-objetivo)

3. [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
   - [2.1. Competidores](#21-competidores)
     - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
     - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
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

4. [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
   - [3.1. User Stories](#31-user-stories)
   - [3.2. Impact Mapping](#32-impact-mapping)
   - [3.3. Product Backlog](#33-product-backlog)

5. [Capítulo IV: Product Design](#capítulo-iv-product-design)
   - [4.1. Style Guidelines](#41-style-guidelines)
     - [4.1.1. General Style Guidelines](#411-general-style-guidelines)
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

6. [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
   - [5.1. Software Configuration Management](#51-software-configuration-management)
     - [5.1.1. Software Development Environment Configuration](#511-software-development-environment-configuration)
     - [5.1.2. Source Code Management](#512-source-code-management)
     - [5.1.3. Source Code Style Guide & Conventions](#513-source-code-style-guide--conventions)
     - [5.1.4. Software Deployment Configuration](#514-software-deployment-configuration)
   - [5.2. Landing Page, Services & Applications Implementation](#52-landing-page-services--applications-implementation)
     - [5.2.1. Sprint 1](#521-sprint-1)
       - [5.2.1.1. Sprint Planning 1](#5211-sprint-planning-1)
       - [5.2.1.2. Aspect Leaders and Collaborators](#5212-aspect-leaders-and-collaborators)
       - [5.2.1.3. Sprint Backlog 1](#5213-sprint-backlog-1)
       - [5.2.1.4. Development Evidence for Sprint Review](#5214-development-evidence-for-sprint-review)
       - [5.2.1.5. Execution Evidence for Sprint Review](#5215-execution-evidence-for-sprint-review)
       - [5.2.1.6. Services Documentation Evidence for Sprint Review](#5216-services-documentation-evidence-for-sprint-review)
       - [5.2.1.7. Software Deployment Evidence for Sprint Review](#5217-software-deployment-evidence-for-sprint-review)
       - [5.2.1.8. Team Collaboration Insights during Sprint](#5218-team-collaboration-insights-during-sprint)
     - [5.2.2. Sprint 2](#522-sprint-2)
       - [5.2.2.1. Sprint Planning 2](#5221-sprint-planning-2)
       - [5.2.2.2. Aspect Leaders and Collaborators](#5222-aspect-leaders-and-collaborators)
       - [5.2.2.3. Sprint Backlog 2](#5223-sprint-backlog-2)
       - [5.2.2.4. Development Evidence for Sprint Review](#5224-development-evidence-for-sprint-review)
       - [5.2.2.5. Execution Evidence for Sprint Review](#5225-execution-evidence-for-sprint-review)
       - [5.2.2.6. Services Documentation Evidence for Sprint Review](#5226-services-documentation-evidence-for-sprint-review)
       - [5.2.2.7. Software Deployment Evidence for Sprint Review](#5227-software-deployment-evidence-for-sprint-review)
       - [5.2.2.8. Team Collaboration Insights during Sprint](#5228-team-collaboration-insights-during-sprint)
     - [5.2.3. Sprint 3](#523-sprint-3)
       - [5.2.3.1. Sprint Planning 3](#5231-sprint-planning-3)
       - [5.2.3.2. Aspect Leaders and Collaborators](#5232-aspect-leaders-and-collaborators)
       - [5.2.3.3. Sprint Backlog 3](#5233-sprint-backlog-3)
       - [5.2.3.4. Development Evidence for Sprint Review](#5234-development-evidence-for-sprint-review)
       - [5.2.3.5. Execution Evidence for Sprint Review](#5235-execution-evidence-for-sprint-review)
       - [5.2.3.6. Services Documentation Evidence for Sprint Review](#5236-services-documentation-evidence-for-sprint-review)
       - [5.2.3.7. Software Deployment Evidence for Sprint Review](#5237-software-deployment-evidence-for-sprint-review)
       - [5.2.3.8. Team Collaboration Insights during Sprint](#5238-team-collaboration-insights-during-sprint)
     - [5.2.4. Sprint 4](#524-sprint-4)
       - [5.2.4.1. Sprint Planning 4](#5241-sprint-planning-4)
       - [5.2.4.2. Aspect Leaders and Collaborators](#5242-aspect-leaders-and-collaborators)
       - [5.2.4.3. Sprint Backlog 4](#5243-sprint-backlog-4)
       - [5.2.4.4. Development Evidence for Sprint Review](#5244-development-evidence-for-sprint-review)
       - [5.2.4.5. Execution Evidence for Sprint Review](#5245-execution-evidence-for-sprint-review)
       - [5.2.4.6. Services Documentation Evidence for Sprint Review](#5246-services-documentation-evidence-for-sprint-review)
       - [5.2.4.7. Software Deployment Evidence for Sprint Review](#5247-software-deployment-evidence-for-sprint-review)
       - [5.2.4.8. Team Collaboration Insights during Sprint](#5248-team-collaboration-insights-during-sprint)
   - [5.3. Validation Interviews](#53-validation-interviews)
     - [5.3.1. Diseño de Entrevistas](#531-diseño-de-entrevistas)
     - [5.3.2. Registro de Entrevistas](#532-registro-de-entrevistas)
     - [5.3.3. Evaluaciones según heurísticas](#533-evaluaciones-según-heurísticas)
   - [5.4. Video About-the-Product](#54-video-about-the-product)

7. [Conclusiones](#conclusiones)
   - [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)

8. [Video About-the-Team](#video-about-the-team)

9. [Bibliografía](#bibliografía)

10. [Anexos](#anexos)
    - [Anexo A. Videos de Exposiciones](#anexo-a-videos-de-exposiciones)
    - [Anexo B. Acceso de prueba a EcoTrack](#anexo-b-acceso-de-prueba-a-ecotrack)

---

# Student Outcome

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC - Student Outcome 3**

**Criterio:** Capacidad de comunicarse efectivamente con un rango de audiencias.

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 3.

## Criterio específico 1

### Comunica oralmente con efectividad a diferentes rangos de audiencia

| Integrante                     | Entrega | Acciones realizadas                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Conclusiones                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------ | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Lacuta Lima, Alex Rodrigo      | AV1     | Participé en las reuniones del equipo explicando las decisiones relacionadas con la arquitectura de EcoTrack, incluyendo el Event Storming, los diagramas de Context, Containers y Components, así como los Class Diagrams y Database Diagrams. También coordiné con los demás integrantes para que la arquitectura propuesta mantuviera relación con los requisitos y funcionalidades del producto.                                                                                                        | Durante el AV1 fortalecí mi capacidad para explicar conceptos técnicos de arquitectura y diseño de software de manera comprensible, relacionando los diferentes diagramas con el funcionamiento general de EcoTrack y adaptando mis explicaciones al contexto de las reuniones del equipo.                                                                                     |
| Lacuta Lima, Alex Rodrigo      | TB1     | Participé en las reuniones del equipo explicando las correcciones realizadas al Design-Level Event Storming para los Bounded Contexts de EcoTrack, así como la actualización de los Class Diagrams de Frontend y Backend y del Database Design. Durante el Sprint 2 lideré el aspecto Carbon Footprint Calculation, comunicando al equipo el flujo de cálculo, la selección de factores de emisión y la consulta de resultados por alcance y periodo para coordinar su integración con los demás módulos.   | Durante el TB1 fortalecí mi capacidad para explicar cómo las decisiones de arquitectura se trasladan a la implementación, comunicando de forma clara la relación entre los diagramas, los Bounded Contexts y las funcionalidades desarrolladas en la Frontend Web Application.                                                                                                 |
| Lacuta Lima, Alex Rodrigo      | AV2     | Expliqué las mejoras realizadas en los artefactos de arquitectura y diseño del Capítulo IV, así como los avances del backend de Carbon Footprint Calculation. Participé en la coordinación de los componentes relacionados con factores de emisión, cálculos de huella de carbono y pruebas de los servicios desarrollados.                                                                                                                                                                                 | Fortalecí mi capacidad para comunicar decisiones de arquitectura e implementación, relacionando conceptos técnicos con los objetivos funcionales de EcoTrack.                                                                                                                                                                                                                  |
| Lacuta Lima, Alex Rodrigo      | TB2     | Expliqué al equipo y al delegado cómo se integran los bounded contexts Emissions Management, Carbon Footprint Calculation, Goals & Reduction Plans y Data Integration mediante facades publicadas y anti-corruption layers, sin compartir tablas entre contextos. Coordiné el orden de revisión e integración de las Pull Requests encadenadas del backend y del frontend, y comuniqué los puntos pendientes que dependían de otros contextos (IAM, despliegue y diseño responsive).                        | Aprendí a explicar las dependencias entre bounded contexts en términos de contratos y a acordar con el equipo el orden de integración, comunicando con claridad lo terminado y lo pendiente.                                                                                                                                                                                   |
| Espinoza Flores, Aaron André   | AV1     | Participé en las reuniones y coordinaciones del equipo explicando los resultados obtenidos durante el análisis de competidores, las entrevistas realizadas a los segmentos objetivo y los principales hallazgos obtenidos mediante las técnicas de Needfinding. También comuniqué las necesidades y problemas identificados para que pudieran ser considerados en la definición de EcoTrack.                                                                                                                | Durante el AV1 mejoré mi capacidad para comunicar resultados de investigación y análisis de usuarios, explicando de forma más ordenada los hallazgos obtenidos y su relación con las necesidades de los segmentos objetivo y la propuesta de valor de EcoTrack.                                                                                                                |
| Espinoza Flores, Aaron André   | TB1     | Participé en las reuniones del equipo explicando las correcciones realizadas a partir del feedback del AV1, relacionadas con los timings de las entrevistas, la trazabilidad de los User Personas, el Big Picture Event Storming y el Impact Mapping con objetivos SMART. Durante el Sprint 2 lideré el aspecto Emissions Management, comunicando al equipo los avances en el registro, clasificación, consulta, edición, eliminación, búsqueda y filtrado de emisiones.                                    | Durante el TB1 mejoré mi capacidad para comunicar correcciones y avances de manera ordenada, explicando cómo los ajustes realizados en los artefactos de investigación se relacionan con las funcionalidades implementadas en EcoTrack.                                                                                                                                        |
| Espinoza Flores, Aaron André   | AV2     | Comuniqué los avances y correcciones correspondientes a Emissions Management, incluyendo el desarrollo de servicios REST, la persistencia de datos, las validaciones de formularios y las mejoras de la interfaz Angular. También abordé las correcciones de los criterios de aceptación y la relación entre los requisitos y las funcionalidades implementadas.                                                                                                                                            | Mejoré mi capacidad para transmitir información técnica de manera clara, relacionando las necesidades de los usuarios con la implementación de los servicios y las mejoras de la aplicación.                                                                                                                                                                                   |
| Payesa Torres, Harrison Hubert | AV1     | Participé en las reuniones y discusiones del equipo relacionadas con el funcionamiento y objetivo de EcoTrack, aportando ideas sobre la estructura y comportamiento de la Web Application. También expliqué las decisiones tomadas para el diseño de las interfaces y los diferentes flujos de interacción desarrollados en Figma.                                                                                                                                                                          | Durante el AV1 fortalecí mi capacidad para comunicar ideas de diseño y explicar de manera clara las decisiones relacionadas con el funcionamiento de la aplicación, adaptando la explicación según los integrantes y el contexto de la discusión.                                                                                                                              |
| Payesa Torres, Harrison Hubert | TB1     | Participé en las reuniones del equipo explicando las correcciones y ampliaciones realizadas en el diseño UX/UI de la Web Application, incluyendo wireframes, wireflows, mock-ups y user flows faltantes según el feedback del AV1. Durante el Sprint 2 lideré el aspecto Analytics & Reports, comunicando al equipo los avances en indicadores ambientales, visualización por alcance, comparación de periodos y reportes.                                                                                  | Durante el TB1 fortalecí mi capacidad para comunicar decisiones de diseño y su implementación, explicando de forma clara cómo las interfaces diseñadas en Figma se trasladan a la Frontend Web Application y adaptando la explicación según el contexto de la discusión.                                                                                                       |
| Payesa Torres, Harrison Hubert | AV2 | Participé en las reuniones del equipo explicando cómo la Frontend Web Application se conecta con el backend de Analytics & Reports desarrollado con Spring Boot, los endpoints de indicadores, comparación de periodos y reportes documentados con Swagger, y las correcciones realizadas a los wireframes y mock-ups para relacionarlos con las User Stories. Comuniqué los avances del Bounded Context Analytics & Reports, explicando la implementación de servicios REST, la consulta de indicadores ambientales y la integración parcial con Angular. Asimismo, participé en la revisión de los diseños UX/UI y su relación con las User Stories, además de la documentación y organización de evidencias del AV2. | Durante el AV2 fortalecí mi capacidad para explicar decisiones técnicas a distintos interlocutores, adaptando el nivel de detalle entre la conexión del frontend con el backend y las decisiones de diseño de las interfaces. |
| Tello Murga, Javier Oswaldo    | AV1     | Lideré gran parte de las reuniones de coordinación de la primera entrega, organizando los avances del equipo y explicando las decisiones relacionadas con la propuesta de EcoTrack, el alcance del producto, la estructura del reporte y la implementación del Landing Page. También comuniqué los avances del Sprint 1, el proceso de integración mediante GitHub y el despliegue de la primera versión del Landing Page.                                                                                  | Durante el AV1 fortalecí mi capacidad de liderazgo y comunicación oral al coordinar el trabajo de los integrantes, explicar decisiones funcionales y técnicas y comunicar los avances del proyecto de forma clara. Esto me permitió adaptar la información según se tratara de coordinación interna, revisión del producto o preparación para la exposición frente al docente. |
| Tello Murga, Javier Oswaldo    | TB1     | Lideré las reuniones de coordinación del TB1, incluyendo el Sprint Planning 2, en el que se revisaron los resultados del Sprint 1 y se definió el alcance de la segunda iteración. Comuniqué la distribución del trabajo por aspectos funcionales, lideré Organization Management y coordiné la integración entre el Landing Page y la Frontend Web Application. También expliqué al equipo las correcciones realizadas al Capítulo I, las User Stories, Epics y la nueva priorización del Product Backlog. | Durante el TB1 fortalecí mi capacidad de liderazgo y comunicación oral al coordinar el desarrollo paralelo de los integrantes, comunicar decisiones de alcance y prioridad, y mantener alineado al equipo durante la integración de los avances del Sprint 2.                                                                                                                  |
| Tello Murga, Javier Oswaldo    | AV2     | Coordiné los avances del Sprint 3 y comuniqué al equipo las decisiones relacionadas con Organization Management, la integración de los servicios Spring Boot, el despliegue del backend en Azure y las actualizaciones del Landing Page. Asimismo, participé en la coordinación de evidencias técnicas y la preparación de los materiales audiovisuales About-the-Product y About-the-Team.                                                                                                                 | Fortalecí mi capacidad de comunicación oral y coordinación, explicando avances técnicos de forma organizada y adaptando la información a las necesidades del equipo y de la presentación del proyecto.                                                                                                                                                                         |
| Tello Murga, Javier Oswaldo    | TB2     | Como Team Leader, coordiné la redistribución de responsabilidades entre los dos integrantes activos y comuniqué las prioridades del Sprint 4, las correcciones del Project Report y los criterios de integración. La coordinación abarcó Organization Management, Analytics & Reports, IAM, Landing Page, integración y despliegue, con apoyo en las sesiones presenciales de trabajo y los registros de seguimiento del equipo.                                                                            | Fortalecí mi capacidad para comunicar prioridades funcionales y técnicas, organizar responsabilidades y explicar el alcance y las limitaciones del proyecto durante su integración. La coordinación del equipo permite reconocer la importancia de adaptar las explicaciones a los interlocutores técnicos y académicos.                                                       |
| Torres Diaz, Rolando Andre     | AV1     | Participé en las reuniones del equipo aportando ideas y explicando los avances de las partes que desarrollé en EcoTrack, principalmente relacionadas con las User Stories, Product Backlog e Impact Mapping. También preparé estos temas para poder explicarlos de manera clara durante la exposición del proyecto.                                                                                                                                                                                         | Durante el AV1 pude mejorar la forma en que explico mis ideas y los avances realizados, utilizando un lenguaje más claro y ordenado para que mis compañeros y el docente puedan comprender el trabajo desarrollado.                                                                                                                                                            |

---

## Criterio específico 2

### Comunica por escrito con efectividad a diferentes rangos de audiencia

| Integrante                     | Entrega | Acciones realizadas                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Conclusiones                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lacuta Lima, Alex Rodrigo      | AV1     | Participé en la documentación del diseño técnico y arquitectura de EcoTrack, desarrollando las secciones correspondientes al Design-Level Event Storming, Software Architecture Context Diagram, Container Diagrams, Components Diagrams, Class Diagrams y Database Diagrams. También redacté las explicaciones necesarias para relacionar estos artefactos con los componentes y responsabilidades de la solución.                                                                                                                                                                                                                     | Durante el AV1 fortalecí mi capacidad para comunicar por escrito decisiones técnicas y arquitectónicas, procurando que los diagramas y sus explicaciones mantengan consistencia entre sí y permitan comprender de manera progresiva la estructura propuesta para EcoTrack.                                                                                                                                                      |
| Lacuta Lima, Alex Rodrigo      | TB1     | Completé y corregí el Design-Level Event Storming para los Bounded Contexts definidos en EcoTrack, y actualicé los Class Diagrams de Frontend y Backend junto con el Database Design del Capítulo IV. Durante el Sprint 2 implementé el aspecto Carbon Footprint Calculation y registré los avances mediante commits y Pull Requests en GitHub.                                                                                                                                                                                                                                                                                         | Durante el TB1 fortalecí mi capacidad para documentar por escrito decisiones técnicas de manera consistente, manteniendo la coherencia entre los artefactos de arquitectura y la implementación realizada en la Frontend Web Application.                                                                                                                                                                                       |
| Lacuta Lima, Alex Rodrigo      | AV2     | Realicé correcciones en los diagramas de Event Storming, arquitectura, clases y base de datos del Project Report. Desarrollé avances del backend de Carbon Footprint Calculation, incluyendo factores de emisión, operaciones de cálculo y consultas de resultados. También incorporé ajustes relacionados con las pruebas del módulo Angular y documenté mis contribuciones mediante commits y Pull Requests en GitHub.                                                                                                                                                                                                                | Fortalecí mi capacidad para representar y documentar decisiones técnicas mediante diagramas, código y evidencias que explican la arquitectura de EcoTrack.                                                                                                                                                                                                                                                                      |
| Lacuta Lima, Alex Rodrigo      | TB2     | Corregí el Capítulo II (preguntas de entrevistas, traducciones y Big Picture Event Storming) y actualicé el Capítulo IV con diagramas generados a partir del código implementado: Event Storming, C4, componentes, clases y base de datos por bounded context, además de los wireframes, mock-ups, wireflows y user flows de mis módulos. En el Capítulo V documenté la configuración del entorno, las convenciones, el despliegue y las evidencias del Sprint 4. Implementé y documenté con OpenAPI los servicios y módulos Angular de Emissions Management, Carbon Footprint Calculation, Goals & Reduction Plans y Data Integration. | Aprendí a mantener la documentación alineada con el código, de modo que cada diagrama, flujo y evidencia del informe corresponda a una funcionalidad implementada y verificable.                                                                                                                                                                                                                                                |
| Espinoza Flores, Aaron André   | AV1     | Participé en la elaboración del Capítulo II del Project Report, documentando el análisis competitivo, las estrategias frente a competidores, el diseño y registro de entrevistas, el análisis de los resultados y los artefactos de Needfinding. Asimismo, desarrollé User Personas, User Task Matrix, User Journey Mapping, Empathy Mapping, Big Picture Event Storming y Ubiquitous Language.                                                                                                                                                                                                                                         | Durante el AV1 mejoré mi capacidad para organizar y comunicar por escrito información obtenida de investigación y entrevistas, transformando los hallazgos de los usuarios en artefactos claros que permiten comprender mejor sus necesidades y relacionarlas con el desarrollo de EcoTrack.                                                                                                                                    |
| Espinoza Flores, Aaron André   | TB1     | Corregí y actualicé artefactos del Capítulo II y del Capítulo III a partir del feedback del AV1, incluyendo los timings de las entrevistas, la trazabilidad de los User Personas, el Big Picture Event Storming y el Impact Mapping con objetivos SMART. Durante el Sprint 2 implementé el aspecto Emissions Management y registré los avances mediante commits y Pull Requests en GitHub.                                                                                                                                                                                                                                              | Durante el TB1 mejoré mi capacidad para corregir y precisar documentación escrita, asegurando que los artefactos de investigación mantengan trazabilidad con los requisitos y funcionalidades desarrolladas en EcoTrack.                                                                                                                                                                                                        |
| Espinoza Flores, Aaron André   | AV2     | Actualicé la documentación de requisitos y criterios de aceptación del Project Report, mejorando la terminología y las métricas relacionadas con las funcionalidades del producto. Desarrollé los servicios backend de Emissions Management, incluyendo controladores REST, persistencia JPA, manejo de errores y documentación técnica. En Angular implementé mejoras relacionadas con validaciones, búsqueda, filtros, sincronización y gestión de registros. Registré los cambios mediante commits y Pull Requests.                                                                                                                  | Mejoré mi capacidad para documentar requisitos y soluciones técnicas de manera precisa, manteniendo la trazabilidad entre las funcionalidades implementadas y las necesidades del producto.                                                                                                                                                                                                                                     |
| Payesa Torres, Harrison Hubert | AV1     | Participé en la documentación del diseño de la Web Application de EcoTrack, desarrollando en Figma los Mock-ups, Wireframes, User Flow Diagrams y el prototipo de las principales funcionalidades. También contribuí a documentar estos avances en el Project Report y a mantener una organización consistente de las interfaces y sus respectivos flujos.                                                                                                                                                                                                                                                                              | Durante el AV1 mejoré mi capacidad para comunicar por escrito las decisiones de diseño y funcionamiento de la aplicación, organizando la información de manera clara y coherente con los diferentes artefactos desarrollados para EcoTrack.                                                                                                                                                                                     |
| Payesa Torres, Harrison Hubert | TB1     | Corregí y amplié las secciones 4.4 Web Applications UX/UI Design y 4.5 Web Applications Prototyping, incorporando los wireframes, wireflows, mock-ups y user flows faltantes según el feedback del AV1. Durante el Sprint 2 implementé el aspecto Analytics & Reports y registré los avances mediante commits y Pull Requests en GitHub.                                                                                                                                                                                                                                                                                                | Durante el TB1 mejoré mi capacidad para documentar decisiones de diseño de manera completa y organizada, manteniendo la coherencia entre los artefactos UX/UI, las User Stories y la implementación de la Frontend Web Application.                                                                                                                                                                                             |
| Payesa Torres, Harrison Hubert | AV2 | Corregí las secciones 4.4 Web Applications UX/UI Design y 4.5 Web Applications Prototyping, relacionando los wireframes y mock-ups con las User Stories. Durante el Sprint 3 implementé el primer avance del backend de Analytics & Reports con Spring Boot, documenté sus endpoints con OpenAPI, actualicé el README del contexto en el frontend y registré los avances mediante commits y Pull Requests en GitHub. Actualicé las secciones 4.4 Web Applications UX/UI Design y 4.5 Web Applications Prototyping, relacionando los diseños con las User Stories. Desarrollé los servicios backend de Analytics & Reports mediante Spring Boot, incorporando consultas de indicadores, generación de reportes, persistencia JPA y documentación OpenAPI. Implementé avances de integración con Angular, actualicé la documentación de su Bounded Context y consolidé las grabaciones de entrevistas en un video de Microsoft Stream. | Durante el AV2 mejoré mi capacidad para documentar por escrito decisiones técnicas, manteniendo la trazabilidad entre las User Stories, los diseños UX/UI, la documentación de los endpoints y su implementación. |
| Tello Murga, Javier Oswaldo    | AV1     | Participé en la redacción, revisión e integración de diferentes secciones del Project Report, incluyendo Student Outcome, Capítulo I, Style Guidelines, Information Architecture y el Capítulo V. Asimismo, documenté el proceso de implementación del Sprint 1, las herramientas y convenciones de desarrollo, los commits realizados, las evidencias de ejecución, colaboración y despliegue del Landing Page. También realicé revisiones para mantener consistencia entre el alcance de EcoTrack, las User Stories, el diseño y la implementación.                                                                                   | Durante el AV1 fortalecí mi capacidad para comunicar por escrito información funcional, técnica y de gestión de manera estructurada. La elaboración e integración de diferentes capítulos me permitió mejorar la coherencia entre los artefactos del proyecto y presentar evidencias claras sobre el proceso seguido por el equipo desde la definición del producto hasta la implementación y despliegue de su primera versión. |
| Tello Murga, Javier Oswaldo    | TB1     | Corregí el Capítulo I, actualicé las User Stories y Epics, reconstruí y prioricé el Product Backlog, actualicé el enlace público de Trello y corregí las referencias del repositorio Frontend y los perfiles del equipo. También documenté el Sprint 2, incluyendo Sprint Planning, Aspect Leaders and Collaborators, Sprint Backlog y evidencias de deployment, y mantuve actualizado el Project Report correspondiente al TB1.                                                                                                                                                                                                        | Durante el TB1 fortalecí mi capacidad para comunicar por escrito información funcional, técnica y de gestión, manteniendo la documentación del proyecto alineada con los cambios realizados en el Product Backlog, el alcance funcional y la implementación del Sprint 2.                                                                                                                                                       |
| Tello Murga, Javier Oswaldo    | AV2     | Realicé correcciones e integración del Project Report, documentando el Sprint 3, sus Work Items, evidencias de desarrollo, ejecución de servicios, documentación OpenAPI y despliegues. Implementé los servicios REST de Organization Management utilizando Spring Boot, CQRS y JPA, además de integrar parcialmente el frontend con dichos servicios. Actualicé la Landing Page incorporando los videos About-the-Product y About-the-Team y los botones de acceso a la Web Application. También organicé las tareas del Sprint 3 en Trello y documenté los avances mediante GitHub.                                                   | Fortalecí mi capacidad para elaborar documentación técnica, integrando evidencias de diferentes repositorios y manteniendo coherencia entre la implementación, los requisitos y los entregables.                                                                                                                                                                                                                                |
| Tello Murga, Javier Oswaldo    | TB2     | Realicé las correcciones del Project Report correspondientes al AV2 y TB2, incluyendo los artefactos Lean UX, los perfiles de integrantes y las evidencias de colaboración. Documenté las contribuciones de Organization Management, Analytics & Reports e IAM, los servicios REST, las pruebas y despliegues registrados, los diagramas de soporte, el seguimiento de Trello y las conclusiones finales. Utilicé Git, Conventional Commits y referencias a los repositorios para mantener la trazabilidad entre la implementación y la documentación.                                                                                  | Fortalecí mi capacidad de comunicación escrita al relacionar requisitos, arquitectura, servicios, pruebas, despliegues y evidencias de colaboración. La documentación de los resultados y de las limitaciones facilita que otras personas comprendan, revisen y mantengan el producto.                                                                                                                                          |
| Torres Diaz, Rolando Andre     | AV1     | Participé en la redacción y actualización de diferentes partes del Project Report de EcoTrack, principalmente en las User Stories, Epics, Product Backlog, Requirements Specification, bibliografía e Impact Mapping. También organicé la información en Markdown y registré los avances realizados mediante commits en GitHub.                                                                                                                                                                                                                                                                                                         | Durante el AV1 pude mejorar mi forma de redactar y organizar la información del proyecto, procurando que las ideas sean claras, mantengan un orden adecuado y tengan relación con los demás artefactos desarrollados en EcoTrack.                                                                                                                                                                                               |

---

## Conclusión grupal del Student Outcome

A lo largo del desarrollo de EcoTrack, el equipo Horizon fortaleció sus capacidades de comunicación oral y escrita mediante las actividades de coordinación, análisis de requisitos, diseño, implementación y documentación del producto.

Respecto al primer criterio específico, las actividades de coordinación permitieron comunicar decisiones funcionales y técnicas, organizar responsabilidades y explicar los avances del proyecto considerando las necesidades de diferentes audiencias.

Respecto al segundo criterio específico, la elaboración del Project Report, los diagramas de arquitectura, la documentación de servicios REST y el registro de contribuciones mediante GitHub permitieron desarrollar una comunicación escrita estructurada, precisa y orientada a facilitar la comprensión del producto.

Las evidencias acumuladas durante las entregas AV1, TB1, AV2 y TB2 permiten sustentar el desarrollo progresivo de las competencias relacionadas con el ABET – EAC Student Outcome 3: capacidad de comunicarse efectivamente con un rango de audiencias.

### Sustento grupal del TB2

| Criterio específico                                            | Conclusión grupal TB2                                                                                                                                                                                                                                                                                                            | Evidencias del Report                                                                                                         |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Comunicación oral efectiva a diferentes rangos de audiencia    | La coordinación entre los integrantes activos permitió organizar las responsabilidades, explicar las dependencias funcionales y técnicas y comunicar las prioridades y limitaciones del proyecto. Las sesiones de validación registradas aportaron experiencia de comunicación con representantes de los segmentos objetivo.     | Secciones 5.2.4.2, 5.2.4.8 y 5.3.2; fotografías de colaboración y registros de entrevistas.                                   |
| Comunicación escrita efectiva a diferentes rangos de audiencia | La documentación acumulada permitió comunicar la propuesta de valor, los requisitos, las decisiones de arquitectura, los contratos de API y el estado de implementación de manera estructurada. El registro de cambios y la distinción entre resultados comprobados y pendientes favorecen una comunicación técnica verificable. | Registro de versiones, Project Report Collaboration Insights, capítulos II a V, documentación OpenAPI, conclusiones y anexos. |

La evidencia audiovisual final debe complementar estos sustentos con los testimonios de los integrantes activos. No se atribuyen a los videos históricos testimonios nuevos que aún no se hayan incorporado.

---

# Capítulo I: Introducción

## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

**Horizon** es una startup tecnológica orientada al desarrollo de soluciones digitales que permitan a las empresas mejorar la gestión de sus procesos ambientales y avanzar hacia modelos de operación más sostenibles.

La startup surge a partir de la necesidad de muchas organizaciones de conocer con mayor precisión el impacto ambiental generado por sus actividades. Actualmente, empresas de sectores como agricultura, minería, industria textil y manufactura necesitan medir sus emisiones de gases de efecto invernadero, controlar el uso de recursos y elaborar reportes ambientales para cumplir con diferentes estándares nacionales e internacionales.

Sin embargo, en muchas organizaciones esta información se encuentra distribuida en hojas de cálculo, documentos y distintos sistemas, lo que dificulta su análisis y aumenta el tiempo necesario para elaborar reportes ambientales.

Frente a esta situación, Horizon propone el desarrollo de **EcoTrack**, una plataforma web B2B enfocada en centralizar y automatizar la medición y gestión de la huella de carbono de las organizaciones.

EcoTrack permitirá registrar diferentes fuentes de emisiones, calcular la huella de carbono empresarial, visualizar indicadores ambientales mediante dashboards y establecer planes de reducción de emisiones. De esta manera, las organizaciones podrán disponer de información más organizada para tomar decisiones relacionadas con sostenibilidad y gestión ambiental.

Además, la plataforma busca facilitar el trabajo relacionado con estándares como el **GHG Protocol**, **ISO 14064** y otros estándares vinculados con la medición de emisiones de gases de efecto invernadero.

| Característica           | Descripción                             |
| ------------------------ | --------------------------------------- |
| **Nombre de la Startup** | Horizon                                 |
| **Nombre del producto**  | EcoTrack                                |
| **Tipo de solución**     | Plataforma web B2B de gestión ambiental |
| **Sector**               | Tecnología y sostenibilidad             |
| **Modelo de negocio**    | Software as a Service (SaaS)            |

---

### 1.1.2. Perfiles de integrantes del equipo

A continuación, se presentan los perfiles de los integrantes activos del equipo Horizon durante la etapa final del proyecto EcoTrack, destacando su formación académica, conocimientos y responsabilidades.

---

#### Lacuta Lima, Alex Rodrigo

<p align="center">
  <img src="assets/chapter-01/team/alex-lacuta.jpg" alt="Alex Rodrigo Lacuta Lima" width="180"/>
</p>

**Código UPC:** U20241G396  
**Carrera:** Ingeniería de Software  
**Rol:** Software Developer

Estudiante de Ingeniería de Software de la Universidad Peruana de Ciencias Aplicadas (UPC), con interés en el análisis, diseño y desarrollo de soluciones de software, aplicando buenas prácticas de programación, arquitectura de software y marcos de trabajo ágiles.

Durante el TB2, sus responsabilidades comprenden el desarrollo de los Bounded Contexts Emissions Management, Carbon Footprint Calculation, Goals and Reduction Plans y Data Integration, así como la actualización de los artefactos de arquitectura y diseño del producto.

---

#### Tello Murga, Javier Oswaldo

<p align="center">
  <img src="assets/chapter-01/team/javier-tello.jpg" alt="Javier Oswaldo Tello Murga" width="180"/>
</p>

**Código UPC:** U202218387  
**Carrera:** Ingeniería de Software  
**Rol:** Team Leader y Software Developer

Estudiante de Ingeniería de Software de la Universidad Peruana de Ciencias Aplicadas (UPC), con conocimientos en desarrollo frontend y backend, diseño de software, bases de datos, control de versiones mediante Git y GitHub, y marcos de trabajo ágiles.

Durante el TB2, sus responsabilidades comprenden el desarrollo de los Bounded Contexts Organization Management, Analytics & Reports e Identity and Access Management, además de la implementación del Landing Page, la coordinación del equipo, la integración de los productos de software, los despliegues y la consolidación del Project Report.

---

**Nota sobre la conformación del equipo:**

Durante las entregas anteriores, el equipo Horizon contó con la participación de otros integrantes. Sus contribuciones se mantienen registradas en el historial de versiones, Student Outcome, evidencias de colaboración y documentación de los sprints correspondientes.

---

## 1.2. Solution Profile

EcoTrack es una plataforma web B2B diseñada para ayudar a las empresas a medir, gestionar y reducir su impacto ambiental mediante el registro y análisis de sus emisiones de gases de efecto invernadero.

La solución permitirá que las organizaciones registren información relacionada con consumo energético, transporte, combustibles, procesos industriales y otras actividades que generan emisiones. A partir de estos datos, EcoTrack podrá calcular indicadores relacionados con la huella de carbono de la organización.

La plataforma considera los tres principales alcances utilizados para clasificar las emisiones empresariales:

- **Alcance 1:** emisiones directas generadas por fuentes que pertenecen o son controladas por la empresa.
- **Alcance 2:** emisiones indirectas relacionadas con la generación de electricidad, energía o calefacción adquirida por la empresa.
- **Alcance 3:** otras emisiones indirectas producidas dentro de la cadena de valor de la organización.

Además del registro y cálculo de emisiones, EcoTrack contará con herramientas de visualización mediante dashboards, generación de reportes ambientales y establecimiento de objetivos de reducción.

Entre las principales funcionalidades propuestas se encuentran:

1. Gestión de usuarios, organizaciones, sedes, roles y permisos.
2. Registro y gestión de fuentes de emisión correspondientes a los Alcances 1, 2 y 3.
3. Cálculo automático de la huella de carbono mediante factores de emisión.
4. Consulta de resultados de emisiones por alcance y periodo.
5. Creación y seguimiento de metas ambientales y planes de reducción.
6. Registro de iniciativas ambientales relacionadas con los objetivos de reducción.
7. Visualización de dashboards e indicadores ambientales.
8. Comparación de emisiones entre diferentes periodos.
9. Identificación de las principales fuentes de emisión.
10. Generación de reportes ambientales.

De esta manera, EcoTrack busca centralizar los principales procesos relacionados con la gestión de la huella de carbono empresarial dentro de una sola plataforma, reduciendo la dependencia de hojas de cálculo y facilitando el análisis y seguimiento de la información ambiental.

---

### 1.2.1. Antecedentes y problemática

Actualmente, las empresas tienen una mayor necesidad de conocer y controlar el impacto ambiental generado por sus operaciones. Actividades como el consumo de electricidad, uso de combustibles, transporte, operación de maquinaria y diferentes procesos productivos generan emisiones de gases de efecto invernadero que deben ser registradas y analizadas. El GHG Protocol establece lineamientos para que las organizaciones elaboren inventarios corporativos de emisiones y clasifica las emisiones en Scope 1, Scope 2 y Scope 3. Además, la norma ISO 14064-1 establece principios y requisitos para la cuantificación y reporte de emisiones y remociones de gases de efecto invernadero a nivel organizacional.

Para comprender mejor la problemática relacionada con EcoTrack, se aplicó la técnica de las **5W y 2H: Who, What, Where, When, Why, How y How Much**.

#### Who? — ¿Quiénes presentan el problema?

La problemática afecta principalmente a empresas exportadoras, corporaciones y medianas empresas industriales que necesitan gestionar información relacionada con sus emisiones y desempeño ambiental.

Dentro de estas organizaciones, los principales involucrados son responsables de sostenibilidad, analistas ambientales, gerentes de operaciones, supervisores de producción y personal administrativo encargado de recopilar o analizar información ambiental.

#### What? — ¿Cuál es el problema?

Muchas organizaciones todavía realizan procesos de contabilidad de carbono mediante recopilación manual de información y hojas de cálculo. Esto puede generar dificultades para consolidar datos provenientes de distintas áreas, además de incrementar el riesgo de información incompleta o incorrecta.

Esto dificulta mantener todos los datos organizados en un mismo lugar y puede generar problemas como duplicidad de información, errores durante el registro, dificultad para realizar comparaciones y mayor tiempo para elaborar reportes.

#### Where? — ¿Dónde ocurre?

La problemática se presenta dentro de organizaciones donde la información ambiental proviene de diferentes áreas, como producción, logística, operaciones, administración y sostenibilidad.

Los datos relacionados con carbono, energía, residuos y otros indicadores pueden encontrarse distribuidos entre distintas fuentes o áreas de la organización, dificultando su consolidación para análisis y toma de decisiones.

#### When? — ¿Cuándo ocurre?

El problema ocurre principalmente cuando las empresas necesitan:

- Registrar nuevas fuentes de emisión.
- Recopilar información proveniente de distintas áreas.
- Calcular su huella de carbono.
- Comparar resultados de diferentes periodos.
- Elaborar reportes ambientales.
- Evaluar el cumplimiento de metas de reducción.
- Preparar información para auditorías o certificaciones.

El GHG Protocol destaca la necesidad de que las organizaciones midan y reporten sus emisiones, mientras que ISO 14064-1 establece requisitos relacionados con el diseño, desarrollo, gestión y reporte de inventarios organizacionales de gases de efecto invernadero.

#### Why? — ¿Por qué ocurre?

La problemática se origina principalmente por la dependencia de procesos manuales y herramientas que funcionan de manera separada.

Entre las principales causas se encuentran:

- Uso frecuente de hojas de cálculo.
- Información distribuida entre distintas áreas.
- Falta de automatización en los cálculos.
- Ausencia de una plataforma centralizada.
- Registro manual de información.
- Dificultad para mantener un historial organizado.
- Falta de indicadores actualizados.

La recopilación manual de datos y el uso de hojas de cálculo pueden incrementar el riesgo de errores, pérdida de productividad y dificultades para consolidar información de sostenibilidad.

#### How? — ¿Cómo se presenta el problema?

Los responsables ambientales deben recopilar información desde distintas fuentes, organizarla manualmente y realizar posteriormente los cálculos necesarios.

Este proceso puede dificultar la identificación de las principales fuentes de emisión y retrasar la generación de información necesaria para la toma de decisiones.

Cuando los datos cambian o se actualizan, también puede ser necesario modificar diferentes archivos o documentos de forma manual. La gestión manual de estos datos puede requerir una cantidad considerable de tiempo y trabajo, especialmente cuando se deben administrar factores de emisión y múltiples fuentes de información.

#### How Much? — ¿Qué impacto genera?

El impacto se refleja principalmente en el tiempo y esfuerzo necesarios para organizar, calcular y analizar la información ambiental.

Entre sus principales consecuencias se encuentran:

- Mayor tiempo para elaborar reportes.
- Mayor posibilidad de errores humanos.
- Duplicación de información.
- Dificultad para mantener los datos actualizados.
- Mayor esfuerzo para comparar resultados.
- Menor rapidez para tomar decisiones.

En esta primera etapa todavía no se cuenta con valores cuantitativos definitivos sobre el impacto económico o el tiempo perdido. Estos datos serán obtenidos y contrastados mediante las entrevistas realizadas a representantes de los segmentos objetivo.

#### Problemática identificada

A partir del análisis realizado, se identifica la necesidad de contar con una solución que permita centralizar la información ambiental de las empresas, facilitar el cálculo de emisiones y brindar una forma más sencilla de visualizar y analizar sus resultados.

EcoTrack busca responder a esta problemática mediante una plataforma web orientada a la gestión de la huella de carbono empresarial, permitiendo registrar emisiones, consultar indicadores, establecer metas ambientales y generar reportes.

### 1.2.2. Lean UX Process

#### 1.2.2.1. Lean UX Problem Statements

El estado actual de la gestión de emisiones de gases de efecto invernadero en empresas exportadoras, corporaciones y medianas empresas industriales se encuentra principalmente enfocado en el uso de hojas de cálculo, documentos independientes y procesos manuales para registrar, organizar y analizar información ambiental.

Las soluciones y procesos utilizados actualmente no siempre permiten centralizar de manera sencilla la información proveniente de distintas áreas, automatizar los cálculos de emisiones, realizar seguimiento de objetivos ambientales y generar reportes desde un mismo entorno.

EcoTrack busca cubrir esta necesidad mediante una plataforma web B2B que permita centralizar el registro de fuentes de emisión y datos de actividad, calcular la huella de carbono, visualizar indicadores ambientales, establecer metas y planes de reducción y generar reportes ambientales.

Nuestro enfoque inicial estará dirigido a empresas exportadoras y a corporaciones y medianas empresas industriales que necesiten mejorar la forma en que registran, consolidan, analizan y comunican su información ambiental.

Sabremos que la propuesta está generando resultados cuando, durante las validaciones con representantes de los segmentos objetivo, al menos el 80 % de los participantes pueda completar sin asistencia crítica el flujo principal de registrar información de emisiones, obtener un resultado de huella de carbono y consultar sus principales indicadores; y cuando al menos el 70 % pueda generar o localizar un reporte ambiental correspondiente a un periodo específico en un máximo de cinco minutos.

#### 1.2.2.2. Lean UX Assumptions

##### Business Assumptions

- Creemos que las empresas tienen interés en mejorar la forma en que gestionan y analizan sus emisiones de gases de efecto invernadero.
- Creemos que existe una oportunidad para ofrecer una plataforma web especializada en centralizar información ambiental empresarial.
- Creemos que un modelo Software as a Service (SaaS) puede permitir que EcoTrack sea utilizado por organizaciones con diferentes necesidades.
- Creemos que las empresas podrían valorar una solución que reduzca la dependencia de hojas de cálculo y procesos manuales.
- Creemos que ofrecer diferentes planes de suscripción puede facilitar la adaptación de EcoTrack a empresas de distintos tamaños.

##### Business Outcome Assumptions

- Creemos que EcoTrack puede lograr que al menos el 70 % de las organizaciones que completen su registro realicen también su primer registro de información ambiental y su primer cálculo de huella de carbono durante su etapa inicial de uso.
- Creemos que centralizar la información ambiental en EcoTrack puede reducir en al menos un 30 % el tiempo requerido para recopilar y organizar información proveniente de diferentes áreas, en comparación con el proceso manual utilizado previamente por la organización.
- Creemos que la automatización del cálculo de huella de carbono puede reducir en al menos un 30 % el tiempo requerido para obtener resultados de emisiones a partir de los datos de actividad registrados.
- Creemos que los dashboards, indicadores y herramientas de seguimiento pueden lograr que al menos el 60 % de las organizaciones activas consulten nuevamente su información ambiental dentro de un periodo de 30 días.
- Creemos que la generación de reportes desde EcoTrack puede reducir en al menos un 40 % el tiempo requerido para preparar un reporte ambiental correspondiente a un periodo determinado, en comparación con la preparación manual mediante información distribuida.
- Creemos que al menos el 60 % de las organizaciones que registren una meta ambiental en EcoTrack consultarán o actualizarán su progreso durante el periodo de seguimiento correspondiente.
- Creemos que al menos el 70 % de las organizaciones registradas podrán configurar su organización, sedes y usuarios sin asistencia técnica especializada.
- Creemos que la importación masiva de datos y la integración mediante API pueden reducir en al menos un 30 % el tiempo requerido para registrar información ambiental, en comparación con el registro manual.

##### User Assumptions

- Creemos que los principales usuarios serán responsables de sostenibilidad, analistas ambientales, gerentes de operaciones y personal administrativo.
- Creemos que los usuarios actualmente utilizan diferentes herramientas para registrar y consultar información ambiental.
- Creemos que los usuarios necesitan revisar periódicamente sus emisiones y resultados.
- Creemos que parte de los usuarios no cuenta con conocimientos técnicos avanzados sobre sistemas de información.
- Creemos que los usuarios necesitan información organizada para poder comunicar los resultados ambientales dentro de sus empresas.

##### User Outcome and Benefit Assumptions

- Creemos que los usuarios desean reducir el tiempo necesario para organizar información ambiental.
- Creemos que los usuarios necesitan identificar rápidamente las principales fuentes de emisión.
- Creemos que los usuarios buscan disminuir errores relacionados con cálculos manuales.
- Creemos que los usuarios necesitan comparar resultados entre diferentes periodos.
- Creemos que los usuarios desean realizar seguimiento de sus objetivos de reducción de emisiones.
- Creemos que los usuarios necesitan generar reportes de manera más sencilla para procesos internos, auditorías o certificaciones.
- Creemos que los usuarios necesitan administrar la información de diferentes sedes y controlar los permisos de acceso dentro de sus organizaciones.
- Creemos que los usuarios buscan reducir el esfuerzo requerido para registrar grandes volúmenes de información ambiental.

##### Feature Assumptions

- Creemos que una funcionalidad para registrar y clasificar fuentes de emisión permitirá centralizar la información ambiental de las empresas.
- Creemos que un cálculo automático de la huella de carbono ayudará a reducir el esfuerzo y los posibles errores de los cálculos manuales.
- Creemos que un dashboard con indicadores ambientales permitirá comprender mejor la situación de las emisiones de la organización.
- Creemos que una funcionalidad para registrar y hacer seguimiento de metas ambientales permitirá controlar mejor los objetivos de reducción.
- Creemos que la generación de reportes ambientales permitirá recopilar y compartir información de manera más sencilla.
- Creemos que una funcionalidad para gestionar organizaciones, sedes, unidades de negocio, usuarios, roles y permisos facilitará la administración centralizada de la información empresarial.
- Creemos que la importación masiva de datos mediante archivos CSV y la integración mediante API permitirán reducir el esfuerzo requerido para registrar información ambiental.

#### 1.2.2.3. Lean UX Hypothesis Statements

A partir de los Feature Assumptions identificados, se plantean las siguientes hipótesis siguiendo la estructura propuesta por Lean UX, relacionando los resultados esperados del negocio, los usuarios objetivo, los beneficios y las funcionalidades de EcoTrack.

##### Hypothesis Statement 1

**Creemos que lograremos** reducir en al menos un 30 % el tiempo requerido para organizar la información ambiental.

**Si** los responsables de sostenibilidad, analistas ambientales, gerentes de operaciones y personal administrativo

**Obtienen** una forma centralizada y estructurada de registrar las fuentes de emisión y los datos de actividad

**Mediante** una funcionalidad que permita registrar y clasificar las fuentes de emisión y sus datos de actividad asociados.

##### Hypothesis Statement 2

**Creemos que lograremos** reducir en al menos un 30 % el tiempo requerido para obtener los resultados de la huella de carbono.

**Si** los responsables de sostenibilidad y analistas ambientales

**Obtienen** una forma más directa y estructurada de calcular las emisiones de gases de efecto invernadero de sus organizaciones

**Mediante** una funcionalidad de cálculo automático de la huella de carbono basada en datos de actividad y factores de emisión.

##### Hypothesis Statement 3

**Creemos que lograremos** que al menos el 60 % de las organizaciones activas vuelvan a consultar su información ambiental dentro de un periodo de 30 días.

**Si** los responsables de sostenibilidad, analistas ambientales y gerentes de operaciones

**Obtienen** una visión clara y centralizada de las emisiones y los indicadores ambientales de sus organizaciones

**Mediante** un dashboard de indicadores ambientales.

##### Hypothesis Statement 4

**Creemos que lograremos** que al menos el 60 % de las organizaciones que registren una meta ambiental consulten o actualicen su progreso durante el periodo de seguimiento correspondiente.

**Si** los responsables de sostenibilidad y gerentes de operaciones

**Obtienen** una mayor visibilidad y control sobre sus objetivos de reducción de emisiones

**Mediante** funcionalidades de registro de metas ambientales, gestión de planes de reducción y seguimiento del progreso.

##### Hypothesis Statement 5

**Creemos que lograremos** reducir en al menos un 40 % el tiempo requerido para elaborar un reporte ambiental.

**Si** los responsables de sostenibilidad, analistas ambientales y personal administrativo

**Obtienen** una forma centralizada de consolidar y comunicar los resultados ambientales de un periodo determinado

**Mediante** una funcionalidad de generación de reportes ambientales.

##### Hypothesis Statement 6

**Creemos que lograremos** que al menos el 70 % de las organizaciones registradas configuren su organización, sedes y usuarios sin asistencia técnica especializada.

**Si** los responsables de sostenibilidad, gerentes de operaciones y personal administrativo

**Obtienen** una forma centralizada y segura de administrar la estructura de sus organizaciones y los permisos de acceso

**Mediante** funcionalidades de gestión de organizaciones, sedes, unidades de negocio, usuarios, roles y permisos.

##### Hypothesis Statement 7

**Creemos que lograremos** reducir en al menos un 30 % el tiempo requerido para registrar grandes volúmenes de información ambiental.

**Si** los responsables de sostenibilidad, analistas ambientales y personal administrativo

**Obtienen** una forma eficiente de incorporar información proveniente de diferentes fuentes

**Mediante** funcionalidades de importación masiva de archivos CSV e integración mediante API.

#### 1.2.2.4. Lean UX Canvas

El Lean UX Canvas de EcoTrack sintetiza los resultados del proceso Lean UX, estableciendo una relación entre la problemática identificada, los segmentos objetivo, los resultados esperados del negocio, los beneficios para los usuarios y las funcionalidades propuestas.

Los Business Outcomes y las hipótesis presentadas mantienen correspondencia con los Assumptions y Hypothesis Statements definidos en las secciones anteriores, permitiendo orientar las actividades de validación y mejora continua del producto.

![Lean UX Canvas - EcoTrack](assets/chapter-01/lean-ux-canvas.png)

---

## 1.3. Segmentos objetivo

Para EcoTrack se han identificado dos segmentos objetivo principales. Ambos corresponden a organizaciones que necesitan medir, organizar y analizar información relacionada con sus emisiones de gases de efecto invernadero y su desempeño ambiental.

### Segmento 1: Empresas exportadoras

Este segmento está compuesto por empresas exportadoras de sectores como agricultura, industria textil, minería y otras actividades productivas que participan en mercados nacionales e internacionales.

Como sustento del segmento, el Ministerio de Comercio Exterior y Turismo (MINCETUR) informó que entre enero y noviembre de 2025 el Perú registró 9,641 empresas exportadoras, de las cuales 6,702 correspondían a micro, pequeñas y medianas empresas. Asimismo, durante 2025 las exportaciones peruanas alcanzaron un récord histórico de US$ 90,082 millones. Estas cifras evidencian la existencia de una base empresarial exportadora relevante que debe gestionar información relacionada con sus procesos productivos y su desempeño frente a mercados internacionales.

Estas organizaciones pueden generar emisiones relacionadas con transporte, consumo energético, uso de combustibles, operación de maquinaria y procesos productivos. Además, al trabajar con clientes y mercados internacionales, pueden tener una mayor necesidad de demostrar el cumplimiento de estándares ambientales y políticas de sostenibilidad.

Entre sus principales necesidades se encuentran:

- Registrar sus fuentes de emisión.
- Calcular su huella de carbono.
- Organizar información ambiental.
- Generar reportes de sostenibilidad.
- Realizar seguimiento de indicadores ambientales.
- Cumplir con requisitos relacionados con certificaciones o estándares ambientales.

Los principales usuarios dentro de estas empresas serían:

- Responsables de sostenibilidad.
- Analistas ambientales.
- Gerentes de operaciones.
- Personal encargado de calidad.
- Personal encargado de certificaciones.

EcoTrack busca ayudar a este segmento mediante una plataforma que permita centralizar la información ambiental y facilitar el seguimiento de sus emisiones.

### Segmento 2: Corporaciones y medianas empresas industriales

Este segmento está compuesto por corporaciones y medianas empresas industriales que buscan controlar y reducir el impacto ambiental generado por sus operaciones.

Como sustento estadístico de este segmento, el Instituto Nacional de Estadística e Informática (INEI), en el informe Perú: Estructura Empresarial, 2024, reportó 2,430 grandes y medianas empresas manufactureras a nivel nacional durante 2024. Asimismo, el 73.2 % de estas empresas se encontraba concentrado en el departamento de Lima. Estas cifras evidencian la presencia de un conjunto relevante de organizaciones manufactureras de mediana y gran escala cuyas operaciones pueden involucrar múltiples áreas, sedes, procesos productivos y fuentes de información que requieren ser gestionadas de manera estructurada.

Estas organizaciones pueden producir emisiones provenientes del consumo de electricidad, combustibles, transporte, maquinaria, residuos y distintos procesos productivos. Debido a que la información puede provenir de diferentes áreas de la empresa, uno de sus principales problemas es mantener los datos organizados y actualizados.

Entre sus principales necesidades se encuentran:

- Centralizar información proveniente de diferentes áreas.
- Identificar las principales fuentes de emisión.
- Comparar resultados entre diferentes periodos.
- Visualizar indicadores mediante dashboards.
- Establecer metas de reducción de emisiones.
- Realizar seguimiento de sus objetivos ambientales.
- Generar reportes para procesos internos, auditorías o certificaciones.

Los principales usuarios dentro de este segmento serían:

- Gerentes de operaciones.
- Responsables de sostenibilidad.
- Analistas ambientales.
- Supervisores de producción.
- Personal administrativo.

Ambos segmentos comparten la necesidad de contar con información ambiental organizada, comprensible y actualizada que les permita tomar mejores decisiones relacionadas con la reducción de emisiones y la sostenibilidad.

---

# Capítulo II: Requirements Elicitation & Analysis

Este capítulo presenta el proceso de obtención y análisis de información para **EcoTrack**, una plataforma web B2B SaaS desarrollada por **Horizon** para apoyar a empresas exportadoras, corporaciones y medianas empresas industriales en el registro, cálculo, análisis y gestión de sus emisiones de gases de efecto invernadero.

## 2.1. Competidores

Para el análisis de competidores se consideraron productos digitales y servicios que atienden necesidades relacionadas con medición de huella de carbono, gestión de información ambiental, reportes ESG y seguimiento de objetivos de sostenibilidad. EcoTrack compite principalmente con plataformas internacionales de gestión de carbono y, de forma indirecta, con consultoras ambientales que realizan mediciones y reportes mediante servicios especializados.

Los competidores seleccionados son:

- **Greenly:** plataforma orientada a medir, analizar y reducir emisiones de carbono empresariales.
- **Plan A:** plataforma de gestión de carbono y descarbonización corporativa enfocada en reportes ESG y reducción de emisiones.
- **Persefoni:** plataforma de contabilidad de carbono y gestión climática para empresas con necesidades avanzadas de reporte.

### 2.1.1. Análisis competitivo

El objetivo del análisis competitivo es responder: **¿Cómo puede EcoTrack ofrecer una solución accesible, centralizada y adaptada a empresas latinoamericanas que necesitan medir, analizar y reportar su huella de carbono sin depender de hojas de cálculo o sistemas separados?**

| Perfil                            | Horizon / EcoTrack                                                                                                                                    | Greenly                                                                  | Plan A                                                                      | Persefoni                                                                         |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Overview                          | Plataforma web B2B SaaS para registrar emisiones, calcular huella de carbono, visualizar dashboards, crear metas ambientales y generar reportes.      | Plataforma digital para medición y reducción de emisiones empresariales. | Plataforma para contabilidad de carbono, descarbonización y reportes ESG.   | Plataforma de contabilidad de carbono y gestión climática empresarial.            |
| Ventaja competitiva               | Enfoque en empresas exportadoras e industriales de Latinoamérica, precios en soles, planes escalables y gestión centralizada por sedes.               | Reconocimiento internacional y enfoque en reducción de carbono.          | Enfoque estratégico en sostenibilidad corporativa y cumplimiento ESG.       | Solución robusta para organizaciones con alta exigencia de reporte climático.     |
| ¿Qué valor ofrece a los clientes? | Centraliza información ambiental, reduce dependencia de hojas de cálculo, calcula emisiones y facilita reportes ambientales.                          | Ayuda a medir emisiones y definir acciones de reducción.                 | Permite planificar estrategias de descarbonización y monitorear resultados. | Permite gestionar inventarios de carbono y reportes con trazabilidad.             |
| Mercado objetivo                  | Empresas exportadoras, corporaciones y medianas empresas industriales que requieren gestionar emisiones y reportes ambientales.                       | Empresas que desean medir y reducir su huella de carbono.                | Empresas medianas y grandes con objetivos ESG.                              | Corporaciones con necesidades complejas de contabilidad de carbono.               |
| Estrategias de marketing          | Mensaje centrado en simplicidad, accesibilidad, centralización y soporte para auditorías o requisitos ambientales.                                    | Posicionamiento como solución climática integral.                        | Comunicación enfocada en cumplimiento ESG y descarbonización.               | Comunicación orientada a precisión, cumplimiento y gestión climática empresarial. |
| Productos & Servicios             | Registro de emisiones, cálculo de huella de carbono, dashboards, reportes, metas ambientales, planes de reducción, importación CSV y API empresarial. | Medición de carbono, análisis de datos y recomendaciones de reducción.   | Gestión de emisiones, objetivos de reducción y reportes ESG.                | Contabilidad de carbono, reportes climáticos y análisis de emisiones.             |
| Precios & Costos                  | Plan Básico S/ 199, Plan Pro S/ 499 y Plan Empresa desde S/ 1,200 mensuales.                                                                          | Costos variables según empresa y alcance del servicio.                   | Costos variables según tamaño y necesidades de la organización.             | Costos orientados a empresas con necesidades avanzadas.                           |
| Canales de distribución           | Landing Page, Web Application, ventas B2B, contacto comercial y suscripción SaaS.                                                                     | Sitio web, demostraciones comerciales y ventas B2B.                      | Sitio web, ventas consultivas y contacto empresarial.                       | Sitio web, ventas empresariales y demostraciones comerciales.                     |

#### Análisis SWOT

| Elemento      | Horizon / EcoTrack                                                                                                           | Greenly                                                                      | Plan A                                                                      | Persefoni                                                                  |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Fortalezas    | Precios definidos, enfoque regional, planes escalables, módulos claros y orientación a empresas exportadoras e industriales. | Marca internacional reconocida y experiencia en medición de carbono.         | Enfoque sólido en descarbonización y reportes ESG.                          | Plataforma robusta para contabilidad de carbono empresarial.               |
| Debilidades   | Marca nueva, menor reconocimiento inicial y necesidad de validar la propuesta con usuarios reales.                           | Puede percibirse como menos adaptada a necesidades locales latinoamericanas. | Puede resultar compleja para empresas que recién inician gestión ambiental. | Puede estar más orientada a corporaciones grandes que a medianas empresas. |
| Oportunidades | Crecimiento de exigencias ambientales para exportación, auditorías, certificaciones y reportes de sostenibilidad.            | Expansión hacia nuevos mercados y empresas con objetivos climáticos.         | Mayor presión regulatoria y corporativa sobre reportes ESG.                 | Mayor demanda de contabilidad climática en organizaciones globales.        |
| Amenazas      | Competidores internacionales con mayor presupuesto y consultoras ambientales con relaciones previas.                         | Aparición de soluciones regionales más económicas.                           | Competencia de plataformas especializadas por sector.                       | Competencia de consultoras y soluciones internas empresariales.            |

### 2.1.2. Estrategias y tácticas frente a competidores

EcoTrack utilizará una estrategia de diferenciación basada en accesibilidad, adaptación al contexto latinoamericano y facilidad de uso para empresas que aún gestionan su información ambiental mediante hojas de cálculo o documentos dispersos.

1. **Enfoque en segmentos específicos.** EcoTrack priorizará empresas exportadoras, corporaciones y medianas empresas industriales que necesitan centralizar información ambiental para responder a auditorías, certificaciones, clientes internacionales o decisiones internas de sostenibilidad.
2. **Planes de suscripción claros.** La plataforma ofrecerá planes Básico, Pro y Empresa, permitiendo que las organizaciones inicien con funcionalidades esenciales y escalen hacia capacidades avanzadas como Alcance 3, múltiples sedes, importación CSV y EcoTrack API.
3. **Centralización de información ambiental.** EcoTrack reducirá la dependencia de hojas de cálculo mediante un entorno único para registrar fuentes de emisión, sedes, periodos, cálculos, metas y reportes.
4. **Facilidad para reportar.** La generación de reportes ambientales permitirá que responsables de sostenibilidad y analistas ambientales comuniquen resultados de forma más rápida y ordenada.
5. **Adaptación a empresas con múltiples sedes.** El Plan Empresa permitirá gestionar sedes, unidades de negocio, roles avanzados y consolidación de información ambiental.

## 2.2. Entrevistas

Para validar los problemas, necesidades y supuestos del proceso Lean UX planteado en el Capítulo I, se diseñaron y ejecutaron entrevistas cualitativas a profundidad dirigidas a los dos segmentos objetivo identificados para EcoTrack. Se realizaron seis entrevistas: tres a personas vinculadas con empresas exportadoras y tres a responsables de corporaciones o medianas empresas industriales.

### 2.2.1. Diseño de entrevistas

- **Segmento Objetivo 1: Empresas exportadoras**
  1. ¿Podría describir el giro de negocio de la empresa y su rol dentro de la organización?
  2. ¿Qué importancia tiene actualmente la sostenibilidad ambiental en las decisiones comerciales de la empresa?
  3. ¿Qué información ambiental solicitan los clientes, certificadoras o socios comerciales?
  4. ¿Con qué frecuencia preparan reportes sobre energía, agua, combustible, transporte, residuos o emisiones?
  5. ¿Qué herramientas utilizan para registrar y consolidar la información ambiental?
  6. ¿Qué dificultades aparecen cuando la información se encuentra en hojas de cálculo, cuadernos o archivos separados?
  7. ¿Qué datos ambientales son los más importantes para responder a clientes, auditorías o certificaciones?
  8. ¿Qué personas o áreas participan en la recopilación y validación de esos datos?
  9. ¿Podría describir alguna observación, retraso o problema ocasionado por un registro incompleto?
  10. ¿Qué consecuencias comerciales podría tener no contar con información ambiental actualizada y confiable?
  11. ¿Cómo les ayudaría calcular la huella de carbono por periodo, sede, lote o fuente de emisión?
  12. ¿Qué indicadores debería mostrar un dashboard ambiental para facilitar su trabajo?
  13. ¿Qué tan útil sería cargar evidencias desde un celular o importar datos desde Excel o CSV?
  14. ¿Qué preocupaciones tendría antes de adoptar una plataforma de gestión ambiental?
  15. ¿Qué funciones debería incluir EcoTrack para aportar valor real a una empresa exportadora?

- **Segmento Objetivo 2: Corporaciones y medianas empresas industriales**
  1. ¿Podría describir las operaciones de la empresa y su rol dentro de ellas?
  2. ¿Qué importancia tiene la gestión ambiental para la eficiencia operativa y la toma de decisiones?
  3. ¿Cuáles son las principales fuentes de consumo o emisiones dentro de las operaciones?
  4. ¿La empresa registra información por sede, planta, área, proceso o unidad de negocio?
  5. ¿Quiénes participan en la recolección, revisión y aprobación de los datos ambientales?
  6. ¿Qué procesos dependen actualmente de hojas de cálculo, correos, facturas, mensajes o registros manuales?
  7. ¿Qué problemas aparecen cuando las áreas utilizan formatos o niveles de detalle diferentes?
  8. ¿Cómo comparan consumos o emisiones entre periodos, sedes, plantas o procesos?
  9. ¿Qué indicadores necesita revisar la gerencia para tomar decisiones operativas o ambientales?
  10. ¿Qué consecuencias genera recibir información incompleta, desactualizada o fuera de plazo?
  11. ¿Cómo ayudaría un dashboard centralizado con historial de cálculos y comparaciones?
  12. ¿Qué valor tendría asignar metas de reducción por sede, área o fuente y revisar su avance?
  13. ¿Qué datos deberían poder importarse desde archivos CSV o sistemas empresariales?
  14. ¿Qué condiciones debería cumplir EcoTrack para integrarse al trabajo diario sin aumentar la carga operativa?
  15. ¿Cómo evaluaría si EcoTrack mejora realmente el control de costos, consumos, emisiones y reportes?

### 2.2.2. Registro de entrevistas

Las seis entrevistas fueron registradas en video y unidas, en el orden E01 a E06, en un único video publicado mediante Microsoft Stream y SharePoint: [upc-pre-202620-1asi0729-7753-horizon-needfinding-sprint-1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQD1zPzASvqwR4ZZW2CdHGh4AYh8xV6jI-TpcJxBCPg2JQw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vMIw3c), con una duración total de 41 minutos con 30 segundos. Cada registro incluye datos de la persona entrevistada, captura, enlace, rango de tiempo y resumen. El rango de tiempo indica en qué parte del video unido se encuentra cada entrevista (hh:mm:ss) y la duración indicada se calcula como fin menos inicio de ese rango. Los enlaces, las capturas y los tiempos deben cotejarse con la grabación accesible al equipo.

- **Segmento 1: Empresas exportadoras**
  - **Entrevista E01**
    - **Nombres:** Manuel Alejandro
    - **Apellidos:** Marina Vazquez
    - **Edad:** 28 años
    - **Distrito:** San Martín de Porres
    - **Ocupación / cargo:** Personal relacionado con transporte
    - **Empresa / sector:** Transporte y operaciones de movilidad empresarial
    - **Screenshot:**

      ![Entrevista E01](assets/chapter-02/interviews/entrevista-seg-1.jpg)

    - **Video URL:** [Video unido de entrevistas (E01 a E06)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQD1zPzASvqwR4ZZW2CdHGh4AYh8xV6jI-TpcJxBCPg2JQw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vMIw3c)
    - **Timing:** 00:00:18 - 00:04:34
    - **Duración del intervalo indicado:** 4 minutos con 16 segundos
    - **Resumen:** Manuel explicó que su trabajo se relaciona con actividades de transporte y que la empresa ha comenzado a utilizar GNV para reducir costos e impacto ambiental. Elaboran reportes semanales sobre consumo, funcionamiento y mantenimiento de los vehículos. La información se consolida principalmente en Excel, pero no todas las personas dominan la herramienta, lo que genera dependencia y demoras. Considera valioso que EcoTrack calcule la huella de carbono, organice los reportes por periodo y ayude a comunicar el compromiso ambiental de la empresa.

  - **Entrevista E02**
    - **Nombres:** Shadina Lurdes
    - **Apellidos:** Lopez Hugarte
    - **Edad:** 28 años
    - **Distrito:** Ate
    - **Ocupación / cargo:** Encargada de Calidad y Sostenibilidad
    - **Empresa / sector:** Agroindustria pequeña dedicada al procesamiento de frutas y verduras
    - **Screenshot:**

      ![Entrevista E02](assets/chapter-02/interviews/entrevista-e02.jpg)

    - **Video URL:** [Video unido de entrevistas (E01 a E06)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQD1zPzASvqwR4ZZW2CdHGh4AYh8xV6jI-TpcJxBCPg2JQw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vMIw3c)
    - **Timing:** 00:04:49 - 00:09:58
    - **Duración del intervalo indicado:** 5 minutos con 9 segundos
    - **Resumen:** Shadina trabaja en una agroindustria pequeña y gestiona certificaciones y registros ambientales. Los clientes vinculados con exportación solicitan información sobre agua, energía, residuos y manejo de insumos, mientras que la certificación de Buenas Prácticas Agrícolas exige evidencias ordenadas. Actualmente utilizan Excel, cuadernos y fotografías, lo que provoca pérdida de datos, falta de respaldo y conflictos entre versiones. EcoTrack le resultaría útil si permite cargar información desde el celular, generar reportes por mes o lote y mostrar indicadores comprensibles.

  - **Entrevista E03**
    - **Nombres:** Azul
    - **Apellidos:** Delgado Sanchez
    - **Edad:** 23 años
    - **Distrito:** La Victoria
    - **Ocupación / cargo:** Trabajadora de una empresa textil
    - **Empresa / sector:** Empresa textil
    - **Screenshot:**

      ![Entrevista E03](assets/chapter-02/interviews/entrevista-e03.jpg)

    - **Video URL:** [Video unido de entrevistas (E01 a E06)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQD1zPzASvqwR4ZZW2CdHGh4AYh8xV6jI-TpcJxBCPg2JQw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vMIw3c)
    - **Timing:** 00:10:10 - 00:17:41
    - **Duración del intervalo indicado:** 7 minutos con 31 segundos
    - **Resumen:** Azul describió un entorno textil donde se necesita ordenar información sobre energía, agua, residuos textiles, materiales y productos químicos para responder a solicitudes internas, clientes o auditorías. Los registros se manejan mediante archivos y hojas de cálculo, lo que ocasiona duplicidad, versiones diferentes y demora al consolidar la información. Valora una solución sencilla que permita centralizar evidencias, calcular indicadores y generar reportes ambientales por periodo.

- **Segmento 2: Corporaciones y medianas empresas industriales**
  - **Entrevista E04**
    - **Nombres:** Renzo
    - **Apellidos:** Santos
    - **Edad:** 26 años
    - **Distrito:** Pueblo Libre
    - **Ocupación / cargo:** Responsable del seguimiento de operaciones y registros internos
    - **Empresa / sector:** Producción y transformación de bienes industriales
    - **Screenshot:**

      ![Entrevista E04](assets/chapter-02/interviews/entrevista-seg-2.jpg)

    - **Video URL:** [Video unido de entrevistas (E01 a E06)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQD1zPzASvqwR4ZZW2CdHGh4AYh8xV6jI-TpcJxBCPg2JQw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vMIw3c)
    - **Timing:** 00:18:02 - 00:24:24
    - **Duración del intervalo indicado:** 6 minutos con 22 segundos
    - **Resumen:** Renzo explicó que la información ambiental proviene de producción, mantenimiento, administración y otras unidades. Los principales consumos se relacionan con electricidad de planta y oficinas, maquinaria y combustible de transporte. Cada área utiliza hojas de cálculo, documentos o registros con formatos diferentes, lo que dificulta consolidar y comparar resultados. Considera muy importante disponer de dashboards, reportes e historial de cálculos en una sola plataforma para reducir tiempo y mejorar la trazabilidad.

  - **Entrevista E05**
    - **Nombres:** Norvil
    - **Apellidos:** Perez
    - **Edad:** 30 años
    - **Distrito:** Los Olivos
    - **Ocupación / cargo:** Supervisor de operaciones
    - **Empresa / sector:** Procesamiento y envasado de alimentos
    - **Screenshot:**

      ![Entrevista E05](assets/chapter-02/interviews/entrevista-e05.jpg)

    - **Video URL:** [Video unido de entrevistas (E01 a E06)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQD1zPzASvqwR4ZZW2CdHGh4AYh8xV6jI-TpcJxBCPg2JQw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vMIw3c)
    - **Timing:** 00:24:44 - 00:32:38
    - **Duración del intervalo indicado:** 7 minutos con 54 segundos
    - **Resumen:** Norvil supervisa operaciones de procesamiento y envasado de alimentos y controla energía, combustible, gas, materiales y residuos. La información se distribuye entre Excel, correo, WhatsApp y anotaciones, por lo que algunos archivos llegan incompletos o desactualizados. Destaca que la gestión ambiental también permite controlar costos operativos. Espera que EcoTrack facilite comparaciones entre periodos, identifique consumos críticos, genere reportes gerenciales y permita asignar metas de reducción.

  - **Entrevista E06**
    - **Nombres:** Rosa
    - **Apellidos:** Torres
    - **Edad:** 49 años
    - **Distrito:** Comas
    - **Ocupación / cargo:** Gerente de taller automotriz
    - **Empresa / sector:** Taller de pintura automotriz
    - **Screenshot:**

      ![Entrevista E06](assets/chapter-02/interviews/entrevista-e06.jpg)

    - **Video URL:** [Video unido de entrevistas (E01 a E06)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQD1zPzASvqwR4ZZW2CdHGh4AYh8xV6jI-TpcJxBCPg2JQw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vMIw3c)
    - **Timing:** 00:32:53 - 00:41:30
    - **Duración del intervalo indicado:** 8 minutos con 37 segundos
    - **Resumen:** Rosa gestiona un taller que utiliza electricidad, agua, pintura, thinner y solventes, y que genera residuos y vapores durante los trabajos. La información está distribuida entre facturas, compras, Excel y anotaciones manuales. La principal dificultad es comparar consumos y desperdicios entre meses o por vehículo atendido. Considera útil una plataforma sencilla que muestre consumos, residuos, avances y metas de reducción sin aumentar la complejidad operativa del taller.

### 2.2.3. Análisis de entrevistas

El análisis se basa en las seis entrevistas registradas en 2.2.2 (tres por segmento). La siguiente tabla resume los hallazgos comunes y su implicación para EcoTrack; luego se detalla el análisis de cada segmento.

| Hallazgo                                                                                                                                         | Entrevistas   | Implicación para EcoTrack                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------- | --------------------------------------------------------------------------------------------------------------- |
| Registros y evidencias distribuidos entre hojas de cálculo, cuadernos, fotografías u otros archivos.                                             | E01, E02, E03 | Centralizar registros y evidencias, y facilitar la elaboración de reportes.                                     |
| Información de operaciones distribuida entre áreas, archivos, mensajes, facturas o anotaciones, con dificultades de consolidación y comparación. | E04, E05, E06 | Estandarizar datos y facilitar la comparación entre periodos; validar qué desgloses necesita cada organización. |
| Solicitudes de información o evidencias para clientes, certificaciones o auditorías.                                                             | E02, E03      | Mantener evidencias asociadas a los registros y generar reportes trazables.                                     |
| Interés en revisar consumos o establecer metas para apoyar decisiones operativas.                                                                | E05, E06      | Explorar indicadores y seguimiento de metas sin aumentar la carga operativa.                                    |

Estos hallazgos se sintetizan en los perfiles y mapas de la sección 2.3, y se traducen en las User Stories e Impact Mapping de las secciones 3.1 y 3.2.

- **Segmento 1: Empresas exportadoras**

  El análisis de las tres entrevistas del segmento exportador revela los siguientes patrones:

**Características demográficas (objetivas):**

- El 100% de las personas entrevistadas tiene entre 23 y 28 años.
- El 100% reside en Lima Metropolitana: San Martín de Porres, Ate y La Victoria.
- El 33.3% pertenece al sector transporte, el 33.3% a agroindustria y el 33.3% al sector textil.
- El 66.7% desempeña funciones directamente relacionadas con calidad, sostenibilidad o preparación de evidencias ambientales; el 33.3% aporta información desde operaciones de transporte.

**Características de personalidad y necesidades (subjetivas):**

- El 100% reconoce que organizar la información ambiental aporta valor para la empresa.
- El 100% muestra interés en centralizar registros y reducir el trabajo manual.
- El 66.7% enfrenta solicitudes directas de clientes, certificadoras o auditorías; el 33.3% se concentra principalmente en reportes operativos internos.
- El 100% valora una solución sencilla que genere cálculos, indicadores o reportes por periodo.

**Habilidades y tecnología:**

- El 100% utiliza Excel o archivos digitales para registrar o consolidar información.
- El 66.7% complementa los registros digitales con cuadernos, fotografías, recibos u otras evidencias físicas.
- El 100% reporta dificultades relacionadas con versiones distintas, pérdida de datos, dependencia de otras personas o demora en la consolidación.
- El 33.3% solicitó expresamente carga de información desde el celular, mientras que el resto priorizó simplicidad y reportes centralizados.

**Canales de interacción:**

- El 100% depende de intercambio de información entre personas o áreas para completar los registros.
- El 66.7% utiliza reportes o evidencias para comunicarse con actores externos, como clientes, socios comerciales o certificadoras.
- El 100% considera los reportes digitales un canal importante para comunicar resultados ambientales.

**Dispositivos de preferencia:**

- El 33.3% mencionó de forma explícita la necesidad de utilizar el celular para cargar datos y evidencias.
- No se obtuvo evidencia suficiente para asignar porcentajes confiables sobre marcas, sistemas operativos o preferencia entre computadora y smartphone en las otras entrevistas.

**Marcas e influencias:**

- Microsoft Excel es la herramienta mencionada por el 100% del segmento.
- El 33.3% está influido directamente por los requisitos de la certificación de Buenas Prácticas Agrícolas.
- El 66.7% está condicionado por solicitudes de clientes, auditorías o mercados vinculados con exportación.

**Conclusiones del análisis:**

Las empresas exportadoras necesitan centralizar datos de energía, agua, combustible, transporte, residuos, materiales y evidencias. EcoTrack debe priorizar una experiencia sencilla, carga flexible de información, respaldo histórico, cálculos comprensibles y reportes por periodo o lote. La solución también debe reducir los errores derivados de archivos duplicados y facilitar la respuesta ante clientes, certificaciones y auditorías.

- **Segmento 2: Corporaciones y medianas empresas industriales**

  El análisis de las tres entrevistas del segmento industrial revela los siguientes patrones:

  **Características demográficas (objetivas):**
  - El 100% de las personas entrevistadas tiene entre 26 y 49 años.
  - El 100% reside en Lima Metropolitana: Pueblo Libre, Los Olivos y Comas.
  - El 33.3% trabaja en producción industrial, el 33.3% en procesamiento de alimentos y el 33.3% en un taller automotriz.
  - El 100% desempeña funciones relacionadas con operaciones, supervisión, control de registros o gerencia.

  **Características de personalidad y necesidades (subjetivas):**
  - El 100% relaciona la gestión ambiental con eficiencia operativa, control de costos o mejores decisiones.
  - El 100% considera valioso centralizar dashboards, reportes e historial de resultados.
  - El 100% manifiesta frustración por datos dispersos, incompletos o difíciles de comparar.
  - El 100% muestra interés en realizar seguimiento de consumos, residuos, emisiones o metas de reducción.

  **Habilidades y tecnología:**
  - El 100% utiliza Excel, documentos, facturas, correos, mensajes o anotaciones manuales para administrar información.
  - El 66.7% recibe información digital desde diferentes áreas mediante archivos o canales de comunicación; el 33.3% concentra la revisión en gerencia, compras y personal operativo.
  - El 100% tiene dificultades para comparar periodos, áreas, plantas, procesos o trabajos con un criterio uniforme.
  - El 100% valora dashboards, reportes e historial como herramientas para disminuir el tiempo de consolidación.

  **Canales de interacción:**
  - El 100% depende de información generada por más de un actor o área operativa.
  - El 66.7% utiliza correo, archivos compartidos o mensajería para recibir datos; el 33.3% depende principalmente de facturas, compras y coordinación directa.
  - El 100% necesita presentar resultados a gerencia o utilizarlos para decisiones internas.

  **Dispositivos de preferencia:**
  - Las entrevistas confirman el uso de herramientas digitales y archivos, pero no proporcionan evidencia suficiente para determinar porcentajes confiables sobre dispositivos, marcas o sistemas operativos preferidos.
  - Por esta razón, EcoTrack debe mantener un diseño web responsivo y validar posteriormente el uso real desde computadora, tablet y smartphone.

  **Marcas e influencias:**
  - Microsoft Excel es la herramienta común en el 100% de los casos, aunque se combina con documentos, facturas, correo o WhatsApp.
  - El 100% está influido por requisitos de gerencia, eficiencia operativa y control de costos.
  - No se identificaron marcas de software ambiental especializadas utilizadas actualmente por este segmento.

  **Conclusiones del análisis:**

  Las empresas industriales requieren una fuente única de información para comparar sedes, áreas, procesos y periodos. EcoTrack debe estandarizar los registros, validar datos, automatizar cálculos, presentar indicadores gerenciales y mantener historial. También debe permitir metas con responsables y seguimiento, evitando que la adopción de la plataforma incremente la carga operativa de los equipos.

- **Conclusiones generales de las entrevistas**
  - El 100% de las seis personas entrevistadas depende de hojas de cálculo, archivos o registros manuales para gestionar información ambiental u operativa.
  - El 100% identifica dificultades de consolidación, comparación, respaldo o trazabilidad.
  - El 100% considera valioso contar con dashboards, reportes, cálculos o historial dentro de una sola plataforma.
  - Los resultados sustentan las funcionalidades centrales de EcoTrack: registro de fuentes y datos de actividad, cálculo de huella de carbono, dashboard, reportes, evidencias, historial, metas de reducción e importación de información.

## 2.3. Needfinding

A continuación se presentan los User Personas, la User Task Matrix, los User Journey Maps y los Empathy Maps elaborados a partir de las entrevistas de cada segmento objetivo.

### Trazabilidad de los artefactos de Needfinding

La siguiente tabla relaciona cada perfil con las entrevistas que le dieron origen y con las User Stories que atienden sus necesidades.

| Perfil compuesto y artefactos                                                                                           | Base documental                                                                                                                   | Necesidades vinculadas con historias                                                                                      |
| ----------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Responsable de Calidad y Sostenibilidad de empresa exportadora: User Persona, Journey Map y Empathy Map del segmento 1. | E01: reportes de transporte y dependencia de Excel; E02: evidencias y certificaciones; E03: archivos duplicados y consolidación.  | Centralizar registros y evidencias (US-11, US-45); generar y descargar reportes (US-27, US-28, US-29).                    |
| Responsable de Operaciones de empresa industrial: User Persona, Journey Map y Empathy Map del segmento 2.               | E04: datos y formatos de distintas áreas; E05: registros dispersos, comparación y metas; E06: facturas y comparación de consumos. | Registrar y consultar datos (US-13, US-45); comparar periodos (US-20); gestionar metas y revisar progreso (US-21, US-40). |

La frecuencia e importancia de las tareas de la User Task Matrix (sección 2.3.2) se asignaron a partir de la recurrencia de cada actividad en las entrevistas.

### 2.3.1. User Personas

Los User Personas representan a un usuario típico de cada segmento objetivo. Se construyeron como **perfiles compuestos** a partir de las tres entrevistas de cada segmento.

Cada ficha presenta los objetivos, una cita representativa, datos demográficos, antecedentes, motivaciones, frustraciones, habilidades, tecnología, herramientas y canales del perfil.

- **Segmento 1: Responsable de Calidad y Sostenibilidad de una empresa exportadora**

  ![User Persona trazable del Segmento 1](assets/chapter-02/user-persona-empresa-exportadora-trazable.png)

- **Segmento 2: Responsable de Operaciones de una empresa industrial**

  ![User Persona trazable del Segmento 2](assets/chapter-02/user-persona-empresa-industrial-trazable.png)

### 2.3.2. User Task Matrix

La User Task Matrix (Matriz de Tareas del Usuario) mapea las tareas clave que realiza cada tipo de usuario frente a la solución. Se analizan según su frecuencia de ejecución y la importancia estratégica que representan para cumplir las metas descritas en los User Personas.

| Tarea                                                                              | Responsable de sostenibilidad de empresa exportadora (Frecuencia / Importancia) | Responsable de operaciones industriales (Frecuencia / Importancia) | Gerencia o auditoría (Frecuencia / Importancia) |
| :--------------------------------------------------------------------------------- | :-----------------------------------------------------------------------------: | :----------------------------------------------------------------: | :---------------------------------------------: |
| Registrar consumos de energía, combustible, agua, transporte y residuos            |                                   Alta / Alta                                   |                            Alta / Alta                             |                  Baja / Media                   |
| Consolidar información ambiental proveniente de diferentes áreas o archivos        |                                   Alta / Alta                                   |                            Alta / Alta                             |                  Baja / Media                   |
| Calcular la huella de carbono por periodo, alcance o fuente de emisión             |                                  Media / Alta                                   |                            Alta / Alta                             |                   Baja / Alta                   |
| Revisar dashboards con indicadores de consumo, emisiones y tendencias              |                                  Media / Alta                                   |                            Alta / Alta                             |                  Media / Alta                   |
| Comparar resultados entre periodos, sedes, plantas, áreas o procesos               |                                  Media / Media                                  |                            Alta / Alta                             |                  Media / Alta                   |
| Generar reportes ambientales para clientes, certificaciones, auditorías o gerencia |                                   Alta / Alta                                   |                            Media / Alta                            |                   Alta / Alta                   |
| Definir metas de reducción y revisar el avance de las acciones ambientales         |                                  Media / Alta                                   |                            Alta / Alta                             |                  Media / Alta                   |
| Verificar evidencias, historial y trazabilidad de los registros ambientales        |                                   Alta / Alta                                   |                            Media / Alta                            |                   Alta / Alta                   |

- **Hallazgos clave de la matriz:**

- **Responsables de sostenibilidad de empresas exportadoras:** Priorizan el registro frecuente de datos, la organización de evidencias, la generación de reportes y la trazabilidad solicitada por clientes, certificaciones o auditorías.

- **Responsables de operaciones industriales:** Se concentran en centralizar datos provenientes de áreas y procesos, comparar resultados, revisar indicadores y realizar seguimiento de consumos, emisiones y metas de reducción.

- **Gerencia y auditoría:** Su participación es menos frecuente en el registro operativo, pero tiene alta importancia en la revisión de dashboards, reportes, evidencias históricas y resultados que respaldan decisiones o verificaciones.

### 2.3.3. User Journey Mapping

A continuación, se presentan los User Journey Maps de ambos segmentos. Cada mapa mantiene cinco etapas y muestra metas del usuario, proceso y canales, actividades, problemas, evolución de la experiencia e ideas u oportunidades para EcoTrack.

- **Segmento 1: Empresas exportadoras**
  El siguiente Journey Map ilustra el proceso que sigue una responsable de Calidad y Sostenibilidad de una empresa exportadora para recopilar datos ambientales, preparar evidencias para clientes o certificadoras y responder a observaciones de auditoría. El recorrido muestra cómo actualmente depende de hojas de cálculo, cuadernos, recibos y documentos dispersos, lo que genera riesgo de pérdida de información, retrasos y dificultad para demostrar cumplimiento ambiental.

  ![User Journey Mapping Empresa Exportadora](assets/chapter-02/user-journey-map-empresa-exportadora.png)

- **Segmento 2: Corporaciones y medianas empresas industriales**
  El siguiente Journey Map muestra el proceso de un supervisor o responsable operativo de una empresa industrial para reunir información de consumo energético, combustible, materiales y residuos desde diferentes áreas. El recorrido evidencia cómo la información distribuida en archivos, correos, registros manuales o mensajes dificulta comparar periodos, calcular emisiones y presentar reportes confiables para gerencia.

![User Journey Mapping Empresa Industrial](assets/chapter-02/user-journey-map-empresa-industrial.png)

### 2.3.4. Empathy Mapping

Los Empathy Maps sintetizan los hallazgos de las entrevistas mediante siete preguntas: con quién se empatiza, qué necesita hacer el usuario, qué ve, qué dice, qué hace, qué oye y qué piensa y siente. Cada mapa presenta además los principales dolores (pains) y beneficios esperados (gains) de su segmento.

#### Empathy Map 1: Responsable de Calidad y Sostenibilidad (empresa exportadora)

Este mapa representa el perfil compuesto a partir de las entrevistas E01, E02 y E03. Se centra en las evidencias ambientales, la elaboración de reportes, las solicitudes de clientes, las certificaciones y la trazabilidad ante auditorías.

![Empathy Map - Exporting Company](assets/chapter-02/empathy-map-empresa-exportadora.png)

#### Empathy Map 2: Responsable de Operaciones (corporación o mediana empresa industrial)

Este mapa representa el perfil compuesto a partir de las entrevistas E04, E05 y E06. Se centra en la consolidación de datos operativos, el seguimiento de consumos, los reportes para gerencia y las metas de reducción.

![Empathy Map - Industrial Company](assets/chapter-02/empathy-map-empresa-industrial.png)

## 2.4. Big Picture Event Storming

El Big Picture Event Storming permitió explorar a alto nivel el dominio de gestión ambiental empresarial de EcoTrack. A partir de los hallazgos de las entrevistas, el equipo ordenó cronológicamente los hechos relevantes que ocurren en una organización, desde su registro y la configuración de sus sedes hasta la generación de reportes ambientales y su revisión por parte de un auditor externo.

Siguiendo el alcance de este nivel de Event Storming, el diagrama contiene únicamente tres tipos de elementos:

- **Domain Events (naranja):** hechos de negocio relevantes, expresados en tiempo pasado.
- **Actors (amarillo):** personas que provocan o participan en cada evento.
- **External Systems (rosado):** sistemas fuera de EcoTrack que intervienen en el flujo.

Los comandos, las políticas, los agregados y los read models no se incluyen aquí. Se modelan en el Design-Level Event Storming de la sección 4.6.1.

**Figure: EcoTrack — Big Picture Event Storming**

![EcoTrack Big Picture Event Storming](assets/chapter-02/big-picture-event-storming.png)

### Domain Events (Eventos de Dominio)

Los eventos se listan en el orden en que ocurren dentro de la línea de tiempo del negocio:

| #   | Domain Event                        | Evento de dominio                  | Actor                                 | Sistema externo          |
| --- | ----------------------------------- | ---------------------------------- | ------------------------------------- | ------------------------ |
| 1   | Organization Registered             | Organización registrada            | Organization Administrator            | —                        |
| 2   | Facility Registered                 | Sede o planta registrada           | Organization Administrator            | —                        |
| 3   | User Invited                        | Usuario invitado                   | Organization Administrator            | Email Service            |
| 4   | Emission Source Registered          | Fuente de emisión registrada       | Environmental Analyst                 | —                        |
| 5   | Activity Data Recorded              | Dato de actividad registrado       | Operations Supervisor                 | —                        |
| 6   | Environmental Evidence Uploaded     | Evidencia ambiental cargada        | Operations Supervisor                 | —                        |
| 7   | CSV Data Imported                   | Datos CSV importados               | Environmental Analyst                 | Spreadsheet / CSV File   |
| 8   | External System Data Received       | Datos de sistema externo recibidos | —                                     | Enterprise System (ERP)  |
| 9   | Emission Factor Selected            | Factor de emisión seleccionado     | Environmental Analyst                 | Emission Factor Database |
| 10  | Carbon Footprint Calculated         | Huella de carbono calculada        | Environmental Analyst                 | —                        |
| 11  | Reduction Goal Created              | Meta de reducción creada           | Sustainability Lead                   | —                        |
| 12  | Reduction Plan Created              | Plan de reducción creado           | Sustainability Lead                   | —                        |
| 13  | Environmental Initiative Registered | Iniciativa ambiental registrada    | Sustainability Lead                   | —                        |
| 14  | Reduction Progress Reviewed         | Avance de reducción revisado       | Management                            | —                        |
| 15  | Environmental Report Generated      | Reporte ambiental generado         | Sustainability Lead                   | —                        |
| 16  | Audit Evidence Reviewed             | Evidencia de auditoría revisada    | External Auditor / Certification Body | —                        |

### Actors (Actores)

- **Organization Administrator (Administrador de la organización):** registra la empresa, configura sus sedes e invita a los usuarios que participarán en la gestión ambiental.
- **Environmental Analyst (Analista ambiental):** registra las fuentes de emisión, importa datos desde hojas de cálculo, selecciona los factores de emisión y obtiene la huella de carbono.
- **Operations Supervisor (Supervisor de operaciones):** registra los consumos de energía, combustible, transporte y materiales de las operaciones y adjunta las evidencias que los respaldan.
- **Sustainability Lead (Responsable de sostenibilidad):** define metas de reducción, planes e iniciativas, y genera los reportes ambientales para clientes, certificaciones o auditorías.
- **Management (Gerencia):** revisa el avance de las metas de reducción y toma decisiones a partir de los resultados.
- **External Auditor / Certification Body (Auditor externo / Certificadora):** revisa los reportes y evidencias para verificar la consistencia y trazabilidad de la información ambiental.

### External Systems (Sistemas Externos)

- **Spreadsheet / CSV File:** hojas de cálculo en las que las organizaciones mantienen hoy sus registros ambientales y que se importan a EcoTrack.
- **Enterprise System (ERP):** sistema empresarial desde el cual se pueden recibir consumos y datos operativos.
- **Emission Factor Database:** fuente de factores de emisión de referencia utilizados para convertir los datos de actividad en emisiones de CO₂e.
- **Email Service:** servicio de correo utilizado para enviar las invitaciones a los usuarios de la organización.

## 2.5. Ubiquitous Language

El Ubiquitous Language establece un vocabulario común para que el equipo Horizon, los usuarios y los stakeholders utilicen los mismos conceptos durante el análisis, diseño y desarrollo de EcoTrack. Los términos se presentan en inglés, con su equivalente en español y una definición contextualizada al dominio de gestión ambiental empresarial.

Los términos se ordenan empezando por los Bounded Contexts core del negocio (Carbon Footprint Calculation, Emissions Management y Goals & Reduction Plans), seguidos de los de soporte. Identity & Access Management es un contexto genérico, por lo que se ubica al final. Se excluyen los términos puramente técnicos, como inicio de sesión, credenciales, API o errores de validación, porque no forman parte del lenguaje del negocio.

- **Carbon Footprint Calculation (Core)**

| Term (English)                   | Term (Spanish)                        | Definition (in Spanish)                                                                                      |
| -------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Carbon Footprint                 | Huella de carbono                     | Total de emisiones de gases de efecto invernadero de una organización durante un periodo, expresado en CO₂e. |
| Carbon Dioxide Equivalent (CO₂e) | Dióxido de carbono equivalente (CO₂e) | Unidad común que expresa el efecto climático de diferentes gases de efecto invernadero.                      |
| Emission Factor                  | Factor de emisión                     | Coeficiente que convierte un dato de actividad en una cantidad estimada de emisiones.                        |
| Footprint Calculation            | Cálculo de huella                     | Aplicación de factores de emisión a los datos de actividad de un periodo para obtener la huella.             |
| Emissions History                | Historial de emisiones                | Registro cronológico de los cálculos realizados y sus resultados.                                            |
| Emission Factor Selected         | Factor de emisión seleccionado        | Evento que indica que se eligió el factor aplicable a un dato de actividad.                                  |
| Carbon Footprint Calculated      | Huella de carbono calculada           | Evento que confirma la obtención de resultados de emisiones por alcance, fuente, sede y periodo.             |

- **Emissions Management (Core)**

| Term (English)                  | Term (Spanish)               | Definition (in Spanish)                                                                                |
| ------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------ |
| Emission Source                 | Fuente de emisión            | Actividad, equipo, proceso o recurso que genera emisiones de gases de efecto invernadero.              |
| Activity Data                   | Dato de actividad            | Medida operativa utilizada en un cálculo, como kWh, litros de combustible, kilómetros o toneladas.     |
| Scope 1                         | Alcance 1                    | Emisiones directas provenientes de fuentes propiedad de la empresa o controladas por ella.             |
| Scope 2                         | Alcance 2                    | Emisiones indirectas asociadas con la electricidad o energía adquirida por la empresa.                 |
| Scope 3                         | Alcance 3                    | Otras emisiones indirectas generadas a lo largo de la cadena de valor de la organización.              |
| Reporting Period                | Periodo de reporte           | Intervalo de tiempo utilizado para registrar, calcular, comparar y reportar emisiones.                 |
| Environmental Evidence          | Evidencia ambiental          | Archivo, recibo, fotografía o documento que respalda un dato de actividad registrado.                  |
| Emission Source Registered      | Fuente de emisión registrada | Evento que indica que una fuente de emisión fue asociada a una sede y a un alcance.                    |
| Activity Data Recorded          | Dato de actividad registrado | Evento que indica que un consumo o actividad fue almacenado para un periodo y una fuente determinados. |
| Environmental Evidence Uploaded | Evidencia ambiental cargada  | Evento que indica que se adjuntó un respaldo a un dato de actividad.                                   |

- **Goals & Reduction Plans (Core)**

| Term (English)                      | Term (Spanish)                  | Definition (in Spanish)                                                                      |
| ----------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------- |
| Reduction Goal                      | Meta de reducción               | Resultado medible definido para disminuir emisiones dentro de un plazo.                      |
| Baseline                            | Línea base                      | Valor de emisiones de un periodo de referencia contra el cual se mide el avance de una meta. |
| Reduction Plan                      | Plan de reducción               | Conjunto organizado de acciones, responsables y fechas para alcanzar una meta.               |
| Environmental Initiative            | Iniciativa ambiental            | Acción específica ejecutada para mejorar el desempeño ambiental de la organización.          |
| Progress                            | Avance                          | Nivel de cumplimiento alcanzado respecto de una meta.                                        |
| Reduction Goal Created              | Meta de reducción creada        | Evento que confirma que una meta fue registrada con su línea base, valor objetivo y fecha.   |
| Reduction Plan Created              | Plan de reducción creado        | Evento que confirma que se asoció un plan de acción a una meta.                              |
| Environmental Initiative Registered | Iniciativa ambiental registrada | Evento que indica que se agregó una iniciativa a un plan de reducción.                       |
| Reduction Progress Reviewed         | Avance de reducción revisado    | Evento que indica que se evaluaron los resultados e iniciativas asociados a una meta.        |

- **Organization Management (Supporting)**

| Term (English)          | Term (Spanish)          | Definition (in Spanish)                                                                             |
| ----------------------- | ----------------------- | --------------------------------------------------------------------------------------------------- |
| Organization            | Organización            | Empresa registrada en EcoTrack que centraliza su información ambiental, usuarios, sedes y reportes. |
| Facility                | Sede o planta           | Ubicación física donde se realizan operaciones y se registran consumos, fuentes y emisiones.        |
| Business Unit           | Unidad de negocio       | División organizacional que agrupa áreas, procesos u operaciones dentro de una empresa.             |
| Organization Registered | Organización registrada | Evento que confirma la creación de una organización dentro de EcoTrack.                             |
| Facility Registered     | Sede registrada         | Evento que confirma que una sede o planta fue asociada a una organización.                          |

- **Analytics & Reports (Supporting)**

| Term (English)                 | Term (Spanish)                  | Definition (in Spanish)                                                                       |
| ------------------------------ | ------------------------------- | --------------------------------------------------------------------------------------------- |
| Environmental Indicator        | Indicador ambiental             | Métrica empleada para evaluar el desempeño ambiental de una organización.                     |
| Period Comparison              | Comparación de periodos         | Contraste de las emisiones de dos periodos para identificar aumentos o reducciones.           |
| Environmental Report           | Reporte ambiental               | Documento que consolida resultados, indicadores, periodos y evidencias ambientales.           |
| Audit Evidence                 | Evidencia de auditoría          | Registro verificable que sustenta un dato, cálculo o resultado ante una revisión externa.     |
| Environmental Report Generated | Reporte ambiental generado      | Evento que confirma que el reporte fue creado y está disponible para consulta o descarga.     |
| Audit Evidence Reviewed        | Evidencia de auditoría revisada | Evento que indica que un auditor externo revisó los reportes y evidencias de la organización. |

- **Data Integration (Supporting)**

| Term (English)                | Term (Spanish)                     | Definition (in Spanish)                                                                 |
| ----------------------------- | ---------------------------------- | --------------------------------------------------------------------------------------- |
| CSV Import                    | Importación CSV                    | Carga masiva de datos de actividad mediante un archivo con estructura definida.         |
| Import Template               | Plantilla de importación           | Archivo de ejemplo que indica las columnas y formatos que debe tener una importación.   |
| Rejected Row                  | Registro rechazado                 | Fila de una importación que no se incorpora por estar incompleta o ser inconsistente.   |
| External System               | Sistema externo                    | Aplicación, ERP u otra fuente que intercambia información con EcoTrack.                 |
| CSV Data Imported             | Datos CSV importados               | Evento que confirma que las filas válidas de un archivo fueron incorporadas.            |
| External System Data Received | Datos de sistema externo recibidos | Evento que indica que EcoTrack recibió información desde un sistema externo autorizado. |

- **Plans & Subscriptions**

| Term (English)  | Term (Spanish) | Definition (in Spanish)                                                                      |
| --------------- | -------------- | -------------------------------------------------------------------------------------------- |
| Subscription    | Suscripción    | Relación activa entre una organización y el plan de servicio contratado en EcoTrack.         |
| Basic Plan      | Plan Básico    | Plan inicial con funcionalidades esenciales para registrar emisiones y consultar resultados. |
| Pro Plan        | Plan Pro       | Plan con capacidades ampliadas de analítica, reportes, metas e importación de datos.         |
| Enterprise Plan | Plan Empresa   | Plan orientado a organizaciones con múltiples sedes, integraciones y necesidades avanzadas.  |

- **Identity & Access Management (Generic)**

| Term (English)             | Term (Spanish)                | Definition (in Spanish)                                                                               |
| -------------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------- |
| User                       | Usuario                       | Persona que interactúa con EcoTrack de acuerdo con los permisos asignados dentro de una organización. |
| Organization Administrator | Administrador de organización | Usuario responsable de configurar la empresa, invitar integrantes y asignar roles.                    |
| Role                       | Rol                           | Conjunto de responsabilidades que determina qué puede hacer un usuario dentro de la organización.     |
| Invitation                 | Invitación                    | Solicitud enviada a una persona para que se una a una organización en EcoTrack.                       |
| User Invited               | Usuario invitado              | Evento que indica que una persona fue invitada a formar parte de una organización.                    |

### Precisiones entre términos

- **Dato de actividad vs. emisión:** el dato de actividad es una cantidad y una unidad (por ejemplo, kWh o litros); la emisión es el resultado de aplicarle un factor de emisión compatible.
- **Huella de carbono:** es el total de emisiones estimadas de una organización para un periodo, expresado en CO₂e. Un alcance sin datos registrados no equivale a cero emisiones.
- **Meta, plan e iniciativa:** la meta define cuánto se quiere reducir y para cuándo; el plan y sus iniciativas describen cómo se intentará lograrlo.

---

# Capítulo III: Requirements Specification

## 3.1. User Stories

En esta sección se presentan las User Stories y Technical Stories identificadas para EcoTrack a partir de las necesidades de los segmentos objetivo y del alcance funcional definido para la solución. Cada User Story describe una necesidad desde la perspectiva de un actor e incluye criterios de aceptación redactados mediante la estructura Given-When-Then. Los criterios refinados para US-17, US-21, US-27, US-34 y US-41 son una propuesta verificable que debe contrastarse con el equipo y con la implementación; no implican que las funciones ya estén construidas.

| Epic / Story ID | Título                                                 | Descripción                                                                                                                                                                                                                            | Criterios de Aceptación                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Relacionado con (Epic ID) |
| --------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| US-01           | Conocer EcoTrack                                       | Como visitante, quiero conocer qué es EcoTrack y cuál es su propósito, para entender cómo puede ayudar a mi empresa con la gestión ambiental.                                                                                          | **Escenario 1:** Given que el visitante accede a la información principal de EcoTrack, When consulta la descripción del producto, Then se presenta a EcoTrack como una plataforma web B2B orientada a centralizar la gestión de emisiones y huella de carbono empresarial y se describe la problemática que busca atender.<br><br>**Escenario 2:** Given que el visitante revisa la propuesta de EcoTrack, When consulta sus capacidades principales, Then se presentan como mínimo la gestión de emisiones, el cálculo de huella de carbono, las metas y planes de reducción y la analítica y generación de reportes.                                                | EP-01                     |
| US-02           | Conocer los beneficios de EcoTrack                     | Como visitante, quiero conocer los principales beneficios de EcoTrack, para evaluar si la solución puede ser útil para mi empresa.                                                                                                     | **Escenario 1:** Given que el visitante consulta los beneficios de EcoTrack, When revisa la información del producto, Then se presentan beneficios relacionados con la centralización de información ambiental, reducción del trabajo manual y consulta y análisis de resultados.<br><br>**Escenario 2:** Given que el visitante revisa la sección de beneficios, When consulta la información disponible, Then se presentan beneficios vinculados con gestión de emisiones, trazabilidad de información ambiental y generación de reportes.                                                                                                                          | EP-01                     |
| US-03           | Conocer las funcionalidades principales                | Como visitante, quiero conocer las principales funcionalidades de EcoTrack, para saber qué herramientas ofrece la plataforma.                                                                                                          | **Escenario 1:** Given que el visitante consulta las funcionalidades de EcoTrack, When revisa las capacidades del producto, Then se presentan funcionalidades relacionadas con gestión organizacional, gestión de emisiones, cálculo de huella de carbono, metas y planes de reducción y analítica y reportes.<br><br>**Escenario 2:** Given que una funcionalidad es presentada en el Landing Page, When el visitante consulta su información, Then se muestra su nombre y una descripción de su propósito dentro de EcoTrack.                                                                                                                                       | EP-01                     |
| US-04           | Conocer los planes disponibles                         | Como visitante, quiero conocer los planes ofrecidos por EcoTrack, para identificar cuál se adapta mejor a las necesidades de mi empresa.                                                                                               | **Escenario 1:** Given que existen planes comerciales definidos para EcoTrack, When el visitante consulta los planes disponibles, Then se presentan el nombre, precio, capacidades incluidas y límites principales de cada plan.<br><br>**Escenario 2:** Given que existen dos o más planes disponibles, When el visitante revisa sus características, Then se muestran las diferencias de capacidades y límites entre las alternativas disponibles.                                                                                                                                                                                                                  | EP-01                     |
| US-05           | Contactar al equipo de EcoTrack                        | Como visitante, quiero enviar una consulta al equipo de EcoTrack, para solicitar más información sobre el producto.                                                                                                                    | **Escenario 1:** Given que el visitante proporciona los datos obligatorios con valores válidos, When envía su consulta, Then la solicitud es aceptada y se informa que fue recibida correctamente.<br><br>**Escenario 2:** Given que uno o más datos obligatorios son inválidos o están incompletos, When el visitante intenta enviar la consulta, Then la solicitud no es aceptada y se identifican los datos que requieren corrección.                                                                                                                                                                                                                              | EP-01                     |
| US-06           | Registrar una empresa                                  | Como representante de una empresa, quiero registrar mi organización en EcoTrack, para comenzar a gestionar su información ambiental.                                                                                                   | **Escenario 1:** Given que el usuario posee una cuenta válida y su organización todavía no se encuentra registrada, When proporciona los datos obligatorios de la organización con valores válidos, Then la organización queda registrada y asociada a su cuenta.<br><br>**Escenario 2:** Given que existen datos obligatorios incompletos o inválidos, When el usuario intenta registrar la organización, Then el registro no se completa y se informa que la información debe ser corregida.                                                                                                                                                                        | EP-02                     |
| US-07           | Iniciar sesión                                         | Como usuario registrado, quiero iniciar sesión en EcoTrack, para acceder a la información y funcionalidades correspondientes a mi organización.                                                                                        | **Escenario 1:** Given que el usuario posee una cuenta registrada y credenciales válidas, When solicita autenticarse en EcoTrack, Then se establece una sesión válida asociada a su cuenta y organización.<br><br>**Escenario 2:** Given que las credenciales proporcionadas no son válidas, When el usuario intenta autenticarse, Then no se establece una sesión y el acceso es rechazado.                                                                                                                                                                                                                                                                          | EP-02                     |
| US-08           | Recuperar contraseña                                   | Como usuario registrado, quiero recuperar el acceso a mi cuenta si olvido mi contraseña, para poder continuar utilizando EcoTrack.                                                                                                     | **Escenario 1:** Given que el correo proporcionado corresponde a una cuenta registrada, When el usuario solicita recuperar su contraseña, Then EcoTrack genera la solicitud de recuperación y solicita el envío de un correo mediante el servicio de correo configurado.<br><br>**Escenario 2:** Given que el correo proporcionado no corresponde a una cuenta registrada, When se solicita la recuperación de acceso, Then el proceso no genera una recuperación válida y se informa que la solicitud no puede continuar.                                                                                                                                            | EP-02                     |
| US-09           | Consultar perfil de la empresa                         | Como usuario de EcoTrack, quiero consultar los datos de mi organización, para verificar la información empresarial registrada.                                                                                                         | **Escenario 1:** Given que el usuario pertenece a una organización registrada, When consulta el perfil de su organización, Then obtiene la información registrada correspondiente a dicha organización.<br><br>**Escenario 2:** Given que los datos de la organización han sido actualizados previamente, When el usuario consulta nuevamente su perfil, Then se presenta la información vigente registrada para la organización.                                                                                                                                                                                                                                     | EP-02                     |
| US-10           | Actualizar datos de la empresa                         | Como usuario autorizado, quiero actualizar los datos de mi organización, para mantener su información empresarial vigente.                                                                                                             | **Escenario 1:** Given que el usuario posee permisos para modificar la información de su organización, When registra cambios utilizando datos válidos, Then la información de la organización queda actualizada.<br><br>**Escenario 2:** Given que uno o más datos obligatorios son inválidos o están incompletos, When el usuario intenta guardar los cambios, Then la actualización no se realiza y se mantiene la información registrada anteriormente.                                                                                                                                                                                                            | EP-02                     |
| US-11           | Registrar una fuente de emisión                        | Como analista ambiental, quiero registrar una fuente de emisión, para identificar las actividades, procesos o recursos que generan emisiones dentro de la organización.                                                                | **Escenario 1:** Given que el analista dispone de la información requerida de una fuente de emisión, When registra sus datos con valores válidos, Then la fuente queda almacenada y asociada a la organización correspondiente.<br><br>**Escenario 2:** Given que uno o más datos obligatorios están incompletos o son inválidos, When el analista intenta registrar la fuente, Then el registro no se completa y se informa que la información debe ser corregida.                                                                                                                                                                                                   | EP-03                     |
| US-12           | Clasificar una fuente de emisión por alcance           | Como analista ambiental, quiero clasificar una fuente de emisión como Alcance 1, 2 o 3, para organizar correctamente la información ambiental de la organización.                                                                      | **Escenario 1:** Given que existe una fuente de emisión registrada, When el analista asigna un alcance válido, Then la fuente queda asociada al Alcance 1, 2 o 3 seleccionado.<br><br>**Escenario 2:** Given que una fuente requiere una clasificación de alcance, When el analista intenta completar su registro sin seleccionar un alcance válido, Then el registro no se completa y se informa que la clasificación es obligatoria.                                                                                                                                                                                                                                | EP-03                     |
| US-13           | Consultar registros de emisiones                       | Como responsable de sostenibilidad, quiero consultar los registros ambientales de emisiones de mi organización, para revisar la información utilizada en la gestión y cálculo de la huella de carbono.                                 | **Escenario 1:** Given que existen fuentes y datos de actividad registrados, When el usuario consulta los registros de emisiones, Then obtiene la información correspondiente a su organización.<br><br>**Escenario 2:** Given que la organización todavía no posee registros de emisiones, When el usuario realiza la consulta, Then se informa que no existen registros disponibles.                                                                                                                                                                                                                                                                                | EP-03                     |
| US-14           | Editar un registro de emisión                          | Como analista ambiental, quiero modificar un registro de emisión, para corregir información ambiental incorrecta o desactualizada.                                                                                                     | **Escenario 1:** Given que existe un registro de emisión asociado a la organización, When el analista modifica sus datos utilizando valores válidos, Then la información queda actualizada.<br><br>**Escenario 2:** Given que uno o más valores modificados son inválidos, When el analista intenta guardar los cambios, Then la actualización no se realiza y se mantiene la información registrada anteriormente.                                                                                                                                                                                                                                                   | EP-03                     |
| US-15           | Eliminar un registro de emisión                        | Como analista ambiental, quiero eliminar un registro de emisión incorrecto, para evitar que información no válida sea considerada en los procesos ambientales de la organización.                                                      | **Escenario 1:** Given que existe un registro de emisión y el usuario posee permisos para eliminarlo, When confirma la eliminación, Then el registro deja de formar parte de los registros activos de la organización.<br><br>**Escenario 2:** Given que el usuario inicia la eliminación de un registro, When cancela la operación, Then el registro permanece disponible sin modificaciones.                                                                                                                                                                                                                                                                        | EP-03                     |
| US-16           | Visualizar el total de emisiones calculadas            | Como responsable de sostenibilidad, quiero visualizar el total de emisiones calculadas de mi organización, para conocer su huella de carbono dentro de un periodo determinado.                                                         | **Escenario 1:** Given que existen cálculos de emisiones para el periodo consultado, When el usuario accede al resumen ambiental, Then se presenta el total de emisiones correspondiente expresado en CO₂e.<br><br>**Escenario 2:** Given que no existen cálculos disponibles para el periodo consultado, When el usuario accede al resumen ambiental, Then se informa que no existen resultados disponibles para dicho periodo.                                                                                                                                                                                                                                      | EP-06                     |
| US-17           | Visualizar emisiones calculadas por alcance            | Como responsable de sostenibilidad, quiero visualizar las emisiones calculadas por Alcance 1, 2 y 3, para conocer la contribución de cada alcance a la huella de carbono de la organización.                                           | **Escenario 1:** Given que existen resultados de cálculo clasificados por alcance para el periodo consultado, When el usuario consulta la distribución de emisiones, Then se presentan los resultados disponibles de Alcance 1, 2 y 3 en CO₂e para el periodo seleccionado.<br><br>**Escenario 2:** Given que un alcance no posee resultados para el periodo consultado, When se muestra la distribución, Then se identifica que no hay datos calculados para ese alcance, sin presentarlo como cero emisiones.                                                                                                                                                       | EP-06                     |
| US-18           | Buscar registros de emisión                            | Como usuario de EcoTrack, quiero buscar registros de emisión, para localizar información ambiental específica dentro de mi organización.                                                                                               | **Escenario 1:** Given que existen registros que coinciden con el criterio de búsqueda, When el usuario realiza la búsqueda, Then obtiene únicamente los registros coincidentes pertenecientes a su organización.<br><br>**Escenario 2:** Given que ningún registro coincide con el criterio ingresado, When el usuario realiza la búsqueda, Then se informa que no existen resultados relacionados.                                                                                                                                                                                                                                                                  | EP-03                     |
| US-19           | Filtrar registros de emisiones por alcance             | Como responsable de sostenibilidad, quiero filtrar los registros de emisiones según su alcance, para consultar por separado la información correspondiente a Alcance 1, 2 o 3.                                                         | **Escenario 1:** Given que existen registros asociados a diferentes alcances, When el usuario selecciona un alcance válido, Then obtiene únicamente los registros correspondientes al alcance seleccionado.<br><br>**Escenario 2:** Given que existe un filtro por alcance aplicado, When el usuario retira el filtro, Then vuelve a obtener el conjunto completo de registros disponibles.                                                                                                                                                                                                                                                                           | EP-03                     |
| US-20           | Comparar emisiones entre periodos                      | Como responsable de sostenibilidad, quiero comparar los resultados de emisiones entre diferentes periodos, para analizar la variación del desempeño ambiental de la organización.                                                      | **Escenario 1:** Given que existen resultados de huella de carbono para dos periodos diferentes, When el usuario selecciona ambos periodos para realizar una comparación, Then EcoTrack presenta los resultados de cada periodo y su variación correspondiente.<br><br>**Escenario 2:** Given que uno de los periodos seleccionados no posee resultados calculados, When el usuario intenta realizar la comparación, Then se informa que no existen datos suficientes para completar la comparación.                                                                                                                                                                  | EP-06                     |
| US-21           | Registrar una meta ambiental                           | Como responsable de sostenibilidad, quiero registrar una meta de reducción de emisiones, para establecer un objetivo ambiental medible para la organización.                                                                           | **Escenario 1:** Given que existen resultados ambientales para la organización, When el usuario registra una meta con nombre, indicador, unidad, línea base, valor objetivo y fecha objetivo válidos, Then la meta queda almacenada con esos datos como objetivo activo de la organización.<br><br>**Escenario 2:** Given que falta alguno de esos datos o su valor es inválido, When el usuario intenta registrar la meta, Then la meta no se crea y se identifican los datos que requieren corrección.                                                                                                                                                              | EP-05                     |
| US-22           | Consultar metas ambientales                            | Como responsable de sostenibilidad, quiero consultar las metas ambientales de la organización, para revisar los objetivos de reducción establecidos y su estado.                                                                       | **Escenario 1:** Given que existen metas registradas, When el usuario consulta el módulo de metas, Then obtiene las metas correspondientes a su organización junto con su estado, valor objetivo y fecha objetivo.<br><br>**Escenario 2:** Given que la organización no posee metas registradas, When el usuario realiza la consulta, Then se informa que todavía no existen objetivos ambientales definidos.                                                                                                                                                                                                                                                         | EP-05                     |
| US-23           | Editar una meta ambiental                              | Como responsable de sostenibilidad, quiero actualizar una meta ambiental, para mantener sus objetivos de reducción de acuerdo con las necesidades de la organización.                                                                  | **Escenario 1:** Given que existe una meta registrada, When el usuario modifica sus datos utilizando valores válidos, Then los cambios quedan almacenados en la meta correspondiente.<br><br>**Escenario 2:** Given que los nuevos datos contienen valores inválidos o incompletos, When el usuario intenta guardar la actualización, Then los cambios no se aplican y se conserva la información previamente registrada.                                                                                                                                                                                                                                             | EP-05                     |
| US-24           | Actualizar estado de una meta                          | Como responsable de sostenibilidad, quiero actualizar el estado de una meta ambiental, para reflejar su situación dentro del proceso de reducción de emisiones.                                                                        | **Escenario 1:** Given que existe una meta activa, When el usuario actualiza su estado utilizando una opción válida, Then la meta queda registrada con el nuevo estado.<br><br>**Escenario 2:** Given que el usuario intenta asignar un estado no permitido, When solicita guardar el cambio, Then el estado de la meta no se modifica.                                                                                                                                                                                                                                                                                                                               | EP-05                     |
| US-25           | Eliminar una meta                                      | Como responsable de sostenibilidad, quiero eliminar una meta ambiental que ya no deba mantenerse activa, para conservar actualizada la planificación ambiental de la organización.                                                     | **Escenario 1:** Given que existe una meta registrada y el usuario confirma su eliminación, When se procesa la solicitud, Then la meta deja de formar parte de las metas activas de la organización.<br><br>**Escenario 2:** Given que el usuario inicia la eliminación de una meta, When cancela la operación, Then la meta permanece registrada sin modificaciones.                                                                                                                                                                                                                                                                                                 | EP-05                     |
| US-26           | Consultar resumen ambiental                            | Como responsable de sostenibilidad, quiero consultar un resumen de la información ambiental de la organización, para revisar los principales indicadores en un solo lugar.                                                             | **Escenario 1:** Given que existen resultados ambientales disponibles, When el usuario accede al resumen ambiental, Then se presentan como mínimo el total de emisiones calculadas, la distribución por alcance y las metas ambientales registradas.<br><br>**Escenario 2:** Given que todavía no existen resultados suficientes para uno o más indicadores, When el usuario consulta el resumen, Then se muestran únicamente los datos disponibles y se identifica la información que aún no posee resultados.                                                                                                                                                       | EP-06                     |
| US-27           | Generar reporte ambiental consolidado                  | Como responsable de sostenibilidad, quiero generar un reporte ambiental consolidado, para reunir los principales resultados de emisiones y objetivos ambientales de la organización.                                                   | **Escenario 1:** Given que existen resultados de emisiones calculados para un periodo de la organización, When el usuario solicita el reporte consolidado, Then el reporte identifica la organización y el periodo e incluye los resultados de emisiones y las metas ambientales disponibles para ese periodo.<br><br>**Escenario 2:** Given que no existen resultados de emisiones para el periodo solicitado, When el usuario solicita el reporte, Then no se genera y se informa que faltan resultados para ese periodo.                                                                                                                                           | EP-06                     |
| US-28           | Descargar reporte ambiental                            | Como responsable de sostenibilidad, quiero descargar un reporte ambiental generado, para conservarlo o compartirlo fuera de EcoTrack.                                                                                                  | **Escenario 1:** Given que existe un reporte generado disponible, When el usuario solicita descargarlo, Then obtiene el archivo correspondiente en un formato exportable soportado por EcoTrack.<br><br>**Escenario 2:** Given que el reporte solicitado no se encuentra disponible, When el usuario intenta descargarlo, Then la descarga no se realiza y se informa que el documento no está disponible.                                                                                                                                                                                                                                                            | EP-06                     |
| US-29           | Generar reporte por periodo                            | Como responsable de sostenibilidad, quiero generar un reporte ambiental para un periodo específico, para analizar los resultados correspondientes únicamente a dicho intervalo.                                                        | **Escenario 1:** Given que existen resultados ambientales para el periodo seleccionado, When el usuario solicita generar el reporte, Then EcoTrack genera un documento que contiene únicamente la información correspondiente a ese periodo.<br><br>**Escenario 2:** Given que el periodo seleccionado no posee información ambiental suficiente, When el usuario solicita generar el reporte, Then el documento no se genera y se informa que no existen datos suficientes para dicho periodo.                                                                                                                                                                       | EP-06                     |
| US-30           | Consultar reportes anteriores                          | Como responsable de sostenibilidad, quiero consultar los reportes ambientales generados anteriormente, para revisar documentos correspondientes a diferentes periodos.                                                                 | **Escenario 1:** Given que existen reportes generados previamente, When el usuario consulta el historial de reportes, Then obtiene los documentos disponibles correspondientes a su organización.<br><br>**Escenario 2:** Given que existen reportes de diferentes periodos, When el usuario aplica un filtro por periodo, Then obtiene únicamente los reportes correspondientes al periodo seleccionado.<br><br>**Escenario 3:** Given que no existen reportes que coincidan con los criterios consultados, When el usuario realiza la búsqueda, Then se informa que no existen documentos disponibles.                                                              | EP-06                     |
| US-31           | Invitar usuario a la organización                      | Como administrador, quiero invitar a un usuario a mi organización, para permitirle acceder a EcoTrack y colaborar en la gestión ambiental.                                                                                             | **Escenario 1:** Given que el administrador pertenece a una organización registrada y proporciona los datos requeridos de un nuevo usuario, When envía una invitación utilizando información válida, Then la invitación queda asociada a la organización y EcoTrack solicita el envío correspondiente mediante el servicio de correo configurado.<br><br>**Escenario 2:** Given que los datos proporcionados para la invitación son inválidos o corresponden a un usuario que no puede ser invitado nuevamente, When el administrador intenta enviar la invitación, Then la solicitud no se completa y se informa que la información debe ser revisada.               | EP-02                     |
| US-32           | Gestionar sedes                                        | Como administrador, quiero registrar y consultar las sedes de mi organización, para organizar la información ambiental según las ubicaciones donde se desarrollan sus operaciones.                                                     | **Escenario 1:** Given que el administrador proporciona información válida de una nueva sede, When solicita registrarla, Then la sede queda almacenada y asociada a su organización.<br><br>**Escenario 2:** Given que existen sedes registradas para la organización, When el administrador consulta sus sedes, Then obtiene únicamente las sedes asociadas a dicha organización.<br><br>**Escenario 3:** Given que los datos obligatorios de una nueva sede son inválidos o están incompletos, When el administrador intenta registrarla, Then la sede no se crea y se informa que la información debe ser corregida.                                               | EP-02                     |
| US-33           | Gestionar roles y permisos                             | Como administrador, quiero asignar roles a los usuarios de mi organización, para controlar las acciones que pueden realizar dentro de EcoTrack.                                                                                        | **Escenario 1:** Given que existe un usuario asociado a la organización, When el administrador le asigna un rol válido, Then el usuario queda asociado a los permisos correspondientes a dicho rol.<br><br>**Escenario 2:** Given que un usuario posee un rol asignado, When el administrador cambia su rol por otro válido, Then los permisos del usuario se actualizan de acuerdo con el nuevo rol.<br><br>**Escenario 3:** Given que el administrador intenta asignar un rol no válido, When solicita guardar el cambio, Then la asignación no se modifica.                                                                                                        | EP-02                     |
| US-34           | Calcular huella de carbono                             | Como analista ambiental, quiero calcular automáticamente la huella de carbono utilizando los datos registrados, para obtener los resultados de emisiones de la organización.                                                           | **Escenario 1:** Given que existen datos de actividad válidos y factores de emisión aplicables y compatibles con sus unidades, When el analista solicita el cálculo para un periodo, Then EcoTrack registra el resultado en CO₂e para ese periodo junto con los datos y factores utilizados.<br><br>**Escenario 2:** Given que falta un dato requerido o un factor aplicable, o que sus unidades son incompatibles, When el analista solicita el cálculo, Then el cálculo no se completa y se identifica la información que debe corregirse o completarse.                                                                                                            | EP-04                     |
| US-35           | Consultar resultados por alcance                       | Como analista ambiental, quiero consultar los resultados de huella de carbono por Alcance 1, 2 y 3, para conocer la contribución de cada alcance al resultado total de la organización.                                                | **Escenario 1:** Given que existen cálculos de huella de carbono para el periodo consultado, When el usuario solicita los resultados por alcance, Then EcoTrack presenta los resultados correspondientes a Alcance 1, Alcance 2 y Alcance 3 expresados en CO₂e.<br><br>**Escenario 2:** Given que uno de los alcances no posee resultados calculados para el periodo consultado, When el usuario consulta la distribución por alcance, Then dicho alcance se presenta sin resultados disponibles para ese periodo.                                                                                                                                                    | EP-04                     |
| US-36           | Consultar resultados por periodo                       | Como responsable de sostenibilidad, quiero consultar los resultados de huella de carbono correspondientes a un periodo, para analizar el desempeño ambiental de la organización en dicho intervalo.                                    | **Escenario 1:** Given que existen cálculos registrados para diferentes periodos, When el usuario selecciona un periodo disponible, Then obtiene los resultados de huella de carbono correspondientes únicamente a dicho periodo.<br><br>**Escenario 2:** Given que el periodo seleccionado no posee cálculos registrados, When el usuario solicita consultar sus resultados, Then se informa que no existen resultados disponibles para ese periodo.                                                                                                                                                                                                                 | EP-04                     |
| US-37           | Consultar historial de cálculos                        | Como analista ambiental, quiero consultar el historial de cálculos de huella de carbono, para revisar los resultados obtenidos anteriormente por la organización.                                                                      | **Escenario 1:** Given que existen cálculos realizados previamente, When el usuario consulta el historial, Then obtiene los cálculos disponibles identificados por su periodo correspondiente.<br><br>**Escenario 2:** Given que todavía no existen cálculos registrados para la organización, When el usuario consulta el historial, Then se informa que no existen resultados de cálculo anteriores.                                                                                                                                                                                                                                                                | EP-04                     |
| US-38           | Crear un plan de reducción                             | Como responsable de sostenibilidad, quiero crear un plan de reducción asociado a una meta ambiental, para organizar las acciones destinadas a alcanzar el objetivo de reducción de emisiones.                                          | **Escenario 1:** Given que existe una meta ambiental registrada, When el usuario registra un plan de reducción con la información requerida válida, Then el plan queda almacenado y asociado a la meta correspondiente.<br><br>**Escenario 2:** Given que no existe una meta válida seleccionada o la información obligatoria del plan está incompleta, When el usuario intenta registrar el plan, Then el plan no se crea y se informa qué información debe ser corregida.                                                                                                                                                                                           | EP-05                     |
| US-39           | Registrar una iniciativa ambiental                     | Como responsable de sostenibilidad, quiero registrar una iniciativa ambiental dentro de un plan de reducción, para documentar las acciones que la organización realizará para contribuir al cumplimiento de sus objetivos ambientales. | **Escenario 1:** Given que existe un plan de reducción registrado, When el usuario registra una iniciativa con información válida, Then la iniciativa queda almacenada y asociada al plan correspondiente.<br><br>**Escenario 2:** Given que la información obligatoria de la iniciativa es inválida o está incompleta, When el usuario intenta registrarla, Then la iniciativa no se crea y se informa que la información debe ser corregida.                                                                                                                                                                                                                        | EP-05                     |
| US-40           | Consultar progreso de objetivos                        | Como responsable de sostenibilidad, quiero consultar el progreso de las metas y planes de reducción, para realizar seguimiento de los objetivos ambientales de la organización.                                                        | **Escenario 1:** Given que existen metas y planes de reducción con información de seguimiento disponible, When el usuario consulta su progreso, Then EcoTrack presenta el estado y la información de avance disponible para cada objetivo consultado.<br><br>**Escenario 2:** Given que una meta o plan todavía no posee información de seguimiento disponible, When el usuario consulta su progreso, Then EcoTrack identifica que aún no existe información de avance para dicho elemento.                                                                                                                                                                           | EP-05                     |
| US-41           | Importar emisiones mediante CSV                        | Como analista ambiental, quiero importar información de emisiones mediante un archivo CSV, para registrar múltiples datos ambientales sin ingresarlos individualmente.                                                                 | **Escenario 1:** Given que el usuario proporciona un CSV con estructura válida y filas válidas para su organización, When solicita la importación, Then EcoTrack registra las filas válidas e informa cuántas fueron aceptadas.<br><br>**Escenario 2:** Given que el archivo tiene estructura válida pero contiene filas inválidas, When se procesa la importación, Then se incorporan las filas válidas, se rechazan las inválidas y se informa cuáles requieren corrección.<br><br>**Escenario 3:** Given que el archivo no tiene la estructura requerida, When el usuario solicita importarlo, Then no se incorporan filas y se informa el problema de estructura. | EP-03                     |
| US-42           | Seleccionar un plan de EcoTrack                        | Como visitante, quiero seleccionar uno de los planes disponibles de EcoTrack, para iniciar el proceso de registro con la alternativa que se adapte a las necesidades de mi empresa.                                                    | **Escenario 1:** Given que el visitante se encuentra revisando los planes disponibles, When selecciona un plan para continuar con EcoTrack, Then el plan seleccionado queda identificado para iniciar el proceso de registro de la organización.<br><br>**Escenario 2:** Given que el visitante ha seleccionado previamente un plan, When selecciona una alternativa diferente antes de continuar con el registro, Then la nueva selección reemplaza al plan anteriormente elegido.                                                                                                                                                                                   | EP-01                     |
| US-43           | Acceder a la Web Application desde el Landing Page     | Como visitante, quiero acceder a la Web Application de EcoTrack desde el Landing Page, para registrarme o ingresar a mi cuenta y comenzar a utilizar la plataforma.                                                                    | **Escenario 1:** Given que un visitante desea comenzar a utilizar EcoTrack, When solicita iniciar el proceso de registro desde el Landing Page, Then es dirigido al punto de acceso correspondiente de la Web Application para continuar con el registro.<br><br>**Escenario 2:** Given que un visitante ya posee una cuenta de EcoTrack, When solicita acceder a la plataforma desde el Landing Page, Then es dirigido al punto de autenticación de la Web Application.                                                                                                                                                                                              | EP-01                     |
| US-44           | Gestionar unidades de negocio                          | Como administrador, quiero registrar y consultar las unidades de negocio de mi organización, para organizar la información ambiental según la estructura interna de la empresa.                                                        | **Escenario 1:** Given que el administrador pertenece a una organización registrada, When registra una unidad de negocio con información válida, Then la unidad queda asociada a la organización correspondiente.<br><br>**Escenario 2:** Given que existen unidades de negocio registradas para la organización, When el administrador consulta sus unidades, Then obtiene únicamente las unidades asociadas a su organización.                                                                                                                                                                                                                                      | EP-02                     |
| US-45           | Registrar datos de actividad                           | Como analista ambiental, quiero registrar datos de actividad asociados a una fuente de emisión, para disponer de la información necesaria para calcular las emisiones de la organización.                                              | **Escenario 1:** Given que existe una fuente de emisión registrada, When el analista registra un valor, una unidad y un periodo válidos, Then el dato de actividad queda asociado a la fuente de emisión correspondiente.<br><br>**Escenario 2:** Given que el dato de actividad contiene información obligatoria inválida o incompleta, When el analista intenta registrarlo, Then el dato no se almacena y se informa que la información debe ser corregida.                                                                                                                                                                                                        | EP-03                     |
| US-46           | Seleccionar factor de emisión                          | Como analista ambiental, quiero asociar un factor de emisión adecuado a los datos de actividad, para calcular la cantidad de emisiones correspondiente.                                                                                | **Escenario 1:** Given que existe un dato de actividad registrado, When el analista selecciona un factor de emisión válido y compatible con la información registrada, Then el factor queda asociado a los datos utilizados para el cálculo.<br><br>**Escenario 2:** Given que no existe un factor de emisión válido asociado a la información requerida para el cálculo, When se intenta calcular las emisiones, Then el cálculo no se completa y se informa que falta un factor de emisión aplicable.                                                                                                                                                               | EP-04                     |
| US-47           | Crear cuenta de usuario                                | Como representante de una empresa, quiero crear una cuenta en EcoTrack, para acceder a la plataforma e iniciar el registro de mi organización.                                                                                         | **Escenario 1:** Given que el representante todavía no posee una cuenta y proporciona los datos obligatorios con valores válidos, When solicita crear su cuenta, Then EcoTrack registra una nueva cuenta de usuario que puede continuar con el proceso de incorporación de la organización.<br><br>**Escenario 2:** Given que los datos proporcionados son inválidos o corresponden a una cuenta ya registrada, When el representante intenta crear una nueva cuenta, Then la cuenta no se crea y se informa que la solicitud no puede completarse con la información proporcionada.                                                                                  | EP-02                     |
| TS-01           | Registrar emisión mediante EcoTrack API                | Como Developer, quiero enviar registros de emisiones mediante la EcoTrack API, para integrar sistemas empresariales externos con EcoTrack.                                                                                             | **Escenario 1:** Given que el cliente posee credenciales válidas y envía información válida, When realiza una solicitud de registro de emisiones, Then la API registra la información y devuelve una respuesta exitosa.<br><br>**Escenario 2:** Given que la solicitud contiene información inválida, When la API procesa la solicitud, Then devuelve una respuesta indicando los errores encontrados.                                                                                                                                                                                                                                                                | EP-03                     |
| TS-02           | Consultar emisiones mediante EcoTrack API              | Como Developer, quiero consultar registros de emisiones mediante la EcoTrack API, para utilizar la información ambiental de EcoTrack desde otros sistemas.                                                                             | **Escenario 1:** Given que existen emisiones registradas y el cliente posee autorización válida, When realiza una solicitud de consulta, Then la API devuelve los registros correspondientes.<br><br>**Escenario 2:** Given que el cliente no posee autorización válida, When realiza la solicitud, Then la API rechaza el acceso.                                                                                                                                                                                                                                                                                                                                    | EP-03                     |
| TS-03           | Consultar resultados de huella de carbono mediante API | Como Developer, quiero consultar resultados de huella de carbono mediante la EcoTrack API, para utilizar los resultados ambientales desde sistemas externos.                                                                           | **Escenario 1:** Given que existen cálculos registrados y el cliente posee autorización válida, When solicita los resultados correspondientes, Then la API devuelve la información disponible.<br><br>**Escenario 2:** Given que no existen resultados para los criterios enviados, When se realiza la consulta, Then la API devuelve una respuesta indicando que no existen datos disponibles.                                                                                                                                                                                                                                                                       | EP-04                     |
| TS-04           | Integrar servicio externo de correo electrónico        | Como Developer, quiero integrar EcoTrack con un Email Provider externo, para permitir el envío de correos relacionados con procesos como recuperación de contraseña e invitación de usuarios.                                          | **Escenario 1:** Given que EcoTrack ejecuta una operación que requiere enviar un correo y dispone de un destinatario válido, When el Backend solicita el envío al Email Provider configurado, Then el proveedor procesa la solicitud y devuelve una respuesta exitosa que puede ser gestionada por EcoTrack.<br><br>**Escenario 2:** Given que el Email Provider no se encuentra disponible o rechaza la solicitud, When EcoTrack intenta realizar el envío, Then el sistema recibe y gestiona la respuesta de error sin registrar falsamente el envío como exitoso.                                                                                                  | EP-02                     |

### Epics

Las User Stories y Technical Stories identificadas para EcoTrack se organizan en seis Epics que representan las principales áreas funcionales del producto, la Landing Page y las capacidades de integración consideradas dentro de la solución.

| Epic ID | Título                                 | Descripción                                                                                                                                                                                                                                                            |
| ------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| EP-01   | Landing Page e información de EcoTrack | Reúne las funcionalidades destinadas a presentar EcoTrack, sus beneficios, funcionalidades, planes y medios de contacto, además de permitir la selección inicial de un plan y el acceso desde el Landing Page hacia la Web Application.                                |
| EP-02   | Gestión de usuarios y organización     | Agrupa las funcionalidades relacionadas con registro y autenticación de usuarios, recuperación de acceso, gestión de usuarios, perfil de la organización, sedes, unidades de negocio, roles, permisos y servicios externos asociados a procesos de identidad y acceso. |
| EP-03   | Gestión de emisiones                   | Comprende las funcionalidades relacionadas con el registro y clasificación de fuentes de emisión, registro de datos de actividad, consulta, edición, eliminación, búsqueda, filtrado e importación de información ambiental.                                           |
| EP-04   | Cálculo de huella de carbono           | Agrupa las funcionalidades destinadas a la selección y utilización de factores de emisión, cálculo automático de la huella de carbono, consulta de resultados por alcance y periodo, historial de cálculos y consulta de resultados mediante la EcoTrack API.          |
| EP-05   | Metas y planes de reducción            | Comprende las funcionalidades relacionadas con metas ambientales, planes de reducción, iniciativas ambientales y seguimiento del cumplimiento de objetivos.                                                                                                            |
| EP-06   | Analítica y reportes                   | Agrupa las funcionalidades orientadas a dashboards, indicadores ambientales, comparación de emisiones entre periodos, análisis de resultados, identificación de las principales fuentes de emisión y generación de reportes ambientales.                               |

---

## 3.2. Impact Mapping

El Impact Mapping relaciona objetivos de negocio con actores, cambios de comportamiento y entregables. Los porcentajes y fechas son **hipótesis de validación**, no resultados observados ni garantías de viabilidad. La disponibilidad de pilotos, línea base e instrumentación debe confirmarse antes de evaluar su alcance. El objetivo de eficiencia retoma el 40 % planteado en la hipótesis Lean UX 5 de 1.2.2.3.

![Impact Mapping con objetivos SMART de EcoTrack](assets/chapter-03/impact-mapping-smart.svg)

### Business Goal 1: adopción y centralización de datos

**Objetivo propuesto:** Hasta el **31 de diciembre de 2026**, lograr que al menos el **80 % de las organizaciones piloto elegibles** configure una organización, una sede, un periodo mensual y tres fuentes de emisión durante sus primeros **14 días** desde el inicio del piloto.

| Actor                                                                             | Impacto esperado                                                                                                                                                                                      | Entregables e historias relacionadas                                                                                                                                             |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Administrador de organización, responsable de sostenibilidad y analista ambiental | Completar la configuración inicial de EcoTrack, centralizar las fuentes de información, reemplazar archivos dispersos por registros organizados y mantener los datos clasificados por alcance y sede. | Registro de organización y sedes (US-06, US-32); registro y clasificación de fuentes (US-11, US-12); gestión de usuarios y roles; carga de datos de actividad e importación CSV. |

**Medición propuesta:** numerador: pilotos elegibles que completan los cuatro hitos en 14 días; denominador: pilotos incorporados como máximo el 17 de diciembre de 2026, para disponer de una ventana completa antes del corte. Registrar fecha de inicio y cada hito por organización. No calcular el porcentaje si no hay pilotos elegibles; informar también el número de organizaciones.

### Business Goal 2: eficiencia en reportes ambientales

**Objetivo propuesto:** Hasta el **31 de marzo de 2027**, reducir al menos **40 %** el tiempo promedio de trabajo necesario para consolidar datos y generar un reporte mensual en los pilotos medidos, frente a su línea base previa a EcoTrack.

| Actor                                                               | Impacto esperado                                                                                                                                                                 | Entregables e historias relacionadas                                                                                                                                                                               |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Responsable de sostenibilidad, supervisor de operaciones y gerencia | Consolidar datos ambientales de manera consistente, reducir el trabajo manual, calcular automáticamente la huella de carbono y obtener reportes trazables por periodo y alcance. | Registro de datos de actividad (US-45); cálculo automático de huella de carbono (US-34); reportes y descargas (US-27, US-28, US-29); dashboard por alcance y periodo, historial de cálculos y validación de datos. |

**Medición propuesta:** para las mismas organizaciones y tareas comparables, registrar minutos efectivos de trabajo desde el inicio de la consolidación hasta obtener el reporte, primero con el proceso previo y luego con EcoTrack. Reducción = (promedio previo − promedio con EcoTrack) / promedio previo × 100. Documentar tamaño de muestra, método y periodos; si no hay línea base válida o su promedio es cero, el objetivo no puede evaluarse. La medición de trabajo fuera de la plataforma no se infiere solo de eventos de uso.

### Business Goal 3: seguimiento de metas de reducción

**Objetivo propuesto:** Hasta el **30 de junio de 2027**, lograr que al menos el **70 % de las organizaciones piloto activas elegibles** tenga una meta de reducción medible y registre al menos una revisión de su avance en cada uno de tres meses consecutivos.

| Actor                                                                 | Impacto esperado                                                                                                                                                                           | Entregables e historias relacionadas                                                                                                                                               |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Responsable de sostenibilidad, gerente de operaciones y líder de sede | Convertir los resultados ambientales en metas concretas, definir acciones e iniciativas de reducción, revisar tendencias, evaluar el avance entre periodos y tomar decisiones correctivas. | Creación y seguimiento de metas (US-21, US-40); planes e iniciativas de reducción (US-38, US-39); comparación entre periodos (US-20); indicadores de seguimiento y notificaciones. |

**Medición propuesta:** al corte, considerar elegibles los pilotos iniciados antes del 1 de abril de 2027 y activos en los últimos 30 días; numerador: aquellos con una meta vigente con línea base, indicador, unidad, valor y fecha objetivo, más una revisión registrada en cada uno de tres meses calendario consecutivos antes del corte. Denominador: todos los pilotos activos elegibles. Registrar la actividad y las revisiones por organización; si el denominador es cero, no calcular el porcentaje. Una revisión no demuestra por sí sola que las emisiones hayan disminuido.

### Relación entre los goals

La secuencia propuesta es centralizar datos, reducir el esfuerzo de reporte y utilizar los resultados para gestionar metas. La factibilidad, las definiciones operativas y la captura de métricas requieren validación con el equipo y las organizaciones piloto; las historias citadas describen capacidades, no resultados de negocio ya alcanzados.

---

### Trazabilidad entre Lean UX, Impact Mapping y User Stories

Con la finalidad de mantener la coherencia entre los artefactos de definición del producto, se establece la relación entre las hipótesis del proceso Lean UX, los objetivos de negocio del Impact Mapping y las historias correspondientes a las funcionalidades de EcoTrack.

| Hipótesis | Funcionalidad                                                                      | Business Goal relacionado | User Stories y Technical Stories                                            |
| --------- | ---------------------------------------------------------------------------------- | ------------------------- | --------------------------------------------------------------------------- |
| H1        | Registro y gestión de emisiones y datos de actividad.                              | Business Goal 1           | US-11, US-12, US-13, US-14, US-15, US-18, US-19, US-45                      |
| H2        | Cálculo automático de huella de carbono.                                           | Business Goal 2           | US-34, US-35, US-36, US-37, US-46                                           |
| H3        | Dashboard e indicadores ambientales.                                               | Business Goal 2 y 3       | US-16, US-17, US-20, US-26                                                  |
| H4        | Gestión de metas, planes de reducción e iniciativas ambientales.                   | Business Goal 3           | US-21, US-22, US-23, US-24, US-25, US-38, US-39, US-40                      |
| H5        | Generación, consulta y descarga de reportes ambientales.                           | Business Goal 2           | US-27, US-28, US-29, US-30                                                  |
| H6        | Gestión de organizaciones, sedes, unidades de negocio, usuarios, roles y permisos. | Business Goal 1           | US-06, US-07, US-08, US-09, US-10, US-31, US-32, US-33, US-44, US-47, TS-04 |
| H7        | Importación masiva de información ambiental e integración mediante API.            | Business Goal 1 y 2       | US-41, TS-01, TS-02, TS-03                                                  |

Esta trazabilidad permite identificar cómo las funcionalidades propuestas contribuyen a los objetivos de negocio y a los beneficios esperados por los segmentos objetivo.

Las métricas de las hipótesis Lean UX y los objetivos SMART corresponden a diferentes condiciones y periodos de evaluación. Su cumplimiento deberá determinarse mediante las actividades de validación correspondientes y no representa un resultado garantizado por la implementación de las funcionalidades.

---

## 3.3. Product Backlog

El Product Backlog de EcoTrack reúne y prioriza las User Stories y Technical Stories identificadas para el desarrollo del producto. La priorización considera principalmente el valor que cada historia aporta a los segmentos objetivo, así como las funcionalidades necesarias para construir progresivamente la propuesta de valor de EcoTrack.

Las historias relacionadas con el Landing Page se consideran desde el primer Sprint debido a que representan el primer punto de contacto entre EcoTrack y sus potenciales usuarios. Posteriormente, se priorizan las funcionalidades principales relacionadas con el registro de emisiones, cálculo de huella de carbono, análisis de resultados, gestión de metas y generación de reportes.

Las estimaciones se expresan mediante Story Points utilizando los valores 1, 2, 3, 5 y 8, considerando la complejidad relativa de cada historia.

### Product Backlog

![Product Backlog - EcoTrack](assets/chapter-03/product-backlog.png)

**URL pública del Product Backlog:** https://trello.com/b/Hp12BlSW

| Orden | User Story Id | Título                                                 | Descripción                                                                                                                                                                                                                            | Story Points |
| ----: | ------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -----------: |
|     1 | US-01         | Conocer EcoTrack                                       | Como visitante, quiero conocer qué es EcoTrack y cuál es su propósito, para entender cómo puede ayudar a mi empresa con la gestión ambiental.                                                                                          |            2 |
|     2 | US-03         | Conocer las funcionalidades principales                | Como visitante, quiero conocer las principales funcionalidades de EcoTrack, para saber qué herramientas ofrece la plataforma.                                                                                                          |            2 |
|     3 | US-04         | Conocer los planes disponibles                         | Como visitante, quiero conocer los planes ofrecidos por EcoTrack, para identificar cuál se adapta mejor a las necesidades de mi empresa.                                                                                               |            2 |
|     4 | US-42         | Seleccionar un plan de EcoTrack                        | Como visitante, quiero seleccionar uno de los planes disponibles de EcoTrack, para iniciar el proceso de registro con la alternativa que se adapte a las necesidades de mi empresa.                                                    |            3 |
|     5 | US-02         | Conocer los beneficios de EcoTrack                     | Como visitante, quiero conocer los principales beneficios de EcoTrack, para evaluar si la solución puede ser útil para mi empresa.                                                                                                     |            2 |
|     6 | US-43         | Acceder a la Web Application desde el Landing Page     | Como visitante, quiero acceder a la Web Application de EcoTrack desde el Landing Page, para registrarme o ingresar a mi cuenta y comenzar a utilizar la plataforma.                                                                    |            2 |
|     7 | US-05         | Contactar al equipo de EcoTrack                        | Como visitante, quiero enviar una consulta al equipo de EcoTrack, para solicitar más información sobre el producto.                                                                                                                    |            3 |
|     8 | US-11         | Registrar una fuente de emisión                        | Como analista ambiental, quiero registrar una fuente de emisión, para identificar las actividades, procesos o recursos que generan emisiones dentro de la organización.                                                                |            5 |
|     9 | US-12         | Clasificar una fuente de emisión por alcance           | Como analista ambiental, quiero clasificar una fuente de emisión como Alcance 1, 2 o 3, para organizar correctamente la información ambiental de la organización.                                                                      |            3 |
|    10 | US-45         | Registrar datos de actividad                           | Como analista ambiental, quiero registrar datos de actividad asociados a una fuente de emisión, para disponer de la información necesaria para calcular las emisiones de la organización.                                              |            5 |
|    11 | US-46         | Seleccionar factor de emisión                          | Como analista ambiental, quiero asociar un factor de emisión adecuado a los datos de actividad, para calcular la cantidad de emisiones correspondiente.                                                                                |            3 |
|    12 | US-34         | Calcular huella de carbono                             | Como analista ambiental, quiero calcular automáticamente la huella de carbono utilizando los datos registrados, para obtener los resultados de emisiones de la organización.                                                           |            8 |
|    13 | US-35         | Consultar resultados por alcance                       | Como analista ambiental, quiero consultar los resultados de huella de carbono por Alcance 1, 2 y 3, para conocer la contribución de cada alcance al resultado total de la organización.                                                |            3 |
|    14 | US-36         | Consultar resultados por periodo                       | Como responsable de sostenibilidad, quiero consultar los resultados de huella de carbono correspondientes a un periodo, para analizar el desempeño ambiental de la organización en dicho intervalo.                                    |            3 |
|    15 | US-16         | Visualizar el total de emisiones calculadas            | Como responsable de sostenibilidad, quiero visualizar el total de emisiones calculadas de mi organización, para conocer su huella de carbono dentro de un periodo determinado.                                                         |            3 |
|    16 | US-17         | Visualizar emisiones calculadas por alcance            | Como responsable de sostenibilidad, quiero visualizar las emisiones calculadas por Alcance 1, 2 y 3, para conocer la contribución de cada alcance a la huella de carbono de la organización.                                           |            5 |
|    17 | US-26         | Consultar resumen ambiental                            | Como responsable de sostenibilidad, quiero consultar un resumen de la información ambiental de la organización, para revisar los principales indicadores en un solo lugar.                                                             |            3 |
|    18 | US-20         | Comparar emisiones entre periodos                      | Como responsable de sostenibilidad, quiero comparar los resultados de emisiones entre diferentes periodos, para analizar la variación del desempeño ambiental de la organización.                                                      |            5 |
|    19 | US-27         | Generar reporte ambiental consolidado                  | Como responsable de sostenibilidad, quiero generar un reporte ambiental consolidado, para reunir los principales resultados de emisiones y objetivos ambientales de la organización.                                                   |            5 |
|    20 | US-29         | Generar reporte por periodo                            | Como responsable de sostenibilidad, quiero generar un reporte ambiental para un periodo específico, para analizar los resultados correspondientes únicamente a dicho intervalo.                                                        |            5 |
|    21 | US-28         | Descargar reporte ambiental                            | Como responsable de sostenibilidad, quiero descargar un reporte ambiental generado, para conservarlo o compartirlo fuera de EcoTrack.                                                                                                  |            3 |
|    22 | US-21         | Registrar una meta ambiental                           | Como responsable de sostenibilidad, quiero registrar una meta de reducción de emisiones, para establecer un objetivo ambiental medible para la organización.                                                                           |            3 |
|    23 | US-38         | Crear un plan de reducción                             | Como responsable de sostenibilidad, quiero crear un plan de reducción asociado a una meta ambiental, para organizar las acciones destinadas a alcanzar el objetivo de reducción de emisiones.                                          |            5 |
|    24 | US-39         | Registrar una iniciativa ambiental                     | Como responsable de sostenibilidad, quiero registrar una iniciativa ambiental dentro de un plan de reducción, para documentar las acciones que la organización realizará para contribuir al cumplimiento de sus objetivos ambientales. |            3 |
|    25 | US-40         | Consultar progreso de objetivos                        | Como responsable de sostenibilidad, quiero consultar el progreso de las metas y planes de reducción, para realizar seguimiento de los objetivos ambientales de la organización.                                                        |            5 |
|    26 | US-22         | Consultar metas ambientales                            | Como responsable de sostenibilidad, quiero consultar las metas ambientales de la organización, para revisar los objetivos de reducción establecidos y su estado.                                                                       |            3 |
|    27 | US-23         | Editar una meta ambiental                              | Como responsable de sostenibilidad, quiero actualizar una meta ambiental, para mantener sus objetivos de reducción de acuerdo con las necesidades de la organización.                                                                  |            3 |
|    28 | US-24         | Actualizar estado de una meta                          | Como responsable de sostenibilidad, quiero actualizar el estado de una meta ambiental, para reflejar su situación dentro del proceso de reducción de emisiones.                                                                        |            2 |
|    29 | US-13         | Consultar registros de emisiones                       | Como responsable de sostenibilidad, quiero consultar los registros ambientales de emisiones de mi organización, para revisar la información utilizada en la gestión y cálculo de la huella de carbono.                                 |            3 |
|    30 | US-14         | Editar un registro de emisión                          | Como analista ambiental, quiero modificar un registro de emisión, para corregir información ambiental incorrecta o desactualizada.                                                                                                     |            3 |
|    31 | US-18         | Buscar registros de emisión                            | Como usuario de EcoTrack, quiero buscar registros de emisión, para localizar información ambiental específica dentro de mi organización.                                                                                               |            2 |
|    32 | US-19         | Filtrar registros de emisiones por alcance             | Como responsable de sostenibilidad, quiero filtrar los registros de emisiones según su alcance, para consultar por separado la información correspondiente a Alcance 1, 2 o 3.                                                         |            3 |
|    33 | US-37         | Consultar historial de cálculos                        | Como analista ambiental, quiero consultar el historial de cálculos de huella de carbono, para revisar los resultados obtenidos anteriormente por la organización.                                                                      |            3 |
|    34 | US-30         | Consultar reportes anteriores                          | Como responsable de sostenibilidad, quiero consultar los reportes ambientales generados anteriormente, para revisar documentos correspondientes a diferentes periodos.                                                                 |            3 |
|    35 | US-47         | Crear cuenta de usuario                                | Como representante de una empresa, quiero crear una cuenta en EcoTrack, para acceder a la plataforma e iniciar el registro de mi organización.                                                                                         |            5 |
|    36 | US-07         | Iniciar sesión                                         | Como usuario registrado, quiero iniciar sesión en EcoTrack, para acceder a la información y funcionalidades correspondientes a mi organización.                                                                                        |            5 |
|    37 | US-06         | Registrar una empresa                                  | Como representante de una empresa, quiero registrar mi organización en EcoTrack, para comenzar a gestionar su información ambiental.                                                                                                   |            5 |
|    38 | US-09         | Consultar perfil de la empresa                         | Como usuario de EcoTrack, quiero consultar los datos de mi organización, para verificar la información empresarial registrada.                                                                                                         |            2 |
|    39 | US-10         | Actualizar datos de la empresa                         | Como usuario autorizado, quiero actualizar los datos de mi organización, para mantener su información empresarial vigente.                                                                                                             |            3 |
|    40 | US-31         | Invitar usuario a la organización                      | Como administrador, quiero invitar a un usuario a mi organización, para permitirle acceder a EcoTrack y colaborar en la gestión ambiental.                                                                                             |            5 |
|    41 | US-32         | Gestionar sedes                                        | Como administrador, quiero registrar y consultar las sedes de mi organización, para organizar la información ambiental según las ubicaciones donde se desarrollan sus operaciones.                                                     |            5 |
|    42 | US-44         | Gestionar unidades de negocio                          | Como administrador, quiero registrar y consultar las unidades de negocio de mi organización, para organizar la información ambiental según la estructura interna de la empresa.                                                        |            5 |
|    43 | US-33         | Gestionar roles y permisos                             | Como administrador, quiero asignar roles a los usuarios de mi organización, para controlar las acciones que pueden realizar dentro de EcoTrack.                                                                                        |            5 |
|    44 | US-08         | Recuperar contraseña                                   | Como usuario registrado, quiero recuperar el acceso a mi cuenta si olvido mi contraseña, para poder continuar utilizando EcoTrack.                                                                                                     |            3 |
|    45 | US-41         | Importar emisiones mediante CSV                        | Como analista ambiental, quiero importar información de emisiones mediante un archivo CSV, para registrar múltiples datos ambientales sin ingresarlos individualmente.                                                                 |            5 |
|    46 | TS-01         | Registrar emisión mediante EcoTrack API                | Como Developer, quiero enviar registros de emisiones mediante la EcoTrack API, para integrar sistemas empresariales externos con EcoTrack.                                                                                             |            8 |
|    47 | TS-02         | Consultar emisiones mediante EcoTrack API              | Como Developer, quiero consultar registros de emisiones mediante la EcoTrack API, para utilizar la información ambiental de EcoTrack desde otros sistemas.                                                                             |            5 |
|    48 | TS-03         | Consultar resultados de huella de carbono mediante API | Como Developer, quiero consultar resultados de huella de carbono mediante la EcoTrack API, para utilizar los resultados ambientales desde sistemas externos.                                                                           |            5 |
|    49 | TS-04         | Integrar servicio externo de correo electrónico        | Como Developer, quiero integrar EcoTrack con un Email Provider externo, para permitir el envío de correos relacionados con procesos como recuperación de contraseña e invitación de usuarios.                                          |            5 |
|    50 | US-15         | Eliminar un registro de emisión                        | Como analista ambiental, quiero eliminar un registro de emisión incorrecto, para evitar que información no válida sea considerada en los procesos ambientales de la organización.                                                      |            2 |
|    51 | US-25         | Eliminar una meta                                      | Como responsable de sostenibilidad, quiero eliminar una meta ambiental que ya no deba mantenerse activa, para conservar actualizada la planificación ambiental de la organización.                                                     |            2 |

---

# Capítulo IV: Product Design

## 4.1. Style Guidelines

### 4.1.1. General Style Guidelines

La identidad visual de EcoTrack ha sido planteada para transmitir sostenibilidad, tecnología, confianza y profesionalismo. Estas características se relacionan con la naturaleza del producto, ya que EcoTrack es una plataforma web B2B orientada a la gestión de la huella de carbono y de información ambiental en organizaciones.

Como referencia para mantener consistencia visual, legibilidad y facilidad de uso en los diferentes productos digitales, se consideran principios de Material Design. A partir de ello, se establecen lineamientos generales relacionados con el Branding, la Color Palette, la Typography, el Spacing y el Tone of Voice de EcoTrack.

#### Branding

La identidad de EcoTrack combina conceptos relacionados con sostenibilidad, monitoreo ambiental y análisis de información. El nombre de la marca se acompaña de un elemento gráfico simple que busca representar el seguimiento y análisis de indicadores relacionados con la huella de carbono.

La identidad visual busca mantener una apariencia moderna y profesional, acorde con una plataforma utilizada por organizaciones que necesitan registrar, analizar y monitorear sus emisiones de gases de efecto invernadero.

![EcoTrack Branding](./assets/chapter-04/style-guidelines/branding-guidelines.png)

#### Color Palette

La paleta de colores de EcoTrack está compuesta principalmente por tonalidades verdes y teal. El verde se utiliza como color principal por su asociación con sostenibilidad y gestión ambiental, mientras que el teal complementa la identidad al aportar una percepción relacionada con tecnología, información y análisis de datos.

![EcoTrack Color Palette](./assets/chapter-04/style-guidelines/color-palette.png)

#### Typography

Roboto será la tipografía principal utilizada en EcoTrack debido a su legibilidad en interfaces digitales y su relación con los principios de Material Design. Se utiliza una jerarquía tipográfica que permite diferenciar títulos, subtítulos, contenido descriptivo, etiquetas y datos.

![EcoTrack Typography](./assets/chapter-04/style-guidelines/typography-hierarchy.png)

#### Spacing

EcoTrack utiliza un sistema de espaciado basado en múltiplos de 8 px con el objetivo de mantener consistencia entre componentes, secciones y diferentes resoluciones de pantalla.

![EcoTrack Spacing System](./assets/chapter-04/style-guidelines/spacing-system.png)

#### Tone of Voice

EcoTrack utiliza un tono profesional, claro, confiable y orientado a datos. La comunicación busca facilitar la comprensión de información ambiental y apoyar la toma de decisiones, evitando mensajes ambiguos, exagerados o que atribuyan capacidades que la plataforma no ofrece.

![EcoTrack Tone of Voice](./assets/chapter-04/style-guidelines/tone-of-voice.png)

### 4.1.2. Web Style Guidelines

Los Web Style Guidelines de EcoTrack definen la aplicación práctica de la identidad visual en componentes de interfaz web responsive. Estos lineamientos consideran botones, cards, campos de formulario y criterios de adaptación a diferentes resoluciones de pantalla, manteniendo coherencia con los principios de Material Design y con la identidad visual establecida previamente.

#### Button Components

Los botones de EcoTrack siguen una jerarquía visual que permite diferenciar acciones principales, secundarias y complementarias. Los estados de interacción mantienen una respuesta visual consistente para facilitar la identificación de acciones disponibles dentro de la interfaz.

Los botones principales utilizan Primary Green para resaltar acciones relevantes, mientras que los secundarios utilizan variantes outlined, text o teal según el nivel de jerarquía requerido. Asimismo, se consideran estados Hover, Active y Disabled para mantener claridad durante la interacción del usuario.

![EcoTrack Button Components](./assets/chapter-04/style-guidelines/web/button-components.png)

#### Cards & Form Fields

Las Cards y los Form Fields de EcoTrack mantienen una estructura visual simple, legible y consistente con Material Design. Los componentes utilizan bordes suaves, separación clara entre contenidos y estados visuales que permiten identificar acciones, datos y posibles errores.

Las cards se utilizan para mostrar indicadores, información resumida y funcionalidades relacionadas con la gestión de emisiones, mientras que los formularios facilitan la interacción de usuarios interesados en registrar información o solicitar contacto con la plataforma.

![EcoTrack Cards and Form Fields](./assets/chapter-04/style-guidelines/web/cards-form-fields.png)

#### Responsive Behavior

Los componentes web de EcoTrack se adaptan a diferentes resoluciones de pantalla para mantener legibilidad, jerarquía visual y facilidad de interacción. En Desktop, Tablet y Mobile se conserva consistencia visual en botones, cards y formularios, reorganizando el contenido según el espacio disponible.

En Desktop se aprovecha una distribución más amplia en columnas; en Tablet se reduce el número de columnas manteniendo separación y jerarquía; y en Mobile los componentes se organizan principalmente en una sola columna, priorizando la interacción táctil y la claridad del contenido.

![EcoTrack Responsive Behavior](./assets/chapter-04/style-guidelines/web/responsive-behavior.png)

## 4.2. Information Architecture

La Information Architecture de EcoTrack busca organizar el contenido de los productos digitales de manera clara y predecible, permitiendo que visitantes y usuarios puedan identificar rápidamente la información y las funcionalidades disponibles.

Para ello, se consideran sistemas de organización jerárquicos, secuenciales y por tópicos, aplicados de acuerdo con el tipo de contenido presentado tanto en el Landing Page como en la Web Application.

### 4.2.1. Organization Systems

En la Landing Page de EcoTrack se empleará principalmente una organización jerárquica y secuencial.

La organización jerárquica permite priorizar la información más relevante para el visitante. El recorrido comienza con la presentación de la marca y la propuesta de valor de EcoTrack, seguido del problema que busca resolver, sus principales beneficios, funcionalidades, clasificación de emisiones, funcionamiento general de la plataforma, estándares considerados, planes de suscripción y finalmente las acciones de contacto.

Por otro lado, la organización secuencial permite que el visitante recorra el contenido progresivamente de arriba hacia abajo, facilitando la comprensión de la propuesta antes de llegar a las llamadas a la acción.

Asimismo, se emplea una organización por tópicos para agrupar contenido relacionado. Dentro de la sección Features, las funcionalidades se organizan en registro de emisiones, cálculo de huella de carbono, dashboard de indicadores, metas de reducción y reportes. Del mismo modo, las emisiones se agrupan según Scope 1, Scope 2 y Scope 3.

La estructura general planteada para el Landing Page sigue el siguiente orden:

1. Navbar
2. Hero / Propuesta de valor
3. Problema y beneficios
4. Features
5. Emission Scopes
6. How It Works
7. Standards
8. Plans
9. Call To Action
10. Footer

La sección Plans permitirá presentar las alternativas de suscripción de EcoTrack de acuerdo con el modelo SaaS planteado para la solución. En esta etapa todavía no se especifican nombres, precios o características particulares de los planes, debido a que estos deberán definirse posteriormente como parte del modelo de negocio.

En la Web Application se mantiene una estructura jerárquica basada en sus módulos funcionales: Dashboard, Organization, Emissions, Carbon Footprint, Goals, Data Integration y Reports. Dentro de cada módulo, los registros se organizan por periodo (AAAA-MM) para facilitar la consulta de información de distintos periodos.

![EcoTrack Organization System](./assets/chapter-04/information-architecture/organization-system.png)

### 4.2.2. Labeling Systems

El Labeling System de EcoTrack busca representar la información y las acciones mediante etiquetas breves, claras y consistentes, reduciendo la posibilidad de confusión durante la navegación.

En la Landing Page se utilizarán etiquetas reconocibles para identificar las principales secciones de contenido. Entre ellas se consideran Home, Features, How It Works, Emission Scopes, Standards, Plans y Contact. Asimismo, las llamadas a la acción utilizarán etiquetas como Get Started y Learn More, permitiendo que el visitante identifique rápidamente la acción esperada.

En la Web Application se utilizan etiquetas asociadas directamente con sus módulos funcionales: Dashboard, Organization, Emissions, Carbon Footprint, Goals, Data Integration y Reports. En Emissions y Carbon Footprint se mantienen las etiquetas Scope 1, Scope 2 y Scope 3 para representar la clasificación de emisiones. Todas las etiquetas están disponibles en inglés (idioma por defecto) y en español.

Las acciones dentro de la interfaz utilizan labels cortos y consistentes, por ejemplo Add emission, View details, Calculate footprint, Create goal, Add plan, Create API key, Generate report, Edit, Delete, Save y Cancel. De esta manera, una misma acción conservará la misma denominación en diferentes partes del producto.

La selección de estas etiquetas busca mantener simplicidad, facilitar el reconocimiento de la información y mantener una terminología coherente entre el Landing Page y la Web Application.

| Contexto            | Labels principales                                                                                                                  |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Landing Page        | Home, Features, How It Works, Emission Scopes, Standards, Plans, Contact                                                            |
| Call To Action      | Get Started, Learn More                                                                                                             |
| Web Application     | Dashboard, Organization, Emissions, Carbon Footprint, Goals, Data Integration, Reports                                              |
| Emission Categories | Scope 1, Scope 2, Scope 3                                                                                                           |
| Actions             | Add emission, View details, Calculate footprint, Create goal, Add plan, Create API key, Generate report, Edit, Delete, Save, Cancel |

### 4.2.3. SEO Tags and Meta Tags

Los SEO Tags y Meta Tags de EcoTrack permiten describir e identificar el contenido principal de las páginas que forman parte de la experiencia web. Estos elementos serán definidos tanto para el Landing Page como para las principales páginas de la Web Application, manteniendo una terminología relacionada con sostenibilidad, gestión ambiental y huella de carbono.

Para las páginas principales se consideran elementos como Title, Description, Keywords y Author. Asimismo, se incluyen configuraciones básicas relacionadas con la codificación de caracteres y la adaptación responsive de las interfaces.

#### Landing Page

El Landing Page de EcoTrack utilizará los siguientes SEO Tags y Meta Tags:

```html
<title>EcoTrack | Gestión de Huella de Carbono</title>

<meta
  name="description"
  content="EcoTrack es una plataforma web B2B que permite a las organizaciones centralizar, analizar y gestionar información relacionada con su huella de carbono."
/>

<meta
  name="keywords"
  content="EcoTrack, huella de carbono, emisiones GEI, sostenibilidad empresarial, gestión ambiental, Scope 1, Scope 2, Scope 3, GHG Protocol, ISO 14064"
/>

<meta name="author" content="Horizon" />
```

El Title permite identificar a EcoTrack y relacionarlo directamente con la gestión de la huella de carbono. La Description resume la propuesta principal de la plataforma, mientras que Keywords incluye términos relacionados con el dominio del producto, los tipos de emisiones considerados y los principales estándares ambientales contemplados.

#### Web Application - Dashboard

La página principal de la Web Application permitirá visualizar indicadores relacionados con la información ambiental registrada por la organización.

```html
<title>Dashboard | EcoTrack</title>

<meta
  name="description"
  content="Visualiza indicadores ambientales y consulta información relacionada con las emisiones registradas por la organización en EcoTrack."
/>

<meta
  name="keywords"
  content="EcoTrack, dashboard ambiental, indicadores ambientales, emisiones, huella de carbono"
/>

<meta name="author" content="Horizon" />
```

#### Web Application - Emissions

La sección Emissions estará orientada al registro y consulta de las fuentes de emisión consideradas por la organización.

```html
<title>Emissions | EcoTrack</title>

<meta
  name="description"
  content="Registra y consulta información relacionada con las fuentes de emisión de Scope 1, Scope 2 y Scope 3 de la organización."
/>

<meta
  name="keywords"
  content="EcoTrack, emisiones, Scope 1, Scope 2, Scope 3, gases de efecto invernadero"
/>

<meta name="author" content="Horizon" />
```

#### Web Application - Goals

La sección Goals permitirá gestionar los objetivos ambientales y realizar seguimiento de las metas de reducción de emisiones definidas por la organización.

```html
<title>Goals | EcoTrack</title>

<meta
  name="description"
  content="Define y realiza seguimiento de los objetivos de reducción de emisiones establecidos por la organización."
/>

<meta
  name="keywords"
  content="EcoTrack, metas ambientales, reducción de emisiones, sostenibilidad, objetivos ambientales"
/>

<meta name="author" content="Horizon" />
```

#### Web Application - Reports

La sección Reports estará orientada a la consulta y generación de reportes relacionados con la información ambiental almacenada en EcoTrack.

```html
<title>Reports | EcoTrack</title>

<meta
  name="description"
  content="Consulta y genera reportes relacionados con la huella de carbono y la gestión ambiental de la organización."
/>

<meta
  name="keywords"
  content="EcoTrack, reportes ambientales, huella de carbono, sostenibilidad, emisiones"
/>

<meta name="author" content="Horizon" />
```

#### General Meta Tags

Todas las páginas que forman parte de la experiencia web de EcoTrack considerarán configuraciones básicas para asegurar una correcta interpretación del contenido y su adaptación a diferentes dispositivos.

```html
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

El uso de `UTF-8` permite representar correctamente los caracteres utilizados dentro de la interfaz, mientras que el Meta Tag `viewport` permite adaptar el contenido al ancho disponible en dispositivos Desktop, Tablet y Mobile.

### 4.2.4. Searching Systems

El Searching System de EcoTrack estará orientado principalmente a la Web Application, debido a que los usuarios deberán consultar información ambiental acumulada a lo largo del tiempo, como registros de emisiones, metas ambientales y reportes.

En la Landing Page no se implementará un sistema de búsqueda interno, ya que el contenido se encontrará organizado de forma secuencial y podrá recorrerse mediante las opciones disponibles en el Navbar. De esta manera, los visitantes podrán acceder directamente a secciones como Features, Emission Scopes, How It Works, Standards, Plans y Contact sin necesidad de utilizar un buscador.

En la Web Application se utilizarán mecanismos de búsqueda y filtrado de acuerdo con el tipo de información disponible en cada módulo.

#### Emissions

El módulo Emissions permite localizar los registros de las fuentes de emisión de la organización con una búsqueda textual por el nombre, el tipo o la sede de la fuente.

Además, ofrece los filtros:

- Scope de emisión: Scope 1, Scope 2 o Scope 3.
- Periodo de registro (AAAA-MM).
- Fuente de emisión.

Los resultados se presentan en una tabla con la fuente, el alcance, el dato de actividad, el periodo y el origen (manual, CSV o API), y desde cada fila se accede al detalle, la edición o la eliminación del registro. La opción **Clear filters** restablece la búsqueda.

#### Carbon Footprint

El módulo Carbon Footprint no usa búsqueda textual: el usuario selecciona el **periodo de reporte** y la aplicación muestra los datos de actividad de ese periodo con su factor de emisión y su estado (listo o pendiente), los resultados por alcance y el historial de cálculos.

#### Dashboard

El Dashboard no requerirá una búsqueda textual tradicional. En su lugar, se utilizarán filtros que permitan modificar la información presentada en los indicadores y visualizaciones.

Entre los filtros considerados se encuentran:

- Periodo de análisis.
- Scope de emisión.

Esto permitirá que el usuario consulte los indicadores correspondientes a diferentes periodos y tipos de emisiones sin abandonar el Dashboard.

#### Goals

En el módulo Goals, el usuario filtra las metas de reducción por su **estado** (activa, en riesgo o cumplida) y ve la cantidad de metas encontradas. Cada meta se presenta como una tarjeta con su indicador, línea base, valor objetivo, fecha objetivo, avance y planes de reducción, y los contadores por estado resumen la situación de la organización.

#### Data Integration

En el módulo Data Integration, el historial de importaciones muestra cada carga con su fecha, el archivo o sistema de origen, el canal (archivo CSV o sistema externo), el estado y las filas importadas, ordenado de la más reciente a la más antigua. Las API keys se listan con su prefijo, fecha de último uso y estado.

#### Reports

El módulo Reports permitirá buscar los reportes generados dentro de EcoTrack y consultar aquellos asociados a diferentes periodos.

Se considerarán opciones como:

- Búsqueda por nombre del reporte.
- Filtro por periodo.

Los resultados serán presentados en una lista organizada que permitirá identificar el reporte y acceder a su información correspondiente.

#### Presentation of Search Results

Los resultados de búsqueda y filtrado deberán mantener una presentación clara y consistente con el Design System de EcoTrack. Las tablas, listas y demás componentes utilizados deberán mostrar únicamente la información necesaria para identificar cada elemento y acceder posteriormente a información más detallada.

Cuando una búsqueda o combinación de filtros no encuentre resultados, la interfaz mostrará un mensaje informativo que indique al usuario que no existen registros coincidentes, permitiéndole modificar o eliminar los criterios utilizados.

De esta manera, el Searching System busca reducir el esfuerzo necesario para localizar información ambiental dentro de EcoTrack y evitar que los usuarios se sientan desorientados cuando el volumen de registros aumente.

### 4.2.5. Navigation Systems

El Navigation System de EcoTrack busca permitir que visitantes y usuarios puedan desplazarse entre las diferentes secciones y funcionalidades de forma clara, predecible y consistente.

La navegación se adaptará al tipo de producto utilizado. El Landing Page estará orientado principalmente a presentar EcoTrack y guiar al visitante hacia información relevante y acciones de contacto, mientras que la Web Application permitirá acceder a los diferentes módulos relacionados con la gestión de información ambiental.

#### Landing Page Navigation

El Landing Page utilizará una navegación principalmente secuencial y mediante enlaces internos hacia sus diferentes secciones.

El Navbar permitirá acceder directamente a las principales áreas de contenido mediante las siguientes etiquetas:

- Home
- Features
- How It Works
- Standards
- Plans
- Contact

Al seleccionar una opción del Navbar, el visitante será dirigido hacia la sección correspondiente dentro del mismo Landing Page.

Además del Navbar, se utilizarán Call To Action ubicados en puntos relevantes del recorrido para facilitar el acceso a acciones relacionadas con EcoTrack. Entre ellos se consideran acciones como `Get Started` y `Learn More`.

La navegación principal seguirá el siguiente recorrido:

`Home → Features → Emission Scopes → How It Works → Standards → Plans → Contact`

El contenido estará organizado verticalmente, permitiendo que el visitante también pueda recorrer el Landing Page mediante scrolling sin necesidad de utilizar obligatoriamente el Navbar.

En dispositivos Mobile, la navegación se adaptará al espacio disponible mediante un menú compacto que permita mantener acceso a las mismas secciones principales.

#### Web Application Navigation

La Web Application utiliza una navegación jerárquica basada en sus módulos funcionales, que corresponden a los bounded contexts del producto. El menú lateral muestra, en este orden:

- Dashboard
- Organization
- Emissions
- Carbon Footprint
- Goals
- Data Integration
- Reports

El menú lateral incluye además el cambio de idioma (inglés y español) en la barra superior y la opción para cerrar sesión.

El Dashboard funcionará como punto principal de entrada a la aplicación y permitirá visualizar un resumen de la información ambiental de la organización.

Desde la navegación principal, el usuario podrá acceder directamente a módulos específicos sin necesidad de seguir un recorrido secuencial. Por ejemplo, podrá ingresar desde Dashboard hacia Emissions para consultar registros, hacia Goals para revisar objetivos de reducción o hacia Reports para acceder a los reportes disponibles.

Dentro de los módulos se utilizarán acciones contextuales para acceder a niveles más detallados de información. Por ejemplo, desde una lista de emisiones el usuario podrá seleccionar un registro para consultar sus detalles o realizar las acciones disponibles sobre dicho elemento.

#### Navigation Consistency

Las opciones de navegación mantendrán etiquetas y ubicaciones consistentes en las diferentes interfaces de EcoTrack. Una misma sección o acción conservará la misma denominación para evitar confusión durante el uso del producto.

Asimismo, se indicará visualmente la sección activa dentro de la Web Application, permitiendo que el usuario pueda identificar en todo momento en qué parte del sistema se encuentra.

Los elementos interactivos, como enlaces, botones y opciones del menú, deberán presentar estados visuales que permitan reconocer cuándo pueden ser seleccionados o cuándo se encuentran activos.

De esta manera, el Navigation System de EcoTrack busca facilitar el recorrido entre contenidos y funcionalidades, reducir la cantidad de pasos necesarios para completar una tarea y mantener una experiencia coherente entre el Landing Page y la Web Application.

---

## 4.3. Landing Page UI Design

El Landing Page UI Design de EcoTrack traduce las decisiones definidas previamente en las Style Guidelines y la Information Architecture hacia una propuesta visual y de interacción para el sitio web del producto.

La propuesta está orientada a presentar EcoTrack de manera clara a organizaciones interesadas en mejorar la gestión de su información ambiental, permitiendo conocer la propuesta de valor, funcionalidades principales, clasificación de emisiones, proceso general de uso, estándares considerados, planes de suscripción y medios de contacto con Horizon.

El diseño considera versiones para Desktop Web Browser y Mobile Web Browser, manteniendo una estructura responsive y una jerarquía de información consistente entre ambos formatos.

Asimismo, se consideran criterios de Internationalization mediante English y Latin American Spanish, utilizando English como idioma predeterminado de la experiencia.

### 4.3.1. Landing Page Wireframe

El Landing Page Wireframe de EcoTrack representa la estructura inicial de la interfaz antes de aplicar los elementos visuales definitivos del Design System.

El wireframe fue elaborado en Figma y utiliza una representación de baja fidelidad basada principalmente en escala de grises, componentes simples y placeholders. Su objetivo es validar la organización del contenido, jerarquía visual, navegación y adaptación responsive antes de desarrollar el Mock-up final.

La estructura general del Landing Page está compuesta por las siguientes secciones:

1. Navbar
2. Hero / Value Proposition
3. Problem & Benefits
4. Features
5. Emission Scopes
6. How It Works
7. Standards
8. Subscription Plans
9. Contact
10. Footer

El Navbar permite acceder directamente a las principales secciones del Landing Page mediante las opciones Home, Features, How It Works, Standards, Plans y Contact. Asimismo, incorpora un selector de idioma para alternar entre English y Latin American Spanish, manteniendo English como idioma predeterminado.

La sección Hero presenta la propuesta principal de EcoTrack y contiene las principales Call To Action de la experiencia. También incluye un espacio destinado a representar visualmente la futura interfaz de la plataforma.

Problem & Benefits presenta inicialmente la problemática relacionada con la gestión de información ambiental distribuida en hojas de cálculo, documentos y procesos manuales. Posteriormente, se muestran beneficios relacionados con la centralización, análisis y organización de la información ambiental.

La sección Features presenta las principales capacidades consideradas para EcoTrack: Emission Registration, Carbon Footprint Calculation, Indicators Dashboard, Reduction Goals y Reports.

Emission Scopes organiza la información ambiental mediante Scope 1, Scope 2 y Scope 3, permitiendo presentar de manera diferenciada las categorías de emisiones consideradas por la plataforma.

How It Works utiliza una estructura secuencial para representar el flujo principal de uso de EcoTrack:

`Register Emissions → Calculate Carbon Footprint → Analyze Indicators → Define Reduction Goals → Generate Reports`

La sección Standards presenta GHG Protocol e ISO 14064 como referencias consideradas dentro de la propuesta de EcoTrack, sin representar certificaciones o cumplimiento formal del producto.

Subscription Plans representa la futura presentación de las alternativas de suscripción asociadas al modelo Software as a Service de EcoTrack. Debido a que los nombres, precios, características y límites específicos de los planes todavía no han sido definidos, el wireframe utiliza placeholders que permiten establecer únicamente la estructura visual prevista para esta sección.

La sección Contact está orientada a organizaciones interesadas en obtener información adicional sobre EcoTrack. Para ello, se incluye un formulario compuesto por Company Name, Corporate Email, Sector, Phone, Message y una opción de consentimiento para ser contactado por Horizon.

Finalmente, el Footer agrupa enlaces principales de navegación, información de Horizon y EcoTrack, datos de contacto y espacios destinados a información legal.

#### Desktop Web Browser

La versión Desktop utiliza una estructura amplia que permite distribuir el contenido en diferentes columnas de acuerdo con el tipo de información presentada.

En el Hero se emplea una distribución de dos columnas para separar la propuesta de valor de la representación de la plataforma. Problem & Benefits utiliza una composición similar para diferenciar la problemática de los beneficios.

Las funcionalidades y los Emission Scopes se distribuyen horizontalmente mediante Cards, mientras que How It Works utiliza una secuencia horizontal de cinco pasos. Standards utiliza una composición de dos columnas y Subscription Plans presenta sus Cards en paralelo.

La sección Contact emplea una distribución de dos columnas, mostrando información introductoria y de contacto en un lado y el formulario empresarial en el otro.

![EcoTrack Desktop Wireframe - Hero and Problem](./assets/chapter-04/landing-page-ui-design/wireframe-desktop-01-hero-problem.png)

![EcoTrack Desktop Wireframe - Features and Emission Scopes](./assets/chapter-04/landing-page-ui-design/wireframe-desktop-02-features-scopes.png)

![EcoTrack Desktop Wireframe - How It Works and Standards](./assets/chapter-04/landing-page-ui-design/wireframe-desktop-03-how-standards.png)

![EcoTrack Desktop Wireframe - Plans, Contact and Footer](./assets/chapter-04/landing-page-ui-design/wireframe-desktop-04-plans-contact-footer.png)

#### Mobile Web Browser

La versión Mobile mantiene la misma Information Architecture de la versión Desktop, pero reorganiza los componentes en una estructura principalmente vertical para adaptarse al espacio disponible.

El Navbar utiliza una navegación compacta mediante un menú desplegable y mantiene disponible el selector de idioma.

El Hero organiza primero la propuesta de valor y las Call To Action, seguido por la representación visual de la plataforma.

Las Cards correspondientes a Benefits, Features, Emission Scopes, Standards y Subscription Plans se presentan de manera apilada.

How It Works transforma la secuencia horizontal utilizada en Desktop en un flujo vertical, facilitando la lectura de los pasos en dispositivos Mobile.

La sección Contact presenta primero la información introductoria y posteriormente el formulario, cuyos campos ocupan el espacio disponible para facilitar la interacción mediante dispositivos táctiles.

El Footer reorganiza sus diferentes grupos de enlaces en bloques verticales, manteniendo la misma información disponible en la versión Desktop.

![EcoTrack Mobile Wireframe - Hero and Problem](./assets/chapter-04/landing-page-ui-design/wireframe-mobile-01-hero-problem.png)

![EcoTrack Mobile Wireframe - Features and Emission Scopes](./assets/chapter-04/landing-page-ui-design/wireframe-mobile-02-features-scopes.png)

![EcoTrack Mobile Wireframe - How It Works and Standards](./assets/chapter-04/landing-page-ui-design/wireframe-mobile-03-how-standards.png)

![EcoTrack Mobile Wireframe - Subscription Plans](./assets/chapter-04/landing-page-ui-design/wireframe-mobile-04-plans.png)

![EcoTrack Mobile Wireframe - Contact and Footer](./assets/chapter-04/landing-page-ui-design/wireframe-mobile-05-contact-footer.png)

Las decisiones planteadas en ambas versiones buscan mantener una jerarquía visual clara, navegación predecible, consistencia entre componentes y adaptación responsive. Asimismo, se consideran elementos orientados a inclusive design como una estructura de encabezados reconocible, labels visibles en los formularios, áreas de interacción apropiadas para dispositivos táctiles y una navegación que no depende exclusivamente del color.

### 4.3.2. Landing Page Mock-up

El Landing Page Mock-up de EcoTrack representa la propuesta visual de alta fidelidad desarrollada a partir de los Wireframes definidos previamente. La propuesta aplica los lineamientos establecidos en las General Style Guidelines y Web Style Guidelines, manteniendo consistencia entre la identidad visual, los componentes de interfaz y la Information Architecture del producto.

El Mock-up fue elaborado en Figma y considera versiones para Desktop Web Browser y Mobile Web Browser. Ambas versiones mantienen la misma estructura de información y funcionalidades, adaptando la distribución de los componentes de acuerdo con el espacio disponible.

La identidad visual de EcoTrack utiliza principalmente tonalidades verdes y teal asociadas con sostenibilidad, tecnología y análisis de información ambiental. Asimismo, se utilizan colores neutros para fondos, superficies y contenido textual, permitiendo mantener una jerarquía visual clara.

Roboto se utiliza como tipografía principal debido a su legibilidad en interfaces digitales. La jerarquía tipográfica diferencia títulos, subtítulos, contenido principal y textos complementarios mediante variaciones de tamaño y peso.

Los componentes visuales, como Buttons, Cards, Form Fields y elementos de navegación, mantienen criterios consistentes de espaciado, bordes, estados y jerarquía visual de acuerdo con el Design System planteado para EcoTrack.

El Navbar incorpora la identidad de EcoTrack, las principales opciones de navegación, una Call To Action y un selector de idioma. English se presenta como idioma predeterminado, mientras que Latin American Spanish se considera como segunda alternativa dentro de la experiencia.

La sección Hero utiliza una composición destacada que presenta la propuesta de valor de EcoTrack junto con una representación visual de la futura interfaz de la plataforma. Esta representación incluye indicadores relacionados con emisiones, Scope 1, Scope 2, Scope 3, tendencias y objetivos de reducción.

Problem & Benefits utiliza elementos visuales y Cards para representar el problema relacionado con la dispersión de información ambiental y los beneficios principales asociados con la centralización y análisis de dicha información.

La sección Features presenta las funcionalidades principales mediante Cards visualmente consistentes. Estas incluyen Emission Registration, Carbon Footprint Calculation, Indicators Dashboard, Reduction Goals y Reports.

Emission Scopes utiliza una composición diferenciada para Scope 1, Scope 2 y Scope 3, permitiendo identificar visualmente cada categoría de emisiones considerada por EcoTrack.

How It Works representa el flujo principal de uso mediante cinco pasos:

`Register Emissions → Calculate Carbon Footprint → Analyze Indicators → Define Reduction Goals → Generate Reports`

La sección Standards presenta GHG Protocol e ISO 14064 como referencias consideradas dentro del dominio de EcoTrack. La propuesta visual evita representar estas referencias como certificaciones o acreditaciones de la plataforma.

Subscription Plans presenta la estructura prevista para las futuras alternativas de suscripción de EcoTrack. Debido a que los nombres, precios y características específicas de los planes todavía no han sido definidos, se utilizan contenidos visuales genéricos que permiten representar la estructura sin establecer condiciones comerciales definitivas.

La sección Contact utiliza un formulario orientado a organizaciones interesadas en obtener información adicional sobre EcoTrack. Los Form Fields mantienen labels visibles y una jerarquía clara para Company Name, Corporate Email, Sector, Phone y Message, además de una opción de consentimiento y la Call To Action `Send Request`.

Finalmente, el Footer utiliza una superficie oscura que contrasta con el contenido principal y agrupa la identidad de EcoTrack, enlaces de navegación, información corporativa y espacios destinados a información legal.

#### Desktop Web Browser

La versión Desktop aprovecha el espacio horizontal para presentar composiciones de múltiples columnas, Cards distribuidas horizontalmente y una mayor separación entre contenido textual y elementos visuales.

![EcoTrack Desktop Mock-up - Hero and Problem](./assets/chapter-04/landing-page-ui-design/mockup-desktop-01-hero-problem.png)

![EcoTrack Desktop Mock-up - Features and Emission Scopes](./assets/chapter-04/landing-page-ui-design/mockup-desktop-02-features-scopes.png)

![EcoTrack Desktop Mock-up - How It Works and Standards](./assets/chapter-04/landing-page-ui-design/mockup-desktop-03-how-standards.png)

![EcoTrack Desktop Mock-up - Plans, Contact and Footer](./assets/chapter-04/landing-page-ui-design/mockup-desktop-04-plans-contact-footer.png)

#### Mobile Web Browser

La versión Mobile conserva la misma identidad visual y arquitectura de información de la versión Desktop, reorganizando los componentes en una estructura vertical.

El Navbar utiliza una configuración compacta, mientras que Cards, funcionalidades, Emission Scopes, Standards y Subscription Plans se presentan de forma apilada.

How It Works adapta el recorrido horizontal de Desktop a una secuencia vertical, facilitando la lectura de los pasos en pantallas pequeñas.

Los Buttons y Form Fields se adaptan al espacio disponible, manteniendo dimensiones apropiadas para interacción táctil y separación suficiente entre elementos interactivos.

![EcoTrack Mobile Mock-up - Hero and Problem](./assets/chapter-04/landing-page-ui-design/mockup-mobile-01-hero-problem.png)

![EcoTrack Mobile Mock-up - Features and Emission Scopes](./assets/chapter-04/landing-page-ui-design/mockup-mobile-02-features-scopes.png)

![EcoTrack Mobile Mock-up - How It Works and Standards](./assets/chapter-04/landing-page-ui-design/mockup-mobile-03-how-standards.png)

![EcoTrack Mobile Mock-up - Subscription Plans](./assets/chapter-04/landing-page-ui-design/mockup-mobile-04-plans.png)

![EcoTrack Mobile Mock-up - Contact and Footer](./assets/chapter-04/landing-page-ui-design/mockup-mobile-05-contact-footer.png)

La propuesta busca mantener una experiencia consistente entre Desktop y Mobile, aplicando la identidad visual de EcoTrack, una jerarquía clara, componentes reutilizables y una distribución responsive que facilite la comprensión y navegación del Landing Page.

## 4.4. Web Applications UX/UI Design

Esta sección presenta la propuesta de UX/UI de la Web Application de EcoTrack. El diseño parte de las User Stories, User Personas, Information Architecture y Style Guidelines definidas previamente, y busca una experiencia consistente para gestionar la información ambiental de las organizaciones.

La Web Application está orientada a responsables de sostenibilidad, responsables de operaciones y administradores de organizaciones, representados por las User Personas Claudia Ramírez y Carlos Mendoza. La propuesta cubre los módulos funcionales de EcoTrack: Dashboard, Emissions, Carbon Footprint, Goals, Reports y Organization.

Los diseños se presentan para **Desktop Web Browser** (1280 × 800) y **Mobile Web Browser** (390 × 844). Ambas versiones mantienen la misma arquitectura de información, componentes reutilizables y estados de interacción para escenarios normales, validaciones, errores y confirmaciones.

Los archivos de diseño están disponibles en Figma:

- [EcoTrack — Web Application UX/UI (Wireframes, Mock-ups y Prototipos)](https://www.figma.com/design/TB5iPC598xAyU2i39VBbMg/EcoTrack-v2---Web-Application-UX-UI?node-id=0-1&t=gxxPBJyA6Zy6hxfJ-1)
- [EcoTrack — Wireflow (FigJam)](https://www.figma.com/board/KnRCrM82jbjkj5sbbRN4aK/EcoTrack---Wireflow?node-id=0-1&t=jpMJm9i2Tcmx1Ras-1)
- [EcoTrack — UserFlow (FigJam)](https://www.figma.com/board/h6dODVz2Fj3s3FKHD5LVW8/EcoTrack---UserFlow?node-id=0-1&t=OgY0GwQk7oLjbyap-1)

### 4.4.1. Web Applications Wireframes

Los Wireframes representan la estructura y organización de las interfaces de EcoTrack, sin elementos de identidad visual. Se elaboraron en escala de grises, con íconos representados como cuadros y datos genéricos (por ejemplo, "00,000 t CO₂e", "Month YYYY" o "name@company.com"), para centrar la evaluación en la disposición del contenido, la jerarquía y la navegación.

Las pantallas se agrupan según los procesos funcionales de la aplicación. Cada grupo reúne los estados de una misma interfaz: formularios vacíos y completos, validaciones, errores y confirmaciones. Así se representa tanto la estructura de las pantallas como el comportamiento esperado ante las acciones del usuario.

#### Desktop Web Browser

##### Authentication

El grupo representa el inicio de sesión y la recuperación de contraseña. La interfaz se centra en una sola tarea: campos de correo y contraseña con labels visibles, una acción principal (**Sign In**) y accesos secundarios para recuperar la contraseña o crear una organización. Se incluyen el estado de validación, el error por credenciales incorrectas, el acceso al Dashboard y los cuatro pasos de recuperación de contraseña.

**User Stories:** US-07, US-08

![Login](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/authentication/login.png)

_Figura 4.1. Wireframe de la pantalla de inicio de sesión._

![Login Validation](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/authentication/login-validation.png)

_Figura 4.2. Wireframe del estado de validación del formulario de inicio de sesión._

![Login Validation Error](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/authentication/login-validation-error.png)

_Figura 4.3. Wireframe del error por credenciales incorrectas._

![Login Success Dashboard](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/authentication/login-success-dashboard.png)

_Figura 4.4. Wireframe del acceso exitoso al Dashboard._

![Forgot Password](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/authentication/forgot-password.png)

_Figura 4.5. Wireframe de la solicitud de recuperación de contraseña._

![Reset Link Sent](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/authentication/reset-link-sent.png)

_Figura 4.6. Wireframe de la confirmación de envío del enlace de recuperación._

![Reset Password](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/authentication/reset-password.png)

_Figura 4.7. Wireframe de la definición de una nueva contraseña._

![Password Reset Success](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/authentication/password-reset-success.png)

_Figura 4.8. Wireframe de la confirmación de contraseña restablecida._

##### Organization Registration

El grupo representa el registro de una nueva organización. Los campos se agrupan en datos de la organización y datos de la cuenta del administrador; los obligatorios se identifican con labels explícitos y los errores se comunican junto al campo que debe corregirse.

**User Stories:** US-06, US-47

![Register Org](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/organization-registration/register-org.png)

_Figura 4.9. Wireframe del formulario inicial de registro de una organización._

![Register Org Validation](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/organization-registration/register-org-validation.png)

_Figura 4.10. Wireframe del formulario de registro con la información ingresada._

![Register Org Validation Error](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/organization-registration/register-org-validation-error.png)

_Figura 4.11. Wireframe de los errores de validación del registro._

![Register Org Success](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/organization-registration/register-org-success.png)

_Figura 4.12. Wireframe de la confirmación del registro de la organización._

##### Organization Management

El grupo representa la consulta y actualización de los datos de la organización. La vista de información se separa del formulario de edición, y las pestañas Overview, Users, Sites & Permissions y Business Units organizan la administración en un solo módulo.

**User Stories:** US-09, US-10

![Org Overview](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/organization-management/org-overview.png)

_Figura 4.13. Wireframe de la información general de la organización._

![Org Edit](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/organization-management/org-edit.png)

_Figura 4.14. Wireframe de la edición de los datos de la organización._

![Org Edit Validation Error](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/organization-management/org-edit-validation-error.png)

_Figura 4.15. Wireframe de los errores de validación durante la edición._

![Org Update Success](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/organization-management/org-update-success.png)

_Figura 4.16. Wireframe de la confirmación de actualización de la organización._

##### Users, Sites and Business Units

El grupo representa la estructura interna de la organización: usuarios con su rol, sedes con sus permisos y unidades de negocio. Permite que cada área registre y consulte únicamente la información que le corresponde.

**User Stories:** US-31 a US-33, US-44

![Users List](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/users-sites-and-business-units/users-list.png)

_Figura 4.17. Wireframe del listado de usuarios de la organización._

![Add User Assign Role](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/users-sites-and-business-units/add-user-assign-role.png)

_Figura 4.18. Wireframe de la invitación de un usuario con asignación de rol y sede._

![Sites Permissions](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/users-sites-and-business-units/sites-permissions.png)

_Figura 4.19. Wireframe de las sedes y sus permisos._

![Business Units](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/users-sites-and-business-units/business-units.png)

_Figura 4.20. Wireframe del listado de unidades de negocio._

![Add Business Unit](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/users-sites-and-business-units/add-business-unit.png)

_Figura 4.21. Wireframe del registro de una unidad de negocio._

##### Emission Registration

El grupo representa el registro y mantenimiento de las fuentes de emisión y sus datos de actividad. Incluye el listado con el resumen por alcance, la búsqueda y los filtros por alcance, periodo y fuente; el formulario de registro con sus validaciones; y el detalle, la edición y la eliminación de cada registro. La asignación del factor de emisión se realiza en Carbon Footprint Calculation.

**User Stories:** US-11 a US-15, US-18, US-19, US-45

![Emissions](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/emission-registration/emissions.png)

_Figura 4.22. Wireframe de listado de registros de emisión con resumen por alcance, búsqueda y filtros._

![Add Emission Empty](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/emission-registration/add-emission-empty.png)

_Figura 4.23. Wireframe de formulario para registrar una fuente de emisión y su dato de actividad._

![Emission Validation Error](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/emission-registration/emission-validation-error.png)

_Figura 4.24. Wireframe de validación de campos obligatorios del formulario._

![Add Emission Completed](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/emission-registration/add-emission-completed.png)

_Figura 4.25. Wireframe de formulario completo antes de guardar._

![Emission Details](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/emission-registration/emission-details.png)

_Figura 4.26. Wireframe de detalle de un registro de emisión._

![Edit Emission](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/emission-registration/edit-emission.png)

_Figura 4.27. Wireframe de edición de un registro de emisión._

![Delete Emission Confirm](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/emission-registration/delete-emission-confirm.png)

_Figura 4.28. Wireframe de confirmación para eliminar un registro de emisión._

##### Data Integration

Cubre la importación masiva de datos de actividad desde un archivo CSV y la gestión de las API keys con las que un sistema externo usa la EcoTrack API. Antes de importar se muestra una revisión con las filas válidas y las filas con errores y su motivo; solo se importan las filas válidas y el resultado queda en el historial.

**User Stories:** US-41, TS-01, TS-02, TS-03

![Import Csv Upload](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/data-integration/import-csv-upload.png)

_Figura 4.29. Wireframe de carga de un archivo CSV con plantilla y columnas requeridas._

![Import Csv Preview](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/data-integration/import-csv-preview.png)

_Figura 4.30. Wireframe de revisión de la importación con filas válidas y filas con errores._

![Import Csv Success](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/data-integration/import-csv-success.png)

_Figura 4.31. Wireframe de resultado de la importación e historial._

![Api Keys](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/data-integration/api-keys.png)

_Figura 4.32. Wireframe de gestión de API keys para sistemas externos._

![Api Key Issued](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/data-integration/api-key-issued.png)

_Figura 4.33. Wireframe de API key creada, mostrada una sola vez._

##### Carbon Footprint Calculation

Muestra los datos de actividad del periodo con el factor de emisión asignado a cada uno y su estado. El cálculo es de todo o nada: si falta algún factor compatible se muestra la lista de pendientes y no se guarda ningún resultado. Con el cálculo completo se presentan los resultados por alcance y el historial de cálculos.

**User Stories:** US-34, US-35, US-36, US-37, US-46

![Carbon Footprint Factors](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/carbon-footprint-calculation/carbon-footprint-factors.png)

_Figura 4.34. Wireframe de datos de actividad del periodo con su factor de emisión y estado._

![Factor Selector](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/carbon-footprint-calculation/factor-selector.png)

_Figura 4.35. Wireframe de selección de un factor de emisión compatible._

![Carbon Footprint Insufficient Data](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/carbon-footprint-calculation/carbon-footprint-insufficient-data.png)

_Figura 4.36. Wireframe de cálculo rechazado con la lista de pendientes._

![Carbon Footprint Results Scope](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/carbon-footprint-calculation/carbon-footprint-results-scope.png)

_Figura 4.37. Wireframe de resultados de la huella por alcance._

![Carbon Footprint History](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/carbon-footprint-calculation/carbon-footprint-history.png)

_Figura 4.38. Wireframe de historial de cálculos de huella._

##### Analytics

El grupo representa el análisis de indicadores: el resumen ambiental, las emisiones por alcance, la comparación entre periodos y la actualización de resultados cuando se registran datos nuevos. Las variaciones se acompañan de flechas y signos (▲/▼), por lo que no dependen solo del color.

**User Stories:** US-16, US-17, US-20, US-26

![Dashboard Environmental Summary](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/analytics/dashboard-environmental-summary.png)

_Figura 4.39. Wireframe del resumen ambiental del Dashboard._

![Dashboard Emissions By Scope](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/analytics/dashboard-emissions-by-scope.png)

_Figura 4.40. Wireframe de las emisiones por alcance._

![Dashboard Period Comparison](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/analytics/dashboard-period-comparison.png)

_Figura 4.41. Wireframe de la comparación de emisiones entre periodos._

![Dashboard Updated Results](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/analytics/dashboard-updated-results.png)

_Figura 4.42. Wireframe de los resultados actualizados tras registrar datos nuevos._

![Reporting Period Comparison](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/analytics/reporting-period-comparison.png)

_Figura 4.43. Wireframe de la comparación de periodos en el módulo de reportes._

##### Report Generation

El grupo representa la generación y descarga de reportes ambientales. Se contemplan la configuración del periodo, la generación exitosa, la consulta de reportes anteriores, la descarga, y el estado informativo cuando el periodo no tiene datos suficientes.

**User Stories:** US-27 a US-30

![Reports Empty](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/report-generation/reports-empty.png)

_Figura 4.44. Wireframe del estado inicial del módulo de reportes._

![Generate Report Empty](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/report-generation/generate-report-empty.png)

_Figura 4.45. Wireframe del formulario inicial para generar un reporte._

![Generate Report Period Selected](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/report-generation/generate-report-period-selected.png)

_Figura 4.46. Wireframe de la configuración del reporte con el periodo seleccionado._

![Generate Report No Data Error](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/report-generation/generate-report-no-data-error.png)

_Figura 4.47. Wireframe del estado informativo de periodo sin datos._

![Generate Report Success](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/report-generation/generate-report-success.png)

_Figura 4.48. Wireframe de la confirmación de generación del reporte._

![Reports Previous Reports](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/report-generation/reports-previous-reports.png)

_Figura 4.49. Wireframe de la consulta de reportes generados anteriormente._

![Report Download Available](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/report-generation/report-download-available.png)

_Figura 4.50. Wireframe del reporte con la descarga disponible._

##### Goal Creation

Representa la creación y gestión de metas de reducción medibles: el listado con los contadores por estado y el avance de cada meta, el formulario con la validación de que el objetivo sea menor que la línea base y la fecha sea futura, y las acciones para editar, cambiar el estado o eliminar una meta.

**User Stories:** US-21, US-22, US-23, US-24, US-25

![Goals List](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/goal-creation/goals-list.png)

_Figura 4.51. Wireframe de listado de metas con avance, planes e iniciativas._

![Create Goal Empty](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/goal-creation/create-goal-empty.png)

_Figura 4.52. Wireframe de formulario para crear una meta de reducción._

![Create Goal Validation Error](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/goal-creation/create-goal-validation-error.png)

_Figura 4.53. Wireframe de validación del valor objetivo frente a la línea base._

![Create Goal Completed](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/goal-creation/create-goal-completed.png)

_Figura 4.54. Wireframe de formulario de meta completo._

![Goals Row Actions](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/goal-creation/goals-row-actions.png)

_Figura 4.55. Wireframe de acciones de una meta: editar, cambiar estado y eliminar._

![Delete Goal Confirm](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/goal-creation/delete-goal-confirm.png)

_Figura 4.56. Wireframe de confirmación para eliminar una meta._

##### Goal Tracking and Reduction Plans

Cubre los planes de reducción de cada meta y sus iniciativas ambientales, con el porcentaje completado de cada plan y el avance de la meta medido con la huella de carbono más reciente.

**User Stories:** US-38, US-39, US-40

![Create Reduction Plan](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/goal-tracking-and-reduction-plans/create-reduction-plan.png)

_Figura 4.57. Wireframe de creación de un plan de reducción._

![Register Initiative](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/goal-tracking-and-reduction-plans/register-initiative.png)

_Figura 4.58. Wireframe de registro de una iniciativa ambiental._

![Reduction Plan Progress](./assets/chapter-04/web-applications-ui-ux/wireframes/desktop/goal-tracking-and-reduction-plans/reduction-plan-progress.png)

_Figura 4.59. Wireframe de avance de la meta y porcentaje completado del plan._

#### Mobile Web Browser

La versión mobile prioriza los procesos del core business: autenticación, registro de emisiones, generación de reportes y consulta de indicadores. El menú lateral se reemplaza por una barra de navegación inferior con los cinco módulos principales, las tablas se convierten en tarjetas apiladas y los formularios ocupan la pantalla completa, con una flecha de regreso.

##### Authentication (Mobile)

**User Stories:** US-07

![Mobile login](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/authentication/m-login.png)

_Figura 4.60. Wireframe del inicio de sesión en mobile._

![Mobile login Validation Error](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/authentication/m-login-validation-error.png)

_Figura 4.61. Wireframe del error por credenciales incorrectas en mobile._

##### Analytics (Mobile)

**User Stories:** US-16, US-17, US-26

![Mobile dashboard](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/analytics/m-dashboard.png)

_Figura 4.62. Wireframe del Dashboard en mobile._

##### Emission Registration (Mobile)

**User Stories:** US-11 a US-13

![Mobile emissions](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/emission-registration/m-emissions.png)

_Figura 4.63. Wireframe del listado de emisiones en tarjetas (mobile)._

![Mobile add Emission Empty](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/emission-registration/m-add-emission-empty.png)

_Figura 4.64. Wireframe del formulario vacío de emisión en mobile._

![Mobile emission Validation Error](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/emission-registration/m-emission-validation-error.png)

_Figura 4.65. Wireframe de los errores de validación de emisión en mobile._

![Mobile add Emission Completed](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/emission-registration/m-add-emission-completed.png)

_Figura 4.66. Wireframe del formulario de emisión completado con factor y estimación en mobile._

![Mobile emissions Success](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/emission-registration/m-emissions-success.png)

_Figura 4.67. Wireframe de la confirmación del registro de emisión en mobile._

##### Report Generation (Mobile)

**User Stories:** US-27 a US-30

![Mobile reports Empty](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/report-generation/m-reports-empty.png)

_Figura 4.68. Wireframe del estado inicial de reportes en mobile._

![Mobile generate Report Period Selected](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/report-generation/m-generate-report-period-selected.png)

_Figura 4.69. Wireframe de la configuración del reporte en mobile._

![Mobile generate Report No Data Error](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/report-generation/m-generate-report-no-data-error.png)

_Figura 4.70. Wireframe del estado de periodo sin datos en mobile._

![Mobile reports Success](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/report-generation/m-reports-success.png)

_Figura 4.71. Wireframe del reporte generado en mobile._

![Mobile report Download Available](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/report-generation/m-report-download-available.png)

_Figura 4.72. Wireframe del resumen y descarga del reporte en mobile._

##### Carbon Footprint Calculation (Mobile)

**User Stories:** US-34, US-35

![Mobile carbon Footprint Initial](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/carbon-footprint-calculation/m-carbon-footprint-initial.png)

_Figura 4.73. Wireframe de los parámetros del cálculo de huella en mobile._

![Mobile carbon Footprint Results Scope](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/carbon-footprint-calculation/m-carbon-footprint-results-scope.png)

_Figura 4.74. Wireframe de los resultados por alcance en mobile._

##### Goal Creation (Mobile)

**User Stories:** US-22

![Mobile goals List](./assets/chapter-04/web-applications-ui-ux/wireframes/mobile/goal-creation/m-goals-list.png)

_Figura 4.75. Wireframe del listado de metas en mobile._

#### Consideraciones de UX/UI

Los Wireframes mantienen una estructura de navegación consistente: en desktop, el menú lateral persistente da acceso a los módulos y el contenido principal se adapta a la tarea; en mobile, la barra inferior cumple la misma función al alcance del pulgar. Los módulos y etiquetas corresponden a la arquitectura de información definida para EcoTrack.

La jerarquía visual diferencia títulos, secciones, información principal y acciones. Los formularios usan labels visibles, agrupan los campos relacionados y comunican los errores junto al campo afectado. Desde el diseño inclusivo, se priorizan textos explícitos para que las acciones y los estados se comprendan sin depender únicamente del color.

### 4.4.2. Web Applications Wireflow Diagrams

Los Wireflow Diagrams representan los recorridos de interacción de cada User Goal de la Web Application. A partir de los Wireframes, muestran la secuencia de pantallas, acciones y decisiones de cada proceso, considerando a la User Persona que lo realiza.

Cada cambio de estado de una pantalla se representa como un nuevo paso del flujo. El happy path se ubica en la fila superior con flechas negras; las rutas alternativas y de error se ubican debajo con flechas rojas. Los rombos representan decisiones del sistema y las tarjetas azules enlazan con otro paso u otro flujo.

#### WF01 — Authentication

**User Goal:** Como usuario registrado, quiero iniciar sesión de forma segura y recuperar mi contraseña si la olvido, para acceder a la información ambiental de mi empresa.

**User Persona:** Claudia Ramírez y Carlos Mendoza · **User Stories:** US-07, US-08

El usuario ingresa su correo y contraseña y selecciona **Sign In**. El sistema verifica primero que los campos estén completos y con formato válido, y luego que las credenciales sean correctas; si ambas condiciones se cumplen, accede al Dashboard. Si faltan datos, el formulario muestra el estado de validación y el usuario vuelve a completarlo; si las credenciales son incorrectas, se muestra el error y puede reintentar. Como ruta alternativa, desde **Forgot password?** solicita el enlace de recuperación, define una nueva contraseña y regresa al inicio de sesión.

![WF01 - Authentication](./assets/chapter-04/web-applications-ui-ux/wireflows/wf01-authentication.png)

_Figura 4.76. Wireflow WF01 — Authentication._

#### WF02 — Organization Registration

**User Goal:** Como responsable de sostenibilidad, quiero registrar mi empresa y crear mi cuenta en EcoTrack, para empezar a gestionar la huella de carbono de mi organización.

**User Persona:** Claudia Ramírez · **User Stories:** US-06, US-47

Desde el inicio de sesión, el usuario selecciona **Create an organization**, completa los datos de la empresa y del administrador y selecciona **Register**. Si todos los campos son válidos, la organización y la cuenta quedan creadas; si no, se muestran los campos con error y el usuario los corrige antes de volver a enviar.

![WF02 - Organization Registration](./assets/chapter-04/web-applications-ui-ux/wireflows/wf02-organization-registration.png)

_Figura 4.77. Wireflow WF02 — Organization Registration._

#### WF03 — Organization Management

**User Goal:** Como responsable de operaciones, quiero consultar y actualizar los datos de mi organización, para mantener la información de la empresa correcta y vigente.

**User Persona:** Carlos Mendoza · **User Stories:** US-09, US-10

El usuario consulta la información de la organización, selecciona **Edit Organization**, modifica los datos y selecciona **Save Changes**. Si los datos son válidos, se guardan y se confirma la actualización; si no, se muestran los errores y vuelve al formulario. También puede cancelar la edición sin guardar cambios.

![WF03 - Organization Management](./assets/chapter-04/web-applications-ui-ux/wireflows/wf03-organization-management.png)

_Figura 4.78. Wireflow WF03 — Organization Management._

#### WF04 — Emission Registration

**User Goal:** Como responsable de sostenibilidad, quiero registrar, consultar, editar y eliminar las fuentes de emisión y sus datos de actividad, para mantener actualizado el inventario de emisiones de mi empresa.

**User Persona:** Claudia Ramírez · **User Stories:** US-11 a US-15, US-18, US-19, US-45

Desde **Emissions**, el usuario selecciona **Add emission** e ingresa la fuente, su tipo, la sede, el alcance, la cantidad, la unidad y el periodo. Si guarda con datos faltantes o inválidos, el formulario marca los campos que debe corregir; con los datos completos el registro se agrega al listado con origen manual. Desde cada fila puede ver el detalle, editar el registro o eliminarlo previa confirmación.

![WF04 - Emission Registration](./assets/chapter-04/web-applications-ui-ux/wireflows/wf04-emission-registration.png)

_Figura 4.79. Wireflow WF04 — Emission Registration._

#### WF05 — Report Generation

**User Goal:** Como responsable de sostenibilidad, quiero generar y descargar reportes de emisiones por periodo, para presentar evidencias a clientes, auditores y gerencia.

**User Persona:** Claudia Ramírez · **User Stories:** US-27 a US-30

Desde **Reports**, el usuario selecciona **Generate Report**, elige el periodo y las secciones, y confirma. Si el periodo tiene datos, el reporte se genera, aparece entre los reportes anteriores y puede descargarse. Si no los tiene, se muestra un estado informativo y el usuario elige otro periodo o registra los datos faltantes en Emissions.

![WF05 - Report Generation](./assets/chapter-04/web-applications-ui-ux/wireflows/wf05-report-generation.png)

_Figura 4.80. Wireflow WF05 — Report Generation._

#### WF06 — Goal Creation and Reduction Plan

**User Goal:** Como responsable de operaciones, quiero crear metas de reducción medibles con su plan de acción y hacer seguimiento a su avance, para cumplir los objetivos ambientales de la empresa.

**User Persona:** Carlos Mendoza · **User Stories:** US-21 a US-25, US-38 a US-40

Desde **Goals**, el usuario selecciona **Create goal** e ingresa el nombre, el indicador, la línea base, el valor objetivo y la fecha objetivo; si el objetivo no es menor que la línea base, el formulario lo indica. Desde cada meta puede agregar un plan de reducción, registrar iniciativas y actualizar su estado, mientras la tarjeta muestra el avance de la meta y el porcentaje completado del plan. El menú de cada meta permite editarla, cambiar su estado o eliminarla con confirmación.

![WF06 - Goal Creation and Reduction Plan](./assets/chapter-04/web-applications-ui-ux/wireflows/wf06-goal-creation-and-reduction-plan.png)

_Figura 4.81. Wireflow WF06 — Goal Creation and Reduction Plan._

#### WF07 — Carbon Footprint Calculation

**User Goal:** Como responsable de operaciones, quiero asignar un factor de emisión compatible a cada dato de actividad y calcular la huella de carbono por alcance y periodo, para conocer el impacto ambiental de la empresa con resultados confiables.

**User Persona:** Carlos Mendoza · **User Stories:** US-34 a US-37, US-46

Desde **Carbon Footprint**, el usuario elige el periodo y revisa los datos de actividad con su factor y estado. Si calcula con registros sin factor, el sistema rechaza el cálculo y muestra la lista de pendientes; después de asignar los factores faltantes, el cálculo se completa y se muestran los resultados por alcance y el historial de cálculos.

![WF07 - Carbon Footprint Calculation](./assets/chapter-04/web-applications-ui-ux/wireflows/wf07-carbon-footprint-calculation.png)

_Figura 4.82. Wireflow WF07 — Carbon Footprint Calculation._

#### WF08 — CSV Data Import and API Keys

**User Goal:** Como responsable de sostenibilidad, quiero importar datos de actividad desde un archivo CSV y conectar sistemas externos con una API key, para no ingresar manualmente grandes volúmenes de información.

**User Persona:** Claudia Ramírez · **User Stories:** US-41, TS-01 a TS-03

Desde **Data Integration**, el usuario descarga la plantilla, sube o arrastra el archivo y revisa la vista previa con las filas válidas y las filas con errores y su motivo. Al importar, solo se registran las filas válidas y el resultado se agrega al historial. En la pestaña **API keys** puede crear una clave, que se muestra una sola vez, y revocarla cuando ya no se use.

![WF08 - CSV Data Import and API Keys](./assets/chapter-04/web-applications-ui-ux/wireflows/wf08-csv-data-import.png)

_Figura 4.83. Wireflow WF08 — CSV Data Import and API Keys._

#### WF09 — Period Comparison and Indicators

**User Goal:** Como responsable de operaciones, quiero comparar las emisiones entre periodos y revisar los indicadores por alcance, para presentar a gerencia la evolución del desempeño ambiental.

**User Persona:** Carlos Mendoza · **User Stories:** US-16, US-17, US-20, US-26

Desde el Dashboard, el usuario abre la comparación de periodos (por ejemplo, Q1 2026 vs Q2 2026), revisa el resumen ambiental (+5.5 %) y las emisiones por alcance. Desde ahí puede pasar a Reports para generar un reporte comparativo. Cuando se registran datos nuevos, los indicadores se recalculan y el usuario puede volver a comparar.

![WF09 - Period Comparison and Indicators](./assets/chapter-04/web-applications-ui-ux/wireflows/wf09-period-comparison-and-indicators.png)

_Figura 4.84. Wireflow WF09 — Period Comparison and Indicators._

#### WF10 — Organization Structure and Users

**User Goal:** Como administradora, quiero gestionar las unidades de negocio, los usuarios y sus permisos por sede, para que cada área registre y consulte solo la información que le corresponde.

**User Persona:** Claudia Ramírez (administradora) · **User Stories:** US-31 a US-33, US-44

Desde Organization, la administradora abre **Business Units**, registra una nueva unidad y, si el nombre es válido, la unidad aparece en el listado. En **Users** invita a un usuario indicando su correo, rol y sede; en **Sites & Permissions** revisa los permisos de cada sede.

![WF10 - Organization Structure and Users](./assets/chapter-04/web-applications-ui-ux/wireflows/wf10-organization-structure-and-users.png)

_Figura 4.85. Wireflow WF10 — Organization Structure and Users._

### 4.4.3. Web Applications Mock-ups

Los Mock-ups aplican sobre los Wireframes la identidad visual de EcoTrack definida en las Style Guidelines y Web Style Guidelines. Todas las pantallas usan un mismo set de datos de ejemplo de la empresa ficticia Andina Export S.A.C. (periodo Q2 2026, 25,470 t CO₂e en total), lo que mantiene la coherencia entre pantallas y flujos.

#### Design System

- **Color:** verde primario (#2E7D32 y #388E3C en botones) para acciones principales y estados activos; verde claro (#E8F5E9 / #C8E6C9) para mensajes informativos y de éxito; teal (#009688) para enlaces; rojo (#F44336) para errores y acciones destructivas; naranja (#FF9800) para advertencias; y textos en #263238, #455A64 y #90A4AE según su jerarquía.
- **Tipografía:** Roboto, con títulos en Bold, labels y botones en Medium, y contenido en Regular.
- **Componentes:** menú lateral y barra de navegación inferior, botones primarios y secundarios, campos de formulario con label, tarjetas, tablas, chips de alcance y de estado, banners de éxito y error, diálogos de confirmación y menús de acciones (⋯).
- **Forma y espaciado:** esquinas redondeadas de 8 px en controles y de 12 px en tarjetas, bordes #E2E8EA y fondo #F8FAFB.

#### Principios de diseño aplicados

- **Consistencia:** el menú, los botones, los formularios y los mensajes se comportan igual en todos los módulos.
- **Jerarquía visual:** cada pantalla tiene un título, una acción principal destacada y acciones secundarias de menor peso.
- **Retroalimentación:** toda operación termina en un estado visible: error junto al campo, banner de éxito o estado informativo.
- **Prevención de errores:** las acciones destructivas usan un botón rojo y piden confirmación; el formulario de emisión muestra la estimación antes de guardar.
- **Significado del color:** las reducciones de emisiones se muestran en verde y los aumentos en rojo, siempre acompañados de flechas y signos (▲/▼).

#### Diseño inclusivo y arquitectura de información

Los campos tienen labels visibles e indicadores de obligatoriedad, los errores se expresan con texto además del color, y los controles en mobile tienen una altura mínima de 48 px para facilitar la interacción táctil. La navegación refleja los seis módulos de la arquitectura de información (Dashboard, Emissions, Carbon Footprint, Goals, Reports y Organization), con el ítem activo resaltado para que el usuario sepa en qué sección se encuentra.

#### Desktop Web Browser

##### Authentication

**User Stories:** US-07, US-08

![Login Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/authentication/login.png)

_Figura 4.86. Mock-up de la pantalla de inicio de sesión._

![Login Validation Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/authentication/login-validation.png)

_Figura 4.87. Mock-up del estado de validación del formulario de inicio de sesión._

![Login Validation Error Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/authentication/login-validation-error.png)

_Figura 4.88. Mock-up del error por credenciales incorrectas._

![Login Success Dashboard Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/authentication/login-success-dashboard.png)

_Figura 4.89. Mock-up del acceso exitoso al Dashboard._

![Forgot Password Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/authentication/forgot-password.png)

_Figura 4.90. Mock-up de la solicitud de recuperación de contraseña._

![Reset Link Sent Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/authentication/reset-link-sent.png)

_Figura 4.91. Mock-up de la confirmación de envío del enlace de recuperación._

![Reset Password Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/authentication/reset-password.png)

_Figura 4.92. Mock-up de la definición de una nueva contraseña._

![Password Reset Success Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/authentication/password-reset-success.png)

_Figura 4.93. Mock-up de la confirmación de contraseña restablecida._

##### Organization Registration

**User Stories:** US-06, US-47

![Register Org Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/organization-registration/register-org.png)

_Figura 4.94. Mock-up del formulario inicial de registro de una organización._

![Register Org Validation Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/organization-registration/register-org-validation.png)

_Figura 4.95. Mock-up del formulario de registro con la información ingresada._

![Register Org Validation Error Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/organization-registration/register-org-validation-error.png)

_Figura 4.96. Mock-up de los errores de validación del registro._

![Register Org Success Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/organization-registration/register-org-success.png)

_Figura 4.97. Mock-up de la confirmación del registro de la organización._

##### Organization Management

**User Stories:** US-09, US-10

![Org Overview Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/organization-management/org-overview.png)

_Figura 4.98. Mock-up de la información general de la organización._

![Org Edit Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/organization-management/org-edit.png)

_Figura 4.99. Mock-up de la edición de los datos de la organización._

![Org Edit Validation Error Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/organization-management/org-edit-validation-error.png)

_Figura 4.100. Mock-up de los errores de validación durante la edición._

![Org Update Success Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/organization-management/org-update-success.png)

_Figura 4.101. Mock-up de la confirmación de actualización de la organización._

##### Users, Sites and Business Units

**User Stories:** US-31 a US-33, US-44

![Users List Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/users-sites-and-business-units/users-list.png)

_Figura 4.102. Mock-up del listado de usuarios de la organización._

![Add User Assign Role Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/users-sites-and-business-units/add-user-assign-role.png)

_Figura 4.103. Mock-up de la invitación de un usuario con asignación de rol y sede._

![Sites Permissions Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/users-sites-and-business-units/sites-permissions.png)

_Figura 4.104. Mock-up de las sedes y sus permisos._

![Business Units Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/users-sites-and-business-units/business-units.png)

_Figura 4.105. Mock-up del listado de unidades de negocio._

![Add Business Unit Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/users-sites-and-business-units/add-business-unit.png)

_Figura 4.106. Mock-up del registro de una unidad de negocio._

##### Emission Registration

El grupo representa el registro y mantenimiento de las fuentes de emisión y sus datos de actividad. Incluye el listado con el resumen por alcance, la búsqueda y los filtros por alcance, periodo y fuente; el formulario de registro con sus validaciones; y el detalle, la edición y la eliminación de cada registro. La asignación del factor de emisión se realiza en Carbon Footprint Calculation.

**User Stories:** US-11 a US-15, US-18, US-19, US-45

![Emissions Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/emission-registration/emissions.png)

_Figura 4.107. Mock-up de listado de registros de emisión con resumen por alcance, búsqueda y filtros._

![Add Emission Empty Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/emission-registration/add-emission-empty.png)

_Figura 4.108. Mock-up de formulario para registrar una fuente de emisión y su dato de actividad._

![Emission Validation Error Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/emission-registration/emission-validation-error.png)

_Figura 4.109. Mock-up de validación de campos obligatorios del formulario._

![Add Emission Completed Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/emission-registration/add-emission-completed.png)

_Figura 4.110. Mock-up de formulario completo antes de guardar._

![Emission Details Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/emission-registration/emission-details.png)

_Figura 4.111. Mock-up de detalle de un registro de emisión._

![Edit Emission Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/emission-registration/edit-emission.png)

_Figura 4.112. Mock-up de edición de un registro de emisión._

![Delete Emission Confirm Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/emission-registration/delete-emission-confirm.png)

_Figura 4.113. Mock-up de confirmación para eliminar un registro de emisión._

##### Data Integration

Cubre la importación masiva de datos de actividad desde un archivo CSV y la gestión de las API keys con las que un sistema externo usa la EcoTrack API. Antes de importar se muestra una revisión con las filas válidas y las filas con errores y su motivo; solo se importan las filas válidas y el resultado queda en el historial.

**User Stories:** US-41, TS-01, TS-02, TS-03

![Import Csv Upload Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/data-integration/import-csv-upload.png)

_Figura 4.114. Mock-up de carga de un archivo CSV con plantilla y columnas requeridas._

![Import Csv Preview Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/data-integration/import-csv-preview.png)

_Figura 4.115. Mock-up de revisión de la importación con filas válidas y filas con errores._

![Import Csv Success Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/data-integration/import-csv-success.png)

_Figura 4.116. Mock-up de resultado de la importación e historial._

![Api Keys Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/data-integration/api-keys.png)

_Figura 4.117. Mock-up de gestión de API keys para sistemas externos._

![Api Key Issued Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/data-integration/api-key-issued.png)

_Figura 4.118. Mock-up de API key creada, mostrada una sola vez._

##### Carbon Footprint Calculation

Muestra los datos de actividad del periodo con el factor de emisión asignado a cada uno y su estado. El cálculo es de todo o nada: si falta algún factor compatible se muestra la lista de pendientes y no se guarda ningún resultado. Con el cálculo completo se presentan los resultados por alcance y el historial de cálculos.

**User Stories:** US-34, US-35, US-36, US-37, US-46

![Carbon Footprint Factors Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/carbon-footprint-calculation/carbon-footprint-factors.png)

_Figura 4.119. Mock-up de datos de actividad del periodo con su factor de emisión y estado._

![Factor Selector Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/carbon-footprint-calculation/factor-selector.png)

_Figura 4.120. Mock-up de selección de un factor de emisión compatible._

![Carbon Footprint Insufficient Data Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/carbon-footprint-calculation/carbon-footprint-insufficient-data.png)

_Figura 4.121. Mock-up de cálculo rechazado con la lista de pendientes._

![Carbon Footprint Results Scope Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/carbon-footprint-calculation/carbon-footprint-results-scope.png)

_Figura 4.122. Mock-up de resultados de la huella por alcance._

![Carbon Footprint History Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/carbon-footprint-calculation/carbon-footprint-history.png)

_Figura 4.123. Mock-up de historial de cálculos de huella._

##### Analytics

**User Stories:** US-16, US-17, US-20, US-26

![Dashboard Environmental Summary Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/analytics/dashboard-environmental-summary.png)

_Figura 4.124. Mock-up del resumen ambiental del Dashboard._

![Dashboard Emissions By Scope Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/analytics/dashboard-emissions-by-scope.png)

_Figura 4.125. Mock-up de las emisiones por alcance._

![Dashboard Period Comparison Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/analytics/dashboard-period-comparison.png)

_Figura 4.126. Mock-up de la comparación de emisiones entre periodos._

![Dashboard Updated Results Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/analytics/dashboard-updated-results.png)

_Figura 4.127. Mock-up de los resultados actualizados tras registrar datos nuevos._

![Reporting Period Comparison Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/analytics/reporting-period-comparison.png)

_Figura 4.128. Mock-up de la comparación de periodos en el módulo de reportes._

##### Report Generation

**User Stories:** US-27 a US-30

![Reports Empty Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/report-generation/reports-empty.png)

_Figura 4.129. Mock-up del estado inicial del módulo de reportes._

![Generate Report Empty Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/report-generation/generate-report-empty.png)

_Figura 4.130. Mock-up del formulario inicial para generar un reporte._

![Generate Report Period Selected Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/report-generation/generate-report-period-selected.png)

_Figura 4.131. Mock-up de la configuración del reporte con el periodo seleccionado._

![Generate Report No Data Error Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/report-generation/generate-report-no-data-error.png)

_Figura 4.132. Mock-up del estado informativo de periodo sin datos._

![Generate Report Success Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/report-generation/generate-report-success.png)

_Figura 4.133. Mock-up de la confirmación de generación del reporte._

![Reports Previous Reports Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/report-generation/reports-previous-reports.png)

_Figura 4.134. Mock-up de la consulta de reportes generados anteriormente._

![Report Download Available Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/report-generation/report-download-available.png)

_Figura 4.135. Mock-up del reporte con la descarga disponible._

##### Goal Creation

Representa la creación y gestión de metas de reducción medibles: el listado con los contadores por estado y el avance de cada meta, el formulario con la validación de que el objetivo sea menor que la línea base y la fecha sea futura, y las acciones para editar, cambiar el estado o eliminar una meta.

**User Stories:** US-21, US-22, US-23, US-24, US-25

![Goals List Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/goal-creation/goals-list.png)

_Figura 4.136. Mock-up de listado de metas con avance, planes e iniciativas._

![Create Goal Empty Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/goal-creation/create-goal-empty.png)

_Figura 4.137. Mock-up de formulario para crear una meta de reducción._

![Create Goal Validation Error Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/goal-creation/create-goal-validation-error.png)

_Figura 4.138. Mock-up de validación del valor objetivo frente a la línea base._

![Create Goal Completed Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/goal-creation/create-goal-completed.png)

_Figura 4.139. Mock-up de formulario de meta completo._

![Goals Row Actions Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/goal-creation/goals-row-actions.png)

_Figura 4.140. Mock-up de acciones de una meta: editar, cambiar estado y eliminar._

![Delete Goal Confirm Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/goal-creation/delete-goal-confirm.png)

_Figura 4.141. Mock-up de confirmación para eliminar una meta._

##### Goal Tracking and Reduction Plans

Cubre los planes de reducción de cada meta y sus iniciativas ambientales, con el porcentaje completado de cada plan y el avance de la meta medido con la huella de carbono más reciente.

**User Stories:** US-38, US-39, US-40

![Create Reduction Plan Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/goal-tracking-and-reduction-plans/create-reduction-plan.png)

_Figura 4.142. Mock-up de creación de un plan de reducción._

![Register Initiative Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/goal-tracking-and-reduction-plans/register-initiative.png)

_Figura 4.143. Mock-up de registro de una iniciativa ambiental._

![Reduction Plan Progress Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/desktop/goal-tracking-and-reduction-plans/reduction-plan-progress.png)

_Figura 4.144. Mock-up de avance de la meta y porcentaje completado del plan._

#### Mobile Web Browser

La versión mobile aplica el mismo Design System mediante componentes reutilizables: barra superior, barra de página con regreso, navegación inferior, botones y tarjeta de emisión.

![Mobile Components](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/mobile-components.png)

_Figura 4.145. Componentes reutilizables de la versión mobile._

##### Authentication (Mobile)

**User Stories:** US-07

![Mobile login Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/authentication/m-login.png)

_Figura 4.146. Mock-up del inicio de sesión en mobile._

![Mobile login Validation Error Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/authentication/m-login-validation-error.png)

_Figura 4.147. Mock-up del error por credenciales incorrectas en mobile._

##### Analytics (Mobile)

**User Stories:** US-16, US-17, US-26

![Mobile dashboard Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/analytics/m-dashboard.png)

_Figura 4.148. Mock-up del Dashboard en mobile._

##### Emission Registration (Mobile)

**User Stories:** US-11 a US-13

![Mobile emissions Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/emission-registration/m-emissions.png)

_Figura 4.149. Mock-up del listado de emisiones en tarjetas (mobile)._

![Mobile add Emission Empty Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/emission-registration/m-add-emission-empty.png)

_Figura 4.150. Mock-up del formulario vacío de emisión en mobile._

![Mobile emission Validation Error Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/emission-registration/m-emission-validation-error.png)

_Figura 4.151. Mock-up de los errores de validación de emisión en mobile._

![Mobile add Emission Completed Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/emission-registration/m-add-emission-completed.png)

_Figura 4.152. Mock-up del formulario de emisión completado con factor y estimación en mobile._

![Mobile emissions Success Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/emission-registration/m-emissions-success.png)

_Figura 4.153. Mock-up de la confirmación del registro de emisión en mobile._

##### Report Generation (Mobile)

**User Stories:** US-27 a US-30

![Mobile reports Empty Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/report-generation/m-reports-empty.png)

_Figura 4.154. Mock-up del estado inicial de reportes en mobile._

![Mobile generate Report Period Selected Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/report-generation/m-generate-report-period-selected.png)

_Figura 4.155. Mock-up de la configuración del reporte en mobile._

![Mobile generate Report No Data Error Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/report-generation/m-generate-report-no-data-error.png)

_Figura 4.156. Mock-up del estado de periodo sin datos en mobile._

![Mobile reports Success Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/report-generation/m-reports-success.png)

_Figura 4.157. Mock-up del reporte generado en mobile._

![Mobile report Download Available Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/report-generation/m-report-download-available.png)

_Figura 4.158. Mock-up del resumen y descarga del reporte en mobile._

##### Carbon Footprint Calculation (Mobile)

**User Stories:** US-34, US-35

![Mobile carbon Footprint Initial Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/carbon-footprint-calculation/m-carbon-footprint-initial.png)

_Figura 4.159. Mock-up de los parámetros del cálculo de huella en mobile._

![Mobile carbon Footprint Results Scope Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/carbon-footprint-calculation/m-carbon-footprint-results-scope.png)

_Figura 4.160. Mock-up de los resultados por alcance en mobile._

##### Goal Creation (Mobile)

**User Stories:** US-22

![Mobile goals List Mock-up](./assets/chapter-04/web-applications-ui-ux/mock-ups/mobile/goal-creation/m-goals-list.png)

_Figura 4.161. Mock-up del listado de metas en mobile._

### 4.4.4. Web Applications User Flow Diagrams

Los User Flow Diagrams representan, con los Mock-ups de alta fidelidad, los recorridos que siguen los usuarios para cumplir cada User Goal. Son consistentes con los Wireflows de la sección 4.4.2: mantienen las mismas pantallas y ramas, y agregan la descripción de las condiciones que el sistema evalúa en cada decisión.

Cada diagrama identifica el **happy path** (fila superior, flechas negras), los **unhappy paths** y las **rutas alternativas** (filas inferiores, flechas rojas). Las notas naranjas describen la condición evaluada en cada rombo, y las etiquetas de las flechas rojas indican qué condición no se cumplió.

#### UF01 — Authentication

**User Goal:** Como usuario registrado, quiero iniciar sesión de forma segura y recuperar mi contraseña si la olvido, para acceder a la información ambiental de mi empresa.

**User Persona:** Claudia Ramírez y Carlos Mendoza · **User Stories:** US-07, US-08

El usuario ingresa su correo y contraseña y selecciona **Sign In**. El sistema verifica primero que los campos estén completos y con formato válido, y luego que las credenciales sean correctas; si ambas condiciones se cumplen, accede al Dashboard. Si faltan datos, el formulario muestra el estado de validación y el usuario vuelve a completarlo; si las credenciales son incorrectas, se muestra el error y puede reintentar. Como ruta alternativa, desde **Forgot password?** solicita el enlace de recuperación, define una nueva contraseña y regresa al inicio de sesión.

**Condiciones evaluadas:**

- **Fields complete and valid?** Se cumple cuando el correo tiene un formato válido (nombre@dominio.com) y la contraseña no está vacía.
- **Credentials correct?** Se cumple cuando el correo está registrado y la contraseña coincide con la de la cuenta.

**Unhappy paths:** campos vacíos o con formato inválido (regresa al formulario) y credenciales incorrectas (reintenta desde el login).

**Rutas alternativas:** recuperación de contraseña en cuatro pasos.

![UF01 - Authentication](./assets/chapter-04/web-applications-ui-ux/user-flows/uf01-authentication.png)

_Figura 4.162. User Flow Diagram UF01 — Authentication._

#### UF02 — Organization Registration

**User Goal:** Como responsable de sostenibilidad, quiero registrar mi empresa y crear mi cuenta en EcoTrack, para empezar a gestionar la huella de carbono de mi organización.

**User Persona:** Claudia Ramírez · **User Stories:** US-06, US-47

Desde el inicio de sesión, el usuario selecciona **Create an organization**, completa los datos de la empresa y del administrador y selecciona **Register**. Si todos los campos son válidos, la organización y la cuenta quedan creadas; si no, se muestran los campos con error y el usuario los corrige antes de volver a enviar.

**Condiciones evaluadas:**

- **All fields valid?** Se cumple cuando todos los campos obligatorios están completos, el correo corporativo tiene formato válido y las contraseñas coinciden.

**Unhappy paths:** datos faltantes o inválidos (regresa al formulario con los campos marcados).

![UF02 - Organization Registration](./assets/chapter-04/web-applications-ui-ux/user-flows/uf02-organization-registration.png)

_Figura 4.163. User Flow Diagram UF02 — Organization Registration._

#### UF03 — Organization Management

**User Goal:** Como responsable de operaciones, quiero consultar y actualizar los datos de mi organización, para mantener la información de la empresa correcta y vigente.

**User Persona:** Carlos Mendoza · **User Stories:** US-09, US-10

El usuario consulta la información de la organización, selecciona **Edit Organization**, modifica los datos y selecciona **Save Changes**. Si los datos son válidos, se guardan y se confirma la actualización; si no, se muestran los errores y vuelve al formulario. También puede cancelar la edición sin guardar cambios.

**Condiciones evaluadas:**

- **Valid data?** Se cumple cuando los campos obligatorios están completos y con formato válido (correo, teléfono, dirección).

**Unhappy paths:** datos vacíos o inválidos (regresa al formulario).

**Rutas alternativas:** cancelar la edición sin guardar.

![UF03 - Organization Management](./assets/chapter-04/web-applications-ui-ux/user-flows/uf03-organization-management.png)

_Figura 4.164. User Flow Diagram UF03 — Organization Management._

#### UF04 — Emission Registration

**User Goal:** Como responsable de sostenibilidad, quiero registrar, consultar, editar y eliminar las fuentes de emisión y sus datos de actividad, para mantener actualizado el inventario de emisiones de mi empresa.

**User Persona:** Claudia Ramírez · **User Stories:** US-11 a US-15, US-18, US-19, US-45

Desde **Emissions**, el usuario selecciona **Add emission** e ingresa la fuente, su tipo, la sede, el alcance, la cantidad, la unidad y el periodo. Si guarda con datos faltantes o inválidos, el formulario marca los campos que debe corregir; con los datos completos el registro se agrega al listado con origen manual. Desde cada fila puede ver el detalle, editar el registro o eliminarlo previa confirmación.

**Condiciones evaluadas:**

- **Valid data?** Se cumple cuando la fuente, su tipo, la sede, el alcance, la unidad, el periodo (AAAA-MM) y una cantidad mayor que cero están completos.
- **Change it?** El usuario decide si edita o elimina un registro existente.

**Unhappy paths:** campo obligatorio vacío, cantidad no positiva o periodo inválido (regresa al formulario).

**Rutas alternativas:** ver el detalle de un registro; editarlo; eliminarlo con confirmación; buscar y filtrar por alcance, periodo y fuente.

![UF04 - Emission Registration](./assets/chapter-04/web-applications-ui-ux/user-flows/uf04-emission-registration.png)

_Figura 4.165. User Flow Diagram UF04 — Emission Registration._

#### UF05 — Report Generation

**User Goal:** Como responsable de sostenibilidad, quiero generar y descargar reportes de emisiones por periodo, para presentar evidencias a clientes, auditores y gerencia.

**User Persona:** Claudia Ramírez · **User Stories:** US-27 a US-30

Desde **Reports**, el usuario selecciona **Generate Report**, elige el periodo y las secciones, y confirma. Si el periodo tiene datos, el reporte se genera, aparece entre los reportes anteriores y puede descargarse. Si no los tiene, se muestra un estado informativo y el usuario elige otro periodo o registra los datos faltantes en Emissions.

**Condiciones evaluadas:**

- **Data available for the period?** Se cumple cuando el periodo seleccionado (por ejemplo, Q2 2026) tiene registros de actividad para todas las fuentes.

**Unhappy paths:** periodo sin datos (elige otro periodo o va a registrar los datos faltantes).

![UF05 - Report Generation](./assets/chapter-04/web-applications-ui-ux/user-flows/uf05-report-generation.png)

_Figura 4.166. User Flow Diagram UF05 — Report Generation._

#### UF06 — Goal Creation and Reduction Plan

**User Goal:** Como responsable de operaciones, quiero crear metas de reducción medibles con su plan de acción y hacer seguimiento a su avance, para cumplir los objetivos ambientales de la empresa.

**User Persona:** Carlos Mendoza · **User Stories:** US-21 a US-25, US-38 a US-40

Desde **Goals**, el usuario selecciona **Create goal** e ingresa el nombre, el indicador, la línea base, el valor objetivo y la fecha objetivo; si el objetivo no es menor que la línea base, el formulario lo indica. Desde cada meta puede agregar un plan de reducción, registrar iniciativas y actualizar su estado, mientras la tarjeta muestra el avance de la meta y el porcentaje completado del plan. El menú de cada meta permite editarla, cambiar su estado o eliminarla con confirmación.

**Condiciones evaluadas:**

- **Target lower than baseline and future date?** El valor objetivo debe ser menor que la línea base y la fecha objetivo debe ser futura.
- **Goal status changes?** El usuario marca la meta como activa, en riesgo o cumplida según su avance.

**Unhappy paths:** objetivo mayor o igual que la línea base, o fecha pasada (regresa al formulario).

**Rutas alternativas:** editar la meta; eliminarla con sus planes e iniciativas; eliminar un plan o una iniciativa.

![UF06 - Goal Creation and Reduction Plan](./assets/chapter-04/web-applications-ui-ux/user-flows/uf06-goal-creation-and-reduction-plan.png)

_Figura 4.167. User Flow Diagram UF06 — Goal Creation and Reduction Plan._

#### UF07 — Carbon Footprint Calculation

**User Goal:** Como responsable de operaciones, quiero asignar un factor de emisión compatible a cada dato de actividad y calcular la huella de carbono por alcance y periodo, para conocer el impacto ambiental de la empresa con resultados confiables.

**User Persona:** Carlos Mendoza · **User Stories:** US-34 a US-37, US-46

Desde **Carbon Footprint**, el usuario elige el periodo y revisa los datos de actividad con su factor y estado. Si calcula con registros sin factor, el sistema rechaza el cálculo y muestra la lista de pendientes; después de asignar los factores faltantes, el cálculo se completa y se muestran los resultados por alcance y el historial de cálculos.

**Condiciones evaluadas:**

- **Every record has a compatible factor?** Cada dato de actividad del periodo debe tener asignado un factor con su mismo alcance y unidad.

**Unhappy paths:** cálculo rechazado por datos sin factor; el sistema lista los pendientes y no guarda resultados.

**Rutas alternativas:** cambiar el factor de un registro; consultar otro periodo; revisar el historial de cálculos.

![UF07 - Carbon Footprint Calculation](./assets/chapter-04/web-applications-ui-ux/user-flows/uf07-carbon-footprint-calculation.png)

_Figura 4.168. User Flow Diagram UF07 — Carbon Footprint Calculation._

#### UF08 — CSV Data Import and API Keys

**User Goal:** Como responsable de sostenibilidad, quiero importar datos de actividad desde un archivo CSV y conectar sistemas externos con una API key, para no ingresar manualmente grandes volúmenes de información.

**User Persona:** Claudia Ramírez · **User Stories:** US-41, TS-01 a TS-03

Desde **Data Integration**, el usuario descarga la plantilla, sube o arrastra el archivo y revisa la vista previa con las filas válidas y las filas con errores y su motivo. Al importar, solo se registran las filas válidas y el resultado se agrega al historial. En la pestaña **API keys** puede crear una clave, que se muestra una sola vez, y revocarla cuando ya no se use.

**Condiciones evaluadas:**

- **.csv, not empty, up to 1 MB?** Se valida en la aplicación antes de enviar el archivo.
- **Required structure?** La primera fila debe ser `emissionSourceId, period, quantity, unit`; si no, no se importa nada.
- **Import?** El usuario confirma la importación de las filas válidas o cancela.

**Unhappy paths:** archivo que no es CSV, vacío o demasiado grande; estructura incorrecta; filas con errores, que se omiten indicando su motivo.

**Rutas alternativas:** descargar la plantilla con las fuentes de la organización; crear o revocar una API key para un sistema externo.

![UF08 - CSV Data Import and API Keys](./assets/chapter-04/web-applications-ui-ux/user-flows/uf08-csv-data-import.png)

_Figura 4.169. User Flow Diagram UF08 — CSV Data Import and API Keys._

#### UF09 — Period Comparison and Indicators

**User Goal:** Como responsable de operaciones, quiero comparar las emisiones entre periodos y revisar los indicadores por alcance, para presentar a gerencia la evolución del desempeño ambiental.

**User Persona:** Carlos Mendoza · **User Stories:** US-16, US-17, US-20, US-26

Desde el Dashboard, el usuario abre la comparación de periodos (por ejemplo, Q1 2026 vs Q2 2026), revisa el resumen ambiental (+5.5 %) y las emisiones por alcance. Desde ahí puede pasar a Reports para generar un reporte comparativo. Cuando se registran datos nuevos, los indicadores se recalculan y el usuario puede volver a comparar.

**Condiciones evaluadas:**

- **Both periods have data?** Se cumple cuando los dos periodos comparados tienen emisiones registradas.

**Unhappy paths:** periodo sin datos (redirige al registro de emisiones).

**Rutas alternativas:** indicadores recalculados con datos nuevos; reporte comparativo en Reports.

![UF09 - Period Comparison and Indicators](./assets/chapter-04/web-applications-ui-ux/user-flows/uf09-period-comparison-and-indicators.png)

_Figura 4.170. User Flow Diagram UF09 — Period Comparison and Indicators._

#### UF10 — Organization Structure and Users

**User Goal:** Como administradora, quiero gestionar las unidades de negocio, los usuarios y sus permisos por sede, para que cada área registre y consulte solo la información que le corresponde.

**User Persona:** Claudia Ramírez (administradora) · **User Stories:** US-31 a US-33, US-44

Desde Organization, la administradora abre **Business Units**, registra una nueva unidad y, si el nombre es válido, la unidad aparece en el listado. En **Users** invita a un usuario indicando su correo, rol y sede; en **Sites & Permissions** revisa los permisos de cada sede.

**Condiciones evaluadas:**

- **Valid data?** Se cumple cuando el nombre de la unidad no está vacío ni repetido (por ejemplo, Operations, Logistics, Production, Administration).
- **Valid email and role?** Se cumple cuando el correo tiene formato válido, no está registrado y tiene un rol asignado.

**Unhappy paths:** nombre de unidad vacío o repetido; correo inválido o sin rol (regresan al formulario).

**Rutas alternativas:** invitar usuario con rol; consultar sedes y permisos.

![UF10 - Organization Structure and Users](./assets/chapter-04/web-applications-ui-ux/user-flows/uf10-organization-structure-and-users.png)

_Figura 4.171. User Flow Diagram UF10 — Organization Structure and Users._

## 4.5. Web Applications Prototyping

Los prototipos interactivos de EcoTrack se construyeron en Figma sobre los Mock-ups, para **Desktop Web Browser** y **Mobile Web Browser**. Las interacciones siguen los paths de los User Flow Diagrams, de modo que cada happy path y unhappy path puede recorrerse en el prototipo.

**Criterios de interacción**

- **Navegación global persistente:** en desktop, el menú lateral conecta los seis módulos desde cualquier pantalla; en mobile, la barra inferior conecta los cinco módulos principales. Esto reproduce el sistema de navegación definido en la arquitectura de información.
- **Una acción principal por estado:** el botón principal de cada pantalla (Sign In, Save Entry, Generate Report, Save Goal, Calculate Footprint) lleva al siguiente estado del flujo.
- **Unhappy paths integrados:** al guardar un formulario vacío se muestra su estado de error, y al seleccionar el campo se avanza al formulario completo. Los errores sin un disparador natural (por ejemplo, credenciales incorrectas o datos de actividad insuficientes) tienen su propio punto de inicio.
- **Acciones contextuales:** los menús ⋯ abren las acciones de cada registro (editar, eliminar, actualizar estado); los diálogos de confirmación permiten confirmar o cancelar, y **Cancel** regresa al estado anterior.
- **Transiciones:** _Dissolve_ de 200 ms en desktop y _Smart Animate_ de 250 ms en mobile, para que el cambio de estado se perciba sin distraer.
- **Puntos de inicio por flujo:** el prototipo desktop tiene 13 flow starting points (uno por User Flow y los unhappy paths que los requieren) y el prototipo mobile tiene 6.

![Desktop Prototype](./assets/chapter-04/web-applications-ui-ux/prototype/desktop-prototype.png)

_Figura 4.172. Conexiones del prototipo interactivo para Desktop Web Browser._

![Mobile Prototype](./assets/chapter-04/web-applications-ui-ux/prototype/mobile-prototype.png)

_Figura 4.173. Conexiones del prototipo interactivo para Mobile Web Browser._

**Prototipos en Figma:**

- [Prototipo Desktop Web Browser](https://www.figma.com/proto/TB5iPC598xAyU2i39VBbMg/EcoTrack-v1---Web-Application-UX-UI?node-id=2166-5323&p=f&viewport=251%2C75%2C0.05&t=lM3GWZHdfF9Utsh3-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=2166%3A5323&page-id=2136%3A2)
- [Prototipo Mobile Web Browser](https://www.figma.com/proto/TB5iPC598xAyU2i39VBbMg/EcoTrack-v1---Web-Application-UX-UI?node-id=2302-73&p=f&viewport=405%2C1074%2C1.12&t=Dc9X9iLgHCwIB7SP-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=2302%3A16&show-proto-sidebar=1&page-id=2300%3A2)

**Video de navegación del prototipo:**

![Prototype Navigation Video](./assets/chapter-04/web-applications-ui-ux/prototype/prototype-video.png)

_Figura 4.174. Captura del video de navegación del prototipo de la Web Application._

[upc-pre-202620-1asi0729-7753-horizon-prototypenavigation-sprint-2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQB6SMU-w3OHTrLAFR1U8tFHAWK1YURcbl3oQtnIVgughPE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=HSNyaC)

El video recorre los flujos del core business: autenticación, registro de emisiones (incluido el error de validación), generación de reportes (incluido el periodo sin datos), cálculo de huella de carbono y comparación de indicadores en desktop, y luego inicio de sesión, registro de emisiones y reportes en mobile.

## 4.6. Domain-Driven Software Architecture

### 4.6.1. Design-Level Event Storming

Esta sección presenta el Event Storming a nivel de diseño para cada bounded context de EcoTrack, mostrando los comandos, agregados, eventos de dominio, políticas y read models. Se usa la notación estándar de colores: actores en amarillo claro, comandos en azul, agregados en amarillo, eventos de dominio en naranja, **políticas en lila**, read models en verde y contextos o sistemas externos en gris. En cada diagrama, las relaciones con otros bounded contexts se nombran con el contrato publicado (facade) por el que se integran, que es el mismo que se implementó en el backend.

#### 4.6.1.1. Bounded Contexts Overview

**EcoTrack - Design-Level Event Storming - Bounded Contexts Overview**

![EcoTrack - Design-Level Event Storming - Bounded Contexts Overview](docs/diagrams/event-storming/ecotrack-event-storming-bounded-contexts-overview.png)

Este diagrama junta los siete bounded contexts en un solo flujo y muestra a qué tipo pertenece cada uno. Empieza con el registro de la organización y de sus usuarios, sigue con el registro de emisiones, el cálculo de la huella y las metas de reducción, y termina en los indicadores y reportes. Los contextos se comunican por medio de eventos de dominio: por ejemplo, `ActivityDataRecorded` alimenta el cálculo, y `CarbonFootprintCalculated` permite medir el avance de las metas y actualizar los indicadores a través del Integration Event Bus.

#### 4.6.1.2. Carbon Footprint Calculation Event Storming (Core)

**EcoTrack - Carbon Footprint Calculation Event Storming**

![EcoTrack - Carbon Footprint Calculation Event Storming](docs/diagrams/event-storming/ecotrack-event-storming-carbon-footprint-calculation.png)

Es el contexto central del producto. El analista ambiental registra los factores de emisión del catálogo y asigna a cada dato de actividad un factor (`AssignEmissionFactor`, US-46). La política de compatibilidad solo permite factores con el mismo alcance y la misma unidad del dato. Los datos de actividad del periodo llegan desde Emissions Management a través de `EmissionsContextFacade`, y los que todavía no tienen factor aparecen como pendientes.

Al solicitar el cálculo (`CalculateFootprint`, US-34) se aplica la política de todo o nada: si existe algún pendiente se emite `FootprintCalculationRejected` con la lista completa de lo que falta y no se guarda ningún resultado; en caso contrario se emite `CarbonFootprintCalculated` con los resultados en kgCO₂e por alcance. Cada cálculo se conserva en el historial (US-37) y el último de cada periodo se publica como resultado oficial mediante `CarbonFootprintContextFacade`, que consumen Goals and Reduction Plans y Data Integration.

#### 4.6.1.3. Emissions Management Event Storming (Core)

**EcoTrack - Emissions Management Event Storming**

![EcoTrack - Emissions Management Event Storming](docs/diagrams/event-storming/ecotrack-event-storming-emissions-management.png)

Aquí se registran las fuentes de emisión de la organización (por ejemplo una caldera o una flota de vehículos), clasificadas por alcance (US-11, US-12), y los datos de actividad de cada una por periodo (US-45). Una política exige que la organización exista en Organization Management (`OrganizationsContextFacade`) antes de registrar una fuente, y otra impide eliminar una fuente que ya tiene datos de actividad, para no perder el historial.

Los datos pueden ingresarse manualmente o llegar desde Data Integration: la política de registro de datos importados convierte las filas válidas de un CSV y los registros de sistemas externos en `RecordActivityData`, y el agregado `ActivityData` guarda su origen (`MANUAL`, `CSV` o `API`). Los registros se consultan, buscan y filtran por alcance (US-13, US-18, US-19), y los datos de cada periodo se publican para el cálculo de la huella mediante `EmissionsContextFacade`.

#### 4.6.1.4. Goals and Reduction Plans Event Storming (Core)

**EcoTrack - Goals and Reduction Plans Event Storming**

![EcoTrack - Goals and Reduction Plans Event Storming](docs/diagrams/event-storming/ecotrack-event-storming-goals-and-reduction-plans.png)

El responsable de sostenibilidad define metas de reducción (US-21 a US-25) sobre un indicador (emisiones totales o de un alcance), con línea base, valor objetivo y fecha objetivo. Los planes de reducción y sus iniciativas ambientales (US-38, US-39) pertenecen al agregado `ReductionGoal`, por lo que se crean, actualizan y eliminan a través de él; al eliminar una meta también se eliminan sus planes e iniciativas.

La política de medición calcula el avance de cada meta (US-40) con el resultado más reciente que publica Carbon Footprint Calculation para su indicador: 0 % en la línea base y 100 % al alcanzar el objetivo. El avance de cada plan es el porcentaje de iniciativas completadas. Las metas y su avance se publican mediante `GoalsContextFacade` para Analytics and Reports.

#### 4.6.1.5. Organization Management Event Storming (Supporting)

**EcoTrack - Organization Management Event Storming**

![EcoTrack - Organization Management Event Storming](docs/diagrams/event-storming/ecotrack-event-storming-organization-management.png)

Gestiona la organización cliente y su estructura: sedes y unidades de negocio. Es la base sobre la que el resto de los contextos identifica a quién pertenece cada dato.

#### 4.6.1.6. Analytics and Reports Event Storming (Supporting)

**EcoTrack - Analytics and Reports Event Storming**

![EcoTrack - Analytics and Reports Event Storming](docs/diagrams/event-storming/ecotrack-event-storming-analytics-and-reports.png)

Este contexto no registra datos propios: escucha los eventos de los demás contextos mediante el Integration Event Bus y una política (`Update Indicators`) mantiene actualizados los indicadores ambientales. Los reportes sí se generan cuando el usuario los pide.

#### 4.6.1.7. Data Integration Event Storming (Supporting)

**EcoTrack - Data Integration Event Storming**

![EcoTrack - Data Integration Event Storming](docs/diagrams/event-storming/ecotrack-event-storming-data-integration.png)

Permite cargar datos de actividad de forma masiva con archivos CSV (US-41) y que un sistema externo envíe o consulte información con la EcoTrack API usando una API key (TS-01 a TS-03). Antes de importar, el analista revisa una vista previa con las filas válidas y las filas con errores; la política de validación hace que un archivo sin la estructura requerida no importe nada y que las filas inválidas se rechacen con su motivo. Cada importación queda registrada como un `ImportBatch` con estado `COMPLETED`, `PARTIALLY_COMPLETED` o `REJECTED`.

El administrador emite y revoca las API keys; de cada clave solo se guarda su hash, y la política de autenticación acepta únicamente claves activas y limita cada sistema externo a los datos de su organización. Finalmente, la política de entrega registra las filas válidas en Emissions Management mediante `EmissionsContextFacade`, con origen `CSV` o `API`. Las consultas externas leen los datos de actividad y los resultados oficiales de huella a través de los contratos publicados de esos contextos.

#### 4.6.1.8. IAM Event Storming (Generic)

**EcoTrack - IAM Event Storming**

![EcoTrack - IAM Event Storming](docs/diagrams/event-storming/ecotrack-event-storming-iam.png)

Cubre la creación de cuentas, el inicio de sesión, la recuperación de contraseña y la invitación de usuarios a una organización, con los roles de administrador, analista ambiental y responsable de sostenibilidad. Una política envía los correos de invitación y de recuperación a través del proveedor de correo externo.

### 4.6.2. Software Architecture Context Diagram

![Software Architecture Context Diagram](docs/diagrams/context/ecotrack-context-diagram.png)

Este diagrama ubica a EcoTrack como el sistema central y muestra a sus usuarios y a los sistemas externos con los que realmente se integra. El `Visitor` conoce el producto en la landing page y desde ahí accede a la aplicación; el `EcoTrack User` agrupa los roles de administrador, analista ambiental y responsable de sostenibilidad. El `External Business System` (un ERP o una herramienta de BI) envía datos de actividad y consulta datos de actividad y resultados de huella mediante la EcoTrack API, autenticándose con una API key. El `Email Provider` entrega los correos de invitación y recuperación de contraseña de IAM. No se incluyen sistemas sin evidencia en el dominio (pasarelas de pago, mapas o autenticación externa); la infraestructura de despliegue se muestra en el diagrama de contenedores.

### 4.6.3. Software Architecture Container Diagrams

![Software Architecture Container Diagram](docs/diagrams/container/ecotrack-container-diagram.png)

La solución está formada por cuatro contenedores. La `Landing Page` (HTML5, CSS3 y JavaScript) está publicada en GitHub Pages y enlaza con la aplicación. La `Web Application` es la aplicación Angular organizada por bounded contexts y capas DDD, y consume únicamente los `RESTful Web Services`. Estos son un único monolito modular en Spring Boot, documentado con OpenAPI y Swagger UI, cuyos bounded contexts se integran solo mediante contratos publicados (facades) y capas anticorrupción. La Web Application y los RESTful Web Services se ejecutan en Microsoft Azure App Service (recursos `frontend-web-application` y `ecotrack-backend-av2`); el proveedor de cada contenedor se indica junto a su tecnología, y la configuración de despliegue se detalla en la sección 5.1.4. La `EcoTrack Database` es una base de datos MySQL, a la que el backend accede con Spring Data JPA; cada bounded context es dueño de sus tablas y no existen claves foráneas entre contextos. Los sistemas externos acceden por los endpoints `/api/v1/external`, protegidos con API key.

### 4.6.4. Software Architecture Components Diagrams

Los diagramas se presentan primero a nivel general y luego por bounded context, en el orden core (Carbon Footprint Calculation, Emissions Management, Goals and Reduction Plans), supporting (Organization Management, Analytics and Reports, Data Integration) y generic (IAM). En todos los diagramas, las relaciones entre bounded contexts se nombran con el contrato publicado que se usa.

#### 4.6.4.1. Web Application General Components Diagram

![EcoTrack - Web Application General Components Diagram](docs/diagrams/components/frontend/ecotrack-frontend-general-components.png)

La aplicación Angular tiene un layout con la navegación lateral y el cambio de idioma, y un router que carga de forma diferida la página de cada bounded context. Cada contexto obtiene la organización activa de Organization Management mediante su propia capa anticorrupción y consume solo los endpoints de su bounded context en los RESTful Web Services. La configuración de la URL del backend y la internacionalización (inglés y español) son compartidas.

#### 4.6.4.2. RESTful Web Services General Components Diagram

![EcoTrack - RESTful Web Services General Components Diagram](docs/diagrams/components/backend/ecotrack-backend-general-components.png)

El backend es un monolito modular en Spring Boot con un módulo por bounded context. Las dependencias entre contextos son explícitas y pasan por contratos publicados: Emissions Management, Carbon Footprint Calculation, Goals and Reduction Plans y Data Integration confirman la organización con `OrganizationsContextFacade`; Carbon Footprint Calculation lee los datos de actividad con `EmissionsContextFacade`; Goals and Reduction Plans y Data Integration leen los resultados oficiales con `CarbonFootprintContextFacade`, y Data Integration registra los datos importados con `EmissionsContextFacade`. Cada contexto persiste solo sus propias tablas en MySQL.

#### 4.6.4.3. Carbon Footprint Calculation Frontend Components Diagram

![EcoTrack - Carbon Footprint Calculation Frontend Components Diagram](docs/diagrams/components/frontend/ecotrack-carbon-footprint-calculation-frontend-components.png)

En la página `FootprintPage` el analista revisa los datos de actividad del periodo con su factor asignado (`ActivityFactorsTable`), asigna o cambia factores, calcula la huella y consulta los resultados por alcance (`ScopeResults`) y el historial de cálculos (`CalculationHistory`). Toda la lógica de la pantalla está en `FootprintStore`, que trabaja contra el puerto `FootprintRepository`; su implementación `FootprintBackendRepository` consume los endpoints de factores, asignaciones y cálculos del backend. La organización activa se obtiene de Organization Management mediante la capa anticorrupción `FootprintOrganizationContext`.

#### 4.6.4.4. Carbon Footprint Calculation Backend Components Diagram

![EcoTrack - Carbon Footprint Calculation Backend Components Diagram](docs/diagrams/components/backend/ecotrack-carbon-footprint-calculation-backend-components.png)

Los controladores `EmissionFactorController`, `FactorAssignmentController` y `FootprintCalculationController` delegan en sus servicios de aplicación. `FactorAssignmentService` y `FootprintCalculationService` leen los datos de actividad del periodo a través de `ExternalEmissionsService`, que solo usa el contrato publicado `EmissionsContextFacade`, y verifican la organización con `ExternalOrganizationService`. El cálculo es de todo o nada: si falta algún factor compatible, se rechaza con la lista de pendientes. Los resultados oficiales se publican a otros contextos mediante `CarbonFootprintContextFacade`, implementado por `CarbonFootprintContextFacadeImpl`. La persistencia se resuelve con adaptadores de Spring Data JPA sobre las tablas propias del contexto.

#### 4.6.4.5. Emissions Management Frontend Components Diagram

![EcoTrack - Emissions Management Frontend Components Diagram](docs/diagrams/components/frontend/ecotrack-emissions-management-frontend-components.png)

La página de emisiones permite registrar, editar y eliminar fuentes y datos de actividad mediante diálogos de formulario, y buscar y filtrar los registros por alcance. `EmissionsStore` centraliza el estado y depende del puerto `EmissionsRepository`, implementado por `EmissionsBackendRepository`, que consume los endpoints de fuentes y datos de actividad. Las sedes y la organización activa se obtienen de Organization Management a través de `OrganizationContextService`.

#### 4.6.4.6. Emissions Management Backend Components Diagram

![EcoTrack - Emissions Management Backend Components Diagram](docs/diagrams/components/backend/ecotrack-emissions-management-backend-components.png)

`EmissionSourceController` y `ActivityDataController` exponen los recursos REST y delegan en `EmissionSourceService` y `ActivityDataService`. Antes de registrar una fuente, `ExternalOrganizationService` confirma la organización mediante `OrganizationsContextFacade`. Este contexto publica `EmissionsContextFacade` (implementado por `EmissionsContextFacadeImpl`) para que Carbon Footprint Calculation lea los datos de actividad de un periodo y para que Data Integration registre los datos importados con origen `CSV` o `API`, sin acceder a sus repositorios.

#### 4.6.4.7. Goals and Reduction Plans Frontend Components Diagram

![EcoTrack - Goals and Reduction Plans Frontend Components Diagram](docs/diagrams/components/frontend/ecotrack-goals-and-reduction-plans-frontend-components.png)

La página `GoalsPage` muestra las metas de la organización con su avance, planes e iniciativas, y abre los diálogos para crear o editar metas, planes e iniciativas y para confirmar eliminaciones. `GoalsStore` mantiene el estado, los contadores por estado y el filtro, y depende del puerto `GoalsRepository`, implementado por `GoalsBackendRepository`, que consume `/api/v1/reduction-goals`. La organización activa se obtiene mediante `GoalsOrganizationContext`.

#### 4.6.4.8. Goals and Reduction Plans Backend Components Diagram

![EcoTrack - Goals and Reduction Plans Backend Components Diagram](docs/diagrams/components/backend/ecotrack-goals-and-reduction-plans-backend-components.png)

`ReductionGoalController` expone la meta como agregado: los planes y sus iniciativas se gestionan como recursos anidados y cada operación devuelve la meta completa. `ReductionGoalService` aplica las reglas del dominio y calcula el avance con el resultado más reciente que obtiene `ExternalCarbonFootprintService` a través de `CarbonFootprintContextFacade`. El contexto publica `GoalsContextFacade` para que Analytics and Reports pueda leer las metas y su avance.

#### 4.6.4.9. Organization Management Frontend Components Diagram

![EcoTrack - Organization Management Frontend Components Diagram](docs/diagrams/components/frontend/ecotrack-organization-management-frontend-components.png)

Este módulo Angular gestiona organizaciones, sedes y unidades de negocio. Su relación con el resto es bidireccional: por un lado consume la sesión de IAM, y por otro es consumido por Emissions Management (que necesita el catálogo de sedes) y por Analytics and Reports (que agrupa métricas por organización). Esto deja a Organization Management como una especie de catálogo maestro dentro del sistema.

#### 4.6.4.10. Organization Management Backend Components Diagram

![EcoTrack - Organization Management Backend Components Diagram](docs/diagrams/components/backend/ecotrack-organization-management-backend-components.png)

El backend de Organization Management valida contra la IAM el acceso del usuario antes de consultar o modificar organizaciones, sedes y unidades de negocio. A diferencia de IAM, este contexto no maneja tokens ni seguridad propia, así que su Infrastructure Layer solo incluye adaptadores JPA. Es una estructura más simple.

#### 4.6.4.11. Analytics and Reports Frontend Components Diagram

![EcoTrack - Analytics and Reports Frontend Components Diagram](docs/diagrams/components/frontend/ecotrack-analytics-and-reports-frontend-components.png)

Este es el módulo Angular que más dependencias recibe en el frontend. Su Application Layer coordina con Organization Management, Emissions Management, Carbon Footprint Calculation y Goals and Reduction Plans para armar los dashboards e indicadores. El diagrama deja claro que Analytics and Reports no genera datos propios: su rol es leer y agregar la información de los demás módulos.

#### 4.6.4.12. Analytics and Reports Backend Components Diagram

![EcoTrack - Analytics and Reports Backend Components Diagram](docs/diagrams/components/backend/ecotrack-analytics-and-reports-backend-components.png)

El backend de Analytics and Reports obtiene datos de dos formas: pide métricas directamente a los cuatro bounded contexts de negocio (Organization Management, Emissions Management, Carbon Footprint Calculation y Goals and Reduction Plans) para consultas directas, y además escucha el `Integration Event Bus` mediante `RecordAnalyticsEventCommand` para actualizar los dashboards cuando hay actividad nueva. Por eso su Infrastructure Layer incluye la lógica de eventos y la generación de reportes en PDF o formato exportable.

#### 4.6.4.13. Data Integration Frontend Components Diagram

![EcoTrack - Data Integration Frontend Components Diagram](docs/diagrams/components/frontend/ecotrack-data-integration-frontend-components.png)

La página `DataIntegrationPage` tiene dos pestañas. `CsvImportPanel` permite subir un archivo, revisar la vista previa con filas válidas y filas con errores, importar las válidas y consultar el historial; `ApiKeysPanel` permite crear, listar y revocar API keys, mostrando la clave nueva una sola vez en `IssuedKeyDialog`. `DataIntegrationStore` usa el puerto `DataIntegrationRepository` (implementado por `DataIntegrationBackendRepository`) y dos capas anticorrupción: `DataIntegrationOrganizationContext`, para la organización activa, y `EmissionSourcesCatalog`, que lee las fuentes de emisión publicadas por Emissions Management para generar la plantilla CSV.

#### 4.6.4.14. Data Integration Backend Components Diagram

![EcoTrack - Data Integration Backend Components Diagram](docs/diagrams/components/backend/ecotrack-data-integration-backend-components.png)

Además de la Web Application, este contexto recibe peticiones de un `External Business System`. `ActivityImportController` y `ApiKeyController` atienden la importación CSV y la gestión de claves; `ExternalActivityDataController` y `ExternalFootprintResultsController` forman la EcoTrack API y exigen el header `X-API-Key`, validado por `ApiKeyService`. `ActivityImportService` registra las filas válidas en Emissions Management mediante `ExternalEmissionsService` (`EmissionsContextFacade`), y `FootprintResultsQueryService` lee los resultados oficiales mediante `ExternalCarbonFootprintService` (`CarbonFootprintContextFacade`).

#### 4.6.4.15. IAM Frontend Components Diagram

![EcoTrack - IAM Frontend Components Diagram](docs/diagrams/components/frontend/ecotrack-iam-frontend-components.png)

Aquí se descompone el módulo Angular de IAM en sus cuatro capas (Presentation, Application, Domain e Infrastructure). IAM es el contexto del que todos dependen para la sesión, pero además coordina con Organization Management, Analytics and Reports y Data Integration para resolver la organización activa y habilitar funciones según el rol. Es decir, IAM no solo expone la sesión: también participa en decidir qué vistas o funciones se muestran.

#### 4.6.4.16. IAM Backend Components Diagram

![EcoTrack - IAM Backend Components Diagram](docs/diagrams/components/backend/ecotrack-iam-backend-components.png)

Este diagrama muestra cómo el módulo Spring Boot de IAM procesa las peticiones REST de autenticación, registro, recuperación de contraseña e invitación de usuarios mediante comandos que maneja la Application Layer. La Domain Layer se encarga de las reglas sobre usuarios, roles y tokens, mientras que la Infrastructure Layer resuelve lo técnico: hashing BCrypt, emisión de JWT y envío de correos. Al ser el primer bounded context del backend, marca el patrón de cuatro capas que se repite en los demás.

---

## 4.7. Software Object-Oriented Design

En esta sección se presenta el diseño orientado a objetos de EcoTrack mediante diagramas de clases para cada producto de software (backend y frontend) y para cada bounded context.

### 4.7.1. Class Diagrams

Los diagramas de clases se organizan por producto de software (RESTful Web Services y Web Application) y, dentro de cada uno, por bounded context y por capa. Cada diagrama detalla las clases, interfaces, enumeraciones, atributos, métodos y relaciones de una capa.

#### 4.7.1.1. Backend Layer Class Diagrams

Detalle de cada capa del backend con sus clases, interfaces, atributos y métodos, siguiendo las capas Interfaces REST, Application, Domain e Infrastructure. En IAM la capa Domain se divide por agregado para que cada diagrama siga siendo legible; en los demás bounded contexts el Domain se muestra completo en un solo diagrama. Los diagramas de Carbon Footprint Calculation, Emissions Management, Goals and Reduction Plans y Data Integration se obtuvieron directamente del código fuente del backend, por lo que muestran las clases, atributos y métodos implementados; en cada capa se incluyen, en un recuadro gris, los tipos de otras capas o de otros bounded contexts de los que depende (repositorios del dominio y contratos publicados).

##### Carbon Footprint Calculation (Core)

**User Stories:** US-34, US-35, US-36, US-37, US-46

Catálogo de factores de emisión, asignación de un factor compatible a cada dato de actividad y cálculo de todo o nada de la huella de carbono por alcance y periodo, con historial de cálculos.

**EcoTrack Platform - Carbon Footprint Calculation Backend Interfaces REST Layer**

![EcoTrack Platform - Carbon Footprint Calculation Backend Interfaces REST Layer](docs/diagrams/class/backend/ecotrack-carbon-footprint-calculation-backend-interfaces-layer-class-diagram.png)

**EcoTrack Platform - Carbon Footprint Calculation Backend Application Layer**

![EcoTrack Platform - Carbon Footprint Calculation Backend Application Layer](docs/diagrams/class/backend/ecotrack-carbon-footprint-calculation-backend-application-layer-class-diagram.png)

**EcoTrack Platform - Carbon Footprint Calculation Backend Domain Layer**

![EcoTrack Platform - Carbon Footprint Calculation Backend Domain Layer](docs/diagrams/class/backend/ecotrack-carbon-footprint-calculation-backend-domain-layer-class-diagram.png)

**EcoTrack Platform - Carbon Footprint Calculation Backend Infrastructure Layer**

![EcoTrack Platform - Carbon Footprint Calculation Backend Infrastructure Layer](docs/diagrams/class/backend/ecotrack-carbon-footprint-calculation-backend-infrastructure-layer-class-diagram.png)

##### Emissions Management (Core)

**User Stories:** US-11, US-12, US-13, US-14, US-15, US-18, US-19, US-45

Fuentes de emisión clasificadas por alcance y datos de actividad por periodo, con su origen (manual, CSV o API).

**EcoTrack Platform - Emissions Management Backend Interfaces REST Layer**

![EcoTrack Platform - Emissions Management Backend Interfaces REST Layer](docs/diagrams/class/backend/ecotrack-emissions-management-backend-interfaces-layer-class-diagram.png)

**EcoTrack Platform - Emissions Management Backend Application Layer**

![EcoTrack Platform - Emissions Management Backend Application Layer](docs/diagrams/class/backend/ecotrack-emissions-management-backend-application-layer-class-diagram.png)

**EcoTrack Platform - Emissions Management Backend Domain Layer**

![EcoTrack Platform - Emissions Management Backend Domain Layer](docs/diagrams/class/backend/ecotrack-emissions-management-backend-domain-layer-class-diagram.png)

**EcoTrack Platform - Emissions Management Backend Infrastructure Layer**

![EcoTrack Platform - Emissions Management Backend Infrastructure Layer](docs/diagrams/class/backend/ecotrack-emissions-management-backend-infrastructure-layer-class-diagram.png)

##### Goals and Reduction Plans (Core)

**User Stories:** US-21, US-22, US-23, US-24, US-25, US-38, US-39, US-40

Metas de reducción medibles con su avance, y planes de reducción con iniciativas ambientales dentro del agregado de la meta.

**EcoTrack Platform - Goals and Reduction Plans Backend Interfaces REST Layer**

![EcoTrack Platform - Goals and Reduction Plans Backend Interfaces REST Layer](docs/diagrams/class/backend/ecotrack-goals-and-reduction-plans-backend-interfaces-layer-class-diagram.png)

**EcoTrack Platform - Goals and Reduction Plans Backend Application Layer**

![EcoTrack Platform - Goals and Reduction Plans Backend Application Layer](docs/diagrams/class/backend/ecotrack-goals-and-reduction-plans-backend-application-layer-class-diagram.png)

**EcoTrack Platform - Goals and Reduction Plans Backend Domain Layer**

![EcoTrack Platform - Goals and Reduction Plans Backend Domain Layer](docs/diagrams/class/backend/ecotrack-goals-and-reduction-plans-backend-domain-layer-class-diagram.png)

**EcoTrack Platform - Goals and Reduction Plans Backend Infrastructure Layer**

![EcoTrack Platform - Goals and Reduction Plans Backend Infrastructure Layer](docs/diagrams/class/backend/ecotrack-goals-and-reduction-plans-backend-infrastructure-layer-class-diagram.png)

##### Organization Management (Supporting)

**User Stories:** US-06, US-09, US-10, US-32, US-44

Registro de la organización y de las sedes y unidades de negocio que le pertenecen.

**EcoTrack Platform - Organization Management Backend Interfaces REST Layer**

![EcoTrack Platform - Organization Management Backend Interfaces REST Layer](docs/diagrams/class/backend/ecotrack-organization-management-backend-interfaces-layer-class-diagram.png)

**EcoTrack Platform - Organization Management Backend Application Layer**

![EcoTrack Platform - Organization Management Backend Application Layer](docs/diagrams/class/backend/ecotrack-organization-management-backend-application-layer-class-diagram.png)

**EcoTrack Platform - Organization Management Backend Domain Layer**

![EcoTrack Platform - Organization Management Backend Domain Layer](docs/diagrams/class/backend/ecotrack-organization-management-backend-domain-layer-class-diagram.png)

**EcoTrack Platform - Organization Management Backend Infrastructure Layer**

![EcoTrack Platform - Organization Management Backend Infrastructure Layer](docs/diagrams/class/backend/ecotrack-organization-management-backend-infrastructure-layer-class-diagram.png)

##### Analytics and Reports (Supporting)

**User Stories:** US-16, US-17, US-20, US-26, US-27, US-28, US-29, US-30

Indicadores ambientales y reportes de sostenibilidad.

**EcoTrack Platform - Analytics and Reports Backend Interfaces REST Layer**

![EcoTrack Platform - Analytics and Reports Backend Interfaces REST Layer](docs/diagrams/class/backend/ecotrack-analytics-and-reports-backend-interfaces-layer-class-diagram.png)

**EcoTrack Platform - Analytics and Reports Backend Application Layer**

![EcoTrack Platform - Analytics and Reports Backend Application Layer](docs/diagrams/class/backend/ecotrack-analytics-and-reports-backend-application-layer-class-diagram.png)

**EcoTrack Platform - Analytics and Reports Backend Domain Layer**

![EcoTrack Platform - Analytics and Reports Backend Domain Layer](docs/diagrams/class/backend/ecotrack-analytics-and-reports-backend-domain-layer-class-diagram.png)

**EcoTrack Platform - Analytics and Reports Backend Infrastructure Layer**

![EcoTrack Platform - Analytics and Reports Backend Infrastructure Layer](docs/diagrams/class/backend/ecotrack-analytics-and-reports-backend-infrastructure-layer-class-diagram.png)

##### Data Integration (Supporting)

**User Stories:** US-41, TS-01, TS-02, TS-03

Importación de datos de actividad desde archivos CSV con vista previa, historial de importaciones y API keys para la EcoTrack API de sistemas externos.

**EcoTrack Platform - Data Integration Backend Interfaces REST Layer**

![EcoTrack Platform - Data Integration Backend Interfaces REST Layer](docs/diagrams/class/backend/ecotrack-data-integration-backend-interfaces-layer-class-diagram.png)

**EcoTrack Platform - Data Integration Backend Application Layer**

![EcoTrack Platform - Data Integration Backend Application Layer](docs/diagrams/class/backend/ecotrack-data-integration-backend-application-layer-class-diagram.png)

**EcoTrack Platform - Data Integration Backend Domain Layer**

![EcoTrack Platform - Data Integration Backend Domain Layer](docs/diagrams/class/backend/ecotrack-data-integration-backend-domain-layer-class-diagram.png)

**EcoTrack Platform - Data Integration Backend Infrastructure Layer**

![EcoTrack Platform - Data Integration Backend Infrastructure Layer](docs/diagrams/class/backend/ecotrack-data-integration-backend-infrastructure-layer-class-diagram.png)

##### IAM (Generic)

**User Stories:** US-07, US-08, US-31, US-33, US-47

Creación de cuentas, inicio de sesión, recuperación de contraseña, invitación de usuarios y asignación de roles. La capa Domain se divide en tres agregados: User, Invitation y PasswordResetToken.

**EcoTrack Platform - IAM Backend Interfaces REST Layer**

![EcoTrack Platform - IAM Backend Interfaces REST Layer](docs/diagrams/class/backend/ecotrack-iam-backend-interfaces-layer-class-diagram.png)

**EcoTrack Platform - IAM Backend Application Layer**

![EcoTrack Platform - IAM Backend Application Layer](docs/diagrams/class/backend/ecotrack-iam-backend-application-layer-class-diagram.png)

**EcoTrack Platform - IAM Backend Domain Layer - User Account and Session**

![EcoTrack Platform - IAM Backend Domain Layer - User Account and Session](docs/diagrams/class/backend/ecotrack-iam-backend-domain-user-aggregate-class-diagram.png)

**EcoTrack Platform - IAM Backend Domain Layer - ActionCode (Invitation)**

![EcoTrack Platform - IAM Backend Domain Layer - ActionCode (Invitation)](docs/diagrams/class/backend/ecotrack-iam-backend-domain-invitation-aggregate-class-diagram.png)

**EcoTrack Platform - IAM Backend Domain Layer - ActionCode (Password Reset)**

![EcoTrack Platform - IAM Backend Domain Layer - ActionCode (Password Reset)](docs/diagrams/class/backend/ecotrack-iam-backend-domain-password-reset-aggregate-class-diagram.png)

**EcoTrack Platform - IAM Backend Infrastructure Layer**

![EcoTrack Platform - IAM Backend Infrastructure Layer](docs/diagrams/class/backend/ecotrack-iam-backend-infrastructure-layer-class-diagram.png)

#### 4.7.1.2. Frontend Layer Class Diagrams

Detalle de cada capa del frontend: las páginas y componentes de Presentation, los stores de Application, los modelos y puertos de repositorio de Domain, y los repositorios de backend y capas anticorrupción de Infrastructure. Los diagramas de Carbon Footprint Calculation, Emissions Management, Goals and Reduction Plans y Data Integration se obtuvieron directamente del código fuente de la Web Application.

##### Carbon Footprint Calculation (Core)

**User Stories:** US-34, US-35, US-36, US-37, US-46

Catálogo de factores de emisión, asignación de un factor compatible a cada dato de actividad y cálculo de todo o nada de la huella de carbono por alcance y periodo, con historial de cálculos.

**EcoTrack Platform - Carbon Footprint Calculation Frontend Presentation Layer**

![EcoTrack Platform - Carbon Footprint Calculation Frontend Presentation Layer](docs/diagrams/class/frontend/ecotrack-carbon-footprint-calculation-frontend-presentation-layer-class-diagram.png)

**EcoTrack Platform - Carbon Footprint Calculation Frontend Application Layer**

![EcoTrack Platform - Carbon Footprint Calculation Frontend Application Layer](docs/diagrams/class/frontend/ecotrack-carbon-footprint-calculation-frontend-application-layer-class-diagram.png)

**EcoTrack Platform - Carbon Footprint Calculation Frontend Domain Layer**

![EcoTrack Platform - Carbon Footprint Calculation Frontend Domain Layer](docs/diagrams/class/frontend/ecotrack-carbon-footprint-calculation-frontend-domain-layer-class-diagram.png)

**EcoTrack Platform - Carbon Footprint Calculation Frontend Infrastructure Layer**

![EcoTrack Platform - Carbon Footprint Calculation Frontend Infrastructure Layer](docs/diagrams/class/frontend/ecotrack-carbon-footprint-calculation-frontend-infrastructure-layer-class-diagram.png)

##### Emissions Management (Core)

**User Stories:** US-11, US-12, US-13, US-14, US-15, US-18, US-19, US-45

Fuentes de emisión clasificadas por alcance y datos de actividad por periodo, con su origen (manual, CSV o API).

**EcoTrack Platform - Emissions Management Frontend Presentation Layer**

![EcoTrack Platform - Emissions Management Frontend Presentation Layer](docs/diagrams/class/frontend/ecotrack-emissions-management-frontend-presentation-layer-class-diagram.png)

**EcoTrack Platform - Emissions Management Frontend Application Layer**

![EcoTrack Platform - Emissions Management Frontend Application Layer](docs/diagrams/class/frontend/ecotrack-emissions-management-frontend-application-layer-class-diagram.png)

**EcoTrack Platform - Emissions Management Frontend Domain Layer**

![EcoTrack Platform - Emissions Management Frontend Domain Layer](docs/diagrams/class/frontend/ecotrack-emissions-management-frontend-domain-layer-class-diagram.png)

**EcoTrack Platform - Emissions Management Frontend Infrastructure Layer**

![EcoTrack Platform - Emissions Management Frontend Infrastructure Layer](docs/diagrams/class/frontend/ecotrack-emissions-management-frontend-infrastructure-layer-class-diagram.png)

##### Goals and Reduction Plans (Core)

**User Stories:** US-21, US-22, US-23, US-24, US-25, US-38, US-39, US-40

Metas de reducción medibles con su avance, y planes de reducción con iniciativas ambientales dentro del agregado de la meta.

**EcoTrack Platform - Goals and Reduction Plans Frontend Presentation Layer**

![EcoTrack Platform - Goals and Reduction Plans Frontend Presentation Layer](docs/diagrams/class/frontend/ecotrack-goals-and-reduction-plans-frontend-presentation-layer-class-diagram.png)

**EcoTrack Platform - Goals and Reduction Plans Frontend Application Layer**

![EcoTrack Platform - Goals and Reduction Plans Frontend Application Layer](docs/diagrams/class/frontend/ecotrack-goals-and-reduction-plans-frontend-application-layer-class-diagram.png)

**EcoTrack Platform - Goals and Reduction Plans Frontend Domain Layer**

![EcoTrack Platform - Goals and Reduction Plans Frontend Domain Layer](docs/diagrams/class/frontend/ecotrack-goals-and-reduction-plans-frontend-domain-layer-class-diagram.png)

**EcoTrack Platform - Goals and Reduction Plans Frontend Infrastructure Layer**

![EcoTrack Platform - Goals and Reduction Plans Frontend Infrastructure Layer](docs/diagrams/class/frontend/ecotrack-goals-and-reduction-plans-frontend-infrastructure-layer-class-diagram.png)

##### Organization Management (Supporting)

**User Stories:** US-06, US-09, US-10, US-32, US-44

Registro de la organización y de las sedes y unidades de negocio que le pertenecen.

**EcoTrack Platform - Organization Management Frontend Presentation Layer**

![EcoTrack Platform - Organization Management Frontend Presentation Layer](docs/diagrams/class/frontend/ecotrack-organization-management-frontend-presentation-layer-class-diagram.png)

**EcoTrack Platform - Organization Management Frontend Application Layer**

![EcoTrack Platform - Organization Management Frontend Application Layer](docs/diagrams/class/frontend/ecotrack-organization-management-frontend-application-layer-class-diagram.png)

**EcoTrack Platform - Organization Management Frontend Domain Layer**

![EcoTrack Platform - Organization Management Frontend Domain Layer](docs/diagrams/class/frontend/ecotrack-organization-management-frontend-domain-layer-class-diagram.png)

**EcoTrack Platform - Organization Management Frontend Infrastructure Layer**

![EcoTrack Platform - Organization Management Frontend Infrastructure Layer](docs/diagrams/class/frontend/ecotrack-organization-management-frontend-infrastructure-layer-class-diagram.png)

##### Analytics and Reports (Supporting)

**User Stories:** US-16, US-17, US-20, US-26, US-27, US-28, US-29, US-30

Indicadores ambientales y reportes de sostenibilidad.

**EcoTrack Platform - Analytics and Reports Frontend Presentation Layer**

![EcoTrack Platform - Analytics and Reports Frontend Presentation Layer](docs/diagrams/class/frontend/ecotrack-analytics-and-reports-frontend-presentation-layer-class-diagram.png)

**EcoTrack Platform - Analytics and Reports Frontend Application Layer**

![EcoTrack Platform - Analytics and Reports Frontend Application Layer](docs/diagrams/class/frontend/ecotrack-analytics-and-reports-frontend-application-layer-class-diagram.png)

**EcoTrack Platform - Analytics and Reports Frontend Domain Layer**

![EcoTrack Platform - Analytics and Reports Frontend Domain Layer](docs/diagrams/class/frontend/ecotrack-analytics-and-reports-frontend-domain-layer-class-diagram.png)

**EcoTrack Platform - Analytics and Reports Frontend Infrastructure Layer**

![EcoTrack Platform - Analytics and Reports Frontend Infrastructure Layer](docs/diagrams/class/frontend/ecotrack-analytics-and-reports-frontend-infrastructure-layer-class-diagram.png)

##### Data Integration (Supporting)

**User Stories:** US-41, TS-01, TS-02, TS-03

Importación de datos de actividad desde archivos CSV con vista previa, historial de importaciones y API keys para la EcoTrack API de sistemas externos.

**EcoTrack Platform - Data Integration Frontend Presentation Layer**

![EcoTrack Platform - Data Integration Frontend Presentation Layer](docs/diagrams/class/frontend/ecotrack-data-integration-frontend-presentation-layer-class-diagram.png)

**EcoTrack Platform - Data Integration Frontend Application Layer**

![EcoTrack Platform - Data Integration Frontend Application Layer](docs/diagrams/class/frontend/ecotrack-data-integration-frontend-application-layer-class-diagram.png)

**EcoTrack Platform - Data Integration Frontend Domain Layer**

![EcoTrack Platform - Data Integration Frontend Domain Layer](docs/diagrams/class/frontend/ecotrack-data-integration-frontend-domain-layer-class-diagram.png)

**EcoTrack Platform - Data Integration Frontend Infrastructure Layer**

![EcoTrack Platform - Data Integration Frontend Infrastructure Layer](docs/diagrams/class/frontend/ecotrack-data-integration-frontend-infrastructure-layer-class-diagram.png)

##### IAM (Generic)

**User Stories:** US-07, US-08, US-31, US-33, US-47

Creación de cuentas, inicio de sesión, recuperación de contraseña, invitación de usuarios y asignación de roles.

**EcoTrack Platform - IAM Frontend Presentation Layer**

![EcoTrack Platform - IAM Frontend Presentation Layer](docs/diagrams/class/frontend/ecotrack-iam-frontend-presentation-layer-class-diagram.png)

**EcoTrack Platform - IAM Frontend Application Layer**

![EcoTrack Platform - IAM Frontend Application Layer](docs/diagrams/class/frontend/ecotrack-iam-frontend-application-layer-class-diagram.png)

**EcoTrack Platform - IAM Frontend Domain Layer**

![EcoTrack Platform - IAM Frontend Domain Layer](docs/diagrams/class/frontend/ecotrack-iam-frontend-domain-layer-class-diagram.png)

**EcoTrack Platform - IAM Frontend Infrastructure Layer**

![EcoTrack Platform - IAM Frontend Infrastructure Layer](docs/diagrams/class/frontend/ecotrack-iam-frontend-infrastructure-layer-class-diagram.png)

## 4.8. Database Design

En esta sección se presenta el diseño de la base de datos relacional de EcoTrack, con MySQL en desarrollo local y H2 en el entorno académico desplegado en Azure. Cada bounded context es dueño de sus tablas: las claves foráneas (FK) solo se usan dentro de un mismo contexto, y las referencias a otros contextos (marcadas como REF) se guardan como identificadores, sin clave foránea, porque esa información se consulta a través de los contratos publicados (facades). Los diagramas de Carbon Footprint Calculation, Emissions Management, Goals and Reduction Plans y Data Integration se obtuvieron de las entidades JPA implementadas, con los nombres, tipos, restricciones y claves únicas reales.

### 4.8.1. Database Diagrams

#### 4.8.1.1. Carbon Footprint Calculation Database Diagram

![EcoTrack Platform - Carbon Footprint Calculation Database Diagram](docs/database/ecotrack-carbon-footprint-calculation-database-diagram.png)

`emission_factors` guarda el catálogo de factores y `factor_assignments` el factor asignado a cada dato de actividad (una sola asignación por dato, con clave única). Cada cálculo se guarda en `footprint_calculations` con sus líneas en `calculation_items`; las líneas copian el nombre de la fuente y el valor del factor usado para que el historial no cambie si después se modifica el catálogo.

#### 4.8.1.2. Emissions Management Database Diagram

![EcoTrack Platform - Emissions Management Database Diagram](docs/database/ecotrack-emissions-management-database-diagram.png)

`emission_sources` guarda las fuentes de emisión de cada organización con su alcance y la sede a la que pertenecen, y `activity_data` los datos de actividad por periodo (`YYYY-MM`) con su origen: `MANUAL`, `CSV` o `API`.

#### 4.8.1.3. Goals and Reduction Plans Database Diagram

![EcoTrack Platform - Goals and Reduction Plans Database Diagram](docs/database/ecotrack-goals-and-reduction-plans-database-diagram.png)

`reduction_goals` guarda cada meta con su indicador, línea base, valor objetivo, fecha objetivo y estado. Sus planes (`reduction_plans`) y las iniciativas de cada plan (`environmental_initiatives`) forman parte del agregado de la meta y se eliminan junto con ella.

#### 4.8.1.4. Data Integration Database Diagram

![EcoTrack Platform - Data Integration Database Diagram](docs/database/ecotrack-data-integration-database-diagram.png)

`import_batches` registra cada importación (desde CSV o desde la EcoTrack API) con su estado y cantidad de filas, y `import_row_issues` las filas rechazadas con su línea y motivo. `api_keys` guarda solo el prefijo y el hash SHA-256 de cada clave, con su fecha de último uso y de revocación.

#### 4.8.1.5. Organization Management Database Diagram

![EcoTrack Platform - Organization Management Database Diagram](docs/database/ecotrack-organization-management-database-diagram.png)

Las tablas `organizations`, `sites`, `business_units` y `organization_activities` almacenan la organización, sus sedes, unidades de negocio y actividades. La asociación `business_units.site_id` se declara mediante `@ManyToOne` y `@JoinColumn`; las demás relaciones por `organization_id` se representan como identificadores lógicos, no como claves foráneas declaradas.

#### 4.8.1.6. Analytics and Reports Database Diagram

![EcoTrack Platform - Analytics and Reports Database Diagram](docs/database/ecotrack-analytics-and-reports-database-diagram.png)

`environmental_indicators` almacena indicadores ambientales por organización, alcance y periodo. `sustainability_reports` almacena reportes, tipo, periodo opcional, total, estado y fecha de generación. Ambas tablas contienen referencias a la organización sin una clave foránea entre Bounded Contexts. La integración final consulta resultados de Carbon Footprint Calculation mediante una ACL; no se representa una relación física inexistente entre indicadores y reportes.

#### 4.8.1.7. Identity and Access Management Database Diagram

![EcoTrack Platform - Identity and Access Management Database Diagram](docs/database/ecotrack-iam-database-diagram.png)

`user_accounts` mantiene cuentas, correo único, hash de contraseña, organización y rol. `user_sessions` conserva hashes de tokens y su vigencia. `iam_action_codes` registra hashes de códigos de invitación o recuperación y sus fechas de expiración. Las referencias a cuentas y organizaciones son identificadores lógicos en las entidades JPA. El envío efectivo mediante SMTP permanece pendiente de configuración.

Los diagramas complementarios se basan en las entidades JPA del backend v4.0.0. Los tipos SQL representan el mapeo lógico y pueden variar entre MySQL y H2. Las relaciones discontinuas indican referencias por ID y no restricciones físicas verificadas mediante una inspección de la base desplegada.

---

# Capítulo V: Product Implementation, Validation & Deployment

## 5.1. Software Configuration Management

### 5.1.1. Software Development Environment Configuration

Para el desarrollo de EcoTrack, el equipo Horizon utiliza un conjunto de herramientas que permiten gestionar las diferentes actividades del ciclo de vida del producto, incluyendo gestión del proyecto, definición y documentación de requisitos, diseño UX/UI, desarrollo de software, control de versiones, comunicación entre los integrantes, pruebas y despliegue.

La selección de estas herramientas busca mantener un entorno de trabajo colaborativo y consistente entre los miembros del equipo, además de cumplir con las tecnologías y restricciones establecidas para el desarrollo del proyecto.

| Activity                            | Tool                                   | Purpose in the Project                                                                                                                                                           | Reference                                   |
| ----------------------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| Project Management                  | Trello                                 | Gestionar el Product Backlog y los Sprint Backlogs, organizar las actividades del equipo y realizar seguimiento del estado de los User Stories y Work Items durante cada Sprint. | https://trello.com/                         |
| Requirements Management             | GitHub / Markdown                      | Mantener bajo control de versiones los User Stories, Technical Stories, Product Backlog, documentación de requisitos y demás artefactos incluidos en el Project Report.          | https://github.com/                         |
| UX Research & Lean UX               | UXPressia                              | Elaborar artefactos relacionados con el análisis de usuarios y Lean UX, como User Personas, Empathy Maps y Lean UX Canvas utilizados durante la definición de EcoTrack.          | https://uxpressia.com/                      |
| UX/UI Design                        | Figma                                  | Diseñar los Wireframes y Mock-ups del Landing Page y de la Web Application de EcoTrack, así como mantener los principales lineamientos visuales del producto.                    | https://www.figma.com/                      |
| Software Development                | JetBrains WebStorm                     | Entorno de desarrollo utilizado para implementar el Landing Page y la Frontend Web Application de EcoTrack.                                                                      | https://www.jetbrains.com/webstorm/         |
| Software Development                | JetBrains IntelliJ IDEA                | Entorno de desarrollo utilizado para implementar los RESTful Web Services con Java y Spring Boot.                                                                                | https://www.jetbrains.com/idea/             |
| Landing Page Development            | HTML5, CSS3 & JavaScript               | Tecnologías utilizadas para desarrollar la estructura, presentación, responsividad, internacionalización e interacciones del Landing Page.                                       | https://developer.mozilla.org/              |
| Version Control                     | Git                                    | Gestionar localmente los cambios realizados en el código fuente y la documentación, permitiendo el trabajo mediante ramas y el seguimiento del historial de modificaciones.      | https://git-scm.com/                        |
| Source Code Hosting & Collaboration | GitHub                                 | Alojar los repositorios de Horizon y gestionar branches, commits, Pull Requests, merges, releases y colaboración entre los integrantes del equipo.                               | https://github.com/                         |
| Testing & Browser Inspection        | Google Chrome / Chrome DevTools        | Verificar la visualización, responsividad, navegación, accesibilidad y comportamiento del Landing Page en diferentes tamaños de pantalla.                                        | https://developer.chrome.com/docs/devtools/ |
| Software Deployment                 | GitHub Pages                           | Publicar la primera versión del Landing Page de EcoTrack a partir del repositorio alojado en GitHub y permitir su acceso mediante una URL pública.                               | https://pages.github.com/                   |
| Team Communication & Meetings       | Discord                                | Realizar reuniones virtuales de coordinación, planificación y seguimiento del trabajo desarrollado por los integrantes de Horizon.                                               | https://discord.com/                        |
| Team Communication                  | WhatsApp                               | Mantener comunicación rápida entre los miembros del equipo para coordinaciones, avisos y seguimiento de actividades del proyecto.                                                | https://www.whatsapp.com/                   |
| Frontend Web Application            | Angular, TypeScript & Angular Material | Angular es el framework de la Frontend Web Application, TypeScript su lenguaje de programación y Angular Material la biblioteca de componentes UI.                               | https://angular.dev/                        |
| Internationalization                | ngx-translate                          | Mostrar la Frontend Web Application en inglés (idioma por defecto) y en español a partir de archivos de traducción.                                                              | https://github.com/ngx-translate/core       |
| Frontend Testing                    | Vitest                                 | Ejecutar las pruebas unitarias de la Frontend Web Application con `ng test`.                                                                                                     | https://vitest.dev/                         |
| Backend Web Services                | Java, Spring Boot & Spring Data JPA    | Implementar los RESTful Web Services de EcoTrack como un monolito modular organizado por bounded contexts, con persistencia mediante Spring Data JPA.                            | https://spring.io/projects/spring-boot      |
| Build Automation                    | Apache Maven (Maven Wrapper)           | Gestionar las dependencias, compilar, ejecutar las pruebas (`mvnw test`) y empaquetar los RESTful Web Services.                                                                  | https://maven.apache.org/                   |
| Database                            | MySQL                                  | Almacenar la información de los bounded contexts. Las pruebas automatizadas del backend usan una base de datos H2 en memoria.                                                    | https://www.mysql.com/                      |
| Backend Testing                     | JUnit 5, Spring Boot Test & MockMvc    | Ejecutar pruebas de dominio, de servicios de aplicación y de controladores REST.                                                                                                 | https://junit.org/junit5/                   |
| API Documentation                   | OpenAPI / Swagger UI (springdoc)       | Documentar y probar los endpoints REST de EcoTrack, con sus operaciones, parámetros, requests y responses.                                                                       | https://springdoc.org/                      |
| Software Architecture Diagrams      | PlantUML (C4-PlantUML)                 | Elaborar los diagramas C4, de clases y de base de datos del Capítulo IV a partir del código implementado.                                                                        | https://plantuml.com/                       |
| Cloud Deployment                    | Microsoft Azure App Service            | Publicar la Frontend Web Application y los RESTful Web Services.                                                                                                                 | https://azure.microsoft.com/                |

Durante el Sprint 1, el esfuerzo de implementación se concentra principalmente en el Landing Page de EcoTrack. Este producto es desarrollado utilizando HTML5, CSS3 y JavaScript y se encuentra publicado mediante GitHub Pages.

La primera versión desplegada se encuentra disponible en:

**EcoTrack Landing Page:**  
https://horizon-opensource.github.io/landing-page/

El código fuente correspondiente se encuentra alojado en el repositorio oficial de Horizon:

**Landing Page Repository:**  
https://github.com/Horizon-OpenSource/landing-page

La Frontend Web Application se implementa con Angular, TypeScript y Angular Material desde el Sprint 2, y los RESTful Web Services con Java, Spring Boot, Spring Data JPA y OpenAPI/Swagger desde el Sprint 3. En el Sprint 4 ambos productos se integran: la Frontend Web Application consume los RESTful Web Services en lugar del Mock API.

### 5.1.2. Source Code Management

El equipo Horizon utiliza Git como sistema de control de versiones distribuido y GitHub como plataforma principal para el alojamiento, seguimiento e integración del código fuente y de la documentación asociada al proyecto EcoTrack.

El uso de GitHub permite mantener un historial verificable de modificaciones, trabajar de forma paralela mediante branches, revisar cambios mediante Pull Requests y publicar versiones estables de los productos desarrollados.

Actualmente, Horizon mantiene los siguientes repositorios:

| Product / Artifact                               | Repository                                                     |
| ------------------------------------------------ | -------------------------------------------------------------- |
| Project Report                                   | https://github.com/Horizon-OpenSource/report                   |
| Landing Page                                     | https://github.com/Horizon-OpenSource/landing-page             |
| Frontend Web Application                         | https://github.com/Horizon-OpenSource/frontend-web-application |
| EcoTrack Platform Mock API (histórico, Sprint 2) | https://github.com/Horizon-OpenSource/ecotrack-platform-mock   |
| Backend Web Services                             | https://github.com/Horizon-OpenSource/backend-web-services     |

La organización de GitHub utilizada por el equipo se encuentra disponible en:

https://github.com/orgs/Horizon-OpenSource/repositories

#### GitFlow Workflow

Para organizar el trabajo colaborativo, Horizon adopta GitFlow como estrategia de branching. Esta estructura permite separar el desarrollo activo de las versiones estables y facilita que cada integrante trabaje en funcionalidades o artefactos específicos sin modificar directamente las ramas principales.

Las ramas consideradas por el equipo son las siguientes:

| Branch      | Purpose                                                                                                            |
| ----------- | ------------------------------------------------------------------------------------------------------------------ |
| `main`      | Contiene versiones estables del producto y sirve como referencia para releases y despliegues.                      |
| `develop`   | Funciona como rama de integración para los cambios desarrollados durante cada Sprint.                              |
| `feature/*` | Permite desarrollar funcionalidades, secciones del reporte o mejoras específicas antes de integrarlas a `develop`. |
| `release/*` | Se utiliza para preparar una nueva versión estable antes de integrarla a `main`.                                   |
| `hotfix/*`  | Permite realizar correcciones urgentes sobre una versión ya publicada.                                             |

El flujo general aplicado por el equipo es el siguiente:

1. Se actualiza la rama `develop` con los últimos cambios disponibles.
2. Se crea una rama `feature/*` a partir de `develop`.
3. El integrante implementa los cambios correspondientes en su feature branch.
4. Los cambios se registran mediante commits utilizando Conventional Commits.
5. La rama se publica en GitHub.
6. Se crea un Pull Request hacia `develop`.
7. El equipo revisa los cambios y resuelve posibles conflictos.
8. Una vez aprobados, los cambios son integrados mediante merge.
9. Cuando se dispone de una versión estable, esta se integra a `main` y puede ser utilizada para generar una release.

En el repositorio del Project Report se han utilizado, entre otras, ramas con la siguiente convención:

```text
feature/chapter-02-requirements-analysis
feature/chapter-03-user-stories
feature/chapter-03-product-backlog
feature/chapter-05-software-configuration-management
```

En los repositorios de código, cada feature branch corresponde a un bounded context o a una funcionalidad concreta, por ejemplo:

```text
feature/emissions-management-tf
feature/carbon-footprint-tf
feature/goals-reduction-plans-tf
feature/data-integration-tf
feature/external-footprint-results-tf
```

El repositorio `ecotrack-platform-mock` se conserva como registro histórico del Sprint 2, cuando la Frontend Web Application consumía un Mock API. En la versión final, los módulos de la Web Application consumen los RESTful Web Services implementados con Spring Boot.

### 5.1.3. Source Code Style Guide & Conventions

El equipo Horizon define convenciones de código para mantener consistencia, legibilidad y mantenibilidad en los diferentes productos de EcoTrack. Estas reglas se aplican al Landing Page, a la Frontend Web Application y a los RESTful Web Services.

Como regla general, los nombres utilizados en el código fuente se redactan en inglés. Asimismo, se adoptan convenciones reconocidas para HTML, CSS, JavaScript, TypeScript, Angular, Java y Spring Boot.

#### HTML5 Conventions

Para la estructura de la Landing Page se utiliza HTML5 semántico. Esto permite organizar el contenido de manera clara y mejorar tanto la accesibilidad como la interpretación del documento por navegadores y herramientas de asistencia.

Las principales convenciones aplicadas son:

- Utilizar etiquetas HTML5 semánticas como `header`, `nav`, `main`, `section`, `article` y `footer`.
- Escribir etiquetas y atributos en minúsculas.
- Mantener una jerarquía consistente de encabezados.
- Utilizar nombres descriptivos en inglés para atributos `id` y `class`.
- Incluir el atributo `alt` en las imágenes que transmiten información.
- Utilizar atributos ARIA cuando sean necesarios para mejorar la accesibilidad.
- Evitar estilos y scripts embebidos cuando puedan mantenerse en archivos independientes.
- Mantener una indentación consistente dentro del documento.

Ejemplo:

```html
<section id="features" class="features-section">
  <div class="section-header">
    <span class="section-label">Core Capabilities</span>
    <h2>Everything you need to manage your carbon footprint</h2>
  </div>
</section>
```

#### TypeScript and Angular Conventions

La Frontend Web Application sigue la [Angular Style Guide](https://angular.dev/style-guide) y las recomendaciones de TypeScript:

- Una carpeta por bounded context (`emissions-management`, `carbon-footprint-calculation`, `goals-reduction-plans`, `data-integration`, etc.), dividida en `domain`, `application`, `infrastructure` y `presentation`.
- Nombres de archivos en `kebab-case` con el tipo como sufijo (`goals.store.ts`, `goals.repository.ts`, `goals-page.ts`); clases, interfaces y tipos en `PascalCase`; variables, métodos y propiedades en `camelCase`; constantes en `UPPER_SNAKE_CASE`.
- Componentes standalone; el estado de cada módulo se mantiene en un store con signals.
- La capa de presentación no conoce los endpoints: usa un repositorio abstracto (puerto) del dominio, implementado en `infrastructure`. Los datos de otros bounded contexts se obtienen mediante servicios anti-corruption layer (ACL).
- Ningún texto visible se escribe directamente en las plantillas: se usan claves de traducción de ngx-translate, con inglés como idioma por defecto y español como alternativo.
- Componentes visuales de Angular Material.

Ejemplo:

```typescript
export abstract class GoalsRepository {
  abstract getAll(organizationId: number): Observable<ReductionGoal[]>;
  abstract create(
    organizationId: number,
    input: GoalInput,
  ): Observable<ReductionGoal>;
  abstract updateStatus(
    goalId: string,
    status: GoalStatus,
  ): Observable<ReductionGoal>;
}
```

#### Java and Spring Boot Conventions

Los RESTful Web Services siguen la [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) y las convenciones de Spring Boot:

- Un paquete por bounded context (`emissions`, `carbonfootprint`, `goals`, `dataintegration`, etc.), dividido en `domain`, `application`, `infrastructure` e `interfaces`.
- Clases en `PascalCase`, métodos y atributos en `camelCase`, constantes en `UPPER_SNAKE_CASE` y paquetes en minúsculas.
- Los agregados validan sus propias reglas de negocio; los servicios de aplicación coordinan los casos de uso.
- Cada bounded context es dueño de sus tablas. La comunicación con otros contextos se realiza solo mediante su facade publicada (`EmissionsContextFacade`, `CarbonFootprintContextFacade`, etc.) y servicios ACL.
- Los controladores REST usan rutas en plural y `kebab-case` bajo `/api/v1` (por ejemplo, `/api/v1/reduction-goals`), recursos (`*Resource`) para las respuestas y anotaciones OpenAPI para documentarlos.

Ejemplo:

```java
@RestController
@RequestMapping("/api/v1/reduction-goals")
@Tag(name = "Reduction goals", description = "Goals and Reduction Plans: goals, reduction plans, environmental initiatives and progress")
public class ReductionGoalController { ... }
```

#### Conventional Commits

Los mensajes de commit siguen la especificación [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): description`, en inglés y en modo imperativo. Los tipos utilizados son `feat`, `fix`, `docs`, `test`, `build`, `refactor` y `chore`, y el scope indica el bounded context o el área afectada.

```text
feat(goals): add reduction goal aggregate with plans and initiatives
test(data-integration): add domain, service and controller tests
docs(report): update C4, component, class and per-context database diagrams from the implemented code
```

---

### 5.1.4. Software Deployment Configuration

El equipo Horizon define una estrategia de despliegue para los diferentes productos digitales que conforman EcoTrack. El objetivo es que las versiones estables del software puedan ser publicadas a partir del código fuente almacenado en GitHub y queden disponibles mediante URLs accesibles para usuarios y miembros del equipo.

El Landing Page se publica en GitHub Pages desde el Sprint 1. La Frontend Web Application y los RESTful Web Services se publican en Microsoft Azure App Service.

#### Landing Page Deployment

El Landing Page de EcoTrack fue desarrollado utilizando HTML5, CSS3 y JavaScript y se encuentra almacenado en el repositorio oficial de Horizon:

**Repository:**  
https://github.com/Horizon-OpenSource/landing-page

Para la publicación de la primera versión se utilizó **GitHub Pages** como plataforma de despliegue.

La configuración utilizada fue la siguiente:

| Deployment Property    | Configuration                                      |
| ---------------------- | -------------------------------------------------- |
| Product                | EcoTrack Landing Page                              |
| Source Code Repository | https://github.com/Horizon-OpenSource/landing-page |
| Deployment Platform    | GitHub Pages                                       |
| Deployment Branch      | `main`                                             |
| Deployment Mode        | Manual configuration for the first stable version  |
| Release                | `v1.0.0`                                           |
| Public URL             | https://horizon-opensource.github.io/landing-page/ |

El proceso realizado para desplegar la primera versión estable del Landing Page fue el siguiente:

1. Se verificó localmente el funcionamiento del Landing Page, incluyendo navegación, contenido, diseño responsive e internacionalización.
2. Los cambios desarrollados fueron integrados en el repositorio oficial de Horizon.
3. Se consolidó una versión estable del producto en la rama `main`.
4. Desde la configuración del repositorio en GitHub se habilitó GitHub Pages.
5. Se seleccionó la rama `main` como fuente para la publicación.
6. GitHub Pages procesó los archivos estáticos del proyecto y generó una URL pública.
7. Se verificó el correcto acceso al Landing Page desplegado desde diferentes tamaños de pantalla.
8. Una vez validada la primera versión estable, se creó la release `v1.0.0` utilizando Semantic Versioning.

La versión desplegada se encuentra disponible en:

**EcoTrack Landing Page:**  
https://horizon-opensource.github.io/landing-page/

La release correspondiente se identifica como:

```text
v1.0.0
```

#### Frontend Web Application Deployment

| Deployment Property    | Configuration                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------- |
| Product                | EcoTrack Frontend Web Application                                                     |
| Source Code Repository | https://github.com/Horizon-OpenSource/frontend-web-application                        |
| Deployment Platform    | Microsoft Azure App Service                                                           |
| Build                  | `ng build` (Angular production build)                                                 |
| Backend URL            | `BACKEND_API_BASE_URL` in `src/app/shared/infrastructure/api/api.config.ts`           |
| Public URL             | https://frontend-web-application-hsguchejhuepgybe.northcentralus-01.azurewebsites.net/sign-in |

#### Backend Web Services Deployment

| Deployment Property    | Configuration                                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| Product                | EcoTrack RESTful Web Services                                                                           |
| Source Code Repository | https://github.com/Horizon-OpenSource/backend-web-services                                              |
| Deployment Platform    | Microsoft Azure App Service (Java)                                                                      |
| Build                  | `mvnw clean package` (executable Spring Boot JAR)                                                       |
| Database               | MySQL                                                                                                   |
| Swagger UI             | https://ecotrack-backend-av2-a2cdbrbab9f0hfax.northcentralus-01.azurewebsites.net/swagger-ui/index.html |

El backend no guarda credenciales en el repositorio. Su configuración se lee de variables de entorno definidas en la configuración de la aplicación de Azure App Service:

| Environment Variable   | Purpose                                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------------------- |
| `DB_URL`               | URL JDBC de la base de datos MySQL.                                                                  |
| `DB_USER`              | Usuario de la base de datos.                                                                         |
| `DB_PASSWORD`          | Contraseña de la base de datos.                                                                      |
| `CORS_ALLOWED_ORIGINS` | Orígenes autorizados para llamar a la API, separados por comas (URL de la Frontend Web Application). |

Si una variable no está definida, se usa el valor local de `application.properties` (MySQL en `localhost:3306` y los orígenes `http://localhost:4200` y la URL de la Frontend Web Application).

<!-- Pendiente de confirmar con el equipo antes de la entrega: proveedor de la base de datos MySQL de producción (la demostración AV2 usó el perfil H2 en memoria `av2-demo` de la rama chore/av2-azure-deployment) y versión de Java del App Service (esa rama usa Java 25; develop usa Java 27). -->

El proceso de despliegue de la versión final es:

1. Se integran las feature branches en `develop` mediante Pull Requests revisados y se verifica que pasen las pruebas (`mvnw test` y `ng test`).
2. Se integra `develop` en `main` a través de una rama `release/*`.
3. Se compila el backend con `mvnw clean package` y se publica el JAR en Azure App Service con las variables de entorno anteriores.
4. Se compila la Frontend Web Application con `ng build` y se publica en Azure App Service.
5. Se verifica la documentación en Swagger UI y el funcionamiento de la Web Application contra el backend desplegado.
6. Se crea la release correspondiente con Semantic Versioning.

---

## 5.2. Landing Page, Services & Applications Implementation

### 5.2.1. Sprint 1

#### 5.2.1.1. Sprint Planning 1

El Sprint Planning 1 se realizó al inicio de la segunda semana del proyecto con la participación de todos los integrantes de Horizon. La reunión se llevó a cabo de manera presencial en el salón de clases después de finalizar la sesión del curso.

Durante esta reunión se definió el alcance inicial de implementación para Sprint 1, priorizando la construcción y publicación de la primera versión del Landing Page de EcoTrack. Asimismo, se revisaron las User Stories relacionadas con la presentación del producto, sus beneficios, principales funcionalidades, planes disponibles y mecanismos de contacto.

La coordinación iniciada durante la reunión presencial continuó el mismo día mediante WhatsApp. A lo largo del Sprint, el equipo mantuvo reuniones adicionales antes y después de las clases, además de sesiones virtuales principalmente mediante Discord, con el objetivo de revisar avances, coordinar actividades y resolver observaciones relacionadas con la entrega.

| Sprint Planning Background         | Details                                                                                                                                          |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Sprint #**                       | Sprint 1                                                                                                                                         |
| **Date**                           | 2026-08-31                                                                                                                                       |
| **Time**                           | 10:30 PM                                                                                                                                         |
| **Location**                       | Presencial, salón de clases después de la sesión del curso                                                                                       |
| **Prepared By**                    | Tello Murga, Javier Oswaldo                                                                                                                      |
| **Attendees to Planning Meeting**  | Lacuta Lima, Alex Rodrigo; Espinoza Flores, Aaron André; Payesa Torres, Harrison Hubert; Tello Murga, Javier Oswaldo; Torres Diaz, Rolando Andre |
| **Sprint 0 Review Summary**        | No aplica. Sprint 1 corresponde a la primera iteración de desarrollo del proyecto.                                                               |
| **Sprint 0 Retrospective Summary** | No aplica. Al tratarse del primer Sprint, no existe una iteración anterior sobre la cual realizar una retrospectiva.                             |

##### Sprint Goal & User Stories

El Sprint 1 tiene como propósito generar un primer acercamiento entre EcoTrack y sus potenciales clientes, facilitando el conocimiento de la propuesta de valor del producto.

**Objetivo del Sprint 1**

> **Nuestro enfoque** es lograr que las empresas exportadoras, corporaciones y medianas empresas industriales conozcan EcoTrack e identifiquen cómo la solución puede contribuir a mejorar su gestión ambiental.
>
> **Consideramos que** esto permitirá generar interés en el producto, facilitar la evaluación de sus beneficios y ofrecer a los potenciales clientes información para seleccionar un plan acorde con sus necesidades.
>
> **Confirmaremos el cumplimiento del objetivo cuando** los visitantes puedan identificar la propuesta de valor de EcoTrack, reconocer sus principales beneficios y funcionalidades, consultar los planes disponibles y localizar los canales de contacto.

Las User Stories consideradas para el alcance del Sprint 1 corresponden a las historias de mayor prioridad relacionadas con la presentación comercial de EcoTrack:

| User Story Id | User Story Title                        | Story Points |
| ------------- | --------------------------------------- | -----------: |
| US-01         | Conocer EcoTrack                        |            2 |
| US-03         | Conocer las funcionalidades principales |            2 |
| US-04         | Conocer los planes disponibles          |            2 |
| US-02         | Conocer los beneficios de EcoTrack      |            2 |
| US-05         | Contactar al equipo de EcoTrack         |            3 |
| **Total**     |                                         |       **11** |

| Sprint Metric           |           Value |
| ----------------------- | --------------: |
| **Sprint 1 Velocity**   | 11 Story Points |
| **Sum of Story Points** | 11 Story Points |

El alcance seleccionado mantiene coherencia con la prioridad definida en el Product Backlog, donde las primeras User Stories están orientadas al Landing Page. De esta manera, el Sprint permite disponer de una primera versión visible y desplegada de EcoTrack que servirá como base para las siguientes iteraciones del producto.

#### 5.2.1.2. Aspect Leaders and Collaborators

Durante Sprint 1, el equipo Horizon organizó el trabajo mediante una Leadership-and-Collaboration Matrix (LACX). Esta matriz permite identificar qué integrante asumió el liderazgo de cada aspecto considerado dentro del alcance del Sprint y qué miembros participaron como colaboradores.

Para esta primera iteración, Javier Oswaldo Tello Murga asumió el liderazgo principal del desarrollo e integración del Landing Page, con la colaboración de los demás integrantes de Horizon. El trabajo conjunto incluyó implementación, revisión de contenido, validación visual, responsividad, internacionalización y despliegue.

Los principales aspectos considerados durante Sprint 1 fueron:

- Landing Page Implementation.
- UX/UI and Content Integration.
- Responsive Design and Accessibility.
- Internationalization.
- Deployment and Release Management.

La siguiente matriz resume la participación de los integrantes del equipo:

| Team Member                    | GitHub Username | Landing Page Implementation | UX/UI and Content Integration | Responsive Design and Accessibility | Internationalization | Deployment and Release Management |
| ------------------------------ | --------------- | --------------------------- | ----------------------------- | ----------------------------------- | -------------------- | --------------------------------- |
| Lacuta Lima, Alex Rodrigo      | `alexrodrigoll` | C                           | C                             | C                                   | C                    | C                                 |
| Espinoza Flores, Aaron André   | `pisure`        | C                           | C                             | C                                   | C                    | C                                 |
| Payesa Torres, Harrison Hubert | `Harrison1024`  | C                           | C                             | C                                   | C                    | C                                 |
| Tello Murga, Javier Oswaldo    | `JavierTello20` | L                           | L                             | L                                   | L                    | L                                 |
| Torres Diaz, Rolando Andre     | `ROLO194`       | C                           | C                             | C                                   | C                    | C                                 |

**Legend:**

- `L`: Leader.
- `C`: Collaborator.

La distribución presentada refleja la dinámica utilizada durante Sprint 1. Aunque el liderazgo principal del desarrollo estuvo a cargo de Javier Tello, los demás integrantes participaron en actividades de revisión, coordinación, validación y soporte durante la construcción de la primera versión del Landing Page.

La coordinación del equipo se realizó mediante reuniones presenciales antes y después de las sesiones del curso, así como mediante Discord y WhatsApp. Esta colaboración permitió revisar avances de manera progresiva y mantener alineados tanto los contenidos del Project Report como la implementación del producto.

#### 5.2.1.3. Sprint Backlog 1

El Sprint Backlog 1 reúne las User Stories seleccionadas para alcanzar el objetivo de la primera iteración de EcoTrack. El trabajo se concentró en implementar y publicar la primera versión del Landing Page, permitiendo presentar la propuesta de valor del producto, sus beneficios, funcionalidades principales, planes disponibles y canales de contacto.

Las historias seleccionadas corresponden a las primeras prioridades del Product Backlog y suman un total de **11 Story Points**.

Para organizar y realizar seguimiento al trabajo del Sprint, Horizon utilizó el Board público de Trello:

**Sprint Board:**  
https://trello.com/b/EEnlW0f1

La siguiente captura presenta las User Stories correspondientes al Sprint 1:

![Sprint 1 Backlog Board](assets/chapter-05/sprint-01-backlog-board.png)

Las User Stories fueron descompuestas en Work Items considerando las actividades necesarias para implementar, revisar y desplegar el Landing Page.

| Sprint # | Story Id                              | Story Title                             | Task Id | Task Title                                | Task Description                                                                                                                                                            | Estimation (Hours) | Assigned To                      | Status |
| -------- | ------------------------------------- | --------------------------------------- | ------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -----------------: | -------------------------------- | ------ |
| Sprint 1 | US-01                                 | Conocer EcoTrack                        | T-01    | Implement Landing Page hero               | Implementar el Hero y la presentación principal de EcoTrack, comunicando el propósito y propuesta de valor del producto.                                                    |                  3 | JavierTello20                    | Done   |
| Sprint 1 | US-01                                 | Conocer EcoTrack                        | T-02    | Review Landing Page content               | Revisar que el contenido principal del Landing Page mantenga coherencia con la propuesta de valor y alcance actualizado de EcoTrack.                                        |                  2 | JavierTello20                    | Done   |
| Sprint 1 | US-02                                 | Conocer los beneficios de EcoTrack      | T-03    | Implement problem and benefits section    | Implementar la sección que explica el problema identificado y los principales beneficios que ofrece EcoTrack a sus segmentos objetivo.                                      |                  3 | JavierTello20 / alexrodrigoll    | Done   |
| Sprint 1 | US-03                                 | Conocer las funcionalidades principales | T-04    | Implement core capabilities section       | Implementar la sección que presenta las principales capacidades de EcoTrack, incluyendo gestión de emisiones, cálculo de huella, metas, analítica y gestión organizacional. |                  3 | JavierTello20                    | Done   |
| Sprint 1 | —                                     | Additional Sprint Task                  | T-12    | Implement environmental standards section | Implementar la sección informativa sobre estándares y referencias ambientales consideradas por EcoTrack, incluyendo los ajustes responsive asociados.                       |                  3 | pisure                           | Done   |
| Sprint 1 | US-01 / US-02 / US-03 / US-04 / US-05 | Landing Page experience                 | T-07    | Implement responsive behavior             | Adaptar la interfaz para garantizar una correcta visualización en desktop, tablet y mobile.                                                                                 |                  4 | JavierTello20 / pisure / ROLO194 | Done   |
| Sprint 1 | US-01 / US-02 / US-03 / US-04 / US-05 | Landing Page experience                 | T-08    | Implement internationalization            | Implementar soporte de idioma inglés y español, manteniendo inglés como idioma predeterminado.                                                                              |                  3 | Harrison1024                     | Done   |
| Sprint 1 | US-01 / US-02 / US-03 / US-04 / US-05 | Landing Page experience                 | T-09    | Improve accessibility                     | Incorporar atributos ARIA, textos alternativos y ajustes de accesibilidad aplicables al Landing Page.                                                                       |                  2 | Harrison1024 / alexrodrigoll     | Done   |
| Sprint 1 | US-01 / US-02 / US-03 / US-04 / US-05 | Landing Page delivery                   | T-10    | Deploy Landing Page                       | Configurar GitHub Pages y publicar la primera versión estable del Landing Page desde la rama `main`.                                                                        |                  2 | JavierTello20                    | Done   |
| Sprint 1 | US-01 / US-02 / US-03 / US-04 / US-05 | Landing Page delivery                   | T-11    | Validate Sprint 1 implementation          | Revisar navegación, contenido, responsividad, idiomas y versión desplegada antes de consolidar la release inicial.                                                          |                  2 | JavierTello20                    | Done   |

Al cierre del Sprint 1, las User Stories seleccionadas fueron completadas y la primera versión estable del Landing Page quedó publicada mediante GitHub Pages. Las actividades transversales de responsividad, internacionalización, accesibilidad, revisión y despliegue permitieron complementar las funcionalidades asociadas directamente con cada historia.

#### Trazabilidad de Work Items por User Story

La siguiente tabla presenta la relación entre cada User Story y las tareas específicas y transversales correspondientes al Sprint 1.

| User Story | Work Items relacionados                  |
| ---------- | ---------------------------------------- |
| US-01      | T-01, T-02, T-07, T-08, T-09, T-10, T-11 |
| US-02      | T-03, T-07, T-08, T-09, T-10, T-11       |
| US-03      | T-04, T-07, T-08, T-09, T-10, T-11       |
| US-04      | T-07, T-08, T-09, T-10, T-11             |
| US-05      | T-07, T-08, T-09, T-10, T-11             |

Las tareas transversales contribuyen al cumplimiento de varias User Stories. Sus estimaciones se contabilizan una sola vez dentro del esfuerzo total del Sprint, evitando duplicar las horas de trabajo.

#### 5.2.1.4. Development Evidence for Sprint Review

Durante Sprint 1, el equipo Horizon implementó progresivamente la primera versión del Landing Page de EcoTrack. El desarrollo fue organizado mediante feature branches que posteriormente fueron integradas a `develop` a través de merges y Pull Requests.

La implementación incluyó la estructura inicial del proyecto, navegación responsive, Hero section, presentación del problema y beneficios, segmentos objetivo, capacidades principales de EcoTrack, alcances de emisiones, proceso de funcionamiento, estándares ambientales, planes de suscripción, sección de contacto, footer, internacionalización y mejoras de accesibilidad.

Además, se realizaron ajustes responsive y refinamientos de contenido antes de consolidar la versión estable del producto en la rama `main`.

**Repository:**  
https://github.com/Horizon-OpenSource/landing-page

Los siguientes commits representan las principales actividades de implementación realizadas durante Sprint 1:

| Repository                        | Branch                            | Commit Id | Commit Message                                                                        | Commit Message Body | Committed on |
| --------------------------------- | --------------------------------- | --------- | ------------------------------------------------------------------------------------- | ------------------- | ------------ |
| `Horizon-OpenSource/landing-page` | `main`                            | `19c8209` | `chore: initialize landing page repository`                                           | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/landing-page-structure`  | `81d62dc` | `chore(landing): set up landing page project structure`                               | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/header-navigation`       | `fa87771` | `feat(header): implement desktop navigation`                                          | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/header-navigation`       | `679a909` | `feat(header): implement responsive mobile navigation`                                | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/header-navigation`       | `c20108c` | `fix(header): add standards navigation link`                                          | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/hero-section`            | `f635d0f` | `feat(hero): implement responsive EcoTrack hero section`                              | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/hero-section`            | `c82e06b` | `fix(header): prevent navigation wrapping on tablet widths`                           | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/problem-benefits`        | `19132ab` | `feat(problem): implement problem and benefits section`                               | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/style-modularization`    | `81077cf` | `refactor(styles): modularize landing page styles`                                    | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/target-segments`         | `2bd4430` | `feat(segments): add EcoTrack target segments section`                                | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/features-section`        | `43eb7e3` | `feat(features): implement EcoTrack core capabilities section`                        | —                   | 2026-09-15   |
| `Horizon-OpenSource/landing-page` | `feature/features-section`        | `7f4074e` | `feat(features): implement core capabilities and component responsive styles`         | —                   | 2026-09-16   |
| `Horizon-OpenSource/landing-page` | `feature/emission-scopes`         | `30f0ab9` | `feat(scopes): implement emission scopes section`                                     | —                   | 2026-09-16   |
| `Horizon-OpenSource/landing-page` | `feature/how-it-works`            | `4e9bf34` | `feat(process): implement EcoTrack how it works section`                              | —                   | 2026-09-16   |
| `Horizon-OpenSource/landing-page` | `feature/tablet-layout-fixes`     | `21b6cfd` | `fix(responsive): improve tablet layout and process connectors`                       | —                   | 2026-09-16   |
| `Horizon-OpenSource/landing-page` | `feature/landing-animations`      | `2508ba4` | `feat(ui): add accessible scroll reveal animations`                                   | —                   | 2026-09-16   |
| `Horizon-OpenSource/landing-page` | `feature/landing-animations`      | `8b0c2af` | `feat(hero): add subtle entrance animation`                                           | —                   | 2026-09-16   |
| `Horizon-OpenSource/landing-page` | `feature/landing-animations`      | `07c9b4f` | `fix(navigation): offset anchor scrolling for sticky header`                          | —                   | 2026-09-16   |
| `Horizon-OpenSource/landing-page` | `feature/landing-animations`      | `ffe96fd` | `feat(navigation): add active section scroll tracking`                                | —                   | 2026-09-16   |
| `Horizon-OpenSource/landing-page` | `feature/content-copy-refinement` | `25e1769` | `feat(content): refine EcoTrack landing page marketing copy`                          | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `standards-section`               | `cc31207` | `feat(standards): implement environmental standards section`                          | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `standards-section`               | `d18faa7` | `feat(standards): improve responsive layout`                                          | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `feature/plans-and-cta`           | `aa591b5` | `feat(plans): implement EcoTrack subscription plans`                                  | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `feature/plans-and-cta`           | `fd306f2` | `fix(plans): improve responsive pricing layout`                                       | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `feature/contact-and-about`       | `d33f4f7` | `feat(contact): implement EcoTrack contact section`                                   | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `feature/contact-and-about`       | `0e72891` | `feat(contact): add temporary handling of the form`                                   | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `feature/contact-and-about`       | `5b3f4c8` | `feat(styles): add the contact and about`                                             | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `feature/footer-structure`        | `9bfdb72` | `feat(footer): implement footer structure and include contact/plans styles`           | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `feature/footer-structure`        | `e953e3d` | `feat(footer): implement footer styles`                                               | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `feature/i18n-accessibility`      | `b5916be` | `feat(i18n): add bilingual translations, accessibility labels and localized metadata` | —                   | 2026-09-17   |
| `Horizon-OpenSource/landing-page` | `main`                            | `efd7f96` | `Merge pull request #7 from Horizon-OpenSource/develop`                               | —                   | 2026-09-18   |

Los commits evidencian una estrategia incremental de desarrollo en la que las diferentes secciones y mejoras fueron implementadas de manera independiente antes de su integración. Asimismo, el historial evidencia la participación de distintos miembros del equipo en la implementación del Landing Page.

Entre las contribuciones realizadas durante Sprint 1 se identifican:

- **Javier Tello Murga:** configuración inicial del proyecto, navegación, Hero, problema y beneficios, segmentos objetivo, capacidades principales, emisión scopes, proceso de funcionamiento, comportamiento responsive, animaciones, contenido e integración general.
- **Aaron Espinoza (`psure`):** implementación de la sección de estándares ambientales y mejoras responsive asociadas.
- **Rolando Torres:** implementación de los planes de suscripción y mejoras responsive de la sección de pricing.
- **Alex Lacuta:** implementación de la sección de contacto, comportamiento inicial del formulario y estilos relacionados.
- **Harrison Payesa:** implementación del footer e internacionalización, etiquetas de accesibilidad y metadata localizada.

Finalmente, los cambios de las diferentes feature branches fueron integrados en `develop` y posteriormente consolidados en `main` mediante el Pull Request #7. Este proceso produjo la versión estable utilizada para el despliegue del Landing Page y para la release `v1.0.0`.

#### 5.2.1.5. Execution Evidence for Sprint Review

Durante Sprint 1, Horizon completó la primera versión funcional del Landing Page de EcoTrack. La implementación permite presentar públicamente la propuesta de valor del producto, sus segmentos objetivo, principales capacidades, proceso de funcionamiento, información sobre emisiones, planes disponibles y canales de contacto.

El Landing Page fue desarrollado aplicando Responsive Web Design, navegación entre secciones, internacionalización en inglés y español y mejoras de accesibilidad. La versión resultante fue integrada en la rama estable y posteriormente desplegada mediante GitHub Pages.

La versión implementada durante Sprint 1 puede ser consultada en:

**EcoTrack Landing Page:**  
https://horizon-opensource.github.io/landing-page/

A continuación, se presentan las principales vistas implementadas durante el Sprint.

##### Landing Page Hero

La vista inicial presenta la identidad de EcoTrack y comunica su propuesta principal de valor relacionada con la centralización, medición y gestión de la huella de carbono organizacional.

![EcoTrack Landing Page Hero](assets/chapter-05/sprint-01-hero.png)

##### Target Customer Segments

La sección de segmentos objetivo presenta los principales grupos de organizaciones para los cuales EcoTrack ha sido diseñado: empresas exportadoras y corporaciones o medianas empresas industriales.

![EcoTrack Target Customer Segments](assets/chapter-05/sprint-01-target-segments.png)

##### Core Capabilities

La sección de capacidades principales comunica las funcionalidades centrales consideradas dentro de EcoTrack, incluyendo gestión organizacional, gestión de emisiones, cálculo de huella de carbono, metas y planes de reducción, y analítica y reportes.

![EcoTrack Core Capabilities](assets/chapter-05/sprint-01-features.png)

##### How EcoTrack Works

La sección How It Works resume el flujo general que sigue una organización al utilizar EcoTrack, desde el registro de emisiones hasta la generación de información útil para el seguimiento y reporte ambiental.

![EcoTrack How It Works](assets/chapter-05/sprint-01-how-it-works.png)

##### Subscription Plans

La Landing Page presenta los planes comerciales disponibles para EcoTrack, permitiendo que los potenciales clientes comparen las alternativas definidas para diferentes niveles de necesidad y tamaño organizacional.

![EcoTrack Subscription Plans](assets/chapter-05/sprint-01-plans-contact.png)

##### Contact Section

La sección de contacto permite que los potenciales clientes identifiquen los canales disponibles para solicitar información adicional sobre EcoTrack y establecer comunicación con el equipo Horizon.

![EcoTrack Contact Section](assets/chapter-05/sprint-01-contact.png)

##### Sprint 1 Execution Video

Como evidencia complementaria de ejecución, el equipo realizó una demostración de la versión desplegada del Landing Page. El video presenta la navegación entre las principales secciones, el comportamiento responsive, el cambio de idioma y las funcionalidades implementadas durante Sprint 1.

**Video URL:**  
https://youtu.be/u3VgMwPC1w8

La evidencia presentada permite comprobar el cumplimiento del Sprint Goal, ya que los visitantes pueden acceder públicamente al Landing Page, navegar por sus principales secciones e identificar la propuesta de valor, capacidades, planes y mecanismos de contacto de EcoTrack.

#### 5.2.1.6. Services Documentation Evidence for Sprint Review

Durante Sprint 1, el alcance de implementación del equipo Horizon estuvo enfocado en el desarrollo y despliegue de la primera versión del Landing Page de EcoTrack.

En esta iteración no se implementaron RESTful Web Services ni endpoints asociados al backend de la solución. Por este motivo, no se generó documentación de servicios mediante OpenAPI Specification o Swagger durante Sprint 1.

Los Web Services forman parte del alcance técnico definido para EcoTrack y serán implementados en posteriores Sprints utilizando Java, Spring Boot y Spring Data JPA. Una vez que el backend sea incorporado al desarrollo, esta sección incluirá la documentación correspondiente a los endpoints implementados, considerando:

- HTTP method.
- Endpoint path.
- Request parameters.
- Request body, cuando corresponda.
- Response structure.
- HTTP status codes.
- Examples of requests and responses.
- OpenAPI / Swagger documentation URL.
- Related repository and commit identifiers.

Para Sprint 1, el estado de documentación de servicios es el siguiente:

| Service Documentation Item          | Sprint 1 Status                |
| ----------------------------------- | ------------------------------ |
| RESTful Web Services implementation | Not implemented in this Sprint |
| OpenAPI Specification               | Not applicable in Sprint 1     |
| Swagger documentation               | Not applicable in Sprint 1     |
| Documented endpoints                | 0                              |
| Backend repository evidence         | Not applicable in Sprint 1     |

La ausencia de endpoints documentados en esta iteración responde al alcance planificado del Sprint y no representa una funcionalidad pendiente dentro de los objetivos definidos para Sprint 1. La implementación y documentación de Web Services será incorporada progresivamente cuando estos productos formen parte del alcance de los siguientes Sprints.

#### 5.2.1.7. Software Deployment Evidence for Sprint Review

Durante Sprint 1, Horizon realizó el despliegue de la primera versión estable del Landing Page de EcoTrack. El objetivo del proceso fue disponer de una versión pública y accesible del producto que permitiera validar el resultado de la implementación realizada durante la iteración.

La Landing Page se encuentra alojado en el repositorio oficial de Horizon:

**Repository:**  
https://github.com/Horizon-OpenSource/landing-page

Para el despliegue se utilizó **GitHub Pages**, aprovechando que el producto fue desarrollado utilizando HTML5, CSS3 y JavaScript y no requiere un proceso de compilación asociado a un framework frontend.

La configuración inicial del despliegue fue realizada manualmente y se utilizó la rama `main` como fuente de la versión estable.

La información principal del despliegue es la siguiente:

| Deployment Item          | Sprint 1 Configuration                              |
| ------------------------ | --------------------------------------------------- |
| Product                  | EcoTrack Landing Page                               |
| Repository               | https://github.com/Horizon-OpenSource/landing-page  |
| Deployment Platform      | GitHub Pages                                        |
| Source Branch            | `main`                                              |
| Deployment Configuration | Manual configuration for the first deployed version |
| Stable Release           | `v1.0.0`                                            |
| Public URL               | https://horizon-opensource.github.io/landing-page/  |
| Status                   | Deployed                                            |

##### GitHub Pages Configuration

Para realizar la publicación, se configuró GitHub Pages desde la sección de configuración del repositorio del Landing Page. La rama `main` fue utilizada como fuente para publicar la versión estable del producto.

La siguiente captura evidencia la configuración utilizada para el despliegue mediante GitHub Pages:

![Sprint 1 GitHub Pages Configuration](assets/chapter-05/sprint-01-github-pages-configuration.png)

El proceso aplicado durante Sprint 1 fue el siguiente:

1. Se verificó localmente el funcionamiento de las secciones implementadas en el Landing Page.
2. Las funcionalidades desarrolladas en las diferentes feature branches fueron integradas progresivamente en `develop`.
3. Los cambios consolidados fueron revisados antes de preparar la versión estable.
4. La rama `develop` fue integrada en `main` mediante Pull Request.
5. Se configuró GitHub Pages para publicar el contenido disponible desde la rama `main`.
6. Se verificó el acceso a la URL pública generada.
7. Se comprobó la navegación y visualización de las principales secciones de EcoTrack desde la versión desplegada.
8. La versión estable fue identificada mediante la release `v1.0.0`.

##### Deployed Landing Page

Como resultado del proceso de deployment, la Landing Page quedó disponible públicamente mediante la siguiente dirección:

**EcoTrack Landing Page:**  
https://horizon-opensource.github.io/landing-page/

La siguiente evidencia muestra la primera versión desplegada y accesible públicamente:

![Sprint 1 EcoTrack Landing Page Deployment](assets/chapter-05/sprint-01-landing-deployed.png)

El despliegue permitió cumplir con uno de los principales resultados esperados para Sprint 1: disponer de una primera versión funcional y pública del Landing Page de EcoTrack. Esta versión permite acceder a la propuesta de valor, segmentos objetivo, principales capacidades, alcances de emisiones, proceso de funcionamiento, estándares de referencia, planes de suscripción y canales de contacto del producto.

La publicación realizada durante Sprint 1 servirá como base para las siguientes iteraciones, en las que el Landing Page podrá continuar evolucionando junto con la futura Frontend Web Application y los RESTful Web Services.

#### 5.2.1.8. Team Collaboration Insights during Sprint

##### Shared Face-to-Face Collaboration Evidence — Sprint 1

Como referencia transversal del trabajo colaborativo del equipo Horizon, se incluyen las fotografías compartidas de una sesión presencial en el laboratorio de cómputo. Son las mismas imágenes presentadas en el Sprint 4; no se dispone de una fecha verificada que permita atribuirlas específicamente al Sprint 1. Las evidencias propias de este sprint se mantienen en las secciones correspondientes.

![Horizon - Evidencia fotográfica compartida 1](assets/chapter-05/sprint-04-team-collaboration-01.png)

_Figure: Horizon — Shared face-to-face collaboration evidence 1._

![Horizon - Evidencia fotográfica compartida 2](assets/chapter-05/sprint-04-team-collaboration-02.png)

_Figure: Horizon — Shared face-to-face collaboration evidence 2._

Durante Sprint 1, los integrantes de Horizon colaboraron en la implementación de la primera versión del Landing Page de EcoTrack utilizando Git y GitHub como principales herramientas para la gestión e integración del código fuente.

El desarrollo fue organizado mediante feature branches, permitiendo que los miembros del equipo trabajaran en diferentes secciones del Landing Page antes de integrar sus cambios a la rama `develop`. Posteriormente, las contribuciones fueron revisadas e integradas mediante Pull Requests y finalmente consolidadas en la rama `main`.

La coordinación del trabajo se realizó mediante reuniones presenciales antes y después de las clases, así como mediante Discord y WhatsApp. Estas reuniones permitieron revisar avances, distribuir actividades, resolver observaciones y mantener consistencia entre el contenido del Project Report y la implementación del Landing Page.

Las principales contribuciones realizadas por los integrantes durante Sprint 1 fueron las siguientes:

| Team Member                    | GitHub Username | Main Contribution during Sprint 1                                                                                                                                                                                                                                                           |
| ------------------------------ | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lacuta Lima, Alex Rodrigo      | `alexrodrigoll` | Implementación de la sección de contacto, comportamiento inicial del formulario y estilos asociados. También colaboró en actividades de accesibilidad y revisión del Landing Page.                                                                                                          |
| Espinoza Flores, Aaron André   | `pisure`        | Implementación de la sección de estándares ambientales y mejoras responsive asociadas.                                                                                                                                                                                                      |
| Payesa Torres, Harrison Hubert | `Harrison1024`  | Implementación del footer, internacionalización EN/ES, etiquetas de accesibilidad y metadata localizada.                                                                                                                                                                                    |
| Tello Murga, Javier Oswaldo    | `JavierTello20` | Liderazgo e integración general del desarrollo. Implementación de estructura inicial, navegación, Hero, problema y beneficios, segmentos objetivo, capacidades principales, emission scopes, How It Works, responsividad, animaciones, refinamiento de contenido, integración y despliegue. |
| Torres Diaz, Rolando Andre     | `ROLO194`       | Implementación de los planes de suscripción y mejoras responsive relacionadas con la sección de pricing.                                                                                                                                                                                    |

##### GitHub Collaboration Evidence

La siguiente evidencia muestra la participación de los integrantes de Horizon en el repositorio del Landing Page durante Sprint 1:

![Sprint 1 GitHub Contributors](assets/chapter-05/sprint-01-github-contributors.png)

![Sprint 1 GitHub commits ](assets/chapter-05/sprint-01-github-commits.png)

El historial de desarrollo evidencia que el trabajo no se concentró únicamente en una sola rama. Las funcionalidades fueron implementadas mediante diferentes branches, entre ellas:

```text
feature/landing-page-structure
feature/header-navigation
feature/hero-section
feature/problem-benefits
feature/target-segments
feature/features-section
feature/emission-scopes
feature/how-it-works
feature/landing-animations
feature/content-copy-refinement
standards-section
feature/plans-and-cta
feature/contact-and-about
feature/footer-structure
feature/i18n-accessibility
```

---

### 5.2.2. Sprint 2

Durante Sprint 2, Horizon orientó el trabajo hacia la evolución de EcoTrack desde la primera versión pública del Landing Page hacia una primera versión funcional de la Frontend Web Application.

El alcance de esta iteración se concentra en cuatro áreas funcionales principales del producto: Organization Management, Emissions Management, Carbon Footprint Calculation y Analytics & Reports. Estas áreas permiten avanzar progresivamente sobre los principales procesos relacionados con la organización de información empresarial, registro de emisiones, cálculo de huella de carbono y análisis de resultados ambientales.

Además del desarrollo de la Frontend Web Application, Sprint 2 considera la evolución del Landing Page presentada durante Sprint 1, así como actividades transversales de integración, responsividad, internacionalización, accesibilidad y deployment.

La implementación de la Frontend Web Application se realiza utilizando Angular, TypeScript y Angular Material, manteniendo consistencia con los artefactos de UX/UI, User Stories, Product Backlog y arquitectura definidos previamente.

---

#### 5.2.2.1. Sprint Planning 2

El Sprint Planning 2 se realizó luego de la finalización de la primera iteración del proyecto. Durante la reunión, los integrantes participantes revisaron los resultados obtenidos en Sprint 1 y definieron el alcance de desarrollo correspondiente a Sprint 2.

Sprint 1 permitió implementar y desplegar la primera versión estable del Landing Page de EcoTrack, proporcionando un primer punto de contacto público para presentar la propuesta de valor, beneficios, principales funcionalidades, planes y mecanismos de contacto del producto.

Para Sprint 2, el equipo decidió concentrar el esfuerzo principalmente en el desarrollo de la primera versión de la Frontend Web Application de EcoTrack y en la evolución del Landing Page. La implementación de la aplicación fue distribuida considerando cuatro áreas funcionales: Organization Management, Emissions Management, Carbon Footprint Calculation y Analytics & Reports.

La planificación también considera actividades de integración entre los componentes desarrollados, validación de navegación, responsividad y preparación de los productos para su despliegue.

| Sprint Planning Background         | Details                                                                                                                                                                                                                                                                                                                                                                                         |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint #**                       | Sprint 2                                                                                                                                                                                                                                                                                                                                                                                        |
| **Date**                           | 2026-09-27                                                                                                                                                                                                                                                                                                                                                                                      |
| **Time**                           | 08:30 PM                                                                                                                                                                                                                                                                                                                                                                                        |
| **Location**                       | Discord                                                                                                                                                                                                                                                                                                                                                                                         |
| **Prepared By**                    | Tello Murga, Javier Oswaldo                                                                                                                                                                                                                                                                                                                                                                     |
| **Attendees to Planning Meeting**  | Lacuta Lima, Alex Rodrigo; Espinoza Flores, Aaron André; Payesa Torres, Harrison Hubert; Tello Murga, Javier Oswaldo                                                                                                                                                                                                                                                                            |
| **Sprint 1 Review Summary**        | Durante Sprint 1 se implementó y desplegó la primera versión estable del Landing Page de EcoTrack. Esta versión permitió presentar públicamente la propuesta de valor del producto, sus segmentos objetivo, principales capacidades, planes y mecanismos de contacto. También se establecieron los repositorios, GitFlow Workflow y prácticas iniciales de colaboración utilizadas por Horizon. |
| **Sprint 1 Retrospective Summary** | Luego de Sprint 1 se identificó la necesidad de mantener una mayor trazabilidad entre Product Backlog, Sprint Backlog, UX/UI e implementación. Asimismo, se decidió distribuir Sprint 2 por áreas funcionales para facilitar el desarrollo paralelo de la Frontend Web Application y posteriormente realizar una integración conjunta de los avances.                                           |

##### Sprint Goal & User Stories

El Sprint 2 tiene como propósito proporcionar a las organizaciones una primera experiencia de gestión ambiental centralizada, permitiéndoles organizar su información y conocer los principales resultados de sus emisiones.

**Objetivo del Sprint 2**

> **Nuestro enfoque** es permitir que los responsables de sostenibilidad, analistas ambientales y administradores de las organizaciones registren su información empresarial, gestionen sus fuentes de emisión y datos de actividad, calculen su huella de carbono y consulten sus resultados ambientales.
>
> **Consideramos que** esto contribuirá a reducir la dependencia de registros dispersos, facilitar la organización de la información ambiental y mejorar la comprensión de las emisiones generadas por sus actividades.
>
> **Confirmaremos el cumplimiento del objetivo cuando** los usuarios puedan completar los flujos de registro de organizaciones, gestión de emisiones, cálculo de huella de carbono y consulta de indicadores y reportes ambientales correspondientes al alcance de esta iteración.

Las User Stories seleccionadas para el Sprint 2 corresponden a las cuatro áreas funcionales priorizadas:

| User Story Id | User Story Title                             | Story Points | Main Aspect                  |
| ------------- | -------------------------------------------- | -----------: | ---------------------------- |
| US-06         | Registrar una empresa                        |            5 | Organization Management      |
| US-09         | Consultar perfil de la empresa               |            2 | Organization Management      |
| US-10         | Actualizar datos de la empresa               |            3 | Organization Management      |
| US-32         | Gestionar sedes                              |            5 | Organization Management      |
| US-44         | Gestionar unidades de negocio                |            5 | Organization Management      |
| US-11         | Registrar una fuente de emisión              |            5 | Emissions Management         |
| US-12         | Clasificar una fuente de emisión por alcance |            3 | Emissions Management         |
| US-13         | Consultar registros de emisiones             |            3 | Emissions Management         |
| US-14         | Editar un registro de emisión                |            3 | Emissions Management         |
| US-15         | Eliminar un registro de emisión              |            2 | Emissions Management         |
| US-18         | Buscar registros de emisión                  |            2 | Emissions Management         |
| US-19         | Filtrar registros de emisiones por alcance   |            3 | Emissions Management         |
| US-45         | Registrar datos de actividad                 |            5 | Emissions Management         |
| US-34         | Calcular huella de carbono                   |            8 | Carbon Footprint Calculation |
| US-35         | Consultar resultados por alcance             |            3 | Carbon Footprint Calculation |
| US-36         | Consultar resultados por periodo             |            3 | Carbon Footprint Calculation |
| US-37         | Consultar historial de cálculos              |            3 | Carbon Footprint Calculation |
| US-46         | Seleccionar factor de emisión                |            3 | Carbon Footprint Calculation |
| US-16         | Visualizar el total de emisiones calculadas  |            3 | Analytics & Reports          |
| US-17         | Visualizar emisiones calculadas por alcance  |            5 | Analytics & Reports          |
| US-20         | Comparar emisiones entre periodos            |            5 | Analytics & Reports          |
| US-26         | Consultar resumen ambiental                  |            3 | Analytics & Reports          |
| US-27         | Generar reporte ambiental consolidado        |            5 | Analytics & Reports          |
| US-28         | Descargar reporte ambiental                  |            3 | Analytics & Reports          |
| US-29         | Generar reporte por periodo                  |            5 | Analytics & Reports          |
| US-30         | Consultar reportes anteriores                |            3 | Analytics & Reports          |
| **Total**     |                                              |       **98** |                              |

| Sprint Metric                            |           Value |
| ---------------------------------------- | --------------: |
| **Planned Story Points**                 | 98 Story Points |
| **Completed Story Points (provisional)** | 78 Story Points |
| **Incomplete Story Points**              | 20 Story Points |
| **Sprint 2 Velocity (provisional)**      | 78 Story Points |

La planificación de Sprint 2 contempló 26 User Stories, equivalentes a 98 Story Points. A partir de la revisión posterior de los avances y evidencias disponibles, se identificaron 21 User Stories clasificadas como completadas, equivalentes a 78 Story Points, mientras que cinco User Stories de Carbon Footprint Calculation permanecen en progreso, con 20 Story Points.

Estas cifras corresponden a una reconstrucción documental del estado al cierre de TB1 y requieren validación funcional para confirmar la velocidad definitiva del Sprint.

El alcance seleccionado permite avanzar sobre los principales procesos operativos de EcoTrack sin intentar implementar la totalidad del Product Backlog dentro de una sola iteración. Las funcionalidades que no forman parte de Sprint 2 permanecerán disponibles para su planificación en los siguientes Sprints.

---

#### 5.2.2.2. Aspect Leaders and Collaborators

Durante Sprint 2, Horizon organizó el trabajo mediante una Leadership-and-Collaboration Matrix (LACX). Esta matriz permite establecer el liderazgo principal de cada aspecto funcional considerado dentro del alcance de la iteración y la participación de los demás integrantes como colaboradores.

Los principales aspectos considerados durante Sprint 2 son:

- Organization Management.
- Emissions Management.
- Carbon Footprint Calculation.
- Analytics & Reports.
- Landing Page and Frontend Integration.

La siguiente matriz resume la distribución utilizada durante Sprint 2:

| Team Member                    | GitHub Username | Organization Management | Emissions Management | Carbon Footprint Calculation | Analytics & Reports | Landing Page and Frontend Integration |
| ------------------------------ | --------------- | ----------------------- | -------------------- | ---------------------------- | ------------------- | ------------------------------------- |
| Lacuta Lima, Alex Rodrigo      | `alexrodrigoll` | C                       | C                    | L                            | C                   | C                                     |
| Espinoza Flores, Aaron André   | `pisure`        | C                       | L                    | C                            | C                   | C                                     |
| Payesa Torres, Harrison Hubert | `Harrison1024`  | C                       | C                    | C                            | L                   | C                                     |
| Tello Murga, Javier Oswaldo    | `JavierTello20` | L                       | C                    | C                            | C                   | L                                     |

**Legend:**

- `L`: Leader.
- `C`: Collaborator.

Javier Tello lidera Organization Management y las actividades generales de integración entre el Landing Page y la Frontend Web Application. Aaron Espinoza lidera Emissions Management, Alex Lacuta lidera Carbon Footprint Calculation y Harrison Payesa lidera Analytics & Reports.

Aunque cada integrante posee un aspecto principal de responsabilidad, los miembros participan también como colaboradores en actividades de integración, revisión y validación necesarias para mantener consistencia entre los diferentes módulos de EcoTrack.

La coordinación del Sprint se realiza principalmente mediante Discord, WhatsApp y las herramientas de seguimiento y colaboración utilizadas por el equipo.

---

#### 5.2.2.3. Sprint Backlog 2

El Sprint Backlog 2 reúne las User Stories y Work Items seleccionados para alcanzar el objetivo de la segunda iteración de EcoTrack.

El trabajo se concentra en desarrollar la primera versión funcional de la Frontend Web Application, cubriendo Organization Management, Emissions Management, Carbon Footprint Calculation y Analytics & Reports. También se consideran tareas transversales relacionadas con la evolución del Landing Page, integración de la aplicación y deployment.

Las 26 User Stories seleccionadas representan un total de **98 Story Points**.

Para organizar y realizar seguimiento a las actividades del Sprint, Horizon utiliza el Board público de Trello:

**Sprint Board:**  
https://trello.com/b/Hp12BlSW/horizon-ecotrack

Las User Stories fueron descompuestas en Work Items de acuerdo con las principales actividades necesarias para desarrollar cada flujo funcional.

| Sprint # | Story Id | Story Title                                  | Task Id | Task Title                                         | Task Description                                                                                                                                          | Estimation (Hours) | Assigned To   | Status      |
| -------- | -------- | -------------------------------------------- | ------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | -----------------: | ------------- | ----------- |
| Sprint 2 | US-06    | Registrar una empresa                        | T-13    | Implementar formulario de registro de organización | Crear formulario reactivo de organización con validaciones.                                                                                               |                  4 | JavierTello20 | Done        |
| Sprint 2 | US-06    | Registrar una empresa                        | T-41    | Conectar registro de organización con Mock API     | Implementar registro HTTP y actualizar el estado de organización.                                                                                         |                  2 | JavierTello20 | Done        |
| Sprint 2 | US-09    | Consultar perfil de la empresa               | T-14    | Implementar vista general de la organización       | Crear vista de información y resumen de la empresa.                                                                                                       |                  2 | JavierTello20 | Done        |
| Sprint 2 | US-09    | Consultar perfil de la empresa               | T-42    | Cargar información del perfil de la organización   | Consultar datos de organización mediante el store y Mock API.                                                                                             |                  1 | JavierTello20 | Done        |
| Sprint 2 | US-10    | Actualizar datos de la empresa               | T-15    | Implementar formulario de edición de organización  | Crear formulario para editar datos de la empresa.                                                                                                         |                  2 | JavierTello20 | Done        |
| Sprint 2 | US-10    | Actualizar datos de la empresa               | T-43    | Conectar actualización de organización             | Persistir cambios mediante servicio HTTP y sincronizar el estado.                                                                                         |                  2 | JavierTello20 | Done        |
| Sprint 2 | US-32    | Gestionar sedes                              | T-16    | Implementar registro de sedes                      | Crear formulario y diálogo de registro de sedes.                                                                                                          |                  3 | JavierTello20 | Done        |
| Sprint 2 | US-32    | Gestionar sedes                              | T-44    | Implementar listado de sedes                       | Consultar y visualizar sedes de la organización.                                                                                                          |                  3 | JavierTello20 | Done        |
| Sprint 2 | US-32    | Gestionar sedes                              | T-67    | Implementar edición de sedes                       | Editar datos de sedes existentes.                                                                                                                         |                  2 | JavierTello20 | Done        |
| Sprint 2 | US-32    | Gestionar sedes                              | T-68    | Implementar eliminación de sedes                   | Confirmar y eliminar sedes mediante servicio.                                                                                                             |                  1 | JavierTello20 | Done        |
| Sprint 2 | US-44    | Gestionar unidades de negocio                | T-17    | Implementar registro de unidades de negocio        | Crear formulario de registro de unidades de negocio.                                                                                                      |                  3 | JavierTello20 | Done        |
| Sprint 2 | US-44    | Gestionar unidades de negocio                | T-45    | Implementar listado de unidades de negocio         | Consultar y visualizar unidades de negocio.                                                                                                               |                  3 | JavierTello20 | Done        |
| Sprint 2 | US-44    | Gestionar unidades de negocio                | T-69    | Implementar edición de unidades de negocio         | Editar unidades de negocio existentes.                                                                                                                    |                  2 | JavierTello20 | Done        |
| Sprint 2 | US-44    | Gestionar unidades de negocio                | T-70    | Implementar eliminación de unidades de negocio     | Confirmar y eliminar unidades de negocio mediante servicio.                                                                                               |                  1 | JavierTello20 | Done        |
| Sprint 2 | US-11    | Registrar una fuente de emisión              | T-18    | Implementar formulario de fuente de emisión        | Crear formulario para registrar fuentes de emisión.                                                                                                       |                  4 | pisure        | Done        |
| Sprint 2 | US-11    | Registrar una fuente de emisión              | T-46    | Registrar fuentes de emisión en Mock API           | Conectar creación de fuentes con Mock API.                                                                                                                |                  2 | pisure        | Done        |
| Sprint 2 | US-12    | Clasificar una fuente de emisión por alcance | T-19    | Implementar selector de alcance (Scope)            | Incorporar selección de Scope 1, 2 y 3.                                                                                                                   |                  2 | pisure        | Done        |
| Sprint 2 | US-12    | Clasificar una fuente de emisión por alcance | T-47    | Validar clasificación por alcance                  | Incorporar clasificación y validaciones en el registro.                                                                                                   |                  2 | pisure        | Done        |
| Sprint 2 | US-13    | Consultar registros de emisiones             | T-20    | Implementar tabla de registros de emisiones        | Crear tabla para consultar registros de emisiones.                                                                                                        |                  2 | pisure        | Done        |
| Sprint 2 | US-13    | Consultar registros de emisiones             | T-48    | Cargar registros de emisiones                      | Consultar fuentes y actividades desde el servicio HTTP.                                                                                                   |                  2 | pisure        | Done        |
| Sprint 2 | US-14    | Editar un registro de emisión                | T-21    | Implementar diálogo de edición de emisiones        | Reutilizar formulario para editar registros.                                                                                                              |                  2 | pisure        | Done        |
| Sprint 2 | US-14    | Editar un registro de emisión                | T-49    | Guardar modificaciones de emisiones                | Guardar modificaciones mediante el store y Mock API.                                                                                                      |                  2 | pisure        | Done        |
| Sprint 2 | US-15    | Eliminar un registro de emisión              | T-22    | Implementar confirmación de eliminación            | Crear diálogo de confirmación de eliminación.                                                                                                             |                  2 | pisure        | Done        |
| Sprint 2 | US-15    | Eliminar un registro de emisión              | T-50    | Eliminar registros mediante servicio               | Eliminar registro y actualizar listado.                                                                                                                   |                  1 | pisure        | Done        |
| Sprint 2 | US-18    | Buscar registros de emisión                  | T-23    | Implementar campo de búsqueda                      | Incorporar entrada de búsqueda.                                                                                                                           |                  2 | pisure        | Done        |
| Sprint 2 | US-18    | Buscar registros de emisión                  | T-51    | Filtrar registros por término de búsqueda          | Buscar registros según campos disponibles.                                                                                                                |                  1 | pisure        | Done        |
| Sprint 2 | US-19    | Filtrar registros de emisiones por alcance   | T-24    | Implementar filtro por alcance (Scope)             | Incorporar selector de alcance al listado.                                                                                                                |                  2 | pisure        | Done        |
| Sprint 2 | US-19    | Filtrar registros de emisiones por alcance   | T-52    | Aplicar filtros por alcance                        | Aplicar filtro por Scope en el store.                                                                                                                     |                  2 | pisure        | Done        |
| Sprint 2 | US-45    | Registrar datos de actividad                 | T-25    | Implementar campos de datos de actividad           | Incorporar campos de actividad al formulario compartido.                                                                                                  |                  4 | pisure        | Done        |
| Sprint 2 | US-45    | Registrar datos de actividad                 | T-53    | Guardar datos de actividad en Mock API             | Conectar registro de actividades con Mock API.                                                                                                            |                  2 | pisure        | Done        |
| Sprint 2 | US-34    | Calcular huella de carbono                   | T-26    | Implementar flujo de cálculo de huella de carbono  | Crear interfaz para seleccionar periodo y ejecutar cálculo.                                                                                               |                  4 | alexrodrigoll | In Progress |
| Sprint 2 | US-34    | Calcular huella de carbono                   | T-54    | Implementar reglas de cálculo y resultados         | Desarrollar reglas de cálculo, validación y resultados CO₂e.                                                                                              |                  4 | alexrodrigoll | Done        |
| Sprint 2 | US-35    | Consultar resultados por alcance             | T-27    | Implementar vista de resultados por alcance        | Crear visualización de resultados por Scope.                                                                                                              |                  2 | alexrodrigoll | In Progress |
| Sprint 2 | US-35    | Consultar resultados por alcance             | T-55    | Agrupar resultados por alcance                     | Agrupar resultados calculados por alcance.                                                                                                                |                  2 | alexrodrigoll | Done        |
| Sprint 2 | US-36    | Consultar resultados por periodo             | T-28    | Implementar selector de periodo de cálculo         | Crear selector de periodo de cálculo.                                                                                                                     |                  2 | alexrodrigoll | In Progress |
| Sprint 2 | US-36    | Consultar resultados por periodo             | T-56    | Consultar resultados por periodo                   | Filtrar resultados según periodo seleccionado.                                                                                                            |                  2 | alexrodrigoll | In Progress |
| Sprint 2 | US-37    | Consultar historial de cálculos              | T-29    | Implementar vista de historial de cálculos         | Crear tabla de historial de cálculos.                                                                                                                     |                  2 | alexrodrigoll | In Progress |
| Sprint 2 | US-37    | Consultar historial de cálculos              | T-57    | Cargar cálculos anteriores                         | Recuperar y organizar cálculos anteriores.                                                                                                                |                  2 | alexrodrigoll | In Progress |
| Sprint 2 | US-46    | Seleccionar factor de emisión                | T-30    | Implementar selector de factores de emisión        | Crear selector de factores compatibles con actividades.                                                                                                   |                  2 | alexrodrigoll | In Progress |
| Sprint 2 | US-46    | Seleccionar factor de emisión                | T-58    | Guardar asignación de factores de emisión          | Validar y persistir asignaciones de factores.                                                                                                             |                  2 | alexrodrigoll | In Progress |
| Sprint 2 | US-16    | Visualizar el total de emisiones calculadas  | T-31    | Implementar indicador de emisiones totales         | Crear indicador con total de emisiones del periodo.                                                                                                       |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-16    | Visualizar el total de emisiones calculadas  | T-59    | Cargar datos de emisiones totales                  | Obtener y agregar datos para el indicador.                                                                                                                |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-17    | Visualizar emisiones calculadas por alcance  | T-32    | Implementar vista de distribución por alcance      | Crear visualización de distribución por Scope.                                                                                                            |                  4 | Harrison1024  | Done        |
| Sprint 2 | US-17    | Visualizar emisiones calculadas por alcance  | T-60    | Vincular datos de distribución por alcance         | Conectar visualización con valores por alcance.                                                                                                           |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-20    | Comparar emisiones entre periodos            | T-33    | Implementar vista comparativa de periodos          | Crear componente de comparación entre periodos.                                                                                                           |                  4 | Harrison1024  | Done        |
| Sprint 2 | US-20    | Comparar emisiones entre periodos            | T-61    | Implementar selección y comparación de periodos    | Seleccionar periodos y calcular variaciones.                                                                                                              |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-26    | Consultar resumen ambiental                  | T-34    | Implementar dashboard ambiental                    | Crear dashboard de resumen ambiental.                                                                                                                     |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-26    | Consultar resumen ambiental                  | T-62    | Integrar indicadores en el dashboard               | Incorporar indicadores y resumen de metas.                                                                                                                |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-27    | Generar reporte ambiental consolidado        | T-35    | Implementar interfaz de reporte consolidado        | Crear interfaz para solicitar reporte consolidado.                                                                                                        |                  4 | Harrison1024  | Done        |
| Sprint 2 | US-27    | Generar reporte ambiental consolidado        | T-63    | Registrar metadatos del reporte consolidado        | Guardar metadatos del reporte en Mock API.                                                                                                                |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-28    | Descargar reporte ambiental                  | T-36    | Implementar acción de descarga de reportes         | Incorporar botón para descargar reportes.                                                                                                                 |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-28    | Descargar reporte ambiental                  | T-64    | Implementar exportación de reportes CSV            | Construir y descargar reportes en CSV.                                                                                                                    |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-29    | Generar reporte por periodo                  | T-37    | Implementar selección de periodo para reporte      | Incorporar selección de periodo al reporte.                                                                                                               |                  4 | Harrison1024  | Done        |
| Sprint 2 | US-29    | Generar reporte por periodo                  | T-65    | Registrar metadatos del reporte por periodo        | Guardar registro de reporte asociado a un periodo.                                                                                                        |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-30    | Consultar reportes anteriores                | T-38    | Implementar vista de historial de reportes         | Crear listado de reportes anteriores.                                                                                                                     |                  2 | Harrison1024  | Done        |
| Sprint 2 | US-30    | Consultar reportes anteriores                | T-66    | Consultar historial de reportes                    | Consultar y filtrar historial de reportes.                                                                                                                |                  2 | Harrison1024  | Done        |
| Sprint 2 | —        | Tarea transversal del Sprint                 | T-39    | Mejorar Landing Page para v2.0.0                   | Planificar las mejoras de contenido, responsive, navegación e internacionalización para la versión v2.0.0; estas mejoras se implementaron después de TB1. |                  5 | JavierTello20 | To-do       |
| Sprint 2 | —        | Tarea transversal del Sprint                 | T-40    | Integrar los módulos del frontend                  | Integrar rutas y navegación de los cuatro bounded contexts.                                                                                               |                  3 | JavierTello20 | Done        |
| Sprint 2 | —        | Tarea transversal del Sprint                 | T-71    | Desplegar la aplicación frontend en Azure          | Desplegar y verificar la primera versión del frontend en Azure App Service; implementación registrada el 05/10/2026.                                      |                  3 | JavierTello20 | Done        |

##### Evidencia de organización y seguimiento en Trello

El equipo Horizon utilizó Trello para organizar y dar seguimiento a las User Stories seleccionadas para Sprint 2, distribuyendo las actividades según los Bounded Contexts y responsabilidades asignadas.

Como parte de las correcciones realizadas después de TB1, se reorganizó el tablero para representar el estado de las actividades al cierre del Sprint 2, diferenciando las historias terminadas, las que permanecían en progreso y las tareas pendientes.

Esta actualización constituye una reconstrucción documental basada en las funcionalidades implementadas y las evidencias disponibles; no representa el historial original de movimientos del tablero durante octubre de 2026.

![Tablero Trello Sprint 2](assets/chapter-05/sprint-02-trello-board.png)

_Figura: Organización del Sprint 2 en Trello, con User Stories distribuidas según su estado documentado al cierre de TB1._

##### Desglose de tareas por User Story

Para mejorar la trazabilidad del trabajo, las User Stories fueron organizadas en tareas específicas de implementación, integración y verificación, procurando que ninguna tarea supere las ocho horas estimadas.

Cada tarjeta del Sprint 2 contiene una checklist con los identificadores de las tareas, sus descripciones y estimaciones. Las actividades completadas se encuentran marcadas, mientras que las pendientes conservan su estado correspondiente.

![Desglose de tareas en Trello](assets/chapter-05/sprint-02-trello-tasks.png)

_Figura: Ejemplo de desglose de la User Story US-06, correspondiente al registro de organizaciones, en tareas de desarrollo e integración con Mock API._

**Tablero de Trello:** [HORIZON-ECOTRACK](https://trello.com/b/Hp12BlSW/horizon-ecotrack)

---

#### 5.2.2.4. Development Evidence for Sprint Review

Durante Sprint 2, Horizon trabaja en la implementación de una nueva versión del Landing Page y la primera versión de la Frontend Web Application de EcoTrack.

El desarrollo de la Frontend Web Application se realiza utilizando Angular, TypeScript y Angular Material, manteniendo coherencia con los Wireframes, Mock-ups, Wireflows y User Flow Diagrams definidos durante Product Design.

La implementación se organiza mediante GitFlow Workflow. Cada grupo de cambios funcionales se desarrolla utilizando ramas `feature/*`, posteriormente integradas en `develop` y finalmente consolidadas en una versión estable para su publicación.

Asimismo, los mensajes de commit siguen Conventional Commits con la finalidad de mantener trazabilidad y facilitar la identificación de los cambios realizados.

Los repositorios utilizados durante Sprint 2 son:

**Landing Page Repository:**  
https://github.com/Horizon-OpenSource/landing-page

**Frontend Web Application Repository:**  
https://github.com/Horizon-OpenSource/frontend-web-application

Los siguientes registros documentan los commits verificados correspondientes a la actualización correctiva del Landing Page v3.0.0, realizada posteriormente para atender las observaciones de TB1.

| Repositorio                       | Rama                             | Commit ID | Commit Message                                                          | Cambio implementado                                                                                |
| --------------------------------- | -------------------------------- | --------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `Horizon-OpenSource/landing-page` | `feature/landing-sprint2-v1.1.0` | `77a40b4` | `fix(animations): correct scroll reveal selectors for landing sections` | Corrección de los selectores utilizados por las animaciones de Final CTA, Contact y About Horizon. |
| `Horizon-OpenSource/landing-page` | `feature/landing-sprint2-v1.1.0` | `7d7177b` | `fix(a11y): localize mobile navigation accessibility labels`            | Internacionalización de las etiquetas accesibles del menú móvil en español e inglés.               |

Ambos commits se integraron a la rama `develop` mediante la Pull Request #8.

**Commits del Frontend Web Application**

Durante Sprint 2, los integrantes de Horizon desarrollaron los cuatro Bounded Contexts principales de la Frontend Web Application de EcoTrack, utilizando Angular y una Mock REST API para gestionar y consultar información.

El trabajo se registró mediante commits individuales, siguiendo la convención Conventional Commits. Posteriormente, Javier Tello realizó actividades de integración para consolidar los módulos en la rama `develop`.

La siguiente tabla presenta commits representativos del desarrollo realizado durante Sprint 2.

| Integrante      | Bounded Context              | Commit ID | Descripción del aporte                                                                     |
| --------------- | ---------------------------- | --------- | ------------------------------------------------------------------------------------------ |
| Javier Tello    | Organization Management      | `d437272` | Implementación del flujo de registro de organizaciones.                                    |
| Javier Tello    | Organization Management      | `98fc16e` | Incorporación de edición, eliminación y seguimiento de actividades.                        |
| Aaron Espinoza  | Emissions Management         | `cee16fd` | Implementación de modelos de dominio y repositorio Mock.                                   |
| Aaron Espinoza  | Emissions Management         | `b30f237` | Desarrollo de formularios y diálogos para crear, editar, consultar y eliminar registros.   |
| Alex Lacuta     | Carbon Footprint Calculation | `459ddc2` | Implementación de modelos de dominio, reglas de cálculo y repositorio Mock.                |
| Alex Lacuta     | Carbon Footprint Calculation | `6ce2a01` | Incorporación de pruebas de las reglas de cálculo, el almacenamiento reactivo y la página. |
| Harrison Payesa | Analytics & Reports          | `8389493` | Implementación del modelo de dominio para resúmenes, comparaciones y reportes.             |
| Harrison Payesa | Analytics & Reports          | `c1e3270` | Desarrollo del dashboard ambiental con datos Mock.                                         |

**Evidencias de desarrollo e integración**

![Commits de integración del Frontend](assets/chapter-05/sprint-02-frontend-commits-integration.png)

_Figura: Historial de commits de Organization Management y actividades de integración del Frontend Web Application durante Sprint 2._

![Commits de Carbon Footprint Calculation y Analytics](assets/chapter-05/sprint-02-frontend-commits-carbon-analytics.png)

_Figura: Evidencia de contribuciones realizadas por Alex Lacuta y Harrison Payesa en sus respectivos Bounded Contexts._

![Commits de Emissions Management](assets/chapter-05/sprint-02-frontend-commits-emissions.png)

_Figura: Evidencia de contribuciones realizadas por Aaron Espinoza en Emissions Management._

**Integración de los Bounded Contexts**

Los módulos desarrollados individualmente fueron integrados para conformar la primera versión funcional de la aplicación web.

Como parte del proceso, se incorporaron las funcionalidades de Emissions Management, Carbon Footprint Calculation y Analytics & Reports, conectándolas con la Mock REST API utilizada durante Sprint 2.

El historial de GitHub registra el commit `cd5ad99`, correspondiente a la integración de la rama `integration/sprint-2` en `develop`, realizada por Javier Tello el 5 de octubre de 2026.

Estas evidencias permiten identificar tanto las contribuciones individuales como las actividades de integración del equipo.

**Repositorio:** [EcoTrack Frontend Web Application](https://github.com/Horizon-OpenSource/frontend-web-application)

##### Actualización correctiva del Landing Page — v3.0.0

Como parte de la atención a las observaciones recibidas en TB1, se desarrollaron posteriormente mejoras correctivas sobre el Landing Page de EcoTrack, correspondientes a la versión v3.0.0.

Los cambios se implementaron en la rama `feature/landing-sprint2-v1.1.0` y se integraron a `develop` mediante la Pull Request #8.

Las mejoras comprendieron la corrección de los selectores utilizados para las animaciones de aparición en las secciones Final CTA, Contact y About Horizon, así como la actualización de las etiquetas accesibles del menú móvil según el idioma seleccionado.

La Pull Request incluyó dos commits y modificaciones en los archivos `js/main.js` y `js/i18n.js`.

![Pull Request #8 del Landing Page v3.0.0](assets/chapter-05/sprint-02-landing-pr-08.png)

_Figura: Pull Request #8 integrada a la rama develop, correspondiente a las mejoras correctivas del Landing Page v3.0.0._

**Pull Request:** [PR #8 — Landing Page v3.0.0](https://github.com/Horizon-OpenSource/landing-page/pull/8)

**Evidencia de commits e integración**

La actualización correctiva del Landing Page v3.0.0 incluyó dos commits realizados por Javier Tello: `77a40b4`, correspondiente a la corrección de animaciones, y `7d7177b`, correspondiente a las mejoras de accesibilidad del menú móvil.

Ambos cambios fueron integrados a la rama `develop` mediante la Pull Request #8, con el commit de merge `9517ba3`.

![Commits e integración del Landing Page v3.0.0](assets/chapter-05/sprint-02-landing-commits.png)

_Figura: Commits y confirmación de integración de la Pull Request #8 en la rama develop._

---

#### 5.2.2.5. Execution Evidence for Sprint Review

La evidencia de ejecución de Sprint 2 se organiza considerando los dos productos que forman parte del alcance de TB1: la nueva versión del Landing Page y la primera versión de la Frontend Web Application de EcoTrack.

Las principales vistas implementadas deberán evidenciar los cuatro aspectos funcionales desarrollados durante la iteración y los principales flujos de navegación disponibles.

##### Landing Page V2 — v3.0.0

Como parte de la atención a las observaciones de TB1, se realizó posteriormente una actualización correctiva del Landing Page de EcoTrack, correspondiente a la versión v3.0.0.

Esta actualización incluyó la corrección de las animaciones de aparición de las secciones Final CTA, Contact y About Horizon, así como mejoras en las etiquetas accesibles del menú móvil para los idiomas español e inglés.

Las funcionalidades fueron verificadas manualmente mediante Live Server, comprobando las animaciones, la navegación responsive, el cambio de idioma EN/ES y el enlace hacia Emission Scopes.

Posteriormente, se verificó el funcionamiento del Landing Page publicado mediante GitHub Pages.

**URL pública:**
https://horizon-opensource.github.io/landing-page/

![Landing Page EcoTrack v3.0.0](assets/chapter-05/sprint-02-landing-page.png)

_Figura: Vista principal del Landing Page de EcoTrack tras la actualización correctiva v3.0.0._

**Verificación de navegación responsive**

Se verificó manualmente el funcionamiento del menú de navegación en una resolución móvil, comprobando su apertura, cierre y adaptación al tamaño de pantalla.

Asimismo, se revisó la internacionalización de las etiquetas accesibles del menú para los idiomas español e inglés, como parte de las mejoras correctivas implementadas en la versión v3.0.0.

![Navegación móvil del Landing Page](assets/chapter-05/sprint-02-landing-mobile-navigation.png)

_Figura: Verificación del menú de navegación responsive de EcoTrack en vista móvil._

##### Organization Management

Organization Management comprende las vistas relacionadas con el registro de la organización, consulta y actualización de su información, gestión de sedes y unidades de negocio.

![Sprint 2 Organization Management](assets/chapter-05/sprint-02-organization-management.png)

##### Emissions Management

Emissions Management comprende los flujos relacionados con el registro, clasificación, consulta, modificación, búsqueda y filtrado de información de emisiones y datos de actividad.

![Sprint 2 Emissions Management](assets/chapter-05/sprint-02-emissions-management.png)

##### Carbon Footprint Calculation

Carbon Footprint Calculation comprende los flujos relacionados con la selección de factores de emisión, cálculo de huella de carbono y consulta de los resultados obtenidos por alcance y periodo.

![Sprint 2 Carbon Footprint Calculation](assets/chapter-05/sprint-02-carbon-footprint.png)

##### Analytics & Reports

Analytics & Reports comprende la visualización de indicadores ambientales, emisiones por alcance, comparaciones entre periodos, resumen ambiental y generación y consulta de reportes.

![Sprint 2 Analytics and Reports](assets/chapter-05/sprint-02-analytics-reports.png)

##### Sprint 2 Product Navigation Video

Con el propósito de evidenciar el funcionamiento de la primera versión de EcoTrack, se elaboró un video de navegación que presenta los principales flujos de la Frontend Web Application desarrollada durante Sprint 2.

La demostración contempla la navegación por el Landing Page y los cuatro Bounded Contexts principales:

- **Organization Management:** gestión de organizaciones, sedes y unidades de negocio.
- **Emissions Management:** registro y administración de información de emisiones.
- **Carbon Footprint Calculation:** proceso de cálculo y consulta de resultados de huella de carbono.
- **Analytics & Reports:** visualización de indicadores, dashboards y reportes ambientales.

Durante esta iteración, la aplicación frontend utilizó una Mock REST API para gestionar los datos necesarios para la demostración de sus funcionalidades.

El video permite observar la navegación entre los módulos y el funcionamiento de los flujos implementados para la primera versión de la aplicación web.

**Video:** [Product Navigation — Sprint 2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218387_upc_edu_pe/IQAF7UDfQ8soSr4iwG0kczh8AfdcfezxRUg_A3CrmGQ4v0o?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=tSc3f6)

![Product Navigation Video - Sprint 2](assets/chapter-05/sprint-02-product-navigation-video.png)

_Figura: Evidencia del video de navegación de la Frontend Web Application de EcoTrack correspondiente a Sprint 2._

---

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

Durante Sprint 2, el alcance de implementación de Horizon se concentra en la evolución del Landing Page y en el desarrollo de la primera versión de la Frontend Web Application.

La primera versión implementada y desplegada de los RESTful Web Services no forma parte del alcance de TB1. Por esta razón, durante Sprint 2 no se reportan endpoints implementados o desplegados ni documentación OpenAPI / Swagger correspondiente al backend.

Los Web Services de EcoTrack forman parte del alcance técnico general de la solución y serán implementados progresivamente utilizando Java, Spring Boot y Spring Data JPA.

Una vez iniciada su implementación, OpenAPI Specification y Swagger serán utilizados para documentar los endpoints y operaciones disponibles.

Para Sprint 2, el estado de documentación de servicios es el siguiente:

| Service Documentation Item          | Sprint 2 Status                |
| ----------------------------------- | ------------------------------ |
| RESTful Web Services implementation | Planned for subsequent Sprint  |
| Spring Boot implementation          | Planned for subsequent Sprint  |
| OpenAPI Specification               | Not applicable during Sprint 2 |
| Swagger Documentation               | Not applicable during Sprint 2 |
| Documented Endpoints                | 0                              |
| Web Services Deployment             | Not included during Sprint 2   |

Las definiciones del dominio, User Stories, arquitectura y flujos funcionales establecidos durante las etapas anteriores servirán como base para la implementación de los RESTful Web Services durante la siguiente iteración.

---

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

Durante Sprint 2, Horizon considera el despliegue de una nueva versión del EcoTrack Landing Page y de la primera versión de la Frontend Web Application.

##### Landing Page V2 Deployment

La actualización del Landing Page correspondiente a la versión v3.0.0 se realizó posteriormente a la entrega original de TB1, como parte de las acciones correctivas implementadas por el equipo Horizon.

El despliegue se efectuó mediante GitHub Pages, utilizando la rama `main` como origen de publicación.

Las evidencias de GitHub Actions, la configuración de GitHub Pages y los datos del despliegue se presentan en **Despliegue correctivo del Landing Page — v3.0.0**, dentro de esta misma sección.

**URL pública:** [EcoTrack Landing Page](https://horizon-opensource.github.io/landing-page/)

##### Frontend Web Application Deployment

Durante Sprint 2, el equipo Horizon desarrolló y publicó la primera versión de la Frontend Web Application de EcoTrack, implementada con Angular e integrada con una Mock REST API.

Esta versión incorporó los Bounded Contexts Organization Management, Emissions Management, Carbon Footprint Calculation y Analytics & Reports, permitiendo a los usuarios interactuar con las principales funcionalidades de gestión ambiental del producto.

Para su publicación se utilizó Microsoft Azure App Service, mediante una aplicación web configurada sobre Linux. El proceso de implementación se gestionó con GitHub Actions, vinculando el repositorio de la aplicación con el servicio de alojamiento en Azure.

La evidencia del portal de Azure registra una implementación correcta el 5 de octubre de 2026, a las 9:26 p. m., y muestra el servicio en estado de ejecución.

**Información del despliegue:**

| Elemento                         | Descripción                                                                                                           |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Producto                         | EcoTrack Frontend Web Application                                                                                     |
| Repositorio                      | [frontend-web-application](https://github.com/Horizon-OpenSource/frontend-web-application)                            |
| Framework                        | Angular                                                                                                               |
| Plataforma de despliegue         | Microsoft Azure App Service                                                                                           |
| Nombre del recurso               | `frontend-web-application`                                                                                            |
| Sistema operativo                | Linux                                                                                                                 |
| Entorno de ejecución             | Node.js 22 LTS                                                                                                        |
| Proveedor de implementación      | GitHub Actions                                                                                                        |
| Grupo de recursos                | EcoTrack                                                                                                              |
| Región                           | North Central US                                                                                                      |
| Última implementación registrada | 5 de octubre de 2026, 9:26 p. m. (hora mostrada en Azure)                                                             |
| Estado del servicio              | En ejecución                                                                                                          |
| Versión                          | Primera versión desplegada en Sprint 2; tag pendiente de verificar                                                    |
| URL pública                      | [Acceder a EcoTrack Frontend](https://frontend-web-application-hsguchejhuepgybe.northcentralus-01.azurewebsites.net/sign-in) |

**Evidencia del despliegue en Microsoft Azure**

La siguiente captura presenta la configuración general del recurso `frontend-web-application` en Azure App Service. Se observa el estado de ejecución del servicio, el dominio asignado y la implementación realizada mediante GitHub Actions.

![Despliegue de EcoTrack Frontend en Microsoft Azure](assets/chapter-05/sprint-02-frontend-deployment.png)

_Figura: Evidencia de la primera versión de la Frontend Web Application de EcoTrack desplegada en Microsoft Azure App Service durante Sprint 2._

**URL de la aplicación:**

https://frontend-web-application-hsguchejhuepgybe.northcentralus-01.azurewebsites.net/sign-in

**Repositorio del Frontend:**

https://github.com/Horizon-OpenSource/frontend-web-application

##### Despliegue correctivo del Landing Page — v3.0.0

Como parte de la atención a las observaciones recibidas en TB1, se realizó posteriormente el despliegue de una actualización correctiva del Landing Page de EcoTrack.

Los cambios desarrollados para la versión v3.0.0 fueron integrados mediante Pull Request y publicados utilizando GitHub Pages, con la rama `main` como origen del despliegue.

El proceso se verificó mediante GitHub Actions, donde la ejecución `pages build and deployment #2` finalizó correctamente, incluyendo las etapas de construcción y despliegue.

![Despliegue del Landing Page mediante GitHub Actions](assets/chapter-05/sprint-02-landing-github-actions.png)

_Figura: Ejecución exitosa del workflow de GitHub Pages para la actualización correctiva del Landing Page._

**URL pública:** https://horizon-opensource.github.io/landing-page/

**Configuración de GitHub Pages**

El Landing Page de EcoTrack se encuentra alojado en GitHub Pages, utilizando la rama `main` como origen de publicación y la carpeta raíz del repositorio, identificada en GitHub Pages como / (root)

La actualización correctiva correspondiente a la versión v3.0.0 se incorporó al entorno publicado después de su integración. Para verificar el despliegue, se revisó la configuración de GitHub Pages y la ejecución `pages build and deployment #2` de GitHub Actions, que finalizó con estado `Success`.

La ejecución incluyó las etapas `build`, `report-build-status` y `deploy`, todas completadas correctamente. Esta evidencia corresponde al despliegue correctivo realizado después de la entrega original de TB1.

![Configuración de GitHub Pages](assets/chapter-05/sprint-02-landing-pages-config.png)

_Figura: Configuración de GitHub Pages para la publicación del Landing Page desde la rama main._

**Información del despliegue:**

| Elemento              | Descripción                                        |
| --------------------- | -------------------------------------------------- |
| Producto              | EcoTrack Landing Page                              |
| Release               | v3.0.0                                             |
| Plataforma            | GitHub Pages                                       |
| Origen de publicación | Rama `main`, carpeta `/ (root)`                    |
| Workflow              | `pages build and deployment #2`                    |
| Commit desplegado     | `d00d8e1`                                          |
| Resultado             | Despliegue exitoso                                 |
| URL pública           | https://horizon-opensource.github.io/landing-page/ |
| Fecha                 | Actualización correctiva posterior a TB1           |

---

#### 5.2.2.8. Team Collaboration Insights during Sprint

##### Shared Face-to-Face Collaboration Evidence — Sprint 2

Como referencia transversal del trabajo colaborativo del equipo Horizon, se incluyen las fotografías compartidas de una sesión presencial en el laboratorio de cómputo. Son las mismas imágenes presentadas en el Sprint 4; no se dispone de una fecha verificada que permita atribuirlas específicamente al Sprint 2. Las evidencias propias de este sprint se mantienen en las secciones correspondientes.

![Horizon - Evidencia fotográfica compartida 1](assets/chapter-05/sprint-04-team-collaboration-01.png)

_Figure: Horizon — Shared face-to-face collaboration evidence 1._

![Horizon - Evidencia fotográfica compartida 2](assets/chapter-05/sprint-04-team-collaboration-02.png)

_Figure: Horizon — Shared face-to-face collaboration evidence 2._

Durante Sprint 2, los integrantes participantes organizaron el trabajo de implementación utilizando Trello, GitHub y GitFlow.

La distribución del desarrollo se realizó de acuerdo con los cuatro aspectos funcionales definidos durante Sprint Planning. Cada integrante asumió el liderazgo de un aspecto principal y colaboró en actividades de integración y revisión de la Frontend Web Application.

Las principales responsabilidades consideradas durante Sprint 2 son las siguientes:

| Team Member                    | GitHub Username | Main Contribution during Sprint 2                                                                                                                                                               |
| ------------------------------ | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lacuta Lima, Alex Rodrigo      | `alexrodrigoll` | Liderazgo e implementación del aspecto Carbon Footprint Calculation, incluyendo selección de factores de emisión, flujo de cálculo y consulta de resultados por alcance y periodo.              |
| Espinoza Flores, Aaron André   | `pisure`        | Liderazgo e implementación del aspecto Emissions Management, incluyendo registro, clasificación, consulta, edición, eliminación, búsqueda y filtrado de emisiones y datos de actividad.         |
| Payesa Torres, Harrison Hubert | `Harrison1024`  | Liderazgo e implementación del aspecto Analytics & Reports, incluyendo indicadores ambientales, visualización por alcance, comparación de periodos y funcionalidades relacionadas con reportes. |
| Tello Murga, Javier Oswaldo    | `JavierTello20` | Liderazgo e implementación de Organization Management, evolución del Landing Page, integración general de la Frontend Web Application, documentación del Sprint y preparación de deployment.    |

##### Landing Page Collaboration Evidence

La evidencia de desarrollo y colaboración correspondiente a la actualización correctiva del Landing Page v3.0.0 se encuentra documentada en la sección `5.2.2.4 Development Evidence for Sprint Review`.

En dicha sección se presentan los commits realizados, la Pull Request #8 y su integración a la rama `develop`.

La descripción de las responsabilidades y actividades realizadas durante esta actualización se detalla posteriormente en la sección **Colaboración en la actualización correctiva del Landing Page — v3.0.0**.

##### Frontend Web Application Collaboration Evidence

Durante Sprint 2, el equipo Horizon organizó el desarrollo de la Frontend Web Application de EcoTrack mediante la distribución de responsabilidades por Bounded Context. Cada integrante asumió la implementación de un módulo funcional, utilizando Angular y los servicios proporcionados por la Mock REST API.

El trabajo fue registrado mediante commits individuales en GitHub, permitiendo identificar las contribuciones realizadas por los integrantes y su posterior integración.

**Contribuciones de los integrantes**

| Integrante      | Usuario de GitHub | Bounded Context              | Evidencia de commits |
| --------------- | ----------------- | ---------------------------- | -------------------- |
| Javier Tello    | `JavierTello20`   | Organization Management      | `d437272`, `98fc16e` |
| Aaron Espinoza  | `pisure`          | Emissions Management         | `cee16fd`, `b30f237` |
| Alex Lacuta     | `alexrodrigoll`   | Carbon Footprint Calculation | `459ddc2`, `6ce2a01` |
| Harrison Payesa | `Harrison1024`    | Analytics & Reports          | `8389493`, `c1e3270` |

**Integración del trabajo colaborativo**

Una vez desarrollados los módulos funcionales, Javier Tello, como Team Leader, realizó actividades de integración para consolidar los cuatro Bounded Contexts en la Frontend Web Application.

Durante este proceso se incorporaron las funcionalidades de gestión organizacional, registro de emisiones, cálculo de huella de carbono y visualización de indicadores ambientales, utilizando la Mock REST API como fuente de datos.

El historial de GitHub registra el commit `cd5ad99`, correspondiente a la integración de la rama `integration/sprint-2` en `develop`, realizada el 5 de octubre de 2026.

La distribución de responsabilidades permitió desarrollar los módulos de manera independiente y posteriormente consolidarlos en una aplicación web común.

**Evidencias de colaboración**

Las capturas del historial de commits de los cuatro integrantes y de las actividades de integración se encuentran documentadas en la sección `5.2.2.4 Development Evidence for Sprint Review`.

Estas evidencias permiten verificar la participación individual en el desarrollo del frontend, así como las actividades de integración registradas en GitHub.

**Repositorio:** [EcoTrack Frontend Web Application](https://github.com/Horizon-OpenSource/frontend-web-application)

##### Colaboración en la actualización correctiva del Landing Page — v3.0.0

Durante la revisión posterior a TB1, se identificó que la primera versión del Landing Page de EcoTrack ya contaba con una estructura funcional y las principales secciones necesarias para comunicar la propuesta de valor del producto.

Por este motivo, la actualización correctiva v3.0.0 se concentró en mejoras puntuales de comportamiento y accesibilidad, sin requerir una reorganización completa del Landing Page ni modificaciones extensas en sus componentes.

Estas actividades fueron asumidas por Javier Tello, en su función de Team Leader, quien realizó las correcciones de animaciones e internacionalización de las etiquetas accesibles del menú móvil.

El trabajo se desarrolló mediante la rama `feature/landing-sprint2-v1.1.0`, registrando dos commits con Conventional Commits y utilizando la Pull Request #8 para integrar los cambios a `develop`.

En esta actualización específica, los demás integrantes no registraron commits adicionales en el repositorio del Landing Page, debido al alcance limitado de las correcciones realizadas. Esto no representa la totalidad de las contribuciones del equipo Horizon, cuyo trabajo también se desarrolla en los demás productos y artefactos del proyecto.

La integración quedó registrada en GitHub mediante el merge de la Pull Request #8, efectuado por Javier Tello.

**Evidencias de colaboración:**

| Elemento                        | Evidencia                                                          |
| ------------------------------- | ------------------------------------------------------------------ |
| Responsable de la actualización | Javier Tello                                                       |
| Rama de trabajo                 | `feature/landing-sprint2-v1.1.0`                                   |
| Commits registrados             | 2                                                                  |
| Pull Request                    | [PR #8](https://github.com/Horizon-OpenSource/landing-page/pull/8) |
| Rama de integración             | `develop`                                                          |
| Merge commit                    | `9517ba3`                                                          |
| Estado de integración           | Completado                                                         |

Las evidencias visuales de los commits y de la Pull Request se encuentran documentadas en la sección `5.2.2.4 Development Evidence for Sprint Review`.

---

### 5.2.3. Sprint 3

#### 5.2.3.1. Sprint Planning 3

El Sprint Planning 3 se realizó el 19 de octubre de 2026, a las 11:00 p. m., mediante Discord, con la participación de los cuatro integrantes del equipo Horizon.

Durante la reunión se revisaron los avances alcanzados en Sprint 2 y se definieron las actividades correspondientes a Sprint 3, orientadas principalmente a la implementación de los Web Services de EcoTrack y al mejoramiento de la Frontend Web Application.

El equipo acordó mantener la distribución de responsabilidades por Bounded Context establecida durante Sprint 2. De esta manera, cada integrante asumiría la implementación del backend y las mejoras del frontend relacionadas con su respectivo dominio funcional, utilizando Java y Spring Boot para los servicios y Angular para la aplicación web.

Asimismo, se consideraron actividades complementarias relacionadas con la evolución del Landing Page, la integración de componentes, el despliegue de los productos y la preparación de evidencias para AV2.

| Sprint Planning Background         | Details                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint #**                       | Sprint 3                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Date**                           | 2026-10-19                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Time**                           | 11:00 PM                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Location**                       | Discord (reunión virtual)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Prepared By**                    | Tello Murga, Javier Oswaldo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Attendees to Planning Meeting**  | Tello Murga, Javier Oswaldo; Espinoza Flores, Aaron André; Lacuta Lima, Alex Rodrigo; Payesa Torres, Harrison Hubert                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Sprint 2 Review Summary**        | Durante Sprint 2 se desarrolló la primera versión de la Frontend Web Application de EcoTrack utilizando Angular y una Mock REST API. El equipo implementó funcionalidades correspondientes a los cuatro Bounded Contexts, realizó actividades de integración y desplegó una primera versión de la aplicación en Microsoft Azure. A partir de la revisión posterior de las evidencias, se identificaron funcionalidades de Carbon Footprint Calculation que requerían trabajo adicional para completar su integración. |
| **Sprint 2 Retrospective Summary** | La revisión del trabajo realizado en Sprint 2 permitió identificar oportunidades para mejorar las pruebas de integración, fortalecer la coordinación entre los componentes desarrollados de manera independiente y reemplazar progresivamente los datos simulados por servicios reales. También se consideró necesario mejorar la documentación técnica y mantener una mayor trazabilidad de las tareas y los cambios implementados.                                                                                  |

##### Sprint Goal & User Stories

El Sprint 3 tiene como propósito fortalecer la disponibilidad, consistencia y trazabilidad de la información ambiental gestionada por las organizaciones mediante EcoTrack.

**Objetivo del Sprint 3**

> **Nuestro enfoque** es permitir que las organizaciones registren y conserven su información empresarial y ambiental, obtengan resultados de huella de carbono y consulten indicadores y reportes basados en los datos de sus actividades.
>
> **Consideramos que** esto permitirá mejorar la confiabilidad de la información ambiental, facilitar el seguimiento de las emisiones y proporcionar información organizada para apoyar la toma de decisiones de los responsables de sostenibilidad y gerentes de operaciones.
>
> **Confirmaremos el cumplimiento del objetivo cuando** los usuarios puedan registrar y recuperar su información organizacional, gestionar sus datos de actividad, obtener resultados de huella de carbono y consultar información ambiental consistente entre los diferentes procesos de gestión.

##### Distribución del trabajo planificado

Para Sprint 3, el equipo mantuvo la asignación de responsabilidades por Bounded Context, considerando tanto la implementación de los Web Services como las mejoras de la Frontend Web Application.

| Team Member                    | Bounded Context              | Planned Development Activities                                                                                                                             |
| ------------------------------ | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tello Murga, Javier Oswaldo    | Organization Management      | Desarrollo de los servicios backend para la gestión de organizaciones y mejoras de las funcionalidades correspondientes en Angular.                        |
| Espinoza Flores, Aaron André   | Emissions Management         | Desarrollo de los servicios backend relacionados con el registro y la gestión de emisiones, junto con las mejoras del módulo frontend.                     |
| Lacuta Lima, Alex Rodrigo      | Carbon Footprint Calculation | Desarrollo de los servicios backend para los procesos de cálculo de huella de carbono y continuación de las funcionalidades correspondientes del frontend. |
| Payesa Torres, Harrison Hubert | Analytics & Reports          | Desarrollo de los servicios backend orientados a la consulta y presentación de información ambiental, además de las mejoras del módulo frontend.           |

Adicionalmente, se contempló la actualización del Landing Page, la publicación de materiales audiovisuales del proyecto y las actividades de validación del producto con usuarios de los segmentos objetivo.

La descomposición de estas actividades en Work Items, sus estimaciones y su relación con las User Stories se desarrolla en el Sprint Backlog 3.

#### 5.2.3.2. Aspect Leaders and Collaborators

Durante Sprint 3, el equipo Horizon mantuvo la distribución de responsabilidades establecida durante el Sprint anterior, utilizando una Leadership-and-Collaboration Matrix (LACX) para identificar al líder de cada Bounded Context y la participación colaborativa de los demás integrantes.

A diferencia de Sprint 2, donde el desarrollo se concentró principalmente en la Frontend Web Application con Angular y una Mock REST API, en Sprint 3 cada integrante asumió la implementación de los servicios backend con Java y Spring Boot, además de continuar mejorando las funcionalidades frontend de su dominio correspondiente.

La siguiente matriz presenta la distribución de responsabilidades:

| Team Member                    | GitHub Username | Organization Management | Emissions Management | Carbon Footprint Calculation | Analytics & Reports |
| ------------------------------ | --------------- | ----------------------- | -------------------- | ---------------------------- | ------------------- |
| Lacuta Lima, Alex Rodrigo      | `alexrodrigoll` | C                       | C                    | L                            | C                   |
| Espinoza Flores, Aaron André   | `pisure`        | C                       | L                    | C                            | C                   |
| Payesa Torres, Harrison Hubert | `Harrison1024`  | C                       | C                    | C                            | L                   |
| Tello Murga, Javier Oswaldo    | `JavierTello20` | L                       | C                    | C                            | C                   |

**Legend:**

- `L`: Leader.
- `C`: Collaborator.

La asignación de responsabilidades se organizó de la siguiente manera:

- **Javier Tello:** responsable de Organization Management, desarrollando los servicios backend de gestión de organizaciones y realizando mejoras en las funcionalidades del módulo Angular. Asimismo, participó en la coordinación general del proyecto y la documentación correspondiente al AV2.

- **Aaron Espinoza:** responsable de Emissions Management, desarrollando los servicios backend relacionados con la gestión de emisiones y mejorando las funcionalidades frontend de su Bounded Context.

- **Alex Lacuta:** responsable de Carbon Footprint Calculation, desarrollando los servicios backend correspondientes al cálculo de huella de carbono y realizando mejoras en las funcionalidades de su módulo Angular.

- **Harrison Payesa:** responsable de Analytics & Reports, desarrollando los servicios backend orientados al análisis y presentación de información ambiental y mejorando las funcionalidades frontend de su Bounded Context.

La colaboración entre los integrantes comprendió actividades de coordinación, revisión de avances, integración y preparación de las evidencias del proyecto. La clasificación como colaborador representa la participación en estas actividades generales, sin implicar que cada integrante haya desarrollado código en todos los Bounded Contexts.

Adicionalmente, durante Sprint 3 se trabajó en la evolución del Landing Page, la incorporación de los videos About-the-Product y About-the-Team, la realización de entrevistas de validación y la preparación de los entregables correspondientes al AV2.

La coordinación del equipo se realizó principalmente mediante Discord, GitHub y otros canales de comunicación utilizados por Horizon.

#### 5.2.3.3. Sprint Backlog 3

El Sprint Backlog 3 comprende las actividades de desarrollo realizadas por el equipo Horizon para evolucionar EcoTrack hacia una solución que incorpore servicios backend propios, manteniendo las funcionalidades de la Frontend Web Application.

Durante esta iteración, los integrantes continuaron trabajando sobre los cuatro Bounded Contexts definidos para el proyecto: Organization Management, Emissions Management, Carbon Footprint Calculation y Analytics & Reports.

El trabajo se concentró en la implementación de RESTful Web Services con Java y Spring Boot, las mejoras de los módulos frontend con Angular y las actividades de integración necesarias para conectar ambas capas de la aplicación.

Adicionalmente, se realizaron actividades transversales relacionadas con el despliegue de los servicios backend, la actualización del Landing Page, la incorporación de los videos About-the-Product y About-the-Team, y las validaciones del producto.

El seguimiento de estas actividades se consolidará posteriormente en el tablero de Trello, tomando como referencia las implementaciones y evidencias de los repositorios del proyecto. Esta actualización documental no representa un registro histórico de movimientos realizados durante el Sprint.

**Sprint Board:** https://trello.com/b/Hp12BlSW/horizon-ecotrack

##### Sprint 3 Work Items

A partir de la revisión de los repositorios `backend-web-services` y `frontend-web-application`, se identificaron las siguientes actividades correspondientes a Sprint 3.

Las tareas se relacionan con User Stories previamente definidas en el Product Backlog. Esta relación permite dar continuidad a las funcionalidades desarrolladas durante Sprint 2, sin contabilizar nuevamente sus Story Points como historias nuevas.

| Task ID | Related User Stories | Task Title                                                                     | Estimation (Hours) | Assigned To    | Status      |
| ------- | -------------------- | ------------------------------------------------------------------------------ | -----------------: | -------------- | ----------- |
| T-72    | US-06                | Implementar endpoint REST para registrar organizaciones                        |                  4 | JavierTello20  | Done        |
| T-73    | US-09                | Implementar consultas de organizaciones por identificador y listado            |                  3 | JavierTello20  | Done        |
| T-74    | US-10                | Implementar actualización de información organizacional mediante PATCH         |                  3 | JavierTello20  | Done        |
| T-75    | US-06, US-09, US-10  | Implementar dominio, servicios de aplicación y persistencia JPA                |                  5 | JavierTello20  | Done        |
| T-76    | US-06, US-09, US-10  | Incorporar repositorio Angular que consuma el backend de organizaciones        |                  4 | JavierTello20  | Done        |
| T-77    | US-32, US-44         | Completar migración de sedes y unidades de negocio desde Mock API              |                  3 | JavierTello20  | In Progress |
| T-78    | US-11                | Implementar servicios REST y persistencia para fuentes de emisión              |                  5 | pisure         | Done        |
| T-79    | US-12                | Implementar clasificación y filtrado de fuentes por alcance                    |                  3 | pisure         | Done        |
| T-80    | US-45                | Implementar operaciones CRUD y persistencia de datos de actividad              |                  4 | pisure         | Done        |
| T-81    | US-13, US-14         | Implementar consulta y edición de registros de emisiones                       |                  3 | pisure         | Done        |
| T-82    | US-15                | Implementar eliminación de registros de emisiones                              |                  3 | pisure         | Done        |
| T-83    | US-18, US-19         | Mantener búsqueda y filtros de emisiones en la interfaz Angular                |                  3 | pisure         | Done        |
| T-84    | US-11, US-45         | Migrar el consumo del módulo Angular de Mock API a Spring Boot                 |                  4 | pisure         | In Progress |
| T-85    | US-46                | Implementar servicios REST para gestionar factores de emisión                  |                  4 | alexrodrigoll  | Done        |
| T-86    | US-34                | Implementar servicio de cálculo de huella de carbono                           |                  6 | alexrodrigoll  | Done        |
| T-87    | US-35, US-36         | Implementar consultas de resultados por alcance y periodo                      |                  4 | alexrodrigoll  | Done        |
| T-88    | US-37                | Implementar consulta del historial de cálculos                                 |                  3 | alexrodrigoll  | Done        |
| T-89    | US-34                | Implementar persistencia y pruebas del cálculo de huella                       |                  5 | alexrodrigoll  | Done        |
| T-90    | US-34, US-46         | Integrar módulo Angular de huella de carbono con backend real                  |                  4 | alexrodrigoll  | In Progress |
| T-91    | US-16                | Implementar consulta de emisiones totales por periodo                          |                  3 | Harrison1024   | Done        |
| T-92    | US-17                | Implementar consulta de emisiones clasificadas por alcance                     |                  3 | Harrison1024   | Done        |
| T-93    | US-20                | Implementar comparación de resultados entre periodos                           |                  4 | Harrison1024   | Done        |
| T-94    | US-26                | Implementar servicio de indicadores para el dashboard                          |                  3 | Harrison1024   | Done        |
| T-95    | US-27                | Implementar generación y persistencia de reportes consolidados                 |                  5 | Harrison1024   | Done        |
| T-96    | US-29                | Implementar generación de reportes por periodo                                 |                  4 | Harrison1024   | Done        |
| T-97    | US-30                | Implementar consulta del historial de reportes                                 |                  3 | Harrison1024   | Done        |
| T-98    | US-28                | Implementar endpoint de descarga de reportes                                   |                  3 | Harrison1024   | Done        |
| T-99    | US-16, US-27         | Integrar el repositorio Angular de Analytics con Spring Boot                   |                  4 | Harrison1024   | Done        |
| T-100   | US-28                | Migrar descarga CSV del frontend al endpoint del backend                       |                  2 | Harrison1024   | In Progress |
| T-101   | —                    | Preparar y desplegar Backend Web Services en Azure                             |                  4 | JavierTello20  | Done        |
| T-102   | —                    | Configurar documentación OpenAPI/Swagger del backend                           |                  3 | JavierTello20  | Done        |
| T-103   | —                    | Incorporar pruebas automatizadas de servicios y componentes                    |                  4 | Equipo Horizon | Done        |
| T-104   | —                    | Desplegar nueva versión de Frontend Web Application                            |                  4 | Equipo Horizon | To-do       |
| T-105   | —                    | Actualizar Landing Page e incorporar videos About-the-Product y About-the-Team |                  3 | Equipo Horizon | Done        |
| T-106   | —                    | Realizar entrevistas de validación con usuarios objetivo                       |                  4 | Equipo Horizon | Done        |
| T-107   | —                    | Completar y verificar integración funcional entre Angular y Spring Boot        |                  4 | Equipo Horizon | In Progress |

**Resumen de tareas documentadas:**

| Metric           |     Value |
| ---------------- | --------: |
| Total Work Items |        36 |
| Estimated Effort | 133 hours |
| Done             |        30 |
| In Progress      |         5 |
| To-do            |         1 |

Los estados anteriores representan una evaluación documental posterior basada en el código disponible y en los avances reportados por el equipo. El estado `Done` indica que se identificó la implementación correspondiente o que su realización fue confirmada por el equipo; no implica necesariamente que todas las pruebas de integración hayan sido ejecutadas satisfactoriamente.

El despliegue de la nueva versión frontend y la integración completa entre los cuatro Bounded Contexts y Spring Boot permanecen como actividades pendientes de verificación.

El tablero Trello será actualizado posteriormente para reflejar esta reconstrucción documental, sin atribuirle un historial de movimientos que no fue registrado durante el Sprint.

#### 5.2.3.4. Development Evidence for Sprint Review

##### Backend Web Services Development Evidence

Durante Sprint 3, los integrantes de Horizon implementaron los servicios backend correspondientes a los cuatro Bounded Contexts de EcoTrack, utilizando Java, Spring Boot y Spring Data JPA.

Los commits registrados entre el 11 y el 13 de noviembre de 2026 evidencian la implementación de servicios REST, componentes de dominio, persistencia de información y documentación OpenAPI.

| Bounded Context              | GitHub User   | Commit ID | Commit Message                                                                       | Date       |
| ---------------------------- | ------------- | --------- | ------------------------------------------------------------------------------------ | ---------- |
| Organization Management      | JavierTello20 | `50ae7e6` | feat(organization): implement JPA persistence and REST API                           | 2026-11-13 |
| Emissions Management         | pisure        | `fec2537` | feat(emissions): expose source REST endpoints                                        | 2026-11-11 |
| Carbon Footprint Calculation | alexrodrigoll | `e360e8f` | feat(carbon-footprint): add first functional advance of Carbon Footprint Calculation | 2026-11-12 |
| Analytics & Reports          | Harrison1024  | `c78f20b` | feat(analytics): expose analytics and reports endpoints documented with OpenAPI      | 2026-11-13 |

**Figure: Backend Web Services — Commit History (1)**

![Backend Commits 1](assets/chapter-05/sprint-03-backend-commits-01.png)

**Figure: Backend Web Services — Commit History (2)**

![Backend Commits 2](assets/chapter-05/sprint-03-backend-commits-02.png)

**Figure: Backend Web Services — Commit History (3)**

![Backend Commits 3](assets/chapter-05/sprint-03-backend-commits-03.png)

##### Frontend Web Application Development Evidence

Durante Sprint 3, el equipo Horizon realizó mejoras en los módulos Angular de EcoTrack, incorporando validaciones, correcciones funcionales, pruebas automatizadas y avances en la integración con los servicios Spring Boot.

Los commits evidencian la participación de los integrantes en sus respectivos Bounded Contexts, así como la configuración de URLs públicas para preparar el despliegue de la aplicación.

| Bounded Context              | GitHub User   | Commit ID | Commit Message                                                                          | Date       |
| ---------------------------- | ------------- | --------- | --------------------------------------------------------------------------------------- | ---------- |
| Organization Management      | JavierTello20 | `804b671` | feat(organization-management): integrate Angular with Spring Boot API                   | 2026-11-13 |
| Emissions Management         | pisure        | `2ea27e6` | feat(emissions): validate complete registration and edit forms                          | 2026-11-11 |
| Carbon Footprint Calculation | alexrodrigoll | `daf60a4` | test(carbon-footprint): use an in-memory repository in specs after the HTTP integration | 2026-11-12 |
| Analytics & Reports          | Harrison1024  | `dd9ef86` | feat(analytics-reports): consume summaries and reports from the Spring Boot API         | 2026-11-13 |
| Deployment Configuration     | JavierTello20 | `96595ea` | chore(deploy): configure public API URLs for AV2                                        | 2026-11-13 |

**Figure: Frontend Web Application — Commit History (1)**

![Frontend Commits 1](assets/chapter-05/sprint-03-frontend-commits-01.png)

**Figure: Frontend Web Application — Commit History (2)**

![Frontend Commits 2](assets/chapter-05/sprint-03-frontend-commits-02.png)

**Figure: Frontend Web Application — Commit History (3)**

![Frontend Commits 3](assets/chapter-05/sprint-03-frontend-commits-03.png)

##### Landing Page Development Evidence

Durante Sprint 3, Javier Tello realizó la actualización del Landing Page de EcoTrack, incorporando las secciones audiovisuales About-the-Product y About-the-Team.

Asimismo, se configuró el botón **Get Started** para redirigir a los visitantes hacia la Frontend Web Application desplegada previamente.

Estos cambios fueron integrados mediante un Pull Request a la rama `develop`.

| GitHub User   | Commit ID | Commit Message                                                           | Date       |
| ------------- | --------- | ------------------------------------------------------------------------ | ---------- |
| JavierTello20 | `3ae04b6` | feat(videos): add responsive bilingual video sections with embed support | 2026-11-13 |
| JavierTello20 | `e794d1d` | feat(videos): integrate published product and team videos                | 2026-11-13 |
| JavierTello20 | `d9188cd` | feat(navigation): connect landing CTAs to EcoTrack web application       | 2026-11-13 |

**Figure: Landing Page — Sprint 3 Commit History**

![Landing Page Commits](assets/chapter-05/sprint-03-landing-commits.png)

##### Project Report Development Evidence

Durante la preparación del AV2, los integrantes de Horizon realizaron mejoras colaborativas en el Project Report, incorporando correcciones de requisitos, actualizaciones de diagramas, evidencias de implementación y documentación de entrevistas.

Los commits registrados entre el 11 y el 13 de noviembre de 2026 evidencian la participación del equipo en la evolución del informe. Estas modificaciones incluyen tanto mejoras de entregas anteriores como preparación documental para AV2.

| GitHub User   | Commit ID | Commit Message                                                                                 | Date       |
| ------------- | --------- | ---------------------------------------------------------------------------------------------- | ---------- |
| JavierTello20 | `e8c0172` | docs(report): finalize TB1 feedback corrections and sprint 2 evidence                          | 2026-11-13 |
| pisure        | `d0efb19` | docs(chapter-03): refine acceptance criteria and impact metrics                                | 2026-11-11 |
| alexrodrigoll | `973366f` | docs(report): improve event storming, architecture, class and database diagrams                | 2026-11-12 |
| Harrison1024  | `be3c598` | docs(chapter-04): update analytics and report generation mock-ups to match the implemented app | 2026-11-13 |

**Figure: Project Report — Commit History (1)**

![Report Commits 1](assets/chapter-05/sprint-03-report-commits-01.png)

**Figure: Project Report — Commit History (2)**

![Report Commits 2](assets/chapter-05/sprint-03-report-commits-02.png)

#### 5.2.3.5. Execution Evidence for Sprint Review

Durante Sprint 3, el equipo Horizon realizó pruebas de ejecución de los RESTful Web Services de EcoTrack mediante Swagger UI, utilizando el backend desplegado en Microsoft Azure.

Las siguientes evidencias muestran la ejecución de endpoints correspondientes a los Bounded Contexts implementados.

##### Organization Management Execution Evidence

Se ejecutó el endpoint `GET /api/v1/organizations`, obteniendo una respuesta HTTP `200 OK` con los registros de organizaciones almacenados en la base de datos.

La respuesta JSON permitió verificar la consulta de información organizacional desde el servicio backend desplegado.

**Figure: Organization Management — GET Organizations Execution**

![Organization Management Execution](assets/chapter-05/sprint-03-execution-organizations-get.png)

##### Carbon Footprint Calculation Execution Evidence

Se ejecutó el endpoint `GET /api/v1/emission-factors`, aplicando el filtro `SCOPE_1`.

El servicio respondió con HTTP `200 OK`, confirmando que la consulta fue procesada correctamente. Sin embargo, devolvió una lista vacía, por lo que esta prueba no demuestra la recuperación de factores registrados.

**Figure: Emission Factors — GET Execution**

![Emission Factors Execution](assets/chapter-05/sprint-03-execution-emission-factors.png)

##### Analytics & Reports Execution Evidence

Se ejecutó el endpoint `GET /api/v1/analytics/dashboard`, utilizando el identificador de organización `1`.

El servicio respondió con HTTP `200 OK` y devolvió información ambiental en formato JSON, incluyendo indicadores de emisiones clasificados por alcance y periodo.

**Figure: Analytics & Reports — Dashboard Execution**

![Analytics Dashboard Execution](assets/chapter-05/sprint-03-execution-analytics.png)

Las evidencias presentadas permiten verificar la ejecución de consultas REST del backend desplegado en Microsoft Azure. No obstante, no representan una validación completa de todos los endpoints ni de la integración con Angular.

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

Durante Sprint 3, el equipo Horizon incorporó documentación OpenAPI 3.1 mediante Swagger UI para los RESTful Web Services de EcoTrack desarrollados con Java y Spring Boot.

La documentación se encuentra disponible en el backend desplegado en Microsoft Azure y permite consultar los endpoints, métodos HTTP, parámetros y estructuras de respuesta de los servicios correspondientes a los distintos Bounded Contexts.

**Swagger UI:** https://ecotrack-backend-av2-a2cdbrbab9f0hfax.northcentralus-01.azurewebsites.net/swagger-ui/index.html

**OpenAPI Specification:** https://ecotrack-backend-av2-a2cdbrbab9f0hfax.northcentralus-01.azurewebsites.net/v3/api-docs

Las siguientes capturas muestran la documentación de servicios para factores de emisión, cálculo de huella de carbono, fuentes de emisión, datos de actividad y gestión de organizaciones.

**Figure: EcoTrack Swagger UI — Emission Factors and Footprint Calculations**

![Swagger Documentation 1](assets/chapter-05/sprint-03-swagger-documentation-01.png)

**Figure: EcoTrack Swagger UI — Emissions and Organization Management**

![Swagger Documentation 2](assets/chapter-05/sprint-03-swagger-documentation-02.png)

Estas evidencias permiten verificar la disponibilidad de la documentación técnica del backend y la definición de operaciones REST para los módulos implementados.

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

Durante Sprint 3, el equipo Horizon realizó el despliegue de los Backend Web Services y actualizó la Landing Page de EcoTrack, permitiendo acceder públicamente a ambos componentes.

##### Backend Web Services Deployment

El backend de EcoTrack fue desplegado en Microsoft Azure mediante Azure App Service, utilizando Java y Spring Boot sobre un entorno Linux.

La evidencia muestra el recurso `ecotrack-backend-av2` en estado **En ejecución**, con una implementación registrada correctamente el 13 de noviembre de 2026.

**Deployment URL:** https://ecotrack-backend-av2-a2cdbrbab9f0hfax.northcentralus-01.azurewebsites.net

**Figure: Sprint 3 — Backend Web Services Deployment in Microsoft Azure**

![Backend Deployment](assets/chapter-05/sprint-03-backend-deployment.png)

##### Landing Page Deployment

La Landing Page de EcoTrack se encuentra publicada mediante GitHub Pages. Durante Sprint 3, Javier Tello incorporó los videos About-the-Product y About-the-Team, además de configurar los botones de acceso a la Frontend Web Application.

La captura evidencia la disponibilidad pública del sitio web y su interfaz principal.

**Deployment URL:** https://horizon-opensource.github.io/landing-page/

**Figure: Sprint 3 — Landing Page Deployment in GitHub Pages**

![Landing Page Deployment](assets/chapter-05/sprint-03-landing-deployment.png)

Estas evidencias muestran la publicación del backend y la Landing Page de EcoTrack. La integración completa y el despliegue de la nueva versión frontend no forman parte de las evidencias presentadas en esta sección.

#### 5.2.3.8. Team Collaboration Insights during Sprint

##### Shared Face-to-Face Collaboration Evidence — Sprint 3

Como referencia transversal del trabajo colaborativo del equipo Horizon, se incluyen las fotografías compartidas de una sesión presencial en el laboratorio de cómputo. Son las mismas imágenes presentadas en el Sprint 4; no se dispone de una fecha verificada que permita atribuirlas específicamente al Sprint 3. Las evidencias propias de este sprint se mantienen en las secciones correspondientes.

![Horizon - Evidencia fotográfica compartida 1](assets/chapter-05/sprint-04-team-collaboration-01.png)

_Figure: Horizon — Shared face-to-face collaboration evidence 1._

![Horizon - Evidencia fotográfica compartida 2](assets/chapter-05/sprint-04-team-collaboration-02.png)

_Figure: Horizon — Shared face-to-face collaboration evidence 2._

Durante Sprint 3, el equipo Horizon trabajó colaborativamente en el desarrollo de EcoTrack mediante GitHub, utilizando ramas de desarrollo, commits y Pull Requests para integrar los avances de cada Bounded Context.

Cada integrante asumió responsabilidades específicas, manteniendo la coordinación para la implementación de servicios backend, mejoras frontend y actualización del informe.

##### Backend Web Services Collaboration

Durante el periodo del 6 al 13 de noviembre de 2026, GitHub registró 42 commits en todas las ramas, realizados por cuatro autores, y cuatro Pull Requests integrados correspondientes a los Bounded Contexts del backend.

![Backend Collaboration](assets/chapter-05/sprint-03-backend-collaboration.png)

##### Landing Page Collaboration

Javier Tello realizó las actualizaciones del Landing Page, incorporando los videos About-the-Product y About-the-Team, además de configurar el acceso hacia la aplicación web.

GitHub registra la publicación de la release `v3.0.0` correspondiente al Sprint 3 (AV2).

![Landing Collaboration](assets/chapter-05/sprint-03-landing-collaboration.png)

##### Frontend Web Application Collaboration

Los integrantes desarrollaron mejoras de forma independiente en sus respectivos Bounded Contexts de Angular.

La gráfica de Contributors presenta el historial general de participación. Los commits específicos de noviembre, documentados en la sección 5.2.3.4, complementan esta evidencia del trabajo realizado para AV2.

![Frontend Collaboration](assets/chapter-05/sprint-03-frontend-collaboration.png)

##### Project Report Collaboration

El equipo también participó en la actualización del Project Report, incorporando correcciones de requisitos, mejoras de diagramas y documentación de evidencias.

La siguiente captura muestra las cuentas con acceso al repositorio. La participación efectiva de los cuatro integrantes se evidencia mediante los commits registrados anteriormente.

![Report Collaboration](assets/chapter-05/sprint-03-report-collaboration.png)

En conclusión, Sprint 3 permitió avanzar en el desarrollo colaborativo de los Web Services y la documentación de EcoTrack. Asimismo, se identificaron actividades pendientes de integración frontend-backend que deberán considerarse en la siguiente iteración.

---

### 5.2.4. Sprint 4

#### 5.2.4.1. Sprint Planning 4

La planificación del Sprint 4 considera los resultados obtenidos durante el Sprint 3, las observaciones realizadas por el docente en la evaluación del AV2 y las funcionalidades pendientes para la entrega final del proyecto EcoTrack.

Durante esta etapa, el equipo Horizon reorganizó sus responsabilidades considerando la participación de sus dos integrantes activos. La distribución del trabajo contempla la continuidad de los cuatro Bounded Contexts desarrollados durante las iteraciones anteriores y la implementación de los contextos pendientes: Goals and Reduction Plans, Data Integration e Identity and Access Management.

Asimismo, se consideran las actividades necesarias para completar la integración de los productos de software, atender las observaciones del docente, actualizar los artefactos de diseño y documentación, realizar las validaciones correspondientes y preparar los entregables finales.

| Sprint Planning Background         | Details                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint #**                       | Sprint 4                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Date**                           | [Fecha real de la reunión]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Time**                           | [Hora real de la reunión]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Location**                       | [Modalidad y lugar de la reunión]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Prepared By**                    | Tello Murga, Javier Oswaldo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Attendees to Planning Meeting**  | Tello Murga, Javier Oswaldo; Lacuta Lima, Alex Rodrigo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Sprint 3 Review Summary**        | Durante el Sprint 3 se desarrollaron los servicios backend correspondientes a Organization Management, Emissions Management, Carbon Footprint Calculation y Analytics & Reports. También se realizaron mejoras en la Frontend Web Application, se desplegaron los servicios backend y se actualizaron los materiales audiovisuales del Landing Page. Sin embargo, quedaron pendientes actividades relacionadas con la integración completa de los servicios, la migración de funcionalidades que consumían la Mock API y el despliegue actualizado de la aplicación. |
| **Sprint 3 Retrospective Summary** | A partir de la revisión del AV2, se identificó la necesidad de fortalecer la integración entre los Bounded Contexts, mejorar la trazabilidad de las tareas, mantener actualizadas las ramas principales de los repositorios y documentar adecuadamente las evidencias de colaboración. También se identificaron oportunidades de mejora en los artefactos de Lean UX, arquitectura de software, diagramas de clases y modelos de datos.                                                                                                                              |

##### Sprint Goal & User Stories

El Sprint 4 tiene como propósito ofrecer a las organizaciones una experiencia integral de gestión ambiental, permitiendo que sus usuarios administren la información necesaria para medir, analizar y realizar seguimiento de su desempeño ambiental.

**Objetivo del Sprint 4**

> **Nuestro enfoque** es permitir que las empresas exportadoras, corporaciones y medianas empresas industriales gestionen integralmente su información ambiental, desde el registro de datos de actividad hasta el cálculo de su huella de carbono, el seguimiento de metas de reducción y la generación de reportes.
>
> **Consideramos que** esto permitirá proporcionar mayor autonomía, trazabilidad y facilidad de acceso a la información ambiental para los responsables de sostenibilidad, analistas ambientales y gerentes de operaciones, facilitando el seguimiento de sus objetivos y la toma de decisiones.
>
> **Confirmaremos el cumplimiento del objetivo cuando** los usuarios de ambos segmentos objetivo puedan completar un flujo de gestión ambiental que incluya el acceso a su organización, el registro o importación de datos de actividad, el cálculo de huella de carbono, la consulta de indicadores, el seguimiento de una meta ambiental y la generación de un reporte correspondiente al periodo evaluado.

##### Métrica de cumplimiento del Sprint Goal

Se propone verificar el cumplimiento del objetivo mediante la ejecución de los principales flujos funcionales de EcoTrack con usuarios representativos de ambos segmentos objetivo.

Como criterio de éxito, se espera que al menos el 80 % de los participantes de las sesiones de validación pueda completar el flujo principal sin asistencia crítica.

Los resultados obtenidos deberán documentarse en la sección Validation Interviews, indicando la cantidad de participantes, las actividades realizadas, los problemas identificados y las mejoras correspondientes.

**Resultado al cierre del TB2:** las evidencias de ejecución y las cuatro entrevistas registradas permiten analizar tareas específicas, pero no establecen una prueba completa del flujo integral con todos los participantes. Por ello, el criterio de éxito del 80 % se mantiene sin medición concluyente.

##### User Stories and Technical Stories

Las historias nuevas consideradas dentro del alcance del Sprint 4 corresponden a las funcionalidades pendientes del Product Backlog.

| User Story Id | User Story Title                                       | Story Points | Main Aspect                    |
| ------------- | ------------------------------------------------------ | -----------: | ------------------------------ |
| US-42         | Seleccionar un plan de EcoTrack                        |            3 | Landing Page                   |
| US-43         | Acceder a la Web Application desde el Landing Page     |            2 | Landing Page                   |
| US-47         | Crear cuenta de usuario                                |            5 | Identity and Access Management |
| US-07         | Iniciar sesión                                         |            5 | Identity and Access Management |
| US-08         | Recuperar contraseña                                   |            3 | Identity and Access Management |
| US-31         | Invitar usuario a la organización                      |            5 | Identity and Access Management |
| US-33         | Gestionar roles y permisos                             |            5 | Identity and Access Management |
| US-21         | Registrar una meta ambiental                           |            3 | Goals and Reduction Plans      |
| US-22         | Consultar metas ambientales                            |            3 | Goals and Reduction Plans      |
| US-23         | Editar una meta ambiental                              |            3 | Goals and Reduction Plans      |
| US-24         | Actualizar estado de una meta                          |            2 | Goals and Reduction Plans      |
| US-25         | Eliminar una meta                                      |            2 | Goals and Reduction Plans      |
| US-38         | Crear un plan de reducción                             |            5 | Goals and Reduction Plans      |
| US-39         | Registrar una iniciativa ambiental                     |            3 | Goals and Reduction Plans      |
| US-40         | Consultar progreso de objetivos                        |            5 | Goals and Reduction Plans      |
| US-41         | Importar emisiones mediante CSV                        |            5 | Data Integration               |
| TS-01         | Registrar emisión mediante EcoTrack API                |            8 | Data Integration               |
| TS-02         | Consultar emisiones mediante EcoTrack API              |            5 | Data Integration               |
| TS-03         | Consultar resultados de huella de carbono mediante API |            5 | Carbon Footprint Calculation   |
| TS-04         | Integrar servicio externo de correo electrónico        |            5 | Identity and Access Management |
| **Total**     |                                                        |       **82** |                                |

##### Sprint Metrics

| Sprint Metric                       | Value                                                 |
| ----------------------------------- | ----------------------------------------------------- |
| **Sprint 4 Velocity (planned)**     | No consta una capacidad planificada cuantificada      |
| **Sum of Story Points – New Scope** | 82 Story Points                                       |
| **Completed Story Points**          | No consolidados con evidencia suficiente              |
| **Sprint 4 Velocity (actual)**      | No determinada; no equivale al porcentaje de tarjetas |

Adicionalmente, el Sprint 4 considera actividades de continuidad relacionadas con las User Stories implementadas parcialmente durante los sprints anteriores.

Estas actividades comprenden la integración definitiva de Organization Management, Emissions Management, Carbon Footprint Calculation y Analytics & Reports, así como la resolución de las observaciones identificadas durante la evaluación del AV2.

Las historias de continuidad y las actividades transversales se detallan en el Sprint Backlog 4, diferenciándolas del alcance nuevo para evitar duplicar los Story Points correspondientes a funcionalidades previamente contabilizadas.

---

#### 5.2.4.2. Aspect Leaders and Collaborators

Para el Sprint 4, el equipo Horizon reorganizó la distribución de responsabilidades considerando la participación de sus dos integrantes activos y las actividades necesarias para completar la entrega final de EcoTrack.

Los principales aspectos considerados comprenden los siete Bounded Contexts definidos dentro de la arquitectura de software, el Landing Page, la documentación del proyecto, la actualización de los artefactos de arquitectura, la validación del producto y los despliegues correspondientes.

Cada aspecto cuenta con un integrante responsable de liderar las actividades de implementación y coordinación, mientras que el otro integrante participa como colaborador en las actividades de integración, revisión y validación correspondientes.

##### Leadership-and-Collaboration Matrix (LACX)

| Team Member                 | GitHub Username | Landing Page | Organization Management | Emissions Management | Carbon Footprint Calculation | Goals and Reduction Plans | Analytics & Reports | Data Integration | Identity and Access Management |
| --------------------------- | --------------- | :----------: | :---------------------: | :------------------: | :--------------------------: | :-----------------------: | :-----------------: | :--------------: | :----------------------------: |
| Tello Murga, Javier Oswaldo | JavierTello20   |      L       |            L            |          C           |              C               |             C             |          L          |        C         |               L                |
| Lacuta Lima, Alex Rodrigo   | alexrodrigoll   |      C       |            C            |          L           |              L               |             L             |          C          |        L         |               C                |

##### Cross-functional Aspects

| Team Member                 | GitHub Username | Project Report | Software Architecture | Deployment | Product Validation |
| --------------------------- | --------------- | :------------: | :-------------------: | :--------: | :----------------: |
| Tello Murga, Javier Oswaldo | JavierTello20   |       L        |           C           |     L      |         C          |
| Lacuta Lima, Alex Rodrigo   | alexrodrigoll   |       C        |           L           |     C      |         L          |

**Legend:**

- **L (Leader):** integrante responsable de liderar las actividades correspondientes al aspecto asignado, coordinar su implementación y mantener la comunicación con el equipo.
- **C (Collaborator):** integrante que participa en las actividades de apoyo, integración, revisión y validación relacionadas con el aspecto.

La distribución de responsabilidades busca facilitar el desarrollo paralelo de las funcionalidades de EcoTrack, manteniendo una coordinación continua entre los Bounded Contexts y los productos de software.

Los líderes y colaboradores identificados en esta matriz mantienen correspondencia con las responsabilidades y Work Items definidos en el Sprint Backlog 4.

---

#### 5.2.4.3. Sprint Backlog 4

El Sprint Backlog 4 reúne las User Stories, Technical Stories y Work Items considerados para completar la entrega final de EcoTrack.

El alcance de esta iteración se orienta a proporcionar una experiencia integral de gestión ambiental, incorporando funcionalidades de autenticación, gestión de metas y planes de reducción, importación de datos e integración con sistemas externos.

Asimismo, se consideran las actividades de continuidad correspondientes a los Bounded Contexts desarrollados durante los sprints anteriores, las correcciones identificadas durante la evaluación del AV2 y las tareas transversales necesarias para la integración, validación y despliegue final de los productos de software.

Las nuevas historias seleccionadas representan un total de **82 Story Points**, distribuidos en 16 User Stories y 4 Technical Stories.

Para organizar y realizar seguimiento al trabajo del Sprint 4, el equipo Horizon utiliza el tablero público de Trello.

**Sprint Board:**

https://trello.com/b/Hp12BlSW/horizon-ecotrack

![Sprint 4 - Trello board status](./assets/chapter-05/sprint-04-trello-final.png)

_Figure: Sprint 4 - Trello board status._

##### Sprint 4 Work Items

Las historias seleccionadas fueron descompuestas en tareas de implementación, integración, documentación y verificación, considerando las responsabilidades establecidas en la Leadership-and-Collaboration Matrix.

###### Landing Page

| Sprint # | Story Id | Story Title                                        | Task Id | Task Title                            | Task Description                                                                                                           | Estimation (Hours) | Assigned To   | Status     |
| -------- | -------- | -------------------------------------------------- | ------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -----------------: | ------------- | ---------- |
| Sprint 4 | US-42    | Seleccionar un plan de EcoTrack                    | T-108   | Implement plan selection              | Implementar la selección del plan comercial desde el Landing Page.                                                         |                  2 | JavierTello20 | Done       |
| Sprint 4 | US-42    | Seleccionar un plan de EcoTrack                    | T-109   | Integrate plan registration flow      | Transferir la información del plan seleccionado al proceso de registro de la organización.                                 |                  2 | JavierTello20 | In-Process |
| Sprint 4 | US-43    | Acceder a la Web Application desde el Landing Page | T-110   | Update application access links       | Actualizar los enlaces de acceso hacia la versión correspondiente de EcoTrack.                                             |                  1 | JavierTello20 | Done       |
| Sprint 4 | US-43    | Acceder a la Web Application desde el Landing Page | T-111   | Validate segment-based CTA navigation | Verificar la navegación desde los CTA de ambos segmentos objetivo hacia los flujos correspondientes de la Web Application. |                  2 | JavierTello20 | In-Process |

###### Identity and Access Management

| Sprint # | Story Id | Story Title                                     | Task Id | Task Title                                | Task Description                                                                                                  | Estimation (Hours) | Assigned To   | Status     |
| -------- | -------- | ----------------------------------------------- | ------- | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | -----------------: | ------------- | ---------- |
| Sprint 4 | US-47    | Crear cuenta de usuario                         | T-112   | Implement user registration service       | Implementar el registro de usuarios, validación de datos y almacenamiento seguro de contraseñas.                  |                  4 | JavierTello20 | Done       |
| Sprint 4 | US-47    | Crear cuenta de usuario                         | T-113   | Implement registration interface          | Desarrollar e integrar el formulario de registro con el backend.                                                  |                  3 | JavierTello20 | Done       |
| Sprint 4 | US-07    | Iniciar sesión                                  | T-114   | Implement authentication service          | Implementar la autenticación de usuarios y emisión de credenciales de acceso.                                     |                  4 | JavierTello20 | Done       |
| Sprint 4 | US-07    | Iniciar sesión                                  | T-115   | Integrate authentication interface        | Implementar el formulario de inicio de sesión y su integración con los servicios de autenticación.                |                  3 | JavierTello20 | Done       |
| Sprint 4 | US-07    | Iniciar sesión                                  | T-116   | Implement protected navigation            | Implementar protección de rutas, gestión de sesión e interceptor HTTP.                                            |                  3 | JavierTello20 | Done       |
| Sprint 4 | US-08    | Recuperar contraseña                            | T-117   | Implement password recovery service       | Implementar la solicitud de recuperación y validación de tokens de uso limitado.                                  |                  3 | JavierTello20 | Done       |
| Sprint 4 | US-08    | Recuperar contraseña                            | T-118   | Implement password recovery interface     | Desarrollar los formularios de recuperación y restablecimiento de contraseña.                                     |                  3 | JavierTello20 | Done       |
| Sprint 4 | US-31    | Invitar usuario a la organización               | T-119   | Implement organization invitation service | Implementar la creación y gestión de invitaciones asociadas a una organización.                                   |                  4 | JavierTello20 | Done       |
| Sprint 4 | US-31    | Invitar usuario a la organización               | T-120   | Implement invitation interface            | Desarrollar la interfaz para invitar usuarios y consultar las invitaciones correspondientes.                      |                  3 | JavierTello20 | In-Process |
| Sprint 4 | US-33    | Gestionar roles y permisos                      | T-121   | Implement roles and permissions           | Implementar roles, permisos y restricciones de acceso por organización.                                           |                  4 | JavierTello20 | Done       |
| Sprint 4 | US-33    | Gestionar roles y permisos                      | T-122   | Implement user management interface       | Desarrollar las interfaces de gestión de usuarios y asignación de roles.                                          |                  3 | JavierTello20 | Done       |
| Sprint 4 | US-33    | Gestionar roles y permisos                      | T-123   | Validate authorization rules              | Verificar las restricciones de acceso a funcionalidades y datos de las organizaciones.                            |                  3 | JavierTello20 | Done       |
| Sprint 4 | TS-04    | Integrar servicio externo de correo electrónico | T-124   | Configure external email provider         | Configurar el proveedor externo de correo electrónico mediante variables de entorno.                              |                  3 | JavierTello20 | To-do      |
| Sprint 4 | TS-04    | Integrar servicio externo de correo electrónico | T-125   | Integrate email delivery service          | Integrar el envío de correos de invitación y recuperación de contraseña y verificar las respuestas del proveedor. |                  3 | JavierTello20 | In-Process |

###### Goals and Reduction Plans

| Sprint # | Story Id | Story Title                        | Task Id | Task Title                                  | Task Description                                                                                   | Estimation (Hours) | Assigned To   | Status |
| -------- | -------- | ---------------------------------- | ------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------- | -----------------: | ------------- | ------ |
| Sprint 4 | US-21    | Registrar una meta ambiental       | T-126   | Implement environmental goal creation       | Implementar el modelo de dominio, persistencia y servicio de creación de metas ambientales.        |                  4 | alexrodrigoll | Done   |
| Sprint 4 | US-21    | Registrar una meta ambiental       | T-127   | Implement goal creation form                | Desarrollar e integrar el formulario de registro de metas ambientales.                             |                  3 | alexrodrigoll | Done   |
| Sprint 4 | US-22    | Consultar metas ambientales        | T-128   | Implement environmental goal queries        | Implementar las consultas de metas asociadas a una organización.                                   |                  2 | alexrodrigoll | Done   |
| Sprint 4 | US-22    | Consultar metas ambientales        | T-129   | Implement environmental goals listing       | Desarrollar la vista de listado y consulta de metas ambientales.                                   |                  2 | alexrodrigoll | Done   |
| Sprint 4 | US-23    | Editar una meta ambiental          | T-130   | Implement goal update service               | Implementar la modificación de datos y validación de metas ambientales.                            |                  2 | alexrodrigoll | Done   |
| Sprint 4 | US-23    | Editar una meta ambiental          | T-131   | Implement goal update interface             | Integrar la edición de metas desde la aplicación web.                                              |                  2 | alexrodrigoll | Done   |
| Sprint 4 | US-24    | Actualizar estado de una meta      | T-132   | Implement goal status transitions           | Implementar las reglas de transición de estados de las metas ambientales.                          |                  2 | alexrodrigoll | Done   |
| Sprint 4 | US-24    | Actualizar estado de una meta      | T-133   | Integrate goal status management            | Implementar las acciones de actualización de estado desde la interfaz.                             |                  2 | alexrodrigoll | Done   |
| Sprint 4 | US-25    | Eliminar una meta                  | T-134   | Implement goal deletion service             | Implementar la eliminación de metas considerando sus relaciones y restricciones.                   |                  2 | alexrodrigoll | Done   |
| Sprint 4 | US-25    | Eliminar una meta                  | T-135   | Implement goal deletion interaction         | Incorporar confirmación de eliminación y actualización del listado de metas.                       |                  1 | alexrodrigoll | Done   |
| Sprint 4 | US-38    | Crear un plan de reducción         | T-136   | Implement reduction plan domain             | Implementar el modelo y servicios de planes de reducción vinculados a metas ambientales.           |                  4 | alexrodrigoll | Done   |
| Sprint 4 | US-38    | Crear un plan de reducción         | T-137   | Implement reduction plan interface          | Desarrollar las interfaces de registro y consulta de planes de reducción.                          |                  3 | alexrodrigoll | Done   |
| Sprint 4 | US-39    | Registrar una iniciativa ambiental | T-138   | Implement environmental initiative service  | Implementar el registro y persistencia de iniciativas asociadas a planes de reducción.             |                  3 | alexrodrigoll | Done   |
| Sprint 4 | US-39    | Registrar una iniciativa ambiental | T-139   | Implement initiative registration interface | Desarrollar el formulario de registro y consulta de iniciativas ambientales.                       |                  2 | alexrodrigoll | Done   |
| Sprint 4 | US-40    | Consultar progreso de objetivos    | T-140   | Implement goal progress calculation         | Integrar resultados de huella de carbono para determinar el progreso de los objetivos ambientales. |                  4 | alexrodrigoll | Done   |
| Sprint 4 | US-40    | Consultar progreso de objetivos    | T-141   | Implement goal progress visualization       | Presentar el progreso de las metas y planes de reducción mediante indicadores.                     |                  3 | alexrodrigoll | Done   |

###### Data Integration

| Sprint # | Story Id | Story Title                               | Task Id | Task Title                               | Task Description                                                                                      | Estimation (Hours) | Assigned To   | Status     |
| -------- | -------- | ----------------------------------------- | ------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------- | -----------------: | ------------- | ---------- |
| Sprint 4 | US-41    | Importar emisiones mediante CSV           | T-142   | Implement CSV parsing and validation     | Procesar archivos CSV y validar columnas, cantidades, unidades y periodos.                            |                  4 | alexrodrigoll | Done       |
| Sprint 4 | US-41    | Importar emisiones mediante CSV           | T-143   | Integrate imported activity data         | Registrar datos válidos mediante los servicios de Emissions Management.                               |                  3 | alexrodrigoll | Done       |
| Sprint 4 | US-41    | Importar emisiones mediante CSV           | T-144   | Implement CSV import interface           | Desarrollar la interfaz de carga de archivos, plantilla CSV y presentación de resultados.             |                  3 | alexrodrigoll | Done       |
| Sprint 4 | TS-01    | Registrar emisión mediante EcoTrack API   | T-145   | Implement external emission registration | Exponer o adaptar los servicios para registrar datos ambientales desde sistemas externos.             |                  4 | alexrodrigoll | Done       |
| Sprint 4 | TS-01    | Registrar emisión mediante EcoTrack API   | T-146   | Validate external data registration      | Verificar los contratos de integración, autorización y validación de datos recibidos.                 |                  3 | alexrodrigoll | Done       |
| Sprint 4 | TS-02    | Consultar emisiones mediante EcoTrack API | T-147   | Implement external emission queries      | Exponer o adaptar los servicios de consulta de registros ambientales.                                 |                  3 | alexrodrigoll | Done       |
| Sprint 4 | TS-02    | Consultar emisiones mediante EcoTrack API | T-148   | Document external integration API        | Documentar y verificar las solicitudes y respuestas de los servicios de integración mediante OpenAPI. |                  2 | alexrodrigoll | In-Process |

###### Carbon Footprint Calculation

| Sprint # | Story Id | Story Title                                            | Task Id | Task Title                                      | Task Description                                                                                           | Estimation (Hours) | Assigned To   | Status     |
| -------- | -------- | ------------------------------------------------------ | ------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | -----------------: | ------------- | ---------- |
| Sprint 4 | TS-03    | Consultar resultados de huella de carbono mediante API | T-149   | Implement footprint result integration contract | Exponer o adaptar las consultas de resultados por organización, alcance y periodo para su consumo externo. |                  3 | alexrodrigoll | Done       |
| Sprint 4 | TS-03    | Consultar resultados de huella de carbono mediante API | T-150   | Document and validate footprint queries         | Documentar los contratos de consulta y verificar las respuestas de los servicios.                          |                  2 | alexrodrigoll | In-Process |

##### Continuity Work Items

Las siguientes tareas corresponden a la continuación de funcionalidades desarrolladas durante los sprints anteriores, incluyendo la sustitución de dependencias de la Mock API y la integración definitiva de los servicios backend.

| Sprint # | Story Id                          | Story Title                       | Task Id | Task Title                                   | Task Description                                                                                              | Estimation (Hours) | Assigned To   | Status |
| -------- | --------------------------------- | --------------------------------- | ------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | -----------------: | ------------- | ------ |
| Sprint 4 | US-06, US-09, US-10               | Organization Management           | T-151   | Complete organization management integration | Verificar los servicios existentes de organizaciones y completar su integración con Angular.                  |                  3 | JavierTello20 | Done   |
| Sprint 4 | US-32                             | Gestionar sedes                   | T-152   | Implement site management backend            | Implementar servicios REST, dominio y persistencia de sedes.                                                  |                  4 | JavierTello20 | Done   |
| Sprint 4 | US-32                             | Gestionar sedes                   | T-153   | Integrate site management frontend           | Reemplazar el consumo de Mock API por servicios reales de gestión de sedes.                                   |                  3 | JavierTello20 | Done   |
| Sprint 4 | US-44                             | Gestionar unidades de negocio     | T-154   | Implement business unit management backend   | Implementar servicios REST y persistencia de unidades de negocio.                                             |                  4 | JavierTello20 | Done   |
| Sprint 4 | US-44                             | Gestionar unidades de negocio     | T-155   | Integrate business unit management frontend  | Integrar la gestión de unidades de negocio con Spring Boot.                                                   |                  3 | JavierTello20 | Done   |
| Sprint 4 | US-09, US-10                      | Organization Management           | T-156   | Implement organization activity history      | Completar los servicios y consultas correspondientes al historial de actividades de la organización.          |                  3 | JavierTello20 | Done   |
| Sprint 4 | US-11, US-12, US-45               | Emissions Management              | T-157   | Complete emission management backend         | Completar las validaciones y relaciones entre organizaciones, sedes, fuentes de emisión y datos de actividad. |                  4 | alexrodrigoll | Done   |
| Sprint 4 | US-11, US-45                      | Emissions Management              | T-158   | Integrate emission management frontend       | Migrar los repositorios HTTP de emisiones desde Mock API hacia Spring Boot.                                   |                  4 | alexrodrigoll | Done   |
| Sprint 4 | US-13, US-14, US-15, US-18, US-19 | Emissions Management              | T-159   | Validate emission management operations      | Verificar las operaciones de consulta, edición, eliminación, búsqueda y filtrado de registros.                |                  3 | alexrodrigoll | Done   |
| Sprint 4 | US-34, US-46                      | Carbon Footprint Calculation      | T-160   | Integrate footprint calculation backend      | Integrar los datos de actividad y factores de emisión con los servicios de cálculo de huella de carbono.      |                  4 | alexrodrigoll | Done   |
| Sprint 4 | US-34, US-46                      | Carbon Footprint Calculation      | T-161   | Integrate footprint calculation frontend     | Migrar el consumo de los servicios de cálculo y factores de emisión al backend real.                          |                  4 | alexrodrigoll | Done   |
| Sprint 4 | US-35, US-36, US-37               | Carbon Footprint Calculation      | T-162   | Complete footprint result and history views  | Integrar las consultas de resultados por alcance, periodo e historial de cálculos.                            |                  3 | alexrodrigoll | Done   |
| Sprint 4 | US-16, US-17, US-26               | Analytics & Reports               | T-163   | Integrate environmental indicators           | Integrar los resultados reales de Carbon Footprint Calculation con los indicadores ambientales.               |                  4 | JavierTello20 | Done   |
| Sprint 4 | US-20                             | Comparar emisiones entre periodos | T-164   | Complete period comparison                   | Verificar las consultas y visualizaciones comparativas de periodos ambientales.                               |                  3 | JavierTello20 | Done   |
| Sprint 4 | US-27, US-29, US-30               | Analytics & Reports               | T-165   | Complete environmental reporting             | Integrar la generación y consulta de reportes ambientales con datos reales de las organizaciones.             |                  4 | JavierTello20 | Done   |
| Sprint 4 | US-28                             | Descargar reporte ambiental       | T-166   | Integrate backend report download            | Conectar la descarga de reportes con el servicio correspondiente de Spring Boot.                              |                  2 | JavierTello20 | Done   |
| Sprint 4 | US-16, US-26                      | Analytics & Reports               | T-167   | Remove remaining mock dependencies           | Reemplazar las consultas simuladas de organizaciones, periodos y metas por información del backend.           |                  3 | JavierTello20 | Done   |

##### Traceability of Pending Work Items

Las actividades de continuidad permiten dar seguimiento a las tareas pendientes identificadas durante los sprints anteriores.

| Previous Sprint | Previous Task Id             | Sprint 4 Work Items                          |
| --------------- | ---------------------------- | -------------------------------------------- |
| Sprint 2        | T-26, T-27, T-28, T-29, T-30 | T-160, T-161, T-162                          |
| Sprint 2        | T-56, T-57, T-58             | T-160, T-161, T-162                          |
| Sprint 2        | T-39                         | Mejoras del Landing Page                     |
| Sprint 3        | T-77                         | T-152, T-153, T-154, T-155                   |
| Sprint 3        | T-84                         | T-157, T-158, T-159                          |
| Sprint 3        | T-90                         | T-160, T-161, T-162                          |
| Sprint 3        | T-100                        | T-166                                        |
| Sprint 3        | T-104                        | Despliegue final de Frontend Web Application |
| Sprint 3        | T-107                        | Integración y pruebas funcionales finales    |

El seguimiento de estas actividades conserva los estados documentados al cierre de los sprints anteriores y permite identificar su resolución durante el Sprint 4.

##### Cross-functional Work Items

| Sprint # | Story Id | Story Title                     | Task Id | Task Title                                      | Task Description                                                                                             | Estimation (Hours) | Assigned To                   | Status     |
| -------- | -------- | ------------------------------- | ------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | -----------------: | ----------------------------- | ---------- |
| Sprint 4 | —        | Landing Page improvements       | T-168   | Update Landing Page content                     | Actualizar integrantes, beneficios, funcionalidades, redes sociales y contenido comercial.                   |                  2 | JavierTello20                 | In-Process |
| Sprint 4 | —        | Legal information               | T-169   | Implement terms and privacy pages               | Incorporar términos y condiciones y política de privacidad en los productos correspondientes.                |                  3 | JavierTello20                 | In-Process |
| Sprint 4 | US-05    | Contactar al equipo de EcoTrack | T-170   | Complete contact form integration               | Completar y verificar el funcionamiento del formulario de contacto.                                          |                  3 | JavierTello20                 | To-do      |
| Sprint 4 | —        | AV2 feedback                    | T-171   | Correct report cover and team profiles          | Corregir la carátula y actualizar los perfiles de los integrantes activos.                                   |                  2 | JavierTello20                 | Done       |
| Sprint 4 | —        | AV2 feedback                    | T-172   | Align Lean UX artifacts                         | Corregir los Assumptions, Hypothesis Statements y Lean UX Canvas.                                            |                  3 | JavierTello20                 | Done       |
| Sprint 4 | —        | AV2 feedback                    | T-173   | Update historical collaboration insights        | Incorporar gráficos de colaboración de las entregas anteriores y documentar la release del AV2.              |                  2 | JavierTello20                 | Done       |
| Sprint 4 | —        | Project Report                  | T-174   | Update requirements and student outcome         | Actualizar Student Outcome y trazabilidad entre los artefactos de requisitos.                                |                  3 | JavierTello20                 | Done       |
| Sprint 4 | —        | AV2 feedback                    | T-175   | Correct previous sprint goals                   | Reformular los objetivos de los sprints anteriores con enfoque en el negocio.                                |                  2 | JavierTello20                 | Done       |
| Sprint 4 | —        | AV2 feedback                    | T-176   | Improve sprint backlog traceability             | Revisar la descomposición de historias y el seguimiento de las tareas pendientes.                            |                  3 | JavierTello20                 | Done       |
| Sprint 4 | —        | AV2 feedback                    | T-177   | Correct Big Picture Event Storming              | Actualizar el diagrama considerando eventos, actores y sistemas externos.                                    |                  3 | alexrodrigoll                 | Done       |
| Sprint 4 | —        | AV2 feedback                    | T-178   | Correct Ubiquitous Language                     | Priorizar términos del dominio core y reorganizar IAM.                                                       |                  2 | alexrodrigoll                 | In-Process |
| Sprint 4 | —        | AV2 feedback                    | T-179   | Correct Design-Level Event Storming             | Actualizar las políticas y la coherencia de los diagramas de los Bounded Contexts.                           |                  3 | alexrodrigoll                 | Done       |
| Sprint 4 | —        | AV2 feedback                    | T-180   | Update C4 architecture diagrams                 | Corregir los proveedores, nombres de contextos, dependencias y orden de los diagramas.                       |                  4 | alexrodrigoll                 | Done       |
| Sprint 4 | —        | AV2 feedback                    | T-181   | Update core class and database diagrams         | Elaborar los diagramas de clases y base de datos de los Bounded Contexts asignados.                          |                  5 | alexrodrigoll                 | Done       |
| Sprint 4 | —        | AV2 feedback                    | T-182   | Update supporting class and database diagrams   | Elaborar los diagramas de los contextos Organization Management, Analytics & Reports e IAM.                  |                  5 | JavierTello20                 | In-Process |
| Sprint 4 | —        | Integration                     | T-183   | Configure production API and database           | Configurar los servicios, persistencia y variables de entorno de producción.                                 |                  3 | JavierTello20                 | In-Process |
| Sprint 4 | —        | Integration                     | T-184   | Validate cross-context integration              | Verificar el flujo completo de datos entre los Bounded Contexts.                                             |                  4 | JavierTello20 / alexrodrigoll | Done       |
| Sprint 4 | —        | Software quality                | T-185   | Execute functional and automated tests          | Ejecutar pruebas de servicios, componentes y flujos principales del producto.                                |                  4 | JavierTello20 / alexrodrigoll | Done       |
| Sprint 4 | —        | Services documentation          | T-186   | Update OpenAPI documentation                    | Consolidar la documentación y evidencias de los servicios REST desarrollados.                                |                  3 | JavierTello20 / alexrodrigoll | In-Process |
| Sprint 4 | —        | Software quality                | T-187   | Validate internationalization and accessibility | Verificar traducciones, navegación, responsividad y accesibilidad de los productos.                          |                  3 | JavierTello20 / alexrodrigoll | In-Process |
| Sprint 4 | —        | Product validation              | T-188   | Complete validation interviews                  | Completar las sesiones de validación y documentar sus evidencias.                                            |                  5 | alexrodrigoll / JavierTello20 | To-do      |
| Sprint 4 | —        | Product validation              | T-189   | Document heuristic evaluation                   | Consolidar los hallazgos, severidad, recomendaciones y mejoras identificadas.                                |                  3 | alexrodrigoll                 | Done       |
| Sprint 4 | —        | About the Product               | T-190   | Update product video                            | Elaborar y publicar la versión final del video About-the-Product.                                            |                  3 | JavierTello20                 | To-do      |
| Sprint 4 | —        | About the Team                  | T-191   | Update team video                               | Elaborar y publicar el video final incluyendo evidencias reales de colaboración presencial.                  |                  3 | alexrodrigoll                 | To-do      |
| Sprint 4 | —        | Deployment                      | T-192   | Deploy Backend Web Services                     | Configurar y publicar la versión final de los servicios backend en Azure.                                    |                  3 | JavierTello20                 | Done       |
| Sprint 4 | —        | Deployment                      | T-193   | Deploy Frontend Web Application                 | Configurar y publicar la versión final de la aplicación web.                                                 |                  3 | JavierTello20                 | Done       |
| Sprint 4 | —        | Deployment                      | T-194   | Deploy Landing Page                             | Publicar la versión final del Landing Page mediante GitHub Pages.                                            |                  2 | JavierTello20                 | Done       |
| Sprint 4 | —        | Source Code Management          | T-195   | Publish final GitHub releases                   | Revisar la nomenclatura de los repositorios, integrar las ramas principales y publicar las releases finales. |                  3 | JavierTello20                 | In-Process |
| Sprint 4 | —        | Project Report                  | T-196   | Complete Sprint 4 documentation                 | Consolidar las evidencias de desarrollo, ejecución, servicios, despliegue y colaboración.                    |                  5 | JavierTello20                 | In-Process |
| Sprint 4 | —        | Project Report                  | T-197   | Complete final report sections                  | Actualizar registro de versiones, conclusiones, bibliografía y anexos.                                       |                  3 | JavierTello20                 | In-Process |
| Sprint 4 | —        | Project Report                  | T-198   | Update final collaboration insights             | Incorporar los gráficos y evidencias de colaboración correspondientes al TB2.                                |                  2 | JavierTello20                 | Done       |
| Sprint 4 | —        | Final deliverables              | T-199   | Prepare final keynote                           | Elaborar la presentación correspondiente a la entrega final.                                                 |                  3 | JavierTello20                 | To-do      |
| Sprint 4 | —        | Final deliverables              | T-200   | Prepare individual performance report           | Elaborar la evaluación individual de los integrantes del equipo.                                             |                  2 | JavierTello20                 | To-do      |
| Sprint 4 | —        | Final deliverables              | T-201   | Record final project presentation               | Preparar y grabar la exposición final del proyecto EcoTrack.                                                 |                  3 | JavierTello20 / alexrodrigoll | To-do      |
| Sprint 4 | —        | Final deliverables              | T-202   | Review and submit final deliverables            | Verificar los archivos, enlaces y evidencias requeridas para la entrega final.                               |                  2 | JavierTello20                 | To-do      |

##### Sprint Backlog Tracking

###### Sprint 4 Status Summary

| Status     | Work Items |
| ---------- | ---------: |
| Done       |         70 |
| In-Process |         16 |
| To-do      |          9 |
| **Total**  |     **95** |

Los estados corresponden al avance documentado del Sprint 4
al 29 de noviembre de 2026.

Las tareas de implementación se distinguen de aquellas que
requieren validación adicional.

El proveedor SMTP, el formulario de contacto, la validación
de usuarios y los entregables finales mantienen sus estados
según las evidencias disponibles.

Los estados de los Work Items se actualizan considerando las evidencias de implementación, pruebas, commits y Pull Requests disponibles.

Las actividades pendientes se mantienen identificadas hasta verificar el cumplimiento de sus criterios de aceptación y las condiciones correspondientes de finalización.

---

##### Sprint 4 Closure

El Sprint 4 concluye con la entrega final de EcoTrack.
Las funcionalidades implementadas y las evidencias
disponibles se presentan en las siguientes secciones.

Las actividades que requieren validación adicional
se registran como oportunidades de mejora y trabajo futuro,
manteniendo la trazabilidad con el tablero de Trello.

**Sprint Status: Closed.**

---

##### Evidencia de seguimiento del Sprint 4 en Trello

El tablero HORIZON-ECOTRACK registra 95 Work Items del Sprint 4. En la revisión del 29/11/2026 se verificaron 70 tarjetas en Done, 16 en In Progress y 9 en To-do (73.7 % de tarjetas en Done; no equivale al porcentaje de Story Points). El cierre documental se realiza de forma retrospectiva y no acredita la fecha original de ejecución de cada actividad.

Tablero: https://trello.com/b/Hp12BlSW/horizon-ecotrack

| Work Item | Evidencia del estado actualizado                                 |
| --------- | ---------------------------------------------------------------- |
| T-117     | [Password recovery service](https://trello.com/c/s0YrM4F5)       |
| T-119     | [Organization invitation service](https://trello.com/c/Y7j0R9GD) |
| T-189     | [Heuristic evaluation](https://trello.com/c/ORfxTwZt)            |
| T-198     | [Final collaboration insights](https://trello.com/c/QA38zqjc)    |

Los servicios de recuperación e invitación están implementados; la validación del envío SMTP sigue pendiente. Los Work Items no finalizados se conservan en sus estados reales, como se observa en la captura del tablero al inicio de esta sección.

##### Conciliación de actividades del Sprint 4

Las actividades reportadas por Alex se relacionan con los Work Items del backlog unificado. Los identificadores originales son referencias históricas y no se contabilizan nuevamente. El estado reportado no sustituye la verificación individual de las tareas del backlog.

| Referencia original | Actividad reportada                                                                           | Work Items relacionados                                | Estado reportado |
| ------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------ | ---------------- |
| T-108               | Aislar fuentes y datos de actividad por organización con la facade de Organization Management | T-157                                                  | Done             |
| T-109               | Implementar filtros por alcance, periodo y fuente en el backend de Emissions Management       | T-157, T-159                                           | Done             |
| T-110               | Conectar el módulo Emissions de la Web Application al backend Spring Boot                     | T-158, T-159                                           | Done             |
| T-111               | Calcular la huella en el backend con datos de actividad reales y asignaciones de factores     | T-160                                                  | Done             |
| T-112               | Publicar resultados por alcance, periodo e historial y conectarlos a la Web Application       | T-161, T-162                                           | Done             |
| T-113               | Implementar el agregado ReductionGoal y su API REST documentada con OpenAPI                   | T-126, T-128, T-130, T-132, T-134                      | Done             |
| T-114               | Implementar planes de reducción, iniciativas y avance con la huella más reciente              | T-136, T-138, T-140                                    | Done             |
| T-115               | Implementar el módulo Goals de la Web Application con su store y diálogos                     | T-127, T-129, T-131, T-133, T-135, T-137, T-139, T-141 | Done             |
| T-116               | Implementar la importación CSV con vista previa, validación por fila e historial              | T-142, T-143, T-144                                    | Done             |
| T-117               | Implementar API keys y la recepción y consulta de datos de actividad desde sistemas externos  | T-145, T-146, T-147, T-148                             | Done             |
| T-118               | Permitir que sistemas externos consulten los resultados de huella con una API key             | T-149, T-150                                           | Done             |
| T-119               | Implementar el módulo Data Integration de la Web Application (CSV y API keys)                 | T-144, T-145, T-147                                    | Done             |
| T-120               | Pruebas de dominio, servicios y controladores de los cuatro bounded contexts                  | T-185                                                  | Done             |
| T-121               | Actualizar diagramas C4, de clases y de base de datos, mock-ups y flujos del Capítulo IV      | T-180, T-181                                           | Done             |

#### 5.2.4.4. Development Evidence for Sprint Review

##### Backend Web Services Development Evidence

Los commits de las feature branches `feature/emissions-management-tf`, `feature/carbon-footprint-tf`, `feature/goals-reduction-plans-tf`, `feature/data-integration-tf` y `feature/external-footprint-results-tf` del repositorio `backend-web-services` evidencian la implementación de los bounded contexts con Java, Spring Boot y Spring Data JPA, sus facades publicadas y sus pruebas.

| Bounded Context              | GitHub User   | Commit ID | Commit Message                                                                                                | Date       |
| ---------------------------- | ------------- | --------- | ------------------------------------------------------------------------------------------------------------- | ---------- |
| Emissions Management         | alexrodrigoll | `00f3f1c` | feat(organization): expose organizations context facade for other bounded contexts                            | 2026-11-28 |
| Emissions Management         | alexrodrigoll | `1a0f7f4` | feat(emissions): isolate emission data by organization with scope, period and facility filters                | 2026-11-28 |
| Emissions Management         | alexrodrigoll | `4743fe1` | feat(shared): configure global CORS for the web application                                                   | 2026-11-28 |
| Emissions Management         | alexrodrigoll | `6898778` | test(emissions): add domain, service and controller tests                                                     | 2026-11-28 |
| Carbon Footprint Calculation | alexrodrigoll | `7ba27d0` | feat(emissions): publish emissions context facade for other bounded contexts                                  | 2026-11-28 |
| Carbon Footprint Calculation | alexrodrigoll | `dabcabb` | feat(carbon-footprint): calculate the footprint in the backend with real activity data and factor assignments | 2026-11-28 |
| Carbon Footprint Calculation | alexrodrigoll | `6b794cb` | feat(carbon-footprint): publish footprint results for analytics and goals                                     | 2026-11-28 |
| Carbon Footprint Calculation | alexrodrigoll | `b85e891` | test(carbon-footprint): cover factor assignments, official calculation and history                            | 2026-11-28 |
| Goals & Reduction Plans      | alexrodrigoll | `7bb6165` | feat(goals): add reduction goal aggregate with plans and initiatives                                          | 2026-11-28 |
| Goals & Reduction Plans      | alexrodrigoll | `a52ab28` | feat(goals): add reduction goal use cases with organization and footprint ACLs                                | 2026-11-28 |
| Goals & Reduction Plans      | alexrodrigoll | `115ae34` | feat(goals): expose reduction goals REST API documented with OpenAPI                                          | 2026-11-28 |
| Goals & Reduction Plans      | alexrodrigoll | `cfcd7b2` | feat(goals): publish goals context facade for analytics                                                       | 2026-11-28 |
| Goals & Reduction Plans      | alexrodrigoll | `a0e1020` | test(goals): cover goals, plans, initiatives and progress                                                     | 2026-11-28 |
| Data Integration             | alexrodrigoll | `1c25e58` | feat(data-integration): add import batch and api key domain model with CSV reader                             | 2026-11-28 |
| Data Integration             | alexrodrigoll | `351dc31` | feat(data-integration): add CSV import and api key services with anti-corruption layers                       | 2026-11-28 |
| Data Integration             | alexrodrigoll | `b4ffc02` | feat(data-integration): expose import, api key and external activity data endpoints                           | 2026-11-28 |
| Data Integration             | alexrodrigoll | `971fbc2` | test(data-integration): add domain, service and controller tests                                              | 2026-11-28 |
| Data Integration             | alexrodrigoll | `d0b6547` | feat(data-integration): let external systems consult carbon footprint results with an API key                 | 2026-11-28 |
| Data Integration             | alexrodrigoll | `a3fbc21` | test(data-integration): cover external footprint results queries                                              | 2026-11-28 |

##### Frontend Web Application Development Evidence

Los commits de las feature branches `feature/emissions-management-tf`, `feature/carbon-footprint-tf`, `feature/goals-reduction-plans-tf` y `feature/data-integration-tf` del repositorio `frontend-web-application` evidencian la conexión de los módulos con los RESTful Web Services, sin datos fijos ni Mock API.

| Bounded Context              | GitHub User   | Commit ID | Commit Message                                                                              | Date       |
| ---------------------------- | ------------- | --------- | ------------------------------------------------------------------------------------------- | ---------- |
| Emissions Management         | alexrodrigoll | `00810dc` | feat(emissions): add emissions repository contract and organization context ACL             | 2026-11-28 |
| Emissions Management         | alexrodrigoll | `9a16e5d` | feat(emissions): connect emissions management to the Spring Boot backend                    | 2026-11-28 |
| Emissions Management         | alexrodrigoll | `182a6e8` | feat(emissions): show a notice when the organization has no active sites                    | 2026-11-28 |
| Carbon Footprint Calculation | alexrodrigoll | `f2b816f` | feat(carbon-footprint): calculate the footprint through the Spring Boot backend             | 2026-11-28 |
| Carbon Footprint Calculation | alexrodrigoll | `4dc79a7` | feat(carbon-footprint): show error notices when the backend request fails                   | 2026-11-28 |
| Goals & Reduction Plans      | alexrodrigoll | `78d6be2` | feat(goals): add domain model and backend repository for reduction goals                    | 2026-11-28 |
| Goals & Reduction Plans      | alexrodrigoll | `17521ab` | feat(goals): add goals store with reduction plan use cases                                  | 2026-11-28 |
| Goals & Reduction Plans      | alexrodrigoll | `72a55df` | feat(goals): add goals page with plan and initiative dialogs                                | 2026-11-28 |
| Data Integration             | alexrodrigoll | `64f21b1` | feat(data-integration): add domain model and backend repository for CSV import and API keys | 2026-11-28 |
| Data Integration             | alexrodrigoll | `3c048e7` | feat(data-integration): add data integration store                                          | 2026-11-28 |
| Data Integration             | alexrodrigoll | `dcbbc06` | feat(data-integration): add CSV import and API key pages                                    | 2026-11-28 |

##### Pull Requests

| Repository               | Pull Request | Feature Branch                          | Base Branch                        |
| ------------------------ | ------------ | --------------------------------------- | ---------------------------------- |
| backend-web-services     | #6           | `feature/emissions-management-tf`       | `develop`                          |
| backend-web-services     | #7           | `feature/carbon-footprint-tf`           | `feature/emissions-management-tf`  |
| backend-web-services     | #8           | `feature/goals-reduction-plans-tf`      | `feature/carbon-footprint-tf`      |
| backend-web-services     | #9           | `feature/data-integration-tf`           | `feature/goals-reduction-plans-tf` |
| backend-web-services     | #10          | `feature/external-footprint-results-tf` | `feature/data-integration-tf`      |
| frontend-web-application | #11          | `feature/emissions-management-tf`       | `develop`                          |
| frontend-web-application | #12          | `feature/carbon-footprint-tf`           | `feature/emissions-management-tf`  |
| frontend-web-application | #13          | `feature/goals-reduction-plans-tf`      | `feature/carbon-footprint-tf`      |
| frontend-web-application | #14          | `feature/data-integration-tf`           | `feature/goals-reduction-plans-tf` |

Las ramas originales mantenían dependencias acumulativas. Su integración final se realizó mediante ramas de integración TB2.

##### Complementary Development Evidence

Durante el Sprint 4 se completaron los servicios de Organization Management,
Analytics & Reports e Identity & Access Management, junto con la integración
de los siete Bounded Contexts y la actualización del Landing Page.

Las siguientes contribuciones complementan los commits de Alex registrados
en las tablas anteriores.

| Repository               | Bounded Context / Aspect     | GitHub User   | Commit ID                                                                                | Commit Message                                                                         | Date       |
| ------------------------ | ---------------------------- | ------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------- |
| backend-web-services     | Organization Management      | JavierTello20 | [5610322](https://github.com/Horizon-OpenSource/backend-web-services/commit/5610322)     | feat(organization): implement site persistence layer                                   | 2026-11-29 |
| backend-web-services     | Organization Management      | JavierTello20 | [1c6aee9](https://github.com/Horizon-OpenSource/backend-web-services/commit/1c6aee9)     | feat(organization): implement site command and query services with REST endpoints      | 2026-11-29 |
| backend-web-services     | Organization Management      | JavierTello20 | [59f8f28](https://github.com/Horizon-OpenSource/backend-web-services/commit/59f8f28)     | feat(organization): implement business unit management REST services                   | 2026-11-29 |
| backend-web-services     | Organization Management      | JavierTello20 | [fc11ff2](https://github.com/Horizon-OpenSource/backend-web-services/commit/fc11ff2)     | feat(organization): implement persistent organization activity history                 | 2026-11-29 |
| backend-web-services     | Organization Management      | JavierTello20 | [bd41238](https://github.com/Horizon-OpenSource/backend-web-services/commit/bd41238)     | fix(organization): relocate activity entity to correct package                         | 2026-11-29 |
| backend-web-services     | Analytics & Reports          | JavierTello20 | [300c1c5](https://github.com/Horizon-OpenSource/backend-web-services/commit/300c1c5)     | feat(analytics): integrate real carbon footprint results through ACL                   | 2026-11-29 |
| backend-web-services     | Identity & Access Management | JavierTello20 | [e804ae3](https://github.com/Horizon-OpenSource/backend-web-services/commit/e804ae3)     | feat(iam): implement user account persistence and password hashing                     | 2026-11-29 |
| backend-web-services     | Identity & Access Management | JavierTello20 | [4ec50e0](https://github.com/Horizon-OpenSource/backend-web-services/commit/4ec50e0)     | feat(iam): implement authentication and secure session management                      | 2026-11-29 |
| backend-web-services     | Identity & Access Management | JavierTello20 | [1d8b900](https://github.com/Horizon-OpenSource/backend-web-services/commit/1d8b900)     | feat(iam): implement organization onboarding and tenant authorization                  | 2026-11-29 |
| backend-web-services     | Identity & Access Management | JavierTello20 | [2873337](https://github.com/Horizon-OpenSource/backend-web-services/commit/2873337)     | feat(iam): implement password recovery invitations and role management                 | 2026-11-29 |
| backend-web-services     | Integration and Security     | JavierTello20 | [488c460](https://github.com/Horizon-OpenSource/backend-web-services/commit/488c460)     | feat(security): enforce tenant isolation and role-based access across bounded contexts | 2026-11-29 |
| backend-web-services     | Software Deployment          | JavierTello20 | [2f7349e](https://github.com/Horizon-OpenSource/backend-web-services/commit/2f7349e)     | chore(deployment): prepare Java 25 and H2 for Azure demo                               | 2026-11-29 |
| frontend-web-application | Organization Management      | JavierTello20 | [0cc36c9](https://github.com/Horizon-OpenSource/frontend-web-application/commit/0cc36c9) | feat(organization): integrate frontend with Spring Boot REST services                  | 2026-11-29 |
| frontend-web-application | Analytics & Reports          | JavierTello20 | [d32050b](https://github.com/Horizon-OpenSource/frontend-web-application/commit/d32050b) | feat(analytics): integrate dashboard goals and CSV downloads with backend              | 2026-11-29 |
| frontend-web-application | Identity & Access Management | JavierTello20 | [28c5d5d](https://github.com/Horizon-OpenSource/frontend-web-application/commit/28c5d5d) | feat(iam): implement authentication membership and protected navigation                | 2026-11-29 |
| frontend-web-application | Frontend Integration         | JavierTello20 | [acfc674](https://github.com/Horizon-OpenSource/frontend-web-application/commit/acfc674) | fix(frontend): complete landing registration flow and organization navigation          | 2026-11-29 |
| landing-page             | Landing Page                 | JavierTello20 | [4f56a8b](https://github.com/Horizon-OpenSource/landing-page/commit/4f56a8b)             | feat(landing): complete TB2 navigation segment CTAs and project information            | 2026-11-29 |

##### Integration Pull Requests

| Repository               | Pull Request                                                                  | Description                                                        |
| ------------------------ | ----------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Backend Web Services     | [#11](https://github.com/Horizon-OpenSource/backend-web-services/pull/11)     | Integración de los siete Bounded Contexts y seguridad transversal. |
| Backend Web Services     | [#12](https://github.com/Horizon-OpenSource/backend-web-services/pull/12)     | Compatibilidad con Java 25 y H2 para Azure.                        |
| Frontend Web Application | [#15](https://github.com/Horizon-OpenSource/frontend-web-application/pull/15) | Integración de los siete Bounded Contexts.                         |
| Frontend Web Application | [#16](https://github.com/Horizon-OpenSource/frontend-web-application/pull/16) | Ajustes finales de navegación y registro.                          |
| Landing Page             | [#12](https://github.com/Horizon-OpenSource/landing-page/pull/12)             | Actualización de CTA, planes, equipo y localización.               |
| Landing Page             | [#13](https://github.com/Horizon-OpenSource/landing-page/pull/13)             | Release final v4.0.0.                                              |
| Project Report           | [#31](https://github.com/Horizon-OpenSource/report/pull/31)                   | Correcciones del Capítulo II.                                      |
| Project Report           | [#33](https://github.com/Horizon-OpenSource/report/pull/33)                   | Correcciones de arquitectura, diseño y documentación.              |

Los commits de las ramas encadenadas de Alex fueron incorporados mediante
los Pull Requests de integración del backend y frontend. Los Pull Requests
redundantes se cerraron posteriormente, preservando el historial y la
autoría de sus contribuciones.

##### Automated Testing Evidence

Se ejecutaron pruebas automatizadas de los servicios backend y del frontend,
además de comprobaciones de autenticación, aislamiento por organización
y autorización.

![ Analytics & Reports - Backend automated tests ](./assets/chapter-05/sprint-04-analytics-backend-tests.png)

_Analytics & Reports - Backend automated tests_

![ Analytics & Reports - Frontend automated tests ](./assets/chapter-05/sprint-04-analytics-frontend-tests.png)

_Analytics & Reports - Frontend automated tests_

![ Backend integration tests ](./assets/chapter-05/sprint-04-backend-integration-tests.png)

_Backend integration tests_

![ Backend authentication and security verification ](./assets/chapter-05/sprint-04-backend-security-tests.png)

_Backend authentication and security verification_

![ Core bounded contexts - Backend automated tests ](./assets/chapter-05/sprint-04-backend-core-tests.png)

_Core bounded contexts - Backend automated tests (Emissions Management, Carbon Footprint Calculation, Goals and Reduction Plans y Data Integration)_

#### 5.2.4.5. Execution Evidence for Sprint Review

Durante el Sprint 4 se integraron los siete Bounded Contexts de EcoTrack
mediante la comunicación entre Angular y los RESTful Web Services
implementados con Spring Boot.

Las pruebas funcionales locales fueron realizadas con datos ficticios.
Posteriormente se desplegaron los productos y se registraron evidencias
de ejecución en Azure App Service.

##### Identity & Access Management

El flujo incluye el registro de usuarios, inicio de sesión,
asignación inicial de una organización, consulta de usuarios
y cierre de sesión.

![ Account registration ](./assets/chapter-05/sprint-04-iam-sign-up.png)

_Account registration_

![ User authentication ](./assets/chapter-05/sprint-04-iam-sign-in.png)

_User authentication_

![ Users and permissions ](./assets/chapter-05/sprint-04-iam-users.png)

_Users and permissions_

![ Password recovery interface ](./assets/chapter-05/sprint-04-iam-forgot-password.png)

_Password recovery interface_

##### Organization Management

![ Organization registration ](./assets/chapter-05/sprint-04-organization-registration.png)

_Organization registration_

![ Organization overview ](./assets/chapter-05/sprint-04-organization-overview.png)

_Organization overview_

![ Site management ](./assets/chapter-05/sprint-04-organization-sites.png)

_Site management_

![ Business unit management ](./assets/chapter-05/sprint-04-organization-business-units.png)

_Business unit management_

![ Organization network ](./assets/chapter-05/sprint-04-organization-network.png)

_Organization network_

![ Organization activity history ](./assets/chapter-05/sprint-04-organization-activities.png)

_Organization activity history_

##### Core Bounded Contexts and Data Integration

Las siguientes capturas recorren el flujo principal de EcoTrack con una organización de prueba (Andina Foods S.A.C.) y datos ficticios, ejecutando la Web Application contra los RESTful Web Services propios en un entorno local. Los factores de emisión utilizados son ilustrativos.

**Emissions Management.** El analista registra tres datos de actividad del periodo 2026-10: electricidad de la red (Scope 2), un generador diésel y los camiones de reparto (Scope 1). Cada registro conserva la fuente, la sede, la cantidad, la unidad, el periodo y su origen.

![ Emissions Management - Activity data by scope ](./assets/chapter-05/sprint-04-emissions-activity-data.png)

_Emissions Management - Activity data by scope_

**Carbon Footprint Calculation (unhappy path).** Al solicitar el cálculo sin factor para Delivery trucks, el sistema rechaza el cálculo completo y lista el pendiente. Por la política todo o nada, no se guarda un resultado parcial.

![ Carbon Footprint Calculation - Rejected calculation ](./assets/chapter-05/sprint-04-carbon-calculation-rejected.png)

_Carbon Footprint Calculation - Rejected calculation_

**Carbon Footprint Calculation (happy path).** Con los tres factores asignados, el cálculo registra 8,614 kgCO₂e: 5,494 kgCO₂e en Scope 1 y 3,120 kgCO₂e en Scope 2. El resultado queda en el historial de cálculos.

![ Carbon Footprint Calculation - Results by scope and history ](./assets/chapter-05/sprint-04-carbon-calculation-results.png)

_Carbon Footprint Calculation - Results by scope and history_

**Goals and Reduction Plans.** La meta con línea base de 9,000 kgCO₂e y objetivo de 8,000 kgCO₂e muestra un avance de 38.6 %, calculado con la huella más reciente. El plan Fleet efficiency muestra 50 % porque una de sus dos iniciativas está completada.

![ Goals and Reduction Plans - Goal, plan and initiatives ](./assets/chapter-05/sprint-04-goals-plan-progress.png)

_Goals and Reduction Plans - Goal, plan and initiatives_

**Data Integration.** La vista previa del archivo CSV identifica dos filas válidas y una fila rechazada por cantidad negativa; solo se importan las filas válidas. El lote queda registrado en el historial con estado Partially completed (2 / 3).

![ Data Integration - CSV import preview ](./assets/chapter-05/sprint-04-data-integration-preview.png)

_Data Integration - CSV import preview_

![ Data Integration - Import history ](./assets/chapter-05/sprint-04-data-integration-history.png)

_Data Integration - Import history_

##### Azure Web Application Execution

![ Azure sign-in interface ](./assets/chapter-05/sprint-04-frontend-azure-login.png)

_Azure sign-in interface_

![ Azure account registration ](./assets/chapter-05/sprint-04-azure-sign-up.png)

_Azure account registration_

![ Azure organization registration ](./assets/chapter-05/sprint-04-azure-organization-registration.png)

_Azure organization registration_

![ Organization Management in Azure ](./assets/chapter-05/sprint-04-azure-organization.png)

_Organization Management in Azure_

![ Emissions Management in Azure ](./assets/chapter-05/sprint-04-azure-emissions.png)

_Emissions Management in Azure_

![ Carbon Footprint Calculation in Azure ](./assets/chapter-05/sprint-04-azure-carbon-footprint.png)

_Carbon Footprint Calculation in Azure_

![ Analytics dashboard in Azure ](./assets/chapter-05/sprint-04-azure-dashboard.png)

_Analytics dashboard in Azure_

![ Goals & Reduction Plans in Azure ](./assets/chapter-05/sprint-04-azure-goals.png)

_Goals & Reduction Plans in Azure_

![ Reports in Azure ](./assets/chapter-05/sprint-04-azure-reports.png)

_Reports in Azure_

![ Data Integration in Azure ](./assets/chapter-05/sprint-04-azure-data-integration.png)

_Data Integration in Azure_

![ Identity & Access Management in Azure ](./assets/chapter-05/sprint-04-azure-iam-users.png)

_Identity & Access Management in Azure_

##### Execution Scope and Limitations

- Se reportaron pruebas funcionales locales del flujo principal.
- Las capturas de Azure documentan las interfaces y el entorno desplegado.
- Los factores de emisión utilizados son ilustrativos.
- El envío real de correos de recuperación e invitación permanece pendiente.
- La persistencia de H2 tras reinicios requiere una comprobación adicional.

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

Los endpoints de Emissions Management, Carbon Footprint Calculation, Goals & Reduction Plans y Data Integration están documentados con OpenAPI mediante springdoc y pueden probarse desde Swagger UI (`/swagger-ui/index.html`). La especificación se publica en `/v3/api-docs`.

| Bounded Context              | HTTP Methods        | Endpoint                                                                                | Description                                                                          |
| ---------------------------- | ------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Emissions Management         | GET, POST           | `/api/v1/emission-sources`                                                              | Listar y registrar fuentes de emisión de la organización.                            |
| Emissions Management         | GET, PUT, DELETE    | `/api/v1/emission-sources/{id}`                                                         | Consultar, actualizar y eliminar una fuente de emisión.                              |
| Emissions Management         | GET, POST           | `/api/v1/activity-data`                                                                 | Listar (con filtros por alcance, periodo y sede) y registrar datos de actividad.     |
| Emissions Management         | GET, PUT, DELETE    | `/api/v1/activity-data/{id}`                                                            | Consultar, actualizar y eliminar un dato de actividad.                               |
| Carbon Footprint Calculation | GET                 | `/api/v1/emission-factors`                                                              | Consultar el catálogo de factores. Escritura restringida.                            |
| Carbon Footprint Calculation | GET                 | `/api/v1/emission-factors/{id}`                                                         | Consultar un factor. Modificación y eliminación restringidas.                        |
| Carbon Footprint Calculation | GET                 | `/api/v1/factor-assignments`                                                            | Consultar los factores asignados a los datos de actividad.                           |
| Carbon Footprint Calculation | PUT, DELETE         | `/api/v1/factor-assignments/{activityDataId}`                                           | Asignar o quitar el factor de un dato de actividad.                                  |
| Carbon Footprint Calculation | POST, GET           | `/api/v1/footprint-calculations`                                                        | Calcular la huella de un periodo (todo o nada) y listar los cálculos.                |
| Carbon Footprint Calculation | GET                 | `/api/v1/footprint-calculations/latest, /results, /history`                             | Consultar el último cálculo, los resultados por alcance y periodo, y el historial.   |
| Carbon Footprint Calculation | GET, DELETE         | `/api/v1/footprint-calculations/{id}`                                                   | Consultar o eliminar un cálculo.                                                     |
| Goals & Reduction Plans      | GET, POST           | `/api/v1/reduction-goals`                                                               | Listar y crear metas de reducción.                                                   |
| Goals & Reduction Plans      | GET, PUT, DELETE    | `/api/v1/reduction-goals/{goalId}`                                                      | Consultar, editar y eliminar una meta.                                               |
| Goals & Reduction Plans      | PATCH               | `/api/v1/reduction-goals/{goalId}/status`                                               | Cambiar el estado de una meta.                                                       |
| Goals & Reduction Plans      | POST, DELETE        | `/api/v1/reduction-goals/{goalId}/plans[/{planId}]`                                     | Crear y eliminar planes de reducción.                                                |
| Goals & Reduction Plans      | POST, PATCH, DELETE | `/api/v1/reduction-goals/{goalId}/plans/{planId}/initiatives[/{initiativeId}[/status]]` | Registrar, actualizar el estado y eliminar iniciativas.                              |
| Data Integration             | GET                 | `/api/v1/activity-imports/template`                                                     | Descargar la plantilla CSV.                                                          |
| Data Integration             | POST                | `/api/v1/activity-imports/preview`                                                      | Validar un archivo CSV sin importar (filas válidas y errores por fila).              |
| Data Integration             | POST, GET           | `/api/v1/activity-imports`                                                              | Importar las filas válidas y consultar el historial de importaciones.                |
| Data Integration             | GET, POST           | `/api/v1/api-keys`                                                                      | Listar y crear API keys (la clave se muestra una sola vez).                          |
| Data Integration             | DELETE              | `/api/v1/api-keys/{apiKeyId}`                                                           | Revocar una API key.                                                                 |
| Data Integration             | POST, GET           | `/api/v1/external/activity-data`                                                        | Enviar y consultar datos de actividad desde un sistema externo (header `X-API-Key`). |
| Data Integration             | GET                 | `/api/v1/external/footprint-results[/{period}]`                                         | Consultar resultados de huella desde un sistema externo (header `X-API-Key`).        |

##### Complementary REST API Documentation

| Bounded Context              | HTTP Methods     | Endpoint                                                         | Description                                      |
| ---------------------------- | ---------------- | ---------------------------------------------------------------- | ------------------------------------------------ |
| Organization Management      | GET, POST        | `/api/v1/organizations`                                          | Consulta y registro inicial de una organización. |
| Organization Management      | GET, PATCH       | `/api/v1/organizations/{organizationId}`                         | Consulta y actualización de la organización.     |
| Organization Management      | GET, POST        | `/api/v1/organizations/{organizationId}/sites`                   | Consulta y registro de sedes.                    |
| Organization Management      | GET, PUT         | `/api/v1/organizations/{organizationId}/sites/{siteId}`          | Consulta y actualización de sedes.               |
| Organization Management      | GET, POST        | `/api/v1/organizations/{organizationId}/business-units`          | Consulta y registro de unidades de negocio.      |
| Organization Management      | GET, PUT, DELETE | `/api/v1/organizations/{organizationId}/business-units/{unitId}` | Gestión de unidades de negocio.                  |
| Organization Management      | GET              | `/api/v1/organizations/{organizationId}/activities`              | Historial de actividades.                        |
| Analytics & Reports          | GET              | `/api/v1/analytics/dashboard`                                    | Indicadores del dashboard.                       |
| Analytics & Reports          | GET              | `/api/v1/analytics/summary`                                      | Resumen ambiental.                               |
| Analytics & Reports          | GET              | `/api/v1/analytics/comparison`                                   | Comparación entre periodos.                      |
| Analytics & Reports          | POST             | `/api/v1/analytics/reports/consolidated`                         | Generar reporte consolidado.                     |
| Analytics & Reports          | POST             | `/api/v1/analytics/reports/period`                               | Generar reporte por periodo.                     |
| Analytics & Reports          | GET              | `/api/v1/analytics/reports`                                      | Consultar historial de reportes.                 |
| Analytics & Reports          | GET              | `/api/v1/analytics/reports/{reportId}/download`                  | Descargar reporte CSV.                           |
| Identity & Access Management | POST             | `/api/v1/auth/sign-up`                                           | Registrar una cuenta.                            |
| Identity & Access Management | POST             | `/api/v1/auth/sign-in`                                           | Autenticar usuario.                              |
| Identity & Access Management | GET              | `/api/v1/auth/me`                                                | Consultar cuenta autenticada.                    |
| Identity & Access Management | POST             | `/api/v1/auth/sign-out`                                          | Revocar sesión.                                  |
| Identity & Access Management | POST             | `/api/v1/auth/forgot-password`                                   | Solicitar recuperación de contraseña.            |
| Identity & Access Management | POST             | `/api/v1/auth/reset-password`                                    | Restablecer contraseña con token.                |
| Identity & Access Management | GET              | `/api/v1/iam/users`                                              | Consultar integrantes.                           |
| Identity & Access Management | POST             | `/api/v1/iam/invitations`                                        | Invitar integrante.                              |
| Identity & Access Management | POST             | `/api/v1/iam/invitations/accept`                                 | Aceptar invitación.                              |
| Identity & Access Management | PATCH            | `/api/v1/iam/users/{userId}/role`                                | Modificar rol autorizado.                        |

Los endpoints protegidos requieren un token Bearer y los permisos
correspondientes a la organización del usuario. Los endpoints de
integración externa utilizan el encabezado X-API-Key.

Las operaciones documentadas en OpenAPI pueden estar restringidas
por las políticas de seguridad de la aplicación.

**Swagger UI:** https://ecotrack-backend-av2-a2cdbrbab9f0hfax.northcentralus-01.azurewebsites.net/swagger-ui/index.html

**OpenAPI specification:** https://ecotrack-backend-av2-a2cdbrbab9f0hfax.northcentralus-01.azurewebsites.net/v3/api-docs

El acceso al backend desplegado se encuentra restringido a direcciones
IP autorizadas.

![ Organization Management REST API documentation ](./assets/chapter-05/sprint-04-organization-swagger.png)

_Organization Management REST API documentation_

![ EcoTrack OpenAPI documentation deployed in Azure ](./assets/chapter-05/sprint-04-swagger-azure.png)

_EcoTrack OpenAPI documentation deployed in Azure_

##### Interaction with sample data

Las siguientes capturas muestran la interacción con la documentación OpenAPI de los bounded contexts core mediante Swagger UI, utilizando datos de muestra de la organización de prueba.

![ Emissions Management - POST /api/v1/emission-sources (201 Created) ](./assets/chapter-05/sprint-04-swagger-emission-source-created.png)

_Emissions Management - Registro de una fuente de emisión: `POST /api/v1/emission-sources` responde 201 Created con la fuente registrada._

![ Emissions Management - GET /api/v1/emission-sources with filters (200 OK) ](./assets/chapter-05/sprint-04-swagger-emission-sources-filtered.png)

_Emissions Management - Consulta de fuentes por organización: `GET /api/v1/emission-sources` responde 200 OK con la lista filtrada._

![ Emissions Management - POST /api/v1/activity-data (201 Created) ](./assets/chapter-05/sprint-04-swagger-activity-data-created.png)

_Emissions Management - Registro de un dato de actividad: `POST /api/v1/activity-data` responde 201 Created con cantidad, unidad, periodo y origen._

![ Carbon Footprint Calculation - POST /api/v1/emission-factors (201 Created) ](./assets/chapter-05/sprint-04-swagger-emission-factor-created.png)

_Carbon Footprint Calculation - Registro de un factor de emisión: `POST /api/v1/emission-factors` responde 201 Created con alcance, unidad, valor y fuente del factor._

##### Documentation commits

Repositorio: [Horizon-OpenSource/backend-web-services](https://github.com/Horizon-OpenSource/backend-web-services)

| Bounded Context | Commit Id | Commit Message |
| --- | --- | --- |
| Emissions Management | [6180d6d](https://github.com/Horizon-OpenSource/backend-web-services/commit/6180d6d) | docs(backend): document emissions management API and local setup |
| Carbon Footprint Calculation | [8636252](https://github.com/Horizon-OpenSource/backend-web-services/commit/8636252) | docs(backend): document carbon footprint calculation API |
| Goals and Reduction Plans | [115ae34](https://github.com/Horizon-OpenSource/backend-web-services/commit/115ae34) | feat(goals): expose reduction goals REST API documented with OpenAPI |
| Goals and Reduction Plans | [110c3fa](https://github.com/Horizon-OpenSource/backend-web-services/commit/110c3fa) | docs(backend): document goals and reduction plans API |
| Data Integration | [30294e7](https://github.com/Horizon-OpenSource/backend-web-services/commit/30294e7) | docs: document the data integration api |
| Analytics & Reports | [c78f20b](https://github.com/Horizon-OpenSource/backend-web-services/commit/c78f20b) | feat(analytics): expose analytics and reports endpoints documented with OpenAPI |
| Organization Management | [0d79cc2](https://github.com/Horizon-OpenSource/backend-web-services/commit/0d79cc2) | docs(organization): document AV2 implementation and API |

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 4 se desplegaron las versiones integradas de los
productos de EcoTrack, reutilizando los recursos existentes de Azure
App Service y GitHub Pages.

##### Deployment Configuration

| Product                  | Technology                | Hosting                       | Release                |
| ------------------------ | ------------------------- | ----------------------------- | ---------------------- |
| Landing Page             | HTML, CSS, JavaScript     | GitHub Pages                  | v4.0.0                 |
| Frontend Web Application | Angular, Angular Material | Azure App Service, Node.js 22 | v4.0.0                 |
| Backend Web Services     | Java 25, Spring Boot      | Azure App Service             | v4.0.0                 |
| Local Database           | MySQL                     | Local development             | Not applicable         |
| Azure Database           | H2 file database          | Azure App Service             | Academic demonstration |

##### Backend Web Services Deployment

1. Integración de las feature branches en develop.
2. Configuración de Java 25 y dependencia H2 en runtime.
3. Compilación mediante Maven Wrapper con clean package.
4. Generación del archivo platform-0.0.1-SNAPSHOT.jar.
5. Configuración de variables de entorno en Azure App Service.
6. Despliegue del JAR mediante Azure CLI.
7. Configuración de restricciones de acceso por IP.
8. Activación del perfil org-local para documentación Swagger.
9. Comprobación del estado RuntimeSuccessful.

![ Successful backend deployment in Azure ](./assets/chapter-05/sprint-04-backend-azure-deployment.png)

_Successful backend deployment in Azure_

##### Frontend Web Application Deployment

1. Integración de los siete Bounded Contexts en develop.
2. Configuración del endpoint del backend desplegado.
3. Compilación de Angular mediante npm run build.
4. Generación del ZIP con los archivos de dist/ecotrack/browser.
5. Normalización de las rutas del ZIP para Linux.
6. Desactivación de la compilación automática de Oryx.
7. Configuración de PM2 con soporte de rutas SPA.
8. Despliegue mediante Azure CLI.
9. Comprobación del estado RuntimeSuccessful.

![ Successful frontend deployment in Azure ](./assets/chapter-05/sprint-04-frontend-azure-deployment.png)

_Successful frontend deployment in Azure_

![ Angular application deployed in Azure ](./assets/chapter-05/sprint-04-frontend-azure-login.png)

_Angular application deployed in Azure_

##### Landing Page Deployment

El Landing Page se actualizó mediante una feature branch,
se integró en develop y se fusionó posteriormente en main
para su publicación mediante GitHub Pages.

##### Deployment URLs

| Product         | URL                                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------- |
| Landing Page    | https://horizon-opensource.github.io/landing-page/                                                      |
| Web Application | https://frontend-web-application-hsguchejhuepgybe.northcentralus-01.azurewebsites.net/sign-in                  |
| REST API        | https://ecotrack-backend-av2-a2cdbrbab9f0hfax.northcentralus-01.azurewebsites.net/api/v1                |
| Swagger UI      | https://ecotrack-backend-av2-a2cdbrbab9f0hfax.northcentralus-01.azurewebsites.net/swagger-ui/index.html |

La URL de la REST API es la ruta base de los endpoints: abrirla directamente en el navegador responde 401 (Unauthorized) porque los endpoints requieren autenticación. Para explorar y probar los endpoints se utiliza Swagger UI.

##### Demo Access

Para revisar la Web Application desplegada se habilitó una cuenta de prueba con datos ficticios. Esta cuenta se utiliza únicamente con fines de evaluación académica y no contiene información real de ninguna organización.

| Campo | Valor |
| --- | --- |
| Web Application | https://frontend-web-application-hsguchejhuepgybe.northcentralus-01.azurewebsites.net/sign-in |
| Correo | alex@gmail.com |
| Contraseña | 123456789012 |

##### Final Software Releases

| Repository               | Release                                                                                      |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| Landing Page             | [v4.0.0](https://github.com/Horizon-OpenSource/landing-page/releases/tag/v4.0.0)             |
| Backend Web Services     | [v4.0.0](https://github.com/Horizon-OpenSource/backend-web-services/releases/tag/v4.0.0)     |
| Frontend Web Application | [v4.0.0](https://github.com/Horizon-OpenSource/frontend-web-application/releases/tag/v4.0.0) |

Los releases históricos del frontend correspondientes a TB1 y AV2,
y del backend correspondiente a AV2, se publicaron retrospectivamente
utilizando commits de aquellas entregas.

##### Deployment Limitations

Azure utiliza H2 como alternativa temporal de demostración debido
a la ausencia de un servidor MySQL disponible en la suscripción.

El entorno requiere datos ficticios y acceso autorizado. La entrega
real de correos SMTP y la verificación de persistencia tras reinicios
permanecen pendientes.

#### 5.2.4.8. Team Collaboration Insights during Sprint

Durante el Sprint 4, Horizon reorganizó sus actividades entre sus
dos integrantes activos, manteniendo el historial de contribuciones
realizadas durante las entregas anteriores.

##### Contribution Summary

| GitHub User   | Main Contributions                                                                                                                                              |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| JavierTello20 | Organization Management, Analytics & Reports, Identity & Access Management, Landing Page, integración, seguridad, despliegue y coordinación del Project Report. |
| alexrodrigoll | Emissions Management, Carbon Footprint Calculation, Goals & Reduction Plans, Data Integration, arquitectura y diagramas del Project Report.                     |

##### Integration Evidence

| Repository               | Integration Evidence                                                                         |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| Backend Web Services     | [Integration PR #11](https://github.com/Horizon-OpenSource/backend-web-services/pull/11)     |
| Frontend Web Application | [Integration PR #15](https://github.com/Horizon-OpenSource/frontend-web-application/pull/15) |
| Landing Page             | [Update PR #12](https://github.com/Horizon-OpenSource/landing-page/pull/12)                  |
| Project Report           | [Chapter II PR #31](https://github.com/Horizon-OpenSource/report/pull/31)                    |
| Project Report           | [Chapter IV PR #33](https://github.com/Horizon-OpenSource/report/pull/33)                    |
| Project Report           | [Report integration commit](https://github.com/Horizon-OpenSource/report/commit/bc80c5b)     |

##### Repository Collaboration Insights

| Repository               | Contributors                                                                                       | Commit History                                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Landing Page             | [Contributors](https://github.com/Horizon-OpenSource/landing-page/graphs/contributors)             | [Commits](https://github.com/Horizon-OpenSource/landing-page/commits/develop)                  |
| Frontend Web Application | [Contributors](https://github.com/Horizon-OpenSource/frontend-web-application/graphs/contributors) | [Commits](https://github.com/Horizon-OpenSource/frontend-web-application/commits/develop)      |
| Backend Web Services     | [Contributors](https://github.com/Horizon-OpenSource/backend-web-services/graphs/contributors)     | [Commits](https://github.com/Horizon-OpenSource/backend-web-services/commits/develop)          |
| Project Report           | [Contributors](https://github.com/Horizon-OpenSource/report/graphs/contributors)                   | [Commits](https://github.com/Horizon-OpenSource/report/commits/feature/tb2-report-corrections) |

La integración se realizó mediante merges que preservan el
historial de ambos integrantes. Los Pull Requests redundantes fueron
cerrados una vez incorporados sus commits.

##### Evidence of Face-to-Face Team Collaboration

Como complemento de las evidencias de GitHub, se incorporan fotografías de una sesión presencial de trabajo del equipo Horizon en el laboratorio de cómputo. Las imágenes muestran a dos integrantes trabajando conjuntamente frente a una estación de trabajo. Estas fotografías se comparten como evidencia transversal del proyecto; no se ha verificado la fecha exacta de la sesión ni su correspondencia temporal con un sprint específico.

![Horizon - Sesión presencial de trabajo colaborativo 1](assets/chapter-05/sprint-04-team-collaboration-01.png)

_Figure: Horizon — Face-to-face team collaboration, evidence 1._

![Horizon - Sesión presencial de trabajo colaborativo 2](assets/chapter-05/sprint-04-team-collaboration-02.png)

_Figure: Horizon — Face-to-face team collaboration, evidence 2._

##### Sprint 4 Collaboration Graphs

**Landing Page Collaboration Insights**

![Landing Page](./assets/collaboration-insights/tb2-landing-contributors.png)

**Frontend Web Application Collaboration Insights**

![Frontend Web Application](./assets/collaboration-insights/tb2-frontend-contributors.png)

**Backend Web Services Collaboration Insights**

![Backend Web Services](./assets/collaboration-insights/tb2-backend-contributors.png)

**Project Report Collaboration Insights**

![Project Report](./assets/collaboration-insights/tb2-report-contributors.png)

---

#### 5.2.4.9. TB2 Corrections — Selección y cambio de plan

**Fecha de ejecución:** 01/12/2026. **Entorno:** local.

Se incorporó la selección del plan durante el registro y su consulta y modificación posterior desde Organization. La selección se asocia a la organización en el backend. El administrador puede modificar el plan sin crear una nueva organización; el cambio actualiza el atributo del plan y mantiene el identificador de la organización. Esta mejora se relaciona con US-04, US-06 y US-42.

| Plan | Precio mensual referencial |
| --- | ---: |
| Básico | S/ 199 |
| Pro | S/ 499 |
| Empresarial | Desde S/ 1,200 |

Los precios son referenciales: no se realizan cobros ni se aplican restricciones comerciales de funcionalidades, usuarios o sedes. El endpoint de modificación es `PATCH /api/v1/organizations/{organizationId}/plan`, con un cuerpo como `{"plan":"enterprise"}`. El flujo se implementó en las ramas `feature/organization-plan-selection` de ambos repositorios.

- Backend: [7d85754](https://github.com/Horizon-OpenSource/backend-web-services/commit/7d85754697221e205691328acfa233b2cf6091da).
- Frontend: [a52b326](https://github.com/Horizon-OpenSource/frontend-web-application/commit/a52b32685cf0739e822e0195cd0b7cfad681edf6).

##### Execution and Validation Evidence

| Escenario | Resultado observado | Estado |
| --- | --- | --- |
| Seleccionar Pro en el formulario de registro | El selector presenta Pro y su precio mensual | Verificado localmente |
| Consultar organización registrada | Prueba S.A.C. muestra Pro como plan actual | Verificado localmente |
| Registrar una sede antes de cambiar el plan | Se registra la sede prueba1 | Verificado localmente |
| Cambiar de Pro a Empresarial | Se muestra la confirmación y el nuevo plan | Verificado localmente |
| Cerrar sesión y volver a ingresar | La misma organización muestra Empresarial | Verificado localmente según la secuencia de capturas |
| Consultar la sede después del cambio | Comprobar que prueba1 permanece en el listado | Pendiente de captura posterior al cambio |
| Seleccionar el plan desde el Landing Page publicado | Comprobar la continuidad de la selección hasta Organization | Pendiente de prueba desplegada |
| Reiniciar el backend y volver a consultar el plan | Comprobar persistencia después de reinicio | Pendiente |
| Validar el nuevo endpoint y el flujo en Azure | Comprobar comunicación, autorización y persistencia | Pendiente |

Las capturas corresponden a la ejecución local. Se ocultaron datos identificativos de las pantallas para su publicación en el repositorio.

![Registro de cuenta con plan Pro](assets/chapter-05/tb2-plan-corrections/01-crear-cuenta.png)

_Registro de cuenta con plan Pro_

![Formulario de inicio de sesión](assets/chapter-05/tb2-plan-corrections/02-iniciar-cuenta.png)

_Formulario de inicio de sesión_

![Plan Pro asociado a Prueba S.A.C.](assets/chapter-05/tb2-plan-corrections/03-plan-pro.png)

_Plan Pro asociado a Prueba S.A.C._

![Registro de sede prueba1 antes del cambio](assets/chapter-05/tb2-plan-corrections/04-sede-creada.png)

_Registro de sede prueba1 antes del cambio_

![Cambio de plan y confirmación de actualización](assets/chapter-05/tb2-plan-corrections/05-cambio-empresarial.png)

_Cambio de plan y confirmación de actualización_

![Formulario de nuevo inicio de sesión](assets/chapter-05/tb2-plan-corrections/06-nuevo-inicio.png)

_Formulario de nuevo inicio de sesión_

![Plan Empresarial conservado en la misma organización](assets/chapter-05/tb2-plan-corrections/07-plan-conservado.png)

_Plan Empresarial conservado en la misma organización_

##### Software Quality Evidence

La ejecución local del backend reportó 114 pruebas, sin fallos, errores ni omisiones (`BUILD SUCCESS`). La compilación del frontend concluyó correctamente, con una advertencia de presupuesto del bundle inicial (1.04 MB frente a 1 MB). La compilación no constituye por sí sola una prueba funcional ni acredita el despliegue en Azure.

![Backend automated tests](assets/chapter-05/tb2-plan-corrections/08-backend-tests.png)

_Backend: resultado de Maven._

![Frontend build](assets/chapter-05/tb2-plan-corrections/09-frontend-build.png)

_Frontend: resultado de compilación Angular._

**Limitaciones:** aún no se ha verificado el flujo actualizado en Azure ni la conservación de todos los registros tras cambiar de plan. El incidente de comunicación CORS identificado durante la sustentación se aborda por separado.

---

## 5.3. Validation Interviews

Las entrevistas de validación contrastan, con personas de los segmentos objetivo de EcoTrack, la propuesta de valor y las funcionalidades implementadas en la Web Application, y permiten detectar problemas de usabilidad antes del siguiente Sprint. En este Sprint se registraron cuatro sesiones en video: tres con participantes reales (una del segmento de empresas exportadoras y dos del segmento de corporaciones y medianas empresas industriales) y una sesión reconstruida con apoyo de inteligencia artificial. La grabación original de la entrevista del segmento exportador a cargo de Harrison Payesa se dañó (el audio quedó corrupto) y no fue posible repetirla con la misma persona; el docente fue informado de esta situación. La sesión reconstruida se identifica como tal en el video y en este informe, y no se utiliza como evidencia en las evaluaciones heurísticas de la sección 5.3.3.

### 5.3.1. Diseño de Entrevistas

Las entrevistas de validación tienen como objetivo contrastar, con representantes de los segmentos objetivo, la propuesta de valor presentada en la Landing Page y las funcionalidades implementadas en la Web Application de EcoTrack, y comprobar si respaldan los supuestos e hipótesis planteados en el proceso Lean UX (sección 1.2.2.3).

**Modalidad.** Sesiones moderadas a distancia, en formato de videollamada, de entre cuatro y ocho minutos. Se aplicaron dos dinámicas: una prueba con tareas, en la que el participante comparte su pantalla, ejecuta tareas definidas y piensa en voz alta (segmento 1), y un recorrido guiado, en el que el entrevistador comparte su pantalla, recorre el módulo y formula una pregunta después de cada pantalla (segmento 2). Todas las sesiones se registraron en video para su análisis académico.

**Producto presentado.** En las sesiones con participantes reales se utilizó la Web Application con datos de demostración. No se recorrió el Landing Page en estas sesiones; su validación con usuarios queda para las siguientes entrevistas.

**Elementos y user flows por segmento.**

| Segmento                                                   | Módulo de la Web Application | User flows y User Stories validadas                                                                                                                                                                                                                             | Dinámica               |
| ---------------------------------------------------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| Segmento 1: Empresas exportadoras                          | Carbon Footprint             | Calcular la huella de carbono de un periodo y seleccionar el factor de emisión de cada dato (US-34, US-46), consultar los resultados por alcance (US-35, US-36) y consultar el historial de cálculos (US-37)                                                    | Prueba con tres tareas |
| Segmento 2: Corporaciones y medianas empresas industriales | Emissions                    | Consultar los registros de emisión (US-13), registrar una fuente y su dato de actividad (US-11, US-45), clasificarla por alcance (US-12), buscar y filtrar registros (US-18, US-19), y consultar, editar y eliminar un registro con confirmación (US-14, US-15) | Recorrido guiado       |

**Participantes.** Se registraron cuatro sesiones, dos por segmento. En el segmento 1, con dos participantes (V01 y V02); en el segmento 2, con dos participantes (V03 y V04).

**Guion del segmento 1 · prueba con tareas (V01).** El participante realiza tres tareas con los datos de demostración del periodo 2026-08 y responde cinco preguntas finales.

| N.° | Momento  | Tarea o pregunta                                                                                    | Qué se busca validar                                                                  |
| --- | -------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 1   | Contexto | ¿Cuál es su nombre, cargo, empresa y a qué se dedica? ¿Cómo registran hoy la información ambiental? | Perfil del participante y situación actual.                                           |
| 2   | Tarea 1  | Calcular la huella de carbono de un periodo con los datos de ejemplo.                               | Claridad del cálculo, de los estados y del aviso de datos incompletos (US-34, US-46). |
| 3   | Tarea 2  | Decir cuál de los tres alcances emite más y cuánto.                                                 | Lectura de los resultados por alcance (US-35).                                        |
| 4   | Tarea 3  | Encontrar el cálculo de otro periodo en el historial.                                               | Facilidad para encontrar el historial (US-37).                                        |
| 5   | Cierre   | Del 1 al 5, ¿qué tan fácil fue usarla y por qué? ¿Entendió los resultados y las unidades?           | Facilidad percibida y comprensión de los resultados.                                  |
| 6   | Cierre   | ¿Qué función le pareció más útil? ¿Qué le faltó para su trabajo diario?                             | Valor percibido y funcionalidades faltantes.                                          |
| 7   | Cierre   | ¿Lo usaría su empresa? ¿Qué le preocuparía antes de adoptarlo?                                      | Barreras de adopción.                                                                 |

**Guion ampliado del segmento 1 (V02).** La sesión V02 se realizó con un guion de doce preguntas que recorre la Landing Page, el registro de la organización y sus sedes, el registro de emisiones, el cálculo de la huella, el dashboard, las metas y los reportes. Las preguntas parten del diseño de entrevistas de la sección 2.2.1 y de las hipótesis de la sección 1.2.2.3.

| N.° | Momento                          | Pregunta                                                                                               | Qué se busca validar                                                       |
| --- | -------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| 1   | Contexto                         | ¿Podría contarme cuál es su rol en la empresa y cómo gestionan hoy su información ambiental?           | Perfil y situación actual (2.2.1, P1 y P5).                                |
| 2   | Landing Page                     | Después de recorrer la página, ¿qué entiende que hace EcoTrack y para qué tipo de empresa cree que es? | Comprensión de la propuesta de valor.                                      |
| 3   | Landing Page                     | Los planes Basic, Pro y Enterprise, con precios mensuales en soles, ¿le parecen claros y razonables?   | Claridad y aceptación de los planes de suscripción.                        |
| 4   | Registro de organización y sedes | ¿Qué tan claro le resulta este registro y qué dato le faltó?                                           | Claridad del registro inicial.                                             |
| 5   | Registro de emisiones            | Comparado con hacerlo en Excel, ¿cuánto tiempo cree que ahorraría?                                     | Hipótesis 1 (reducción del 30 % del tiempo para organizar la información). |
| 6   | Registro de emisiones            | En su caso, ¿le sería útil importar datos desde Excel o subir evidencias desde el celular?             | Necesidad de importación y carga de evidencias (2.2.1, P13).               |
| 7   | Huella de carbono                | ¿Confiaría en este resultado y qué necesitaría ver para confiar en él?                                 | Hipótesis 2 y confianza en el cálculo.                                     |
| 8   | Dashboard                        | ¿Qué entiende de esta pantalla, qué indicador le falta y lo revisaría cada mes?                        | Hipótesis 3 e indicadores esperados (2.2.1, P12).                          |
| 9   | Metas                            | ¿Las definiría en la plataforma y consultaría su avance?                                               | Hipótesis 4 (seguimiento de metas).                                        |
| 10  | Reportes                         | ¿Le serviría para sus clientes o auditorías y qué otro formato necesitaría?                            | Hipótesis 5 y uso ante clientes (2.2.1, P3).                               |
| 11  | Cierre                           | ¿Qué cambiaría o qué le falta para usarlo a diario y qué le preocuparía antes de adoptarlo?            | Barreras de adopción (2.2.1, P14).                                         |
| 12  | Cierre                           | Del uno al cinco, ¿qué tan probable es que lo use y lo recomiende?                                     | Intención de uso y recomendación.                                          |

**Guion del segmento 2 · recorrido guiado del módulo Emissions (V03 y V04).**

| N.° | Momento                        | Pregunta                                                                                                                                                 | Qué se busca validar                                  |
| --- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| 1   | Contexto                       | ¿Cuál es su nombre, cargo y a qué se dedica su empresa?                                                                                                  | Perfil del participante.                              |
| 2   | Listado de registros           | Al ver esta pantalla por primera vez, ¿qué entiende, qué puede hacer aquí y la información le parece clara?                                              | Comprensión del listado de emisiones (US-13).         |
| 3   | Formulario de registro         | ¿Los datos que solicita el formulario le parecen claros y adecuados para registrar una actividad de su empresa? ¿Agregaría, cambiaría o eliminaría algo? | Claridad del formulario (US-11, US-45).               |
| 4   | Alcances                       | ¿Le resulta fácil entender qué alcance debería seleccionar y qué información le ayudaría a elegir?                                                       | Comprensión de la clasificación por alcance (US-12).  |
| 5   | Búsqueda y filtros             | ¿Considera que la búsqueda y los filtros le ayudarían a encontrar la información que necesita? ¿Qué otro filtro le sería útil?                           | Utilidad de la búsqueda y los filtros (US-18, US-19). |
| 6   | Detalle, edición y eliminación | ¿Qué opina de estas opciones? ¿Hay algo que le genere dudas o temor de modificar un registro?                                                            | Confianza al editar y eliminar (US-14, US-15).        |
| 7   | Cierre                         | En general, ¿qué fue lo más fácil de entender y qué mejoraría de esta parte?                                                                             | Facilidad percibida y mejoras.                        |

### 5.3.2. Registro de Entrevistas

Las cuatro sesiones se registraron en video y se unieron, en el orden V01 a V04, en un único video publicado en Microsoft Stream con el nombre [upc-pre-202620-1asi0729-7753-horizon-validation-sprint-3](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQBnPSCa-GyvTr-rPfRs7j5FAW__vvhbRfVhO0OyoJOEsjg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=0qvmN2), con una duración total de 21 minutos con 9 segundos. Cada entrevista inicia con un rótulo con el nombre del entrevistado, el segmento objetivo, el entrevistador y la fecha de la entrevista. El _timing_ (hh:mm:ss) indica en qué parte del video unido se encuentra cada entrevista, y la duración indicada se calcula como fin menos inicio. La entrevista V01, de casi nueve minutos, se editó para dejarla en unos cinco minutos, conservando la presentación, las tres tareas y las preguntas finales. Los datos que no figuran en las grabaciones ni en los registros del equipo se dejan en blanco para completarlos con los datos de cada participante.

- **Segmento 1: Empresas exportadoras**
  - **Entrevista V01**
    - **Nombres:** Edson
    - **Apellidos:** Tello
    - **Edad:** 25 años
    - **Distrito:**
    - **Ocupación / cargo:** Asistente de producción
    - **Empresa / sector:** Empresa agroindustrial peruana que procesa y empaca alimentos
    - **Entrevistador:** Alex Lacuta (Horizon)
    - **Fecha de la entrevista:** 12/11/2026
    - **Screenshot:**

      ![Entrevista V01](assets/chapter-05/interviews/validacion-v01.jpg)

    - **Video URL:** [Video unido de entrevistas de validación (V01 a V04)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQBnPSCa-GyvTr-rPfRs7j5FAW__vvhbRfVhO0OyoJOEsjg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=0qvmN2)
    - **Timing:** 00:00:00 - 00:05:11
    - **Duración del intervalo indicado:** 5 minutos con 11 segundos
    - **Tareas realizadas:** (1) Calcular la huella de carbono del periodo 2026-08 con los datos de ejemplo. (2) Indicar cuál de los tres alcances emite más y cuánto. (3) Encontrar el cálculo de otro periodo en el historial.
    - **Resumen:** Edson lleva dos años en una empresa agroindustrial peruana que procesa y empaca alimentos y, desde hace poco, apoya el registro del consumo de energía y combustible. Hoy registra los datos en Excel por área y los entrega cada mes a administración, sin calcular la huella de carbono de forma centralizada. Compartió su pantalla y, pensando en voz alta, calculó la huella del periodo 2026-08: el sistema le avisó que faltaba seleccionar el factor de emisión de una fila, lo seleccionó sin ayuda y obtuvo 8,215.5 kgCO₂e. Identificó que el Alcance 2 es el que más emite (3,125 kgCO₂e), seguido por el Alcance 3 (2,812.5) y el Alcance 1 (2,278), y encontró en el historial el cálculo de otro periodo (2026-09, 5,850 kgCO₂e) para compararlo con agosto. Calificó con 3 sobre 5 la facilidad de uso porque el cálculo se entiende, pero el historial no fue directo de encontrar y le tomó más tiempo del necesario. Entendió que los resultados se separan por alcance y están en kilogramos de dióxido de carbono equivalente, pero no le quedó claro qué factor de emisión se usa por defecto ni si el periodo es mensual o anual. Consideró más útil el desglose por alcance y el historial, porque permitirían comparar meses y ver qué área consume más. Le faltó importar datos desde Excel, exportar el reporte (también en formatos como Word o PowerPoint), un botón «Calcular huella» más visible y factores de emisión adaptados al Perú. Usaría la herramienta, y le preocupa que los datos sean exactos, que no se duplique el trabajo que hace en Excel y que sea fácil de usar para el personal de planta.

  - **Entrevista V02**
    - **Nombres:** Carlos
    - **Apellidos:** Mendoza
    - **Edad:** 34
    - **Distrito:** Surquillo
    - **Ocupación / cargo:** Jefe de Calidad y Sostenibilidad
    - **Empresa / sector:**
    - **Entrevistador:** Harrison Payesa (Horizon)
    - **Fecha de la entrevista:**
    - **Screenshot:**

      ![Entrevista V02](assets/chapter-05/interviews/validacion-v02.jpg)

    - **Video URL:** [Video unido de entrevistas de validación (V01 a V04)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQBnPSCa-GyvTr-rPfRs7j5FAW__vvhbRfVhO0OyoJOEsjg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=0qvmN2)
    - **Timing:** 00:05:11 - 00:11:23
    - **Duración del intervalo indicado:** 6 minutos con 12 segundos
    - **Tareas realizadas:** Recorrido del guion ampliado de la sección 5.3.1: Landing Page, registro de la organización y sus sedes, registro de emisiones, cálculo de huella, dashboard, metas y reportes.
    - **Resumen:** Sesión reconstruida por daño en el archivo oroginal. Carlos es jefe de calidad y sostenibilidad de una agroexportadora de café y cacao orgánicos. Hoy reúne el consumo de energía, combustible y agua en hojas de Excel y guarda las fotos de los registros en una carpeta compartida. Tras recorrer el landing, entendió que EcoTrack sirve para medir y controlar las emisiones de una empresa en un solo lugar y que está pensado para empresas exportadoras; consideró que el plan Pro sería el apropiado y que su precio es razonable frente a contratar una consultora cada vez que un cliente solicita un informe. El registro de la organización y sus sedes le resultó claro y rápido, aunque echó de menos indicar las certificaciones de cada sede. Estimó que registrar los datos desde el inicio le ahorraría alrededor de un tercio del tiempo que hoy dedica al cierre mensual, que le toma casi dos días, y valoró poder importar desde Excel y subir fotos desde el celular. Sobre el cálculo de la huella, valoró poder elegir el factor de emisión y señaló que confiaría más si se indica de dónde provienen, porque se lo pedirían en una auditoría. Comprendió el dashboard, pidió ver también el consumo de energía por sede y dijo que lo revisaría cada mes antes de preparar el reporte; definiría metas, por ejemplo reducir el combustible del transporte, y las revisaría con su gerente cada trimestre. El CSV le sirve para armar el informe, pero a los clientes europeos les envían PDF, por lo que necesitaría ese formato con el logo de la empresa y gráficos. Como mejoras mencionó la carga de evidencias y el uso de la plataforma por varias personas con distintos permisos, y como preocupación el trabajo de migrar la información que ya tiene en Excel. Calificó con 4 sobre 5 la probabilidad de usar y recomendar la plataforma, condicionada a que incorporen el PDF y la carga desde el celular.

- **Segmento 2: Corporaciones y medianas empresas industriales**
  - **Entrevista V03**
    - **Nombres:** María
    - **Apellidos:**
    - **Edad:**
    - **Distrito:**
    - **Ocupación / cargo:** Supervisora de operaciones
    - **Empresa / sector:** Empresa industrial
    - **Entrevistador:** Aaron Espinoza (Horizon)
    - **Fecha de la entrevista:** 13/11/2026
    - **Screenshot:**

      ![Entrevista V03](assets/chapter-05/interviews/validacion-v03.jpg)

    - **Video URL:** [Video unido de entrevistas de validación (V01 a V04)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQBnPSCa-GyvTr-rPfRs7j5FAW__vvhbRfVhO0OyoJOEsjg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=0qvmN2)
    - **Timing:** 00:11:23 - 00:15:39
    - **Duración del intervalo indicado:** 4 minutos con 16 segundos
    - **Tareas realizadas:** Recorrido guiado del módulo Emissions: revisar el listado de emisiones, el formulario de registro, la clasificación por alcance, la búsqueda y los filtros, y las opciones de detalle, edición y eliminación.
    - **Resumen:** María es supervisora de operaciones en una empresa industrial. Al ver el listado de emisiones entendió que puede revisar las fuentes de emisión y la información de cada una, aunque no tenía claro qué significan los diferentes scopes. Consideró que la mayoría de los campos del formulario se entiende, aunque le gustaría que hubiera un ejemplo de cómo llenarlo. Sobre la clasificación por alcance, la explicación del entrevistador le ayudó a entenderla mejor, pero le ayudaría más que la aplicación tuviera ejemplos para cada alcance. Valoró la búsqueda y los filtros, sobre todo cuando hay muchos registros, y pidió poder filtrar también por instalación. Le pareció bien que se pida confirmación antes de eliminar un registro y pidió saber quién hizo el último cambio y cuándo lo realizó. En general, la tabla y los filtros le parecieron fáciles de entender; mejoraría las explicaciones de los alcances y agregaría ejemplos en el formulario.

  - **Entrevista V04**
    - **Nombres:** Carlos
    - **Apellidos:**
    - **Edad:**
    - **Distrito:**
    - **Ocupación / cargo:** Supervisor de operaciones
    - **Empresa / sector:** Empresa industrial
    - **Entrevistador:** Aaron Espinoza (Horizon)
    - **Fecha de la entrevista:** 13/11/2026
    - **Screenshot:**

      ![Entrevista V04](assets/chapter-05/interviews/validacion-v04.jpg)

    - **Video URL:** [Video unido de entrevistas de validación (V01 a V04)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQBnPSCa-GyvTr-rPfRs7j5FAW__vvhbRfVhO0OyoJOEsjg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=0qvmN2)
    - **Timing:** 00:15:39 - 00:21:09
    - **Duración del intervalo indicado:** 5 minutos con 30 segundos
    - **Tareas realizadas:** Recorrido guiado del módulo Emissions: revisar el listado de emisiones, el formulario de registro, la clasificación por alcance, la búsqueda y los filtros, y las opciones de detalle, edición y eliminación.
    - **Resumen:** Carlos es supervisor de operaciones en una empresa industrial. Entendió que en el listado puede revisar las fuentes de emisión y la información de cada una; la tabla le pareció bien ordenada visualmente, aunque no tenía claro qué significan los diferentes scopes. Indicó que la mayoría de los campos del formulario se entiende bastante bien, y pidió un ejemplo de cómo llenarlo con más exactitud. Con la explicación del entrevistador comprendió mucho mejor los alcances, aunque también ayudaría que la aplicación tuviera ejemplos para cada alcance. Estuvo de acuerdo en que la búsqueda y los filtros ayudan, sobre todo si hay muchos registros, y pidió poder filtrar por instalaciones. Sobre la confirmación antes de eliminar dijo que le parece excelente, por si alguien comete un error mientras trabaja, y pidió saber quién hizo el último cambio y cuándo, como un registro de auditoría. Concluyó que las tablas y los filtros le parecieron fáciles de entender, tanto visual como funcionalmente, y que mejoraría las explicaciones de los alcances y agregaría ejemplos para los formularios.

### 5.3.3. Evaluaciones según heurísticas

Las evaluaciones siguen el formato del Anexo D (Usability, Inclusive Design e Information Architecture). Se presentan dos evaluaciones: la del módulo Carbon Footprint (segmento 1, sesiones V01 y V02) y la del módulo Emissions (segmento 2, sesiones V03 y V04).

**Escala de severidad**

| Nivel | Descripción                                                                                                                                                                          |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1     | Problema superficial: puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo.         |
| 2     | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja de cara al siguiente release. |
| 3     | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlo. Es importante que sea corregido y se le debe asignar una prioridad alta.                          |
| 4     | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento.                    |

#### Evaluación 1 · Carbon Footprint (segmento 1)

| Campo        | Valor                                              |
| ------------ | -------------------------------------------------- |
| Carrera      | Ingeniería de Software                             |
| Curso        | Desarrollo de Aplicaciones Open Source             |
| Sección      | 1ASI0729 · NRC 7753                                |
| Profesores   | Todos                                              |
| Auditor      | Horizon                                            |
| Cliente      | Edson Tello (sesión V01)                           |
| App evaluada | EcoTrack Web Application · módulo Carbon Footprint |

**Tareas evaluadas:** (1) Calcular la huella de carbono de un periodo con datos de ejemplo. (2) Identificar el alcance que más emite. (3) Encontrar el cálculo de otro periodo en el historial.

**Tareas no evaluadas:** Registro de emisiones, dashboard, metas, generación y descarga de reportes, y Landing Page.

**Tabla resumen**

| #   | Problema                                                                                   | Severidad | Heurística / principio violada(o)                                                        |
| --- | ------------------------------------------------------------------------------------------ | --------- | ---------------------------------------------------------------------------------------- |
| 1   | El historial de cálculos está al final de la página y costó encontrarlo                    | 2         | Usability: Reconocimiento antes que recuerdo · Information Architecture: Is it findable? |
| 2   | No se explica qué factor de emisión se usa por defecto ni si el periodo es mensual o anual | 2         | Usability: Ayuda y documentación                                                         |
| 3   | El botón «Calcular huella» no resalta lo suficiente                                        | 1         | Information Architecture: Is it findable?                                                |
| 4   | No hay importación de datos desde Excel ni acceso al reporte desde la vista de cálculo     | 3         | Usability: Flexibilidad y eficiencia de uso                                              |

**Descripción de problemas**

**PROBLEMA #1:** El historial de cálculos está al final de la página y costó encontrarlo

Severidad: 2
Heurística violada: Usability: Reconocimiento antes que recuerdo · Information Architecture: Is it findable?

Problema: Para encontrar el cálculo de otro periodo, Edson tuvo que desplazarse hasta el final de la página, después del bloque de resultados, y no lo ubicó de inmediato. Calificó con 3 sobre 5 la facilidad de uso por este motivo y señaló que es información que debería tenerse a mano.

![Problema 1 · historial de cálculos](assets/chapter-05/heuristics/h1-historial.jpg)

Recomendación: Colocar el historial junto a los resultados o en una pestaña propia, y agregar un enlace «Ver historial» cerca del botón de cálculo.

**PROBLEMA #2:** No se explica qué factor de emisión se usa por defecto ni si el periodo es mensual o anual

Severidad: 2
Heurística violada: Usability: Ayuda y documentación

Problema: Edson entendió que los resultados se separan por alcance y están en kgCO₂e, pero no le quedó claro qué factor de emisión se aplica por defecto ni si el periodo seleccionado es mensual o anual.

![Problema 2 · periodo y factor de emisión](assets/chapter-05/heuristics/h1-periodo-factor.jpg)

Recomendación: Indicar bajo el selector que el periodo es mensual (formato AAAA-MM) y mostrar, junto a cada factor, su fuente y una etiqueta de «sugerido» en el factor por defecto.

**PROBLEMA #3:** El botón «Calcular huella» no resalta lo suficiente

Severidad: 1
Heurística violada: Information Architecture: Is it findable?

Problema: Edson sugirió que el botón principal sea más visible. Lo encontró y lo usó sin ayuda (ver la captura del problema 2), por lo que el impacto es bajo.

Recomendación: Aumentar el contraste o el tamaño del botón, o dejarlo fijo al desplazarse por la tabla de datos de actividad.

**PROBLEMA #4:** No hay importación de datos desde Excel ni acceso al reporte desde la vista de cálculo

Severidad: 3
Heurística violada: Usability: Flexibilidad y eficiencia de uso

Problema: Edson y Carlos hoy registran sus datos en Excel y echó en falta importarlos desde allí y exportar el reporte, incluso en formatos como Word o PowerPoint. La generación de reportes existe en el módulo Reportes (formato CSV), pero no hay acceso a ella desde la vista de cálculo, y la importación de datos no está implementada en esta versión.

Recomendación: Agregar una acción «Generar reporte» desde los resultados del cálculo y planificar la importación desde Excel o CSV para el siguiente Sprint.

**Aspectos que cumplen:** Visibilidad del estado del sistema (la columna Estado y el mensaje con la huella calculada) y prevención y recuperación de errores (el aviso «No se pudo completar el cálculo» indicó la fila con el factor faltante y Edson lo corrigió sin ayuda).

#### Evaluación 2 · Emissions (segmento 2)

| Campo        | Valor                                       |
| ------------ | ------------------------------------------- |
| Carrera      | Ingeniería de Software                      |
| Curso        | Desarrollo de Aplicaciones Open Source      |
| Sección      | 1ASI0729 · NRC 7753                         |
| Profesores   | Todos                                       |
| Auditor      | Horizon                                     |
| Clientes     | María (sesión V03) y Carlos (sesión V04)    |
| App evaluada | EcoTrack Web Application · módulo Emissions |

**Tareas evaluadas:** (1) Revisar el listado de emisiones. (2) Revisar el formulario de registro de una fuente y su dato de actividad. (3) Entender la clasificación por alcance. (4) Buscar y filtrar registros. (5) Consultar el detalle y entender la edición y la eliminación con confirmación.

**Tareas no evaluadas:** Cálculo de huella, dashboard, metas, generación y descarga de reportes, y Landing Page.

**Tabla resumen**

| #   | Problema                                                                | Severidad | Heurística / principio violada(o)                                          |
| --- | ----------------------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| 1   | Los alcances (Scope 1, 2 y 3) no se explican en la pantalla             | 3         | Usability: Ayuda y documentación · Information Architecture: Is it usable? |
| 2   | El formulario no ofrece ejemplos de cómo llenarlo                       | 2         | Usability: Ayuda y documentación                                           |
| 3   | No se puede filtrar por instalación                                     | 2         | Usability: Flexibilidad y eficiencia de uso                                |
| 4   | No se muestra quién hizo el último cambio ni cuándo                     | 2         | Usability: Visibilidad del estado del sistema                              |
| 5   | La interfaz se muestra en inglés por defecto y el idioma no se conserva | 2         | Usability: Consistencia y estándares · Inclusive Design: Ofrece opciones   |

**Descripción de problemas**

**PROBLEMA #1:** Los alcances (Scope 1, 2 y 3) no se explican en la pantalla

Severidad: 3
Heurística violada: Usability: Ayuda y documentación · Information Architecture: Is it usable?

Problema: María y Carlos indicaron que no tenían claro qué significan los diferentes scopes. En ambas sesiones fue necesaria la explicación del entrevistador para entenderlos, y ambos señalaron que les ayudaría que la aplicación tuviera ejemplos para cada alcance.

![Problema 1 · listado con los alcances](assets/chapter-05/heuristics/h2-listado-alcances.jpg)

Recomendación: Agregar una descripción breve con ejemplos en la etiqueta de cada alcance (por ejemplo, un texto de ayuda con combustibles propios para el Alcance 1 y electricidad adquirida para el Alcance 2) y en el selector del formulario.

**PROBLEMA #2:** El formulario no ofrece ejemplos de cómo llenarlo

Severidad: 2
Heurística violada: Usability: Ayuda y documentación

Problema: Ambos participantes consideraron que la mayoría de los campos se entiende, pero pidieron un ejemplo de cómo completar el formulario de registro.

![Problema 2 · formulario de registro](assets/chapter-05/heuristics/h2-formulario.jpg)

Recomendación: Incluir textos de ejemplo en los campos (por ejemplo, «Caldera de gas natural» en Fuente de emisión y «kWh, L, km» en Unidad) y un enlace de ayuda en el diálogo.

**PROBLEMA #3:** No se puede filtrar por instalación

Severidad: 2
Heurística violada: Usability: Flexibilidad y eficiencia de uso

Problema: María y Carlos valoraron la búsqueda y los filtros por alcance, periodo y origen, y los dos pidieron poder filtrar también por instalación (sede), sobre todo cuando hay muchos registros (ver la captura del problema 1).

Recomendación: Agregar el filtro «Instalación» junto a los filtros de alcance, periodo y origen.

**PROBLEMA #4:** No se muestra quién hizo el último cambio ni cuándo

Severidad: 2
Heurística violada: Usability: Visibilidad del estado del sistema

Problema: Ambos participantes pidieron saber quién hizo el último cambio de un registro y cuándo se realizó; Carlos lo describió como una pequeña auditoría o registro de auditoría. Hoy el detalle del registro no muestra esa información.

Recomendación: Mostrar en el detalle del registro el usuario y la fecha de la última modificación, y evaluar un historial de cambios por registro.

**PROBLEMA #5:** La interfaz se muestra en inglés por defecto y el idioma no se conserva

Severidad: 2
Heurística violada: Usability: Consistencia y estándares · Inclusive Design: Ofrece opciones

Problema: Observado por el equipo durante las sesiones: las pantallas se mostraron en inglés (Emission records, Add emission, Scope) a participantes hispanohablantes, y el idioma elegido en el selector EN / ES no se conserva al recargar la página.

Recomendación: Usar el idioma del navegador como valor por defecto y guardar la elección del usuario.

**Aspectos que cumplen:** Prevención de errores (Carlos calificó de «excelente» la confirmación antes de eliminar, y María la consideró buena) y facilidad de lectura de la tabla y de los filtros (ambos los calificaron de fáciles de entender; Carlos destacó que están bien «tanto visual como funcionalmente»).

---

#### Seguimiento de hallazgos de validación — TB2

Las cuatro entrevistas V01–V04 y las evaluaciones heurísticas anteriores constituyen la línea base de validación registrada durante el Sprint 3. En el Sprint 4 se amplió el alcance funcional de EcoTrack; por ello, se distingue entre la implementación disponible y la comprobación de su efecto con usuarios. No se presentan como realizadas nuevas sesiones de validación sin sus registros correspondientes.

| Hallazgo de la evaluación anterior                                                                | Respuesta o seguimiento en TB2                                                                                                                                                             | Estado de validación                                               |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Dificultad para encontrar el historial de cálculos y comprender el periodo o el factor de emisión | Se incorporaron consultas de resultados e historial en Carbon Footprint Calculation. Se recomienda verificar nuevamente la ubicación, el formato mensual y la explicación de los factores. | Requiere nueva sesión de usabilidad.                               |
| Necesidad de importar información y generar reportes                                              | Data Integration incorpora importación CSV, vista previa y validación por fila. Analytics & Reports incorpora reportes y descarga mediante el backend.                                     | Implementación documentada; aceptación por usuarios por comprobar. |
| Dificultad para interpretar los alcances y completar formularios de emisiones                     | Se mantienen las operaciones de registro, clasificación y filtrado de Emissions Management. Se recomienda incorporar ejemplos contextualizados y comprobar su comprensión.                 | Requiere validación específica.                                    |
| Solicitud de filtro por sede y datos de auditoría                                                 | Se mantiene como oportunidad de mejora; la existencia de filtros técnicos no demuestra por sí sola que la interfaz satisfaga este hallazgo.                                                | Pendiente de comprobar.                                            |
| Preferencia de idioma y consistencia de las interfaces                                            | El frontend incluye recursos de internacionalización y se realizaron correcciones de interfaz.                                                                                             | Requiere comprobar la persistencia del idioma y accesibilidad.     |

Los resultados disponibles permiten identificar oportunidades de mejora y sustentar la evolución funcional del producto, pero no permiten afirmar que todas las recomendaciones se resolvieron ni que se alcanzaron las métricas de Lean UX. Para cerrar la validación se requieren sesiones adicionales con representantes de ambos segmentos, sus grabaciones, resultados y evidencias de las correcciones aplicadas.

---

## 5.4. Video About-the-Product

El equipo Horizon elaboró el video About-the-Product con el propósito de presentar EcoTrack, una plataforma web orientada a facilitar la gestión de emisiones y el cálculo de la huella de carbono en las organizaciones.

El video presenta las principales características y beneficios del producto, incluyendo la gestión de información ambiental, el cálculo de emisiones, la visualización de resultados y el seguimiento de objetivos de reducción.

Asimismo, se muestran las interfaces de EcoTrack para dar a conocer su funcionamiento y propuesta de valor a los segmentos objetivo.

**Video About-the-Product:**

- **Microsoft Stream:** [Ver video en Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202221024_upc_edu_pe/IQBNQ0ReOzCUQ6fVcRckNCpiAZuD37qzTzPNyMf5mEDdGns?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=JcbKrf)
- **YouTube:** https://www.youtube.com/watch?v=3iLadLkXpX8
- **Duración:** [Completar duración exacta]

**Figure: EcoTrack — About-the-Product Video**

![About the Product](assets/chapter-05/about-the-product.png)

---

# Conclusiones

## Conclusiones y recomendaciones

### AV1

Durante el AV1, el equipo Horizon logró establecer una base sólida para el desarrollo de EcoTrack a partir del análisis de la problemática, la identificación de los segmentos objetivo y la definición de una propuesta de solución orientada a mejorar la gestión de información ambiental de las organizaciones.

El proceso de Lean UX permitió identificar como principales dificultades la dispersión de información ambiental, la ejecución manual de actividades relacionadas con el registro y procesamiento de datos, la baja trazabilidad de la información y el tiempo requerido para obtener resultados y elaborar reportes ambientales. A partir de estos problemas se formularon Business Outcome Assumptions, User Outcome Assumptions e Hypothesis Statements con criterios de éxito medibles que permitirán evaluar posteriormente el impacto de la solución.

Las entrevistas realizadas a representantes de los segmentos objetivo permitieron complementar la definición inicial del problema e identificar necesidades relacionadas con la organización de información, el seguimiento de emisiones, la generación de resultados y la disponibilidad de información ambiental para la toma de decisiones. Los resultados obtenidos sirvieron como base para la elaboración de los User Personas, User Task Matrix, User Journey Maps, Empathy Maps, Big Picture Event Storming y Ubiquitous Language.

Asimismo, se definieron las principales funcionalidades de EcoTrack mediante User Stories, Epics y un Product Backlog priorizado. Estos artefactos permitieron transformar las necesidades identificadas durante el proceso de investigación en requisitos funcionales que orientan el desarrollo progresivo de la solución.

En relación con Product Design, se establecieron los principales lineamientos de Information Architecture, UX/UI Design y arquitectura de software, permitiendo definir una visión inicial de la experiencia de usuario y de la organización técnica de EcoTrack.

A nivel de implementación, el Sprint 1 permitió desarrollar y desplegar la primera versión del Landing Page de EcoTrack. Este producto permitió presentar la propuesta de valor, los segmentos objetivo, los beneficios, las principales funcionalidades y el funcionamiento general de la solución, constituyendo el primer producto digital disponible públicamente del proyecto.

Como conclusión del AV1, se determinó que existe coherencia entre la problemática identificada, las necesidades de los segmentos objetivo, los requisitos especificados y la propuesta de solución de EcoTrack. No obstante, los criterios de éxito definidos mediante Lean UX deben considerarse todavía como hipótesis que requieren validación con usuarios reales mediante versiones funcionales del producto.

Como recomendación, se planteó continuar desarrollando los principales flujos de negocio de EcoTrack, mantener la trazabilidad entre los artefactos de análisis, diseño e implementación y utilizar las siguientes iteraciones para comprobar progresivamente las hipótesis y criterios de éxito establecidos.

### TB1

Durante el TB1, el equipo Horizon logró evolucionar EcoTrack desde una etapa principalmente orientada al análisis y diseño hacia una etapa de implementación funcional de la solución. Para ello, se realizaron correcciones sobre los artefactos previamente presentados, se mejoró la consistencia del Project Report y se desarrolló la primera versión de la Frontend Web Application.

A partir de la retroalimentación obtenida en el AV1, se mejoraron los artefactos correspondientes a Requirements Elicitation & Analysis. Se corrigieron los registros y timings de las entrevistas, se fortaleció la trazabilidad entre los resultados obtenidos y los User Personas, y se actualizaron los artefactos de Needfinding. Asimismo, se completaron y mejoraron el Big Picture Event Storming y el Ubiquitous Language, permitiendo representar con mayor claridad los procesos y conceptos principales del dominio de EcoTrack.

En Requirements Specification se revisaron y actualizaron las User Stories y Epics, incorporando requisitos necesarios para completar los principales flujos de negocio del producto. El Product Backlog fue reconstruido y priorizado hasta contar con 51 historias relacionadas con las seis Epics definidas para EcoTrack. Esta priorización permitió dar mayor importancia a funcionalidades vinculadas directamente con la generación de valor para los usuarios, tales como el registro de información ambiental, la gestión de emisiones, el cálculo de huella de carbono, el análisis de resultados, la generación de reportes y el seguimiento de metas ambientales.

También se mejoró el Impact Mapping, definiendo objetivos, actores, impactos y entregables relacionados con los resultados esperados del producto. Estos elementos permitieron establecer una relación más clara entre las funcionalidades desarrolladas y los objetivos de negocio planteados durante el proceso de Lean UX.

En Product Design se completaron los artefactos correspondientes a Web Applications UX/UI Design y Web Applications Prototyping, incluyendo Wireframes, Mock-ups, Wireflows y User Flow Diagrams para los principales escenarios de uso de EcoTrack. Estos artefactos permitieron definir con mayor precisión la experiencia propuesta antes de avanzar con la implementación.

Asimismo, se fortaleció el diseño técnico mediante la incorporación y actualización de Design-Level Event Storming, Software Architecture Context Diagram, Container Diagrams, Components Diagrams, Class Diagrams y Database Design. La utilización de Bounded Contexts permitió organizar la solución en dominios claramente diferenciados y establecer una base arquitectónica coherente para la evolución posterior del producto.

Durante el Sprint 2 se completó la primera versión de la Frontend Web Application de EcoTrack utilizando Angular, TypeScript y Angular Material. La implementación se organizó mediante los principales Bounded Contexts del producto, permitiendo desarrollar de forma modular funcionalidades relacionadas con Organization Management, Emissions Management, Carbon Footprint Calculation y Analytics & Reports.

El trabajo colaborativo se realizó utilizando Git y GitHub mediante ramas `feature/*`, Conventional Commits y Pull Requests hacia la rama de integración `develop`. Esta estrategia permitió que los integrantes trabajaran de forma paralela sobre diferentes partes del producto y que posteriormente las funcionalidades fueran revisadas e integradas dentro de una única aplicación.

Durante Sprint 2 se desplegó la primera versión de la Frontend Web Application de EcoTrack mediante Microsoft Azure App Service, permitiendo demostrar los principales flujos implementados con Angular y la Mock REST API.

En cuanto al Landing Page, la actualización correspondiente a la versión v3.0.0 no fue publicada durante la entrega original de TB1. Por ello, posteriormente se realizaron mejoras correctivas relacionadas con las animaciones de navegación y accesibilidad multilingüe, las cuales fueron integradas y desplegadas mediante GitHub Pages como parte de la atención a las observaciones del docente.

La implementación desarrollada durante el TB1 permitió comprobar la viabilidad técnica de la arquitectura planteada y establecer una base funcional sobre la cual continuar incorporando funcionalidades en los siguientes Sprints. Sin embargo, las métricas planteadas en los Business Outcome Assumptions e Hypothesis Statements aún requieren sesiones de validación con usuarios reales antes de poder determinar su grado de cumplimiento.

Como recomendación para las siguientes iteraciones, el equipo debe continuar integrando los Bounded Contexts pendientes, incorporar progresivamente los RESTful Web Services, reemplazar los datos simulados por información obtenida desde los servicios de backend y mantener la trazabilidad entre User Stories, Product Backlog, arquitectura e implementación.

También se recomienda realizar sesiones de validación con representantes de los segmentos objetivo una vez que los principales flujos se encuentren completamente operativos. Estas sesiones permitirán evaluar la facilidad de uso de la plataforma, identificar oportunidades de mejora y contrastar los resultados obtenidos con los criterios de éxito definidos mediante Lean UX.

Finalmente, se concluye que el TB1 permitió consolidar la transición de EcoTrack desde una propuesta documentada hacia un producto de software funcional. Las correcciones realizadas sobre los artefactos del AV1, la actualización de los requisitos, el fortalecimiento del diseño técnico y la implementación de la primera versión de la Frontend Web Application contribuyen a mantener una relación coherente entre la problemática identificada, las necesidades de los usuarios, el diseño de la solución y su implementación.

### AV2

Durante el AV2, el equipo Horizon logró avanzar en la implementación de EcoTrack, evolucionando desde una aplicación frontend que utilizaba principalmente una Mock REST API hacia una solución con servicios backend propios desarrollados mediante Java y Spring Boot.

En esta entrega se implementaron servicios correspondientes a los cuatro Bounded Contexts: Organization Management, Emissions Management, Carbon Footprint Calculation y Analytics & Reports. Estos servicios permiten gestionar información organizacional, registrar actividades y fuentes de emisión, realizar operaciones relacionadas con el cálculo de huella de carbono y consultar indicadores ambientales.

La implementación backend se organizó utilizando principios de Domain-Driven Design, CQRS y una separación de responsabilidades entre dominio, aplicación e infraestructura. Asimismo, se incorporaron mecanismos de persistencia mediante Spring Data JPA y documentación OpenAPI accesible desde Swagger UI.

Como parte de las evidencias de ejecución, se comprobó que el backend desplegado en Microsoft Azure responde correctamente a consultas de organizaciones y de indicadores ambientales. También se verificó el acceso al servicio de factores de emisión, aunque la consulta realizada con el filtro SCOPE_1 devolvió una lista vacía.

En cuanto a la Frontend Web Application, se desarrollaron mejoras relacionadas con las validaciones, la gestión de información ambiental y la integración progresiva con los servicios backend. Sin embargo, esta integración todavía es parcial y requiere completar la migración de los módulos que continúan dependiendo de la Mock REST API.

Asimismo, se actualizó la Landing Page de EcoTrack, incorporando los videos About-the-Product y About-the-Team y configurando los botones de acceso a la aplicación web. La versión actualizada fue publicada mediante GitHub Pages, permitiendo presentar públicamente las principales características del producto y del equipo Horizon.

En relación con el proceso de ingeniería, se realizaron correcciones en los artefactos de Requirements Specification, Product Design y Software Architecture, mejorando la relación entre los requisitos, los diagramas y las funcionalidades desarrolladas. El trabajo colaborativo se evidenció mediante commits, ramas de desarrollo y Pull Requests registrados en GitHub.

Respecto a las hipótesis formuladas durante Lean UX, los avances del AV2 permiten demostrar la viabilidad técnica de diversas funcionalidades propuestas para atender la problemática de gestión de emisiones. No obstante, todavía es necesario consolidar y analizar los resultados de las entrevistas de validación para determinar si los beneficios esperados y los criterios de éxito definidos se cumplen desde la perspectiva de los segmentos objetivo.

Como recomendaciones para las siguientes iteraciones, se propone completar la integración entre Angular y Spring Boot, verificar el funcionamiento de los principales flujos de negocio, reforzar las pruebas automatizadas, validar las configuraciones de seguridad y CORS, y desplegar la versión actualizada de la Frontend Web Application.

Finalmente, se concluye que el AV2 representó un avance importante en la construcción de EcoTrack al incorporar servicios backend reales, fortalecer la arquitectura del producto, actualizar la documentación técnica y mejorar los materiales de comunicación. Sin embargo, el cumplimiento integral de los objetivos funcionales y de las hipótesis de negocio requerirá finalizar la integración de componentes y completar la validación con los usuarios objetivo.

### TB2

Durante el TB2, el equipo Horizon consolidó la evolución de EcoTrack como una solución web para la gestión de información ambiental de organizaciones. El Sprint 4 integró las funcionalidades de los siete Bounded Contexts: Organization Management, Emissions Management, Carbon Footprint Calculation, Goals and Reduction Plans, Analytics & Reports, Data Integration e Identity and Access Management. La implementación documentada incorpora el registro y consulta de información organizacional, fuentes y datos de actividad, cálculo de huella, metas y planes de reducción, indicadores, reportes, importación CSV, integración mediante API y mecanismos de autenticación y autorización.

La arquitectura de la solución se materializó mediante una Frontend Web Application desarrollada en Angular y RESTful Web Services desarrollados en Java y Spring Boot. Se aplicaron principios de Domain-Driven Design, separación de responsabilidades por capas y contratos entre Bounded Contexts. La documentación de los servicios mediante OpenAPI, los diagramas de arquitectura, clases y base de datos y los registros de colaboración permiten relacionar los requisitos del producto con la implementación. Las pruebas automatizadas y evidencias de ejecución disponibles aportan sustento técnico al avance, sin reemplazar la validación de todos los escenarios en producción.

El proceso de implementación y despliegue permitió publicar la versión v4.0.0 del Landing Page, de la Frontend Web Application y del Backend Web Services. Las evidencias del Sprint 4 documentan el uso de GitHub Pages y Microsoft Azure. El entorno Azure utiliza H2 como alternativa temporal de demostración; se mantiene pendiente la comprobación de persistencia después de reinicios y la entrega efectiva de mensajes mediante un proveedor SMTP. Por tanto, el despliegue documentado no debe interpretarse como una certificación de preparación para producción.

El trabajo colaborativo de los integrantes activos, Alex Lacuta y Javier Tello, permitió distribuir las responsabilidades técnicas y documentales, preservar las contribuciones históricas de otros integrantes y consolidar el proyecto mediante Git, GitFlow, Conventional Commits y Pull Requests. La organización de los artefactos, los registros de ejecución y la comunicación de los alcances y limitaciones contribuyen al desarrollo de la competencia ABET Student Outcome 3, tanto en la comunicación técnica escrita como en la coordinación del equipo.

En relación con el proceso Lean UX, las cuatro entrevistas de validación registradas permitieron identificar dificultades en la comprensión de los alcances, la consulta de resultados, la importación de datos y la experiencia de navegación. El Sprint 4 incorporó funcionalidades relacionadas con varios de estos hallazgos. Sin embargo, no se dispone de evidencia suficiente de una nueva ronda de validación de todos los componentes para afirmar que los resultados esperados del negocio o los criterios de éxito se alcanzaron íntegramente.

Como recomendaciones, se propone verificar la persistencia en una base de datos de producción, configurar y comprobar el envío de correo electrónico, validar el formulario de contacto y los flujos de registro e invitación, reforzar las pruebas de seguridad y accesibilidad, utilizar factores de emisión documentados y realizar nuevas sesiones de validación con representantes de ambos segmentos objetivo. Asimismo, se recomienda mantener actualizados los diagramas, contratos de API, requisitos y registros de cambios para facilitar el mantenimiento y la evolución de EcoTrack.

Finalmente, se concluye que EcoTrack alcanzó una implementación integrada que demuestra la viabilidad técnica de su propuesta de valor. El cierre académico distingue las funcionalidades implementadas y las evidencias disponibles de las actividades que aún necesitan comprobación, evitando atribuir resultados de negocio o de usabilidad que todavía no han sido medidos.

#### Contraste de hipótesis Lean UX y resultados disponibles

| Hipótesis (sección 1.2.2.3)                       | Criterio de éxito                                                                                    | Resultado documentado y estado de validación                                                                                                                                                                           |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| H1 — Organización de información ambiental        | Reducir al menos 30 % el tiempo de organización de información.                                      | Se implementaron registros de fuentes y datos de actividad e importación CSV. Las entrevistas identifican necesidades de centralización; no se dispone de una medición comparativa de tiempos.                         |
| H2 — Cálculo de huella de carbono                 | Reducir al menos 30 % el tiempo de obtención de resultados.                                          | Las entrevistas de validación incluyen tareas de cálculo y consulta de resultados. Se observaron dificultades con factores, periodos e historial; no se cuantificó una reducción de tiempo frente al proceso anterior. |
| H3 — Consulta recurrente de información           | Al menos 60 % de organizaciones activas regresan en 30 días.                                         | El dashboard de indicadores está implementado. No se dispone de seguimiento longitudinal de organizaciones activas durante 30 días.                                                                                    |
| H4 — Seguimiento de metas ambientales             | Al menos 60 % de organizaciones con metas consultan o actualizan su progreso.                        | El módulo Goals and Reduction Plans incorpora registro y seguimiento de metas; no se dispone de una medición de uso durante el periodo de seguimiento.                                                                 |
| H5 — Elaboración de reportes                      | Reducir al menos 40 % el tiempo de elaboración.                                                      | Se implementaron reportes y descarga CSV. Las entrevistas identificaron necesidades de exportación; no se dispone de tiempos comparativos antes y después.                                                             |
| H6 — Configuración autónoma de organizaciones     | Al menos 70 % configura organización, sedes y usuarios sin asistencia especializada.                 | Se documentan las funcionalidades de registro, sedes y usuarios. No se dispone de una evaluación completa de configuración autónoma con representantes de ambos segmentos.                                             |
| H7 — Registro de grandes volúmenes de información | Reducir al menos 30 % el tiempo requerido para registrar grandes volúmenes de información ambiental. | Se implementaron importación CSV y servicios de integración mediante API. No se dispone de una medición comparativa del tiempo de registro masivo frente al procedimiento anterior.                                    |

Los resultados disponibles sustentan la viabilidad técnica de las funcionalidades y orientan las mejoras de usabilidad. Las metas cuantitativas constituyen criterios de éxito por validar; no se consideran cumplidas únicamente por la implementación del software.

---

## Video About-the-Team

Para la entrega TB2, el equipo Horizon elaboró una versión actualizada del video About-the-Team, presentando a sus dos integrantes activos: Javier Tello y Alex Lacuta.

El video tiene como finalidad comunicar las contribuciones individuales, las experiencias de trabajo colaborativo, los desafíos técnicos y los aprendizajes adquiridos durante el desarrollo de EcoTrack.

**Video About-the-Team - TB2:**

- **Microsoft Stream:** [Ver video en Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241g396_upc_edu_pe/IQANJ6Lkte51SbOhL8HiHZzmAdLD2Nzabrw93xEtnCq8fV8?e=cgbWj4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
- **YouTube:** https://youtu.be/mYA9Y_UgMTc
- **Duración:** 5:06 minutos.

**Figure: Horizon - About-the-Team**

![About the Team](assets/chapter-05/about-the-team-tb2.png)

---

# Bibliografía

Greenhouse Gas Protocol. (s. f.). _Corporate Standard_. World Resources Institute & World Business Council for Sustainable Development. https://ghgprotocol.org/corporate-standard

Greenhouse Gas Protocol. (s. f.). _Standards & Guidance_. World Resources Institute & World Business Council for Sustainable Development. https://ghgprotocol.org/standards-guidance

International Organization for Standardization. (2018). _ISO 14064-1:2018 Greenhouse gases — Part 1: Specification with guidance at the organization level for quantification and reporting of greenhouse gas emissions and removals_. ISO. https://www.iso.org/standard/66453.html

IBM. (2023). _What is carbon accounting?_ IBM. https://www.ibm.com/think/topics/carbon-accounting

Ministerio de Comercio Exterior y Turismo. (2026, 28 de enero). _Mincetur: Mipymes exportadoras impulsan exportaciones y crecen 3,2% entre enero y noviembre de 2025_. Plataforma Digital Única del Estado Peruano. https://www.gob.pe/institucion/mincetur/noticias/1341967-mincetur-mipymes-exportadoras-impulsan-exportaciones-y-crecen-3-2-entre-enero-y-noviembre-de-2025

Ministerio de Comercio Exterior y Turismo. (2026, 3 de febrero). _Mincetur: Exportaciones del Perú alcanzaron los US$ 90 082 millones y consolidan al país como potencia comercial de Sudamérica_. Plataforma Digital Única del Estado Peruano. https://www.gob.pe/institucion/mincetur/noticias/1346927-mincetur-exportaciones-del-peru-alcanzaron-los-us-90-082-millones-y-consolidan-al-pais-como-potencia-comercial-de-sudamerica

Instituto Nacional de Estadística e Informática. (2025). _Perú: Estructura Empresarial, 2024_. INEI. https://www.inei.gob.pe/media/MenuRecursivo/publicaciones_digitales/Est/Lib2045/libro.pdf

## Referencias técnicas del producto — TB2

Horizon. (2026). _EcoTrack Landing Page (v4.0.0)_. GitHub. https://github.com/Horizon-OpenSource/landing-page/releases/tag/v4.0.0

Horizon. (2026). _EcoTrack Backend Web Services (v4.0.0)_. GitHub. https://github.com/Horizon-OpenSource/backend-web-services/releases/tag/v4.0.0

Horizon. (2026). _EcoTrack Frontend Web Application (v4.0.0)_. GitHub. https://github.com/Horizon-OpenSource/frontend-web-application/releases/tag/v4.0.0

Horizon. (2026). _HORIZON-ECOTRACK: Product Backlog and Sprint Backlogs_. Trello. https://trello.com/b/Hp12BlSW/horizon-ecotrack

---

# Anexos

## Anexo A. Videos de Exposiciones

En el presente anexo se registran de manera progresiva los videos de exposición correspondientes a las diferentes entregas del proyecto EcoTrack. Cada video presenta los principales artefactos desarrollados, las mejoras realizadas y los productos de software implementados por el equipo Horizon.

| Entrega | Título del video          | Enlace                                                                                                                                                                                                                                                                                                                                                                                |
| ------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AV1     | EcoTrack - Exposición AV1 | [Video de Exposición AV1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218387_upc_edu_pe/IQDkJugSWGACS7no1S8vH57WAX2XN8u_QVTTxHqsGHMz4I8?e=gDwAez&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)                                    |
| TB1     | EcoTrack - Exposición TB1 | [Video de Exposición TB1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218387_upc_edu_pe/IQD8SwTTqZMDQJhLGBDxm6TsAaDrHKqwEz0q-pq9FvZZmHY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=9Y4hJ3)                               |
| AV2     | EcoTrack - Exposición AV2 | Enlace de Microsoft Stream pendiente de incorporar.                                                                                                                                                                                                                                                                                                                                   |
| TB2     | EcoTrack - Exposición TB2 | [Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241g396_upc_edu_pe/IQCTKIX6sEy5RYtoDkvlDB4XAYua1YzhG4VL-OHP7r8pzug?e=ehvhpT&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) / [YouTube](https://youtu.be/OnsTYs7EtWQ) |

### AV1

**Nombre del archivo:**  
`upc-pre-202620-1asi0729-7753-horizon-expo-av1.mp4`

La exposición correspondiente al AV1 presenta la problemática abordada por EcoTrack, la propuesta de solución, los principales artefactos de análisis y diseño desarrollados durante la primera etapa del proyecto y la primera versión implementada y desplegada del Landing Page.

**Microsoft Stream / Clipchamp:**  
[Video de Exposición AV1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218387_upc_edu_pe/IQDkJugSWGACS7no1S8vH57WAX2XN8u_QVTTxHqsGHMz4I8?e=gDwAez&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

### TB1

**Nombre del archivo:**  
`upc-pre-202620-1asi0729-7753-horizon-expo-tb1.mp4`

La exposición correspondiente al TB1 presenta las correcciones realizadas a partir del feedback recibido en el AV1, la evolución de los artefactos del Project Report y el avance de implementación correspondiente al Sprint 2, incluyendo la primera versión de la Frontend Web Application de EcoTrack.

**Microsoft Stream / Clipchamp:**  
[Video de Exposición TB1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218387_upc_edu_pe/IQD8SwTTqZMDQJhLGBDxm6TsAaDrHKqwEz0q-pq9FvZZmHY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=9Y4hJ3)

### AV2

**Nombre del archivo:**

`upc-pre-202620-1asi0729-7753-horizon-expo-av2.mp4`

La exposición correspondiente al AV2 presenta las correcciones realizadas sobre los artefactos de análisis, requisitos, diseño y arquitectura de EcoTrack, junto con los avances de implementación desarrollados durante Sprint 3.

Se presentan los RESTful Web Services implementados mediante Java y Spring Boot para los cuatro Bounded Contexts, las pruebas realizadas mediante Swagger UI, las mejoras de la Frontend Web Application y las evidencias del despliegue del backend en Microsoft Azure y del Landing Page en GitHub Pages.

Asimismo, se explica la colaboración del equipo mediante GitHub, incluyendo commits, Pull Requests y las responsabilidades asumidas durante el desarrollo.

**Microsoft Stream / Clipchamp:**

Enlace de Microsoft Stream pendiente de incorporar.

### TB2

**Nombre del archivo:**

`upc-pre-202620-1asi0729-7753-horizon-expo-tb2.mp4`

La exposición final del TB2 corresponde al cierre del proyecto EcoTrack y presenta los avances del Sprint 4, la implementación de los siete Bounded Contexts, las evidencias de integración, despliegue y colaboración de los integrantes activos del equipo Horizon.

**Microsoft Stream / Clipchamp:**

[Video de Exposición TB2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241g396_upc_edu_pe/IQCTKIX6sEy5RYtoDkvlDB4XAYua1YzhG4VL-OHP7r8pzug?e=ehvhpT&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**YouTube:**

[Video de Exposición TB2](https://youtu.be/OnsTYs7EtWQ)

## Anexo B. Acceso de prueba a EcoTrack

Para que el docente pueda revisar la Web Application desplegada sin registrar una cuenta nueva, se habilitó una cuenta de prueba. La cuenta pertenece a una organización ficticia y contiene datos de muestra en cada módulo; no contiene información real de ninguna empresa.

| Campo | Valor |
| --- | --- |
| Landing Page | https://horizon-opensource.github.io/landing-page/ |
| Web Application | https://frontend-web-application-hsguchejhuepgybe.northcentralus-01.azurewebsites.net/sign-in |
| Correo | alex@gmail.com |
| Contraseña | 123456789012 |
| Swagger UI | https://ecotrack-backend-av2-a2cdbrbab9f0hfax.northcentralus-01.azurewebsites.net/swagger-ui/index.html |

**Recorrido sugerido**

| Módulo | Qué se puede revisar |
| --- | --- |
| Organization | Datos de la organización, sedes y unidades de negocio; edición de la información y selección o cambio de plan. |
| Emissions | Fuentes de emisión y datos de actividad registrados por periodo, con filtros por alcance, periodo y fuente. |
| Carbon Footprint | Asignación de factores de emisión, cálculo de la huella por alcance e historial de cálculos. |
| Goals | Metas de reducción con su avance calculado, planes e iniciativas. |
| Data Integration | Importación de un archivo CSV con vista previa e historial de importaciones. |
| Dashboard y Reports | Indicadores por alcance y reportes del periodo. |

La URL de la REST API corresponde a la ruta base de los endpoints y requiere autenticación; para probar los endpoints se utiliza Swagger UI.
