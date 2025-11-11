<div align="center">

# ⚙️ GESTIÓN DE CONFIGURACIÓN
</div>

***

## INTRODUCCIÓN

- Propósitos: Crear el plan de configuración de la gestión de la biblioteca universitaria, utilizando para ello una arquitectura cliente-servidor y realizando un control de versiones, controles de cambio y optimización del sistema. 


- Alcance del plan: Este plan se aplica a todas las fases del ciclo de vida de nuestro proyecto, abarcando desde la toma de requisitos hasta la entrega y mantenimiento. En ella tendremos las configuraciones de software, documentación, versiones y bases de datos 


- Relación con la organización y otros proyectos: Se usarán políticas y metodologías, así como estándares de buenas prácticas como el IEEE 828:2012 o el ISO/IEC 

 
- Términos clave:  Base line, branch, commit, pull, elemento de configuración, tag, merge, release, issue 

 
- Referencias: Términos como línea base, auditorias, semantic versioning y estándares como IEE 828:2012 

***

## CRITERIOS PARA LA IDENTIFICACIÓN DE LOS ELEMENTOS DE CONFIGURACIÓN

Aplicamos el Configuration Management (CM) para proteger la integridad del producto. Tendremos documentos (requisitos, análisis, diseño…), bases de datos, pruebas, configuraciones del servidor (con scripts de despliegues) y entregables. 

***

## LIMITACIONES Y SUPOSICIONES

Tendremos un total de 6 trabajadores, todos con capacidades de realizar cualquier disciplina. Se tiene en cuenta una arquitectura cliente-servidor con solapamiento entre ambos. Se utilizarán herramientas gratuitas pues se cuenta con limitaciones económicas para la realización. 

Se trabajará en una única rama para el desarrollo y la producción. El presupuesto para la iteración inicial sera de 1000€ y la iteración final de 2000€ 

***

## RESPONSABILIDADES Y AUTORIDADES DEL PLAN

Para realizar la aplicación del Plan de Gestión de Configuración vamos a requerir una serie de roles definidos, dando así consigo responsabilidades y niveles de autoridad. 

Cada miembro conoce las funciones dentro del proceso, garantizando calidad, un control de cambios y trazabilidad. 

Todo la Gestión de Configuración va a estar supervisado por el coordinador del equipo (mediante el Configuration Management Authority) encargado de supervisar el cumplimiento de políticas de control de versiones, resolver conflictos de control de cambios y validar informes de configuración. 

Todo el equipo estará implicado sobre todo en seguir el plan acordado e implementar correctamente las politicas definidas previamente por la CMA e ir gestionando las versiones, las ramas, auditorías de configuración, etc.  

Todo esto se hace mediante Configuration Manager (CM)  

***

## ORGANIZACIÓN DEL PROYECTO

El equipo trabaja con capacidades multidisciplinares, de acuerdo con nuestros supuestos, siguiendo la planificación propuesta de trabajo teniendo en cuenta las horas y los costes necesarios. Se realizará además un control de versiones para la realización de las iteraciones. 

Los roles coordinador quedan: 

- Coordinador: Jesus Márquez Duque 

- Responsables de coordinación: Ainhoa Sánchez Esteban y Carlos Salgado Rojas 

- Desarrolladores: Manuel Porrero Sierra y David Ruíz Sánchez 

- Revisor de calidad: Ismael Serrano Usero 
 
***

## RESPONSABILIDADES DE LA GESTIÓN DE CONFIGURACIÓN

Se deberá realizar un control de versiones mediante ramas (main, develop, feature, release y hotfix). Se usaran tags para marcar las versiones de los elementos de configuracion, auditorias para la revision antes de la liberación y backups para la realizacion de copias periodicas. 

***

## POLÍTICAS APLICABLES, DIRECTIVAS Y PROCEDIMIENTOS

- Semantic versioning 2.0 (formato m.m.p): 

MAJOR:  Cambios que rompen la compatibilidad 

MINOR: Cambios que no rompen la compatibilidad de las dependencias 

PATCH: Arreglos que no cambian la interfaz 

- Commits 

- Revisiones de código 

- Auditorias de cambios 

- Liberaciones: Solo versiones válidas probadas 

***

## ACTIVIDADES PLANIFICADAS, AGENDAS Y RECURSOS 

- Agendas del CM: El proyecto inicia con la It0, dedicada a la planificación e identificación de elementos de configuración, continuando con el control de versiones y auditorías en iteraciones posteriores hasta la liberación final. 

- Recursos del CM: Usaremos Git como repositorio, para el control de versiones, documentación y organización del proyecto, ademas de maven para las compilaciones y visual paradign para el modelado UML 

***
 
## MANTENIMIENTO DEL PLAN DEL CONFIGURATION MANAGEMENT (CM) 

Tendremos un documento de configuración que habrá que revisar en cada iteración, registrando cambios en una petición de cambios evaluada por el CM, para poder adaptar el proyecto a necesidades cambiantes. 

El plan de configuración permitirá la integración, mostrando las versiones liberadas y la trazabilidad de componentes. 

Quedaran documentadas todas las modificaciones y reuniones en la wiki para garantizar el avance del desarrollo 

***

## CONTROL DE VERSIONES

Realizaremos un informe de control de versiones para controlar la realización de todos los componentes de nuestro sistema, comprobando que quedan perfectamente identificados y realizados. Para su realización usaremos el esquema de versionado de Semantic Versioning. 

| Iteración | Sistemas Involucrados | Diagrama | Implementación | Pruebas |
|:------------:|:------------------------:|:-----------:|:----------------:|:----------:|
| **It1** | Servidor (v0.1.0) <br> Cliente (v0.1.0) | [Análisis It1](#) <br> [Diseño It1](#) | [Servidor (v0.1.0)](#) <br> [Cliente (v0.1.0)](#) | [Servidor (v0.1.0)](#) <br> [Cliente (v0.1.0)](#) |
| **It2** | Servidor (v0.2.0) <br> Cliente (v0.2.0) | [Análisis It2](#) <br> [Diseño It2](#) | [Servidor (v0.2.1)](#) <br> [Cliente (v0.2.0)](#) | [Servidor (v0.2.1)](#) <br> [Cliente (v0.2.0)](#) |
| **It3** | Servidor (v0.3.0) <br> Cliente (v0.3.0) | [Análisis It3](#) <br> [Diseño It3](#) | [Servidor (v0.3.0)](#) <br> [Cliente (v0.3.1)](#) | [Servidor (v0.3.0)](#) <br> [Cliente (v0.3.0)](#) |
| **It4** | Servidor (v0.4.0) <br> Cliente (v0.4.0) | [Análisis It4](#) <br> [Diseño It4](#) | [Servidor (v0.4.0)](#) <br> [Cliente (v0.4.0)](#) | [Servidor (v0.4.0)](#) <br> [Cliente (v0.4.0)](#) |
| **It5** | Servidor (v0.5.0) <br> Cliente (v0.5.0) | [Análisis It5](#) <br> [Diseño It5](#) | [Servidor (v0.5.0)](#) <br> [Cliente (v0.5.1)](#) | [Servidor (v0.5.0)](#) <br> [Cliente (v0.5.0)](#) |
| **It6** | Servidor (v0.6.0) <br> Cliente (v0.6.0) | [Análisis It6](#) <br> [Diseño It6](#) | [Servidor (v0.6.0)](#) <br> [Cliente (v0.6.0)](#) | [Servidor (v0.6.0)](#) <br> [Cliente (v0.6.0)](#) |
| **It7** | Servidor (v0.7.0) <br> Cliente (v0.7.0) | [Análisis It7](#) <br> [Diseño It7](#) | [Servidor (v0.7.0)](#) <br> [Cliente (v0.7.0)](#) | [Servidor (v0.7.0)](#) <br> [Cliente (v0.7.0)](#) |
| **It8** | Servidor (v0.8.0) <br> Cliente (v0.8.0) | [Análisis It8](#) <br> [Diseño It8](#) | [Servidor (v0.8.0)](#) <br> [Cliente (v0.8.0)](#) | [Servidor (v0.8.0)](#) <br> [Cliente (v0.8.0)](#) |
| **It9** | Servidor (v0.9.0) <br> Cliente (v0.9.0) | [Análisis It9](#) <br> [Diseño It9](#) | [Servidor (v0.9.0)](#) <br> [Cliente (v0.9.0)](#) | [Servidor (v0.9.0)](#) <br> [Cliente (v0.9.0)](#) |
| **It10** | Servidor (v0.10.0) <br> Cliente (v0.10.0) | [Análisis It10](#) <br> [Diseño It10](#) | [Servidor (v0.10.0)](#) <br> [Cliente (v0.10.0)](#) | [Servidor (v0.10.0)](#) <br> [Cliente (v0.10.0)](#) |
| **It11** | Servidor (v0.11.0) <br> Cliente (v0.11.0) | [Análisis It11](#) <br> [Diseño It11](#) | [Servidor (v0.11.0)](#) <br> [Cliente (v0.11.0)](#) | [Servidor (v0.11.0)](#) <br> [Cliente (v0.11.0)](#) |
| **It12** | Servidor (v0.12.0) <br> Cliente (v0.12.0) | [Análisis It12](#) <br> [Diseño It12](#) | [Servidor (v0.12.0)](#) <br> [Cliente (v0.12.0)](#) | [Servidor (v0.12.0)](#) <br> [Cliente (v0.12.0)](#) |
| **It13** | Servidor (v0.13.0) <br> Cliente (v0.13.0) | [Análisis It13](#) <br> [Diseño It13](#) | [Servidor (v0.13.0)](#) <br> [Cliente (v0.13.0)](#) | [Servidor (v0.13.0)](#) <br> [Cliente (v0.13.0)](#) |
| **It14** | Servidor (v0.14.0) <br> Cliente (v0.14.0) | [Análisis It14](#) <br> [Diseño It14](#) | [Servidor (v0.14.0)](#) <br> [Cliente (v0.14.0)](#) | [Servidor (v0.14.0)](#) <br> [Cliente (v0.14.0)](#) |
| **It15** | Servidor (v0.15.0) <br> Cliente (v0.15.0) | [Análisis It15](#) <br> [Diseño It15](#) | [Servidor (v0.15.0)](#) <br> [Cliente (v0.15.0)](#) | [Servidor (v0.15.0)](#) <br> [Cliente (v0.15.0)](#) |
| **It16** | Servidor (v0.16.0) <br> Cliente (v0.16.0) | [Análisis It16](#) <br> [Diseño It16](#) | [Servidor (v0.16.0)](#) <br> [Cliente (v0.16.0)](#) | [Servidor (v0.16.0)](#) <br> [Cliente (v0.16.0)](#) |
| **It17** | Servidor (v0.17.0) <br> Cliente (v0.17.0) | [Análisis It17](#) <br> [Diseño It17](#) | [Servidor (v0.17.0)](#) <br> [Cliente (v0.17.0)](#) | [Servidor (v0.17.0)](#) <br> [Cliente (v0.17.0)](#) |
| **It18** | Servidor (v0.18.0) <br> Cliente (v0.18.0) | [Análisis It18](#) <br> [Diseño It18](#) | [Servidor (v0.18.0)](#) <br> [Cliente (v0.18.0)](#) | [Servidor (v0.18.0)](#) <br> [Cliente (v0.18.0)](#) |
| **It19** | Servidor (v0.19.0) <br> Cliente (v0.19.0) | [Análisis It19](#) <br> [Diseño It19](#) | [Servidor (v0.19.0)](#) <br> [Cliente (v0.19.0)](#) | [Servidor (v0.19.0)](#) <br> [Cliente (v0.19.0)](#) |
| **It20** | Servidor (v0.20.0) <br> Cliente (v0.20.0) | [Análisis It20](#) <br> [Diseño It20](#) | [Servidor (v0.20.0)](#) <br> [Cliente (v0.20.0)](#) | [Servidor (v0.20.0)](#) <br> [Cliente (v0.20.0)](#) |
| **It21** | Servidor (v0.21.0) <br> Cliente (v0.21.0) | [Análisis It21](#) <br> [Diseño It21](#) | [Servidor (v0.21.0)](#) <br> [Cliente (v0.21.0)](#) | [Servidor (v0.21.0)](#) <br> [Cliente (v0.21.0)](#) |
| **It22** | Servidor (v0.22.0) <br> Cliente (v0.22.0) | [Análisis It22](#) <br> [Diseño It22](#) | [Servidor (v0.22.0)](#) <br> [Cliente (v0.22.0)](#) | [Servidor (v0.22.0)](#) <br> [Cliente (v0.22.0)](#) |

***

## VERSIONES DE LA PLANIFICACIÓN Y DEL TRABAJO TEÓRICO

| Archivo | Versión | Contenido |
|:----------:|:----------:|:-----------:|
| [Word Trabajo Teórico](#) | v1.0.0 | Trabajo teórico en Word |
| [Excel Trabajo Teórico](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/Documentos/TrabajoISO2.xlsx) | v1.0.0 | Planificación del trabajo teórico en Excel |
| [Excel Planificación Laboratorio](#) | v1.3.1 | Planificación del laboratorio en Excel |

***

## PLAN DE ERRORES



