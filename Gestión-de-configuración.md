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

## CREACIÓN DE RAMAS

Hemos hecho un conjunto de ramas feature para cada caso de uso que hemos definido, por lo que nos quedaria de esta manera:

- **Estudiantes**

feature/server/CDU1-consulta-catalogo

feature/client/CDU1-ui-consulta

feature/server/CDU2-prestamos

feature/client/CDU2-ui-prestamos

feature/server/CDU3-recursos-electronicos

feature/client/CDU3-ui-recursos-electronicos

feature/server/CDU4-solicitud-adquisiciones

feature/client/CDU4-ui-solicitud-adquisiciones

feature/server/CDU5-reserva-espacios-hardware

feature/client/CDU5-ui-reserva-espacios-hardware

feature/server/CDU6-grupos-estudio

feature/client/CDU6-ui-grupos-estudio


- **Docentes e Investigadores**

feature/server/CDU7-bibliografia-docencia-investigacion

feature/client/CDU7-ui-bibliografia

feature/server/CDU8-gestion-grupos-estudio

feature/client/CDU8-ui-gestion-grupos

feature/server/CDU9-estadisticas-uso

feature/client/CDU9-ui-estadisticas

feature/server/CDU10-acceso-recursos-restringidos

feature/client/CDU10-ui-recursos-restringidos

feature/server/CDU11-estudios-bibliometricos

feature/client/CDU11-ui-bibliometricos


- **Personal bibliotecario**

feature/server/CDU12-gestion-usuarios

feature/client/CDU12-ui-usuarios

feature/server/CDU13-registros-bibliograficos

feature/client/CDU13-ui-registros

feature/server/CDU14-gestion-reservas

feature/client/CDU14-ui-reservas

feature/server/CDU15-inventario-materiales

feature/client/CDU15-ui-inventario

feature/server/CDU16-informes-operativos

feature/client/CDU16-ui-informes


- **Administradores del sistema**

feature/server/CDU17-configuracion-sistema

feature/client/CDU17-ui-configuracion

feature/server/CDU18-gestion-roles-permisos

feature/client/CDU18-ui-roles

feature/server/CDU19-auditoria-actividades

feature/client/CDU19-ui-auditoria

feature/server/CDU20-integracion-sistemas-SSO
#(si hay consola admin)

feature/client/CDU20-ui-integracion

feature/server/CDU21-estadisticas-globales

feature/client/CDU21-ui-estadisticas-globales

feature/server/CDU22-gestion-actualizaciones

feature/client/CDU22-ui-actualizaciones


- **Cross-cutting / soporte (útiles para el proyecto)**

feature/cross/notificaciones-vencimientos

feature/cross/api-gateway-o-bff

feature/cross/observabilidad-logs-metrics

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
| **It6** | Servidor (v0.6.0) <br> Cliente (v0.6.0) | [Análisis It6](#) <br> [Diseño It6](#) | [Servidor (v0.6.0)](#) <br> [Cliente (v0.6.1)](#) | [Servidor (v0.6.0)](#) <br> [Cliente (v0.6.0)](#) |

***

## VERSIONES DE LA PLANIFICACIÓN Y DEL TRABAJO TEÓRICO

| Archivo | Versión | Contenido |
|:----------:|:----------:|:-----------:|
| [PDF Trabajo Teórico](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/Documentos/PLANIFICACI%C3%93N%20PUD%20TRABAJO%20TEORICO%201.pdf) | v1.0.0 | Trabajo teórico en Word |
| [Excel Trabajo Teórico](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/Documentos/TrabajoISO2.xlsx) | v1.0.0 | Planificación del trabajo teórico en Excel |
| [Excel Planificación Laboratorio](#) | v1.3.1 | Planificación del laboratorio en Excel |

El proyecto utiliza un sistema de versionado incremental basado en el esquema MAJOR.MINOR.PATCH, donde solo se modifica el número MINOR, ya que cada bloque de iteraciones completa un conjunto significativo de funcionalidades. De esta manera, cada grupo de iteraciones representa una versión más avanzada y completa del sistema.

La versión 0.1.0 corresponde a it0, donde se realiza el inicio del proyecto, el análisis inicial y la especificación de requisitos. Aunque aún no existe implementación, esta fase marca la primera entrega formal del trabajo.

Las iteraciones it1 a it5 forman la versión 0.2.0, ya que en ellas se desarrollan e implementan los casos de uso de prioridad alta relacionados con la gestión principal del sistema. Este bloque representa un avance notable respecto a la fase inicial.

A continuación, las iteraciones it6 a it10 generan la versión 0.3.0. En este periodo se amplían las funcionalidades con los casos de uso de prioridad media, se refina la arquitectura y se consolidan aspectos fundamentales del diseño.

Las iteraciones it11 a it15 corresponden a la versión 0.4.0, porque aquí comienza la fase de construcción del sistema. Se desarrolla la arquitectura cliente-servidor, se integran componentes y se realizan pruebas unitarias, lo que supone un incremento significativo de funcionalidad.

En las iteraciones it16 y it17, que forman la versión 0.5.0, se llevan a cabo mejoras del rendimiento, optimización del código y ajustes en la interfaz.

Estas mejoras hacen que el sistema avance hacia un estado más estable y cercano al producto final.

Posteriormente, las iteraciones it18 a it21 producen la versión 0.6.0, ya que en este bloque se completan las funcionalidades restantes, se realizan validaciones y se prepara el sistema para su fase final.

Finalmente, las iteraciones it22 y it23 conducen a la versión 1.0.0, que representa la entrega definitiva del proyecto. En esta fase se ejecutan las pruebas finales, se realizan los últimos ajustes y se lleva a cabo el despliegue del sistema listo para su uso.

***

## PLAN DE ERRORES



