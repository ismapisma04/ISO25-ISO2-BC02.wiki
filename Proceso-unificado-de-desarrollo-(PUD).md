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
- La fecha límite para terminar nuestro trabajo será el **19 de diciembre de 2025**.

***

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

***

## GRUPOS FUNCIONALES DE LOS CASOS DE USO

- En el CDU1 hemos unido las funcionalidades de Búsqueda y consulta de catálogo bibliográfico en general y la relevante por cada una de las asignaturas en las que el alumno está matriculado.
- En el CUD2 hemos unido las funcionalidades de Reserva y renovación de préstamos de fondos bibliográficos y la de Gestión de historial de préstamos.
- En el CDU5 hemos unido las funcionalidades de Petición de uso de espacios físicos y la de Petición de uso y préstamos de hardware.
- En el CDU7 hemos unido las funcionalidades de Gestión de bibliografía recomendada para las asignaturas y la de Gestión de bibliografía y suscripciones para proyectos de investigación.
- En el CUD8 hemos unido las funcionalidades de Acceso a grupos de estudio por asignaturas o por temas de interés y la de Acceso a clubs de lectura generales y especializada.
- En el CDU14 hemos unido las funcionalidades de Gestión de préstamos y devoluciones y la de Control de reservas y renovaciones.

***

## PRIORIDADES

En base a nuestra asignación, explicaremos la asignación y relevancia de prioridades a cada uno de nuestros casos de uso (del nivel 1 como más prioritario al 6 como menos prioritario):
- Prioridad 1: Son los casos de uso crítico, necesarios e imprescindibles para la primera versión del proyecto
- Prioridad 2: Casos de uso importantes y que deben seguir a los críticos
- Prioridad 3: Tienen importancia, pero se pueden realizar más adelante
- Prioridad 4: Casos de uso con una prioridad media con poco impacto en el funcionamiento
- Prioridad 5: Casos de uso poco relevantes que realizan funciones complementarias o de soporte
- Prioridad 6: Últimos casos de uso a realizar, que aportan mejoras o funciones sociales al proyecto

***

## TABLA DE ESFUERZO 

Tras realizar nuestros supuestos, hemos realizado la siguiente tabla de esfuerzo basándonos en la arquitectura cliente/servidor para cada uno de nuestros casos de uso, donde hemos decidido solapar al cliente y al servidor en una misma tabla, quedando así:

<div align="center">

| CDU   | Prioridad | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|:-------:|:-----------:|:------------:|:----------:|:--------:|:----------------:|:---------:|
| CDU1  | 1         | 3          | 9        | 15     | 21             | 9       |
| CDU2  | 1         | 6          | 9        | 15     | 21             | 9       |
| CDU3  | 2         | 3          | 8        | 13     | 17             | 7       |
| CDU4  | 4         | 2          | 5        | 8      | 11             | 4       |
| CDU5  | 5         | 2          | 4        | 6      | 9              | 3       |
| CDU6  | 6         | 3          | 3        | 5      | 7              | 3       |
| CDU7  | 2         | 4          | 8        | 13     | 17             | 7       |
| CDU8  | 5         | 4          | 4        | 6      | 9              | 3       |
| CDU9  | 3         | 3          | 6        | 10     | 14             | 6       |
| CDU10 | 3         | 2          | 6        | 10     | 14             | 6       |
| CDU11 | 5         | 5          | 4        | 6      | 9              | 3       |
| CDU12 | 1         | 5          | 9        | 15     | 21             | 9       |
| CDU13 | 1         | 5          | 9        | 15     | 21             | 9       |
| CDU14 | 2         | 5          | 8        | 13     | 17             | 7       |
| CDU15 | 3         | 4          | 6        | 10     | 14             | 6       |
| CDU16 | 3         | 6          | 9        | 10     | 14             | 6       |
| CDU17 | 1         | 5          | 8        | 15     | 21             | 9       |
| CDU18 | 2         | 4          | 5        | 13     | 17             | 7       |
| CDU19 | 4         | 6          | 8        | 8      | 11             | 4       |
| CDU20 | 2         | 6          | 6        | 13     | 17             | 7       |
| CDU21 | 3         | 4          | 4        | 10     | 14             | 6       |
| CDU22 | 5         | 5          | 4        | 6      | 9              | 3       |

</div>

***

## TABLAS DE PLANIFICACIÓN

Iteraciones 1 y 2: 

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/cf985d3e-786f-4e75-a0ea-7cabcd11175e" />

Iteraciones 3 y 4: 

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/b838b8fd-1495-4529-a1a1-e9a5433e3d81" />

Iteraciones 5 y 6: 

<img width="600" height="355" alt="image" src="https://github.com/user-attachments/assets/8086b810-3295-407e-ba25-2baee6c97623" />

Iteraciones 7 y 8: 

<img width="600" height="349" alt="image" src="https://github.com/user-attachments/assets/f4afcef1-2cfa-417c-ae8f-73265caa313e" />

Iteraciones 9 y 10: 

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/ee83e51a-24f2-4437-b6ff-52bcd36650b2" />

Iteraciones 11 y 12: 

<img width="600" height="357" alt="image" src="https://github.com/user-attachments/assets/8081420a-667d-4dfc-960a-9404aacbede0" />

Iteraciones 13 y 14: 

<img width="600" height="363" alt="image" src="https://github.com/user-attachments/assets/b5c999b4-dab4-42d4-b978-177d4a6d9abe" />

Iteraciones 15 y 16: 

<img width="600" height="356" alt="image" src="https://github.com/user-attachments/assets/40db1f02-ec27-4be1-aa01-6862e0f78b55" />

Iteraciones 17 y 18: 

<img width="600" height="337" alt="image" src="https://github.com/user-attachments/assets/49aa493a-782a-41bf-a003-b6f0dad37633" />

Iteraciones 19 y 20:

<img width="600" height="362" alt="image" src="https://github.com/user-attachments/assets/e6795584-9d4a-4e67-9ea6-eefd8a88991f" />

Iteraciones 21 y 22: 

<img width="600" height="361" alt="image" src="https://github.com/user-attachments/assets/fbcaa46f-4cc3-4223-ac2a-edf9a0c40a0c" />

***

## RESULTADOS FINALES

Tras realizar todos los cálculos, obtenemos los siguientes resultados de horas, costes y días, necesarios para gestionar nuestro proyecto:

<img width="900" height="90" alt="image" src="https://github.com/user-attachments/assets/2721badb-7c91-427b-abd5-5a3e1128bcef" />


<img width="140" height="232" alt="image" src="https://github.com/user-attachments/assets/0006ec11-adf3-4c61-9b4a-263ae41ade9d" />

Teniendo en cuenta el supuesto de que el día de inicio del proyecto será el 16 de octubre, obtenemos la siguiente agenda resultante:

<img width="811" height="353" alt="image" src="https://github.com/user-attachments/assets/70ff81fb-e5c5-4d70-8392-966a8000fc67" />

<img width="821" height="369" alt="image" src="https://github.com/user-attachments/assets/bb104ce2-abec-4a21-9fc3-f0a77bb6731b" />

<img width="828" height="366" alt="image" src="https://github.com/user-attachments/assets/3b8f3893-6147-4994-a877-d1f922fa5449" />

<img width="823" height="364" alt="image" src="https://github.com/user-attachments/assets/b6b0ca9d-d3ab-44d8-884c-c237949a9a01" />

<img width="786" height="346" alt="image" src="https://github.com/user-attachments/assets/2142a91e-ba61-48a8-8e4b-5f66f342b5b7" />

<img width="788" height="398" alt="image" src="https://github.com/user-attachments/assets/b2337c80-fa7e-4c5b-874e-b8636ddd5fe7" />

<img width="794" height="341" alt="image" src="https://github.com/user-attachments/assets/2de89e6b-2447-4271-a8a8-b98d766163dc" />
