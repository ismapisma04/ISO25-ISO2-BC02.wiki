<div align="center">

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



