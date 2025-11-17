<div align="center">

# 📆 PROCESO UNIFICADO DE DESARROLLO
</div>

***

## ANÁLISIS Y SUPUESTOS

El análsis que hemos obtenido es el siguiente:
- Arquitectura Cliente-Servidor.
- Iteración inicial (fase de inicio) con coste fijo de **1000€**.
- Iteración final N (cierre) con coste fijo de **2000€**.
- Una semana de trabajo son **40 horas**.
- Relación **1:1** entre requisito funcional → caso de uso.
- Cada caso de uso se realiza en **una sola iteración**.

Los supuestos que hemos definido son los siguientes:
- La agenda se organizará en **días**, no semanas.
- Duración fase inicial: **6 días**.
- Duración iteración final: **10 días**.
- Salario por trabajador: **22€/h**.
- **No se trabaja** fines de semana ni festivos.
- El proyecto comienza el **16/10/2025**.
- Se usará **solapamiento** entre iteraciones de elaboración y construcción.
- Todos los trabajadores pueden trabajar en cualquier área.
- La **línea base queda definida en la iteración 10**.

---

## CASOS DE USO
Tendremos los siguientes casos de uso, según el cliente:

**Estudiantes:**
- **CDU1**. Consulta de material bibliográfico.
- **CDU2**. Gestión de préstamos y devoluciones.
- **CDU3**. Acceso a recursos electrónicos.
- **CDU4**. Solicitud de material bibliográfico.
- **CDU5**. Solicitud de espacio físico o hardware.
- **CDU6**. Unión a grupos de estudio.

**Personal bibliotecario:**
- **CDU12**. Gestión de usuarios
- **CDU13**. Gestión de registros bibliográficos
- **CDU14**. Gestión de reservas
- **CDU15**. Gestión de inventario
- **CDU16**. Realización de informes

**Docentes:**
- **CDU7**. Gestión de bibliografía de asignaturas y proyectos de investigación
- **CDU8**. Gestión de grupos de estudio
- **CDU9**. Consulta de estadísticas de alumnos e investigadores del grupo
- **CDU10**. Acceso a recursos restringidos
- **CDU11**. Solicitud de estudios bibliométricos de I+D

**Administrador:**
- **CDU17**. Configuración de parámetros del sistema
- **CDU18**. Gestión de roles
- **CDU19**. Auditoría de actividades
- **CDU20**. Integración de sistemas
- **CDU21**. Generación de estadísticas
- **CDU22**. Gestión de actualizaciones

---

## GRUPOS FUNCIONALES DE LOS CASOS DE USO

- En el CDU1 hemos unido las funcionalidades de Búsqueda y consulta de catálogo bibliográfico en general y la relevante por cada una de las asignaturas en las que el alumno está matriculado.
- En el CUD2 hemos unido las funcionalidades de Reserva y renovación de préstamos de fondos bibliográficos y la de Gestión de historial de préstamos.
- En el CDU5 hemos unido las funcionalidades de Petición de uso de espacios físicos y la de Petición de uso y préstamos de hardware.
- En el CDU7 hemos unido las funcionalidades de Gestión de bibliografía recomendada para las asignaturas y la de Gestión de bibliografía y suscripciones para proyectos de investigación.
- En el CUD8 hemos unido las funcionalidades de Acceso a grupos de estudio por asignaturas o por temas de interés y la de Acceso a clubs de lectura generales y especializada.
- En el CDU14 hemos unido las funcionalidades de Gestión de préstamos y devoluciones y la de Control de reservas y renovaciones.

---


