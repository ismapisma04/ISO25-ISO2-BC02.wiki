<div align="center">

# ✔️  ITERACIONES
</div>

<div align="center">

| 📄 **Sección de las iteraciones** |
| :-----------------------------------------------------------------------------------------------------------------: |
| [Iteración 0](#-iteración-0) |
| [Iteración 1](#-iteración-1) |
| [Iteración 2](#-iteración-2) |
| [Iteración 3](#-iteración-3) |
| [Iteración 4](#-iteración-4) |
| [Iteración 5](#-iteración-5) |
| [Iteración 6](#-iteración-6) |
| [Iteración 7](#-iteración-7) |
| [Iteración 8](#-iteración-8) |

</div>

## ✅ ITERACIÓN 0
### Enunciado: Gestión de Biblioteca Universitaria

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


Tal y como se indica en la agenda de la planificación del trabajo, vamos a realizar los requisitos, análisis, diseños, e implementaciones de las 8 primeras iteraciones

***

## ✅ ITERACIÓN 1


| **CDU 1** | **Consultar material bibliográfico** | **1** |
|:--------:|:--------------------------------------|:----:|

---

### 🛠 Requisitos

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (11/11/2025)

#### 👤 Cliente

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

#### 🖥️ Servidor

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

### 🔍 Análisis

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (11/11/2025)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

#### Cliente:

- **Usuario:** Interactúa con el sistema y realiza la consulta.
- **UI_ConsultaMaterial (Boundary):** Interfaz donde el usuario introduce la información de búsqueda.
- **ControlConsultaMaterial (Control):** Gestiona la lógica de validación y envío de la consulta.
- **MaterialBibliografico (Entity):** Representa la información de los materiales almacenados.

![Daigrama cliente](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/8795ee0f07965d9f40d64e5a5b4d1aa05caec036/image.png)

#### Servidor:

- **API_ConsultaMaterial (Boundary):** Recibe la solicitud del cliente.
- **ServicioConsulta (Control):** Procesa la solicitud y coordina el acceso a datos.
- **RepositorioDeMaterial (Entity):** Gestiona el acceso a los datos almacenados.

![Diadrama servidor](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/08fd7f1884d51ed92453476821e1af8f145e33d6/image.png)

***
### 🎨 Diseño

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (11/11/2025)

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

### 👨‍💻 Implementacion

Realizado por: Jesús Márquez Duque (13/11/2025)

Para realizar esta implementación, hemos creado un proyecto de lenguaje Java en Eclipse. Para ello, hemos divido los archivos en los correspondientes a:
- **Cliente**: Los archivos de cliente se han guardado en las capas correspondientes a persistencia, dominio y agente, de tal forma que cada capa es un packages
- **Servidor**: Los archivos de servidor se han guardado en las capas correspondientes a persistencia, dominio y agente, de tal forma que cada capa es un packages 

Todo el código que se mostrará y se adjuntará a continuación corresponderá a una clase de los diagramas de diseño del archivo [Iteracion 1](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/It1.vpp)

| **Clase** | **Archivo** | 
| :---: | :-----: |
| UI_ConsultaMaterial | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it1/src/main/java/BC02_it1/UI_ConsultaMaterial.java) |
| ControlConsultaMaterial | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it1/src/main/java/BC02_it1/ControlConsultaMaterial.java) |
| MaterialBibliográfico | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it1/src/main/java/BC02_it1/MaterialBibliografico.java) |
| RepositorioDeMaterial | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it1/src/main/java/BC02_it1/RepositorioDelMaterial.java) |
| ServicioConsulta | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it1/src/main/java/BC02_it1/ServicioConsulta.java) |
| API_ConsultaMaterial | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it1/src/main/java/BC02_it1/API_ConsultaMaterial.java) |

#### Clase UI_ConsultaMaterial

<img width="874" height="444" alt="image" src="https://github.com/user-attachments/assets/faf93d97-b680-40e3-a4b6-2a7a4feaa78f" />

#### Clase ControlConsultaMaterial

<img width="922" height="227" alt="image" src="https://github.com/user-attachments/assets/c68e5276-89d2-4b20-a507-fbe4186368b9" />

#### Clase MaterialBibliografico

<img width="959" height="328" alt="image" src="https://github.com/user-attachments/assets/7f6fa4c9-907d-4d98-80f1-3969b480ffe2" />

#### Clase RepositorioDeMaterial

<img width="986" height="600" alt="image" src="https://github.com/user-attachments/assets/5cf97660-11d3-420e-bb67-8eb25deba30b" />
<img width="979" height="415" alt="image" src="https://github.com/user-attachments/assets/63380862-16f1-41cf-b584-f91c86177430" />

#### Clase ServicioConsulta

<img width="1070" height="245" alt="image" src="https://github.com/user-attachments/assets/f35dcf24-dd32-47c4-acdc-196fb827bc65" />

#### Clase API_ConsultaMaterial

<img width="867" height="362" alt="image" src="https://github.com/user-attachments/assets/b5bcf367-2081-4b62-b0ea-658ce222438b" />

***

## ✅ ITERACIÓN 2

| **CDU 2** | **Gestión de préstamos y devoluciones** | **1** |
|:--------:|:--------------------------------------|:----:|

#### 👤 Cliente
**Requisitos funcionales del cliente:**
* **RF1:** El bibliotecario podrá visualizar la interfaz de gestión de préstamos (UI_Prestamos).
* **RF2:** El bibliotecario podrá introducir el ID de usuario y el ID del ejemplar para registrar un nuevo préstamo.
* **RF3:** El bibliotecario podrá introducir el ID del ejemplar para registrar una devolución.
* **RF4:** La interfaz validará localmente el formato de los datos (VerificadorReglas) antes de permitir el envío.
* **RF5:** La interfaz enviará la solicitud de alta (préstamo) o cierre (devolución) al servidor mediante el servicio de cliente.

**Flujo principal:**
1.  El bibliotecario accede a la interfaz UI_Prestamos.
2.  Introduce el idUsuario y el idEjemplar en los campos correspondientes.
3.  Pulsa el botón "Prestar".
4.  La interfaz delega la validación al VerificadorReglas. Si el formato es correcto, continúa.
5.  La interfaz llama a ClienteServicioPrestamos para enviar los datos al servidor.
6.  El bibliotecario recibe un mensaje de confirmación ("Préstamo registrado con éxito").

**Flujos alternativos:**
* Error de validación: Si el VerificadorReglas detecta un campo vacío o formato inválido, la interfaz muestra un error inmediatamente sin contactar al servidor.
* Error del servidor: Si el servidor responde que el libro no está disponible, la interfaz muestra el mensaje de error correspondiente al usuario.

---

##### 🖥️ Servidor

**Requisitos funcionales del servidor:**
* **RF1:** Recibir las solicitudes HTTP de Préstamo (POST) y Devolución (PUT) a través de la API_Prestamos.
* **RF2:** Validar las reglas de negocio en el núcleo lógico (NucleoLogicaPrestamos): verificar disponibilidad del ejemplar y estado del usuario.
* **RF3:** Ejecutar la operación de persistencia (AccesoDatosPrestamo): guardar un nuevo préstamo o actualizar la fecha de fin de uno existente.
* **RF4:** Devolver una respuesta HTTP de éxito (200 OK) o error (400/500) al cliente.

**Flujo principal:**
1.  El servidor recibe la petición en API_Prestamos.
2.  La API transfiere los datos al NucleoLogicaPrestamos.
3.  El núcleo verifica la disponibilidad llamando a AccesoDatosPrestamo.
4.  Si está disponible, se crea la entidad Prestamo y se ordena su guardado en la base de datos.
5.  El servidor envía una confirmación al cliente.

**Flujos alternativos:**
* Devolución: El servidor recibe el ID del ejemplar, busca el préstamo activo asociado mediante AccesoDatosPrestamo, actualiza su fecha de fin a la fecha actual y guarda los cambios.

---

#### 🔍 Análisis
Se han elaborado los Diagramas de Clases de Análisis (Robustez), los cuales incluyen las siguientes clases:

**Cliente:**
* **Personal Bibliotecario (Actor):** Usuario que opera el sistema e inicia los préstamos o devoluciones.
* **UI_Prestamos (Boundary):** Interfaz donde el bibliotecario introduce los datos y visualiza los mensajes.
* **VerificadorReglas (Control):** Gestiona la lógica de validación local (formatos de texto) para evitar envíos erróneos.
* **ClienteServicioPrestamos (Control):** Gestiona la comunicación de red, empaquetando los datos y enviándolos a la API del servidor.
<img width="572" height="252" alt="image" src="https://github.com/user-attachments/assets/87c29015-bcc7-4bc1-b06c-a29a82716788" />

**Servidor:**
* **API_Prestamos (Boundary):** Punto de entrada del servidor. Recibe las peticiones del cliente y devuelve las respuestas.
* **NucleoLogicaPrestamos (Control):** Servicio principal. Aplica las reglas de negocio (disponibilidad, cálculo de fechas).
* **AccesoDatosPrestamo (Control):** Gestiona el acceso a la base de datos para leer y escribir registros de préstamos.
* **Prestamo (Entity):** Representa la información del préstamo (fechas, estado, usuario y libro asociado).
<img width="703" height="99" alt="image" src="https://github.com/user-attachments/assets/c64ee0bb-e4b1-448c-b0ca-a81af679a309" />

---

#### 🎨 Diseño
A continuación se presentan las descripciones para los Diagramas de Clase de Diseño correspondientes al caso de uso Gestión de Préstamos y Devoluciones.

**Cliente – Gestión de Préstamos**
* **UI_Prestamos:** Clase de interfaz gráfica que captura los eventos del usuario (clicks) y orquesta la llamada a la validación y al servicio.
* **VerificadorReglas:** Clase auxiliar que valida que los IDs de usuario y ejemplar cumplan con el formato esperado.
* **ClienteServicioPrestamos:** Clase encargada de realizar las peticiones HTTP al endpoint del servidor utilizando objetos de transferencia.
* **PrestamoDTO:** Objeto de Transferencia de Datos (DTO) que encapsula el idUsuario y idEjemplar para su envío por la red.
<img width="737" height="446" alt="image" src="https://github.com/user-attachments/assets/86829706-90d5-439b-8c71-4db4cb4ad55b" />

**Servidor – Gestión de Préstamos**
* **API_Prestamos:** Controlador REST que expone los endpoints para prestar y devolver.
* **NucleoLogicaPrestamos:** Clase de servicio que coordina el flujo: verifica disponibilidad y llama al repositorio para persistir los cambios.
* **RepositorioPrestamo:** Repositorio que contiene las consultas a la base de datos (guardar, buscarPorEjemplar, actualizar).
* **Prestamo:** Entidad de dominio que mapea la tabla de préstamos en la base de datos.
<img width="777" height="749" alt="image" src="https://github.com/user-attachments/assets/19000cd9-3b21-4b68-9d66-5a7950a4af67" />


***

## ✅ ITERACIÓN 3


| **CDU 12** | **Gestión de Usuarios** | **1** |
|:--------:|:--------------------------------------|:----:|

---

### 🛠 Requisitos

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (11/11/2025)

#### 👤 Cliente

**Requisitos funcionales del cliente:**
* **RF1:** El bibliotecario podrá visualizar una interfaz para la gestión de usuarios (alta, baja y modificación).
* **RF2:** El bibliotecario podrá buscar usuarios existentes para modificarlos o eliminarlos.
* **RF3:** El bibliotecario podrá acceder a un formulario para dar de alta un nuevo usuario.
* **RF4:** El bibliotecario podrá guardar los datos de un usuario nuevo o modificado.
* **RF5:** El bibliotecario podrá eliminar un usuario existente del sistema.

**Flujo principal:**
1.  El bibliotecario accede al módulo "Gestión de Usuarios".
2.  La interfaz muestra una lista de usuarios existentes y las opciones para "Crear Nuevo", "Modificar" y "Eliminar".
3.  **Alta:** El bibliotecario selecciona "Crear Nuevo". La interfaz muestra un formulario vacío. El bibliotecario introduce los datos del nuevo usuario y confirma.
4.  **Modificación:** El bibliotecario busca y selecciona un usuario. La interfaz muestra los datos actuales en el formulario. El bibliotecario modifica los datos y confirma.
5.  **Baja:** El bibliotecario busca y selecciona un usuario. Pulsa "Eliminar" y confirma la acción.
6.  La interfaz valida los datos ingresados (en alta o modificación).
7.  La interfaz envía la solicitud (crear, modificar o eliminar) al servidor.
8.  El bibliotecario recibe un mensaje de confirmación o error.

**Flujos alternativos:**
* Si el bibliotecario introduce datos inválidos (p.ej., email duplicado, campos obligatorios vacíos), la interfaz mostrará un mensaje de error.
* Si el bibliotecario intenta eliminar un usuario con préstamos activos, la interfaz mostrará un mensaje de error específico.
* Si la búsqueda de un usuario no arroja resultados, se mostrará un mensaje informativo.

---

#### 🖥️ Servidor

**Requisitos funcionales del servidor:**
* **RF1:** Recibir las solicitudes de alta, baja o modificación de usuarios desde el cliente.
* **RF2:** Validar los datos recibidos (p.ej., unicidad de DNI o email).
* **RF3:** Ejecutar la operación correspondiente (INSERT, UPDATE, DELETE) en el repositorio de usuarios.
* **RF4:** Devolver una respuesta de éxito o error al cliente.

**Flujo principal:**
1.  El servidor recibe la solicitud de gestión (p.ej., "Crear Usuario" con los datos del formulario).
2.  Valida los datos (p.ej., que el email no exista ya en la base de datos).
3.  Procesa la operación contra el repositorio de usuarios (crea el nuevo registro, actualiza el existente o lo elimina).
4.  Genera una respuesta de éxito.
5.  Envía la respuesta al cliente.

**Flujos alternativos:**
* Si la validación de los datos falla, el servidor devuelve un mensaje de error específico (p.ej., "Email ya registrado").
* Si ocurre un error al acceder a la base de datos, se devuelve un mensaje de error.
* Si se intenta modificar o eliminar un usuario que no existe, se devuelve un error "No encontrado".

---

### 🔍 Análisis

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (11/11/2025)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**Cliente:**
* **Bibliotecario (Actor):** Interactúa con el sistema para gestionar los usuarios.
* **UI\_GestionUsuarios (Boundary):** Interfaz donde el bibliotecario introduce los datos para el alta, baja o modificación.
* **ControlGestionUsuarios (Control):** Gestiona la lógica de validación de entrada y el envío de la solicitud.
* **UsuarioBiblioteca (Entity):** Representa la información de los usuarios que se están gestionando.
<img width="710" height="125" alt="image" src="https://github.com/user-attachments/assets/de292ab7-4582-478f-88a3-963090277532" />


**Servidor:**
* **API\_GestionUsuarios (Boundary):** Recibe la solicitud del cliente (POST, PUT, DELETE).
* **ServicioGestionUsuarios (Control):** Procesa la solicitud, aplica reglas de negocio y coordina el acceso a datos.
* **RepositorioDeUsuarios (Entity):** Gestiona el acceso (CRUD) a los datos de usuarios almacenados.
<img width="669" height="126" alt="image" src="https://github.com/user-attachments/assets/241c5447-a1dc-46a5-a173-7a1327943cc6" />


---

### 🎨 Diseño

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (11/11/2025)

A continuación se presentan las descripciones para los Diagramas de Clase de Diseño correspondientes al caso de uso Gestión de usuarios.

**Cliente – Gestión de Usuarios**
* **UI\_GestionUsuarios:** Muestra el formulario de datos del usuario, captura la entrada del bibliotecario y presenta los mensajes de confirmación o error.
* **ControlGestionUsuarios:** Valida la entrada (campos requeridos, formato de email) y gestiona el envío de la solicitud (Crear, Modificar, Eliminar) al servidor.
* **UsuarioBiblioteca:** Clase (DTO) que representa los datos de un usuario que se envían al servidor o se reciben de él.
<img width="694" height="395" alt="image" src="https://github.com/user-attachments/assets/f0a0c290-e52b-47c2-95c7-64b348266174" />


**Servidor – Gestión de Usuarios**
* **API\_GestionUsuarios:** Recibe las peticiones HTTP del cliente (p.ej., POST para crear, PUT para actualizar, DELETE para eliminar).
* **ServicioGestionUsuarios:** Contiene la lógica de negocio para crear, actualizar o eliminar usuarios, incluyendo validaciones complejas (p.j., no eliminar usuarios con préstamos).
* **RepositorioDeUsuarios:** Accede a la base de datos para ejecutar las operaciones CUD (Crear, Actualizar, Borrar) sobre la tabla de usuarios.
<img width="493" height="657" alt="image" src="https://github.com/user-attachments/assets/98fcea6f-0b8d-496a-bc53-35f44193c67c" />

### 👨‍💻 Implementacion

Realizado por: Carlos Salgado Rojas (13/11/2025)

Para la implementacion de la iteración 3, hemos creado en eclipse un proyecto maven, en el que cada clase java ha sido guardada en las siguientes carpetas:
- **Persistencia:** Esta carpeta guarda el código que conecta eclipse con la base de datos MySQL, a la que hemos llamado DBBroker
- **Dominio:** Esta carpeta guarda los atributos, getters, setters y toStrings de los objectos de la iteración que, en este caso, corresponde con la clase del diseño UsuarioBiblioteca
- **DAO:** Esta carpeta guarda las funciones del objeto que interactúan con la base de datos, como son los métodos CRUD. En esta iteración estará la clase UsuarioDAO
- **Servicio:** Esta carpeta guarda las excepciones personalizadas de los objetos de la iteración, y realiza las llamadas a la clase DAO con el control de excepciones personalizadas. En esta carpeta estarán los archivos GestionUsuariosExcepction y ServicioGestionUsuarios
- **Presentacion:** Esta carpeta guarda todo lo que esté relacionado con la iteración implementada, como son los métodos que hay en el diseño. Es la interfaz de la iteracion. En esta carpeta estará el archivo VentanaGestionUsuarios
- **API:** Esta carpeta guarda el código que llama a todas aquellas funciones implementada en la iteración, tanto en la capa de presentacion, como en la capa de servicios. Esta clase será la que se comunicará con la clase principal. En esta carpeya estarán los archivos API_GestionarUsuarios
- **Aplicacion:** Esta carpeta contiene la clase principal, que es la que ejecutará todo el código de la iteración, y la que se comunica con la API

Todo el código que se mostrará y se adjuntará a continuación corresponderá a una clase de los diagramas de diseño del archivo [Iteracion 3](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/It3.vpp)

| **Clase** | **Archivo** | 
| :---: | :-----: |
| UsuarioBiblioteca | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it3/src/main/java/es/uclm/iso2/biblioteca/dominio/UsuarioBiblioteca.java) |
| UsuarioDAO| [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it3/src/main/java/es/uclm/iso2/biblioteca/dao/UsuarioDAO.java) |
| DBBroker | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it3/src/main/java/es/uclm/iso2/biblioteca/persistencia/DBBroker.java) |
| GestionUsuariosException | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it3/src/main/java/es/uclm/iso2/biblioteca/servicio/GestionUsuariosException.java) |
| ServicioGestionUsuarios | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it3/src/main/java/es/uclm/iso2/biblioteca/servicio/ServicioGestionUsuarios.java) |
| VentanaGestionUsuarios | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it3/src/main/java/es/uclm/iso2/biblioteca/presentacion/VentanaGestionUsuarios.java) |
| API_GestionarUsuarios | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it3/src/main/java/es/uclm/iso2/biblioteca/api/API_GestionarUsuarios.java)|
| MainBiblioteca | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it3/src/main/java/es/uclm/iso2/biblioteca/aplicacion/MainBiblioteca.java)|

#### Clase DBBroker

<img width="1023" height="834" alt="image" src="https://github.com/user-attachments/assets/a7fb48ca-57b0-4a2e-99fe-a7a736bba5c1" />
<img width="750" height="741" alt="image" src="https://github.com/user-attachments/assets/7aff5251-d4fc-4d0c-b454-faf94298e80a" />
<img width="702" height="289" alt="image" src="https://github.com/user-attachments/assets/8b83f48c-498a-4f24-b2f5-8696cd07de9c" />

#### Clase UsuarioBiblioteca

<img width="686" height="770" alt="image" src="https://github.com/user-attachments/assets/48c22ca3-a869-42a7-a351-84060e3da32d" />
<img width="616" height="822" alt="image" src="https://github.com/user-attachments/assets/371e6630-8833-4b3c-9d42-f66d014c503b" />

#### Clase UsuarioDAO

<img width="907" height="688" alt="image" src="https://github.com/user-attachments/assets/f3cd14f4-435c-40a8-bb84-da7bfb3f57e5" />
<img width="1089" height="564" alt="image" src="https://github.com/user-attachments/assets/05947bdd-62fc-48e5-b759-abb9f67200f2" />
<img width="693" height="469" alt="image" src="https://github.com/user-attachments/assets/96e05060-5a27-4290-94bb-1ceff0267bc4" />

#### Clase GestionUsuariosException

<img width="507" height="178" alt="image" src="https://github.com/user-attachments/assets/32e3550e-9522-4e47-821a-678997de73d3" />

#### Clase ServicioGestionUsuarios

<img width="762" height="731" alt="image" src="https://github.com/user-attachments/assets/3478d72b-a628-4b2e-ae09-83b04e15369e" />
<img width="773" height="662" alt="image" src="https://github.com/user-attachments/assets/cde8e88b-d0f8-4c54-b08c-afd8c8947366" />
<img width="840" height="605" alt="image" src="https://github.com/user-attachments/assets/160e25db-b3f7-40e0-baa3-a95c4126bce0" />

#### Clase API_GestionarUsuarios

<img width="806" height="802" alt="image" src="https://github.com/user-attachments/assets/c25b7de2-793c-4811-91fa-399b73506c30" />


***

## ✅ ITERACIÓN 4

| **CDU 13** | **Gestión de Material Bibliografico** | **1** |
|:--------:|:--------------------------------------|:----:|

---

## 🛠 Requisitos

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (12/11/2025)

#### 👤 Cliente

**Requisitos funcionales del cliente:**
* **RF1:** El bibliotecario podrá visualizar una interfaz para la gestión de registros bibliográficos (alta, baja y modificación).
* **RF2:** El bibliotecario podrá buscar registros existentes (por título, autor, ISBN) para modificarlos o eliminarlos.
* **RF3:** El bibliotecario podrá acceder a un formulario para dar de alta un nuevo registro bibliográfico.
* **RF4:** El bibliotecario podrá guardar los datos de un registro nuevo o modificado.
* **RF5:** El bibliotecario podrá eliminar un registro existente del sistema.

**Flujo principal:**
1.  El bibliotecario accede al módulo "Gestión de Registros".
2.  La interfaz muestra una lista de registros existentes y las opciones para "Crear Nuevo", "Modificar" y "Eliminar".
3.  **Alta:** El bibliotecario selecciona "Crear Nuevo". La interfaz muestra un formulario vacío. El bibliotecario introduce los datos del nuevo material (título, autor, ISBN, etc.) y confirma.
4.  **Modificación:** El bibliotecario busca y selecciona un registro. La interfaz muestra los datos actuales en el formulario. El bibliotecario modifica los datos y confirma.
5.  **Baja:** El bibliotecario busca y selecciona un registro. Pulsa "Eliminar" y confirma la acción.
6.  La interfaz valida los datos ingresados (p.ej., campos obligatorios).
7.  La interfaz envía la solicitud (crear, modificar o eliminar) al servidor.
8.  El bibliotecario recibe un mensaje de confirmación o error.

**Flujos alternativos:**
* Si el bibliotecario introduce datos inválidos (p.ej., ISBN duplicado, título vacío), la interfaz mostrará un mensaje de error.
* Si el bibliotecario intenta eliminar un material que tiene préstamos activos, la interfaz mostrará un mensaje de error específico.
* Si la búsqueda de un registro no arroja resultados, se mostrará un mensaje informativo.

---

#### 🖥️ Servidor

**Requisitos funcionales del servidor:**
* **RF1:** Recibir las solicitudes de alta, baja o modificación de registros desde el cliente.
* **RF2:** Validar los datos recibidos (p.ej., unicidad de ISBN).
* **RF3:** Ejecutar la operación correspondiente (INSERT, UPDATE, DELETE) en el repositorio de material bibliográfico.
* **RF4:** Devolver una respuesta de éxito o error al cliente.

**Flujo principal:**
1.  El servidor recibe la solicitud de gestión (p.ej., "Crear Registro" con los datos del formulario).
2.  Valida los datos (p.ej., que el ISBN no exista ya en la base de datos).
3.  Procesa la operación contra el repositorio de material (crea el nuevo registro, actualiza el existente o lo elimina).
4.  Genera una respuesta de éxito.
5.  Envía la respuesta al cliente.

**Flujos alternativos:**
* Si la validación de los datos falla, el servidor devuelve un mensaje de error específico (p.ej., "ISBN ya registrado").
* Si se intenta eliminar un material con préstamos activos, el servidor devuelve un error de lógica de negocio.
* Si ocurre un error al acceder a la base de datos, se devuelve un mensaje de error genérico.

---

### 🔍 Análisis

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (12/11/2025)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**Cliente:**
* **Bibliotecario (Actor):** Interactúa con el sistema para gestionar los registros.
* **UI\_GestionMaterial (Boundary):** Interfaz donde el bibliotecario introduce los datos para el alta, baja o modificación.
* **ControlGestionMaterial (Control):** Gestiona la lógica de validación de entrada y el envío de la solicitud.
* **MaterialBibliografico (Entity):** Representa la información de los materiales que se están gestionando.
<img width="685" height="171" alt="image" src="https://github.com/user-attachments/assets/9a63a8ef-a458-4e74-a197-6cfb313247ab" />


**Servidor:**
* **API\_GestionMaterial (Boundary):** Recibe la solicitud del cliente (POST, PUT, DELETE).
* **ServicioGestionMaterial (Control):** Procesa la solicitud, aplica reglas de negocio (como la validación de préstamos) y coordina el acceso a datos.
* **RepositorioDeMaterial (Entity):** Gestiona el acceso (CRUD) a los datos del material almacenado.
<img width="579" height="147" alt="image" src="https://github.com/user-attachments/assets/1610ef88-3237-45db-917d-a11d6ed04c31" />


---

### 🎨 Diseño

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (12/11/2025)

A continuación se presentan las descripciones para los Diagramas de Clase de Diseño correspondientes al caso de uso Gestión de registros bibliográficos.

**Cliente – Gestión de Material**
* **UI\_GestionMaterial:** Muestra el formulario de datos del material (título, autor, etc.), captura la entrada del bibliotecario y presenta los mensajes de confirmación o error.
* **ControlGestionMaterial:** Valida la entrada (campos requeridos, formato ISBN) y gestiona el envío de la solicitud (Crear, Modificar, Eliminar) al servidor.
* **MaterialBibliografico:** Clase (DTO) que representa los datos de un material que se envían al servidor o se reciben de él.
<img width="597" height="607" alt="image" src="https://github.com/user-attachments/assets/76937566-de09-4da8-ab55-7b943b0a6acd" />

**Servidor – Gestión de Material**
* **API\_GestionMaterial:** Recibe las peticiones HTTP del cliente (p.ej., POST para crear, PUT para actualizar, DELETE para eliminar).
* **ServicioGestionMaterial:** Contiene la lógica de negocio para crear, actualizar o eliminar registros, incluyendo validaciones (p.ej., no eliminar material con préstamos).
* **RepositorioDeMaterial:** Accede a la base de datos para ejecutar las operaciones CUD (Crear, Actualizar, Borrar) sobre la tabla de material.
<img width="764" height="408" alt="image" src="https://github.com/user-attachments/assets/dd1ddb08-9314-40cb-bbea-d21128f7b339" />

### 👨‍💻 Implementacion

Realizado por: Carlos Salgado Rojas (18/11/2025)

Para la implementacion de la iteración 4, hemos creado en eclipse un proyecto maven, en el que cada clase java ha sido guardada en las siguientes carpetas:
- **Persistencia:** Esta carpeta guarda el código que conecta eclipse con la base de datos MySQL, a la que hemos llamado DBBroker
- **Dominio:** Esta carpeta guarda los atributos, getters, setters y toStrings de los objectos de la iteración que, en este caso, corresponde con la clase del diseño MaterialBibliografico
- **DAO:** Esta carpeta guarda las funciones del objeto que interactúan con la base de datos, como son los métodos CRUD. En esta iteración estará la clase MaterialDAO
- **Servicio:** Esta carpeta guarda las excepciones personalizadas de los objetos de la iteración, y realiza las llamadas a la clase DAO con el control de excepciones personalizadas. En esta carpeta estarán los archivos GestionMaterialExcepction y ServicioGestionMaterial
- **Presentacion:** Esta carpeta guarda todo lo que esté relacionado con la iteración implementada, como son los métodos que hay en el diseño. Es la interfaz de la iteracion. En esta carpeta estará el archivo VentanaGestionMaterial
- **API:** Esta carpeta guarda el código que llama a todas aquellas funciones implementada en la iteración, tanto en la capa de presentacion, como en la capa de servicios. Esta clase será la que se comunicará con la clase principal. En esta carpeya estarán los archivos API_GestionMaterial
- **Aplicacion:** Esta carpeta contiene la clase principal, que es la que ejecutará todo el código de la iteración, y la que se comunica con la API

Todo el código que se mostrará y se adjuntará a continuación corresponderá a una clase de los diagramas de diseño del archivo [Iteracion 4](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/It4.vpp)

| **Clase** | **Archivo** | 
| :---: | :-----: |
| MaterialBibliografico | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it4/src/main/java/es/uclm/iso2/biblioteca/dominio/MaterialBibliografico.java) |
| MaterialDAO | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it4/src/main/java/es/uclm/iso2/biblioteca/dao/MaterialDAO.java) |
| DBBroker | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it4/src/main/java/es/uclm/iso2/biblioteca/persistencia/DBBroker.java) |
| GestionMaterialException | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it4/src/main/java/es/uclm/iso2/biblioteca/servicio/GestionMaterialException.java) |
| ServicioGestionMaterial | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it4/src/main/java/es/uclm/iso2/biblioteca/servicio/ServicioGestionMaterial.java) |
| VentanaGestionMaterial | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it4/src/main/java/es/uclm/iso2/biblioteca/presentacion/VentanaGestionMaterial.java) |
| API_GestionMaterial | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it4/src/main/java/es/uclm/iso2/biblioteca/api/API_GestionMaterial.java)|
| MainBiblioteca | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it4/src/main/java/es/uclm/iso2/biblioteca/aplicacion/MainBiblioteca.java)|

#### Clase MaterialBibliografico

<img width="784" height="802" alt="image" src="https://github.com/user-attachments/assets/5f3a3564-5858-473f-8b38-64a60fd4265f" />
<img width="537" height="823" alt="image" src="https://github.com/user-attachments/assets/358fb7aa-76f4-49b9-9dbf-33069751dcdd" />

#### Clase MaterialDAO

<img width="969" height="670" alt="image" src="https://github.com/user-attachments/assets/42d3f353-4d79-44c6-ab88-c7b1d3b9b37e" />
<img width="799" height="697" alt="image" src="https://github.com/user-attachments/assets/3da05f36-4945-4f82-a1f6-1f864c73a906" />
<img width="731" height="477" alt="image" src="https://github.com/user-attachments/assets/1ce9dd2e-54e0-4c0b-b50e-60e26190b465" />

#### Clase DBBroker

<img width="1019" height="599" alt="image" src="https://github.com/user-attachments/assets/608f6229-bd8d-4cc4-84a3-a0872f221e53" />
<img width="827" height="380" alt="image" src="https://github.com/user-attachments/assets/f12d22b2-0e41-44b7-9ce9-abcf3b19d4f6" />
<img width="692" height="821" alt="image" src="https://github.com/user-attachments/assets/a2c39ff0-4e37-48fe-9f3e-1865485b4ffd" />

#### Clase GestionMaterialException

<img width="513" height="163" alt="image" src="https://github.com/user-attachments/assets/e8d218a1-5f5f-4ff8-b131-8ae44de04523" />

#### Clase ServicioGestionMaterial

<img width="803" height="749" alt="image" src="https://github.com/user-attachments/assets/df799d34-5d41-4357-ae21-608bf7e35542" />
<img width="863" height="663" alt="image" src="https://github.com/user-attachments/assets/6656e973-c8fe-4142-b4aa-f8ee66452646" />
<img width="867" height="558" alt="image" src="https://github.com/user-attachments/assets/42d28346-3502-46c4-b58b-37cf090e6310" />

#### Clase VentanaGestionMaterial



#### Clase API_GestionMaterial

<img width="865" height="745" alt="image" src="https://github.com/user-attachments/assets/6bcd142c-7747-45ec-8a8b-4a73542e8b87" />

#### Clase MainBiblioteca


***

## ✅ ITERACIÓN 5

Realizado por: (David Ruiz Sanchez y Manuel Porrero Sierra (18/12/2025)

| **CDU 17** | **Configuración de parámetros del sistema** | **1** |
|:---------:|:--------------------------------------------|:----:|

---

### 👤 Cliente

**Requisitos funcionales del cliente:**
* **RF1:** El administrador podrá acceder a una interfaz de configuración del sistema.
* **RF2:** El administrador podrá visualizar los parámetros actuales (p.ej., límites, tiempos, reglas del sistema).
* **RF3:** El administrador podrá modificar parámetros del sistema mediante un formulario.
* **RF4:** El administrador podrá guardar los cambios realizados.
* **RF5:** El sistema mostrará confirmación de éxito o mensajes de error ante datos inválidos.

**Flujo principal:**
1. El administrador accede al módulo **"Configuración del sistema"**.
2. La interfaz muestra los parámetros actuales.
3. El administrador modifica uno o varios parámetros.
4. La interfaz valida los datos (formato, rangos, campos obligatorios).
5. La interfaz envía la solicitud de actualización al servidor.
6. El administrador recibe un mensaje de confirmación.

**Flujos alternativos:**
* Si el administrador introduce valores inválidos (fuera de rango o formato incorrecto), la interfaz muestra un mensaje de error y no permite guardar.
* Si ocurre un fallo de comunicación con el servidor, la interfaz muestra un error y permite reintentar.
* Si el servidor rechaza la operación por validación, se muestra el mensaje devuelto.

---

### 🖥️ Servidor

**Requisitos funcionales del servidor:**
* **RF1:** Recibir solicitudes de actualización de parámetros desde el cliente.
* **RF2:** Validar los datos recibidos (rango, consistencia, formato).
* **RF3:** Persistir los cambios en el repositorio de configuración.
* **RF4:** Devolver una respuesta de éxito o error al cliente.

**Flujo principal:**
1. El servidor recibe la solicitud con los parámetros actualizados.
2. Valida los parámetros (reglas de negocio y restricciones).
3. Actualiza los datos en el repositorio.
4. Devuelve una respuesta de éxito.
5. Envía la respuesta al cliente.

**Flujos alternativos:**
* Si la validación falla, devuelve un error específico (p.ej., “valor fuera de rango”).
* Si ocurre un error al acceder a la base de datos, devuelve un error genérico.
* Si la operación no puede completarse, devuelve un error de sistema.

---

### 🔍 Análisis

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**Cliente:**
* **AdministradorSistema (Actor):** Interactúa con el sistema para configurar parámetros.
* **UI\_ConfiguracionParametros (Boundary):** Interfaz donde se visualizan y modifican los parámetros.
* **ControlConfigParametros (Control):** Gestiona la validación de entrada y el envío de la solicitud.
* **ParametrosSistema (Entity):** Representa los parámetros del sistema que se consultan y actualizan.
![Diagrama de analisis cliente](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/29d24ef71e20c374ebb710de71e28f8ef9b6119a/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/image.png)

**Servidor:**
* **API\_ConfiguracionParametros (Boundary):** Recibe la solicitud del cliente (p.ej., PUT/POST).
* **ServicioConfigParametros (Control):** Aplica reglas de negocio y coordina la actualización.
* **RepositorioParametros (Entity):** Gestiona el acceso a datos de configuración.

<img width="1036" height="174" alt="image" src="https://github.com/user-attachments/assets/2df45f14-c658-42b8-b85e-02db510f551d" />

---

### 🎨 Diseño

A continuación se presentan las descripciones para los Diagramas de Clase de Diseño correspondientes al caso de uso **Configuración de parámetros del sistema**.

**Cliente – Configuración de Parámetros**
* **UI\_ConfiguracionParametros:** Muestra los parámetros actuales, permite editarlos y presenta mensajes de confirmación o error.
* **ControlConfigParametros:** Valida los valores (rango/formato) y gestiona el envío de la solicitud de actualización al servidor.
* **ParametrosSistemaDTO:** Objeto (DTO) con los datos de configuración que se envían al servidor o se reciben desde él.

<img width="1291" height="474" alt="image" src="https://github.com/user-attachments/assets/fbba963e-f541-40bd-b30a-a9a998455b1f" />

**Servidor – Configuración de Parámetros**
* **API\_ConfiguracionParametros:** Expone los endpoints para consultar/actualizar parámetros.
* **ServicioConfigParametros:** Contiene la lógica de negocio (validaciones, consistencia y aplicación de cambios).
* **RepositorioParametros:** Actualiza/consulta la persistencia de los parámetros del sistema.

<img width="1072" height="672" alt="image" src="https://github.com/user-attachments/assets/5c0644f2-c2e0-44f7-bb6c-b35a514f41d2" />







***

## ✅ ITERACIÓN 6

| **CDU 3** | **Acceso a recursos electronicos** | **2** |
|:--------:|:--------------------------------------|:----:|

---

### 🛠 Requisitos

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (14/11/2025)

#### 👤 Cliente

**Requisitos funcionales del cliente:**

* **RF1:** El usuario podrá iniciar sesión mediante credenciales válidas para acceder a los recursos electrónicos.
* **RF2:** El usuario podrá buscar recursos electrónicos existentes (ebooks, artículos, revistas, etc.).
* **RF3:** El usuario podrá solicitar la visualización de un recurso concreto.
* **RF4:** El sistema permitirá acceder al recurso electrónico si el usuario dispone de permisos.
* **RF5:** El sistema mostrará mensajes de error en caso de credenciales incorrectas, falta de permisos o recurso no disponible.


**Flujo principal:**

1. El usuario accede al módulo “Acceso a Recursos Electrónicos”.
2. La interfaz muestra un formulario de inicio de sesión.
3. El usuario introduce sus credenciales y selecciona “Iniciar sesión”.
4. La interfaz valida localmente los datos obligatorios y su formato.
5. Se envían las credenciales al servidor.
6. El servidor valida las credenciales y devuelve confirmación.
7. La interfaz muestra la barra de búsqueda de recursos.
8. El usuario introduce un término de búsqueda.
9. El sistema muestra la lista de recursos electrónicos encontrados.
10. El usuario selecciona un recurso concreto.
11. La interfaz envía la solicitud de acceso al servidor.
12. El servidor valida permisos y devuelve el recurso.
13. El usuario visualiza el contenido del recurso electrónico.

---

**Flujos alternativos:**

1. Si el usuario introduce datos inválidos (email sin formato o contraseña vacía), se muestra un mensaje de error.
2. Si las credenciales no coinciden con ningún usuario, el servidor devuelve “Credenciales incorrectas”.
3. Si el usuario no tiene permisos para acceder al recurso, el servidor devuelve “Acceso denegado”.
4. Si la búsqueda no encuentra resultados, se muestra un mensaje informativo.
5. Si ocurre un error interno, se muestra un mensaje genérico de fallo.

---

#### 🖥️ Servidor

**Requisitos funcionales del servidor:**

* **RF1:** Validar las credenciales enviadas por el cliente.
* **RF2:** Procesar la búsqueda de recursos electrónicos.
* **RF3:** Verificar los permisos de acceso del usuario.
* **RF4:** Proveer el recurso solicitado.
* **RF5:** Registrar las operaciones de acceso realizadas por el usuario.

---

**Flujo principal:** 

1. El servidor recibe la solicitud de autenticación.
2. Valida las credenciales del usuario.
3. Devuelve la confirmación o rechazo.
4. Recibe la solicitud de búsqueda.
5. Consulta en el repositorio los recursos que coinciden con la búsqueda.
6. Envía la lista al cliente.
7. Recibe la solicitud de acceso a un recurso.
8. Comprueba permisos asociados al usuario.
9. Devuelve el recurso electrónico.



**Flujos alternativos:**

1. Si las credenciales son incorrectas, devuelve un mensaje de error.
2. Si no existen resultados para la búsqueda, devuelve una lista vacía.
3. Si el usuario no tiene permisos, devuelve “Acceso no autorizado”.
4. Si ocurre un error en la base de datos, devuelve un mensaje de error.

---

### 🔍 Análisis

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (14/11/2025)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

---

**Cliente:**
* **Usuario (Actor):** Interactúa con el sistema para iniciar sesión y acceder a recursos electrónicos.
* **UI_AccesoRecursos (Boundary):** Interfaz donde el usuario se autentica, busca y accede a los recursos electrónicos.
* **ControlAccesoRecursos (Control):** Valida las solicitudes del usuario, coordina la autenticación, la búsqueda y el acceso.
* **RecursoElectronico (Entity):** Representa los datos de los recursos electrónicos almacenados en el sistema.

---

**Diagrama Cliente**
![Diagrama cliente](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/85b439a37de0dbc5341e1eb25c2d8ad8704ccdc6/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/image.png)

---

**Servidor:**

* **API_AccesoRecursos (Boundary):** Recibe las solicitudes del cliente (inicio de sesión, búsqueda, petición de recurso).
* **ServicioAccesoRecursos (Control):** Contiene la lógica de negocio responsable de validar credenciales, realizar la búsqueda y verificar permisos de acceso.
* **RepositorioRecursos (Entity):** Encargado de acceder a los datos de los recursos electrónicos almacenados en el repositorio.

---

**Diagrama Servidor**
![Diagrama servidor](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/51258969d4324414c7e1a50643c9aa581a0432b1/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/image.png)

---

### 🎨 Diseño

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (14/11/2025)

A continuación se presentan las descripciones de los Diagramas de Clase de Diseño correspondientes al caso de uso Acceso a Recursos Electrónicos.

---

**Cliente – Acceso a Recursos Electrónicos**

* **UI_AccesoRecursos:** Muestra el formulario de inicio de sesión, permite la búsqueda de recursos y muestra el contenido o mensajes de error.
* **ControlAccesoRecursos:** Gestiona la validación de credenciales, la búsqueda de recursos, la selección del recurso y la solicitud al servidor.
* **RecursoElectronico:** Clase DTO que representa los datos del recurso electrónico que se envía o se recibe del servidor.

---

**Diagrama Cliente (Diseño)** 
![Diagrama cliente](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/c6ce2d73d8cf78570c36664e24e6b0b0a095920e/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/image.png)

---

**Servidor – Acceso a Recursos Electrónicos**

* **API_AccesoRecursos:** Recibe las peticiones HTTP del cliente (inicio de sesión, búsqueda y acceso a recurso).
* **ServicioAccesoRecursos:** Implementa la lógica necesaria para validar, buscar y verificar permisos antes de devolver el recurso al usuario.
* **RepositorioRecursos:** Accede a la base de datos para obtener los recursos electrónicos y verificar permisos.

---

**Diagrama Servidor (Diseño)**
![Diagrama servidor](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/25e2a8d94cf82a3c84ad25cda37a0fc52e081169/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/image.png)

---

### 👨‍💻 Implementacion

Realizado por: Jesús Márquez Duque (19/11/2025)

Para la implementacion de la iteración 6, hemos creado en eclipse un proyecto maven, en el que cada clase java ha sido guardada en las siguientes carpetas:
- **Persistencia:** Esta carpeta guarda el código que conecta eclipse con la base de datos MySQL, a la que hemos llamado DBBroker
- **Dominio:** Esta carpeta guarda los atributos, getters, setters y toStrings de los objectos de la iteración que, en este caso, corresponde con la clase del diseño RecursosElectronicos. También esta la clase de la iteracion 3 UsuarioBiblioteca
- **DAO:** Esta carpeta guarda las funciones del objeto que interactúan con la base de datos, como son los métodos CRUD. En esta carpeta estarán la clases RecursosElectronicosDAO y UsuarioDAO
- **Servicio:** Esta carpeta guarda las excepciones personalizadas de los objetos de la iteración, y realiza las llamadas a la clase DAO con el control de excepciones personalizadas. En esta carpeta estarán los archivos GestionAccesoRecursosException, GestionUsuariosExcepction, ServicioAccesoRecursos y ServicioGestionUsuarios
- **Presentacion:** Esta carpeta guarda todo lo que esté relacionado con la iteración implementada, como son los métodos que hay en el diseño. Es la interfaz de la iteracion. En esta carpeta estará el archivo VentanaAccesoRecursos
- **API:** Esta carpeta guarda el código que llama a todas aquellas funciones implementada en la iteración, tanto en la capa de presentacion, como en la capa de servicios. Esta clase será la que se comunicará con la clase principal. En esta carpeya estarán los archivos API_AccesoRecurosos
- **Principal:** Esta carpeta contiene la clase principal, que es la que ejecutará todo el código de la iteración, y la que se comunica con la API

Todo el código que se mostrará y se adjuntará a continuación corresponderá a una clase de los diagramas de diseño del archivo [Iteracion 6](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/It6.vpp)

| **Clase** | **Archivo** | 
| :---: | :-----: |
| RecursosElectronicos | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it2/src/main/java/Dominio/RecursosElectronicos.java) |
| RecursosElectronicosDAO | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it2/src/main/java/DAO/RecursosElectronicosDAO.java) |
| UsuarioDAO| [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it6/src/main/java/DAO/UsuarioDAO.java) |
| DBBroker | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it6/src/main/java/Persistencia/DBBroker.java) |
| GestionAccesoRecursosException | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it6/src/main/java/Servicio/GestionAccesoRecursosException.java) |
| GestionUsuariosException | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it6/src/main/java/Servicio/GestionUsuariosException.java) |
| ServicioAccesoRecursos | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it6/src/main/java/Servicio/ServicioAccesoRecursos.java) |
| ServicioGestionUsuarios | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it6/src/main/java/Servicio/ServicioGestionUsuarios.java) |
| VentanaAccesoRecursos | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it6/src/main/java/Presentación/VentanaAccesoRecursos.java) |
| API_AccesoRecursos | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it6/src/main/java/API/API_AccesoRecursos.java)|
| App | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it6/src/main/java/Principal/App.java)|

#### Clase DBBrocker

<img width="889" height="832" alt="image" src="https://github.com/user-attachments/assets/694f48fd-dcd5-473a-83c5-4795f3c1e427" />
<img width="832" height="697" alt="image" src="https://github.com/user-attachments/assets/4214bad3-4add-4fe1-a7a8-745b063d7d7d" />

#### Clase RecursosElectronicos

<img width="858" height="799" alt="image" src="https://github.com/user-attachments/assets/30bfa948-749a-4e50-b95d-0dd1a20606db" />
<img width="1075" height="165" alt="image" src="https://github.com/user-attachments/assets/f241d7a0-e071-485e-8ca2-bd8bf2507549" />

#### Clase UsuarioBiblioteca

<img width="714" height="766" alt="image" src="https://github.com/user-attachments/assets/3ed13106-4d73-491c-a3db-090c0ffac505" />
<img width="610" height="817" alt="image" src="https://github.com/user-attachments/assets/c7f4bff9-10ae-482b-bf48-86391b0e4dbc" />

#### Clase RecursosElectronicosDAO

<img width="831" height="824" alt="image" src="https://github.com/user-attachments/assets/e1d0e712-f915-48a5-a28f-b9fc247b351c" />
<img width="727" height="527" alt="image" src="https://github.com/user-attachments/assets/c7c661cc-1d9b-498f-927c-772e7d9b6945" />

#### Clase UsuarioDAO

<img width="1141" height="799" alt="image" src="https://github.com/user-attachments/assets/e3199799-3a3c-460a-85ca-567748004499" />
<img width="721" height="821" alt="image" src="https://github.com/user-attachments/assets/e4238a9a-f5ce-46e3-ac2d-562915a7c345" />
<img width="219" height="97" alt="image" src="https://github.com/user-attachments/assets/434be3f7-4c0c-401a-9746-73de0fcad62b" />

#### Clase GestionAccesoRecursosException

<img width="581" height="148" alt="image" src="https://github.com/user-attachments/assets/9394828d-0ef3-49c1-b4f1-c43edb05dc0c" />

#### Clase GestionUsuariosException

<img width="517" height="177" alt="image" src="https://github.com/user-attachments/assets/91f55af6-a624-4142-bb48-678335ee0f51" />

#### Clase ServicioAccesoRecursos

<img width="918" height="818" alt="image" src="https://github.com/user-attachments/assets/cb40f6e1-fb59-4906-925c-d849a4c5b3a1" />
<img width="857" height="639" alt="image" src="https://github.com/user-attachments/assets/d53ba1f1-0714-4725-a9d9-f8048a5665ae" />

#### Clase ServicioGestionUsuarios

<img width="770" height="721" alt="image" src="https://github.com/user-attachments/assets/27de6e99-b52f-4ef9-8d40-3641e977a2d1" />
<img width="799" height="668" alt="image" src="https://github.com/user-attachments/assets/6a4fdb56-e71c-4922-b184-ba226bd65d94" />
<img width="822" height="600" alt="image" src="https://github.com/user-attachments/assets/b536e8e4-cfb3-4aa1-9401-f0e992f0e326" />

#### Clase VentanaAccesoRecursos

<img width="893" height="701" alt="image" src="https://github.com/user-attachments/assets/7c64137a-01a5-4329-9fb3-886fc6459c08" />
<img width="752" height="737" alt="image" src="https://github.com/user-attachments/assets/3c45c36e-e69b-4814-a820-ec0e4697a25a" />
<img width="872" height="144" alt="image" src="https://github.com/user-attachments/assets/13ac578d-b4cb-4661-872f-86e61b041c7b" />

#### Clase API_AccesoRecursos

<img width="949" height="821" alt="image" src="https://github.com/user-attachments/assets/1c2d5f11-e867-46d1-9f09-6e531d450ea3" />
<img width="766" height="322" alt="image" src="https://github.com/user-attachments/assets/d5f29c40-d68a-40f5-b430-44265ff9c5ce" />

#### Clase App

<img width="978" height="701" alt="image" src="https://github.com/user-attachments/assets/14b9bce2-8500-4561-8933-7b6f7d0a676c" />


***

## ✅ ITERACIÓN 7

| **CDU 7** | **Gestión de bibliografía de asignaturas y proyectos de investigación** | **2** |
|:--------:|:------------------------------------------------------------------------|:----:|

---

### 🛠 Requisitos

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (24/11/2025)

#### 👤 Cliente

**Requisitos funcionales del cliente:**
* **RF1:** El docente/investigador podrá visualizar la bibliografía asociada a sus asignaturas o proyectos.
* **RF2:** El docente/investigador podrá añadir nuevas referencias bibliográficas.
* **RF3:** Podrá modificar referencias existentes.
* **RF4:** Podrá eliminar referencias que ya no sean necesarias.
* **RF5:** El sistema mostrará mensajes de confirmación o error según la operación realizada.

**Flujo principal:**
1. El docente accede al módulo “Gestión de bibliografía”.
2. La interfaz muestra las asignaturas y proyectos disponibles.
3. El docente selecciona una asignatura o proyecto.
4. La interfaz muestra las referencias bibliográficas asociadas.
5. **Alta:** El docente pulsa “Añadir referencia”, completa el formulario y confirma.
6. **Modificación:** El docente selecciona una referencia existente y edita sus datos.
7. **Baja:** El docente selecciona una referencia y confirma su eliminación.
8. El cliente valida los campos obligatorios.
9. El cliente envía la solicitud (alta, modificación o baja) al servidor.
10. La interfaz muestra un mensaje de éxito o error.

**Flujos alternativos:**
* Si faltan campos obligatorios, se muestra un mensaje de error.
* Si la referencia bibliográfica está duplicada, se informa al usuario.
* Si el usuario selecciona una asignatura o proyecto sin referencias, se muestra un mensaje informativo.
* Si ocurre un error interno, se muestra un mensaje de error genérico.

---

#### 🖥️ Servidor

**Requisitos funcionales del servidor:**
* **RF1:** Recibir solicitudes para consultar, crear, modificar o eliminar referencias bibliográficas.
* **RF2:** Validar los datos proporcionados por el cliente.
* **RF3:** Verificar que la asignatura o proyecto pertenece al docente que realiza la operación.
* **RF4:** Ejecutar las operaciones CRUD en el repositorio.
* **RF5:** Enviar una respuesta indicando éxito o error.

**Flujo principal:**
1. El servidor recibe la solicitud (consultar, crear, modificar o eliminar).
2. Verifica que la asignatura/proyecto corresponda al docente.
3. Valida los datos de la referencia.
4. Ejecuta la operación solicitada en el repositorio.
5. Envía respuesta de éxito al cliente.

**Flujos alternativos:**
* Si los datos no son válidos, devuelve un mensaje de error concreto.
* Si la referencia ya existe, devuelve error por duplicado.
* Si el docente no tiene permisos, devuelve “No autorizado”.
* Si ocurre un error interno, devuelve un mensaje genérico.

---

### 🔍 Análisis

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (24/11/2025)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**Cliente:**
* **DocenteInvestigador (Actor):** Usuario que gestiona la bibliografía.
* **UI_GestionBibliografia (Boundary):** Pantalla donde se visualizan, crean, editan o eliminan referencias.
* **ControlGestionBibliografia (Control):** Gestiona la validación, selección de operaciones y envío de solicitudes al servidor.
* **Bibliografia (Entity):** Representa una referencia bibliográfica asociada a una asignatura o proyecto.

![Diagrama Analisis Cliente](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/46114571fb0ba307a09eb84f614f67d92c3ea7b8/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/image.png)

**Servidor:**
* **API_GestionBibliografia (Boundary):** Recibe las solicitudes del cliente.
* **ServicioGestionBibliografia (Control):** Aplica reglas de negocio para gestionar referencias.
* **RepositorioBibliografia (Entity):** Realiza las operaciones CRUD sobre el conjunto de referencias almacenadas.

![Diagrama Analisis Servidor](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/68f8a7083e857c4f14fb817b87919ffaf3efba3c/Diagramas%20de%20an%C3%A1lisis%20y%20dise%C3%B1o/image.png)

---

### 🎨 Diseño

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (24/11/2025)

A continuación se presentan las descripciones para los Diagramas de Clase de Diseño correspondientes al caso de uso Gestión de bibliografía.

**Cliente – Gestión de Bibliografía**
* **InterfazGestionBibliografia:** Muestra la lista de referencias, los formularios de alta/modificación y los mensajes al usuario.
* **ControlGestionBibliografia:** Gestiona las operaciones solicitadas por el docente (consulta, alta, modificación y baja), valida los datos y envía la información a la API del servidor.
* **ReferenciaBibliograficaDTO:** Representa los datos de una referencia bibliográfica enviados entre cliente y servidor.

![Diagrama Diseño Cliente](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/e94d8a9fc53648ee7af0c51e0e0864d805968c94/Documentos/image.png)

**Servidor – Gestión de Bibliografía**
* **APIGestionBibliografia:** Expone los endpoints para consultar, crear, modificar y eliminar referencias.
* **ServicioGestionBibliografia:** Contiene la lógica de negocio y coordina las operaciones sobre el repositorio.
* **RepositorioBibliografia:** Gestiona el acceso y modificación de los datos de las referencias bibliográficas en el sistema.

![Diagrama Diseño Servidor](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/5d3f2792e2c2462dcac192a62a2c8f09a71cc59c/Documentos/image%20(1).png)


***

## ✅ ITERACIÓN 8

| **CDU 14** | **Gestión de reservas** | **2** |
|:--------:|:------------------------------------------------------------------------|:----:|

---

### 🛠 Requisitos

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (24/11/2025)

#### 👤 Cliente
**Requisitos funcionales del cliente:**
* **RF1:** El bibliotecario podrá visualizar la interfaz de gestión de reservas (UI_Reservas).
* **RF2:** El bibliotecario podrá introducir el ID de usuario y el ID del ejemplar para crear una reserva.
* **RF3:** El bibliotecario podrá cancelar una reserva existente.
* **RF4:** La interfaz validará localmente el formato de los datos (VerificadorReservas) antes de enviarlos.
* **RF5:** La interfaz enviará la solicitud al servidor mediante el ClienteServicioReservas.

**Flujo principal:**
1. El bibliotecario accede a la interfaz UI_Reservas.
2. Introduce el idUsuario y el idEjemplar.
3. Pulsa el botón "Reservar".
4. La interfaz delega la validación al VerificadorReservas.
5. Si es correcto, llama a ClienteServicioReservas para enviar el ReservaDTO al servidor.
6. El bibliotecario recibe un mensaje de confirmación ("Reserva creada posición #1").

**Flujos alternativos:**
* Error de validación: Si el formato de los datos es incorrecto, se muestra un error local.
* Error de disponibilidad: Si el libro no está prestado (está disponible), el servidor rechazará la reserva (porque se debería prestar, no reservar) y se mostrará un error.

---

#### 🖥️ Servidor
**Requisitos funcionales del servidor:**
* **RF1:** Recibir las solicitudes desde el cliente.
* **RF2:** verificar que el libro admite reservas.
* **RF3:** Guardar la nueva reserva en la cola.
* **RF4:** Devolver una respuesta de éxito o error al cliente.

**Flujo principal:**
1. El servidor recibe la petición en API_Reservas.
2. La API transfiere los datos al NucleoLogicaReservas.
3. El núcleo verifica las reglas y crea la entidad Reserva.
4. Llama a AccesoDatosReserva para guardarla en la base de datos.
5. El servidor envía una confirmación al cliente.

---

### 🔍 Análisis

Realizado por: David Ruiz Sánchez y Manuel Porrero Sierra (24/11/2025)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**Cliente:**
* **Personal Bibliotecario (Actor)**: Interactúa con el sistema para gestionar las reservas.
* **UI_Reservas (Boundary)**: Interfaz de captura de datos para reservas.
* **VerificadorReglas (Control):** Valida localmente el formato de los datos.
* **ClienteServicioReservas (Control):** Gestiona la comunicación con la API de reservas.
<img width="564" height="201" alt="image" src="https://github.com/user-attachments/assets/fd6b03cd-3b2b-4e24-992d-3befd48c22c4" />

**Servidor:**
* **API_Reservas (Boundary)**: Punto de entrada del servidor para reservas.
* **NucleoLogicaReservas (Control)**: Servicio principal que gestiona la lógica de colas y reservas.
* **AccesoDatosReservas (Control):** Gestiona el acceso a la base de datos de reservas.
* **Reserva (Entity):** Representa la información de la reserva.
<img width="696" height="110" alt="image" src="https://github.com/user-attachments/assets/cda759e8-f051-439d-8f90-96beadc68699" />

---

### 🎨 Diseño

A continuación se presentan las descripciones para los Diagramas de Clase de Diseño correspondientes al caso de uso Gestión de Reservas.

**Cliente – Gestión de Reservas**
* **IU_Reservas:** Interfaz gráfica para gestionar altas y bajas de reservas.
* **VerificadorReservas:** Clase auxiliar para validar formatos.
* **ClienteServicioReservas:** Cliente HTTP encargado de enviar los datos al servidor.
* **ReservaDTO:** Objeto de transferencia que encapsula los datos de la reserva.
<img width="748" height="327" alt="image" src="https://github.com/user-attachments/assets/b2eb3477-b667-4937-ac75-501055154332" />


**Servidor – Gestión de Reservas**
* **API_Reservas:** Recibe las peticiones HTTP del cliente y las traduce a llamadas al servicio principal.
* **NucleoLogicaReservas:** Lógica de negocio para gestionar la creación de reservas y verificación de condiciones.
* **AccesoDatosReserva:** Repositorio para persistir las reservas en la base de datos.
* **Reserva:** Entidad que representa una reserva en el sistema.
<img width="753" height="541" alt="image" src="https://github.com/user-attachments/assets/f9561fd7-e106-4a9b-86be-8c95a54cf09c" />

### 👨‍💻 Implementacion

Realizado por: Jesús Márquez Duque

Para la implementacion de la iteración 6, hemos creado en eclipse un proyecto maven, en el que cada clase java ha sido guardada en las siguientes carpetas:

* Persistencia: Esta carpeta guarda el código que conecta eclipse con la base de datos MySQL, a la que hemos llamado DBBroker
* Dominio: Esta carpeta guarda los atributos, getters, setters y toStrings de los objectos de la iteración que, en este caso, corresponde con la clase del diseño Reserva.
* DAO: Esta carpeta guarda las funciones del objeto que interactúan con la base de datos, como son los métodos CRUD. En este package estarán la clases ReservaDAO
* Servicio: Esta carpeta guarda las excepciones personalizadas de los objetos de la iteración, y realiza las llamadas a la clase DAO con el control de excepciones personalizadas. En esta carpeta estarán los archivos GestionReservasException, ServicioGestionReservas
* Presentacion: Esta carpeta guarda todo lo que esté relacionado con la iteración implementada, como son los métodos que hay en el diseño. Es la interfaz de la iteracion. En esta carpeta estará el archivo VentanaGestionReservas
* API: Esta carpeta guarda el código que llama a todas aquellas funciones implementada en la iteración, tanto en la capa de presentacion, como en la capa de servicios. Esta clase será la que se comunicará con la clase principal. En esta carpeya estarán los archivos API_GestionReservas
* Principal: Esta carpeta contiene la clase principal, que es la que ejecutará todo el código de la iteración, y la que se comunica con la API

| **Clase** | **Archivo** | 
| :---: | :-----: |
| Reserva | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it8/src/main/java/Dominio/Reserva.java) |
| ReservaDAO | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it8/src/main/java/DAO/ReservaDAO.java) |
| DBBroker | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it8/src/main/java/Persistencia/DBBroker.java) |
| GestionReservasException | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it8/src/main/java/Servicio/GestionReservasException.java) |
| ServicioGestionReservas | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it8/src/main/java/Servicio/ServicioGestionReservas.java) |
| VentanaGestionReservas | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it8/src/main/java/Presentacion/VentanaGestionReservas.java) |
| API_GestionReservas | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it8/src/main/java/API/APIGestionReservas.java)|
| Principal | [Abrir archivo](https://github.com/ismapisma04/ISO25-ISO2-BC02/blob/main/it8/src/main/java/Aplicacion/Principal.java)|

#### Clase DBBrocker

<img width="927" height="662" alt="image" src="https://github.com/user-attachments/assets/b2c2d662-81e9-4932-86c7-b46de3168d6b" />
<img width="850" height="823" alt="image" src="https://github.com/user-attachments/assets/3c2f511a-e380-4aa3-9ff9-8bdf47929376" />

#### Clase Reserva

<img width="526" height="821" alt="image" src="https://github.com/user-attachments/assets/72461c89-7c59-4f5c-ae15-4443c9f37565" />
<img width="1328" height="310" alt="image" src="https://github.com/user-attachments/assets/6cd79cb1-9482-4cf5-b5cb-5bd6e66320ab" />

#### Clase ReservaDAO

<img width="936" height="783" alt="image" src="https://github.com/user-attachments/assets/e923521c-3f47-47a3-b7d1-904b2eb0ca76" />

#### Clase GestionReservasException

<img width="508" height="147" alt="image" src="https://github.com/user-attachments/assets/0ce1797e-6639-4c4b-a8d0-6598f7868bde" />

#### Clase ServicioGestionReservas

<img width="985" height="621" alt="image" src="https://github.com/user-attachments/assets/44bf80d7-620e-4762-b6e2-b1aeea1d4db2" />
<img width="798" height="463" alt="image" src="https://github.com/user-attachments/assets/0638ec40-f4e5-4369-9a32-ee3d629ac5b7" />

#### Clase VentanaGestionReservas

<img width="1098" height="572" alt="image" src="https://github.com/user-attachments/assets/0ce4c925-a321-4a28-bcb0-94f7a9642053" />

#### Clase API_VentanaReservas

<img width="777" height="594" alt="image" src="https://github.com/user-attachments/assets/b7943eba-023f-4bcf-8ae3-26f6ceecae9e" />

#### Clase Principal

<img width="886" height="367" alt="image" src="https://github.com/user-attachments/assets/7d661a70-fd36-4b28-936c-b41c1539e7f6" />

***



