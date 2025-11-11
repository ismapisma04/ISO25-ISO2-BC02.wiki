# Iteración 1

Realizado por: **david y manu  (11/11/2025)**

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
