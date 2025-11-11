[text](url)<div align="center">

# ✔️  ITERACIONES
</div>

<div align="center">

| 📄 **Sección de las iteraciones** |
| :-----------------------------------------------------------------------------------------------------------------: |
| [Iteración 1](#-iteración-1) |
| [Iteración 2](#-iteración-2) |
| [Iteración 3](#-iteración-3) |
| [Iteración 4](#-iteración-4) |
| [Iteración 5](#-iteración-5) |
| [Iteración 6](#-iteración-6) |
| [Iteración 7](#-iteración-7) |
| [Iteración 8](#-iteración-8) |
| [Iteración 9](#-iteración-9) |
| [Iteración 10](#-iteración-10) |
| [Iteración 11](#-iteración-11) |
| [Iteración 12](#-iteración-12) |
| [Iteración 13](#-iteración-13) |
| [Iteración 14](#-iteración-14) |
| [Iteración 15](#-iteración-15) |
| [Iteración 16](#-iteración-16) |
| [Iteración 17](#-iteración-17) |
| [Iteración 18](#-iteración-18) |
| [Iteración 19](#-iteración-19) |
| [Iteración 20](#-iteración-20) |
| [Iteración 21](#-iteración-21) |
| [Iteración 22](#-iteración-22) |

</div>

## ✅ ITERACIÓN 0
# Enunciado: Gestión de Biblioteca Universitaria

El proyecto consiste en el desarrollo de un Sistema integral de gestión bibliotecaria para la Biblioteca de la Universidad de Castilla-La Mancha.

### 🎯 Objetivos y Contexto

El sistema debe administrar eficientemente los recursos, servicios y actividades de la biblioteca. Los objetivos principales incluyen:

* Facilitar la interacción entre los distintos tipos de usuarios.
* Automatizar procesos clave.
* Proporcionar herramientas de análisis y seguimiento.

### 🛠 Requisitos Clave de Arquitectura

Se solicita explícitamente que el sistema:

* Se integre con servicios centrales de la universidad, como el inicio de sesión único (SSO) y los sistemas de gestión de alumnos y profesorado.
* Tenga una arquitectura cliente-servidor.
* Permita el desarrollo de múltiples aplicaciones cliente (escritorio para Windows, Linux, Mac; móvil para Android, iPhoneOS; y acceso web).

---

## 👥 Tipos de Usuarios y Funcionalidades

Se han identificado cuatro tipos de usuarios con funcionalidades específicas:

### 1. Usuarios Estudiantes

Funcionalidades básicas como búsqueda en catálogo , reserva y renovación de préstamos , acceso a recursos electrónicos , solicitud de adquisición de materiales , y petición de uso de espacios o hardware (portátiles, tablets, etc.).

### 2. Usuarios Docentes e Investigadores 

Todas las funcionalidades de los estudiantes, y además:
* Gestión de bibliografía recomendada para asignaturas.
* Gestión de bibliografía para proyectos de investigación.
* Consulta de estadísticas de uso.
* Acceso a recursos restringidos con cargo a proyectos.
* Petición de estudios bibliométricos (ej. Sexenios, ANECA).

### 3. Personal Bibliotecario

* Gestión (alta, modificación, baja) de usuarios y registros bibliográficos.
* Gestión de préstamos, devoluciones , reservas y renovaciones.
* Control de inventario y generación de informes operativos.

### 4. Administradores del Sistema 

* Configuración de parámetros del sistema (políticas de préstamo, horarios, etc.).
* Gestión de roles y permisos.
* Auditoría de actividades.
* Integración con otros sistemas ,generación de estadísticas globales y gestión de actualizaciones.

---

## 📋 Casos de Uso (CDU) Identificados

A partir de los requisitos, se ha extraído la siguiente lista de Casos de Uso (CDU), como se muestra en la imagen proporcionada:

| CDU | Descripción | Prioridad |
| :--- | :--- | :--- |
| **CDU 1** | Consulta de material bibliográfico | 1 |
| **CDU 2** | Gestión de préstamos y devoluciones | 1 |
| **CDU 3** | Acceso a recursos electrónicos | 2 |
| **CDU 4** | Solicitud material bibliográfico | 4 |
| **CDU 5** | Solicitud del espacio físico o hardware específico | 5 |
| **CDU 6** | Unión a grupos de estudio y lectura | 6 |
| **CDU 7** | Gestión de bibliografía de asignaturas y proyectos de investigación | 2 |
| **CDU 8** | Gestión de grupos de estudio | 5 |
| **CDU 9** | Consulta de estadísticas de alumnos e investigadores del grupo | 3 |
| **CDU 10** | Acceso a recursos restringidos | 3 |
| **CDU 11** | Solicitud de estudios bibliométricos de I+D | 5 |
| **CDU 12** | Gestión de usuarios | 1 |
| **CDU 13** | Gestión de registros bibliográficos | 1 |
| **CDU 14** | Gestión de reservas | 2 |
| **CDU 15** | Gestión de inventario | 3 |
| **CDU 16** | Realización de informes | 3 |
| **CDU 17** | Configuración de parámetros del sistema | 1 |
| **CDU 18** | Gestión de roles | 2 |
| **CDU 19** | Auditoría de actividades | 4 |
| **CDU 20** | Integración de sistemas | 2 |
| **CDU 21** | Generación de estadísticas | 3 |
| **CDU 22** | Gestión de actualizaciones | 5 |

---

## Diagramas de CDU

![Estudiante](https://github.com/user-attachments/assets/d0a56513-f6ab-4a99-9854-34a4b814c9bf)
![Docentes e Investigadores](https://github.com/user-attachments/assets/282c4dd5-ac81-4ad8-899a-3ff3500fb48c)
![Personal Bibliotecario](https://github.com/user-attachments/assets/c6517bf5-c8f6-4859-ad89-8e305504faaa)
![Administrador del Sistema](https://github.com/user-attachments/assets/91fe4d2e-1fae-49ac-95a5-fa736f511579)


## 📝 Trabajo a Realizar

El objetivo es simular el desarrollo del proyecto, seleccionando un subconjunto de requisitos para una primera versión.

### Metodología y Planificación (Bloque 1)

* **Metodología:** Se utilizará el **Proceso Unificado de Desarrollo (PUD)**.
* **Tecnología:** La opción preferida es **Java**.
* **Planificación (Suposiciones):**
    * 1 Requisito Funcional (RF) se mapeará a 1 Caso de Uso (CDU).
    * 1 CDU se realizará en 1 Iteración.
    * Habrá una Iteración 0 (Inicio, coste 1000€) y una Iteración N (Transición, coste 2000€).
* **Gestión y Flujo de Trabajo:**
    * Toda la documentación (actas, diagramas, etc.) está enlazada a la **wiki del repositorio**.
    * Las decisiones de reunión se mapearán a **Issues en GitHub** y se seguirá el avance en un **tablero Kanban**.
    * Se usará **Visual Paradigm** para la gestión de proyectos y la generación automática de código.
    * El desarrollo se gestionará como un **proyecto multimódulo de Maven**.
    * Se usará **Semantic Versioning** para las versiones.
* **Gestión de Configuración y Calidad:** Se debe definir un Plan de Gestión de Configuración (incluyendo Git Flow) y abordar aspectos de calidad.

### Pruebas y Mantenimiento (Bloque 2)

* **Gestión de Pruebas:** Desarrollar un plan de pruebas que alcance al menos un **75% de cobertura**. Generar informes con **Surefire y Jacoco**.
* **Gestión de Mantenimiento:** Corregir errores y mejorar la limpieza del código. Generar informes automatizados con **PMD/Findbugs**[.

### Herramientas Usadas

1.  Entorno Eclipse (con plugins de Maven y Git).
2.  Servidor de base de datos MySQL.
3.  Cliente MySQL Workbench.
4.  Visual Paradigm.

***

***

## ✅ ITERACIÓN 1

Realizado por: **David Ruiz y Manuel Porrero  (11/11/2025)**

| **CDU 1** | **Consultar material bibliográfico** | **1** |
|:--------:|:--------------------------------------|:----:|

---

## 👤 Cliente

**Requisitos funcionales del cliente:**

- **RF1:** El cliente podrá visualizar una interfaz para consultar material bibliográfico.
- **RF2:** El cliente podrá realizar búsquedas por nombre, autor, categoría o palabras clave.
- **RF3:** El cliente podrá visualizar la información detallada del material bibliográfico consultado.
- **RF4:** El cliente podrá solicitar la actualización de la lista de resultados.

**Flujo principal:**

1. El usuario accede al módulo **Consultar Material Bibliográfico**.
2. La interfaz solicita los parámetros de búsqueda.
3. El usuario introduce los criterios de consulta y confirma.
4. La interfaz valida los datos ingresados.
5. La interfaz envía la consulta al servidor.
6. El usuario recibe los resultados obtenidos y los visualiza.

**Flujos alternativos:**

1. Si el usuario introduce parámetros de búsqueda vacíos o inválidos, la interfaz mostrará un mensaje de error.
2. Si el servidor no encuentra coincidencias, el cliente mostrará una lista vacía con un mensaje informativo.

---

## 🖥️ Servidor

**Requisitos funcionales del servidor:**

- **RF1:** Recibir la consulta enviada desde la interfaz del cliente.
- **RF2:** Validar los parámetros de búsqueda.
- **RF3:** Consultar el repositorio de material bibliográfico.
- **RF4:** Devolver los resultados coincidentes al cliente.

**Flujo principal:**

1. El servidor recibe la consulta de búsqueda.
2. Valida los parámetros recibidos.
3. Consulta el repositorio de material.
4. Genera una lista de resultados coincidentes.
5. Envía los resultados nuevamente al cliente.

**Flujos alternativos:**

1. Si hay problemas en los datos recibidos, el servidor devuelve un mensaje de error.
2. Si no existe información que coincida con la consulta, se devuelve una lista vacía.

---

## 🔍 Análisis

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

### Cliente:

- **Usuario:** Interactúa con el sistema y realiza la consulta.
- **UI_ConsultaMaterial (Boundary):** Interfaz donde el usuario introduce la información de búsqueda.
- **ControlConsultaMaterial (Control):** Gestiona la lógica de validación y envío de la consulta.
- **MaterialBibliografico (Entity):** Representa la información de los materiales almacenados.

![Daigrama cliente](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/8795ee0f07965d9f40d64e5a5b4d1aa05caec036/image.png)

### Servidor:

- **API_ConsultaMaterial (Boundary):** Recibe la solicitud del cliente.
- **ServicioConsulta (Control):** Procesa la solicitud y coordina el acceso a datos.
- **RepositorioDeMaterial (Entity):** Gestiona el acceso a los datos almacenados.

![Diadrama servidor](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/08fd7f1884d51ed92453476821e1af8f145e33d6/image.png)

***
## 🎨 Diseño

A continuación se presentan los **Diagramas de Clase de Diseño** correspondientes al caso de uso **Consultar Material Bibliográfico**.

---

### Cliente – Consulta de Material

- **UI_ConsultaMaterial:** Muestra el formulario al usuario, permite introducir el texto de búsqueda y presenta los resultados.
- **ControlConsultaMaterial:** Valida la entrada del usuario y gestiona el envío de la solicitud al servidor.
- **MaterialBibliografico:** Clase que representa cada material mostrado al usuario.

![DIAGRAMA CLIENTE](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/b8f5743c891c1b3eeee9760b34de34b2280ff06f/prueba_2/WhatsApp%20Image%202025-11-11%20at%2015.37.06.jpeg)

---

### Servidor – Gestión de Consulta

- **API_ConsultaMaterial:** Recibe la consulta enviada desde el cliente.
- **ServicioConsulta:** Contiene la lógica de negocio para buscar el material solicitado.
- **RepositorioDeMaterial:** Accede a la base de datos y recupera los elementos que coinciden con la búsqueda.

![DIAGRAMA SERVIDOR](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/b8f5743c891c1b3eeee9760b34de34b2280ff06f/prueba_2/WhatsApp%20Image%202025-11-11%20at%2015.35.13.jpeg)

---

### Organización en Paquetes



## ✅ ITERACIÓN 2



***

## ✅ ITERACIÓN 3



***

## ✅ ITERACIÓN 4



***

## ✅ ITERACIÓN 5



***

## ✅ ITERACIÓN 6



***

## ✅ ITERACIÓN 7



***

## ✅ ITERACIÓN 8
</div>



***

## ✅ ITERACIÓN 9



***

## ✅ ITERACIÓN 10



***


## ✅ ITERACIÓN 11



***

## ✅ ITERACIÓN 12



***

## ✅ ITERACIÓN 13



***

## ✅ ITERACIÓN 14



***

## ✅ ITERACIÓN 15



***

## ✅ ITERACIÓN 16



***

## ✅ ITERACIÓN 17



***

## ✅ ITERACIÓN 18



***

## ✅ ITERACIÓN 19



***

## ✅ ITERACIÓN 20



***

## ✅ ITERACIÓN 21



***

## ✅ ITERACIÓN 22



